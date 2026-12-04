# Changelog

What changed in each version of SwiftTone Audio Converter, newest first.

## [Unreleased]

Nothing yet.

## [1.2.0] - 2026-12-04

### Changed
- Clicking the + in the middle of an empty list now opens your computer's file browser to pick files.
- Updates still download only the small app, except for a copy that is installed where your account cannot write (an all-users install in Program Files on Windows, or the Mac installer package on Mac): that is updated with the full installer.

### Fixed
- Windows: setup no longer fails with "Error opening file for writing" when installing to Program Files. You can now choose to install for just you (no administrator rights) or for all users (Windows asks for permission), and setup checks that it can write to the folder before it starts. If SwiftTone is open, setup closes it for you instead of failing, and the uninstaller does the same.
- Windows: SwiftTone installed in Program Files now updates through the installer (Windows asks for permission) instead of failing to replace itself.

## [1.1.0] - 2026-11-30

### Added
- The Windows installer now includes FFmpeg, so there is nothing else to download. The installer is about 48 MB because of this.
- Windows: SwiftTone installs like a normal program. It gets a Start menu folder with an uninstall shortcut, an optional desktop shortcut, and an entry in Apps & features.
- Windows: "Open with SwiftTone" is available for audio files. Your default player does not change.
- The Windows uninstaller removes everything SwiftTone added, including its FFmpeg copy and the right-click menu.
- Automatic updates. SwiftTone checks GitHub for a newer version at most once a day. You can also click "Check for updates" in the header.
- When an update is ready, a banner offers Update now, Release notes, Skip this version and Later.
- Updates download only the small app (about 5 MB on Windows, 9 MB on Mac), never FFmpeg or the full installer. Every download is checked against a published checksum before it is installed.
- If SwiftTone cannot update itself, for example a Mac copy installed for all users, it opens the Mac installer or the release page instead.
- After an update, SwiftTone shows an "Updated to vX" notice.
- Drop audio or video files, or folders, onto the SwiftTone icon (the Dock or Finder on Mac, or the program or its shortcut on Windows) to open them in SwiftTone. On Mac, "Open With" works too.

### Changed
- If SwiftTone is already open, files sent to it from the right-click menu, "Open with" or an icon drop are added to the open window, which comes to the front. No second window opens.
- Dropping files shows a short message, such as "Added 3 files" or "Skipped 2 files that aren't audio or video". Files that are not audio or video are left out.
- You can drop files while a conversion is running or while settings are open. They wait for the next run.
- An empty list now shows a "Drag audio files or folders here" area.
- The drop highlight now appears above the settings window.

### Fixed
- Windows: if SwiftTone was started as administrator, Windows blocks drag and drop. SwiftTone now explains this. The "Launch SwiftTone" button at the end of the setup wizard starts it normally, not as administrator.

### Notes
- Version 1.0.0 has no updater, so people using it need to install 1.1.0 once by hand. Updates after that install automatically.
- Automatic updates only work for releases that include the published checksum list. Every release made with the release script includes it.
- The Mac version still needs FFmpeg installed separately, for example with Homebrew.
- The app is still not code-signed, so the warning on first open still appears.

## [1.0.0] - 2026-11-24

### Added
- Convert many files at once. Files are converted side by side, using all of your computer's processor cores.
- Ten output formats: MP3, WMA, WAV, FLAC, AAC, M4A, OGG, OPUS, AIFF and ALAC.
- Take the audio out of video files (MP4, MOV, MKV, AVI and WebM).
- Settings for each format: quality or bitrate, sample rate, channels and bit depth.
- Join several files into one file.
- Optional loudness normalization, which evens out how loud the files are.
- Add single files or whole folders, or drag files into the window.
- Remove files or clear the whole list.
- A file list showing length, format, bitrate, size and status for each file, with progress bars for each file and for the whole batch.
- Cancel a conversion, and open the output folder with one click.
- Windows: a right-click menu in File Explorer ("Open in SwiftTone", "Convert to", "Convert all audio in this folder"). Selecting many files gives you one window.
- Mac: one app that runs on both Apple Silicon and Intel Macs.
- Downloads: a Mac installer, a Mac disk image, a Mac zip, a Windows setup wizard (it installs for your account only, so no administrator rights are needed) and a Windows portable zip.

### Notes
- Existing files are never overwritten. A number is added to the name instead, such as "song (1).mp3".
- When you convert a folder, files already in the chosen format are skipped.
- SwiftTone needs FFmpeg. If it is missing, a notice at the top of the window explains how to get it.
- The app is not code-signed or notarized, so your computer shows a one-time warning the first time you open it.

[Unreleased]: https://github.com/EbMrBeb/SwiftTone/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/EbMrBeb/SwiftTone/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/EbMrBeb/SwiftTone/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/EbMrBeb/SwiftTone/releases/tag/v1.0.0
