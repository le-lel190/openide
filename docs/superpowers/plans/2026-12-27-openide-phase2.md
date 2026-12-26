# OpenIDE Phase 2 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Close the gap between the first version and an everyday editor: search and replace across files, untitled/outside files and file operations, editor settings and user key bindings, git, language servers, and two editor groups.

**Architecture:** All new code is in the app crate `openide`. Engines without Rune types (`search.rs`, `text_pos.rs`, `bulk.rs`, `git.rs`, `lsp/`) are unit-tested on their own; each has a view module beside it. Every engine that does IO runs on its own thread, sends results over a channel, calls `Ide::wake_handle()`, and is taken in by a pump in `app::poll`. Anything that writes files for the user goes through one job (`bulk.rs`, `file_ops.rs` or the git worker) during which `pump_watch` leaves the watcher's batches in their channel, so follow mode never takes the user's work for an agent's.

**Tech Stack:** Rust 1.100, edition 2024, Windows first. Rune, `rune-kit`, `rune-theme-opencode`, `rune-fs-watch` at rev `fe9b5cfd5409a32d66958d3ecad4645197ae2c75`. Already there: `ignore` 0.4, `serde_json` 1, `alacritty_terminal`, `portable-pty`, `sysinfo`, dev `tempfile`. New, in `crates/openide/Cargo.toml` only: `regex = "1"` (Task 2; only `regex-automata` is in the tree today) and `lsp-types = "0.97"` (Task 15; it brings `fluent-uri`, `serde_repr` and `bitflags` 1 with it).

**Spec:** `docs/superpowers/specs/2026-12-27-openide-phase2-design.md`

## Global Constraints

From the spec:

- No feature may weaken the first version's rules: keys only in the OS store or a named env var; no key or titled command approves an agent action; the agent stays confined to the folder; unsaved edits are never reloaded, replaced, hidden or closed silently; nothing the user did not ask for writes to disk.
- Replace all, discard and move are destructive: each asks first, and each tells follow mode it was the user (`follow.own` / `follow.learn`) so it is not shown as an agent's change.
- A language server is a program from PATH running in the user's folder: it is started only for a folder the user opened, never because an agent asked, and its stderr never reaches a notice unfiltered.
- No server is downloaded by the app. Git push, pull and merge stay in the terminal.
- Every diff view through `app::new_diff` (Rune bug, see `AGENTS.md`).
- Non-goals: debugger, tasks, notebooks, remote development, settings sync, minimap, breadcrumbs, multi-root workspaces, git push/pull/merge UI, downloading language servers, the extension host.

From the first plan, still binding:

- Every Rune crate uses the same git URL and the same `rev` above. Never `branch = "dev"`.
- The app state struct is `Ide`.
- Every interactive element has a stable Rune key `area/name`. Each UI task lists the keys it added in its report.
- Every headless command and every test sets `OPENIDE_CONFIG_DIR` (tests: a path given to `Ide::new`) to a temp dir and works on a temp fixture folder, never on this repository's files or the developer's real config. A headless check that involves a background thread runs with `--realtime`.
- API keys live only in the OS credential store (service name `openide`) or an environment variable. Never in `config.json`, never in a project folder, never in logs or error text.
- The agent reads and writes only inside the open folder, after resolving links.
- Use rune-kit components; do not rewrite an editor, tree, tabs, diff or markdown view.
- Every user action is a command registered by id in `commands.rs`, using VS Code's command id where one exists. Key bindings, menus, buttons and the command palette call commands by id; none call app functions directly. A command is `fn(&mut Ide)`; what needs a `Tx` is an `app::Effect`.
- Rune API facts are in `AGENTS.md`, `docs/api-index.md` and `docs/kit-api-index.md` of Rune's checkout (`~/.cargo/git/checkouts/rune-*/fe9b5cf/`) and in the table below. Do not guess signatures.

For this plan:

- A file named without a folder is in `crates/openide/src/`; `config.rs`, `tools.rs` and `workspace.rs` are in `crates/openide-agent/src/`.
- The signatures of Rune in this plan were read, not compiled. If one does not hold, fix the use, write the fact in `AGENTS.md`, and say so in the report.
- Only Tasks 2 and 15 edit `Cargo.toml`. No other dependency.
- One commit per task, message as given. No co-author or AI attribution trailer in any commit.
- The app works after every task. Before each commit: `cargo test --workspace`, `cargo clippy --workspace --all-targets` and `cargo fmt --check` pass.
- Each UI task updates `README.md` (feature list, key table, known limits) and adds to `AGENTS.md` what it learned about Rune, in the same commit.
- An old `config.json` without the new fields still loads, with the defaults below. Every new struct in it has `#[serde(default)]`.
- Pumps join `app::poll` with `|`, not `||`.
- `openide.confirm.cancel` (the Cancel button and Escape) forgets whatever a question was about: a task that adds a pending field (`bulk.asked`, `moving`, `scm.discarding`) clears it there and tests that.
- Text that comes from outside (a server, git, a file name) is shown through `agent_panel::visible` or a widget that does not interpret it, and is cut to the limit named here.

## Review Focus

1. A file changed on disk, or has unsaved edits, between the search and Replace All: nothing is overwritten and no unsaved edit is saved; untouched lines keep their own line endings, also in a file that mixes CRLF and LF. (Task 4)
2. Lines with emoji, Thai or CRLF: LSP positions (UTF-16) land on the right bytes for underlines, completion, rename and format. (Tasks 2, 16, 17, 19)
3. A language server that dies, hangs, sends garbage, or answers after the folder or text changed: typing goes on, nothing stale is applied, no process is left behind. (Tasks 15, 17, 19)
4. Git with paths that hold spaces, non-ASCII, a leading `:` or `-`, a folder below the repository's root, or no commit yet: the right file is staged, never another one, and discard never loses unsaved text. (Tasks 12, 13)
5. Untitled documents and files outside the folder: closing, Save All, auto save and restart never lose text, never write into the process's working directory, and the agent's tools cannot reach the file. (Tasks 6, 8, 10)

## Decisions

### What Rune has, and what it lacks

Read at the pinned rev. `[k]` is rune-kit.

| Need | What exists | What the plan does |
|---|---|---|
| Diagnostics underline | `CodeEditor::text_decorations(impl IntoIterator<Item = rune::TextDecoration>)`; `TextDecoration::underline(Range<usize>).wavy().color(Color)`, bytes, paint only `[k]` | use it |
| Gutter bars | `CodeEditor::gutter_line_fills(..)`, `GutterLineFill::new(first, last).left_bar(f32, Color)` `[k]` | use it |
| Popup at the caret | `Cx::caret(&self, key: &str) -> Option<[f32; 4]>` (focused field in window points; the caret moving runs the view again) and `PopupList::anchored_rect(rect, Side, Align, gap)`; the list takes no keyboard focus `[k]` | use them |
| Popup at any text offset | a keyed `TextHighlight` (`TextHighlight::new(range, color).key(..)`) read with `Cx::layout(key) -> Option<[f32; 4]>`; `HoverCard::anchor_rect([f32; 4])`, `.placement(Placement)`, `.build_overlay(k, layer)` `[k]` | use them |
| Text offset under the pointer | `CodeEditor::on_hover_offset(Fn(&mut S, Option<usize>, &mut Tx))`; `CodeEditor::on_input_press(Fn(&mut S, &InputPress, &mut Tx) -> bool)`, `InputPress::glyph_offset()`, `.mods()` `[k]` | use them |
| Keys before the editor | `CodeEditor::on_key(Fn(&mut S, &KeyEvent, &mut Tx) -> bool)` `[k]` | use it |
| Search results, git list | `Tree` + `TreeModel`: `insert_branch`, `insert`, `row(TreeItem)`, `row_el`, `on_open`, `on_toggle`, `on_menu`; `TreeItem::badge`, `.trailing(El)` `[k]` | use it; `TreeModel` has **no remove**, so a changed list is a new model |
| Marking a match in a row | `TreeItem::highlight(query)` marks only the first case-insensitive occurrence | `row_el` with `El::highlight_texts(FnMut(&str) -> I)` and our own range |
| Regex and case toggles | `FindBar::option(El)`; `Button::pressed(bool)` `[k]` | three small `Button`s |
| Replace field in the find bar | **missing** | a `TextInput` row under the bar |
| Regex search | `rune_kit::search::Fold::find` is plain text only | `search.rs` on the `regex` crate, for files and the find bar |
| Find in a list of files, move a folder, copy a folder | **missing** (`Tx::trash_paths` exists) | `search.rs`, `explorer::move_entry` (exists), `file_ops.rs` |
| Tree drag and drop | `Tree::on_drag_payload(Fn(&S, &str) -> Option<DragPayload>)`; `El::on_payload_drop_as::<S, T>(Fn(&mut S, &T, PointerEvent, &mut Tx))`, attached per row in `row_el` `[k]` | use them |
| Files on the clipboard | `Tx::copy_rich(ClipboardContent)`, `ClipboardContent::new(text).with_files(paths)`, `Tx::read_clipboard`, `.files() -> &[PathBuf]` | use them |
| File dialogs | `Tx::open_file`, `Tx::save_file(FileDialogOptions, FnOnce(&mut S, FileDialogResult, &mut Tx))`; fields `directory`, `file_name`. Windows asks before replacing a file (`FOS_OVERWRITEPROMPT`) | use them |
| Two editor groups | `SplitPane::horizontal(ratio, first, second)`; `TabStrip::tear_out(Some(TearOutSpec))`, `.on_tear_move`, `.on_tear_out`, `.build_layered(k, layer)`, `TabDragState::set_incoming(Option<[f32; 2]>)` `[k]` | use them; a tab dropped on another strip of the same window is **not** built in: the drop is found by `Cx::layout` of the other pane |
| One text in two editors | `TextEdit` holds one caret, one selection and `focused` | **not possible** without two buffers: a file is open in one group at a time |
| Editor font, wrap, indent | `CodeEditor::style(TextStyle)`, `.wrap(bool)`, `.indent(IndentStyle)`, `IndentStyle::{Spaces(usize), Tabs}` `[k]` | use them |
| Multi-caret click | `CodeEditor::multi_caret_click(MultiCaretClick::Alt)`; the default is Ctrl+click | set to `Alt`, so Ctrl+click is go to definition |
| Two-step chords (`ctrl+k ctrl+o`) | `App::keymap` ignores keys while nothing has the focus | not supported; a user binding with one is reported |
| Snippets in completions | **missing** | the client says `snippetSupport: false` |

### New modules

```
crates/openide/src/
  testing.rs      cfg(test): Fixture, poll_until (moved out of app.rs)
  text_pos.rs     lines, byte and UTF-16 positions, applying text changes
  search.rs       Query, Matcher, the search thread; no Rune types
  search_view.rs  side bar: Search
  bulk.rs         text changes to many files for the user, on a thread
  file_ops.rs     copying files and folders, on a thread
  save.rs         tidying on save, auto save, Save As
  editor_page.rs  the Editor page of the settings screen
  keymap.rs       keybindings.json
  git.rs          running git, reading its output; no Rune types
  scm.rs          Source Control: state, worker thread, commands
  scm_view.rs     side bar: Source Control; the diff of a changed file
  problems.rs     Problems list in the bottom panel, and its counts
  lsp/mod.rs      Lsp: servers of the folder, sync, pump, commands
  lsp/transport.rs  frames, process, reader and writer threads
  lsp/client.rs   one server: handshake, requests, deadlines, restart
  lsp/uri.rs      paths to file URIs and back
  lsp/typing.rs   completion and signature help
  lsp/jump.rs     hover, definition, references
  lsp/edits.rs    rename and format
  lsp/fake.rs     cfg(debug_assertions): an in-process server from a JSON file
  groups.rs       two editor groups
```

### Commands and default keys

`mod` is Ctrl on Windows. "answer" is an answer to a question or a button: empty title, no key.

