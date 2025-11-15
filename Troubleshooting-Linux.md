# 🐧 Troubleshooting on Linux

This page provides solutions to common issues you may encounter when running **RClone Manager** on Linux.

**Quick Links:**
* [Issue 1: Appimage/Flatpak starting only in the top bar (WebKitGTK Bug)](https://github.com/Zarestia-Dev/rclone-manager/issues/13)

---

## 🧩 Issue 1: App Fails to Start or Freezes (WebKitGTK Compositing Bug)

This is one of the most frequently reported issues on Linux systems using **WebKitGTK**, which **RClone Manager** depends on through **Tauri**.

### 🧠 Symptoms

* **Crash at launch** with error: `Failed to create GBM buffer of size 949x1023: Invalid argument`
* **Blank**, **transparent**, or **frozen** window at startup
* The app hangs indefinitely with no visible UI

### ⚙️ Cause

This problem originates from a **bug in WebKitGTK's hardware-accelerated compositing mode**. While most common on **Wayland compositors** (Hyprland, GNOME, Sway), it can also appear under **X11** depending on driver and GPU configurations.

**Note:** Wayland itself is not the cause — the crash happens because WebKitGTK fails to create GPU buffers correctly under certain setups.

---

### 🧯 Solution: Disable GPU Compositing

#### Quick Fix (Temporary)

```bash
WEBKIT_DISABLE_COMPOSITING_MODE=1 rclone-manager
```

**If that doesn't work**, try forcing XWayland:

```bash
WEBKIT_DISABLE_COMPOSITING_MODE=1 GDK_BACKEND=x11 rclone-manager
```

---

### 💾 Making the Fix Permanent

Choose the method that matches your installation:

#### 🖥️ For System / AppImage / Native Installation

1. Locate your `.desktop` file at one of these locations:
   * `/usr/share/applications/RClone Manager.desktop`
   * `~/.local/share/applications/RClone Manager.desktop`

2. Open it in a text editor

3. Modify the **Exec** line to:
   ```
   Exec=env WEBKIT_DISABLE_COMPOSITING_MODE=1 rclone-manager
   ```

4. Save and relaunch from your application menu

#### 📦 For Flatpak Installation

**Step 1 - Test first (temporary):**
```bash
flatpak run --env=WEBKIT_DISABLE_COMPOSITING_MODE=1 io.github.zarestia_dev.rclone-manager
```

**Step 2 - If it works, make it permanent:**
```bash
flatpak override --user --env=WEBKIT_DISABLE_COMPOSITING_MODE=1 io.github.zarestia_dev.rclone-manager
```

The app will now launch normally from your menu with the fix applied automatically.

---

## 🔐 Issue 2: Permission Errors (Flatpak Security)

Flatpak applications run in a sandboxed environment for security. **RClone Manager works fine without extra permissions**, but certain features require limited access.

### 🧾 Permission Reference

| Permission | What It Does | When You Need It |
|------------|--------------|------------------|
| `org.freedesktop.Flatpak` | Enables communication with host system | Required for mount operations |
| `~/.config/autostart:create` | Allows creating autostart entries | Required for "Start on login" |
| `home` | Access to all user files | Optional, broader access |

---

### ⚙️ Granting Permissions

**Choose your preferred method:**

---

#### 🖥️ Method A: Using Flatseal (GUI - Easier)

**1. Install Flatseal:**
```bash
flatpak install flathub com.github.tchx84.Flatseal
```

**2. Configure permissions:**
* Open **Flatseal** → Select **RClone Manager**

**For mount operations:**
* Go to **Session Bus** → **Talk**
* Add: `org.freedesktop.Flatpak`

**For startup on login:**
* Go to **Filesystem**
* Add: `~/.config/autostart:create`

**3. Restart RClone Manager**

---

#### 💻 Method B: Command Line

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

**For broader file access (not recommended unless needed):**
```bash
flatpak override --user io.github.zarestia_dev.rclone-manager \
  --filesystem=home
```

> **📝 Security Note:** `--filesystem=home` grants full access to your user files. Use `~/.config/autostart:create` when possible for minimal permissions.

---

### 🔍 Verify Your Permissions

Check which permissions are currently granted:

```bash
flatpak override --user --show io.github.zarestia_dev.rclone-manager
```

Look for:
* `org.freedesktop.Flatpak` under `[Session Bus Policy]`
* `~/.config/autostart:create` or `home` under `[Context]`

---

## 📚 Need More Help?

If issues persist:
* Check [[GitHub Issues](https://github.com/zarestia-dev/rclone-manager/issues)](https://github.com/zarestia-dev/rclone-manager/issues)
* Report bugs with: distribution, desktop environment, GPU info
* Join community discussions