# Codex vs Runvil Assistant - Backend & Daemon Parity Report

Deep-dive architectural audit comparing `codex/codex-rs/` (~140 crates) against `runvil-assistant/crates/` (12 crates, ~35,000 lines of Rust) and `runvil-assistant/GAPS.md`. Excludes OpenAI-only, cloud, voice, billing, Guardian, biometrics, and consumer ChatGPT domains.

Detailed per-domain evidence and line citations live in `cabinet/_scratch/backend-parity-audit/01-*.md` through `05-*.md`.

## 1. Executive Summary

`runvil-assistant` is already **roughly 60 to 65% of the way to a complete single-user coding-agent daemon**, and its core foundations are cleaner and safer than Codex in several critical areas (single-binary destroy-to-tray hosting, single `SqliteJournal` per chat, fail-closed durable handoffs, multi-provider `GatewayBroker` routing, and strict virtual `/project/...` containment).

The friction at the UI boundary is **not** a missing daemon. It comes from three concrete seams:

1. **Immediate host bugs & protocol gaps in `runvil-assistant` (Assistant-only, fixable now):** unconditional editor-lease hijacking on WebSocket connect (`session.rs:304`), a delete-receipt truth bug in `Threads::forget` (`assistant-threads/src/lib.rs:469-515`), string-collapsed admission failures (`TurnEvent::Failed`), missing mutation correlation IDs, dropped public citations, and missing cross-client fan-out.
2. **Missing local coding-agent backend layers (split between `runvil-core` and `runvil-assistant`):** no host-side local Git/diff/branch/worktree layer, no cancellable fuzzy file search (`ignore` + `nucleo`), no live `notify` filesystem watcher, no structured file-edit/patch events, and no incremental `outputDelta` streaming.
3. **Missing OS/execution safety primitives in `runvil-core` (`GAPS.md`):** confirmed per-session process-tree cancellation in `plugin-terminal`, writable-root launch-file protection, atomic alias-safe reads with bounded folder enumeration, typed file tool errors, `TokenUsage` provenance, 3-state image capability, and `TaskArena` subagent extraction.

## 2. Where `runvil-assistant` Already Beats Codex (Keep These)

- **Single-binary destroy-to-tray lifecycle (`crates/runvil-assistant/src/main.rs`, `tray.rs`, `instance.rs`):** One Rust binary (`rv-assistant`) hosts Tauri, the system tray, `assistant-server`, and headless `exec`. Closing the window destroys WebView2 (freeing RAM) while keeping `assistant-server` alive in the tray until explicit Quit or `--idle-exit-secs`, eliminating Codex's Electron+daemon split, daemon auto-updater, and `arg0` symlink machinery.
- **Multi-provider `GatewayBroker` routing (`crates/assistant-inference/`):** Delegates raw API keys, discovery, and streaming to the shared `runvil serve` daemon across OpenAI-compatible, OpenAI Responses, Anthropic, Gemini, and local Unsloth/Ollama/llama.cpp models, outperforming Codex's `WireApi::Responses`-only constraint.
- **Single durable source of truth per chat (`crates/assistant-journal/`):** One `SqliteJournal` (`runvil-journal::StreamJournal`) per conversation eliminates Codex's JSONL rollout vs SQLite index drift and dual-lock migration complexity.
- **Fail-closed durability and recovery (`crates/assistant-chat/`, `assistant-threads/`):** Tool dispatch and steering wait on `oneshot` storage acks (`ToolStarted`, `Output`, `Steered`, `Checkpoint`); `TerminalHeads` tracks `Unavailable` state distinctly from empty history with generation tokens; `FollowUpWriter` prevents split-brain multi-window draft clobbering via a lightweight `Weak` lease; interrupted work is reported honestly and never auto-retried.
- **Approval-paused deadlines & pinned MCP consent (`crates/assistant-plugins/`, `assistant-mcp/`):** The 30s tool execution budget pauses while `Reviewing` awaits human consent, and MCP calls re-read `KeyStore` before and after approval to abort if server settings changed mid-review.
- **Browser-boundary security & virtual `/project/...` isolation (`crates/assistant-server/`, `assistant-project/`):** Strict `Host`, `Sec-Fetch-Site`, `Origin`, CSP, and injected `window.assistantToken` checks; subscribe-before-replay cursor catch-up; `Inbox` scheduler isolation so slow browsing never blocks `Stop` or `Decide`; strict symlink/reparse-point and `.git` rejection keeping physical host paths off the wire.

