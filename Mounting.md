# Mounting Remotes (The Illusion of Local Storage)

Mounting is the art of tricking your operating system into believing that your remote cloud storage is a physical hard drive plugged directly into your machine. It is highly convenient, occasionally temperamental, and absolutely essential for a seamless workflow.

This guide will instruct you on how to attach, configure, and safely detach your remotes using RClone Manager.

## ⚠️ Prerequisites: The Reality of Operating Systems

Before you attempt to mount anything, you must understand that your operating system is not magic. It requires drivers to understand virtual file systems. If you skip this step, RClone Manager will fail, and it will be your fault.

* **Windows:** You must install [WinFsp](https://winfsp.dev/). Without it, Windows will simply stare blankly at your mount request.
* **macOS:** You must install [macFUSE](https://osxfuse.github.io/).
* **Linux:** You need `fuse` or `fuse3` installed (e.g., `sudo apt install fuse3` or `sudo pacman -S fuse3`). Fortunately, this generally comes preinstalled on civilized distributions.

---

## 1. Configuring a Mount During Setup (Quick Remote Modal)

If you are adding a new remote via the **Quick Remote Modal**, you can establish its basic mount settings before the remote even finishes creating. Efficiency is key.

<p align="center">
<img height="500" alt="Quick Mount Config" src="https://github.com/user-attachments/assets/a8a4aac4-6dd3-4a78-80de-bd00eedb2e31" />
</p>

### 1.1 Enable Auto-Mount on Startup

RClone Manager can launch itself upon OS login (note: this master switch must first be enabled in your Global Preferences; default is disabled).

If you enable the **"Auto-Mount on Startup"** toggle for a specific remote, the application will attempt to mount it every time the app launches.
*Boundary Warning:* The app will only try *once* per startup. If Rclone encounters an error (like a dropped internet connection), it will not continuously bash its head against the wall trying to reconnect. You will have to trigger the mount manually once your network returns.

### 1.2 Source and Destination Paths

These paths dictate exactly what is being mounted and where it is going.

* **Source Path (The Cloud):** This is the path *inside* your remote. You don't have to mount the entire drive. If you only want your homework folder, you can specify `HomeWorks` (which translates to `YourRemote:HomeWorks`). Because the remote hasn't been fully created yet in this modal, you cannot browse for this path automatically. A small warning badge is there to remind you of this limitation.
* **Destination Path (Your Local Machine):** This is where the remote will manifest on your computer. You can type the path manually, or click the **Purple Folder Icon** to open your native file selector (or RClone Manager's built-in Nautilus browser if you are running in Headless Mode).

> [!NOTE]
> **A Windows Quirk:** On Windows, FUSE explicitly requires the destination folder to *not exist* prior to mounting. If you manually select an existing, empty folder as your destination, RClone Manager will quietly and politely delete that folder for you before executing the mount to satisfy Windows.

### 1.3 Immediate Execution

During the initial remote creation, if you have enabled auto-mount, RClone Manager will not wait for a system reboot to test it. The absolute millisecond the remote is successfully authenticated and created, the app will automatically trigger the mount operation.