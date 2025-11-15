# 🐧 Linux Installation Guide

This guide covers various methods to install **RClone Manager** on Linux systems.

**Quick Navigation:**
* [AppImage (Universal)](#-appimage-universal---recommended) ⭐ Recommended
* [Debian/Ubuntu (.deb)](#-debianubuntu-deb)
* [Fedora/RHEL/openSUSE (.rpm)](#-fedora--rhel--opensuse-rpm)
* [Arch Linux (AUR)](#-arch-linux-aur)
* [Flatpak (Sandboxed)](#-flatpak-sandboxed)
* [Dependencies](#%EF%B8%8F-dependencies)
* [Uninstallation](#-uninstallation)

---

## 🚀 Quick Start

**New to Linux or unsure which to choose?**

Download the **AppImage** from the **[Releases Page](https://github.com/Zarestia-Dev/rclone-manager/releases)**.

✅ Works on all distributions • No installation needed • Just download and run

---

## 📦 Installation Methods

### 🧱 AppImage (Universal) - Recommended

Works on **all Linux distributions** without installation or root access.

**Steps:**

1. Download `.AppImage` from [Releases](https://github.com/Zarestia-Dev/rclone-manager/releases)
2. Make executable and run:
   ```bash
   chmod +x RClone.Manager-*.AppImage
   ./RClone.Manager-*.AppImage
   ```

**Desktop Integration (Optional):**
- Some distributions prompt automatically
- Or install [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher) for menu entries

---

### 🧩 Debian/Ubuntu (`.deb`)

For **Debian**, **Ubuntu**, **Linux Mint**, **Pop!_OS**, and derivatives.

```bash
# Download .deb from releases, then:
sudo dpkg -i RClone.Manager-*.deb
sudo apt-get install -f  # Fix dependencies if needed

# Launch
rclone-manager
```

---

### 🧩 Fedora / RHEL / openSUSE (`.rpm`)

For **Fedora**, **RHEL**, **CentOS**, **openSUSE**, and similar.

**Fedora/RHEL/CentOS:**
```bash
sudo dnf install ./RClone.Manager-*.rpm
rclone-manager
```

**openSUSE:**
```bash
sudo zypper install ./RClone.Manager-*.rpm
rclone-manager
```

---

### 🏗️ Arch Linux ([AUR](https://aur.archlinux.org/packages/rclone-manager))

**Using an AUR helper (recommended):**
```bash
# Stable version
yay -S rclone-manager

# Development version (latest commits)
yay -S rclone-manager-git
```

**Manual installation:**
```bash
git clone https://aur.archlinux.org/rclone-manager.git
cd rclone-manager
makepkg -si
```

---

### 📦 Flatpak (Sandboxed)

Flatpak runs RClone Manager in a **secure sandbox**, ideal for **immutable systems** (Fedora Silverblue, VanillaOS, etc.).

**Installation:**
```bash
flatpak install flathub io.github.zarestia_dev.rclone-manager
```

**Launch:**
```bash
flatpak run io.github.zarestia_dev.rclone-manager
```

> **⚠️ Need mount support or startup on login?**  
> See the [Flatpak Permissions Guide](https://github.com/Zarestia-Dev/rclone-manager/wiki/Troubleshooting-Linux#-issue-2-permission-errors-flatpak-security) in Troubleshooting.

---

## ⚙️ Dependencies

RClone Manager can install missing dependencies automatically during first run.

### Required
- **Rclone** - Installed automatically via setup wizard, or [install manually](https://rclone.org/downloads/)

### For Mount Operations
- **FUSE 3**
  ```bash
  # Debian/Ubuntu
  sudo apt install fuse3
  
  # Fedora/RHEL
  sudo dnf install fuse3
  
  # Arch Linux
  sudo pacman -S fuse3
  ```

### Optional
- **7-Zip** (for encrypted backups)
  ```bash
  # Debian/Ubuntu
  sudo apt install p7zip-full
  
  # Fedora/RHEL
  sudo dnf install p7zip p7zip-plugins
  
  # Arch Linux
  sudo pacman -S p7zip
  ```

---

## 🧹 Uninstallation

### AppImage
```bash
# Simply delete the .AppImage file
rm RClone.Manager-*.AppImage

# Remove config (optional)
rm -rf ~/.config/rclone-manager/
```

### Debian/Ubuntu
```bash
sudo apt remove rclone-manager
```

### Fedora/RHEL/openSUSE
```bash
sudo dnf remove rclone-manager    # Fedora/RHEL
sudo zypper remove rclone-manager # openSUSE
```

### Arch Linux
```bash
yay -Rns rclone-manager
```

### Flatpak
```bash
flatpak uninstall io.github.zarestia_dev.rclone-manager

# Remove all app data (optional)
rm -rf ~/.var/app/io.github.zarestia_dev.rclone-manager/
```

---

## 💬 Need Help?

- 🧰 **[Linux Troubleshooting Guide](https://github.com/Zarestia-Dev/rclone-manager/wiki/Troubleshooting-Linux)** - Common issues & solutions
- 🐞 **[Report Issues](https://github.com/Zarestia-Dev/rclone-manager/issues)** - Bug reports & feature requests
- 📚 **[Documentation Wiki](https://github.com/Zarestia-Dev/rclone-manager/wiki)** - Full guides & tutorials