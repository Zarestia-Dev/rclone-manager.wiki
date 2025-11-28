# Installation Overview

RClone Manager is a cross-platform application designed to work seamlessly on Windows, Linux, and macOS. 

Select your operating system below for detailed installation instructions:

* **[Installation Windows](Installation-Windows)**
* **[Installation Linux](Installation-Linux)**
* **[Installation macOS](Installation-macOS)**

## Fast download
You can always find the latest binaries for all platforms on our **[GitHub Releases Page](https://github.com/Zarestia-Dev/rclone-manager/releases)**.

## System Requirements

### 1. Rclone Binary (Core)
The application acts as a GUI for **[Rclone](https://rclone.org/)**.
* **Automatic:** The app acts as a setup wizard and will download/configure Rclone for you on the first run.
* **Manual:** If you already have Rclone installed, you can point the manager to your existing binary in the Settings.

### 2. Mounting Drivers (Required for Mount features)
To mount your cloud storage as a local disk drive, you must have the filesystem driver installed for your OS.

| Platform | Requirement | Official Source |
| :--- | :--- | :--- |
| **Windows** | **WinFsp** | [winfsp.dev](https://winfsp.dev/rel/) |
| **macOS** | **macFUSE** | [osxfuse.github.io](https://osxfuse.github.io/) |
| **Linux** | **fuse3** | Usually pre-installed |

> **Note:** If these drivers are missing, RClone Manager will detect it and prompt you to install them, but you can install them manually via the links above if you prefer.