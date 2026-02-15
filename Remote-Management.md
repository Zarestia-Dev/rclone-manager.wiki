# Creating a New Remote

Adding a new remote is the mandatory first step toward digital enlightenment—or at least managing your cloud storage with **Rclone Manager**. This guide will walk you through tethering your preferred cloud provider (Google Drive, Dropbox, S3, etc.) to the application.

## 1. Initiating the Process

<p align="center">
<img height="500" alt="New Remote UI" src="https://github.com/user-attachments/assets/8bb35a82-1a14-4e12-bc65-ce4ca6e4f41c" />
</p>

To begin, navigate to the **Remotes** section from the main dashboard.

* Look for the **"+" (Add)** button in the top left corner.
* If you haven't added any remotes yet (how lonely), you will see two prominent buttons in the center of the UI.
* You have two paths to choose from: **"Add Quick Remote"** or **"Add Detailed Remote."** Both will open the Remote Creation Wizard (or "The Modal," as I like to call it).

## 2. The Quick Remote Modal

<p align="center">
<img height="500" alt="Quick Remote Modal" src="https://github.com/user-attachments/assets/0b5c5cf5-a153-4733-8a2f-d1aa07f3bf95" />
</p>

As the name implies, the Quick Remote modal is for those who value their time. This option is designed for providers that support browser-based authentication, such as Google Drive, Dropbox, or OneDrive.

Simply search for your provider in the **"Remote type"** dropdown. The app will assign a default name to your remote, but feel free to rename it if "drive-1" doesn't satisfy your creative urges.

> **Note:** For more complex setups like OneDrive and iCloud Drive, you might need "Interactive Configuration." We shall discuss that later in **Section 4**.

## 2.1 Configuring Remote Specs

<p align="center">
<img height="500" alt="Remote Specs" src="https://github.com/user-attachments/assets/5c494ed7-9ad0-478e-b8d4-31d8bec13f96" />
</p>

This is where things get interesting. Even in the "Quick" mode, you can pre-configure your sync operations (**Sync, Bisync, Move, or Copy**) and **Mount** settings.

### 2.1.1 Auto-Operations on Startup

<p align="center">
<img height="96" alt="Startup Option 1" src="https://github.com/user-attachments/assets/2b382a7a-b176-4bce-aab3-9dd7251c35f0" />


<img width="637" height="96" alt="Startup Option 2" src="https://github.com/user-attachments/assets/3ab8eb95-1e7b-4134-857e-1c274594cbc6" />
</p>

Rclone Manager supports OS startup (or session start for the Linux enthusiasts). This means you can instruct a remote to automatically mount or begin a sync the moment the app launches. You can queue up multiple operations across multiple remotes.

*Warning:* If Rclone returns an error, the app will not try a second time. It has boundaries, after all.

### 2.1.2 The Scheduler (For the Efficiently Lazy)

Why do manually what a machine can do for you? If you need a sync at 12 PM but suspect you’ll be busy (or napping), use the **Scheduler**.

Forget Windows Task Scheduler or Cron tabs; we've built the interface specifically for you:

<p align="center">
<img height="500" alt="Scheduler Table" src="https://github.com/user-attachments/assets/a2855915-f9f2-45fe-a398-46aa5f5cace8" />
</p>

You can select specific times using our **Scheduler Table**. If you consider yourself a "Power User," we even have an Advanced Table for your Cron-style expressions:

<p align="center">
<img height="500" alt="Advanced Scheduler" src="https://github.com/user-attachments/assets/33c0b6b2-c83c-4b44-8b31-fd75e282ee9c" />
</p>

*Note:* Schedulers are strictly for **Sync jobs**, not Mounts or Serves. Also, the manager is smart, if a job is already running, it will skip the next scheduled trigger to avoid a digital traffic jam.

### 2.1.3 Source and Destination Paths

<p align="center">
<img height="200" alt="Path Selection" src="https://github.com/user-attachments/assets/5764e3a9-77d5-484b-8e32-e5c6cbef5cf5" />
</p>

We need to tell the data where to go.

* **Source Path:** This is the location *inside* your remote. (Since the remote isn't fully added yet, we can't list these paths just yet, hence the warning badge).
* **Destination Path:** Click those colorful folder icons to open your local file browser and pick a landing spot.

**Pro-Tip:** In Sync operations, you can actually sync from **Remote to Remote or Remote to Local or Local to Remote**. Click the colored path box, and a dropdown will appear showing your other active remotes.

<p align="center">
<img height="200" alt="Remote to Remote" src="https://github.com/user-attachments/assets/d5b16032-efcd-4fec-b6d0-02e5d9398a97" />
</p>

## 2.1.4 Finalizing the Remote

