# SYS-265 Tech Journal - Active Directory Group Policy & Software Deployment

## Lab Overview

This lab focused on Group Policy Objects (GPOs) in Active Directory, demonstrating how enterprise IT departments automate software deployment and configuration management across domain-joined Windows systems. The objectives included creating and managing Organizational Units (OUs) using PowerShell, configuring network file shares for software distribution, creating and applying GPOs for automated software deployment, and using Event Viewer to verify policy application and software installation.

## Lab Environment

### Systems Used
- **ad01**: Windows Server 2022 Core (Domain Controller)
- **mgmt01**: Windows Server 2022 with GUI (Management Server)
- **wks01**: Windows 11 workstation (domain member)

### Prerequisites
- Functional Active Directory domain ([firstname].local)
- DNS resolution working properly
- All systems domain-joined
- Administrative access to domain
- Remote Server Administration Tools (RSAT) installed on mgmt01

## Understanding Group Policy

### What is Group Policy?

**Group Policy Objects (GPOs)** are collections of settings that define system behavior and configurations for users and computers in Active Directory. They enable centralized management of Windows environments.

**Common GPO Use Cases:**
- Software deployment and updates
- Security policy enforcement (password policies, firewall rules)
- Desktop configuration (wallpaper, shortcuts, drive mappings)
- Script execution (logon/logoff, startup/shutdown)
- Application settings and restrictions
- Printer deployment
- Folder redirection (Documents, Desktop to network shares)

**GPO Application Hierarchy:**
1. **Local GPO**: Applied to computer itself (lowest priority)
2. **Site GPO**: Applied to AD site
3. **Domain GPO**: Applied to entire domain
4. **OU GPO**: Applied to Organizational Unit (highest priority)

**LSDOU Rule**: Last applied wins - OU policies override Domain policies

### Organizational Units (OUs)

**What are OUs?**
- Containers within Active Directory for organizing objects
- Enable delegated administration
- Serve as targets for Group Policy application
- Reflect organizational structure (departments, locations, functions)

**OU Benefits:**
- Group similar objects for policy application
- Delegate administrative tasks to specific users/groups
- Simplify policy management
- Mirror business organizational structure

## Part 1: Managing OUs with PowerShell

### Connecting to Domain Controller via PowerShell

**From mgmt01, establish remote PowerShell session:**
```powershell
# Enter remote PowerShell session to ad01
Enter-PSSession -ComputerName ad01-[yourname]

# Verify connection
hostname
# Output: ad01-yourname

# Check domain
(Get-ADDomain).DNSRoot
# Output: [firstname].local
```

**Why Remote PowerShell?**
- ad01 is Server Core (no GUI)
- Manage remotely from GUI system (mgmt01)
- More efficient than RDP for command execution
- Enables scripting and automation

### Creating Organizational Units

**PowerShell Command to Create OU:**
```powershell
# Create Test OU (under domain root)
New-ADOrganizationalUnit -Name "Test OU" -Path "DC=[firstname],DC=local"

# Verify creation
Get-ADOrganizationalUnit -Filter 'Name -like "Test*"'
```

**Command Breakdown:**
- `New-ADOrganizationalUnit`: Cmdlet to create OUs
- `-Name`: OU display name
- `-Path`: Distinguished Name (DN) of parent container
- `DC=[firstname],DC=local`: Domain root path

**Understanding Distinguished Names (DNs):**
- Fully qualified path to AD object
- Read right-to-left (specific to general)
- Components separated by commas
- Example: `OU=Workstations,DC=example,DC=local`

**Create Software Deploy OU:**
```powershell
# Create Software Deploy OU
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=[firstname],DC=local"

# Verify both OUs exist
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

**Expected Output:**
```
Name             DistinguishedName
----             -----------------
Test OU          OU=Test OU,DC=firstname,DC=local
Software Deploy  OU=Software Deploy,DC=firstname,DC=local
Domain Controllers OU=Domain Controllers,DC=firstname,DC=local
```

### Moving Objects to OUs

**Move Computer Object (wks01):**
```powershell
# Get current location of wks01
Get-ADComputer -Identity wks01-[yourname] | Select-Object DistinguishedName

# Move wks01 to Software Deploy OU
Move-ADObject -Identity "CN=wks01-[yourname],CN=Computers,DC=[firstname],DC=local" -TargetPath "OU=Software Deploy,DC=[firstname],DC=local"

# Verify move
Get-ADComputer -Identity wks01-[yourname] | Select-Object DistinguishedName
# Should show: CN=wks01-yourname,OU=Software Deploy,DC=firstname,DC=local
```

**Move User Object (your named account):**
```powershell
# Get current location of user
Get-ADUser -Identity [firstname.lastname] | Select-Object DistinguishedName

# Move user to Software Deploy OU
Move-ADObject -Identity "CN=[firstname.lastname],CN=Users,DC=[firstname],DC=local" -TargetPath "OU=Software Deploy,DC=[firstname],DC=local"

