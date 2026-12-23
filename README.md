<p align="center">
  <img src="assets/art-banner.svg" alt="DeepSearch: descend, index, find what was lost" width="100%">
</p>

<p align="center">
  <strong>A fast desktop index of your folders, local and shared.<br>
  Type a few letters and the answer rises from the dark in milliseconds, even from millions of files.</strong>
</p>

<p align="center">
  <a href="#the-ritual">The ritual</a> ·
  <a href="#what-it-can-do">What it can do</a> ·
  <a href="#download">Download</a> ·
  <a href="#guide">Guide</a> ·
  <a href="https://github.com/dohuyhoang93/DeepSearch/releases">Releases</a>
</p>

<p align="center"><img src="assets/art-divider.svg" alt="" width="100%"></p>

> *Every folder is a hall of a very large castle. Most of it has no light. DeepSearch walks the halls once, writes down
> every name it finds, and afterwards it needs no torch: it simply remembers.*

## The ritual

1. **Descend.** Point it at a folder, a drive, or a network share (`\\server\share`). It walks the whole tree once and writes an index.
2. **Remember.** The index lives in a local [`redb`](https://www.redb.org/) database and is held in memory, so a search over millions of files takes tens of milliseconds.
3. **Notice.** Rescan whenever you like: the new index replaces the old one in a single step, and a report tells you what was **added, removed or modified**.

<p align="center">
  <img src="assets/ui-search.png" alt="DeepSearch searching for 'report': results with folder, size and date, and a details pane on the right" width="100%"><br>
  <sub><b>Search.</b> Plain words, in any order, ignoring case and accents; a details pane for the selected result.</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/ui-insights.png" alt="The Insights tab: totals and file types of a folder as bars"></td>
    <td width="50%"><img src="assets/ui-indexing.png" alt="The Indexing tab: an indexed location with Rescan, Changes and Delete"></td>
  </tr>
  <tr>
    <td><sub><b>Insights.</b> File types, years, the largest files and folders, duplicate candidates. Every chart says how much of the data it covers.</sub></td>
    <td><sub><b>Indexing.</b> Add a folder, rescan it, see what changed, or delete its index.</sub></td>
  </tr>
</table>

<sub>The pictures show made-up folders only.</sub>

<p align="center"><img src="assets/art-divider.svg" alt="" width="100%"></p>

## What it can do

- **Instant search.** The index is held in memory. Narrow results with filters: `ext:pdf`, `size:>10MB`, `modified:<30d`, `kind:dir`, `in:projects`, and `"quoted phrases"`. Wildcard and Regex modes are there too. A line under the box explains any mistake in the query.
- **Insensitive to case and diacritics.** `thanh` finds `Thành`.
- **Persistent.** Searches do not need a fresh scan; the index survives restarts.
- **Rescan with a memory.** Each rescan compares the new index with the old one and keeps the last 10 reports per folder (filter and export them). A cancelled rescan keeps the old index and writes no report.
- **Insights.** File types, modification years (odd dates such as 1970 or the future are shown apart, not hidden), largest files and folders, a clickable folder map, and files that share a name and size. *Check contents* hashes the candidates (SHA-256) to prove they are identical; it warns before reading network folders and never deletes anything.
- **Live search.** Search straight inside a folder without indexing it, including the **contents** of PDF, DOCX, XLSX and plain-text files.
- **Export** results to CSV (Excel-friendly) or JSON, streamed, so millions of rows are fine. Names that start with `= + - @` are protected so a spreadsheet does not run them as formulas.
- **Made for long sessions.** Exclusion patterns (`node_modules`, `*.tmp`, `build/cache`), search history, saved profiles, a task bar with pause / resume / cancel, keyboard shortcuts, light and dark themes, English and Vietnamese.
- **Built in Rust** with `rayon` for indexing and searching, and `eframe`/`egui` for the window.

<p align="center"><img src="assets/art-divider.svg" alt="" width="100%"></p>

## Download

Take the latest build from [**Releases**](https://github.com/dohuyhoang93/DeepSearch/releases): `DeepSearch-v1.3.0-rc.1-windows-x86_64.zip` holds a single `DeepSearch.exe`
(Windows, x86-64). Unzip it anywhere and run it; there is no installer.

It looks for its index in this order: the `DEEPSEARCH_DB` environment variable, a `deepsearch_index.redb` next to the executable (portable), then
`<user data folder>\DeepSearch\deepsearch_index.redb`.

> **Upgrading:** version 1.3.0 reads the index of 1.2.1 as it is; file sizes appear after a rescan. Indexes made *before* 1.2.1 (redb 2) are not
> readable, because the database format changed; delete that file and scan your folders again.

## Guide

### 1. Indexing a new folder

1. Open the **Indexing** tab.
2. Choose a folder with **Browse…**, or type a path such as `C:\Users\YourName\Documents` or `\\server\share`.
3. Press **Scan & Index**. The status bar shows the progress. When it ends, the folder appears under *Indexed locations*.

### 2. Searching

1. Open the **Search** tab and tick the locations to search under *Search in*.
2. Type your words. Add filters such as `report ext:pdf size:>1MB modified:<90d`; **Syntax help** lists everything.
3. Press **Search** or `Enter`. The first search after start-up waits for the index to load into memory (the status bar says so); after that, results appear in tens of milliseconds.
4. Select a result to see its details. `Ctrl`/`Shift`-click selects several. **Right-click** (or `Enter`, `Ctrl+Enter`, `Ctrl+C`) opens the file, opens its folder, or copies paths. **Export** saves all results as CSV or JSON.
5. **History** brings back recent searches; **Profiles** saves the current folders, query and match mode under a name.

**Keyboard:** `Ctrl+K` / `Ctrl+F` focus the search box · `↑ ↓ PgUp PgDn` move · `Enter` open · `Ctrl+Enter` open folder · `Ctrl+C` copy paths · `Esc` clear the box.

### 3. Rescan, and what changed

Press **Rescan** next to a location. The scan runs in the background and the new index replaces the old one at the end.
**Changes** then lists what was added, removed or modified in each of the last 10 rescans, with filters and export.

### 4. Insights

Open **Insights**, pick a folder and press **Analyse**. *Check contents* proves that duplicate candidates are really identical.

### 5. Excluding folders

In **Settings → Scanning** list patterns one per line: `node_modules`, `*.tmp` (any depth) or `build/cache` (a path inside the scanned folder).
They apply to the next scan or rescan, which reports how many entries were skipped.

### 6. Deleting an index

On the **Indexing** tab, press **Delete** next to a location and confirm. Only the index is removed, never your files.

<p align="center"><img src="assets/art-divider.svg" alt="" width="100%"></p>

## Roadmap

- [x] Search inside file contents.
- [x] Regular expressions and wildcards.
- [x] Export to CSV and JSON.
- [x] Exclusion patterns.
- [x] Saved search profiles.
- [ ] Live watching of folders for incremental index updates (designed, not implemented).

## License

Copyright 2025 dohuyhoang93. DeepSearch 1.3.0 is released under the [Apache License 2.0](LICENSE).

## Contact

For feedback, suggestions or bug reports, open an issue on this repository, or contact the author directly.

<p align="center"><img src="assets/art-footer.svg" alt="Nothing is lost, only not yet indexed" width="100%"></p>
