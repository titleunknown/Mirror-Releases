# Changelog

All notable changes to Mirror. Full notes for each release are in
[`docs/`](docs/) (`release-notes-<version>.md`); downloads are on the
[Releases page](https://github.com/titleunknown/Mirror-Releases/releases).

## 1.0.15 — 2026-12-08

### New
- **Automatic updates.** Mirror checks for a new version one time each day. When there is one, Mirror shows what changed and installs the update when you click **Install Update**. Choose **Mirror › Check for Updates…** to check now. In **Settings › About** you can stop the daily check, or let Mirror download and install updates without asking. Updates come from mirror.fainimade.com and are signed: Mirror installs only an update that Faini Made signed. You install this version (1.0.15) by hand one time. After that, Mirror updates itself.
- **Lost your key?** A link next to each place where you enter a license key opens the Faini Made store, which sends all license keys for your email address to you again.

### Changed
- **Buy a License** opens the new Faini Made store (store.fainimade.com), not Lemon Squeezy. The price and the license terms did not change.
- Settings → Exclusions warns about a custom pattern that cannot match anything: a path (`**/CaptureOne/Cache`) or a `*` that is not at the start before a dot (`*Previews.lrdata`). Mirror only matches one file or folder name: an exact name, the start of a name, or a file type (`*.lrdata`). You cannot add such a pattern, and a saved one shows a warning, with a **Use *.lrdata** button when the meaning is clear. Before, Settings accepted these patterns, they skipped nothing, and a sync could copy thousands of files that you meant to exclude.

### Fixed
- Verification checked the files inside a folder that a custom pattern excludes (for example Lightroom's "Catalog Previews.lrdata" with `*.lrdata`) and reported each one as missing from the destination. It now skips the whole folder, as the sync does.
- Verification reported every file as missing from the destination, and again as an extra file, when the source or destination path went through a symbolic link (for example `/var`, which is `/private/var`).

## 1.0.14 — 2026-12-08

### Changed
- Mirror checks licenses at Faini Made's own license server (license.fainimade.com), not at Lemon Squeezy, which is shutting down. License keys and activated Macs carry over; there is nothing to do. Only the license key, the activation ID and the Mac name are sent. Older versions cannot activate or deactivate a license after March 31, 2027.

## 1.0.13 — 2026-11-27

### Changed
- Small text throughout the app is one point larger (labels, paths, captions, badges, settings descriptions, the trial report and the progress window). Headings and large numbers are unchanged.
- Descriptions, tooltips, help text, alerts, notifications and error messages are rewritten in Simplified Technical English (ASD-STE100): short sentences, one meaning per word, no contractions. Control names did not change.
- User guide: updated for 1.0.13 with new screenshots. The Exclusions section explains how patterns match and which patterns skip Lightroom and Capture One preview caches. Troubleshooting covers NAS dates and NAS snapshots.

### Fixed
- After a sync to some NAS shares (for example a UniFi UNAS over SMB), the next trial run showed every copied file as changed, and Mirror copied it again. The NAS put the time of the copy on each file. Mirror now sets the original modified date after each copy. If a destination cannot keep file dates, the error log shows "File dates not kept" one time for that sync.
- A large file that Mirror resumed after an interrupted sync got the time of the copy as its date, so the next sync copied it again in full. It now keeps the date of the source file.
- Settings → Exclusions scrolls. Before, its content was cut off at the top and bottom of the window. The pane now shows which files Mirror skips every time and which it skips only when macOS junk is on. The old header said that all of them were always excluded. Each kind of file has its own short row, not one long paragraph.
- Mirror skips NAS snapshot folders (Synology `#snapshot`, QNAP `@Recently-Snapshot`, `.snapshot`, `~snapshot`, `.zfs`). On a Synology share with "Make snapshot visible" on, each snapshot was scanned as a full copy of the share, so a 3 TB share could take many times longer to scan and report that it needed 50 TB on the destination. On a NAS destination, Mirror no longer tries to remove these read-only folders. They are skipped whether or not macOS junk is on.
- macOS junk also skips NAS thumbnail and recycle-bin folders (Synology `@eaDir` and `#recycle`, QNAP `@Recycle` and `.@__thumb`).

## 1.0.12 — 2026-11-08

### Fixed
- Changing Sync method, Removed files, Detect renames or macOS junk (or an exclusion pattern or Deep rename comparison in Settings) after a trial run no longer lets Sync now run the old trial plan. For example, a trial run with Delete followed by a switch to Archive could still delete the removed files permanently. A trial run now only counts while everything it was run with is unchanged; otherwise Sync now asks for a new trial run (or rescans first, with Skip trial run warning on).
- History records the method and exclusions a sync actually ran with, even if the panels were changed while it was starting.
- Stopping a verification part way no longer marks the sync as verified in History, shows the partial results as a pass, or sends a "verification passed" notification.
- Cancelling a scheduled sync running alongside others (Allow multiple scheduled syncs to run at once) is recorded as Stopped. It used to be recorded as a successful sync, with the completion sound, a "Sync complete" notification and an archive cleanup.
- Cancelling such a run while it is still scanning no longer sends a "Sync skipped" notification.
- Automatic verification after such a run checks the first destination the sync wrote to, not a destination that was skipped because it was unplugged or out of space.
- Cancelling the scan that Sync now runs when there is no trial run no longer shows an "operation couldn't be completed" alert, and the next scan no longer stays stuck on "Cancelling…" with Cancel greyed out.
- Pressing Trial run (or ⌘T) again while a scan is running no longer starts a second scan that could wipe items you had already deselected in the trial report.
- A schedule that comes due while its preset's tab is in the middle of a trial run no longer starts a second scan on top of it; it runs once the scan finishes. A mirror:// link in that situation reports that another sync is running.

## 1.0.11 — 2026-10-28

### Changed
- Sync page tabs look like folder tabs: the selected tab joins the Source and Destinations panels below it (same background, outline on the top and sides, no line between them); other tabs are flat with a hover highlight. Tabs are slightly larger.
- The progress window's tab strip (shown when several syncs run at once) uses the same look.

### Fixed
- Numbers in the progress window (percentage, sizes, file counts, speed, peak/average, elapsed, time remaining) shifted sideways as their digits changed; they now use fixed-width digits, and sizes keep their trailing zeros ("19.90 GB", not "19.9 GB") so the centered values don't change width.
- The Elapsed line switched fonts when a sync finished.

## 1.0.10 — 2026-10-07

### Added
- A source folder on a drive or share that isn't connected is shown as Not available in the Source panel and kept in the preset, like an unplugged destination. Saving keeps it; reconnecting the drive brings it back on its own, without marking the preset as edited.
- A scheduled sync, or a `mirror://sync` request, that can't start because its source isn't connected now says so: a "Sync didn't run, source not connected" notification (once per scheduled run, following the usual Notifications settings), or an alert for a non-silent request. A source folder that is on a connected drive but can't be opened gets its own message.

### Changed
- Mirror never mounts a network share, and never raises a "problem connecting to the server" alert on its own. Folders on an unmounted drive or share appear as Not available; connect the share in Finder after a restart. Scheduled syncs that need it are skipped until it is connected.
- New small files (under 1 MB) are copied straight into place again, as before 1.0.9. Changed and resumed files keep the write-beside-then-swap route.
- The update alert shows only the new version number and Download Update / Later, not the start of the release notes.
- A tab's tooltip no longer includes the progress percentage.

### Fixed
- Mirror could fail to open at all when a saved network share was unreachable (restoring tabs tried to connect to it on the main thread). It also remounted drives you had ejected.
- 1.0.9 made folders of many small files up to about 1.5 times slower on exFAT drives; back to 1.0.8 speed.
- The Sync page kept a CPU core busy for the whole length of every sync in 1.0.9 (the tab progress wheel animated nonstop); about 11 s of main-thread CPU in a 13 s sync is now about 3 s.
- A new small file that failed partway (disk full, drive disconnect) could be left truncated under its real name; it is now removed.
- A `mirror://sync` request refused for a missing source no longer clears the tab's folders and trial results.

## 1.0.9 — 2026-09-30

### Added
- Free space on every destination row, refreshed while a sync runs. A drive without room for what a sync would write is skipped (the other destinations still run); if nothing is left, the sync doesn't start. Scheduled syncs follow the same rule and notify you; History records it.
- Archive replaced files (Settings → Archive, off by default): a sync that overwrites a changed file keeps the previous version in the archive, in Mirror and Backup modes. The trial run says how many versions will be kept.
- Archive cleanup rules, both off by default: keep only the newest N copies of each file; remove files archived more than a set time ago. Run after each finished sync and from Clean Up Now.
- Archive page: an Archive Settings button in the toolbar, on-disk size per drive, Delete, Clear Records Only / Delete Files Too, Find Unlisted Files, a strip showing the cleanup rules and last cleanup.
- Restore over an existing file offers Keep Both or Replace (to the Trash).
- Settings is a sidebar window: General, Sync, Archive, Schedules, Notifications, Exclusions, Help, About. The separate Schedule Settings window is gone.
- Manage Sync Presets redesigned: folders with free space, settings, schedules and last sync per preset; notes; Duplicate; Open in Tab.
- Sync tabs show progress ("4%" or "Paused") while syncing; edge arrows when tabs are scrolled out of view.
- Average transfer rate in the progress window and in History.
- A link to the Faini Made software policy in Settings → About.

### Changed
- Each sync archives into its own dated folder (`_Mirror_Archive/Archived 2026-09-25 19.30.12/…`), so a file removed more than once keeps every copy. Archives from earlier versions are left alone and are never cleaned up automatically.
- A removed folder is listed in the Archive file by file, each with its size.
- Small files (under 1 MB) are copied beside the existing copy and swapped in only once complete, as large files always were.
- Better contrast, especially in Light mode: darker supporting text, accent-colored text and chips that meet contrast guidelines, solid Trial run and Sync now buttons, a redrawn Settings button in the sidebar.

### Fixed
- Archiving the same file twice deleted the earlier copy.
- "Restore to Original Location" restored to the backup drive, where the next sync archived it again. Restore now starts in the source folder.
- Stopping a sync could leave the last files it archived off the Archive list.
- Windows reopening on the wrong monitor after a display slept or was unplugged; the progress window creeping between syncs.
- The Archive page pushed the window wider than the screen with many destinations.
- A syncing tab gave no visible sign it was syncing.
- Renaming a preset from the Schedule page left an open tab on the old name.

## 1.0.8 — 2026-09-24

### Added
- Mirror keeps the Mac awake while a sync runs (the display can still sleep).
- Every sync appears in History the moment it starts; one cut off by a quit or shutdown is marked "Interrupted" with how far it got.
- Drag tabs to reorder them.

### Changed
- Schedules always run a saved preset, whatever tabs are open. Older "Current task" schedules are flagged and notify you instead of silently doing nothing.
- The "macOS junk" exclusion is saved with each preset.
- `mirror://sync` and `mirror://trial` run the preset in its own tab and never start a second sync while one is running; `mirror://stop` stops every running sync (`?preset=Name` stops one); `mirror://status` accepts `?preset=Name` and lists everything running.
- Quit protection covers concurrent scheduled syncs.

### Fixed
- Scheduled syncs in 1.0.7 could run on a hidden tab, invisibly or not at all.
- A missed schedule caught up at launch could go unrecorded.
- Frosted, unreadable toolbars for trial users on macOS 26 and later.
- Switching tabs marked them as having unsaved changes.

## 1.0.7 — 2026-09-20

### Added
- Tabs on the Sync page: each tab is its own source, destinations and options. One tab syncs at a time by default; "Allow simultaneous syncs across tabs" in Settings runs several.
- A syncing tab shows a progress wheel with its own menu (Show Progress Window, Pause/Resume, Stop) and a banner on its page; the progress window grows tabs when more than one sync runs.
- Drag to reorder destinations.

### Fixed
- The main window stays on its Space when reopened (Dock icon, Spotlight, `mirror://open`).
- "Skip trial run warning" and "Allow simultaneous syncs across tabs" now work.

## 1.0.6 — 2026-08-24

### Added
- A Dock icon badge with live progress for scheduled syncs, even with no window open.
- Percentage and transfer speed per entry in Active Scheduled Syncs.
- A Run Now button on every schedule.
- Automatic verification after concurrent scheduled syncs.
- Optional catch-up of runs missed while the Mac was asleep or Mirror was closed.
- A Schedule Settings window for the scheduler's app-wide options.

## 1.0.5 — 2026-08-18

### Added
- Scheduled syncs can run at the same time (off by default), with live progress for each on the Schedule page.

### Changed
- Backup mode no longer moves a renamed file out of its old spot; it is copied fresh to its new name.

### Fixed
- A destination folder that was renamed, moved or deleted (even on a connected drive) used to report "Complete" with nothing copied. Mirror now stops and says what's wrong.
- Edit Schedule's preset picker no longer breaks when the schedule's preset was renamed or deleted.

## 1.0.4 — 2026-07-31

### Added
- The trial run report is a folder tree with per-folder counts and sizes; omitting a folder omits everything inside it.
- Destinations show which disk they're on, in the list and on the trial report's tabs.
- Drive rotation: a destination whose drive isn't connected is marked "Not available" and kept in the preset. Trial runs and syncs go ahead with what is attached; the drive comes back when plugged in.

## 1.0.3 — 2026-07-26

### Changed
- Trial runs are dramatically faster on large reorganizations (a 78 GB session with 1,376 renamed files previews in seconds). The scan shows what it's working on and can be cancelled.
- Scheduled syncs can run completely in the background, and Mirror can stay running in the Dock with its window closed.
- Progress windows remember their position across displays.

## 1.0.2 — 2026-07-20

### Added
- Skip a destination for one sync from its tab in the trial run window.

### Changed
- The bulk-removal warning no longer counts renamed or moved files as removals, says what would happen to removed files, and appears in the trial run preview.

### Fixed
- Summary chips in the trial run window no longer get squeezed together.

## 1.0.1 — 2026-07-15

### Added
- "Don't bring the sync window to the front" for scheduled syncs.
- Click a summary chip in the trial run preview to filter by that kind of change.

### Changed
- Trash handling on network volumes without a Trash falls back to Archive instead of skipping the removal.

### Fixed
- False "Extra file on destination" warnings when verifying Backup L→R tasks.

## 1.0.0 — 2026-07-13

Initial release: drag-and-drop source and destinations, Mirror and Backup modes, multiple destinations, trial run preview, rename and move detection, resumable large-file copies, atomic copies, removal safety guard, Archive / Trash / Delete handling of removed files, quick and deep verification, scheduling, History with exportable reports, URL scheme, 7-day trial.
