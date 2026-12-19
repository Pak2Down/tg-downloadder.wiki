# TG Downloader v1.0 | Speed Up & Unlock Restricted Content

**English** | [简体中文](Home-ZH)

A high-speed desktop Telegram media downloader built with Python, CustomTkinter, and Telethon. Designed to **unlock and download restricted/save-protected files** that the official Telegram app does not allow saving, while **massively accelerating download speeds** through a multi-process **Scatter-Gather** engine, independent per-worker TCP socket pools, and automatic throttled-socket recycling.

## Why TG Downloader v1.0?

- **Unlock Restricted Content (Save-Protected Channels & Groups):** Fetches raw media streams directly over Telegram's MTProto API (`GetFileRequest`) for any channel, group, or post your account can view — letting you save photos, videos, documents, and audio even when the official Telegram client blocks downloading/forwarding.
- **Speed Up Telegram Downloads:** Overcomes Telegram's single-stream throttling by splitting files into 2 MB chunks across multiple parallel worker processes and multiple tuned TCP sockets per worker, combined with `cryptg` hardware AES decryption and `aiofiles` async disk I/O.

## Wiki Navigation

- **[Installation and Quick Start](Installation-and-Quick-Start)** — System requirements, `.zip` extraction, Telegram `API ID` / `API Hash` setup, OTP & 2FA login, and local storage.
- **[URL Filters and Features](URL-Filters-and-Features)** — Complete URL filter cheat sheet (`@photos`, `@videos`, `?single`, `?comment=`), keyword search, Auto Dedupe, and Scatter-Gather architecture.
- **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)** — Common issues, FloodWait countdowns, `.tgdl` resume, `_internal` folder requirement, and security tips.

## Security Notice

Never commit `config.json` or `session.txt` to any public or private repository. Anyone with access to your `session.txt` string can access your Telegram account without OTP verification.