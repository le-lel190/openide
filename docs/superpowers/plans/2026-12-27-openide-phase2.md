# OpenIDE Phase 2 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Close the gap between the first version and an everyday editor: search and replace across files, untitled/outside files and file operations, editor settings and user key bindings, git, language servers, and two editor groups.

**Architecture:** All new code is in the app crate `openide`. Engines without Rune types (`search.rs`, `text_pos.rs`, `bulk.rs`, `git.rs`, `lsp/`) are unit-tested on their own; each has a view module beside it. Every engine that does IO runs on its own thread, sends results over a channel, calls `Ide::wake_handle()`, and is taken in by a pump in `app::poll`. Anything that writes files for the user goes through one job (`bulk.rs`, `file_ops.rs` or the git worker) during which `pump_watch` leaves the watcher's batches in their channel, so follow mode never takes the user's work for an agent's.

**Tech Stack:** Rust 1.100, edition 2024, Windows first. Rune, `rune-kit`, `rune-theme-opencode`, `rune-fs-watch` at rev `fe9b5cfd5409a32d66958d3ecad4645197ae2c75`. Already there: `ignore` 0.4, `serde_json` 1, `alacritty_terminal`, `portable-pty`, `sysinfo`, dev `tempfile`. New, in `crates/openide/Cargo.toml` only: `regex = "1"` (Task 2; only `regex-automata` is in the tree today) and `lsp-types = "0.97"` (Task 16; it brings `fluent-uri`, `serde_repr` and `bitflags` 1 with it).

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
- Only Tasks 2 and 16 edit `Cargo.toml`. No other dependency: `openide` has `serde_json` but not `serde`, so its own code names no `serde` trait. `THIRD_PARTY_NOTICES.md` names Rune only, for all crates of the first version too; it stays so here, and a list of every crate in the binary is work for the release.
- A module that is used only from a later task gets `#[allow(dead_code)] // Task N uses it` on its `mod` line; Task N takes that away.
- One commit per task, message as given. No co-author or AI attribution trailer in any commit.
- The app works after every task. Before each commit: `cargo test --workspace`, `cargo clippy --workspace --all-targets` and `cargo fmt --check` pass.
- Each UI task updates `README.md` (feature list, key table, known limits) and adds to `AGENTS.md` what it learned about Rune, in the same commit.
- An old `config.json` without the new fields still loads, with the defaults below. Every new struct in it has `#[serde(default)]`.
- Pumps join `app::poll` with `|`, not `||`. A pump that takes a limited number of messages in one poll and stops at that limit calls `wake_handle()` itself for the rest: `poll` does not run in an idle window.
- Every program the app starts (git, language servers) gets the environment agent commands get: the variables named as `key_env` of any provider are removed. No shell, fixed arguments, a time limit on each request or run, no window (`CREATE_NO_WINDOW`), and on Unix its own process group, which `tools::kill_tree` needs.
- A job that writes files finishes, or is cancelled between files, never in the middle of one. Jobs that may write many files (bulk edit, copy) write to a temp file beside the target, `.openide-tmp-<n>`, and rename it; `Watch` drops every path with a part that starts with `.openide-tmp-`, and on any failure the temp file is removed. While a bulk edit or a git job that changes something runs (`Ide::unfinished()`), closing the window and opening another folder do nothing but say `Still writing files. Try again in a moment.`; a copy is cancelled instead.
- Every place that **reads** a key of the editor goes through `Ide::editor_key(&self, key: &'static str) -> &'static str` (Task 1): `focus_within`, `run_effects`, `anchor_key`, `focus_return_key`, `boundary`, `Cx::caret`, `Cx::window_layout`. `Effect::Focus("editor/code")` in commands stays literal, since `run_effects` translates it.
- `Effect::Focus` for the editor is pushed only while `overlay` is `None`: a question that has just opened keeps the keyboard and gives it back by its `focus`.
- Tests do not depend on the machine. Programs are looked up in `Lsp::path`, empty under `cfg(test)`; under `cfg(test)` `git::run` sets `GIT_CONFIG_NOSYSTEM=1` and `GIT_CONFIG_GLOBAL=/dev/null`, and test repositories come from `testing::repo()` (Task 12), whose own config settles the rest.
- Follow mode tests force it on, poll through `follow.rs`'s test helpers `until` and `sync` (moved to `testing.rs` in Task 4; `app::poll` alone does not run `follow_step`), and look at `session()` after a `sync`, not after a fixed pause.
- `openide.confirm.cancel` (the Cancel button and Escape) forgets whatever a question was about: a task that adds a pending field (`bulk.asked`, `moving`, `scm.discarding`) clears it there and tests that.
- An `Overlay` with a `Picker` needs an arm in `fill_picker`, `picker_mut`, `choose` and `view` of `quick_open.rs`.
- Text that comes from outside (a server, git, a file name) is shown through `agent_panel::visible` or a widget that does not interpret it, and is cut to the limit named here.

## Review Focus

1. A file changes on disk or in the editor between the search and Replace All, or has unsaved edits: nothing is overwritten, nothing is replaced at a stale place and no unsaved edit is saved; untouched lines keep their own line endings, also in a file that mixes CRLF and LF, open or not. (Task 4)
2. Lines with emoji, Thai or CRLF: LSP positions (UTF-16) land on the right bytes for underlines, completion, rename and format. (Tasks 2, 18, 19, 21)
3. A language server that dies, hangs, stops reading, sends garbage, or answers after the folder or text changed: typing goes on, nothing stale is applied, no process is left behind. (Tasks 16, 17, 19, 21)
4. Git with paths that hold spaces, non-ASCII, a leading `:` or `-`, a folder below the repository's root, or no commit yet: the right file is staged, never another one, and discard never loses unsaved text. (Tasks 12, 14)
5. Untitled documents and files outside the folder: closing, Save All, auto save and restart never lose text, never write into the process's working directory, and the agent's tools cannot reach the file. (Tasks 6, 8, 10)

## Decisions

### What Rune has, and what it lacks

Read at the pinned rev. `[k]` is rune-kit.

| Need | What exists | What the plan does |
|---|---|---|
| Diagnostics underline | `CodeEditor::text_decorations(impl IntoIterator<Item = rune::TextDecoration>)`; `TextDecoration::underline(Range<usize>).wavy().color(Color)`, bytes, paint only `[k]` | use it |
| Gutter bars | `CodeEditor::gutter_line_fills(..)`, `GutterLineFill::new(first, last).left_bar(f32, Color)` `[k]` | use it |
| Popup at the caret | `Cx::caret(&self, key: &str) -> Option<[f32; 4]>` (focused field in window points; the caret moving runs the view again) and `PopupList::anchored_rect(rect, Side, Align, gap)`; the list takes no keyboard focus `[k]` | use them |
| Popup at any text offset | a keyed `TextHighlight` (`TextHighlight::new(range, color).key(..)`) read with `Cx::window_layout(key) -> Option<[f32; 4]>` (`Cx::layout` ignores scrolling); `HoverCard::anchor_rect([f32; 4])`, `.placement(Placement)`, `.on_hover(..)`, `.build_overlay(k, layer)` `[k]` | use them |
| Text offset under the pointer | `CodeEditor::on_hover_offset(Fn(&mut S, Option<usize>, &mut Tx))`; `CodeEditor::on_input_press(Fn(&mut S, &InputPress, &mut Tx) -> bool)`, `InputPress::glyph_offset()`, `.mods()` `[k]` | use them |
| Keys before the editor | `CodeEditor::on_key(Fn(&mut S, &KeyEvent, &mut Tx) -> bool)` `[k]` | use it |
| Search results, git list | `Tree` + `TreeModel`: `insert_branch`, `insert`, `row(TreeItem)`, `row_el`, `on_open`, `on_toggle`, `on_menu`; `TreeItem::badge`, `.trailing(El)` `[k]` | use it; `TreeModel` has **no remove**, so a changed list is a new model |
| Marking a match in a row | `TreeItem::highlight(query)` marks only the first case-insensitive occurrence | `row_el` with `El::highlight_texts(FnMut(&str) -> I)` and our own range; it visits every text of the row, the badge too, so compare with the label |
| Regex and case toggles | `FindBar::option(El)`; `Button::pressed(bool)` `[k]` | three small `Button`s |
| Replace field in the find bar | **missing** | a `TextInput` row under the bar |
| Regex search | `rune_kit::search::Fold::find` is plain text only | `search.rs` on the `regex` crate, for files and the find bar |
| Find in a list of files, move a folder, copy a folder | **missing** (`Tx::trash_paths` exists) | `search.rs`, `explorer::move_entry` (exists), `file_ops.rs` |
| Tree drag and drop | `Tree::on_drag_payload(Fn(&S, &str) -> Option<DragPayload>)`; `El::on_payload_drop_as::<S, T>(Fn(&mut S, &T, PointerEvent, &mut Tx))` and `El::on_payload_hover(Fn(&mut S, &PayloadHover, &mut Tx))`, attached per row in `row_el` `[k]` | use them |
| Files on the clipboard | `Tx::copy_rich(ClipboardContent)`, `ClipboardContent::new(text).with_files(paths)`, `Tx::read_clipboard`, `.files() -> &[PathBuf]` | use them |
| File dialogs | `Tx::open_file`, `Tx::save_file(FileDialogOptions, FnOnce(&mut S, FileDialogResult, &mut Tx))`; fields `directory`, `file_name`. Windows asks before replacing a file (`FOS_OVERWRITEPROMPT`) | use them |
| Two editor groups | `SplitPane::horizontal(ratio, first, second)`; `TabStrip::tear_out(Some(TearOutSpec))`, `.on_tear_move`, `.on_tear_out`, `.build_layered(k, layer)`, `TabDragState::set_incoming(Option<[f32; 2]>)` `[k]` | use them; a tab dropped on another strip of the same window is **not** built in: the drop is found by `Cx::window_layout` of the other pane. A tab leaves its strip only after 36 points **across** it, so a level drag onto the neighbour strip does nothing |
| One text in two editors | `TextEdit` holds one caret, one selection and `focused` | **not possible** without two buffers: a file is open in one group at a time |
| Editor font, wrap, indent | `CodeEditor::style(TextStyle)`, `.wrap(bool)`, `.indent(IndentStyle)`, `IndentStyle::{Spaces(usize), Tabs}` `[k]` | use them |
| Multi-caret click | `CodeEditor::multi_caret_click(MultiCaretClick::Alt)`; the default is Ctrl+click | set to `Alt`, so Ctrl+click is go to definition |
| Two-step chords (`ctrl+k ctrl+o`) | `App::keymap` ignores keys while nothing has the focus | not supported; a user binding with one is reported |
| Snippets in completions | **missing** | the client says `snippetSupport: false` |

### New modules

```
crates/openide/src/
  testing.rs      cfg(test): Fixture, poll_until (moved out of app.rs), repo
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
  lsp/jump.rs     hover, definition, references, going back
  lsp/edits.rs    rename and format
  lsp/fake.rs     cfg(test): a scripted server over any two pipes; uses nothing of `crate`
  groups.rs       two editor groups
crates/openide/examples/
  fake_lsp.rs     the same scripted server as a program of its own, for tests and headless checks
```

`fake_lsp` is an example and not a `[[bin]]`, so it is built by `cargo test` and never ships.

### Commands and default keys

`mod` is Ctrl on Windows. "answer" is an answer to a question or a button: empty title, no key.

| Id | Title | Key | Task |
|---|---|---|---|
| `workbench.view.explorer` | Show Explorer | `mod+shift+e` | 1 |
| `openide.side.explorer`, `openide.side.search`, `openide.side.scm` | answer (the activity bar; each calls `press_side`) | | 1, 3, 13 |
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
| `renameFile`, `deleteFile` | as shipped: Rename, Delete | `f2`, `delete` in the explorer | 7 |
| `openide.settings.models`, `openide.settings.editor` | answer (the pages) | | 9 |
| `workbench.action.openSettingsJson` | Open Settings File | | 11 |
| `workbench.action.openGlobalKeybindingsFile` | Open Key Bindings File | | 11 |
| `workbench.view.scm` | Show Source Control | `mod+shift+g` | 13 |
| `git.refresh` | Refresh Source Control | | 13 |
| `git.openChange`, `openide.git.closeChange`, `git.openFile` | answer | | 13 |
| `git.stage`, `git.unstage`, `git.clean` | answer (they need a row) | | 14 |
| `git.stageAll`, `git.unstageAll`, `git.commit` | Stage All Changes, Unstage All Changes, Commit | | 14 |
| `openide.git.confirmDiscard` | answer | | 14 |
| `git.checkout` | Switch Branch | | 15 |
| `openide.lsp.allow`, `openide.lsp.deny` | answer | | 17 |
| `openide.lsp.restart` | Restart Language Server | | 17 |
| `workbench.actions.view.problems` | Show Problems | `mod+shift+m` | 18 |
| `editor.action.triggerSuggest` | Suggest | `ctrl+space` in the editor | 19 |
| `editor.action.triggerParameterHints` | Show Parameters | `ctrl+shift+space` in the editor | 19 |
| `editor.action.showHover` | Show Hover | none | 20 |
| `editor.action.revealDefinition` | Go to Definition | `f12` in the editor | 20 |
| `editor.action.goToReferences` | Find References | `shift+f12` in the editor | 20 |
| `workbench.action.navigateBack` | Go Back | `alt+left` | 20 |
| `editor.action.rename` | Rename Symbol | `f2` in the editor | 21 |
| `editor.action.formatDocument` | Format Document | `shift+alt+f` in the editor | 21 |
| `workbench.action.splitEditor` | Split Editor | `mod+\` | 22 |
| `workbench.action.moveEditorToNextGroup`, `workbench.action.moveEditorToPreviousGroup` | Move Editor to Next/Previous Group | `mod+alt+right`, `mod+alt+left` | 22 |
| `workbench.action.focusSecondEditorGroup` | Focus Second Group | `mod+2` | 22 |

"In the editor" and "in the explorer" are rules of `commands::applies` (Task 1). They name single commands and not all of `editor.action.*`: Find Next, Find Previous and Replace have such ids and must work from the find field, where the place is not `Editor`. From the palette every titled command runs. `mod+o` stays Open Folder, as shipped. A command titled in this table shows in the palette and can be bound; an untitled one cannot.

### Config

`config.json`, in `openide_agent::config::Config`. All other fields stay.

```rust
pub open_files: Vec<PathBuf>,                          // default []       (Task 8)
pub active_file: Option<PathBuf>,                      // default None     (Task 8)
pub editor: EditorConfig,                              //                  (Task 9)
pub language_servers: Vec<ServerConfig>,               // default []       (Task 17)
pub language_server_folders: BTreeMap<String, bool>,   // default {}; folder path -> allowed (Task 17)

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
| copy | `Ide::copying: Option<CopyJob>` | done, or cancelled when the window closes or the folder changes | `pump_copy` |
| git worker, one for all jobs, in order | `Ide::scm: Scm` | its job sender is dropped and the job it is at has ended | `pump_scm` |
| LSP start and reader, writer, stderr: three for each server | `lsp::transport::Conn` | the pipes close | `pump_lsp` |

