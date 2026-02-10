# Advanced Security Enhancements

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE)** | **[← Previous: Testing and Verification](TESTING_VERIFICATION)**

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
- Copy the 16-character password (format: xxxx xxxx xxxx xxxx)
   - Important: Remove spaces when adding to config (use: xxxxxxxxxxxxxxxx)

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

#### 7.3.1: Testing and Enabling Email Delivery

The email configuration above will not work immediately because the firewall currently blocks outbound traffic to port 587 (SMTP with STARTTLS), which Gmail requires for sending email. This section will guide you through testing the email setup, modifying the firewall to allow port 587, and verifying that email delivery works correctly.

**Why port 587 is blocked:**

By default, the firewall configuration in [FIREWALL_SETUP.md](FIREWALL_SETUP) only allows outbound connections to essential ports (DNS, NTP, HTTP, HTTPS). Port 587 is not included in this list to maintain the principle of least privilege. If you don't plan to use email alerts, leaving port 587 blocked is more secure.

**Security consideration:**

Opening port 587 allows the Pi to connect to any SMTP server on the Internet. This is necessary for email functionality but does create an additional outbound channel. For most use cases, the security trade-off is acceptable given the monitoring benefits of email alerts.

##### Step 1: Test Current Configuration (Expected to Fail)

First, let's verify that email delivery is currently blocked by the firewall. This test is expected to fail, which demonstrates the problem we need to fix.

```bash
# Send a test email
echo "Test message from MQTT Bastion" | mail -s "Firewall Test - Should Fail" your-email@gmail.com

# Monitor system mail log for errors (press Ctrl+C to stop)
sudo tail -f /var/log/mail.log
```

**What to look for in the log:**

You should see connection timeout errors or messages indicating that SSMTP cannot connect to smtp.gmail.com:587. Common error messages include:
- `Connection timed out`
- `Cannot open smtp.gmail.com:587`
- `send-mail: Cannot open smtp.gmail.com:587`

**Check firewall blocks:**

```bash
# Check kernel log for blocked packets
sudo journalctl -k | grep "BLOCKED-OUTPUT" | tail -20

# Or check the firewall log file
sudo tail -20 /var/log/kern.log | grep "BLOCKED"
```

You should see log entries showing that outbound traffic to port 587 was blocked by the firewall.

**Why this test is important:**

This demonstrates that the email configuration itself may be correct, but the firewall is preventing the connection. Without this test, you might waste time troubleshooting SSMTP configuration when the actual problem is the firewall.

##### Step 2: Temporarily Allow Port 587

Now we'll add a temporary firewall rule to allow outbound connections to port 587. This rule will be lost on reboot, which is intentional—we want to test that email works before making permanent changes.

```bash
# Add temporary rule to allow outbound SMTP with STARTTLS
sudo iptables -A OUTPUT -p tcp --dport 587 -m conntrack --ctstate NEW -j ACCEPT

# Verify the rule was added
sudo iptables -L OUTPUT -n -v | grep 587
```

**Expected output:**

You should see a line in the OUTPUT chain showing the rule that allows TCP connections to port 587.

**Important notes:**

- This rule is **temporary** and will be lost when the Pi reboots
- This is intentional—we want to test email delivery before making permanent changes
- Do not save these rules with `netfilter-persistent save` yet

##### Step 3: Test Email Delivery Again

With the temporary firewall rule in place, test email delivery again.

```bash
# Send another test email
echo "Test message after firewall change. If you receive this, port 587 is working." | \
    mail -s "Firewall Test - Should Succeed" your-email@gmail.com

# Monitor mail log for success (press Ctrl+C to stop)
sudo tail -f /var/log/mail.log
```

**What to look for:**

If successful, you should see log entries indicating the email was sent:
- `ssmtp[XXXX]: Creating SSL connection to host`
- `ssmtp[XXXX]: SSL connection using...`
- `ssmtp[XXXX]: Sent mail for...`

**Check your email inbox:**

- Check your Gmail inbox for the test email
- Check your spam folder if you don't see it (first emails often go to spam)
- The email may take 1-2 minutes to arrive

