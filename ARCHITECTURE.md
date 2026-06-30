# 99 — Architecture & Change Map

99 is a Neovim plugin (Lua) that augments hand-coding with LLM CLI backends
(opencode, claude, cursor-agent, gemini, kiro). It is **not** a standard Lua
project — there is no rockspec/package resolution; everything resolves through
Neovim's runtime and `vim.*` APIs (see `AGENTS.md`).

This document is a map: for each kind of change you'd want to make, it points at
the files to edit and explains how the pieces fit.

---

## The mental model

Everything is a **request** built from a **Prompt context**, run through a
**Provider**, with results applied by an **op**. State lives in a single shared
`State` object; the user-facing `require("99")` table is just the API surface.

```
require("99")  (lua/99/init.lua)        ← public API, setup, keymap targets
      │
      ├── State (lua/99/state.lua)      ← single shared state object
      │     ├── tracking  (state/tracking.lua)   request history / in-flight
      │     ├── prompts   (prompt-settings.lua)  system-prompt text
      │     ├── rules      (extensions/agents)   #rule context
      │     └── completion/files                 @file context
      │
      ├── Prompt (lua/99/prompt.lua)    ← per-request context object
      │     • Prompt.visual/search/vibe/tutorial() build a context
      │     • :finalize() assembles agent_context (system + md + selection)
      │     • :start_request() hands off to the provider
      │
      ├── ops/  (lua/99/ops/)           ← orchestrate one operation type
      │     search / vibe / over-range(visual) / tutorial
      │     • build the prompt via make-prompt
      │     • start the request, then apply the response
      │
      ├── providers.lua                 ← turn a query into a CLI invocation
      │     BaseProvider:make_request → vim.system(cmd) → write tmp file
      │
      └── window/ + extensions/         ← UI (popups, status, pickers) + glue
```

**Request lifecycle** (e.g. `_99.visual()`):
1. `init.lua` builds a `Prompt` context (`Prompt.visual(state)`).
2. If no `additional_prompt`, `capture_prompt` opens an input popup
   (`window.capture_input`) to collect the user's text + `#rule`/`@file` refs.
3. The matching op (`ops/over-range.lua`) calls `make-prompt` to assemble the
   system prompt + user prompt + references, then `context:start_request(obs)`.
4. `Prompt:finalize()` writes tmp files, reads project `md_files`, injects the
   visual selection range/text, and tells the agent to "only change the tmp file."
5. The active **provider** (`provider_override` or `OpenCodeProvider`) builds a
   CLI command and runs it via `vim.system`; the agent writes its answer into
   `context.tmp_file`.
6. On exit, the provider reads the tmp file back and fires `on_complete`.
7. The op applies the result (replace the range / build a quickfix list / open a
   tutorial split) and registers cleanup.

---

## Top-level layout

| Path | Role |
|---|---|
| `lua/99/init.lua` | Public API (`setup`, `visual`, `search`, `vibe`, `tutorial`, `open`, model/provider getters). The thing users `require`. |
| `lua/99/state.lua` | The shared `State` object: model, providers, rules, completion, tracking, tmp dir. |
| `lua/99/prompt.lua` | The `Prompt` context: builds/serializes a request, assembles context, runs/cancels it. |
| `lua/99/providers.lua` | All CLI backends + the `BaseProvider:make_request` engine. |
| `lua/99/prompt-settings.lua` | All hardcoded **system-prompt text** for each operation. |
| `lua/99/ops/` | Per-operation orchestration (search/vibe/visual/tutorial + helpers). |
| `lua/99/window/` | Floating windows, input capture, status window, select window. |
| `lua/99/extensions/` | Completions (`#rules`/`@files`), agents/rules, pickers (telescope/fzf/cmp/blink/native), files index, the Worker. |
| `lua/99/state/tracking.lua` | Request history, in-flight tracking, serialization. |
| `lua/99/editor/` | LSP + treesitter helpers — **currently dormant/WIP** (see Gotchas). |
| `lua/99/geo.lua` | `Point`/`Range` geometry; coordinate conversions (vim 1-based ↔ lsp/ts 0-based). |
| `lua/99/logger/` | File + in-memory logger, keyed by request id (`xid`). |
| `lua/99/{utils,id,time,consts}.lua` | Small leaf utilities (file IO, ids, timestamps, timing consts). |
| `queries/<lang>/*.scm` | Treesitter queries per language (function/imports/scope/fn-call). |
| `syntax/99prompt.vim` | Syntax highlighting for the prompt-capture buffer. |
| `lua/99/test/*_spec.lua` | Plenary busted tests. `test_utils.lua` = the shared harness. |
| `docs/` + `gen-docs` + `README_HEADER.md` | README is **generated**; don't edit `README.md` by hand. |