`pump_bulk`, `pump_copy` and `pump_scm` come before `pump_watch` in `app::poll`. `Ide::writing(&self) -> bool` is true from the start of a bulk edit, copy, stage, unstage, discard or switch until its answer is taken in; `pump_watch` then returns at once and the batches wait in their channel. `Ide::unfinished(&self) -> bool` is `writing()` without the copy, and with a commit. While it is true `close_window`, `on_close_request` (which returns `Defer`) and `open_folder` do nothing but set the notice. A commit is not `writing()`: it may take two minutes, and an agent's work in that time must show. Should the window go all the same, `shut_down` waits for the job that runs.
Reads of git (branch, status, bars) wait behind a commit in the one queue. That is accepted: they are late, not wrong.

### Limits

Search: 10 000 matches, files over 5 MB (`doc::MAX_LEN`) and files with a NUL in the first 8 kB or invalid UTF-8 skipped, 300 bytes of a line shown, matches within one line only. Bulk edit: 2 000 files. Copy: 10 000 entries, 2 GB. Git: status 10 s and 8 MB, 5 000 entries shown; stage, unstage, discard 30 s; switch 60 s; commit 120 s; a blob 2 s and 512 kB; an error text 500 bytes. LSP: frame 64 MB, header 8 kB, 64 MB waiting to be written, `initialize` 60 s, a request 10 s, rename and format 30 s, documents over 1 MiB not sent, changes sent 200 ms after the last key and before each request, 500 ms before a hover, 200 messages for each poll, 1 000 problems for each file and 10 000 in all, a message cut at 2 000 bytes, an error reply cut at 200 bytes, 100 completions shown, 200 references shown, 3 restarts within 180 s, 2 s for the reply to `shutdown` and 2 s for a server to end by itself. Going back: 50 places. Gutter bars: 300 ms after the last key.

### Files outside the folder, and files without a path

- `Doc::path` stays the identity of a document everywhere. An untitled one has the relative path `Untitled-<n>` and `Doc::untitled == true`; no code touches the disk for it. Its tab id is `untitled:Untitled-<n>`, so that it is never taken for a file of that name in the folder.
- An outside file has its absolute path. `Ide::is_inside(&self, path: &Path) -> bool` is `!untitled && path.starts_with(folder)`.
- The agent's tools take a `Workspace` made from `Ide::folder` alone, so neither kind is reachable. The chat's context line names such a document by its file name with `(outside the open folder)` or `(not saved)`, never by its path.
- Language servers and git get only documents inside the folder.

### Language servers and code from the folder

rust-analyzer runs build scripts, and `git status` runs filters named in `.git/config`. So: the first time a folder needs a server OpenIDE asks once ("may run code from this folder"), and remembers the answer; `git status` first runs when the user opens Source Control in that folder, with `core.fsmonitor=false`. The branch name and HEAD blobs come from commands that run nothing from the repository.
Staging runs clean filters; discarding and switching run smudge filters and the `post-checkout` hook; committing runs the commit hooks and `gpg.program`. They run only after the user presses that button, as in the user's own git. Nothing else in the app runs these commands, and Status never runs before Source Control was opened, also not after a switch from the status bar. A bare repository that a clone brought along as plain files is refused (`safe.bareRepository=explicit`).
rustup's `rust-analyzer.exe` is a proxy that may install a toolchain when a `rust-toolchain.toml` asks for one. Servers start with `RUSTUP_AUTO_INSTALL=0`. Whether the installed rustup obeys it is not verified, so a `rust-analyzer` that lies beside a `rustup` program is started only if `rustup which rust-analyzer`, run in the folder with that variable and a limit of 10 s, finds one. This runs on the server's start thread, and only after the user has allowed the folder.

## Task order

1 to 23, one at a time: nearly all touch `app.rs` and `commands.rs`. Goal 1: Tasks 2-5. Goal 2: 6-8. Goal 3: 9-11. Goal 4: 12-15. Goal 5: 16-21. Goal 6: 22-23. Task 23 can be dropped without harm to the rest if Rune does not play along.

**Headless checks.** A step that says "Headless" runs its script like this, in Git Bash, with `F` a fresh temp folder made for the check and `target/snap/<task>.json` the script:

```sh
export WGPU_VALIDATION=0 OPENIDE_CONFIG_DIR=$(mktemp -d); cargo build -p openide
./target/debug/openide.exe "$F" --script target/snap/<task>.json --realtime --at <s> --settle --size 1200x760 --theme dark \
  --snap target/snap/<task>.png --tree target/snap/<task>-tree.json
```

Look at the PNG, at `warnings` in the tree (none new), and at the elements each task names. A repository for a check is made with `git -c init.defaultBranch=main init` and gets `user.name`, `user.email`, `commit.gpgsign=false`, `core.autocrlf=false` and `core.hooksPath=.git/hooks` in its own config.

**Headless checks with a language server** (Tasks 17 to 22) use the fake one. Build it with `cargo build -p openide --example fake_lsp`; it lands in `target/debug/examples/`. Before the run write into `$OPENIDE_CONFIG_DIR/config.json`:

```json
{"language_servers": [{"language": "rust", "command": "<absolute path>/target/debug/examples/fake_lsp.exe", "args": ["<absolute path>/target/snap/<task>-lsp.json"], "extensions": ["rs"]}],
 "language_server_folders": {"<the folder>": true}}
```

`language_servers` comes before the table, so a real `rust-analyzer` on PATH does not start. The folder's string is the one OpenIDE itself writes there: take it from a run that answers the question with `Start` (Task 17's check). Files of other languages may still find a real server on PATH; use `.rs` files, or an entry with an empty `command`.

---

### Task 1: Groundwork: side views, places for keys, the editor's keys, test fixture

**Files:** Create `crates/openide/src/testing.rs`. Modify `app.rs`, `commands.rs`, `explorer.rs`, `inline_edit.rs`, `terminal_view.rs` (its test uses `stays_with_app`), `main.rs`.

**Interfaces:**
- Consumes: `Commands::for_event(&self, &KeyEvent, &Tx) -> Option<&'static str>`, `commands::stays_with_app(id, in_terminal)`, `PaneState::{is_open, set_open, toggle}`, `explorer::view(s, k, layer) -> El`.
- Produces:

```rust
// app.rs
#[derive(Clone, Copy, Debug, PartialEq, Default)] pub enum Side { #[default] Explorer, Search, Scm }   // the last two used from Tasks 3 and 13
pub side: Side,                                   // field of Ide
impl Ide {
    pub fn show_side(&mut self, side: Side); pub fn press_side(&mut self, side: Side);
    /// The key as the focused editor has it. Every place that reads a key of the editor asks here.
    pub fn editor_key(&self, key: &'static str) -> &'static str;                  // returns `key` until Task 22
    pub fn place(&self, focus_within: impl Fn(&str) -> bool) -> Place;            // on_key passes |k| tx.focus_within(k)
}
// commands.rs, replaces stays_with_app
#[derive(Clone, Copy, Debug, PartialEq)] pub enum Place { Editor, Explorer, Terminal, Elsewhere }
pub fn applies(id: &str, place: Place) -> bool;
impl Commands { pub fn for_event(&self, ev: &KeyEvent, tx: &Tx, place: Place) -> Option<&'static str>; }   // the first binding whose command applies
// testing.rs (cfg(test)): app.rs's Fixture and poll_until, moved, all pub(crate)
```

`show_side` opens the side bar and shows the view. `press_side` is for the activity bar: it closes the side bar if that view shows, else calls `show_side`. `place` asks for `terminal_view::VIEW`, `editor_key("editor/code")`, `"explorer/tree"` in this order; an inline rename in the tree (`files.editing().is_some()`) is `Elsewhere`, so its field keeps every key. `applies` keeps today's rule for the terminal and adds: `renameFile` and `deleteFile` only in `Explorer`. Tasks 7, 19, 20 and 21 add their own ids.
Two commands may now have the same keys if no place takes both (F2 in the explorer and in the editor): `bind` panics only if some `Place` applies to both. `for_keys` stays as it is.
Through `editor_key` go: `run_effects` (`Focus`, `ShowMatch`, `ShowFollowed`), and `anchor_key` and `focus_return_key` in `inline_edit::view`.

- [ ] **Step 1: Failing tests.** `commands.rs`: `keys_apply_by_place`: `applies("workbench.action.files.save", Terminal)` is false and true in the other three; `applies("editor.action.nextMatchFindAction", Elsewhere)` (F3 works from the find field); `applies(TOGGLE_TERMINAL, Terminal)`; `applies(COPY, Editor)` is false; `applies("deleteFile", Explorer)` and not in `Editor` or `Elsewhere`. `one_key_for_two_places`: `bind("f2", "renameFile")` and `bind("f2", COPY)` is fine, a second `bind("f2", "workbench.action.files.save")` panics. `app.rs`: `the_place_is_what_has_the_keyboard`: `place` with a closure that is true for `"explorer/tree"` → `Explorer`, and `Elsewhere` after `renameFile` began an edit. `app.rs`: `pressing_the_view_that_shows_closes_the_side_bar`:
  ```rust
  f.ide.press_side(Side::Explorer); assert!(!f.ide.sidebar.is_open());
  f.ide.press_side(Side::Search);   assert!(f.ide.sidebar.is_open() && f.ide.side == Side::Search);
  f.ide.press_side(Side::Search);   assert!(!f.ide.sidebar.is_open());
  f.ide.show_side(Side::Search);    assert!(f.ide.sidebar.is_open());
  ```
- [ ] **Step 2:** Run `cargo test -p openide`. Expected: compile failure.
- [ ] **Step 3:** Implement. `view` picks the side bar's child by `s.side`; `Search` and `Scm` show nothing yet and have no button. The activity button `activity/explorer` runs `openide.side.explorer`, which calls `press_side`; `workbench.view.explorer` itself always shows and pushes `Effect::Focus("explorer/tree")`. The side bar's region label follows the view. `openide.side.*` have no title, so the activity buttons take their label from `workbench.view.explorer` (later `workbench.action.findInFiles` and `workbench.view.scm`): the button's builder gets the id of the label beside the id to run.
- [ ] **Step 4:** Run. Expected: pass, with the old tests unchanged except for the renamed function and the moved fixture.
- [ ] **Step 5:** Headless: tap `activity/explorer`; the tree dump has no `explorer/tree`, and the button's `name` under `accessibility` is `Show Explorer`. Press `mod+shift+e` (`{"type":"key","name":"e","cmd":true,"shift":true}`); it is back.
- [ ] **Step 6:** Commit `feat: side bar views, keys by place, one source for the editor's keys`.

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
pub struct FileHits { pub path: PathBuf, pub id: String, pub stamp: Stamp, pub hits: Vec<Hit>, pub lines: Vec<String> /* what is shown, one for each hit */,
                      pub text: Option<String> /* what was searched, if it came from Job::unsaved */ }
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
  - `unsaved_text_is_searched_instead`: the hits are those of the text given, `text` is `Some` of it; for a file read from disk it is `None`.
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

Tree ids: the file's id, and `<file id>:<line>:<start>` for a match. `find_in_files` shows the view, takes the editor's selection as the query if it is within one line, and selects the field. A search runs on Enter in any of its fields and when a toggle changes, not on each key. A new run, another folder and closing the window stop the one before. Batches of files are added to the model as they come; each poll takes at most 200 and calls `wake_handle()` if it stopped there. The status line says `N results in M files`, plus `, more than 10 000: narrow the search` when cut and `, K files skipped (binary or over 5 MB)`. Opening a match selects it only if the text there still matches; otherwise it opens the file at that line.

