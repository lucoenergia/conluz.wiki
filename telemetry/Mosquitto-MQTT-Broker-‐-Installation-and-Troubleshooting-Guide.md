# PART 1: Fresh Installation Guide (From Scratch)                                                                                                                               
                                                                                                                                                                               
 This guide provides complete steps to install Mosquitto MQTT broker on Raspberry Pi with authentication and ACL from scratch.                                                 
                                                                                                                                                                               
## Prerequisites                                                                                                                                                                 
                                                                                                                                                                               
 - Raspberry Pi 3 Model B (or compatible)                                                                                                                                      
 - Raspbian Lite 64-bit (or similar Debian-based OS)                                                                                                                           
 - Root/sudo access                                                                                                                                                            
 - Internet connection                                                                                                                                                         
                                                                                                                                                                               
## Installation Steps                                                                                                                                                            
                                                                                                                                                                               
### Step 1: Update System and Install Mosquitto                                                                                                                                   

```                                                                                                                                                                               
sudo apt-get update
sudo apt-get install -y mosquitto mosquitto-clients
```
                                                                                                                            
 Verify installation:                                                                                                                                                          
```
mosquitto -h                                                                                                                                                                  
systemctl status mosquitto
```
                                                                                                                                                                               
 Expected: Help text showing Mosquitto version, service should be loaded (may be running with default config).                                                                 
                                                                                                                                                                               
### Step 2: Stop Default Service                                                                                                                                                  
                                                                                                                                                                               
`sudo systemctl stop mosquitto`
                                                                                                                                                                               
 We'll configure it properly before starting.                                                                                                                                  
                                                                                                                                                                               
### Step 3: Create Password File with Users                                                                                                                                       
                                                                                                                                                                               
 Create the password file and add the first user (`shelly`):                                                                                                                     
                                                                                                                                                                               
`sudo mosquitto_passwd -c /etc/mosquitto/passwd shelly`
                                                                                                                                                                               
 You'll be prompted to enter a password twice. The `-c` flag creates a new file.                                                                                                 
                                                                                                                                                                               
 Important: Use `-c` only for the FIRST user! It overwrites the file.                                                                                                            
                                                                                                                                                                               
 Add the second user (`telegraf_reader`):                                                                                                                                        
                                                                                                                                                                               
`sudo mosquitto_passwd /etc/mosquitto/passwd telegraf_reader`
                                                                                                                                                                               
 Note: No `-c` flag this time - this appends to the existing file.                                                                                                               
                                                                                                                                                                               
 Verify users were created:                                                                                                                                                    
`sudo cat /etc/mosquitto/passwd | cut -d: -f1`
                                                                                                                                                                               
 Expected output:                                                                                                                                                              
 `shelly`                                                                                                                                                                        
 `telegraf_reader`                                                                                                                                                               
                                                                                                                                                                               
### Step 4: Set Password File Permissions                                                                                                                                         
                                    
```                                                                                                                                           
sudo chown mosquitto:mosquitto /etc/mosquitto/passwd
sudo chmod 600 /etc/mosquitto/passwd
```
                                                                                                                                                                               
 Verify permissions:                                                                                                                                                           
`ls -la /etc/mosquitto/passwd`
                                                                                                                                                                               
 Expected: `-rw------- 1 mosquitto mosquitto [size] [date] /etc/mosquitto/passwd`                                                                                                
                                                                                                                                                                               
### Step 5: Create ACL File                                                                                                                                                       
                                                                                                                                                                               
 Create the ACL (Access Control List) file:                                                                                                                                    
   
```                                                                                                                                                                            
sudo tee /etc/mosquitto/acl > /dev/null << 'EOF'                                                                                                                              
user shelly                                                                                                                                                                   
topic write shelly/#                                                                                                                                                          
                                                                                                                                                                               
user telegraf_reader                                                                                                                                                          
topic read shelly/#                                                                                                                                                           
EOF                                                                                                                                                                           
```
                                                                                                                                                                            
 What this does:                                                                                                                                                               
 - User `shelly` can write (publish) to any topic under `shelly/` (e.g., `shelly/device1/power`, `shelly/device2/status`)                                                              
 - User `telegraf_reader` can read (subscribe) to any topic under `shelly/`                                                                                                        
 - No other access is permitted                                                                                                                                                
                                                                                                                                                                               
 Verify ACL file:                                                                                                                                                              
