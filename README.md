# macOS App to DMG

Simple utility for creating DMG images of macOS applications with minimal styling.

![Screenshot](screenshot.png)

## Usage

```bash
# Clone repository
git clone https://github.com/k1de/macos-app-to-dmg
cd macos-app-to-dmg

# Select application from /Applications
./app-to-dmg

# Or specify path
./app-to-dmg /Applications/MyApp.app
```

DMG will appear on desktop.

## What's inside

**app-to-dmg** — creates DMG with:

-   Automatic size calculation
-   Arrow background (or custom `background.svg` ~640x480)
-   Symlink to `/Applications`
-   `extra` folder (if present)

**extra/sign** — re-signs application:

-   Removes original signature
-   Removes quarantine
-   Creates ad-hoc signature

## Requirements

-   macOS
