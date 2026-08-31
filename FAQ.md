# FAQ

### Gatekeeper says the app "cannot be opened" / is from an unidentified developer

The build is currently unsigned. **Right-click** `Notepad.app` → **Open** → confirm **Open**, or run:

```bash
xattr -dr com.apple.quarantine /Applications/Notepad.app
```

See [[Installation]] for details.

### The menus show raw localization keys instead of English/Chinese text

This was a packaging bug in releases before **v1.0.3** (a stray `Localizable.strings` file shadowed the localized menu strings). Download **[v1.0.3 or later](https://github.com/davisfree/Notepad-for-Mac/releases/latest)** — it is fixed there.

### Some Chinese files open as garbled text (mojibake)

The auto-detection picked the wrong encoding. Click the encoding name in the status bar, choose the correct one (e.g. **GB18030**) to reopen the file, then save — the chosen encoding is preserved on save.

### A .txt file copied from Windows looks different when opened back on Windows

Make sure the line ending is **CRLF** (click the line-ending indicator in the status bar to convert) and the encoding is **GB18030** or **UTF-8**, then save.

### Where are my preferences and backups stored?

```
~/Library/Application Support/Notepad/
```

Session backups live in the `Backups/` subfolder. Deleting this folder resets the app to a clean state.

### Does the app phone home?

No. File content is never uploaded; session backups stay local; crash reporting is optional and anonymized. See the [Privacy](User-Guide#privacy) section of the User Guide.

### How do I report a bug or request a feature?

- In the app: **Help → Send Feedback…** (email)
- On GitHub: [open an issue](https://github.com/davisfree/Notepad-for-Mac/issues) — include your macOS version and steps to reproduce.
