<p align="center">
  <img src="Mirror_icon.png" width="128" height="128" alt="Mirror icon">
</p>

# Mirror

**Dead-simple drag-and-drop file backup for macOS.**

Mirror keeps your files safe by syncing a source folder to one or more destinations — external drives, network volumes, or anywhere on your Mac. No complicated setup — just real-time progress and clear reporting.

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_1.jpg" alt="Mirror main window — a source folder and two backup drives, with free space on each" width="800">
</p>

---

## Download & Install

→ **[Download the latest release](https://github.com/titleunknown/Mirror-Releases/releases/latest)**

1. Download the latest release and unzip it.
2. Drag **Mirror.app** into your **Applications** folder.
3. Open Mirror, drop a source folder on the left and a destination on the right, and you're ready to sync.

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_2.jpg" alt="Mirror setup — drop a source folder and a destination folder" width="800">
</p>

Requires macOS 14.0 Sonoma or later (including macOS 26 Tahoe), Apple Silicon or Intel.

---

## Features

**Sync**
- Drag-and-drop source and destination folders
- Mirror (exact copy) and Backup (additive) sync modes
- Sync to multiple destinations from one source — optionally copying to two or more drives at the same time to maximize throughput
- Rename and move detection — moved or renamed files are updated in place without re-copying (renames are content-verified before the move)
- Syncs empty folders
- Resumes interrupted large file transfers from where they left off, validating the existing partial against the source before appending

**Tabs & presets**
- The Sync page is tabbed: each tab is its own source, destinations, and options, saved as a sync preset — keep one per backup job and switch between them without losing unsaved edits
- Open saved presets into new tabs, and drag tabs to reorder them. A tab that's syncing shows its progress right on the tab, and when there are more tabs than fit, arrows show how many are out of view
- One sync at a time by default, or allow several tabs to sync simultaneously (Settings)
- Manage Sync Presets shows each preset's folders (with the free space on each drive), settings, schedules and last sync; add a note to tell presets apart, and duplicate one for "same setup, different drive"

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Presets.jpg" alt="Manage Sync Presets — each preset's folders, settings, schedules and last sync" width="800">
</p>

**Drive space**
- Every destination shows how much free space its drive has, refreshed while a sync runs
- No sync runs unless it fits: before copying anything, Mirror adds up what the sync will write to each drive and compares it with the free space right then. A drive without room is skipped and nothing is copied to it (the other destinations still run); if no destination is left, the sync doesn't start. The trial run shows it ahead of time, scheduled syncs follow the same rule and notify you, and History records it

**Trial run — preview before you commit**

Preview every change before a single file is touched: what will be copied, moved, renamed, archived, or removed, per destination. Click a summary chip (Copy, Move, Rename…) to filter the list to just that kind of change. Omit individual files or folders from the run by selecting them and pressing Space — or right-click a destination's tab to skip that destination entirely for this sync (handy when one backup drive isn't connected). Stays fast and responsive even with plans of tens of thousands of changes.

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Trial.jpg" alt="Trial run — every planned change listed before syncing" width="800">
</p>

Rename detection shows exactly what it saves — renamed and moved files are matched to their new names instead of being re-copied:

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Rename.jpg" alt="Trial run — rename detection matching renamed files, 4.94 GB saved" width="800">
</p>

**Progress you can actually see**

Live transfer speed, files completed, data remaining, and time estimate — with pause, resume, and stop at any point.

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Progress_1.jpg" alt="Sync progress — live speed graph and time remaining" width="700">
</p>

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Notification.jpg" alt="Sync complete notification" width="600">
</p>

