# ThatOneFile (T1F)

Instant file search, disk analyzer, Spotlight launcher, CLI, and MCP server written in pure Rust by LunarWerx Studios.

- Canonical URL: https://thatonefile.com/
- Browser Search App: https://thatonefile.com/search/
- GitHub Repository: https://github.com/LunarWerxs/ThatOneFile
- Releases: https://github.com/LunarWerxs/ThatOneFile/releases/latest
- LunarWerx Studios: https://lunarwerx.com/

## Indexing and Platform Support
- Windows (x64 and ARM64): direct NTFS MFT scanning with storm-proof USN journal batching and an optional `ThatOneFileService` background service.
- macOS (Apple Silicon and Intel): parallel directory walker with native FSEvents live watcher and `launchd` service support.
- Linux (x86_64 and ARM64): parallel walker with `inotify` watcher and `systemd` unit support.

## Desktop, CLI, HTTP API, and MCP
- Compact native desktop release binary (2.91 MB) with Dark, Light, and OLED themes.
- Toggleable Spotlight launcher (`Alt+Space`), Open/Save Dialog Jump, Spacebar QuickLook preview, Thumbnail Grid/Masonry view, and built-in Image OCR.
- Disk Usage analyzer with Split View charts and all-drives Space Map treemap.
- Automation interfaces: `t1f` CLI, OpenAPI 3.1 REST API on `127.0.0.1:17420`, and a 29-tool MCP server over stdio (`--mcp`) and Streamable HTTP (`http://127.0.0.1:17420/mcp`).

## Measured Benchmarks (MPC-HELL: Windows 11, 18,713,054 files, 47.4 TB across 8 drives)
- Warm boot + live USN delta: 0.55 s
- All-drives treemap (47.4 TB, 8 drives): 0.52 s
- Build cache audit: 0.17 s (safe caches), 0.36 s (junk files)
- Content-hash duplicate scan: 3.5 s (warm fingerprint cache), 11.5 s (cold 4-thread SHA-256)
- Live HTTP search latency: 13.8 ms (`size:>1gb`), 14.1 ms (`dm:today`), 19.1 ms (`cargo.toml`)

Updated 2026-12-19.
