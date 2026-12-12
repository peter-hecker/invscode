# Changelog

All notable changes to **invscode** are documented in this file.

## [Unreleased]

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
