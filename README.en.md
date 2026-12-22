# E.Sync

**[Русский](README.md)**

A backup program for Windows 10 and 11 that keeps damaged files out of your backups. It copies folders from your computer to a router's network disk (Keenetic, Asus or any other at `\\router\share`), to a removable disk, to Yandex Disk and to Google Drive. Previous versions of changed and deleted files are not overwritten: they go to an archive of old versions. If a file does get damaged, E.Sync finds a good copy of it in another backup or on any drive of the computer and puts it back.

**[Download E.Sync](https://github.com/predteche/E.Sync/releases/latest)** — `ESync-Setup-X.Y.Z.exe`. No administrator rights needed to install.

![Settings](img/settings-en.webp)

## Why

E.Sync is a backup program: it keeps an up-to-date copy of your folders in one to three places, keeps old versions of files, and copies on a schedule or right after changes. While waiting, only the tray icon is left; the window and the copying give the memory back to the system when they close.

What sets it apart from an ordinary sync is the file check. Files get damaged for different reasons: the disk starts failing, a USB stick was pulled out during a write, a copy broke off halfway, the router briefly returned an error. The name and size are the same, but the file no longer opens. An ordinary sync does not notice and will copy the damaged file over the good backup next time. E.Sync checks photos, videos, documents and archives by their structure: a damaged file from the computer does not get into the backup, a damaged backup copy is replaced with the good file, and if the file is damaged everywhere, the program searches all drives for a good copy.

## Features

**Tasks.** A task is one folder on the computer and up to three backup locations: a network share, a removable disk, a folder on another disk, Yandex Disk or Google Drive. You can have as many tasks as you like. Exclusions are file masks (`*.tmp`, `~$*`) and folders; folders are easy to pick with checkboxes from a tree.

**An existing backup.** If an old backup is already on the disk, E.Sync compares it with the computer and copies only what is missing or changed. Files that exist only in the backup are never touched: you can keep there what is no longer on the computer.

**Old versions.** Before a file in the backup is updated, or a file deleted on the computer is removed from the backup, E.Sync moves the previous version to the `_E.Sync\versions\<date_time>\` archive on the same backup. You decide how much to keep: no longer than N days, no more than N versions of one file, no more than N GB. The archive is ordinary folders, so a file can be taken out with Explorer too.

**Schedule.** On chosen weekdays or days of the month. On a chosen day copying starts when the computer is idle (no mouse or keyboard for 15 minutes), 10 minutes after start-up, or under low load. If there was no good moment, the task moves to the next day, up to three times. If the computer was off on that day, the sync runs after it is switched on.

**Yandex Disk and Google Drive.** A cloud is a backup location just like a network share or a removable disk: the same files go to the chosen cloud folder, along with old versions (`_E.Sync/versions`) and removed damaged files (`_E.Sync/broken`). The cloud's own desktop app is not needed; E.Sync talks to the cloud itself. You sign in once in the browser: the program never sees your password, and the sign-in key is stored encrypted on the computer. By default the cloud folder is named after the source folder on the computer; you can rename it. After each file is uploaded, E.Sync compares its checksum with the file on the computer and uploads it again if they differ. Checking a cloud backup compares checksums from the file list without downloading anything, so it takes minutes, not hours.

- **Yandex Disk** gives E.Sync access to the whole Disk: you can pick any folder and connect to a backup that is already there — files are matched by checksum without downloading.
- **Google Drive** gives E.Sync access only to the files it created itself. So E.Sync cannot connect to an old backup in Google Drive, and the first sync uploads everything again.

**Watching a folder.** In the “Automatically — when files change” mode E.Sync copies changes 3 minutes after the last edit. If only a little is left to copy at shutdown, up to 200 MB, it finishes; otherwise it copies the rest at the next start.

**Stays out of the way.** Automatic copying waits while a game, a movie or a presentation is full screen, the CPU is above a threshold, the laptop runs on battery or a program from your list is running. “Sync now” always works. You can pause until tomorrow from the tray menu.

**Damaged files.** The check looks at whether a file has its end, whether the sizes of its parts add up and whether its end is filled with zeros. Supported: JPEG, PNG, GIF, HEIC, WEBP, TIFF, RAW from most cameras (CR2, CR3, NEF, ARW, DNG, ORF, RW2, RAF and more), MP4, MOV, MKV, AVI, PDF, Word, Excel and PowerPoint documents, ZIP, 7z, PSD and dozens of other formats. Any file counts as damaged if the disk cannot read it. A damaged file on the computer never overwrites a good backup, and a damaged backup copy is replaced with the good file during sync.

**File check.** On the “Maintenance” tab you can re-read everything: files on the computer are checked by format, backups are also compared with the computer by content. Checking a large archive over the network takes hours, so you can stop it or switch the computer off: next time it continues from the same place. In the task settings the check can run together with the sync: a little every time (5–60 minutes, continuing from the same place), in full every time, every other time, once a week or once a month.

**Restoring files.** Each damaged file is shown as one row in all places at once: on the computer, in each backup, cloud ones included, and wherever the search found it. If a good copy definitely exists, “Fix” or “Fix all” puts it in place of the damaged ones. If there is no good copy, you decide: search all drives, drag a file you found in Explorer, leave it as is, postpone, or delete a file you don't need. A good version can also be dragged from one thumbnail to another right in the window. A replaced damaged file is not lost: from the computer it goes to the Recycle Bin, from backups to the `_E.Sync\broken` folder. E.Sync downloads a good file from the cloud, checks it and puts it in place, and can upload a good file to the cloud from the computer or another backup.

**Suspicious mass changes.** If too many files changed in one run, file contents stopped matching their extensions, or extensions typical of ransomware appeared, E.Sync stops all tasks and writes nothing to the backups until you take a look.

**History and notifications.** The “History” tab lists every sync, check, search and restore with its result. Notifications above the clock appear only when something changed or your help is needed: damaged files were found, a backup is unavailable or full, or it has not been updated for a long time.

## If a file is marked as damaged

The check looks at how the file is built, not at the picture itself. Two things follow from that.

- **A damaged file's preview may look intact.** Windows shows the small picture stored at the start of JPEG and RAW files, or an old one from its cache. A file with a cut-off or zeroed end often looks fine in the preview, so judge the file by its mark, not by the picture.
- **False alarms happen.** Most often a network or cable glitch during the check is to blame: the router briefly returns an empty file or an error. E.Sync re-checks such files at the end of the check and again when the restore window opens. If a file turns out intact, the program warns that the location returned errors: check the router, the disk and the cables. If you are sure a file is fine, click “File is fine”: the mark goes away everywhere and does not come back until the file changes.

## Installing and first run

1. Download `ESync-Setup-X.Y.Z.exe` from the [releases page](https://github.com/predteche/E.Sync/releases/latest) and run it. The program installs to `%LOCALAPPDATA%\Programs\E.Sync`; no administrator rights are needed. A new version installs over the old one, tasks and settings are kept.
2. Click “+ New task”, choose the source folder and a backup location.
3. Click “Sync now”. If the backup is empty, E.Sync copies everything right away. If an old backup is already there, it first compares it with the computer.
4. Turn on “Auto sync” and choose a schedule if copying should happen without you.

Settings and task databases are kept in `%APPDATA%\E.Sync`. A service folder `_E.Sync` with the version archive appears at the root of each backup. Uninstalling never deletes the backups or the `_E.Sync` folders; settings on the computer are removed only if you choose so.

## More

- Dark, light or system theme; Russian and English.
- No ads, no telemetry. E.Sync goes online only for the cloud backups you set up yourself and to check for a new version: with the button in “About” or, if you turn it on in Settings, once a day. Whether to download it is up to you. No network ports stay open: only while you sign in to Google does the program wait about a minute for the browser's reply on `127.0.0.1`.
- Never runs anything from the disks it copies to.
- Free for home use and for educational institutions, fully working without a key. Commercial organizations need a license for a set number of computers: the author sends a key for the computer code, and the program issues a license to the owner from it. The license is saved to a file and works on a new computer without the author and without the internet. All of this is in “About” → “Register ▸”.
- A network share is given as `\\router\share`; no drive letter needed.

## Requirements

Windows 10 or 11, 64-bit. Yandex Disk and Google Drive need an internet connection.

## License

E.Sync is closed-source software. This repository contains the installers, the description and the license.

Free for home (personal, non-commercial) use on any number of your own computers and for educational institutions. Commercial organizations need a license for a set number of computers, via [koluchka.ru](https://koluchka.ru). Full text in [LICENSE.md](LICENSE.md).

© 2026 Predteche · [koluchka.ru](https://koluchka.ru)

If you find the program useful, you can [buy the author a beer](https://koluchka.ru/donate). Thank you!
