# SYS-265 Tech Journal - Git and Linux SSH Script Lab

## Lab Overview

This lab focused on implementing version control using Git across multiple systems and automating SSH security hardening through bash scripting. The objectives included setting up Git repositories on both Linux and Windows systems, understanding Git workflows (clone, add, commit, push, pull), implementing SSH key-based authentication, and creating automated scripts to provision secure SSH users with RSA key authentication.

## Lab Environment

### Systems Used
- **docker01**: Ubuntu Server with Git (10.0.5.12/24)
- **web01**: Linux server with Git (10.0.5.200/24)
- **mgmt01**: Windows Server 2022 with Git for Windows
- **GitHub**: Remote repository hosting

### Prerequisites
- Functional network connectivity between systems
- DNS resolution configured
- GitHub account with personal repository
- SSH access to Linux systems

## Part 1: Git Version Control

### Installing Git on Linux

**On docker01 (Ubuntu):**
```bash
# Update package index
sudo apt update

# Install git
sudo apt install -y git

# Verify installation
git --version
```

**Expected output:**
```
git version 2.34.1
```

### Initial Git Configuration

Before using Git, configure user identity:

```bash
# Set username
git config --global user.name "Your Name"

# Set email
git config --global user.email "your.email@example.com"

# Verify configuration
git config --list
```

**Why This Matters:**
- Git commits are tagged with author information
- Essential for collaboration and tracking changes
- Global config applies to all repositories on the system

### Cloning Repository to docker01

**Creating Working Directory:**
```bash
# Create directory for repositories
mkdir -p ~/repos
cd ~/repos
```

**Cloning from GitHub:**
```bash
# Clone private repository (requires authentication)
git clone https://github.com/[username]/[repo-name].git

# Navigate into cloned repository
cd [repo-name]

# View repository status
git status
```

**Authentication Methods:**
- HTTPS: Username + Personal Access Token (not password)
- SSH: SSH key-based authentication (covered later)

**Creating Personal Access Token (GitHub):**
1. GitHub Settings → Developer settings → Personal access tokens
2. Generate new token (classic)
3. Select scopes: `repo` (full control of private repositories)
4. Copy token (only shown once)
5. Use token as password when cloning

### Creating Directory Structure

**Organizing Configuration Files:**
```bash
# Create directory structure
mkdir -p SYS265/linux/
mkdir -p SYS265/windows/

# Create README file
nano README.md
```

**Example README.md:**
```markdown
# SYS-265 Repository

This repository contains configuration files, scripts, and documentation for SYS-265.

## Directory Structure

- `SYS265/linux/` - Linux configuration files and scripts
- `SYS265/windows/` - Windows configuration files and scripts
- `wiki/` - Course tech journal entries

## Systems

- docker01: Ubuntu Docker host
- web01: Linux web server
- mgmt01: Windows management server
```

### Git Workflow: Add, Commit, Push

**Adding Files to Staging:**
```bash
# Add specific file
git add README.md

# Add all files in directory
git add SYS265/

# Add all changes
git add .

# View staged changes
git status
```

**Git Status Output:**
```
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README.md
        new file:   SYS265/linux/.gitkeep
        new file:   SYS265/windows/.gitkeep
```

**Committing Changes:**
```bash
# Commit with message
git commit -m "Initial directory structure and README"

# View commit history
git log --oneline
```

**Commit Best Practices:**
- Use clear, descriptive commit messages
- Present tense: "Add feature" not "Added feature"
- Keep commits focused on single logical change
- Commit frequently

**Pushing to GitHub:**
```bash
# Push to remote repository (main branch)
git push origin main

# If prompted, enter GitHub username and Personal Access Token
```

**Understanding Git Push:**
- `origin`: Default name for remote repository
- `main`: Branch name (may be `master` on older repos)
- Uploads local commits to GitHub
- Makes changes visible to collaborators

### Git Checkout: Recovering Deleted Files

**Simulating Accidental Deletion:**
```bash
# Delete README.md locally
rm README.md

# Verify file is gone
ls -la README.md
# ls: cannot access 'README.md': No such file or directory

# Check git status
git status
# Shows: deleted: README.md
```