| Id | Title | Key | Task |
|---|---|---|---|
| `workbench.view.explorer` | Show Explorer | `mod+shift+e` | 1 |
| `openide.side.explorer`, `openide.side.search`, `openide.side.scm` | answer (the activity bar; each calls `press_side`) | | 1, 3, 12 |
| `workbench.action.findInFiles` | Find in Files | `mod+shift+f` | 3 |
| `openide.search.run` | answer (Enter and the toggles) | | 3 |
| `search.action.cancel` | Stop Search | | 3 |
| `toggleSearchCaseSensitive`, `toggleSearchWholeWord`, `toggleSearchRegex` | answer | | 3 |
| `workbench.action.replaceInFiles` | Replace in Files | `mod+shift+h` | 4 |
| `search.action.replace`, `search.action.replaceAllInFile`, `search.action.replaceAll` | answer | | 4 |
| `openide.bulk.confirm` | answer | | 4 |
| `editor.action.startFindReplaceAction` | Replace | `mod+h` | 5 |
| `editor.action.replaceOne`, `editor.action.replaceAll` | answer | | 5 |
| `toggleFindCaseSensitive`, `toggleFindWholeWord`, `toggleFindRegex` | answer | | 5 |
| `workbench.action.files.newUntitledFile` | New Untitled File | `mod+n` | 6 |
| `workbench.action.files.openFile` | Open File | none | 6 |
| `workbench.action.files.saveAs` | Save As | `mod+shift+s` | 6 |
| `explorer.newFolder` | New Folder | | 7 |
| `openide.move.confirm` | answer | | 7 |
| `filesExplorer.copy`, `filesExplorer.paste` | Copy File, Paste File | `mod+c`, `mod+v` in the explorer | 7 |
| `openide.settings.models`, `openide.settings.editor` | answer (the pages) | | 9 |
| `workbench.action.openSettingsJson` | Open Settings File | | 11 |
| `workbench.action.openGlobalKeybindingsFile` | Open Key Bindings File | | 11 |
| `workbench.view.scm` | Show Source Control | `mod+shift+g` | 12 |
| `git.refresh` | Refresh Source Control | | 12 |
| `git.openChange`, `openide.git.closeChange`, `git.openFile` | answer | | 12 |
| `git.stage`, `git.unstage`, `git.clean` | answer (they need a row) | | 13 |
| `git.stageAll`, `git.unstageAll`, `git.commit` | Stage All Changes, Unstage All Changes, Commit | | 13 |
| `openide.git.confirmDiscard` | answer | | 13 |
| `git.checkout` | Switch Branch | | 14 |
| `openide.lsp.allow`, `openide.lsp.deny` | answer | | 15 |
| `openide.lsp.restart` | Restart Language Server | | 15 |
| `workbench.actions.view.problems` | Show Problems | `mod+shift+m` | 16 |
| `editor.action.triggerSuggest` | Suggest | `ctrl+space` | 17 |
| `editor.action.triggerParameterHints` | Show Parameters | `ctrl+shift+space` | 17 |
| `editor.action.showHover` | Show Hover | none | 18 |
| `editor.action.revealDefinition` | Go to Definition | `f12` | 18 |
| `editor.action.goToReferences` | Find References | `shift+f12` | 18 |
| `editor.action.rename` | Rename Symbol | `f2` | 19 |
| `editor.action.formatDocument` | Format Document | `shift+alt+f` | 19 |
| `workbench.action.splitEditor` | Split Editor | `mod+\` | 20 |
| `workbench.action.moveEditorToNextGroup`, `workbench.action.moveEditorToPreviousGroup` | Move Editor to Next/Previous Group | `mod+alt+right`, `mod+alt+left` | 20 |
| `workbench.action.focusSecondEditorGroup` | Focus Second Group | `mod+2` | 20 |

`mod+o` stays Open Folder, as shipped. A command titled in this table shows in the palette and can be bound; an untitled one cannot.

### Config

`config.json`, in `openide_agent::config::Config`. All other fields stay.

```rust
pub open_files: Vec<PathBuf>,                          // default []       (Task 8)
pub active_file: Option<PathBuf>,                      // default None     (Task 8)
pub editor: EditorConfig,                              //                  (Task 9)
pub language_servers: Vec<ServerConfig>,               // default []       (Task 15)
pub language_server_folders: BTreeMap<String, bool>,   // default {}; folder path -> allowed (Task 15)

pub struct EditorConfig {
    pub font_size: f32,                 // 12.0, kept in 8..=40
    pub tab_size: usize,                // 4, kept in 1..=16
    pub insert_spaces: bool,            // true
    pub word_wrap: bool,                // false
    pub auto_save: AutoSave,            // Off
    pub auto_save_delay_ms: u64,        // 1000, kept in 200..=60000
    pub trim_trailing_whitespace: bool, // false
    pub insert_final_newline: bool,     // false
}
#[serde(rename_all = "snake_case")] pub enum AutoSave { Off, AfterDelay, OnFocusChange }
pub struct ServerConfig { pub language: String, pub command: String, pub args: Vec<String>, pub extensions: Vec<String> }
```

The defaults are today's look and behaviour (12 points, 4 spaces, no wrap). Hand edits of `config.json` in OpenIDE count when that file is saved in OpenIDE (Task 11); edits made in another program count at the next start.

### Threads

| Thread | Owner | Ends when | Pump |
|---|---|---|---|
| search | `Ide::search: Search` | its `cancel: Arc<AtomicBool>` is set, or done | `pump_search` |
| bulk edit | `Ide::bulk: Bulk` | done (never cancelled halfway: the question said how many) | `pump_bulk` |
| copy | `Ide::copying: Option<CopyJob>` | done, or cancelled on closing the window | `pump_copy` |
| git worker, one for all jobs, in order | `Ide::scm: Scm` | its job sender is dropped | `pump_scm` |
| LSP reader, writer, stderr: three for each server | `lsp::transport::Conn` | the pipes close | `pump_lsp` |

`pump_bulk`, `pump_copy` and `pump_scm` come before `pump_watch` in `app::poll`. `Ide::writing(&self) -> bool` is true while one of these jobs writes; `pump_watch` then returns at once and the batches wait in their channel.

### Limits

Search: 10 000 matches, files over 5 MB (`doc::MAX_LEN`) and files with a NUL in the first 8 kB or invalid UTF-8 skipped, 300 bytes of a line shown, matches within one line only. Bulk edit: 2 000 files. Copy: 10 000 entries, 2 GB. Git: status 10 s and 8 MB, 5 000 entries shown; stage, unstage, discard 30 s; switch 60 s; commit 120 s; a blob 2 s and 512 kB; an error text 500 bytes. LSP: frame 64 MB, header 8 kB, `initialize` 60 s, a request 10 s, rename and format 30 s, documents over 1 MiB not sent, changes sent 200 ms after the last key and before each request, 500 ms before a hover, 200 messages for each poll, 1 000 problems for each file and 10 000 in all, a message cut at 2 000 bytes, 100 completions shown, 200 references shown, 3 restarts within 180 s, 2 s for a server to end by itself. Gutter bars: 300 ms after the last key.

### Files outside the folder, and files without a path

- `Doc::path` stays the identity of a document everywhere. An untitled one has the relative path `Untitled-<n>` and `Doc::untitled == true`; no code touches the disk for it.
- An outside file has its absolute path. `Ide::is_inside(&self, path: &Path) -> bool` is `!untitled && path.starts_with(folder)`.
- The agent's tools take a `Workspace` made from `Ide::folder` alone, so neither kind is reachable. The chat's context line names such a document by its file name with `(outside the open folder)` or `(not saved)`, never by its path.
- Language servers and git get only documents inside the folder.

### Language servers and code from the folder

rust-analyzer runs build scripts, and `git status` runs filters named in `.git/config`. So: the first time a folder needs a server OpenIDE asks once ("may run code from this folder"), and remembers the answer; `git status` first runs when the user opens Source Control in that folder, with `core.fsmonitor=false`. The branch name and HEAD blobs come from commands that run nothing from the repository.
rustup's `rust-analyzer.exe` may install a toolchain when a `rust-toolchain.toml` asks for one. Servers start with `RUSTUP_AUTO_INSTALL=0`. Task 15 checks that the installed rustup obeys it (not verified here); if it does not, a `rust-analyzer` that is a rustup proxy is started only when `rustup which rust-analyzer` with that variable finds one.

## Task order

1 to 20, one at a time: nearly all touch `app.rs` and `commands.rs`. Goal 1: Tasks 2-5. Goal 2: 6-8. Goal 3: 9-11. Goal 4: 12-14. Goal 5: 15-19. Goal 6: 20.

**Headless checks.** A step that says "Headless" runs its script like this, in Git Bash, with `F` a fresh temp folder made for the check and `target/snap/<task>.json` the script:

```sh
export WGPU_VALIDATION=0 OPENIDE_CONFIG_DIR=$(mktemp -d); cargo build -p openide
./target/debug/openide.exe "$F" --script target/snap/<task>.json --realtime --at <s> --settle --size 1200x760 --theme dark \
  --snap target/snap/<task>.png --tree target/snap/<task>-tree.json
```

Look at the PNG, at `warnings` in the tree (none new), and at the elements each task names.

---

### Task 1: Side views, places for keys, shared test fixture

**Files:** Create `crates/openide/src/testing.rs`. Modify `app.rs`, `commands.rs`, `explorer.rs`, `main.rs`.

**Interfaces:**
- Consumes: `Commands::for_event(&self, &KeyEvent, &Tx) -> Option<&'static str>`, `commands::stays_with_app(id, in_terminal)`, `PaneState::{is_open, set_open, toggle}`, `explorer::view(s, k, layer) -> El`.
- Produces:

```rust
// app.rs
#[derive(Clone, Copy, Debug, PartialEq, Default)] pub enum Side { #[default] Explorer, Search, Scm }   // the last two used from Tasks 3 and 12
pub side: Side,                                   // field of Ide
impl Ide { pub fn show_side(&mut self, side: Side); pub fn press_side(&mut self, side: Side); }
// commands.rs, replaces stays_with_app
#[derive(Clone, Copy, Debug, PartialEq)] pub enum Place { Editor, Explorer, Terminal, Elsewhere }
pub fn applies(id: &str, place: Place) -> bool;
// testing.rs (cfg(test)): app.rs's Fixture and poll_until, moved, all pub(crate)
```

`show_side` opens the side bar and shows the view. `press_side` is for the activity bar: it closes the side bar if that view shows, else calls `show_side`. `app::on_key` finds the place with `tx.focus_within`: `terminal_view::VIEW`, `"editor/code"`, `"explorer/tree"` in this order. `applies` keeps today's rule for the terminal and adds: `renameFile` and `deleteFile` only in `Explorer` (no default key today; a user's key must not take Delete from the editor).

- [ ] **Step 1: Failing tests.** `commands.rs`: `keys_apply_by_place`: `applies("workbench.action.files.save", Terminal)` is false and true in the other three; `applies(TOGGLE_TERMINAL, Terminal)`; `applies(COPY, Editor)` is false; `applies("deleteFile", Explorer)` and not in `Editor`. `app.rs`: `pressing_the_view_that_shows_closes_the_side_bar`:
  ```rust
  f.ide.press_side(Side::Explorer); assert!(!f.ide.sidebar.is_open());
  f.ide.press_side(Side::Search);   assert!(f.ide.sidebar.is_open() && f.ide.side == Side::Search);
  f.ide.press_side(Side::Search);   assert!(!f.ide.sidebar.is_open());
  f.ide.show_side(Side::Search);    assert!(f.ide.sidebar.is_open());
  ```
- [ ] **Step 2:** Run `cargo test -p openide`. Expected: compile failure.
- [ ] **Step 3:** Implement. `view` picks the side bar's child by `s.side`; `Search` and `Scm` show nothing yet and have no button. The activity button `activity/explorer` runs `openide.side.explorer`, which calls `press_side`; `workbench.view.explorer` itself always shows and pushes `Effect::Focus("explorer/tree")`. The side bar's region label follows the view.
- [ ] **Step 4:** Run. Expected: pass, with the old tests unchanged except for the renamed function and the moved fixture.
- [ ] **Step 5:** Headless: tap `activity/explorer`; the tree dump has no `explorer/tree`. Press `mod+shift+e` (`{"type":"key","name":"e","cmd":true,"shift":true}`); it is back.
- [ ] **Step 6:** Commit `feat: side bar views and keys by place`.

---

### Task 2: Text positions and the search engine

**Files:** Create `text_pos.rs`, `search.rs`. Modify `crates/openide/Cargo.toml` (`regex = "1"`), `main.rs`.

**Interfaces:**
- Consumes: `explorer::walker(root: &Path) -> ignore::WalkBuilder`, `explorer::id_of`, `doc::MAX_LEN`, `app::Wake`.
- Produces:

