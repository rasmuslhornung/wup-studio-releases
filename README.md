# WUP Studio – downloads

Installers and automatic updates for **WUP Studio** by Woodstock Robotics: open a Rhino
`.3dm` wall, floor or roof frame, set openings, sheets and nailing, and export a `.wup`
for the WEINMANN machine, plus workshop drawings.

## Install

Open the [latest release](../../releases/latest) and download the file for your computer:

| Computer | File |
|---|---|
| Windows 10/11 | `WUP.Studio_<version>_x64-setup.exe` |
| Mac (Intel and Apple Silicon) | `WUP.Studio_<version>_universal.dmg` |
| Linux | `.AppImage` or `.deb` |

The installers are not code-signed yet:

- **Windows:** if "Windows protected your PC" appears, click *More info* → *Run anyway*.
- **Mac:** right-click the app and choose *Open* the first time.

## Updates

Installed apps check for new versions when they start and every few hours. When one is
out, a banner offers **Update and restart**; your open project is kept and comes back with
*Resume*. Updates are signed, and the app installs nothing that isn't signed with the
WUP Studio key.

---

This repository holds only the releases, made automatically by the build. The source code
is kept elsewhere. Don't add files here by hand: the app reads `latest.json` from the
newest release.
