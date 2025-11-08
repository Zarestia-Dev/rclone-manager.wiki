## 🐧 Troubleshooting on Linux

This page provides solutions to common issues you may encounter when running **RClone Manager** on Linux — including startup problems, missing permissions, and mount errors.

---

### 🧩 Issue 1: App Fails to Start or Freezes (WebKitGTK Compositing Bug)

This is one of the most frequently reported issues on Linux systems using **WebKitGTK**, which **RClone Manager** depends on through **Tauri**.

#### 🧠 Symptoms

You may experience one of the following:

* **Crash at launch**, showing an error like:

  ```
  Failed to create GBM buffer of size 949x1023: Invalid argument
  ```
* **Blank**, **transparent**, or **frozen** window at startup.
* The app hangs indefinitely with no visible UI.

#### ⚙️ Cause

This problem originates from a **bug in WebKitGTK’s hardware-accelerated compositing mode** (the part responsible for GPU-based rendering).

While the issue is **most common on Wayland compositors** (like Hyprland, GNOME, and Sway), it can also appear under **X11** depending on driver and GPU configurations.

It’s important to note that **Wayland itself is not the cause** — the crash happens because WebKitGTK fails to create GPU buffers correctly under certain setups.

---

### 🧯 Solution

You can disable GPU compositing in WebKitGTK to prevent these crashes.

#### ✅ Workaround 1: Disable Compositing (Recommended)

```bash
WEBKIT_DISABLE_COMPOSITING_MODE=1 rclone-manager
```

#### 🪄 Workaround 2: Run Through XWayland (Optional)

If you still encounter issues, try forcing XWayland:

```bash
WEBKIT_DISABLE_COMPOSITING_MODE=1 GDK_BACKEND=x11 rclone-manager
```

---

### 💾 Make the Fix Permanent

To avoid typing this each time, you can make the change permanent.

#### 🖥️ System / AppImage / Native Installation

1. Locate your `.desktop` file:

   * `/usr/share/applications/RClone Manager.desktop`
   * `~/.local/share/applications/RClone Manager.desktop`
2. Open it in a text editor.
3. Modify the **Exec** line:

   ```
   Exec=env WEBKIT_DISABLE_COMPOSITING_MODE=1 rclone-manager
   ```
4. Save and relaunch the app from your application menu.

---

#### 📦 Flatpak Installation

If you installed **RClone Manager** via Flatpak, follow these steps:

##### 1️⃣ To Test the Fix (Temporary)

Try launching the app with this command:

```bash
flatpak run --env=WEBKIT_DISABLE_COMPOSITING_MODE=1 io.github.zarestia_dev.rclone-manager
```

If the app starts correctly, proceed to make the fix permanent.

##### 2️⃣ To Make the Fix Permanent

Run the following command once:

```bash
flatpak override --user --env=WEBKIT_DISABLE_COMPOSITING_MODE=1 io.github.zarestia_dev.rclone-manager
```

After that, you can launch **RClone Manager** normally from your menu — the fix will stay active automatically.