**Recovering Deleted File:**
```bash
# Restore file from last commit
git checkout -- README.md

# Alternative (newer Git syntax)
git restore README.md

# Verify file is restored
ls -la README.md
cat README.md
```

**Key Concept:**
- `git checkout` retrieves file from last committed state
- File must have been previously committed
- Changes since last commit are lost
- Works for modified files too, not just deleted

### Git on Windows (mgmt01)

**Installing Git for Windows:**

1. Download Git for Windows from https://git-scm.com/download/win
2. Run 64-bit installer
3. Use default settings:
   - Use Git from Git Bash only (or "Git from command line")
   - Use bundled OpenSSH
   - Use OpenSSL library
   - Checkout Windows-style, commit Unix-style line endings
   - Use MinTTY terminal
   - Enable Git Credential Manager

**Launching Git Bash:**
- Start Menu → Git → Git Bash
- Provides Unix-like terminal on Windows
- Includes common Linux commands (ls, cd, mkdir, etc.)

**Cloning Repository on Windows:**
```bash
# Navigate to desired location
cd ~
mkdir repos
cd repos

# Clone repository
git clone https://github.com/[username]/[repo-name].git

# Navigate into repository
cd [repo-name]

# List contents
ls -la
```

### Modifying Repository from Windows

**Creating System-Specific Directory:**
```bash
# Create mgmt01 directory
mkdir mgmt01
cd mgmt01

# Create README with content
echo "This is the mgmt01 management server" > README.md

# View file content
cat README.md
```

**Git Workflow on Windows:**
```bash
# Add new directory and file
git add mgmt01/

# Commit changes
git commit -m "Add mgmt01 directory"

# Push to GitHub
git push origin main
```

**Git Credential Caching on Windows:**
- Git Credential Manager stores GitHub token
- No need to re-enter credentials for each push
- Credentials stored in Windows Credential Manager
- Can be cleared via Control Panel → Credential Manager

### Using Variables in Files

**Initial Mistake:**
```bash
# Created static content
echo "This is the mgmt01 management server" > README.md
```

**Better Approach (Dynamic Content):**
```bash
# Use hostname command to populate README
echo "This is the $(hostname) management server" > README.md

# View result
cat README.md
# Output: This is the mgmt01-yourname management server
```

**Correcting the Mistake:**
```bash
# Overwrite README with correct content
echo "This is the $(hostname) management server" > README.md

# Stage changes
git add mgmt01/README.md

# Commit with descriptive message
git commit -m "oops - use hostname variable in README"

# Push changes
git push origin main
```

**Understanding Shell Variables:**
- `$(command)`: Command substitution, executes command and inserts output
- `hostname`: Command that returns system hostname
- Makes configuration files portable across systems
- Alternative syntax: backticks \`hostname\` (older style)

### Git Pull: Synchronizing Changes

**The Problem:**
- Changes pushed from mgmt01 to GitHub
- Local repository on docker01 is now out of sync
- docker01 doesn't have mgmt01 directory yet

**Synchronizing with Git Pull:**
```bash
# On docker01, navigate to repository
cd ~/repos/[repo-name]

# Check current status
git status
# Shows: Your branch is behind 'origin/main' by 2 commits

# Pull latest changes from GitHub
git pull origin main
```

**Git Pull Output:**
```
remote: Enumerating objects: 8, done.
remote: Counting objects: 100% (8/8), done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 6 (delta 0), reused 6 (delta 0), pack-reused 0
Unpacking objects: 100% (6/6), done.
From https://github.com/[username]/[repo-name]
   a1b2c3d..e4f5g6h  main       -> origin/main
Updating a1b2c3d..e4f5g6h
Fast-forward
 mgmt01/README.md | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 mgmt01/README.md
```

**Verify Changes:**
```bash
# List directories
ls -la

# View mgmt01 README
cat mgmt01/README.md
```

**Understanding Git Pull:**
- Fetches changes from remote repository
- Merges changes into local branch
- Combines `git fetch` + `git merge`
- Always pull before starting new work to avoid conflicts

## Part 2: SSH Hardening and Automation

### Setting Up web01 Repository

**Installing Git on web01:**
```bash
# SSH to web01
ssh [yourname]@web01-[yourname].[firstname].local

# Install git (assuming RHEL-based)
sudo dnf install -y git

# Configure git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

