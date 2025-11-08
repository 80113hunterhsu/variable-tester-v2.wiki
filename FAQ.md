# FAQ

This page answers frequently asked questions about Variable Tester v2. If you don't find your answer here, check the [Troubleshooting](Troubleshooting) guide or [open an issue](https://github.com/80113hunterhsu/variable-tester-v2/issues/new) on GitHub.

## 📥 Installation & Setup

### What are the system requirements?

Variable Tester v2 requires:
- **Operating System:** Windows 10/11 or macOS (Intel or Apple Silicon)
- **RAM:** At least 4GB (8GB recommended)
- **Storage:** 500MB free space
- **Display:** 1280x720 resolution minimum

See [Installation Guide](Installation-Guide) for detailed setup instructions.

### Can I install on Linux?

Not currently supported. The app is built for Windows and macOS using Electron.

### Why does Windows show a security warning during installation?

This is normal for unsigned open-source software. Click "More info" then "Run anyway" to proceed.

### How do I remove the app?

- **Windows:** Uninstall via Settings > Apps > Variable Tester
- **macOS:** Drag the app from Applications to Trash

## 🎥 Video & Experiments

### What video formats are supported?

Only MP4 files with H.264 codec. Convert other formats using tools like [HandBrake](https://handbrake.fr/).

### Can I use videos with audio?

Yes, audio is supported. Adjust volume in the video preview or during experiments.

### What's the maximum video length?

No strict limit, but consider subject fatigue. Test long videos beforehand.

### Can I pause the video during experiments?

Yes, but it's not recommended. Use pause only if absolutely necessary.

## 📊 Scoring & Data

### How does auto-reset work?

Scores automatically decrease to 0 after a period of inactivity (default: 1 second). Configure in [Settings](Configuring-Settings).

### Can scores go negative?

Yes, if bidirectional mode is enabled in Settings. Useful for variables like emotional valence.

### How often are scores recorded?

Every 1 second by default, but configurable in Settings (100ms to 10 seconds).

### Can I edit scores after saving?

No, scores are final once saved. Review carefully in the post-experiment screen (step 6).

## ⚙️ Settings & Customization

### How do I reset settings to defaults?

In Settings page, look for "Reset to Defaults" button. This cannot be undone.

### What does "Notify Sound" do?

Plays a sound when scores haven't been updated recently, reminding you to adjust.

### Can I disable auto-reset?

Set "Reset Unit" to 0 in Settings.

## 📈 Results & Export

### Where is my data stored?

In the app's internal database. Access via the Results page.

### How do I export data?

From the Results page, view an experiment and look for export options (CSV, etc.).

### Can I delete experiments?

Yes, from the Results View page, select an experiment and click on the `delete` button.

## 🐛 Troubleshooting

### Video won't play

Ensure MP4 format with H.264 codec. There will be a preview before experiment actually starts.

### App won't launch on macOS

See [Installation Guide](Installation-Guide#macos-installation) for detailed instructions.

### Scores not changing

Check if you've reached max/min limits set in Settings.

### Data not saving

Complete the experiment fully. Accidental closure loses unsaved data.

## 📞 Support & Community

### How do I report bugs?

[Open an issue](https://github.com/80113hunterhsu/variable-tester-v2/issues/new) on GitHub with details.

### Can I request features?

Yes, use GitHub issues with "enhancement" label.

### Is there a community forum?

Check [GitHub Discussions](https://github.com/80113hunterhsu/variable-tester-v2/discussions).

---

*Last Updated: November 2025*
