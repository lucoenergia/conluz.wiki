# Configure an Internet-facing MQTT broker with network isolation from local network

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Prerequisites](#prerequisites)
4. [Implementation Phases](#implementation-phases)
   - [Phase 1: Network Discovery](#phase-1-network-discovery)
   - [Phase 2: Firewall Setup](#phase-2-firewall-setup)
   - [Phase 3: SSH Hardening](#phase-3-ssh-hardening)
   - [Phase 4: Router Configuration](#phase-4-router-configuration)
   - [Phase 5: Security Monitoring](#phase-5-security-monitoring)
   - [Phase 6: Testing & Verification](#phase-6-testing--verification)
   - [Phase 7: Additional Security](#phase-7-additional-security)
5. [Troubleshooting & Maintenance](#troubleshooting--maintenance)
6. [Related Documents](#related-documents)
7. [Summary](#summary)

---

## Executive Summary

### What We're Building

A Raspberry Pi 3 configured as a **bastion host** - a hardened server that acts as a controlled gateway between the Internet and your MQTT services. This Pi will:

- **Accept MQTT connections from the Internet** for IoT devices (Shelly devices)
- **Allow SSH management from local network only** for administration
- **Block all outbound connections to local network** to prevent lateral movement if compromised
- **Maintain Internet access** for system updates and time synchronization

### Why This Architecture?

**Problem**: Exposing IoT services directly to the Internet creates security risks:
- If the MQTT broker is compromised, attackers could pivot to your local network
- IoT devices often have poor security (Shelly EM does not support TLS/SSL)
- If the Pi is compromised, attackers could gain access to local network resources
- You want remote access to MQTT without VPN complexity

**Solution**: Network isolation using a bastion host:
- Creates a "DMZ-like" zone without requiring separate network hardware
- Limits blast radius if the Pi is compromised (attacker can't reach local network)
- Provides controlled, monitored access point
- Follows security principle of "defense in depth"

![dmz-arch.png](dmz-arch.png)

### Security Posture

**What This Configuration Protects Against:**
- ✅ Lateral movement from compromised MQTT broker to local network
- ✅ Unauthorized SSH access from Internet
- ✅ Brute-force SSH attacks (via fail2ban)
- ✅ Reconnaissance of local network from compromised Pi
- ✅ Excessive MQTT connection attempts (rate limiting)

**What This Configuration Does NOT Protect Against:**
- ❌ MQTT traffic interception (plain text, no TLS)
- ❌ Credential theft via packet sniffing (no encryption)
- ❌ DDoS attacks (limited by home router capabilities)
- ❌ Zero-day exploits in Mosquitto
- ❌ Physical access to the Pi

**Risk Acceptance:**
We have chosen to proceed **without TLS/SSL encryption** for MQTT traffic because:
- We are going to process non-sensitive data (power consumption readings)
- Performance is critical

Ideally should be upgraded to TLS if possible.

---

## Architecture Overview

### Network Topology

```
                     ┌─────────────────────────────────────────────┐
                     │                 INTERNET                    │
                     └──────────────────┬──────────────────────────┘
                                        │
                                        │ All traffic
                                        │
                     ┌──────────────────▼──────────────────────────┐
                     │            Home Router                      │
                     │  - Port Forward: 1883 → 192.168.1.100       │
                     │  - Firewall: Block external SSH             │
                     └──────────────────┬──────────────────────────┘
                                        │
                     ┌──────────────────┴───────────────────────────┐
                     │                                              │
              ┌──────▼───────┐                          ┌───────────▼────────┐
              │ Raspberry Pi │                          │  Local Network     │
              │ MQTT Bastion │                          │  (192.168.1.0/24)  │
              │ 192.168.1.100│                          │                    │
              │              │                          │  ┌──────────────┐  │
              │ Inbound:     │                          │  │ PC/Laptop    │  │
              │ • SSH (22)   │◄─────────────────────────┼──│ 192.168.1.50 │  │
              │   from LAN   │                          │  └──────────────┘  │
              │ • MQTT (1883)│◄─────┐                   │                    │
              │   from ANY   │      │                   │  ┌──────────────┐  │
              │              │      └───────────────────┼──│ Other Devices│  │
              │ Outbound:    │                          │  │ 192.168.1.x  │  │
              │ • Internet   │                          │  └──────────────┘  │
              │   ✓ Allowed  │                          │                    │
              │ • Local Net  │      ╳ BLOCKED           └────────────────────┘
              │   ✗ BLOCKED  │──────────────────────────────────────▶ All RFC 1918
              └──────────────┘                                          subnets
```

### Traffic Flow Examples

**Scenario 1: External MQTT Client Publishes Message** (ALLOWED)
```
External IoT Device → Internet → Router (port 1883) → Pi (MQTT broker)
✓ Allowed by firewall INPUT rule
```

**Scenario 2: Local Device SSHs to Pi** (ALLOWED)
```
Local PC (192.168.1.50) → Pi (SSH port 22)
✓ Allowed by firewall INPUT rule (source: local subnet)
```

**Scenario 3: Pi Tries to Access Local Device** (BLOCKED)
```
Pi → Local PC (192.168.1.50)
✗ Blocked by firewall OUTPUT rule (destination: RFC 1918 subnet)
✓ Logged in /var/log/firewall/blocked.log
```

**Scenario 4: Pi Updates Packages** (ALLOWED)
```
Pi → Internet (deb.debian.org port 443)
✓ Allowed by firewall OUTPUT rule (destination: NOT RFC 1918)
```

### Firewall Rules Architecture

**Default Policy: DROP ALL (Whitelist Approach)**

**Why**: We start by blocking everything, then explicitly allow only what's needed. This is more secure than the opposite approach (allow all, block specific traffic) because:
- Forgotten rules can't create security holes
- New services are blocked by default
- Easier to audit (only approved traffic flows exist)

**Rule Processing Order:**
1. Loopback (localhost) - ACCEPT
2. Established/Related connections - ACCEPT (performance + usability)
3. New SSH from local network - ACCEPT
4. New MQTT from anywhere - ACCEPT (rate limited)
5. Ping from local network - ACCEPT (troubleshooting)
6. Outbound to local subnets - LOG + DROP (monitoring & isolation)
7. Outbound DNS/NTP/HTTP/HTTPS - ACCEPT (system maintainability)
8. Everything else - LOG + DROP (monitoring & isolation by default)

---

## Prerequisites

### Hardware Requirements

- **Raspberry Pi 3 Model B** (or compatible)
  - RAM: 1GB (sufficient for Mosquitto)
  - Network: Ethernet (eth0) or WiFi (wlan0)
  - Storage: 8GB+ microSD card (16GB recommended)

### Software Requirements

- **OS**: Raspbian Lite 64-bit
- **Mosquitto**: Version 2.0.21 or later
- **Already installed and configured**:
  - Mosquitto MQTT broker
  - User: `shelly` (publisher)
  - User: `telegraf_reader` (subscriber)
  - ACL configured

### Network Requirements

- **Single network interface** connected to local network
- **Router with port forwarding capability**
- **Static IP or DHCP reservation** for the Pi
- **Internet connectivity** for package updates

### Knowledge Requirements

- Basic Linux command line skills
- Understanding of SSH key authentication
- Familiarity with your router's admin interface
- Basic networking concepts (IP, subnet, port forwarding)

---

## Implementation Phases

The implementation is divided into seven phases, each building upon the previous one. This section provides overviews of each phase with links to detailed step-by-step guides.

---

### Phase 1: Network Discovery

**Overview**

Before configuring the firewall, you need to understand your network topology. This phase focuses on discovering critical network information that will be used throughout the configuration process.

You'll identify your network interface (eth0 or wlan0), determine your local subnet (e.g., 192.168.1.0/24), locate your router's IP address, and verify DNS configuration. This information is essential for creating accurate firewall rules that properly isolate the Pi while maintaining necessary connectivity.

The phase also covers techniques for discovering devices on your local network when working headlessly, including using tools like `arp-scan` and `nmap` to locate your Raspberry Pi by MAC address or manufacturer identification.

**Key Takeaways:**
- Identify network interface name and IP configuration
- Document local subnet and gateway router IP
- Understand DNS server locations and implications
- Learn methods to discover device IP addresses on local networks
- Verify current firewall status before making changes

**For detailed step-by-step instructions, see [Phase 1: Network Discovery](NETWORK_DISCOVERY.md)**

---

### Phase 2: Firewall Setup

**Overview**

This is the core security implementation where you configure iptables rules to create network isolation. The firewall will block all traffic by default (whitelist approach), then selectively allow only necessary connections.

You'll create a comprehensive firewall script that implements the bastion host security model. The rules allow inbound SSH from your local network only, accept MQTT connections from anywhere (with rate limiting), permit the Pi to access the Internet for updates, and critically, block all outbound connections to private RFC 1918 subnets (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16).

The implementation includes mechanisms for rule persistence across reboots, automatic application on startup, and extensive logging of blocked connection attempts for security monitoring.

**Key Takeaways:**
- Install iptables and iptables-persistent packages
- Create and configure the firewall rules script
- Implement rate limiting for MQTT to prevent DoS attacks
- Set up automatic rule application on boot
- Configure logging for security monitoring
- Test carefully with backup access before committing changes

**For detailed step-by-step instructions, see [Phase 2: Firewall Setup](FIREWALL_SETUP.md)**

---

### Phase 3: SSH and MQTT Hardening

**Overview**

SSH is your administrative access point to the Pi, making it a critical security component. This phase focuses on hardening SSH to prevent unauthorized access and brute-force attacks.

You'll configure SSH to use key-based authentication only (disabling password authentication), restrict root login, and implement connection rate limiting. The phase also covers installing and configuring fail2ban to automatically block IP addresses that exhibit malicious behavior, including excessive failed SSH login attempts.

Additionally, you'll set up fail2ban protection for Mosquitto MQTT broker to detect and block clients attempting authentication attacks or excessive connection attempts. This multi-layered approach significantly reduces the attack surface.

**Key Takeaways:**
- Generate SSH key pairs and configure key-based authentication
- Disable password authentication and root login
- Harden SSH configuration with security best practices
- Install and configure fail2ban for SSH and MQTT protection
- Create custom fail2ban filters and jails for Mosquitto
- Monitor and verify fail2ban is actively protecting services

**For detailed step-by-step instructions, see [Phase 3: SSH Hardening](SSH_HARDENING.md)**

---

### Phase 4: Router and DNS for Internet Access Configuration

**Overview**

To make the MQTT broker accessible from the Internet, you need to configure port forwarding on your home router. This phase guides you through router configuration and optional dynamic DNS setup for stable remote access.

You'll create a port forwarding rule that directs incoming MQTT traffic (port 1883) from the Internet to your Pi's local IP address. The phase covers finding your router's admin interface, locating port forwarding settings across different router models, and configuring DHCP reservations to ensure the Pi maintains a consistent IP address.

Optionally, you can set up Cloudflare DDNS using `ddclient` to automatically update a domain name whenever your public IP address changes. This is particularly useful for home Internet connections with dynamic IPs, providing a stable hostname for remote devices to connect to.

**Key Takeaways:**
- Configure router port forwarding for MQTT (1883)
- Set up DHCP reservation for Pi's static local IP
- Configure router firewall if applicable
- Find and document your public IP address
- Optionally set up Cloudflare DDNS for dynamic IP handling
- Test port forwarding from external networks

**For detailed step-by-step instructions, see [Phase 4: Router Port Forwarding](ROUTER_PORT_FORWARDING.md)**

**For Cloudflare DDNS setup, see [Cloudflare DDNS Configuration](CLOUDFLARE_DDNS_SETUP.md)**

---

### Phase 5: Security Monitoring

**Overview**

A security configuration is only as good as your ability to detect when something goes wrong. This phase establishes comprehensive logging and monitoring to provide visibility into firewall activity, MQTT connections, and potential security incidents.

You'll configure centralized logging for firewall blocks, set up real-time log monitoring, and implement log rotation to prevent disk space exhaustion. The monitoring system will track blocked connection attempts, MQTT authentication failures, and unusual traffic patterns.

The phase also covers setting up disk usage monitoring to ensure logs don't consume all available storage, and provides commands for analyzing logs to identify security threats or troubleshoot connectivity issues.

**Key Takeaways:**
- Configure centralized firewall logging to dedicated files
- Set up real-time log monitoring with tail and grep
- Monitor MQTT connection attempts and authentication
- Implement log rotation to manage disk usage
- Create disk usage monitoring alerts
- Learn to analyze logs for security incidents

**For detailed step-by-step instructions, see [Phase 5: Monitoring and Logging](MONITORING_AND_LOGGING.md)**

---

### Phase 6: Testing & Verification

**Overview**

Thorough testing is essential to ensure the security configuration works as designed. This phase provides a comprehensive test suite to verify that all security measures are functioning correctly and that legitimate traffic flows are not blocked.

You'll systematically test firewall rules, verify that SSH is accessible only from the local network, confirm the Pi cannot access local network resources, ensure Internet connectivity for updates, and validate MQTT access from both Internet and local network sources.

The testing methodology includes both positive tests (verifying allowed traffic works) and negative tests (confirming blocked traffic is actually blocked). Each test includes expected results and troubleshooting guidance for common issues.

**Key Takeaways:**
- Verify all iptables rules are correctly applied
- Test SSH access from local network (should work)
- Confirm Pi cannot access local network (should fail)
- Validate Internet access for system updates (should work)
- Test MQTT from Internet and local network (both should work)
- Verify firewall persistence survives reboots
- Document baseline behavior for future troubleshooting

**For detailed step-by-step instructions, see [Phase 6: Testing and Verification](TESTING_VERIFICATION.md)**

---

### Phase 7: Additional Security

**Overview**

While the basic configuration provides strong security, this phase covers advanced security enhancements to further harden the system. These recommendations range from critical (TLS/SSL encryption) to optional improvements based on your risk tolerance.

The most important recommendation is implementing TLS/SSL encryption for MQTT traffic, which protects against eavesdropping and man-in-the-middle attacks. The phase provides detailed guidance on generating certificates, configuring Mosquitto for TLS, and updating clients.

Additional topics include connection rate limiting (already implemented in Phase 2), setting up monitoring alerts for automated security notifications, maintaining system updates, and considering VPN alternatives like Tailscale or WireGuard for even stronger security models.

**Key Takeaways:**
- Understand the critical importance of TLS/SSL for MQTT
- Learn how to generate and configure TLS certificates
- Review connection rate limiting implementation
- Set up monitoring alerts for proactive security
- Establish system update procedures
- Evaluate VPN alternatives for enhanced security models

**For detailed step-by-step instructions, see [Phase 7: Advanced Security](ADVANCED_SECURITY.md)**

---

## Troubleshooting & Maintenance

### Troubleshooting

When issues arise with your bastion host configuration, systematic troubleshooting is essential. Common problems include SSH connection refusals from the local network (often due to firewall rules or SSH service status), MQTT connection failures from the Internet (typically port forwarding or firewall issues), persistent local network access from the Pi (firewall rule configuration errors), and package update failures (usually DNS or outbound firewall rules).

The troubleshooting guide provides step-by-step diagnostic procedures for each common issue, including how to check service status, verify firewall rules, test connectivity, and temporarily disable rules for testing purposes. Each troubleshooting scenario includes commands to run, expected outputs, and solutions for typical problems.

### Maintenance

Ongoing maintenance is crucial for keeping the bastion host secure and operational. Regular tasks include weekly monitoring of logs for security incidents, monthly system updates and certificate checks, quarterly security audits and configuration reviews, and annual disaster recovery testing.

The maintenance guide provides detailed checklists for each maintenance interval, including specific commands to run, what to look for, and how to address common findings. It also covers backup procedures, update strategies that minimize downtime, and documentation practices to ensure configuration changes are tracked.

**For comprehensive troubleshooting procedures and maintenance schedules, see [Troubleshooting and Maintenance Guide](TROUBLESHOOTING_MAINTENANCE.md)**

---

## Related Documents

This guide is part of a comprehensive documentation suite for the MQTT bastion host. Below are all related documents:

### Core Implementation Guides

- **[Network Discovery](NETWORK_DISCOVERY.md)** - Detailed procedures for discovering network configuration, identifying interfaces, determining subnets, and locating devices on your network

- **[Firewall Setup](FIREWALL_SETUP.md)** - Complete iptables configuration guide including rule creation, rate limiting, persistence configuration, and automatic startup

- **[SSH Hardening](SSH_HARDENING.md)** - SSH security configuration including key-based authentication, fail2ban setup, and MQTT broker protection

- **[Router Port Forwarding](ROUTER_PORT_FORWARDING.md)** - Router configuration for port forwarding, DHCP reservations, and external access setup

- **[Cloudflare DDNS Setup](CLOUDFLARE_DDNS_SETUP.md)** - Dynamic DNS configuration using Cloudflare and ddclient for stable hostname resolution with dynamic IP addresses

- **[Monitoring and Logging](MONITORING_AND_LOGGING.md)** - Comprehensive logging setup, real-time monitoring, log rotation, and security event analysis

- **[Testing and Verification](TESTING_VERIFICATION.md)** - Complete test suite for validating firewall rules, connectivity, and security measures

- **[Advanced Security](ADVANCED_SECURITY.md)** - TLS/SSL implementation, monitoring alerts, update procedures, and alternative security architectures

### Support Documentation

- **[Troubleshooting and Maintenance](TROUBLESHOOTING_MAINTENANCE.md)** - Common issues, diagnostic procedures, maintenance schedules, and best practices

### Integration Guides

- **[MQTT Bastion Tailscale Integration](MQTT_BASTION_TAILSCALE_INTEGRATION.md)** - Guide for integrating the MQTT bastion host with Tailscale VPN for enhanced security and simplified remote access

---

## Summary

You've now configured a Raspberry Pi 3 Model B as a secure MQTT broker bastion host with:

### What You Built

✅ **Network Isolation**
- Pi cannot access local network (firewall blocks RFC 1918 subnets)
- Limits blast radius if Pi compromised
- Logged and monitored

✅ **Controlled Access**
- MQTT accessible from Internet (port forwarding)
- SSH only from local network (firewall rule)
- Rate limiting prevents DoS

✅ **Strong Authentication**
- SSH key-based (no passwords)
- fail2ban protects against brute-force
- MQTT username/password with ACL

✅ **Monitoring & Logging**
- Firewall blocks logged
- MQTT connections logged
- Log rotation prevents disk fill

✅ **Persistence**
- Firewall rules survive reboot
- Services auto-start
- Configuration documented

### Security Posture

**Protected Against:**
- ✅ Lateral movement from compromised MQTT broker
- ✅ SSH brute-force attacks (fail2ban)
- ✅ Unauthorized MQTT access (authentication)
- ✅ Topic-level abuse (ACL)
- ✅ DoS attacks (rate limiting)

**Still Vulnerable To:**
- ⚠️ MQTT traffic interception (no TLS) - **IMPLEMENT TLS!**
- ⚠️ Credential theft via packet sniffing (no encryption)
- ⚠️ Zero-day explopts in Mosquitto
- ⚠️ Physical access to Pi

### Next Steps

1. **Monitor for 24-48 hours** - Ensure stability, watch logs
2. **Configure Shelly devices** - Point to your public IP
3. **Update Telegraf** - Subscribe to MQTT from Pi
4. **Implement TLS/SSL** - Critical for production use (see [Advanced Security](ADVANCED_SECURITY.md))
5. **Consider VPN** - Better long-term security (see [Advanced Security](ADVANCED_SECURITY.md))

### Getting Help

If issues arise:
1. Check [Troubleshooting and Maintenance Guide](TROUBLESHOOTING_MAINTENANCE.md)
2. Review logs: `/var/log/firewall/blocked.log`, `/var/log/mosquitto/mosquitto.log`
3. Verify firewall rules: `sudo iptables -L -v -n`
4. Test connectivity systematically (see [Testing and Verification](TESTING_VERIFICATION.md))

