## 🐧 Troubleshooting on Linux

This page provides solutions to common issues you may encounter when running **RClone Manager** on Linux — including startup problems, missing permissions, and mount errors.

---

### 🧩 Issue 1: App Fails to Start or Freezes on Wayland (e.g., Hyprland, GNOME, Sway)

This is the most frequently reported issue on modern Linux environments.

#### 🧠 Symptoms

You may experience one of the following:

* **Crash at launch**, showing:

  ```
  Failed to create GBM buffer of size 949x1023: Invalid argument
  ```
* **Blank / transparent / black window** that never loads (often when forcing X11 with `GDK_BACKEND=x11`)

#### ⚙️ Cause

RClone Manager uses **Tauri**, which relies on **`webkit2gtk`** for its rendering engine.
Some versions of `webkit2gtk` have **compatibility issues with Wayland compositors** such as **Hyprland**, **Sway**, and **GNOME Wayland**, causing GPU compositing crashes or hangs.

#### 🧯 Solution

Disable compositing in `webkit2gtk` using this environment variable:

##### ✅ Workaround 1: Primary Fix

```bash
WEBKIT_DISABLE_COMPOSITING_MODE=1 rclone-manager
```

##### 🪄 Workaround 2: Fallback (Force XWayland)

If the above fails, try running through XWayland:

```bash
WEBKIT_DISABLE_COMPOSITING_MODE=1 GDK_BACKEND=x11 rclone-manager
```

#### 💾 Make the Fix Permanent

To avoid typing this each time:

1. Locate your `.desktop` file:

   * `/usr/share/applications/RClone\ Manager.desktop`
   * `~/.local/share/applications/RClone\ Manager.desktop`
2. Edit it with a text editor.
3. Modify the **Exec** line:

   ```
   Exec=env WEBKIT_DISABLE_COMPOSITING_MODE=1 rclone-manager
   ```
4. Save and relaunch the app from your menu.
