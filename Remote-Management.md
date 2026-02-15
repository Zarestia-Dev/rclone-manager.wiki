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

## 2.1 Finalizing the Remote

<p align="center">
<img height="500" alt="Final Config" src="https://github.com/user-attachments/assets/40a5a542-5261-4a41-b279-2c9fea791c27" />
</p>

Once your identification details are set, press the **"Create Remote +"** button. For providers like Google Drive, an OAuth sequence will begin.

<p align="center">
<img height="500" alt="OAuth Sequence" src="https://github.com/user-attachments/assets/71d27941-e868-44d4-80ad-aa9a1bbedfd5" />
</p>

Rclone Manager handles this in a separate process. If you hit "Cancel," your other running operations will remain completely undisturbed. Your default browser will open a login page; once you authorize it, the modal will close, and your new remote will manifest in the list.

<p align="center">
<img height="500" alt="Success UI" src="https://github.com/user-attachments/assets/09d2ec04-239c-4083-a63c-a6522440d409" />
</p>

**Congratulations!** You've added your first remote. It is now registered and ready for you to configure its specific jobs.

---

## 3. The Detailed Remote Add Modal

So, you’ve mastered the Quick Remote. How efficient of you. But perhaps you crave more control. The Detailed Remote modal contains every single remote type supported by `Rclone`. It also allows you to micromanage every secret detail of that connection.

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

**Navigation Tip:** Use the icon bar at the top to skip between the different configuration categories like Mount, Sync, and Advanced settings. Efficiency is key.