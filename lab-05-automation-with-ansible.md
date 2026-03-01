# SYS-265 Tech Journal - Automation with Ansible

## Lab Overview

This lab introduced infrastructure automation using Ansible, an agentless configuration management and orchestration tool. The objectives included deploying an Ansible control node, configuring managed Linux and Windows hosts, implementing SSH key-based authentication for automation, executing ad-hoc commands and playbooks, deploying software using Ansible Galaxy roles, and automating Windows administration tasks using Ansible modules.

## Lab Environment

### Network Infrastructure Changes

**Systems Removed:**
- web01, nmon01, docker01 (powered down and deleted)

**Systems Retained:**
- fw01: pfSense firewall/router
- ad01: Windows Server 2022 Core (Domain Controller)
- mgmt01: Windows Server 2022 with GUI
- wks01: Windows 11 workstation

**New Systems Added:**
- **controller**: Ansible control node (10.0.5.90/24)
- **ansible1**: Managed Linux host (10.0.5.91/24)
- **ansible2**: Managed Linux host (10.0.5.92/24)

### Network Configuration
```
IP Addressing:
- controller: 10.0.5.90/24
- ansible1: 10.0.5.91/24
- ansible2: 10.0.5.92/24
- mgmt01: 10.0.5.10/24
- wks01: 10.0.5.100/24

Gateway: 10.0.5.2 (fw01)
DNS: 10.0.5.5 (ad01)
Domain: [firstname].local
```

## Initial System Configuration

### User Account Setup

**On controller:**
```bash
# Create named sudo user
sudo adduser [yourname]
sudo usermod -aG sudo [yourname]

# Create deployer sudo user
sudo adduser deployer
sudo usermod -aG sudo deployer

# Set deployer password (use same on all systems)
sudo passwd deployer
```

**On ansible1 and ansible2:**
```bash
# Create deployer sudo user
sudo adduser deployer
sudo usermod -aG sudo deployer

# Set deployer password (MUST be same as controller)
sudo passwd deployer

# Verify sudo access
sudo -l -U deployer
```

**Why "deployer" user?**
- Dedicated automation account
- Separate from personal admin accounts
- Can be audited independently
- Follows principle of least privilege
- Same credentials across all managed hosts simplifies automation

### Standard Linux Configuration

**For all Linux systems (controller, ansible1, ansible2):**

1. **Static IP Configuration**
2. **DNS Configuration**
   - DNS Server: 10.0.5.5
   - Search domain: [firstname].local
3. **Hostname Configuration**
   ```bash
   sudo hostnamectl set-hostname [system]-[yourname]
   ```
4. **DNS Records** (created on ad01)
   - A records: controller, ansible1, ansible2
   - PTR records for all systems
5. **Disable Root SSH** (edit /etc/ssh/sshd_config)
6. **Firewall Configuration**
   ```bash
   sudo firewall-cmd --permanent --add-service=ssh
   sudo firewall-cmd --reload
   ```

### Flight Check Verification

**From mgmt01, SSH to controller:**
```bash
ssh [yourname]@controller-[yourname].[firstname].local
```

**DNS Resolution Test:**
```bash
# Test DNS resolution against ad01
nslookup controller-[yourname].[firstname].local 10.0.5.5
nslookup ansible1-[yourname].[firstname].local 10.0.5.5
nslookup ansible2-[yourname].[firstname].local 10.0.5.5
```

**Connectivity Test:**
```bash
# Test network connectivity
ping -c 4 ansible1-[yourname].[firstname].local
ping -c 4 ansible2-[yourname].[firstname].local
ping -c 4 champlain.edu
```

**Switch to Deployer User:**
```bash
# Switch to deployer account
sudo su - deployer

# Verify current user
whoami
# Output: deployer

# Verify sudo access
sudo whoami
# Output: root
```

## Installing Ansible

### Ansible Installation on Controller

**Using DNF (RHEL-based systems):**
```bash
# Update system
sudo dnf update -y

# Install EPEL repository (Extra Packages for Enterprise Linux)
sudo dnf install -y epel-release

# Install Ansible
sudo dnf install -y ansible

# Verify installation
ansible --version
```

