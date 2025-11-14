================================================================================
macOS APP INSTALLATION GUIDE
================================================================================

This app is not signed with an Apple Developer certificate.
macOS Sequoia 15.1+ blocks unsigned apps by default.
For older versions see the end.

IMPORTANT: Only proceed if you trust the source of this application.

Q: Is this safe?
A: The command only removes the "downloaded from internet" flag.

================================================================================
GENERAL METHOD
================================================================================

1. Try to open app → Error appears
2. System Settings → Privacy & Security
3. Scroll down → Click "Open Anyway"

================================================================================
TERMINAL FIX
================================================================================

1. Move app to /Applications folder
2. Open Terminal and run (Replace "[APP]" with actual app name):

   xattr -cr /Applications/[APP]

3. Launch app normally

Done! Only needed once.

================================================================================
ALTERNATIVE: RE-SIGN APP (if above methods don't work)
================================================================================

1. Open Terminal and run (Replace "[APP]" with actual app name):

   codesign -s - --force --deep /Applications/[APP]

2. Launch app normally

Note: This creates a new ad-hoc signature (overwrites existing if present).

================================================================================
OLDER macOS VERSIONS
================================================================================

macOS Sequoia 15.0 and earlier:
Right-click app → Open → Confirm

================================================================================