# Verify move
Get-ADUser -Identity [firstname.lastname] | Select-Object DistinguishedName
# Should show: CN=firstname.lastname,OU=Software Deploy,DC=firstname,DC=local
```

**Command Breakdown:**
- `Move-ADObject`: Moves any AD object
- `-Identity`: Distinguished Name of object to move
- `-TargetPath`: Destination OU path
- `Get-ADComputer` / `Get-ADUser`: Retrieve object details

**Why CN vs OU?**
- `CN` (Common Name): Leaf objects (users, computers, groups)
- `OU` (Organizational Unit): Container objects
- Default locations: `CN=Computers`, `CN=Users`

### Deleting Organizational Units

**The Protection Problem:**

By default, OUs have **accidental deletion protection** enabled.

```powershell
# Attempt to delete protected OU (will fail)
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=[firstname],DC=local"

# Error: The object is protected from accidental deletion
```

**Solution 1: Disable Protection First**
```powershell
# Disable accidental deletion protection
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=[firstname],DC=local" -ProtectedFromAccidentalDeletion $false

# Now delete the OU
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=[firstname],DC=local" -Confirm:$false
```

**Solution 2: Use GUI (Active Directory Users and Computers)**
1. View > Advanced Features (enable)
2. Right-click OU > Properties
3. Object tab > Uncheck "Protect object from accidental deletion"
4. Apply, OK
5. Right-click OU > Delete

**Solution 3: Force Removal with -Recursive**
```powershell
# This only works after disabling protection
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=[firstname],DC=local" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=[firstname],DC=local" -Recursive -Confirm:$false
```

**Why Protection Exists:**
- Prevents accidental deletion of OUs with many objects
- Deleting OU also deletes all contained objects
- Requires explicit action to remove protection
- Important safety mechanism in production environments

### Complete PowerShell Script (Optional)

**Create manage-ous.ps1 script:**
```powershell
# manage-ous.ps1
# Author: [Your Name]
# Purpose: Manage OUs for Software Deploy lab

# Define domain DN
$DomainDN = (Get-ADDomain).DistinguishedName

# Create Software Deploy OU
Write-Host "Creating Software Deploy OU..." -ForegroundColor Green
New-ADOrganizationalUnit -Name "Software Deploy" -Path $DomainDN -ProtectedFromAccidentalDeletion $true

# Get objects to move
$Computer = Get-ADComputer -Identity "wks01-$env:USERNAME"
$User = Get-ADUser -Identity "$env:USERNAME"

# Move computer to Software Deploy
Write-Host "Moving $($Computer.Name) to Software Deploy..." -ForegroundColor Green
Move-ADObject -Identity $Computer.DistinguishedName -TargetPath "OU=Software Deploy,$DomainDN"

# Move user to Software Deploy
Write-Host "Moving $($User.Name) to Software Deploy..." -ForegroundColor Green
Move-ADObject -Identity $User.DistinguishedName -TargetPath "OU=Software Deploy,$DomainDN"

# Delete Test OU (if exists)
$TestOU = Get-ADOrganizationalUnit -Filter 'Name -eq "Test OU"' -ErrorAction SilentlyContinue
if ($TestOU) {
    Write-Host "Removing protection from Test OU..." -ForegroundColor Yellow
    Set-ADOrganizationalUnit -Identity $TestOU.DistinguishedName -ProtectedFromAccidentalDeletion $false
    
    Write-Host "Deleting Test OU..." -ForegroundColor Yellow
    Remove-ADOrganizationalUnit -Identity $TestOU.DistinguishedName -Confirm:$false
}

# Verify final state
Write-Host "`nFinal OU Structure:" -ForegroundColor Cyan
Get-ADOrganizationalUnit -Filter * | Select-Object Name | Format-Table -AutoSize

Write-Host "`nObjects in Software Deploy OU:" -ForegroundColor Cyan
Get-ADObject -Filter * -SearchBase "OU=Software Deploy,$DomainDN" | Select-Object Name, ObjectClass | Format-Table -AutoSize

Write-Host "`nScript completed successfully!" -ForegroundColor Green
```

**Execute Script:**
```powershell
# Run script on ad01
.\manage-ous.ps1
```

## Part 2: Software Deployment via GPO

### Preparing Software for Deployment

**Download PuTTY MSI Installer:**

1. From mgmt01, open browser
2. Navigate to: https://www.putty.org
3. Download: **64-bit Windows Installer (.msi)**
4. Current version: putty-64bit-0.80-installer.msi
5. Save to: `C:\Temp\` or `C:\Downloads\`

**Why MSI Format?**
- **MSI** (Microsoft Installer): Native Windows installer format
- Supports GPO deployment
- Allows automated, silent installation
- Provides rollback capability
- Tracks installed components
- Better than .exe for enterprise deployment

**MSI vs EXE:**
| Feature | MSI | EXE |
|---------|-----|-----|
| GPO Deployment | ✅ Native support | ❌ Requires wrapper |
| Silent Install | ✅ Built-in | ⚠️ Varies by app |
| Rollback | ✅ Automatic | ❌ Manual |
| Repair | ✅ Built-in | ❌ Reinstall only |
| Enterprise Features | ✅ Full support | ⚠️ Limited |

### Creating Network Share for Software

**Create Share on mgmt01:**

**Method 1: GUI (Server Manager)**
1. Open File Explorer
2. Create folder: `C:\Software`
3. Right-click folder > Properties
4. Sharing tab > Advanced Sharing
5. Check "Share this folder"
6. Share name: **Software**
7. Permissions > Add "Domain Computers" with Read access
8. Add "Domain Users" with Read access
9. Apply, OK

**Method 2: PowerShell**
```powershell
# Create directory
New-Item -Path "C:\Software" -ItemType Directory

