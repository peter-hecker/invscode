# Changelog

All notable changes to **invscode** are documented in this file.

## [Unreleased]

## [0.5.0] - 2026-12-17

### Added
- **Optional Zero-Config LSP Client & Workflows:** Lazy-started LSP support with automatic server discovery (`vtsls`, `tsgo`, `typescript-language-server`, `@vue/language-server`, `@angular/language-server`, `rust-analyzer`, `gopls`, `pyright`/`basedpyright`) plus `[lsp.servers]` overrides — delivering type-aware `.` completions, `.d.ts` resolution, atomic single-undo auto-imports, Vue SFC & Angular template multi-server routing, **Go to Definition** (`F12`), **Find All References** (`Shift+F12`), **Symbol Rename** (`F2` / `Ctrl+K n`) with `prepareRename` and multi-file `WorkspaceEdit`, **Quick Fix / Code Actions** (`Ctrl+.` / `Alt+.` / `Ctrl+K ?`), **Hover** (`Ctrl+K Ctrl+I`), live gutter diagnostics with `F8`/`Shift+F8` and **Problems Picker** (`Ctrl+Shift+M` / `Ctrl+K !`), **LSP Semantic Tokens**, and an auto-restart supervisor with status/log inspection.
- **Smart Selection & Cursor Undo:** Expand/shrink semantic selection (`Shift+Alt+Right`/`Left`, `Ctrl+K >`/`<`) via LSP `textDocument/selectionRange`, Tree-sitter AST, and structural fallback — plus **Cursor Undo/Redo** (`Ctrl+U` / `Ctrl+K u`) to revert accidental cursor jumps or `Ctrl+D` steps without mutating text.
- **Interactive Multi-Tabstop Snippets & Emmet:** Full `SnippetSession` with `Tab`/`Shift+Tab` tabstop navigation (`$1 → $2 → $0`), mirrored placeholders, choice stops, nested snippets, and Emmet expansion across HTML, JSX/TSX, Vue, and CSS.
- **Side-by-Side Diff & Save-Conflict Diff:** Split side-by-side diff view (`Shift+Alt+D` / `Ctrl+K g s`) comparing `HEAD` vs. Working Copy with inline word/character highlights, hunk navigation, and undoable revert — plus `Compare with Disk` (`Ctrl+K g c`) for external save conflicts.
- **Hot Exit Crash-Recovery Backups & Local History:** Atomic `.vsctmp` + rename backups for unsaved buffers and untitled scratchpads under `~/.config/invscode/backups/` with automatic crash/SSH-drop recovery and conflict detection, plus automatic deduplicated **Local History** snapshots on save (`Ctrl+K y`) with live unified diff preview and undoable restore.
- **Bracket Pair Colorization & Sticky Scroll:** Depth-colored `()`, `{}`, `[]` matching brackets (TrueColor & 256-color) and clickable **Sticky Scroll** headers (`1..=5` pinned enclosing scopes at the top of the editor).
- **Custom Themes (TOML & VS Code JSON Import):** Drop `.toml` or VS Code `.json` theme files into `~/.config/invscode/themes/` for automatic palette mapping, live preview in `Alt+T`, and reload without restarting.
- **Integrated Terminal Links & Scrollback Search:** Hover-underlined clickable `file:line:col` links (`Ctrl+Click` / right-click → *Open Link*) for compiler, test, and Python/TS stacktraces, plus regex/case/word search (`Ctrl+F` / `Ctrl+K ; /`) across the 5,000-line terminal scrollback.
- **Event-Based File Watcher:** Native `notify` (`FSEvents`/`inotify`) watcher with ~75 ms debouncing for instant background tab reloads, File Explorer/Git status refreshes, and LSP `workspace/didChangeWatchedFiles` notifications.
- **Quality-of-Life & Performance Hardening:** Invisible **Unicode & Homoglyph Highlighting** (ZWSP, NBSP, BiDi overrides, Cyrillic/Greek confusables), automatic **`ripgrep` (`rg`) backend** for fast monorepo searches (`search_backend`), background Tree-sitter parsing for large files (`bg_parse_kb`), clickable status-bar Wrap and Language Mode picker, and zero-syscall render hot paths.
- **User Documentation, In-App Shortcuts Modal & Manpage:** Added a searchable in-app **Keyboard Shortcuts Reference** (`Alt+K` / `Ctrl+K F1`), a bilingual **Astro Starlight** user documentation site (English & Deutsch) deployed to GitHub Pages (`https://peter-hecker.github.io/invscode/`), auto-generated reference tables & TrueColor SVG screenshots (`examples/docgen.rs`), and the `man invscode` manual page bundled in release tarballs and the Homebrew formula.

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