`Effect::ShowMatch` scrolls to the highlight keyed `find::CURRENT`, which exists only while the find bar is open. This task gives the editor an invisible highlight with that key at the selection when the bar is closed and `Ide::reveal` (a new `bool`, cleared by the next edit or tab change) is set.

- [ ] **Step 1: Failing tests.** `search_view.rs`:
  - `results_come_in_groups`: fixture with `a.txt` = `"one needle\n"`, `b.txt` = `"needle needle\n"`; type `needle`, run `openide.search.run`, poll until not running: tree children of `None` are `["a.txt","b.txt"]`, of `b.txt` `["b.txt:0:0","b.txt:0:7"]`.
  - `opening_a_match_selects_it`: `open_hit("a.txt:0:4")` → selection `4..10`, effects hold `Focus("editor/code")`.
  - `a_match_that_moved_opens_the_line`: change `a.txt` on disk to `"\n"` first → caret at the end of line 0's text, no panic.
  - `a_bad_expression_is_said_and_runs_nothing`: regex on, text `(` → `error.is_some()`, not running.
  - `more_than_one_poll_takes_wakes_again`: 450 results in the channel: `pump_search` takes 200 and has called the wake handle, three calls take all.
  - `another_folder_ends_the_search`: start, `open_folder(other)`, poll → no files, not running.
- [ ] **Step 2:** Run `cargo test -p openide search_view`. Expected: compile failure.
- [ ] **Step 3:** Implement. Rows through `Tree` with `.row(..)` (file: `TreeItem` with `file_icon` and a count badge; match: the trimmed line) and `.row_el(..)` with `El::highlight_texts` for the match's range. Activity button `icons::MAGNIFYING_GLASS`. Keys: `activity/search`, `search/query`, `search/case`, `search/word`, `search/regex`, `search/include`, `search/exclude`, `search/run`, `search/stop`, `search/status`, `search/error`, `search/tree`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless, `F` with the two files above: `[{"t":0.3,"type":"key","name":"f","cmd":true,"shift":true},{"t":0.6,"type":"type","text":"needle"},{"t":1.4,"type":"key","name":"Enter"},{"t":2.4,"type":"tap","key":"b.txt:0:7"}]`, `--at 3.2`. The tree dump shows `search/status` = `3 results in 2 files`, `editor/code` focused, and the PNG shows the second match selected.
- [ ] **Step 6:** Commit `feat: search across files`.

---

### Task 4: Replace across files

**Files:** Create `bulk.rs`. Modify `search_view.rs`, `app.rs`, `doc.rs`, `watch.rs`, `commands.rs`, `main.rs`, `follow.rs` and `testing.rs` (the test helpers `until` and `sync` move).

**Interfaces:**
- Consumes: `text_pos::{Change, Unit, apply}`, `Matcher::replacement`, `FileHits` (its `text` becomes `FileEdit::buffer`), `Stamp`, `Follow::learn(&mut self, &Path, &str, Eol, own: bool)`, `Follow::own(&mut self, &Path)`, `Ide::reload_clean_docs`, `doc::normalise`, `Overlay::Confirm`.
- Produces:

```rust
// bulk.rs
pub struct FileEdit { pub path: PathBuf, pub stamp: Stamp /* what the file must still have */, pub buffer: Option<String> /* what an unsaved document must still hold */,
                      pub changes: Vec<Change>, pub unit: Unit }
#[derive(Default)] pub struct Bulk { pub asked: Option<(Vec<FileEdit>, usize /* places */)>, /* rx, thread, results */ }
pub fn write_whole(path: &Path, bytes: &[u8]) -> io::Result<()>;     // temp file beside it, then rename
impl Bulk { pub fn running(&self) -> bool; }
impl Ide {
    /// Asks, or starts at once with `ask: false`. `what`: "Replace", "Rename".
    pub fn bulk_edit(&mut self, what: &'static str, edits: Vec<FileEdit>, ask: bool);
    pub fn confirm_bulk(&mut self); pub fn pump_bulk(&mut self) -> bool;
    pub fn writing(&self) -> bool; pub fn unfinished(&self) -> bool;    // app.rs; later tasks add their jobs, see "Threads"
}
// doc.rs
impl Doc { pub fn replace_recorded(&mut self, text: String, caret: usize); }   // one undo step, caret kept on a character
```

What happens to each file when the job starts, also for Replace one and Replace in file:
- **Open, with unsaved edits:** changed in the buffer only, as one undo step; it stays unsaved. Only if its text equals `buffer`; otherwise it is left alone and named in the notice.
- **Not open:** on the thread: metadata must equal `stamp`; not read-only; read; must be UTF-8; `apply` on the raw text; metadata checked once more; `write_whole`.
- **Open, clean:** its `disk_mtime` and `disk_len` must equal `stamp`; then exactly as a file that is not open, so a file with mixed line endings keeps them and no setting tidies it. Text typed into it while the job runs stays: the document then counts as changed on disk, and saving asks.
- A path that is not inside the folder by `Workspace::resolve` is refused. The resolved path is the one written, so a link stays a link.

`write_whole` gives the temp file the target's permissions on Unix; on Windows the new file takes the folder's rights, and a hard link is no longer shared (`shortcut:` comment, `ReplaceFileW` if someone needs them kept).
When the job has ended, `pump_bulk` calls for each written file `follow.learn(path, normalised, eol, true)` and `follow.own(path)`, then `reload_clean_docs()`, whose `Doc::reload` takes the new text as one undo step. `learn` alone is not enough: `Follow` keeps 256 baselines. `own` lasts 3 s and the waiting batches are taken in right after.

At the end one notice: `Replaced N places in M files.` plus `K files were left alone because they changed: a.rs, b.rs, c.rs and 2 more. Search again.` The question: `Replace N places in M files with "x"?` and, when it applies, `K open files have unsaved edits: they are changed but not saved.` Buttons `Replace` (`openide.bulk.confirm`), `Cancel` (`openide.confirm.cancel`, which is also what Escape runs).

Replace one and replace in file act without a question on what is on the screen; Replace All asks. All three are off while the search runs, when `ran` differs from the fields, and Replace All also when `cut`. A job of more than 2 000 files is refused with `Too many files to change at once.` After a job the search runs again.

- [ ] **Step 1: Failing tests** in `bulk.rs` (fixture folder, no agent, follow forced on):
  - `replace_all_asks_then_writes`: two files, `openide.confirm.cancel` leaves both and `bulk.asked` is `None`; `openide.bulk.confirm` and polling until not `writing()` changes both.
  - `each_line_keeps_its_ending`: `b"a x\r\nb x\nc\r\n"`, `x`→`yy` gives `b"a yy\r\nb yy\nc\r\n"`, once with the file closed and once with it open and clean.
  - `typing_after_the_search_changes_nothing`: search, insert a line at the top of the open `a.txt`, Replace All: its text is as typed, the disk unchanged, the notice names it. The same for a file that was unsaved already when it was searched.
  - `a_file_that_changed_since_is_left_alone`: rewrite `b.txt` between the search and the answer: its bytes stay, the notice names it, `a.txt` is replaced.
  - `unsaved_edits_are_changed_and_not_saved`: open `a.txt`, insert `mine `, replace: buffer holds both, disk is unchanged, `dirty()`; one undo takes back only the replacement.
  - `an_open_clean_file_can_be_undone`: after the job disk and buffer agree and `!dirty()`; after `undo` it is `dirty()` with the old text.
  - `follow_mode_does_not_show_the_users_replacement`: 300 files (more than the 256 baselines); after the job and a `sync` `follow.session().is_empty()` and no tab opened.
  - `an_agents_change_during_a_job_is_still_recorded`: while `writing()`, write `c.txt` from outside; after the job `session()` holds exactly `c.txt`.
  - `nothing_closes_during_a_job`: while `writing()`, `workbench.action.closeWindow` → no `CloseWindow` in the effects and no question, and `open_folder(other)` → `folder` unchanged; both with the notice `Still writing files. Try again in a moment.`
  - `a_file_that_cannot_be_replaced_leaves_no_temp_file`: a read-only `b.txt` → bytes as before, named in the notice, no name in the folder starts with `.openide-tmp-`.
  - `a_link_out_of_the_folder_is_not_written` (skips if no link can be made, as the tests in `explorer.rs` do).
- [ ] **Step 2:** Run `cargo test -p openide bulk`. Expected: compile failure.
- [ ] **Step 3:** Implement. `pump_watch` starts with `if self.writing() { return false }`, and `Watch` passes over temp files (Global Constraints). `shut_down` joins the job's thread. Rows get a trailing button `search/replace/<tree id>`. Keys: `search/replace`, `search/toggle-replace`, `search/replace-all`.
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
- `tab_id` of an untitled document is `untitled:Untitled-1`; the tab's name stays `Untitled-1`. `tab_id` takes a `&Path`: it looks the document up by its relative path.
- `new_untitled` takes the lowest `n` from 1 that no open document has. `Doc::save` on an untitled document returns `Err`; `changed_on_disk` is false; `reload` fails.
- `save_active` on an untitled document calls `ask_save_as(i, Stay)`. `save_and_close` passes `CloseTab`; `save_all_and_quit` passes `Quit`, which goes on with the rest after a success. A cancelled dialog ends it with every tab as it was.
- `save_as` refuses a path that is open in another tab: `<name> is open in another tab. Close that tab first.` The dialog has asked about an existing file. It makes the path canonical with `entry_path`, writes with the document's line ending, sets path and `untitled = false`, calls `follow.learn(.., true)`, marks the folder stale in the explorer.
- Open File goes through `open_for_user`; a file outside keeps its absolute path, is saved in place, and its tab's help shows that path. The watcher does not see such files, so `on_focus(true)` calls `reload_clean_docs()`.
- `agent_context` follows "Files outside the folder" above.

- [ ] **Step 1: Failing tests:**
  - `untitled_documents_have_their_own_names`: two new → `Untitled-1`, `Untitled-2`; close the first, new → `Untitled-1`.
  - `an_untitled_document_is_not_a_file_of_that_name`: a file `Untitled-1` in the folder and an untitled document, both open: `close_tab(tab_index("untitled:Untitled-1"))` leaves the file's tab, `tab_index("Untitled-1")` still finds it.
  - `saving_an_untitled_document_asks_where`: type, run `workbench.action.files.save` → effects `[PickSavePath { doc: "Untitled-1", then: Stay }]`; no file named `Untitled-1` in the working directory; `save_as` to `work/n.rs` → on disk, `!dirty()`, `tab_index("n.rs") == Some(0)`, language `rust`.
  - `closing_an_untitled_document_loses_nothing`: `close_tab` asks; `openide.close.save` → tab still there and effect with `CloseTab`; after `save_as(.., CloseTab)` it is gone. An empty untitled tab closes without a question.
  - `save_all_goes_on_after_the_dialog`: a dirty file and a dirty untitled one; `openide.quit.saveAll` → the file saved, effect with `Quit`; `save_as(.., Quit)` → effects end with `CloseWindow`.
  - `save_as_never_takes_another_tabs_file`, `a_failed_save_as_keeps_the_document` (target below a file).
  - `a_file_outside_is_edited_in_place_and_hidden_from_the_agent`: open `dir/out.txt` beside `work`; edit, save → written; `!is_inside`; `Workspace::new(work).resolve("../out.txt")` is `Err`; `agent_context()` holds `out.txt (outside the open folder)` and not the temp dir's path.
  - `coming_back_to_the_window_reads_outside_files_again`: change it on disk, call the part of `on_focus` without `Tx` → new text; with unsaved edits → kept.
- [ ] **Step 2:** Run `cargo test -p openide`. Expected: compile failure.
- [ ] **Step 3:** Implement. The empty editor gets a second button `editor/open-file`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: `mod+n`, type `hi`, `mod+s`, then `{"type":"file-dialog","path":"<F>/new.md"}`; the tab `t-new.md` is there without the unsaved mark and `<F>/new.md` holds `hi`. A second run answers the close question with Cancel: `t-untitled:Untitled-1` is still there.
- [ ] **Step 6:** Commit `feat: untitled files, save as, and files outside the folder`.

---

### Task 7: New folder, move by drag, copy and paste, explorer keys

