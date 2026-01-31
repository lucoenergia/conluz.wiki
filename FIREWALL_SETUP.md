# Firewall Setup and Configuration

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE)** | **[← Previous: Network Discovery](NETWORK_DISCOVERY)** | **[Next: SSH Hardening →](SSH_HARDENING)**

## Overview

This document covers **Phase 2** of the MQTT Bastion setup: implementing iptables-based firewall rules to create network isolation while maintaining necessary connectivity. This phase is essential for securing the Raspberry Pi by preventing access to the local network while allowing controlled inbound services and Internet access.

---

## Phase 2: Firewall Configuration

### Objective

Implement iptables rules to create network isolation while maintaining necessary connectivity.

### Why iptables?

**iptables** is the standard Linux firewall tool because:
- **Kernel-level filtering**: Fast, efficient, low overhead
- **Stateful inspection**: Tracks connection state (NEW, ESTABLISHED, RELATED)
- **Flexible**: Can filter by IP, port, protocol, interface, etc.
- **Widely supported**: Available on all Linux distributions

**Alternatives not used:**
- **ufw**: Simpler but less granular control
- **firewalld**: More complex, overkill for single-interface setup
- **nftables**: Modern replacement for iptables, but iptables more familiar

### Implementation

#### Step 2.1: Install Required Packages

```bash
sudo apt-get update
sudo apt-get install -y iptables iptables-persistent
```

**Why two packages?**

1. **iptables**: The firewall tool itself
   - Manages netfilter (kernel firewall framework)
   - Rules stored in kernel memory
   - Lost on reboot unless saved

2. **iptables-persistent**: Persistence mechanism
   - Saves rules to `/etc/iptables/rules.v4` (IPv4)
   - Automatically loads rules at boot
   - Alternative to manual save/restore scripts

**During installation**, you'll be asked to save current rules. Choose **Yes** (even if empty, we'll overwrite later).

#### Step 2.2: Create Firewall Rules Script

This script contains all firewall configuration in one place for easy management and reapplication.

