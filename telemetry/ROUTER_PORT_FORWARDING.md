# Router Configuration and Port Forwarding

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: SSH Hardening](SSH_HARDENING.md)** | **[Next: Monitoring and Logging →](MONITORING_AND_LOGGING.md)**

---

## Introduction

This document covers **Phase 4** of the MQTT Bastion setup: configuring your home router to allow external MQTT connections. You'll learn how to set up port forwarding, secure your router, and optionally configure DNS for reliable access.

**What you'll accomplish:**
- ✅ Configure port forwarding for MQTT traffic (port 1883)
- ✅ Set up DHCP reservation to ensure stable IP addressing
- ✅ Test your configuration from external networks
- ✅ Optionally configure DNS for easier access

**Time required:** 20-30 minutes

**Prerequisites:**
- Raspberry Pi with Mosquitto MQTT broker configured (Phase 1-3 completed)
- Access to your home router's admin interface
- Administrator credentials for your router

---

## Objective

Configure your home router to forward incoming MQTT traffic from the Internet to your Raspberry Pi.

---

## Why Port Forwarding?

**Problem**: Your Pi has a private IP (192.168.x.x) not reachable from Internet.

**Solution**: Port forwarding (also called NAT port mapping):
- Router has public IP address (from ISP)
- When traffic arrives on router's public IP port 1883
- Router forwards it to Pi's private IP port 1883
- Responses are automatically routed back (connection tracking)

**Analogy**: Like a receptionist forwarding calls to specific office extensions.

---

## Security Considerations

**What you're exposing:**
- MQTT broker (port 1883) to entire Internet
- Anyone can attempt to connect
- Protected by Mosquitto authentication (username/password)
- Protected by ACL (topic-level permissions)
- Protected by firewall rate limiting (prevents DoS)