**Expected Output:**
```
ansible [core 2.14.2]
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/home/deployer/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python3.9/site-packages/ansible
  ansible collection location = /home/deployer/.ansible/collections:/usr/share/ansible/collections
  executable location = /usr/bin/ansible
  python version = 3.9.16 (main, Dec  7 2022, 00:00:00) [GCC 11.3.1 20221121 (Red Hat 11.3.1-4)]
  jinja version = 3.1.2
  libyaml = True
```

**Key Ansible Components:**
- **ansible-core**: Main Ansible engine
- **ansible-playbook**: Execute playbooks
- **ansible-galaxy**: Download community roles
- **ansible-doc**: Documentation for modules

### Configuring Passwordless Sudo

**Create /etc/sudoers.d/sys265 on ALL Linux systems:**

```bash
# On controller, ansible1, ansible2
sudo visudo -f /etc/sudoers.d/sys265
```

**Add this line:**
```
deployer ALL=(ALL) NOPASSWD: ALL
```

**Explanation:**
- `deployer`: Username
- `ALL=(ALL)`: Can run commands as any user on any host
- `NOPASSWD`: No password prompt for sudo
- `ALL`: Can execute any command

**Why this is needed:**
- Ansible needs to elevate privileges on managed hosts
- `become: yes` in playbooks requires passwordless sudo
- Alternative: use `--ask-become-pass` flag (less automated)

**Test passwordless sudo:**
```bash
# As deployer user
sudo whoami
# Should return 'root' without password prompt
```

**Security Note:**
- Only use NOPASSWD for dedicated automation accounts
- Never use for personal admin accounts
- Limit to specific commands in production environments

## SSH Key Authentication for Ansible

### Generating SSH Key Pair

**As deployer user on controller:**
```bash
# Generate RSA key pair with passphrase
ssh-keygen -t rsa -b 4096

# Prompts:
# Enter file: [Press Enter for default]
# Enter passphrase: [Enter a passphrase]
# Enter passphrase again: [Confirm passphrase]
```

**Key Files Created:**
```
/home/deployer/.ssh/id_rsa       # Private key (keep secret)
/home/deployer/.ssh/id_rsa.pub   # Public key (distribute)
```

**Why use a passphrase?**
- Adds extra security layer
- Even if private key is stolen, attacker needs passphrase
- Use ssh-agent to cache passphrase (covered later)

### Distributing Public Key to Managed Hosts

**Using ssh-copy-id (easiest method):**
```bash
# Copy to ansible1
ssh-copy-id deployer@ansible1-[yourname].[firstname].local

# Copy to ansible2
ssh-copy-id deployer@ansible2-[yourname].[firstname].local
```

**Process:**
1. Prompts for deployer password on target host
2. Copies public key to target's ~/.ssh/authorized_keys
3. Sets proper permissions automatically

**Manual Method (if ssh-copy-id unavailable):**
```bash
# Display public key
cat ~/.ssh/id_rsa.pub

# SSH to target host
ssh deployer@ansible1-[yourname].[firstname].local

# On target host:
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
# Paste public key, save

chmod 600 ~/.ssh/authorized_keys
exit
```

### Using SSH Agent for Passphrase Management

**Start ssh-agent and add key:**
```bash
# Start ssh-agent
eval $(ssh-agent)

# Add private key (will prompt for passphrase once)
ssh-add ~/.ssh/id_rsa

# Verify key is loaded
ssh-add -l
```

**Benefits:**
- Enter passphrase once per session
- All subsequent SSH connections use cached key
- More secure than passwordless keys
- Essential for Ansible automation with passphrase-protected keys

### Testing SSH Key Authentication

**Test from controller to ansible1:**
```bash
# Should connect without password
ssh deployer@ansible1-[yourname].[firstname].local

# Once connected, test passwordless sudo
sudo whoami
# Should return 'root' without password prompt

# Exit
exit
```

**Test from controller to ansible2:**
```bash
ssh deployer@ansible2-[yourname].[firstname].local
sudo whoami
exit
```

**Success Criteria:**
- No password prompt for SSH connection
- No password prompt for sudo elevation
- Direct access to managed hosts

## Ansible Configuration

### Directory Structure

**Create Ansible directory structure:**
```bash
# As deployer on controller
cd ~
mkdir -p ansible/roles
cd ansible
```

**Directory Layout:**
```
/home/deployer/ansible/
├── ansible.cfg          # Ansible configuration
├── inventory            # Inventory file (hosts)
└── roles/              # Playbooks directory
    ├── webmin.yml
    └── windows_software.yml
```

