# Installation Guide

This guide will help you install Variable Tester v2 on your computer. The application supports **Windows** and **macOS** (both Intel and Apple Silicon).

## 🖥️ System Requirements

Variable Tester v2 is designed to run on a wide range of computers, from modern high-end machines to older devices. The application is lightweight and should work on most systems that can run basic web browsers, as it's built with Electron.

### Minimum Requirements
- **Operating System:** Windows 7 (64-bit) or macOS 10.12+
- **Processor:** Any modern processor (Intel, AMD, or Apple Silicon)
- **Memory (RAM):** 2 GB
- **Storage:** 200 MB available space
- **Display:** 1024 x 768 resolution
- **Graphics:** Basic graphics support

### Recommended Requirements
- **Operating System:** Windows 10/11 or macOS 10.15+
- **Processor:** Intel Core i3 or equivalent
- **Memory (RAM):** 4 GB
- **Storage:** 500 MB available space
- **Display:** 1280 x 720 resolution or higher
- **Graphics:** Basic DirectX 11 support (Windows) or Metal (macOS)

### Supported Platforms
- **Windows:** 7, 8, 10, 11 (x64)
- **macOS:** 10.12+ (Intel and Apple Silicon)

**Note:** If your device meets the minimum requirements, Variable Tester v2 should run smoothly. For video playback, ensure your system can handle MP4 files.

## 🪟 Windows Installation

### Step 1: Download the Installer

1. Visit the [Releases page](https://github.com/80113hunterhsu/variable-tester-v2/releases/latest)
2. Download the file named: `Variable.Tester-Setup-X.X.X-win-x64.exe`
   - Replace `X.X.X` with the latest version number

### Step 2: Run the Installer

1. Locate the downloaded `.exe` file in your Downloads folder
2. Double-click the file to start the installer
3. If Windows Defender SmartScreen appears, click **"More info"** then **"Run anyway"**

> **ℹ️ Note:** This warning appears because the application is not digitally signed. This is common for open-source software.

### Step 3: Follow Installation Wizard

1. Choose the installation location (default is recommended)
2. Select whether to create desktop and Start Menu shortcuts
3. Click **"Install"** to begin installation
4. Click **"Finish"** when complete

### Step 4: Launch the Application

- Use the desktop shortcut, or
- Find "Variable Tester" in the Start Menu

---

## 🍎 macOS Installation

### Determine Your Mac Type

First, identify whether you have an Intel Mac or Apple Silicon Mac:

1. Click the  Apple menu → **About This Mac**
2. Look at the **Chip** or **Processor** line:
   - **Intel Mac:** Shows "Intel Core i5", "Intel Core i7", etc.
   - **Apple Silicon:** Shows "Apple M1", "Apple M2", "Apple M3", etc.

### Step 1: Download the Correct Version

1. Visit the [Releases page](https://github.com/80113hunterhsu/variable-tester-v2/releases/latest)
2. Download the appropriate file:
   - **Intel Mac:** `Variable.Tester-Setup-X.X.X-mac-x64.dmg`
   - **Apple Silicon (M-series):** `Variable.Tester-Setup-X.X.X-mac-arm64.dmg`

### Step 2: Install from DMG

1. Open the downloaded `.dmg` file
2. A window will appear with the application and Applications folder
3. **Drag "Variable Tester"** into the **Applications** folder

![Installation Media of macOS DMG](https://80113hunterhsu.github.io/variable-tester-v2/img/installation-media-dmg.png)

### Step 3: Remove Quarantine (Apple Silicon Mac are REQUIRED to do this)

**⚠️ IMPORTANT for Apple Silicon (M-series) Macs:** macOS will quarantine the app, preventing it from launching. You MUST follow one of these methods:

#### Method 1: Use the Helper Script (Easiest)

The `.dmg` file includes a helper script:

1. In the DMG window, double-click **`remove-quarantine.command`**
2. When prompted, enter your Mac password
3. Wait for "✅ Success! You can now open Variable Tester normally." message

#### Method 2: Use Terminal

1. Open **Terminal** (Applications → Utilities → Terminal)
2. Type the following command and press Enter:
   ```bash
   xattr -cr "/Applications/Variable Tester.app"
   ```
3. If prompted, enter your Mac password

**Video Tutorial:** [Watch this video](https://youtu.be/GL6HshdB9BA) for a step-by-step demonstration.

### Step 4: Launch the Application

1. Find **"Variable Tester"** from your Launchpad
2. If a warning appears, click **"Open"** to confirm

---

## ✅ Verify Installation

After installation, verify everything works:

1. Launch Variable Tester v2
2. You should see the main menu with three options:
   - Start (Experiment)
   - Results
   - Settings
3. The application version should display in the interface

---

## 🔄 Updating the Application

1. Download the latest version from the [Releases page](https://github.com/80113hunterhsu/variable-tester-v2/releases)
2. Install over the existing version (same steps as above), no need to uninstall first.

---

## 🆘 Installation Troubleshooting

Having issues? Check our **[Troubleshooting Guide](Troubleshooting#installation-issues)** for solutions to common problems:

- Windows Defender blocking installation
- macOS "damaged app" error
- Application won't launch
- Permission issues

Still need help? [Open an issue](https://github.com/80113hunterhsu/variable-tester-v2/issues/new) on GitHub.

---

## ⏭️ Next Steps

Now that you've installed Variable Tester v2:

1. **[Get Started](Getting-Started)** - Learn the basics
2. **[Conduct Your First Experiment](Conducting-an-Experiment)** - Follow our tutorial
3. **[Configure Settings](Configuring-Settings)** - Customize to your needs

---

*Last Updated: November 2025*