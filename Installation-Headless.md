# Installation: Headless Server

**Run RClone Manager as a web server on any Linux machine.**
*Perfect for servers, NAS devices, and remote systems.*

---

## 🧐 What is Headless Mode?
RClone Manager Headless is a web server version that runs on Linux servers without a graphical desktop environment. It serves the full interface to your web browser.

> **⚠️ Important:** Do not run the `rclone-manager-headless-bin` executable directly. It is the raw binary. Always run the wrapper script `rclone-manager-headless` (or the Docker container), which handles the virtual display (Xvfb) requirements automatically.

---

## 🐳 Method 1: Docker (Recommended)
Pre-built multi-architecture images (`amd64`, `arm64`) are available.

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
      - ./data:/home/rclone-manager/.local/share/com.rclone.manager.headless
      - ./rclone-config:/home/rclone-manager/.config/rclone
      - /mnt/user/data:/data
    environment:
      - RCLONE_MANAGER_USER=admin
      - RCLONE_MANAGER_PASS=password

```

Start the container:

```bash
docker-compose up -d

```

### Docker CLI

```bash
docker run -d \
  --name=rclone-manager \
  --restart=unless-stopped \
  -p 8080:8080 \
  -v rclone-config:/home/rclone-manager/.config/rclone \
  -v rclone-manager-data:/home/rclone-manager/.local/share/com.rclone.manager.headless \
  ghcr.io/zarestia-dev/rclone-manager:latest

```

---

## 🐧 Method 2: Native Binary

Download and install directly on your Linux system.

### Debian / Ubuntu

```bash
wget [https://github.com/Zarestia-Dev/rclone-manager/releases/download/headless-v0.1.8/rclone-manager-headless_0.1.8_amd64.deb](https://github.com/Zarestia-Dev/rclone-manager/releases/download/headless-v0.1.8/rclone-manager-headless_0.1.8_amd64.deb)
sudo dpkg -i rclone-manager-headless_0.1.8_amd64.deb
sudo apt-get install -f # Fix dependencies

```

### Fedora / RHEL

```bash
wget [https://github.com/Zarestia-Dev/rclone-manager/releases/download/headless-v0.1.8/rclone-manager-headless-0.1.8-1.x86_64.rpm](https://github.com/Zarestia-Dev/rclone-manager/releases/download/headless-v0.1.8/rclone-manager-headless-0.1.8-1.x86_64.rpm)
sudo rpm -i rclone-manager-headless-0.1.8-1.x86_64.rpm

```

### Arch Linux (AUR)

```bash
yay -S rclone-manager-headless

```

> **Missing Dependencies?**
> If the app crashes, ensure you have Xvfb installed:
> * **Ubuntu:** `sudo apt install xvfb dbus-x11 libgtk-3-0 libwebkit2gtk-4.1-0`
> * **Fedora:** `sudo dnf install xorg-x11-server-Xvfb dbus-x11 gtk3 webkit2gtk4.1`
> 
> 

---

## ⚙️ Method 3: Systemd Service

Run as a background service for automatic startup.

1. **Download Service File:**
```bash
wget [https://raw.githubusercontent.com/Zarestia-Dev/rclone-manager/master/headless/rclone-manager-headless.service](https://raw.githubusercontent.com/Zarestia-Dev/rclone-manager/master/headless/rclone-manager-headless.service)

```


2. **Create User:**
```bash
sudo useradd -r -m -s /bin/false -d /home/rclone-manager rclone-manager
sudo chown -R rclone-manager:rclone-manager /home/rclone-manager

```


3. **Install & Enable:**
```bash
sudo cp rclone-manager-headless.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now rclone-manager-headless

```



---

## 🔄 Updating

**Docker:**

```bash
docker pull ghcr.io/zarestia-dev/rclone-manager:latest
docker-compose up -d # Recreates the container

```

**Binary:**
Simply download and install the new `.deb` or `.rpm` over the old one.

**Systemd:**
Restart the service after updating binaries: `sudo systemctl restart rclone-manager-headless`.
