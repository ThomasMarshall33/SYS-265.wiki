# SYS-265 Tech Journal - Containerization with Docker

## Lab Overview

This lab introduced containerization concepts using Docker on Ubuntu Server. The objective was to understand container technology, install and configure Docker and Docker Compose, deploy containerized applications, and explore the differences between containers and traditional virtualization. The lab culminated in deploying a multi-container WordPress application using Docker Compose.

## Lab Environment

### Systems Configured
- **docker01**: Ubuntu Server with Docker Engine (10.0.5.12/24)
- **mgmt01**: Windows Server 2022 management server (SSH client)
- **Integration**: DNS resolution, domain membership, remote SSH access

### Network Configuration
```
IP Address: 10.0.5.12/24
Gateway: 10.0.5.2
DNS: 10.0.5.5 (AD01)
Hostname: docker01-[yourname]
Domain: [firstname].local
```

## Ubuntu System Setup

### Initial Configuration

Unlike CentOS/Rocky Linux systems, Ubuntu uses different administrative conventions:

**User Management Differences:**
- Ubuntu admin group: `sudo` (not `wheel`)
- Ubuntu uses `adduser` command (simplified compared to `useradd`)
- Group membership verification: `id [username]`

**Creating Administrative User:**
```bash
# Create new user
sudo adduser [yourname]

# Add user to sudo group
sudo usermod -aG sudo [yourname]

# Verify group membership
id [yourname]
# Output should show: uid=1001(yourname) gid=1001(yourname) groups=1001(yourname),27(sudo)
```

### Network Configuration with Netplan

Ubuntu uses **Netplan** for network configuration (not NetworkManager or traditional ifcfg files).

**Configuration File Location:**
```bash
/etc/netplan/00-installer-config.yaml
# or
/etc/netplan/50-cloud-init.yaml
```

**Netplan Configuration Example:**
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:  # Your interface name may vary
      addresses:
        - 10.0.5.12/24
      routes:
        - to: default
          via: 10.0.5.2
      nameservers:
        addresses:
          - 10.0.5.5
        search:
          - [firstname].local
```

**Applying Network Configuration:**
```bash
# Test configuration for syntax errors
sudo netplan try

# Apply configuration permanently
sudo netplan apply

# Verify network settings
ip addr show
ip route show
resolvectl status
```

**Key Netplan Concepts:**
- YAML-based configuration (indentation matters!)
- Uses `networkd` or `NetworkManager` as backend renderer
- `netplan try` provides 120-second rollback if configuration breaks connectivity
- Changes require `netplan apply` to take effect

### SSH Security Configuration

**Disable Root SSH Login:**
```bash
# Edit SSH daemon configuration
sudo nano /etc/ssh/sshd_config

# Find and modify this line:
PermitRootLogin no

# Restart SSH service
sudo systemctl restart ssh

# Verify SSH is running
sudo systemctl status ssh
```

### DNS Configuration

**Create DNS A and PTR Records:**

From mgmt01, using DNS Manager:
1. Created A record: `docker01-[yourname].[firstname].local` → 10.0.5.12
2. Created PTR record: `12.5.0.10.in-addr.arpa` → `docker01-[yourname].[firstname].local`

**Verification from mgmt01:**
```powershell
# Test SSH connection using hostname
ssh [yourname]@docker01-[yourname].[firstname].local

# Once connected, elevate to root
sudo -i

# Test external connectivity
ping champlain.edu
```

## Docker Installation

### Installing Docker Engine on Ubuntu

Following DigitalOcean's guide for Docker installation:

**Step 1: Update Package Index**
```bash
sudo apt update
```

**Step 2: Install Prerequisites**
```bash
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
```

**Step 3: Add Docker's Official GPG Key**
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

**Step 4: Add Docker Repository**
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**Step 5: Update Package Index Again**
```bash
sudo apt update
```

**Step 6: Install Docker Engine**
```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io
```

**Step 7: Verify Docker Service**
```bash
sudo systemctl status docker
```

Expected output shows:
- Active (running) status
- Enabled to start on boot
- Process ID and memory usage

**Step 8: Add User to Docker Group**
```bash
# Add your user to docker group (avoid needing sudo for docker commands)
sudo usermod -aG docker ${USER}

# Apply group membership (logout/login or use newgrp)
newgrp docker

