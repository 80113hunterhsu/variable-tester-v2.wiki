# Troubleshooting

This guide helps you solve common problems with Variable Tester v2. If you don't find a solution here, please [open an issue on GitHub](https://github.com/80113hunterhsu/variable-tester-v2/issues/new).

---

## Installation Issues

### Windows: "Windows protected your PC" Warning

**Issue:** Windows Defender SmartScreen blocks installation

**Why this happens:** The application isn't digitally signed (common for open-source software)

**Solution:**
1. Click **"More info"** in the SmartScreen dialog
2. Click **"Run anyway"** button
3. Continue with installation

---

### Windows: Antivirus Blocking Installation

**Issue:** Antivirus software quarantines or blocks the installer

**Solution:**
1. Temporarily disable your antivirus
2. Run the installer
3. Re-enable antivirus after installation
4. Add Variable Tester to antivirus whitelist/exceptions

---

### macOS: "App is damaged and can't be opened"

**Issue:** macOS Gatekeeper blocks the application

**Why this happens:** macOS quarantines downloaded apps, especially on Apple Silicon Macs

**Solution 1: Use Helper Script (Easiest - Apple Silicon)**

> **Video Tutorial:** Watch [this video](https://youtu.be/GL6HshdB9BA) for step-by-step instructions

1. Open the `.dmg` file
2. Double-click **`remove-quarantine.command`**
3. Enter your Mac password when prompted
4. Wait for "Quarantine removed successfully" message
5. Launch normally

> ![DMG window with helper script highlighted](https://80113hunterhsu.github.io/variable-tester-v2/img/installation-media-dmg.png)

**Solution 2: Terminal Command**

1. Open **Terminal** (Applications → Utilities → Terminal)
2. Copy and paste this command:
   ```bash
   xattr -cr "/Applications/Variable Tester.app"
   ```
3. Press **Enter**
4. Enter your password if prompted
5. Try launching the app again

---

### macOS: "Cannot verify developer"

**Issue:** macOS shows a warning that the developer cannot be verified

**Solution:**

1. **Do NOT click "Move to Trash"**
2. Click **Cancel**
3. Open **System Settings** (or System Preferences)
4. Go to **Privacy & Security**
5. Scroll down to see a message about "Variable Tester"
6. Click **"Open Anyway"**
7. Confirm by clicking **"Open"**

---

### Installation Fails with Error Message

**Issue:** Installer shows an error and quits

**Common Errors and Solutions:**

**"Insufficient disk space"**
- Free up at least 500 MB of storage
- Empty Trash/Recycle Bin
- Remove unnecessary files

**"Installation directory not writable"**
- Run installer as Administrator (Windows)
- Check folder permissions

**"Another installation is already running"**
- Close all other installers
- Restart your computer
- Try again

*Last Updated: November 2025*