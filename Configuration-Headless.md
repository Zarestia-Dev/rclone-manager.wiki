# Configuration: Headless Server

This guide covers how to configure authentication, HTTPS/TLS, ports, and data volumes for **RClone Manager Headless**. Other UI configurations like settings management are same as the desktop version.

---

## 📝 Configuration Methods

You can configure the server using **Command Line Arguments** (Systemd/Manual) or **Environment Variables** (Docker/Systemd).

### 1. Command Line Options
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

### 2. Environment Variables

All flags have corresponding environment variables. These are ideal for Docker containers.

| Variable | Description | Default |
| :--- | :--- | :--- |
| `RCLONE_MANAGER_HOST` | Network interface IP to bind | `0.0.0.0` |
| `RCLONE_MANAGER_PORT` | Port to listen on | `8080` |
| `RCLONE_MANAGER_USER` | Username for Authentication | *(none)* |
| `RCLONE_MANAGER_PASS` | Password for Authentication | *(none)* |
| `RCLONE_MANAGER_TLS_CERT` | Path to TLS Certificate | *(none)* |
| `RCLONE_MANAGER_TLS_KEY` | Path to TLS Private Key | *(none)* |
| `RUST_LOG` | Logging verbosity | `info` |

---

## 🐳 Docker Configuration

The official `docker-compose.yml` supports **Profiles** to easily switch between configurations.

### 🔓 Profile: Default (No Auth)

Standard HTTP setup. Access via `http://IP:8080`.

```yaml
services:
  rclone-manager:
    image: ghcr.io/zarestia-dev/rclone-manager:latest
    ports:
      - "8080:8080"
      - "53682:53682" # Required for OAuth Redirects
    volumes:
      - rclone-config:/home/rclone-manager/.config/rclone
      - rclone-manager-config:/home/rclone-manager/.local/share/com.rclone.manager.headless
    profiles:
      - "" # Runs by default

```

### 🔐 Profile: Authentication (`auth`)

Secures the UI with a username and password.

* **Run Command:** `docker-compose --profile auth up -d`
* **Configuration:**

```yaml
services:
  rclone-manager-auth:
    image: ghcr.io/zarestia-dev/rclone-manager:latest
    environment:
      - RCLONE_MANAGER_USER=admin
      - RCLONE_MANAGER_PASS=changeme123 # <--- CHANGE THIS
    ports:
      - "8080:8080"
      - "53682:53682"
    profiles:
      - auth

```

### 🛡️ Profile: HTTPS / TLS (`tls`)

Enables secure HTTPS connections. You must provide your own certificates.

* **Run Command:** `docker-compose --profile tls up -d`
* **Configuration:**

```yaml
services:
  rclone-manager-tls:
    image: ghcr.io/zarestia-dev/rclone-manager:latest
    environment:
      - RCLONE_MANAGER_PORT=8443
      - RCLONE_MANAGER_TLS_CERT=/app/certs/cert.pem
      - RCLONE_MANAGER_TLS_KEY=/app/certs/key.pem
    volumes:
      - ./certs:/app/certs:ro # Map your certs folder here
    ports:
      - "8443:8443"
      - "53682:53682"
    profiles:
      - tls

```

---

## ⚙️ Systemd Service Configuration

If running via the native binary and Systemd, you configure settings by editing the service file.

1. **Edit Service:** `sudo nano /etc/systemd/system/rclone-manager-headless.service`
2. **Modify `ExecStart`:** Add the desired flags.

**Example: Auth enabled on Port 3000**

```ini
[Service]
ExecStart=/usr/bin/rclone-manager-headless --port 3000 --user admin --pass MySecretPass

```

3. **Apply Changes:**
```bash
sudo systemctl daemon-reload
sudo systemctl restart rclone-manager-headless

```



---

## 💾 Volume Mounts

To persist data, you must map the following paths.

| Container Path | Host Mapping Example | Description |
| :--- | :--- | :--- |
| `/home/rclone-manager/.config/rclone` | `./rclone-config` | **Required.** Stores your remotes (`rclone.conf`). |
| `/home/rclone-manager/.local/share/com.rclone.manager.headless` | `./app-data` | **Required.** Stores job history, settings, and logs. |
| `/app/certs` | `./certs` | **Optional.** Location for TLS keys if using HTTPS. |
| *(Any path)* | `/mnt/data` | **Optional.** Map your actual data folders to manage them. |

---

## ⚠️ Important: OAuth Port 53682

When adding remotes that require browser authentication (like Google Drive, OneDrive, or Dropbox), Rclone needs to receive a callback token.

* You **must** expose port `53682` in your Docker configuration.
* If this port is blocked or not mapped, authentication with cloud providers will fail (the browser tab will hang on "Success" or "Connection Refused" while the app keeps waiting).