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
Domain: thomas.local
```

## Initial System Configuration

### User Account Setup

**On controller:**
```bash
# Create named sudo user
sudo adduser thomas
sudo usermod -aG sudo thomas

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
   - Search domain: thomas.local
3. **Hostname Configuration**
   ```bash
   sudo hostnamectl set-hostname [system]-thomas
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
ssh thomas@controller-thomas.thomas.local
```

**DNS Resolution Test:**
```bash
nslookup controller-thomas.thomas.local 10.0.5.5
nslookup ansible01-thomas.thomas.local 10.0.5.5
nslookup ansible02-thomas.thomas.local 10.0.5.5
```

**Connectivity Test:**
```bash
ping -c 4 ansible01-thomas.thomas.local
ping -c 4 ansible02-thomas.thomas.local
ping -c 4 champlain.edu
```

**Switch to Deployer User:**
```bash
sudo su - deployer
whoami
# Output: deployer

sudo whoami
# Output: root
```

## Installing Ansible

### Ansible Installation on Controller

**Using DNF (RHEL-based systems):**
```bash
sudo dnf update -y
sudo dnf install -y epel-release
sudo dnf install -y ansible

ansible --version
```

**Key Ansible Components:**
- **ansible-core**: Main Ansible engine
- **ansible-playbook**: Execute playbooks
- **ansible-galaxy**: Download community roles
- **ansible-doc**: Documentation for modules

### Configuring Passwordless Sudo

**Create /etc/sudoers.d/sys265 on ALL Linux systems:**

```bash
sudo visudo -f /etc/sudoers.d/sys265
```

**Add this line:**
```
deployer ALL=(ALL) NOPASSWD: ALL
```

**Why this is needed:**
- Ansible needs to elevate privileges on managed hosts
- `become: yes` in playbooks requires passwordless sudo
- Alternative: use `--ask-become-pass` flag (less automated)

**Security Note:**
- Only use NOPASSWD for dedicated automation accounts
- Never use for personal admin accounts
- Limit to specific commands in production environments

## SSH Key Authentication for Ansible

### Generating SSH Key Pair

**As deployer user on controller:**
```bash
ssh-keygen -t rsa -b 4096
```

**Key Files Created:**
```
/home/deployer/.ssh/id_rsa       # Private key (keep secret)
/home/deployer/.ssh/id_rsa.pub   # Public key (distribute)
```

### Distributing Public Key to Managed Hosts

**Using ssh-copy-id:**
```bash
ssh-copy-id deployer@ansible01-thomas.thomas.local
ssh-copy-id deployer@ansible02-thomas.thomas.local
```

**Important:** Make sure you run `ssh-copy-id` as the **deployer** user on the controller, not as your personal user (e.g., thomas). If you run it as the wrong user, the wrong public key gets copied and SSH key auth will fail.

### Using SSH Agent for Passphrase Management

```bash
eval $(ssh-agent)
ssh-add ~/.ssh/id_rsa
ssh-add -l
```

### Testing SSH Key Authentication

```bash
ssh deployer@ansible01-thomas.thomas.local
sudo whoami
# Should return 'root' without password prompt
exit

ssh deployer@ansible02-thomas.thomas.local
sudo whoami
exit
```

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
    ├── apache.yml
    └── windows_software.yml
```

### Ansible Configuration File

**Create ~/ansible/ansible.cfg:**
```ini
[defaults]
host_key_checking = false
```

This disables SSH host key checking, which prevents Ansible from failing when connecting to hosts for the first time.

### Creating Inventory File

**Create ~/ansible/inventory:**
```ini
[all]
ansible01-thomas.thomas.local
ansible02-thomas.thomas.local

[webmin]
ansible02-thomas.thomas.local

[windows]
mgmt01-thomas.thomas.local ansible_shell_type=powershell
wks01-thomas.thomas.local ansible_shell_type=cmd

[windows:vars]
ansible_user=tom.marshall-adm
ansible_password='localadmin123!'
ansible_connection=ssh