### Creating Inventory File

**Create ~/ansible/inventory:**
```bash
nano inventory
```

**Initial Inventory Configuration:**
```ini
# Basic inventory - all hosts
[all]
ansible1-[yourname].[firstname].local
ansible2-[yourname].[firstname].local
```

**Inventory Explanation:**
- `[all]`: Group name containing all managed hosts
- Each line: fully qualified domain name (FQDN) of managed host
- Can also use IP addresses instead of hostnames
- Comments use `#` symbol

### First Ansible Command: Ping Module

**Test connectivity to all hosts:**
```bash
# Navigate to ansible directory
cd ~/ansible

# Run ansible ping module
ansible all -i inventory -m ping -u deployer
```

**Command Breakdown:**
- `ansible`: Ansible ad-hoc command
- `all`: Target all hosts in inventory
- `-i inventory`: Specify inventory file
- `-m ping`: Use ping module (not ICMP, tests Python/SSH)
- `-u deployer`: Connect as deployer user

**Expected Output:**
```
ansible1-yourname.firstname.local | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
ansible2-yourname.firstname.local | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

**Understanding Ansible Ping:**
- NOT traditional ICMP ping
- Tests: SSH connection, Python interpreter, privilege escalation
- Returns "pong" on success
- `"changed": false` means no system changes made

### Bonus: Packet Capture Analysis

**Capture Ansible traffic with tcpdump:**
```bash
# On ansible1, as root:
sudo tcpdump -i eth0 -nn port 22 -w ansible-traffic.pcap

# On controller, run ansible ping
ansible ansible1-yourname.firstname.local -i inventory -m ping -u deployer

# Stop tcpdump (Ctrl+C)
# Analyze capture
sudo tcpdump -r ansible-traffic.pcap -A | less
```

**What the packets reveal:**
- SSH connection establishment (TCP handshake)
- SSH encrypted data transfer
- Python code transfer over SSH
- Module execution via SSH
- Results returned via SSH
- Connection termination

**Key Insight:** Ansible is agentless - it uses SSH to:
1. Connect to managed host
2. Transfer Python module code
3. Execute code remotely
4. Collect results
5. Clean up and disconnect

## Ad-Hoc Commands

### Running System Commands

**Execute arbitrary commands on managed hosts:**

```bash
# Check user ID on all hosts
ansible all -i inventory -m command -a "id" -u deployer

# Check hostname
ansible all -i inventory -m command -a "hostname" -u deployer

# Check OS version
ansible all -i inventory -m command -a "cat /etc/os-release" -u deployer

# Check disk usage
ansible all -i inventory -m command -a "df -h" -u deployer

# Check memory usage
ansible all -i inventory -m command -a "free -h" -u deployer

# List running processes
ansible all -i inventory -m command -a "ps aux" -u deployer

# Check network interfaces
ansible all -i inventory -m command -a "ip addr show" -u deployer
```

**Command Module vs Shell Module:**
```bash
# command module (safer, no shell processing)
ansible all -i inventory -m command -a "uptime" -u deployer

# shell module (allows pipes, redirects, variables)
ansible all -i inventory -m shell -a "uptime | grep load" -u deployer
```

**Using become for privilege escalation:**
```bash
# Commands requiring root access
ansible all -i inventory -m command -a "systemctl status firewalld" -u deployer --become

# Install package (requires root)
ansible all -i inventory -m dnf -a "name=vim state=present" -u deployer --become
```

### Inventory Groups

**Update inventory with groups:**
```bash
nano inventory
```

**Enhanced Inventory with Groups:**
```ini
# All managed hosts
[all]
ansible1-[yourname].[firstname].local
ansible2-[yourname].[firstname].local

# Web servers group
[webmin]
ansible2-[yourname].[firstname].local

# Database servers (example)
[database]
# empty for now
```

**Testing group-based targeting:**
```bash
# Ping only webmin group
ansible webmin -i inventory -m ping -u deployer

