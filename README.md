<div align="center">

# ThatOneFile

**Blazing-fast, bloat-free instant file search for Windows, macOS, and Linux.**

[![Version](https://img.shields.io/badge/version-0.4.2-2ea44f?style=flat-square)](https://github.com/LunarWerxs/ThatOneFile/releases/latest)
[![Website](https://img.shields.io/badge/website-thatonefile.com-3b82f6?style=flat-square)](https://thatonefile.com/)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078d4?style=flat-square)](#download)
[![Signed Updates](https://img.shields.io/badge/updates-Ed25519%20signed-6f42c1?style=flat-square)](#verified-updates)

**[Visit thatonefile.com](https://thatonefile.com/)** &middot; **[Download Latest Release (v0.4.2)](https://github.com/LunarWerxs/ThatOneFile/releases/latest)** &middot; **[Browser Search](https://thatonefile.com/search/)**

</div>

---

ThatOneFile (`T1F`) indexes millions of files straight from the NTFS MFT (Windows) or native OS watchers (macOS FSEvents / Linux inotify) and keeps results live without bogging down your PC during heavy file writes.

## Screenshots

| Dark Mode | Light Mode |
| :---: | :---: |
| ![Dark Mode](assets/screenshots/dark-mode.png) | ![Light Mode](assets/screenshots/light-mode.png) |

| Spacebar QuickLook | Settings (Simple & Advanced) |
| :---: | :---: |
| ![Spacebar QuickLook](assets/screenshots/quicklook.png) | ![Simple Settings](assets/screenshots/settings-simple.png) |

---

## Highlights

| Feature | What it does |
| --- | --- |
| **Instant NTFS MFT + Storm-Proof USN** | Reads NTFS MFT records directly and batches USN journal bursts so heavy builds/extracts don't thrash your CPU. |
| **3-Tier Smart Scanning** | Indexes normal user folders first, defers system folders, and scans massive folders (>2,000 items) last — while warm-serving your previous index in under a second. |
| **Native Dark & Light UI** | Pure Win32 UI with zero Electron, zero WebView2, folder-first sorting, hide-clutter toggle, tabs, pinning (`Ctrl+Shift+P`), and live column highlighting. |
| **Spacebar QuickLook** | Instant built-in preview for text/code/images (automatically hooks SageThumbs 2K if installed). |
| **Browser Search App** | Zero-install web mode served from `http://127.0.0.1:17420/` (and usable standalone with IndexedDB persistence). |
| **Tiny CLI (`t1f.exe`)** | ~250 KB zero-dependency command-line bridge for scripting and quick terminal searches. |
| **HTTP API & MCP Server** | Local JSON API (`127.0.0.1:17420`) and stdio MCP server (`ThatOneFile.exe --mcp`) for automation and AI agents. |
| **Windows Service + Zero Tray** | Optional `ThatOneFileService` (`--install-service` or **Options → General**) runs at boot with no notification-area icon and hands off RAM/port cleanly when you open the app. |
| **Hardened Auto-Updater** | Ed25519 signature ring + mandatory SHA-256 + Windows PE version binding + strict HTTPS origin lock. |

## Download

Grab the latest Windows binaries from the **[Releases page](https://github.com/LunarWerxs/ThatOneFile/releases/latest)**:

- **`ThatOneFile-win-x64-0.4.2.exe`** — Portable Windows desktop app (includes GUI, optional Windows Service, headless API, MCP server, and embedded browser UI)
- **`ThatOneFile-win-x64-0.4.2.exe.sig`** — Detached Ed25519 signature verified by the built-in auto-updater
- **`t1f-win-x64-0.4.2.exe`** — Tiny standalone CLI helper

All settings, exclusions, bookmarks, filters, history, and update state live in a single SQLite database (`data/t1f.db`) next to the executable.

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
| `Ctrl+P` | Options |
| `Ctrl+T` / `Ctrl+W` | New / close tab |
| `Ctrl+Shift+P` | Pin / unpin selected item |
| `F2` | Rename (single or batch rename) |
| `F5` | Refresh / rescan |
| `Esc` | Clear search or hide window |

## Verified Updates

Every release binary is signed offline with Ed25519. Before installing an update, `ThatOneFile.exe` verifies:

1. Exact HTTPS origin (`https://github.com/LunarWerxs/ThatOneFile/releases/download/`).
2. Exact byte size and `sha256:` digest from GitHub release metadata.
3. Valid detached `.sig` signature against the compiled-in Ed25519 public key ring (primary + offline backup key).
4. Windows `VS_VERSIONINFO` version stamp strictly matches the offered release tag and is newer than the running version.

Checks run silently every 24 hours (can be toggled in **Options → General**) or manually via **Help → Check for Updates...**.

## Support & Issues

Bug reports and feature requests are welcome on the **[Issues tab](https://github.com/LunarWerxs/ThatOneFile/issues)**.
