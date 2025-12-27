# Configuration (Not Correct/ Not Finished)

Welcome to the RClone Manager configuration guide. This page covers the common configuration options and workflows shared across both Desktop and Headless versions of RClone Manager.

## Quick Start

Choose your version:

- **[Headless Configuration](Headless-Configuration)** - For NAS, VPS, and server environments (web-based access)

> **Note**: Both versions share ~99% feature parity. The main difference is that Headless runs as a web server accessible via browser, while Desktop runs as a native application.

## Understanding RClone Manager

RClone Manager is a modern graphical interface for Rclone that simplifies:

- Managing multiple cloud storage remotes
- Mounting remotes as local drives
- Running sync, copy, and bisync operations
- Scheduling automated tasks
- Monitoring transfer progress in real-time

## Core Configuration Concepts

### Remotes

A **remote** is a configured connection to a cloud storage provider or location. Each remote has:

- **Name**: Unique identifier (e.g., `gdrive`, `dropbox-personal`)
- **Type**: Provider type (Google Drive, S3, OneDrive, etc.)
- **Credentials**: Authentication details (OAuth tokens, API keys, passwords)
- **Settings**: Provider-specific configuration options

### Backend Flags

Backend flags control how Rclone interacts with storage providers:

- **Global Backend Flags**: Apply to all remotes by default
- **Per-Remote Flags**: Override global settings for specific remotes
- **Examples**: Upload chunk size, concurrent transfers, timeout values

### VFS (Virtual File System)

VFS settings control how mounted remotes behave:

- **Cache Mode**: Controls file caching strategy
  - `off`: No caching (direct reads/writes)
  - `minimal`: Cache file structure only
  - `writes`: Cache writes, direct reads
  - `full`: Cache everything for best performance
- **Cache Location**: Where cached files are stored
- **Cache Size**: Maximum cache disk usage
- **Refresh Interval**: How often to check for remote changes

## Configuration Workflows

### Adding a Remote

There are two methods to add remotes in RClone Manager:

#### 1. Quick Add (Simple)

For standard configurations:

1. Click **"Add Remote"** or **"Quick Add Remote"**
2. Enter remote name and select provider type
3. Fill in required credentials (API keys, username/password)
4. Save and test connection

Supported for most common providers like S3, SFTP, WebDAV, etc.

#### 2. Interactive Mode (Advanced)

For complex providers requiring OAuth or multi-step authentication:

1. Click **"Add Remote"** and toggle **"Interactive Mode"**
2. Follow the step-by-step wizard
3. Complete OAuth authentication in your browser
4. Configure advanced options as prompted
5. Finalize and save

**Use Interactive Mode for:**
- Google Drive, OneDrive, Dropbox
- iCloud Drive
- Box, pCloud
- Any provider requiring OAuth or device authorization

### Editing Remotes

1. Select the remote from the list
2. Click the edit icon or right-click → Edit
3. Modify settings (credentials, flags, filters)
4. Save changes

> **Note**: Some changes may require unmounting and remounting the remote.

### Cloning Remotes

Create a copy of an existing remote configuration:

1. Right-click on the remote → Clone
2. Enter a new name
3. Modify settings if needed
4. Save the clone

Useful for creating multiple remotes with similar settings (e.g., different Google Drive accounts).

### Deleting Remotes

1. Select the remote
2. Click delete icon or right-click → Delete
3. Confirm deletion

> **Warning**: This only removes the configuration from RClone Manager. Files in the cloud remain untouched.

## Global Backend Settings

Configure default behavior for all remotes through Settings → Backend Options.

### Common Global Settings

**Connection Settings:**
- Concurrent transfers: Number of simultaneous file transfers
- Checkers: Number of concurrent hash/size comparisons
- Retries: How many times to retry failed operations
- Low-level retries: Number of retries for low-level failures

**Performance Settings:**
- Buffer size: Memory buffer for transfers
- Streaming upload cutoff: When to switch from buffered to streaming uploads
- Timeout values: Connection and idle timeouts

