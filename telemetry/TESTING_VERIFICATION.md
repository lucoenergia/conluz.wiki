# Testing and Verification

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: Monitoring and Logging](MONITORING_AND_LOGGING.md)** | **[Next: Advanced Security →](ADVANCED_SECURITY.md)**

---

This document covers **Phase 6** of the MQTT Bastion setup: Testing and Verification. This phase ensures all security controls and connectivity requirements are working correctly through systematic testing.

## Table of Contents

- [Objective](#objective)
- [Testing Strategy](#testing-strategy)
- [Test Cases](#test-cases)
  - [Test 6.1: Verify Firewall Rules](#test-61-verify-firewall-rules)
  - [Test 6.2: Test SSH from Local Network](#test-62-test-ssh-from-local-network-should-work)
  - [Test 6.3: Test Pi Cannot Access Local Network](#test-63-test-pi-cannot-access-local-network-should-fail)
  - [Test 6.4: Test Pi Can Access Internet](#test-64-test-pi-can-access-internet-should-work)
  - [Test 6.5: Test MQTT from Internet](#test-65-test-mqtt-from-internet-should-work)
  - [Test 6.6: Test MQTT from Local Network](#test-66-test-mqtt-from-local-network-should-work)
  - [Test 6.7: Verify Firewall Persistence](#test-67-verify-firewall-persistence-after-reboot)
- [Verification Checklist](#verification-checklist)
- [What's Next](#whats-next)

---

## Objective

Systematically verify all security controls and connectivity requirements.

## Testing Strategy

**Approach**: Test both positive (what should work) and negative (what should fail) cases.

**Test categories:**
1. Firewall rules (isolation)
2. SSH access (local only)
3. MQTT access (Internet + local)
4. Internet access (updates work)
5. Persistence (survives reboot)

---

## Test Cases

### Test 6.1: Verify Firewall Rules

**View all rules:**

```bash
sudo iptables -L -v -n
```

**What to check:**

1. **Default policies:**
```
Chain INPUT (policy DROP 0 packets, 0 bytes)
Chain FORWARD (policy DROP 0 packets, 0 bytes)
Chain OUTPUT (policy DROP 0 packets, 0 bytes)
```
- All policies should be DROP (whitelist approach)

2. **INPUT chain:**
```
Chain INPUT (policy DROP)
target     prot opt source           destination
ACCEPT     all  --  0.0.0.0/0        0.0.0.0/0     /* loopback */
ACCEPT     all  --  0.0.0.0/0        0.0.0.0/0     ctstate RELATED,ESTABLISHED
ACCEPT     tcp  --  192.168.1.0/24   0.0.0.0/0     tcp dpt:22 ctstate NEW
ACCEPT     tcp  --  0.0.0.0/0        0.0.0.0/0     tcp dpt:1883 ctstate NEW limit: avg 60/min burst 5
ACCEPT     icmp --  192.168.1.0/24   0.0.0.0/0     icmptype 8
```
- Check SSH source is your local subnet
- Check MQTT has rate limiting
- Check ping source is your local subnet

3. **OUTPUT chain:**
```
Chain OUTPUT (policy DROP)
target     prot opt source           destination
ACCEPT     all  --  0.0.0.0/0        0.0.0.0/0     /* loopback */
ACCEPT     all  --  0.0.0.0/0        0.0.0.0/0     ctstate RELATED,ESTABLISHED
LOG        all  --  0.0.0.0/0        10.0.0.0/8    LOG flags 0 level 4 prefix "BLOCKED-LOCAL-10: "
DROP       all  --  0.0.0.0/0        10.0.0.0/8
LOG        all  --  0.0.0.0/0        172.16.0.0/12 LOG flags 0 level 4 prefix "BLOCKED-LOCAL-172: "
DROP       all  --  0.0.0.0/0        172.16.0.0/12
LOG        all  --  0.0.0.0/0        192.168.0.0/16 LOG flags 0 level 4 prefix "BLOCKED-LOCAL-192: "
DROP       all  --  0.0.0.0/0        192.168.0.0/16
ACCEPT     udp  --  0.0.0.0/0        0.0.0.0/0     udp dpt:53 ctstate NEW
ACCEPT     tcp  --  0.0.0.0/0        0.0.0.0/0     tcp dpt:53 ctstate NEW
ACCEPT     udp  --  0.0.0.0/0        0.0.0.0/0     udp dpt:123 ctstate NEW
ACCEPT     tcp  --  0.0.0.0/0        0.0.0.0/0     tcp dpt:80 ctstate NEW
ACCEPT     tcp  --  0.0.0.0/0        0.0.0.0/0     tcp dpt:443 ctstate NEW
```
- Check all RFC 1918 subnets are logged and dropped
- Check DNS (53), NTP (123), HTTP (80), HTTPS (443) allowed

**View rule statistics:**

```bash
sudo iptables -L -v -n | head -50
```

The `-v` flag shows packet/byte counters for each rule.

Example:
```
Chain OUTPUT (policy DROP 42 packets, 2520 bytes)
 pkts bytes target     prot opt in out source    destination
    0     0 ACCEPT     all  --  *  lo  0.0.0.0/0 0.0.0.0/0
 1234  678K ACCEPT     all  --  *  *   0.0.0.0/0 0.0.0.0/0 ctstate RELATED,ESTABLISHED
   15   900 LOG        all  --  *  *   0.0.0.0/0 10.0.0.0/8
   15   900 DROP       all  --  *  *   0.0.0.0/0 10.0.0.0/8
```

- `pkts`: Number of packets matching this rule
- `bytes`: Total bytes matching this rule
- Non-zero on DROP rules = blocking is happening (good!)

### Test 6.2: Test SSH from Local Network (Should Work)

**From local network device:**

```bash
ssh user@192.168.1.100
```

**Expected**: ✅ Connection succeeds, login prompt appears

**If fails:**
- Check firewall allows SSH from local subnet:
  ```bash
  sudo iptables -L INPUT -v -n | grep 22
  ```
- Check SSH is running:
  ```bash
  sudo systemctl status sshd
  ```
- Check SSH logs:
  ```bash
  sudo tail -50 /var/log/auth.log
  ```

### Test 6.3: Test Pi Cannot Access Local Network (Should Fail)

**From the Pi, attempt to access local devices:**

**Test 1: Ping router**
```bash
ping -c 3 192.168.1.1
```

**Expected**: ❌ No response, times out

**Check logs:**
```bash
sudo tail /var/log/firewall/blocked.log
```

Should show:
```
BLOCKED-LOCAL-192: ... SRC=192.168.1.100 DST=192.168.1.1 PROTO=ICMP
```

**Test 2: HTTP access to local device**
```bash
curl --max-time 5 http://192.168.1.50
```

**Expected**: ❌ Timeout after 5 seconds

**Check logs:**
```bash
sudo tail /var/log/firewall/blocked.log
```

Should show TCP blocks to 192.168.1.50:80

**Test 3: SSH to local device**
```bash
ssh -o ConnectTimeout=5 user@192.168.1.50
```

**Expected**: ❌ "Connection timed out"

**Test 4: Access router web interface**
```bash
curl --max-time 5 http://192.168.1.1
```

**Expected**: ❌ Timeout

**Why these tests matter:**
- Proves network isolation works
- Confirms firewall blocking RFC 1918 subnets
- Shows logging captures blocked attempts

### Test 6.4: Test Pi Can Access Internet (Should Work)

**Test DNS resolution:**
```bash
nslookup google.com
```

**Expected**: ✅ Returns IP addresses for google.com

**If fails:**
- Check DNS firewall rules:
  ```bash
  sudo iptables -L OUTPUT -v -n | grep 53
  ```
- Check /etc/resolv.conf:
  ```bash
  cat /etc/resolv.conf
  ```
- Try public DNS:
  ```bash
  nslookup google.com 8.8.8.8
  ```

**Test HTTP access:**
```bash
curl -I http://deb.debian.org
```

**Expected**: ✅ HTTP 200 OK response

**Test HTTPS access:**
```bash
curl -I https://www.google.com
```

**Expected**: ✅ HTTP 200 OK or 301 redirect

**Test apt updates:**
```bash
sudo apt-get update
```

**Expected**: ✅ Package lists downloaded successfully

**If fails:**
- Check HTTP/HTTPS firewall rules:
  ```bash
  sudo iptables -L OUTPUT -v -n | grep -E '(80|443)'
  ```
- Check Internet connectivity:
  ```bash
  ping -c 3 8.8.8.8  # May fail if ICMP blocked
  traceroute 8.8.8.8  # Shows routing path
  ```

**Test NTP time sync:**
```bash
sudo systemctl status systemd-timesyncd
```

**Expected**: ✅ "Status: Synchronized"

```bash
timedatectl
```

**Expected**:
```
               Local time: Fri 2026-01-23 10:30:00 GMT
           Universal time: Fri 2026-01-23 10:30:00 UTC
                 RTC time: Fri 2026-01-23 10:30:00
                Time zone: Europe/London (GMT, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

### Test 6.5: Test MQTT from Internet (Should Work)

**Prerequisites:**
- Router port forwarding configured
- Public IP address known
- External device (phone on cellular, external server)

**From external device:**

**Install MQTT clients:**
```bash
# Debian/Ubuntu
sudo apt-get install mosquitto-clients

# macOS
brew install mosquitto

# Windows
# Download from https://mosquitto.org/download/
```

**Test publish:**
```bash
mosquitto_pub \
    -h <your-public-ip> \
    -p 1883 \
    -t "test/external" \
    -u shelly \
    -P <shelly-password> \
    -m "Hello from Internet" \
    -d  # Debug mode
```

**Expected**: ✅ Connection succeeds, message published

**Debug output shows:**
```
Client mosq-... sending CONNECT
Client mosq-... received CONNACK (0)
Client mosq-... sending PUBLISH
Client mosq-... sending DISCONNECT
```

**On Pi, verify message received:**

**Terminal 1 (Pi) - Subscribe:**
```bash
mosquitto_sub \
    -h localhost \
    -t "test/external" \
    -u telegraf_reader \
    -P <telegraf-password> \
    -v
```

**Terminal 2 (External device) - Publish:**
```bash
mosquitto_pub \
    -h <your-public-ip> \
    -p 1883 \
    -t "test/external" \
    -u shelly \
    -P <password> \
    -m "Test from Internet"
```

**Terminal 1 (Pi) should show:**
```
test/external Test from Internet
```

**Check Mosquitto logs:**
```bash
sudo tail /var/log/mosquitto/mosquitto.log
```

Should show:
```
New connection from <external-ip>:xxxxx on port 1883.
New client connected from <external-ip>:xxxxx as mosq-... (p2, c1, k60, u'shelly').
Client mosq-... disconnected.
```

**Common issues:**

1. **Connection refused**:
   - Port forwarding not configured
   - Router firewall blocking port 1883
   - Check from Pi: `sudo netstat -tlnp | grep 1883`

2. **Connection timeout**:
   - Wrong public IP address
   - ISP blocking port 1883 (rare)
   - Test with online port checker: https://www.yougetsignal.com/tools/open-ports/

3. **Not authorized**:
   - Wrong username/password
   - Check credentials: `sudo cat /etc/mosquitto/passwd | cut -d: -f1`

4. **Works from local but not Internet**:
   - Port forwarding not configured correctly
   - Testing from same network (router doesn't "hairpin")
   - Use truly external device (cellular data)

### Test 6.6: Test MQTT from Local Network (Should Work)

**From local network device:**

```bash
mosquitto_pub \
    -h 192.168.1.100 \
    -p 1883 \
    -t "test/local" \
    -u shelly \
    -P <password> \
    -m "Hello from LAN"
```

**Expected**: ✅ Connection succeeds

**Subscribe from Pi to verify:**
```bash
mosquitto_sub \
    -h localhost \
    -t "test/local" \
    -u telegraf_reader \
    -P <password> \
    -v
```

Should show: `test/local Hello from LAN`

### Test 6.7: Verify Firewall Persistence After Reboot

**Why this test?**
- Firewall rules stored in RAM
- Reboot clears RAM
- Without persistence, firewall disappears!
- This test ensures automatic reload works

**Perform test:**

```bash
# Save current iptables state
sudo iptables-save > /tmp/iptables-before.txt

# Reboot
sudo reboot
```

**After Pi boots, SSH back in:**

```bash
# Check rules loaded
sudo iptables-save > /tmp/iptables-after.txt

# Compare before and after
diff /tmp/iptables-before.txt /tmp/iptables-after.txt
```

**Expected**: No differences (or only minor like packet counters reset)

**Verify services started:**
```bash
sudo systemctl status mqtt-bastion-firewall.service
sudo systemctl status mosquitto
sudo systemctl status fail2ban
```

All should show `active`.

**Verify isolation still works:**
```bash
ping -c 3 192.168.1.1
```

**Expected**: ❌ Still times out (isolation persisted)

---

## Verification Checklist

After completing all phases, verify everything works:

### Network Isolation

- [ ] Pi cannot ping router (192.168.1.1)
- [ ] Pi cannot ping local devices (192.168.1.x)
- [ ] Pi cannot access local web services (curl http://192.168.1.x fails)
- [ ] Pi cannot SSH to local devices
- [ ] Blocked attempts logged in `/var/log/firewall/blocked.log`
- [ ] View logs: `sudo tail /var/log/firewall/blocked.log`

### Internet Access

- [ ] Pi can resolve DNS: `nslookup google.com`
- [ ] Pi can access HTTP: `curl http://deb.debian.org`
- [ ] Pi can access HTTPS: `curl https://www.google.com`
- [ ] Pi can update packages: `sudo apt-get update`
- [ ] Time is synchronized: `timedatectl`

### SSH Access

- [ ] Can SSH from local network: `ssh user@192.168.1.100`
- [ ] SSH uses key authentication (no password prompt)
- [ ] Cannot SSH from Internet (port 22 not forwarded)
- [ ] fail2ban is running: `sudo systemctl status fail2ban`
- [ ] fail2ban protects SSH: `sudo fail2ban-client status sshd`

### MQTT Access

- [ ] Can connect from Internet: `mosquitto_pub -h <public-ip> -p 1883 ...`
- [ ] Can connect from local network: `mosquitto_pub -h 192.168.1.100 -p 1883 ...`
- [ ] Authentication required (anonymous rejected)
- [ ] ACL enforced (shelly can write, telegraf_reader can read)
- [ ] Connections logged: `sudo tail /var/log/mosquitto/mosquitto.log`

### Firewall Persistence

- [ ] Rules survive reboot: `sudo reboot` then `sudo iptables -L`
- [ ] Firewall service auto-starts: `sudo systemctl status mqtt-bastion-firewall`
- [ ] Rules re-applied on boot

### Monitoring & Logging

- [ ] Firewall blocks logged: `sudo tail /var/log/firewall/blocked.log`
- [ ] MQTT connections logged: `sudo tail /var/log/mosquitto/mosquitto.log`
- [ ] Log rotation configured: `ls /etc/logrotate.d/`
- [ ] Disk usage monitored: `df -h`

### Security Services

- [ ] Mosquitto running: `sudo systemctl status mosquitto`
- [ ] fail2ban running: `sudo systemctl status fail2ban`
- [ ] SSH hardened: `sudo grep "^PasswordAuthentication no" /etc/ssh/sshd_config`
- [ ] Unattended upgrades enabled: `sudo systemctl status unattended-upgrades`

---

## What's Next

Once you have verified all tests pass and the checklist is complete, proceed to:

**[Phase 7: Advanced Security →](ADVANCED_SECURITY.md)**

This phase covers:
- Enabling TLS/SSL for MQTT (CRITICAL - highly recommended)
- Implementing client certificates
- Rate limiting enhancements
- IP allowlisting
- Security monitoring improvements

---

> **[⬅ Back to Main Guide](MQTT_BASTION_SETUP_GUIDE.md)** | **[← Previous: Monitoring and Logging](MONITORING_AND_LOGGING.md)** | **[Next: Advanced Security →](ADVANCED_SECURITY.md)**