```bash
sudo tee /usr/local/bin/mqtt-bastion-firewall.sh > /dev/null << 'EOF'
#!/bin/bash
#
# MQTT Bastion Firewall Rules
# Raspberry Pi 3 Model B - Network Isolation
#
# Purpose: Create network isolation between Pi and local network while
#          allowing Internet access and controlled inbound services
#

set -e  # Exit on any error

# ========== CONFIGURATION ==========
# IMPORTANT: Modify these values to match your network!

LOCAL_SUBNET="192.168.1.0/24"  # Your local network subnet
PI_INTERFACE="wlan0"             # Network interface (eth0 or wlan0)

# ========== SCRIPT START ==========

echo "========================================="
echo "MQTT Bastion Firewall Configuration"
echo "========================================="
echo "Local Subnet: $LOCAL_SUBNET"
echo "Interface: $PI_INTERFACE"
echo ""

# ========== FLUSH EXISTING RULES ==========
# Why: Start with clean slate to avoid conflicts with old rules
echo "[1/7] Flushing existing rules..."
iptables -F                    # Flush all rules in all chains
iptables -X                    # Delete all user-defined chains
iptables -t nat -F             # Flush NAT table
iptables -t nat -X             # Delete user-defined NAT chains
iptables -t mangle -F          # Flush mangle table (packet alteration)
iptables -t mangle -X          # Delete user-defined mangle chains

# ========== SET DEFAULT POLICIES ==========
# Why: Whitelist approach - deny everything, then allow specific traffic
echo "[2/7] Setting default policies to DROP..."
iptables -P INPUT DROP         # Drop all incoming traffic by default
iptables -P FORWARD DROP       # Drop all forwarded traffic (not used as router)
iptables -P OUTPUT DROP        # Drop all outgoing traffic by default

# ========== LOOPBACK INTERFACE ==========
# Why: Allow localhost communication (127.0.0.1)
#      Required for local services to function (databases, caching, etc.)
echo "[3/7] Allowing loopback traffic..."
iptables -A INPUT -i lo -j ACCEPT      # Accept all incoming on loopback
iptables -A OUTPUT -o lo -j ACCEPT     # Accept all outgoing on loopback

# ========== ESTABLISHED/RELATED CONNECTIONS ==========
# Why: Allow responses to connections we initiated
#      Without this, no responses would return (web, DNS, etc.)
#      This is safe because we control which NEW connections are allowed
echo "[4/7] Allowing established/related connections..."
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Connection states explained:
# - NEW: First packet of a new connection
# - ESTABLISHED: Part of an existing connection
# - RELATED: New connection related to existing (e.g., FTP data channel)
# - INVALID: Packet doesn't match any connection

# ========== INBOUND RULES ==========
echo "[5/7] Configuring inbound rules..."

# SSH (Port 22) - From Local Network Only
# Why: Allow management access from local network only
#      Prevents SSH exposure to Internet (reduces attack surface)
echo "  - Allowing SSH (22) from local network ($LOCAL_SUBNET)..."
iptables -A INPUT -p tcp \
    -s $LOCAL_SUBNET \
    --dport 22 \
    -m conntrack --ctstate NEW \
    -j ACCEPT

# Breakdown:
# -A INPUT: Append rule to INPUT chain (incoming traffic)
# -p tcp: Protocol TCP (SSH uses TCP)
# -s $LOCAL_SUBNET: Source must be from local network
# --dport 22: Destination port 22 (SSH)
# -m conntrack --ctstate NEW: Only match new connections (not established)
# -j ACCEPT: Jump to ACCEPT target (allow packet)

# MQTT (Port 1883) - From Anywhere (Rate Limited)
# Why: Primary service - needs to accept from Internet
#      Rate limiting prevents DoS attacks
echo "  - Allowing MQTT (1883) from anywhere (rate limited)..."
iptables -A INPUT -p tcp \
    --dport 1883 \
    -m conntrack --ctstate NEW \
    -m limit --limit 60/min \
    -j ACCEPT

# Rate limiting explained:
# --limit 60/min: Maximum 60 new connections per minute
# This averages to 1 connection per second
# After limit exceeded, packets are dropped (hit default DROP policy)
# Legitimate clients will retry, attackers will give up

# ICMP Ping - From Local Network Only
# Why: Allows connectivity testing from local network
#      Useful for troubleshooting
#      Not exposed to Internet (reduces fingerprinting)
echo "  - Allowing ping (ICMP) from local network..."
iptables -A INPUT -p icmp \
    -s $LOCAL_SUBNET \
    --icmp-type echo-request \
    -j ACCEPT

# ========== OUTBOUND RULES (THE KEY ISOLATION) ==========
echo "[6/7] Configuring outbound rules (network isolation)..."

# Block ALL RFC 1918 Private Networks
# Why: Prevents Pi from accessing local network even if compromised
#      Blocks all private IP ranges, not just our subnet
#      Ensures isolation regardless of network topology changes

echo "  - Blocking outbound to 10.0.0.0/8 (Class A private)..."
iptables -A OUTPUT -d 10.0.0.0/8 \
    -j LOG --log-prefix "BLOCKED-LOCAL-10: " --log-level 4
iptables -A OUTPUT -d 10.0.0.0/8 -j DROP

echo "  - Blocking outbound to 172.16.0.0/12 (Class B private)..."
iptables -A OUTPUT -d 172.16.0.0/12 \
    -j LOG --log-prefix "BLOCKED-LOCAL-172: " --log-level 4
iptables -A OUTPUT -d 172.16.0.0/12 -j DROP

echo "  - Blocking outbound to 192.168.0.0/16 (Class C private)..."
iptables -A OUTPUT -d 192.168.0.0/16 \
    -j LOG --log-prefix "BLOCKED-LOCAL-192: " --log-level 4
iptables -A OUTPUT -d 192.168.0.0/16 -j DROP

# Logging explained:
# -j LOG: Copy packet to kernel log before processing
# --log-prefix: Add prefix to log entries for filtering
# --log-level 4: Warning level (also captured by syslog)
# After logging, packet hits DROP rule (blocked)

# Allow Outbound DNS (Port 53)
# Why: Required for domain name resolution
#      Without this, apt, curl, etc. would fail
#      Allowed to any destination (Internet DNS servers)
echo "  - Allowing outbound DNS (53) to Internet..."
iptables -A OUTPUT -p udp --dport 53 -m conntrack --ctstate NEW -j ACCEPT
iptables -A OUTPUT -p tcp --dport 53 -m conntrack --ctstate NEW -j ACCEPT
# UDP for normal queries, TCP for large responses or zone transfers

# Allow Outbound NTP (Port 123)
# Why: Time synchronization required for:
#      - Certificate validation (TLS/SSL)
#      - Log timestamps
#      - Scheduled tasks (cron)
echo "  - Allowing outbound NTP (123) for time sync..."
iptables -A OUTPUT -p udp --dport 123 -m conntrack --ctstate NEW -j ACCEPT

# Allow Outbound HTTP/HTTPS (Ports 80, 443)
# Why: Required for system updates (apt)
#      apt uses HTTP/HTTPS to download packages
#      Also allows wget, curl for troubleshooting
echo "  - Allowing outbound HTTP (80) and HTTPS (443)..."
iptables -A OUTPUT -p tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT
iptables -A OUTPUT -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT

# ========== LOGGING ==========
# Why: Monitor dropped packets for troubleshooting and security
#      Rate limited to avoid log flooding
echo "[7/7] Setting up logging for dropped packets..."
iptables -A INPUT -m limit --limit 5/min \
    -j LOG --log-prefix "DROPPED-INPUT: " --log-level 4
iptables -A OUTPUT -m limit --limit 5/min \
    -j LOG --log-prefix "DROPPED-OUTPUT: " --log-level 4

# Rate limiting logs: Only log 5 packets per minute
# Prevents disk fill from DoS attack or misconfiguration

echo ""
echo "========================================="
echo "Firewall rules applied successfully!"
echo "========================================="
echo ""
echo "Verification commands:"
echo "  sudo iptables -L -v -n           # View all rules"
echo "  sudo iptables -L INPUT -v -n     # View INPUT rules"
echo "  sudo iptables -L OUTPUT -v -n    # View OUTPUT rules"
echo ""
echo "Monitoring commands:"
echo "  sudo tail -f /var/log/kern.log | grep BLOCKED"
echo "  sudo tail -f /var/log/firewall/blocked.log"
echo ""
EOF
```