# Run command only on webmin hosts
ansible webmin -i inventory -m command -a "hostname" -u deployer
```

**Benefits of Groups:**
- Target specific subsets of infrastructure
- Apply configurations to server types
- Organize hosts by function, location, or environment
- Simplify playbook targeting

## Ansible Playbooks

### Understanding Playbooks

**Playbooks vs Ad-Hoc Commands:**
- **Ad-hoc**: One-time commands, quick tasks
- **Playbooks**: Reusable, orchestrated, version-controlled automation

**Playbook Format:**
- Written in YAML (Yet Another Markup Language)
- Define state, not steps (declarative)
- Idempotent (safe to run multiple times)
- Version controlled with infrastructure code

### Installing Webmin via Ansible Galaxy

**What is Ansible Galaxy?**
- Repository of community-contributed Ansible roles
- Similar to Docker Hub for containers
- Pre-built automation for common tasks
- Hosted at galaxy.ansible.com

**Webmin Overview:**
- Web-based system administration interface
- Manages Linux systems via browser
- Alternative to command-line administration
- Useful for less technical administrators

**Installing Webmin Role:**
```bash
# Install role from Ansible Galaxy
ansible-galaxy install cristiangsp.webmin

# Roles are installed to: ~/.ansible/roles/
```

**Create Webmin Playbook:**
```bash
cd ~/ansible/roles
nano webmin.yml
```

**Webmin Playbook Content:**
```yaml
---
- hosts: webmin
  become: yes
  roles:
    - cristiangsp.webmin
```

**Playbook Breakdown:**
- `---`: YAML document start marker
- `hosts: webmin`: Target hosts in webmin group
- `become: yes`: Execute with sudo privileges
- `roles:`: List of roles to apply
- `  - cristiangsp.webmin`: Role name from Galaxy

**YAML Formatting Rules:**
- Indentation matters (like Python)
- Use spaces, not tabs
- 2-space indentation standard
- Lists use dash (`-`) notation
- Key-value pairs use colon (`:`)

**Execute Webmin Playbook:**
```bash
# Run playbook
ansible-playbook -i inventory roles/webmin.yml -u deployer

# Watch output for:
# - Task execution
# - Changed/OK status
# - Any errors or warnings
```

**Playbook Output Interpretation:**
```
PLAY [webmin] *************************************************

TASK [Gathering Facts] ***************************************
ok: [ansible2-yourname.firstname.local]

TASK [cristiangsp.webmin : Install required packages] ********
changed: [ansible2-yourname.firstname.local]

TASK [cristiangsp.webmin : Download Webmin] ******************
changed: [ansible2-yourname.firstname.local]

TASK [cristiangsp.webmin : Install Webmin] *******************
changed: [ansible2-yourname.firstname.local]

PLAY RECAP ***************************************************
ansible2-yourname.firstname.local : ok=12 changed=8 unreachable=0 failed=0
```

**Status Meanings:**
- `ok`: Task executed, no changes needed
- `changed`: Task executed, changes made
- `failed`: Task execution failed
- `unreachable`: Cannot connect to host

### Accessing Webmin

**Webmin Configuration:**
- **Port**: 10000 (HTTPS)
- **URL**: https://ansible2-yourname.firstname.local:10000
- **Login**: root
- **Password**: ansible2 root password

**Firewall Configuration (if needed):**
```bash
# On ansible2
sudo firewall-cmd --permanent --add-port=10000/tcp
sudo firewall-cmd --reload
```

**From mgmt01 browser:**
1. Navigate to: https://ansible2-yourname.firstname.local:10000
2. Accept self-signed certificate warning
3. Login as root
4. Explore interface: System, Servers, Networking, etc.

**Webmin Features:**
- User and group management
- Package management
- Service control
- Firewall configuration
- File system management
- Log viewing

## Deploying Additional Roles

### Exploring Ansible Galaxy

**Browse available roles:**
- Website: https://galaxy.ansible.com
- Search by: OS, software, function
- Check role quality: downloads, rating, documentation
- Review role variables and requirements

**Popular Role Categories:**
- Web servers (Apache, Nginx)
- Databases (MySQL, PostgreSQL, MongoDB)
- Monitoring (Prometheus, Grafana, Nagios)
- Security (fail2ban, firewall, SELinux)
- Development tools (Docker, Git, Node.js)

### Example: Installing Additional Software on ansible1

**Option 1: Apache Web Server**

```bash
# Install Apache role
ansible-galaxy install geerlingguy.apache

# Create playbook
nano roles/apache.yml
```

**Apache Playbook:**
```yaml
---
- hosts: ansible1-[yourname].[firstname].local
  become: yes
  roles:
    - geerlingguy.apache