`sudo cat /etc/mosquitto/acl`
                                                                                                                                                                               
### Step 6: Set ACL File Permissions                                                                                                                                              

```                                                                                                                                                                               
sudo chown mosquitto:mosquitto /etc/mosquitto/acl                                                                                                                             
sudo chmod 600 /etc/mosquitto/acl                                                                                                                                             
```
                                                                                                                                                                               
 Verify permissions:                                                                                                                                                           
`ls -la /etc/mosquitto/acl`
                                                                                                                                                                               
 Expected: `-rw------- 1 mosquitto mosquitto [size] [date] /etc/mosquitto/acl`                                                                                                   
                                                                                                                                                                               
### Step 7: Create Mosquitto Configuration                                                                                                                                        
                                                                                                                                                                               
 Create a single, consolidated configuration file:                                                                                                                             

```                                                                                                                                                                               
 sudo tee /etc/mosquitto/conf.d/default.conf > /dev/null << 'EOF'                                                                                                              
 listener 1883                                                                                                                                                                 
 allow_anonymous false                                                                                                                                                         
 password_file /etc/mosquitto/passwd                                                                                                                                           
 acl_file /etc/mosquitto/acl                                                                                                                                                   
 EOF                                                                                                                                                                           
```
                                                                                                                                                                               
 Configuration explained:                                                                                                                                                      
 - listener 1883 - Listen on port 1883 (standard MQTT port) on all interfaces                                                                                                  
 - allow_anonymous false - Require authentication                                                                                                                              
 - password_file /etc/mosquitto/passwd - Path to password file                                                                                                                 
 - acl_file /etc/mosquitto/acl - Path to ACL file                                                                                                                              
                                                                                                                                                                               
 Verify configuration:                                                                                                                                                         
 `cat /etc/mosquitto/conf.d/default.conf`                                                                                                                                        
                                                                                                                                                                               
### Step 8: Test Configuration                                                                                                                                                    
                                                                                                                                                                               
 Test that the configuration is valid before starting the service:                                                                                                             
                                                                                                                                                                               
 `sudo mosquitto -c /etc/mosquitto/mosquitto.conf -v`                                                                                                                            
                                                                                                                                                                               
 Expected output (after a few seconds):      
```                                                                                                                                  
 [timestamp]: mosquitto version X.X.X starting                                                                                                                                 
 [timestamp]: Config loaded from /etc/mosquitto/mosquitto.conf                                                                                                                 
 [timestamp]: Loading config file /etc/mosquitto/conf.d/default.conf                                                                                                           
 [timestamp]: Opening ipv4 listen socket on port 1883.                                                                                                                         
 [timestamp]: Opening ipv6 listen socket on port 1883.                                                                                                                         
 [timestamp]: mosquitto version X.X.X running
```                                                                                                                                  
                                                                                                                                                                               
 Critical checks:                                                                                                                                                              
 - ✅ NO "Address already in use" error                                                                                                                                        
 - ✅ NO permission errors                                                                                                                                                     
 - ✅ Opens IPv4 socket ONCE                                                                                                                                                   
 - ✅ Opens IPv6 socket ONCE                                                                                                                                                   
 - ✅ Shows "running" status                                                                                                                                                   
                                                                                                                                                                               
 Press Ctrl+C to stop the test.                                                                                                                                                
                                                                                                                                                                               
### Step 9: Start and Enable Service                                                                                                                                              
    
```                                                                                                                                                                           
 sudo systemctl enable mosquitto                                                                                                                                               
 sudo systemctl start mosquitto                                                                                                                                                
```
                                                                                                                                                                               
 Verify service is running:                                                                                                                                                    
 `sudo systemctl status mosquitto`                                                                                                                                               
                                                                                                                                                                               
 Expected: Active: `active (running)` with green indicator.                                                                                                                      
                                                                                                                                                                               
### Step 10: Verify Logs                                                                                                                                                          
                                                                                                                                                                               
 `sudo tail -20 /var/log/mosquitto/mosquitto.log`                                                                                                                                
                                                                                                                                                                               
 Expected to see:                                                                                                                                                              
 - Version starting                                                                                                                                                            
 - Config loaded                                                                                                                                                               
 - Opening IPv4 and IPv6 sockets (one of each)                                                                                                                                 
 - "mosquitto version X.X.X running"                                                                                                                                           
 - NO errors                                                                                                                                                                   
                                                                                                                                                                               