# Verify docker access without sudo
docker --version
```

**Output Example:**
```
Docker version 24.0.7, build afdd53b
```

## Docker Basics

### Hello World Container

**Running First Container:**
```bash
docker run hello-world
```

**What Happens:**
1. Docker client contacts Docker daemon
2. Docker daemon checks for `hello-world` image locally
3. Image not found locally, so daemon pulls from Docker Hub
4. Docker daemon creates new container from the image
5. Container executes and outputs message
6. Container exits automatically

**Output Breakdown:**
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
...
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**Key Concepts:**
- **Image**: Read-only template with application and dependencies
- **Container**: Running instance of an image
- **Docker Hub**: Public registry for Docker images
- **Ephemeral**: Container ran and exited; data not persisted

### Custom Message Container

**Running Arch Linux Container with Custom Command:**
```bash
docker run --rm archlinux /bin/echo "HELLO SYS-265 SNOWY DAYS"
```

**Command Breakdown:**
- `docker run`: Create and start a container
- `--rm`: Automatically remove container when it exits
- `archlinux`: Image name (pulls from Docker Hub)
- `/bin/echo "..."`: Command to execute inside container

**Output:**
```
HELLO SYS-265 SNOWY DAYS
```

**Listing Downloaded Images:**
```bash
docker images
```

**Output Example:**
```
REPOSITORY     TAG       IMAGE ID       CREATED        SIZE
archlinux      latest    a1b2c3d4e5f6   2 weeks ago    442MB
hello-world    latest    9c7a54a9a43c   6 months ago   13.3kB
```

### Interactive Container Session

**Checking Host System:**
```bash
# Ubuntu version on docker01
lsb_release -a

# Kernel version on docker01
uname -r
```

**Launching Interactive Container:**
```bash
docker run -it archlinux /bin/bash
```

**Command Breakdown:**
- `-i`: Interactive mode (keep STDIN open)
- `-t`: Allocate pseudo-TTY (terminal)
- `/bin/bash`: Start bash shell inside container

**Inside Container:**
```bash
# Check kernel version inside container
uname -r
```

**Key Observation:**
The kernel version **inside the container matches the host kernel**. This demonstrates that containers share the host's kernel, unlike VMs which run their own kernel. Containers provide OS-level virtualization, not hardware virtualization.

**Why Same Kernel?**
- Containers use Linux namespaces for isolation
- Containers share host kernel but have isolated filesystems
- This makes containers lightweight compared to VMs
- Container shows different OS distribution (Arch) but same underlying kernel

## Docker Compose Installation

Docker Compose enables defining and running multi-container applications.

**Installation Steps:**

**Step 1: Download Docker Compose Binary**
```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

**Step 2: Make Binary Executable**
```bash
sudo chmod +x /usr/local/bin/docker-compose
```

**Step 3: Verify Installation**
```bash
docker-compose --version
```

**Output Example:**
```
Docker Compose version v2.23.0
```

## Docker Web Application

### Deploying Python Web App

**Running Web Application Container:**
```bash
docker run -d -P training/webapp python app.py
```

**Command Options Explained:**

**`-d` (detached mode):**
- Runs container in background
- Container runs as daemon process
- Terminal returns immediately
- Use `docker logs` to view output

**`-P` (publish all exposed ports):**
- Automatically maps container's exposed ports to random host ports
- Docker chooses available high-numbered ports (32768-65535)
- Avoids port conflicts
- Use `docker ps` to see port mappings

**Alternative:** `-p` allows manual port mapping (e.g., `-p 8080:80` maps host 8080 to container 80)

### Docker Networking Configuration

**Check Running Containers:**
```bash
docker ps
```

**Output Example:**
```
CONTAINER ID   IMAGE             COMMAND           PORTS                     NAMES
a1b2c3d4e5f6   training/webapp   "python app.py"   0.0.0.0:32770->5000/tcp   focused_tesla
```

**Port Mapping Interpretation:**
- `0.0.0.0:32770->5000/tcp`
- Host port `32770` maps to container port `5000`
- Application inside container listens on port 5000
- External access uses host IP on port 32770

**Firewall Configuration:**
```bash
# Allow Docker-assigned port through firewall
sudo ufw allow 32770/tcp

# Verify firewall rules
sudo ufw status

# Alternative: Allow entire Docker port range
sudo ufw allow 32768:65535/tcp
```

**Testing from mgmt01:**
```
Open browser: http://docker01-[yourname].[firstname].local:32770
Expected: "Hello world!" from Python application
```

**Stopping Container:**
```bash
# Get container ID from docker ps
docker ps

# Stop container
docker stop a1b2c3d4e5f6

# Verify container stopped
docker ps -a
```

## Multi-Container Application: WordPress

### Project Structure

**Create Project Directory:**
```bash
mkdir ~/wordpress
cd ~/wordpress
```

### Docker Compose Configuration

**Create docker-compose.yml:**
```bash
nano docker-compose.yml
```

