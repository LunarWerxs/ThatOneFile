<a href="https://thatonefile.com/"><img src="assets/readme.webp" alt="ThatOneFile: find that one file" width="100%"></a>

# ThatOneFile

Instant file search for Windows, macOS and Linux. Type part of a name and see the file at once, on every drive.

**[Download](https://github.com/LunarWerxs/ThatOneFile/releases/latest)** · [Website](https://thatonefile.com/) · [Search in your browser](https://thatonefile.com/search/) · [Pricing](https://thatonefile.com/pricing/) · [FAQ](#faq)

[![Release](https://img.shields.io/github/v/release/LunarWerxs/ThatOneFile?sort=semver&color=2e7df6)](https://github.com/LunarWerxs/ThatOneFile/releases) [![Stars](https://img.shields.io/github/stars/LunarWerxs/ThatOneFile?color=f6b02e)](https://github.com/LunarWerxs/ThatOneFile/stargazers) [![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

## TL;DR

- **Results as you type.** 18 million files on one PC, searched in about 12 milliseconds.
- **Always up to date.** New, moved and deleted files show up on their own.
- **The likely file first.** One click hides build folders and temp files.
- **Press Space** to preview code, text, pictures and file details.
- **See what fills your disk**, and find duplicates.
- **No Electron.** A native app written in Rust, light or dark.
- **Also in your browser, your terminal and your AI tools** through a web page, `t1f` and MCP.

<img src="assets/screenshots/dark-mode.png" alt="ThatOneFile listing every file with budget in its name" width="100%">

## Install

<a id="windows"></a>
### Windows 10 &amp; 11 (x64 &amp; ARM64)

| Package | Best for |
| --- | --- |
| **[`ThatOneFile-Setup-1.2.4.exe`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-Setup-1.2.4.exe)** | Recommended x64 installer with Start Menu &amp; optional Windows Service |
| **[`ThatOneFile-Portable-1.2.4.zip`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-Portable-1.2.4.zip)** | Zero-install portable x64 bundle (`ThatOneFile.exe` + `t1f.exe`) |
| **[`ThatOneFile-win-x64-1.2.4.exe`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-win-x64-1.2.4.exe)** | Single x64 EXE (verified by `.sig` auto-updater) |
| **[`ThatOneFile-win-arm64-1.2.4.exe`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-win-arm64-1.2.4.exe)** | Native Windows on ARM64 binary (verified by `.sig` auto-updater) |
| **[`ThatOneFile-Portable-arm64-1.2.4.zip`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-Portable-arm64-1.2.4.zip)** | Portable ARM64 bundle (`ThatOneFile.exe` + `t1f.exe`) |

<a id="macos"></a>
### macOS (Apple Silicon &amp; Intel)

| Package | What it is |
| --- | --- |
| **[`ThatOneFile-macos-1.2.4.dmg`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-macos-1.2.4.dmg)** | The Mac app, for Apple Silicon and Intel. Open it and drag ThatOneFile to Applications. Signed by LUNARWERX LLC and notarized by Apple. |
| **[`ThatOneFile-macos-arm64-1.2.4.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-macos-arm64-1.2.4.tar.gz)** | Command-line programs only, Apple Silicon |
| **[`ThatOneFile-macos-x64-1.2.4.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-macos-x64-1.2.4.tar.gz)** | Command-line programs only, Intel |

<a id="linux"></a>
### Linux (x86_64 &amp; ARM64)

| Package | Format |
| --- | --- |
| **[`thatonefile_1.2.4_amd64.deb`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/thatonefile_1.2.4_amd64.deb)** | Native Debian/Ubuntu x64 package (includes `systemd` user unit) |
| **[`thatonefile_1.2.4_arm64.deb`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/thatonefile_1.2.4_arm64.deb)** | Native Debian/Ubuntu ARM64 package (includes `systemd` user unit) |
| **[`ThatOneFile-linux-x64-1.2.4.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-linux-x64-1.2.4.tar.gz)** | Portable Linux x86_64 tarball |
| **[`ThatOneFile-linux-arm64-1.2.4.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.4/ThatOneFile-linux-arm64-1.2.4.tar.gz)** | Portable Linux ARM64 tarball |

On macOS and Linux, run `./ThatOneFile --install-service` to start automatically at login, or run `./ThatOneFile --headless --port 17420` and open `http://127.0.0.1:17420/` (or [thatonefile.com/search](https://thatonefile.com/search/)). Use `./t1f <query>` for instant CLI search or `./ThatOneFile --mcp` for MCP agents.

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

## Screenshots

| Dark Mode | Light Mode |
| :---: | :---: |
| ![Dark Mode](assets/screenshots/dark-mode.png) | ![Light Mode](assets/screenshots/light-mode.png) |

| Spacebar QuickLook | Settings (Simple &amp; Advanced) |
| :---: | :---: |
| ![Spacebar QuickLook](assets/screenshots/quicklook.png) | ![Simple Settings](assets/screenshots/settings-simple.png) |

## Why ThatOneFile?

<details>
<summary>How it does it</summary>

| Feature | What it does |
| --- | --- |
| **OS-Native Fast Scanning** | NTFS MFT on Windows, parallel `getattrlistbulk(2)` on macOS, parallel `fstatat` + `fstatfs` on Linux. |
| **O(1) Live Incremental Updates** | Coalesced USN journal (Windows), FSEvents (macOS), and smart `inotify` (Linux) with storm protection. |
| **Smart Top Picks + Hide Clutter** | Heuristic + fuzzy ranking highlights likely hits at the top; one-click clutter icon hides build junk and temp folders. |
| **Native Dark &amp; Light UI** | Zero Electron. Folder-first sorting, tabs, pinning (`Ctrl+Shift+P`), live scan progress bar. |
| **Spacebar QuickLook** | Instant preview for code, text, images, and metadata. Automatically hooks SageThumbs 2K if installed. |
| **Native Background Services** | `ThatOneFileService` (Windows), `launchd` LaunchAgent (macOS), `systemd --user` unit (Linux). |
| **Browser Search, CLI &amp; MCP** | Auto All-Drives web UI on `127.0.0.1:17420`, tiny `t1f` CLI bridge, and stdio MCP server (`--mcp`). |
| **Ed25519 Signed Updates** | Two-key Ed25519 ring + mandatory SHA-256 + strict HTTPS origin + Windows PE version verification. |

</details>

## Benchmarks

<details>
<summary>Times and memory on each system</summary>

Real measured numbers from `ThatOneFile --bench` on release builds:

| Platform | Indexed Files | Index RAM | `cargo.toml` Search | `ext:rs;toml` | Mid-Storm Query |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Windows x64** (NTFS MFT) | 18,447,488 | ~1.8 GB | 11.9 ms | &lt;15 ms | &lt;15 ms |
| **macOS ARM64** (Apple Silicon, `getattrlistbulk`) | 1,834,029 | 87.9 MB | 7.92 ms | 5.08 ms | 4.73 ms |
| **macOS x64** (Intel, `getattrlistbulk`) | 1,832,760 | 87.8 MB | 9.21 ms | 5.81 ms | 2.32 ms |
| **Linux ARM64** (`fstatat` + `inotify`) | 20,727 | 1.3 MB | 0.48 ms | 0.52 ms | 0.14 ms |
| **Linux x64** (`fstatat` + `inotify`) | 9,733 | 0.8 MB | 0.60 ms | 0.63 ms | 0.16 ms |

</details>

## AI, MCP Server &amp; Local HTTP API

<details>
<summary>Connect it to scripts and assistants</summary>

ThatOneFile includes a built-in **29-tool MCP server** (stdio &amp; Streamable HTTP) and an **OpenAPI 3.1** local REST API at `http://127.0.0.1:17420` so AI agents and scripts can search files, audit disk bloat, compare duplicate folders, and check S.M.A.R.T. drive health directly from the live index.

```powershell
# Wire ThatOneFile straight into your AI client
ThatOneFile.exe --install-mcp antigravity   # or: claude | cursor | print

# Or run stdio MCP manually
ThatOneFile.exe --mcp
```

| Endpoint / Tool | What it does |
| --- | --- |
| `GET /search` (`t1f_search`) | Instant query across every indexed drive |
| `GET /disk/anomalies` (`t1f_find_anomalies`) | File explosions, deep paths, empty graveyards, stale/bloated folders |
| `GET /disk/duplicates` (`t1f_find_duplicates`) | Content-hash verified dupes, Reference&rarr;Target &amp; multi-folder compare (`$RECYCLE.BIN` excluded by default) |
| `GET /disk/duplicate-dirs` (`t1f_find_duplicate_dirs`) | Duplicate directory trees straight from RAM |
| `GET /cleanup/candidates` (`t1f_cleanup_candidates`) | 23+ ecosystem build artifacts &amp; app/temp caches (`SAFE` / `REVIEW`) |
| `GET /disk/junk-files` (`t1f_find_junk_files`) | Temp, crash dump, partial download, backup &amp; OS metadata junk |
| `POST /disk/verify-files` (`t1f_verify_files`) | Magic-byte header vs extension check |
| `GET /disk/drive-health` (`t1f_drive_health`) | S.M.A.R.T. status, temperature, wear %, power-on hours &amp; errors |
| `GET /disk/recycle-bin` (`t1f_recycle_bin_status`) | Live Recycle Bin item count &amp; size across drives |
| `GET /openapi.json` | Full OpenAPI 3.1 spec (HTTP MCP at `/mcp`) |

</details>

## Guides

- **[Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md):** search from a terminal, a script or Claude.
- **[Compared with Everything, WizTree, Listary and PowerToys](docs/COMPARISON.md)**

## Keyboard Shortcuts

<details>
<summary>Every shortcut</summary>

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

</details>

## What's new in 1.2.4

<details>
<summary>1.2.4 and earlier</summary>

- **One-click "Files" button next to "Folders"** across desktop, browser search, and Android so you no longer have to open the search box menu to show files only.
- **No more hanging on Android or mobile browsers.** Android file scanning now runs off the main UI thread in native code, results load in pages instead of all at once, sorting and filtering large libraries is instant, and the mobile browser app yields smoothly while scanning.
- **Reliability & polish.** Cleaned up compiler, linter, and static-analysis findings across the Rust codebase, plus a small fix for the Windows app bundle and smoke tests.

### Earlier highlights (1.2.3)

- **Open in Explorer goes inside the folder.** On a folder it used to open the one above it.
- **ThatOneFile Plus.** Reading text in pictures, cleaning up many duplicates at once and cleaning up app leftovers are now part of Plus, $2 a month or $20 a year, each with a 14-day trial and no card. [Pricing](https://thatonefile.com/pricing/)
- **Buying is simpler.** A plan turns on by itself after you pay, with no key to paste.

### Earlier highlights (1.2.2)

- **New logo.** A 1 with a magnifying glass at its foot, in the app, the taskbar, the installer and the phone app.
- **Delete and copy like in File Explorer.** `Delete` hands the file to Windows, with its own prompt and Recycle Bin. `Ctrl+C` copies the file itself, ready to paste into a folder or an email.
- **Results that keep up.** New, deleted and moved files show up in open results within seconds, also on network drives.
- **Less memory, better answers.** Snapshots are read straight from disk, searches read exactly what you typed, and hard links and moved-in folders are followed.
- **Safer cleanup.** Files are compared in full before a duplicate is recycled, and folders are no longer called safe to clean when they are not.
- **A smoother app.** Menus and dialogs settle in and out, opening a folder in the Space Map zooms into its tile, and an empty search says what may be limiting it. All of it is off when your system shows no animations.
- **Many fixes** in Spotlight, QuickLook, content search in Office files and PDFs, the background service, the installer, macOS, Linux and the Android app.

### Earlier highlights (1.2.0)

- **1.84 GB lower peak memory.** Eliminated a per-volume rollup retention spike during disk diagnostics and trimmed binary size by 265 KB.
- **Faster cold startup.** Lazy Spotlight WebView2 initialization, parallel snapshot bootstrap, non-blocking API boot, and lazy UI caches.
- **Security and crypto upgrades.** Patched `libsqlite3-sys` and upgraded `ed25519-dalek` and `sha2`, clearing every Clippy warning and documenting Win32/FFI safety invariants.
- **Grid, Duplicates, and UI polish.** Themed Windows 11 titlebar, faster Grid thumbnails with new hide-tiny and hide-broken image toggles, cancellable lock-free Full SHA-256 duplicate scanning, Spotlight Origin/lazy-load race fixes, Space Map toggle fix, immediate live-index pruning of deleted paths, and Anomalies cold-start fix.

### Earlier highlights (1.1.0)

- **Real OS shell + category-distinct file-type icons.** Windows Explorer icons are served live via `/file/icon` (with smart fallback to a crisp 24-category vector icon pack for unknown extensions so every row looks sharp instead of a blank sheet).
- **Unified resizable tables everywhere.** Replaced ad-hoc column resizers with a shared `wireResizableTable` primitive across Search List, Disk Usage, Top Culprits, and Web Search — dragging any divider resizes that exact column 1:1 with synced horizontal scrolling and double-click reset.
- **Cleaner submenu navigation.** Reorganized the hamburger menu into compact `View`, `Search & Sort`, `Theme`, and `Tools` submenus powered by a shared flyout/submenu component.
- **Production-hardened v1.1.0.** Includes all holistic audit fixes (strict loopback/allowlist CORS & CSRF protection, USN/snapshot correctness, zero-warning cleanups across Windows, macOS, and Linux, and Ed25519-signed updates across all 5 release targets).

### Earlier highlights (0.5.0)

- **Parallel OS-native fast scanning.** `getattrlistbulk(2)` bulk reads on macOS (eliminating ~99% of `lstat` calls on APFS), `opendir` + `fstatfs` pseudo-FS filtering + `fstatat(dir_fd)` on Linux, and multi-threaded 3-tier work stealing across all CPU cores.
- **O(1) incremental live updates on macOS &amp; Linux.** No more full-drive rescans on file edits or deletes — creates, modifies, nested subdirs, and deletions update the index and folder sizes in place with burst storm protection.
- **Smart Linux `inotify` watching.** Skips massive build/cache trees (`node_modules`, `.git`, `target`, `.cache`) and handles `ENOSPC` gracefully.
- **Native OS background services.** `--install-service` now installs `ThatOneFileService` on Windows, a `launchd` LaunchAgent on macOS, or a `systemd --user` unit (`Nice=10`, `IOSchedulingClass=idle`) on Linux.
- **Native `.deb` packages &amp; Windows ARM64.** Added `thatonefile_1.2.4_amd64.deb`, `thatonefile_1.2.4_arm64.deb`, and native `ThatOneFile-win-arm64-1.2.4.exe` (Ed25519 signed).

</details>

## Verified Updates

<details>
<summary>How an update is checked</summary>

Every Windows release binary (x64 &amp; ARM64) is signed offline with Ed25519. Before installing an update, `ThatOneFile.exe` verifies:

1. Exact HTTPS origin (`https://github.com/LunarWerxs/ThatOneFile/releases/download/`).
2. Exact byte size and `sha256:` digest from GitHub release metadata.
3. Valid detached `.sig` signature against the compiled-in Ed25519 public key ring (primary + offline backup key).
4. Windows `VS_VERSIONINFO` version stamp strictly matches the offered release tag and is newer than the running version.

<div align="center">

Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com) &middot; [QuickDictate](https://quickdictate.lunarwerx.com) &middot; [rbittorrent](https://github.com/LunarWerxs/rbittorrent)

<sub>Bug reports and feature requests are welcome on the <a href="https://github.com/LunarWerxs/ThatOneFile/issues">Issues tab</a>.</sub>

</div>

</details>

## FAQ

<details>
<summary>Questions and answers</summary>

<details>
<summary><b>How does Auto (All Drives) work in the browser?</b></summary>

Open [thatonefile.com/search](https://thatonefile.com/search/) and click **Auto (All Drives)**. If `ThatOneFile` is running locally on `127.0.0.1:17420`, it connects and searches every drive immediately. Without the desktop app installed, browsers block websites from silently reading `C:\`, so Auto offers one-click folder presets saved locally in IndexedDB.

</details>

<details>
<summary><b>How do background services work on Windows, macOS, and Linux?</b></summary>

Run `ThatOneFile --install-service` on any OS: installs `ThatOneFileService` on Windows, a `launchd` LaunchAgent on macOS, or a low-priority `systemd --user` unit on Linux (`Nice=10`, `IOSchedulingClass=idle`).

</details>

</details>

## What ThatOneFile is

<details>
<summary>The longer description</summary>

Instant, bloat-free file search written in pure Rust. Direct **NTFS MFT** on Windows, parallel **`getattrlistbulk(2)` + FSEvents** on macOS, **`fstatat` + smart `inotify`** on Linux, and **O(1) incremental live updates** across **x64 &amp; ARM64**.

It is an alternative to Everything on Windows, and to Spotlight and `locate` on macOS and Linux. It is made by [LunarWerx Studios](https://lunarwerx.com), an independent software studio.

</details>

## Star history

<a href="https://www.star-history.com/?repos=lunarwerxs%2Fthatonefile&type=date&legend=bottom-right"><img src="https://api.star-history.com/svg?repos=lunarwerxs/thatonefile&type=Date&theme=dark&legend=bottom-right" width="100%" alt="ThatOneFile GitHub stars over time"></a>