### Step 11: Test MQTT Connectivity                                                                                                                                               
                                                                                                                                                                               
 Terminal 1 - Start subscriber (`telegraf_reader` reads from `shelly/#`):                                                                                                          
 `mosquitto_sub -h localhost -t "shelly/test" -u telegraf_reader -P <telegraf_password> -v`                                                                                      
                                                                                                                                                                               
 Leave this running.                                                                                                                                                           
                                                                                                                                                                               
 Terminal 2 - Publish message (`shelly` writes to `shelly/#`):                                                                                                                     
 `mosquitto_pub -h localhost -t "shelly/test" -u shelly -P <shelly_password> -m "Hello from Shelly!"`                                                                            
                                                                                                                                                                               
 Expected result: Terminal 1 should display:                                                                                                                                   
 `shelly/test Hello from Shelly!`                                                                                                                                                
                                                                                                                                                                               
### Step 12: Test ACL Restrictions                                                                                                                                                
                                                                                                                                                                               
 Verify that ACL rules are enforced:                                                                                                                                           
                                                                                                                                                                               
 Test 1: Shelly cannot read (subscribe)                                                                                                                                        
 `mosquitto_sub -h localhost -t "shelly/test" -u shelly -P <shelly_password> -v`                                                                                                 
                                                                                                                                                                               
 Expected: Connection error: `Connection Refused: not authorised.`                                                                                                               
                                                                                                                                                                               
 Test 2: Telegraf cannot write (publish)                                                                                                                                       
 `mosquitto_pub -h localhost -t "shelly/test" -u telegraf_reader -P <telegraf_password> -m "test"`                                                                               
                                                                                                                                                                               
 Expected: Message appears to send, but check mosquitto logs:                                                                                                                  
 `sudo tail /var/log/mosquitto/mosquitto.log`                                                                                                                                    
                                                                                                                                                                               
 Should show: ACL denied write access                                                                                                                                          
                                                                                                                                                                               
 Test 3: Wrong topic prefix fails                                                                                                                                              
 `mosquitto_pub -h localhost -t "other/topic" -u shelly -P <shelly_password> -m "test"`                                                                                          
                                                                                                                                                                               
 Expected: ACL denial in logs (shelly can only write to `shelly/#`)                                                                                                              
                                                                                                                                                                               
 Installation Complete!                                                                                                                                                        
                                                                                                                                                                               
 Your Mosquitto broker is now running with:                                                                                                                                    
 - ✅ Two users: `shelly` (publisher) and `telegraf_reader` (subscriber)                                                                                                           
 - ✅ Authentication required                                                                                                                                                  
 - ✅ ACL restricting access by user and topic                                                                                                                                 
 - ✅ Persistence enabled                                                                                                                                                      
 - ✅ Listening on port 1883                                                                                                                                                   
                                                                                                                                                                               
 Managing Users After Installation                                                                                                                                             
                                                                                                                                                                               
 Add a new user:                                                                                                                                                               
                                                                                                                                                                               
 `sudo mosquitto_passwd /etc/mosquitto/passwd <new_username>`                                                                                                                    
                                                                                                                                                                               
 Delete a user:                                                                                                                                                                
                                                                                                                                                                               
 `sudo mosquitto_passwd -D /etc/mosquitto/passwd <username>`                                                                                                                     
                                                                                                                                                                               
 Change a password:                                                                                                                                                            
                                                                                                                                                                               
 `sudo mosquitto_passwd /etc/mosquitto/passwd <username>`                                                                                                                        
                                                                                                                                                                               
 List all users:                                                                                                                                                               
                                                                                                                                                                               
 `sudo cat /etc/mosquitto/passwd | cut -d: -f1`                                                                                                                                  
                                                                                                                                                                               
 After modifying users: No restart needed, but you MUST reload:                                                                                                                 
 `sudo systemctl reload mosquitto`                                                                                                                                               
                                                                                                                                                                               
 Modifying ACL Rules                                                                                                                                                           
                                                                                                                                                                               
 Edit the ACL file:                                                                                                                                                            
 `sudo nano /etc/mosquitto/acl`                                                                                                                                                  
                                                                                                                                                                               
 Common patterns:
