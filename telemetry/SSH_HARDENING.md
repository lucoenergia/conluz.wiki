# SSH Hardening and Security

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: Firewall Setup](FIREWALL_SETUP.md)** | **[Next: Router Port Forwarding →](ROUTER_PORT_FORWARDING.md)**

---

## Phase 3: SSH Hardening

This document covers Phase 3 of the MQTT Bastion setup: securing SSH access with key-based authentication, hardened configuration, and automated intrusion prevention using fail2ban.

### Objective

Secure SSH access to prevent unauthorized access and brute-force attacks.

### Why SSH Hardening Matters

SSH is your only management interface to the Pi. If compromised:
- Attacker gains shell access
- Can modify firewall rules
- Can access MQTT credentials
- Can use Pi as pivot point for attacks

**Common SSH attack vectors:**
1. **Brute-force**: Try many passwords
2. **Credential stuffing**: Use leaked credentials from other breaches
3. **SSH vulnerabilities**: Exploit bugs in SSH daemon
4. **Weak passwords**: Dictionary attacks
5. **Default credentials**: pi/raspberry, root/root, etc.

**Our defenses:**
1. Key-based authentication (no passwords)
2. fail2ban (blocks brute-force attempts)
3. Limited user access
4. Modern crypto algorithms only
5. Local network access only (firewall)

### Implementation

#### Step 3.1: Configure SSH for Key-Based Authentication

**What are SSH keys?**

SSH keys use public-key cryptography:
- **Private key**: Secret, stays on your computer, never shared
- **Public key**: Not secret, copied to servers you want to access
- **Authentication**: Server challenges you with encrypted message only your private key can decrypt

**Why keys are better than passwords:**
- **Can't be brute-forced**: No password to guess
- **Not transmitted**: Password never sent over network
- **Unique per device**: Different key for laptop, desktop, phone
- **Revocable**: Remove public key from server to revoke access

**Generate SSH key on your local machine** (NOT on the Pi):

**Linux/Mac:**
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

**Interactive prompts:**
```
Enter file in which to save the key (/home/user/.ssh/id_ed25519): [Press Enter]
Enter passphrase (empty for no passphrase): [Enter strong passphrase]
Enter same passphrase again: [Repeat passphrase]
```

**Passphrase recommendation:**
- **Use a passphrase**: Protects private key if laptop stolen
- **Make it strong**: 12+ characters, memorable phrase
- **Store in password manager**: Bitwarden, 1Password, etc.

**Why ed25519?**
- Modern algorithm (2011)
- Faster than RSA
- Smaller keys (256-bit vs 2048-bit RSA)
- More secure per bit than RSA
- Alternative: `rsa -b 4096` (older but widely supported)

**Copy public key to Pi:**

**Method 1: ssh-copy-id (Linux/Mac)**
```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@<pi-ip-address>
```

#### Step 3.2: Harden SSH Configuration

Now that keys work, disable less secure authentication methods.

```bash
sudo nano /etc/ssh/sshd_config
```

**Find and modify these settings:**

```
# Disable password authentication (use keys only)
PasswordAuthentication no
# Why: Passwords can be brute-forced, keys cannot

# Enable public key authentication
PubkeyAuthentication yes
# Why: Explicitly enable key-based auth

# Disable root login
PermitRootLogin no
# Why: Root is a known username, target for attacks
#      Use sudo from regular user instead

# Limit users who can SSH
AllowUsers your_username
# Why: Even if someone gets credentials for another user, can't SSH
#      Replace 'your_username' with your actual username

# Disable empty passwords
PermitEmptyPasswords no
# Why: Belt-and-suspenders, should never have empty passwords anyway

# Disable X11 forwarding if not needed
X11Forwarding no
# Why: Reduces attack surface, X11 has security issues

# Set login grace time
LoginGraceTime 60
# Why: How long server waits for authentication
#      Shorter = less resources used by attackers trying multiple attempts

# Max authentication attempts
MaxAuthTries 3
# Why: After 3 failed attempts, connection closed
#      Slows down brute-force attacks

# Use modern key exchange algorithms only
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org
# Why: Only allow secure, modern algorithms
#      Prevents downgrade attacks

# Use modern ciphers only
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
# Why: Strong, authenticated encryption
#      AES-GCM and ChaCha20-Poly1305 provide encryption + authentication

# Use modern MACs (Message Authentication Codes)
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
# Why: Prevent message tampering
#      ETM (Encrypt-Then-MAC) variants more secure
```