**Configuration File:**
```yaml
version: '3.8'

services:
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "80:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress

volumes:
  db_data:
```

**Configuration Breakdown:**

**db service (MySQL Database):**
- `image: mysql:5.7`: Uses MySQL 5.7 image
- `volumes`: Persists database data (survives container restarts)
- `restart: always`: Automatically restarts if container crashes
- `environment`: Sets MySQL root password and creates WordPress database

**wordpress service (WordPress Application):**
- `depends_on: db`: Ensures database starts before WordPress
- `image: wordpress:latest`: Uses latest WordPress image
- `ports: "80:80"`: Maps host port 80 to container port 80
- `environment`: Configures WordPress to connect to MySQL database
- Uses service name `db` for database hostname (Docker internal DNS)

**volumes:**
- Named volume `db_data` persists MySQL data
- Located in `/var/lib/docker/volumes/`

### Deploying WordPress

**Start Containers:**
```bash
docker-compose up -d
```

**Command Breakdown:**
- `up`: Create and start containers defined in docker-compose.yml
- `-d`: Run in detached mode (background)

**Output:**
```
Creating network "wordpress_default" with default driver
Creating volume "wordpress_db_data" with default driver
Pulling db (mysql:5.7)...
Pulling wordpress (wordpress:latest)...
Creating wordpress_db_1 ... done
Creating wordpress_wordpress_1 ... done
```

**Verify Containers Running:**
```bash
docker-compose ps
```

**Output:**
```
       Name                     Command               State         Ports
--------------------------------------------------------------------------------
wordpress_db_1        docker-entrypoint.sh mysqld      Up      3306/tcp, 33060/tcp
wordpress_wordpress_1 docker-entrypoint.sh apach ...   Up      0.0.0.0:80->80/tcp
```

### WordPress Configuration

**Firewall Configuration:**
```bash
# Allow HTTP traffic
sudo ufw allow 80/tcp

# Verify
sudo ufw status
```

**Accessing WordPress:**
1. Navigate to: `http://docker01-[yourname].[firstname].local`
2. Complete WordPress installation wizard:
   - Site Title: "SYS-265 Docker Lab - [Your Name]"
   - Username: admin
   - Password: (choose strong password)
   - Email: your email

3. Create sample post with:
   - Course reference (SYS-265)
   - Your name
   - Docker/containerization content

### Managing WordPress Application

**View Container Logs:**
```bash
# All services
docker-compose logs

# Specific service
docker-compose logs wordpress
docker-compose logs db
```

**Stop Application:**
```bash
docker-compose down
```

**Stop and Remove Volumes (deletes data):**
```bash
docker-compose down -v
```

**Restart Application:**
```bash
docker-compose restart
```


## 5 Essential Docker Commands

### 1. docker ps - List Running Containers
```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Show only container IDs
docker ps -q

# Filter by status
docker ps --filter "status=exited"
```

**Use Cases:**
- Check which containers are currently running
- Get container IDs for other commands
- Verify port mappings
- Monitor container status

**Output Columns:**
- CONTAINER ID: Unique identifier
- IMAGE: Image name used
- COMMAND: Command running in container
- CREATED: When container was created
- STATUS: Running time or exit status
- PORTS: Port mappings
- NAMES: Container name

### 2. docker logs - View Container Output
```bash
# View all logs for a container
docker logs [container_id or name]

# Follow logs in real-time (like tail -f)
docker logs -f [container_id]

# Show last 50 lines
docker logs --tail 50 [container_id]

# Show logs with timestamps
docker logs -t [container_id]

# View logs since specific time
docker logs --since 2023-01-01T00:00:00 [container_id]
```

**Use Cases:**
- Debug application errors
- Monitor application output
- Check startup messages
- Troubleshoot container issues

**Example:**
```bash
docker logs wordpress_wordpress_1
# Shows Apache access logs, PHP errors, WordPress debug info
```

### 3. docker exec - Execute Command in Running Container
```bash
# Run single command
docker exec [container_id] ls /var/www/html

# Interactive bash shell
docker exec -it [container_id] /bin/bash

# Run command as specific user
docker exec -u root [container_id] whoami

# Run command with environment variables
docker exec -e VAR=value [container_id] env
```

**Use Cases:**
- Access running container for debugging
- Check files inside container
- Run maintenance commands
- Test configurations without restarting container

**Example:**
```bash
# Access WordPress container
docker exec -it wordpress_wordpress_1 bash

# Inside container:
ls /var/www/html  # View WordPress files
cat wp-config.php # Check configuration
exit
```

