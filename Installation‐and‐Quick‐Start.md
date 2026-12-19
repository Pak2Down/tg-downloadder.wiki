# Installation and Quick Start

**English** | [简体中文](Installation-and-Quick-Start-ZH)

## System Requirements

- **Windows 10 / 11 (64-bit)** — No Python installation required.

## How to Install

1. Go to the **Releases** page of your repository and download the latest `.zip` package (e.g., `TG-Downloader-v1.0-win64.zip`).
2. Extract the `.zip` archive to any folder on your computer.
   > **Important:** Keep `TG-Downloader-v1.0.exe` and the `_internal` folder together in the same directory.

## Quick Start

1. Obtain your `API ID` and `API Hash` from [https://my.telegram.org](https://my.telegram.org) under **API development tools**.
2. Double-click `TG-Downloader-v1.0.exe` to launch the application.
3. On first launch, the **Telegram API Credentials Setup** popup opens automatically:
   - Need help? Click the **Help** button right inside the setup popup for a step-by-step guide with a clickable `https://my.telegram.org` link.
   - Enter your `API ID`, `API Hash`, and `Phone Number` (with international country code, dropping any leading `0`, e.g., `+12025550123`).
   - Click **Save & Connect**, then enter the Telegram OTP code (and 2FA password if enabled).
   - Your credentials and session are stored locally in `config.json` and `session.txt` inside the app folder. Use **Sign Out** in the top bar anytime to switch accounts without losing your saved `API ID` and `API Hash`.