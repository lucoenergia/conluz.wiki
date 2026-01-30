# Advanced Security Enhancements

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: Testing and Verification](TESTING_VERIFICATION.md)**

## Overview

This document covers **Phase 7: Additional Security Recommendations** of the MQTT Bastion setup. These are optional but highly recommended security enhancements that go beyond the baseline configuration to harden your system for production use.

**Note**: These enhancements are optional. The baseline configuration from previous phases provides adequate security for many use cases. Implement these based on your specific security requirements and risk tolerance.

---

## Objective

Enhance security beyond baseline configuration for production use.

---

## Priority Recommendations

### 7.1: Enable TLS/SSL for MQTT (CRITICAL - Highly Recommended)

**Current risk**: Your MQTT traffic is **unencrypted**.

**What this means:**
- Passwords sent in clear text
- Messages (power readings) readable by anyone
- Vulnerable to man-in-the-middle attacks
- ISP can see traffic
- Anyone on network path can intercept

**Solution**: MQTT over TLS (port 8883)

**Why TLS?**
- **Encryption**: Messages encrypted in transit
- **Authentication**: Verify server identity (prevent MITM)
- **Integrity**: Detect message tampering

#### Implementation with Let's Encrypt

**Prerequisites:**
- Domain name pointing to your public IP
- Port 80 temporarily forwarded (for certificate validation)

**Step 1: Install Certbot**
```bash
sudo apt-get install -y certbot
```

**Step 2: Forward port 80 temporarily**
- Configure router to forward port 80 to Pi (192.168.1.100)
- Only needed during certificate acquisition

**Step 3: Obtain certificate**
```bash
sudo certbot certonly \
    --standalone \
    -d mqtt.yourdomain.com \
    --agree-tos \
    -m your@email.com
```

**What happens:**
1. Certbot starts web server on port 80
2. Contacts Let's Encrypt servers
3. Let's Encrypt connects to your port 80 (validates domain ownership)
4. Certificate issued
5. Saved to `/etc/letsencrypt/live/mqtt.yourdomain.com/`

**Step 4: Configure Mosquitto for TLS**
```bash
sudo nano /etc/mosquitto/conf.d/default.conf
```

**Add TLS listener (keep plain listener for local use):**
```
# Existing plain listener (local only)
listener 1883 127.0.0.1
allow_anonymous false
password_file /etc/mosquitto/passwd
acl_file /etc/mosquitto/acl

# NEW: TLS listener (Internet)
listener 8883
allow_anonymous false
password_file /etc/mosquitto/passwd
acl_file /etc/mosquitto/acl
cafile /etc/letsencrypt/live/mqtt.yourdomain.com/chain.pem
certfile /etc/letsencrypt/live/mqtt.yourdomain.com/cert.pem
keyfile /etc/letsencrypt/live/mqtt.yourdomain.com/privkey.pem
require_certificate false
```

**Explanation:**
- `listener 1883 127.0.0.1`: Only accept plain MQTT from localhost
- `listener 8883`: TLS MQTT on port 8883 (all interfaces)
- `cafile`: Certificate Authority chain
- `certfile`: Server certificate
- `keyfile`: Private key
- `require_certificate false`: Clients don't need certificates (just server does)

**Step 5: Give Mosquitto access to certificates**
```bash
sudo usermod -aG ssl-cert mosquitto
sudo chmod 755 /etc/letsencrypt/live
sudo chmod 755 /etc/letsencrypt/archive
```

**Step 6: Update firewall for port 8883**
```bash
sudo nano /usr/local/bin/mqtt-bastion-firewall.sh
```

Add after existing MQTT rule:
```bash
# Allow MQTT over TLS (port 8883) from anywhere
echo "  - Allowing MQTTS (8883) from anywhere (rate limited)..."
iptables -A INPUT -p tcp --dport 8883 -m conntrack --ctstate NEW -m limit --limit 60/min -j ACCEPT
```

