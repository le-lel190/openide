# OpenIDE: a native AI IDE on Rune — design

Date: 2026-12-26. Status: awaiting approval.
Repository: https://github.com/maecry/openide

## Intent

A desktop IDE laid out like VS Code, built in Rust on Anomaly's Rune UI framework, wearing
the opencode theme, with an AI coding agent built in as a first-class part of the app. Plugging in
an LLM must be easy: pick a provider, paste a key, choose a model. The project will be open
sourced and is built by one developer working with AI assistance, so the codebase must stay small
and self-owned.

## Goals

- Open a folder, browse it, edit and save files in tabs. Feels like VS Code, looks like opencode.
- An agent panel that can read, search, edit files and run commands in the open folder, with the
  user approving changes.
- Edit the current selection with a prompt (Ctrl+K).
- A settings screen that adds an LLM provider in under a minute, including local models.
- Runs on Windows first (the developer's machine); nothing in the code should block macOS/Linux.

## Non-goals for the first version (named so they are not forgotten)

Integrated terminal, language servers (go-to-definition, diagnostics), AI autocomplete as you type,
git panel, project-wide search UI, split editors, multiple windows, extensions/plugins, debugger,
MCP servers, per-provider native APIs, auto-update, installers.
The terminal is the first thing to add after v1.

## Anti-goals

- Not a recreation of VS Code or of the opencode desktop app: same genre and theme, own product.
- No dependency on the opencode server, CLI or `opencode-rune` crates (user's decision).
- API keys never written into a project folder or a file that could be committed.
- The agent never touches files outside the open folder and never edits or runs anything without
  the approval rule below.

## Constraints

- Rune is pre-release: depend on `anomalyco/rune` by git, pinned to one `dev` revision
  (`fe9b5cfd` was the head on 2026-12-26). Every Rune crate uses the same URL and rev.
- Windows 11, MSVC toolchain, Rust 1.100.1 already installed.
- Rune, rune-kit and the opencode theme crate are MIT; keep their notices.

## Approaches considered

- **A. Fork opencode's Rune desktop app and add an editor.** Everything AI works at once, but it
  inherits a very large codebase and stays an agent app with an editor attached. Rejected.
- **B. Own IDE, opencode server as the AI engine.** Least AI code to maintain and a ready
  audience; depends on pre-release code we cannot influence. Recommended by the builder, not chosen.
- **C. Own IDE, own AI layer talking to LLM APIs directly.** Chosen by the user: full ownership,
  no opencode dependency, suits a solo open-source project. Cost: we write and maintain the agent.

## How it is built

### Shape

One Rust binary, one Cargo workspace with two crates:

- `openide-agent`: no UI. Provider config, the streaming LLM client, the agent loop and its tools.
  Testable without a window.
- `openide`: the Rune app. All views and app state; calls `openide-agent` on a background thread and
  receives events through a channel that wakes the UI.

The split exists because the agent is the part that needs tests and the part most likely to be
replaced or reused. No further crates until something forces one.

### Layout

```
+--+-----------+-------------------------------+----------------+
|  | EXPLORER  | main.rs x | lib.rs  | app.rs  | AGENT          |
|A |  src/     |-------------------------------|  you: ...      |
|c |   main.rs |  1  fn main() {               |  openide: ...    |
|t |   lib.rs  |  2      ...                   |  [edit] a.rs   |
|i |  Cargo.. |  3  }                         |  Allow? Y / N  |
|v |           |                               |----------------|
|. |           |                               | > ask anything |
+--+-----------+-------------------------------+----------------+
| folder name   Ln 2, Col 5   Rust      model: gpt-x  (status)  |
+---------------------------------------------------------------+
```

Activity bar (Explorer, Settings), file explorer, tabbed editor, agent panel on the right,
status bar. Sidebars resize and collapse.

### Built from existing Rune parts (do not rewrite these)

| Need | Use |
| --- | --- |
| Look, fonts, icons, light/dark | `rune-theme-opencode` (`kit(dark)`) |
| Panels and resizing | `rune_kit::shell` `SplitView`, `Sidebar` |
| File explorer | `FileTree` |
| Tabs | `TabStrip` |
| Editor | `CodeEditor` (gutter, folding, multi-caret, bracket match, highlighting) |
| Proposed changes | `DiffView` |
| Agent replies | `Markdown` |
| Command output | the `ansi-log` widget |
| Menus, dialogs, inputs | rune-kit menu, `Field`, `TextInput`, `Select` |

### IDE behaviour (v1)

- Open Folder (dialog, and a path on the command line). Last folder reopens on start.
- Explorer: lazy-loaded tree, hides `.git` and what `.gitignore` ignores; new file, rename, delete
  (delete asks first and goes to the recycle bin where the platform allows).
- Tabs: open, close, reorder, dirty dot. Closing a dirty tab or quitting with unsaved files asks.
- Save with Ctrl+S. If the file changed on disk since it was loaded, ask before overwriting.
- Files reload when changed on disk and the tab is clean (the agent edits files, so this matters).
- Quick open (Ctrl+P), find in file (Ctrl+F), go to line.
- Files that are binary or larger than 5 MB open as a "can't edit" notice, not in the editor.
- Status bar: line/column, language, active model, agent state.

### LLM providers and settings

- **One wire protocol:** OpenAI-compatible chat completions with streaming and tool calls. This
  one protocol reaches OpenAI, OpenRouter, Groq, DeepSeek, Ollama, LM Studio, and the
  compatibility endpoints of Anthropic and Google. Native per-provider APIs are a later upgrade.
- A provider is: name, base URL, API key (optional for local), list of model names.
- Settings screen: a list of providers; "Add" offers presets (fills in the base URL), then a key
  field, then "Fetch models" (calls the provider's model list; falls back to typing a name), and a
  "Test" button that sends a one-word request and shows the result or the error text.
- A model picker in the agent panel and status bar switches the active provider and model.
- Storage, in the user's config directory, never in the project:
  - `config.json`: providers (no keys), active model, theme, last folder. Hand-editable.
  - API keys: the OS credential store (Windows Credential Manager, macOS Keychain, Secret
    Service). A key may also be given as an environment variable name.

### The agent

- A loop: send the conversation and tool list, stream the reply into the panel, run any tools the
  model asks for, send the results back, repeat until the model stops asking. A turn limit and a
  Stop button end it.
- Tools: `read_file`, `list_dir`, `search` (text search in the folder), `edit_file` (replace an
  exact snippet), `write_file`, `run_command`.
- **Approval rule:** reading and searching run freely. `edit_file` and `write_file` show a diff
  and wait for Allow/Deny. `run_command` shows the command and waits. Each has "allow for this
  session". Nothing is ever auto-allowed across restarts in v1.
- **Confinement:** every path is resolved and must be inside the open folder, after following
  links; anything else is refused and the refusal is told to the model. `run_command` runs with
  the folder as its working directory, has a timeout, and its output is cut to a size limit.
- Context given to the model: the folder name, the open file's path, and the current selection
  when the user sends it. The agent reads everything else through its tools.
- Long conversations: when the history nears the model's limit, the oldest tool outputs are
  dropped first. No summarising in v1.
- Conversations are kept in memory for the session; "New chat" clears. Saving history is later.
- **Edit selection (Ctrl+K):** a small prompt box over the editor; the model returns replacement
  text for the selection; it is shown as a diff to accept or reject. Same client, no tools.

### Errors the user must see

Bad key, unreachable server, model that does not support tools, rate limit, and a dropped stream
each show the provider's own message in the agent panel with a Retry button. A failed save says
why and keeps the tab dirty.

### Checking the work

- `openide-agent`: tests with a fake provider for the stream parser, the tool loop, the approval
  gate, path confinement (including `..`, absolute paths and links) and the edit tool.
- `openide`: Rune's headless mode: render each main screen to PNG, dump the element tree, and
  drive open/edit/save with scripted input.

## Order of work

1. **Spike (throwaway):** a window on Windows with the opencode theme, a file tree and an editor
   showing one file. Proves the Rune pin, the theme crate and `CodeEditor` work here.
2. IDE shell: open folder, explorer, tabs, edit, save, quick open, status bar.
3. Providers and settings, plus a plain streaming chat in the agent panel.
4. Agent tools, approvals, diffs, confinement.
5. Edit selection (Ctrl+K).

Each step ends in something that runs.

## Left to the builder

Crate choices for HTTP+TLS, JSON, credential store, file watching and gitignore matching; exact
key bindings beyond those named; state layout; the system prompt; numeric limits (turns, output
size, timeout); preset list contents; config directory name.

## Builder's calls, not yet confirmed by the user

Two crates; one wire protocol for every provider; keys in the OS credential store; the
approval rule; no terminal, language servers or autocomplete in v1; Ctrl+K included in v1;
in-memory chat history.
