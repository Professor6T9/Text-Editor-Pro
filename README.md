# Text Editor Pro for Windows — Large File Editor & Text Processing Tool

<p align="center">
  <a href="https://t.me/Professor6T9">
    <img src="https://i.ibb.co.com/4Z2yK5jJ/e1657e58-db67-4e92-8866-a752ca11da1f.png"
         alt="Text Editor Pro By Professor6T9 — Windows large-file text editor and text-processing tools"
         width="100%">
  </a>
</p>

<p align="center">
  <strong>Text Editor Pro By Professor6T9</strong><br>
  A Windows text editor for large files, search and replace, regular expressions, bookmarks, sorting, duplicate removal, and bulk text processing.
</p>

<p align="center">
  <strong>Version:</strong> 2.3 Performance Preview &nbsp; | &nbsp;
  <strong>Platform:</strong> Windows 10 / 11 (64-bit)
</p>

Text Editor Pro is a Windows desktop text editor built for people who work with large text files, long lists, URLs, logs, and other text-based data. It combines everyday editing with practical tools for finding, replacing, sorting, cleaning, splitting, and merging text.

If you are looking for a **large file text editor**, a **Windows text editor with regex search**, a **bulk text processing tool**, or another option to evaluate alongside **Notepad++** and **EmEditor**, Text Editor Pro is worth trying. Its focus is on bringing common text-processing tasks into one desktop workspace.