[database]
```

**Important Note on Windows Shell Types:** mgmt01 and wks01 may require different shell types. mgmt01 worked with `powershell` while wks01 required `cmd`. If one host fails with "Parameter format not correct," try switching its shell type. Set `ansible_shell_type` per host rather than in `[windows:vars]` to handle this.

### First Ansible Command: Ping Module

```bash
cd ~/ansible
ansible all -i inventory -m ping -u deployer
```

**Expected Output:**
```
ansible01-thomas.thomas.local | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
ansible02-thomas.thomas.local | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

**Understanding Ansible Ping:**
- NOT traditional ICMP ping
- Tests: SSH connection, Python interpreter, privilege escalation
- Returns "pong" on success
- `"changed": false` means no system changes made

## Ad-Hoc Commands

### Running System Commands

```bash
# Check hostname
ansible all -i inventory -m command -a "hostname" -u deployer

# Check uptime
ansible all -i inventory -m command -a "uptime" -u deployer

# Check OS version
ansible all -i inventory -m command -a "cat /etc/os-release" -u deployer

# Check disk usage
ansible all -i inventory -m command -a "df -h" -u deployer
```

**Using become for privilege escalation:**
```bash
ansible all -i inventory -m command -a "systemctl status firewalld" -u deployer --become
```

## Ansible Playbooks

### Installing Webmin via Ansible Galaxy

**Install Webmin Role:**
```bash
ansible-galaxy install semuadmin.webmin
```

**Create Webmin Playbook (roles/webmin.yml):**
```yaml
---
- hosts: webmin
  become: yes
  roles:
    - semuadmin.webmin
```

**Execute Webmin Playbook:**
```bash
cd ~/ansible
ansible-playbook -i inventory roles/webmin.yml -u deployer
```

**Important:** Always run `ansible-playbook` from `~/ansible`, not from `~/ansible/roles`. The `-i inventory` flag looks for the inventory file relative to your current directory.

**Accessing Webmin:**
- URL: https://ansible02-thomas.thomas.local:10000
- Login: root / deployer password

**Firewall (if needed on Rocky Linux):**
```bash
sudo firewall-cmd --permanent --add-port=10000/tcp
sudo firewall-cmd --reload
```

**If controller is Ubuntu (uses ufw instead of firewalld):**
```bash
sudo ufw allow 10000/tcp
```

### Deploying Apache to ansible1

**Install Apache Role:**
```bash
ansible-galaxy install geerlingguy.apache
```

**Create Apache Playbook (roles/apache.yml):**
```yaml
---
- name: Install Apache Name Server
  hosts: ansible01-thomas.thomas.local
  become: yes
  roles:
    - geerlingguy.apache
```

**Execute Apache Playbook:**
```bash
cd ~/ansible
ansible-playbook -i inventory roles/apache.yml -u deployer
```

**Verify:** Open browser to `http://ansible01-thomas.thomas.local` — should display the Rocky Linux HTTP Server Test Page.

**Firewall (if needed on ansible01):**
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

## Windows Automation

### Preparing Windows Hosts for Ansible

**Install and Configure OpenSSH on Windows hosts (mgmt01 and wks01):**

```powershell
# Run as Administrator in PowerShell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

**Configure PowerShell as Default SSH Shell (on mgmt01):**
```powershell
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Restart-Service sshd
```

**Open Firewall for SSH (if needed):**
```powershell
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

### Testing Windows Ping

```bash
ansible windows -i inventory -m win_ping -u tom.marshall-adm --ask-pass
```

**Expected Output:**
```
mgmt01-thomas.thomas.local | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
wks01-thomas.thomas.local | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

## Windows Software Management with Chocolatey

### Creating Windows Software Playbook

**Playbook (roles/windows_software.yml):**
```yaml
---
- name: Install Windows Software via Chocolatey
  hosts: windows
  tasks:
    - name: Install Chocolatey packages
      win_chocolatey:
        name:
          - 7zip
          - git
          - notepadplusplus
        state: present