# Create SMB share
New-SmbShare -Name "Software" -Path "C:\Software" -ReadAccess "Domain Users","Domain Computers" -FullAccess "Administrators"

# Verify share
Get-SmbShare -Name "Software"
```

**Copy PuTTY MSI to Share:**
```powershell
# Copy MSI to share
Copy-Item "C:\Temp\putty-64bit-0.80-installer.msi" "C:\Software\"

# Verify file exists
Get-ChildItem "C:\Software"
```

**Share Path:** `\\mgmt01-[yourname]\Software\putty-64bit-0.80-installer.msi`

### Testing Share Access from wks01

**From wks01 (as regular domain user):**

**Method 1: File Explorer**
1. Open File Explorer
2. In address bar: `\\mgmt01-[yourname]\Software`
3. Should see putty-64bit-0.80-installer.msi

**Method 2: Command Prompt**
```cmd
REM Display current user and computer
whoami
hostname

REM Access network share
dir \\mgmt01-[yourname]\Software

REM Output should show:
REM putty-64bit-0.80-installer.msi
```

**Method 3: PowerShell**
```powershell
# Display context
Write-Host "User: $(whoami)"
Write-Host "Computer: $(hostname)"

# Test share access
Test-Path "\\mgmt01-[yourname]\Software\putty-64bit-0.80-installer.msi"
# Should return: True

# List share contents
Get-ChildItem "\\mgmt01-[yourname]\Software"
```

**Troubleshooting Share Access:**
- Verify network connectivity: `ping mgmt01-[yourname]`
- Check DNS resolution: `nslookup mgmt01-[yourname]`
- Verify share exists: `net view \\mgmt01-[yourname]`
- Check firewall: File and Printer Sharing must be enabled
- Verify permissions: User must have Read access to share

### Creating Group Policy Object

**Open Group Policy Management:**

**Method 1: Server Manager**
- Tools > Group Policy Management

**Method 2: Run Command**
- Win+R > `gpmc.msc`

**Method 3: PowerShell**
```powershell
gpmc.msc
```

**Install GPMC if Missing:**
```powershell
# Install Group Policy Management feature
Install-WindowsFeature -Name GPMC -IncludeManagementTools
```

**Create New GPO:**

1. Expand: Forest > Domains > [firstname].local
2. Expand: Software Deploy OU
3. Right-click "Software Deploy" > Create a GPO in this domain, and Link it here
4. Name: **Deploy SW**
5. Click OK

**GPO Creation Breakdown:**
- GPO created in domain (visible in "Group Policy Objects" container)
- GPO linked to "Software Deploy" OU
- Will apply to users/computers in this OU
- Link can be enabled/disabled without deleting GPO

### Configuring Software Installation Policy

**Edit GPO:**
1. Right-click "Deploy SW" GPO > Edit
2. Group Policy Management Editor opens

**Navigate to Software Installation:**
```
Computer Configuration
└── Policies
    └── Software Settings
        └── Software installation
```

**Why Computer Configuration vs User Configuration?**
- **Computer Configuration**: Installs for all users on computer
- **User Configuration**: Installs only for specific user
- Software usually deployed via Computer Configuration
- Applies during computer startup (before user login)

**Add New Package:**

1. Right-click "Software installation" > New > Package
2. In "Open" dialog:
   - Navigate to: `\\mgmt01-[yourname]\Software\`
   - **Must use UNC path, not mapped drive**
   - Select: `putty-64bit-0.80-installer.msi`
   - Click Open

3. Deploy Software dialog appears:
   - **Assigned** (recommended): Automatically installs
   - Published: Available in "Add/Remove Programs" (user must install)
   - Advanced: Configure installation options
   
4. Select: **Assigned**
5. Click OK

**Package Properties (Optional Configuration):**
- Right-click package > Properties
- **Deployment tab:**
  - Install at logon: Checked by default
  - Uninstall when out of scope: Optional
  - Install from basic settings: Checked
- **Upgrades tab:** Define upgrade relationships
- **Categories tab:** Organize software in Add/Remove Programs
- **Modifications tab:** Apply MST transform files
- **Security tab:** Control who can install

**Verify Package Configuration:**
- Package should appear in right pane
- Name: PuTTY release 0.80 (64-bit)
- Deployment State: Assigned
- Auto-Install: Yes

**Close Group Policy Management Editor**

### Understanding GPO Application

**GPO Processing Order:**
1. Computer starts up
2. Computer policies applied (before login screen)
3. User logs in
4. User policies applied

**Software Installation Timing:**
- Computer GPOs: Applied at startup
- User GPOs: Applied at logon
- Software installs during "Applying computer settings" phase
- May delay startup (normal behavior)

**Background Refresh:**
- Computer policies: Every 90-120 minutes
- Domain Controllers: Every 5 minutes
- Software installation: Only at startup/logon
- Use `gpupdate /force` to trigger immediate refresh

## Applying Group Policy

### Forcing Group Policy Update on wks01

**From wks01 (as administrator or domain admin):**

```cmd
REM Force immediate GPO refresh
gpupdate /force

