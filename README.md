# invscode

[![Release](https://img.shields.io/github/v/release/peter-hecker/invscode)](https://github.com/peter-hecker/invscode/releases)
[![Docs](https://img.shields.io/badge/docs-English%20%7C%20Deutsch-007acc)](https://peter-hecker.github.io/invscode/)
[![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-blue)](https://github.com/peter-hecker/invscode/releases)

**invscode** (*It's Not VS Code*) is a fast, lightweight, single-binary terminal code editor (TUI) written in Rust with genuine **VS Code ergonomics** — no modal learning curve, no Electron memory footprint, and zero configuration required.

> **Full User Documentation:** [English Docs](https://peter-hecker.github.io/invscode/) · [Deutsche Dokumentation](https://peter-hecker.github.io/invscode/de/) · In-App Reference: `Alt+K` / `Ctrl+K F1` · Manual: `man invscode`

---

## Why invscode?

- **Instant VS Code muscle memory:** Standard `Ctrl`-based shortcuts (`Ctrl+S`, `Ctrl+Z`, `Ctrl+F`, `Ctrl+P`, `Ctrl+D`, `Ctrl+Shift+P`), full mouse support, tabs, split panes, right-click context menus, an interactive in-app **Keyboard Shortcuts Reference** (`Alt+K` / `Ctrl+K F1`), and a live `Ctrl+K` **Which-Key** chord menu.
- **Zero-config Tree-sitter, LSP & optional GitHub Copilot:** Viewport-based Tree-sitter highlighting, **Sticky Scroll**, **Bracket Pair Colorization**, **Unicode & Homoglyph Highlighting**, code folding, interactive multi-tabstop snippets, Emmet — plus safe-by-default lazy-started LSP support (`$PATH`-only discovery by default with opt-in workspace-bounded `allow_local_node_modules`, `F12`, `Shift+F12`, `F2` Rename with revision & workspace-boundary checks, `Ctrl+.` Quick Fix, `Ctrl+Shift+M` Problems, Semantic Tokens) and opt-in **GitHub Copilot** ghost-text inline completions (`@github/copilot-language-server`) with Device-Flow TUI login (`https://`-validated) and automatic `.env`/secret exclusions.
- **Built for local terminals, `tmux`, and SSH:** Native OS clipboard integration with automatic **OSC 52** fallback over SSH/`tmux`, Kitty keyboard protocol support with universal `Ctrl+K` fallbacks, automatic TrueColor/256/16/monochrome adaptation, clean panic-hook terminal restoration, and built-in `--key-check` / `--key-report`.
- **Integrated Terminal, Agent Tabs & Source Control:** Multi-tab bottom PTY terminal (`Ctrl+J`) with bounded output backpressure, non-blocking I/O, and sanitized bracketed paste, plus first-class **Agent CLI Tabs** (`Alt+A` / `Ctrl+K @`) for `agy`, `claude`, `codex`, `gemini`, `opencode`, `aider` or custom `config.toml` profiles (full height or side-by-side Split-View with `@path:line` send-to-agent, 5,000-line scrollback search `Ctrl+F`, and clickable `file:line:col` links) — and a hardened **Source Control sidebar** (`Ctrl+Shift+G`) with live *Staged* / *Modified* / *Untracked* groups, hunk-level patch staging/unstaging in **Side-by-Side Diff** (`Shift+Alt+D`), Commit/Amend (preserving multi-line bodies), non-interactive Push/Pull/Fetch, clickable status-bar **Branch Switcher**, and **Git Commit Log** with commit diffs.
- **Safe & fast:** Atomic user-file saves (preserving permissions & symlinks), overwrite-confirmed Save As, conflict-checked Save All, owner-only (`0700`/`0600`) **Hot Exit** crash-recovery backups, automatic **Local History** snapshots (`Ctrl+K y`, including Replace-in-Files) with live diffs, Save-Conflict comparison, dirty-flag event-loop rendering, event-based file watcher, optional `ripgrep` search acceleration, background Tree-sitter parsing, and automatic **Large File Mode**.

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

See the [Installation Guide](https://peter-hecker.github.io/invscode/getting-started/installation/) for optional LSP servers (`vtsls`, `tsgo`, `@vue/language-server`, `@angular/language-server`, `rust-analyzer`, `gopls`, `pyright`), `@github/copilot-language-server`, `ripgrep`, and formatters (`rustfmt`, `prettier`, `gofmt`, `ruff`).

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
| Open Agent CLI Tab / Send `@path:line` | `Alt+A` / Command Palette | `Ctrl+K @ a` / `Ctrl+K @ s` |
| Copilot Inline Completion (Trigger / Accept / Word) | `Alt+\` / `Tab` / `Alt+→` | — |
| Go to Definition / References / Rename / Quick Fix | `F12` / `Shift+F12` / `F2` / `Ctrl+.` | `Ctrl+K n` / `Ctrl+K ?` |
| Problems Picker / Next & Prev Diagnostic | `Ctrl+Shift+M` / `F8` & `Shift+F8` | `Ctrl+K !` |
| Expand / Shrink Selection & Cursor Undo | `Shift+Alt+Right/Left` / `Ctrl+U` | `Ctrl+K >` / `<` / `u` |
| Multi-Cursor (Next / All / Vertical / Mouse) | `Ctrl+D` / `Ctrl+Shift+L` / `Ctrl+Alt+↑↓` / `Alt+Click` | `Ctrl+K l` |
| Git: Source Control / Side-by-Side Diff / Branches / Log | `Ctrl+Shift+G` / `Shift+Alt+D` / Status Bar | `Ctrl+K g g` / `s` / `k` / `l` |
| Local History (Timeline & Diff/Restore) | Command Palette | `Ctrl+K y` |
| Color Theme Picker (Built-in + Custom JSON/TOML) | `Alt+T` | `Ctrl+K t` |
| Quit (Hot Exit preserves unsaved tabs) | `Ctrl+Q` | — |

---

## Documentation

Browse the complete bilingual user documentation (**English & Deutsch**) with full-text search and auto-generated references:

- **[Getting Started & Installation](https://peter-hecker.github.io/invscode/getting-started/installation/)**
- **[Editing, Multi-Cursor, Smart Select & Snippets](https://peter-hecker.github.io/invscode/guides/editing/)**
- **[Navigation, Workspace & Search](https://peter-hecker.github.io/invscode/guides/navigation-and-search/)**
- **[Language Intelligence (LSP, Tree-sitter & GitHub Copilot)](https://peter-hecker.github.io/invscode/guides/lsp-and-languages/)**
- **[Integrated Terminal, Agent CLI Tabs & Clickable Links](https://peter-hecker.github.io/invscode/guides/integrated-terminal/)**
- **[Source Control, Git & Side-by-Side Diff Workflows](https://peter-hecker.github.io/invscode/guides/git-and-diff/)**
- **[Safety, Hot Exit, Local History & Performance](https://peter-hecker.github.io/invscode/guides/safety-and-performance/)**
- **[Configuration (`config.toml`) & Custom Themes](https://peter-hecker.github.io/invscode/guides/configuration-and-themes/)**
- **[Terminal Compatibility, `tmux` & SSH](https://peter-hecker.github.io/invscode/guides/terminal-compatibility/)**
- **Auto-Generated References:** [Shortcuts](https://peter-hecker.github.io/invscode/reference/shortcuts/) · [Ctrl+K Chords](https://peter-hecker.github.io/invscode/reference/chords/) · [Command Palette](https://peter-hecker.github.io/invscode/reference/commands/) · [Configuration](https://peter-hecker.github.io/invscode/reference/configuration/)
