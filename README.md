# Moho Desktop Platform — Releases

This repository hosts official releases for **Moho Desktop Platform**, a local bridge between the Moho web app and hardware devices on your PC (thermal printers, fiscal printers, and more).

## Download

Go to the [Releases](../../releases) page and download the installer for your platform:

| Platform | File |
|----------|------|
| Windows  | `Moho Desktop Platform-x.x.x-Setup.exe` |
| macOS    | `Moho Desktop Platform-x.x.x-x64.dmg` / `arm64.dmg` |
| Linux    | `Moho Desktop Platform-x.x.x.AppImage` |

## Installation

### Windows
Run the `.exe` installer and follow the setup wizard.

### macOS
Open the `.dmg`, drag the app to your Applications folder, and launch it.

### Linux
Make the AppImage executable and run it:
```bash
chmod +x "Moho Desktop Platform-x.x.x.AppImage"
./"Moho Desktop Platform-x.x.x.AppImage"
```

## Auto-update

The app checks for updates automatically on startup. When a new version is available it downloads in the background and shows a banner prompting you to restart and install.

## Uninstall

**Windows** — Use Add/Remove Programs in Windows Settings.

**macOS** — Drag the app from Applications to Trash. Remove app data at `~/Library/Application Support/moho-desktop-platform`.

**Linux** — Delete the AppImage file. Remove app data at `~/.config/moho-desktop-platform`.
