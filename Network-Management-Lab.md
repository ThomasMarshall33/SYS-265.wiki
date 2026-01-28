# SYS-265 Tech Journal - Network Management Lab

## Lab Overview

This lab focused on configuring and implementing SNMP (Simple Network Management Protocol) services across a heterogeneous network environment. The objective was to set up network monitoring capabilities using a dedicated monitoring server (nmon01) to query SNMP data from multiple systems including a pfSense firewall, Linux web server, and Windows Server domain controller.

## Lab Environment

### Systems Configured
- **nmon01**: CentOS/RHEL-based monitoring server (10.0.5.11/24)
- **fw01**: pfSense firewall/router with SNMP daemon
- **web01**: Linux web server with SNMPD service (10.0.5.200/24)
- **ad01**: Windows Server 2022 Core domain controller with SNMP service
- **mgmt01**: Windows Server 2022 management server

### Prerequisites
- Active Directory functional with proper DNS resolution
- web01 configured with static IP 10.0.5.200/24
- SSH access configured on Linux systems
- Remote management capabilities from mgmt01

## Configuration Steps

### 1. pfSense SNMP Configuration (fw01)

**Enabling SNMP Service**

1. Navigated to **Services > SNMP** in pfSense web interface
2. Configured SNMP Daemon settings:
   - **SNMP Bind Interface**: LAN (critical - binds to 10.0.5.2)
   - **System Location**: Lab Environment
   - **System Contact**: [Your Name]
   - **Community String**: SYS265 (documented for later use)
   - **Enable SNMP Daemon**: Checked

3. Applied changes and verified service status

**Restarting SNMP Service**

pfSense automatically applies SNMP configuration changes, but manual restart can be done via:
- Services > SNMP > Save & Restart
- Or via shell: `/etc/rc.d/bsnmpd restart`

**Security Considerations**
- SNMP bound only to LAN interface (not exposed to WAN)
- Community string acts as a "password" (transmitted in clear text - SNMPv1/v2c limitation)

### 2. nmon01 Configuration (Monitoring Server)

**Initial System Setup**

1. **Network Configuration**
   ```bash
   # Static IP configuration
   IP Address: 10.0.5.11/24
   Gateway: 10.0.5.2
   DNS Server: 10.0.5.5 (AD01)
   Search Domain: [firstname].local
   ```

2. **Hostname Configuration**
   ```bash
   sudo hostnamectl set-hostname nmon01-[yourname]
   ```

3. **DNS Verification**
   ```bash
   nslookup fw01-[yourname].[firstname].local
   nslookup web01-[yourname].[firstname].local
   nslookup ad01-[yourname].[firstname].local
   ```

4. **Security Hardening**
   - Created sudo-enabled user account for management
   - Disabled root SSH login in `/etc/ssh/sshd_config`
   - Managed remotely via PowerShell/SSH from mgmt01

**Installing SNMP Client Tools**

```bash
# Install net-snmp utilities for SNMP queries
sudo dnf install -y net-snmp-utils

# Verify installation
snmpwalk --version
```

**Testing SNMP Connection to fw01**

```bash
# Query SNMP system information from fw01
snmpwalk -v 2c -c SYS265 fw01-[yourname].[firstname].local system

# Expected output includes:
# - System description (pfSense version, FreeBSD kernel)
# - System uptime
# - System contact
# - System name
# - System location
```

**Key Observations**
- SNMPv2c uses community strings for authentication (not encrypted)
- The `system` OID (1.3.6.1.2.1.1) returns basic system information
- DNS resolution must work properly for hostname-based queries

### 3. web01 SNMPD Configuration (Linux Server)

**Installing SNMP Daemon**

```bash
# Install SNMP daemon and utilities
sudo dnf install -y net-snmp net-snmp-utils

# Verify installation
rpm -qa | grep snmp
```

**Configuring SNMPD**

1. **Backup Original Configuration**
   ```bash
   sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.backup
   ```

2. **Create New Minimal Configuration**
   ```bash
   sudo nano /etc/snmp/snmpd.conf
   ```

3. **Configuration Content** (these should be the ONLY four lines):
   ```
   rocommunity SYS265 10.0.5.11
   syslocation "SYS265 Lab Environment"
   syscontact "[Your Name]"
   sysservices 72
   ```

   **Configuration Breakdown:**
   - `rocommunity`: Read-only community string "SYS265", restricted to queries from 10.0.5.11 (nmon01)
   - `syslocation`: Physical/logical location descriptor
   - `syscontact`: Administrator contact information
   - `sysservices`: Bitmap indicating service layers (72 = application layer services)