```                                                                                                                                                              
 # Allow read and write                                                                                                                                                        
 user username                                                                                                                                                                 
 topic readwrite topic/path/#                                                                                                                                                  
                                                                                                                                                                               
 # Allow only specific topic                                                                                                                                                   
 user username                                                                                                                                                                 
 topic read exact/topic/name                                                                                                                                                   
                                                                                                                                                                               
 # Pattern matching                                                                                                                                                            
 user username                                                                                                                                                                 
 topic write devices/%u/#    # %u is replaced with username                                                                                                                    
```
                                                                                                                                                                               
 After editing, reload:                                                                                                                                                        
 `sudo systemctl reload mosquitto`                                                                                                                                               
                                                                                                                                                                               
## Integration with Conluz Application                                                                                                                                           
                                                                                                                                                                               
 For the Conluz energy management application, configure these environment variables:                                                                                          

```                                                                                                                                                                               
 CONLUZ_MQTT_SERVER_URI="tcp://localhost:1883"                                                                                                                                 
 CONLUZ_MQTT_SERVER_USERNAME="telegraf_reader"                                                                                                                                 
 CONLUZ_MQTT_SERVER_PASSWORD="<telegraf_password>"                                                                                                                             
 CONLUZ_MQTT_SERVER_TOPIC_PREFIX="shelly"                                                                                                                                      
```
                                                                                                                                                                              
 Shelly devices should publish to: `shelly/<device_id>/<channel>/emeter/<meter>/power`                                                                                           
                                                                                                                                                                               
 ---                                                                                                                                                                           
# PART 2: Troubleshooting Guide (Existing Installation Issues)                                                                                                                  
                                                                                                                                                                               
## Mosquitto MQTT broker fails to start
                                                                                                                                                                               
### Problem Summary                                                                                                                                                               
                                                                                                                                                                               
 Mosquitto MQTT broker fails to start on Raspberry Pi 3 Model B running Raspbian Lite 64.                                                                                      
                                                                                                                                                                               
 Multiple Issues Identified:                                                                                                                                                   
                                                                                                                                                                               
 1. Password File Permissions                                                                                                                                     
   - Issue: `-rw------- 1 root root` - mosquitto user couldn't read it                                                                                                           
   - Mitigation: Fix it by changing ownership to `mosquitto:mosquitto`                                                                                                                
 2. Duplicate Persistence Configuration
   - Issue: `persistence true` defined in more than one locations:                                                                                                                                                                                                                                                  
   - Impact: Causes Mosquitto to attempt binding to port 1883 twice                                                                                                            
   - Error: `Error: Address already in use`
   - Mitigation: Remove persistence configuration duplication.

 3. ACL File Permission Issues
   - Issue: `/etc/mosquitto/acl` has incorrect permissions and ownership                                                                                                         
   - Warnings in log:                                                                                                                                                          
     - "File /etc/mosquitto/acl has world readable permissions"                                                                                                              
     - "File /etc/mosquitto/acl owner is not mosquitto"                                                                                                                        
     - "File /etc/mosquitto/acl group is not mosquitto"                                                                                                                        
                                                                                                                                                                               
### Clean Reinstall Approach                                                                                                                                             
                                                                                                                                                                               
 If you see there are multiple configuration issues that you are not able to solve you can try to perform a clean uninstall and reinstall while preserving authentication files.                                                                                                                                                                                                                                                                                                                                                                                                                    
                                                                                                                                                                               
Step 1: Backup Authentication Files

Critical: Save your password and ACL files before uninstalling.

```
sudo cp /etc/mosquitto/passwd ~/mosquitto-passwd.backup                                                                                                                       
sudo cp /etc/mosquitto/acl ~/mosquitto-acl.backup
```

Verify backups exist:                                                                                                                                                         
`ls -la ~/mosquitto-*.backup`

Expected: Two files showing your backups with today's date.

Step 2: Stop and Disable Service

```
sudo systemctl stop mosquitto                                                                                                                                                 
sudo systemctl disable mosquitto
```

Verify service is stopped:                                                                                                                                                    
`sudo systemctl status mosquitto`

Expected: Active: inactive (dead)

Step 3: Completely Uninstall Mosquitto

```
sudo apt-get purge -y mosquitto mosquitto-clients                                                                                                                             
sudo apt-get autoremove -y
```

What this does:
- purge: Removes packages AND configuration files
- autoremove: Removes unused dependencies

Step 4: Remove All Configuration and Data

