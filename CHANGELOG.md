# Changelog

All notable changes to AudioHarvester are documented here.

## 1.6.0

### Queue and playlist preview

- Save the download queue and restore pending or failed entries after restarting the application.
- Restore an interrupted download as a waiting queue item when AudioHarvester is restarted.
- Show playlist track durations and the known total duration for the selected tracks.
- Update the saved settings atomically to protect the queue state from partial writes.

## 1.5.9

### Playlist, yt-dlp and accessibility

- Add selection of individual playlist tracks before downloading.
- Show the installed yt-dlp version and provide an update action for supported installation methods.
- Add keyboard shortcuts for starting the queue and focusing the URL field.
- Add an option to automatically remove completed queue entries.
- Update Debian packaging and documentation for the new features.

## 1.5.8

### Interface and translations

- Make the legal notice scrollable and refresh the About dialog layout.
- Improve update status and error messages in German and English.
- Show bilingual update release notes in the selected interface language when both language sections are available.

## 1.5.7

### Fixes and interface

- Fix changelog lookup for installed Debian packages and source checkouts.
- Move **Mehr** before **Beenden** in the top bar.

## 1.5.6

### Fixes and interface

- Make automatic restart after installing an update more reliable and report when relaunch fails.
- Add a **Beenden** button beside Settings.

## 1.5.5

### Fixes and interface

- Save user settings in the XDG configuration directory so installed copies can start without writing to `/usr/share`.
- Declare Python-Markdown as a Debian package dependency.
- Reorganize the main window into a more compact two-column layout.

## 1.5.0

### Updates and interface

- Added a GitHub release checker and Debian package updater.
- Improved the update dialog with readable release notes and version details.
- Moved the application icon and screenshots into `assets/`.
- Updated release and package metadata to version 1.5.0.

## 1.0.0

### New features

- Added a download queue that processes links one after another.
- Added per-link queue status and retry for failed downloads.
- Added support for entering several URLs at once, one URL per line.
- Added customizable yt-dlp filename templates.
- Added German and English interface languages. The selected language is saved.
- Added a settings dropdown for language, audio format, quality, and cover art embedding.
- Added a **More** dropdown for About, legal information, and the changelog.

### Interface and documentation

- Reorganized the main window around downloads, the output folder, controls, and history.
- Added a collapsible log and clearer display of the active download.
- Updated the About dialog to describe the current features in German and English.
- Updated the README and roadmap for the 1.0 feature set.

## 0.9.6

### User interface

- Added an integrated Markdown changelog viewer.
- Added tooltips and icons for common actions.
- Improved button labels, spacing, and visual consistency.

### Code and documentation

- Moved the About, changelog, legal notice, and download worker into separate modules.
- Added automatic yt-dlp detection with local and system-wide fallbacks.
- Updated project documentation and added a `.gitignore` file.

## 0.9.5

### Packaging

- Added a Debian package, desktop launcher, application icon, and menu integration.
- Added `build-deb.sh` with automatic version detection.

### Improvements

- Removed the hardcoded yt-dlp path and improved detection across Linux systems.
- Updated project structure and documentation.

## 0.9

First public release.

- Added MP3, Opus, and M4A audio formats with quality selection.
- Added optional cover art and metadata embedding.
- Added playlist downloads with a choice between the full playlist and one track.
- Added download cancellation, history management, and a custom output folder.
- Added saved settings and XFCE menu integration.

