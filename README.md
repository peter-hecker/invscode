# invscode

[![Release](https://img.shields.io/github/v/release/peter-hecker/invscode)](https://github.com/peter-hecker/invscode/releases)
[![Docs](https://img.shields.io/badge/docs-English%20%7C%20Deutsch-007acc)](https://peter-hecker.github.io/invscode/)
[![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-blue)](https://github.com/peter-hecker/invscode/releases)

**invscode** (*It's Not VS Code*) is a fast, lightweight, single-binary terminal code editor (TUI) written in Rust with genuine **VS Code ergonomics** — no modal learning curve, no Electron memory footprint, and zero configuration required.

> **Full User Documentation:** [English Docs](https://peter-hecker.github.io/invscode/) · [Deutsche Dokumentation](https://peter-hecker.github.io/invscode/de/) · In-App Reference: `Alt+K` / `Ctrl+K F1` · Manual: `man invscode`

---

## Why invscode?

- **Instant VS Code muscle memory:** Standard `Ctrl`-based shortcuts (`Ctrl+S`, `Ctrl+Z`, `Ctrl+F`, `Ctrl+P`, `Ctrl+D`, `Ctrl+Shift+P`), full mouse support, tabs, split panes, right-click context menus, an interactive in-app **Keyboard Shortcuts Reference** (`Alt+K` / `Ctrl+K F1`), and a live `Ctrl+K` **Which-Key** chord menu.
- **Zero-config Hybrid Highlighting (100+ languages), LSP & optional GitHub Copilot:** Viewport-based **Tree-sitter** highlighting and AST features (**Sticky Scroll**, **Bracket Pair Colorization**, code folding, symbols, Smart Select, Emmet) for core languages paired with a precompiled pure-Rust **`syntect` (`two-face`)** fallback covering 100+ additional languages (C/C++, C#, Java, Kotlin, Swift, PHP, Ruby, SQL, Dockerfile, Makefile, Nix, Zig, HCL/Terraform, GraphQL, Diff, and more, plus shebang detection), **Unicode & Homoglyph Highlighting**, interactive multi-tabstop snippets — plus safe-by-default lazy-started LSP support (`$PATH`-only discovery by default with opt-in workspace-bounded `allow_local_node_modules`, generic `[lsp.servers.<key>]` for any language and universal LSPs like `typos-lsp`/`harper-ls` with feature routing and configurable `$/cancelRequest` timeouts, `F12`, `Shift+F12`, `Shift+Alt+H` Call Hierarchy, `F2` Rename with revision & workspace-boundary checks, `Ctrl+.` Quick Fix, `Ctrl+Shift+M` Problems, Semantic Tokens, viewport-debounced **Inlay Hints** `Ctrl+K :`, floating **Signature Help** `Ctrl+Shift+Space` / `Ctrl+K (`, and hybrid **LSP Formatting**) and opt-in **GitHub Copilot** ghost-text inline completions plus a compact single-turn **Inline Prompt** overlay (`Ctrl+K + +` via `@github/copilot-language-server --acp`, with Code/Diff preview, atomic undo, and `Ctrl+K +` submenu for Mac/DE keyboards) with Device-Flow TUI login (`https://`-validated), clickable status-bar badge, and automatic `.env`/secret exclusions.
- **Built for local terminals, `tmux`, and SSH:** Native OS clipboard integration (`arboard` without image-decoder bloat) with automatic **OSC 52** fallback over SSH/`tmux` (74 KiB cap), flicker-free **DEC 2026 Synchronized Output**, `XTSHIFTESCAPE` `Shift+Click` capture (`mouse_shift_capture = true`), Kitty keyboard protocol support with German/EU layout handling (`Ctrl+#`, `Ctrl+Shift+7`, AltGr symbols, `Shift+Alt+F`) and universal `Ctrl+K` fallbacks, automatic TrueColor/256/16/monochrome adaptation, clean panic-hook terminal restoration, and built-in `--key-check` / `--key-report`.
- **Integrated Terminal, Project Tasks, Agent Tabs & Source Control:** Multi-tab bottom PTY terminal (`Ctrl+J`) with scrollback-anchored mouse selection (double/triple-click word & logical-line drag, soft-wrap-aware copy, scrollback edge autoscroll, and configurable `copy_on_select` with OSC 52), bounded output backpressure, non-blocking I/O, sanitized bracketed paste, live **OSC 7 CWD tracking**, and **nested-launch forwarding** (`invscode file:line` / `invscode --diff a b` inside embedded terminals opens directly in the parent editor); built-in **Project Tasks & Test Runner** (`Alt+R`, `Ctrl+Shift+B`, `Ctrl+K $ …`) auto-discovering `Cargo.toml`, `package.json` (`npm`/`pnpm`/`yarn`/`bun`), `Makefile`, `justfile`, `go.mod`, `pytest`/`ruff`, and `.invscode/tasks.toml` with **Run Test at Cursor** and automatic compiler/test error jumping (`Alt+F8` / `Ctrl+Shift+M`); first-class **Agent CLI Tabs** (`Alt+A` / `Ctrl+K &`) for `agy`, `claude`, `codex`, `gemini`, `opencode`, `aider` or custom `config.toml` profiles (full height or side-by-side Split-View with `@path:line` send-to-agent, 5,000-line scrollback search `Ctrl+F`, and clickable `file:line:col` links) — and a hardened **Source Control sidebar** (`Ctrl+Shift+G`) with live *Conflicts* / *Staged* / *Modified* / *Untracked* groups, hunk-level patch staging/unstaging in **Side-by-Side Diff** (`Shift+Alt+D` or CLI `--diff`), Commit/Amend (preserving multi-line bodies), non-interactive Push/Push (`--force-with-lease` with confirmation)/Pull/Pull (Rebase)/Sync/Fetch, confirmed single-file & **Discard All** (with `Tab` untracked toggle), **Merge & Rebase** workflows with live `MERGING`/`REBASING`/`CHERRY-PICK`/`REVERTING` Continue/Abort banner, an interactive in-editor **Merge Conflict Action Bar** (`Current` / `Incoming` / `Both`, supporting `diff3`), **Git Stashes** (`push`/`pop`/`apply`/`drop` with live unified diff preview), **Git Tags** (searchable list, lightweight/annotated creation, confirmed delete, single & all-tag push), **Git Worktrees** (list, switch, create & safe/force remove), clickable status-bar **Branch Switcher** (switch, create, rename `-m`, delete `-d`/`-D`, and direct merge), **Undo Last Commit** (soft reset), and **Git Commit Log** with commit diffs, hash copy, cherry-pick, revert, and file restore.
- **Safe & fast:** **Workspace Trust** (untrusted folders open in restricted mode: no Git commands, no project tasks, no agent tabs, no external formatters, no language servers, and no Copilot/ACP until you trust them via the one-time prompt, `Workspace: Manage Folder Trust`, or `Workspace: Trust Folder of Current File` for single/external files), atomic user-file saves (preserving permissions, symlinks, and file encodings across 13 charsets including UTF-8 BOM, UTF-16 LE/BE, Windows-1252/1250/1251, ISO-8859-1/2/15, GB18030, Shift-JIS, EUC-KR with binary detection and clickable status-bar Reopen/Save with Encoding), overwrite-confirmed Save As, conflict-checked Save All, external changes to a modified tab that only mark the tab instead of interrupting your typing (the conflict prompt opens on save or via `File: Resolve External Change…`), owner-only (`0700`/`0600`) **Hot Exit** crash-recovery backups, automatic **Local History** snapshots (`Ctrl+K y`, including Replace-in-Files) with live diffs, Save-Conflict comparison, dirty-flag event-loop rendering, event-based file watcher, a native **Markdown & HTML Reader / Live Preview Tab** (`Alt+P` / `Ctrl+K % p` for live side-by-side preview without saving, `Ctrl+K % v` for current-pane preview, `Ctrl+K % u` / `Reader: Open URL in Reader…` + editable `Ctrl+L` address bar for non-blocking HTTP(S) reading, GFM tables, syntax-highlighted code blocks, clickable `#anchor` & relative links, Back/Forward history, in-page `Ctrl+F` search, `t` / `Ctrl+K 9` Table of Contents, HTML Reader Mode toggle, mouse text selection with `Ctrl+C`/`copy_on_select`, and right-click context menu), windowed SIMD search with **Search in Selection** (`Alt+L`), regex capture-group replace, and **Project-Search Resume**, optional `ripgrep` search acceleration, non-blocking streaming `stdin`, background Tree-sitter parsing, and automatic **Large File Mode**.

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
- **Linux:** x86_64 (`x86_64-unknown-linux-gnu`) and ARM64 (`aarch64-unknown-linux-gnu`), glibc 2.35 or newer (Ubuntu 22.04, Debian 12, Fedora 36 and later)

See the [Installation Guide](https://peter-hecker.github.io/invscode/getting-started/installation/) for optional LSP servers (`vtsls`, `tsgo`, `@vue/language-server`, `@angular/language-server`, `rust-analyzer`, `gopls`, `pyright`), `@github/copilot-language-server`, `ripgrep`, and formatters (`rustfmt`, `prettier`, `gofmt`, `ruff`/`black`, `shfmt`, `taplo`).

---

## Quick Usage

```bash
invscode .                        # Open current workspace (restores previous session)
invscode src/main.rs              # Open a file
invscode src/main.rs:42:10        # Open file directly at line 42, column 10
invscode --diff old.rs new.rs     # Compare two files in Side-by-Side Diff
git diff | invscode -             # Stream piped stdin into a new buffer (non-blocking)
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
| Flash Jump / Flash Select (Visible Panes) | `Alt+J` / `Shift+Alt+J` | `Ctrl+K '` / `Ctrl+K "` |
| Bookmarks (Toggle / Next / Prev / List) | `Ctrl+Alt+K` / `Ctrl+Alt+L` / `Ctrl+Alt+J` / `Ctrl+Alt+B` | `Ctrl+K * m` / `n` / `p` / `b` |
| Save / Save As / Save All | `Ctrl+S` / `Ctrl+Shift+S` / `Ctrl+Alt+S` | `Ctrl+K s` / `Ctrl+K a` |
| Find / Replace in File | `Ctrl+F` / `Ctrl+H` | — |
| Find / Replace in Files (`ripgrep`-accelerated) | `Ctrl+Shift+F` / `Ctrl+Shift+H` | `Ctrl+K /` / `Ctrl+K h` |
| Toggle / Focus File Explorer | `Ctrl+B` / `Ctrl+Shift+E` | `Ctrl+K e` |
| Split Right / Down / Close / Switch | `Ctrl+\` / `Alt+H` / `Alt+X` / `F6` | `Ctrl+K v` / `-` / `x` |
| Markdown / HTML Preview (Side / Tab / URL) | `Alt+P` / `Shift+Alt+P` / `Ctrl+Shift+V` | `Ctrl+K % p` / `v` / `u` |
| Toggle Integrated Terminal | `Ctrl+J` / `Ctrl+\`` | `Ctrl+K ; t` |
| Project Tasks (Run / Build / Re-run / Next Error) | `Alt+R` / `Ctrl+Shift+B` / `Shift+Alt+R` / `Alt+F8` | `Ctrl+K $ r` / `b` / `l` / `n` |
| Open Agent CLI Tab / Send `@path:line` | `Alt+A` / Command Palette | `Ctrl+K & a` / `Ctrl+K & s` |
| Copilot Inline Prompt / Completion (Trigger / Cycle / Word) | `Alt+\` / `Tab` / `Alt+→` | `Ctrl+K + +` / `Space` / `n` / `b` |
| Go to Definition / References / Call Hierarchy / Rename / Quick Fix | `F12` / `Shift+F12` / `Shift+Alt+H` / `F2` / `Ctrl+.` | `Ctrl+K #` / `n` / `?` |
| Trigger Suggest (Autocomplete) | `Ctrl+Space` / `Alt+/` | `Ctrl+K )` |
| Signature Help / Toggle Inlay Hints / Format Document | `Ctrl+Shift+Space` / — / `Shift+Alt+F` | `Ctrl+K (` / `Ctrl+K :` / `Ctrl+K f` |
| Problems Picker / Next & Prev Diagnostic | `Ctrl+Shift+M` / `F8` & `Shift+F8` | `Ctrl+K !` |
| Message / Diagnostic Details & History | Click Status Bar or Gutter `●`/`▲` | `Ctrl+K =` |
| Expand / Shrink Selection & Cursor Undo | `Shift+Alt+Right/Left` / `Ctrl+U` | `Ctrl+K >` / `<` / `u` |
| Mouse Selection (Word / Line / Gutter / Box) | `2×`/`3× Click+Drag` / Gutter Drag / `Shift+Alt+Drag` | `Ctrl+K m` |
| Multi-Cursor (Next / All / Vertical / Mouse) | `Ctrl+D` / `Ctrl+Shift+L` / `Ctrl+Alt+↑↓` / `Alt+Click` & `Alt+Drag` | `Ctrl+K l` / `Ctrl+K 6` `7` |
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

## License

`invscode` is released under the [MIT License](LICENSE). Release archives also contain `THIRD-PARTY-LICENSES.html` with the licence texts of all Rust crates linked into the binary.
