# 🔨 Building Rclone Manager

> **Quick Start:** Want to build the app? Jump to [Build Commands](#-build-commands)

This guide will help you build Rclone Manager from source for development or creating custom packages.

---

## 📋 Prerequisites

Before you begin, make sure you have these installed:

### Required Tools

- **[Node.js](https://nodejs.org/)** v18 or later
- **[Rust](https://www.rust-lang.org/tools/install)** (latest stable)
- **[Cargo](https://doc.rust-lang.org/cargo/)** (included with Rust)
- **npm** or **pnpm** (package manager)

### Platform-Specific Dependencies

Different platforms require different build tools:

#### 🐧 Linux

```bash
# Debian/Ubuntu
sudo apt install libwebkit2gtk-4.1-dev \
  build-essential \
  curl \
  wget \
  file \
  libssl-dev \
  libgtk-3-dev \
  libayatana-appindicator3-dev \
  librsvg2-dev

# Fedora
sudo dnf install webkit2gtk4.1-devel \
  openssl-devel \
  curl \
  wget \
  file \
  libappindicator-gtk3-devel \
  librsvg2-devel

# Arch Linux
sudo pacman -S webkit2gtk-4.1 \
  base-devel \
  curl \
  wget \
  file \
  openssl \
  appmenu-gtk-module \
  gtk3 \
  libappindicator-gtk3 \
  librsvg
```

#### 🪟 Windows

- **[Microsoft Visual Studio](https://visualstudio.microsoft.com/)** (C++ build tools)
- **[WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)** (usually pre-installed)

#### 🍎 macOS

- **Xcode Command Line Tools**: `xcode-select --install`

📖 **Detailed instructions:** [Tauri Prerequisites Guide](https://tauri.app/v2/guides/prerequisites/)

---

## 🎯 Feature Flags

Rclone Manager uses feature flags to customize builds for different distribution methods:

| Feature   | Description                        | When to Use                                                     |
| --------- | ---------------------------------- | --------------------------------------------------------------- |
| `updater` | Built-in auto-update functionality | ✅ Default standalone builds (Windows, macOS, Linux Appimages) |
| `deb`     | Debian/Ubuntu optimizations        | 📦 Building .deb packages                                       |
| `rpm`     | Fedora/RHEL optimizations          | 📦 Building .rpm packages                                       |
| `aur`     | Arch Linux optimizations           | 📦 Building for AUR                                             |
| `flatpak` | Flatpak sandbox compatibility      | 📦 Building Flatpak packages                                    |

### 💡 Why Feature Flags?

Distribution packages (deb, rpm, AUR, Flatpak) should **disable the updater** because:

- They use their own update mechanisms (apt, dnf, pacman, flatpak)
- Users expect updates through their package manager
- Prevents conflicts between manual and system updates

---

## 🚀 Build Commands

### Development Build

Start a development server with hot-reload:

```bash
# Clone the repository
git clone https://github.com/RClone-Manager/rclone-manager.git
cd rclone-manager

# Install dependencies
npm install

# Start development server
npm run tauri dev
```

> ⚠️ **Important:** Always use `npm run tauri dev`, not `ng serve`. The app requires Tauri's Rust backend.

### Production Builds

#### Standard Build (Standalone)

For direct downloads with auto-update enabled:

```bash
npm run tauri build
```

**Output:** `src-tauri/target/release/bundle/`

---

#### 📦 Linux Packages

##### Debian/Ubuntu (.deb)

```bash
npm run tauri build -- --bundles deb -- --no-default-features --features deb
```

**Output:** `src-tauri/target/release/bundle/deb/`

##### Fedora/RHEL (.rpm)

```bash
npm run tauri build -- --bundles rpm -- --no-default-features --features rpm
```

**Output:** `src-tauri/target/release/bundle/rpm/`

##### Arch Linux (AUR)

```bash
npm run tauri build -- --bundles deb -- --no-default-features --features aur
```

> 💡 The `PKGBUILD-git` file is pre-configured with this command.

##### Flatpak

```bash
npm run tauri build -- --bundles deb -- --no-default-features --features flatpak
```

##### AppImage

```bash
# With updater
npm run tauri build -- --bundles appimage

# Without updater (distribution)
npm run tauri build -- --bundles appimage -- --no-default-features
```

---

#### 🪟 Windows Packages

```bash
# MSI Installer
npm run tauri build -- --bundles msi

# NSIS Installer
npm run tauri build -- --bundles nsis
```

---

#### 🍎 macOS Packages

```bash
# DMG
npm run tauri build -- --bundles dmg

# App Bundle
npm run tauri build -- --bundles app
```

---

## 🧪 Testing Builds

### Install Locally

#### Debian/Ubuntu

```bash
sudo dpkg -i src-tauri/target/release/bundle/deb/rclone-manager_*.deb
```

#### Fedora/RHEL

```bash
sudo rpm -i src-tauri/target/release/bundle/rpm/rclone-manager-*.rpm
```

#### Arch Linux

```bash
cd /path/to/cloned/repo
makepkg -si
```

#### Windows

Double-click the `.msi` or `.exe` installer

#### macOS

Open the `.dmg` and drag to Applications

---

## 🛠️ Advanced Usage

### Clean Build

If you encounter issues, try a clean build:

```bash
# Clean Rust artifacts
cargo clean

# Clean node_modules (optional)
rm -rf node_modules
npm install

# Rebuild
npm run tauri build
```

### Build Specific Target

```bash
# Build for specific architecture
npm run tauri build -- --target x86_64-unknown-linux-gnu
```

### Debug vs Release

```bash
# Development (debug) build
npm run tauri dev

# Production (release) build
npm run tauri build
```

---

## 📝 Using Feature Flags in Code

You can use conditional compilation in your Rust code:

```rust
// Configuration paths based on distribution
#[cfg(feature = "flatpak")]
const CONFIG_DIR: &str = "/app/config";

#[cfg(feature = "deb")]
const CONFIG_DIR: &str = "/etc/rclone-manager";

// Updater feature
#[cfg(all(desktop, feature = "updater"))]
pub async fn check_updates() {
    // Update checking logic
}

#[cfg(not(feature = "updater"))]
pub async fn check_updates() {
    // No-op for distribution packages
    println!("Updates managed by package manager");
}
```

---

## ❓ Troubleshooting

### Build Fails with "command not found"

**Solution:** Ensure all prerequisites are installed. Run:

```bash
# Check installations
node --version
npm --version
cargo --version
rustc --version
```

### WebKit/GTK Errors (Linux)

**Solution:** Install development libraries:

```bash
# Debian/Ubuntu
sudo apt install libwebkit2gtk-4.1-dev libgtk-3-dev
```

### Permission Denied Errors

**Solution:** Check that you have write access to the project directory and `src-tauri/target/`

### Feature Flag Not Recognized

**Solution:**

1. Verify it's defined in `src-tauri/Cargo.toml` under `[features]`
2. Try a clean build: `cargo clean && npm run tauri build`

---

## 🔗 Additional Resources

- 📚 [Tauri Documentation](https://tauri.app/v2/)
- 🦀 [Rust Book](https://doc.rust-lang.org/book/)
- 🅰️ [Angular Documentation](https://angular.dev/)
- 💬 [Get Help in Discussions](https://github.com/RClone-Manager/rclone-manager/discussions)

---

## 📦 Next Steps

- 🎨 **For Contributors:** Check out [CONTRIBUTING.md](../CONTRIBUTING.md) (coming soon)
- 📤 **For Packagers:** See [PACKAGING.md](PACKAGING.md) for distribution-specific guides
- 🐛 **Found a Bug?** [Report it here](https://github.com/RClone-Manager/rclone-manager/issues)

---

<p align="center">
  <sub>Built with ❤️ using Tauri + Angular + Rust</sub>
</p>
