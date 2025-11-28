# 📦 Packaging Guide for Distribution Maintainers

> **For Packagers:** This guide helps you create distribution packages for **Linux, Windows, and macOS**.

Welcome, distribution maintainer! This guide will help you package **RClone Manager** for your favorite operating system or package manager.

---

## 🎯 Quick Reference

| Platform          | Build Command                                                                      | Output Location                        |
| ----------------- | ---------------------------------------------------------------------------------- | -------------------------------------- |
| **Debian/Ubuntu** | `npm run tauri build -- --bundles deb -- --no-default-features --features deb`     | `src-tauri/target/release/bundle/deb/` |
| **Fedora/RHEL**   | `npm run tauri build -- --bundles rpm -- --no-default-features --features rpm`     | `src-tauri/target/release/bundle/rpm/` |
| **Arch Linux**    | `makepkg -si` (uses PKGBUILD and PKGBUILD-git)                                                  | Local installation                     |
| **Flatpak**       | `npm run tauri build -- --bundles deb -- --no-default-features --features flatpak` | `src-tauri/target/release/bundle/deb/` |
| **Windows**       | `npm run tauri build -- --bundles msi` (or `nsis`)                                 | `src-tauri/target/release/bundle/msi/` |
| **macOS**         | `npm run tauri build -- --bundles dmg`                                             | `src-tauri/target/release/bundle/dmg/` |

---

## 🪟 Windows Packaging

### Supported Bundles

* **MSI Installer** – Standard Windows installer
* **NSIS Installer** – Lightweight alternative

### Build Steps

```bash
npm run tauri build -- --bundles msi
# or
npm run tauri build -- --bundles nsis
```

### Notes

* Requires **Visual Studio Build Tools** and **WebView2** runtime
* Auto-updater (`updater` feature) should remain **enabled** for standalone Windows builds
* MSI integrates with Windows Add/Remove Programs
* NSIS is simpler and more portable

---

## 🍎 macOS Packaging

### Supported Bundles

* **DMG** – Standard drag-and-drop installer
* **.app Bundle** – App container for direct distribution

### Build Steps

```bash
npm run tauri build -- --bundles dmg
# or
npm run tauri build -- --bundles app
```

### Notes

* Requires **Xcode Command Line Tools**
* Currently **not notarized or signed**, so Gatekeeper may block it
* Users can bypass with:

  ```bash
  xattr -c /Applications/RClone\ Manager.app
  ```
* In the future, notarization may be considered, but for now it is **unsigned**
* Auto-updater (`updater` feature) should remain **enabled** for standalone DMG/AppImage

---

## 🐧 Linux Packaging
## 📦 Distribution-Specific Guides

### 🐧 Debian/Ubuntu (.deb)

#### Dependencies

**Runtime:**

```
cairo, desktop-file-utils, gdk-pixbuf2, glib2, gtk3,
hicolor-icon-theme, libsoup, pango, webkit2gtk-4.1, rclone
```

**Optional:**

```
7zip (for encrypted backups)
```

#### Build Steps

```bash
# 1. Install build dependencies
sudo apt install libwebkit2gtk-4.1-dev build-essential curl \
  libssl-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev

# 2. Clone and prepare
git clone https://github.com/RClone-Manager/rclone-manager.git
cd rclone-manager
npm install

# 3. Build .deb package
npm run tauri build -- --bundles deb -- --no-default-features --features deb

# 4. Output location
ls src-tauri/target/release/bundle/deb/
```

#### Install & Test

```bash
sudo dpkg -i src-tauri/target/release/bundle/deb/rclone-manager_*.deb
```

#### Packaging Notes