REM Expected output:
REM Updating policy...
REM 
REM Computer Policy update has completed successfully.
REM User Policy update has completed successfully.
REM 
REM The computer needs to be restarted for the settings to take effect.
```

**Understanding gpupdate:**
- `/force`: Reapply all policies (even if unchanged)
- Without `/force`: Only applies changed policies
- `/target:computer`: Update only computer policies
- `/target:user`: Update only user policies
- `/boot`: Force restart after update
- `/logoff`: Force logoff after update

**Why Restart Required?**
- Software installation policies apply at startup
- Cannot apply during Windows session
- Prevents conflicts with running applications
- Windows prompts: "To apply these settings, Windows must restart"

**Restart wks01:**
```powershell
# Restart computer
Restart-Computer -Force
```

Or allow Windows to prompt for restart.

### Verifying Software Installation

**After wks01 restarts:**

**Boot Process:**
1. BIOS/UEFI POST
2. Windows Boot Manager
3. Windows loads
4. **"Applying computer settings..."** ← GPO processing happens here
5. **"Installing software..."** ← PuTTY installs here
6. Login screen appears

**Check if PuTTY Installed:**

**Method 1: Start Menu**
- Start > PuTTY (should appear in app list)
- Launch to verify

**Method 2: Control Panel**
```
Control Panel > Programs > Programs and Features
# Look for: PuTTY release 0.80 (64-bit)
```

**Method 3: PowerShell**
```powershell
# Check installed programs
Get-WmiObject -Class Win32_Product | Where-Object {$_.Name -like "*PuTTY*"}

# Alternative (faster)
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* | Where-Object {$_.DisplayName -like "*PuTTY*"} | Select-Object DisplayName, DisplayVersion, InstallDate
```

**Method 4: Registry**
```powershell
# Check registry for PuTTY installation
Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\{PuTTY GUID}"
```

**Method 5: File System**
```powershell
# Check Program Files
Test-Path "C:\Program Files\PuTTY\putty.exe"
```

## Event Viewer Verification

### Understanding Event Logs

**Event Log Types:**
- **Application**: Software events
- **Security**: Audit events (login, access)
- **System**: Windows system events
- **Setup**: Installation and update events
- **Forwarded Events**: Collected from other computers

**Event Log Levels:**
- **Information**: Normal operations
- **Warning**: Potential problems
- **Error**: Significant problems
- **Critical**: System failures

**Event Structure:**
- **Source**: Component that logged event
- **Event ID**: Unique identifier for event type
- **Level**: Severity (Information, Warning, Error)
- **Task Category**: Event classification
- **Message**: Detailed description

### Viewing Software Installation Events (GUI)

**Open Event Viewer:**
- Start > Event Viewer
- Or: Win+R > `eventvwr.msc`

**Navigate to System Log:**
```
Event Viewer
└── Windows Logs
    └── System
```

**Filter for Software Installation:**

1. Right-click "System" > Filter Current Log
2. Event sources: Select "Application Management Group Policy"
3. Event ID: (leave blank to see all from this source)
4. Click OK

**Find PuTTY Installation Event:**

Look for event with:
- **Source**: Application Management Group Policy
- **Event ID**: 1006 or 108
- **Level**: Information
- **Message contains**: "The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded"

**Event Details:**

```
Log Name: System
Source: Application Management Group Policy
Event ID: 108
Level: Information
Task Category: None
Keywords: Classic
User: SYSTEM
Computer: wks01-yourname.firstname.local

