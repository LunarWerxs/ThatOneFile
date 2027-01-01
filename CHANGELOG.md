# Changelog

What changed in ThatOneFile, newest first. Downloads are on the [releases page](https://github.com/LunarWerxs/ThatOneFile/releases).

## 1.2.11 (2027-01-01)

For Windows and Linux. The Mac app stays at 1.2.10, the Android app at 1.2.7.

- **Buying and licence keys work again.** Plus and Commercial can be bought in the app, and keys are accepted.
- **The launcher (`Alt+Space`) now really puts what you open often on top.** It was announced for 1.2.10, but its page was missing there.
- **Updates go through more reliably (Windows).** If another program, such as a virus scanner, has a file open for a moment, ThatOneFile tries again instead of giving up.
- **Uninstalling leaves nothing behind (Windows).** If you choose to remove your data too, the search index and the background service's folder go with it, also when an update was just running.
- **Clean-up knows more caches:** those of Nx, Clojure, Nitro, Astro and Terragrunt.

## 1.2.10 (2026-12-30)

For Windows, macOS and Linux. The Android app stays at 1.2.7.

- **Faster, smarter search & Spotlight:** added Spotlight frecency ranking so your frequently opened files and folders rise to the top, plus Pass 2/3 speed and memory improvements across the query engine, index, and treemap.
- **Better PDF & cleanup tools:** added PDF predictor and encoding support, smarter cleanup candidate detection, non-C: drive uninstaller discovery, and a dialog switcher.
- **Safer background service lifecycle:** the background service now runs from its own protected folder and cleanly removes itself when its app is removed (including older uninstallers).
- **Updated shared crates:** synced `lw-account`, `lw-perf`, and `lw-updater` with Passes 1–3 fixes.

## 1.2.9 (2026-12-30)

For Windows, macOS and Linux. The Android app stays at 1.2.7.

**We recommend this update to everyone on Windows.** It hardens the background service. If you use the service, ThatOneFile moves it over by itself.

- **Rename with F2.** Pick a file or folder in the list or the grid, press `F2`, type the new name. It never replaces another file.
- **Save dialogs too (Windows).** The launcher (`Alt+Space`) now also takes Save As to the folder you pick, and your file name stays.
- **Quicker previews by key.** After the arrow keys, `Space` opens the preview at once. `Esc` closes it and leaves your place in the list.
- **Sorting big lists is quicker.** On our test PC, putting 1.4 million files in order of size took 16 ms instead of 50.
- **More PDF files are read correctly.** Some fonts came out as wrong letters in `content:` searches. PDFs you already had read have to be read once more; ThatOneFile says how many.
- **Right-click entries that work again (Windows).** "Analyze" on a drive could say "Application not found" after the program had moved. ThatOneFile repairs that when it starts.
- **For AI assistants:** tools that only look are marked as such, so your assistant can ask less often.

## 1.2.8 (2026-12-27)

For Windows, macOS and Linux. The Android app stays at 1.2.7.

- **What Grew, a new page in Disk Diagnostics.** It shows how the used space changed over a day, week, month or year, and which folders grew or shrank. ThatOneFile notes the folder sizes once a day; until the first note is a day old, it shows where new files went.
- **Big folders go to the Recycle Bin at once (Windows).** A folder with 5,000 files took 0.09 seconds instead of 1.5. Windows restores it as usual.
- **Filters in plain words.** `is:empty`, `is:hidden`, `is:readonly`, `is:system`, `is:noext`, `kind:image` and the like, and `date:`, `modified:` and `created:`.
- **It updates itself.** Once a day it looks for a new version, checks that it really comes from us, and puts it in place while the window is closed. You can turn that off in Settings. Before, it only told you.
- **A free account after 30 days.** The window then asks once for a free account. One account is enough for all our desktop programs, and it goes on working without the internet. A paid plan or license needs none, and neither do the `t1f` command, the local API and the MCP server.
- **For AI assistants:** a 33rd tool, `t1f_changes`, says what grew.

## 1.2.7 (2026-12-26)

For Windows, macOS, Linux and Android.

- **Words in pictures and documents, in the window.** `ocr:` finds words in pictures and screenshots (Windows). `content:` now also looks inside Word, Excel, PowerPoint and PDF files, on Windows, macOS and Linux. They have to be read once first: ThatOneFile says how many are left and reads them when you press a button. It also says when a file is too long to be read to the end. Part of T1F Plus.
- **Keys act only on the file you picked.** `Ctrl+C`, `Enter` and `Delete` can no longer hit a file that is only highlighted, also far down a large thumbnail grid.
- **Safer Batch Rename.** The undo record is saved before the first rename. A rename that was cut off is put right at the next start, and ThatOneFile tells you.
- **Similar images are told apart better (Windows).** Two pages of text, or two versions of a page with one word changed, no longer count as the same picture.
- **Far fewer writes to your disks (Windows).** Changes are kept in a small file beside the index, so a resting PC is no longer woken to rewrite every index. In our test the background service wrote 26 MB where 1.2.6 wrote 325 MB.
- **New files show up at once, also on a busy PC.** While another program wrote thousands of files, such as when unpacking a zip, a new file took about two seconds to show up in search. Now it takes about a quarter of a second.
- **Honest counts.** Deleting, recycling and moving say how many files really went, also when a drive disappears halfway.
- **Long lists draw only what you see,** columns fit narrow windows, and long paths keep their start and end.
- **Tabs stay apart.** Switching tabs no longer overwrites the other one.
- **Works better by keyboard and with a screen reader:** splitters, columns, dialogs and menus.
- **A window that recovers.** If Windows' browser engine stops, ThatOneFile restarts its window. If it was ended by force, its log on your computer says so. Nothing is sent anywhere.
- **More private on shared PCs.** Programs asking the background service only read files their own user can open, and another account can no longer use your running copy. The text read from your files, and the small pictures of them, are kept where other accounts can't open them; what 1.2.6 had saved in the shared folder is removed and read again when you ask for it. Turning the background service on or off also means that pictures and documents have to be read again. Settings now says plainly that everyone with an account on the PC can search file names while the service is on.
- **Android:** finds up to 100,000 files and folders, keeps your list between visits, speaks seven languages, and Back closes the open file before it leaves a folder. The ✕ in the search box really empties it, and an empty search still says so when you come back from another tab. Messages such as "Path copied" now show over an open file instead of behind it.
- **`ThatOneFile --cli` asks the running app or service,** so it answers at once and finds the text already read from your files. The switches in the window don't change what it finds.
- **Uninstalling with "Yes" removes the data of every account on the PC.** `/REMOVEDATA` does the same for a silent uninstall.

## 1.2.6 (2026-12-25)

For Windows, macOS and Linux. The Android app stays at 1.2.5 for now.

- **Batch Rename.** Rename many files at once with rules, see the new names first, and undo it afterwards. The basic version is free: 50 files at a time. It never replaces another file, and it names every file it could not rename.
- **Drag files out of ThatOneFile (Windows).** Drag results into File Explorer or another program. The left button copies; with the right button, Windows asks whether to copy, move or make a shortcut. `Shift` moves, `Alt` makes a shortcut and `Esc` cancels. Selected files go together.
- **Drag onto a folder in the list (Windows).** It moves the files there, or copies them with `Ctrl`.
- **Similar images (Windows).** Find pictures that look alike, not only exact copies. Finding them, and deleting one at a time, is free.
- **Safer Cleanup.** Every group of duplicates keeps one proven copy. "Leftovers" no longer lists data of apps you still have, and a folder that is merely called Trash is left alone.
- **More private on shared PCs (Windows).** The background service no longer changes files, and it only shows people files they could open themselves.
- **Better search.** Searches ignore accents (`cafe` finds `café`), your saved filters work, and results that only look alike are marked as such. A search that can't be answered now says why. `content:`, `ocr:` and `fuzzy:` can no longer be one side of a `|`; write `(red | blue) content:sky` instead.
- **Truer Disk Usage.** Files with several names count once, and files kept online only count as the space they really take.
- **Keyboard and screen reader support** in results, menus, Disk Usage and Diagnostics, and buttons that are easier to read.
- **Calmer motion, and a setting for it.** Settings, Appearance, Animations: Normal, Faster or Minimal.
- **Settings has a side list you can resize,** and narrow windows keep every filter in reach in a `…` menu.
- **Linux: starts on Ubuntu 22.04 and Debian 12 too.** Folders left out by their full path stay out, on macOS as well.
- **Updates and uninstalling.** An update now brings the `t1f` command along from this version on, and the uninstaller asks before it removes your index and settings.
- **More is part of T1F Plus from this version.** Two things that were free until now are paid: searching the text inside files (`content:`), and cleaning up build caches and junk files in bulk. So are Batch Rename without limits and bulk cleaning of similar images. Each has a free 14-day trial that starts when you first use it. Commercial licenses include them.

## 1.2.5 (2026-12-23)

- **Thumbnail Grid selection & multi-select:** Clicking a photo now selects it with a clear border and checkmark even with **Overlay Names** and **Compact edge-to-edge** turned on. Supports Ctrl+Click toggle, Shift+Click / Shift+Arrows ranges, drag-box marquee selection, Ctrl+A, multi-file Ctrl+C, multi-file Delete, and a multi-select right-click menu.
- **Reliable hover tooltips:** Replaced flaky native tooltips on toolbar buttons with a custom tooltip that appears reliably on every button as you sweep across the toolbar.
- **Virtualized 66k+ grid & session restore:** Huge folders now scroll smoothly via sparse 500-item paging with a floating position pill (e.g. `A · 2,249 / 66,455`), preserve your position when resizing or toggling layout modes, and restore your search, view, sort order, and scroll position when reopening ThatOneFile.
- **Faster thumbnail loading:** Direct Windows WIC JPEG thumbnail encoding on a dedicated STA worker pool, parallel 4×12 viewport-prioritized batch loading (POST /file/thumbs/batch), a larger RAM cache (8,192 entries / 128 MB), a persistent SQLite disk thumbnail cache (data/thumb_cache.db, up to 30,000 entries / 512 MB), and a server-side search order cache.
- **Safer Escape key:** Pressing Escape now closes open menus/modals and deselects files instead of closing or hiding ThatOneFile.

## 1.2.4 (2026-12-23)

- **One-click "Files" button next to "Folders"** across desktop, browser search, and Android so you no longer have to open the search box menu to show files only.
- **No more hanging on Android or mobile browsers:** Android file scanning now runs off the main UI thread in native code, results load in pages instead of all at once, sorting and filtering large libraries is instant, and the mobile browser app yields smoothly while scanning.
- **Reliability & polish:** Cleaned up compiler, linter, and static-analysis findings across the Rust codebase, plus a small fix for the Windows app bundle and smoke tests.

## 1.2.3 (2026-12-22)

- **Open in Explorer goes inside the folder.** On a folder it used to open the one above it. Files still open their folder with the file selected.
- **New: T1F Plus**, $2 a month or $20 a year for each computer. These three tools were free until now and are part of Plus from this version:
  - reading the text in pictures (Windows)
  - recycling or hardlinking many duplicates at once (finding them, and recycling one at a time, is still in the free version)
  - cleaning up the folders uninstalled apps leave behind (Windows)
- **Try each one free for 14 days.** The trial starts when you click it, with no card and no account.
- **Commercial licenses include everything in Plus.** The price is the same: $5 a month or $50 a year.
- **Buying is simpler.** The plan turns on by itself after you pay, and stays up to date while your subscription runs. Before, you had to paste a key from an email.

## 1.2.2 (2026-12-22)

- **New logo.** A 1 with a magnifying glass at its foot, in the app, the taskbar, the installer and the phone app.
- **Delete and copy like in File Explorer.** `Delete` hands the file to Windows, with its own prompt and Recycle Bin. `Ctrl+C` copies the file itself, ready to paste into a folder or an email.
- **Results that keep up.** New, deleted and moved files show up in open results within seconds, also on network drives.
- **Less memory, better answers.** Snapshots are read straight from disk, searches read exactly what you typed, and hard links and moved-in folders are followed.
- **Safer cleanup.** Files are compared in full before a duplicate is recycled, and folders are no longer called safe to clean when they are not.
- **A smoother app.** Menus and dialogs settle in and out, opening a folder in the Space Map zooms into its tile, and an empty search says what may be limiting it. All of it is off when your system shows no animations.
- **Many fixes** in Spotlight, QuickLook, content search in Office files and PDFs, the background service, the installer, macOS, Linux and the Android app.
- **Android:** the app has a new signing key, so uninstall the old version first, then install this one.

## 1.2.1 (2026-12-20)

- **Taskbar & notification tray icon fix:** Fixed Windows icon resource loading so the taskbar button, window chrome, and notification-area tray icon always display the ThatOneFile icon instead of falling back to a generic icon or blank slot.
- **Explorer restart recovery:** The notification-area tray icon now re-registers automatically after Explorer restarts.
- **Signed releases & verified updates:** Windows x64 and ARM64 installers, portables, and standalone executables are Authenticode-signed by **LUNARWERX LLC**, with detached Ed25519 .sig files and SHA-256 checksums across all desktop builds.

## 1.2.0 (2026-12-20)

- **Cross-platform stability:** Fixed the Unix engine notification hook so Linux and macOS builds stay in sync with the Windows desktop engine.
- **Signed Windows releases:** Windows x64 and ARM64 installers, portable ZIPs, and standalone executables are Authenticode-signed by **LUNARWERX LLC**.
- **Verified auto-updates:** All desktop binaries and tarballs include detached Ed25519 .sig files and SHA-256 checksums.
- **1.84 GB lower peak memory.** Eliminated a per-volume rollup retention spike during disk diagnostics and trimmed binary size by 265 KB.
- **Faster cold startup.** Lazy Spotlight WebView2 initialization, parallel snapshot bootstrap, non-blocking API boot, and lazy UI caches.
- **Security and crypto upgrades.** Patched `libsqlite3-sys` and upgraded `ed25519-dalek` and `sha2`, clearing every Clippy warning and documenting Win32/FFI safety invariants.
- **Grid, Duplicates, and UI polish.** Themed Windows 11 titlebar, faster Grid thumbnails with new hide-tiny and hide-broken image toggles, cancellable lock-free Full SHA-256 duplicate scanning, Spotlight Origin/lazy-load race fixes, Space Map toggle fix, immediate live-index pruning of deleted paths, and Anomalies cold-start fix.

## 1.1.0

- **Real OS shell + category-distinct file-type icons.** Windows Explorer icons are served live via `/file/icon` (with smart fallback to a crisp 24-category vector icon pack for unknown extensions so every row looks sharp instead of a blank sheet).
- **Unified resizable tables everywhere.** Replaced ad-hoc column resizers with a shared `wireResizableTable` primitive across Search List, Disk Usage, Top Culprits, and Web Search — dragging any divider resizes that exact column 1:1 with synced horizontal scrolling and double-click reset.
- **Cleaner submenu navigation.** Reorganized the hamburger menu into compact `View`, `Search & Sort`, `Theme`, and `Tools` submenus powered by a shared flyout/submenu component.
- **Production-hardened v1.1.0.** Includes all holistic audit fixes (strict loopback/allowlist CORS & CSRF protection, USN/snapshot correctness, zero-warning cleanups across Windows, macOS, and Linux, and Ed25519-signed updates across all 5 release targets).

## 0.5.0 (2026-12-19)

- **Parallel OS-native fast scanning.** `getattrlistbulk(2)` bulk reads on macOS (eliminating ~99% of `lstat` calls on APFS), `opendir` + `fstatfs` pseudo-FS filtering + `fstatat(dir_fd)` on Linux, and multi-threaded 3-tier work stealing across all CPU cores.
- **O(1) incremental live updates on macOS &amp; Linux.** No more full-drive rescans on file edits or deletes — creates, modifies, nested subdirs, and deletions update the index and folder sizes in place with burst storm protection.
- **Smart Linux `inotify` watching.** Skips massive build/cache trees (`node_modules`, `.git`, `target`, `.cache`) and handles `ENOSPC` gracefully.
- **Native OS background services.** `--install-service` now installs `ThatOneFileService` on Windows, a `launchd` LaunchAgent on macOS, or a `systemd --user` unit (`Nice=10`, `IOSchedulingClass=idle`) on Linux.
- **Native `.deb` packages &amp; Windows ARM64.** Added `.deb` packages for x64 and ARM64, and a native Windows ARM64 program (Ed25519 signed).