**Cloning Repository:**
```bash
# Create repos directory
mkdir ~/repos
cd ~/repos

# Clone repository
git clone https://github.com/[username]/[repo-name].git
cd [repo-name]
```

### Creating Script Directory Structure

**Organizing Repository:**
```bash
# Create linux directory if not exists
mkdir -p SYS265/linux

# Create script file
nano SYS265/linux/secure-ssh.sh
```

**Initial secure-ssh.sh Script:**
```bash
#!/bin/bash
# secure-ssh.sh
# Author: [Your Name]
# Creates a new user with SSH key-based authentication only

echo "This script will create a secure SSH user"
```

**Making Script Executable:**
```bash
# Add execute permission
chmod +x SYS265/linux/secure-ssh.sh

# Verify permissions
ls -la SYS265/linux/secure-ssh.sh
# -rwxr-xr-x 1 yourname yourname 123 Jan 15 10:30 secure-ssh.sh
```

**Pushing Script to GitHub:**
```bash
# Add script
git add SYS265/linux/secure-ssh.sh

# Commit
git commit -m "Add initial secure-ssh.sh script"

# Push to GitHub
git push origin main
```

### SSH Key-Based Authentication

### Understanding SSH Keys

**SSH authentication methods:**
1. **Password-based**: User provides password (vulnerable to brute force)
2. **Key-based**: Uses cryptographic key pair (much more secure)

**Key Pair Components:**
- **Private Key**: Secret, stays on client system, never shared
- **Public Key**: Can be freely shared, placed on servers

**How It Works:**
1. Client initiates connection with server
2. Server sends challenge encrypted with public key
3. Client decrypts challenge with private key
4. Client returns proof of decryption
5. Server grants access (no password transmitted)

### Generating RSA Key Pair on web01

**Creating SSH Key Pair:**
```bash
# Generate RSA key pair (4096-bit for security)
ssh-keygen -t rsa -b 4096

# Interactive prompts:
# Enter file in which to save the key: [Press Enter for default]
# Enter passphrase (empty for no passphrase): [Press Enter]
# Enter same passphrase again: [Press Enter]
```

**Key Generation Output:**
```
Generating public/private rsa key pair.
Your identification has been saved in /home/yourname/.ssh/id_rsa
Your public key has been saved in /home/yourname/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:abcd1234efgh5678ijkl9012mnop3456qrst7890 yourname@web01-yourname
```

**Viewing Keys:**
```bash
# List SSH keys
ls -la ~/.ssh/
# -rw------- 1 yourname yourname 3389 Jan 15 10:45 id_rsa      (PRIVATE)
# -rw-r--r-- 1 yourname yourname  742 Jan 15 10:45 id_rsa.pub  (PUBLIC)

# View public key
cat ~/.ssh/id_rsa.pub
```

**Public Key Format:**
```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDExampleKeyData+moredata/anotherdata== yourname@web01-yourname
```

### Adding Public Key to Repository

**Copying Public Key to Repo:**
```bash
# Navigate to repository
cd ~/repos/[repo-name]

# Create keys directory
mkdir -p SYS265/linux/keys

# Copy public key
cp ~/.ssh/id_rsa.pub SYS265/linux/keys/web01.pub

# Verify
cat SYS265/linux/keys/web01.pub
```

**Committing Public Key:**
```bash
# Add public key to repository
git add SYS265/linux/keys/web01.pub

# Commit with descriptive message
git commit -m "Add web01 public SSH key"

# Push to GitHub
git push origin main
```

**Security Note:**
- **ONLY commit public keys (.pub files)**
- **NEVER commit private keys to Git**
- Private keys should remain on their original system
- Public keys are safe to share publicly

### Manual SSH User Creation (Testing)

**On docker01, manually create secure SSH user:**

```bash
# Create user without password
sudo useradd -m -s /bin/bash sys265

# Create .ssh directory for user
sudo mkdir -p /home/sys265/.ssh

# Set proper ownership
sudo chown sys265:sys265 /home/sys265/.ssh

# Set restrictive permissions on .ssh directory
sudo chmod 700 /home/sys265/.ssh

# Copy web01's public key to authorized_keys
# (Get key from GitHub or transfer directly)
sudo nano /home/sys265/.ssh/authorized_keys
# Paste web01's public key content

# Set proper ownership on authorized_keys
sudo chown sys265:sys265 /home/sys265/.ssh/authorized_keys

# Set restrictive permissions
sudo chmod 600 /home/sys265/.ssh/authorized_keys
```

