# invscode

[![Release](https://img.shields.io/github/v/release/peter-hecker/invscode)](https://github.com/peter-hecker/invscode/releases)
[![Docs](https://img.shields.io/badge/docs-English%20%7C%20Deutsch-007acc)](https://peter-hecker.github.io/invscode/)
[![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-blue)](https://github.com/peter-hecker/invscode/releases)

**invscode** (*It's Not VS Code*) is a fast, lightweight, single-binary terminal code editor (TUI) written in Rust with genuine **VS Code ergonomics** — no modal learning curve, no Electron memory footprint, and zero configuration required.

> **Full User Documentation:** [English Docs](https://peter-hecker.github.io/invscode/) · [Deutsche Dokumentation](https://peter-hecker.github.io/invscode/de/) · In-App Reference: `Alt+K` / `Ctrl+K F1` · Manual: `man invscode`

---

## Why invscode?

- **Instant VS Code muscle memory:** Standard `Ctrl`-based shortcuts (`Ctrl+S`, `Ctrl+Z`, `Ctrl+F`, `Ctrl+P`, `Ctrl+D`, `Ctrl+Shift+P`), full mouse support, tabs, split panes, right-click context menus, an interactive in-app **Keyboard Shortcuts Reference** (`Alt+K` / `Ctrl+K F1`), and a live `Ctrl+K` **Which-Key** chord menu.
- **Zero-config Tree-sitter & optional LSP:** Viewport-based Tree-sitter highlighting, **Sticky Scroll**, **Bracket Pair Colorization**, **Unicode & Homoglyph Highlighting**, code folding, interactive multi-tabstop snippets, Emmet — plus lazy-started LSP support (`F12`, `Shift+F12`, `F2` Rename, `Ctrl+.` Quick Fix, `Ctrl+Shift+M` Problems, Semantic Tokens) whenever a language server is installed.
- **Built for local terminals, `tmux`, and SSH:** Native OS clipboard integration with automatic **OSC 52** fallback over SSH/`tmux`, Kitty keyboard protocol support with universal `Ctrl+K` fallbacks, automatic TrueColor/256/16/monochrome adaptation, and built-in `--key-check` / `--key-report`.
- **Integrated Terminal & Git Diff:** Multi-tab bottom PTY terminal (`Ctrl+J`) with 5,000-line scrollback search (`Ctrl+F`) and clickable `file:line:col` links (`Ctrl+Click`) — plus live Git gutter, inline blame, undoable Hunk Revert, and full **Side-by-Side Diff** (`Shift+Alt+D`).
- **Safe & fast:** Atomic **Hot Exit** crash-recovery backups, automatic **Local History** snapshots (`Ctrl+K y`) with live diffs, Save-Conflict comparison, event-based file watcher, optional `ripgrep` search acceleration, background Tree-sitter parsing, and automatic **Large File Mode**.

---

## Installation

### Homebrew (macOS & Linux)

Installs both `invscode` and the `man invscode` manual page:

```bash
brew install peter-hecker/tap/invscode
```

Upgrade later:

```bash
brew upgrade invscode
```

### Prebuilt Binaries

Prebuilt archives with `SHA256SUMS.txt` (including `invscode` and `invscode.1`) are published on the [Releases page](https://github.com/peter-hecker/invscode/releases) for:

- **macOS:** Apple Silicon (`aarch64-apple-darwin`) and Intel (`x86_64-apple-darwin`)
- **Linux:** x86_64 (`x86_64-unknown-linux-gnu`) and ARM64 (`aarch64-unknown-linux-gnu`)

See the [Installation Guide](https://peter-hecker.github.io/invscode/getting-started/installation/) for optional LSP servers (`vtsls`, `tsgo`, `@vue/language-server`, `@angular/language-server`, `rust-analyzer`, `gopls`, `pyright`), `ripgrep`, and formatters (`rustfmt`, `prettier`, `gofmt`, `ruff`).

---

## Quick Usage

```bash
invscode .                        # Open current workspace (restores previous session)
invscode src/main.rs              # Open a file
invscode src/main.rs:42:10        # Open file directly at line 42, column 10
git diff | invscode -             # Open piped stdin output in a new buffer
invscode --key-check              # Interactive terminal shortcut tester
invscode --key-report             # Print terminal shortcut compatibility matrix
man invscode                      # Open local manual page
invscode --help                   # Show CLI usage
```

---

## Essential Shortcuts

| Action | Shortcut | Chord Fallback |
| :--- | :--- | :--- |
| Live Chord Menu (Which-Key) | `Ctrl+K` | — |
| Keyboard Shortcuts Reference (In-App) | `Alt+K` | `Ctrl+K F1` |
| Command Palette | `Ctrl+Shift+P` / `F1` / `2× Ctrl+P` | `Ctrl+K Ctrl+K` |
| Quick Open (Files / `>` / `:` / `@` / `#`) | `Ctrl+P` | — |
| Save / Save As / Save All | `Ctrl+S` / `Ctrl+Shift+S` / `Ctrl+Alt+S` | `Ctrl+K s` / `Ctrl+K a` |
| Find / Replace in File | `Ctrl+F` / `Ctrl+H` | — |
| Find / Replace in Files (`ripgrep`-accelerated) | `Ctrl+Shift+F` / `Ctrl+Shift+H` | `Ctrl+K /` / `Ctrl+K h` |
| Toggle / Focus File Explorer | `Ctrl+B` / `Ctrl+Shift+E` | `Ctrl+K e` |
| Split Right / Down / Close / Switch | `Ctrl+\` / `Alt+H` / `Alt+X` / `F6` | `Ctrl+K v` / `-` / `x` |
| Toggle Integrated Terminal | `Ctrl+J` / `Ctrl+\`` | `Ctrl+K ; t` |
| Go to Definition / References / Rename / Quick Fix | `F12` / `Shift+F12` / `F2` / `Ctrl+.` | `Ctrl+K n` / `Ctrl+K ?` |
| Problems Picker / Next & Prev Diagnostic | `Ctrl+Shift+M` / `F8` & `Shift+F8` | `Ctrl+K !` |
| Expand / Shrink Selection & Cursor Undo | `Shift+Alt+Right/Left` / `Ctrl+U` | `Ctrl+K >` / `<` / `u` |
| Multi-Cursor (Next / All / Vertical / Mouse) | `Ctrl+D` / `Ctrl+Shift+L` / `Ctrl+Alt+↑↓` / `Alt+Click` | `Ctrl+K l` |
| Git: Hunk Preview / Side-by-Side Diff / Changed Files | `Alt+D` / `Shift+Alt+D` / `Ctrl+Shift+G` | `Ctrl+K g d` / `s` / `g` |
| Local History (Timeline & Diff/Restore) | Command Palette | `Ctrl+K y` |
| Color Theme Picker (Built-in + Custom JSON/TOML) | `Alt+T` | `Ctrl+K t` |
| Quit (Hot Exit preserves unsaved tabs) | `Ctrl+Q` | — |

---

## Documentation

Browse the complete bilingual user documentation (**English & Deutsch**) with full-text search and auto-generated references:

- **[Getting Started & Installation](https://peter-hecker.github.io/invscode/getting-started/installation/)**
- **[Editing, Multi-Cursor, Smart Select & Snippets](https://peter-hecker.github.io/invscode/guides/editing/)**
- **[Navigation, Workspace & Search](https://peter-hecker.github.io/invscode/guides/navigation-and-search/)**
- **[Language Intelligence (LSP & Tree-sitter)](https://peter-hecker.github.io/invscode/guides/lsp-and-languages/)**
- **[Integrated Terminal & Clickable Links](https://peter-hecker.github.io/invscode/guides/integrated-terminal/)**
- **[Git & Side-by-Side Diff Workflows](https://peter-hecker.github.io/invscode/guides/git-and-diff/)**
- **[Safety, Hot Exit, Local History & Performance](https://peter-hecker.github.io/invscode/guides/safety-and-performance/)**
- **[Configuration (`config.toml`) & Custom Themes](https://peter-hecker.github.io/invscode/guides/configuration-and-themes/)**
- **[Terminal Compatibility, `tmux` & SSH](https://peter-hecker.github.io/invscode/guides/terminal-compatibility/)**
- **Auto-Generated References:** [Shortcuts](https://peter-hecker.github.io/invscode/reference/shortcuts/) · [Ctrl+K Chords](https://peter-hecker.github.io/invscode/reference/chords/) · [Command Palette](https://peter-hecker.github.io/invscode/reference/commands/) · [Configuration](https://peter-hecker.github.io/invscode/reference/configuration/)