```

**Execute playbook:**
```bash
ansible-playbook -i inventory roles/apache.yml -u deployer
```

**Verify from mgmt01:**
```
http://ansible1-yourname.firstname.local
# Should display Apache default page
```

**Option 2: Docker**

```bash
# Install Docker role
ansible-galaxy install geerlingguy.docker

# Create playbook
nano roles/docker.yml
```

**Docker Playbook:**
```yaml
---
- hosts: ansible1-[yourname].[firstname].local
  become: yes
  roles:
    - geerlingguy.docker
```

**Execute and verify:**
```bash
ansible-playbook -i inventory roles/docker.yml -u deployer

# Verify Docker is running
ansible ansible1-yourname.firstname.local -i inventory -m command -a "docker --version" -u deployer --become
```

**Option 3: Monitoring with Node Exporter**

```bash
# Install Node Exporter role (Prometheus metrics)
ansible-galaxy install cloudalchemy.node_exporter

# Create playbook
nano roles/monitoring.yml
```

**Monitoring Playbook:**
```yaml
---
- hosts: ansible1-[yourname].[firstname].local
  become: yes
  roles:
    - cloudalchemy.node_exporter
```

**Execute and test:**
```bash
ansible-playbook -i inventory roles/monitoring.yml -u deployer

# Test metrics endpoint from mgmt01
curl http://ansible1-yourname.firstname.local:9100/metrics
```

## Windows Automation

### Preparing Windows Hosts for Ansible

**Ansible Windows Requirements:**
- OpenSSH Server (for connection)
- PowerShell (for module execution)
- WinRM (alternative to SSH, not used here)
- .NET Framework 4.5+

### Configuring OpenSSH on mgmt01

**Check if OpenSSH is installed:**
```powershell
# Run as Administrator
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'
```

**Install OpenSSH Server (if needed):**
```powershell
# Install OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# Start SSH service
Start-Service sshd

# Set to start automatically
Set-Service -Name sshd -StartupType 'Automatic'

# Verify service is running
Get-Service sshd
```

### Setting PowerShell as Default SSH Shell

**Why PowerShell?**
- Ansible Windows modules require PowerShell
- Default SSH shell is CMD (limited functionality)
- PowerShell provides full Windows management capabilities

**Configure PowerShell as SSH Shell:**
```powershell
# Enable console prompting
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

# Set PowerShell as default SSH shell
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

# Restart SSH service
Restart-Service sshd
```

**Configuration Breakdown:**
- `ConsolePrompting`: Enables proper prompt display
- `DefaultShell`: Registry key setting default shell
- Must restart sshd for changes to take effect

### Testing SSH Connection to Windows

**From controller, test SSH:**
```bash
# SSH to mgmt01
ssh deployer@mgmt01-[yourname].[firstname].local

# Should see PowerShell prompt:
PS C:\Users\deployer>

# Test PowerShell
Get-ComputerInfo | Select-Object WindowsVersion, OsArchitecture

# Exit
exit
```

**Troubleshooting SSH Issues:**
```powershell
# Check firewall rule for SSH
Get-NetFirewallRule -Name "OpenSSH-Server-In-TCP"

# If missing, create rule
New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22

# Check SSH service logs
Get-WinEvent -LogName "OpenSSH/Operational" -MaxEvents 10
```

### Configuring Windows in Ansible Inventory

**Update inventory for Windows hosts:**
```bash
nano inventory
```

**Enhanced Inventory with Windows:**
```ini
# Linux hosts
[all]
ansible1-[yourname].[firstname].local
ansible2-[yourname].[firstname].local

[webmin]
ansible2-[yourname].[firstname].local

# Windows hosts
[windows]
mgmt01-[yourname].[firstname].local
wks01-[yourname].[firstname].local