**Starting and Enabling SNMPD Service**

```bash
# Enable service to start on boot
sudo systemctl enable snmpd

# Start the service immediately
sudo systemctl start snmpd

# Verify service status
sudo systemctl status snmpd
```

**Troubleshooting Failed Service**
```bash
# If service fails, check logs
sudo journalctl -u snmpd -n 50

# Common issues:
# - Syntax errors in snmpd.conf
# - Port 161 already in use
# - Permission issues on config file
```

**Firewall Configuration**

```bash
# Allow SNMP (UDP port 161) permanently
sudo firewall-cmd --permanent --add-service=snmp

# Reload firewall to apply changes
sudo firewall-cmd --reload

# Verify rule is active
sudo firewall-cmd --list-all
```

**Testing from nmon01**

```bash
# From nmon01, query web01 system information
snmpwalk -v 2c -c SYS265 web01-[yourname].[firstname].local system

# Count available OIDs
snmpwalk -v 2c -c SYS265 web01-[yourname].[firstname].local | wc -l
```

### 4. ad01 SNMP Configuration (Windows Server Core)

**Installing SNMP Service via Server Manager (from mgmt01)**

1. Opened Server Manager on mgmt01
2. Selected **Manage > Add Roles and Features**
3. Navigated to **Features** section
4. Selected **SNMP Service** (and SNMP WMI Provider if available)
5. Completed installation wizard
6. Note: Installation may require Windows Updates or reboot

**Alternative PowerShell Method:**
```powershell
# From mgmt01, install SNMP on ad01 remotely
Install-WindowsFeature -Name SNMP-Service -ComputerName ad01-[yourname] -IncludeManagementTools
```

### 5. mgmt01 SNMP Tools Configuration

**Installing RSAT SNMP Tools**

1. Opened Server Manager on mgmt01
2. **Manage > Add Roles and Features**
3. **Features > Remote Server Administration Tools (RSAT)**
4. Selected **SNMP Tools**
5. Completed installation

This enables remote SNMP management capabilities from mgmt01.

### 6. Enabling Remote Management on ad01

**The Problem**
Attempting to remotely manage ad01 via Computer Management from mgmt01 initially fails with firewall error:

```
"You do not have permission to access \\ad01-yourname"
or
"RPC server is unavailable"
```

**The Solution: PowerShell Remoting**

```powershell
# From mgmt01, establish remote PowerShell session to ad01
Enter-PSSession -ComputerName ad01-[yourname]

# Once connected, enable Remote Event Log Management firewall group
Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"

# Exit the remote session
Exit-PSSession
```

**Verification**
- Right-click **Start > Computer Management**
- Right-click **Computer Management (Local) > Connect to another computer**
- Enter `ad01-[yourname]` or `ad01-[yourname].[firstname].local`
- Connection should now succeed

### 7. Configuring SNMP Service on ad01

**Accessing SNMP Properties via Computer Management**

1. Connected to ad01 via Computer Management from mgmt01
2. Navigated to **Services and Applications > Services**
3. Located **SNMP Service** and opened **Properties**

**Security Configuration**

1. **Security Tab**:
   - Clicked **Add** under "Accepted community names"
   - Community name: `SYS265`
   - Rights: **READ ONLY**
   - Clicked **Add** under "Accept SNMP packets from these hosts"
   - Added host: `10.0.5.11` (nmon01)
   
2. **Agent Tab** (optional but recommended):
   - Contact: [Your Name]
   - Location: SYS265 Lab

**Restarting SNMP Service**

```powershell
# From mgmt01, restart SNMP service on ad01
Restart-Service -Name SNMP -ComputerName ad01-[yourname]

# Verify service is running
Get-Service -Name SNMP -ComputerName ad01-[yourname]
```

**Testing from nmon01**

```bash
# Query ad01 for available SNMP data
snmpwalk -v 2c -c SYS265 ad01-[yourname].[firstname].local | wc -l

# Expected output: ~11,000+ lines (Windows exposes extensive SNMP data)

# Query just system information
snmpwalk -v 2c -c SYS265 ad01-[yourname].[firstname].local system
```

### 8. Packet Capture Analysis (Security Implications)

**Setting Up tcpdump on web01**

```bash
# Capture SNMP traffic on primary interface
# -i eth0: interface (adjust to your interface name)
# -c 10: capture 10 packets
# -A: display packet contents in ASCII
# port 161: SNMP port
sudo tcpdump -i eth0 -c 10 -A port 161
```

