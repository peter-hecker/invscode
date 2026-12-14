# Changelog

All notable changes to **invscode** are documented in this file.

## [Unreleased]

## [0.4.0] - 2026-12-14

### Added
- **Integrated Multi-Tab PTY Terminal Panel:** Added a persistent, collapsible bottom terminal panel (`Ctrl+J`, `Ctrl+\``, `Ctrl+K ; …`, or clickable `>_` status bar badge) running `$SHELL` directly in the workspace root with multiple terminal tabs (`+` button, `Ctrl+Shift+\``, middle-click / `×` close, `Ctrl+PageUp/PageDown` tab switching), vertical mouse drag-resize, maximize/restore (`▲`/`▼`), mouse-wheel & `Shift+PageUp/PageDown` scrollback (5,000 lines), drag-to-select & copy (`Ctrl+Shift+C` / right-click context menu), bracketed paste, exit-status footer (`Enter` to restart), `F6` pane/terminal focus cycling, automatic color adaptation (TrueColor / 256 / 16 / monochrome), and `config.toml` options (`terminal_shell`, `terminal_scrollback`, `terminal_height_percent`).
- **Workspace Lifecycle & Git Clone:** Launching with no folder argument now starts cleanly without an open workspace folder (avoiding accidental `$HOME` indexing), with an empty Explorer offering clickable and keyboard-navigable *Open Folder*, *Open Recent*, and *Clone Repository* buttons, plus an async two-step *Git: Clone Repository* workflow and *File: Close Folder* (`Ctrl+K q`) with dirty-tab protection.
- **Top Header Bar & Configurable Explorer Side:** Added a dedicated top header bar displaying the workspace folder name and Git branch, and placed the Explorer sidebar on the right by default with a `sidebar_position` config option and Command Palette toggle (*View: Toggle Explorer Position*).

### Fixed
- **Light+ Contrast, Breadcrumbs & Plain-Text Completion:** Improved Light+ selected-row contrast in Command Palette and list overlays, omitted duplicate filenames from breadcrumbs (hiding the bar when empty), and disabled autocomplete suggestions for unknown plain-text files.

## [0.3.0] - 2026-12-13

### Added
- **Context-Aware Web Autocomplete (HTML, CSS, JSX/TSX):** LSP-free context-aware completions for HTML/JSX tags (including unclosed closing tags), attributes & attribute values, CSS properties & values, embedded `<style>`/`<script>` blocks, hyphenated prefixes (`aria-*`, `data-*`, CSS properties), and automatic triggers on `<`, `/`, `"`, `'`, and `-`.
- **VS Code-Style `Ctrl+K` Chords with Live Which-Key Popup:** Pressing `Ctrl+K` opens a localized (EN/DE), theme-aware Which-Key popup above the status bar offering clean VS Code-style 2-key chords (accepting both plain and Ctrl-held follow-up keys) that work in every terminal regardless of Kitty protocol support or keyboard layout — including `Ctrl+K Ctrl+K` (Command Palette), `Ctrl+K o` (Open Folder), `Ctrl+K c` (Toggle Comment), `Ctrl+K s`/`a` (Save As / Save All), `Ctrl+K f` (Format), `Ctrl+K t` (Theme Picker), `Ctrl+K 0`/`j`/`1`/`2`/`3` (Folding), `Ctrl+K ←/→` (Tabs), `Ctrl+K ↑/↓` (Move Line), `Ctrl+K m` (`ColSel` mode), and a `Ctrl+K g …` Git submenu (`g`/`d`/`n`/`p`/`r`/`b`).
- **Selection Mode (`Ctrl+K Space`) & VS Code Expand Line Selection (`Ctrl+L`):** Added a Selection Anchor mode (`SELECT` badge in status bar) so plain arrow/word/Home/End/Page keys extend selections — including rectangular `ColSel` boxes — even in terminals like macOS Terminal.app that intercept `Shift+Up`/`Shift+Down`, auto-exiting cleanly on Copy, Cut, Edit, tab switch, click, or `Esc`. Remapped `Ctrl+L` to VS Code-standard *Expand Line Selection* (Context Menu remains on Right-Click, `Alt+M`, and `Shift+F10`).
- **Unified `.gitignore` & Workspace Exclude Rules:** File Explorer, Quick Open, Find/Replace in Files, and Workspace Symbols now share a single walker that respects `.gitignore`/`.ignore` even outside Git repositories, supports user-configured `respect_gitignore` and `exclude` globs in `config.toml` (with live reload), and provides a Command Palette toggle (*Files: Toggle Respect .gitignore*).
- **Quick Open & Command Palette Ergonomics:** Added `2× Ctrl+P` (and `Ctrl+K Ctrl+K`) as universal Command Palette triggers, plus seamless switching between Quick Open and Command Palette.
- **Terminal Shortcut Diagnostics (`--key-check` & `--key-report`):** Added an interactive live terminal key tester (`invscode --key-check` with Guided Checklist + Free Key Inspector) and a static terminal compatibility matrix (`invscode --key-report`).

