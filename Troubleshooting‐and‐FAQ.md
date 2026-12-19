# Troubleshooting and FAQ

**English** | [简体中文](Troubleshooting-and-FAQ-ZH)

### App does not launch after extracting
Keep `TG-Downloader-v1.0.exe` and the `_internal` folder together in the same directory. Do not move the `.exe` out alone.

### Download stopped or app crashed mid-batch
Restart the app and run the task again. Chunk progress is saved atomically in `.tgdl` bitmaps (`.tmp` + `os.replace`) for crash-safe resuming, and completed message IDs are tracked automatically so already-downloaded files are skipped.

### FloodWait countdown appears in the UI
This is Telegram's rate limit. The **Shared FloodWait Gate** coordinates cooldowns across concurrent tasks in a worker without consuming chunk retry counts. Wait for the countdown to finish and downloading resumes automatically.

### How to switch Telegram accounts
Click **Sign Out** in the top bar. It clears only session data (`session.txt`) while preserving your saved `API ID` and `API Hash` in `config.json`.

### Security Notice
Never commit `config.json` or `session.txt` to any public or private repository. Anyone with access to your `session.txt` string can access your Telegram account without OTP verification.