**Mount Settings:**
- Default VFS cache mode
- Default cache location
- Poll interval: How often to check for changes
- Directory cache time: How long to cache directory listings

**Filtering:**
- Global file filters (include/exclude patterns)
- Default bandwidth limits
- Skip file patterns

### Exporting/Importing Settings

Save and share your global configuration:

1. Settings → Backend Options
2. Click **Export** to save settings to a file
3. Use **Import** to load settings from a file

Perfect for:
- Backing up your configuration
- Transferring settings between machines
- Sharing optimal settings with team members

## Per-Remote Configuration

Override global settings for individual remotes to fine-tune behavior.

### Accessing Per-Remote Settings

1. Select a remote
2. Click the settings icon or right-click → Configure
3. Navigate to Backend Flags or Mount Options tabs

### Common Per-Remote Overrides

**Upload/Download Behavior:**
- Different chunk sizes for different providers
- Provider-specific rate limits
- Custom retry logic

**Mount Options:**
- Custom VFS cache mode for specific use cases
- Different polling intervals
- Remote-specific filters

**Performance Tuning:**
- Higher concurrency for faster connections
- Larger buffers for streaming media
- Specific timeout adjustments

### Mount Filters

Apply Rclone filter rules to control which files appear when mounted:

```
# Include only specific file types
+ *.mp4
+ *.mkv
- *

# Exclude temporary files
- .DS_Store
- Thumbs.db
- *.tmp

# Include specific paths
+ /Important/**
- /**
```

Filters use Rclone's standard filter syntax. See [Rclone filtering documentation](https://rclone.org/filtering/) for details.

## Primary Actions

Set up quick-access actions for each remote (up to 3 per remote).

### Available Primary Actions

- **Mount**: Mount as local drive
- **Serve**: Expose via HTTP/WebDAV/FTP/SFTP/DLNA
- **Sync**: One-way synchronization
- **Copy**: Copy files without modifying source
- **Move**: Move files between locations
- **Bisync**: Two-way synchronization

### Setting Primary Actions

1. Right-click on remote → Configure
2. Go to Primary Actions tab
3. Select up to 3 actions
4. Configure default parameters for each action
5. Save

Primary actions appear as quick buttons on the remote card for one-click execution.

## Operations

### Mount

Mount a remote as a local drive or folder.

**Configuration:**
- Mount point: Where to mount (drive letter on Windows, path on Linux/macOS)
- VFS mode: Cache strategy
- Read-only: Prevent modifications
- Allow other users: Let other system users access the mount

**Best Practices:**
- Use `full` cache mode for media streaming
- Use `writes` cache mode for general file access
- Use `minimal` or `off` for large datasets where caching isn't beneficial

### Serve

Expose a remote through various protocols.

**Available Protocols:**
- **HTTP**: Simple web server
- **WebDAV**: Standard file protocol for web access
- **FTP**: File Transfer Protocol
- **SFTP**: Secure FTP over SSH
- **DLNA**: Media server for smart TVs and devices

**Configuration:**
- Listen address: IP and port to bind to
- Authentication: Username/password protection
- TLS/SSL: Encrypted connections

### Sync

One-way synchronization from source to destination.

**Behavior:**
- Makes destination identical to source
- Deletes files in destination not present in source
- Updates modified files

**Configuration:**
- Source: Path or remote
- Destination: Path or remote
- Dry run: Test without making changes
- Delete before: Delete files before transferring
- Filters: Include/exclude patterns

> **Warning**: Sync can delete files. Always test with `--dry-run` first.

### Copy

Copy files from source to destination without modifying source.

**Behavior:**
- Adds new files to destination
- Updates modified files
- Never deletes files in destination

**Configuration:**
- Source and destination paths
- Update: Only copy modified files
- Immutable: Never modify existing destination files
- Max age: Only copy files newer than specified age

### Move

Move files from source to destination, removing them from source.

**Behavior:**
- Transfers files to destination
- Deletes from source after successful transfer
- Can be used for organizing or migrating data

**Configuration:**
- Similar to copy, with source deletion
- Delete empty source directories option