**If email still fails:**

If you're still not receiving email, the issue is likely with your SSMTP or Gmail configuration, not the firewall. Common issues:

1. **Gmail App Password**: You must use an App Password, not your regular Gmail password
   - Go to https://myaccount.google.com/apppasswords
   - Generate a new App Password
   - Update `AuthPass` in `/etc/ssmtp/ssmtp.conf` with the App Password

2. **2FA Required**: Gmail requires 2-Factor Authentication to be enabled before you can create App Passwords

3. **SSMTP Configuration Syntax**: Verify `/etc/ssmtp/ssmtp.conf` has correct syntax:
   ```bash
   sudo cat /etc/ssmtp/ssmtp.conf
   ```
   Ensure there are no extra spaces, correct port (587), and `UseSTARTTLS=YES`

4. **Test SMTP Connection**: Verify network connectivity to Gmail's SMTP server:
   ```bash
   telnet smtp.gmail.com 587
   ```
   If this connects successfully (you'll see a response from the server), the firewall rule is working

##### Step 4: Make Firewall Change Permanent

Once you've confirmed that email delivery works with the temporary rule, it's time to make the change permanent by editing the firewall script.

```bash
# Edit the firewall script
sudo nano /usr/local/bin/mqtt-bastion-firewall.sh
```

**Find this section** (around line 222, after the HTTPS rule):

```bash
echo "  - Allowing outbound HTTP (80) and HTTPS (443)..."
iptables -A OUTPUT -p tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT
iptables -A OUTPUT -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT
```

**Add these lines immediately after** the HTTPS rule:

```bash
# Allow Outbound SMTP with STARTTLS (Port 587) - For email alerts
# Only needed if using email notifications (see ADVANCED_SECURITY.md Section 7.3)
# Security note: This allows outbound connections to any SMTP server on port 587
# For additional security, you can restrict to specific Gmail servers (advanced)
echo "  - Allowing outbound SMTP with STARTTLS (587) for email alerts..."
iptables -A OUTPUT -p tcp --dport 587 -m conntrack --ctstate NEW -j ACCEPT
```

**The complete section should now look like this:**

```bash
echo "  - Allowing outbound HTTP (80) and HTTPS (443)..."
iptables -A OUTPUT -p tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT
iptables -A OUTPUT -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT

# Allow Outbound SMTP with STARTTLS (Port 587) - For email alerts
# Only needed if using email notifications (see ADVANCED_SECURITY.md Section 7.3)
# Security note: This allows outbound connections to any SMTP server on port 587
# For additional security, you can restrict to specific Gmail servers (advanced)
echo "  - Allowing outbound SMTP with STARTTLS (587) for email alerts..."
iptables -A OUTPUT -p tcp --dport 587 -m conntrack --ctstate NEW -j ACCEPT
```

**Save and exit:**
- Press `Ctrl+O` to save
- Press `Enter` to confirm filename
- Press `Ctrl+X` to exit nano

**What this does:**

- Adds port 587 to the permanent firewall configuration
- The rule will be applied every time the firewall script runs
- Includes comments explaining why this rule exists and referencing this documentation

**Advanced option - Restrict to Gmail servers:**

For additional security, you can restrict outbound SMTP connections to only Gmail's servers. Replace the rule above with:

```bash
# Allow outbound SMTP only to Gmail servers
iptables -A OUTPUT -p tcp -d 142.250.0.0/15 --dport 587 -m conntrack --ctstate NEW -j ACCEPT
iptables -A OUTPUT -p tcp -d 172.217.0.0/16 --dport 587 -m conntrack --ctstate NEW -j ACCEPT
```

Note: Gmail's IP ranges may change over time, so the simpler approach (allow all port 587) is more maintainable.

##### Step 5: Apply Permanent Rules

Now reapply the firewall script to load the updated rules.

```bash
# Reapply the firewall script
sudo /usr/local/bin/mqtt-bastion-firewall.sh

# Save rules to persist across reboots
sudo netfilter-persistent save

# Verify the rule is present
sudo iptables -L OUTPUT -n -v | grep 587
```

**Expected output:**

The script should run successfully and you should see output indicating that port 587 is now allowed. The `iptables -L` command should show the rule in the OUTPUT chain.

**What this does:**

1. The firewall script clears all existing rules and reapplies them from scratch
2. This includes your new port 587 rule
3. `netfilter-persistent save` writes the rules to `/etc/iptables/rules.v4`
4. These rules will now automatically load on every boot

##### Step 6: Final Verification

The final test is to verify that the firewall rule persists across a reboot.

```bash
# Reboot the Pi to test persistence
sudo reboot
```

**After the Pi reboots**, log back in via SSH and verify:

```bash
# Verify firewall rule survived the reboot
sudo iptables -L OUTPUT -n -v | grep 587

# Send final test email
echo "Final test after reboot. If you receive this, the permanent firewall rule is working correctly." | \
    mail -s "Final Firewall Test" your-email@gmail.com

# Check mail log
sudo tail -20 /var/log/mail.log
```

**Success indicators:**

- The iptables rule for port 587 is present after reboot
- The test email is sent successfully
- You receive the email in your Gmail inbox

**If the rule is missing after reboot:**

1. Verify you ran `netfilter-persistent save` in Step 5
2. Check that the systemd service is enabled:
   ```bash
   sudo systemctl status mqtt-bastion-firewall.service
   ```
3. Manually save rules again:
   ```bash
   sudo netfilter-persistent save
   ```

##### Troubleshooting Email Delivery Issues

If you're still having problems with email delivery after following all the steps above, here are common issues and solutions:

**1. Gmail App Password Issues**

**Symptom**: Authentication failures in mail log

**Solution**:
- You **must** use a Gmail App Password, not your regular password
- Go to https://myaccount.google.com/apppasswords
- You must have 2-Factor Authentication enabled first
- Generate a 16-character App Password
- Update `/etc/ssmtp/ssmtp.conf` with the App Password (no spaces)

**2. STARTTLS Configuration**

**Symptom**: TLS/SSL connection errors

**Solution**: Verify your `/etc/ssmtp/ssmtp.conf` has:
```
UseSTARTTLS=YES
```
Not `UseTLS=YES` or other variations. Gmail requires STARTTLS on port 587.

**3. Port Connectivity Issues**

**Symptom**: Connection timeouts

**Solution**: Test raw connectivity to Gmail's SMTP server:
```bash
telnet smtp.gmail.com 587
```
If this fails, check:
- Your ISP isn't blocking port 587 (some ISPs block outbound SMTP)
- Your firewall rule is correctly configured
- DNS resolution is working (`nslookup smtp.gmail.com`)

**4. Gmail Security Blocks**

**Symptom**: Emails sent but not received

**Solution**:
- Check Gmail Security settings: https://myaccount.google.com/security
- Look for "Blocked sign-in attempts" or security alerts
- You may need to approve the sign-in from the Pi
- Check if Gmail considers the email suspicious

**5. Spam Folder**

**Symptom**: Emails sent successfully but not in inbox

**Solution**:
- Check your Gmail spam folder
- First emails from new senders often go to spam
- Mark the email as "Not Spam" to train Gmail's filter

**6. Configuration File Syntax**

**Symptom**: Various SSMTP errors

**Solution**: Verify your configuration file syntax:
```bash
sudo cat /etc/ssmtp/ssmtp.conf
```
Common mistakes:
- Extra spaces around `=` signs
- Incorrect port number (should be 587)
- Typos in `AuthUser` or `mailhub`
- Missing or incorrect hostname

**7. Log File Analysis**

Check the mail log for detailed error messages:
```bash
# View recent mail log entries
sudo tail -50 /var/log/mail.log

# Watch log in real-time while sending email
sudo tail -f /var/log/mail.log &
echo "Debug test" | mail -s "Debug" your-email@gmail.com
```

Look for specific error messages and search for them online if needed.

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
- **See also**: [MQTT Bastion Tailscale Integration Guide](MQTT_BASTION_TAILSCALE_INTEGRATION)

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

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE)** | **[← Previous: Testing and Verification](TESTING_VERIFICATION)**
