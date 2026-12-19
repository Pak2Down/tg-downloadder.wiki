# URL Filters and Features

**English** | [简体中文](URL-Filters-and-Features-ZH)

## URL Filter Cheat Sheet

| Input Format | Behavior |
| :--- | :--- |
| `https://t.me/channel` | Scans all photos, videos, documents, and audio in the channel |
| `https://t.me/channel@videos` | Scans only videos |
| `https://t.me/channel@photos@files` | Scans photos and documents/archives |
| `https://t.me/channel/123` | Scans post `123` (expands full album if grouped) |
| `https://t.me/channel/123?single` | Scans only item `123` without expanding the album |
| `https://t.me/channel/123?comment=456` | Scans specific comment `456` under post `123` |

## Key Features

- **Direct MTProto Restricted-Content Download:** Downloads media from save-protected/no-forward chats, private channels, invite links (`t.me/+...`), albums, and comment threads accessible to your account.
- **Multi-Process Scatter-Gather Engine:** Spawns independent worker processes (`multiprocessing`) to bypass Python's GIL and parallelize AES decryption across CPU cores.
- **Multi-Sender TCP Socket Pool (`DownloadSenderPool`):** Each worker opens multiple tuned `MTProtoSender` TCP connections (`TCP_NODELAY` + 4 MB `SO_RCVBUF`) and distributes 2 MB file chunks across sockets to maximize throughput.
- **Auto-Recycle & Auto-Probe:** Continuously measures per-socket EMA bandwidth (`MB/s`). If Telegram throttles an individual TCP stream (~0.5 MB/s), the pool automatically closes and rotates in a fresh socket.
- **Dynamic Tail Budget Scaling:** Automatically reallocates idle socket budgets to remaining active downloads near the end of a batch so large tail files finish quickly.
- **Shared FloodWait Gate:** Coordinates rate-limit cooldowns across concurrent tasks in a worker without burning chunk retry counts, with live countdowns in the UI.
- **Atomic Resume & Persistent History:** Saves `.tgdl` chunk bitmaps atomically (`.tmp` + `os.replace`) for crash-safe resuming and tracks completed message IDs to skip already-downloaded items automatically.
- **Smart URL & Keyword Scanner:** Supports public/private channels, invite links (`t.me/+...`), single posts (`?single` / `@1`), albums, discussion comments (`?comment=...`), chainable suffixes (`@photos`, `@videos`, `@files`, `@audio`), and Unicode-normalized keyword filtering with `|` (OR) support across captions, filenames, and audio tags.
- **Instant Metadata Deduplication:** Automatically filters `00:00:00` broken videos after scan, and provides one-click right-click **Auto Dedupe** across all tabs (`PHOTOS`, `VIDEOS`, `MUSICS`, `DOCUMENTS`, `OTHERS`, `ALL FILES`) using Telegram Media ID Hash and fuzzy video Size + Duration matching.
- **User-Friendly GUI:** Built-in API setup **Help** guide, centered OTP & 2FA dialogs, smart **PAUSE ↔ RESUME** / **STOP** controls, live **English / Simplified Chinese** switching, and **Sign Out** (preserves `API ID` & `API Hash`).