**Apply firewall:**
```bash
sudo /usr/local/bin/mqtt-bastion-firewall.sh
sudo netfilter-persistent save
```

**Step 7: Update router port forwarding**
- Add new rule: External 8883 → Internal 8883 (Pi)
- Optionally remove port 1883 forwarding (force TLS)

**Step 8: Restart Mosquitto**
```bash
sudo systemctl restart mosquitto
```

**Verify:**
```bash
sudo netstat -tlnp | grep mosquitto
```

Should show:
```
tcp  127.0.0.1:1883    0.0.0.0:*    LISTEN    <pid>/mosquitto
tcp  0.0.0.0:8883      0.0.0.0:*    LISTEN    <pid>/mosquitto
```

**Step 9: Test TLS connection**
```bash
mosquitto_pub \
    -h mqtt.yourdomain.com \
    -p 8883 \
    --capath /etc/ssl/certs \
    -t "test/tls" \
    -u shelly \
    -P <password> \
    -m "Encrypted message" \
    -d
```

**Expected**: Connection succeeds, debug shows TLS handshake

#### Certificate Renewal

Let's Encrypt certificates expire after 90 days.

```bash
# Test renewal
sudo certbot renew --dry-run

# Auto-renew (systemd timer already installed by certbot)
sudo systemctl status certbot.timer
```

Certbot automatically renews certificates before expiration.

**After renewal, reload Mosquitto:**
```bash
sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-mosquitto.sh > /dev/null << 'EOF'
#!/bin/bash
systemctl reload mosquitto
EOF

sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-mosquitto.sh
```

---

### 7.2: Implement Connection Rate Limiting (Already Configured)

**Why rate limiting?**
- Prevents DoS (Denial of Service) attacks
- Limits damage from compromised credentials
- Reduces log spam

**Already implemented in firewall:**
```bash
iptables -A INPUT -p tcp --dport 1883 -m conntrack --ctstate NEW -m limit --limit 60/min -j ACCEPT
```

**What this does:**
- Allows 60 new connections per minute (average 1/second)
- After limit exceeded, additional connections dropped
- Legitimate clients will retry (exponential backoff)
- Attackers give up

#### Tuning Rate Limits

**For production (more restrictive):**
```bash
--limit 30/min --limit-burst 10
```
- 30 connections/minute average
- Burst of 10 rapid connections allowed (then throttle)

**For development (more lenient):**
```bash
--limit 120/min --limit-burst 30
```

**Per-IP rate limiting (advanced):**

Requires xtables-addons or nftables (complex, beyond scope).

Alternative: Mosquitto plugin for connection throttling.

---

### 7.3: Set Up Monitoring Alerts

**Why alerts?**
- Proactive notification of issues
- Faster incident response
- Detect attacks in progress

#### Email Alerts for Firewall Blocks

**Install mail utilities:**
```bash
sudo apt-get install -y mailutils ssmtp
```

**Configure SSMTP (for Gmail):**
```bash
sudo nano /etc/ssmtp/ssmtp.conf
```

```
root=your-email@gmail.com
mailhub=smtp.gmail.com:587
hostname=lucobotpi2
AuthUser=your-email@gmail.com
AuthPass=your-app-password
UseSTARTTLS=YES
```

**Note**: Use Gmail App Password (not regular password).
- Enable 2FA on Gmail
- Generate App Password: https://myaccount.google.com/apppasswords

**Create alert script:**
```bash
sudo tee /usr/local/bin/firewall-alert.sh > /dev/null << 'EOF'
#!/bin/bash
LOG_FILE="/var/log/firewall/blocked.log"
THRESHOLD=100
EMAIL="your-email@gmail.com"

# Count blocked attempts in last 24 hours
BLOCKED_COUNT=$(grep "BLOCKED-LOCAL" "$LOG_FILE" | \
    grep "$(date +%Y-%m-%d)" | wc -l)

if [ $BLOCKED_COUNT -gt $THRESHOLD ]; then
    echo "WARNING: $BLOCKED_COUNT blocked local network access attempts detected on $(date)" | \
        mail -s "Pi Firewall Alert - High Block Rate" "$EMAIL"
fi
EOF

sudo chmod +x /usr/local/bin/firewall-alert.sh
```

