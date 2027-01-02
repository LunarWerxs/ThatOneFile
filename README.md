<a href="https://thatonefile.com/"><img src="assets/readme.webp" alt="ThatOneFile: find that one file" width="100%"></a>

# ThatOneFile

Instant file search for Windows, macOS and Linux. Type part of a name and see the file at once, on every drive.

**[Download](https://github.com/LunarWerxs/ThatOneFile/releases/latest)** · [Website](https://thatonefile.com/) · [Search in your browser](https://thatonefile.com/search/) · [Pricing](https://thatonefile.com/pricing/) · [FAQ](#faq)

[![Release](https://img.shields.io/github/v/release/LunarWerxs/ThatOneFile?sort=semver&color=2e7df6)](https://github.com/LunarWerxs/ThatOneFile/releases) [![Stars](https://img.shields.io/github/stars/LunarWerxs/ThatOneFile?color=f6b02e)](https://github.com/LunarWerxs/ThatOneFile/stargazers) [![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lunarwerxs-thatonefile-d3709331/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lunarwerxs-thatonefile-d3709331)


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
| **[`ThatOneFile-Setup-1.2.11.exe`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.11/ThatOneFile-Setup-1.2.11.exe)** | Recommended x64 installer with Start Menu &amp; optional Windows Service |
| **[`ThatOneFile-Portable-1.2.11.zip`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.11/ThatOneFile-Portable-1.2.11.zip)** | Zero-install portable x64 bundle (`ThatOneFile.exe` + `t1f.exe`) |
| **[`ThatOneFile-win-x64-1.2.11.exe`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.11/ThatOneFile-win-x64-1.2.11.exe)** | Single x64 EXE (verified by `.sig` auto-updater) |
| **[`ThatOneFile-win-arm64-1.2.11.exe`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.11/ThatOneFile-win-arm64-1.2.11.exe)** | Native Windows on ARM64 binary (verified by `.sig` auto-updater) |
| **[`ThatOneFile-Portable-arm64-1.2.11.zip`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.11/ThatOneFile-Portable-arm64-1.2.11.zip)** | Portable ARM64 bundle (`ThatOneFile.exe` + `t1f.exe`) |

<a id="macos"></a>
### macOS (Apple Silicon &amp; Intel)

| Package | What it is |
| --- | --- |
| **[`ThatOneFile-macos-1.2.10.dmg`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.10/ThatOneFile-macos-1.2.10.dmg)** | The Mac app, for Apple Silicon and Intel. Open it and drag ThatOneFile to Applications. Signed by LUNARWERX LLC and notarized by Apple. |
| **[`ThatOneFile-macos-arm64-1.2.10.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.10/ThatOneFile-macos-arm64-1.2.10.tar.gz)** | Command-line programs only, Apple Silicon |
| **[`ThatOneFile-macos-x64-1.2.10.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.10/ThatOneFile-macos-x64-1.2.10.tar.gz)** | Command-line programs only, Intel |

<a id="linux"></a>
### Linux (x86_64 &amp; ARM64)

| Package | Format |
| --- | --- |
| **[`thatonefile_1.2.11_amd64.deb`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.11/thatonefile_1.2.11_amd64.deb)** | Native Debian/Ubuntu x64 package (includes `systemd` user unit) |
| **[`thatonefile_1.2.11_arm64.deb`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.11/thatonefile_1.2.11_arm64.deb)** | Native Debian/Ubuntu ARM64 package (includes `systemd` user unit) |
| **[`ThatOneFile-linux-x64-1.2.11.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.11/ThatOneFile-linux-x64-1.2.11.tar.gz)** | Portable Linux x86_64 tarball |
| **[`ThatOneFile-linux-arm64-1.2.11.tar.gz`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.11/ThatOneFile-linux-arm64-1.2.11.tar.gz)** | Portable Linux ARM64 tarball |

<a id="android"></a>
### Android (ARM64)

| Package | What it is |
| --- | --- |
| **[`ThatOneFile-android-arm64-1.2.7.apk`](https://github.com/LunarWerxs/ThatOneFile/releases/download/v1.2.7/ThatOneFile-android-arm64-1.2.7.apk)** | The Android app, signed by LUNARWERX LLC |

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
| **Native Dark &amp; Light UI** | Zero Electron. Folder-first sorting, tabs, pinned files, live scan progress bar. |
| **Spacebar QuickLook** | Instant preview for code, text, images, and metadata. Automatically hooks SageThumbs 2K if installed. |
| **Native Background Services** | `ThatOneFileService` (Windows), `launchd` LaunchAgent (macOS), `systemd --user` unit (Linux). |
| **Browser Search, CLI &amp; MCP** | Search page for every drive on `127.0.0.1:17420`, tiny `t1f` CLI bridge, and stdio MCP server (`--mcp`). |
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

ThatOneFile includes a built-in **33-tool MCP server** (stdio &amp; Streamable HTTP) and an **OpenAPI 3.1** local REST API at `http://127.0.0.1:17420` so AI agents and scripts can search files, audit disk bloat, compare duplicate folders, and check S.M.A.R.T. drive health directly from the live index.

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
| `Alt+Space` | Open or close the Spotlight launcher from anywhere (Windows, configurable) |
| `Space` | QuickLook preview of the selected file |
| `F2` | Rename the selected file or folder |
| `Enter` / `Alt+Enter` | Open the selected file / show its properties |
| `Ctrl+C` / `Delete` | Copy / delete the selected files |
| `Ctrl+L` or `Ctrl+F` | Jump to the search box |
| `Ctrl+T` | New tab |
| `Alt+Left` / `Alt+Right` | Back / forward |
| `Alt+P` | Show or hide the preview pane |
| `Ctrl+Shift+E` | Show or hide the folders sidebar |
| `Ctrl+P` | Settings |
| `Esc` | Close a menu or clear the selection |
| `Ctrl+Q` | Quit |

</details>

## What's new

**1.2.11** (January 1, 2027, Windows and Linux)

- **Buying and licence keys work again.**
- **The launcher puts what you open often on top.**
- **Updates and uninstalling are more reliable** on Windows.

**1.2.10** (December 30, 2026)

- **More PDF files can be searched,** and clean-up finds more.

**1.2.9** (December 30, 2026)

- **A hardened background service** on Windows. We recommend this update.
- **Rename with `F2`,** right in the list or the grid.
- **Save As dialogs** can be taken to another folder from the launcher too (Windows).
- **More PDF files are read correctly** when you search inside them.

**1.2.8** (December 27, 2026)

- **What Grew:** which folders grew or shrank over a day, week, month or year.
- **Big folders go to the Recycle Bin at once** on Windows: 5,000 files in 0.09 seconds.
- **Filters in plain words,** such as `is:empty` and `kind:image`.
- **It updates itself,** and asks once for a free account after 30 days.

Everything, version by version: [CHANGELOG.md](CHANGELOG.md)

## Verified Updates

<details>
<summary>How an update is checked</summary>

Every Windows release binary (x64 &amp; ARM64) is signed offline with Ed25519. Before installing an update, `ThatOneFile.exe` verifies:

1. Exact HTTPS origin (`https://github.com/LunarWerxs/ThatOneFile/releases/download/`).
2. Exact byte size and `sha256:` digest from GitHub release metadata.
3. Valid detached `.sig` signature against the compiled-in Ed25519 public key ring (primary + offline backup key).
4. Windows `VS_VERSIONINFO` version stamp strictly matches the offered release tag and is newer than the running version.

</details>

## FAQ

<details>
<summary>Questions and answers</summary>

<details>
<summary><b>How does Auto (All Drives) work in the browser?</b></summary>

Open [thatonefile.com/search](https://thatonefile.com/search/). If ThatOneFile is running on this computer (`127.0.0.1:17420`), the page connects to it and searches every drive by name; you can also choose **Connect Desktop Service** in its menu. Without the desktop app, a browser cannot read your drives, so you pick a folder with **Index My Folder**. Searching inside files works in the app, not from the website.

</details>

<details>
<summary><b>Can it search inside files?</b></summary>

Yes, in the app, as part of T1F Plus. Type `content:` and a word to search inside text, code, Word, Excel, PowerPoint and PDF files. On Windows, type `ocr:` and a word to find it in pictures and screenshots. Documents and pictures have to be read once first: the app tells you how many are left and reads them when you press a button. The search page at thatonefile.com searches names only.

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

## Licence

Free for personal use. After 30 days the window asks once for a free account. T1F Plus adds extra tools for US$2 a month or US$20 a year, each with a 14-day trial. Using it for work needs a commercial licence, US$5 a month or US$50 a year per computer: [pricing](https://thatonefile.com/pricing/) and [terms](LICENSE.md). The source code is not in this repository.

<div align="center">

Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com) &middot; [QuickDictate](https://quickdictate.lunarwerx.com) &middot; [rbittorrent](https://github.com/LunarWerxs/rbittorrent)

<sub>Bug reports and feature requests are welcome on the <a href="https://github.com/LunarWerxs/ThatOneFile/issues">Issues tab</a>.</sub>

</div>