**Optional but recommended:**

```
# Change SSH port (Security through obscurity)
# Port 2222
# Why: Bots scan port 22, changing port reduces automated attacks
#      But firewall must be updated to allow new port!
#      This is optional - most attacks from bots will be blocked by keys anyway
```

**Restart SSH to apply changes:**
```bash
sudo systemctl restart sshd
```

**CRITICAL: Test before closing current session!**

Open a **NEW** terminal/connection and try to SSH:
```bash
ssh -i ~/.ssh/id_ed25519 user@<pi-ip-address>
```

**If it fails:**
- Don't close your current SSH session!
- Check syntax in sshd_config
- View SSH logs: `sudo tail /var/log/auth.log`
- Revert changes: `sudo nano /etc/ssh/sshd_config`

**Common issues:**
- Typo in username for `AllowUsers`
- Public key not copied correctly
- Wrong permissions on `~/.ssh` or `authorized_keys`

#### Step 3.3: Install and Configure Fail2Ban

**What is fail2ban?**

fail2ban monitors log files for failed login attempts and automatically bans IP addresses that exceed the threshold.

**How it works:**
1. Reads `/var/log/auth.log` for failed SSH attempts
2. Counts failures per IP address
3. After threshold (e.g., 5 attempts), adds firewall rule to block IP
4. Ban lasts for configured time (e.g., 1 hour)
5. Automatically unbans after time expires

**Why fail2ban?**
- **Stops brute-force**: Attacker gets 5 tries, then blocked
- **Automatic**: No manual intervention needed
- **Lightweight**: Minimal resource usage
- **Reduces log spam**: Banned IPs stop trying, cleaner logs

**Install fail2ban:**
```bash
sudo apt-get install -y fail2ban
```

**Create local configuration:**

