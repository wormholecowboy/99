## goals
- [fork] wormholecowboy/99 = fork of ThePrimeagen/99; building own features
- [feat-explain] "explain syntax" op: visual selection -> AI explanation in read-only split (NO buffer replace). Smallest/independent. Pattern: over-range input + tutorial create_split output. keymap <leader>ae
- [feat-convo] persisted multi-turn conversation aware of planning + memory files (.mem/, .learned.md, plan files); includes "brakes" mode (small steps, stop for review). KEYSTONE + architectural shift
- [feat-learned] extract learnings -> append .learned.md at project root; .learned.md feeds back into convo context
- [feat-toggle] keymap to toggle focus convo window <-> current working file (depends on convo)
- [seq] proposed build order: explain (warmup) -> convo (big rock) -> learnings + toggle

## learnings
- [arch] 99 is one-shot/stateless: each op spawns a fresh CLI subprocess, writes temp file, reads back. NO session continuity. persisted convo = thread provider session id (claude --resume/--continue/--session-id; --output-format json returns session_id) through _build_command + persist in state. verify exact flags at impl time
- [arch] read-only output uses Window.create_split (vsplit md buffer, see ops/tutorial.lua); explain-syntax reuses it. context injection already via md_files walk-up (prompt.lua _read_md_files) + #rules/@files + Worker work-item string

## arch
- [99] Neovim Lua plugin; AI coding by shelling out to external AI CLIs via vim.system (async)
- [99] providers (lua/99/providers.lua): OpenCode(default)/ClaudeCode/CursorAgent/Kiro/GeminiCLI; subclass overrides BaseProvider._build_command
- [99] core trick: AI told to write answer to <TEMP_FILE>; nvim reads file back + applies. prompt-settings.lua enforces "only write TEMP_FILE, never touch other files"
- [99] 4 ops (lua/99/ops): visual (over-range, replaces selection), search (-> quickfix), vibe, tutorial
- [99] request lifecycle in prompt.lua: one Prompt context per request (xid, tmp_file); extmarks track write-back as buffer shifts; state.lua persists history to tmp/state json on VimLeavePre
- [99] non-standard lua proj: use neovim utils only (AGENTS.md). tests=plenary busted `make lua_test`; `make pr_ready`=lint+test+fmt-check

## conventions
- [keys] all 99 keybindings live under <leader>a; always which-key friendly (every key has a `desc`)
- [keys] model/provider switchers wired via telescope (also have fzf-lua + which-key installed); swap require to fzf_lua if preferred
- [keys] current map: av=visual(v), as=search, ax=stop, at=tutorial, aV=vibe, ao=reopen(open), am=select_model, ap=select_provider

## gotchas
- [git] this clone is a worktree: working tree .../99/master, bare repo at .../99/.bare
- [mem] .mem/ lives inside the worktree -> could get committed/pushed to public fork; keep it gitignored
