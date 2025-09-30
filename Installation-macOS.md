Welcome to the macOS installation guide for **RClone Manager** 🎉

RClone Manager is an **open-source GUI for RClone**, developed and maintained by the community.
Since it’s not distributed through the Mac App Store or notarized by Apple, you may see security warnings during installation.
This is **normal** for hobby/community projects—we’d rather spend time improving the app than paying Apple $99/year for a certificate!

---

## 🚀 Method 1 – Direct Download (Recommended for most users)

### 1. Download the Latest Release

* Go to the [[RClone Manager Releases page](https://github.com/RClone-Manager/rclone-manager/releases)](https://github.com/RClone-Manager/rclone-manager/releases).
* Download the `.dmg` or `.zip` file for macOS.

### 2. Move the App to Applications

* Open the downloaded file.
* Drag **RClone Manager.app** into your **Applications** folder.

### 3. Open the App (and Bypass Security Warnings)

When you open the app for the first time, you may see:

> "**RClone Manager.app** can't be opened because it is from an unidentified developer."
> or
> "**RClone Manager.app** is damaged and can’t be opened."

**Why does this happen?**
Because the app isn’t “notarized” by Apple. It does **not** mean the app is unsafe.

#### ✅ How to run it anyway

**Option A: Right-click → Open**

1. Go to **Applications**.
2. Right-click **RClone Manager.app** → **Open**.
3. Click **Open** in the dialog.

**Option B: Remove quarantine flag (power users)**

```sh
xattr -rd com.apple.quarantine "/Applications/RClone Manager.app"
```

---

## 🍺 Method 2 – Install via [Homebrew](https://brew.sh/) (Advanced users)

If you use [Homebrew](https://brew.sh/), you can install RClone Manager with our official tap:

```sh
brew tap RClone-Manager/homebrew-rclone-manager
brew install --cask rclone-manager
```

Updating later is easy:

```sh
brew update
brew upgrade --cask rclone-manager
```

⚠️ You will still see the same macOS security warnings (see above).
Follow the same **Right-click → Open** or `xattr` steps to allow the app.

---

## 🔒 (Optional) Verify Your Download

We publish **SHA256 checksums** for all releases.
To verify:

```sh
shasum -a 256 RClone.Manager_x64.dmg
```

Compare the output with the checksum on the [[releases page](https://github.com/RClone-Manager/rclone-manager/releases)](https://github.com/RClone-Manager/rclone-manager/releases).

---

## 💡 Community & Trust

* RClone Manager is **open-source**—you can [[review the code](https://github.com/RClone-Manager/rclone-manager)](https://github.com/RClone-Manager/rclone-manager).
* If you downloaded from our [[official releases](https://github.com/RClone-Manager/rclone-manager/releases)](https://github.com/RClone-Manager/rclone-manager/releases), you’re safe.
* Want to see the app notarized in the future? Consider contributing or [[supporting the project](https://github.com/RClone-Manager/rclone-manager)](https://github.com/RClone-Manager/rclone-manager).

---

## 🛠 Troubleshooting

* See [Troubleshooting: macOS](Troubleshooting-macOS) for more help.
* Or [[open an issue](https://github.com/RClone-Manager/rclone-manager/issues)](https://github.com/RClone-Manager/rclone-manager/issues) if you get stuck.