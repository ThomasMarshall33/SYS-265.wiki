passwd localadmin123!

# SYS-265 Tech Journal - Module 01: Initial Setup Lab

## Lab Overview

This lab focused on building a realistic server environment with routed networking (LAN and WAN) and introducing Windows Server 2022 in both Desktop and Core configurations. The architecture includes a pfSense firewall/router, Windows workstations, and Active Directory infrastructure.

## Environment Architecture

The lab environment consists of:
- **FW01**: pfSense router/firewall/gateway
- **WKS01**: Windows 11 workstation
- **AD01**: Windows Server 2022 Core (Active Directory Domain Controller)
- **MGMT01**: Windows Server 2022 with GUI (management server)

Network configuration:
- WAN Interface: Assigned public IP on 10.0.17.0/24 network
- LAN Interface: 10.0.5.0/24 private network
- Upstream Gateway: 10.0.17.2

## Configuration Steps

### FW01 - pfSense Configuration

1. **Network Interface Setup**
   - VMX0/em0 configured as WAN interface
   - VMX1/em1 configured as LAN interface
   - No VLANs required for this deployment

2. **IP Addressing**
   ```
   WAN IP: [Assigned unique IP]/24
   LAN IP: 10.0.5.2/24
   Gateway: 10.0.17.2
   ```

3. **Initial Configuration**
   - Disabled IPv6 on both interfaces
   - Configured static IP addressing (no DHCP on WAN)
   - Set LAN interface but disabled DHCP server functionality
   - Verified connectivity with `ping google.com` from shell

4. **Web Interface Configuration**
   - Hostname: `fw01-[firstname]`
   - Domain: `[firstname].local`
   - Primary DNS: 8.8.8.8
   - Disabled RFC1918 private network blocking (required for lab routing)

### WKS01 - Windows 11 Workstation

1. **Initial OS Setup**
   - Selected "No" for automatic updates during initial boot
   - Created local administrative user
   - Disabled all privacy settings during setup

2. **Network Configuration**
   ```
   IP Address: 10.0.5.100
   Subnet Mask: 255.255.255.0
   Default Gateway: 10.0.5.2
   DNS Server: 10.0.5.2
   ```

3. **System Settings**
   - Hostname: `wks01-[yourname]`
   - Verified connectivity to gateway (10.0.5.2)
   - Verified DNS resolution and internet connectivity

### AD01 - Windows Server 2022 Core (Domain Controller)

1. **Network Configuration via sconfig**
   ```
   IP Address: 10.0.5.5
   Subnet Mask: 255.255.255.0
   Default Gateway: 10.0.5.2
   Preferred DNS: 10.0.5.2
   Computer Name: ad01-[yourname]
   ```

2. **Active Directory Installation via PowerShell**
   
   Installed AD using CLI instead of GUI:
   ```powershell
   Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
   Install-ADDSForest -DomainName "[firstname].local"
   ```
   
   Key observations:
   - Installation prompts required careful review
   - System automatically rebooted after forest creation
   - Local administrator account suppressed on Domain Controllers
   - Successfully verified domain admin status post-installation

### MGMT01 - Management Server (Server 2022 with GUI)

1. **Network Configuration**
   ```
   IP Address: 10.0.5.10
   Subnet Mask: 255.255.255.0
   Default Gateway: 10.0.5.2
   DNS Server: 10.0.5.5 (AD01)
   Hostname: mgmt01-[firstname]
   ```

2. **Domain Join**
   - Successfully joined to `[firstname].local` domain
   - Logged in with domain credentials (not local)

3. **Management Tools Installation**
   Installed the following features via Server Manager:
   - Active Directory Users and Computers
   - DNS Management Tools
   - Group Policy Management
   - Remote Server Administration Tools (RSAT)

4. **Remote Server Management**
   - Added AD01 to managed servers list in Server Manager
   - Verified remote management capabilities

## Active Directory Configuration

### User Account Creation

Created two domain user accounts using Active Directory Users and Computers:

1. **Standard User Account**
   - Username: `first.lastname`
   - Purpose: Regular domain user

2. **Administrative Account**
   - Username: `first.lastname-adm`
   - Group Membership: Domain Admins
   - Purpose: Administrative tasks

### DNS Configuration

1. **Reverse Lookup Zone**
   - Created reverse lookup zone for 10.0.5.0/24 network
   - Enables IP-to-hostname resolution (PTR records)

2. **DNS Records**
   - Created A record for `fw01-[yourname]`
   - Created corresponding PTR record
   - Manually added PTR records for AD01 and MGMT01

### Domain Join - WKS01

Successfully joined WKS01 to the domain as a domain member. Key consideration: DNS settings on WKS01 needed to point to AD01 (10.0.5.5) for successful domain join.

## PowerShell Commands Used

### Query Active Directory Computers
```powershell
Get-ADComputer -Filter * | Select-Object Name, DNSHostName
```

### Enumerate Domain Users
```powershell
Get-ADUser -Filter {Name -like "*firstname*"} | Select-Object Name, SamAccountName
```

### Display DNS Server and A Records
```powershell
Get-DnsServerResourceRecord -ZoneName "[firstname].local" -RRType A
```

### Network Route Verification
```powershell
Test-NetConnection -ComputerName 8.8.8.8 -TraceRoute
# or
tracert 8.8.8.8
```

Expected route: WKS01 → FW01 LAN (10.0.5.2) → WAN Gateway (10.0.17.2) → CYBER.LOCAL Gateway (192.168.4.x)

### Enumerate PTR Records
```powershell
Get-DnsServerResourceRecord -ZoneName "5.0.10.in-addr.arpa" -RRType PTR
```



## Troubleshooting Notes

### DNS Resolution Issues
- **Symptom**: Unable to join domain
- **Solution**: Verify DNS server IP points to domain controller (10.0.5.5)
- **Verification**: `nslookup [domain name]` should resolve to AD01

### pfSense Gateway Connectivity
- **Symptom**: No internet access from LAN
- **Solution**: Verify WAN gateway IP (10.0.17.2) is correct and RFC1918 blocking is disabled
- **Verification**: Shell into pfSense and ping external addresses

### Server Core Password Complexity
- **Note**: Default password policy requires complex passwords (uppercase, lowercase, numbers, special characters)
- **Best Practice**: Document passwords securely and use password management tools

## Network Diagram

```
                    Internet
                       |
                  10.0.17.2 (Gateway)
                       |
    [WAN: Assigned IP] |
                     FW01
      [LAN: 10.0.5.2] |
                       |
        --------------------------------
        |              |               |
   10.0.5.100      10.0.5.5       10.0.5.10
      WKS01          AD01          MGMT01
   (Win 11)    (Server Core)  (Server GUI)
                    (DC)       (Management)
```