```rust
// text_pos.rs
#[derive(Clone, Copy, Debug, PartialEq)] pub enum Unit { Bytes, Utf16 }
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord)] pub struct Spot { pub line: usize, pub col: usize }  // both from 0; col in the Unit
#[derive(Clone, Debug, PartialEq)] pub struct Change { pub start: Spot, pub end: Spot, pub new: String }
pub struct Lines<'a> { /* text, line starts */ }
impl<'a> Lines<'a> {
    pub fn new(text: &'a str) -> Lines<'a>;
    pub fn offset(&self, at: Spot, unit: Unit) -> usize;   // past the line's end: its end, before "\n" or "\r\n"; past the last line: the text's end; inside a character: its start
    pub fn spot(&self, offset: usize, unit: Unit) -> Spot;
}
pub fn apply(text: &str, changes: &[Change], unit: Unit) -> Result<String, &'static str>;
// search.rs
#[derive(Clone, Debug, Default, PartialEq)] pub struct Query { pub text: String, pub case: bool, pub word: bool, pub regex: bool }
pub struct Matcher(/* regex::Regex, bool */);
#[derive(Clone, Debug, PartialEq)] pub struct Hit { pub line: usize, pub start: usize, pub end: usize }   // bytes within the line
impl Matcher {
    pub fn new(q: &Query) -> Result<Matcher, String>;              // Err: what is wrong with the expression, one line
    pub fn hits(&self, text: &str) -> Vec<Hit>;
    pub fn ranges(&self, text: &str) -> Vec<Range<usize>>;         // the same as offsets in `text`
    pub fn replacement(&self, line: &str, hit: &Hit, with: &str) -> String;   // regex mode: $1, ${name}, $$; `$1c` is group 1, then `c`
}
pub type Stamp = (Option<SystemTime>, u64);                        // like Doc's disk_mtime, disk_len
pub struct FileHits { pub path: PathBuf, pub id: String, pub stamp: Stamp, pub hits: Vec<Hit>, pub lines: Vec<String> }  // lines: what is shown, one for each hit
pub struct Job { pub root: PathBuf, pub matcher: Matcher, pub include: String, pub exclude: String, pub unsaved: HashMap<PathBuf, String> }
pub enum Found { File(FileHits), Done { skipped: usize, cut: bool } }
pub fn start(job: Job, cancel: Arc<AtomicBool>, wake: Wake) -> Receiver<Found>;
pub const MAX_HITS: usize = 10_000;
```

Rules: each line is matched without its `\r`, so `$` works and a match never crosses lines; empty matches are dropped. In a replacement `$` and digits always mean that group, as in VS Code; the `regex` crate reads `$1c` as a group named `1c`, so write it as `${1}c` before `Captures::expand`. Whole word is `\b{start-half}(?:…)\b{end-half}`; case-insensitive through `RegexBuilder`. `include` and `exclude` are comma lists (a comma inside `{}` does not split), built with `ignore::gitignore::GitignoreBuilder` and tested with `matched_path_or_any_parents` on the path from the root. They filter **after** the walker, because an override in `ignore` would bring ignored files back. A file in `unsaved` is searched in that text. The walk is sorted by name. `apply` sorts by start, keeps the order of insertions at one place, refuses overlaps with `"the changes overlap"`, and gives new lines the ending of the text's first line.

- [ ] **Step 1: Failing tests.**
  - `text_pos.rs` `utf16_columns`: text `"a😀b\r\nไทย\n"`: `offset(Spot{line:0,col:3}, Utf16) == 5`; col 2 (inside the pair) `== 1`; col 99 `== 6`; `offset(Spot{line:1,col:1}, Utf16) == 11`; line 9 gives `text.len()`; `spot(5, Utf16) == Spot{line:0,col:3}`; `spot(5, Bytes) == Spot{line:0,col:5}`.
  - `apply_keeps_each_lines_ending`: `"a\r\nb\nc\r\n"` with `b` → `x\ny` gives `"a\r\nx\r\ny\nc\r\n"`; two insertions at one place keep their order; overlapping changes are `Err`.
  - `search.rs` `matcher_cases`: table of (query, text, ranges): `ab` in `"Ab ab"` → `[0..2, 3..5]`, with `case` → `[3..5]`; word `ab` in `"ab abc -ab"` → `[0..2, 8..10]`; word `-ab` in `"x -ab"` → `[2..5]`; regex `x*` in `"axx"` → `[1..3]`; plain `a.b` in `"axb a.b"` → `[4..7]`; regex `b$` in `"ab\r\nb"` → `[1..2, 4..5]`; regex `(` → `Err` with one line.
  - `replacement_cases`: regex `(\w+)=(\d+)` on `"n=1"` with `$2:$1` → `"1:n"`, with `$1c` → `"nc"`; plain with `$1` → `"$1"`.
  - `search_obeys_ignore_rules_and_globs`: files `a.rs`, `b.ts`, `x.log` (ignored), `out/c.rs`, `.git/d.rs`, all with `needle`: no globs → ids `["a.rs","b.ts","out/c.rs"]`; include `*.{rs,log}` → `["a.rs","out/c.rs"]`; include `*.rs, *.ts`, exclude `out` → `["a.rs","b.ts"]`.
  - `search_skips_and_counts`: a file of `MAX_LEN + 1`, one with `\0`, one of bytes `[0xff]` → `Done { skipped: 3, cut: false }`.
  - `search_is_cut_and_stops`: a file with 10 001 lines `x` → 10 000 hits, `cut: true`; with `cancel` set before the start, no `File` arrives and the channel closes.
  - `unsaved_text_is_searched_instead`.
- [ ] **Step 2:** Run `cargo test -p openide -- text_pos search`. Expected: compile failure.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Commit `feat: search engine and text positions`.

---

### Task 3: Search view

