# invscode

[![Release](https://img.shields.io/github/v/release/peter-hecker/invscode)](https://github.com/peter-hecker/invscode/releases)
[![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-blue)](https://github.com/peter-hecker/invscode/releases)

**invscode** (*It's Not VS Code*) is a fast, lightweight terminal code editor (TUI) written in Rust with genuine **VS Code ergonomics** — no modal Vim learning curve, no Electron memory footprint, and no heavyweight LSP setup required.

---

## Why invscode?

- **Instant muscle memory:** Standard `Ctrl`-based shortcuts (`Ctrl+S`, `Ctrl+Z`, `Ctrl+F`, `Ctrl+P`, `Ctrl+D`, `Ctrl+Shift+P`), full mouse support, tabs, split panes, and right-click context menus right in your terminal.
- **Zero-config, single binary:** Launches instantly with sensible defaults, automatic terminal color adaptation (TrueColor / 256 / 16 / monochrome), and built-in `.editorconfig` support.
- **Built for local terminals, `tmux`, and SSH:** Native OS clipboard integration with automatic **OSC 52** fallback over SSH and `tmux`, plus Kitty keyboard protocol support with universal terminal fallbacks.
- **Fast on big files:** Rope-backed text buffer with automatic Large File Mode that pauses heavy parsing on multi-megabyte or minified files to keep scrolling and editing responsive.

---

## Installation

### Homebrew (macOS & Linux)

```bash
brew install peter-hecker/tap/invscode
```

To upgrade later:

```bash
brew upgrade invscode
```

### Prebuilt Binaries

Prebuilt archives with `SHA256SUMS.txt` are published on the [Releases page](https://github.com/peter-hecker/invscode/releases) for:

- **macOS:** Apple Silicon (`aarch64-apple-darwin`) and Intel (`x86_64-apple-darwin`)
- **Linux:** x86_64 (`x86_64-unknown-linux-gnu`) and ARM64 (`aarch64-unknown-linux-gnu`)

Extract the tarball and place the `invscode` binary somewhere in your `$PATH` (for example `/usr/local/bin` or `~/.local/bin`).

---

## Usage

```bash
invscode .                        # Open current workspace (restores previous session)
invscode src/main.rs              # Open a file
invscode src/main.rs:42:10        # Open file directly at line 42, column 10
git diff | invscode -             # Open piped stdin output in a new buffer
invscode --key-check              # Interactive terminal shortcut tester
invscode --key-report             # Print terminal shortcut compatibility matrix
invscode --help                   # Show all CLI options
```

---

## Features

### Editing & Multi-Cursor
- Familiar CUA editing: `Ctrl+C/X/V/Z/Y/A`, smart `Home`, word navigation, line move (`Alt+Up/Down`), duplicate (`Shift+Alt+Down`), delete line (`Ctrl+Shift+K`), multi-line `Tab`/`Shift+Tab`, and line comment toggle (`Ctrl+/`).
- Auto-indent, auto-closing brackets/quotes (with selection wrapping), matching bracket highlight & jump (`Ctrl+Shift+\`), and word occurrence highlighting.
- Multi-cursor (`Ctrl+D`, `Ctrl+Shift+L`, `Ctrl+Alt+Up/Down`, `Alt+Click`) and rectangular column/box selection (`Shift+Alt+Drag`, `Ctrl+Shift+Alt+Arrows`, or Column Selection Mode).
- Built-in line & text tools in the Command Palette: *Sort Lines (Asc/Desc)*, *Remove Duplicate Lines*, *Join Lines*, *Transform to UPPERCASE / lowercase / Title Case*, and *Convert Indentation (Spaces ↔ Tabs)*.
- External formatter integration (`Shift+Alt+F`) for `rustfmt`, `prettier`, `gofmt`, and `ruff`.

### Navigation, Search & Workspace
- Collapsible `.gitignore`-aware File Explorer (`Ctrl+B`) with file/folder creation, rename, delete, and mouse drag-resize.
- Fuzzy Quick Open (`Ctrl+P`, with `>` commands, `:` line, `@` file symbols, `#` workspace symbols), Command Palette (`Ctrl+K Ctrl+K`, `Ctrl+Shift+P`, `2× Ctrl+P`, or `F1`), **VS Code-style `Ctrl+K` Chords with live Which-Key popup** (`Ctrl+K o` Open Folder, `Ctrl+K c` Comment, `Ctrl+K g …` Git menu, etc.), and Recent Folders (`Ctrl+R`) with session persistence.
- In-file Find & Replace (`Ctrl+F` / `Ctrl+H`) and asynchronous **Find & Replace in Files** (`Ctrl+Shift+F` / `Ctrl+Shift+H`) with Case/Whole-Word/Regex toggles, glob filters (`*.rs, !tests/`), live inline diff preview, and 2-step confirmation.
- Split panes (`Ctrl+\` / `Alt+H`, drag-resizable), Breadcrumbs bar, Overview Scrollbar with cursor/find/git markers, Render Whitespace (`·`/`→`), column rulers (`80`/`120`), indent guides, Word Wrap (`Alt+Z`), clickable `Spaces`/`Tabs` & `LF`/`CRLF` status indicators, *Reopen Closed Tab* (`Ctrl+Shift+T`), and *Close Other Tabs*.

### Syntax, Folding & Lightweight Intelligence (No LSP)
- Viewport-based Tree-sitter syntax highlighting for **Rust, JavaScript, TypeScript, TSX, Python, Go, JSON, TOML, Bash/Shell, HTML, and CSS** — plus Markdown, YAML, and dotfiles/configs (`.gitignore`, `.env`, `.ini`).
- Code folding via Tree-sitter AST, indentation, Markdown sections, and import blocks (`▾`/`▸` gutter icons, click to toggle).
- Fast LSP-free navigation & completion: **Go to Definition** (`F12` / `Ctrl+Click`), **Find All References** (`Shift+F12`), **Document Outline** (`Alt+O`), **Workspace Symbols** (`Ctrl+T`), **Jump History** (`Alt+-` / `Alt+=`), and context-aware autocomplete (buffer words, AST/workspace symbols, keywords, plus HTML/CSS/JSX/TSX tags, attributes, properties & values).

### Integrated Terminal
- Persistent bottom **multi-tab PTY terminal panel** (`Ctrl+J`, `Ctrl+\``, or `Ctrl+K ; …`) running your `$SHELL` directly in the workspace root — keep dev servers, test watchers, and git/build commands running side-by-side with your code.
- Mouse drag-resize on the panel header, maximize/restore toggle (`▲`/`▼`), mouse-wheel & `Shift+PageUp/PageDown` scrollback (5,000 lines), drag-to-select & copy (`Ctrl+Shift+C` / right-click), bracketed paste, and automatic color adaptation across TrueColor / 256 / 16 / monochrome terminals.

### Git Integration
- Current branch in the status bar, file status badges (`M`/`A`/`U`/`D`) in the File Explorer, and live diff gutter (`▎`/`▾`) against `HEAD`.
- Hunk navigation (`Alt+F5` / `Shift+Alt+F5`), interactive **Diff Preview** (`Alt+D` or click the diff gutter) with undoable **Revert Hunk** (`r`, reversible via `Ctrl+Z`).
- Subtle **inline Git blame** on the active line and a fuzzy **Git Changed Files** picker (`Ctrl+Shift+G`).

### Robustness & Safety
- **Large File Mode:** Automatically pauses Tree-sitter parsing, folding, git diff, and auto-completion for files `>= 2 MiB` (configurable), `>= 50,000` lines, or minified single lines, with a manual toggle in the Command Palette.
- **External change protection:** Clean buffers auto-reload cleanly when modified on disk; unsaved buffers open an interactive conflict prompt (`r: Reload`, `s: Overwrite disk`, `k: Keep edits`) and prevent silent overwrites on `Ctrl+S`.

---

## Key Shortcuts

### General, Files & Tabs

| Action | Shortcut |
|---|---|
| Chord Menu (Live Which-Key Popup) | `Ctrl+K` *(e.g. `Ctrl+K o` Open Folder, `Ctrl+K c` Comment, `Ctrl+K g …` Git)* |
| Command Palette | `Ctrl+K Ctrl+K`, `Ctrl+Shift+P`, `2× Ctrl+P`, or `F1` |
| Quick Open (Files / `>` / `:` / `@` / `#`) | `Ctrl+P` |
| Open File / Open Folder / Recent Folders | `Ctrl+O` / `Ctrl+Shift+O` / `Ctrl+R` |
| Save / Save As / Save All | `Ctrl+S` / `Ctrl+Shift+S` / `Ctrl+Alt+S` |
| New Tab / Close Tab / Reopen Closed Tab | `Ctrl+N` / `Ctrl+W` / `Ctrl+Shift+T` |
| Next / Previous Tab | `Ctrl+Tab` / `Ctrl+Shift+Tab` (`Alt+]` / `Alt+[`) |
| Toggle / Focus File Explorer | `Ctrl+B` / `Ctrl+Shift+E` |
| Split Right / Split Down / Close Split / Switch Pane | `Ctrl+\` (`Alt+V`) / `Alt+H` / `Alt+X` / `F6` |
| Toggle / New Integrated Terminal Tab | `Ctrl+J` (`Ctrl+\``) / `Ctrl+Shift+\`` (`Ctrl+K ; …`) |
| Color Theme Picker (Live Preview) | `Alt+T` |
| Context Menu (Explorer, Editor & Tabs) | Right-Click, `Alt+M`, or `Shift+F10` |
| Quit | `Ctrl+Q` |

### Navigation, Search & Git

| Action | Shortcut |
|---|---|
| Find / Replace in File | `Ctrl+F` / `Ctrl+H` (`F3`/`Shift+F3`, `Alt+C/W/R`, `Alt+A`) |
| Find / Replace in Files | `Ctrl+Shift+F` / `Ctrl+Shift+H` (`Tab`: Glob filter, `Alt+A`: Replace All) |
| Go to Line / Column | `Ctrl+G` (`42` or `42:10`) |
| Go to Matching Bracket | `Ctrl+Shift+\` (`Alt+%`) |
| Go to Definition / Find All References | `F12` (`Ctrl+Click`) / `Shift+F12` |
| Document Outline / Workspace Symbols | `Alt+O` / `Ctrl+T` |
| Jump History Back / Forward | `Alt+-` / `Alt+=` |
| Git: Next / Previous Change (Hunk) | `Alt+F5` / `Shift+Alt+F5` |
| Git: Preview Diff & Revert Hunk | `Alt+D` or click diff gutter (`n`/`p`/`r`) |
| Git: Open Changed Files | `Ctrl+Shift+G` |

### Editing, Folding & Multi-Cursor

| Action | Shortcut |
|---|---|
| Undo / Redo | `Ctrl+Z` / `Ctrl+Y` (`Ctrl+Shift+Z`) |
| Trigger Autocomplete | `Ctrl+Space` or `Alt+/` (auto after 2 chars) |
| Format Document | `Shift+Alt+F` |
| Toggle Line Comment | `Ctrl+/` (`Ctrl+_`) |
| Move / Duplicate / Delete Line | `Alt+Up/Down` / `Shift+Alt+Down` / `Ctrl+Shift+K` |
| Expand Line Selection | `Ctrl+L` (press repeatedly to add lines) |
| Selection Mode (Mark — Arrows Select) | `Ctrl+K Space` (works with plain arrows in normal & `ColSel` mode; auto-exits on Copy/Cut/Edit/`Esc`) |
| Add Next / Select All Occurrences | `Ctrl+D` / `Ctrl+Shift+L` |
| Add Cursor Above / Below / Mouse | `Ctrl+Alt+Up/Down` / `Alt+Click` (`Esc` to reset) |
| Column / Box Selection | `Shift+Alt+Drag`, `Ctrl+Shift+Alt+Arrows`, or `Ctrl+K m` + `Ctrl+K Space` + plain arrows |
| Fold / Unfold / Toggle Fold | `Ctrl+Shift+[` (`Alt+{`) / `Ctrl+Shift+]` (`Alt+}`) / `Ctrl+Alt+F` |
| Toggle Word Wrap | `Alt+Z` |

---

## Configuration

`invscode` works out of the box with no configuration file and automatically honors project **`.editorconfig`** files (`indent_style`, `indent_size`, `tab_width`, `end_of_line`, `trim_trailing_whitespace`).

To customize user settings, open the Command Palette (`Ctrl+K Ctrl+K` / `F1`) and run **`Preferences: Open User Settings (config.toml)`** — this creates `~/.config/invscode/config.toml` if needed and **reloads changes live** whenever you save:

```toml
# Color theme: "dark-plus", "one-dark", "nord", "light-plus"
theme = "dark-plus"

# Display language: "en" or "de"
language = "en"

# Indentation & formatting
tab_width = 4
trim_trailing_whitespace = false

# Editor UI
show_sidebar = false
word_wrap = false
indent_guides = true
rulers = [80, 120]
autocomplete = true
breadcrumbs = true
# Whitespace display: "none", "selection", "all"
render_whitespace = "none"
scrollbar = true
highlight_occurrences = true
git_blame = true
# Pause syntax/folding/diff for files >= N MiB (0 disables)
large_file_mb = 2

# Workspace & file discovery
respect_gitignore = true
exclude = []

# Terminal colors: "auto", "truecolor", "256", "16", "none"
color_mode = "auto"

# Integrated Terminal
terminal_shell = ""
terminal_scrollback = 5000
terminal_height_percent = 30
```

### Built-in Themes & Languages

- **Themes:** Dark+ (VS Code), One Dark, Nord, Light+ (VS Code) — preview live with `Alt+T`.
- **UI Languages:** English (default) and German (`Preferences: Next Display Language`).