**Safety**
- Atomic copies — a destination file is replaced only after its new copy is fully written and flushed, so an interrupted or failed sync never damages the previous version
- Removal safety guard — if the source scans as empty (usually an unmounted drive) or a sync would remove a large share of a destination, Mirror warns you right in the trial preview and asks before touching a single file; scheduled runs refuse automatically and notify you. Renamed or moved files are kept in place and aren't counted as removals, so reorganizing a library never looks like a mass deletion
- Choose how removed files are handled: Archive (recoverable in-app), Trash, or Delete
- Optionally keep the previous version of every file a sync overwrites (Archive replaced files), so a bad edit or an accidental rollback is never the only copy left
- Small and large files alike are copied beside the existing copy and swapped in only once complete — a failed copy never leaves a destination with neither version
- Pre-flight check — verifies each destination is reachable and writable before sync starts, catching a destination folder that's been renamed, moved, or deleted (even on a drive that's still connected) instead of silently syncing nothing
- Drives that aren't connected are never forced — Mirror never mounts a network share by itself, so an unreachable server can't stop it opening. A missing source or destination shows as Not available and stays in the preset; a scheduled sync that can't run because its source is missing skips and notifies you
- Disk space check before syncing — a drive without room for what the sync would write is skipped, never half-filled (see Drive space above)
- Graceful handling of disk full and drive disconnect mid-sync, with immediate notification
- Keeps your Mac awake while a sync runs, so an unattended overnight backup isn't cut off by idle sleep (the display can still sleep)
- Quit protection — quitting while any sync is running (including scheduled ones) asks first and stops it cleanly

**Verification**

Confirm your backup actually matches the source: Quick (size check) or Deep — a bit-for-bit integrity check optimized for fast verification of large photo and video libraries. Run it after any sync, or automatically after every sync.

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Verify_2.jpg" alt="Verification — all files verified, per-destination results" width="800">
</p>

**Archive — deleted doesn't mean gone**

Files removed by a sync can be kept in a recoverable archive on the destination drive. Each sync archives into its own dated folder, so a file removed more than once keeps every copy. Browse, search, filter, and restore them — single files or many at once, with the original folder structure preserved, straight back into your source folder (or anywhere else). Restoring over an existing file offers Keep Both or Replace (to the Trash, never a permanent delete). When syncing to multiple destinations, browse each destination's archive separately or all together, and see how much space the archive takes on each drive.

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Archive.jpg" alt="Archive — browse and restore files removed by a sync, with cleanup rules and per-drive size" width="800">
</p>

- **Version history, if you want it:** turn on *Archive replaced files* and a sync that overwrites a changed file keeps the previous version in the archive, in Mirror and Backup modes alike. The trial run tells you how many versions a sync will keep
- **Cleanup rules, both off by default:** keep only the newest N copies of each file, and/or remove files archived more than a set time ago. Cleanup runs after each finished sync and from Clean Up Now; it only ever touches Mirror's own dated archive folders
- **Find Unlisted Files** lists archived files that are on your drives but not in the list (after clearing records, or a History reset)

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Settings_Archive.jpg" alt="Settings → Archive — Archive replaced files, copies limit and age limit" width="700">
</p>

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Trial_Versions.jpg" alt="Trial run — the previous version of 4 changed files will be kept in the archive" width="800">
</p>

**Scheduling**

Run syncs on an interval, at specific times on selected days, or automatically when a drive connects. Every schedule runs a saved preset — so it always backs up the same folders, whatever tabs you have open — in that preset's own tab, and you can have multiple independent schedules. A schedule that can't run (for example, its preset was deleted) is flagged on the Schedule page and notifies you when it comes due instead of silently skipping. Optionally catch up runs missed while the Mac was asleep or Mirror was closed, and allow several schedules to run at once (instead of queuing one at a time), with live progress for each shown right on the Schedule page.

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_Schedule_1.jpg" alt="Add Schedule — interval, specific time, or drive-connect triggers" width="800">
</p>

**History & Reporting**

Every sync is recorded: file counts, transfer sizes, duration, verification results, and any errors — categorized and exportable as plain text or PDF. Stopped syncs show the specific reason ("Drive disconnected", "Disk full", "Stopped manually"). A sync appears in History the moment it starts ("In progress"); if Mirror is quit or the Mac shuts down before it finishes, it's marked "Interrupted" with how far it got — an unfinished backup never goes unrecorded. History can auto-clear by age or count.

<p align="center">
  <img src="Mirror-Screenshots/Mirror_Screenshot_History.jpg" alt="History — full sync record with verification status" width="800">
</p>

**Automation**