**Files:** Create `file_ops.rs`. Modify `explorer.rs`, `app.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: `Ide::{start_rename, ask_delete}` (exist; they act on the selected row), `Commands::bind` (Task 1), `Ide::move_entry(&mut self, from: &Path, to: &Path) -> io::Result<()>` (private in `explorer.rs`; it refuses an existing name, moves open tabs and tells follow mode), `Follow::own`, `Ide::writing`, `Place::Explorer`.
- Produces:

```rust
// explorer.rs
pub struct DraggedEntry(pub String);                                     // payload: a tree id
impl Ide { pub fn new_folder(&mut self); pub fn ask_move(&mut self, id: &str, folder: &str /* "" is the root */); pub fn confirm_move(&mut self); }
pub moving: Option<(PathBuf, PathBuf)>,                                  // field of Ide
// file_ops.rs
pub struct CopyJob { pub to: Vec<PathBuf>, /* rx, cancel, thread */ }
pub fn copy_name(name: &str, taken: impl Fn(&str) -> bool) -> String;    // "a.txt" -> "a copy.txt" -> "a copy 2.txt"
impl Ide { pub fn copy_entry(&mut self); pub fn paste_entries(&mut self, from: Vec<PathBuf>); pub fn pump_copy(&mut self) -> bool; }
// app.rs
Effect::CopyFile(PathBuf), Effect::PasteFiles
```

Rules:
- New Folder uses the inline row of New File with an id that ends in a second constant, `NEW_DIR = "//newdir"`. `order` puts both suffixes first; `rename` takes either off, and for this one makes the folder with `fs::create_dir`, never over something that is there.
- F2 runs `renameFile` and Delete runs `deleteFile`, both only while the tree has the keyboard and no name is being typed. Delete asks first, as from the menu.
- Dropping on a folder means into it, on a file means into its folder, on the empty space means the root. Dropping where it already is does nothing. A folder into itself or below is refused. The question: `Move a.txt into src?`, `Move` = `openide.move.confirm`. Unsaved tabs move along and stay unsaved.
- Copy puts the path on the system clipboard as a file and as text. Paste reads files from the clipboard, also those copied in the Windows Explorer, and copies into the selected folder. It never replaces: a taken name goes through `copy_name`. Links inside a copied folder are left out and counted in the notice. Copying a folder into itself is refused. Over 10 000 entries or 2 GB it stops, removes what it made, and says so.
- Each pasted entry, file or whole folder, is built as `.openide-tmp-<n>` in the target folder and renamed to its name at the end, after the same check as in `move_entry` that the name is still free. So nobody sees half a copy, and `cancel`, which is looked at between files and between blocks of 1 MB, has only the temp entry to remove. After a crash such an entry may stay behind; the README says it can be deleted.
- `pump_copy` calls `follow.own(to)` when it ends; `writing()` includes the job, `unfinished()` does not: closing the window and opening another folder cancel it, and `shut_down` waits for its thread.

- [ ] **Step 1: Failing tests:** `copy_name_cases` (`a.txt`, `.env` → `.env copy`, `a.tar.gz` → `a copy.tar.gz`, a second one → `a copy 2.txt`); `new_folder_is_named_then_made` (its row stands first, above the folders); `a_cancelled_copy_leaves_nothing` (cancel after the first of three files: neither the target nor a `.openide-tmp-` entry is there); `a_move_asks_and_open_tabs_follow` (dirty tab: `tab_index("dir/a.txt")`, still dirty, buffer kept; cancel leaves the disk alone); `a_move_never_replaces` (`dir/a.txt` exists: notice with `exists`, both files kept); `a_folder_does_not_go_into_itself` (`ask_move("dir", "dir/sub")` opens no question); `pasting_copies_and_never_replaces`; `follow_mode_leaves_a_paste_and_a_move_alone` (forced on, session empty after a `sync`); `explorer_keys_count_only_in_the_explorer`: `for_keys("f2") == Some("renameFile")`, `for_keys("delete") == Some("deleteFile")`, and `applies` is false in `Editor` and `Elsewhere` for these two, `filesExplorer.copy` and `filesExplorer.paste`.
- [ ] **Step 2:** Run `cargo test -p openide`. Expected: compile failure.
- [ ] **Step 3:** Implement: `Tree::on_drag_payload`, and in `row_el` `on_payload_drop_as::<Ide, DraggedEntry>` plus a fill while hovered, set through `El::on_payload_hover`; the pane gets the drop for the root. Menu items New Folder, Copy, Paste.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: `{"type":"drag","key":"a.txt","to":"src","dur":0.4}`; PNG: the question; tap `confirm/openide.move.confirm`: `<F>/src/a.txt` exists. If the script's drag does not start a payload drag, check with `--window-script` and write the finding in `AGENTS.md`. Then tap `a.txt` in the tree and press F2: the name can be typed; Escape, then Delete: PNG with the question of the recycle bin; Delete pressed in the editor removes a character and asks nothing.
- [ ] **Step 6:** Commit `feat: new folder, move by drag, copy and paste, F2 and Delete in the explorer`.

---

### Task 8: Tabs come back after a restart

**Files:** Modify `crates/openide-agent/src/config.rs`, `app.rs`.

**Interfaces:**
- Produces: `Config::{open_files, active_file}`; `Ide::remember_tabs(&mut self)`, called by `shut_down`; `Ide::restore_tabs(&mut self, files: Vec<PathBuf>, active: Option<PathBuf>)`, called by `open_start`.

Rules: only paths are kept, of saved files, in tab order; never text, never an untitled document. The list belongs to `last_folder`: it is restored when the app starts without an argument, or with that same folder. `open_start` takes `open_files` and `active_file` and compares the folder **before** it calls `open_folder`; `open_folder` clears both when the folder is another one, since it saves `last_folder` at once and a crash would leave the old list beside the new folder. A file that is gone or cannot be edited is left out without a notice. Restoring moves no focus. While `cfg_error` is set nothing is written and no notice is added. A crash loses the list since the last proper close (`shortcut:` comment).

- [ ] **Step 1: Failing tests:** `config.rs` `an_old_file_gets_the_defaults`: `{"dark":true}` → `open_files.is_empty()`. `app.rs` `tabs_come_back`: open `a.txt`, `b.txt`, an outside file and an untitled one with text; front `a.txt`; `shut_down`; a new `Ide` with `open_start(None)` has names `["a.txt","b.txt","out.txt"]`, front `a.txt`, no effects, no notice; the config text does not contain the untitled text; `files_that_are_gone_do_not_come_back`; `another_folder_brings_no_tabs`: `open_start(Some(other))` → no docs; `a_crash_after_changing_folder_brings_no_tabs`: restored tabs, `open_folder(other)`, no `shut_down`, a new `Ide` with `open_start(None)` → folder `other`, no docs; `unreadable_settings_are_not_written_on_closing`.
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

`tidy` removes spaces and tabs at line ends and adds one `\n` to a text that is not empty and lacks it. The caret keeps its place in the text. `Ide::write` tidies first, as one undo step. Turning a setting on changes no file until that file is saved. Every setting counts at once and is saved at once. The page gets its auto save fields in Task 10.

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

Auto save never asks and never overwrites: it passes over untitled documents, documents that `changed_on_disk()` or whose file is not there (`changed_on_disk` is false for those, and saving would bring back what the user, git or an agent deleted), and all documents while an overlay is open or `writing()`. A failed save sets the notice once and is tried again only after the next edit. After a delay it saves without `tidy`, which would move the caret while the user types, and passes over the app's own `config.json` and `keybindings.json`, which would otherwise be loaded half typed (Task 11). `left_editor` saves and tidies **all** unsaved documents, not only the one in front: a save that was passed over while quick open had the keyboard is made up for there. It writes through `Ide::write`, so follow mode learns of it.

- [ ] **Step 1: Failing tests** (all with explicit `Instant`s): `off_saves_nothing`; `after_a_delay_it_saves_once`: edit at `t`, `tick(t+500ms)` → unsaved and the next call at `t+1000ms`; `tick(t+1000ms)` → saved; `it_never_overwrites_a_file_that_changed`: disk changed, `tick(t+2s)` → disk as it was, `dirty()`, no question; `it_does_not_bring_back_a_deleted_file` (after a delay and on leaving the editor: the file stays gone, the tab stays unsaved); `settings_files_are_not_saved_while_typing`; `leaving_the_editor_saves_every_document`; `it_leaves_untitled_documents_alone` (and no file `Untitled-1` appears); `leaving_the_editor_saves_and_tidies`; `after_a_delay_nothing_is_trimmed`; `a_failure_is_said_once`; `follow_mode_does_not_show_auto_saves`.
- [ ] **Step 2:** Run `cargo test -p openide save`. Expected: compile failure.
- [ ] **Step 3:** Implement; the page gets `settings/auto-save` (Off, After a delay, When leaving the editor) and `settings/auto-save-delay`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with `"editor":{"auto_save":"after_delay"}`: type in a file, wait 2 s: the unsaved mark is gone and the file holds the text.
- [ ] **Step 6:** Commit `feat: auto save`.

---

### Task 11: User key bindings and the settings files

**Files:** Create `keymap.rs`. Modify `commands.rs`, `quick_open.rs`, `save.rs` (`save_as` calls `saved`), `app.rs`, `main.rs`.

**Interfaces:**
- Consumes: `Commands::for_event(ev, tx, place)` and `applies` (Task 1), `rune::Chord::{parse, key, has}`, `Chord::same_keys(&self, &Chord, KeyPlatform)` with `KeyPlatform::current()`, `ChordKey::Function`, `Ide::open_for_user`, `Config::load`.
- Produces:

```rust
// keymap.rs
pub struct Loaded { pub keys: Vec<(String, &'static str)>, pub problems: Vec<String> }
pub fn read(json: &str, commands: &Commands) -> Loaded;
// commands.rs
impl Commands {
    pub fn set_user_keys(&mut self, keys: Vec<(String, &'static str)>);
    pub fn bindable(&self, id: &str) -> Option<&'static str>;    // the registered id, if it has a title and is not openide.agent.allow*
    /* for_event */                                              // now user keys first, then defaults; the first that applies
    pub fn keys_for(&self, id: &str) -> Option<&str>;            // was Option<&'static str>; Row::keys in quick_open.rs becomes Option<String>, and its test palette_lists_titled_commands_only compares with as_deref()
}
// app.rs
impl Ide { pub fn load_keys(&mut self); pub fn saved(&mut self, path: &Path); }   // saved: called by write and save_as
```

`keybindings.json` lies beside `config.json`: `[{ "key": "ctrl+shift+f", "command": "id" }]`. Refused, each with one line in the notice while the others count: an unknown command, one without a title, the two approval commands, a chord Rune cannot read, two steps, and a key without Ctrl or Alt that is not F1 to F24 (it would take typing away). A user's key hides the default commands on the same keys (`same_keys`) in the places where the user's command applies; a default that keeps no place counts as hidden, and a command keeps its other keys. `keys_for` does not show a default that is hidden. A file that is not valid JSON changes nothing: the defaults hold and the notice names the line.
Open Key Bindings File makes the file with `[]` if it is missing, then opens it. When `keybindings.json` or `config.json` is saved in OpenIDE, `saved` loads it again; a `config.json` that does not parse sets `cfg_error`, so the app does not write over it, and a later valid save clears that.

- [ ] **Step 1: Failing tests:** `keymap.rs` `user_keys_cases`: a table of JSON → keys and number of problems, with `ctrl+shift+f`→`workbench.action.files.save` good, and `openide.agent.allow`, `openide.agent.allowSession`, `openide.quit.discard`, `no.such`, key `a`, key `enter`, key `ctrl+k ctrl+o`, key `f9` (good); `approvals_can_never_be_bound`: whatever `read` returns, no pair names them, and `set_user_keys` given one drops it. `commands.rs` `a_user_key_hides_the_default`: `ctrl+s` → `workbench.action.closeWindow` with the default `mod+s`: `keys_for("workbench.action.files.save") == None`; a user's `f2` on `renameFile` leaves other defaults on F2 alone. `app.rs` `saving_the_key_file_counts_at_once`; `a_broken_key_file_keeps_the_defaults`; `a_broken_settings_file_saved_here_is_not_written_over`.
- [ ] **Step 2:** Run `cargo test -p openide -- keymap commands`. Expected: compile failure.
- [ ] **Step 3:** Implement. **Step 4:** Run. Expected: pass; `no_key_and_no_list_approves_an_agent_action` still passes unchanged.
- [ ] **Step 5:** Headless with `[{"key":"f9","command":"workbench.action.showCommands"}]`: press F9; `quick-open/list` shows and Show All Commands has `F9` beside it.
- [ ] **Step 6:** Commit `feat: user key bindings`.

---

### Task 12: Running git

**Files:** Create `git.rs`. Modify `follow.rs` (its private `git` calls `git::run`), `testing.rs`, `main.rs`, `crates/openide-agent/src/tools.rs` (`kill_tree` becomes `pub`).

**Interfaces:**
- Consumes: `tools::kill_tree(child: &mut Child)`, `follow::MAX_TEXT` made `pub(crate)`, `agent_panel::visible`.
- Produces:

```rust
// git.rs
#[derive(Debug, PartialEq)] pub enum GitError { Missing, NoRepository, Timeout, TooLong, Failed(String) }
pub struct Limit { pub time: Duration, pub bytes: usize }
#[derive(Clone, Debug)] pub struct Repo { pub root: PathBuf /* the open folder */, pub scrub_env: Vec<String> /* the providers' key_env names, taken when a job is sent */ }
pub fn run(repo: &Repo, args: &[&str], input: &[u8], limit: Limit) -> Result<Vec<u8>, GitError>;
#[derive(Clone, Copy, Debug, PartialEq)] pub enum State { Modified, Added, Deleted, Renamed, TypeChanged, Untracked, Conflict }
#[derive(Clone, Debug, PartialEq)] pub struct Entry { pub path: String /* from the open folder, `/` */, pub from: Option<String>, pub staged: Option<State>, pub unstaged: Option<State> }
#[derive(Clone, Debug, Default, PartialEq)] pub struct Status { pub branch: Option<String>, pub entries: Vec<Entry>, pub more: usize }
pub fn parse_status(out: &[u8], prefix: &str) -> Status;
pub fn status(repo: &Repo) -> Result<Status, GitError>;
pub fn head(repo: &Repo) -> Option<String>;                              // branch, or the short commit when detached
pub fn blob(repo: &Repo, rev: &str /* "HEAD" or "" for the index */, path: &str) -> Result<Option<String>, GitError>;
// testing.rs
pub fn repo() -> Option<(TempDir, Repo)>;                                // None, with a printed line, if git is missing
pub fn git(repo: &Repo, args: &[&str]) -> String;                        // for a test's own commits; panics if git fails
```

Every call is `git -c core.fsmonitor=false -c safe.bareRepository=explicit --literal-pathspecs <args>` in `repo.root`, without a shell, with `GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`, `GIT_NO_LAZY_FETCH=1`, `GIT_OPTIONAL_LOCKS=0` (else our own status changes the index and wakes the watcher), and with the variables in `scrub_env`, `GIT_DIR`, `GIT_WORK_TREE` and `GIT_INDEX_FILE` removed; stdin from `input`, no window, killed with its children at the limit. Error text is stderr, made visible, cut to 500 bytes. Status: `status --porcelain=v2 -z --branch --untracked-files=all -- .`; `prefix` is from `rev-parse --show-prefix`, since v2 paths start at the repository.
`follow::git` keeps its signature `Result<Option<String>, RecvTimeoutError>`: `Timeout` becomes `Err(RecvTimeoutError::Timeout)`; `Missing`, `NoRepository`, `TooLong`, `Failed` and text that is not UTF-8 become `Ok(None)`. It runs only `cat-file` and `config --get`, which start nothing, and passes an empty `scrub_env`.
`testing::repo` makes `git init -b main` in a temp folder and sets in the repository's own config `user.name=t`, `user.email=t@t`, `commit.gpgsign=false`, `core.autocrlf=false`, `core.hooksPath=.git/hooks`.

- [ ] **Step 1: Failing tests** in `git.rs`:
  - `parses_status_records`: bytes with one record of each kind `1`, `2`, `u`, `?` and the headers, names `a b.txt`, `:x`, `-n`, `ü.txt`, `nested/` → the exact `Entry` list; a renamed one has `from`; `(detached)` → branch `None`; a cut last record is dropped without a panic; 5 001 records → `more == 1`.
  - `status_below_the_repositorys_root`: open `repo/sub`: only its entries, as `x.txt`, not `sub/x.txt`.
  - `status_before_the_first_commit`: `head == Some("main")`, a new file is `Untracked`; `no_repository_is_said`: `Err(NoRepository)`; `a_bare_repository_in_the_folder_is_refused`: a folder with the files of a bare repository → an error, not a status.
  - `a_git_that_hangs_is_ended`: `run(&repo, &["-c", "alias.hang=!sleep 60", "hang"], b"", Limit { time: 1 s, .. })` → `Err(Timeout)` within 5 s, and no `sleep` below our process is left (`sysinfo`).
  - `fsmonitor_from_the_folder_does_not_run`: `core.fsmonitor` set to a script that makes a file: after `status` the file is missing.
  - `git_does_not_see_the_keys`: `scrub_env: ["CARGO_PKG_NAME"]` (cargo sets it for tests), an alias `!env`: the output has no `CARGO_PKG_NAME=`; with an empty list it has.
  - All tests of `follow.rs` pass unchanged.
- [ ] **Step 2:** Run `cargo test -p openide git`. Expected: compile failure.
- [ ] **Step 3:** Implement. **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Commit `feat: run git with limits and a clean environment`.

---

### Task 13: Source Control view

**Files:** Create `scm.rs`, `scm_view.rs`. Modify `watch.rs`, `app.rs`, `editor.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: Task 12 (all of `git.rs`, `testing::repo`), `doc::normalise`, `app::new_diff`, `agent_panel::{visible_texts, split_long_lines}`, `FileDiff::from_texts`, `Side::Scm`.
- Produces:

```rust
// scm.rs
pub enum Job { Head, Status, Diff { path: String, staged: bool } }       // Tasks 14 and 15 add to it; each is sent with a Repo
pub struct Scm { pub status: Status, pub error: Option<String>, pub head: Option<String>, pub tree: TreeModel<Row>, pub used: bool,
                 pub shown: Option<Shown>, pub diff: DiffState, /* worker, seen */ }
pub struct Row { pub entry: usize, pub staged: bool }                    // ids: "staged", "changes", "staged:<path>", "changed:<path>"
pub struct Shown { pub path: String, pub staged: bool, pub note: Option<String> }
impl Ide { pub fn show_scm(&mut self); pub fn refresh_scm(&mut self); pub fn pump_scm(&mut self) -> bool; pub fn open_change(&mut self, id: &str); }
// watch.rs
pub git: bool,    // field of Changes: HEAD, index, packed-refs or refs/ changed below .git
```

`Head` runs when a folder opens, when the window gets the focus and on `Changes::git`. `Status` runs on the same events and on each batch, but only once `used` is set, which only `show_scm` does. At most one `Status` waits in the queue. Another folder gets a new `Scm`; what the old worker still sends goes nowhere.
Limit, named in the README: if the repository's `.git` is not a folder directly in the opened one (a folder below the root, a worktree, a submodule), the watcher sees nothing of it, and a commit made in a terminal shows when the window gets the focus next or after Refresh.
A click opens the change over `editor/pane`, which covers both groups once there are two: a header with the name, `Staged` or `Working tree`, Open File and Close, then `new_diff`, read-only. Unstaged compares the index with the file (or its open document's saved text); staged compares HEAD with the index; untracked compares with nothing. Both sides are normalised; if only the endings differ the note says `Only the line endings differ.` Over 512 kB, binary and submodule: a note, no diff. Any tab that comes to the front closes it; follow mode shows nothing while it is open.

- [ ] **Step 1: Failing tests** in `scm.rs`: `status_waits_for_the_view`: after opening the folder and polling until `head == Some("main")` and 1 s more, `status.entries` is empty; after `workbench.view.scm` the entries arrive; `a_commit_in_a_terminal_shows`: `testing::git` commits → the entries go without a command; `a_change_is_shown_until_a_tab_comes_to_the_front`; `only_the_endings_differ`: LF in the index, CRLF in the file → the note and no diff; `another_folder_brings_another_repository`: no entry and no `head` of the first one after `open_folder`.
- [ ] **Step 2:** Run `cargo test -p openide scm`. Expected: compile failure.
- [ ] **Step 3:** Implement. Rows: `TreeItem::file`-like icon, badge `M A D R T U !`, colour by state. Activity button `icons::BRANCH`. Keys: `activity/scm`, `scm/tree`, `scm/refresh`, `scm/error`, `scm/diff`, `scm/open-file`, `scm/close-diff`. Texts for `Missing` (`Git is not installed.`) and `NoRepository` (`This folder is not in a git repository.`).
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with a repository with one changed and one new file: `mod+shift+g`, wait 1.5 s, tap `changed:a.txt`: PNG with both groups and the diff; the dump holds `scm/diff`.
- [ ] **Step 6:** Commit `feat: source control view`.

---

### Task 14: Stage, unstage, discard, commit

**Files:** Modify `git.rs`, `scm.rs`, `scm_view.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: Tasks 12 and 13; `Effect::Trash(PathBuf)`; `Follow::own`; `Ide::{writing, unfinished}`.
- Produces:

```rust
// git.rs; paths go through stdin with --pathspec-from-file=- --pathspec-file-nul
pub fn stage(repo: &Repo, paths: &[String]) -> Result<(), GitError>;      // add -A
pub fn unstage(repo: &Repo, paths: &[String]) -> Result<(), GitError>;    // reset -q; also before the first commit
pub fn discard(repo: &Repo, paths: &[String]) -> Result<(), GitError>;    // restore --worktree
pub fn commit(repo: &Repo, message: &str) -> Result<(), GitError>;        // commit -q --cleanup=whitespace -F -
// scm.rs
Job::{Stage(Vec<String>), Unstage(Vec<String>), Discard(Vec<(String, State)>), Commit(String)}
pub message: TextEdit, pub busy: Option<&'static str>, pub discarding: Vec<(String, State)> /* as they were when asked */     // fields of Scm
impl Ide { pub fn stage_row(&mut self); pub fn unstage_row(&mut self); pub fn ask_discard(&mut self); pub fn confirm_discard(&mut self); pub fn commit(&mut self); }
```

The row commands act on `scm.tree`'s selected row, or on all rows of a selected group. For an entry with `from` (a rename), `stage` and `unstage` get both paths: with the new one alone the deletion of the old one stays staged and the next commit would delete the file. An entry whose path ends in `/` is a repository inside this one: it is listed, and has no stage and no discard. After each job a `Status` follows. While a job is `busy` the other buttons are off.
Discard: tracked files with `Discard the changes in a.rs? They cannot be brought back.`; an untracked file goes to the recycle bin through `Effect::Trash` after `Move a.rs to the recycle bin?`. A group with both asks one question: `Discard the changes in N files? They cannot be brought back. M new files go to the recycle bin.` A file whose open document has unsaved edits is refused: `Save or close a.rs first.` A conflict is refused: `Resolve it in the terminal.` The answer comes later than the question, so `confirm_discard` looks again for unsaved edits, and the job runs `status` first and passes over each file whose state is no longer the one asked about; the notice names them. `follow.own(path)` is called for each file before and after the job, then `reload_clean_docs()`.
Stage, unstage and discard count as `writing()` from sending the job to taking in its answer; a commit does not (see "Threads"). So files that a hook changes are listed by follow mode if it is on; `reload_clean_docs()` follows a commit too. All four count as `unfinished()`, and `shut_down` waits for the one that runs, within its limit.
Commit takes what is staged; with nothing staged or an empty message it says so and runs nothing. The message is kept until git succeeds. Hooks run, as in the user's git; their text is the error text.

- [ ] **Step 1: Failing tests:** `odd_names_are_staged_exactly`: `-n.txt`, `a b.txt`, `ü.txt`, `[a].txt` beside `a.txt`, and `:x` where the system allows the name: staging one stages only it; `staging_below_the_repositorys_root`: open `repo/sub`, stage `x.txt` with an `x.txt` changed in the root too → only `sub/x.txt` is staged; `unstaging_a_rename_unstages_both_halves` (nothing staged is left, `old.txt` is not a staged deletion); `a_nested_repository_is_left_alone`; `unstage_before_the_first_commit`; `discard_restores_the_index_not_head`: staged `2`, working `3` → file `2`; `discard_asks_and_refuses_unsaved_edits`; `discard_looks_again_on_the_answer`: type into the open file after the question → its text and the disk stay; stage the file outside after the question → it is passed over; `an_untracked_file_goes_to_the_bin`: effects `[Trash(..)]`; `follow_mode_leaves_a_discard_alone` (forced on, empty session after a `sync`, the clean tab shows the restored text); `closing_waits_for_a_commit`: a `pre-commit` hook that sleeps 1 s: `workbench.action.closeWindow` gives the notice and no `CloseWindow`, after the commit it closes; `hooks_do_not_see_the_keys`: provider with `key_env: "CARGO_PKG_NAME"`, a `pre-commit` hook `env > seen.txt` → no such name in it; `commit_keeps_the_message_on_failure`: a `commit-msg` hook that prints `no` and fails → error holds `no`, message kept, entry still staged; `a_message_may_start_with_a_hash`: `#1 fix` is the commit's subject; `commit_without_staged_files_runs_nothing`.
- [ ] **Step 2:** Run `cargo test -p openide -- git scm`. Expected: compile failure.
- [ ] **Step 3:** Implement. Keys: `scm/message` (`TextArea`, Ctrl+Enter commits), `scm/commit`, `scm/stage/<id>`, `scm/unstage/<id>`, `scm/discard/<id>` as trailing buttons, `scm/stage-all`, `scm/unstage-all`. The context menu has the same commands.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: stage one file by its button, type a message, tap `scm/commit`; `git log --oneline` in `F` has it and the group is empty. A second run shows the discard question.
- [ ] **Step 6:** Commit `feat: stage, discard and commit`.

---

### Task 15: Branch in the status bar, and gutter bars

**Files:** Modify `git.rs`, `scm.rs`, `follow.rs` (`marks` and the colours of `editor_marks` become `pub(crate)`), `editor.rs`, `status.rs`, `quick_open.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: `follow::marks(before: &str, after: &str) -> Vec<(Range<usize>, Kind)>`, `Ide::tick`, `Doc::edited`, `git::{head, blob}`, `Picker`.
- Produces: `pub fn branches(repo: &Repo) -> Result<Vec<String>, GitError>` (`for-each-ref --format=%(refname:short) refs/heads`); `pub fn switch(repo: &Repo, name: &str) -> Result<(), GitError>` (`switch --no-guess`); `Job::{Branches, Switch(String), Lines { path: PathBuf, text: String }}`; `Overlay::Branches(Picker)`; `pub fn gutter(s: &Ide, doc: &Doc, k: &Kit) -> Vec<GutterLineFill>` in `scm.rs`.

The bars compare HEAD with the text in the editor, saved or not. They are asked for when the document in front changes, 300 ms after an edit (through `tick`), and when `head` or `Changes::git` says so. An answer counts only if the text is still the one sent. A new file gets no bars. Where follow mode has marks for the document, those show instead. Bars run without the view having been opened: `cat-file` runs nothing from the repository. They wait behind a commit in the one queue ("Threads").
Switching: the picker lists the branches, the current one marked. Git refuses when it would lose changes; its text goes in the notice. Unsaved documents stay as they are, and saving them asks as always. The job counts as `writing()` and `unfinished()` until its answer is taken in, and ends with `follow.own(root)`, `reload_clean_docs()`, a full explorer refresh. The README says that `own(root)` also hides what an agent writes during the switch and for 3 s after it. A switch from the status bar runs `Head` afterwards, and `Status` only if Source Control was opened before.

- [ ] **Step 1: Failing tests:** `bars_follow_typing`: committed `"a\nb\n"`; insert a line in the buffer; poll with `tick` until bars → `Added` at line 1; undo → none; `an_old_answer_is_dropped`; `crlf_alone_gives_no_bars`: LF in HEAD, CRLF on disk with `core.autocrlf=true`; `switching_updates_clean_tabs_and_keeps_unsaved_ones`; `a_refused_switch_says_why_and_changes_nothing`; `follow_mode_leaves_a_switch_alone`; `a_switch_runs_no_status_before_the_view_was_opened`: `used` is false and `status.entries` empty afterwards.
- [ ] **Step 2:** Run `cargo test -p openide scm`. Expected: compile failure.
- [ ] **Step 3:** Implement. Status item `status/branch`, a small ghost button with the settings of `status/changes` (it does not take the keyboard).
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: type a line in a committed file, wait 1 s: PNG shows the bar; tap `status/branch`: `quick-open/list` holds `main` and `other`.
- [ ] **Step 6:** Commit `feat: branches and changed lines`.

---

### Task 16: Language servers: transport and client

**Files:** Create `lsp/mod.rs` (the `mod` lines only), `lsp/transport.rs`, `lsp/client.rs`, `lsp/uri.rs`, `lsp/fake.rs`, `crates/openide/examples/fake_lsp.rs`. Modify `crates/openide/Cargo.toml` (`lsp-types = "0.97"`), `main.rs`. Nothing here knows `Ide`.

**Interfaces:**
- Consumes: `tools::kill_tree` (made `pub` in Task 12), `app::Wake`, `agent_panel::visible`.
- Produces:

```rust
// transport.rs
#[derive(Default)] pub struct Frames { .. }  impl Frames { pub fn feed(&mut self, bytes: &[u8]) -> Result<Vec<serde_json::Value>, String>; }
pub enum Incoming { Message(Value), Closed(String /* why, already filtered */) }
pub struct Launch { pub program: PathBuf, pub args: Vec<String>, pub root: PathBuf, pub scrub_env: Vec<String> }
pub struct Conn { pub incoming: Receiver<Incoming>, /* Sender<Vec<u8>> to the writer, bytes waiting, child */ }
impl Conn {
    pub fn start(l: Launch, wake: Wake) -> Conn;                      // returns at once; a thread starts the program, a failure comes as Closed
    pub fn over(read: impl Read + Send + 'static, write: impl Write + Send + 'static, wake: Wake) -> Conn;   // what start uses for the pipes; also for tests
    pub fn send(&self, message: &Value);
    pub fn waiting(&self) -> usize;                                   // bytes the writer has not written yet
}
impl Drop for Conn { .. }                                             // kill_tree if the program still runs, or is about to start
pub fn find_program(name: &str, path: &OsStr) -> Option<PathBuf>;     // absolute PATH entries only; on Windows .exe, .cmd, .bat in this order
pub fn filter_stderr(text: &str) -> String;                           // the last line that is not empty, no control characters, home folder as ~, at most 200 bytes
// uri.rs
pub fn uri_of(path: &Path) -> Option<lsp_types::Uri>;  pub fn path_of(uri: &lsp_types::Uri) -> Option<PathBuf>;
// client.rs
#[derive(Clone, Debug, PartialEq)] pub enum State { Starting, Ready, Stopped(String) }
pub enum Ask { Initialize }                                           // Tasks 19 to 21 add theirs, each with the path and text it was asked for
pub struct Client { pub name: String, pub state: State, pub caps: ServerCapabilities, /* conn, root, next id, pending: HashMap<i64, (Ask, Instant)> */ }
impl Client {
    pub fn new(name: String, conn: Conn, root: PathBuf, now: Instant) -> Client;       // sends initialize
    pub fn request(&mut self, method: &str, params: Value, ask: Ask, limit: Duration, now: Instant);
    pub fn notify(&mut self, method: &str, params: Value);
    pub fn cancel(&mut self, which: impl Fn(&Ask) -> bool);           // $/cancelRequest for each, and forgets them
    pub fn pump(&mut self, now: Instant) -> (Vec<Event>, bool);       // at most 200 messages; true: there are more. Answers the server's own requests itself
    pub fn stop(self) -> JoinHandle<()>;                              // see "The end"
}
pub enum Event { Ready, Reply(Ask, Result<Value, String>), Notification(String, Value), Stopped }
// fake.rs, no `crate::` in it
pub fn serve(script: Value, read: impl Read, write: impl Write, log: impl FnMut(&str)) -> io::Result<()>;
```

Callers build `params` with `serde_json::to_value(lsp_types::..)` or `json!`.

**Starting the program.** `Launch::program` is an absolute path. Working directory is the folder; `NoDefaultCurrentDirectoryInExePath=1` (a `.cmd` wrapper would run a `node.exe` planted in the folder), `RUSTUP_AUTO_INSTALL=0`, the names in `scrub_env` removed, no window, own process group on Unix. The rustup check of "Language servers and code from the folder" runs on the same thread before.
**Handshake.** `initialize` names our `processId`, so that a server ends by itself if OpenIDE crashes, `workspaceFolders` and `rootUri`, and these capabilities, all of them from this task on, with no other `dynamicRegistration`:

```json
{"general": {"positionEncodings": ["utf-16"]},
 "window": {"workDoneProgress": true},
 "workspace": {"configuration": true, "workspaceFolders": true, "applyEdit": false, "workspaceEdit": {"documentChanges": true},
   "didChangeWatchedFiles": {"dynamicRegistration": true}},
 "textDocument": {"synchronization": {"didSave": true}, "publishDiagnostics": {"versionSupport": true},
   "completion": {"contextSupport": true, "completionItem": {"snippetSupport": false, "insertReplaceSupport": true, "documentationFormat": ["markdown", "plaintext"]}},
   "hover": {"contentFormat": ["markdown", "plaintext"]},
   "signatureHelp": {"signatureInformation": {"parameterInformation": {"labelOffsetSupport": true}, "activeParameterSupport": true}},
   "definition": {"linkSupport": true}, "references": {}, "rename": {}, "formatting": {}}}
```

A server that picks another position encoding is stopped. After its reply comes `initialized`. Requests from the server: `workspace/configuration` → one `null` for each item; `client/registerCapability`, `client/unregisterCapability`, `window/workDoneProgress/create`, `window/showMessageRequest` → `null`; `workspace/workspaceFolders` → the folder; `workspace/applyEdit` → `{"applied": false}`; anything else → error `-32601`. `window/logMessage` and `window/showMessage` are dropped.
**Replies.** An answer that comes after its limit is dropped; at the limit `$/cancelRequest` is sent. The errors `-32800` (cancelled) and `-32801` (the text changed) give no event at all; the text of any other error goes through `visible` and is cut at 200 bytes.
**The end.** Closed pipes, a program that does not start, a frame that breaks the rules, `initialize` over time or more than 64 MB in `waiting()` → `Stopped`. `stop` moves the client to a thread. If it is `Ready`: send `shutdown`, go on reading until its reply or 2 s, send `exit`, wait up to 2 s for the process. If it is `Starting`: no `shutdown`. In all cases `kill_tree` at the end if it still runs. Nothing it reads there reaches anyone. A client that is only dropped leaves no process either, by `Drop for Conn`.

**The fake server.** The script: `{"capabilities": {..}, "replies": {"<method>": <result>}, "diagnostics": {"<path>": [..]}, "log": "<file>", "ignore": ["<method>"], "exit_on": "<method>", "log_env": true}`. `$ROOT` in it stands for the `rootUri` it was given; diagnostics are sent after `didOpen` and `didChange` of the path, with the version; every message received is logged as one line, added to what the log holds; `ignore` gets no answer, at `exit_on` the server ends; `log_env` logs the names of its environment variables first. It reads and writes frames with a few lines of its own, so that it also checks ours. `examples/fake_lsp.rs` takes it in with `#[path = "../src/lsp/fake.rs"] mod fake;` and calls `serve` on stdin and stdout with the script named by its first argument. `cargo test` builds examples; a test finds the program at `current_exe()/../../examples/fake_lsp` (not verified here; if it does not hold, say so in the report and build it from the test with `env!("CARGO")`).

- [ ] **Step 1: Failing tests:**
  - `transport.rs`: `frames_split_and_join`: one frame fed byte by byte, two in one feed, header names in any case, an extra `Content-Type`; `bad_frames_are_errors`: no length, length `99999999999`, 9 kB without a blank line, a body that is not JSON; `a_length_counts_bytes`: body with `é`.
  - `find_program_ignores_the_folder`: PATH `.;<dir>` with `x.cmd` in both → the one in `<dir>`; `x.exe` before `x.cmd`.
  - `filter_stderr_cases`: `"\x1b[31mbad\x1b[0m\n\n"` → `"bad"`; a text with the home folder → `~`; 300 letters → 200.
  - `uri.rs` `paths_and_uris` (Windows): `G:\New folder\ü#.rs` ↔ `file:///G:/New%20folder/%C3%BC%23.rs`; `path_of("file:///g%3A/a.rs") == G:\a.rs`; `file://server/share/a` ↔ `\\server\share\a`; `untitled:x` → `None`; an invalid `%zz` → `None`.
  - `client.rs` over `Conn::over` and `std::io::pipe()` with `fake::serve` on a thread: `handshake`: the log has `initialize` with our `processId` and the capabilities above, then `initialized`, state `Ready`; `the_servers_requests_are_answered` (each method above, by id, also a string id); `a_server_that_never_answers_is_stopped`: with an explicit `now + 60 s`; `a_server_that_does_not_read_is_stopped`: a writer that blocks and 65 messages of 1 MB; `a_closed_pipe_is_stopped`; `garbage_is_stopped`; `an_answer_after_its_limit_is_dropped`; `cancelled_and_outdated_errors_are_silent`; `a_long_error_is_cut`; `a_pump_stops_at_200_and_says_so`.
  - With the real program `fake_lsp` through `Conn::start`: `a_server_over_real_pipes`: `Ready`, one request answered, `stop` → the log ends with `shutdown`, `exit`, the pid is gone (`sysinfo`); `no_process_is_left`: with `"ignore": ["shutdown"]` and after a plain `drop`, the pid is gone within 5 s; `a_starting_server_gets_no_shutdown`: `"ignore": ["initialize"]`, `stop` → no `shutdown` in the log; `a_server_does_not_see_the_keys`: `scrub_env: ["CARGO_PKG_NAME"]` and `log_env` → the name is not in the log.
  - `a_rustup_proxy_without_the_server_is_not_started` (Windows): a temp folder with `rust-analyzer.cmd` that makes a file and `rustup.cmd` that ends with 1 → `Closed`, no file; with a `rustup.cmd` that ends with 0 the file is there.
- [ ] **Step 2:** Run `cargo test -p openide lsp`. Expected: compile failure.
- [ ] **Step 3:** Implement. **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Commit `feat: language server protocol client`.

---

### Task 17: Servers for a folder: question, life cycle, status

**Files:** Modify `lsp/mod.rs`, `config.rs` (agent crate), `app.rs`, `editor.rs` (`on_select` of the tabs calls `want_server`), `status.rs`, `commands.rs`.

**Interfaces:**
- Consumes: Task 16; `Ide::{tick, open_start, restore_tabs, open_for_user}`; `Overlay::Confirm`.
- Produces:

```rust
// mod.rs
pub struct ServerSpec { pub name: &'static str, pub command: &'static str, pub args: &'static [&'static str], pub files: &'static [(&'static str /* extension */, &'static str /* languageId */)] }
pub const SERVERS: &[ServerSpec];
#[derive(Default)] pub struct Lsp { pub clients: Vec<Client>, pub path: OsString /* what find_program searches */, /* wanted, found, restarts, ending: Vec<JoinHandle<()>> */ }
impl Ide {
    pub fn want_server(&mut self, path: &Path); pub fn answer_servers(&mut self, allow: bool); pub fn pump_lsp(&mut self) -> bool; pub fn restart_server(&mut self);
    #[cfg(test)] pub fn attach_fake(&mut self, extension: &str, script: Value) -> Arc<Mutex<Vec<String>>>;   // a Client over pipes to fake::serve, as if allowed and started; the log
}
```

`Ide::new` fills `Lsp::path` from the environment; under `cfg(test)` it is empty, so a test starts a server only if it sets it, names an absolute `command` in `cfg.language_servers`, or uses `attach_fake`. What `find_program` found, or did not, is kept until Restart Language Server.

`SERVERS`: `rust-analyzer` [] (rs rust); `typescript-language-server` [`--stdio`] (ts, mts, cts typescript; tsx typescriptreact; js, mjs, cjs javascript; jsx javascriptreact); `pyright-langserver` [`--stdio`] (py, pyi python); `gopls` [] (go go); `clangd` [] (c c; h, cc, cpp, cxx, hpp, hh cpp). `cfg.language_servers` comes first by extension; an empty `command` turns the server for those extensions off. A `command` is a name on PATH or an absolute path; anything else is refused with a notice.

**When one starts.** `want_server` is called where the user brings a file up: `open_for_user`, a click on a tab, `open_start`, `restore_tabs`. Not by `open_file` or follow mode. For a file inside the folder with a server that is installed: folder allowed → start; denied → nothing; not asked yet → `Overlay::Confirm`: `Start rust-analyzer for this folder? Language servers may run code from the folder, such as build scripts.` with `Start` and `Not in This Folder`, saved in `language_server_folders`; Escape saves nothing, and it asks again the next time OpenIDE starts. If another overlay is open it asks at the next such moment. When the question opens, no `Effect::Focus` is pushed behind it; its `focus` gives the keyboard to the editor. No server on PATH: nothing happens and the status item says `rust-analyzer not found`. `Launch::scrub_env` is made from `cfg.providers` at each start.
**The end.** A server that is `Stopped` starts again by itself up to 3 times within 180 s, then the notice says `rust-analyzer stopped: <filter_stderr>. Run "Restart Language Server" to try again.` Opening another folder takes all clients out of `Lsp` at once and calls `stop` on each, so no late answer counts; `restart_server` does it for one. `shut_down` calls `stop` on each and joins those threads and the ones still in `ending`. `pump_lsp` calls `wake_handle()` when a client's `pump` says there is more.

- [ ] **Step 1: Failing tests** in `mod.rs`: `the_folder_is_asked_about_once`; `a_question_keeps_the_keyboard`: `open_for_user` of an `.rs` file with a server found → effects without `Focus`; `a_denied_folder_starts_nothing`; `an_agents_file_starts_nothing`: follow mode brings up `a.rs` in an allowed folder → `clients.is_empty()`; `another_folder_ends_the_servers`: `attach_fake`, `open_folder(other)` → `clients.is_empty()`, the log ends with `exit`; `three_restarts_then_it_stays_stopped`: `fake_lsp` with `"exit_on": "initialized"` → four starts in its log, then the notice; `a_command_must_be_a_name_or_absolute`: `tools/x.exe` → notice, no client; `no_server_without_a_path`: `Ide::new` in a test, open `a.rs` → no question. `config.rs`: `an_old_config_still_loads`.
- [ ] **Step 2:** Run `cargo test --workspace -- lsp config`. Expected: compile failure.
- [ ] **Step 3:** Implement. Status item `status/lsp`: name and `starting`, nothing more when ready, `stopped`, `not found`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with `fake_lsp` as in "Headless checks with a language server", but without `language_server_folders`; `F` with `main.rs`: open it, PNG: the question; tap `confirm/openide.lsp.allow`, wait 2 s: `status/lsp` shows the name without `stopped`, the fake's log has `initialized`, `config.json` names the folder. After the run no `fake_lsp.exe` is left and the log ends with `exit`. Optional: the same with `main.c` and the real `clangd`, if it is installed; say in the report whether it was done.
- [ ] **Step 6:** Commit `feat: start and stop language servers for a folder`.

---

### Task 18: Document sync, diagnostics, Problems

**Files:** Create `problems.rs`. Modify `lsp/mod.rs`, `lsp/client.rs`, `editor.rs`, `terminal_view.rs`, `app.rs`, `status.rs`, `watch.rs`, `commands.rs`, `main.rs`.

**Interfaces:**
- Consumes: Tasks 16 and 17 (`Client`, `attach_fake`); `text_pos::{Lines, Spot, Unit}`; `Ide::tick`; `Ide::select_spots`; `CodeEditor::text_decorations`.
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

**Sync.** Documents inside the folder, titled and up to 1 MiB (1 048 576 bytes); others get no language features. The text sent is the editor's, with `\n`. Always the whole text, which the sync kinds `Full` and `Incremental` both allow; with kind `None`, or no `textDocumentSync` at all, no `didChange` is sent. `sent` is compared with the text in the editor, so every way to change a document counts, also reload and undo. A changed path is `didClose` and `didOpen`. `didSave` after `Ide::write` if the server wants it. `files_changed` sends `workspace/didChangeWatchedFiles` with up to 500 paths, each Created or Changed if it exists, else Deleted.
**Diagnostics.** A version older than `version` is dropped. Paths are compared by `path_of`, ignoring case on Windows, and stored in the form of the open document if there is one. A path outside the folder is dropped. An empty list removes the file; a server that stops or a folder that changes removes all of its own. Messages have control characters made visible and are cut at 2 000 bytes.
**Underlines** are computed from the current text on each view of the document; after an edit they may stand a little off until the server answers (`shortcut:` comment). An empty range covers the character at it, or the one before at the end of a line. Colours: the `icon` colour of the kit's danger, warning and info roles (`k.c.info.icon` is in use already); hints get a dotted line.
**Panel.** The bottom panel gets a `SegmentedControl` Terminal, Problems before the terminal's tabs. Problems is a `Tree` grouped by file, errors first; a row opens the file at the place. Opening Problems starts no terminal. `workbench.action.terminal.toggleTerminal` while Problems shows switches to the terminal. If this task grows beyond one review, the panel is the part to split off; sync, underlines and the counts stand without it.

- [ ] **Step 1: Failing tests** with `attach_fake`:
  - `edits_reach_the_server_after_a_pause`: the log holds `didOpen` version 1, after an edit and `tick(+199ms)` nothing more, after `tick(+200ms)` `didChange` version 2 with the whole text; `flush` sends at once; `a_server_without_sync_gets_no_changes` (kind `None`).
  - `renaming_and_closing_a_tab_close_the_document`; `large_untitled_and_outside_documents_are_not_sent`.
  - `underlines_land_on_the_right_bytes`: line `let 😀 = ไทย;`, range from UTF-16 9 to 12 → bytes of `ไทย` (`11..20`); an empty range at the end of a line → its last character; line 99 → no panic.
  - `old_diagnostics_are_dropped`, `a_drive_letter_in_small_letters_is_the_same_file`, `problems_outside_the_folder_are_dropped`, `a_stopped_server_takes_its_problems_along`, `problems_are_bounded` (1 001 for one file → 1 000).
  - `opening_a_problem_selects_it`.
- [ ] **Step 2:** Run `cargo test -p openide -- lsp problems`. Expected: compile failure.
- [ ] **Step 3:** Implement. Keys: `panel/view`, `problems/tree` with ids `<path>` and `<path>#<n>`, `status/problems` (`2 errors, 1 warning`, a button for the panel; hidden with no problems).
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with `fake_lsp` and one error in its `diagnostics`: PNG with the wavy line; `status/problems` says `1 error`; `mod+shift+m`, tap `a.rs#0`: `editor/code` focused with the range selected. Optional: the same with the real `clangd` on `int main() { return x; }`.
- [ ] **Step 6:** Commit `feat: diagnostics and the problems panel`.

---

### Task 19: Completion and signature help

**Files:** Create `lsp/typing.rs`. Modify `lsp/mod.rs`, `lsp/client.rs`, `editor.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: `sync_docs(now, true)`, `server_for`, `Client::cancel`, `text_pos`, `Doc::replace_recorded`, `Cx::caret(s.editor_key("editor/code"))`, `PopupList`, `rune_kit::list_nav::NavPolicy::search_list(false).decode(ev, 10)`, `rune_kit::headless::score_combobox_match(query, value) -> Option<i32>`, `HoverCard`.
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

It asks on Ctrl+Space, after the first letter of a word, and after a trigger character of the server; not in the middle of an IME composition. An answer counts only if the document is the same, the caret is still in that word, and `before` is unchanged; what was typed since only filters. `incomplete` asks again with each letter. A new completion or signature request cancels the one of its kind before it (`Client::cancel`). Up, Down, Page keys move, Enter and Tab accept; every other key goes on to the editor. Escape closes one thing at a time: the list, then the signature, then the hover (Task 20). Both commands get a rule in `applies`: only in `Editor`, so Ctrl+Space in the agent's input stays there. The list closes when the caret leaves the word, the tab changes, the editor loses the keyboard, an overlay opens, or nothing matches. No row is chosen for the user except the first.
`accept` replaces from the start of the item's edit (else `start`) to the caret with `textEdit.newText`, `insertText` or `label`; an `InsertReplaceEdit` uses `insert`. `additionalTextEdits` before `start` are applied in the same undo step; if one lies after `start` it returns `None` and nothing changes. The list says `snippetSupport: false`; an item that is a snippet anyway is inserted as plain text without `$0` and `${1:x}` marks.
The signature shows above the caret with the active parameter in bold, on the server's trigger characters and on its command; it closes with Escape, when the caret leaves the line, or on an empty answer.

- [ ] **Step 1: Failing tests:** `accept_cases`: text `"é.le"`, caret at the end, item `textEdit` for UTF-16 2..4 `len()` → `"é.len()"`; the user typed one more letter since → that letter is replaced too; `insertText` alone; an import added at line 0 moves the caret by its length and one undo takes back both; an additional edit after `start` → `None`; text `"😀.le"`, `textEdit` for UTF-16 3..5 → `"😀.len()"`, caret at its end; `snippet_marks_are_removed`: `foo(${1:x})$0` → `foo(x)`. With the fake: `typing_a_word_asks_once_and_filters`: `l`, `e` → one request in the log, `shown` keeps `len`, drops `push`; `an_answer_for_another_text_is_dropped`: change the text before the word first; `a_newer_request_cancels_the_older`: `"ignore": ["textDocument/completion"]`, Ctrl+Space twice → one `$/cancelRequest` with the first id in the log; `escape_closes_the_list_before_the_signature`; `suggest_keys_count_only_in_the_editor`: `applies("editor.action.triggerSuggest", Elsewhere)` is false; `keys_go_to_the_editor_while_it_is_closed`; `a_list_never_opens_over_a_dialog`; `parameters_follow_the_answer`: `activeParameter: 1` → its range.
- [ ] **Step 2:** Run `cargo test -p openide typing`. Expected: compile failure.
- [ ] **Step 3:** Implement with `PopupList::new("suggest/list", "").anchored_rect(caret, Side::Bottom, Align::Start, 4.0).boundary(s.editor_key("editor/body"))`, `.non_blocking_dismiss(true)` with `.on_close(Ide::close_completion)`, without which it does nothing, up to 100 rows with the item's `detail` as description; `lsp/signature` as a `HoverCard` with `Placement::TopStart`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with the fake: type `le`, wait 0.8 s: PNG with the list under the caret; Enter: the text is complete and `editor/code` still focused.
- [ ] **Step 6:** Commit `feat: completion and parameter hints`.

---

### Task 20: Hover, definition, references, going back

**Files:** Create `lsp/jump.rs`. Modify `lsp/mod.rs`, `lsp/client.rs`, `editor.rs`, `quick_open.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: Task 18; `Client::cancel`; `Problems::at`; `Ide::{open_for_user, select_spots, tick}`; `Picker`; `CodeEditor::{on_hover_offset, on_input_press, multi_caret_click}`; `Cx::window_layout`; `HoverCard::on_hover`; `Markdown::new(text).key(..).build(k)`.
- Produces:

```rust
pub struct Hover { pub path: PathBuf, pub range: Range<usize>, pub text: String /* markdown, at most 100 kB */ }
pub struct Target { pub path: PathBuf, pub start: Spot, pub end: Spot }                    // UTF-16
pub hover: Option<Hover>, pub places: Vec<Target>,                                         // fields of Lsp
Ask::Hover { path: PathBuf, sent: String, at: usize }, Ask::Definition { path: PathBuf, sent: String }, Ask::References { path: PathBuf, sent: String }
Overlay::Places(Picker)
impl Ide { pub fn hover_at(&mut self, offset: Option<usize>, now: Instant); pub fn show_hover(&mut self); pub fn go_to_definition(&mut self); pub fn find_references(&mut self); pub fn go_to_place(&mut self, i: usize); }
pub back: Vec<(PathBuf, Spot)>,                                                            // field of Ide: Unit::Bytes, at most 50, the oldest goes
impl Ide { pub fn go_back(&mut self); }
```

The hover comes 500 ms after the pointer rests on a word, through `tick`; it shows the problems there first, then the server's text, and goes when the pointer leaves both (`HoverCard::on_hover` tells for the card), on a key, on scrolling or on a change of the text. A new hover request cancels the one before it. `editor.action.showHover` does it at the caret. The card hangs from an invisible highlight keyed `lsp/hover-anchor` read with `cx.window_layout(s.editor_key("lsp/hover-anchor"))`; `Cx::layout` would be off by what is scrolled. Its markdown loads no images and follows no links.
F12 and Ctrl+click ask for the definition; Ctrl+click is taken in `on_input_press` with `glyph_offset()`, and adding a caret moves to Alt+click. One place is opened at once, several come in the picker, none says `No definition found.` If the text or the tab changed since the question, the answer is dropped. References always use the picker, first 200, `path:line` with the line's text, read on the UI thread only for files that are open and else left out of the label. A target outside the folder opens as an outside file, without language features. A target that is no `file:` URI: `Can't open <uri>.` cut to 200 bytes. Hover, definition and references get the `applies` rule for `Editor`.
Going back: a jump to a definition or a reference first puts the document and caret it leaves on `back`; `go_back` takes the last one off, brings the document up with `open_for_user` and sets the caret with `select_spots`. An untitled document that is closed by then is passed over. Another folder empties the list. There is no Go Forward.

- [ ] **Step 1: Failing tests:** `answers_come_in_three_forms`: `Scalar`, `Array`, `Link` of `GotoDefinitionResponse` → the same `Target`; `one_definition_opens_and_selects`: in another file with CRLF and an emoji before it on the line → the selection is the name; `several_definitions_are_listed`; `an_answer_after_a_tab_change_is_dropped`; `hover_waits_and_shows_problems_first`: `hover_at(Some(3), t)`, `tick(t+499ms)` no request, `tick(t+500ms)` one; the card's text begins with the problem; `leaving_before_the_time_asks_nothing`; `going_back_returns_to_the_caret`: jump from `a.rs` line 2 to `b.rs`, close `a.rs`, `workbench.action.navigateBack` → `a.rs` in front with the caret where it was, `back` empty, a second time nothing happens and no notice; `going_back_is_bounded` (51 jumps → 50); `a_definition_outside_opens_without_a_server`; `hover_contents_cases`: `Scalar`, `Array` with a language → a fenced block, `Markup`.
- [ ] **Step 2:** Run `cargo test -p openide jump`. Expected: compile failure.
- [ ] **Step 3:** Implement. Keys: `lsp/hover`, `quick-open/*` for the places.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with the fake: put the caret on a name, F12: the other file is in front with the name selected; `shift+f12`: `quick-open/list` with the places; Show Hover from the palette: `lsp/hover` in the dump, and in the PNG beside the word. The same with the word below line 100 and the editor scrolled to it: the card is beside it again. Alt+Left after F12: the first file is in front.
- [ ] **Step 6:** Commit `feat: hover, definitions, references and going back`.

---

### Task 21: Rename and format

**Files:** Create `lsp/edits.rs`. Modify `lsp/mod.rs`, `lsp/client.rs`, `quick_open.rs`, `app.rs`, `commands.rs`.

**Interfaces:**
- Consumes: `Ide::bulk_edit(what, Vec<FileEdit>, ask)` and `FileEdit::buffer` (Task 4), `Synced` (Task 18), `text_pos::{Change, Unit::Utf16, apply}`, `Doc::replace_recorded`, `TextEdit::word_at(usize) -> Range<usize>`, `Picker`.
- Produces: `pub fn file_edits(edit: lsp_types::WorkspaceEdit, root: &Path) -> Result<Vec<(PathBuf, Option<i32> /* version */, Vec<Change>)>, String>`; `Ask::Rename { path: PathBuf, docs: Vec<(PathBuf, i32, String)> /* version and text of every synced document when it was asked */, asked: SystemTime }`, `Ask::Format { path: PathBuf, sent: String }`; `Overlay::RenameSymbol(Picker)`; `Ide::{start_rename_symbol, rename_symbol(&mut self, name: &str), format_document}`.

Rename: F2 opens the box with the word at the caret selected; one row `Rename to <name>`; Enter sends the request. `file_edits` reads `changes` and `document_changes`; it fails for the whole edit if it makes, renames or deletes files or names a path outside the folder. The client declares no `resourceOperations`.
The answer was computed for the texts of the moment it was asked, and the `changes` form carries no versions. So the whole edit is refused with `The files changed while the symbol was being renamed.` if any **open** document it names is missing in `docs`, has another text now, or carries another version, or if a closed file's modification time is later than `asked`.
An edit of the document in front alone is applied in the buffer, unsaved. An edit of more files goes through `bulk_edit("Rename", .., ask: true)` with the rules of Task 4: `buffer` is the document's text from `docs`, `stamp` for an open document its `disk_mtime` and `disk_len`, for a closed file its metadata when the answer comes.
Both commands get the `applies` rule for `Editor`; F2 in the explorer still renames the file.
Format: `tabSize` and `insertSpaces` from the settings; the edits are applied as one undo step, and only if the text is the one that was sent, else `The file changed while it was being formatted.` The caret stays on its line and column as far as they exist. A server without the ability: `rust-analyzer can't format this file.` Nothing is saved.

- [ ] **Step 1: Failing tests:** `file_edits_reads_both_forms`; `file_edits_refuses` (a `CreateFile`; `$ROOT/../x.rs`; an `untitled:` URI); `rename_in_one_file_stays_unsaved_and_undoes_at_once`: `"/*😀*/ let é = é;"` to `total` → `"/*😀*/ let total = total;"`; `rename_across_files_asks`: question with `3 places in 2 files`; after the answer the closed CRLF file keeps its endings and the unsaved tab stays unsaved; `an_old_version_is_refused_whole`: nothing changes in any file; `a_tab_edited_in_between_refuses_the_rename`: the `changes` form, a second unsaved tab typed into after the request → no question, both texts as they were, the notice; the same for a closed file written after the request; `f2_means_what_has_the_keyboard`: `applies("editor.action.rename", Editor)` and not in `Explorer`, `applies("renameFile", Explorer)` and not in `Editor`; `format_is_one_undo`; `format_after_typing_is_dropped`; `format_keeps_the_caret_line`; `overlapping_edits_change_nothing`.
- [ ] **Step 2:** Run `cargo test -p openide edits`. Expected: compile failure.
- [ ] **Step 3:** Implement. **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless with the fake: F2, type `total`, Enter: PNG with the question; confirm; both files hold `total`. `shift+alt+f` with a canned answer: the text is formatted, the tab unsaved.
- [ ] **Step 6:** Commit `feat: rename symbols and format documents`.

---

### Task 22: Two editor groups

**Files:** Create `groups.rs`. Modify `app.rs` (`editor_key`, `place`, tabs), `doc.rs`, `editor.rs` (the view gives the keys), `follow.rs`, `find.rs`, `explorer.rs`, `commands.rs`, `main.rs`. No other place names a key of the editor to read it (Global Constraints); if one turns up, it is a mistake to mend there.

**Interfaces:**
- Consumes: `Ide::{editor_key, place}` (Task 1), `SplitPane::horizontal(ratio, first, second)`.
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
pub fn key(group: usize, key: &'static str) -> &'static str;   // "editor/code" -> "editor2/code"; "tabs" -> "tabs2"; and so on, from one table; a key that is not in it stays
// app.rs: editor_key(key) is now groups::key(self.groups.focused, key)
```

`docs` stays one list and `active` stays the document in front of the **focused** group, so everything that asks `active_doc()` keeps its meaning. A file is open in one group at a time (one `TextEdit` holds one caret). `Ide::tab_drag` goes.
- `splitEditor` opens the second group and moves the tab in front there. If it is the only tab, it stays and the empty second group gets the focus; the next file opens in it.
- Opening a file that is open in the other group goes to that group. New files open in the focused one. A group whose last tab goes closes, except right after a split; then the second becomes the first.
- `remove_tab` chooses the next tab within the group; `move_tab(from, to)` counts within the group. `other_front` follows renames, moves and Save As.
- A click into an editor or its tabs, or Ctrl+1 and Ctrl+2, focuses the group (`CodeEditor::on_focus_change`).
- The first group keeps today's keys. Both lie in an element that keeps the key `editor/pane`, by which follow mode knows that the user is in the editor. The diff of Source Control covers this element, so both groups. `Effect::{Focus("editor/code"), ShowMatch, ShowFollowed}` go to the focused group through `editor_key`.
- `Ide::place` returns `Editor` for `editor/code` and for `editor2/code`, whichever group is the focused one.
- `lsp/hover-anchor`, `editor/match` and the other keyed highlights are given only in the focused group, so they need no second name. The completion list, the signature and the hover close when the group changes.
- Follow mode shows changes in the focused group, and changes the focus of none. A change to a file that is open in the other group is not brought up; it is only listed, like one in an unsaved tab. Its `show_change` uses the same function as `show_tab` to bring a document to the front, without `following.leave()`.
- Closing the window and restoring: all tabs come back in the first group.

- [ ] **Step 1: Failing tests:** `splitting_moves_the_tab_in_front`; `a_single_tab_stays_and_the_next_file_opens_beside_it`; `a_file_is_open_once`: open in group 1 what group 0 holds → group 0 focused, one document; `closing_the_last_tab_closes_the_group`: focus goes to a document of the other group and `other_front == None`; `closing_never_shows_a_tab_of_the_other_group_as_next`; `reordering_counts_within_the_group`: documents in the order of groups 0,1,0: `move_tab(0, 1)` in group 0 swaps only its two; `rename_keeps_the_other_front`; `save_all_asks_for_both_groups`; `the_effects_go_to_the_focused_group`: `key(1, "editor/code") == "editor2/code"`, `key(1, "explorer/tree")` stays, and `editor_key("editor/code")` follows `focus_group(1)`; `both_editors_are_the_editor`: `place` with a closure true for `"editor2/code"` → `Editor`, also while group 0 is the focused one; `follow_mode_stays_out_of_the_group_with_the_keyboard`; `a_change_in_the_other_group_is_only_listed`: `active` and `other_front` stay, `session()` has it. All earlier tests pass without a change to what they assert.
- [ ] **Step 2:** Run `cargo test -p openide`. Expected: compile failure.
- [ ] **Step 3:** Implement the model and commands first, run the tests, then the view. Keys: `editor/split`, `editor/split-handle`, `tabs2`, `editor2/code`, `editor2/body`, `editor2/top`, `editor/split-button`.
- [ ] **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless: open `a.txt` and `b.txt`, `{"type":"key","name":"\\","cmd":true}`: PNG with two groups, `editor2/code` focused; type `x`: only `b.txt` is unsaved; `mod+alt+left`: one group with both tabs. Repeat the checks of Tasks 19 and 20 in the second group: the list hangs from that group's caret, the card stands beside its word.
- [ ] **Step 6:** Commit `feat: two editor groups`.

---

### Task 23: Dragging tabs between groups

**Files:** Modify `groups.rs`, `editor.rs`, `app.rs`.

**Interfaces:**
- Consumes: `Ide::{move_to_group, split_editor, in_group}`, `Groups::drags` (Task 22), `TabStrip::{tear_out, on_tear_move, on_tear_out, build_layered}`, `TearOutSpec { detach_distance: 36.0, reattach_distance: 24.0, lone: true }`, `TabDragState::{set_incoming(Option<[f32; 2]>), incoming_slot() -> Option<usize>}`, `Cx::window_layout`.
- Produces: `pub enum Landing { Group { group: usize, at: Option<usize> }, Split, Back }`; `pub fn landing(point: [f32; 2], panes: &[[f32; 4]] /* one or two, in window points */, from: usize, slot: Option<usize>) -> Landing`; `impl Ide { pub fn drop_tab(&mut self, i: usize, to: Landing); }`.

A tab has to be pulled out of its strip first: Rune lets it go after 36 points across the strip, so a level drag onto the neighbour strip only reorders. The README says so. A tab that is out shows its place in the other strip while it is over it (`set_incoming`); released over the other group's area it moves there, elsewhere it goes back. With one group, releasing over the right half of the editor splits. The panes' rectangles are read in the view with `Cx::window_layout("editor/body")` and `("editor2/body")` and kept in `Groups` for the handler.

- [ ] **Step 1: Failing tests** in `groups.rs`: `landing_cases`: two panes `[0,0,400,600]` and `[400,0,400,600]` (x, y, width, height): from 0 at `(500, 300)` → `Group { group: 1, at: None }`, with slot 2 → `at: Some(2)`; at `(100, 300)` → `Back`; at `(900, 300)` → `Back`; one pane `[0,0,800,600]`: `(700, 300)` → `Split`, `(100, 300)` → `Back`; `dropping_moves_and_keeps_unsaved_text`: a dirty tab to the other group: text, undo and caret stay, that group is focused; `dropping_the_last_tab_closes_the_group`.
- [ ] **Step 2:** Run `cargo test -p openide groups`. Expected: compile failure.
- [ ] **Step 3:** Implement. **Step 4:** Run. Expected: pass.
- [ ] **Step 5:** Headless, two groups with `t-a.txt` and `t-b.txt`; take the centres of both tabs from the tree dump of a first run, then in single steps: `{"type":"down","key":"t-b.txt"}`, `{"type":"move","x":<xb>,"y":<yb + 60>}`, `{"type":"move","x":<xa>,"y":<ya>}`, `{"type":"up","x":<xa>,"y":<ya>}`, 0.2 s apart: one group with both tabs. If this cannot be made to work, leave the task out, say so in the report and in the README; Task 22 stands without it.
- [ ] **Step 6:** Commit `feat: drag tabs between editor groups`.

---

## Done means

`cargo test --workspace` passes; `cargo clippy --workspace --all-targets` is clean; `cargo build --release -p openide` succeeds on Windows; every headless check above was run and its PNG looked at; an old `config.json` from the first version opens with its providers, theme and folder. The release build holds no `fake_lsp`. By hand, in a release build: a real rust-analyzer on this repository (underlines, completion, rename across two files), Replace All while Claude Code works in the terminal, a commit with a hook, the window closed while a server runs, and the manual checks the spec carries over from the first version.