---

## "I want to change X" → edit these files

### Add or change an LLM backend (provider)
**Edit:** `lua/99/providers.lua`
- Create a `setmetatable({}, { __index = BaseProvider })` table.
- Implement `_build_command(self, query, context)` → the CLI argv array,
  `_get_provider_name()`, and `_get_default_model()`.
- Optionally override `fetch_models(callback)` for the model picker.
- Export it from the returned table at the bottom.
- The base engine (`BaseProvider:make_request`) already handles spawning,
  stdout/stderr streaming, cancellation, and reading back the tmp file — you
  rarely touch it.
**Then:** mention it in `README_HEADER.md` (providers table) and the picker list
in `lua/99/extensions/pickers.lua` (`select_provider`).

### Change what the AI is told to do (prompt wording)
**Edit:** `lua/99/prompt-settings.lua` — all system prompts live here
(`visual_selection`, `semantic_search`, `vibe`, `tutorial`, `role`, the
tmp-file/only-change instructions). This is the highest-leverage file for output
quality and is explicitly flagged as "temporary / improvable" in the README.

### Add a brand-new operation (a new top-level verb like `visual`/`search`)
This touches the most layers — follow an existing op end-to-end:
1. **`lua/99/prompt.lua`** — add a `Prompt.<op>(state)` constructor and a
   `_99.Prompt.Data.<Op>` type; register the type string in
   `allowed_context_types`.
2. **`lua/99/ops/<op>.lua`** — write the orchestration (build prompt via
   `make-prompt`, `context:start_request(...)`, apply the response).
3. **`lua/99/ops/init.lua`** — export the new op.
4. **`lua/99/prompt-settings.lua`** — add its system prompt.
5. **`lua/99/init.lua`** — add the public `_99.<op>(opts)` function (mirror
   `_99.visual`/`_99.search`: `process_opts` → build context → `capture_prompt`
   or direct call). Add it to the `@class _99` doc block.
6. If results are viewable later, handle it in `_99.open` (`init.lua`) and
   `Prompt:serialize`/`deserialize` (`prompt.lua`).

### Change how results are applied / displayed
- **Inline code replacement (visual):** `lua/99/ops/over-range.lua` +
  `lua/99/ops/marks.lua` (extmark placement) + `lua/99/geo.lua` (ranges).
- **Quickfix results (search/vibe):** `lua/99/ops/qfix-helpers.lua` parses the
  agent response into qf entries; `_99.open_qfix_for_request` (`init.lua`) shows them.
- **In-flight spinner / status text:** `lua/99/ops/request_status.lua`,
  `lua/99/ops/throbber.lua`, `lua/99/window/status-window.lua`,
  `lua/99/consts.lua` (timings).

### Change context injection (what gets sent to the model)
- **`#rule` completions / skills:** `lua/99/extensions/agents/` (+ `helpers.lua`)
  and `lua/99/extensions/completions.lua`.
- **`@file` completions:** `lua/99/extensions/files/init.lua` (index, exclude
  globs, size caps).
- **Project `AGENT.md`-style files walked up from the buffer:**
  `Prompt:_read_md_files` in `lua/99/prompt.lua`; configured via `md_files` in
  `setup` (`init.lua`).
- **Assembling the final prompt string:** `lua/99/ops/make-prompt.lua`.

### Change completion UI / pickers
- **Engine selection (cmp/blink/native):** `lua/99/extensions/init.lua`
  (`get_source`).