**Developer:** Professor6T9  
**Telegram:** [@Professor6T9](https://t.me/Professor6T9)  
**Current release:** v2.3 Performance Preview  
**Platform:** Windows 10 / 11, 64-bit

---

## Why try Text Editor Pro?

Text Editor Pro is intended for workflows where a basic notepad is not enough, but you still want a straightforward Windows application.

- Open and navigate large text files using page-based reading.
- Search and replace text, including regular-expression patterns.
- Highlight search matches and bookmark matching lines.
- Sort lines, remove duplicates, and clean up lists.
- Split a file by size, line count, or a chosen number of parts.
- Merge multiple text files into one output.
- Work with multiple documents in tabs.
- Use the application offline for normal local editing and processing.

### Comparing text editor options?

People searching for a **Notepad++ alternative**, an **EmEditor alternative**, or a **large text file editor for Windows** usually have different needs. Text Editor Pro is another option to evaluate if your work involves large text files and built-in bulk-processing tools.

It is not a drop-in replacement for every feature in Notepad++ or EmEditor, and it is not affiliated with either project. Compare the workflows you rely on and test it with copies of your own files before making it part of your regular setup.

---

## Features

### Large file reading and navigation

- Page-based reading instead of loading the entire file into the editor control at once.
- Streaming scans and a sparse line index for navigating large files.
- Go to line, move between pages, and jump to the beginning or end of a file.
- Full-file scrollbar for navigating long documents.
- Background processing, progress updates, and cancellation for supported operations.

The source package includes an optional 30 GB scan-and-navigation test. This test checks file creation, line scanning, indexing, and navigation near the end of a 30,000,000,000-byte file. It does **not** verify that every editing or processing operation works on every 30 GB file.

### Find, replace, and regular expressions

- Find next and find previous.
- Replace one match or replace all matches.
- Literal-text and regular-expression search modes.
- Match-case, whole-word, and wrap-around options in the Find / Replace dialog.
- Highlight matching text and count matching lines.
- Bookmark lines that match the current search pattern.
- Built-in patterns for common text formats such as email addresses, URLs, digits, and empty lines.

The regular-expression engine uses Go's RE2 syntax. Some features available in other regex engines may not be supported.

### Bookmark manager

- Bookmark the current line, selected lines, or matching lines.
- Move to the next or previous bookmark.
- Copy, cut, export, or delete bookmarked lines.
- Clear all bookmarks or invert the bookmark selection.
- View bookmark counts and page information.

**Clipboard limit:** Copying bookmarked text is limited to 64 MiB for safety. Use **Export Bookmarked Lines** for larger selections.

### Sorting and duplicate removal

- Sort lines A–Z or Z–A.
- Shuffle lines randomly.
- Sort by line length.
- Remove duplicate lines while keeping the first occurrence.
- Remove duplicates with case-insensitive matching.
- Remove duplicates after trimming leading and trailing whitespace.

### File and text processing tools

- Remove empty or whitespace-only lines.
- Extract lines that match the current search pattern.
- Remove lines that match the current search pattern.
- Count lines in a file.
- Split a file by line count.
- Split a file by size in MiB.
- Split a file into a chosen number of approximately equal, line-balanced parts.
- Merge multiple input files into one output file.
- Open the folder containing the latest output.

### Encoding support

- Detect UTF-8 and UTF-16 little-endian / big-endian text using a BOM where available.
- Use a heuristic to identify some BOM-less UTF-16 files.
- Handle invalid UTF-8 bytes using a Windows-1252 fallback.
- Convert supported input to UTF-8 or UTF-16 LE / BE.

Encoding detection is not universal. If a file uses another legacy code page, check the converted output before replacing or deleting the original.

### Multi-tab workspace and appearance

- Open multiple files in one window, with up to 16 document tabs.
- Drag and drop files into the application.
- Switch between Dark and Light themes.
- Show or hide the Quick Tools sidebar.
- Zoom editor text in or out.
- View line, bookmark, and processing information in the status area.
- Recover supported unsaved editing drafts.

---

## Performance update — v2.3

Version 2.3 focuses on reducing avoidable work during large-file processing, with a target configuration of Windows x64, 8 GB RAM, and SSD storage.

- Increased main sequential read/write buffers from 128 KiB to 1 MiB.
- Increased external-sort chunks from 32 MiB to 48 MiB.
- Limited the sort pipeline to a maximum of two concurrent workers (or fewer when `GOMAXPROCS` is lower).
- Precomputed Unicode rune counts for line-length sorting instead of rebuilding rune slices during comparisons.
- Improved case-insensitive duplicate comparison to avoid allocating a lowercase copy for every comparison.
- Added an allocation-free ASCII case-insensitive search path for suitable queries.
- Reduced avoidable byte/string conversions in the UTF-8 line reader.

These are implementation optimizations, not a promise of a fixed speed increase on every computer. Real performance depends on CPU, available memory, SSD throughput, line length, file encoding, and the operation being performed.

### v2.3 benchmark notes

The included microbenchmarks were run in a Linux AMD64 build container using Go 1.23.2 and an AMD EPYC 9V74 CPU. They are not measurements from a typical Windows desktop or a direct end-to-end comparison of the complete application.

| Benchmark | Result in the build environment |
|---|---:|
| 16 MiB sequential scan | 518.90 MB/s |
| ASCII case-insensitive search fast path | 45,176 ns/op; 0 B/op; 0 allocs/op |
| Lowercase-copy search baseline | 204,994 ns/op; 131,072 B/op; 1 alloc/op |

The ASCII search microbenchmark was about 4.5× faster than its lowercase-copy baseline in that environment. Results will vary on other systems.

See [`PERFORMANCE-PROFILE-v2.3.txt`](PERFORMANCE-PROFILE-v2.3.txt) and [`BENCHMARK-RESULTS-v2.3.txt`](BENCHMARK-RESULTS-v2.3.txt) for details.

---

## Download

The v2.3 release package includes two Windows executables:

| File | Description |
|---|---|
| `ProfessorTextEditor_Setup.exe` | Per-user Windows installer |
| `ProfessorTextEditor.exe` | Portable application; no installation required |

Download the ZIP package from the project's **GitHub Releases** section, then extract it before running either executable.

### Install with the setup file

1. Download and extract the release ZIP.
2. Close any older running copy of Text Editor Pro.
3. Run `ProfessorTextEditor_Setup.exe`.
4. Follow the installer prompts.
5. Start the application from the Desktop or Start Menu shortcut.

The installer is designed for a per-user installation and does not require administrator rights. Windows may show an unknown-publisher warning because the executable is not code-signed. Only run a copy obtained from a release source you trust.

### Run the portable version

1. Extract the release ZIP.
2. Run `ProfessorTextEditor.exe` from the extracted folder.
3. Close any older running instance before starting another copy.

No Go installation is required to run the prebuilt Windows executables.

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + N` | New tab |
| `Ctrl + O` | Open files |
| `Ctrl + S` | Save |
| `Ctrl + Shift + S` | Save As |
| `Ctrl + W` | Close tab |
| `Ctrl + F` | Open Find / Replace dialog |
| `Ctrl + H` | Open Find / Replace dialog with the Replace field focused |
