# OpenIDE phase 2: the everyday editor

Status: design, written 2026-12-27 after the first version (`v1`, 12 tasks) passed its whole-branch review.
Owner's goal: "fully functional ide like vscode, also support vscode's plugins".

## Why

The first version is an editor with an AI agent, a terminal and follow mode. The final review listed what a
VS Code user misses most, in order. Phase 2 closes the top of that list with our own code. VS Code extension
support is a separate track (`2026-12-26-openide-extensions-design.md`) and stays blocked until its handshake
spike (E0) has run.

## Goals (in build order)

1. **Search across files, and replace.** A Search view in the side bar: query, match case, whole word, regex,
   include/exclude globs; results grouped by file with the matching line; click opens the file at the match.
   Replace one, replace in file, replace all (asks first, with the number of files and matches). Replace in
   the open file's find bar too. Runs on a thread, can be stopped, obeys `.gitignore` like the explorer.
2. **Files the way people expect.** Untitled documents (Ctrl+N), Save As, Open File (a file outside the
   folder opens read-write, but the agent stays confined to the folder), New Folder, move by drag in the
   explorer, copy/paste of files, tabs restored on restart (paths only; never unsaved text in this phase).
3. **Editor settings.** A settings file section and screen for font size, tab size / spaces, word wrap,
   auto save (off / after delay / on focus change), trim trailing whitespace and final newline on save.
   User key bindings: `keybindings.json` in the config dir, `[{ "key": "ctrl+shift+f", "command": "id" }]`,
   merged over the defaults; the two agent approval commands can never be bound.
4. **Source control (git).** A Source Control view: changed, staged and untracked files; stage, unstage,
   discard (asks first), commit with a message, the current branch in the status bar, switch branch.
   Gutter bars for lines changed against HEAD. Clicking a changed file opens its diff. `git` is run as a
   program (no shell, fixed arguments, timeouts), never with the user's credentials prompts in the UI:
   push/pull stay in the terminal for this phase.
5. **Language servers.** An LSP client over stdio: start the server for a language from a small table
   (rust-analyzer, typescript-language-server, pyright, gopls, clangd) if it is on PATH, or from user
   settings; document sync; diagnostics (underlines, a Problems panel, counts in the status bar);
   completion; hover; go to definition; find references; rename; format document; signature help.
   No server is downloaded by the app.
6. **Split editors.** Two editor groups side by side, each with its own tabs; move a tab to the other group.

## Non-goals in this phase

Debugger, tasks, notebooks, remote development, settings sync, minimap, breadcrumbs, multi-root workspaces,
git push/pull/merge UI, downloading language servers, the extension host.

## Anti-goals

- No feature may weaken the first version's rules: keys only in the OS store or a named env var; no key or
  titled command approves an agent action; the agent stays confined to the folder; unsaved edits are never
  reloaded, replaced, hidden or closed silently; nothing the user did not ask for writes to disk.
- Replace all, discard and move are destructive: each asks first, and each tells follow mode it was the
  user (`follow.own` / `follow.learn`) so it is not shown as an agent's change.
- A language server is a program from PATH running in the user's folder: it is started only for a folder
  the user opened, never because an agent asked, and its stderr never reaches a notice unfiltered.

## Constraints

Same as the first version: Rust 1.100, edition 2024, Windows first, Rune pinned by rev, every action a
command by id, stable element keys, background work through `Ide::wake_handle()` and a pump in `app::poll`,
headless checks in debug builds. Every diff view through `app::new_diff` (Rune bug, see `AGENTS.md`).
New dependencies only where writing it ourselves is clearly worse: `lsp-types` for the protocol structs,
`regex` (already in the tree through `ignore`/`grep` crates if present; check) for search.

## Approaches considered

- **Language intelligence**: (a) our own LSP client [chosen]; (b) wait for the extension host and use
  VS Code's language extensions; (c) tree-sitter only. (b) depends on the blocked spike and would still need
  the editor-side plumbing (diagnostics, completion popup, hover) that (a) builds, so (a) is not wasted work:
  the extension host's language features later feed the same UI. (c) gives no diagnostics or definitions.
- **Git**: (a) run `git` [chosen]; (b) `gix`/`git2` crates. (a) is already what follow mode does, behaves
  exactly like the user's git (config, attributes, hooks), and adds no dependency; (b) is faster on huge
  repos, which is not the first problem to have.
- **Search**: (a) walk with `ignore` + `regex` on a thread [chosen]; (b) shell out to `rg`. (b) needs a
  bundled binary; (a) reuses what the agent's search and quick open already do.

## Decided by the controller (owner has said: stop asking)

Order of work is the goals' order. Each goal is one or more plan tasks with its own review, as in v1.
Left to the builders: layouts within the side bar, exact wording, internal module names.

## Open manual checks carried over from v1

A real provider and Credential Manager; Claude Code past its trust screen, Codex and opencode; a real WSL
session; a release-build run of agent edit + follow; closing a real window while a command runs.
