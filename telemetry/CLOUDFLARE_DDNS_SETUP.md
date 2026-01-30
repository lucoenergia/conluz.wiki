# Cloudflare Dynamic DNS (DDNS) Setup Guide

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)**

## Table of Contents

- [Overview](#overview)
- [Part 1: Setting Up Cloudflare](#part-1-setting-up-cloudflare)
  - [Step 1.1: Create a Cloudflare Account](#step-11-create-a-cloudflare-account)
  - [Step 1.2: Add Your Domain to Cloudflare](#step-12-add-your-domain-to-cloudflare)
  - [Step 1.3: Review DNS Records](#step-13-review-dns-records)
  - [Step 1.4: Create the Subdomain Record](#step-14-create-the-subdomain-record)
  - [Step 1.5: Note the Cloudflare Nameservers](#step-15-note-the-cloudflare-nameservers)
- [Part 2: Changing Nameservers in GoDaddy](#part-2-changing-nameservers-in-godaddy)
  - [Step 2.1: Access GoDaddy DNS Management](#step-21-access-godaddy-dns-management)
  - [Step 2.2: Change Nameservers](#step-22-change-nameservers)
  - [Step 2.3: Wait for DNS Propagation](#step-23-wait-for-dns-propagation)
  - [Step 2.4: Verify in Cloudflare](#step-24-verify-in-cloudflare)
- [Part 3: Creating a Cloudflare API Token](#part-3-creating-a-cloudflare-api-token)
  - [Step 3.1: Access API Tokens](#step-31-access-api-tokens)
  - [Step 3.2: Create a Custom Token](#step-32-create-a-custom-token)
  - [Step 3.3: Save the API Token](#step-33-save-the-api-token)
- [Part 4: Installing and Configuring ddclient](#part-4-installing-and-configuring-ddclient)
  - [Step 4.1: Install ddclient](#step-41-install-ddclient)
  - [Step 4.2: Configure ddclient](#step-42-configure-ddclient)
  - [Step 4.3: Secure the Configuration File](#step-43-secure-the-configuration-file)
  - [Step 4.4: Test the Configuration](#step-44-test-the-configuration)
  - [Step 4.5: Enable and Start the Service](#step-45-enable-and-start-the-service)
  - [Step 4.6: Verify the DNS Update](#step-46-verify-the-dns-update)
- [Part 5: Monitoring and Maintenance](#part-5-monitoring-and-maintenance)
- [Part 6: Troubleshooting](#part-6-troubleshooting)
- [Part 7: Security Best Practices](#part-7-security-best-practices)
- [Part 8: Alternative Methods](#part-8-alternative-methods)
- [Summary](#summary)
- [Quick Reference](#quick-reference)

---

## Overview

This guide explains how to configure Cloudflare as your DNS provider for a domain registered with GoDaddy, and set up automatic Dynamic DNS (DDNS) updates using ddclient. This is useful when your home internet has a dynamic public IP address that changes periodically.

**Why DDNS is needed for MQTT bastion setup:**

When hosting an MQTT bastion at home, your public IP address may change periodically (dynamic IP). Without DDNS, you would need to manually update DNS records and reconfigure all devices whenever your IP changes. Cloudflare DDNS automatically detects IP changes and updates your DNS records, ensuring your MQTT broker remains accessible at a consistent hostname (e.g., `telemetry.example.com`) regardless of IP changes.

**What you'll achieve:**
- ✅ Move DNS management from GoDaddy to Cloudflare (free)
- ✅ Automatic public IP updates when your IP changes
- ✅ Reliable DNS infrastructure with Cloudflare's global network
- ✅ Consistent hostname for MQTT bastion access

**Prerequisites:**
- A domain registered with GoDaddy (e.g., `example.com`)
- A Linux server (Raspberry Pi, Ubuntu, Debian, etc.)
- Basic command line knowledge

**Time required:** ~30 minutes

---

## Part 1: Setting Up Cloudflare

### Step 1.1: Create a Cloudflare Account

1. Go to **https://dash.cloudflare.com/sign-up**
2. Enter your email and create a password
3. Click **"Create Account"**

---

### Step 1.2: Add Your Domain to Cloudflare

1. In the Cloudflare dashboard, click **"Add a Site"** or **"Add site"**
2. Enter your domain name: `example.com`
3. Click **"Continue"**
4. Select the **"Free"** plan
5. Click **"Continue"**

Cloudflare will scan your existing DNS records from GoDaddy. This process takes about 30-60 seconds.

---

### Step 1.3: Review DNS Records

Cloudflare will display the DNS records it found. Review them to ensure all important records are present:

- **A records**: Point domain/subdomain to an IP address
- **CNAME records**: Point domain/subdomain to another domain
- **MX records**: Email server configuration
- **TXT records**: Various verifications (SPF, DKIM, etc.)

If any records are missing, you can add them manually now or later.

**Important:** For records that should point to your home server, set the **Proxy status** to **"DNS only"** (grey cloud icon). This is essential for MQTT, SSH, and other non-HTTP services.

---

### Step 1.4: Create the Subdomain Record

If you haven't already, create an A record for the subdomain you want to use:

1. Click **"Add record"**
2. Configure:
   ```
   Type:    A
   Name:    telemetry (or your preferred subdomain)
   IPv4:    1.2.3.4 (any temporary IP - will be updated by ddclient)
   Proxy:   DNS only (grey cloud - IMPORTANT!)
   TTL:     Auto
   ```
3. Click **"Save"**

**Note:** The "DNS only" (grey cloud) setting is crucial. If you enable the proxy (orange cloud), direct TCP connections like MQTT won't work.

---

### Step 1.5: Note the Cloudflare Nameservers

Cloudflare will display two nameservers assigned to your domain. They look like:

```
love.ns.cloudflare.com
marvin.ns.cloudflare.com
```

**Write these down** - you'll need them for the next step.

```
Nameserver 1: ________________________________
Nameserver 2: ________________________________
```

---

## Part 2: Changing Nameservers in GoDaddy

### Step 2.1: Access GoDaddy DNS Management

1. Go to **https://dcc.godaddy.com/**
2. Sign in to your GoDaddy account
3. Find and select your domain (e.g., `example.com`)
4. Look for **"DNS"** or **"Manage DNS"** or **"Nameservers"**

---

### Step 2.2: Change Nameservers

1. In the Nameservers section, click **"Change"** or **"Edit"**
2. Select **"Enter my own nameservers (advanced)"** or **"Custom"**
3. Delete the existing GoDaddy nameservers:
   ```
   ns61.domaincontrol.com  ← Remove
   ns62.domaincontrol.com  ← Remove
   ```
4. Enter the Cloudflare nameservers:
   ```
   love.ns.cloudflare.com
   marvin.ns.cloudflare.com
   ```
5. Click **"Save"** or **"Confirm"**

**Note:** GoDaddy may show a warning that you're leaving their DNS management. This is expected - confirm the change.

---

### Step 2.3: Wait for DNS Propagation

Nameserver changes can take **10 minutes to 48 hours** to propagate globally, but typically complete within **15-30 minutes**.

**Check propagation status:**

```bash
# Check current nameservers
dig NS example.com +short

# Should show Cloudflare nameservers when complete:
# love.ns.cloudflare.com.
# marvin.ns.cloudflare.com.
```

Or use online tools:
- https://dnschecker.org/
- https://www.whatsmydns.net/

---

### Step 2.4: Verify in Cloudflare

1. Return to the Cloudflare dashboard
2. Click **"Check nameservers"** or wait for automatic detection
3. Once verified, the domain status will change from **"Pending"** to **"Active"**
4. You'll receive an email confirmation from Cloudflare

**Note:** You can proceed with the ddclient setup while waiting, but the DDNS updates won't be publicly visible until the nameservers are active.

---

## Part 3: Creating a Cloudflare API Token

ddclient needs an API token to update DNS records in Cloudflare.

### Step 3.1: Access API Tokens

1. In Cloudflare, click your profile icon (top right)
2. Select **"My Profile"**
3. Click **"API Tokens"** in the left sidebar
4. Click **"Create Token"**

---

### Step 3.2: Create a Custom Token

1. Click **"Create Custom Token"** (or use the "Edit zone DNS" template)

2. Configure the token:

   **Token name:**
   ```
   ddclient-ddns
   ```

   **Permissions:**
   ```
   Zone - DNS - Edit
   ```

   **Zone Resources:**
   ```
   Include - Specific zone - example.com
   ```

3. Click **"Continue to summary"**
4. Review the settings and click **"Create Token"**

---

### Step 3.3: Save the API Token

Cloudflare will display your API token **only once**:

```
API Token: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**⚠️ IMPORTANT:** Copy and save this token securely. You cannot view it again after leaving this page.

```
API Token: ________________________________________________
```

**Test the token:**
```bash
curl -X GET "https://api.cloudflare.com/client/v4/user/tokens/verify" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json"
```

**Expected response:**
```json
{"result":{"status":"active"},"success":true,...}
```

---

## Part 4: Installing and Configuring ddclient

### Step 4.1: Install ddclient

```bash
# Update package list
sudo apt update

# Install ddclient
sudo apt install -y ddclient
```

During installation, a configuration wizard may appear. You can skip through it by selecting default options - we'll configure it manually.

---

### Step 4.2: Configure ddclient

```bash
# Edit the configuration file
sudo nano /etc/ddclient.conf
```

**Replace the entire contents with:**

```conf
# /etc/ddclient.conf
# Cloudflare Dynamic DNS Configuration

# Daemon settings
daemon=300                              # Check every 5 minutes (300 seconds)
syslog=yes                              # Log to syslog
pid=/var/run/ddclient.pid               # PID file location
ssl=yes                                 # Use SSL for connections

# Method to obtain public IP
use=web, web=checkip.amazonaws.com      # Use AWS checkip service

# Cloudflare configuration
protocol=cloudflare                     # Use Cloudflare protocol
zone=example.com                        # Your domain name
ttl=1                                   # TTL (1 = automatic)
login=token                             # Authentication method (must be "token")
password='YOUR_API_TOKEN_HERE'          # Your Cloudflare API token

# Hostnames to update (one per line if multiple)
telemetry.example.com
```

**Replace:**
- `example.com` with your actual domain
- `YOUR_API_TOKEN_HERE` with your Cloudflare API token
- `telemetry.example.com` with your actual subdomain

**Example with real values:**

```conf
daemon=300
syslog=yes
pid=/var/run/ddclient.pid
ssl=yes

use=web, web=checkip.amazonaws.com

protocol=cloudflare
zone=lucoenergia.es
ttl=1
login=token
password='xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'

telemetry.lucoenergia.es
```

**Save and exit:** Press `Ctrl+O`, `Enter`, then `Ctrl+X`

---

### Step 4.3: Secure the Configuration File

The configuration file contains your API token, so restrict access:

```bash
# Set ownership to root
sudo chown root:root /etc/ddclient.conf

# Restrict permissions (only root can read/write)
sudo chmod 600 /etc/ddclient.conf

# Verify permissions
ls -la /etc/ddclient.conf
# Should show: -rw------- 1 root root
```

---

### Step 4.4: Test the Configuration

Before enabling the service, test that everything works:

```bash
# Clear any cached data
sudo rm -f /var/cache/ddclient/ddclient.cache 2>/dev/null

# Run ddclient manually with verbose output
sudo ddclient -daemon=0 -debug -verbose -noquiet -force
```

**Successful output will show:**

```
INFO:     getting Cloudflare Zone ID for telemetry.example.com
INFO:     Zone ID is xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
INFO:     updating telemetry.example.com: setting IPv4 address to X.X.X.X
SUCCESS:  updating telemetry.example.com: IPv4 address set to X.X.X.X
```

**Common errors and solutions:**

| Error | Cause | Solution |
|-------|-------|----------|
| `Invalid API token` | Wrong token or token revoked | Create a new API token |
| `Zone not found` | Wrong zone name in config | Check the `zone=` line matches your domain |
| `DNS record not found` | Subdomain doesn't exist in Cloudflare | Create the A record in Cloudflare dashboard |
| `Authentication error` | `login=` not set to `token` | Ensure `login=token` in config |

---

### Step 4.5: Enable and Start the Service

```bash
# Enable ddclient to start on boot
sudo systemctl enable ddclient

# Start the service
sudo systemctl start ddclient

# Check status
sudo systemctl status ddclient
```

**Expected output:**

```
● ddclient.service - Dynamic DNS Update Client
     Loaded: loaded (/lib/systemd/system/ddclient.service; enabled)
     Active: active (running) since ...
```

---

### Step 4.6: Verify the DNS Update

```bash
# Check your current public IP
curl -s ifconfig.me

# Check the DNS record
dig +short telemetry.example.com

# Both should show the same IP address
```

---

## Part 5: Monitoring and Maintenance

### Viewing Logs

```bash
# View ddclient logs
sudo journalctl -u ddclient -f

# View recent entries only
sudo journalctl -u ddclient --since "1 hour ago"

# View syslog entries
grep ddclient /var/log/syslog | tail -20
```

---

### Useful Commands

```bash
# Check service status
sudo systemctl status ddclient

# Restart the service
sudo systemctl restart ddclient

# Stop the service
sudo systemctl stop ddclient

# Force an immediate update
sudo ddclient -daemon=0 -force

# Test configuration without making changes
sudo ddclient -daemon=0 -debug -verbose -noquiet

# View cached IP information
sudo cat /var/cache/ddclient/ddclient.cache
```

---

### Updating Multiple Subdomains

To update multiple subdomains, add them to the configuration:

```conf
# ... (other settings remain the same)

protocol=cloudflare
zone=example.com
ttl=1
login=token
password='YOUR_API_TOKEN'

# Multiple subdomains (one per line)
telemetry.example.com
mqtt.example.com
home.example.com
```

**Note:** All subdomains must:
1. Exist as A records in Cloudflare
2. Have Proxy status set to "DNS only" (grey cloud)

---

## Part 6: Troubleshooting

### Problem: "Waiting at least 5 minutes between update attempts"

**Cause:** A previous update attempt failed.

**Solution:**
```bash
# Clear the cache
sudo rm -f /var/cache/ddclient/ddclient.cache

# Force update
sudo ddclient -daemon=0 -force -verbose
```

---

### Problem: DNS not updating

**Check 1:** Verify the service is running
```bash
sudo systemctl status ddclient
```

**Check 2:** View recent logs
```bash
sudo journalctl -u ddclient -n 50
```

**Check 3:** Test manually
```bash
sudo ddclient -daemon=0 -debug -verbose -noquiet
```

---

### Problem: "Invalid API token"

**Solution:**
1. Go to Cloudflare → My Profile → API Tokens
2. Verify the token status is "Active"
3. If needed, create a new token
4. Update `/etc/ddclient.conf` with the new token
5. Restart ddclient: `sudo systemctl restart ddclient`

---

### Problem: DNS record shows wrong IP

**Check 1:** Verify the record in Cloudflare dashboard

**Check 2:** Clear DNS cache and check again
```bash
# Check from Google's DNS
dig @8.8.8.8 +short telemetry.example.com

# Check from Cloudflare's DNS
dig @1.1.1.1 +short telemetry.example.com
```

**Check 3:** Ensure Proxy is OFF (grey cloud) in Cloudflare

---

## Part 7: Security Best Practices

### Protect Your API Token

1. **Use minimal permissions:** Only grant "Zone - DNS - Edit" for the specific zone
2. **Secure the config file:** Ensure `/etc/ddclient.conf` has `600` permissions
3. **Never share your token:** If exposed, revoke it immediately and create a new one

### Revoke a Compromised Token

If your API token is accidentally exposed:

1. Go to **Cloudflare → My Profile → API Tokens**
2. Find the compromised token
3. Click **"Revoke"**
4. Create a new token with the same permissions
5. Update `/etc/ddclient.conf` with the new token
6. Restart ddclient: `sudo systemctl restart ddclient`

---

## Part 8: Alternative Methods

If ddclient doesn't work for your use case, consider these alternatives:

### Option A: Docker Container

```yaml
# docker-compose.yml
services:
  cloudflare-ddns:
    image: oznu/cloudflare-ddns:latest
    container_name: cloudflare-ddns
    restart: unless-stopped
    environment:
      - API_KEY=YOUR_API_TOKEN
      - ZONE=example.com
      - SUBDOMAIN=telemetry
      - PROXIED=false
```

```bash
docker-compose up -d
```

### Option B: Bash Script with Cron

Create a script that updates Cloudflare via API:

```bash
#!/bin/bash
# /home/user/cloudflare-ddns.sh

CF_API_TOKEN="YOUR_API_TOKEN"
CF_ZONE_ID="YOUR_ZONE_ID"
CF_RECORD_NAME="telemetry.example.com"

CURRENT_IP=$(curl -s https://api.ipify.org)
DNS_RECORD=$(curl -s -X GET "https://api.cloudflare.com/client/v4/zones/$CF_ZONE_ID/dns_records?type=A&name=$CF_RECORD_NAME" \
    -H "Authorization: Bearer $CF_API_TOKEN")

RECORD_ID=$(echo "$DNS_RECORD" | grep -oP '"id":"\K[^"]+' | head -1)
DNS_IP=$(echo "$DNS_RECORD" | grep -oP '"content":"\K[^"]+' | head -1)

if [ "$CURRENT_IP" != "$DNS_IP" ]; then
    curl -s -X PATCH "https://api.cloudflare.com/client/v4/zones/$CF_ZONE_ID/dns_records/$RECORD_ID" \
        -H "Authorization: Bearer $CF_API_TOKEN" \
        -H "Content-Type: application/json" \
        --data "{\"content\":\"$CURRENT_IP\"}"
fi
```

Add to crontab:
```bash
*/5 * * * * /home/user/cloudflare-ddns.sh
```

---

## Summary

You have successfully:

1. ✅ Added your domain to Cloudflare
2. ✅ Changed nameservers from GoDaddy to Cloudflare
3. ✅ Created a secure API token
4. ✅ Installed and configured ddclient
5. ✅ Enabled automatic DNS updates

Your subdomain (e.g., `telemetry.example.com`) will now automatically point to your current public IP address, even when it changes.

**Integration with MQTT Bastion:**

With DDNS configured, your MQTT bastion will remain accessible at a consistent hostname regardless of IP changes. This is particularly important for:
- Remote Shelly devices connecting to the broker
- Monitoring and maintenance access
- Integration with other services that rely on DNS resolution

---

## Quick Reference

**Configuration file:** `/etc/ddclient.conf`

**Service commands:**
```bash
sudo systemctl status ddclient    # Check status
sudo systemctl restart ddclient   # Restart
sudo systemctl stop ddclient      # Stop
sudo systemctl start ddclient     # Start
```

**Manual update:**
```bash
sudo ddclient -daemon=0 -force -verbose
```

**Check current IPs:**
```bash
echo "Public IP: $(curl -s ifconfig.me)"
echo "DNS IP:    $(dig +short telemetry.example.com)"
```

**Logs:**
```bash
sudo journalctl -u ddclient -f
```

---

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)**