A URL scheme works with Stream Deck, Shortcuts, Keyboard Maestro, Alfred, Raycast, and any tool that can open a URL:

```
mirror://sync?preset=Name           — run sync for a preset
mirror://sync?preset=Name&silent=1  — sync without opening the window
mirror://trial?preset=Name          — run a trial sync
mirror://stop                       — stop every running sync
mirror://stop?preset=Name           — stop one preset's sync
mirror://status                     — copy status JSON to clipboard (add ?preset=Name for one preset)
mirror://open                       — bring Mirror to front
```

A sync started by URL runs in that preset's own tab, just like a scheduled sync, and never starts a second sync while another is running (you'll get a message — or a notification with `silent=1` — instead).

**Keyboard Shortcuts**

| Shortcut | Action |
| --- | --- |
| `⌘T` | Run trial sync |
| `⌘↵` | Run sync now |
| `Space` | Omit the selected file or folder (Trial run window) |
| `⌘P` | Pause / resume a running sync |
| `⌘.` | Stop a running sync |
| `⌘,` | Open settings |
| `⌘W` | Close window |

**Exclusions**
- macOS system files excluded by default (.DS_Store, .Spotlight-V100, resource forks, etc.) — the "macOS junk" option, saved with each preset
- Transient database journals excluded along with them — temp files apps create and delete while writing to their databases (e.g. Capture One's `.cosessiondb-journal`, Lightroom's `.lrcat-wal`). They vanish mid-sync causing spurious errors, and restoring one next to a database it doesn't match can corrupt it
- Custom exclusion patterns — exact names, prefixes, or wildcards (e.g. `*.tmp`)

---

## Trial & Licensing

Mirror includes a **7-day free trial** with full functionality.

After the trial, a license is required. Buy one at the **[Faini Made store](https://store.fainimade.com/?buy=mirror)** ($29) — you'll receive a license key by email. To activate, open **Settings → About**, click **Enter License Key**, and paste your key.

Can't find your key? Click **Lost your key?** next to the key field (or use the form on [store.fainimade.com](https://store.fainimade.com/#lost-key)) and every key bought with your email address is sent to you again.

Settings is a sidebar window: General, Sync, Archive, Schedules, Notifications and Exclusions, plus Help and About.

- **One license, two Macs** — each license includes 2 seats
- **Good for life across all 1.x releases** — every 1.x update is free; a new license will be required for 2.0
- **Moving to a new Mac?** Open **Settings → About → Deactivate This Mac** to free a seat, then activate on the new machine
- See the **[Faini Made software policy](https://www.fainimade.com/software-policy)** (also linked from **Settings → About**)
- Activation and deactivation need a brief internet connection; day-to-day use works fully offline

---

## Updates

Mirror updates itself. It checks for a new version once a day, shows what changed, and installs the update when you click **Install Update**. Choose **Mirror › Check for Updates…** to check now. **Settings → About** turns the daily check off, or lets Mirror download and install updates on its own. Updates are signed, and Mirror installs only an update signed by Faini Made.

Coming from 1.0.14 or earlier? Download 1.0.15 from the [Releases page](https://github.com/titleunknown/Mirror-Releases/releases/latest) and install it by hand once. Every update after that installs itself.

---

## Requirements

- macOS 14.0 Sonoma or later (including macOS 26 Tahoe)
- Apple Silicon or Intel Mac
- Full Disk Access recommended for complete access to all files (System Settings → Privacy & Security → Full Disk Access)

---

## Privacy

Mirror runs entirely on your Mac. Your files are never sent to any server. Sync history is stored locally on your Mac. The only network requests Mirror makes are:

- Checking for updates once a day at mirror.fainimade.com (only Mirror's version number is sent; you can turn the daily check off in **Settings → About**)
- Activating, validating, or deactivating your license key with Faini Made's license server at license.fainimade.com — only the license key, the activation ID and this Mac's name are sent, never your files
- Opening purchase or support links in your browser when you click them

---

## Built by

**Faini Made** — [fainimade.com](https://www.fainimade.com)

© 2026 Faini Made. All rights reserved.

---

## Support

For support or licensing questions, get in touch via [fainimade.com](https://www.fainimade.com).
