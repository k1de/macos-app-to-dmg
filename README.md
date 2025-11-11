# macOS App to DMG

Simple utility for creating DMG images of macOS applications with minimal styling.

![Screenshot](screenshot.png)

## Usage

```bash
# Make executable
chmod +x app-to-dmg extra/sign

# Select application from list
./app-to-dmg

# Or specify path
./app-to-dmg /Applications/MyApp.app
```

DMG will appear on desktop.

## What's inside

**app-to-dmg** — creates DMG with:

-   Automatic size calculation
-   Arrow background (or custom `background.svg`)
-   Symlink to `/Applications`
-   `extra` folder (if present)

**extra/sign** — re-signs application:

-   Removes original signature
-   Removes quarantine
-   Creates ad-hoc signature

## Requirements

-   macOS

## License

ISC
