# Docker Installation Guide

Running **RClone Manager** in Docker is the recommended deployment method for servers, NAS devices (Unraid, Synology, TrueNAS), and homelab environments. This approach provides application isolation while maintaining full access to your files through volume mapping.

---

## Prerequisites

Before you begin, ensure you have:

1. **Docker Engine** installed on your system
2. **Docker Compose** (recommended for simplified configuration management)
3. **FUSE support** on the host system (required for mount features)

---

## Quick Start with Docker Compose

Docker Compose offers the easiest way to deploy and manage RClone Manager with persistent configuration.

### Step 1: Create Your Project Directory

```bash
mkdir rclone-manager && cd rclone-manager
```

### Step 2: Create the Compose File

Create a `docker-compose.yml` file with the following configuration:

```yaml
services:
  rclone-manager:
    image: ghcr.io/zarestia-dev/rclone-manager:latest
    container_name: rclone-manager
    restart: unless-stopped
    
    ports:
      - "8080:8080"  # Web interface port
    
    volumes:
      # Application data and settings
      - ./data:/home/rclone-manager/.local/share/com.rclone.manager.headless
      
      # Rclone configuration directory
      - ./rclone-config:/home/rclone-manager/.config/rclone
      
      # Your data directories (customize as needed)
      - /mnt/user/data:/data
      - /mnt/external:/external
```

### Step 3: Launch the Container

```bash
docker-compose up -d
```

### Step 4: Access the Web Interface

Open your browser and navigate to:
```
http://<your-server-ip>:8080
```

---

## Alternative: Docker CLI Method

For those who prefer command-line deployment without a compose file:

```bash
docker run -d \
  --name=rclone-manager \
  --restart=unless-stopped \
  -p 8080:8080 \
  -v $(pwd)/data:/home/rclone-manager/.local/share/com.rclone.manager.headless \
  -v $(pwd)/rclone-config:/home/rclone-manager/.config/rclone \
  -v /mnt/user/data:/data \
  ghcr.io/zarestia-dev/rclone-manager:latest
```

---

## Volume Configuration Reference

| Volume Path | Purpose | Required |
|:------------|:--------|:---------|
| `/home/rclone-manager/.local/share/com.rclone.manager.headless` | Application database, job history, and settings | ✅ Yes |
| `/home/rclone-manager/.config/rclone` | Rclone configuration file (`rclone.conf`) | ✅ Yes |
| `/data`, `/external`, etc. | Your actual data directories for sync/backup operations | Optional |

### Important Notes on Volumes

- **Persistent Storage**: Without proper volume mapping, all configuration will be lost when the container is recreated
- **Existing Rclone Config**: If migrating from an existing rclone installation, map your current config directory to `/home/rclone-manager/.config/rclone`
- **Multiple Data Sources**: Map as many data directories as needed using additional `-v` flags or volume entries

---

## Updating RClone Manager

### Using Docker Compose

```bash
docker-compose pull
docker-compose up -d
```

### Using Docker CLI

```bash
# Stop and remove the existing container
docker stop rclone-manager && docker rm rclone-manager

# Pull the latest image
docker pull ghcr.io/zarestia-dev/rclone-manager:latest

# Recreate the container with the same run command
docker run -d \
  --name=rclone-manager \
  --restart=unless-stopped \
  -p 8080:8080 \
  -v $(pwd)/data:/home/rclone-manager/.local/share/com.rclone.manager.headless \
  -v $(pwd)/rclone-config:/home/rclone-manager/.config/rclone \
  -v /mnt/user/data:/data \
  ghcr.io/zarestia-dev/rclone-manager:latest
```

---

## Troubleshooting

### Cannot Access Web Interface

**Symptoms**: Browser shows "Connection Refused" or page won't load

**Solutions**:
1. Verify the container is running:
   ```bash
   docker ps
   ```

2. Check container logs for errors:
   ```bash
   docker logs rclone-manager
   ```

3. Ensure port 8080 is not in use by another application:
   ```bash
   netstat -tuln | grep 8080
   ```

4. Verify firewall rules allow access to port 8080

### Missing Rclone Configuration or Remotes

**Symptoms**: Remote connections disappear after container restart

**Solution**: Verify the rclone config volume is correctly mapped. The configuration file must be stored in a persistent volume, not inside the ephemeral container filesystem.

Check your volume mapping:
```bash
docker inspect rclone-manager | grep -A 10 Mounts
```

### Permission Issues

**Symptoms**: Cannot read or write files in mapped directories

**Solution**: Ensure the container has appropriate permissions for mounted directories. You may need to adjust directory ownership or add user/group mapping to your compose file.

---

## Advanced Configuration

### Custom Port Mapping

To use a different port (e.g., port 9090 on your host), modify the ports section:
```yaml
ports:
  - "9090:8080"  # Access via port 9090, but container still uses 8080 internally
```

### Environment Variables

You can configure the server using environment variables:

```yaml
environment:
  - RCLONE_MANAGER_HOST=0.0.0.0
  - RCLONE_MANAGER_PORT=8080
  - RCLONE_MANAGER_USER=admin
  - RCLONE_MANAGER_PASS=secretpassword
  - RCLONE_MANAGER_TLS_CERT=/path/to/cert.pem
  - RCLONE_MANAGER_TLS_KEY=/path/to/key.pem
```

### Using Existing Rclone Configuration

If you have an existing `rclone.conf` file:

```yaml
volumes:
  - /path/to/existing/rclone/config:/home/rclone-manager/.config/rclone
```

---

## Platform-Specific Notes

### Unraid

Use the Community Applications store or add the container template manually with the appropriate paths for your Unraid shares.

### Synology DSM

Use Container Manager (Docker) and create the container through the GUI, mapping the appropriate shared folders.

### TrueNAS Scale

Deploy using the Apps interface or create a custom Docker compose deployment.

---

## Resources

- **Repository**: [GitHub Repository](https://github.com/Zarestia-Dev/rclone-manager)
- **Rclone Documentation**: [rclone.org](https://rclone.org/)