- **Specific engines:** `lua/99/extensions/cmp.lua`, `native.lua`,
  `completions.lua`.
- **Model/provider pickers:** `lua/99/extensions/telescope.lua`,
  `fzf_lua.lua`, and shared logic in `pickers.lua`.

### Change windows / popups / input capture
**Edit:** `lua/99/window/init.lua` (large file, self-described as needing
refactor). Input capture for prompts = `M.capture_input`; selection lists =
`select-window.lua`; the persistent status HUD = `status-window.lua`.

### Change setup options / config
**Edit:** `lua/99/init.lua` (`_99.setup`, the `_99.Options` class) and
`lua/99/state.lua` (where options become live state, defaults, tmp-dir
resolution). Add the field to the `@class _99.Options` doc block so it shows in
the generated README.

### Change request history / persistence
**Edit:** `lua/99/state/tracking.lua` (history, in-flight counts, serialize) and
`Prompt:serialize`/`deserialize` (`lua/99/prompt.lua`). State is flushed to
`<tmp_dir>/state` on `VimLeavePre` (`State:sync`).

### Add treesitter language support
**Add:** `queries/<lang>/99-function.scm` (and `99-imports.scm` / `99-scope.scm`
/ `99-fn-call.scm` as needed), mirroring an existing language like
`queries/lua/`. Note the treesitter *consumer* (`editor/`) is currently dormant
— see Gotchas.

### The Worker (persistent "what's left to do" workflow)
**Edit:** `lua/99/extensions/work/worker.lua`. Exposed as `_99.Extensions.Worker`
in `init.lua`. The README calls this the project's primary direction.

---

## Cross-cutting concerns

- **State is a single object** threaded everywhere as `_99` / `context._99`.
  Reach it in tests via `require("99").__get_state()`.
- **Requests are identified by `xid`** (`lua/99/id.lua`); logs are keyed to it
  (`require("99").view_logs()` → `logger/logger.lua`).
- **tmp files are the IPC channel** with the agent: the prompt is written to
  `<tmp_file>-prompt`, the agent writes its answer to `<tmp_file>`, the provider
  reads it back. `tmp_dir` must be inside CWD or CLI tools hit permission errors.
- **Coordinates:** vim is 1-based, treesitter/LSP 0-based. Always go through
  `lua/99/geo.lua` conversions; don't hand-roll offsets.
- **Cancellation:** `Prompt:cancel()` sends SIGTERM to the spawned process and
  marks state `cancelled`; the provider's `once` guard prevents late callbacks
  from applying results.

---

## Build / test / docs

- **Run tests:** `make lua_test` (Plenary busted over `lua/99`).
- **PR gate:** `make pr_ready` (lint + test + format check).
- **Format/lint:** `make lua_fmt` (stylua), `make lua_lint` (luacheck, `vim`
  global allowed). Configs: `.stylua.toml`, `.luacheckrc`, `.luarc.json`.
- **Tests share one harness:** `lua/99/test/test_utils.lua` provides buffer/range
  setup, a controllable test provider (resolve on demand), and synchronous frame
  scheduling. New `_spec.lua` files should follow the pattern documented in
  `AGENTS.md`.
- **README is generated:** edit `README_HEADER.md` (prose) or the doc comment
  blocks in source (`@class`/`@field` with `@docs`), then run `./gen-docs`.
  Never hand-edit `README.md`.

---

## Gotchas / current state

- `lua/99/init.lua` is explicitly flagged (top-of-file TODO) as needing a
  cleanup pass — it mixes API surface with orchestration.
- `lua/99/editor/` (LSP + treesitter) is **dormant**: `editor/init.lua` has the
  `lsp` export commented out, and `editor/lsp.lua` requires a
  `99.editor.treesitter` module that doesn't exist yet. The `queries/*.scm` files
  are staged for this future consumer.
- `window/init.lua` and `prompt.lua` carry TODOs about an in-progress
  "request context" refactor; cleanup helpers (`ops/clean-up.lua`) and observers
  are slated to fold into the `Prompt` context.
- Prompts are described as temporary and beta; APIs may still change.
- `Prompt.todo` is a stub (`assert(false, "not implemented")`).
