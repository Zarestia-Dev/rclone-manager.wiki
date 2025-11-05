# 🐧 Linux Installation Guide

This guide covers various methods to install **RClone Manager** on Linux systems.

---

## 🚀 Quick Start

**Recommended for most users:**
Download the `.AppImage` from the **[Releases Page](https://github.com/Zarestia-Dev/rclone-manager/releases)**.
✅ No installation required — works on any distribution.

---

## 📦 Installation Methods

### 🧱 AppImage (Universal - Recommended)

The AppImage format works on **all Linux distributions** without installation.

1. Download the `.AppImage` file from the [Releases Page](https://github.com/Zarestia-Dev/rclone-manager/releases)
2. Make it executable:

   ```bash
   chmod +x RClone.Manager-<version>-<arch>.AppImage
   ```
3. Run the application:

   ```bash
   ./RClone.Manager-<version>-<arch>.AppImage
   ```

**Optional:** For desktop integration:

```bash
# Some distributions prompt to integrate automatically
# Or use AppImageLauncher:
# https://github.com/TheAssassin/AppImageLauncher
```

---

### 🧩 Debian/Ubuntu (`.deb`)

For **Debian**, **Ubuntu**, **Linux Mint**, **Pop!_OS**, and derivatives.

1. Download the `.deb` file from the [Releases Page](https://github.com/Zarestia-Dev/rclone-manager/releases)
2. Install using `dpkg`:

   ```bash
   sudo dpkg -i RClone.Manager-<version>-<arch>.deb
   ```
3. Fix dependencies (if needed):

   ```bash
   sudo apt-get install -f
   ```
4. Launch:

   ```bash
   rclone-manager
   ```

---

### 🧩 Fedora / RHEL / openSUSE (`.rpm`)

For **Fedora**, **RHEL**, **CentOS**, **openSUSE**, and similar distributions.

1. Download the `.rpm` file from the [Releases Page](https://github.com/Zarestia-Dev/rclone-manager/releases)

2. Install using your package manager:

   **Fedora/RHEL/CentOS:**

   ```bash
   sudo dnf install ./RClone.Manager-<version>-<arch>.rpm
   ```

   **openSUSE:**

   ```bash
   sudo zypper install ./RClone.Manager-<version>-<arch>.rpm
   ```

3. Launch:

   ```bash
   rclone-manager
   ```

---

### 🏗️ Arch Linux ([AUR](https://aur.archlinux.org/packages/rclone-manager))

Available in the [AUR](https://aur.archlinux.org/packages/rclone-manager).

**Stable:**

```bash
yay -S rclone-manager
```

**Development (Git):**

```bash
yay -S rclone-manager-git
```

**Manual:**

```bash
git clone https://aur.archlinux.org/rclone-manager.git
cd rclone-manager
makepkg -si
```

---

## 📦 Flatpak Installation

Flatpak runs RClone Manager in a **sandboxed environment**, ideal for **immutable systems** (e.g. Fedora Silverblue, VanillaOS).

### Installation

```bash
flatpak install flathub io.github.zarestia_dev.rclone-manager
```

### ⚙️ Optional Permissions (Flatpak Security Notice)

Flatpak applications run in a **sandboxed environment** to improve security and privacy.
By default, they **cannot access system files, external drives, or inter-process communication** unless explicitly granted.

RClone Manager works fine without any extra permissions,
but if you want to use certain features (like mounting or startup on login), you’ll need to grant limited access.

You can do this using:

* **[Flatseal (GUI)](https://flathub.org/apps/com.github.tchx84.Flatseal)** — *recommended*, or
* **Command line** (see below)

---

#### 🖥️ Method 1: Using Flatseal (Recommended)

**Install Flatseal:**

```bash
flatpak install flathub com.github.tchx84.Flatseal
```

**Configure (only if needed):**

1. Open **Flatseal** → select **RClone Manager**
2. To enable **mount operations**, under **Session Bus → Talk**, add:

   ```
   org.freedesktop.Flatpak
   ```
3. To enable **“Start on system startup”**, under **Filesystem**, add:

   ```
   ~/.config/autostart:create
   ```

   *(or optionally enable “All user files” for broader access)*
4. Restart RClone Manager to apply changes.

---

#### 💻 Method 2: Command Line

Use these commands only if you want to enable certain features.

**For mount operations:**

```bash
flatpak override --user io.github.zarestia_dev.rclone-manager \
  --talk-name=org.freedesktop.Flatpak
```

**For startup on login:**

```bash
flatpak override --user io.github.zarestia_dev.rclone-manager \
  --filesystem=~/.config/autostart:create
```

**Optional – broader access (not recommended unless necessary):**

```bash
flatpak override --user io.github.zarestia_dev.rclone-manager \
  --filesystem=home
```

> 📝 **Note:**
> Flatpak limits app access to protect your data.
> `--filesystem=home` grants full access to your user files, while
> `~/.config/autostart:create` provides only what’s needed for startup functionality.

---

### 🔍 Verify Permissions

To check which permissions have been granted:

```bash
flatpak override --user --show io.github.zarestia_dev.rclone-manager
```

Look for:

* `org.freedesktop.Flatpak` → under **[Session Bus Policy]**
* `~/.config/autostart:create` or `home` → under **[Context]**

---

### 🧾 Summary of Optional Permissions

| Permission                   | Purpose                             | Used For                    |
| ---------------------------- | ----------------------------------- | --------------------------- |
| `org.freedesktop.Flatpak`    | Communicates with host for mounting | Mount operations (optional) |
| `~/.config/autostart:create` | Allows creating autostart entries   | Startup on login (optional) |
| `home`                       | Grants access to all user files     | Broader access (optional)   |

---

## ⚙️ Dependencies

RClone Manager installs missing dependencies automatically, but you can pre-install them:

### Required

* **Rclone** → [Install manually](https://rclone.org/downloads/) or via app setup.

### For Mounting

* **FUSE 3**

  ```bash
  # Debian/Ubuntu
  sudo apt install fuse3

  # Fedora
  sudo dnf install fuse3

  # Arch
  sudo pacman -S fuse3
  ```

### Optional

* **7-Zip** (for encrypted backups)

  ```bash
  # Debian/Ubuntu
  sudo apt install p7zip-full

  # Fedora
  sudo dnf install p7zip p7zip-plugins

  # Arch
  sudo pacman -S p7zip
  ```

---

## 🧰 Troubleshooting

### AppImage doesn’t run

* Install FUSE:

  ```bash
  sudo apt install libfuse2   # or libfuse3
  ```
* Run from terminal for logs:

  ```bash
  ./RClone.Manager-*.AppImage
  ```

### Mount fails (native)

* Check FUSE:

  ```bash
  fusermount3 --version
  ```
* Add yourself to `fuse` group:

  ```bash
  sudo usermod -aG fuse $USER
  ```

### Mount fails (Flatpak)

* Check Flatpak permissions & version (`>= 1.10.0`)
* View logs:

  ```bash
  flatpak run io.github.zarestia_dev.rclone-manager
  ```

### Startup doesn’t work (Flatpak)

* Ensure filesystem access to `~/.config/autostart/`
* Check:

  ```bash
  ls ~/.config/autostart/
  ```

### Permission denied

* Recheck Flatpak permissions with Flatseal or CLI

---

## 🧹 Uninstallation

### AppImage

Delete the `.AppImage`
Config stored in: `~/.config/rclone-manager/`

### Debian/Ubuntu

```bash
sudo apt remove rclone-manager
```

### Fedora/RHEL

```bash
sudo dnf remove rclone-manager
```

### Arch Linux

```bash
yay -Rns rclone-manager
```

### Flatpak

```bash
flatpak uninstall io.github.zarestia_dev.rclone-manager
rm -rf ~/.var/app/io.github.zarestia_dev.rclone-manager/
```

---

## 💬 Getting Help

* 💭 **[GitHub Discussions](https://github.com/Zarestia-Dev/rclone-manager/discussions)** — Ask questions
* 🐞 **[Issue Tracker](https://github.com/Zarestia-Dev/rclone-manager/issues)** — Report bugs
* 📚 **[Documentation Wiki](https://github.com/Zarestia-Dev/rclone-manager/wiki)** — Guides and tutorials