```

**Execute:**
```bash
cd ~/ansible
ansible-playbook -i inventory roles/windows_software.yml
```

### Verifying Installed Software

**SSH into mgmt01 and list packages:**
```bash
ssh tom.marshall-adm@mgmt01-thomas.thomas.local
```
```powershell
C:\ProgramData\chocolatey\bin\choco.exe list
```

**Expected output shows:** 7zip, git, notepadplusplus, chocolatey and related packages installed.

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
   Apache Server     Webmin Server        10.0.5.10  10.0.5.100
   (Port 80)        (Port 10000)          mgmt01      wks01
                                        (Win2022)   (Win11)

SSH Key Flow:
controller (deployer) → ansible1, ansible2, mgmt01, wks01
  - Private key: /home/deployer/.ssh/id_rsa (passphrase protected)
  - Public key: ~/.ssh/authorized_keys on each managed host
  - ssh-agent caches passphrase
```

## Troubleshooting

This section documents issues encountered during the lab and how they were resolved.

### 1. ansible02 "No route to host" — Wrong Subnet Mask

**Problem:** Running `ssh-copy-id deployer@ansible02-thomas.thomas.local` returned:
```
ERROR: ssh: connect to host ansible02-thomas.thomas.local port 22: No route to host
```

**Cause:** ansible02 was configured with a `/8` subnet mask instead of `/24`. This put it on a different logical network from the controller.

**Fix:** Corrected the subnet mask to `/24` on ansible02 and restarted networking:
```bash
sudo systemctl restart networking
```

**Verification:**
```bash
ip a   # Confirm /24 mask
ping ansible02-thomas.thomas.local   # Confirm reachability
```

### 2. SSH Key Authentication — Permission Denied (publickey)

**Problem:** Ansible ping to ansible01 returned:
```
Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password)
```

**Cause:** `ssh-copy-id` was originally run as the `thomas` user, which copied thomas's public key instead of deployer's. Ansible connects as deployer, so deployer's key needs to be on the managed hosts.

**Fix:** Ran `ssh-copy-id` as the deployer user:
```bash
# On controller, as deployer:
ssh-copy-id deployer@ansible01-thomas.thomas.local
ssh-copy-id deployer@ansible02-thomas.thomas.local
```

If SSH key permissions are wrong on the target host, fix them:
```bash
sudo chmod 700 /home/deployer/.ssh
sudo chmod 600 /home/deployer/.ssh/authorized_keys
sudo chown -R deployer:deployer /home/deployer/.ssh
```

### 3. Inventory File Not Found / Unable to Parse

**Problem:** Running ansible-playbook from `~/ansible/roles` produced:
```
[WARNING]: Unable to parse /home/deployer/ansible/roles/inventory as an inventory source
[WARNING]: No inventory was parsed, only implicit localhost is available
```

**Cause:** The inventory file is located in `~/ansible/`, not `~/ansible/roles/`. Running commands from the wrong directory meant Ansible couldn't find the inventory.

**Fix:** Always run ansible commands from `~/ansible/`:
```bash
cd ~/ansible
ansible-playbook -i inventory roles/webmin.yml -u deployer
```

### 4. Ansible Module Typo — "plng" Instead of "ping"

**Problem:** Running the ad-hoc ping command returned:
```
"msg": "The module plng was not found in configured module paths"
```

**Cause:** Typo in the command — `plng` instead of `ping`.

**Fix:** Corrected the command:
```bash
ansible all -i inventory -m ping -u deployer
```

### 5. Ansible Galaxy Role Not Found

**Problem:** Running `ansible-galaxy install gerlingguy.apache` failed:
```
WARNING: gerlingguy.apache was NOT installed successfully
```

**Cause:** Typo in role name — `gerlingguy` instead of `geerlingguy` (missing an 'e').

**Fix:** Used the correct role name:
```bash
ansible-galaxy install geerlingguy.apache
```

### 6. YAML Syntax Errors in Playbooks

**Problem:** Running a playbook returned:
```
Syntax Error while loading YAML.
  mapping values are not allowed in this context
```

**Cause:** Incorrect indentation or formatting in the YAML file. YAML is very strict about spacing — using tabs instead of spaces or inconsistent indentation will break the file. Copy-pasting from web pages can also introduce hidden characters (like em-dashes instead of hyphens).

**Fix:** Opened the file in nano and carefully fixed the indentation. YAML rules:
- Use spaces only, never tabs
- 2-space indentation is standard
- Key-value pairs use `key: value` (space after colon)
- List items start with `- ` (dash + space)

