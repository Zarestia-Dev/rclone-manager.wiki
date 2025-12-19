# Installation - Headless

**Run RClone Manager as a web server on any Linux machine**  
*Perfect for servers, NAS devices, and remote systems*

---

## What is RClone Manager Headless?

RClone Manager Headless is a web server version of RClone Manager that runs on Linux servers without a graphical desktop environment. Access the full RClone Manager interface through your web browser from any device on your network.

---

## Important Technical Note

RClone Manager Headless is built using **Tauri**, a desktop application framework. To make it work on servers without a display, we use a **virtual display (Xvfb)** that runs in the background.

> **Note**: Do not run `rclone-manager-headless-bin`. That is the raw desktop binary and will crash in environments without a real display. On server systems, always start with: `rclone-manager-headless`

---

## Installation Methods

Choose the installation method that best fits your setup:

- **[Docker](https://github.com/Zarestia-Dev/rclone-manager/wiki/Installation-Headless#docker-installation-recommended)** - Easiest method, works everywhere
- **[Binary Download](https://github.com/Zarestia-Dev/rclone-manager/wiki/Installation-Headless#binary-installation)** - Direct installation on Linux systems
- **[AUR](https://github.com/Zarestia-Dev/rclone-manager/wiki/Installation-Headless#arch-linux-aur)** - For Arch Linux users
- **[Systemd Service](https://github.com/Zarestia-Dev/rclone-manager/wiki/Installation-Headless#systemd-service-setup)** - Run as a system service

---

## Docker Installation (Recommended)

Docker is the easiest way to run RClone Manager Headless. Pre-built multi-architecture images (amd64, arm64) are available.

### Prerequisites

- Docker Engine installed on your system
- Docker Compose (optional, but recommended)

### Quick Start with Docker

#### Basic Setup (HTTP, No Authentication)

```bash
docker run -d \
  --name=rclone-manager \
  --restart=unless-stopped \
  -p 8080:8080 \
  -v rclone-config:/home/rclone-manager/.config/rclone \
  -v rclone-manager-data:/home/rclone-manager/.local/share/com.rclone.manager.headless \
  ghcr.io/zarestia-dev/rclone-manager:latest
```

Access at: `http://YOUR-SERVER-IP:8080`

#### With Authentication

```bash
docker run -d \
  --name=rclone-manager \
  --restart=unless-stopped \
  -p 8080:8080 \
  -e RCLONE_MANAGER_USER=admin \
  -e RCLONE_MANAGER_PASS=your-secure-password \
  -v rclone-config:/home/rclone-manager/.config/rclone \
  -v rclone-manager-data:/home/rclone-manager/.local/share/com.rclone.manager.headless \
  ghcr.io/zarestia-dev/rclone-manager:latest
```

#### With HTTPS/TLS

```bash
# First, create certificates directory
mkdir -p ./certs

# Generate self-signed certificate (for testing)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout ./certs/key.pem \
  -out ./certs/cert.pem \
  -subj "/CN=localhost"

# Run with HTTPS
docker run -d \
  --name=rclone-manager \
  --restart=unless-stopped \
  -p 8443:8443 \
  -e RCLONE_MANAGER_PORT=8443 \
  -e RCLONE_MANAGER_TLS_CERT=/app/certs/cert.pem \
  -e RCLONE_MANAGER_TLS_KEY=/app/certs/key.pem \
  -v ./certs:/app/certs:ro \
  -v rclone-config:/home/rclone-manager/.config/rclone \
  -v rclone-manager-data:/home/rclone-manager/.local/share/com.rclone.manager.headless \
  ghcr.io/zarestia-dev/rclone-manager:latest
```

Access at: `https://YOUR-SERVER-IP:8443`

### Docker Compose

Create a `docker-compose.yml` file:

```yaml
services:
  rclone-manager:
    image: ghcr.io/zarestia-dev/rclone-manager:latest
    container_name: rclone-manager
    restart: unless-stopped
    
    ports:
      - "8080:8080"
    
    volumes:
      # Application data and settings
      - ./data:/home/rclone-manager/.local/share/com.rclone.manager.headless
      
      # Rclone configuration directory
      - ./rclone-config:/home/rclone-manager/.config/rclone
      
      # Your data directories (customize as needed)
      - /mnt/user/data:/data
      - /mnt/external:/external
    
    environment:
      - RCLONE_MANAGER_HOST=0.0.0.0
      - RCLONE_MANAGER_PORT=8080
      - RCLONE_MANAGER_USER=admin
      - RCLONE_MANAGER_PASS=secretpassword
      - RCLONE_MANAGER_TLS_CERT=/path/to/cert.pem
      - RCLONE_MANAGER_TLS_KEY=/path/to/key.pem
```

Start the container:

```bash
docker-compose up -d
```

### Docker Environment Variables

| Variable | Description | Default |
|:---------|:------------|:--------|
| `RCLONE_MANAGER_HOST` | Host address to bind | `0.0.0.0` |
| `RCLONE_MANAGER_PORT` | Port to listen on | `8080` |
| `RCLONE_MANAGER_USER` | Username for authentication | _(none)_ |
| `RCLONE_MANAGER_PASS` | Password for authentication | _(none)_ |
| `RCLONE_MANAGER_TLS_CERT` | Path to TLS certificate | _(none)_ |
| `RCLONE_MANAGER_TLS_KEY` | Path to TLS private key | _(none)_ |
| `RUST_LOG` | Logging level | `info` |

### Docker Volume Mounts

| Path | Description | Required |
|:-----|:------------|:---------|
| `/home/rclone-manager/.config/rclone` | Rclone configuration (remotes) | ✅ Yes |
| `/home/rclone-manager/.local/share/com.rclone.manager.headless` | App data and settings | ✅ Yes |
| `/app/certs` | TLS certificates | Optional |
| `/data`, `/external`, etc. | Your data directories | Optional |

### Available Docker Tags

- `latest` - Latest stable release (recommended)
- `master` - Latest development build
- `vX.Y.Z` - Specific version tags
- `sha-XXXXXXX` - Specific commit builds

All images support both `linux/amd64` and `linux/arm64` architectures.

### Docker Management Commands

```bash
# View logs
docker logs rclone-manager -f

# Stop container
docker stop rclone-manager

# Restart container
docker restart rclone-manager

# Update to latest version
docker pull ghcr.io/zarestia-dev/rclone-manager:latest
docker stop rclone-manager
docker rm rclone-manager
# Then run the docker run command again
```

---

## Binary Installation

Download and install the pre-compiled binary directly on your Linux system.

### Download Latest Version

Visit the [[releases page](https://github.com/Zarestia-Dev/rclone-manager/releases/tag/headless-v0.1.8)](https://github.com/Zarestia-Dev/rclone-manager/releases/tag/headless-v0.1.8) and download the appropriate file for your system:

- `rclone-manager-headless_X.X.X_amd64.deb` - For Debian/Ubuntu (64-bit)
- `rclone-manager-headless-X.X.X-1.x86_64.rpm` - For RHEL/Fedora (64-bit)
- `rclone-manager-headless_X.X.X_amd64.tar.gz` - Generic Linux (64-bit)

### Debian/Ubuntu Installation

```bash
# Download the .deb file
wget https://github.com/Zarestia-Dev/rclone-manager/releases/download/headless-v0.1.8/rclone-manager-headless_0.1.8_amd64.deb

# Install
sudo dpkg -i rclone-manager-headless_0.1.8_amd64.deb

# Fix any missing dependencies
sudo apt-get install -f
```

### RHEL/Fedora Installation

```bash
# Download the .rpm file
wget https://github.com/Zarestia-Dev/rclone-manager/releases/download/headless-v0.1.8/rclone-manager-headless-0.1.8-1.x86_64.rpm

# Install
sudo rpm -i rclone-manager-headless-0.1.8-1.x86_64.rpm

# Or using dnf
sudo dnf install ./rclone-manager-headless-0.1.8-1.x86_64.rpm
```

### Generic Linux (Manual Installation)

```bash
# Download and extract
wget https://github.com/Zarestia-Dev/rclone-manager/releases/download/headless-v0.1.8/rclone-manager-headless_0.1.8_amd64.tar.gz
tar -xzf rclone-manager-headless_0.1.8_amd64.tar.gz

# Move to system path
sudo mv rclone-manager-headless /usr/local/bin/
sudo chmod +x /usr/local/bin/rclone-manager-headless
```

### Installing Missing Dependencies

If the application fails to start, you may need to install additional dependencies:

#### Debian/Ubuntu

```bash
sudo apt-get update
sudo apt-get install xvfb dbus-x11 libgtk-3-0 libwebkit2gtk-4.1-0
```

#### RHEL/Fedora

```bash
sudo dnf install xorg-x11-server-Xvfb dbus-x11 gtk3 webkit2gtk4.1
```

---

## Arch Linux (AUR)

For Arch Linux users, RClone Manager Headless is available in the AUR.

### Installation

```bash
# Using yay
yay -S rclone-manager-headless

# Using paru
paru -S rclone-manager-headless

# Manual installation
git clone https://aur.archlinux.org/rclone-manager-headless.git
cd rclone-manager-headless
makepkg -si
```

---

## Quick Start Guide

Once installed, start the server:

### Basic Usage

```bash
# Start the server (default: http://0.0.0.0:8080)
rclone-manager-headless

# Access via browser
# Find your server IP: ip addr show | grep inet
# Then open: http://YOUR-SERVER-IP:8080
```

### Command Line Options

```bash
rclone-manager-headless [OPTIONS]

Options:
  -H, --host <HOST>          Host address to bind to [default: 0.0.0.0]
  -p, --port <PORT>          Port to listen on [default: 8080]
  -u, --user <USER>          Username for Basic Authentication
      --pass <PASS>          Password for Basic Authentication
      --tls-cert <PATH>      Path to TLS certificate file
      --tls-key <PATH>       Path to TLS key file
  -h, --help                 Print help information
```

### Configuration Examples

#### Change Port

```bash
rclone-manager-headless --port 3000
# Access at http://your-server-ip:3000
```

#### Enable Authentication

```bash
rclone-manager-headless --user admin --pass secretpassword
# Browser will prompt for credentials
```

#### Enable HTTPS

```bash
rclone-manager-headless --tls-cert /path/to/cert.pem --tls-key /path/to/key.pem
# Access at https://your-server-ip:8080
```

#### Bind to Specific Interface

```bash
rclone-manager-headless --host 192.168.1.100 --port 8080
# Only accessible from 192.168.1.100:8080
```

### Using Environment Variables

You can configure the server using environment variables:

```bash
# Set environment variables
export RCLONE_MANAGER_HOST="0.0.0.0"
export RCLONE_MANAGER_PORT="8080"
export RCLONE_MANAGER_USER="admin"
export RCLONE_MANAGER_PASS="secretpassword"
export RCLONE_MANAGER_TLS_CERT="/path/to/cert.pem"
export RCLONE_MANAGER_TLS_KEY="/path/to/key.pem"

# Start the server
rclone-manager-headless
```

---

## Systemd Service Setup

Run RClone Manager Headless as a system service for automatic startup and better management.

### Download Service File

```bash
# Download the service file
wget https://raw.githubusercontent.com/Zarestia-Dev/rclone-manager/master/headless/rclone-manager-headless.service
```

### Create Dedicated User

For security, create a dedicated user to run the service:

```bash
# Create user with home directory
sudo useradd -r -m -s /bin/false -d /home/rclone-manager rclone-manager

# Set proper ownership
sudo chown -R rclone-manager:rclone-manager /home/rclone-manager
```

### Configure the Service

Edit the service file to customize settings:

```bash
sudo nano rclone-manager-headless.service
```

Important options to configure:

- Change `--user` and `--pass` values for authentication
- Adjust `--port` if needed
- Add `--host` if you want to bind to a specific interface
- Add TLS certificate paths if using HTTPS

### Install and Enable Service

```bash
# Copy service file
sudo cp rclone-manager-headless.service /etc/systemd/system/

# Reload systemd
sudo systemctl daemon-reload

# Enable service to start on boot
sudo systemctl enable rclone-manager-headless

# Start the service
sudo systemctl start rclone-manager-headless

# Check status
sudo systemctl status rclone-manager-headless
```

### Service Features

The included service file provides:

- ✅ Automatic restart on failure with rate limiting
- ✅ Security hardening (NoNewPrivileges, ProtectSystem, PrivateTmp)
- ✅ Resource limits (Memory and CPU quotas)
- ✅ Proper logging via systemd journal
- ✅ Network dependency (waits for network to be online)
- ✅ Dedicated user for isolation

### Managing the Service

```bash
# View logs in real-time
sudo journalctl -u rclone-manager-headless -f

# View recent logs
sudo journalctl -u rclone-manager-headless -n 100

# View logs since boot
sudo journalctl -u rclone-manager-headless -b

# Restart service
sudo systemctl restart rclone-manager-headless

# Stop service
sudo systemctl stop rclone-manager-headless

# Disable service from starting on boot
sudo systemctl disable rclone-manager-headless
```

---

## Updating

### Docker

```bash
# Pull latest image
docker pull ghcr.io/zarestia-dev/rclone-manager:latest

# Stop and remove old container
docker stop rclone-manager
docker rm rclone-manager

# Start new container (use your original run command)
docker run -d \
  --name=rclone-manager \
  --restart=unless-stopped \
  -p 8080:8080 \
  -v rclone-config:/home/rclone-manager/.config/rclone \
  -v rclone-manager-data:/home/rclone-manager/.local/share/com.rclone.manager.headless \
  ghcr.io/zarestia-dev/rclone-manager:latest
```

### Binary Installation

Download the new version and replace the old binary:

```bash
# For Debian/Ubuntu
wget https://github.com/Zarestia-Dev/rclone-manager/releases/download/headless-vX.X.X/rclone-manager-headless_X.X.X_amd64.deb
sudo dpkg -i rclone-manager-headless_X.X.X_amd64.deb

# For RHEL/Fedora
wget https://github.com/Zarestia-Dev/rclone-manager/releases/download/headless-vX.X.X/rclone-manager-headless-X.X.X-1.x86_64.rpm
sudo rpm -U rclone-manager-headless-X.X.X-1.x86_64.rpm
```

If using systemd service, restart it after updating:

```bash
sudo systemctl restart rclone-manager-headless
```

### AUR

```bash
yay -Syu rclone-manager-headless
```

---

## Troubleshooting

### Cannot Access Web Interface

**Symptoms**: Browser shows "Connection Refused" or page won't load

**Solutions**:

1. Verify the server is running:
   ```bash
   # For systemd service
   sudo systemctl status rclone-manager-headless
   
   # For Docker
   docker ps | grep rclone-manager
   ```

2. Check the logs for errors:
   ```bash
   # For systemd service
   sudo journalctl -u rclone-manager-headless -n 50
   
   # For Docker
   docker logs rclone-manager
   ```

3. Ensure the port is not in use:
   ```bash
   sudo netstat -tuln | grep 8080
   ```

4. Check firewall rules:
   ```bash
   # For UFW
   sudo ufw status
   sudo ufw allow 8080/tcp
   
   # For firewalld
   sudo firewall-cmd --list-all
   sudo firewall-cmd --add-port=8080/tcp --permanent
   sudo firewall-cmd --reload
   ```

### Missing Dependencies Error

**Symptoms**: Application crashes on startup with library errors

**Solution**: Install missing dependencies:

```bash
# Debian/Ubuntu
sudo apt-get install xvfb dbus-x11 libgtk-3-0 libwebkit2gtk-4.1-0

# RHEL/Fedora
sudo dnf install xorg-x11-server-Xvfb dbus-x11 gtk3 webkit2gtk4.1
```

### Authentication Not Working

**Symptoms**: Browser doesn't prompt for credentials or rejects valid credentials

**Solutions**:

1. Verify environment variables are set correctly:
   ```bash
   echo $RCLONE_MANAGER_USER
   echo $RCLONE_MANAGER_PASS
   ```

2. For systemd service, check the service file has correct `--user` and `--pass` flags

3. Clear browser cache and cookies, then try again

### Docker Container Keeps Restarting

**Solutions**:

1. Check container logs:
   ```bash
   docker logs rclone-manager --tail 100
   ```

2. Verify volume mounts exist and have correct permissions:
   ```bash
   docker inspect rclone-manager | grep Mounts -A 20
   ```

3. Ensure no port conflicts:
   ```bash
   sudo netstat -tuln | grep 8080
   ```

---


## Platform-Specific Notes

### Unraid

Use the Community Applications store to search for "RClone Manager" or create a custom Docker container template using the examples above.

### Synology DSM

1. Open Container Manager (Docker)
2. Download the image: `ghcr.io/zarestia-dev/rclone-manager:latest`
3. Create container using the Docker Compose configuration above
4. Map shared folders to the appropriate container paths

### TrueNAS Scale

1. Navigate to Apps
2. Use Custom App deployment
3. Enter the Docker image: `ghcr.io/zarestia-dev/rclone-manager:latest`
4. Configure port mappings and volume mounts
5. Add environment variables for authentication

---

## Support & Resources

- 🐛 **Issues**: [Report a Bug](https://github.com/Zarestia-Dev/rclone-manager/issues/new/choose)
- 💬 **Discussions**: [Community Forum](https://github.com/Zarestia-Dev/rclone-manager/discussions)
- 📦 **Releases**: [Download Latest Version](https://github.com/Zarestia-Dev/rclone-manager/releases)