**Understanding Permissions:**
- `700` (drwx------): Only owner can read, write, execute directory
- `600` (-rw-------): Only owner can read, write file
- SSH refuses to work if permissions are too permissive (security feature)

### Testing SSH Key Authentication

**From web01 to docker01:**
```bash
# SSH as sys265 user (no password prompt should appear)
ssh sys265@docker01-[yourname].[firstname].local

# If successful, you're logged in without password
# Check current user
whoami
# sys265

# Exit
exit
```

**If Password is Prompted:**
- Check authorized_keys permissions (should be 600)
- Check .ssh directory permissions (should be 700)
- Verify public key was copied correctly
- Check SSH daemon logs: `sudo tail -f /var/log/auth.log` (Ubuntu) or `/var/log/secure` (RHEL)

### Creating Automated SSH Hardening Script

**Script Requirements:**
1. Accept username as parameter
2. Create user without password
3. Set up SSH key authentication using web01's public key
4. Prevent root SSH login (if CentOS/Rocky)

**Complete secure-ssh.sh Script:**

```bash
#!/bin/bash
# secure-ssh.sh
# Author: [Your Name]
# Purpose: Create a user with SSH key-based authentication only
# Usage: ./secure-ssh.sh <username>

# Check if script is run as root
if [[ $EUID -ne 0 ]]; then
   echo "This script must be run as root (use sudo)"
   exit 1
fi

# Check if username parameter provided
if [ $# -eq 0 ]; then
    echo "Usage: $0 <username>"
    echo "Example: $0 testuser"
    exit 1
fi

# Assign parameter to variable
USERNAME=$1

# Check if user already exists
if id "$USERNAME" &>/dev/null; then
    echo "User $USERNAME already exists"
    exit 1
fi

# Create user with home directory and bash shell
echo "Creating user: $USERNAME"
useradd -m -s /bin/bash "$USERNAME"

# Create .ssh directory for user
echo "Setting up SSH directory"
mkdir -p /home/$USERNAME/.ssh

# Set ownership of .ssh directory
chown $USERNAME:$USERNAME /home/$USERNAME/.ssh

# Set restrictive permissions on .ssh directory
chmod 700 /home/$USERNAME/.ssh

# Copy public key from repository to authorized_keys
# Adjust path based on your repository location
REPO_PATH="/home/yourname/repos/[repo-name]"
PUBKEY_PATH="$REPO_PATH/SYS265/linux/keys/web01.pub"

if [ -f "$PUBKEY_PATH" ]; then
    echo "Installing SSH public key"
    cp "$PUBKEY_PATH" /home/$USERNAME/.ssh/authorized_keys
    
    # Set ownership of authorized_keys
    chown $USERNAME:$USERNAME /home/$USERNAME/.ssh/authorized_keys
    
    # Set restrictive permissions
    chmod 600 /home/$USERNAME/.ssh/authorized_keys
    
    echo "SSH key authentication configured for $USERNAME"
else
    echo "Error: Public key not found at $PUBKEY_PATH"
    echo "Please ensure web01.pub exists in repository"
    exit 1
fi

# Disable password authentication for this user
# User can only login via SSH key
echo "User $USERNAME created successfully"
echo "SSH key-based authentication enabled"
echo "Test with: ssh $USERNAME@$(hostname)"

# Optional: Disable root SSH login (for CentOS/Rocky)
# Ubuntu already has this disabled by default
# Uncomment the following lines for CentOS/Rocky systems:
#
# echo "Disabling root SSH login"
# sed -i 's/^PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
# sed -i 's/^#PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
# systemctl restart sshd
# echo "Root SSH login disabled"

exit 0
```

**Script Breakdown:**

**1. Shebang and Comments:**
```bash
#!/bin/bash
```
- Specifies script should be run with bash
- Comments document purpose and usage

**2. Root Check:**
```bash
if [[ $EUID -ne 0 ]]; then
```
- `$EUID`: Effective User ID (0 = root)
- `-ne`: Not equal
- User creation requires root privileges