### Bisync

Two-way synchronization with conflict detection.

**Behavior:**
- Synchronizes changes in both directions
- Detects and reports conflicts
- Maintains sync state between runs

**Configuration:**
- Path1 and Path2: Two locations to sync
- Resync: Force full resynchronization
- Conflict resolution strategy
- Filters: Include/exclude patterns

**Important:**
- First run requires `--resync` flag
- Always review conflicts before resolving
- Keep regular backups when using bisync

## Scheduling

Automate operations with the built-in scheduler using cron-like expressions.

### Cron Syntax

```
* * * * *
│ │ │ │ │
│ │ │ │ └─ Day of week (0-6, Sunday = 0)
│ │ │ └─── Month (1-12)
│ │ └───── Day of month (1-31)
│ └─────── Hour (0-23)
└───────── Minute (0-59)
```

### Common Schedule Examples

```bash
# Every day at 2 AM
0 2 * * *

# Every 6 hours
0 */6 * * *

# Monday through Friday at 9 AM
0 9 * * 1-5

# Every 15 minutes during business hours
*/15 9-17 * * 1-5

# First day of every month at midnight
0 0 1 * *

# Complex: Every 2 hours at :15 and :45, Mon & Fri, Jan and Nov
15,45 8-18/2 * 1,11 1,5
```

### Creating a Scheduled Task

1. Navigate to Scheduler
2. Click **"Add Schedule"**
3. Configure:
   - Name: Descriptive task name
   - Operation: Sync, copy, move, or bisync
   - Cron expression: When to run
   - Source and destination: Paths or remotes
   - Options: Operation-specific flags
4. Test the schedule
5. Save and enable

### Managing Schedules

- **Enable/Disable**: Toggle schedules on/off
- **Edit**: Modify schedule or parameters
- **Run Now**: Execute immediately regardless of schedule
- **View History**: Check past executions and results
- **Delete**: Remove schedule

## Job Monitoring

Track all running operations in real-time.

### Job Monitor Features

- **Live Progress**: Real-time transfer speed and percentage
- **ETA**: Estimated time to completion
- **Statistics**: Files transferred, bytes, errors
- **Multiple Jobs**: Monitor several operations simultaneously
- **History**: View completed job logs

### Job Controls

- **Pause/Resume**: Temporarily halt and continue transfers
- **Cancel**: Stop operation immediately
- **Details**: View full job information
- **Logs**: Access detailed transfer logs

## Backup & Restore

Protect your RClone Manager configuration.

### Creating Backups

1. Navigate to Settings → Backup & Restore
2. Click **"Create Backup"**
3. Choose what to backup:
   - Rclone configuration
   - RClone Manager settings
   - Global backend flags
   - Scheduled tasks
4. Optionally encrypt with a password
5. Save backup file

### Restoring from Backup

1. Settings → Backup & Restore
2. Click **"Restore from Backup"**
3. Select backup file
4. Enter password if encrypted
5. Choose what to restore
6. Confirm restoration

> **Important**: As of v0.1.7, the backup system was completely rebuilt. Backups from earlier versions are not compatible. Create new backups after updating.

### Backup Best Practices

- Create backups before major changes
- Store backups in multiple locations
- Encrypt backups containing sensitive credentials
- Test restore process periodically
- Update backups after adding/modifying remotes

## Security Considerations

### Credential Storage

- **Desktop**: Credentials stored in system keyring (Keychain on macOS, Credential Manager on Windows, Secret Service on Linux)
- **Headless**: Credentials stored in rclone.conf (can be encrypted with rclone config password)

### Encrypted Configurations

RClone Manager automatically detects encrypted rclone configurations:

1. Rclone configuration protected with `rclone config password`
2. RClone Manager prompts for password on startup
3. Password cached for session duration
4. Re-prompted on application restart

### Network Security

**For Headless installations:**
- Always use `--user` and `--pass` for authentication
- Enable TLS with `--tls-cert` and `--tls-key`
- Use firewall rules to restrict access
- Consider reverse proxy with additional security