```
sudo rm -rf /etc/mosquitto                                                                                                                                                    
sudo rm -rf /var/lib/mosquitto                                                                                                                                                
sudo rm -rf /var/log/mosquitto
```

Verify clean slate:
```                                                                                                                                                           
ls -la /etc/mosquitto 2>&1                                                                                                                                                    
ls -la /var/lib/mosquitto 2>&1
```

Expected: "No such file or directory" errors.

Step 5: Fresh Install

```
sudo apt-get update                                                                                                                                                           
sudo apt-get install -y mosquitto mosquitto-clients
```

Verify installation:
```                                                                                                                                                          
mosquitto -h                                                                                                                                                                  
systemctl status mosquitto
```

Expected: Help text showing version, and service loaded (may be running or not).

Step 6: Stop Default Service

The fresh installation may auto-start Mosquitto with default config. Stop it:

`sudo systemctl stop mosquitto`

Step 7: Restore Authentication Files

```
sudo cp ~/mosquitto-passwd.backup /etc/mosquitto/passwd                                                                                                                       
sudo cp ~/mosquitto-acl.backup /etc/mosquitto/acl                                                                                                                             
sudo chown mosquitto:mosquitto /etc/mosquitto/passwd /etc/mosquitto/acl                                                                                                       
sudo chmod 600 /etc/mosquitto/passwd /etc/mosquitto/acl
```

Verify restoration:                                                                                                                                                           
`ls -la /etc/mosquitto/passwd /etc/mosquitto/acl`

Expected: Both files owned by `mosquitto:mosquitto` with `600` permissions.

Step 8: Create Minimal Configuration

Create a single, clean configuration file with all settings:

```
sudo tee /etc/mosquitto/conf.d/default.conf > /dev/null << 'EOF'                                                                                                              
listener 1883                                                                                                                                                                 
allow_anonymous false                                                                                                                                                         
password_file /etc/mosquitto/passwd                                                                                                                                           
acl_file /etc/mosquitto/acl
EOF
```

Verify configuration:                                                                                                                                                         
`cat /etc/mosquitto/conf.d/default.conf`

Step 9: Test Configuration

Test the configuration before starting the service:

`sudo mosquitto -c /etc/mosquitto/mosquitto.conf -v`

Let it run for a few seconds. Expected output:
- Loading config files
- Opening IPv4 listen socket (once)
- Opening IPv6 listen socket (once)
- NO "Address already in use" error

Press Ctrl+C to stop.

Step 10: Start and Enable Service

```
sudo systemctl enable mosquitto                                                                                                                                               
sudo systemctl start mosquitto
```

Step 11: Verify Service is Running

`sudo systemctl status mosquitto`

Expected: Active: active (running) with no error messages.

Step 12: Check Logs for Clean Startup

`sudo tail -20 /var/log/mosquitto/mosquitto.log`

Expected to see:
- mosquitto version X.X.X starting
- Config loaded from /etc/mosquitto/mosquitto.conf
- Opening ipv4 listen socket on port 1883 (ONCE)
- Opening ipv6 listen socket on port 1883 (ONCE)
- NO "Error: Address already in use"
- NO permission warnings

Step 13: Test MQTT Connectivity

Get a username from your password file:                                                                                                                                       
`sudo cat /etc/mosquitto/passwd | cut -d: -f1 | head -1`

Test subscription (replace <username> and <password>):                                                                                                                        
`mosquitto_sub -h localhost -t test/topic -u <username> -P <password> -v`

In another terminal, test publishing:                                                                                                                                         
`mosquitto_pub -h localhost -t test/topic -u <username> -P <password> -m "test message"`

Expected: The subscribe terminal should show: test/topic test message

Verification Checklist

The reinstallation is successful when ALL of these are true:

- ✅ systemctl status mosquitto shows Active: active (running)
- ✅ No "Address already in use" errors in logs
- ✅ No permission warnings about ACL or password files in logs
- ✅ Only ONE attempt to open IPv4 port in logs
- ✅ Only ONE attempt to open IPv6 port in logs (total of 2 socket openings, not 3)
- ✅ Service stays running without restarts for at least 5 minutes
- ✅ MQTT clients can connect and authenticate with existing credentials
- ✅ Test publish/subscribe works successfully                                                                                                                                           
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       
# About File Permissions                                                                                                                                                        
                                                                                                                                                                               
 - The password file is created using mosquitto_passwd utility                                                                                                                 
 - Users in the password file use bcrypt hashing for security                                                                                                                  
 - ACL file defines which users can access which topics                                                                                                                        
 - Both files must be readable by the mosquitto user (uid=102, gid=105)                                                                                                        
 - Security best practice: 600 permissions (owner read/write only)                                                                                                             
                                                                                                                                                                                                                                                            
                                                                                                                                                                               