**3. Parameter Validation:**
```bash
if [ $# -eq 0 ]; then
```
- `$#`: Number of parameters passed
- `-eq 0`: Equals zero
- Ensures username was provided

**4. User Existence Check:**
```bash
if id "$USERNAME" &>/dev/null; then
```
- `id` command checks if user exists
- `&>/dev/null`: Redirects all output to null (silent)
- Prevents duplicate user creation

**5. User Creation:**
```bash
useradd -m -s /bin/bash "$USERNAME"
```
- `-m`: Create home directory
- `-s /bin/bash`: Set bash as default shell
- `"$USERNAME"`: Variable containing username

**6. SSH Directory Setup:**
```bash
mkdir -p /home/$USERNAME/.ssh
chown $USERNAME:$USERNAME /home/$USERNAME/.ssh
chmod 700 /home/$USERNAME/.ssh
```
- `-p`: Create parent directories if needed
- `chown`: Change ownership
- `chmod 700`: Only owner can access

**7. Public Key Installation:**
```bash
cp "$PUBKEY_PATH" /home/$USERNAME/.ssh/authorized_keys
chmod 600 /home/$USERNAME/.ssh/authorized_keys
```
- Copies public key from repository
- Sets proper permissions for SSH security

### Synchronizing Repository on docker01

**Pull Latest Changes:**
```bash
# On docker01
cd ~/repos/[repo-name]

# Pull updates including script and public key
git pull origin main
```

### Testing Automated Script

**Running Script on docker01:**
```bash
# Navigate to script location
cd ~/repos/[repo-name]/SYS265/linux

# Verify script is executable
ls -la secure-ssh.sh

# Run script with sudo
sudo ./secure-ssh.sh testuser12
```

**Expected Output:**
```
Creating user: testuser12
Setting up SSH directory
Installing SSH public key
SSH key authentication configured for testuser12
User testuser12 created successfully
SSH key-based authentication enabled
Test with: ssh testuser12@docker01-yourname
```

**Verifying User Creation:**
```bash
# Check if user exists
id testuser12

# View user's home directory
ls -la /home/testuser12/

# Check SSH configuration
ls -la /home/testuser12/.ssh/
cat /home/testuser12/.ssh/authorized_keys
```

### Testing Passwordless SSH Login

**From web01:**
```bash
# SSH as newly created user (should not prompt for password)
ssh testuser12@docker01-[yourname].[firstname].local

# If successful, you're logged in
whoami
# testuser12

hostname
# docker01-yourname

# Exit
exit
```

**Success Indicators:**
- No password prompt appears
- Direct login to shell
- Commands execute as testuser12

**If Password Prompted:**
- Check authorized_keys contains correct public key
- Verify file permissions (600 for authorized_keys, 700 for .ssh)
- Check private key exists on web01 (~/.ssh/id_rsa)
- Review SSH daemon logs for errors

### Committing Final Script

**Final Git Workflow:**
```bash
# On web01, navigate to repository
cd ~/repos/[repo-name]

# View script changes
cat SYS265/linux/secure-ssh.sh

# Add updated script
git add SYS265/linux/secure-ssh.sh

# Commit with descriptive message
git commit -m "Complete secure-ssh.sh script with parameter support"

# Push to GitHub
git push origin main
```

## Git Command Reference

### Repository Management
```bash
git init                              # Initialize new repository
git clone <url>                       # Clone remote repository
git remote -v                         # View remote repositories
git remote add origin <url>           # Add remote repository
```

### Basic Workflow
```bash
git status                            # Check repository status
git add <file>                        # Stage specific file
git add .                             # Stage all changes
git commit -m "message"               # Commit with message
git push origin <branch>              # Push to remote
git pull origin <branch>              # Pull from remote
```

### Viewing History
```bash
git log                               # View commit history
git log --oneline                     # Compact commit history
git log --graph --all                 # Visual branch history
git show <commit-hash>                # View specific commit
git diff                              # View unstaged changes
git diff --staged                     # View staged changes
```

### Branching
```bash
git branch                            # List branches
git branch <name>                     # Create branch
git checkout <branch>                 # Switch branch
git checkout -b <branch>              # Create and switch branch
git merge <branch>                    # Merge branch into current
git branch -d <branch>                # Delete branch
```