## 3. Domain-by-Domain Parity Matrix

| # | Domain | Codex crates | `runvil-assistant` crates | Posture | Primary Gaps |
| - | - | - | - | - | - |
| 1 | **Server, lifecycle & CLI** | `app-server`, `app-server-daemon`, `app-server-transport`, `exec`, `tui`, `uds` | `assistant-server`, `runvil-assistant` (`main`, `instance`, `tray`, `exec*`) | **Strong** | Unconditional `claim_drafts()` hijack on WS connect; no cross-client fan-out; PID-only stale check in `assistant.json`; 1s `WRITE_LIMIT` drop; coarse `chats` mutex; `exec` `--cd` fails on unregistered folders & reads `journal.sqlite` mtimes directly. |
| 2 | **Wire protocol** | `app-server-protocol`, `protocol` | `assistant-protocol` | **Solid core, narrow surface** | Missing `outputDelta`, structured patch/diff events, `requestUserInput`, correlated mutation receipts (`ProjectPicked`/`ProjectRenamed`/`EnableApprovalsResult`/`Remember`), typed admission outcomes, `thread/list` metadata, Git/branch/fork/revert RPCs. |
| 3 | **Agent loop, queues & journals** | `core`, `history`, `rollout`, `state`, `thread-store`, `ext/queue` | `assistant-chat`, `assistant-threads`, `assistant-journal`, `assistant-input`, `drafts*` | **Strong, 2 P0 bugs** | `Threads::forget` deletes map entry before disk removal succeeds (corrupting `contains_submission` receipt truth); string-collapsed steering/queue admission errors; `turn::run` drops Runvil citations; missing `sentAtMs` / stopped `elapsed_ms`; frozen per-turn `project` blocks moving turned chats; compaction documented in `assistant-chat` docs but unimplemented (`GAPS.md:36`); `StreamJournal` prefix fork missing (`GAPS.md:35`). |
| 4 | **Models, tools, MCP, skills & hooks** | `models-manager`, `tools`, `rmcp-client`, `codex-mcp`, `skills`, `hooks`, `ext/web-search` | `assistant-inference`, `assistant-plugins`, `assistant-mcp` | **Partial-strong** | Missing per-field `TokenUsage` provenance (`GAPS.md:33`), 3-state image capability (`GAPS.md:34`), typed file tool errors (`GAPS.md:39`), pre-dispatch web-search domain filters (`GAPS.md:43`), multi-server MCP partial readiness & original tool display identity (`GAPS.md:44-45`), bounded live output streaming, `requestUserInput`, cross-model replay projection (`GAPS.md:46`), local `SKILL.md` discovery (`GAPS.md:42`). |
| 5 | **Files, search, patching & local Git** | `file-system`, `file-search`, `file-watcher`, `apply-patch`, `git-utils`, `worktree` | `assistant-project`, `assistant-plugins/src/mentions.rs` | **Thin / Git missing** | Non-atomic check-then-read & 1,000-entry directory hard reject (`GAPS.md:40`); `std/glob` stdout scraping capped at 12 without `.gitignore`/fuzzy/cancellation (`GAPS.md:47`); no `notify` file watcher; opaque plugin output instead of structured file-edit diffs; **zero local Git layer** (diffs, status lane, branches, commit/push, worktrees, inline comments). |
| 6 | **Sandboxing, approvals, PTY & subagents** | `sandboxing`, `windows-sandbox-*`, `linux-sandbox`, `execpolicy`, `utils/pty`, `agent-roles`, `agent-graph-store` | `assistant-threads/src/approvals.rs`, `assistant-plugins`, `plugin-terminal` | **Consent solid; OS/delegation missing** | No completion-acknowledged per-session cancellation in `plugin-terminal` (`GAPS.md:37`); no writable-root launch-file guard (`GAPS.md:38`); missing `(action, target)` session approval caching and lightweight prefix rules; no `TaskArena` read-only subagent extraction (`GAPS.md:7-29`); no optional OS sandbox crate. |

## 4. Deep-Dive Highlights & Confirmed Bugs

