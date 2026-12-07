# Text Editor Pro By Professor6T9

**A practical Windows text editor for large files and everyday text-processing work.**

![Text Editor Pro icon]([branding/Professor.png](<a href="https://ibb.co.com/gMd1mBD6"><img src="https://i.ibb.co.com/4Z2yK5jJ/e1657e58-db67-4e92-8866-a752ca11da1f.png" alt="e1657e58-db67-4e92-8866-a752ca11da1f" border="0" /></a>))

Text Editor Pro brings common editing and bulk text tools into one Windows application. Open several documents in tabs, search with regular expressions, bookmark matching lines, clean up lists, sort or remove duplicate entries, and split or merge text files without switching between separate utilities.

**Developer:** Professor6T9  
**Contact:** [Telegram – @Professor6T9](https://t.me/Professor6T9)  
**Current package:** v2.2  
**Platform:** Windows 10/11, 64-bit

---

## Features

### Large-file reading and navigation

- Page-based reading instead of loading the entire file into the editor at once.
- Streaming file scans and a sparse line index for navigation through large files.
- Go to line, move between pages, and jump to the beginning or end of a file.
- A full-file scrollbar for moving through long documents.
- Background processing with progress updates and a cancel option for supported tasks.

The project includes an optional 30 GB scan-and-navigation test. That test is not part of the normal test run and does **not** mean every editing or processing operation has been verified on a 30 GB file. Actual performance depends on the computer, storage space, file structure and operation being performed.

### Find, replace and regular expressions

- Find next and find previous.
- Replace one match or replace all matches.
- Literal-text and regular-expression search modes.
- Match-case, whole-word and wrap-around options in the Find / Replace dialog.
- Highlight matching text, count matching lines and bookmark matching lines.
- Built-in patterns for email addresses, URLs, empty lines and digits.

### Bookmarks

- Bookmark the current line, selected lines or all matching lines.
- Move to the next or previous bookmark.
- Copy, cut, export or delete bookmarked lines.
- Clear all bookmarks or invert the bookmark selection.
- View bookmark counts and page information.

**Clipboard note:** Copying bookmarked text has a 64 MiB safety limit. Use **Export Bookmarked Lines** for larger selections.

### Sorting and duplicate removal

- Sort lines A–Z or Z–A.
- Shuffle lines randomly.
- Sort by line length.
- Remove duplicate lines while keeping the first occurrence.
- Remove duplicates with case-insensitive matching.
- Remove duplicates after trimming whitespace and ignoring case.

### File and text tools

- Remove empty or whitespace-only lines.
- Extract lines that match the current search pattern.
- Remove lines that match the current search pattern.
- Count lines in a file.
- Split a file by line count or by size in MiB.
- Split a file into a chosen number of approximately equal, line-balanced parts.
- Merge multiple input files into one output file.
- Open the folder containing the latest output.

### Encoding

- Detect UTF-8 and UTF-16 little-endian / big-endian text, using a BOM where available and a heuristic for some BOM-less UTF-16 files.
- Handle invalid UTF-8 bytes with a Windows-1252 fallback.
- Convert supported input to UTF-8 or UTF-16 LE / BE.

Encoding detection is not universal. If a file uses a different legacy code page, verify the converted output before replacing or deleting the original.

### Workspace and appearance

- Open multiple files in one window, with up to 16 document tabs.
- Drag and drop files into the application.
- Dark and light themes.
- Show or hide the Quick Tools sidebar.
- Zoom the editor text in or out.
- Line, bookmark and processing information in the status area.
- Draft recovery for supported unsaved editing sessions.

---

## Download and installation

The release package contains two Windows executables:

| File | Use |
|---|---|
| `ProfessorTextEditor_Setup.exe` | Install the application and create shortcuts. |
| `ProfessorTextEditor.exe` | Run the portable version without installing. |

### Install

1. Download the release ZIP and extract it.
2. Close any older running copy of Text Editor Pro.
3. Run `ProfessorTextEditor_Setup.exe`.
4. Follow the installer prompts.
5. Start the application from the Desktop or Start Menu shortcut.

### Portable use

Extract the package and run `ProfessorTextEditor.exe` directly.

No Go installation is needed to run either prebuilt executable. Normal local editing and file-processing tasks do not require an online account.

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + N` | New tab |
| `Ctrl + O` | Open files |
| `Ctrl + S` | Save |
| `Ctrl + Shift + S` | Save As |
| `Ctrl + W` | Close tab |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo document operation |
| `Ctrl + F` | Open Find / Replace dialog |
| `Ctrl + H` | Open Find / Replace dialog with the Replace field focused |
| `F3` | Find next |
| `Shift + F3` | Find previous |
| `Ctrl + G` | Focus the Go to line field |
| `Ctrl + Shift + F2` | Bookmark selected lines, or the current line if nothing is selected |

Some commands are also available from the menu and Quick Tools sidebar.

---

## Build from source

The application uses Go and the native Windows API. The included source build script targets Windows x64.

### Requirements

- Windows 10 or Windows 11, 64-bit.
- Go 1.22 or newer.
- Free disk space for build output and temporary files.

### Build

1. Install Go 1.22 or newer.
2. Extract the repository.
3. Open the `source` folder.
4. Run `Build-Windows.bat`.

The script runs the short Go test suite and builds `ProfessorTextEditor.exe` in the package's parent folder.

You can also run the tests from the `source` folder:

```powershell
go test -short ./...
```

### Optional 30 GB scan test

The repository includes an opt-in test named `TestReal30GB`. It creates a 30,000,000,000-byte temporary text file, scans and indexes its lines, then checks navigation near the end of the file. It is skipped during normal tests.

Run it only when you have enough free disk space and time:

```powershell
$env:PROFESSOR_30GB_TEST = "1"
go test -run TestReal30GB -v
```

This test checks large-file scanning and indexed navigation. It does not benchmark every feature—such as sorting, duplicate removal, regex replacement or editing—at 30 GB.

---

## Important limits and notes

- The line-based engine has an 8 MiB maximum line length. Operations stop safely when a line exceeds this limit.
- Copying bookmarked text to the Windows clipboard is limited to 64 MiB. Export is available for larger selections.
- Some operations need temporary disk space. Keep enough free space on the drive used for the working files and outputs.
- Large-file performance varies with storage speed, available memory, line lengths and the operation selected.
- Encoding detection may not identify every legacy encoding correctly. Check converted files before relying on them.
- Keep a backup of important files, especially before bulk sorting, filtering, replacement or encoding conversion.
- The 30 GB test is opt-in; a successful scan test should not be interpreted as a guarantee that every operation will handle every 30 GB file.

---

## Project layout

```text
.
├── branding/                         Application icon and branding resources
├── installer/                        Windows installer source and bundled executables
├── source/                            Go application source, build script and tests
├── ProfessorTextEditor.exe            Portable Windows application
├── ProfessorTextEditor_Setup.exe      Windows installer
├── README-BANGLA-v2.2.txt             Bengali installation notes
├── INSTALLATION-GUIDE-BANGLA-v2.2.txt Bengali installation guide
├── RELEASE-NOTES-v2.2.txt             Version notes
└── README.md                          Project overview
```

---

## Support and feedback

If you find a bug or have a feature request, include:

- Your Windows version.
- The application version.
- The steps that reproduce the issue.
- The exact error message or a screenshot (remove private file contents first).

**Developer:** Professor6T9  
**Telegram:** [https://t.me/Professor6T9](https://t.me/Professor6T9)

---

## License

No open-source license is included in the v2.2 package. Until a license is added, do not assume that the source code may be copied, modified, redistributed or used commercially without the developer's permission.

---

**Text Editor Pro By Professor6T9**  
*Built for people who work with text.*
