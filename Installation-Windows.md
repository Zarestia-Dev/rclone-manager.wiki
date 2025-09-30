# Installation: Windows

Welcome to the Windows installation guide for **RClone Manager**!

RClone Manager is an open-source tool providing a GUI for [rclone](https://rclone.org/) on Windows, macOS, and Linux.

---

## 📥 Step-by-Step Installation

### 1. Download the Latest Release

- Visit the [RClone Manager Releases page](https://github.com/RClone-Manager/rclone-manager/releases).
- Download the `.exe` installer or `.msi` Microsoft Installer for Windows.

### 2. Install the App

- If you downloaded the installer, double-click it and follow the prompts.

### 3. First Launch

- Double-click **RClone Manager.exe** to open the app.
- If you see a Windows SmartScreen warning, click **More info** and then **Run anyway**.  
  _This is common for new and unsigned open-source applications._

---

## 1️⃣ Terminal Window Flash on Windows

**You may notice a brief terminal window flash:**
- When starting RClone Manager, or
- When running certain Rclone operations (e.g., mounting remotes, OAuth authentication).

### Why Does This Happen?

This is not a bug in RClone Manager!  
It’s a side effect of how the official rclone binary is compiled:

> ⚙️ The rclone binary is compiled as a console application (using Go).  
> On Windows, console applications always open a terminal window—even when launched from a GUI app.

### ✅ What This Means

- This behavior is **harmless** and does **not** affect functionality.
- It’s a technical side effect, not something we directly control.

## 🛠 Troubleshooting

- See [Troubleshooting: Windows](Troubleshooting-Windows) for additional help.

## 💡 Community & Support

- Download only from our [official releases page](https://github.com/RClone-Manager/rclone-manager/releases) to stay safe.
- If you have feedback or want to help, visit our [GitHub project](https://github.com/RClone-Manager/rclone-manager).

---

Thank you for supporting open-source projects like RClone Manager!