# App Lock

App Lock is a privacy feature that protects your DexReader library and reading history with a passphrase. When enabled, the app requires authentication every time it launches.

> **💡 Note**: App Lock is designed for casual privacy protection (shared computers, nosy roommates). It's not designed to be Fort Knox-level security. For absolute security, use full-disk encryption on your device.

## Table of Contents

- [Overview](#overview)
- [Setting Up App Lock](#setting-up-app-lock)
- [Using App Lock](#using-app-lock)
- [Managing Your Passphrase](#managing-your-passphrase)
- [Security Features](#security-features)
- [Recovery](#recovery)

---

## Overview

### What App Lock Protects

When enabled, App Lock:

- **Blocks app access** on startup until correct passphrase is entered
- **Protects your library** - favourites, collections, reading history
- **Guards your downloads** - offline manga chapters
- **Secures your settings** - preferences and configurations

### What App Lock Does NOT Protect

- **Downloaded chapter files** - stored as regular files on disk
- **Settings file** - stored as plain JSON
- **Log files** - may contain usage information
- **Operating system access** - users can still browse app data folder

For true security, use your operating system's encryption features (BitLocker, FileVault, LUKS).

---

## Setting Up App Lock

### Step 1: Open Settings

1. Open **Settings** (the gear in the sidebar, or `Ctrl+,`)
2. Use **Jump to section** in the header to go to **Security**

### Step 2: Enable App Lock

1. Click **"Enable App Lock"** button
2. A setup dialog will appear

### Step 3: Create Your Passphrase

1. Enter a passphrase (4-128 characters)
2. Re-enter the same passphrase to confirm
3. Click **"Enable"**

**Passphrase Tips:**

✅ **Do:**

- Use a memorable phrase or sentence
- Mix letters, numbers, and symbols for strength
- Consider using a passphrase manager
- Write it down in a secure physical location

❌ **Don't:**

- Use simple passwords like "1234" or "password"
- Use the same passphrase as other services
- Share your passphrase with others
- Store it in an unencrypted file

### Step 4: Confirmation

Once enabled, you'll see:

- A green **"Enabled"** badge in settings
- Options to **Change Passphrase** or **Reset App Lock**

The next time you launch DexReader, it will require your passphrase.

### Optional: Require the passphrase for Settings

Under **Security** there is also a **Require passphrase to access Settings** switch. When it's on, DexReader asks for your passphrase again every time you open Settings, even after you've unlocked the app. Handy on a shared computer where you walk away with DexReader still open. Turn it off to go back to unlocking only at startup.

---

## Using App Lock

### Unlocking DexReader

When you launch the app with App Lock enabled:

1. **Unlock screen appears** - You cannot access the app until authenticated
2. **Enter your passphrase** - Type carefully (it's hidden by default)
3. **Click "Unlock"** or press **Enter**
4. **App opens normally** if passphrase is correct

**Features:**

- **Theme-aware** - Follows your light/dark theme preference
- **Password toggle** - Click the eye icon to show/hide your passphrase
- **Auto-focus** - Input field is automatically focused on launch
- **Keyboard shortcut** - Press Enter to submit

### Failed Attempts

If you enter an incorrect passphrase, DexReader implements an **exponential delay** to prevent brute-force attacks:

| Attempt | Delay Before Next Try |
| --------- | ---------------------- |
| 1st fail | 2 seconds |
| 2nd fail | 4 seconds |
| 3rd fail | 8 seconds |
| 4th fail | 16 seconds |
| 5th+ fail | 30 seconds (maximum) |

**During the delay:**

- The input field is disabled
- The unlock button shows countdown timer
- You cannot enter a passphrase until the timer expires

**After 3 failed attempts:**

- A recovery help link appears
- Click **"See recovery steps"** to open this wiki page

### Forgot Your Passphrase?

See the [Recovery](#recovery) section below.

---

## Managing Your Passphrase

### Changing Your Passphrase

To update your passphrase:

1. Open **Settings → Security**
2. Click **"Change Passphrase"**
3. Enter your **current passphrase**
4. Enter your **new passphrase**
5. **Confirm** the new passphrase
6. Click **"Change"**

**Requirements:**

- Must know your current passphrase
- New passphrase must be 4-128 characters
- New and confirmation must match
- New passphrase must be different from the current one

### Disabling App Lock

To turn off App Lock entirely:

1. Open **Settings → Security**
2. Click **"Reset App Lock"**
3. Enter your **current passphrase** to confirm
4. Click **"Disable"**

> **⚠️ Warning**: This will permanently remove the passphrase protection. You'll need to set it up again to re-enable.

---

## Security Features

When App Lock is enabled:

- The unlock screen is shown first, and the window title reads "DexReader is Locked"
- Nothing in the app is reachable until you authenticate
- Your passphrase is stored only as a salted hash (bcrypt), never as plain text
- Failed attempts are slowed by the exponential delay described above

### Resetting settings or clearing data

**Settings → Advanced → Danger Zone** has **Reset Settings** and **Clear All Data**. Both also reset App Lock, so you'd need to set it up again afterwards. Your library and reading progress are untouched by *Reset Settings*.

### Limitations

App Lock is **not** encryption:

- Files on disk are still readable
- Someone with access to your user data folder can delete the lock file
- Physical access to the device can bypass protection
- Use OS-level encryption for sensitive data

---

## Recovery

### If You Forgot Your Passphrase

Unfortunately, there is **no password reset or recovery mechanism**. This is by design - a recovery method would weaken security.

However, you can manually reset App Lock by deleting the lock file:

### Manual Recovery Steps

> **⚠️ Warning**: This will disable App Lock entirely. Your library data is preserved, but you'll need to set up App Lock again with a new passphrase.

**Find the app data folder first.** `gatekeeper.lock` lives in DexReader's per-user app data folder, the same one that holds its log files. The easiest way to find it is to choose **Help → Open Logs Folder** (the menu bar is still available on the unlock screen), then go **up one level**. If you can't open the app, the usual locations are:

- **Windows:** `%APPDATA%\DexReader` (type that into the Run dialog with `Win + R`)
- **macOS:** `~/Library/Application Support/DexReader`
- **Linux:** `~/.config/DexReader`

(Some installs use a lower-case `dexreader` folder name; on Windows and macOS this makes no difference, but on Linux the case matters, so look at what is actually there.)

Then:

1. Close DexReader completely
2. Delete the file named `gatekeeper.lock`
3. Restart DexReader

### After Recovery

- App Lock will be disabled
- All your library data (favourites, collections, history, downloads) remains intact
- You can set up App Lock again with a new passphrase in Settings

---

## Frequently Asked Questions

### Can I sync App Lock across devices?

No. App Lock is device-specific. Each installation requires its own passphrase setup.

### Will App Lock protect my downloads?

Not from disk access. Downloaded chapter images are stored as regular files and can be viewed with any image viewer. App Lock only prevents access through DexReader itself.

### What happens if I forget my passphrase?

You'll need to manually delete the `gatekeeper.lock` file. See [Recovery](#recovery) for detailed steps.

### Can I use special characters in my passphrase?

Yes! You can use any Unicode characters. The 4-128 character limit refers to the number of characters, not bytes.

### Is App Lock secure enough for sensitive data?

App Lock provides casual privacy protection. For sensitive data, use full-disk encryption (BitLocker on Windows, FileVault on macOS, LUKS on Linux).

### Does App Lock affect performance?

Minimal impact. Authentication happens once at startup. After unlocking, performance is identical to running without App Lock.

### Can someone bypass App Lock?

Yes, with physical access to your device and your user data folder. They could:

- Delete the `gatekeeper.lock` file
- Access downloaded files directly
- Read the settings file

This is why App Lock is described as "casual privacy" - it's meant to deter casual snoopers, not determined attackers.

---

## Need Help?

- **Can't unlock?** - Try the [Recovery](#recovery) steps
- **Found a bug?** - Report on [GitHub Issues](https://github.com/remichan97/DexReader/issues)
- **Have questions?** - Ask on [GitHub Discussions](https://github.com/remichan97/DexReader/discussions)

---

**Related Pages:**

- [Getting Started](Getting-Started) - Initial setup guide
- [User Guide](User-Guide) - Complete feature overview
- [Settings](User-Guide#settings) - Configuring DexReader
- [Troubleshooting](Troubleshooting) - Common issues and solutions