### Fixed
- **macOS Terminal.app Key Encodings:** Native macOS Terminal.app sequences now work directly without custom shortcuts: `Ctrl+Shift+E` (Focus File Explorer via `0x05`/`Ctrl+E`), `Option+Left`/`Option+Right` (`Alt+b`/`Alt+f`), `Shift+F12` (`F17`), and `Shift+F10` (`F15`).

## [0.2.0] - 2026-12-12

### Added
- **CLI & Stdin:** Open files directly at `path:line[:col]`, support `-g`/`--goto`, `--help`, `--version`, `--`, and piped input via `invscode -` (or implicit `stdin`).
- **Word Occurrences & Editor Classics:** Viewport-based word occurrence highlighting (`highlight_occurrences`), Select All Occurrences (`Ctrl+Shift+L`), Jump to Matching Bracket (`Ctrl+Shift+\` / `Alt+%`), Reopen Closed Tab (`Ctrl+Shift+T`), Close Other Tabs, and right-click tab bar context menu.
- **Git Workflow:** Hunk navigation (`Alt+F5` / `Shift+Alt+F5`), interactive Diff Preview (`Alt+D` or click diff gutter) with `Ctrl+Z`-undoable Revert Hunk, inline Git blame (`git_blame`), and a fuzzy Git Changed Files picker (`Ctrl+Shift+G`).
- **Replace in Files & Glob Filters:** Workspace-wide replace (`Ctrl+Shift+H` / `Ctrl+H` in search modal) with inline diff preview, 2-step confirmation (`Alt+A`), include/exclude glob filters (`*.rs, !tests/`), and safe synchronization with open tabs.
- **Configuration & UX:** `.editorconfig` support (`indent_style`, `indent_size`, `tab_width`, `end_of_line`, `trim_trailing_whitespace`), clickable `Spaces`/`Tabs` status indicator & indentation conversion, `Preferences: Open User Settings` with live reload on save, live-preview Color Theme Picker (`Alt+T`), mouse drag-resize for Sidebar and Split divider, and line/case tools (*Sort*, *Deduplicate*, *Join*, *UPPERCASE / lowercase / Title Case*).
- **Robustness & Performance:** Automatic Large File Mode (`large_file_mb = 2` MiB, `>= 50k` lines, or minified single lines), bounded long-line rendering, and an interactive external file conflict prompt (`r: Reload`, `s: Overwrite disk`, `k: Keep edits`).
- **CI & Releases:** Automated GitHub Actions CI, cross-platform macOS & Linux release builds with `SHA256SUMS.txt`, and Homebrew tap publishing.

## [0.1.0] - 2026-12-09

### Added
- Initial release of `invscode`: Rope buffer, multi-cursor & column selection, Tree-sitter syntax highlighting (11+ languages), code folding, lightweight LSP-free autocomplete, File Explorer, Quick Open, Command Palette, Find/Replace, Find in Files, Split View, Breadcrumbs, Overview Scrollbar, Git status & diff gutter, 4 themes, English/German UI, and native + OSC 52 clipboard.