Description:
The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded.
```

**Alternative Event IDs:**
- **1006**: Software installation succeeded
- **108**: Group Policy processing completed
- **1000-1999**: Application Management events

### Viewing Software Installation Events (PowerShell)

**Query Event Log with PowerShell:**

```powershell
# Get software installation events
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Application Management Group Policy'
} | Where-Object {$_.Message -like "*PuTTY*"} | Select-Object TimeCreated, Id, Message | Format-List
```

**More Specific Query:**
```powershell
# Filter for successful installation event
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Application Management Group Policy'
    Id = 108
} | Where-Object {$_.Message -like "*PuTTY*" -and $_.Message -like "*succeeded*"} | Select-Object -First 1 | Format-List *
```

**Expected Output:**
```
TimeCreated : 2/12/2026 2:30:15 PM
Id          : 108
LevelDisplayName : Information
Message     : The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded.
ProviderName: Application Management Group Policy
```

**Advanced Event Query:**
```powershell
# Get detailed event information
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Application Management Group Policy'
} | Where-Object {
    $_.Message -like "*PuTTY*" -and 
    $_.Message -like "*Deploy SW*" -and 
    $_.Message -like "*succeeded*"
} | Select-Object @{
    Name = 'Time'
    Expression = {$_.TimeCreated}
}, @{
    Name = 'EventID'
    Expression = {$_.Id}
}, @{
    Name = 'Level'
    Expression = {$_.LevelDisplayName}
}, @{
    Name = 'Details'
    Expression = {$_.Message}
} | Format-List
```

**Simplified One-Liner:**
```powershell
# Concise event display
Get-WinEvent -LogName System | Where-Object {$_.ProviderName -eq "Application Management Group Policy" -and $_.Message -like "*PuTTY*succeeded*"} | Select-Object TimeCreated, Id, Message
```

**Export Events to CSV:**
```powershell
# Export for documentation
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Application Management Group Policy'
} | Where-Object {$_.Message -like "*PuTTY*"} | Export-Csv -Path "C:\Temp\putty-install-events.csv" -NoTypeInformation
```

## PowerShell Event Log Techniques

### FilterHashtable Method (Recommended)

**Basic Syntax:**
```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Application Management Group Policy'
    Id = 108
}
```

**Benefits:**
- Fast (server-side filtering)
- Uses indexed properties
- More efficient than Where-Object
- Better for large log files

**Common FilterHashtable Parameters:**
| Parameter | Description | Example |
|-----------|-------------|---------|
| LogName | Log to query | 'System', 'Application' |
| ProviderName | Event source | 'Microsoft-Windows-Kernel-General' |
| Id | Event ID | 1000, 108 |
| Level | Severity (1-5) | 2 (Error), 4 (Information) |
| StartTime | Begin date/time | (Get-Date).AddDays(-7) |
| EndTime | End date/time | Get-Date |
| Keywords | Event keywords | 0x8000000000000000 |

### Where-Object Filtering

**String Matching:**
```powershell
# Filter by message content
Get-WinEvent -LogName System | Where-Object {$_.Message -like "*PuTTY*"}
```

**Multiple Conditions:**
```powershell
# AND logic
Get-WinEvent -LogName System | Where-Object {
    $_.ProviderName -eq "Application Management Group Policy" -and
    $_.Id -eq 108 -and
    $_.TimeCreated -gt (Get-Date).AddHours(-1)
}
```

**Comparison Operators:**
- `-eq`: Equals
- `-ne`: Not equals
- `-like`: Wildcard match (* and ?)
- `-match`: Regex match
- `-gt`: Greater than
- `-lt`: Less than
- `-ge`: Greater or equal
- `-le`: Less or equal

### Time-Based Queries

**Last 24 Hours:**
```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    StartTime = (Get-Date).AddDays(-1)
}
```

**Specific Date Range:**
```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    StartTime = Get-Date "2026-02-12 00:00:00"
    EndTime = Get-Date "2026-02-12 23:59:59"
}
```

**Most Recent Events:**
```powershell
# Get last 100 events
Get-WinEvent -LogName System -MaxEvents 100

# Get last 10 events from specific source
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Application Management Group Policy'
} -MaxEvents 10
```

### Error Handling

**Try-Catch for Event Queries:**
```powershell
try {
    $Events = Get-WinEvent -FilterHashtable @{
        LogName = 'System'
        ProviderName = 'Application Management Group Policy'
    } -ErrorAction Stop
    
    Write-Host "Found $($Events.Count) events"
} catch {
    Write-Warning "No events found or error occurred: $_"
}
```

**Suppress Errors:**
```powershell
# SilentlyContinue doesn't show errors
$Events = Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'NonExistent'
} -ErrorAction SilentlyContinue

if ($Events) {
    # Process events
} else {
    Write-Host "No events found"
}
```

## GPO Management Best Practices

### Planning GPOs

1. **Use OUs for Organization**
   - Create OU structure matching business needs
   - Group similar objects (workstations, servers, users)
   - Apply GPOs at appropriate OU level

2. **Naming Conventions**
   - Descriptive names: "Deploy Adobe Reader" not "GPO1"
   - Include purpose: "SEC-Disable USB" for security policies
   - Include scope: "WKS-" for workstation policies

3. **Documentation**
   - Document GPO purpose in description field
   - Maintain external documentation
   - Note policy settings and their reasons

### Testing GPOs

1. **Test OU**
   - Create dedicated test OU
   - Move test computer to test OU
   - Apply and verify GPO
   - Monitor for issues before production

2. **Incremental Rollout**
   - Apply to small group first
   - Monitor for problems
   - Gradually expand scope
   - Have rollback plan ready

3. **Monitoring**
   - Check Event Viewer for errors
   - Verify desired configuration applied
   - Test from user perspective
   - Document results

### GPO Troubleshooting

**GPO Not Applying:**
```powershell
# Check GPO replication status
Get-GPO -Name "Deploy SW" | Select-Object DisplayName, ModificationTime

# Verify GPO links
Get-GPInheritance -Target "OU=Software Deploy,DC=firstname,DC=local"

