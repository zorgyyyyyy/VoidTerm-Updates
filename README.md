# VoidTerm for Windows

Manage SSH sessions, transfer files over SFTP, and connect to remote desktops from one app.

**[Download VoidTerm for Windows](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases/latest/download/VoidTerm.Setup.exe)** · [Latest release](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases/latest) · [All releases](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases)

Already installed? Open **Help & Feedback → Check for updates**. Finish active transfers before restarting VoidTerm.

## What's new in [1.1.33](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases/tag/v1.1.33)

- **Browser sign-in prompts** — When VoidTerm detects a sign-in request in a terminal or AI Session, you can review the source and destination. Open the link in VoidTerm, use your default browser, or cancel.
- **SFTP sync** — Push checks file contents even when sizes match. Pull asks before replacing matching local files. Switching direction keeps your folder choices.
- **Browser fixes** — Failed requests no longer clear the tab list. SSH routing changes stay on the intended tab, and locking VoidTerm hides the browser.
- **Connection fixes** — Split SSH panes display output more reliably. Closing a connecting pane or RDP tab cleans up the connection. RDP retries use the updated password and avoid duplicate saved sessions.
- **Server stats** — Fixed missed initial readings and monitoring that restarted on non-SSH tabs.

Find the full changelog under **Help & Feedback → Changelog**.

## Which file should I download?

| File | When to use it |
| --- | --- |
| [`VoidTerm.Setup.exe`](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases/latest/download/VoidTerm.Setup.exe) | Recommended for online installation. The small setup downloads and verifies the latest stable Windows release. |
| [`VoidTerm-Update-1.1.33.exe`](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases/download/v1.1.33/VoidTerm-Update-1.1.33.exe) | Full installer for version 1.1.33. Run it directly for offline installation. |
| `latest.yml` and `.blockmap` | VoidTerm downloads these automatically when needed. |

## Installing offline

To use the custom setup screens offline, download both executables from the **same [release](https://github.com/zorgyyyyyy/VoidTerm-Updates/releases)** and put them in the same folder. Run `VoidTerm.Setup.exe`. When it cannot check GitHub, setup verifies the matching installer against its built-in checksum and installs that version.

If a release's files were replaced, download both files again. If you already have that version installed, run setup manually to get the replacement.

## About this repository

This public repository distributes official Windows installers and automatic update files. VoidTerm's source code is maintained in a separate private repository.