### Undoing Changes
```bash
git checkout -- <file>                # Discard changes in file
git restore <file>                    # Discard changes (newer)
git reset HEAD <file>                 # Unstage file
git reset --hard HEAD                 # Discard all changes
git revert <commit-hash>              # Create new commit undoing changes
```

### Configuration
```bash
git config --global user.name "Name"  # Set username
git config --global user.email "mail" # Set email
git config --list                     # View configuration
git config --global core.editor nano  # Set default editor
```

## SSH Key Management

### Generating Keys
```bash
# RSA key (recommended)
ssh-keygen -t rsa -b 4096

# ED25519 key (modern, more secure)
ssh-keygen -t ed25519

# With custom filename
ssh-keygen -t rsa -b 4096 -f ~/.ssh/custom_key

# View public key
cat ~/.ssh/id_rsa.pub
```

### Key Permissions
```bash
# Private key must be 600
chmod 600 ~/.ssh/id_rsa

# Public key can be 644
chmod 644 ~/.ssh/id_rsa.pub

# .ssh directory must be 700
chmod 700 ~/.ssh
```

### Authorized Keys
```bash
# Add public key to authorized_keys
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys

# Set proper permissions
chmod 600 ~/.ssh/authorized_keys

# View authorized keys
cat ~/.ssh/authorized_keys
```

### SSH Configuration
```bash
# User-specific SSH config
nano ~/.ssh/config

# Example config:
Host docker01
    HostName docker01-yourname.firstname.local
    User testuser
    IdentityFile ~/.ssh/id_rsa
    
# Connect using alias
ssh docker01
```

## Bash Scripting Concepts

### Variables
```bash
# Assign variable
NAME="value"

# Use variable
echo $NAME
echo ${NAME}

# Command substitution
HOSTNAME=$(hostname)
DATE=`date`

# Parameters
$0    # Script name
$1    # First parameter
$#    # Number of parameters
$@    # All parameters
```

### Conditionals
```bash
# If statement
if [ condition ]; then
    commands
fi

# If-else
if [ condition ]; then
    commands
else
    commands
fi

# Test conditions
[ -f file ]     # File exists
[ -d dir ]      # Directory exists
[ $a -eq $b ]   # Equal
[ $a -ne $b ]   # Not equal
[ $a -lt $b ]   # Less than
```

### File Permissions
```bash
# Numeric permissions
chmod 755 file   # rwxr-xr-x
chmod 644 file   # rw-r--r--
chmod 600 file   # rw-------
chmod 700 dir    # rwx------

# Symbolic permissions
chmod u+x file   # Add execute for user
chmod g-w file   # Remove write for group
chmod o-r file   # Remove read for others
```

## Topics for Further Research

### 1. Git Branching Strategies

**Question**: What are common Git branching strategies for team collaboration?

**Research Results**:
Git branching strategies organize development workflow and enable parallel work. Common strategies include:

**Git Flow**: Uses multiple long-lived branches (main, develop) with feature branches merging to develop. Release branches prepare for production, hotfix branches address urgent issues. Pros: Clear structure, suited for scheduled releases. Cons: Complex, many branches to manage.

**GitHub Flow**: Simpler model with only main branch and feature branches. Feature branches merge directly to main after review. Continuous deployment friendly. Pros: Simple, fast deployment. Cons: Less structure, requires discipline.

**Trunk-Based Development**: Developers commit directly to main (trunk) or use very short-lived branches. Requires feature flags for incomplete features. Pros: Simplest, fastest integration. Cons: Requires automated testing, feature flags.

**GitLab Flow**: Hybrid approach with environment branches (main, staging, production). Combines benefits of Git Flow and GitHub Flow. Pros: Matches environment workflow, clear deployment path. Cons: More complex than GitHub Flow.

For small teams and learning, GitHub Flow is recommended. For enterprise with scheduled releases, Git Flow provides needed structure. The key is consistency within a team.

### 2. SSH Key Types and Security

**Question**: What are the differences between RSA, DSA, ECDSA, and Ed25519 SSH keys?

**Research Results**:
SSH supports multiple key types with different security characteristics:

