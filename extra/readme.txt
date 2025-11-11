SIGN

WARNING: Use only if you trust the source.
You take full responsibility.

Re-signs application: 
· removes original signature
· removes quarantine
· creates ad-hoc signature

HOW TO USE:
1. Install to /Applications
2. Run: ./sign

MORE USAGE:
./sign # Auto-search: ./ → ../ → /Applications
./sign /path/to/AppName.app # Direct path

ERRORS:
"Apple cannot check..." → Settings > Privacy & Security > Allow
"Application is damaged..." → Remove quarantine from DMG file:
  1. unmount
  2. xattr -cr /path/to/AppName.dmg
  OR xattr -d com.apple.quarantine /path/to/AppName.dmg
  3. Mount and reinstall