**Triggering SNMP Traffic from nmon01**

While tcpdump is running on web01, from nmon01:
```bash
snmpwalk -v 2c -c SYS265 web01-[yourname].[firstname].local system
```

**Analysis of Captured Data**

The tcpdump output clearly shows:
- **Community string in plain text**: "SYS265" visible in ASCII dump
- SNMP protocol data structures (OIDs, values)
- Source and destination IP addresses
- UDP port 161 traffic

**Critical Security Insight**: Anyone with network access between nmon01 and web01 can capture packets and read the community string. This is a major security weakness of SNMPv1 and SNMPv2c.

## Deliverables

### Deliverable 1: SNMP Query Results from fw01

```bash
# From nmon01
nslookup fw01-[yourname].[firstname].local
snmpwalk -v 2c -c SYS265 fw01-[yourname].[firstname].local system
```

Expected output includes:
```
SNMPv2-MIB::sysDescr.0 = STRING: pfSense [hostname] [version] FreeBSD...
SNMPv2-MIB::sysUpTime.0 = Timeticks: (XXXXXX) XX days, XX:XX:XX
SNMPv2-MIB::sysContact.0 = STRING: [Your Name]
SNMPv2-MIB::sysName.0 = STRING: fw01-[yourname].[firstname].local
SNMPv2-MIB::sysLocation.0 = STRING: Lab Environment
```

### Deliverable 2: SNMP Query from nmon01 to web01

```bash
snmpwalk -v 2c -c SYS265 web01-[yourname].[firstname].local system
```

Output demonstrates successful SNMP communication with Linux server.

### Deliverable 3: SNMP System Values on ad01

```bash
# From nmon01
snmpwalk -v 2c -c SYS265 ad01-[yourname].[firstname].local system
```

Expected output shows Windows Server system information with significantly more detail than pfSense or Linux systems.

### Deliverable 4: tcpdump Showing Clear Text Community String

Screenshot from web01 showing:
- tcpdump command with parameters
- Captured SNMP packets in ASCII format
- **Clear text "SYS265" community string visible** in packet data
- Demonstrates security vulnerability of SNMPv2c

## Key Learnings

### Technical Concepts Mastered

1. **SNMP Architecture**: Understanding the client-server model where monitoring stations query SNMP agents on managed devices

2. **OID Structure**: Learning how SNMP uses Object Identifiers (OIDs) to organize management information in a hierarchical tree structure

3. **Community Strings**: Understanding that SNMPv2c uses community strings as shared secrets, but transmits them in clear text

4. **Firewall Configuration**: Properly opening UDP port 161 for SNMP traffic while maintaining security through host restrictions

5. **Remote Management**: Enabling Windows Firewall rules for remote administration via PowerShell

6. **Cross-Platform Monitoring**: Successfully querying SNMP data from heterogeneous systems (BSD, Linux, Windows)

### Security Insights

1. **Clear Text Credentials**: SNMPv2c community strings are transmitted unencrypted, making them vulnerable to packet capture

2. **Host-Based Access Control**: Limiting SNMP queries to specific source IPs provides basic security but doesn't address encryption issues

3. **Network Segmentation**: SNMP services should be bound to management interfaces only, not exposed to untrusted networks

## Commands Reference

### Linux (nmon01, web01)

```bash
# Package installation
sudo dnf install -y net-snmp net-snmp-utils

# Service management
sudo systemctl start snmpd
sudo systemctl enable snmpd
sudo systemctl status snmpd
sudo systemctl restart snmpd

# Firewall management
sudo firewall-cmd --permanent --add-service=snmp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all

# SNMP queries
snmpwalk -v 2c -c SYS265 [hostname] system
snmpwalk -v 2c -c SYS265 [hostname] | wc -l

# Packet capture
sudo tcpdump -i eth0 -c 10 -A port 161

# Configuration files
/etc/snmp/snmpd.conf
```

### Windows PowerShell (mgmt01, ad01)

```powershell
# Install SNMP service remotely
Install-WindowsFeature -Name SNMP-Service -ComputerName ad01-[name]

# Enable firewall rule
Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"

# Service management
Restart-Service -Name SNMP -ComputerName ad01-[name]
Get-Service -Name SNMP -ComputerName ad01-[name]

# Remote PowerShell session
Enter-PSSession -ComputerName ad01-[name]
Exit-PSSession
```

## Configuration Files

### /etc/snmp/snmpd.conf (web01)