### A. Concrete bugs and inconsistencies discovered in `runvil-assistant`
- **Delete receipt truth bug (`assistant-threads/src/lib.rs:469-515`):** `Threads::forget` removes `thread` from `self.entries` before calling `journal.close()` and `remove_dir_all`. If close or removal fails, it returns `false` without reinserting the entry, so later `contains_submission` checks (`lib.rs:115-120`) see `None` and report `SubmissionState::Unused` for receipts still on disk. This is the root cause blocking bulk delete partial-failure retry in `SPEC.md:69`.
- **Silent editor hijack on second connection (`assistant-server/src/session.rs:304`):** Every new WebSocket connection unconditionally invokes `updates.claim_drafts()`. Attaching `rv-assistant exec` (or a future TUI) silently strips the open GUI window's editor lease, causing subsequent `Remember`, `Delete`, `SetArchive`, `AskQueued`, and `Steer` calls from the GUI to fail or drop.
- **Compaction doc-vs-code mismatch (`assistant-chat/AGENTS.md:3`, `assistant-chat/src/lib.rs:7, 13-15`):** Both files describe context compaction as an active responsibility of `assistant-chat`, while zero compaction code exists in `runvil-assistant/crates/` (blocked on `GAPS.md:36`).
- **Dropped public citations (`assistant-chat/src/turn.rs:239`):** `turn::run` reduces replies to `response.visible_text()`, discarding Runvil's public text-block citations even though `SPEC.md:101` notes they are already exposed on the pinned Runvil API.
- **Untyped admission rejections (`assistant-server/src/session.rs:256-263`, `assistant-threads/src/lib.rs:722-747`):** Admission failures (wrong editor, archived chat, busy turn, missing project, duplicate/limit) collapse into `&'static str` or `TurnEvent::Failed`, preventing safe per-row steering/queue retry (`SPEC.md:62`).
- **`exec` rough edges (`crates/runvil-assistant/src/exec.rs`, `exec/client.rs`, `exec/discovery.rs`):** `exec` skips `probe_live`, refuses unregistered `--cd` folders when attached to a live server instead of sending `Command::AddProject`, reads `journal.sqlite` mtimes on disk for `--last`, parses WS frames via raw `serde_json::Value` instead of `assistant-protocol`, and duplicates `default_data_dir()` and `drafts.json` registration.