- Follows [Debian Policy](https://www.debian.org/doc/debian-policy/)
- Uses standard [FHS](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard) paths
- Updates managed by APT
- Desktop file: `/usr/share/applications/rclone-manager.desktop`
- Icons: `/usr/share/icons/hicolor/`

---

### 🎩 Fedora/RHEL/openSUSE (.rpm)

#### Dependencies

**Runtime:**

```
cairo, desktop-file-utils, gdk-pixbuf2, glib2, gtk3,
hicolor-icon-theme, libsoup, pango, webkit2gtk4.1, rclone
```

**Optional:**

```
p7zip (for encrypted backups)
```

#### Build Steps

```bash
# 1. Install build dependencies
sudo dnf install webkit2gtk4.1-devel openssl-devel curl \
  libappindicator-gtk3-devel librsvg2-devel

# 2. Clone and prepare
git clone https://github.com/RClone-Manager/rclone-manager.git
cd rclone-manager
npm install

# 3. Build .rpm package
npm run tauri build -- --bundles rpm -- --no-default-features --features rpm

# 4. Output location
ls src-tauri/target/release/bundle/rpm/
```

#### Install & Test

```bash
sudo rpm -i src-tauri/target/release/bundle/rpm/rclone-manager-*.rpm
```

#### Packaging Notes

- Follows [RPM Packaging Guidelines](https://rpm-packaging-guide.github.io/)
- Uses standard FHS paths
- Updates managed by DNF/YUM
- Requires `webkit2gtk4.1` (not `webkit2gtk-4.0`)

---

### 🏔️ Arch Linux (AUR)

#### Using the Provided PKGBUILD

The repository includes two PKGBUILDs:

- **`PKGBUILD`** - Installs from pre-built release binaries
- **`PKGBUILD-git`** - Builds from source (recommended for AUR)

#### Dependencies

**Runtime:**

```
cairo desktop-file-utils gdk-pixbuf2 glib2 gtk3 hicolor-icon-theme libsoup pango webkit2gtk-4.1 rclone
```

**Build-time (PKGBUILD-git):**

```
git openssl appmenu-gtk-module libappindicator-gtk3 librsvg cargo npm nodejs pkg-config zstd xz clang lld nss nspr
```

**Optional:**

```
7-zip (for encrypted backups)
```

#### Build & Install

```bash
# Clone repository (Stable)
git clone https://github.com/RClone-Manager/rclone-manager.git
cd rclone-manager

# Build and install using PKGBUILD
makepkg -si -p PKGBUILD

# Clone repository (Git Version)
git clone https://github.com/RClone-Manager/rclone-manager-git.git
cd rclone-manager-git

# Build and install using PKGBUILD
makepkg -si -p PKGBUILD
```

#### AUR Submission Notes

```bash
# For AUR maintainers
git clone ssh://aur@aur.archlinux.org/rclone-manager-git.git
cd rclone-manager-git

# Copy PKGBUILD-git as PKGBUILD
cp /path/to/rclone-manager/PKGBUILD-git PKGBUILD

# Generate .SRCINFO
makepkg --printsrcinfo > .SRCINFO

# Commit and push
git add PKGBUILD .SRCINFO
git commit -m "Update to version X.Y.Z"
git push
```

#### Packaging Notes

- Follows [Arch Package Guidelines](https://wiki.archlinux.org/title/Arch_package_guidelines)
- Built from source on user's machine
- Updates via `pacman` or AUR helpers (`yay`, `paru`)
- **PKGBUILD-git** automatically uses `--features aur` but PKGBUILD using debian prebuilded binaries

---

### 📦 Flatpak

#### Flatpak Manifest Snippet
[Manifest File](https://github.com/RClone-Manager/flathub/blob/rclone-manager-submission/io.github.rclonemanager.RCloneManager.yml)


#### Packaging Notes

- Uses sandboxed environment
- Requires portal permissions for file access
- Config stored in: `$XDG_DATA_HOME/io.github.rclonemanager.RCloneManager/`
- Updates via Flatpak Hub
- **Updater feature disabled** - Flatpak manages updates

---

## 🗂️ Package Contents & File Layout

### Standard Installation Paths

| File Type         | Location                    | Example                          |
| ----------------- | --------------------------- | -------------------------------- |
| **Executable**    | `/usr/bin/`                 | `/usr/bin/rclone-manager`        |
| **Desktop Entry** | `/usr/share/applications/`  | `rclone-manager.desktop`         |
| **Icons**         | `/usr/share/icons/hicolor/` | `{size}/apps/rclone-manager.png` |
| **App Metadata**  | `/usr/share/metainfo/`      | `rclone-manager.metainfo.xml`    |

### User Data Locations

| Type       | Path                             | Purpose          |
| ---------- | -------------------------------- | ---------------- |
| **Config** | `~/.config/rclone-manager/`      | User settings    |
| **Data**   | `~/.local/share/rclone-manager/` | Application data |
| **Cache**  | `~/.cache/rclone-manager/`       | Temporary files  |

---

## ✅ Pre-Release Checklist

Before submitting or updating packages:

### Version Updates

- [ ] Update version in `src-tauri/Cargo.toml`
- [ ] Update version in `package.json`
- [ ] Update version in `src-tauri/tauri.conf.json`
- [ ] Update `PKGBUILD` and `PKGBUILD-git` if applicable

### Build Testing

- [ ] Clean build succeeds without errors
- [ ] Application launches correctly
- [ ] All dependencies are properly declared
- [ ] Desktop file is valid (`desktop-file-validate`)
- [ ] Icons display correctly at all sizes
- [ ] Uninstallation removes all files cleanly

### Distribution-Specific

- [ ] Follows distribution packaging guidelines
- [ ] Passes linting tools (e.g., `lintian` for Debian, `rpmlint` for RPM)
- [ ] File permissions are correct
- [ ] No bundled libraries that should be system-provided

## 🧪 Testing Guidelines

### Minimum Testing Checklist

1. **Installation**: Package installs without errors
2. **First Run**: Onboarding wizard appears and completes
3. **Rclone Detection**: Detects system rclone or guides installation
4. **Remote Creation**: Can create OAuth remotes (Google Drive, OneDrive with interactive mode)
5. **File Operations**: Can mount, sync, copy between remotes
6. **Uninstallation**: Removes cleanly (config preserved in user home)

### Test Environments

- **Virtual Machine**: Test on clean install of target distro
- **Multiple Versions**: Test on different distro versions (e.g., Ubuntu 22.04, 24.04)

---

## ✅ Pre-Release Checklist (Expanded)

* [ ] **Linux:** deb, rpm, aur, flatpak, appimage tested
* [ ] **Windows:** msi/nsis installers run and uninstall cleanly
* [ ] **macOS:** dmg/app bundles open, app runs (notarization not required)
* [ ] Desktop integration tested (icons, menu entries, file associations if any)
* [ ] Feature flags properly set (disable updater for distro packages, enable for standalone builds)

---

## 📚 Additional Resources

* 📘 [Debian Policy Manual](https://www.debian.org/doc/debian-policy/)
* 📗 [RPM Packaging Guide](https://rpm-packaging-guide.github.io/)
* 📕 [Arch Package Guidelines](https://wiki.archlinux.org/title/Arch_package_guidelines)
* 📙 [Flatpak Documentation](https://docs.flatpak.org/)
* 🪟 [Windows Installer Documentation](https://learn.microsoft.com/en-us/windows/win32/msi/windows-installer-portal)
* 🍎 [Apple Developer Notarization](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)