# Check if computer is in correct OU
Get-ADComputer -Identity wks01-yourname | Select-Object DistinguishedName

# Force GPO update
gpupdate /force

# Generate GPO report
gpresult /h C:\Temp\gpresult.html
```

**Software Not Installing:**
- Verify MSI path is accessible (UNC path)
- Check share permissions (Domain Computers need Read)
- Verify computer is in linked OU
- Check for blocking or filtering
- Review Event Viewer for errors
- Ensure computer restarted after gpupdate

**Common Issues:**
| Issue | Cause | Solution |
|-------|-------|----------|
| GPO doesn't apply | Computer not in OU | Move computer, run gpupdate |
| Share access denied | Incorrect permissions | Add Domain Computers to share |
| MSI not found | Wrong path | Use UNC path, verify connectivity |
| Installation fails | Corrupted MSI | Re-download installer |
| Slow startup | Large software | Expected; optimize network |

## PowerShell Scripts for GPO Management

### Query GPO Information
```powershell
# List all GPOs in domain
Get-GPO -All | Select-Object DisplayName, CreationTime, ModificationTime | Sort-Object DisplayName

# Get specific GPO details
Get-GPO -Name "Deploy SW" | Format-List *

# Find GPOs linked to OU
Get-GPInheritance -Target "OU=Software Deploy,DC=firstname,DC=local" | Select-Object -ExpandProperty GpoLinks

# Get GPO report (HTML)
Get-GPOReport -Name "Deploy SW" -ReportType Html -Path "C:\Temp\DeploySW-Report.html"

# Get all GPO reports
Get-GPO -All | ForEach-Object {
    Get-GPOReport -Name $_.DisplayName -ReportType Html -Path "C:\Temp\$($_.DisplayName)-Report.html"
}
```

### Software Deployment Report
```powershell
# List all software packages deployed via GPO
Get-GPO -All | ForEach-Object {
    $GPO = $_
    $Report = [xml](Get-GPOReport -Guid $GPO.Id -ReportType Xml)
    $Software = $Report.GPO.Computer.ExtensionData | Where-Object {$_.Name -eq "Software Installation"}
    
    if ($Software) {
        $Software.Extension.Package | ForEach-Object {
            [PSCustomObject]@{
                GPOName = $GPO.DisplayName
                PackageName = $_.Name
                Version = $_.Version
                Deployment = $_.Deployment
            }
        }
    }
}
```

### Create GPO Backup
```powershell
# Backup single GPO
Backup-GPO -Name "Deploy SW" -Path "C:\GPO-Backups" -Comment "Before major change"

# Backup all GPOs
Backup-GPO -All -Path "C:\GPO-Backups"