**RSA**: Oldest, most compatible. Uses integer factorization for security. Minimum 2048-bit (4096-bit recommended). Pros: Universal compatibility, well-tested. Cons: Requires large key sizes, slower than modern alternatives. Still widely used and secure at 4096-bit.

**DSA**: Digital Signature Algorithm, deprecated. Limited to 1024-bit, considered insecure. OpenSSH 7.0+ disables by default. Should never be used for new keys.

**ECDSA**: Elliptic Curve DSA, smaller keys than RSA with equivalent security. 256-bit ECDSA ≈ 3072-bit RSA security. Pros: Faster, smaller keys. Cons: NSA involvement in curve selection raises concerns, less compatible than RSA.

**Ed25519**: Modern, based on Curve25519 elliptic curve. Fixed 256-bit key size. Pros: Fastest, most secure, immune to timing attacks, simple implementation. Cons: Requires OpenSSH 6.5+ (2014), not supported on very old systems.

**Recommendation**: Use Ed25519 for new keys (most systems support it now). Fall back to RSA 4096-bit for legacy system compatibility. Avoid DSA completely, be cautious with ECDSA.

### 3. Git Merge vs Rebase

**Question**: What's the difference between git merge and git rebase, and when should each be used?

**Research Results**:
Merge and rebase are two approaches to integrating changes from one branch to another, with different implications:

**Git Merge**: Creates a new "merge commit" combining two branches. Preserves complete history showing when branches converged. Non-destructive operation, doesn't change existing commits. Results in branching history with merge commits.

Example: `git merge feature-branch` creates merge commit on current branch.

Pros: Safe, preserves complete history, clear branch points. Cons: History can become cluttered with merge commits, harder to follow linear progression.

**Git Rebase**: Moves entire branch to new base commit, rewriting history. Replays commits on top of target branch, creating new commit hashes. Creates linear history without merge commits.

Example: `git rebase main` replays current branch commits on top of main.

Pros: Clean linear history, easier to follow progression, no merge commits. Cons: Rewrites history (dangerous if branch is shared), can complicate debugging, conflicts require resolution for each commit.

**Golden Rule**: Never rebase public/shared branches. Only rebase local feature branches before pushing.

**Best Practices**: Use rebase for cleaning local work before sharing. Use merge for integrating shared branches. For pull requests, merge preserves contributor history. For local feature work, rebase keeps history clean. Interactive rebase (`git rebase -i`) allows squashing, reordering, editing commits before sharing.

## Key Learnings

### Git Version Control

1. **Distributed Nature**: Every clone is a full backup with complete history

2. **Three States**: Working directory, staging area, repository (committed)

3. **Commit Granularity**: Small, focused commits are better than large, mixed changes

4. **Remote Synchronization**: Regular push/pull keeps team synchronized

5. **Branch Management**: Branches enable parallel development without conflicts

### SSH Key Authentication

1. **Asymmetric Cryptography**: Public key can be shared, private key must be protected

2. **Permission Requirements**: SSH enforces strict permissions for security

3. **Password Elimination**: Key-based auth more secure than passwords

4. **Key Management**: One private key can access multiple servers (via public key distribution)

5. **Security Benefits**: Immune to password guessing, brute force attacks

### Bash Scripting

1. **Parameter Handling**: Scripts can accept arguments for flexibility

2. **Error Checking**: Validate inputs and check command success

3. **Root Privileges**: User management requires sudo/root access

4. **Automation Benefits**: Scripts ensure consistency, reduce human error

5. **Idempotency**: Scripts should handle re-runs gracefully

## Configuration Files Reference

### .ssh/config (User SSH Configuration)
```
Host docker01
    HostName docker01-yourname.firstname.local
    User testuser
    IdentityFile ~/.ssh/id_rsa
    Port 22
    
Host web01
    HostName web01-yourname.firstname.local
    User yourname
    IdentityFile ~/.ssh/id_rsa

# Defaults for all hosts
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

### .gitconfig (User Git Configuration)
```ini
[user]
    name = Your Name
    email = your.email@example.com

[core]
    editor = nano
    autocrlf = input

[credential]
    helper = cache --timeout=3600

[alias]
    st = status
    co = checkout
    br = branch
    ci = commit
    hist = log --oneline --graph --decorate --all
