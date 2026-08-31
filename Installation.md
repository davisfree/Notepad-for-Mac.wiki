# Installation

**Requirements:** macOS 12.0 or later · Apple Silicon or Intel (Universal Binary)

## Option 1: Download the DMG (recommended)

1. Grab the latest `Notepad-*.dmg` from [GitHub Releases](https://github.com/davisfree/Notepad-for-Mac/releases).
2. Open the DMG and drag `Notepad.app` into your **Applications** folder.

> **The build is currently unsigned** (no Apple Developer certificate yet), so Gatekeeper will block the first launch. Either:
>
> - **Right-click** `Notepad.app` in Applications or the Dock → **Open** → confirm **Open** in the dialog, or
> - run in Terminal:
>
> ```bash
> xattr -dr com.apple.quarantine /Applications/Notepad.app
> ```

## Option 2: Build from source

Requires Xcode 15+ and [XcodeGen](https://github.com/yonsm/XcodeGen) (installed automatically via Homebrew if missing):

```bash
git clone git@github.com:davisfree/Notepad-for-Mac.git
cd Notepad-for-Mac

# 1. Generate the Xcode project
./Scripts/setup.sh

# 2. Build (Debug) and run tests
make build
make test

# No Xcode? Build with the bundled swiftc script instead:
./Scripts/dev-build.sh    # → build/Notepad.app (ad-hoc signed, for local use)
```

## Updating

Download the latest DMG from [Releases](https://github.com/davisfree/Notepad-for-Mac/releases) and replace the app in Applications. Your preferences and session backups are kept in `~/Library/Application Support/Notepad/` and are not affected by updating.

## Uninstalling

Delete `Notepad.app` from Applications. To remove all data as well, delete:

```
~/Library/Application Support/Notepad/
```