### 4. docker images - Manage Local Images
```bash
# List all images
docker images

# List images with specific name
docker images wordpress

# Show image sizes
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"

# Show dangling images (not tagged/used)
docker images -f dangling=true

# Remove specific image
docker rmi [image_id]

# Remove unused images
docker image prune
```

**Use Cases:**
- See what images are downloaded
- Check image sizes (disk space usage)
- Clean up old/unused images
- Verify correct image versions

**Output Columns:**
- REPOSITORY: Image name
- TAG: Image version/variant
- IMAGE ID: Unique identifier
- CREATED: When image was built
- SIZE: Disk space used

### 5. docker inspect - View Detailed Container/Image Information
```bash
# Inspect container
docker inspect [container_id]

# Get specific information (JSON path)
docker inspect -f '{{.NetworkSettings.IPAddress}}' [container_id]

# View container environment variables
docker inspect -f '{{.Config.Env}}' [container_id]

# View mounted volumes
docker inspect -f '{{.Mounts}}' [container_id]

# Inspect image
docker inspect [image_name]

# Get image architecture
docker inspect -f '{{.Architecture}}' [image_name]
```

**Use Cases:**
- Get container IP address
- View environment variables
- Check volume mounts
- Debug networking issues
- Verify container configuration

**Common Inspection Queries:**
```bash
# Container IP address
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' [container_id]

# Port mappings
docker inspect -f '{{.NetworkSettings.Ports}}' [container_id]

# Exit code of stopped container
docker inspect -f '{{.State.ExitCode}}' [container_id]

# Image creation date
docker inspect -f '{{.Created}}' [image_name]
```

## Docker Commands Summary

### Container Lifecycle
```bash
docker run [options] [image]          # Create and start container
docker start [container_id]            # Start stopped container
docker stop [container_id]             # Stop running container
docker restart [container_id]          # Restart container
docker rm [container_id]               # Remove container
docker kill [container_id]             # Force stop container
```

### Image Management
```bash
docker pull [image_name]               # Download image from registry
docker build -t [name] .               # Build image from Dockerfile
docker push [image_name]               # Upload image to registry
docker rmi [image_id]                  # Remove image
docker tag [source] [target]           # Tag image
```

### Information & Monitoring
```bash
docker ps                              # List running containers
docker ps -a                           # List all containers
docker images                          # List images
docker logs [container_id]             # View logs
docker stats                           # Live resource usage
docker top [container_id]              # Running processes
docker inspect [container_id]          # Detailed info
```

### Docker Compose
```bash
docker-compose up -d                   # Start services in background
docker-compose down                    # Stop and remove services
docker-compose ps                      # List services
docker-compose logs                    # View logs
docker-compose restart                 # Restart services
docker-compose exec [service] bash     # Execute command in service
```

### Cleanup Commands
```bash
docker system prune                    # Remove unused data
docker container prune                 # Remove stopped containers
docker image prune                     # Remove unused images
docker volume prune                    # Remove unused volumes
docker network prune                   # Remove unused networks
```


## Network Topology

```
                    Management Network
                    (10.0.5.0/24)
                           |
        -----------------------------------------
        |                  |                    |
   10.0.5.10          10.0.5.12             10.0.5.5
     mgmt01           docker01               ad01
  (Windows 2022)    (Ubuntu Server)      (DNS Server)
   SSH Client        Docker Host
        |                  |
        |          -----------------
        |          |               |
        |     [wordpress]      [mysql]
        |    Container 1    Container 2
        |      :80           :3306
        |          |               |
        |          -----------------
        |         Docker Bridge Network
        |         (wordpress_default)
        |
   HTTP/SSH Access
```

## Conclusion

This lab successfully demonstrated container technology using Docker on Ubuntu Server. Key achievements include installing Docker and Docker Compose, understanding the difference between containers and VMs through kernel analysis, deploying single-container applications with automated port mapping, and implementing a multi-container WordPress application with persistent data storage.

The lab highlighted significant differences between Ubuntu and RHEL-based systems, particularly in network configuration (Netplan vs NetworkManager), user administration (sudo vs wheel group), and package management (apt vs dnf). Understanding these differences is essential for cross-platform system administration.

Docker proved to be a powerful tool for application deployment, offering consistency across environments, rapid deployment capabilities, and efficient resource utilization. The use of Docker Compose simplified multi-container orchestration, demonstrating how complex applications can be defined as code and deployed with a single command.

## Next Steps

- Explore Docker Swarm for container orchestration
- Learn Kubernetes for enterprise container management
- Create custom Docker images with Dockerfile
- Implement container security best practices
- Explore Docker volumes backup and migration strategies
- Set up container monitoring and logging solutions
- Practice blue-green deployments with containers
