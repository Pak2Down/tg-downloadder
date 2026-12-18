# TG Downloader v1.0 | Speed Up & Unlock Restricted Content

**English** | [简体中文](README_ZH.md)

A high-speed desktop Telegram media downloader built with Python, CustomTkinter, and Telethon. Designed to **unlock and download restricted/save-protected files** that the official Telegram app does not allow saving, while **massively accelerating download speeds** through a multi-process **Scatter-Gather** engine, independent per-worker TCP socket pools, and automatic throttled-socket recycling.

---

## Why TG Downloader v1.0?

- **Unlock Restricted Content (Save-Protected Channels & Groups)**: Fetches raw media streams directly over Telegram's MTProto API (`GetFileRequest`) for any channel, group, or post your account can view — letting you save photos, videos, documents, and audio even when the official Telegram client blocks downloading/forwarding.
- **Speed Up Telegram Downloads**: Overcomes Telegram's single-stream throttling by splitting files into 2 MB chunks across multiple parallel worker processes and multiple tuned TCP sockets per worker, combined with `cryptg` hardware AES decryption and `aiofiles` async disk I/O.

---

## Key Features

- **Direct MTProto Restricted-Content Download**: Downloads media from save-protected/no-forward chats, private channels, invite links (`t.me/+...`), albums, and comment threads accessible to your account.
- **Multi-Process Scatter-Gather Engine**: Spawns independent worker processes (`multiprocessing`) to bypass Python's GIL and parallelize AES decryption across CPU cores.
- **Multi-Sender TCP Socket Pool (`DownloadSenderPool`)**: Each worker opens multiple tuned `MTProtoSender` TCP connections (`TCP_NODELAY` + 4 MB `SO_RCVBUF`) and distributes 2 MB file chunks across sockets to maximize throughput.
- **Auto-Recycle & Auto-Probe**: Continuously measures per-socket EMA bandwidth (`MB/s`). If Telegram throttles an individual TCP stream (~0.5 MB/s), the pool automatically closes and rotates in a fresh socket.
- **Dynamic Tail Budget Scaling**: Automatically reallocates idle socket budgets to remaining active downloads near the end of a batch so large tail files finish quickly.
- **Shared FloodWait Gate**: Coordinates rate-limit cooldowns across concurrent tasks in a worker without burning chunk retry counts, with live countdowns in the UI.
- **Atomic Resume & Persistent History**: Saves `.tgdl` chunk bitmaps atomically (`.tmp` + `os.replace`) for crash-safe resuming and tracks completed message IDs to skip already-downloaded items automatically.
- **Smart URL & Keyword Scanner**:
  - Supports public/private channels, invite links (`t.me/+...`), single posts (`?single` / `@1`), albums, and discussion comments (`?comment=...`).
  - Chainable media type suffixes: `@photos`, `@videos`, `@files`, `@audio` (e.g., `https://t.me/channel@photos@videos`).
  - Unicode-normalized keyword filtering with `|` (OR) support across captions, filenames, and audio tags.
- **Instant Metadata Deduplication**:
  1. Automatic filtering of `00:00:00` broken videos after scan.
  2. One-click right-click **Auto Dedupe** across all tabs (`PHOTOS`, `VIDEOS`, `MUSICS`, `DOCUMENTS`, `OTHERS`, `ALL FILES`) using instant Telegram Media ID Hash and fuzzy video Size + Duration matching.
- **User-Friendly GUI, Built-In API Guide & Safe Sign Out**:
  - Configure `API ID`, `API Hash`, and `Phone` directly inside a setup popup with a built-in step-by-step **Help** guide for creating Telegram API credentials.
  - Centered OTP & 2FA verification dialogs, smart **PAUSE ↔ RESUME** / **STOP** controls, live **English / Simplified Chinese** switching, and **Sign Out** (clears only session data while preserving your `API ID` & `API Hash`).

---

## Download & Installation

### System Requirements
- **Windows 10 / 11 (64-bit)** — No Python installation required.

### How to Install
1. Go to the [**Releases**](https://github.com/your-username/your-repo/releases/latest) page and download the latest `.zip` package (e.g., `TG-Downloader-v1.0-win64.zip`).
2. Extract the `.zip` archive to any folder on your computer.
   > **Important:** Keep `TG-Downloader-v1.0.exe` and the `_internal` folder together in the same directory.

---

## Quick Start

1. Obtain your `API ID` and `API Hash` from [https://my.telegram.org](https://my.telegram.org) under **API development tools**.
2. Double-click `TG-Downloader-v1.0.exe` to launch the application.
3. On first launch, the **Telegram API Credentials Setup** popup opens automatically:
   - Need help? Click the **Help** button right inside the setup popup for a step-by-step guide with a clickable `https://my.telegram.org` link.
   - Enter your `API ID`, `API Hash`, and `Phone Number` (with international country code, dropping any leading `0`, e.g., `+12025550123`).
   - Click **Save & Connect**, then enter the Telegram OTP code (and 2FA password if enabled).
   - Your credentials and session are stored locally in `config.json` and `session.txt` inside the app folder. Use **Sign Out** in the top bar anytime to switch accounts without losing your saved `API ID` and `API Hash`.

---

## URL Filter Cheat Sheet

| Input Format | Behavior |
| :--- | :--- |
| `https://t.me/channel` | Scans all photos, videos, documents, and audio in the channel |
| `https://t.me/channel@videos` | Scans only videos |
| `https://t.me/channel@photos@files` | Scans photos and documents/archives |
| `https://t.me/channel/123` | Scans post `123` (expands full album if grouped) |
| `https://t.me/channel/123?single` | Scans only item `123` without expanding the album |
| `https://t.me/channel/123?comment=456` | Scans specific comment `456` under post `123` |

---

## Security Notice

Never commit `config.json` or `session.txt` to any public or private repository. Anyone with access to your `session.txt` string can access your Telegram account without OTP verification.
