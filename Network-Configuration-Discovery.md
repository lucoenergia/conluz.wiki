# Network Configuration Discovery

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[Next: Firewall Setup →](FIREWALL_SETUP.md)**

---

## Overview

This document covers **Phase 1** of the MQTT Bastion Setup process: discovering your network configuration. Before implementing any security measures, you need to understand your current network setup to properly configure firewall rules and ensure the bastion host can function correctly while maintaining isolation from the local network.

This is a prerequisite step for the complete [MQTT Bastion Setup Guide](MQTT_BASTION_SETUP_GUIDE.md).

---

## Objective

Identify your current network configuration to properly configure firewall rules.

## Why This Matters

Firewall rules need to know:
- **Which subnet is "local"** to block outbound traffic to it
- **Which interface to monitor** (eth0 vs wlan0)
- **Router IP** to ensure gateway access isn't blocked

## Steps

### Step 1.1: Identify Network Interface

```bash
ip addr show
```

**Example Output:**
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo

2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP
    link/ether b8:27:eb:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.100/24 brd 192.168.1.255 scope global eth0
```

**What to record:**
- **Interface name**: `eth0` (or `wlan0` if using WiFi)
- **IP address**: `192.168.1.100`
- **Subnet mask**: `/24` (which means `255.255.255.0`)

**Why `eth0` vs `wlan0` matters:**
The firewall script has a variable for interface name. While not heavily used in our configuration (we focus on subnets), it's good practice to document it for future enhancements.

### Step 1.2: Determine Network Subnet

```bash
ip route show
```

**Example Output:**
```
default via 192.168.1.1 dev eth0 proto dhcp src 192.168.1.100 metric 202
192.168.1.0/24 dev eth0 proto dhcp scope link src 192.168.1.100 metric 202
```

**What to record:**
- **Local subnet**: `192.168.1.0/24`
- **Gateway (router)**: `192.168.1.1`

**Understanding CIDR notation:**
- `/24` = 256 addresses (192.168.1.0 - 192.168.1.255)
- `/16` = 65,536 addresses (192.168.0.0 - 192.168.255.255)
- `/8` = 16,777,216 addresses (10.0.0.0 - 10.255.255.255)

**Why we need this:**
The firewall will block outbound traffic to ALL RFC 1918 private subnets:
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

This is broader than just your local subnet to ensure complete isolation regardless of network changes.

### Step 1.3: Verify DNS Configuration

```bash
cat /etc/resolv.conf
```

**Example Output:**
```
nameserver 192.168.1.1
nameserver 8.8.8.8
```

**Why this matters:**
If your DNS server is on the local network (like `192.168.1.1`), we need to ensure DNS queries to the router are allowed despite outbound blocking. Our firewall handles this by:
1. Allowing ESTABLISHED/RELATED connections (DNS responses to our queries)
2. Explicitly allowing outbound port 53 (DNS) to any destination

**Alternative DNS consideration:**
If DNS fails after firewall implementation, you can change to public DNS:
```bash
sudo nano /etc/resolv.conf
# Change to:
nameserver 8.8.8.8
nameserver 8.8.4.4
```

### Step 1.4: Check Current Firewall Status

```bash
sudo iptables -L -v -n
```

**Expected output (if no firewall configured):**
```
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
Chain FORWARD (policy ACCEPT 0 packets, 0 bytes)
Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
```

**Why check this:**
We want to know the baseline before applying our rules. If you already have firewall rules, they'll be flushed (cleared) by our script, so document them if needed.

### Step 1.5: Finding Your Devices IP Address on a Local Network

When connecting to a device in your local network headlessly (without a monitor), you first need to discover its IP address on your local network. There are several methods to accomplish this on Ubuntu and other Linux distributions.

#### Using arp-scan

The `arp-scan` utility provides fast and reliable network discovery with device manufacturer identification.

First, install arp-scan if not already available:

```bash
sudo apt install arp-scan
```

Then scan your network:

```bash
sudo arp-scan --localnet
```

You can filter for Raspberry Pi devices:

```bash
sudo arp-scan --localnet | grep -i raspberry
```

You can also filter by MAC address prefixes assigned to the Raspberry Pi Foundation:

| Prefix     | Device              |
|------------|---------------------|
| `B8:27:EB` | Raspberry Pi 3 and older |
| `DC:A6:32` | Raspberry Pi 4      |
| `E4:5F:01` | Raspberry Pi 5      |

```bash
sudo arp-scan --localnet | grep -iE "b8:27:eb|dc:a6:32|e4:5f:01|raspberry"
```

#### Using nmap

The `nmap` tool offers more detailed network scanning capabilities:

```bash
nmap -sn 192.168.1.0/24 | grep -i -B2 raspberry
```

Replace `192.168.1.0/24` with your actual network range if different.

---

## What's Next

Once you've gathered all the network configuration details from this phase, you're ready to proceed to **Phase 2: Firewall Configuration**.

In Phase 2, you will:
- Create firewall rules based on the network information you discovered
- Implement network isolation to block outbound traffic to local networks
- Set up persistence so firewall rules survive reboots
- Test the firewall to ensure it's working correctly

**Continue to**: [Firewall Setup Guide](FIREWALL_SETUP.md)

---

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[Next: Firewall Setup →](FIREWALL_SETUP.md)**