# Restore GPO from backup
Restore-GPO -Name "Deploy SW" -Path "C:\GPO-Backups\{GUID}"
```

## Topics for Further Research

### 1. Advanced Group Policy Features

**Question**: What advanced GPO features exist beyond basic software deployment and security policies?

**Research Results**:
Group Policy offers extensive capabilities beyond fundamental software and security management. Advanced features include:

**Preferences vs Policies**: GPP (Group Policy Preferences) differs from traditional policies. Policies enforce settings and prevent user modification (locked down), while Preferences set defaults but allow user changes. Preferences support environment variables, item-level targeting, and update/replace modes. Useful for drive mappings, printers, registry settings, and shortcuts without rigid enforcement.

**Item-Level Targeting**: Apply GPO settings based on granular criteria: computer name patterns, IP address ranges, organizational unit membership, security group membership, WMI queries, disk space, operating system version, user/computer membership, and custom environmental variables. Enables precise policy application without creating multiple GPOs. Example: Deploy software only to computers with >10GB free space in specific IP subnet.

**WMI Filters**: Apply GPOs based on hardware/software attributes queried via WMI: RAM amount, processor architecture, operating system version, installed software, domain controller type, and custom WMI queries. Example: Apply high-performance settings only to computers with 16GB+ RAM. WMI filters evaluated before GPO processing, improving efficiency.

**Security Filtering**: Control which users/computers receive GPO beyond OU structure. Default: Authenticated Users get policy. Can restrict to specific security groups, computer accounts, or users. Useful for pilot deployments or excluding specific accounts from policy.

**Loopback Processing**: Override user policies based on computer location. Merge mode: Combines user's normal policies with computer-based user policies. Replace mode: Only applies computer-based user policies, ignoring user's normal policies. Critical for kiosk computers, shared workstations, terminal servers where consistent experience needed regardless of logged-in user.

These advanced features enable sophisticated, flexible policy deployment matching complex organizational requirements without OU restructuring.

### 2. AppLocker vs Software Restriction Policies

**Question**: How does AppLocker compare to Software Restriction Policies for application control?

**Research Results**:
Both AppLocker and Software Restriction Policies (SRP) control which applications users can run, but AppLocker offers superior features and security.

**Software Restriction Policies** (Windows XP/2003 era technology):
- Rules based on: Hash (file signature), Certificate (publisher), Path (location), Internet Zone
- Simple allowed/disallowed model
- Limited to administrators for configuration
- No audit mode (can't test without enforcement)
- No per-user exceptions
- Bypassed by running from alternative locations
- Still supported but deprecated

**AppLocker** (Windows 7/2008 R2 and newer):
- All SRP rule types plus Publisher rules with version ranges
- Rule collections: Executable, Windows Installer, Scripts, Packaged apps, DLLs
- Audit mode: Test rules without blocking
- Automatic rule generation: Scan folder and create rules
- Import/export rules between systems
- Per-user exceptions within rules
- Better path handling with variables (%PROGRAMFILES%, %OSDRIVE%)
- Integration with software metering and inventory

**Rule Types Comparison**:

**Publisher Rules** (AppLocker strength): Based on digital signature. Allows version ranges: "Adobe Reader 11.0 or later by Adobe Systems." Survives software updates and moves. Recommended rule type when available.

**Path Rules**: Allow/deny based on file location. Variables prevent bypass attempts. Weak against copying executables. Useful for line-of-business apps in fixed locations.

**Hash Rules**: Based on file hash (fingerprint). Survives location changes. Must update rule after application updates. Computationally expensive. Best for small number of fixed applications.

**Execution Pattern**:
AppLocker evaluated before program runs. Default rule: Administrators can run everything, Users can run from Program Files and Windows directory. Recommend starting with audit mode, reviewing logs, then enforcing. Common pattern: Allow all Microsoft Windows components, allow signed applications from trusted publishers, explicitly allow business-critical unsigned applications, deny everything else.

**Performance Impact**: Minimal on modern hardware. DLL rules have higher overhead (evaluated on every DLL load). Most environments only use Executable and Script rules. Hash rules slowest due to calculation on each execution.

**Best Practice**: Use AppLocker for Windows 7+ environments. Transition from SRP to AppLocker during Windows 10 migration. Start permissive (audit mode), gradually restrict based on real-world usage data.

### 3. Group Policy Slow Link Detection and Processing

**Question**: How does Group Policy handle slow network connections and what optimizations exist?

**Research Results**:
Group Policy Slow Link Detection prevents GPO processing over slow connections, improving user experience and reducing network traffic. Understanding and configuring this feature is critical for remote and mobile users.

**Slow Link Threshold**: Windows considers connection "slow" if bandwidth below threshold. Default: 500 Kbps for wired, determined dynamically for wireless. Measured using ICMP echo request/response timing during GPO processing. Can be configured per GPO extension. Formula: (RTT latency × packet size) determines effective bandwidth.

**Slow Link Behavior**:
Most policy extensions skip processing over slow links by default:
- **Always Process**: Security Settings, Administrative Templates, EFS recovery, IP Security, Wireless policy
- **Skip by Default**: Software Installation, Folder Redirection, Scripts, Disk Quotas, Group Policy Preferences

**Configuration**: Each GPO extension has separate slow link processing setting. Configure via: Computer Configuration → Administrative Templates → System → Group Policy → Configure (extension name) policy processing. Options: Process even if connection is slow, Do not apply during periodic background processing, Allow processing across slow network connection.

**Software Installation**: Never processes over slow links (by design). Large MSI files impractical over slow connections. For remote users: Install software while on corporate network, use BITS (Background Intelligent Transfer Service), implement BranchCache at remote sites, consider VDI/Remote Desktop for application delivery.

**Folder Redirection**: Processes over slow links but with considerations. Initial redirection copies files (slow). Subsequent syncs use Offline Files (intelligent). Configure: User Configuration → Policies → Windows Settings → Folder Redirection → (folder name) → Settings → Policy Removal → "Leave folder in new location."

**Optimization Strategies**:
**Background Refresh**: Reduce frequency over slow links. Default: 90-120 minutes. Increase to 6-12 hours for mobile users.

**Asynchronous Processing**: Apply policies in background during login (don't wait). Computer Configuration → Administrative Templates → System → Logon → Always wait for network at computer startup and logon = Disabled (for mobile users).

**Startup/Logon Script Optimization**: Use lightweight scripts. Implement timeout values. Background execution when possible. Consider scheduled tasks instead of GPO scripts.

**BranchCache**: Cache GPO files at remote sites. Reduces WAN bandwidth. Requires Windows 7+ clients, Server 2008 R2+ DCs.

**DirectAccess/Always On VPN**: Maintain fast connection to corporate network. Apply policies seamlessly. Consider security implications of "always connected."

**Monitoring**: Event Viewer → Applications and Services Logs → Microsoft → Windows → GroupPolicy → Operational. Event 5312: Slow link detected. Event 5314: GPO processing skipped due to slow link. Use GP Results/GP Modeling to simulate slow link behavior.

**Best Practice**: Test policies over various connection speeds. Configure mobile/remote users separately from office users. Implement group policy logging. Use GP Results reports to verify expected behavior. Consider Windows Update for Business and Intune for cloud-based management reducing dependency on traditional GPO.

## Key Learnings

### Active Directory OU Management

1. **OUs Enable Organization**: Container for applying policies, delegating administration, reflecting organizational structure

2. **Accidental Deletion Protection**: Default safety mechanism prevents accidental OU deletion; must explicitly disable

3. **Distinguished Names**: Fully qualified paths to AD objects; essential for scripting and automation

4. **PowerShell Efficiency**: Remote PowerShell enables Server Core management; faster than GUI for repetitive tasks

### Group Policy Deployment

1. **Centralized Management**: Single GPO deploys software to hundreds/thousands of computers automatically

2. **Network Share Requirements**: Software packages must be accessible via UNC path; share permissions critical

3. **Computer vs User GPOs**: Computer GPOs apply to all users on system; User GPOs apply to specific users

4. **Timing Matters**: Computer policies at startup; User policies at logon; Software installation requires restart

5. **Event Logs Verify Success**: Windows logs all GPO activity; Event Viewer essential for troubleshooting

### PowerShell for Administration

1. **Remote Management**: Enter-PSSession enables Server Core administration from GUI systems

2. **Filtering Events**: FilterHashtable faster than Where-Object; use for large log files

3. **Pipeline Power**: Combine cmdlets for complex queries; filter early for performance

4. **Error Handling**: Try-Catch blocks prevent script failures; ErrorAction controls error behavior

## Security Considerations

### Share Permissions

**Principle of Least Privilege**:
- Grant only necessary permissions
- Read access sufficient for software deployment
- Domain Computers group for computer-installed software
- Domain Users group for user-installed software

**NTFS vs Share Permissions**:
- Most restrictive permissions apply
- Set both NTFS and Share permissions
- NTFS enforced locally and remotely
- Share permissions only apply over network

### GPO Security Filtering

**Control GPO Application**:
- Limit to specific security groups
- Exclude test accounts during rollout
- Prevent unauthorized policy application
- Audit GPO changes and applications

**Delegated Administration**:
- Grant GPO editing rights carefully
- Link GPO permissions separate from edit permissions
- Audit trail for all GPO modifications
- Principle of least privilege for delegation

### Software Deployment Security

**Verify Software Sources**:
- Download from official vendors only
- Verify digital signatures on MSI files
- Check file hashes before deployment
- Maintain software library inventory

**Testing Requirements**:
- Test all software in lab environment
- Verify compatibility with existing applications
- Check for malware/adware
- Review EULA and licensing

## Network Topology

```
                    [Active Directory Domain]
                    firstname.local
                    DC: ad01 (10.0.5.5)
                           |
                    ---------------
                    |             |
              [mgmt01]        [wks01]
             10.0.5.10       10.0.5.100
        (Management Server)  (Workstation)
                |                  |
                |                  |
        \\mgmt01\Software    Receives GPO
       (PuTTY MSI File)      "Deploy SW"
                                  |
                            [Software Deploy OU]
                            - wks01-yourname
                            - firstname.lastname
                                  |
                            Linked GPO: Deploy SW
                            - Computer Config
                            - Software Installation
                            - PuTTY MSI (Assigned)