# Best Practices for Configuration                                                                                                                                       
                                                                                                                                                                               
 1. Use a single consolidated config file in `/etc/mosquitto/conf.d/` instead of splitting across multiple files                                                                 
 2. Test configuration before restarting service: `sudo mosquitto -c /etc/mosquitto/mosquitto.conf -v`                                                                           
 3. Check logs immediately after changes: `sudo tail -f /var/log/mosquitto/mosquitto.log`                                                                                        
 4. Keep backups of working configuration: `sudo cp /etc/mosquitto/conf.d/default.conf /etc/mosquitto/conf.d/default.conf.backup`                                                
                                                                                                                                                                               
# Rollback Plan                                                                                                                                                                 
                                                                                                                                                                               
 If the fresh installation has issues:                                                                                                                                         
                                                                                                                                                                               
## Scenario 1: Service Won't Start After Reinstall                                                                                                                               
                                                                                                                                                                               
 1. Check logs for specific error:   
```                                                                                                                                          
 sudo journalctl -u mosquitto.service -n 50 --no-pager                                                                                                                         
 sudo tail -30 /var/log/mosquitto/mosquitto.log                                                                                                                                
```
 2. Verify config syntax: 
```                                                                                                                                                     
 sudo mosquitto -c /etc/mosquitto/mosquitto.conf -v                                                                                                                            
```
 3. Check file permissions:                                                                                                                                                    
```
 ls -la /etc/mosquitto/passwd /etc/mosquitto/acl                                                                                                                               
```
                                                                                                                                                                               
## Scenario 2: Authentication Not Working                                                                                                                                        
                                                                                                                                                                               
 1. Verify password file was restored correctly:                                                                                                                               
 `sudo cat /etc/mosquitto/passwd | cut -d: -f1`                                                                                                                                  
 2. Test with anonymous access temporarily:  
```                                                                                                                                  
 echo "allow_anonymous true" | sudo tee /etc/mosquitto/conf.d/test.conf                                                                                                        
 sudo systemctl restart mosquitto                                                                                                                                              
 mosquitto_pub -h localhost -t test -m "test"
```                                                                                                                                  
 3. If anonymous works, recreate password file:                                                                                                                                
 `sudo mosquitto_passwd -c /etc/mosquitto/passwd <username>`                                                                                                                     
                                                                                                                                                                                                                                                                                                                                                            
 ---                                                                                                                                                                           
# PART 3: Quick Reference                                                                                                                                                       
                                                                                                                                                                               
## Essential Commands                                                                                                                                                            
                                                                                                                                                                               
### Service Management                                                                                                                                                            
        
```                                                                                                                                                                       
 sudo systemctl start mosquitto      # Start service                                                                                                                           
 sudo systemctl stop mosquitto       # Stop service                                                                                                                            
 sudo systemctl restart mosquitto    # Restart service                                                                                                                         
 sudo systemctl reload mosquitto     # Reload config without dropping connections                                                                                              
 sudo systemctl status mosquitto     # Check service status                                                                                                                    
 sudo systemctl enable mosquitto     # Enable auto-start on boot                                                                                                               
 sudo systemctl disable mosquitto    # Disable auto-start
```                                                                                                                      
                                                                                                                                                                               
### Logs and Debugging                                                                                                                                                            
                   
```                                                                                                                                                            
 sudo tail -f /var/log/mosquitto/mosquitto.log          # Follow logs in real-time                                                                                             
 sudo journalctl -u mosquitto.service -f                # Follow systemd journal                                                                                               
 sudo mosquitto -c /etc/mosquitto/mosquitto.conf -v     # Test config in foreground   
```                                                                                         
                                                                                                                                                                               
### User Management                                                                                                                                                               
  