<p align="center">
<img height="500" alt="Final Config" src="https://github.com/user-attachments/assets/40a5a542-5261-4a41-b279-2c9fea791c27" />
</p>

Once your configuration looks beautiful, press the **"Create Remote +"** button. For providers like Google Drive, an OAuth sequence will begin.

<p align="center">
<img height="500" alt="OAuth Sequence" src="https://github.com/user-attachments/assets/71d27941-e868-44d4-80ad-aa9a1bbedfd5" />
</p>

Rclone Manager handles this in a separate process. If you hit "Cancel," your other running operations will remain completely undisturbed. Your default browser will open a login page; once you authorize it, the modal will close, and your new remote will manifest in the list.

<p align="center">
<img height="500" alt="Success UI" src="https://github.com/user-attachments/assets/09d2ec04-239c-4083-a63c-a6522440d409" />
</p>

**Congratulations!** You've added your first remote. It’s mounted, it’s configured, and it’s ready to obey your commands.

---

## 3. The Detailed Remote Add Modal

So, you’ve mastered the Quick Remote. How efficient of you. But perhaps you crave more control. Perhaps you want to dive into the deep end of the **Advanced Remote Configuration**. The Detailed Remote modal contains every single remote type supported by `Rclone` (and there are many). It also allows you to micromanage every detail of that connection.

Access the modal via the **"+"** icon in the top left, and select **"Detailed Remote"**.

<p align="center">
<img height="500" alt="Detailed UI" src="https://github.com/user-attachments/assets/1eea1a40-9787-4037-becb-70467a93ac1c" />
</p>

For this experiment, let's add a **Mega** remote:

<p align="center">
<img height="500" alt="Mega Selection" src="https://github.com/user-attachments/assets/8b73a048-fc4d-4a74-897f-5155b019b061" />
</p>

Unlike Google Drive, Mega does not believe in the luxury of "OAuth" or opening browsers for you. You must configure it manually.

By default, I have hidden the most terrifying advanced configuration fields to prevent unnecessary confusion. However, if you choose to enable them, I have organized them into a pleasing blue-background section that even counts the fields for you. Why did I add a counter? Let’s just call it "data appreciation."

<p align="center">
<img height="500" alt="Advanced Fields" src="https://github.com/user-attachments/assets/18a2ebad-e74a-4ff2-90d3-5dac7deb7b85" />
</p>

> [!IMPORTANT]
> **A Note on Security:** If "Restrict Values" is enabled in your settings (and it is, by default), you cannot copy, paste, or cut password inputs. You also cannot see them. This is for your own protection. I strongly recommend leaving this enabled, especially if you are operating in a headless environment.

**Navigation Tip:** Use the icon bar at the top to skip between different configuration categories. Efficiency is key.

### 3.1 Mount Configuration

<p align="center">
<img height="500" alt="Mount Config" src="https://github.com/user-attachments/assets/172f4bc6-da2d-4a7d-ad9f-e1399162bd6e" />
</p>

This section may look similar to the Quick modal, but it contains several professional upgrades.

#### Profile Management

<p align="center">
<img height="200" alt="Profile Management" src="https://github.com/user-attachments/assets/63c3da8d-d6fe-416f-b603-69773e183c2d" />
</p>

You can now create multiple **Profiles**. This allows you to mount the same remote in different locations with different parameters, or wire up specific VFS, Filter, and Backend profiles. It’s your storage; use it how you see fit.

#### Mount Types

The available mount types will vary depending on your Operating System and installed FUSE drivers. On my Arch Linux system, it looks like this:

<p align="center">
<img height="200" alt="Mount Types" src="https://github.com/user-attachments/assets/1403f597-7280-41c9-8f94-6b1d0e69b9a3" />
</p>

If you aren't sure which one to pick, leave it empty. Rclone will make an educated guess for you. If you are feeling studious, you can consult the [Rclone Mount Wiki](https://rclone.org/commands/rclone_mount/) to see which one suits your needs.

#### Mount Options

I have taken the liberty of organizing the vast list of [Rclone Mount Options](https://rclone.org/commands/rclone_mount/#options) into a user-friendly interface.

<p align="center">
<img height="500" alt="Mount Options List" src="https://github.com/user-attachments/assets/a6c60bc6-15e7-428c-bc92-99293c242c83" />
</p>

No need to type out complex strings or boolean values manually. You will notice an **orange button** next to each field; this is your "Reset to Default" button. Feel free to experiment, you can always undo your mistakes with a single click.

*Technical Footnote:* You might see the orange "Edited" button on an input you haven't touched yet. This occurs because RClone Manager fetches these values via the Rclone Remote Control (RC) as JSON. Occasionally, the value returned (e.g., `true`) doesn't perfectly match the default placeholder (e.g., `null`). Rest assured, this is a cosmetic discrepancy and will not affect your configuration.