fail2ban uses two config files:
- `/etc/fail2ban/jail.conf`: Default config (don't modify)
- `/etc/fail2ban/jail.local`: Local overrides (your changes)

```bash
sudo tee /etc/fail2ban/jail.local > /dev/null << 'EOF'
[DEFAULT]
# How long to ban (seconds)
bantime = 3600
# Why: 1 hour ban (3600 seconds)
#      Long enough to frustrate attackers
#      Short enough to unban if you lock yourself out

# Time window for counting failures (seconds)
findtime = 600
# Why: 10 minutes (600 seconds)
#      If attacker tries 5 times in 10 minutes, ban them
#      Resets after 10 minutes if under threshold

# Number of failures before ban
maxretry = 5
# Why: 5 strikes and you're out
#      Allows typos but stops brute-force

[sshd]
enabled = true
# Why: Enable SSH jail (specific to SSH protection)

port = 22
# Why: Port to monitor (change if you changed SSH port)

logpath = /var/log/auth.log
# Why: Where SSH logs authentication attempts
EOF
```

**Start and enable fail2ban:**
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

**Verify fail2ban is running:**
```bash
sudo systemctl status fail2ban
```

Expected:
```
● fail2ban.service - Fail2Ban Service
     Active: active (running)
```

**Check SSH jail status:**
```bash
sudo fail2ban-client status sshd
```

Expected output:
```
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
|  |- Total failed: 0
|  `- File list: /var/log/auth.log
`- Actions
   |- Currently banned: 0
   |- Total banned: 0
   `- Banned IP list:
```

**Test fail2ban (optional):**

From another machine, intentionally fail SSH login 5 times:
```bash
ssh wronguser@<pi-ip>
# Try wrong password 5 times
```

Check if banned:
```bash
sudo fail2ban-client status sshd
```

Should show IP in "Banned IP list".

**Unban yourself:**
```bash
sudo fail2ban-client set sshd unbanip <your-ip>
```

#### Step 3.4: Create Mosquitto Filter for Fail2ban

This filter detects failed MQTT authentication attempts in Mosquitto logs:

```bash
sudo tee /etc/fail2ban/filter.d/mosquitto.conf > /dev/null << 'EOF'
[Definition]
# Match failed authentication attempts (rc=5 = not authorized)
failregex = ^.* Connection from .* \(ipv[46]\): .* \(rc=5\)$
            ^.* New connection from .* on port [0-9]+ refused: not authorised\.$
ignoreregex =
EOF
```

**What this filter catches:**
- `rc=5`: MQTT return code 5 = "Connection Refused: Not Authorized"
- Failed username/password attempts
- Unauthorized connection attempts

#### Step 3.5: Create Mosquitto Jail for Fail2ban

Configure the fail2ban jail for MQTT:

```bash
sudo tee /etc/fail2ban/jail.d/mosquitto.conf > /dev/null << 'EOF'
[mosquitto]
enabled   = true
port      = 1883
filter    = mosquitto
logpath   = /var/log/mosquitto/mosquitto.log
maxretry  = 3
findtime  = 600
bantime   = 3600
EOF
```

**Configuration explained:**
- `enabled = true`: Activate this jail
- `port = 1883`: Protect MQTT port
- `filter = mosquitto`: Use the filter we created above
- `logpath`: Where Mosquitto logs authentication attempts
- `maxretry = 3`: Ban after 3 failed attempts
- `findtime = 600`: Within 10 minutes (600 seconds)
- `bantime = 3600`: Ban for 1 hour (3600 seconds)

**Example:** If an IP fails authentication 3 times within 10 minutes, it's banned for 1 hour.

#### Step 3.6: Enable and Restart Fail2ban

```bash
# Enable fail2ban to start on boot
sudo systemctl enable fail2ban

# Restart fail2ban to apply new configuration
sudo systemctl restart fail2ban

# Verify fail2ban is running
sudo systemctl status fail2ban
```

#### Step 3.7: Verify Mosquitto Jail is Active

```bash
# Check if mosquitto jail is active
sudo fail2ban-client status mosquitto
```

**Expected output:**
```
Status for the jail: mosquitto
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /var/log/mosquitto/mosquitto.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
```

#### Step 3.8: Monitor Fail2ban Activity

**View fail2ban logs:**
```bash
sudo tail -f /var/log/fail2ban.log
```

**Check banned IPs:**
```bash
sudo fail2ban-client status mosquitto | grep "Banned IP list"
```

**Manually unban an IP** (if needed):
```bash
sudo fail2ban-client set mosquitto unbanip <IP-ADDRESS>
```

**Test fail2ban** (optional, from external device):
```bash
# Try to connect with wrong password 4 times
for i in {1..4}; do
  mosquitto_pub -h telemetry.lucoenergia.es -p 1883 \
    -t test -u testuser -P wrongpassword -m "test"
  sleep 2
done

# Check if your IP was banned
sudo fail2ban-client status mosquitto
```

**Expected:** After 3 failed attempts, the 4th connection should be refused at firewall level.

#### Step 3.9: Fail2ban Best Practices

**1. Adjust ban times for your threat model**

For more aggressive protection:
```bash
sudo nano /etc/fail2ban/jail.d/mosquitto.conf
```

Change:
- `maxretry = 2` (ban after 2 failed attempts)
- `findtime = 300` (within 5 minutes)
- `bantime = 7200` (ban for 2 hours)

**2. Whitelist trusted IPs** (optional)

If you have known good IPs (your office, specific Shellies):
```bash
sudo tee -a /etc/fail2ban/jail.d/mosquitto.conf > /dev/null << 'EOF'
ignoreip = 127.0.0.1/8 ::1
           192.168.1.0/24
           <trusted-public-ip>
EOF
```

**3. Monitor for attacks**

Set up email notifications (requires mail server):
```bash
sudo nano /etc/fail2ban/jail.local
```

Add:
```
[DEFAULT]
destemail = your-email@lucoenergia.es
sendername = Fail2ban-MQTT
action = %(action_mwl)s
```

**4. Regular log review**

Weekly check:
```bash
sudo grep "Ban" /var/log/fail2ban.log | tail -20
```

---

## What's Next

With SSH hardened and fail2ban protecting both SSH and MQTT, proceed to:

**[Phase 4: Router Port Forwarding →](ROUTER_PORT_FORWARDING.md)**

Configure your router to forward external MQTT connections to your Pi while maintaining security.

---

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: Firewall Setup](FIREWALL_SETUP.md)** | **[Next: Router Port Forwarding →](ROUTER_PORT_FORWARDING.md)**