**Files:** Create `search_view.rs`. Modify `app.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: Task 1 (`Side::Search`, `show_side`), Task 2 (all of `search.rs`, `Lines`), `Ide::open_for_user(&mut self, &Path)`, `Effect::{Focus, ShowMatch}`.
- Produces:

```rust
// search_view.rs
pub enum Node { File { id: String, count: usize }, Hit { file: usize, hit: usize } }
pub struct Search {
    pub query: TextEdit, pub replace: TextEdit, pub include: TextEdit, pub exclude: TextEdit,
    pub options: Query,                 // case, word, regex; its text is taken from `query` on a run
    pub show_replace: bool,             // used from Task 4
    pub files: Vec<FileHits>, pub tree: TreeModel<Node>,
    pub ran: Option<Query>,             // what `files` are for
    pub skipped: usize, pub cut: bool, pub error: Option<String>,
    /* running: Option<(Receiver<Found>, Arc<AtomicBool>)>, matcher of the run */
}
impl Search { pub fn running(&self) -> bool; pub fn stop(&mut self); pub fn drop_file(&mut self, file: usize); pub fn rebuild_tree(&mut self); }
impl Ide {
    pub fn find_in_files(&mut self); pub fn run_search(&mut self); pub fn pump_search(&mut self) -> bool;
    pub fn open_hit(&mut self, id: &str);                              // a tree id
    pub fn select_spots(&mut self, start: Spot, end: Spot, unit: Unit);  // in the document in front; pushes Focus and ShowMatch
}
pub fn view(s: &Ide, k: &'static Kit, layer: &mut Vec<El>) -> El;
```

Tree ids: the file's id, and `<file id>:<line>:<start>` for a match. `find_in_files` shows the view, takes the editor's selection as the query if it is within one line, and selects the field. A search runs on Enter in any of its fields and when a toggle changes, not on each key. A new run, another folder and closing the window stop the one before. Batches of files are added to the model as they come; each poll takes at most 200. The status line says `N results in M files`, plus `, more than 10 000: narrow the search` when cut and `, K files skipped (binary or over 5 MB)`. Opening a match selects it only if the text there still matches; otherwise it opens the file at that line.

`Effect::ShowMatch` scrolls to the highlight keyed `find::CURRENT`, which exists only while the find bar is open. This task gives the editor an invisible highlight with that key at the selection when the bar is closed and `Ide::reveal` (a new `bool`, cleared by the next edit or tab change) is set.

- [ ] **Step 1: Failing tests.** `search_view.rs`:
  - `results_come_in_groups`: fixture with `a.txt` = `"one needle\n"`, `b.txt` = `"needle needle\n"`; type `needle`, run `openide.search.run`, poll until not running: tree children of `None` are `["a.txt","b.txt"]`, of `b.txt` `["b.txt:0:0","b.txt:0:7"]`.
  - `opening_a_match_selects_it`: `open_hit("a.txt:0:4")` → selection `4..10`, effects hold `Focus("editor/code")`.
  - `a_match_that_moved_opens_the_line`: change `a.txt` on disk to `"\n"` first → caret at the end of line 0's text, no panic.
  - `a_bad_expression_is_said_and_runs_nothing`: regex on, text `(` → `error.is_some()`, not running.
  - `another_folder_ends_the_search`: start, `open_folder(other)`, poll → no files, not running.
- [ ] **Step 2:** Run `cargo test -p openide search_view`. Expected: compile failure.
- [ ] **Step 3:** Implement. Rows through `Tree` with `.row(..)` (file: `TreeItem` with `file_icon` and a count badge; match: the trimmed line) and `.row_el(..)` with `El::highlight_texts` for the match's range. Activity button `icons::MAGNIFYING_GLASS`. Keys: `activity/search`, `search/query`, `search/case`, `search/word`, `search/regex`, `search/include`, `search/exclude`, `search/run`, `search/stop`, `search/status`, `search/error`, `search/tree`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless, `F` with the two files above: `[{"t":0.3,"type":"key","name":"f","cmd":true,"shift":true},{"t":0.6,"type":"type","text":"needle"},{"t":1.4,"type":"key","name":"Enter"},{"t":2.4,"type":"tap","key":"b.txt:0:7"}]`, `--at 3.2`. The tree dump shows `search/status` = `3 results in 2 files`, `editor/code` focused, and the PNG shows the second match selected.
- [ ] **Step 6:** Commit `feat: search across files`.

---

### Task 4: Replace across files

**Files:** Create `bulk.rs`. Modify `search_view.rs`, `app.rs`, `doc.rs`, `watch.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: `text_pos::{Change, Unit, apply}`, `Matcher::replacement`, `FileHits`, `Stamp`, `Follow::learn(&mut self, &Path, &str, Eol, own: bool)`, `doc::normalise`, `Overlay::Confirm`.
- Produces:

```rust
// bulk.rs
pub struct FileEdit { pub path: PathBuf, pub stamp: Option<Stamp>, pub changes: Vec<Change>, pub unit: Unit }  // stamp: what the file must still have
#[derive(Default)] pub struct Bulk { pub asked: Option<(Vec<FileEdit>, usize /* places */)>, /* rx, results */ }
impl Bulk { pub fn running(&self) -> bool; }
impl Ide {
    /// Asks, or starts at once with `ask: false`. `what`: "Replace", "Rename".
    pub fn bulk_edit(&mut self, what: &'static str, edits: Vec<FileEdit>, ask: bool);
    pub fn confirm_bulk(&mut self); pub fn pump_bulk(&mut self) -> bool;
    pub fn writing(&self) -> bool;                                  // app.rs; later tasks add their jobs
}
// doc.rs
impl Doc { pub fn replace_recorded(&mut self, text: String, caret: usize); }   // one undo step, caret kept on a character
```

What happens to each file when confirmed:
- **Open, clean:** changed in the buffer, then written with `Ide::write`, so undo works. If it `changed_on_disk()`, it is left alone and reported.
- **Open, with unsaved edits:** changed in the buffer only; it stays unsaved.
- **Not open:** on the thread: metadata must equal `stamp`; read; must be UTF-8; `apply` on the raw text; metadata checked once more; `fs::write`. The pump then calls `follow.learn(path, normalised, eol, true)`.
- A path that is not inside the folder by `Workspace::resolve` is refused.

At the end one notice: `Replaced N places in M files.` plus `K files were left alone because they changed: a.rs, b.rs, c.rs and 2 more. Search again.` The question: `Replace N places in M files with "x"?` and, when it applies, `K open files have unsaved edits: they are changed but not saved.` Buttons `Replace` (`openide.bulk.confirm`), `Cancel` (`openide.confirm.cancel`, which is also what Escape runs).

Replace one and replace in file act without a question on what is on the screen; Replace All asks. All three are off while the search runs, when `ran` differs from the fields, and Replace All also when `cut`. After a job the search runs again.

- [ ] **Step 1: Failing tests** in `bulk.rs` (fixture folder, no agent, follow forced on):
  - `replace_all_asks_then_writes`: two files, `openide.confirm.cancel` leaves both and `bulk.asked` is `None`; `openide.bulk.confirm` and polling until not `writing()` changes both.
  - `each_line_keeps_its_ending`: `b"a x\r\nb x\nc\r\n"`, `x`→`yy` gives `b"a yy\r\nb yy\nc\r\n"`.
  - `a_file_that_changed_since_is_left_alone`: rewrite `b.txt` between the search and the answer: its bytes stay, the notice names it, `a.txt` is replaced.
  - `unsaved_edits_are_changed_and_not_saved`: open `a.txt`, insert `mine `, replace: buffer holds both, disk is unchanged, `dirty()`; one undo takes back only the replacement.
  - `an_open_clean_file_can_be_undone`: after the job disk and buffer agree and `!dirty()`; after `undo` it is `dirty()` with the old text.
  - `follow_mode_does_not_show_the_users_replacement`: poll 2 s after the job → `follow.session().is_empty()` and no tab opened.
  - `an_agents_change_during_a_job_is_still_recorded`: while `writing()`, write `c.txt` from outside; after the job `session()` holds exactly `c.txt`.
  - `a_link_out_of_the_folder_is_not_written` (skips if no link can be made, as the tests in `explorer.rs` do).
- [ ] **Step 2:** Run `cargo test -p openide bulk`. Expected: compile failure.
- [ ] **Step 3:** Implement. `pump_watch` starts with `if self.writing() { return false }`. Rows get a trailing button `search/replace/<tree id>`. Keys: `search/replace`, `search/toggle-replace`, `search/replace-all`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: as Task 3, then open the replace field, type `pin`, tap `search/replace-all`; first PNG: the question with `3 places in 2 files`; then tap `confirm/openide.bulk.confirm`: the files in `F` hold `pin`, `search/status` says `No results`.
- [ ] **Step 6:** Commit `feat: replace across files`.

---

### Task 5: Find bar options and replace

**Files:** Modify `find.rs`, `app.rs`, `editor.rs`, `commands.rs`, and the tests that set `Ide::find`.

**Interfaces:**
- Consumes: `Matcher::{new, ranges, replacement}`, `Doc::replace_recorded`.
- Produces:

```rust
// find.rs
#[derive(Default)] pub struct Find { pub query: TextEdit, pub options: Query, pub replace: Option<TextEdit>, pub error: Option<String> }
pub find: Option<Find>,      // in Ide, was Option<TextEdit>
impl Ide { pub fn open_replace(&mut self); pub fn replace_one(&mut self); pub fn replace_in_doc(&mut self); }
```

`replace_one` replaces the selection if it is a match, then goes to the next one; if it is not a match it only goes there. `replace_in_doc` changes every match as one undo step and leaves the document unsaved. It does not ask: nothing reaches the disk and one undo takes it back. In the replace field Enter runs `editor.action.replaceOne`, Escape closes the bar.

- [ ] **Step 1: Failing tests:** the existing `find_steps_through_matches_and_wraps` with the new field; `replace_one_then_next`: `"ab ab ab"`, find `ab`, replace `x`: after one press at the first match text `"x ab ab"`, selection `2..4`; `replace_all_is_one_undo`: text `"x x x"`, `dirty()`, undo gives the first text; `replace_all_with_groups`: regex `(\w)b`, with `$1c` on `"ab xb"` → `"ac xc"`; `a_bad_expression_matches_nothing_and_says_so`; `a_replacement_that_holds_the_query_ends`: `a`→`aa` on `"a a"` gives `"aa aa"`.
- [ ] **Step 2:** Run `cargo test -p openide find`. Expected: compile failure.
- [ ] **Step 3:** Implement with `FindBar::option(El)` for the toggles (`find/case`, `find/word`, `find/regex`), and under the bar a row `find/replace`, `find/replace-one`, `find/replace-all`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: open a file `"Ab ab"`, `mod+h`, type `ab`, tap `find/case`, PNG: `find/status` counts 1; tap `find/replace`, type `z`, tap `find/replace-all`; the tab shows unsaved and the text is `Ab z`.
- [ ] **Step 6:** Commit `feat: replace and search options in the find bar`.

---

### Task 6: Untitled files, Save As, Open File

**Files:** Create `save.rs`. Modify `doc.rs`, `app.rs`, `editor.rs`, `agent_panel.rs`, `watch.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: `Tx::open_file`, `Tx::save_file`, `FileDialogOptions`, `app::entry_path`, `Follow::learn`.
- Produces:

```rust
// doc.rs
pub untitled: bool,                                    // field of Doc
impl Doc { pub fn new_untitled(n: usize) -> Doc; pub fn save_to(&mut self, path: PathBuf) -> io::Result<()>; }  // save_to: on an error nothing of the document changed
// save.rs
#[derive(Clone, Copy, Debug, PartialEq)] pub enum Then { Stay, CloseTab, Quit }
impl Ide {
    pub fn new_untitled(&mut self);
    pub fn ask_save_as(&mut self, i: usize, then: Then);             // pushes Effect::PickSavePath
    pub fn save_as(&mut self, doc: &Path, to: &Path, then: Then);    // the dialog's answer
}
// app.rs
Effect::PickFile, Effect::PickSavePath { doc: PathBuf, then: Then }
impl Ide { pub fn is_inside(&self, path: &Path) -> bool; }
pub fn on_focus(s: &mut Ide, focused: bool, tx: &mut Tx);            // App::on_focus
```

Rules:
- `new_untitled` takes the lowest `n` from 1 that no open document has. `Doc::save` on an untitled document returns `Err`; `changed_on_disk` is false; `reload` fails.
- `save_active` on an untitled document calls `ask_save_as(i, Stay)`. `save_and_close` passes `CloseTab`; `save_all_and_quit` passes `Quit`, which goes on with the rest after a success. A cancelled dialog ends it with every tab as it was.
- `save_as` refuses a path that is open in another tab: `<name> is open in another tab. Close that tab first.` The dialog has asked about an existing file. It makes the path canonical with `entry_path`, writes with the document's line ending, sets path and `untitled = false`, calls `follow.learn(.., true)`, marks the folder stale in the explorer.
- Open File goes through `open_for_user`; a file outside keeps its absolute path, is saved in place, and its tab's help shows that path. The watcher does not see such files, so `on_focus(true)` calls `reload_clean_docs()`.
- `agent_context` follows "Files outside the folder" above.

- [ ] **Step 1: Failing tests:**
  - `untitled_documents_have_their_own_names`: two new → `Untitled-1`, `Untitled-2`; close the first, new → `Untitled-1`.
  - `saving_an_untitled_document_asks_where`: type, run `workbench.action.files.save` → effects `[PickSavePath { doc: "Untitled-1", then: Stay }]`; no file named `Untitled-1` in the working directory; `save_as` to `work/n.rs` → on disk, `!dirty()`, `tab_index("n.rs") == Some(0)`, language `rust`.
  - `closing_an_untitled_document_loses_nothing`: `close_tab` asks; `openide.close.save` → tab still there and effect with `CloseTab`; after `save_as(.., CloseTab)` it is gone. An empty untitled tab closes without a question.
  - `save_all_goes_on_after_the_dialog`: a dirty file and a dirty untitled one; `openide.quit.saveAll` → the file saved, effect with `Quit`; `save_as(.., Quit)` → effects end with `CloseWindow`.
  - `save_as_never_takes_another_tabs_file`, `a_failed_save_as_keeps_the_document` (target below a file).
  - `a_file_outside_is_edited_in_place_and_hidden_from_the_agent`: open `dir/out.txt` beside `work`; edit, save → written; `!is_inside`; `Workspace::new(work).resolve("../out.txt")` is `Err`; `agent_context()` holds `out.txt (outside the open folder)` and not the temp dir's path.
  - `coming_back_to_the_window_reads_outside_files_again`: change it on disk, call the part of `on_focus` without `Tx` → new text; with unsaved edits → kept.
- [ ] **Step 2:** Run `cargo test -p openide`. Expected: compile failure.
- [ ] **Step 3:** Implement. The empty editor gets a second button `editor/open-file`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: `mod+n`, type `hi`, `mod+s`, then `{"type":"file-dialog","path":"<F>/new.md"}`; the tab `t-new.md` is there without the unsaved mark and `<F>/new.md` holds `hi`. A second run answers the close question with Cancel: `Untitled-1` still shows.
- [ ] **Step 6:** Commit `feat: untitled files, save as, and files outside the folder`.

---

### Task 7: New folder, move by drag, copy and paste files

**Files:** Create `file_ops.rs`. Modify `explorer.rs`, `app.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: `Ide::move_entry(&mut self, from: &Path, to: &Path) -> io::Result<()>` (private in `explorer.rs`; it refuses an existing name, moves open tabs and tells follow mode), `Follow::own`, `Ide::writing`, `Place::Explorer`.
- Produces:

```rust
// explorer.rs
pub struct DraggedEntry(pub String);                                     // payload: a tree id
impl Ide { pub fn new_folder(&mut self); pub fn ask_move(&mut self, id: &str, folder: &str /* "" is the root */); pub fn confirm_move(&mut self); }
pub moving: Option<(PathBuf, PathBuf)>,                                  // field of Ide
// file_ops.rs
pub struct CopyJob { pub to: Vec<PathBuf>, /* rx, cancel */ }
pub fn copy_name(name: &str, taken: impl Fn(&str) -> bool) -> String;    // "a.txt" -> "a copy.txt" -> "a copy 2.txt"
impl Ide { pub fn copy_entry(&mut self); pub fn paste_entries(&mut self, from: Vec<PathBuf>); pub fn pump_copy(&mut self) -> bool; }
// app.rs
Effect::CopyFile(PathBuf), Effect::PasteFiles
```

Rules:
- New Folder uses the inline row of New File with the id ending `//newdir`; `rename` makes it with `fs::create_dir`, never over something that is there.
- Dropping on a folder means into it, on a file means into its folder, on the empty space means the root. Dropping where it already is does nothing. A folder into itself or below is refused. The question: `Move a.txt into src?`, `Move` = `openide.move.confirm`. Unsaved tabs move along and stay unsaved.
- Copy puts the path on the system clipboard as a file and as text. Paste reads files from the clipboard, also those copied in the Windows Explorer, and copies into the selected folder. It never replaces: a taken name goes through `copy_name`. Links inside a copied folder are left out and counted in the notice. Copying a folder into itself is refused. Over 10 000 entries or 2 GB it stops, removes what it made, and says so. Files are made with `File::create_new`.
- `pump_copy` calls `follow.own(to)` when it ends; `writing()` includes the job.

- [ ] **Step 1: Failing tests:** `copy_name_cases` (`a.txt`, `.env` → `.env copy`, `a.tar.gz` → `a copy.tar.gz`, a second one → `a copy 2.txt`); `new_folder_is_named_then_made`; `a_move_asks_and_open_tabs_follow` (dirty tab: `tab_index("dir/a.txt")`, still dirty, buffer kept; cancel leaves the disk alone); `a_move_never_replaces` (`dir/a.txt` exists: notice with `exists`, both files kept); `a_folder_does_not_go_into_itself` (`ask_move("dir", "dir/sub")` opens no question); `pasting_copies_and_never_replaces`; `follow_mode_leaves_a_paste_and_a_move_alone` (forced on, session empty after 2 s); `keys_copy_files_only_in_the_explorer`: `applies("filesExplorer.copy", Editor)` is false.
- [ ] **Step 2:** Run `cargo test -p openide`. Expected: compile failure.
- [ ] **Step 3:** Implement: `Tree::on_drag_payload`, and in `row_el` `on_payload_drop_as::<Ide, DraggedEntry>` plus a fill while hovered; the pane gets the drop for the root. During an inline rename Ctrl+C and Ctrl+V belong to the field: `on_key` treats `files.editing().is_some()` as `Elsewhere`. Menu items New Folder, Copy, Paste.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: `{"type":"drag","key":"a.txt","to":"src","dur":0.4}`; PNG: the question; tap `confirm/openide.move.confirm`: `<F>/src/a.txt` exists. If the script's drag does not start a payload drag, check with `--window-script` and write the finding in `AGENTS.md`.
- [ ] **Step 6:** Commit `feat: new folder, move by drag, copy and paste in the explorer`.

---

### Task 8: Tabs come back after a restart

**Files:** Modify `crates/openide-agent/src/config.rs`, `app.rs`.

**Interfaces:**
- Produces: `Config::{open_files, active_file}`; `Ide::remember_tabs(&mut self)`, called by `shut_down`; `Ide::restore_tabs(&mut self, files: Vec<PathBuf>, active: Option<PathBuf>)`, called by `open_start`.

Rules: only paths are kept, of saved files, in tab order; never text, never an untitled document. The list belongs to `last_folder`: it is restored when the app starts without an argument, or with that same folder. A file that is gone or cannot be edited is left out without a notice. Restoring moves no focus. While `cfg_error` is set nothing is written and no notice is added. A crash loses the list since the last proper close (`shortcut:` comment).

- [ ] **Step 1: Failing tests:** `config.rs` `an_old_file_gets_the_defaults`: `{"dark":true}` → `open_files.is_empty()`. `app.rs` `tabs_come_back`: open `a.txt`, `b.txt`, an outside file and an untitled one with text; front `a.txt`; `shut_down`; a new `Ide` with `open_start(None)` has names `["a.txt","b.txt","out.txt"]`, front `a.txt`, no effects, no notice; the config text does not contain the untitled text; `files_that_are_gone_do_not_come_back`; `another_folder_brings_no_tabs`: `open_start(Some(other))` → no docs; `unreadable_settings_are_not_written_on_closing`.
- [ ] **Step 2:** Run `cargo test --workspace`. Expected: compile failure.
- [ ] **Step 3:** Implement. **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: first run opens two files and ends with `{"close_request":true}`; the second run, same `OPENIDE_CONFIG_DIR` and no folder argument, shows both tabs.
- [ ] **Step 6:** Commit `feat: open the last tabs again`.

---

### Task 9: Editor settings

**Files:** Create `editor_page.rs`. Modify `config.rs` (agent crate), `settings.rs`, `editor.rs`, `save.rs`, `app.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: `CodeEditor::{style, wrap, indent}`, `Doc::replace_recorded`, `settings::view`, `Ide::save_cfg`.
- Produces:

```rust
// config.rs
pub struct EditorConfig { .. }  pub enum AutoSave { .. }      // as in "Config"
impl EditorConfig { pub fn clamped(self) -> EditorConfig; }   // used by Config::load
// save.rs
pub fn tidy(text: &str, caret: usize, trim: bool, final_newline: bool) -> Option<(String, usize)>;   // None if nothing changes
// settings.rs
#[derive(Default)] pub enum Page { #[default] Models, Editor }   // Settings::page
```

`tidy` removes spaces and tabs at line ends and adds one `\n` to a text that is not empty and lacks it. The caret keeps its place in the text. `Ide::write` tidies first, as one undo step. Turning a setting on changes no file until that file is saved. Every setting counts at once and is saved at once. The auto save field is on the page but does nothing before Task 10, so this task leaves it out.

- [ ] **Step 1: Failing tests:** `config.rs`: `editor_defaults` (all eight values), `editor_values_are_kept_in_range` (`font_size: 500` → 40, `tab_size: 0` → 1), `an_unknown_auto_save_is_an_error_and_keeps_the_file`. `save.rs` `tidy_cases`: (`"a  \nb\t"`, caret 3) → `("a\nb\n", 1)`; `"a\n"` → `None`; `""` → `None`; `"\n\n"` → `None`. `saving_tidies_and_undo_gives_it_back`; `crlf_files_stay_crlf_when_tidied`: `b"a \r\nb"` → `b"a\r\nb\r\n"`; `with_both_off_the_bytes_are_untouched`.
- [ ] **Step 2:** Run `cargo test --workspace -- editor save`. Expected: compile failure.
- [ ] **Step 3:** Implement. Line height is 1.5 times the size, rounded. Pages through a `SegmentedControl` at the top of the dialog (`settings/page`). Keys: `settings/font-size`, `settings/tab-size`, `settings/spaces`, `settings/wrap`, `settings/trim`, `settings/final-newline`. A number field that holds no valid number keeps the last one and shows as invalid.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: open settings, the Editor page, set the size to 18 and wrap on, close; PNG: larger text, a long line wrapped; `config.json` has `"font_size": 18.0`.
- [ ] **Step 6:** Commit `feat: editor settings`.

---

### Task 10: Auto save

**Files:** Modify `save.rs`, `doc.rs`, `editor.rs`, `editor_page.rs`, `app.rs`, `main.rs`, `inline_edit.rs`.

**Interfaces:**
- Produces:

```rust
// doc.rs
pub edited: Option<Instant>,   // set by the editor's on_change, by replace_recorded and by inline_edit's accept; cleared by save and reload
// app.rs
impl Ide { pub fn tick(&mut self, now: Instant) -> (bool, Option<Instant>); }   // whether the state changed, and when to call again
pub fn timers(s: &mut Ide, tx: &mut Tx) -> bool;    // tick, then tx.wake_after_key(TIMERS, ..) or cancel_wake; main.rs adds it to poll after follow::poll
// save.rs
impl Ide { pub fn auto_save(&mut self, now: Instant) -> (bool, Option<Instant>); pub fn left_editor(&mut self); }   // CodeEditor::on_blur, and on_focus(false)
```

Auto save never asks and never overwrites: it passes over untitled documents, documents that `changed_on_disk()`, and all documents while an overlay is open or `writing()`. A failed save sets the notice once and is tried again only after the next edit. After a delay it saves without `tidy`, which would move the caret while the user types; on a focus change it tidies. It writes through `Ide::write`, so follow mode learns of it.

- [ ] **Step 1: Failing tests** (all with explicit `Instant`s): `off_saves_nothing`; `after_a_delay_it_saves_once`: edit at `t`, `tick(t+500ms)` → unsaved and the next call at `t+1000ms`; `tick(t+1000ms)` → saved; `it_never_overwrites_a_file_that_changed`: disk changed, `tick(t+2s)` → disk as it was, `dirty()`, no question; `it_leaves_untitled_documents_alone` (and no file `Untitled-1` appears); `leaving_the_editor_saves_and_tidies`; `after_a_delay_nothing_is_trimmed`; `a_failure_is_said_once`; `follow_mode_does_not_show_auto_saves`.
- [ ] **Step 2:** Run `cargo test -p openide save`. Expected: compile failure.
- [ ] **Step 3:** Implement; the page gets `settings/auto-save` (Off, After a delay, When leaving the editor) and `settings/auto-save-delay`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with `"editor":{"auto_save":"after_delay"}`: type in a file, wait 2 s: the unsaved mark is gone and the file holds the text.
- [ ] **Step 6:** Commit `feat: auto save`.

---

### Task 11: User key bindings and the settings files

**Files:** Create `keymap.rs`. Modify `commands.rs`, `quick_open.rs`, `app.rs`, `main.rs`.

**Interfaces:**
- Consumes: `rune::Chord::{parse, same_keys, key, has}`, `ChordKey::Function`, `Ide::open_for_user`, `Config::load`.
- Produces:

```rust
// keymap.rs
pub struct Loaded { pub keys: Vec<(String, &'static str)>, pub problems: Vec<String> }
pub fn read(json: &str, commands: &Commands) -> Loaded;
// commands.rs
impl Commands {
    pub fn set_user_keys(&mut self, keys: Vec<(String, &'static str)>);
    pub fn bindable(&self, id: &str) -> Option<&'static str>;    // the registered id, if it has a title and is not openide.agent.allow*
    pub fn for_event(&self, ev: &KeyEvent, tx: &Tx, place: Place) -> Option<&'static str>;   // user keys first, then defaults; the first that applies
    pub fn keys_for(&self, id: &str) -> Option<&str>;            // was Option<&'static str>; Row::keys becomes Option<String>
}
// app.rs
impl Ide { pub fn load_keys(&mut self); pub fn saved(&mut self, path: &Path); }   // saved: called by write and save_as
```

`keybindings.json` lies beside `config.json`: `[{ "key": "ctrl+shift+f", "command": "id" }]`. Refused, each with one line in the notice while the others count: an unknown command, one without a title, the two approval commands, a chord Rune cannot read, two steps, and a key without Ctrl or Alt that is not F1 to F24 (it would take typing away). A user's key hides the default command on the same keys (`same_keys`); the command keeps its other keys. `keys_for` does not show a default that is hidden. A file that is not valid JSON changes nothing: the defaults hold and the notice names the line.
Open Key Bindings File makes the file with `[]` if it is missing, then opens it. When `keybindings.json` or `config.json` is saved in OpenIDE, `saved` loads it again; a `config.json` that does not parse sets `cfg_error`, so the app does not write over it, and a later valid save clears that.

- [ ] **Step 1: Failing tests:** `keymap.rs` `user_keys_cases`: a table of JSON → keys and number of problems, with `ctrl+shift+f`→`workbench.action.files.save` good, and `openide.agent.allow`, `openide.agent.allowSession`, `openide.quit.discard`, `no.such`, key `a`, key `enter`, key `ctrl+k ctrl+o`, key `f9` (good); `approvals_can_never_be_bound`: whatever `read` returns, no pair names them, and `set_user_keys` given one drops it. `commands.rs` `a_user_key_hides_the_default`: `ctrl+s` → `workbench.action.closeWindow` with the default `mod+s`: `keys_for("workbench.action.files.save") == None`. `app.rs` `saving_the_key_file_counts_at_once`; `a_broken_key_file_keeps_the_defaults`; `a_broken_settings_file_saved_here_is_not_written_over`.
- [ ] **Step 2:** Run `cargo test -p openide -- keymap commands`. Expected: compile failure.
- [ ] **Step 3:** Implement. **Step 4:** Run. Expected: pass; `no_key_and_no_list_approves_an_agent_action` still passes unchanged.
- [ ] **Step 5:** Headless with `[{"key":"f9","command":"workbench.action.showCommands"}]`: press F9; `quick-open/list` shows and Show All Commands has `F9` beside it.
- [ ] **Step 6:** Commit `feat: user key bindings`.

---

### Task 12: Running git, and the Source Control view

**Files:** Create `git.rs`, `scm.rs`, `scm_view.rs`. Modify `follow.rs` (its private `git` calls `git::run`), `watch.rs`, `app.rs`, `editor.rs`, `commands.rs`, `main.rs`, `crates/openide-agent/src/tools.rs` (`kill_tree` becomes `pub`).

**Interfaces:**
- Consumes: `tools::kill_tree(child: &mut Child)`, `follow::MAX_TEXT` made `pub(crate)`, `doc::normalise`, `app::new_diff`, `agent_panel::{visible_texts, split_long_lines}`, `FileDiff::from_texts`, `Side::Scm`.
- Produces:

```rust
// git.rs
#[derive(Debug, PartialEq)] pub enum GitError { Missing, NoRepository, Timeout, TooLong, Failed(String) }
pub struct Limit { pub time: Duration, pub bytes: usize }
pub fn run(root: &Path, args: &[&str], input: &[u8], limit: Limit) -> Result<Vec<u8>, GitError>;
#[derive(Clone, Copy, Debug, PartialEq)] pub enum State { Modified, Added, Deleted, Renamed, TypeChanged, Untracked, Conflict }
#[derive(Clone, Debug, PartialEq)] pub struct Entry { pub path: String /* from the open folder, `/` */, pub from: Option<String>, pub staged: Option<State>, pub unstaged: Option<State> }
#[derive(Clone, Debug, Default, PartialEq)] pub struct Status { pub branch: Option<String>, pub entries: Vec<Entry>, pub more: usize }
pub fn parse_status(out: &[u8], prefix: &str) -> Status;
pub fn status(root: &Path) -> Result<Status, GitError>;
pub fn head(root: &Path) -> Option<String>;                              // branch, or the short commit when detached
pub fn blob(root: &Path, rev: &str /* "HEAD" or "" for the index */, path: &str) -> Result<Option<String>, GitError>;
// scm.rs
pub enum Job { Head, Status, Diff { path: String, staged: bool } }       // Tasks 13 and 14 add to it
pub struct Scm { pub status: Status, pub error: Option<String>, pub head: Option<String>, pub tree: TreeModel<Row>, pub used: bool,
                 pub shown: Option<Shown>, pub diff: DiffState, /* worker, seen */ }
pub struct Row { pub entry: usize, pub staged: bool }                    // ids: "staged", "changes", "staged:<path>", "changed:<path>"
pub struct Shown { pub path: String, pub staged: bool, pub note: Option<String> }
impl Ide { pub fn show_scm(&mut self); pub fn refresh_scm(&mut self); pub fn pump_scm(&mut self) -> bool; pub fn open_change(&mut self, id: &str); }
// watch.rs
pub git: bool,    // field of Changes: HEAD, index, packed-refs or refs/ changed below .git
```

Every call is `git -c core.fsmonitor=false --literal-pathspecs <args>` without a shell, with `GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`, `GIT_NO_LAZY_FETCH=1`, `GIT_OPTIONAL_LOCKS=0` (else our own status changes the index and wakes the watcher), stdin from `input`, no window, killed with its children at the limit. Error text is stderr, control characters made visible, cut to 500 bytes. Status: `status --porcelain=v2 -z --branch --untracked-files=all -- .`; `prefix` is from `rev-parse --show-prefix`, since v2 paths start at the repository.
`Head` runs when a folder opens, when the window gets the focus and on `Changes::git`. `Status` runs on the same events and on each batch, but only once `used` is set, which only `show_scm` does. At most one `Status` waits in the queue.
A click opens the change over the editor area: a header with the name, `Staged` or `Working tree`, Open File and Close, then `new_diff`, read-only. Unstaged compares the index with the file (or its open document's saved text); staged compares HEAD with the index; untracked compares with nothing. Both sides are normalised; if only the endings differ the note says `Only the line endings differ.` Over 512 kB, binary and submodule: a note, no diff. Any tab that comes to the front closes it; follow mode shows nothing while it is open.

- [ ] **Step 1: Failing tests** in `git.rs` (temp repositories with `git -c user.name=t -c user.email=t@t`; skip with a printed line if git is missing):
  - `parses_status_records`: bytes with one record of each kind `1`, `2`, `u`, `?` and the headers, names `a b.txt`, `:x`, `-n`, `ü.txt` → the exact `Entry` list; a renamed one has `from`; `(detached)` → branch `None`; a cut last record is dropped without a panic; 5 001 records → `more == 1`.
  - `status_below_the_repositorys_root`: open `repo/sub`: only its entries, as `x.txt`, not `sub/x.txt`.
  - `status_before_the_first_commit`; `no_repository_is_said`: `Err(NoRepository)`.
  - `a_git_that_hangs_is_ended`: a limit of 0 s → `Err(Timeout)`, returned within 5 s.
  - `fsmonitor_from_the_folder_does_not_run`: `core.fsmonitor` set to a script that makes a file: after `status` the file is missing.
  - `scm.rs`: `status_waits_for_the_view`: after opening the folder and polling 1 s `status.entries` is empty and `head == Some("main")`; after `workbench.view.scm` the entries arrive; `a_commit_in_a_terminal_shows`: run `git commit` outside → entries go; `a_change_is_shown_until_a_tab_comes_to_the_front`.
  - All tests of `follow.rs` pass unchanged.
- [ ] **Step 2:** Run `cargo test -p openide -- git scm`. Expected: compile failure.
- [ ] **Step 3:** Implement. Rows: `TreeItem::file`-like icon, badge `M A D R T U !`, colour by state. Activity button `icons::BRANCH`. Keys: `activity/scm`, `scm/tree`, `scm/refresh`, `scm/error`, `scm/diff`, `scm/open-file`, `scm/close-diff`. Texts for `Missing` (`Git is not installed.`) and `NoRepository` (`This folder is not in a git repository.`).
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with a repository with one changed and one new file: `mod+shift+g`, wait 1.5 s, tap `changed:a.txt`: PNG with both groups and the diff; the dump holds `scm/diff`.
- [ ] **Step 6:** Commit `feat: source control view`.

---

### Task 13: Stage, unstage, discard, commit

**Files:** Modify `git.rs`, `scm.rs`, `scm_view.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: Task 12; `Effect::Trash(PathBuf)`; `Follow::own`; `Ide::writing`.
- Produces:

```rust
// git.rs; paths go through stdin with --pathspec-from-file=- --pathspec-file-nul
pub fn stage(root: &Path, paths: &[String]) -> Result<(), GitError>;      // add -A
pub fn unstage(root: &Path, paths: &[String]) -> Result<(), GitError>;    // reset -q; also before the first commit
pub fn discard(root: &Path, paths: &[String]) -> Result<(), GitError>;    // restore --worktree
pub fn commit(root: &Path, message: &str) -> Result<(), GitError>;        // commit -q --cleanup=whitespace -F -
// scm.rs
Job::{Stage(Vec<String>), Unstage(Vec<String>), Discard(Vec<String>), Commit(String)}
pub message: TextEdit, pub busy: Option<&'static str>, pub discarding: Vec<String>     // fields of Scm
impl Ide { pub fn stage_row(&mut self); pub fn unstage_row(&mut self); pub fn ask_discard(&mut self); pub fn confirm_discard(&mut self); pub fn commit(&mut self); }
```

The row commands act on `scm.tree`'s selected row, or on all rows of a selected group. After each job a `Status` follows. While a job is `busy` the other buttons are off.
Discard: tracked files with `Discard the changes in a.rs? They cannot be brought back.`; an untracked file goes to the recycle bin through `Effect::Trash` after `Move a.rs to the recycle bin?`. A file whose open document has unsaved edits is refused: `Save or close a.rs first.` A conflict is refused: `Resolve it in the terminal.` The job counts as `writing()`; before and after it `follow.own(path)` is called for each file, then `reload_clean_docs()`.
Commit takes what is staged; with nothing staged or an empty message it says so and runs nothing. The message is kept until git succeeds. Hooks run, as in the user's git; their text is the error text.

- [ ] **Step 1: Failing tests:** `odd_names_are_staged_exactly`: `-n.txt`, `a b.txt`, `ü.txt`, `[a].txt` beside `a.txt`, and `:x` where the system allows the name: staging one stages only it; `unstage_before_the_first_commit`; `discard_restores_the_index_not_head`: staged `2`, working `3` → file `2`; `discard_asks_and_refuses_unsaved_edits`; `an_untracked_file_goes_to_the_bin`: effects `[Trash(..)]`; `follow_mode_leaves_a_discard_alone` (forced on, 2 s, empty session, the clean tab shows the restored text); `commit_keeps_the_message_on_failure`: a `commit-msg` hook that prints `no` and fails → error holds `no`, message kept, entry still staged; `a_message_may_start_with_a_hash`: `#1 fix` is the commit's subject; `commit_without_staged_files_runs_nothing`.
- [ ] **Step 2:** Run `cargo test -p openide -- git scm`. Expected: compile failure.
- [ ] **Step 3:** Implement. Keys: `scm/message` (`TextArea`, Ctrl+Enter commits), `scm/commit`, `scm/stage/<id>`, `scm/unstage/<id>`, `scm/discard/<id>` as trailing buttons, `scm/stage-all`, `scm/unstage-all`. The context menu has the same commands.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: stage one file by its button, type a message, tap `scm/commit`; `git log --oneline` in `F` has it and the group is empty. A second run shows the discard question.
- [ ] **Step 6:** Commit `feat: stage, discard and commit`.

---

### Task 14: Branch in the status bar, and gutter bars

**Files:** Modify `git.rs`, `scm.rs`, `follow.rs` (`marks` and the colours of `editor_marks` become `pub(crate)`), `editor.rs`, `status.rs`, `quick_open.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: `follow::marks(before: &str, after: &str) -> Vec<(Range<usize>, Kind)>`, `Ide::tick`, `Doc::edited`, `git::{head, blob}`, `Picker`.
- Produces: `pub fn branches(root: &Path) -> Result<Vec<String>, GitError>` (`for-each-ref --format=%(refname:short) refs/heads`); `pub fn switch(root: &Path, name: &str) -> Result<(), GitError>` (`switch --no-guess`); `Job::{Branches, Switch(String), Lines { path: PathBuf, text: String }}`; `Overlay::Branches(Picker)`; `pub fn gutter(s: &Ide, doc: &Doc, k: &Kit) -> Vec<GutterLineFill>` in `scm.rs`.

The bars compare HEAD with the text in the editor, saved or not. They are asked for when the document in front changes, 300 ms after an edit (through `tick`), and when `head` or `Changes::git` says so. An answer counts only if the text is still the one sent. A new file gets no bars. Where follow mode has marks for the document, those show instead. Bars run without the view having been opened: `cat-file` runs nothing from the repository.
Switching: the picker lists the branches, the current one marked. Git refuses when it would lose changes; its text goes in the notice. Unsaved documents stay as they are, and saving them asks as always. The job counts as `writing()` and ends with `follow.own(root)`, `reload_clean_docs()`, a full explorer refresh.

- [ ] **Step 1: Failing tests:** `bars_follow_typing`: committed `"a\nb\n"`; insert a line in the buffer; poll with `tick` until bars → `Added` at line 1; undo → none; `an_old_answer_is_dropped`; `crlf_alone_gives_no_bars`: LF in HEAD, CRLF on disk with `core.autocrlf=true`; `switching_updates_clean_tabs_and_keeps_unsaved_ones`; `a_refused_switch_says_why_and_changes_nothing`; `follow_mode_leaves_a_switch_alone`.
- [ ] **Step 2:** Run `cargo test -p openide scm`. Expected: compile failure.
- [ ] **Step 3:** Implement. Status item `status/branch`, a small ghost button with the settings of `status/changes` (it does not take the keyboard).
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: type a line in a committed file, wait 1 s: PNG shows the bar; tap `status/branch`: `quick-open/list` holds `main` and `other`.
- [ ] **Step 6:** Commit `feat: branches and changed lines`.

---

### Task 15: Language servers: transport and life cycle

**Files:** Create `lsp/mod.rs`, `lsp/transport.rs`, `lsp/client.rs`, `lsp/uri.rs`, `lsp/fake.rs`. Modify `crates/openide/Cargo.toml` (`lsp-types = "0.97"`), `config.rs` (agent crate), `app.rs`, `status.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: `tools::kill_tree`, `app::Wake`, `Ide::tick`, `Overlay::Confirm`.
- Produces:

```rust
// transport.rs
#[derive(Default)] pub struct Frames { .. }  impl Frames { pub fn feed(&mut self, bytes: &[u8]) -> Result<Vec<serde_json::Value>, String>; }
pub enum Incoming { Message(Value), Closed(String /* why, already filtered */) }
pub struct Launch { pub program: PathBuf, pub args: Vec<String>, pub root: PathBuf, pub scrub_env: Vec<String> }
pub struct Conn { pub incoming: Receiver<Incoming>, /* Sender<Vec<u8>> to the writer, child */ }
impl Conn {
    pub fn start(l: &Launch, wake: Wake) -> io::Result<Conn>;
    pub fn over(read: impl Read + Send + 'static, write: impl Write + Send + 'static, wake: Wake) -> Conn;   // tests and fake.rs
    pub fn send(&self, message: &Value);
}
pub fn find_program(name: &str, path: &OsStr) -> Option<PathBuf>;     // absolute PATH entries only; on Windows .exe, .cmd, .bat in this order
pub fn filter_stderr(text: &str) -> String;                           // the last line that is not empty, no control characters, home folder as ~, at most 200 bytes
// uri.rs
pub fn uri_of(path: &Path) -> Option<lsp_types::Uri>;  pub fn path_of(uri: &lsp_types::Uri) -> Option<PathBuf>;
// client.rs
#[derive(Clone, Debug, PartialEq)] pub enum State { Starting, Ready, Stopped(String) }
pub enum Ask { Initialize }                                           // Tasks 17 to 19 add theirs, each with the path and text it was asked for
pub struct Client { pub name: String, pub state: State, pub caps: ServerCapabilities, /* conn, next id, pending: HashMap<i64, (Ask, Instant)> */ }
impl Client {
    pub fn request(&mut self, method: &str, params: impl Serialize, ask: Ask, limit: Duration, now: Instant);
    pub fn notify(&mut self, method: &str, params: impl Serialize);
    pub fn pump(&mut self, now: Instant) -> Vec<Event>;               // answers the server's own requests itself
    pub fn stop(self);                                                // shutdown, exit, 2 s, kill_tree; on a thread
}
pub enum Event { Ready, Reply(Ask, Result<Value, String>), Notification(String, Value), Stopped }
// mod.rs
pub struct ServerSpec { pub name: &'static str, pub command: &'static str, pub args: &'static [&'static str], pub files: &'static [(&'static str /* extension */, &'static str /* languageId */)] }
pub const SERVERS: &[ServerSpec];
#[derive(Default)] pub struct Lsp { pub clients: Vec<Client>, /* wanted, restarts */ }
impl Ide { pub fn want_server(&mut self, path: &Path); pub fn answer_servers(&mut self, allow: bool); pub fn pump_lsp(&mut self) -> bool; pub fn restart_server(&mut self); }
```

`SERVERS`: `rust-analyzer` [] (rs rust); `typescript-language-server` [`--stdio`] (ts, mts, cts typescript; tsx typescriptreact; js, mjs, cjs javascript; jsx javascriptreact); `pyright-langserver` [`--stdio`] (py, pyi python); `gopls` [] (go go); `clangd` [] (c c; h, cc, cpp, cxx, hpp, hh cpp). `cfg.language_servers` comes first by extension; an empty `command` turns the server for those extensions off. A `command` is a name on PATH or an absolute path; anything else is refused with a notice.

**When one starts.** `want_server` is called where the user brings a file up: `open_for_user`, a click on a tab, `open_start`, `restore_tabs`. Not by `open_file` or follow mode. For a file inside the folder with a server that is installed: folder allowed → start; denied → nothing; not asked yet → `Overlay::Confirm`: `Start rust-analyzer for this folder? Language servers may run code from the folder, such as build scripts.` with `Start` and `Not in This Folder`, saved in `language_server_folders`; Escape saves nothing, and it asks again the next time OpenIDE starts. If another overlay is open it asks at the next such moment. No server on PATH: nothing happens and the status item says `rust-analyzer not found`.
**Environment.** Working directory is the folder; `NoDefaultCurrentDirectoryInExePath=1` (a `.cmd` wrapper would run a `node.exe` planted in the folder), `RUSTUP_AUTO_INSTALL=0`, the providers' `key_env` names removed, no window, own process group on Unix.
**Handshake.** `positionEncodings: ["utf-16"]`; a server that picks another is stopped. `workspaceFolders` and `rootUri` name the folder. Requests from the server: `workspace/configuration` → one `null` for each item; `client/registerCapability`, `client/unregisterCapability`, `window/workDoneProgress/create`, `window/showMessageRequest` → `null`; `workspace/workspaceFolders` → the folder; `workspace/applyEdit` → `{"applied": false}`; anything else → error `-32601`. `window/logMessage` and `window/showMessage` are dropped.
**The end.** Closed pipes, a frame that breaks the rules or `initialize` over time → `Stopped`. It starts again by itself up to 3 times within 180 s, then the notice says `rust-analyzer stopped: <filter_stderr>. Run "Restart Language Server" to try again.` Opening another folder drops all clients at once: their channels close, so no late answer counts, and `stop` ends them. `shut_down` waits for all of them in its `thread::scope`. An answer that comes after its limit is dropped; at the limit `$/cancelRequest` is sent.

`fake.rs`: `pub fn connect(file: &Path, root: &Path, wake: Wake) -> io::Result<Conn>`, a server on a thread over `std::io::pipe()`. The JSON: `{"capabilities": {..}, "replies": {"<method>": <result>}, "diagnostics": {"<path>": [..]}, "log": "<file>"}`; `$ROOT` stands for the folder's URI; diagnostics are sent after `didOpen` and `didChange` of the path; every message received goes to `log` as one line. In debug builds `OPENIDE_FAKE_LSP=<file>` stands in for every server.

- [ ] **Step 1: Failing tests:**
  - `transport.rs`: `frames_split_and_join`: one frame fed byte by byte, two in one feed, header names in any case, an extra `Content-Type`; `bad_frames_are_errors`: no length, length `99999999999`, 9 kB without a blank line, a body that is not JSON; `a_length_counts_bytes`: body with `é`.
  - `find_program_ignores_the_folder`: PATH `.;<dir>` with `x.cmd` in both → the one in `<dir>`; `x.exe` before `x.cmd`.
  - `filter_stderr_cases`: `"\x1b[31mbad\x1b[0m\n\n"` → `"bad"`; a text with the home folder → `~`; 300 letters → 200.
  - `uri.rs` `paths_and_uris` (Windows): `G:\New folder\ü#.rs` ↔ `file:///G:/New%20folder/%C3%BC%23.rs`; `path_of("file:///g%3A/a.rs") == G:\a.rs`; `file://server/share/a` ↔ `\\server\share\a`; `untitled:x` → `None`; an invalid `%zz` → `None`.
  - `client.rs` over `Conn::over`: `handshake`: the fake gets `initialize`, then `initialized`, state `Ready`; `the_servers_requests_are_answered` (each method above, by id, also a string id); `a_server_that_never_answers_is_stopped`: with an explicit `now + 60 s`; `a_closed_pipe_is_stopped`; `garbage_is_stopped`; `an_answer_after_its_limit_is_dropped`.
  - `mod.rs`: `the_folder_is_asked_about_once`; `an_agents_file_starts_nothing`: follow mode brings up `a.rs` in an allowed folder → `clients.is_empty()`; `another_folder_ends_the_servers`; `three_restarts_then_it_stays_stopped`; `an_old_config_still_loads`.
  - `no_process_is_left`: `Conn::start` with a program that sleeps (`cmd.exe /c ping -n 60 127.0.0.1` on Windows); after `stop` the pid is gone within 5 s (`sysinfo`).
- [ ] **Step 2:** Run `cargo test -p openide lsp`. Expected: compile failure.
- [ ] **Step 3:** Implement. Status item `status/lsp`: name and `starting`, nothing more when ready, `stopped`, `not found`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless without the fake, `F` with `main.c`: open it, PNG: the question; tap `confirm/openide.lsp.allow`, wait 3 s: `status/lsp` shows `clangd` without `stopped` (LLVM's `clangd` is on this machine; say in the report if not). After the run no `clangd.exe` started by it is left.
- [ ] **Step 6:** Commit `feat: start and stop language servers`.

---

### Task 16: Document sync, diagnostics, Problems

**Files:** Create `problems.rs`. Modify `lsp/mod.rs`, `lsp/client.rs`, `editor.rs`, `terminal_view.rs`, `app.rs`, `status.rs`, `watch.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: Task 15; `text_pos::{Lines, Spot, Unit}`; `Ide::tick`; `Ide::select_spots`; `CodeEditor::text_decorations`.
- Produces:

```rust
// lsp/mod.rs
pub struct Synced { pub version: i32, pub sent: String }                         // for each open document a server has
impl Ide {
    pub fn sync_docs(&mut self, now: Instant, flush: bool) -> Option<Instant>;   // didOpen, didChange, didClose, by comparing with `docs`
    pub fn server_for(&mut self, path: &Path) -> Option<&mut Client>;            // Ready, and the document is synced
}
// problems.rs
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord)] pub enum Severity { Error, Warning, Info, Hint }
pub struct Problem { pub start: Spot, pub end: Spot, pub severity: Severity, pub message: String, pub source: String }   // UTF-16
#[derive(Default)] pub struct Problems { pub files: BTreeMap<PathBuf, Vec<Problem>>, /* server of each */ }
impl Problems { pub fn count(&self, s: Severity) -> usize; pub fn at(&self, path: &Path, text: &str, offset: usize) -> Vec<&Problem>; }
pub fn underlines(s: &Ide, doc: &Doc, k: &Kit) -> Vec<TextDecoration>;
// app.rs
#[derive(Default)] pub enum Panel { #[default] Terminal, Problems }   // Ide::panel
```

**Sync.** Documents inside the folder, titled and up to 1 MiB (1 048 576 bytes); others get no language features. The text sent is the editor's, with `\n`. Always the whole text, which both sync kinds allow. `sent` is compared with the text in the editor, so every way to change a document counts, also reload and undo. A changed path is `didClose` and `didOpen`. `didSave` after `Ide::write` if the server wants it. `files_changed` sends `workspace/didChangeWatchedFiles` with up to 500 paths, each Created or Changed if it exists, else Deleted.
**Diagnostics.** A version older than `version` is dropped. Paths are compared by `path_of`, ignoring case on Windows, and stored in the form of the open document if there is one. A path outside the folder is dropped. An empty list removes the file; a server that stops or a folder that changes removes all of its own. Messages have control characters made visible and are cut at 2 000 bytes.
**Underlines** are computed from the current text on each view of the document; after an edit they may stand a little off until the server answers (`shortcut:` comment). An empty range covers the character at it, or the one before at the end of a line. Colours: the `icon` colour of the kit's danger, warning and info roles (`k.c.info.icon` is in use already); hints get a dotted line.
**Panel.** The bottom panel gets a `SegmentedControl` Terminal, Problems before the terminal's tabs. Problems is a `Tree` grouped by file, errors first; a row opens the file at the place. Opening Problems starts no terminal. `workbench.action.terminal.toggleTerminal` while Problems shows switches to the terminal.

- [ ] **Step 1: Failing tests** with `fake.rs`:
  - `edits_reach_the_server_after_a_pause`: the log holds `didOpen` version 1, after an edit and `tick(+199ms)` nothing more, after `tick(+200ms)` `didChange` version 2 with the whole text; `flush` sends at once.
  - `renaming_and_closing_a_tab_close_the_document`; `large_untitled_and_outside_documents_are_not_sent`.
  - `underlines_land_on_the_right_bytes`: line `let 😀 = ไทย;`, range from UTF-16 9 to 12 → bytes of `ไทย` (`11..20`); an empty range at the end of a line → its last character; line 99 → no panic.
  - `old_diagnostics_are_dropped`, `a_drive_letter_in_small_letters_is_the_same_file`, `problems_outside_the_folder_are_dropped`, `a_stopped_server_takes_its_problems_along`, `problems_are_bounded` (1 001 for one file → 1 000).
  - `opening_a_problem_selects_it`.
- [ ] **Step 2:** Run `cargo test -p openide -- lsp problems`. Expected: compile failure.
- [ ] **Step 3:** Implement. Keys: `panel/view`, `problems/tree` with ids `<path>` and `<path>#<n>`, `status/problems` (`2 errors, 1 warning`, a button for the panel; hidden with no problems).
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with `OPENIDE_FAKE_LSP` and one error: PNG with the wavy line; `mod+shift+m`, tap `a.rs#0`: `editor/code` focused with the range selected. Then once with the real `clangd` on `int main() { return x; }`: `status/problems` says `1 error`.
- [ ] **Step 6:** Commit `feat: diagnostics and the problems panel`.

---

### Task 17: Completion and signature help

**Files:** Create `lsp/typing.rs`. Modify `lsp/mod.rs`, `lsp/client.rs`, `editor.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: `sync_docs(now, true)`, `server_for`, `text_pos`, `Doc::replace_recorded`, `Cx::caret("editor/code")`, `PopupList`, `rune_kit::list_nav::NavPolicy::search_list(false).decode(ev, 10)`, `rune_kit::headless::score_combobox_match(query, value) -> Option<i32>`, `HoverCard`.
- Produces:

```rust
pub struct Completion { pub path: PathBuf, pub start: usize /* byte where the typed word begins */, pub before: String /* the text up to start */,
                        pub items: Vec<lsp_types::CompletionItem>, pub shown: Vec<usize>, pub active: usize, pub incomplete: bool }
pub struct Signature { pub path: PathBuf, pub caret_line: usize, pub label: String, pub active: Option<Range<usize>>, pub doc: String }
pub completion: Option<Completion>, pub signature: Option<Signature>,          // fields of Lsp
Ask::Completion { path: PathBuf, sent: String, at: usize }, Ask::Signature { path: PathBuf, sent: String, at: usize }
pub fn accept(text: &str, caret: usize, c: &Completion, item: &lsp_types::CompletionItem) -> Option<(String, usize)>;   // the new text and caret
impl Ide { pub fn suggest(&mut self); pub fn typed(&mut self); pub fn accept_completion(&mut self); pub fn close_completion(&mut self); pub fn parameter_hints(&mut self); }
pub fn on_key(s: &mut Ide, ev: &KeyEvent, tx: &mut Tx) -> bool;                // CodeEditor::on_key
```

It asks on Ctrl+Space, after the first letter of a word, and after a trigger character of the server; not in the middle of an IME composition. An answer counts only if the document is the same, the caret is still in that word, and `before` is unchanged; what was typed since only filters. `incomplete` asks again with each letter. Up, Down, Page keys move, Enter and Tab accept, Escape closes; every other key goes on to the editor. It closes when the caret leaves the word, the tab changes, the editor loses the keyboard, an overlay opens, or nothing matches. No row is chosen for the user except the first.
`accept` replaces from the start of the item's edit (else `start`) to the caret with `textEdit.newText`, `insertText` or `label`; an `InsertReplaceEdit` uses `insert`. `additionalTextEdits` before `start` are applied in the same undo step; if one lies after `start` it returns `None` and nothing changes. The list says `snippetSupport: false`; an item that is a snippet anyway is inserted as plain text without `$0` and `${1:x}` marks.
The signature shows above the caret with the active parameter in bold, on the server's trigger characters and on its command; it closes with Escape, when the caret leaves the line, or on an empty answer.

- [ ] **Step 1: Failing tests:** `accept_cases`: text `"é.le"`, caret at the end, item `textEdit` for UTF-16 2..4 `len()` → `"é.len()"`; the user typed one more letter since → that letter is replaced too; `insertText` alone; an import added at line 0 moves the caret by its length and one undo takes back both; an additional edit after `start` → `None`; `snippet_marks_are_removed`: `foo(${1:x})$0` → `foo(x)`. With the fake: `typing_a_word_asks_once_and_filters`: `l`, `e` → one request in the log, `shown` keeps `len`, drops `push`; `an_answer_for_another_text_is_dropped`: change the text before the word first; `keys_go_to_the_editor_while_it_is_closed`; `a_list_never_opens_over_a_dialog`; `parameters_follow_the_answer`: `activeParameter: 1` → its range.
- [ ] **Step 2:** Run `cargo test -p openide typing`. Expected: compile failure.
- [ ] **Step 3:** Implement with `PopupList::new("suggest/list", "").anchored_rect(caret, Side::Bottom, Align::Start, 4.0).boundary("editor/body")`, `.non_blocking_dismiss(true)`, up to 100 rows with the item's `detail` as description; `lsp/signature` as a `HoverCard` with `Placement::TopStart`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with the fake: type `le`, wait 0.8 s: PNG with the list under the caret; Enter: the text is complete and `editor/code` still focused.
- [ ] **Step 6:** Commit `feat: completion and parameter hints`.

---

### Task 18: Hover, definition, references

**Files:** Create `lsp/jump.rs`. Modify `lsp/mod.rs`, `lsp/client.rs`, `editor.rs`, `quick_open.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: Task 16; `Problems::at`; `Ide::{open_for_user, select_spots, tick}`; `Picker`; `CodeEditor::{on_hover_offset, on_input_press, multi_caret_click}`; `Cx::layout`; `Markdown::new(text).key(..).build(k)`.
- Produces:

```rust
pub struct Hover { pub path: PathBuf, pub range: Range<usize>, pub text: String /* markdown, at most 100 kB */ }
pub struct Target { pub path: PathBuf, pub start: Spot, pub end: Spot }                    // UTF-16
pub hover: Option<Hover>, pub places: Vec<Target>,                                         // fields of Lsp
Ask::Hover { path: PathBuf, sent: String, at: usize }, Ask::Definition { path: PathBuf, sent: String }, Ask::References { path: PathBuf, sent: String }
Overlay::Places(Picker)
impl Ide { pub fn hover_at(&mut self, offset: Option<usize>, now: Instant); pub fn show_hover(&mut self); pub fn go_to_definition(&mut self); pub fn find_references(&mut self); pub fn go_to_place(&mut self, i: usize); }
```

The hover comes 500 ms after the pointer rests on a word, through `tick`; it shows the problems there first, then the server's text, and goes when the pointer leaves both, on a key, on scrolling or on a change of the text. `editor.action.showHover` does it at the caret. The card hangs from an invisible highlight keyed `lsp/hover-anchor` read with `cx.layout`; its markdown loads no images and follows no links.
F12 and Ctrl+click ask for the definition; Ctrl+click is taken in `on_input_press` with `glyph_offset()`, and adding a caret moves to Alt+click. One place is opened at once, several come in the picker, none says `No definition found.` If the text or the tab changed since the question, the answer is dropped. References always use the picker, first 200, `path:line` with the line's text, read on the UI thread only for files that are open and else left out of the label. A target outside the folder opens as an outside file, without language features. A target that is no `file:` URI: `Can't open <uri>.` cut to 200 bytes.

- [ ] **Step 1: Failing tests:** `answers_come_in_three_forms`: `Scalar`, `Array`, `Link` of `GotoDefinitionResponse` → the same `Target`; `one_definition_opens_and_selects`: in another file with CRLF and an emoji before it on the line → the selection is the name; `several_definitions_are_listed`; `an_answer_after_a_tab_change_is_dropped`; `hover_waits_and_shows_problems_first`: `hover_at(Some(3), t)`, `tick(t+499ms)` no request, `tick(t+500ms)` one; the card's text begins with the problem; `leaving_before_the_time_asks_nothing`; `a_definition_outside_opens_without_a_server`; `hover_contents_cases`: `Scalar`, `Array` with a language → a fenced block, `Markup`.
- [ ] **Step 2:** Run `cargo test -p openide jump`. Expected: compile failure.
- [ ] **Step 3:** Implement. Keys: `lsp/hover`, `quick-open/*` for the places.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with the fake: put the caret on a name, F12: the other file is in front with the name selected; `shift+f12`: `quick-open/list` with the places; Show Hover from the palette: `lsp/hover` in the dump, and in the PNG beside the word.
- [ ] **Step 6:** Commit `feat: hover, definitions and references`.

---

### Task 19: Rename and format

**Files:** Create `lsp/edits.rs`. Modify `lsp/mod.rs`, `lsp/client.rs`, `quick_open.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: `Ide::bulk_edit(what, Vec<FileEdit>, ask)` (Task 4), `text_pos::{Change, Unit::Utf16, apply}`, `Doc::replace_recorded`, `TextEdit::word_at(usize) -> Range<usize>`, `Picker`.
- Produces: `pub fn file_edits(edit: lsp_types::WorkspaceEdit, root: &Path) -> Result<Vec<(PathBuf, Option<i32> /* version */, Vec<Change>)>, String>`; `Ask::Rename { path: PathBuf, sent: String }`, `Ask::Format { path: PathBuf, sent: String }`; `Overlay::RenameSymbol(Picker)`; `Ide::{start_rename_symbol, rename_symbol(&mut self, name: &str), format_document}`.

Rename: F2 opens the box with the word at the caret selected; one row `Rename to <name>`; Enter sends the request. `file_edits` reads `changes` and `document_changes`; it fails for the whole edit if it makes, renames or deletes files, names a path outside the folder, or an open document's version is not the one sent. The client says it has no `resourceOperations`. An edit of the document in front alone is applied in the buffer, unsaved. An edit of more files goes through `bulk_edit("Rename", .., ask: true)` with the rules of Task 4; the stamps are taken from the files' metadata when the answer comes.
Format: `tabSize` and `insertSpaces` from the settings; the edits are applied as one undo step, and only if the text is the one that was sent, else `The file changed while it was being formatted.` The caret stays on its line and column as far as they exist. A server without the ability: `rust-analyzer can't format this file.` Nothing is saved.

- [ ] **Step 1: Failing tests:** `file_edits_reads_both_forms`; `file_edits_refuses` (a `CreateFile`; `$ROOT/../x.rs`; an `untitled:` URI); `rename_in_one_file_stays_unsaved_and_undoes_at_once`: `"let é = é;"` → both renamed at the right bytes; `rename_across_files_asks`: question with `3 places in 2 files`; after the answer the closed CRLF file keeps its endings and the unsaved tab stays unsaved; `an_old_version_is_refused_whole`: nothing changes in any file; `format_is_one_undo`; `format_after_typing_is_dropped`; `format_keeps_the_caret_line`; `overlapping_edits_change_nothing`.
- [ ] **Step 2:** Run `cargo test -p openide edits`. Expected: compile failure.
- [ ] **Step 3:** Implement. **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with the fake: F2, type `total`, Enter: PNG with the question; confirm; both files hold `total`. `shift+alt+f` with a canned answer: the text is formatted, the tab unsaved.
- [ ] **Step 6:** Commit `feat: rename symbols and format documents`.

---

### Task 20: Two editor groups

**Files:** Create `groups.rs`. Modify `app.rs`, `doc.rs`, `editor.rs`, `follow.rs`, `find.rs`, `inline_edit.rs`, `explorer.rs`, `commands.rs`, `main.rs`, and in `lsp/` and `scm.rs` every use of the keys `editor/code` and `editor/body`.

**Interfaces:**
- Consumes: `SplitPane::horizontal`, `TabStrip::{tear_out, on_tear_move, on_tear_out, build_layered}`, `TearOutSpec { detach_distance: 36.0, reattach_distance: 24.0, lone: true }`, `TabDragState::{set_incoming, incoming_slot}`.
- Produces:

```rust
// doc.rs
pub group: usize,                       // 0 or 1, field of Doc
// groups.rs
pub struct Groups { pub focused: usize, pub split: bool, pub other_front: Option<PathBuf> /* in front in the other group */, pub ratio: f32, pub drags: [TabDragState; 2] }
impl Ide {
    pub fn split_editor(&mut self); pub fn move_to_group(&mut self, i: usize, group: usize, at: Option<usize>); pub fn focus_group(&mut self, group: usize);
    pub fn in_group(&self, group: usize) -> impl Iterator<Item = usize>;   // indexes of docs, in tab order
}
pub fn key(group: usize, key: &'static str) -> &'static str;   // "editor/code" -> "editor2/code"; "tabs" -> "tabs2"; and so on, from one table
```

`docs` stays one list and `active` stays the document in front of the **focused** group, so everything that asks `active_doc()` keeps its meaning. A file is open in one group at a time (one `TextEdit` holds one caret). `Ide::tab_drag` goes.
- `splitEditor` opens the second group and moves the tab in front there. If it is the only tab, it stays and the empty second group gets the focus; the next file opens in it.
- Opening a file that is open in the other group goes to that group. New files open in the focused one. A group whose last tab goes closes, except right after a split; then the second becomes the first.
- `remove_tab` chooses the next tab within the group; `move_tab(from, to)` counts within the group. `other_front` follows renames, moves and Save As.
- A click into an editor or its tabs, or Ctrl+1 and Ctrl+2, focuses the group (`CodeEditor::on_focus_change`).
- The first group keeps today's keys. Both lie in an element that keeps the key `editor/pane`, by which follow mode knows that the user is in the editor. `Effect::{Focus("editor/code"), ShowMatch, ShowFollowed}` go to the focused group in `run_effects`.
- Follow mode shows changes in the focused group, and changes the focus of none. Its `show_change` uses the same function as `show_tab` to bring a document to the front, without `following.leave()`.
- Dragging: a tab torn out of its strip shows its place in the other strip while it is over it (`set_incoming`); released over the other group's area it moves there, elsewhere it goes back. With one group, releasing over the right half of the editor splits.
- Closing the window and restoring: all tabs come back in the first group.

- [ ] **Step 1: Failing tests:** `splitting_moves_the_tab_in_front`; `a_single_tab_stays_and_the_next_file_opens_beside_it`; `a_file_is_open_once`: open in group 1 what group 0 holds → group 0 focused, one document; `closing_the_last_tab_closes_the_group`: focus goes to a document of the other group and `other_front == None`; `closing_never_shows_a_tab_of_the_other_group_as_next`; `reordering_counts_within_the_group`: documents in the order of groups 0,1,0: `move_tab(0, 1)` in group 0 swaps only its two; `rename_keeps_the_other_front`; `save_all_asks_for_both_groups`; `the_effects_go_to_the_focused_group`: `key(1, "editor/code") == "editor2/code"`; `follow_mode_stays_out_of_the_group_with_the_keyboard`. All earlier tests pass without a change to what they assert.
- [ ] **Step 2:** Run `cargo test -p openide`. Expected: compile failure.
- [ ] **Step 3:** Implement the model and commands first, run the tests, then the view and the drag. Keys: `editor/split`, `editor/split-handle`, `tabs2`, `editor2/code`, `editor2/body`, `editor2/top`, `editor/split-button`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: open `a.txt` and `b.txt`, `{"type":"key","name":"\\","cmd":true}`: PNG with two groups, `editor2/code` focused; type `x`: only `b.txt` is unsaved; drag `t-b.txt` to `t-a.txt`: one group with both tabs. Repeat Task 17's check in the second group: the list hangs from that group's caret.
- [ ] **Step 6:** Commit `feat: two editor groups`.

---

## Done means

`cargo test --workspace` passes; `cargo clippy --workspace --all-targets` is clean; `cargo build --release -p openide` succeeds on Windows; every headless check above was run and its PNG looked at; an old `config.json` from the first version opens with its providers, theme and folder. By hand, in a release build: a real rust-analyzer on this repository (underlines, completion, rename across two files), Replace All while Claude Code works in the terminal, a commit with a hook, the window closed while a server runs, and the manual checks the spec carries over from the first version.
