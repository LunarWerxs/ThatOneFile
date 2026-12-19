<div align="center">

<img src="assets/logo.png" alt="ThatOneFile" width="96" />

# ThatOneFile

### Find any file in milliseconds. Quiet during heavy writes.

Instant, bloat-free file search written in pure Rust. Reads the NTFS MFT directly on Windows (and native FSEvents/inotify on macOS &amp; Linux), stays out of your way during massive file writes, and includes Spacebar QuickLook, a headless Windows Service, CLI, MCP server, and zero-install browser search.

[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-x64-f97316?style=flat-square&logo=windows11&logoColor=white)](#windows)
[![macOS](https://img.shields.io/badge/macOS-arm64%20%7C%20x64-18181b?style=flat-square&logo=apple&logoColor=white)](#macos)
[![Linux](https://img.shields.io/badge/Linux-x64%20%7C%20arm64-18181b?style=flat-square&logo=linux&logoColor=white)](#linux)
[![Built with Rust](https://img.shields.io/badge/Rust-DEA584?style=flat-square&logo=rust&logoColor=222)](https://thatonefile.com/)
[![Latest release](https://img.shields.io/github/v/release/LunarWerxs/ThatOneFile?style=flat-square&color=f97316)](https://github.com/LunarWerxs/ThatOneFile/releases/latest)
[![Ed25519 Signed](https://img.shields.io/badge/updates-Ed25519%20signed-10b981?style=flat-square)](#verified-updates)

**[Download v0.4.4](https://github.com/LunarWerxs/ThatOneFile/releases/latest)** &middot; [Website](https://thatonefile.com/) &middot; [Browser Search](https://thatonefile.com/search/) &middot; [Screenshots](#screenshots) &middot; [Query Syntax](#query-syntax) &middot; [FAQ](#faq)

<br />

<img src="assets/screenshots/dark-mode.png" alt="ThatOneFile Dark Mode searching 18 million files in under 10 milliseconds" width="840" />

</div>

## What's new in 0.4.4

- **Auto (All Drives) Browser Search.** [thatonefile.com/search](https://thatonefile.com/search/) now auto-connects to your local `ThatOneFile` service to search every drive instantly, with guided quick-scan presets when running standalone.
- **Smart Top Picks.** Optional heuristic ranking toggle promotes your most likely files and project folders to the top of results and learns from your picks locally.
- **Refined neutral-charcoal Settings UI.** Zero blue tint, crisp pill toggles, **Ctrl+F** settings search, and full JSON settings export/import.
- **Cross-platform builds + Windows Installer.** Dedicated Windows Setup `.exe`, Portable `.zip`, standalone `.exe`, plus macOS (`arm64` / `x64`) and Linux (`x64` / `arm64`) bundles.

## Install

<a id="windows"></a>
### Windows 10 &amp; 11 (x64)

| Package | Best for |
| --- | --- |
| **[`ThatOneFile-Setup-0.4.4.exe`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v0.4.4/ThatOneFile-Setup-0.4.4.exe)** | Recommended installer with Start Menu shortcut &amp; optional Windows Service |
| **[`ThatOneFile-Portable-0.4.4.zip`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v0.4.4/ThatOneFile-Portable-0.4.4.zip)** | Zero-install portable bundle (`ThatOneFile.exe` + `t1f.exe`) |
| **[`ThatOneFile-win-x64-0.4.4.exe`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v0.4.4/ThatOneFile-win-x64-0.4.4.exe)** | Single standalone executable (verified by `.sig` auto-updater) |

All settings, exclusions, bookmarks, filters, history, and analytics stay locally in `data/t1f.db` next to the executable.

<a id="macos"></a>
### macOS (Apple Silicon &amp; Intel)

| Package | Architecture |
| --- | --- |
| **[`ThatOneFile-macos-arm64-0.4.4.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v0.4.4/ThatOneFile-macos-arm64-0.4.4.tar.gz)** | Apple Silicon (M1 / M2 / M3 / M4) |
| **[`ThatOneFile-macos-x64-0.4.4.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v0.4.4/ThatOneFile-macos-x64-0.4.4.tar.gz)** | Intel Macs |

<a id="linux"></a>
### Linux (x86_64 &amp; ARM64)

| Package | Architecture |
| --- | --- |
| **[`ThatOneFile-linux-x64-0.4.4.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v0.4.4/ThatOneFile-linux-x64-0.4.4.tar.gz)** | x86_64 |
| **[`ThatOneFile-linux-arm64-0.4.4.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v0.4.4/ThatOneFile-linux-arm64-0.4.4.tar.gz)** | ARM64 |

On macOS and Linux, extract the archive and run `./ThatOneFile --headless --port 17420`, then open `http://127.0.0.1:17420/` (or [thatonefile.com/search](https://thatonefile.com/search/)) in your browser. Use `./t1f <query>` for instant CLI search or `./ThatOneFile --mcp` for MCP agents.

## Screenshots

| Dark Mode | Light Mode |
| :---: | :---: |
| ![Dark Mode](assets/screenshots/dark-mode.png) | ![Light Mode](assets/screenshots/light-mode.png) |

| Spacebar QuickLook | Settings (Simple &amp; Advanced) |
| :---: | :---: |
| ![Spacebar QuickLook](assets/screenshots/quicklook.png) | ![Simple Settings](assets/screenshots/settings-simple.png) |

## Why ThatOneFile?

| Feature | What it does |
| --- | --- |
| **Instant NTFS MFT + Storm-Proof USN** | Reads NTFS MFT records directly and batches USN journal bursts so builds, extracts, and downloads never thrash your CPU. |
| **3-Tier Smart Scanning** | Indexes normal user folders first, defers system folders, and scans massive folders (>2,000 items) last while serving your previous index instantly. |
| **Smart Top Picks + Hide Clutter** | Heuristic + fuzzy ranking highlights likely hits at the top; one-click clutter icon hides build junk and temp folders without deleting them from the index. |
| **Native Dark &amp; Light Win32 UI** | Zero Electron, zero WebView2. Folder-first sorting, tabs, pinning (`Ctrl+Shift+P`), live scan progress bar, and smooth column sorting. |
| **Spacebar QuickLook** | Instant preview for code, text, images, and metadata. Automatically hooks SageThumbs 2K if installed. |
| **Windows Service + Zero Tray** | Optional `ThatOneFileService` runs at boot with zero notification-area icon and hands off RAM/port cleanly when you launch the GUI. |
| **Browser Search, CLI &amp; MCP** | Auto All-Drives web UI on `127.0.0.1:17420`, tiny `t1f` CLI bridge, and stdio MCP server (`--mcp`) for AI tools. |
| **Ed25519 Signed Updates** | Two-key Ed25519 ring + mandatory SHA-256 + strict HTTPS origin + Windows PE version verification. |

## Query Syntax

```text
ext:rs;toml                 Filter by extension
size:>100mb                 Files larger than 100 MB
dm:today                    Modified today
dm:>now-1h                  Modified in the last hour
folder:                     Folders only
file:                       Files only
path:projects\              Match full path
regex:^log_\d+\.txt$        Regex match
```

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Alt+Space` | Global show / hide hotkey (configurable) |
| `Space` | QuickLook preview for selected file |
| `Ctrl+P` | Settings |
| `Ctrl+T` / `Ctrl+W` | New / close tab |
| `Ctrl+Shift+P` | Pin / unpin selected item |
| `F2` | Rename (single or batch rename) |
| `F5` | Refresh / rescan |
| `Esc` | Clear search or hide window |

## FAQ

<details>
<summary><b>How does Auto (All Drives) work in the browser?</b></summary>

Open [thatonefile.com/search](https://thatonefile.com/search/) and click **Auto (All Drives)**. If `ThatOneFile` or `ThatOneFileService` is running locally on `127.0.0.1:17420`, it connects and searches every drive immediately. Without the desktop app installed, browsers block websites from silently reading `C:\`, so Auto offers one-click folder presets saved locally in IndexedDB.

</details>

<details>
<summary><b>Can it run as a background service without a tray icon?</b></summary>

Yes. Enable **Install as Windows Service** in **Settings &rarr; General** (or run `ThatOneFile.exe --install-service`). Disable the tray icon if you want zero taskbar clutter; opening the shortcut hands off the index cleanly with zero double RAM.

</details>

<details>
<summary><b>Installer or Portable ZIP?</b></summary>

Use **`ThatOneFile-Setup-0.4.4.exe`** for Start Menu integration and easy service setup. Use **`ThatOneFile-Portable-0.4.4.zip`** if you prefer extracting to a folder with zero installer changes.

</details>

<details>
<summary><b>Does ThatOneFile phone home or collect personal data?</b></summary>

No. File names, paths, queries, and click-learning stay 100% local in `data/t1f.db`. Optional anonymous usage counters are local-only, strictly validated, and can be turned off or wiped anytime in **Settings &rarr; Data &amp; Backup**.

</details>

## Verified Updates

Every Windows release binary is signed offline with Ed25519. Before installing an update, `ThatOneFile.exe` verifies:

1. Exact HTTPS origin (`https://github.com/LunarWerxs/ThatOneFile/releases/download/`).
2. Exact byte size and `sha256:` digest from GitHub release metadata.
3. Valid detached `.sig` signature against the compiled-in Ed25519 public key ring (primary + offline backup key).
4. Windows `VS_VERSIONINFO` version stamp strictly matches the offered release tag and is newer than the running version.

Checks run silently every 24 hours (toggleable in **Settings &rarr; General**) or manually via **Help &rarr; Check for Updates...**.

<div align="center">

Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com) &middot; [QuickDictate](https://quickdictate.lunarwerx.com) &middot; [rbittorrent](https://github.com/LunarWerxs/rbittorrent)

<sub>Bug reports and feature requests are welcome on the <a href="https://github.com/LunarWerxs/ThatOneFile/issues">Issues tab</a>.</sub>

</div>

## Star history

<a href="https://www.star-history.com/?repos=lunarwerxs%2Fthatonefile&type=date&legend=bottom-right"><img src="https://api.star-history.com/svg?repos=lunarwerxs/thatonefile&type=Date&theme=dark&legend=bottom-right" width="100%" alt="ThatOneFile GitHub stars over time"></a>