### B. Architectural rules for the three big missing pieces
1. **Local Git without breaking `/project` isolation:** Do **not** expose `.git` through `assistant-project`'s VFS. Place local Git inspection/diffs in a dedicated host-side crate (`runvil-git` or `assistant-git`) operating on `Project`'s private canonical root, translating all results back into virtual `/project/...` paths. Borrow Codex's safety discipline: `safe.bareRepository=explicit`, disabled hooks/textconv/ext-diff on read-only ops, safe `core.fsmonitor` probing, `ignore-submodules=dirty`, NUL/C-quoted path decoding + `is_visible` validation, bounded untracked binary diffs (`MAX_CONCURRENT_UNTRACKED_DIFFS` = 8), and isolated `gix` baselines for `last-turn` diffs (works even on non-Git folders). Store inline diff comments outside `drafts.json`'s 240 KiB metadata budget, anchored to virtual path + diff scope + content/revision hash.
2. **Output streaming constants verified in `codex-rs`:** `codex-rs/core/src/unified_exec/async_watcher.rs` and `exec.rs` stream 8,192-byte UTF-8 delta chunks capped at 10,000 deltas per call with 100ms trailing grace and a 1 MiB retained buffer (`apply_patch.rs` buffers argument diffs at 500ms). Adopt bounded chunk batching inside `assistant-plugins` + `assistant-protocol` so noisy tools cannot flood the WebSocket or trigger `WRITE_LIMIT` drops.
3. **Pragmatic OS sandboxing & approvals (`unsafe_code = "forbid"` in `runvil-assistant`):** Keep all Win32 / POSIX `unsafe` inside `runvil-core`. Prioritize confirmed process-tree cancellation (`JobObject` with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` on Windows; `setsid` + `PR_SET_PDEATHSIG` + 50ms grace on Unix) and writable-root launch-file guards before building OS sandboxing. Use `(action, target)` session approval caching + lightweight TOML/JSON prefix rules instead of Starlark. If adding OS sandboxing later (`runvil-sandbox`), start with unelevated Windows restricted tokens (plus MXC probe), system `bwrap` on Linux, and Seatbelt on macOS.

## 5. Prioritized Backend Roadmap

### P0 - Fix broken seams & unlock the coding-agent core

**Assistant-only (can start immediately inside `runvil-assistant`):**
- Fix `Threads::forget` receipt truth (`assistant-threads/src/lib.rs:469-515`) so failed close/removal preserves tombstone/entry state and never lies `Unused` to `contains_submission`.
- Add explicit client role (`editor: bool`) to `Hello` so `rv-assistant exec` and future TUIs never steal the GUI's `claim_drafts()` lease (`session.rs:304`).
- Replace untyped admission errors with typed admission outcomes (unblocking per-row queued retry) and add correlation `id` / receipts to `ProjectPicked`, `ProjectRenamed`, `EnableApprovalsResult`, and `Remember`.
- Add `thread/list` metadata RPC and multi-client event fan-out (`ConnectionId` subscriber registry in `assistant-server`) so GUI, `exec`, and a future TUI stay in sync without reading `journal.sqlite` mtimes on disk.
- Fix `rv-assistant exec` live-attach `--cd` (call `Command::AddProject`), add `probe_live`, share `default_data_dir()`, and parse frames via `assistant-protocol` types.

**Runvil Core (`runvil-core` / `GAPS.md`):**
- **`plugin-terminal` confirmed cancellation (`GAPS.md:37`):** Win32 `JobObject` / Unix process-group containment with per-session `cancel_confirmed` ack so stopped commands settle cleanly without dropping sibling sessions.
- **Writable-root launch-file guard (`GAPS.md:38`):** Reject or isolate writable roots covering trusted launch files, `.git/hooks`, config dirs, or symlinks/reparse points.
- **Atomic alias-safe reads & bounded folder enumeration (`GAPS.md:40`):** Handle-pinned reads + streaming/bounded directory walk with explicit `truncated` flag in `runvil-host` VFS.
- **Typed file tool outcomes (`GAPS.md:39`):** Separate file-not-found/IO errors from trusted file text.
- **Local Git read/diff crate (`GAPS.md:41`):** Safe subprocess wrapper, coalesced porcelain v2 status, staged/unstaged/untracked/binary diffs, `merge-base`, branches/commits, and isolated `gix` baselines for `last-turn` diffs (wired to Assistant's P0 live `diff` tab and 20px git lane).
- **Cancellable typed file search (`GAPS.md:47`):** `ignore` + `nucleo` searcher with `follow_links(false)`, `.gitignore` awareness, highlight indices, match types, and per-entry cancellation replacing `Glob` stdout scraping in `mentions.rs`.
- **Model & web correctness (`GAPS.md:33, 34, 43`):** Per-field `TokenUsage` provenance (`reported`/`derived`/`unavailable`), 3-state `ModelDescriptor.images` (`supported`/`unsupported`/`unknown`), and enforceable pre-dispatch web-search domain filters.

### P1 - Daily coding-agent parity

**Assistant-only:**
- Add incremental `outputDelta` streaming (bounded chunking/caps), `requestUserInput` multi-question prompt/reply, and bounded outbound WS queueing (replacing immediate 1s `WRITE_LIMIT` drops) + split `chats` mutex contention.
- Project Runvil's public text-block citations through `Answer`, `TurnEvent`, and journal (`turn.rs:239`); persist `sentAtMs` and stopped/failed `elapsed_ms`; add mutable chat-level `project` override in `ChatSettings`; add persistent bookmarks outside `drafts.json`'s 240 KiB cap; fix `assistant-chat` compaction docs.
- Add `(action, target)` session approval caching in `assistant-threads/src/approvals.rs` so users are not stuck between clicking `Once` repeatedly and process-wide `DisableApprovals`.
- Harden `assistant.json` staleness checks with process start time/identity, add force-exit escalation after `stop` timeout, expose typed startup failure kind (locked vs corrupt vs IO), and expand `exec` flags (effort, budgets, plugins/MCP, `--output-schema`, approval policy).
- Wire branch/commit/push, backlink-validated worktrees (`create`/`list`/`remove`/`snapshot`/`prune`), and hash-anchored inline diff comments with stale-diff guards over the new Git layer.

**Runvil Core (`runvil-core` / `GAPS.md`):**
- **Multi-subscriber file watcher:** Ref-counted, debounced `notify` watcher mapped by `assistant-server` to virtual `/project/...` invalidations (watching `.git/HEAD` and `.git/index` internally for `git_changed`).
- **Structured patch/file-edit events:** Typed `FileChange` deltas (`add`/`delete`/`update`/`move`, unified diff, partial-commit prefix) forwarded as a `TurnEvent`.
- **MCP usability (`GAPS.md:44-45`):** Original server/tool display identity + plural MCP server selection with per-server readiness and safe failure details.
- **Conversation portability & skills (`GAPS.md:35, 36, 42, 46`):** `StreamJournal` prefix fork/import, compacted history round-tripping with reused call IDs, cross-model replay projection stripping incompatible private blocks, and authorized local `SKILL.md` discovery/reads.
- **Delegation & prefix rules (`GAPS.md:7-29`):** Extract Engine's `TaskArena` into a public Engine-free crate (idempotent caller identity, child authority <= parent, isolated approvals, honest cold recovery) and add lightweight TOML/JSON command prefix rules (`allow`/`prompt`/`deny`).

### P2 - Optional polish & hardening

- **Runvil Core:** Optional `runvil-sandbox` crate behind a Cargo feature flag (unelevated Windows restricted tokens + MXC probe, system `bwrap` + minimal seccomp on Linux, `.sbpl` Seatbelt on macOS); chunked metadata-first large/binary previews; bounded checkpoint retention on long chats (`GAPS.md:51`).
- **Assistant-only:** Collapsible reasoning summary stream; server-side rebuildable chat search index; MCP resources, task progress, and form elicitation; concurrent read-only local pack tool dispatch; optional lifecycle hooks with content-hash trust; client capability negotiation on `Hello`; Windows ACL validation on `assistant.json` directory.

### Intentional Departures / Skip

- **Skip multi-process Electron + daemon split, `app-server-daemon` auto-updater, and `arg0` symlinks** (keep single-binary `rv-assistant` destroy-to-tray).
- **Skip `windows-sandbox-service`** (`LocalSystem` SCM service, dedicated OS user accounts, persistent WFP firewall filters), **vendored `bwrap`/`smoltcp`**, and **`rama` HTTP/SOCKS5 MITM proxying**.
- **Skip Starlark `execpolicy` dialect, `message-board`, and multi-depth `agent-roles` trees** (prefer structured prefix rules and single-depth `TaskArena`).
- **Skip JSONL rollout + SQLite dual-store**, symlink-following file reads/search, model-readable `.git` inside `/project`, `apply_patch` heredoc/argv shims, `ext/git-attribution`, and all OpenAI-only/cloud/voice/billing/Guardian/biometrics/Apps subsystems.

## 6. Suggested Execution Sequence

1. **Sprint 1 (Assistant-only P0 stabilization):** Fix `Threads::forget` receipt truth, add `Hello { editor }` non-stealing role, add typed admission outcomes + correlated mutation receipts, add `thread/list` + cross-client fan-out, and fix `exec` live-attach `--cd`. Zero `runvil-core` dependencies; immediately unblocks multi-client/TUI safety and `SPEC.md` retry/bulk-delete blockers.
2. **Sprint 2 (`runvil-core` safety & Git/search foundation):** Land `plugin-terminal` `JobObject`/`cancel_confirmed`, writable-root launch checks, atomic alias-safe reads + bounded enumeration, typed file errors, local Git read/diff crate, and `ignore` + `nucleo` cancellable file search.
3. **Sprint 3 (Coding-agent wire & UI unlock):** Wire live `diff` tab, 20px git status lane, `outputDelta` streaming, structured file-edit cards, `requestUserInput`, `(action, target)` session approval caching, citations, timestamps, and live `notify` tree/diff refresh.
4. **Sprint 4 (Power workflows & optional hardening):** Land `StreamJournal` fork, compaction round-trip, multi-server MCP readiness, `SKILL.md` discovery, `TaskArena` read-only delegation, branch/commit/worktrees, and optional `runvil-sandbox`.

*2027-01-01 10:42 - gemini-neon*
