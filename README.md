# VoidTerm updates

Official Windows installers and automatic update files for **VoidTerm** — SSH, SFTP, terminals, and server tools in one app.

## Latest release: 1.1.32

Open the SSH terminal directly in the selected SFTP folder. When you choose a file, VoidTerm opens the terminal in its containing folder.

[View VoidTerm 1.1.32](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases/tag/v1.1.32) · [View all releases](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases)

## Download VoidTerm

**[Download VoidTerm Setup.exe](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases/latest/download/VoidTerm.Setup.exe)** · [View the latest release](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases/latest)

The small custom setup downloads the **latest published stable Windows release** from this repository when you install. It checks the download's size and SHA-256 digest before asking Windows for permission to install.

The setup filename has no app version because it checks for the latest release each time. GitHub displays spaces in the asset name as dots: **VoidTerm.Setup.exe**. The app's installed version is shown inside VoidTerm.

- Keep an internet connection while setup checks for and downloads the latest release.
- Download progress is shown, and you can cancel before installation starts.
- Setup can install VoidTerm or update an existing installation.
- If GitHub is unavailable or verification fails, setup reports the problem instead of running an unverified download.
- Older releases may still have versioned setup filenames.

## Installing offline

Download **VoidTerm-Update-<version>.exe** from a release's **Assets** while online, copy it to the offline PC, and run it directly. This is the full installer and uses the standard installation screens.

To keep the custom setup screens offline, save **VoidTerm Setup.exe** and its matching **VoidTerm-Update-<version>.exe** from the **same release** together in one folder. When the latest-release check is unavailable, setup verifies that matching updater against its built-in checksum. Offline mode installs that downloaded version; it cannot check for a newer one.

If a release's files were replaced, download a fresh matching pair. Do not mix an older setup with a different release's updater.

## Updating inside VoidTerm

Open **Help & Feedback → Check for updates**, download the available update, then restart when prompted. Finish active file transfers before restarting.

If an installer is replaced without changing the app version, an already-installed copy may not offer it as a newer update. Download and run setup manually when needed.

## Which file do I need?

| File | Purpose |
| --- | --- |
| **VoidTerm.Setup.exe** | Small custom web setup; downloads the latest stable release. |
| **VoidTerm-Update-<version>.exe** | Full installer used by the automatic updater; also supports manual/offline installation. |
| **latest.yml** and **.blockmap** | Automatic-update metadata; no need to download these manually. |

See the [release history](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases) for version notes and older downloads. The in-app **Changelog** is under **Help & Feedback**.

## About this repository

This public repository contains release files and update metadata only. VoidTerm's application source is maintained in a separate private repository.
