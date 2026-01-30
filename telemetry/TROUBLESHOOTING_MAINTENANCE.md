# Troubleshooting and Maintenance

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)**

## Table of Contents

- [Introduction](#introduction)
- [Troubleshooting](#troubleshooting)
  - [Issue: SSH Connection Refused from Local Network](#issue-ssh-connection-refused-from-local-network)
  - [Issue: MQTT Connection Refused from Internet](#issue-mqtt-connection-refused-from-internet)
  - [Issue: Pi Can Still Access Local Network](#issue-pi-can-still-access-local-network)
  - [Issue: apt Updates Fail](#issue-apt-updates-fail)
  - [Issue: Firewall Rules Lost After Reboot](#issue-firewall-rules-lost-after-reboot)
  - [Issue: High CPU or Memory Usage](#issue-high-cpu-or-memory-usage)
- [Maintenance](#maintenance)
  - [Weekly Tasks](#weekly-tasks)
  - [Monthly Tasks](#monthly-tasks)
  - [Quarterly Tasks](#quarterly-tasks)
  - [Annual Tasks](#annual-tasks)

---

## Introduction

This document provides comprehensive troubleshooting guidance and ongoing maintenance procedures for the MQTT Bastion Host setup. It covers common issues you may encounter during operation, their diagnostic steps, causes, and solutions. The maintenance section outlines regular tasks to keep your bastion host secure and running optimally.

For setup instructions and architecture details, refer to the [main MQTT Bastion Setup Guide](MQTT_BASTION_SETUP_GUIDE.md).

---

## Troubleshooting

### Issue: SSH Connection Refused from Local Network

**Symptoms:** Cannot SSH to Pi from local device

**Diagnostic steps:**

1. **Verify firewall allows SSH from local subnet:**
   ```bash
   sudo iptables -L INPUT -v -n | grep 22
   ```
   Should show ACCEPT rule for source 192.168.1.0/24 (your subnet)

2. **Verify SSH is running:**
   ```bash
   sudo systemctl status sshd
   ```
   Should show `active (running)`

3. **Check if SSH is listening:**
   ```bash
   sudo netstat -tlnp | grep :22
   ```
   Should show `0.0.0.0:22` and `:::22` LISTEN

4. **Check SSH logs:**
   ```bash
   sudo tail -50 /var/log/auth.log
   ```
   Look for connection attempts and errors

**Common causes:**

- **Wrong IP address**: Pi IP changed, use `ip addr show` to verify
- **Firewall subnet mismatch**: LOCAL_SUBNET in script doesn't match your network
- **SSH not running**: `sudo systemctl start sshd`
- **Key permissions**: `chmod 600 ~/.ssh/id_ed25519` on client

### Issue: MQTT Connection Refused from Internet

**Symptoms:** External clients cannot connect to MQTT broker

**Diagnostic steps:**

1. **Verify Mosquitto is listening:**
   ```bash
   sudo netstat -tlnp | grep 1883
   ```
   Should show `0.0.0.0:1883` LISTEN

2. **Verify firewall allows MQTT:**
   ```bash
   sudo iptables -L INPUT -v -n | grep 1883
   ```
   Should show ACCEPT rule

3. **Check Mosquitto is running:**
   ```bash
   sudo systemctl status mosquitto
   ```

4. **Verify public IP:**
   ```bash
   curl ifconfig.me
   ```
   Make sure using correct public IP

5. **Check router port forwarding:**
   - Log into router admin
   - Verify rule: External 1883 → 192.168.1.100:1883
   - Verify rule is enabled

6. **Test from truly external network:**
   - Use phone on cellular (not WiFi)
   - Many routers don't support "hairpinning" (accessing public IP from inside network)

7. **Check Mosquitto logs:**
   ```bash
   sudo tail -50 /var/log/mosquitto/mosquitto.log
   ```

8. **Use online port checker:**
   - Visit: https://www.yougetsignal.com/tools/open-ports/
   - Enter public IP and port 1883
   - Should show "Open"

**Common causes:**

- **Port forwarding not configured:** Add rule in router
- **Wrong internal IP:** Pi IP changed, update port forwarding rule
- **ISP blocks port 1883:** Rare, but some ISPs block common ports (try 8883)
- **Double NAT:** Router behind modem/router (check with ISP)
- **Firewall rule typo:** Check iptables rules carefully

### Issue: Pi Can Still Access Local Network

**Symptoms:** Isolation not working, Pi can ping/access local devices

**Diagnostic steps:**

1. **Verify OUTPUT chain has DROP rules:**
   ```bash
   sudo iptables -L OUTPUT -v -n
   ```
   Should show DROP rules for 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16

2. **Check default OUTPUT policy:**
   ```bash
   sudo iptables -L -v -n | grep "Chain OUTPUT"
   ```
   Should show `policy DROP`

3. **Check for ESTABLISHED connections:**
   ```bash
   sudo netstat -tun | grep 192.168.1
   ```
   If connections already established before firewall applied, they'll remain

4. **Reboot to ensure clean state:**
   ```bash
   sudo reboot
   ```
   After reboot, try accessing local device again

5. **Check firewall script variables:**
   ```bash
   grep LOCAL_SUBNET /usr/local/bin/mqtt-bastion-firewall.sh
   ```
   Verify matches your network

**Common causes:**

- **Firewall not applied:** Run `sudo /usr/local/bin/mqtt-bastion-firewall.sh`
- **ESTABLISHED connections:** Reboot to clear
- **Wrong subnet in script:** Edit LOCAL_SUBNET variable
- **Rules not saved:** `sudo netfilter-persistent save`

### Issue: apt Updates Fail

**Symptoms:** Cannot download package updates

**Diagnostic steps:**

1. **Verify DNS works:**
   ```bash
   nslookup deb.debian.org
   ```
   Should resolve to IP addresses

2. **Verify HTTP/HTTPS allowed in firewall:**
   ```bash
   sudo iptables -L OUTPUT -v -n | grep -E '(80|443)'
   ```
   Should show ACCEPT rules for ports 80 and 443

3. **Test manual download:**
   ```bash
   curl -I http://deb.debian.org
   curl -I https://deb.debian.org
   ```
   Should return HTTP 200 OK

4. **Check Internet connectivity:**
   ```bash
   ping -c 3 8.8.8.8
   ```
   (May fail if ICMP blocked, that's okay)

5. **Check /etc/apt/sources.list:**
   ```bash
   cat /etc/apt/sources.list
   ```
   Verify repositories are not using local network mirrors

**Common causes:**

- **DNS failure:** Change to 8.8.8.8 in `/etc/resolv.conf`
- **HTTP/HTTPS not allowed:** Check OUTPUT rules
- **Local mirror configured:** Edit `/etc/apt/sources.list` to use Internet mirrors
- **ESTABLISHED rule missing:** Check firewall script

### Issue: Firewall Rules Lost After Reboot

**Symptoms:** After reboot, firewall rules disappear

**Diagnostic steps:**

1. **Check if iptables-persistent installed:**
   ```bash
   dpkg -l | grep iptables-persistent
   ```

2. **Check if rules saved:**
   ```bash
   sudo cat /etc/iptables/rules.v4 | head -20
   ```
   Should show iptables rules

3. **Check systemd service:**
   ```bash
   sudo systemctl status mqtt-bastion-firewall.service
   ```
   Should be `enabled` and `active`

4. **Check netfilter-persistent service:**
   ```bash
   sudo systemctl status netfilter-persistent
   ```
   Should be `enabled` and `loaded`

**Solutions:**

1. **Save rules manually:**
   ```bash
   sudo netfilter-persistent save
   ```

2. **Enable services:**
   ```bash
   sudo systemctl enable mqtt-bastion-firewall.service
   sudo systemctl enable netfilter-persistent
   ```

3. **Reapply rules:**
   ```bash
   sudo /usr/local/bin/mqtt-bastion-firewall.sh
   sudo netfilter-persistent save
   ```

### Issue: High CPU or Memory Usage

**Symptoms:** Pi slow, high load average

**Diagnostic steps:**

1. **Check CPU and memory:**
   ```bash
   top
   # Press 'q' to quit
   ```
   Look for processes using high CPU/memory

2. **Check Mosquitto stats:**
   ```bash
   sudo systemctl status mosquitto
   ```
   Check memory usage in status output

3. **Count MQTT connections:**
   ```bash
   sudo grep "New connection" /var/log/mosquitto/mosquitto.log | \
       tail -1000 | wc -l
   ```

4. **Check for DoS attack:**
   ```bash
   sudo grep "New connection" /var/log/mosquitto/mosquitto.log | \
       tail -1000 | awk '{print $6}' | sort | uniq -c | sort -rn
   ```
   High connection count from single IP = possible attack

**Solutions:**

1. **Verify rate limiting working:**
   ```bash
   sudo iptables -L INPUT -v -n | grep 1883
   ```
   Check packet/byte counters

2. **Add more aggressive rate limit:**
   Edit firewall script:
   ```bash
   --limit 30/min --limit-burst 10
   ```

3. **Restart Mosquitto:**
   ```bash
   sudo systemctl restart mosquitto
   ```

4. **Ban attacking IP:**
   ```bash
   sudo iptables -I INPUT -s <attacker-ip> -j DROP
   sudo netfilter-persistent save
   ```

---

## Maintenance

### Weekly Tasks

**1. Review firewall logs**
```bash
sudo tail -100 /var/log/firewall/blocked.log
```
Look for:
- Unusual patterns
- High block rates
- Unknown destination IPs

**2. Check fail2ban status**
```bash
sudo fail2ban-client status sshd
```
Review banned IPs, investigate if unexpected.

**3. Verify MQTT broker health**
```bash
sudo systemctl status mosquitto
# Check memory usage, uptime
```

**4. Review MQTT logs**
```bash
sudo tail -50 /var/log/mosquitto/mosquitto.log
```
Look for:
- Failed authentication attempts
- Unusual connection sources
- Error messages

### Monthly Tasks

**1. Update system**
```bash
sudo apt-get update
sudo apt-get upgrade
```
Or if using unattended-upgrades, verify:
```bash
sudo apt-get dist-upgrade  # For major updates
```

**2. Review Mosquitto logs for patterns**
```bash
# Connection frequency by IP
sudo grep "New connection" /var/log/mosquitto/mosquitto.log | \
    awk '{print $6}' | sort | uniq -c | sort -rn | head -20
```

**3. Check disk usage**
```bash
df -h
du -sh /var/log/
```

**4. Verify firewall rules still effective**
```bash
# Try to access local network
ping -c 3 192.168.1.1
# Should fail

# Verify logged
sudo tail /var/log/firewall/blocked.log
```

**5. Test MQTT from Internet**
Verify external access still works (public IP may have changed).

### Quarterly Tasks

**1. Rotate MQTT passwords**
```bash
sudo mosquitto_passwd /etc/mosquitto/passwd shelly
sudo mosquitto_passwd /etc/mosquitto/passwd telegraf_reader
sudo systemctl reload mosquitto
```
Update passwords in all clients (Shelly devices, Telegraf, etc.)

**2. Review SSH authorized keys**
```bash
cat ~/.ssh/authorized_keys
```
Remove any keys for devices no longer used.

**3. Check for Mosquitto security updates**
```bash
apt-cache policy mosquitto
```
Check if newer version available with security fixes.

**4. Review and update firewall rules**
Any services added/removed? Update script accordingly.

**5. Backup configuration**
```bash
sudo tar czf ~/mqtt-bastion-backup-$(date +%Y%m%d).tar.gz \
    /etc/mosquitto/ \
    /usr/local/bin/mqtt-bastion-firewall.sh \
    /etc/systemd/system/mqtt-bastion-firewall.service \
    /etc/iptables/rules.v4 \
    /etc/fail2ban/jail.local \
    /etc/ssh/sshd_config
```

Store backup off-Pi (upload to cloud, copy to another machine).

### Annual Tasks

**1. Review security architecture**
- Is TLS/SSL implemented yet?
- Should you switch to VPN?
- Are there new security threats?

**2. Update SSH keys**
Generate new SSH keys, update all devices.

**3. Review logs for long-term patterns**
Any persistent attackers? Geographic patterns? Time-based patterns?

**4. Test disaster recovery**
- Restore from backup
- Verify can rebuild from documentation

---

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)**