# Windows-specific variables
[windows:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_user=deployer
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

**Windows Variables Explanation:**
- `ansible_connection=ssh`: Use SSH instead of WinRM
- `ansible_shell_type=powershell`: Execute PowerShell commands
- `ansible_user=deployer`: SSH username
- `ansible_ssh_common_args`: Skip host key verification (lab only)

**Security Note:**
- `StrictHostKeyChecking=no` is convenient but insecure
- Production: properly manage SSH host keys
- Alternative: Use ansible.cfg for host key checking

### Distributing SSH Keys to Windows Hosts

**Copy SSH public key to mgmt01:**
```bash
# From controller
ssh-copy-id deployer@mgmt01-[yourname].[firstname].local
```

**If ssh-copy-id fails on Windows:**
```bash
# Display public key
cat ~/.ssh/id_rsa.pub

# SSH to mgmt01
ssh deployer@mgmt01-[yourname].[firstname].local

# In PowerShell on mgmt01:
# Create .ssh directory
mkdir $env:USERPROFILE\.ssh -Force

# Create authorized_keys file
New-Item -ItemType File -Path $env:USERPROFILE\.ssh\authorized_keys -Force

# Paste public key into file
notepad $env:USERPROFILE\.ssh\authorized_keys
# Paste key, save

# Set proper permissions (important!)
icacls "$env:USERPROFILE\.ssh\authorized_keys" /inheritance:r /grant:r "$env:USERNAME:F"
```

**Repeat for wks01:**
```bash
ssh-copy-id deployer@wks01-[yourname].[firstname].local
```

### Testing Ansible Windows Ping

**Run win_ping module:**
```bash
# From controller
ansible windows -i inventory -m win_ping
```

**Expected Output:**
```
mgmt01-yourname.firstname.local | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
wks01-yourname.firstname.local | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

**Common Error: Host Key Verification**
```
wks01-yourname.firstname.local | UNREACHABLE! => {
    "changed": false,
    "msg": "Host key verification failed.",
    "unreachable": true
}
```

**Solution 1: Accept Host Key Manually**
```bash
# SSH once to accept key
ssh deployer@wks01-[yourname].[firstname].local
# Type "yes" when prompted
exit
```

**Solution 2: Disable Host Key Checking (Lab Only)**
```bash
# Create ansible.cfg in working directory
nano ~/ansible/ansible.cfg
```

**ansible.cfg Content:**
```ini
[defaults]
host_key_checking = False
```

**Re-run win_ping:**
```bash
ansible windows -i inventory -m win_ping
# Should succeed for both hosts
```

## Windows Software Management with Chocolatey

### Understanding Chocolatey

**What is Chocolatey?**
- Package manager for Windows (like apt/dnf for Linux)
- Command-line software installation
- Centralized repository of Windows applications
- Automates installation, updates, and removal
- Ideal for automation and DevOps

**Chocolatey Benefits:**
- No manual downloads or click-through installers
- Consistent deployment across systems
- Scriptable installations
- Dependency management
- Silent installations (no user interaction)

### Creating Windows Software Playbook

**Create playbook:**
```bash
cd ~/ansible/roles
nano windows_software.yml
```

**Windows Software Playbook:**
```yaml
---
- name: Install software on Windows systems
  hosts: windows
  tasks:
    - name: Ensure Chocolatey is installed
      win_chocolatey:
        name: chocolatey
        state: present

    - name: Install Firefox
      win_chocolatey:
        name: firefox
        state: present

    - name: Install Google Chrome
      win_chocolatey:
        name: googlechrome
        state: present

    - name: Install 7-Zip
      win_chocolatey:
        name: 7zip
        state: present
```

**Playbook Breakdown:**
- `name`: Human-readable description
- `hosts: windows`: Target Windows group
- `tasks`: List of actions to perform
- `win_chocolatey`: Ansible module for Chocolatey
  - `name`: Package name from Chocolatey repository
  - `state: present`: Ensure package is installed
  - `state: absent`: Ensure package is removed
  - `state: latest`: Ensure latest version installed

### Executing Windows Software Playbook

**Run playbook:**
```bash
cd ~/ansible
ansible-playbook -i inventory roles/windows_software.yml
```

**Playbook Execution Output:**
```
PLAY [Install software on Windows systems] *******************

TASK [Gathering Facts] ***************************************
ok: [mgmt01-yourname.firstname.local]
ok: [wks01-yourname.firstname.local]

TASK [Ensure Chocolatey is installed] ***********************
changed: [mgmt01-yourname.firstname.local]
changed: [wks01-yourname.firstname.local]

TASK [Install Firefox] ***************************************
changed: [mgmt01-yourname.firstname.local]
changed: [wks01-yourname.firstname.local]

TASK [Install Google Chrome] *********************************
changed: [mgmt01-yourname.firstname.local]
changed: [wks01-yourname.firstname.local]

TASK [Install 7-Zip] *****************************************
changed: [mgmt01-yourname.firstname.local]
changed: [wks01-yourname.firstname.local]

PLAY RECAP ***************************************************
mgmt01-yourname.firstname.local : ok=5 changed=4 unreachable=0 failed=0
wks01-yourname.firstname.local : ok=5 changed=4 unreachable=0 failed=0
```

**Idempotency Test:**
```bash
# Run playbook again
ansible-playbook -i inventory roles/windows_software.yml

# Second run shows "ok" instead of "changed"
# Software already installed, no changes made
```

### Adding Notepad++ to Playbook

**Update playbook:**
```bash
nano roles/windows_software.yml
```

**Add Notepad++ task:**
```yaml
---
- name: Install software on Windows systems
  hosts: windows
  tasks:
    - name: Ensure Chocolatey is installed
      win_chocolatey:
        name: chocolatey
        state: present

    - name: Install Firefox
      win_chocolatey:
        name: firefox
        state: present

    - name: Install Google Chrome
      win_chocolatey:
        name: googlechrome
        state: present

    - name: Install 7-Zip
      win_chocolatey:
        name: 7zip
        state: present

    - name: Install Notepad++
      win_chocolatey:
        name: notepadplusplus
        state: present
```

**Run updated playbook:**
```bash
ansible-playbook -i inventory roles/windows_software.yml
```

### Verifying Installed Software

**From controller, check installed packages:**
```bash
# Query installed Chocolatey packages
ansible mgmt01-[yourname].[firstname].local -i inventory -m win_shell -a "choco list --local-only"
```

**Expected Output:**
```
mgmt01-yourname.firstname.local | CHANGED | rc=0 >>
Chocolatey v1.2.0
7zip 22.01
chocolatey 1.2.0
firefox 109.0.1
googlechrome 109.0.5414.120
notepadplusplus 8.4.8
5 packages installed.
```

**Verify from SSH session:**
```bash
# SSH to mgmt01
ssh deployer@mgmt01-[yourname].[firstname].local

# List installed packages
choco list --local-only

# Check specific application
choco list notepadplusplus

# Exit
exit
```

**Launch Notepad++ (from Windows):**
- Start Menu → Notepad++
- Or: Run `notepad++` from PowerShell



## Network Topology

```
                    [Ansible Controller]
                       10.0.5.90
                     (deployer user)
                           |
                     SSH Connections
                           |
        -------------------------------------------
        |                  |                      |
    10.0.5.91          10.0.5.92              Windows Hosts
     ansible1           ansible2               (SSH + PowerShell)
  (Linux Host)       (Linux Host)                    |
        |                  |                    -------------
        |                  |                    |           |
   General Purpose    Webmin Server        10.0.5.10  10.0.5.100
                     (Port 10000)          mgmt01      wks01
                                        (Win2022)   (Win11)

SSH Key Flow:
controller (deployer) → ansible1, ansible2, mgmt01, wks01
  - Private key: /home/deployer/.ssh/id_rsa (passphrase protected)
  - Public key: ~/.ssh/authorized_keys on each managed host
  - ssh-agent caches passphrase
```

## Conclusion

This lab successfully implemented enterprise-grade infrastructure automation using Ansible across heterogeneous Linux and Windows environments. Key achievements include deploying an Ansible control node with proper authentication and authorization, implementing SSH key-based automation with passphrase-protected keys and ssh-agent, executing ad-hoc commands and complex playbooks across multiple systems, deploying software using Ansible Galaxy community roles, and automating Windows administration using native Ansible modules and Chocolatey.

The lab demonstrated Ansible's power as an agentless automation platform capable of managing diverse infrastructure from a single control point. The declarative, idempotent nature of playbooks ensures consistent configuration across environments while remaining human-readable and version-controllable. Integration with Ansible Galaxy provides access to thousands of pre-built automation workflows, accelerating deployment of common services.

Windows automation capabilities showcased Ansible's cross-platform strengths, managing Windows systems through the same workflows as Linux hosts. The use of Chocolatey for software deployment demonstrates modern Windows administration practices aligned with DevOps principles. SSH-based connectivity proved more secure than traditional WinRM while providing consistent authentication across platforms.

These skills form the foundation for Infrastructure as Code (IaC) practices, enabling automated provisioning, configuration management, application deployment, and orchestration at scale. Ansible's simplicity and power make it ideal for organizations transitioning to automation while its extensive ecosystem supports advanced use cases in cloud, container, and network automation.

remediation