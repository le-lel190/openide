# OpenIDE: running VS Code extensions — design

Date: 2026-12-26. Status: direction set by the user's goal ("fully functional IDE like VS Code,
also support VS Code's plugins, check rscode to see how they did it"). Builds on
`2026-12-26-openide-design.md` (the IDE shell and the AI agent), which ships first.

## Intent

Unmodified VS Code extensions (themes, languages, language servers, Git, formatters, linters,
debuggers) install and run in OpenIDE, so the IDE becomes fully functional through the existing
extension ecosystem instead of through features we write one by one.

## How RSCode does it (studied at `rokartur/rscode` @ `408c9e28`, Apache-2.0)

- Extensions are not ported. They run in **VS Code's own extension host**: upstream's JavaScript
  extension-host code, bundled from the VS Code source with a few patch files, started as a child
  process on Bun (or Node).
- The native app is the other end of **upstream's wire protocol**: a named pipe on Windows (Unix
  socket elsewhere), `PersistentProtocol` framing, `rpcProtocol.ts` messages, proxy ids generated
  from upstream's protocol file.
- The app implements the **MainThread side**: the ~60 `MainThread*` services the host calls
  (commands, documents, editors, languages, tree views, status bar, quick pick, SCM, terminals,
  webviews, debug, ...) and tells the host about documents, editors and events in order.
- Calls that need no window (files, configuration, storage, secrets, workspace search, extension
  install from Open VSX, manifest scan) live in a UI-free crate, `native/crates/exthost`, which by
  RSCode's own invariant does not depend on its UI framework.
- Contributions that come from manifests (themes, grammars, keybindings, menus, settings,
  snippets) are read at startup from `package.json`, not from the running host.
- Webviews are a native OS web view (WebView2 on Windows) placed over the window.
- Marketplace: Open VSX. Microsoft's marketplace terms do not allow other products to use it.
- Cost they report: about $11k of model usage across 2,349 agent sessions, for the whole port.
  Extension support is the largest single part of that. This is the honest size of the goal.

## Approaches

- **1. Reuse RSCode's UI-free crates as git dependencies** (`exthost`, and what it pulls in:
  `config`, `files`, `search`, `storage`), pinned by rev, and write only the workbench-facing
  MainThread services against Rune. Chosen: it removes the protocol, session, install, gallery
  and settings-merge work, which is the part with no UI and the most upstream detail.
  Cost: a heavy git dependency (the repo is ~1.3 GB), Apache-2.0 notices, and we follow their
  pin of VS Code (1.151.0).
- **2. Reimplement the protocol side ourselves from VS Code's source.** Full ownership, months of
  work to reach what approach 1 gives on day one. Rejected.
- **3. Our own plugin API (not VS Code's).** Far smaller, but does not meet the goal: existing VS
  Code extensions would not run. Rejected.
- **4. Language servers only (LSP client, no extension host).** Useful and small, but themes,
  Git, debuggers and everything that is "an extension" would not work. Rejected as the answer;
  nothing here prevents adding it.

Builder's calls: approach 1; Open VSX as the gallery; Bun as the runtime with Node as fallback
(as RSCode); the extension-host bundle is built by RSCode's own build tool from VS Code's MIT
source and shipped with OpenIDE.

## Non-goals

Microsoft's marketplace, Microsoft-only extensions that check for VS Code proper (Pylance, C# Dev
Kit, Live Share, Remote), telemetry, remote/tunnels, settings sync, proposed APIs.

## Anti-goals

- No extension code runs before the user has installed that extension themselves.
- The UI thread never waits on the extension host.
- An extension never gets around the AI agent's approval rule or folder confinement by calling
  OpenIDE commands; agent commands are not exposed to extensions.

## Order of work (each phase gets its own plan when it starts)

- **E0. Spike.** Build the extension-host bundle, add `exthost` as a git dependency, start the
  host from a test binary on Windows, complete the handshake, activate one trivial extension
  that calls `vscode.window.showInformationMessage`. Proves approach 1 or kills it. If the crate
  cannot be used as a dependency as-is, fall back to vendoring it under `vendor/` with its
  license, not to approach 2.
- **E1. Foundations the host needs in the app:** command registry with VS Code command ids,
  context keys and `when` clauses, keybinding resolver with user `keybindings.json`, settings
  layers with `settings.json`, command palette. (The command registry is pulled forward into the
  v1 plan so nothing is rewritten.)
- **E2. Manifest contributions:** extensions view (search and install from Open VSX, enable,
  disable, uninstall), colour themes, file-icon themes, TextMate grammars, language
  configuration, snippets, menus, keybindings, settings.
- **E3. Documents and languages:** document and editor sync; completion, hover, signature help,
  diagnostics and the Problems panel, go to definition, references, rename, formatting, code
  actions, document symbols, semantic tokens. This is what makes language extensions work.
- **E4. Workbench surfaces:** status bar items, quick pick and input box, notifications,
  progress, output channels, tree views and view containers, integrated terminal and the
  terminal API, tasks.
- **E5. Source control:** the SCM view driven by VS Code's built-in Git extension, diff editor,
  gutter change marks.
- **E6. Webviews and custom editors** (WebView2 on Windows).
- **E7. Debug:** debug adapter protocol UI, breakpoints, call stack, variables, debug console.
- **E8. Notebooks, testing, comments, timeline, chat API**: decide after E7 whether these are
  worth it.

"Fully functional like VS Code" is reached at the end of E7 for mainstream extensions. E3 and E4
are the two largest phases.

## Risks

- Rune is pre-release and has never hosted this kind of app; the editor widget may lack what E3
  needs (inline decorations, popups anchored to text, virtual text). E3 starts with a check of
  exactly that, and may need changes upstream that Anomaly, not us, must make.
- Two pre-release dependencies we cannot influence (Rune, RSCode's crates), both pinned.
- Size: this is many months of agent work, not days. Each phase must end in something usable so
  the project is worth using at every step.

## Checking the work

Per phase, a fixed list of real extensions from Open VSX that must install and work, checked by
scripted headless runs: E2 a theme and an icon theme; E3 rust-analyzer and a TypeScript/JSON
language feature; E4 a tree-view extension; E5 built-in Git on a test repository; E6 a Markdown
preview; E7 a debugger for one language.