### 7. wks01 — OpenSSH Server Not Installed

**Problem:** `win_ping` to wks01 failed with "No route to host" even though the VM was pingable. Manual SSH also failed. On wks01, `Get-Service sshd` returned "cannot find any service."

**Cause:** OpenSSH Server was not installed on wks01.

**Fix:** On wks01, opened PowerShell as Administrator and ran:
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

Also opened the firewall for SSH:
```powershell
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

### 8. Windows Hosts — Different Shell Types Required

**Problem:** With `ansible_shell_type=powershell` in `[windows:vars]`, wks01 failed with:
```
"module_stderr": "Parameter format not correct - :\r\n"
```

Changing to `ansible_shell_type=cmd` fixed wks01 but broke mgmt01 with a PowerShell parsing error.

**Cause:** mgmt01 had PowerShell configured as the default SSH shell, while wks01 used the default CMD shell. They needed different shell types.

**Fix:** Set `ansible_shell_type` per host instead of in group vars:
```ini
[windows]
mgmt01-thomas.thomas.local ansible_shell_type=powershell
wks01-thomas.thomas.local ansible_shell_type=cmd

[windows:vars]
ansible_user=tom.marshall-adm
ansible_password='localadmin123!'
ansible_connection=ssh
```

### 9. firewalld Not Installed on Ubuntu Controller

**Problem:** Running `sudo firewall-cmd --permanent --add-port=10000/tcp` on the controller returned a suggestion to install firewalld.

**Cause:** The controller runs Ubuntu, which uses `ufw` instead of `firewalld` (which is used on Rocky Linux / RHEL systems).

**Fix:** Used `ufw` instead:
```bash
sudo ufw allow 10000/tcp
```
Note: `ufw` applies rules immediately — no reload needed.

### General Troubleshooting Tips

- **Always run ansible commands from `~/ansible/`** — the inventory file lives there, and relative paths break if you're in the wrong directory.
- **Check typos carefully** — module names, role names, and hostnames must be exact.
- **Test SSH manually first** — if `ssh deployer@hostname` fails, Ansible will too. Fix SSH before troubleshooting Ansible.
- **Use `ansible.cfg` with `host_key_checking = false`** — prevents fingerprint prompts from blocking automation in a lab environment.
- **Check which user you're running as** — `ssh-copy-id` copies the *current user's* key, so run it as deployer, not your personal account.
- **YAML is whitespace-sensitive** — when in doubt, delete and retype the file cleanly in nano rather than trying to fix invisible formatting issues.
- **Windows hosts need OpenSSH installed and running** — don't assume it's there. Verify with `Get-Service sshd` on each Windows machine.

## Conclusion

This lab successfully implemented enterprise-grade infrastructure automation using Ansible across heterogeneous Linux and Windows environments. Key achievements include deploying an Ansible control node with proper authentication and authorization, implementing SSH key-based automation with passphrase-protected keys and ssh-agent, executing ad-hoc commands and complex playbooks across multiple systems, deploying software using Ansible Galaxy community roles (semuadmin.webmin and geerlingguy.apache), and automating Windows administration using native Ansible modules and Chocolatey.

The lab demonstrated Ansible's power as an agentless automation platform capable of managing diverse infrastructure from a single control point. The declarative, idempotent nature of playbooks ensures consistent configuration across environments while remaining human-readable and version-controllable. Integration with Ansible Galaxy provides access to thousands of pre-built automation workflows, accelerating deployment of common services.

Windows automation capabilities showcased Ansible's cross-platform strengths, managing Windows systems through the same workflows as Linux hosts. The use of Chocolatey for software deployment demonstrates modern Windows administration practices aligned with DevOps principles. SSH-based connectivity proved more secure than traditional WinRM while providing consistent authentication across platforms. A notable challenge was that different Windows hosts required different shell type configurations (powershell vs cmd), which was resolved by setting shell types per host in the inventory.

These skills form the foundation for Infrastructure as Code (IaC) practices, enabling automated provisioning, configuration management, application deployment, and orchestration at scale.