**For Desktop installations:**
- Local-only by default
- No network exposure unless explicitly configured

### OAuth and API Keys

- Tokens stored securely in system keyring
- Automatic token refresh when possible
- Revoke access through provider settings when no longer needed

## Advanced Topics

### VFS File Caching Explained

Understanding VFS cache modes:

**`off` - No caching:**
- Direct read/write to remote
- Lowest disk usage
- Highest latency
- Best for: One-time file access, unlimited remote bandwidth

**`minimal` - Metadata caching:**
- Caches file structure and metadata
- Minimal disk usage (~100MB)
- Faster directory listings
- Best for: Browsing files, slow internet connections

**`writes` - Write caching:**
- Caches writes locally first
- Reads directly from remote
- Moderate disk usage
- Best for: Editing files, unreliable connections

**`full` - Full caching:**
- Caches everything accessed
- High disk usage
- Lowest latency after first access
- Best for: Media streaming, frequently accessed files

### Custom Backend Flags

Add provider-specific flags not exposed in the UI:

1. Settings → Backend Options → Advanced
2. Add custom flags in format: `--flag-name value`
3. Apply globally or per-remote

Example custom flags:
```
--drive-chunk-size 256M
--s3-upload-concurrency 10
--buffer-size 128M
```

### Environment Variables

RClone Manager respects standard Rclone environment variables:

```bash
# Set custom config location
export RCLONE_CONFIG=/path/to/rclone.conf

# Set password for encrypted config
export RCLONE_CONFIG_PASS=mypassword

# Set custom cache directory
export RCLONE_CACHE_DIR=/path/to/cache
```

### Command-Line Integration

Access remotes directly via terminal:

**Desktop:**
- Right-click remote → "Open in Terminal"
- Launches terminal with rclone available

**Headless:**
- SSH to server
- Use rclone commands as normal
- Changes sync automatically to web interface

## Troubleshooting

### Common Issues

**Remote not appearing in file manager:**
- Ensure mount is active
- Check mount point exists
- Verify filesystem permissions
- Try remounting

**Slow transfer speeds:**
- Increase concurrent transfers in backend settings
- Adjust chunk size for your provider
- Check VFS cache mode
- Verify network isn't throttled

**Authentication failures:**
- Re-authenticate with provider
- Check OAuth token expiration
- Verify API credentials haven't changed
- Ensure system time is accurate (important for OAuth)

**High memory usage:**
- Reduce buffer size
- Lower concurrent transfers
- Adjust VFS cache size
- Enable memory optimization (Developer settings)

**Scheduled tasks not running:**
- Verify cron expression syntax
- Check task is enabled
- Ensure computer is on at scheduled time
- Review scheduler logs

### Logs and Debugging

Access detailed logs:

**Desktop:**
- Help → View Logs
- Logs stored in config directory

**Headless:**
- Check server console output
- Enable verbose logging with `--verbose`

### Getting Support

If you're experiencing issues:

1. Check existing [GitHub Issues](https://github.com/Zarestia-Dev/rclone-manager/issues)
2. Review [Discussions](https://github.com/Zarestia-Dev/rclone-manager/discussions)
3. Create a new issue with:
   - RClone Manager version
   - Operating system and version
   - Detailed description of the problem
   - Steps to reproduce
   - Relevant log excerpts (remove sensitive info)

## Version-Specific Information

### Choose Your Configuration Guide

Configuration details specific to your version:

- **[Desktop Configuration](Desktop-Configuration)** - Native application setup
- **[Headless Configuration](Headless-Configuration)** - Web server deployment

## Related Documentation

- [Installation - Linux](Installation-Linux)
- [Installation - macOS](Installation-macOS)
- [Rclone Official Documentation](https://rclone.org/docs/)
- [Rclone Community Forum](https://forum.rclone.org/)

---

**Need more help?** Join the discussion on [GitHub](https://github.com/Zarestia-Dev/rclone-manager/discussions) or report issues on the [issue tracker](https://github.com/Zarestia-Dev/rclone-manager/issues).