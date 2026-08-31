# User Guide

Applies to macOS 12.0 and later (Apple Silicon / Intel). For installation, see [[Installation]].

## Quick Start

- **New tab** `⌘N` · **New window** `⇧⌘N` · **Open** `⌘O` · **Save** `⌘S` · **Save As** `⇧⌘S`
- When you open a file, its **encoding** and **line ending** are detected automatically and shown on the right side of the status bar — click either one to change it.
- **Close tab** `⌘W` · **Close window** `⇧⌘W`
- **Auto-save is on by default:** edits are written to a session backup (throttled to ≤ 1s). After a crash or quit, all tabs, content and cursor positions are restored on the next launch.

## Everyday Operations

| Action | How |
| --- | --- |
| Find / Replace | `⌘F` / `⌥⌘F` · `⌘G` next · `⇧⌘G` previous |
| Go to line | `⌃G` |
| Insert date & time | `F5` |
| Zoom | `⌘+` / `⌘-` / `⌘0` (10%–500%) |
| Word wrap | `⌥⌘W` (toggle in the Format menu) |
| Font | Format → Font… (system font panel) |
| Status bar | `⌘/` show/hide |
| Theme | View → Theme: Light / Dark / Follow System |
| Switch tabs | `⇧⌘]` / `⇧⌘[` or click a tab |
| Print / Page Setup | `⌘P` / File → Page Setup… |

Tabs can be dragged to reorder, or dragged out of the window to tear off into a new window. Right-click a tab for Close / Close Others / Close to the Right / Duplicate Tab / Reveal in Finder.

## Encodings & Line Endings

Supported encodings: **UTF-8, UTF-16 LE/BE, UTF-32 LE/BE** (with or without BOM), **GB18030** (GBK/GB2312), **Big5**, **Windows-1252**.

- Encoding is auto-detected on open (BOM + content heuristics). To change it, click the encoding name in the status bar and pick another one — the file **reopens** with the new encoding. Saving keeps the current encoding and the original line-ending format.
- Line endings **LF / CRLF / CR** are detected automatically; click the status bar indicator to convert.

## Large Files

Files over **10 MB** prompt "will be opened read-only". After confirming, the whole file loads read-only and editing/saving is disabled, so your Mac never hangs.

## Auto-Save & Session Recovery

- Session backups are **always active** (regardless of the auto-save setting) and live in `~/Library/Application Support/Notepad/Backups/`.
- The auto-save switch only controls whether edits are written back to the **original file** automatically:
  - **On:** saved files are auto-saved after edits.
  - **Off:** closing a tab/window prompts you to save, per macOS convention.
- Closing a tab normally deletes its backup; quitting the app keeps the backups so the next launch restores your session.

## Printing

File → Print…: the header shows the centered file name, the footer shows "Page X of Y". Printing uses the document's current font, black on white. Page Setup adjusts paper size, orientation and margins.

## Shortcuts App & Touch Bar

- **macOS 13+:** the Shortcuts app offers "Open File with Notepad" and "Create New Text File" actions.
- **Touch Bar** (supported models): New / Open / Save / Find / Word Wrap by default; Cut / Copy / Paste / Undo / Redo while editing.

## macOS Services Menu

Select text in any app → Services → **New Notepad Window with Text** to open a new Notepad document containing the selection.

## Privacy

The app never uploads any file content. Session backups stay on your Mac. Crash logs are optional and anonymized (no file paths or content snippets). See `Docs/Specs/06_RELEASE.md` §6 in the repository for details.
