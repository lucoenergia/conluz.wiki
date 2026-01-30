# Security Monitoring and Logging

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: Router Port Forwarding](ROUTER_PORT_FORWARDING.md)** | **[Next: Testing and Verification →](TESTING_VERIFICATION.md)**

This document covers **Phase 5** of the MQTT Bastion setup: implementing comprehensive security monitoring and logging to detect and respond to security incidents.

## Table of Contents

- [Objective](#objective)
- [Why Monitoring Matters](#why-monitoring-matters)
- [Implementation](#implementation)
  - [Step 5.1: Configure Centralized Firewall Logging](#step-51-configure-centralized-firewall-logging)
  - [Step 5.2: Monitor Firewall Blocks in Real-Time](#step-52-monitor-firewall-blocks-in-real-time)
  - [Step 5.3: Monitor MQTT Connections](#step-53-monitor-mqtt-connections)
  - [Step 5.4: Set Up Log Rotation](#step-54-set-up-log-rotation)
  - [Step 5.5: Disk Usage Monitoring](#step-55-disk-usage-monitoring)
- [What's Next](#whats-next)

---

## Objective

Set up comprehensive logging to detect and respond to security incidents.

## Why Monitoring Matters

**Without logging:**
- Don't know if you're being attacked
- Can't troubleshoot connection issues
- No evidence for incident response

**With logging:**
- See blocked local network access attempts (proves isolation works)
- Detect brute-force SSH attempts (fail2ban in action)
- Monitor MQTT connections (who's connecting?)
- Troubleshoot connectivity issues
- Evidence for forensics if compromised

---

## Implementation

### Step 5.1: Configure Centralized Firewall Logging

**Why separate log file?**
- Firewall logs go to kernel log (`/var/log/kern.log`)
- Kernel log has all kernel messages (hardware, drivers, etc.)
- Hard to filter just firewall events
- Separate file easier to monitor and analyze

**Create log directory:**
```bash
sudo mkdir -p /var/log/firewall
sudo touch /var/log/firewall/blocked.log
```

**Configure rsyslog to separate firewall logs:**

rsyslog is the system logging daemon that routes log messages to files.

```bash
sudo tee /etc/rsyslog.d/10-firewall.conf > /dev/null << 'EOF'
# Firewall blocked connection logs
# Match log messages containing "BLOCKED-" prefix
:msg, contains, "BLOCKED-" /var/log/firewall/blocked.log

# Stop processing (don't also log to kern.log)
& stop
EOF
```

**Explanation:**
- `:msg, contains, "BLOCKED-"`: Match messages with our firewall prefix
- `/var/log/firewall/blocked.log`: Write matched messages here
- `& stop`: Don't process this message further (prevents duplication)

**Restart rsyslog:**
```bash
sudo systemctl restart rsyslog
```

**Verify configuration:**
```bash
# Try to access local network from Pi (will be blocked)
ping 192.168.1.1

# Check if blocked and logged
sudo tail /var/log/firewall/blocked.log
```

Should see entries like:
```
Jan 23 07:00:00 lucobotpi2 kernel: [12345.678] BLOCKED-LOCAL-192: IN= OUT=eth0 SRC=192.168.1.100 DST=192.168.1.1 PROTO=ICMP
```

### Step 5.2: Monitor Firewall Blocks in Real-Time

**Real-time monitoring commands:**

```bash
# Watch firewall blocks (new terminal, leave running)
sudo tail -f /var/log/firewall/blocked.log

# Or filter kernel log
sudo tail -f /var/log/kern.log | grep BLOCKED

# Count blocks by destination IP
sudo grep "BLOCKED-LOCAL" /var/log/firewall/blocked.log | \
    awk '{print $11}' | sort | uniq -c | sort -rn
```

**What to look for:**
- **High volume**: Misconfigured application trying to reach local network
- **Specific IPs**: Identify which local devices Pi is trying to reach
- **Time patterns**: Scheduled jobs causing blocks

**Examples of expected blocks:**

1. **If Pi runs DNS to router**: Will see blocks to 192.168.1.1:53
   - Fix: Change DNS to 8.8.8.8 (public DNS)

2. **If you run 'ping 192.168.1.1'**: Will see ICMP blocks
   - Expected: Proves isolation working

3. **If you 'curl http://192.168.1.50'**: Will see blocks to 192.168.1.50:80
   - Expected: Proves web access blocked

### Step 5.3: Monitor MQTT Connections

**Real-time MQTT monitoring:**

```bash
# Watch all Mosquitto activity
sudo tail -f /var/log/mosquitto/mosquitto.log

# Filter just new connections
sudo tail -f /var/log/mosquitto/mosquitto.log | grep "New connection"

# Filter authentication failures
sudo tail -f /var/log/mosquitto/mosquitto.log | grep "not authorised"
```

**Analyze connection patterns:**

```bash
# Count connections by IP address
sudo grep "New connection" /var/log/mosquitto/mosquitto.log | \
    awk '{print $6}' | sort | uniq -c | sort -rn

# Example output:
#  145 127.0.0.1       # Local connections (Pi itself)
#   42 192.168.1.50    # Local device (probably Telegraf)
#   12 203.0.113.45    # Internet device
#    3 198.51.100.123  # Another Internet device
```

**What to investigate:**
- **Unknown IPs connecting**: Who is this?
- **High connection count from single IP**: Possible attack or misconfigured client
- **Geographic patterns**: Unexpected countries (use IP geolocation)
- **Failed authentications**: Someone trying wrong passwords

**Check for failed authentication attempts:**

```bash
sudo grep "not authorised" /var/log/mosquitto/mosquitto.log
```

Example:
```
2026-01-23 10:15:32: Client auto-ABC disconnected: Not authorized
```

**What it means**: Someone tried to connect with wrong username/password, or tried to access topic they don't have permission for (ACL).

### Step 5.4: Set Up Log Rotation

**Why log rotation?**
- Logs grow indefinitely
- Can fill disk (Raspberry Pi has limited storage)
- Old logs rarely needed
- Solution: Keep recent logs, compress old, delete ancient

**Configure rotation for firewall logs:**

```bash
sudo tee /etc/logrotate.d/firewall-blocked > /dev/null << 'EOF'
/var/log/firewall/blocked.log {
    daily           # Rotate every day
    rotate 7        # Keep 7 days of logs
    compress        # Compress old logs with gzip
    delaycompress   # Don't compress most recent old log (might still be written to)
    missingok       # Don't error if log file missing
    notifempty      # Don't rotate if log is empty
    create 0640 root adm  # Create new file with these permissions
}
EOF
```

**Rotation schedule:**
- Day 0: blocked.log (active)
- Day 1: blocked.log.1 (yesterday, not compressed)
- Day 2: blocked.log.2.gz (compressed)
- Day 3: blocked.log.3.gz
- ...
- Day 7: blocked.log.7.gz
- Day 8: Deleted

**Mosquitto log rotation (already configured):**

Mosquitto package includes rotation config at `/etc/logrotate.d/mosquitto`:
```
/var/log/mosquitto/*.log {
    weekly
    rotate 4
    ...
}
```

**Test log rotation manually:**
```bash
sudo logrotate -f /etc/logrotate.d/firewall-blocked
ls -lh /var/log/firewall/
```

Should show `blocked.log` and possibly `blocked.log.1`.

### Step 5.5: Disk Usage Monitoring

**Check current log disk usage:**

```bash
du -sh /var/log/
du -sh /var/log/mosquitto/
du -sh /var/log/firewall/
```

**Set up disk usage alert (optional):**

```bash
sudo tee /usr/local/bin/disk-usage-alert.sh > /dev/null << 'EOF'
#!/bin/bash
USAGE=$(df / | tail -1 | awk '{print $5}' | sed 's/%//')
if [ $USAGE -gt 80 ]; then
    echo "WARNING: Disk usage at ${USAGE}%" | \
        logger -t disk-alert
fi
EOF

sudo chmod +x /usr/local/bin/disk-usage-alert.sh

# Run daily via cron
(crontab -l 2>/dev/null; echo "0 8 * * * /usr/local/bin/disk-usage-alert.sh") | crontab -
```

---

## What's Next

Once you have monitoring and logging configured, proceed to **Phase 6: Testing & Verification** to validate your complete MQTT Bastion setup.

**Next steps:**
- [Testing and Verification](TESTING_VERIFICATION.md) - Validate the complete setup with comprehensive tests
- [Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md) - Return to the overview

---

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: Router Port Forwarding](ROUTER_PORT_FORWARDING.md)** | **[Next: Testing and Verification →](TESTING_VERIFICATION.md)**