**What you're NOT exposing:**
- SSH (port 22) - only accessible from local network
- Any other services running on Pi
- Local network devices (Pi can't reach them anyway)

---

## Step 4.1: Configure DHCP Reservation

**Why**: Ensures Pi always gets same IP address.

**Problem without reservation:**
- Pi gets IP from DHCP (192.168.1.100)
- Router configured to forward to 192.168.1.100
- Pi reboots, gets different IP (192.168.1.150)
- Port forwarding still points to 192.168.1.100 (wrong!)
- MQTT from Internet stops working

**Solution**: DHCP reservation binds MAC address to IP address.

### Steps

1. Find "DHCP Server" or "LAN" settings in router
2. Look for "DHCP Reservation" or "Address Reservation"
3. Find Pi in DHCP client list (or add manually)
4. Reserve 192.168.1.100 for Pi's MAC address
5. Save

### Get Pi's MAC address

```bash
ip link show eth0 | grep link/ether
# Shows: link/ether b8:27:eb:xx:xx:xx
```

---

## Step 4.2: Configure Port Forwarding (MQTT Port 1883)

### Access Router Admin Interface

**Common router admin URLs:**
- http://192.168.1.1
- http://192.168.0.1
- http://10.0.0.1
- http://router.asus.com (ASUS)
- http://tplinkwifi.net (TP-Link)

**If unsure:**
```bash
ip route | grep default
# Shows: default via 192.168.1.1 ...
# Router IP is 192.168.1.1
```

**Login credentials:**
- Check bottom of router for default credentials
- Common defaults: admin/admin, admin/password
- **Security tip**: Change default router password!

### Find Port Forwarding Settings

**Common menu locations:**
- Advanced → Port Forwarding
- NAT → Virtual Servers
- Firewall → Port Forwarding
- Advanced Settings → NAT Forwarding
- Gaming → Port Forwarding (some consumer routers)

**Terminology varies:**
- Port Forwarding
- Virtual Server
- NAT Forwarding
- Port Mapping
- Port Triggering (different, don't use)

### Create Port Forwarding Rule

**Information needed:**
- **Service Name**: MQTT Broker (descriptive name, can be anything)
- **External Port**: 1883 (port on router's public IP)
- **Internal IP**: 192.168.1.100 (your Pi's IP address)
- **Internal Port**: 1883 (port on Pi)
- **Protocol**: TCP
- **Status**: Enabled / Active

**Why TCP not UDP?**
- MQTT uses TCP (reliable, ordered delivery)
- TCP ensures messages arrive in order
- UDP would lose packets (bad for MQTT)

**External port vs internal port:**
- Usually same (1883 → 1883)
- Can differ if you want non-standard external port (e.g., 8883 → 1883)
- Advantage of different: Obscurity (bots scan 1883)
- Disadvantage: MQTT clients must specify non-standard port

**Create the rule:**

Example (TP-Link):
```
Service Type: Custom
Service Name: MQTT Broker
External Port: 1883
Internal IP: 192.168.1.100
Internal Port: 1883
Protocol: TCP
Status: Enabled
```

Click **Save** or **Apply**.

---

## Step 4.3: Configure Router Firewall (If Applicable)

Some routers have separate firewall rules beyond port forwarding.

**Check for:**
- **Firewall rules** blocking incoming port 1883
- **DMZ settings** (don't enable DMZ, too permissive)
- **UPnP** (Universal Plug and Play - can disable, not needed)

**Ensure:**
- Firewall allows TCP port 1883 inbound (if separate from port forwarding)
- No IP blacklists/whitelists blocking all traffic

---

## Step 4.4: Find Your Public IP Address

You need to tell external devices your public IP address.

**From Pi:**
```bash
curl ifconfig.me
```

**From browser:**
- Visit: https://whatismyipaddress.com
- Or Google: "what is my ip"

**Note**: Most residential ISPs provide dynamic public IP (changes periodically).

---

## Step 4.5: Configure DNS for Internet Access (Optional)

### Dynamic DNS Configuration

If you plan to allow MQTT access from the Internet and have a dynamic public IP address, you should set up Dynamic DNS (DDNS) to avoid connection issues when your IP changes.

**Why DDNS?**
- Your public IP may change periodically (minutes, hours, days, or months)
- Hardcoding IP addresses in devices becomes unreliable
- DDNS automatically updates a hostname to point to your current IP
- Devices connect to `mqtt.yourdomain.com` instead of an IP address

**DDNS Solutions:**
1. **Free services**: DuckDNS, No-IP, Dynu
2. **Cloudflare**: Free tier with API support (recommended)
3. **Router built-in DDNS**: Many routers support popular DDNS providers

For detailed instructions on setting up Cloudflare Dynamic DNS with ddclient, see:

📖 **[Cloudflare DDNS Setup Guide](CLOUDFLARE_DDNS_SETUP.md)**

The guide covers:
- Creating a Cloudflare account and adding your domain
- Generating API tokens for secure updates
- Installing and configuring ddclient for automatic IP updates
- Testing and troubleshooting

### Manual DNS Configuration (Static IP)

If you have a static public IP or prefer manual updates, you can create a simple DNS A record:

**1. Choose a secure subdomain**

For this deployment, we recommend: `telemetry.lucoenergia.es`

**Why this subdomain is recommended:**
- ✅ Business-aligned name (telemetry/monitoring context)
- ✅ Not obviously MQTT (reduces targeted attacks)
- ✅ Professional and descriptive

**Avoid obvious names** (attract automated scanners):
- ❌ `mqtt.lucoenergia.es` - Directly reveals MQTT broker
- ❌ `broker.lucoenergia.es` - Too obvious
- ❌ `iot.lucoenergia.es` - Common IoT target
- ❌ `shelly.lucoenergia.es` - Reveals device type

**2. Create DNS A record**

In your DNS provider (e.g., Cloudflare, Route53, domain registrar):

```
Type:  A
Name:  telemetry
Value: <your-public-ip-address>
TTL:   300 (5 minutes)
```

**3. Verify DNS propagation**

Wait 5-10 minutes for DNS propagation, then test:

```bash
# Check DNS resolution
nslookup telemetry.lucoenergia.es

# Detailed DNS query
dig telemetry.lucoenergia.es

# Should return your public IP address
```

**4. Test MQTT access via DNS**

From an external network (use cellular data or different location):

```bash
# Test MQTT connection
mosquitto_pub -h telemetry.lucoenergia.es -p 1883 \
  -t "test/external" \
  -u <mqtt-username> \
  -P <mqtt-password> \
  -m "Test from Internet"
```

**Expected result:** ✅ Connection succeeds, message published

**5. Update Shelly device configurations**

Configure your Shelly devices to use the DNS name:
- MQTT Server: `telemetry.lucoenergia.es`
- Port: 1883
- Username: (device-specific or shared)
- Password: (strong, unique)

**Benefits of using DNS:**
- IP changes don't require reconfiguring devices
- Professional setup with memorable hostname
- Can switch to load-balanced/redundant setup later

---

## Step 4.6: Test Port Forwarding

**From external network** (mobile phone on cellular data, not WiFi):

### Method 1: MQTT test

```bash
mosquitto_pub -h <your-public-ip> -t "shelly/test" -u shelly -P <shelly_password> -m "Hello from Internet!"
```

### Method 2: Port check website

- Visit: https://www.yougetsignal.com/tools/open-ports/
- Enter your public IP
- Enter port 1883
- Click "Check"
- Should show "Open"

### Common issues

1. **Connection refused**: Port forwarding not configured
2. **Timeout**: Firewall blocking, or wrong IP/port
3. **ISP blocks port 1883**: Some ISPs block common ports (rare)
   - Solution: Use different external port (e.g., 8883)
4. **Double NAT**: Router behind another router/modem
   - Solution: Configure both devices or enable bridge mode

### Troubleshooting from Pi

```bash
# Verify Mosquitto listening
sudo netstat -tlnp | grep 1883

# Should show:
# tcp   0.0.0.0:1883   0.0.0.0:*   LISTEN   <pid>/mosquitto

# Check Pi's firewall allows 1883
sudo iptables -L INPUT -v -n | grep 1883
```

---

## What's Next?

Once your router is configured and port forwarding is working, proceed to **Phase 5: Security Monitoring and Logging** to set up comprehensive monitoring and alerting for your MQTT bastion.

**Phase 5 will cover:**
- Fail2ban configuration for automated threat response
- Centralized logging with rsyslog
- Real-time monitoring dashboards
- Security alerts and notifications

---

## Navigation

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: SSH Hardening](SSH_HARDENING.md)** | **[Next: Monitoring and Logging →](MONITORING_AND_LOGGING.md)**

---

**Document Version:** 1.0
**Last Updated:** 2026-01-30
**Part of:** MQTT Bastion Setup Guide Series