```                                                                                                                                                                             
 sudo mosquitto_passwd -c /etc/mosquitto/passwd <user>  # Create NEW file with user                                                                                            
 sudo mosquitto_passwd /etc/mosquitto/passwd <user>     # Add user to existing file                                                                                            
 sudo mosquitto_passwd -D /etc/mosquitto/passwd <user>  # Delete user                                                                                                          
 sudo cat /etc/mosquitto/passwd | cut -d: -f1           # List all users  
```                                                                                                     
                                                                                                                                                                               
### Testing Connectivity                                                                                                                                                          
                        
```                                                                                                                                                       
 # Subscribe (read) - leave running in terminal                                                                                                                                
 mosquitto_sub -h localhost -t "topic/path" -u <username> -P <password> -v                                                                                                     
                                                                                                                                                                               
 # Publish (write) - run in separate terminal                                                                                                                                  
 mosquitto_pub -h localhost -t "topic/path" -u <username> -P <password> -m "message"                                                                                           
                                                                                                                                                                               
 # Test without authentication (if allow_anonymous true)                                                                                                                       
 mosquitto_sub -h localhost -t "test"                                                                                                                                          
 mosquitto_pub -h localhost -t "test" -m "test message"   
```                                                                                                                     
                                                                                                                                                                               
### File Locations                                                                                                                                                                
           
```                                                                                                                                                                    
 /etc/mosquitto/mosquitto.conf           # Main configuration file                                                                                                             
 /etc/mosquitto/conf.d/                  # Additional config files (auto-included)                                                                                             
 /etc/mosquitto/passwd                   # Password file (users and hashed passwords)                                                                                          
 /etc/mosquitto/acl                      # Access Control List file                                                                                                            
 /var/lib/mosquitto/mosquitto.db         # Persistence database                                                                                                                
 /var/log/mosquitto/mosquitto.log        # Application logs                                                                                                                    
 /usr/lib/systemd/system/mosquitto.service  # Systemd service definition    
```                                                                                                   
                                                                                                                                                                               
### Correct File Permissions                                                                                                                                                      
                                 
```                                                                                                                                              
 # Password file                                                                                                                                                               
 -rw------- 1 mosquitto mosquitto /etc/mosquitto/passwd                                                                                                                        
                                                                                                                                                                               
 # ACL file                                                                                                                                                                    
 -rw------- 1 mosquitto mosquitto /etc/mosquitto/acl                                                                                                                           
                                                                                                                                                                               
 # Persistence directory                                                                                                                                                       
 drwxr-xr-x 2 mosquitto root /var/lib/mosquitto/                                                                                                                               
                                                                                                                                                                               
 # Log directory                                                                                                                                                               
 drwxr-xr-- 2 mosquitto mosquitto /var/log/mosquitto/                                                                                                                          
```
                                                                                                                                                                               
### Fix Permissions (if needed)                                                                                                                                                   
             
```                                                                                                                                                                  
 sudo chown mosquitto:mosquitto /etc/mosquitto/passwd /etc/mosquitto/acl                                                                                                       
 sudo chmod 600 /etc/mosquitto/passwd /etc/mosquitto/acl    
```                                                                                                                   
                                                                                                                                                                               
## Common Issues and Solutions                                                                                                                                                   
                                                                                                                                                                               
### Issue: "Address already in use"                                                                                                                                               
                                                                                                                                                                               
 Symptoms: Mosquitto fails to start, logs show duplicate socket binding attempts                                                                                               
 Solutions:                                                                                                                                                                    
 1. Check for duplicate listener directives in config files                                                                                                                    
 2. Check for duplicate persistence settings                                                                                                                                   
 3. Kill any stray mosquitto processes: sudo killall mosquitto                                                                                                                 
 4. If persists: Clean reinstall (see Part 2)                                                                                                                                  
                                                                                                                                                                               
### Issue: "Connection Refused: not authorised"                                                                                                                                   
                                                                                                                                                                               
 Symptoms: MQTT client cannot connect                                                                                                                                          
 Solutions:                                                                                                                                                                    
 1. Verify user exists: sudo cat /etc/mosquitto/passwd | cut -d: -f1                                                                                                           
 2. Check ACL allows access to topic: sudo cat /etc/mosquitto/acl                                                                                                              
 3. Verify password is correct                                                                                                                                                 
 4. Reload service: sudo systemctl reload mosquitto                                                                                                                            
 5. Check logs: sudo tail /var/log/mosquitto/mosquitto.log                                                                                                                     
                                                                                                                                                                               
