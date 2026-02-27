Common questions and quick answers about Cool Live Captions.

---

## General

**Q: Is Cool Live Captions offline?**

A: Yes, Cool Live Captions supports locally stored models; all transcription runs entirely on your machine. No internet connection is required, and your audio never leaves your device.

---

## Performance & Latency

**Q: My captions are delayed, how can I fix it?**

A: Try these steps to improve performance:
- **Switch to a different model**: Try smaller models that are faster but slightly less accurate
- **Close unnecessary background programs**: free up CPU/memory resources
- **Change power management**: switch from "Balanced" or "Power Saver" to "High Performance" mode (especially on laptops)
- **Check CPU temperature**: thermal throttling can slow down processing

---

## Audio

**Q: My captions with selected `Desktop Audio` are not showing up or the app is not picking up sound, how can I fix it?**

A: Try unmuting your current audio output device, even if you're not playing sound through speakers or headphones. Some audio drivers and hardware configurations require an output to be unmuted for system audio capture to work properly.

This behavior varies by hardware and driver. For example, in my testing with `Desktop Audio` selected:
- Two Dell laptops (one Windows 11, one Debian 13) worked without needing to unmute any output.
- A custom desktop PC (Windows 11) required unmuting the "Line Out" port to capture audio.

If captions still don't appear:
- Try unmuting all audio outputs in your system audio mixer or settings.
- Check that the correct audio input/output devices are selected in Settings -> Audio.
- Verify that the app has permission to access audio (check system privacy/security settings).

---

## Models

**Q: What is model?**

A: A model is a .april file containing a trained speech-recognition neural network that the app loads to convert audio into text. See the [[Model]] page for details.

**Q: Where do I put downloaded models?**

A: You have two options:

1. **Recommended:** Use the built-in **Model Manager** to import models automatically
2. **Manual installation:** Place model files in the appropriate directory for your OS:
   - **Windows:** `%LOCALAPPDATA%\coollivecaptions\models`
   - **macOS:** `~/Library/Application Support/com.batterydie.coollivecaptions/models`
   - **Linux:** `~/.coollivecaptions/models`

After adding models manually, restart the app or refresh the model list in Settings.

---

## Troubleshooting

**Q: The app crashes or reports missing libraries, What should I do?**

A: Try these solutions:

1. **Check your antivirus**: some antivirus software may flag legitimate libraries as threats (false positive). Add Cool Live Captions to your antivirus whitelist/exclusions.
2. **Reinstall the app**: download the latest version from [Releases](https://github.com/BatteryDie/Cool-Live-Captions/releases) and reinstall.
3. **Check system requirements**: make sure your OS version is supported.

---

## Contributing

**Q: How can I contribute or report bugs?**

A: We welcome contributions!
- **Report bugs or request features:** Open an issue on [GitHub Issues](https://github.com/BatteryDie/Cool-Live-Captions/issues)
- **Submit code:** Fork the repo and open a pull request
- **Improve documentation:** Suggest edits to this wiki

See the main [README](https://github.com/BatteryDie/Cool-Live-Captions#readme) for development setup instructions.