**Note on Additional Outbound Ports:**

The firewall configuration above allows only essential ports required for system operation (DNS, NTP, HTTP/HTTPS). If you plan to implement email alerts for monitoring (covered in [Advanced Security - Section 7.3](ADVANCED_SECURITY.md#73-set-up-monitoring-alerts)), you will need to add port 587 (SMTP with STARTTLS) to the OUTPUT rules.

Detailed instructions for testing email delivery and modifying the firewall script are provided in [Advanced Security - Section 7.3.1](ADVANCED_SECURITY.md#731-testing-and-enabling-email-delivery).

By default, port 587 is **not** included in the firewall rules to maintain the principle of least privilege. Only add this port if you need email notification functionality.

---

**Script Design Decisions:**

1. **Bash script vs manual commands:**
   - **Repeatable**: Can reapply after changes
   - **Documented**: Comments explain each rule
   - **Version controlled**: Can track changes over time
   - **Testable**: Can modify and test without affecting production

2. **Flush before apply:**
   - Ensures clean state
   - Prevents rule conflicts
   - Makes script idempotent (can run multiple times safely)

3. **Default DROP policy:**
   - More secure than ACCEPT (whitelist vs blacklist)
   - Forces explicit permission for each service
   - Easier to audit (only allowed services have rules)

4. **Order matters:**
   - Loopback first (most fundamental)
   - ESTABLISHED/RELATED early (performance - most traffic matches here)
   - Specific rules before generic rules
   - Logging at end (only logs what didn't match other rules)

##### Understanding Rate Limiting

**What "connection" means in iptables:**
- Rate limiting applies to **NEW TCP connections** (SYN packets)
- NOT individual MQTT messages or packets within an established connection
- Once connected, Shelly devices maintain persistent connections

**Connection behavior:**
- **Normal operation**: Shellies connect once and stay connected (0 new connections/min)
- **New connections occur only when**: Device boot, network interruption, power cycle, reconnection
- **Worst case scenario**: Power outage recovery - all 1000 devices reconnect simultaneously

**Rate limit configured in script:**
- **Current**: 60/min (would take ~17 minutes for 1000 devices to reconnect)
- **Upgrade**: 500/min with burst of 100
    - **Burst**: First 100 connections accepted immediately (handles initial rush)
    - **Sustained**: After burst, 500 connections/min (remaining 900 devices connect in ~2 minutes)
    - **Total recovery time**: ~2-3 minutes for all 1000 devices after mass power outage

#### Step 2.3: Make Script Executable

```bash
sudo chmod +x /usr/local/bin/mqtt-bastion-firewall.sh
```

**Why `/usr/local/bin`?**
- `/usr/local/bin`: For locally-installed scripts (sysadmin-created)
- `/usr/bin`: For package-managed binaries (apt-installed)
- `/bin`: For essential system binaries
- Convention keeps custom scripts separate from system-managed files

**Why `chmod +x`?**
- Makes file executable
- Without this, you'd need to run `bash /path/to/script.sh` every time
- With this, can run `/path/to/script.sh` directly

#### Step 2.4: Edit Configuration Variables

**CRITICAL**: Customize the script for your network.

```bash
sudo nano /usr/local/bin/mqtt-bastion-firewall.sh
```

**Find and modify these lines:**
```bash
LOCAL_SUBNET="192.168.1.0/24"  # Change to YOUR network subnet
PI_INTERFACE="eth0"            # Change to wlan0 if using WiFi
```

**How to determine your values:**
- Use output from Phase 1, Step 1.2
- For subnet: Use the network line from `ip route show`
- For interface: Use the interface with your IP from `ip addr show`

**Common subnet masks:**
- `/24` = 255.255.255.0 (most home networks)
- `/16` = 255.255.0.0 (larger networks)
- `/8` = 255.0.0.0 (very large networks)

Save with `Ctrl+O`, exit with `Ctrl+X`.

### Step 2.5: Backup Current Rules

Before making any changes, save your current working configuration:

```bash
# Save current rules with timestamp
sudo iptables-save > ~/iptables-backup-$(date +%Y%m%d-%H%M%S).txt

# Verify backup was created
ls -lh ~/iptables-backup-*.txt
```

**Why:** If something goes wrong, you can restore with:

```bash
sudo iptables-restore < ~/iptables-backup-YYYYMMDD-HHMMSS.txt
```

#### Step 2.6: Open a second terminal window

Keep this terminal window open for the rest of the tutorial just in case something goes wrong and you need to recover backup rules or you need to troubleshoot.

#### Step 2.7: Apply Firewall Rules

```bash
sudo /usr/local/bin/mqtt-bastion-firewall.sh
```

**Expected output:**
```
=========================================
MQTT Bastion Firewall Configuration
=========================================
Local Subnet: 192.168.1.0/24
Interface: eth0

[1/7] Flushing existing rules...
[2/7] Setting default policies to DROP...
[3/7] Allowing loopback traffic...
[4/7] Allowing established/related connections...
[5/7] Configuring inbound rules...
  - Allowing SSH (22) from local network (192.168.1.0/24)...
  - Allowing MQTT (1883) from anywhere (rate limited)...
  - Allowing ping (ICMP) from local network...
[6/7] Configuring outbound rules (network isolation)...
  - Blocking outbound to 10.0.0.0/8 (Class A private)...
  - Blocking outbound to 172.16.0.0/12 (Class B private)...
  - Blocking outbound to 192.168.0.0/16 (Class C private)...
  - Allowing outbound DNS (53) to Internet...
  - Allowing outbound NTP (123) for time sync...
  - Allowing outbound HTTP (80) and HTTPS (443)...
[7/7] Setting up logging for dropped packets...

=========================================
Firewall rules applied successfully!
=========================================
```

**If you see errors:**
- `iptables: command not found`: Install iptables (`sudo apt-get install iptables`)
- `Permission denied`: Run with `sudo`
- `Bad argument`: Check syntax in script (typo in IP address?)

**Verify rules were applied:**
```bash
sudo iptables -L -v -n
```

You should see three chains (INPUT, OUTPUT, FORWARD) with your rules listed.

#### Step 2.8: Save Rules to Persist Across Reboots

```bash
sudo netfilter-persistent save
```

**What this does:**
- Saves current iptables rules to `/etc/iptables/rules.v4`
- These rules will automatically load on boot
- `netfilter-persistent` is a systemd service that loads the rules

**Alternative manual method:**
```bash
sudo iptables-save | sudo tee /etc/iptables/rules.v4 > /dev/null
```

**Verify rules were saved:**
```bash
sudo cat /etc/iptables/rules.v4 | head -20
```

Should show iptables rules in a special format.

**Why persistence is critical:**
- iptables rules are stored in kernel memory (RAM)
- Reboot clears all rules
- Without persistence, your firewall disappears on reboot!

#### Step 2.9: Configure Automatic Application on Boot

While `iptables-persistent` handles loading saved rules, we'll also create a systemd service for our script. This provides:
- Explicit control over rule application
- Easy reapplication after changes
- Integration with systemd status monitoring

```bash
sudo tee /etc/systemd/system/mqtt-bastion-firewall.service > /dev/null << 'EOF'
[Unit]
Description=MQTT Bastion Firewall Rules
Before=network-online.target
Wants=network-online.target
After=systemd-sysctl.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/mqtt-bastion-firewall.sh
RemainAfterExit=yes
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF
```

**Systemd service explanation:**

- **[Unit] section:**
  - `Description`: Human-readable name shown in logs
  - `Before=network-online.target`: Run before network is "online"
  - `Wants=network-online.target`: Requires network to be configured
  - `After=systemd-sysctl.service`: Run after kernel parameters loaded

- **[Service] section:**
  - `Type=oneshot`: Service runs once and exits (not a daemon)
  - `ExecStart`: Command to run
  - `RemainAfterExit=yes`: Consider service active after it exits
  - `StandardOutput/Error=journal`: Send output to systemd journal

- **[Install] section:**
  - `WantedBy=multi-user.target`: Start when system reaches multi-user mode (normal boot)

**Enable the service:**

```bash
sudo systemctl daemon-reload          # Reload systemd to recognize new service
sudo systemctl enable mqtt-bastion-firewall.service  # Enable auto-start on boot
```

**Why `daemon-reload`?**
- systemd caches service definitions
- After creating/modifying service files, must reload
- Without this, systemd won't see your new service

**Test the service:**
```bash
sudo systemctl start mqtt-bastion-firewall.service
sudo systemctl status mqtt-bastion-firewall.service
```

Expected output:
```
● mqtt-bastion-firewall.service - MQTT Bastion Firewall Rules
     Loaded: loaded (/etc/systemd/system/mqtt-bastion-firewall.service; enabled)
     Active: active (exited) since [timestamp]
```

---

## What's Next

Congratulations! You have successfully configured the firewall to isolate the Raspberry Pi from the local network while maintaining Internet access and controlled inbound services.

**Next Step**: Proceed to [Phase 3: SSH Hardening](SSH_HARDENING) to secure SSH access with key-based authentication, disable password login, and implement additional security measures.

---

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE)** | **[← Previous: Network Discovery](NETWORK_DISCOVERY)** | **[Next: SSH Hardening →](SSH_HARDENING)**