```

### /etc/ssh/sshd_config (SSH Server Configuration)
```bash
# Disable root login
PermitRootLogin no

# Enable public key authentication
PubkeyAuthentication yes

# Disable password authentication (more secure)
PasswordAuthentication no

# Allow specific users only
AllowUsers yourname testuser

# Restart SSH after changes
sudo systemctl restart sshd
```

## Security Best Practices

### SSH Security

1. **Disable Root Login**: `PermitRootLogin no` in sshd_config
2. **Use Key Authentication**: Disable password authentication when possible
3. **Protect Private Keys**: Never share, never commit to Git, use passphrases
4. **Regular Key Rotation**: Replace keys periodically (annual or after exposure)
5. **Limit User Access**: Use AllowUsers directive to restrict SSH access
6. **Monitor Logs**: Check `/var/log/auth.log` for unauthorized attempts
7. **Use Non-Standard Port**: Consider moving SSH from port 22 (security through obscurity)
8. **Implement Fail2Ban**: Automatically block repeated failed login attempts

### Git Security

1. **Never Commit Secrets**: No passwords, API keys, private keys in repositories
2. **Use .gitignore**: Exclude sensitive files from being committed
3. **Review Before Commit**: Check `git status` and `git diff` before committing
4. **Use Personal Access Tokens**: Not passwords for HTTPS authentication
5. **Enable 2FA**: Two-factor authentication on GitHub account
6. **Limit Repository Access**: Use private repositories for sensitive projects
7. **Review Commit History**: Before pushing, ensure no secrets in history
8. **Use Git Hooks**: Pre-commit hooks can scan for secrets automatically

### Script Security

1. **Validate Inputs**: Always check user-provided data
2. **Quote Variables**: Use `"$VAR"` to prevent word splitting issues
3. **Check Command Success**: Use `||` or `&&` to handle failures
4. **Principle of Least Privilege**: Run with minimum required permissions
5. **Avoid Hardcoded Paths**: Use variables for flexibility and security
6. **Log Actions**: Record script activities for auditing
7. **Set Safe Permissions**: Scripts should be 755 (executable but not world-writable)

## Network Topology

```
                    GitHub Remote Repository
                    (github.com/username/repo)
                              |
                    git clone/push/pull
                              |
        ----------------------------------------------
        |                     |                     |
   10.0.5.12             10.0.5.200            10.0.5.10
    docker01               web01                 mgmt01
  (Ubuntu/Git)         (Linux/Git)          (Windows/Git)
        |                     |                     |
   Local Repo            Local Repo            Local Repo
   + Scripts             + SSH Keys            + README
        |                     |
        |              [SSH Key Auth]
        |                     |
        |<-------- ssh testuser@docker01
        
SSH Connection Flow:
web01 → docker01 (using private key on web01, 
                  public key in docker01:/home/testuser/.ssh/authorized_keys)
```

## Conclusion

This lab successfully demonstrated version control using Git across multiple platforms and automated SSH security hardening through bash scripting. Key achievements include implementing distributed version control workflows (clone, add, commit, push, pull) across Linux and Windows systems, understanding Git's role in configuration management and collaboration, implementing SSH key-based authentication to eliminate password vulnerabilities, and creating automated bash scripts to provision secure users with proper permissions and key authentication.

The lab highlighted important differences between Linux distributions (Ubuntu vs RHEL-based) and platforms (Linux vs Windows) while maintaining consistent Git workflows. The combination of version control and automated security provisioning demonstrates infrastructure-as-code principles, where system configurations and scripts are versioned, tested, and deployed systematically.

SSH key-based authentication proved to be significantly more secure than password authentication, immune to brute-force attacks while providing seamless user experience. The automated script ensures consistent security posture across multiple systems by eliminating manual configuration errors. These skills form the foundation for DevOps practices, continuous deployment pipelines, and secure infrastructure management.

## Next Steps

- Implement Git hooks for automated testing before commits
- Create additional automation scripts for common administrative tasks
- Explore Git branching strategies for collaborative development
- Implement SSH certificate-based authentication for larger environments
- Set up automated backup of Git repositories
- Explore Infrastructure as Code tools (Ansible, Terraform) that build on Git
- Implement SSH bastion host (jump box) architecture
- Create comprehensive .gitignore files for different project types