GPO Application Flow:
1. wks01 boots up
2. Authenticates to ad01
3. Queries for applied GPOs
4. Receives "Deploy SW" GPO
5. Reads MSI path from GPO
6. Accesses \\mgmt01\Software\putty.msi
7. Installs software silently
8. Logs event to System log
9. Completes startup, shows login
```

## Conclusion

This lab successfully demonstrated enterprise software deployment using Active Directory Group Policy Objects, showcasing how IT departments automate software distribution at scale. Key achievements include managing Organizational Units via PowerShell for efficient Server Core administration, creating network shares with proper permissions for software distribution, configuring Group Policy Objects to automate software deployment, verifying policy application through Event Viewer analysis using both GUI and PowerShell methods, and understanding GPO inheritance, linking, and application timing.

Group Policy Objects provide powerful centralized management capabilities, enabling consistent configuration across large Windows environments. The ability to deploy software automatically eliminates manual installation across hundreds or thousands of computers, reducing administrative overhead while ensuring compliance and standardization. The integration with Active Directory's organizational structure through OUs enables targeted policy application matching business requirements.

PowerShell proved essential for modern Windows administration, particularly for managing Server Core systems without GUI interfaces. The ability to query event logs programmatically enables automated monitoring and reporting. Remote PowerShell sessions provide efficient command-line administration without RDP overhead, essential for managing multiple servers.

These skills form the foundation for enterprise Windows administration, demonstrating Infrastructure as Code principles where configurations are defined, version-controlled, and automatically applied. Understanding GPO mechanics enables troubleshooting policy issues, optimizing policy processing, and designing efficient policy architectures for complex organizations.

## Next Steps

- Explore advanced GPO features (Preferences, Item-Level Targeting, WMI Filters)
- Implement AppLocker for application control
- Create custom Administrative Templates for line-of-business applications
- Configure Folder Redirection and Offline Files via GPO
- Implement Group Policy-based security hardening
- Explore GPO backup, restore, and disaster recovery procedures
- Set up GPO reporting and compliance monitoring
- Integrate with SCCM/Intune for hybrid cloud management
- Implement Starter GPOs for consistent policy templates
- Create automated GPO documentation and change tracking