### Issue: "Unable to open pwfile" or "Unable to open acl"                                                                                                                        
                                                                                                                                                                               
 Symptoms: Permission errors in logs                                                                                                                                           
 Solutions:                                                                                                                                                                    
 1. Fix ownership: sudo chown mosquitto:mosquitto /etc/mosquitto/passwd /etc/mosquitto/acl                                                                                     
 2. Fix permissions: sudo chmod 600 /etc/mosquitto/passwd /etc/mosquitto/acl                                                                                                   
 3. Verify files exist: ls -la /etc/mosquitto/passwd /etc/mosquitto/acl                                                                                                        
 4. Restart: sudo systemctl restart mosquitto                                                                                                                                  
                                                                                                                                                                               
### Issue: Messages not received by subscriber                                                                                                                                    
                                                                                                                                                                               
 Symptoms: Publisher succeeds but subscriber sees nothing                                                                                                                      
 Solutions:                                                                                                                                                                    
 1. Start subscriber BEFORE publishing (MQTT doesn't retain by default)                                                                                                        
 2. Check topic names match exactly (MQTT is case-sensitive)                                                                                                                   
 3. Verify ACL allows subscriber to read and publisher to write                                                                                                                
 4. Check both clients use correct credentials                                                                                                                                 
 5. Use -v flag on mosquitto_sub to see topic names                                                                                                                            
                                                                                                                                                                               
### Issue: Service starts but immediately exits                                                                                                                                   
                                                                                                                                                                               
 Symptoms: systemctl status shows "active (exited)" or fails quickly                                                                                                           
 Solutions:                                                                                                                                                                    
 1. Test config manually: sudo mosquitto -c /etc/mosquitto/mosquitto.conf -v                                                                                                   
 2. Check logs for specific error: sudo tail -50 /var/log/mosquitto/mosquitto.log                                                                                              
 3. Verify all referenced files exist (passwd, acl, persistence location)                                                                                                      
 4. Check for syntax errors in config files                                                                                                                                    
                                                                                                                                                                               
## Platform-Specific Notes: Raspberry Pi 3 Model B                                                                                                                               
                                                                                                                                                                               
### System Information                                                                                                                                                            
                                                                                                                                                                               
 - OS: Raspbian Lite 64-bit                                                                                                                                                    
 - Hardware: Raspberry Pi 3 Model B                                                                                                                                            
 - Mosquitto Version: 2.0.21 (from Debian repositories)                                                                                                                        
                                                                                                                                                                               
### Performance Considerations                                                                                                                                                    
                                                                                                                                                                               
 - Raspberry Pi 3 Model B has 1GB RAM - sufficient for Mosquitto                                                                                                               
 - Default connection limits (500) in old config should be fine                                                                                                                
 - Persistence database on SD card - consider SSD/USB for production                                                                                                           
                                                                                                                                                                        
### Network Configuration                                                                                                                                                         
                                                                                                                                                                               
 - Default listener on port 1883 (all interfaces)                                                                                                                              
 - For external access, ensure firewall allows port 1883                                                                                                                       
 - For local-only access, change listener to listener 1883 127.0.0.1                                                                                                           
                                                                                                                                                                               
## Conluz Integration                                                                                                                                                            
                                                                                                                                                                               
 Once Mosquitto is running successfully, you can configure the Conluz application:                                                                                             
                    
```                                                                                                                                                           
 Environment variables needed:                                                                                                                                                 
 CONLUZ_MQTT_SERVER_URI="tcp://localhost:1883"                                                                                                                                 
 CONLUZ_MQTT_SERVER_USERNAME="<your-mqtt-username>"                                                                                                                            
 CONLUZ_MQTT_SERVER_PASSWORD="<your-mqtt-password>"                                                                                                                            
 CONLUZ_MQTT_SERVER_TOPIC_PREFIX="shellies/<your-device-id>" 
```                                                                                                                  
                                                                                                                                                                               
 Expected data flow:                                                                                                                                                           
 1. Shelly devices → Publish to Mosquitto (port 1883)                                                                                                                          
 2. Telegraf → Subscribes to Mosquitto topics                                                                                                                                  
 3. Telegraf → Writes to InfluxDB (shelly_mqtt_power_messages measurement)                                                                                                     
 4. Conluz → Reads from InfluxDB every 30 seconds                                                                                                                              
 5. Conluz → Processes power readings into consumption data                          