```
rocommunity SYS265 10.0.5.11
syslocation "SYS265 Lab Environment"
syscontact "[Your Name]"
sysservices 72
```

**Configuration Explanation**:
- **rocommunity**: Read-only access with community string "SYS265", restricted to source IP 10.0.5.11
- **syslocation**: Descriptive location string returned in SNMP queries
- **syscontact**: Administrator contact information
- **sysservices**: Service bitmap (72 = 0x48 = application layer)

## Troubleshooting Guide

### SNMP Service Won't Start

**Problem**: `systemctl start snmpd` fails

**Diagnosis**:
```bash
sudo journalctl -u snmpd -n 50
sudo snmpd -f -Lo  # Run in foreground for debugging
```

**Common Causes**:
- Syntax errors in `/etc/snmp/snmpd.conf`
- Port 161 already in use by another process
- Incorrect file permissions on config file

**Solutions**:
```bash
# Check config syntax by running daemon in foreground
sudo snmpd -f -Lo -C -c /etc/snmp/snmpd.conf

# Check if port is in use
sudo netstat -tulpn | grep 161

# Fix config file permissions
sudo chmod 644 /etc/snmp/snmpd.conf
sudo chown root:root /etc/snmp/snmpd.conf
```

### SNMP Queries Timeout

**Problem**: `snmpwalk` returns "Timeout: No Response from [host]"

**Diagnosis**:
```bash
# Test network connectivity
ping [hostname]

# Verify DNS resolution
nslookup [hostname]

# Check if port 161 is open
nmap -sU -p 161 [hostname]
```

**Common Causes**:
- Firewall blocking UDP port 161
- SNMP service not running on target
- Incorrect community string
- Host restriction in snmpd.conf doesn't include source IP

**Solutions**:
```bash
# On target system, verify service is running
sudo systemctl status snmpd

# Check firewall rules
sudo firewall-cmd --list-all

# Verify snmpd.conf allows your source IP
sudo cat /etc/snmp/snmpd.conf | grep rocommunity
```

### Windows Remote Management Fails

**Problem**: Cannot connect to ad01 via Computer Management

**Solution**:
```powershell
# From mgmt01, enable required firewall rules
Enter-PSSession -ComputerName ad01-[name]
Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"
Enable-NetFirewallRule -DisplayGroup "Remote Service Management"
Enable-NetFirewallRule -DisplayGroup "Windows Management Instrumentation (WMI)"
Exit-PSSession
```

### Community String Not Working

**Problem**: Correct community string still returns no data

**Verification**:
```bash
# Try with verbose output
snmpwalk -v 2c -c SYS265 -d [hostname] system

# Verify community string on target
# Linux:
sudo cat /etc/snmp/snmpd.conf | grep community

# Windows: Check via Services > SNMP Service > Security tab
```

## Security Best Practices

1. **Use SNMPv3 in Production**: Always use SNMPv3 with authentication and encryption for production environments

2. **Restrict Source IPs**: Configure SNMP services to only accept queries from known monitoring servers

3. **Use Complex Community Strings**: If stuck with SNMPv2c, use long, random community strings (like passwords)

4. **Read-Only Access**: Never use write-enabled community strings unless absolutely necessary

5. **Bind to Management Interfaces**: Only enable SNMP on trusted management networks, never on WAN interfaces

6. **Regular Auditing**: Periodically review SNMP configurations and access logs

7. **Network Segmentation**: Place monitoring infrastructure on separate VLANs with strict firewall rules

## Network Topology

```
                    [nmon01]
                  10.0.5.11
               (SNMP Monitoring)
                       |
        --------------------------------
        |              |               |
     SNMP:161       SNMP:161       SNMP:161
        |              |               |
   10.0.5.2        10.0.5.200      10.0.5.5
     fw01            web01           ad01
  (pfSense)       (Linux)         (Win2022)
```

## Conclusion

This lab successfully implemented a comprehensive SNMP monitoring infrastructure across a network environment. Key achievements include configuring SNMP services on pfSense, Linux, and Windows Server systems, establishing a centralized monitoring server, and understanding the security implications of SNMPv2c through packet capture analysis.

The lab demonstrated the power and simplicity of SNMP for network monitoring while highlighting its significant security weaknesses when using older versions. The clear text transmission of community strings observed in the packet capture emphasizes the importance of using SNMPv3 with encryption in production environments.

Remote management capabilities were successfully established for Windows Server Core systems, enabling centralized administration of headless servers. The combination of SNMP for monitoring and remote PowerShell for management provides a solid foundation for enterprise server administration.