**Schedule daily check:**
```bash
(crontab -l 2>/dev/null; echo "0 9 * * * /usr/local/bin/firewall-alert.sh") | crontab -
```

Runs daily at 9:00 AM.

**Test alert:**
```bash
sudo /usr/local/bin/firewall-alert.sh
```

#### More Alert Ideas

1. **SSH brute-force alerts** (fail2ban already does this)
2. **Disk usage alerts** (see Phase 5.5)
3. **MQTT connection spike alerts**
4. **Certificate expiration warnings** (certbot handles)

---

### 7.4: Keep System Updated

**Why updates matter:**
- Security vulnerabilities fixed
- Bug fixes
- Performance improvements

**Manual updates:**
```bash
sudo apt-get update
sudo apt-get upgrade
```

#### Automatic Security Updates

```bash
sudo apt-get install -y unattended-upgrades
```

**Configure:**
```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

Select **Yes** to enable.

**What it does:**
- Checks for updates daily
- Automatically installs security updates
- Leaves other updates for manual approval
- Configurable via `/etc/apt/apt.conf.d/50unattended-upgrades`

**Email notifications:**
```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Find and uncomment:
```
Unattended-Upgrade::Mail "your-email@example.com";
Unattended-Upgrade::MailReport "only-on-error";
```

**Reboot after kernel updates (optional):**
```
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "03:00";
```

Reboots at 3 AM if kernel updated.

---

### 7.5: Consider VPN Alternative

**Why VPN might be better:**

**Current approach (Port Forwarding):**
- ❌ Exposes MQTT to entire Internet
- ❌ Reliant on strong passwords
- ❌ Visible to port scanners
- ✅ Simple to set up
- ✅ No client software needed

**VPN approach:**
- ✅ Only VPN port exposed to Internet
- ✅ Strong cryptography (WireGuard, OpenVPN)
- ✅ Can access other local services through tunnel
- ✅ Hides services from port scanners
- ❌ Clients need VPN configuration
- ❌ Slightly more complex setup

#### Recommended VPN Solutions

**1. Tailscale (easiest):**
- Managed mesh VPN
- No port forwarding needed
- Free tier available
- Auto-updates
- Setup: https://tailscale.com/download/linux
- **See also**: [MQTT Bastion Tailscale Integration Guide](MQTT_BASTION_TAILSCALE_INTEGRATION.md)

**2. WireGuard (best performance):**
- Modern, fast protocol
- Built into Linux kernel
- Low overhead
- Requires port forwarding (UDP 51820)

**3. OpenVPN (most compatible):**
- Industry standard
- Works on all platforms
- More complex than WireGuard
- Higher overhead

**If you go VPN route:**
- Don't need port forwarding for MQTT
- Firewall rules stay same (isolation still needed)
- Access MQTT via VPN IP (e.g., 100.64.0.1 for Tailscale)

---

## Completion

You have now reviewed all optional security enhancements for your MQTT Bastion setup. Based on your security requirements and risk tolerance, implement the measures that best fit your use case.

**Recommended priority order:**
1. **TLS/SSL for MQTT** (Section 7.1) - Most critical for production
2. **Automatic updates** (Section 7.4) - Low effort, high value
3. **Monitoring alerts** (Section 7.3) - Proactive security
4. **VPN alternative** (Section 7.5) - Best long-term solution
5. **Rate limiting tuning** (Section 7.2) - Already configured, tune as needed

---

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: Testing and Verification](TESTING_VERIFICATION.md)**
