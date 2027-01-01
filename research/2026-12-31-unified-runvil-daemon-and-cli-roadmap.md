---
produced: 2026-12-31
title: Unified Runvil daemon, /runvil/v1/infer broker, and cross-suite CLI roadmap
---

# Unified Runvil daemon, /runvil/v1/infer broker, and cross-suite CLI roadmap

**Proposal.** Make **`runvil`** the single command-line entry point and machine-wide background daemon for the entire Runvil suite, serving both the authoring/debug MCP (`/mcp`) and published prompt-catalog MCPs (`/mcp/<catalog>`), standard model discovery (`/v1/models`), lossless universal inference (`/runvil/v1/infer`), and web search (`/runvil/v1/search`) on **one loopback port (`127.0.0.1:8190`)**. Keep the plain-English product names (**Runvil Agent**, **Runvil Assistant**, **Runvil Workshop**, **Runvil Nexus**, **TeachPad**), standardize desktop/server binaries on the `rv-` prefix (`rv-assistant`, `rv-workshop`, `rv-nexus`) alongside `runvil`, and ensure every application in the suite starts by checking whether `runvil serve` is running (auto-starting it when needed) so one process owns all cloud provider rate limits, retries, connection pools, and credentials.

---

## 1. Product vision, naming, and data sovereignty

### Why we build this stack

Closed coding harnesses lock developers into proprietary cloud endpoints, opaque model routing, and heavyweight Electron wrappers (~1.8 GB installed for Codex Desktop). Runvil exists to guarantee three things:

1. **Executable, debuggable prompt programs first:** Runvil's core differentiator is turning prompts into deterministic, time-travel-debuggable Markdown + Lua 5.5 programs.
2. **Open-source tools without vendor lock-in:** Runvil Assistant and Runvil Workshop give developers native Rust/Tauri environments (~15 MB instead of ~1.8 GB) built on `runvil-core` under BSL-1.0.
3. **Open-weight models and data sovereignty:** The exact same workflow runs against Unsloth, vLLM, llama.cpp, RunPod, or self-hosted company gateways alongside frontier cloud providers (Anthropic, Gemini, OpenAI, OpenRouter, xAI) with zero code changes.

### Suite naming and executable layout

We keep the clean product and repository names we already have (`runvil-assistant`, `runvil-workshop`, `rv-nexus`) and drop invented sub-brands. In a terminal, developers only ever type **`runvil`**. Application binaries use the consistent `rv-` prefix already established by `rv-nexus`:

| Product | Repository | Executable | Role |
| --- | --- | --- | --- |
| **Runvil Agent** | `runvil-core/crates-apps/agent` | `runvil` | Single Swiss-Army CLI, prompt runner, MCP server, and machine-wide `/runvil/v1/infer` broker daemon |
| **Runvil Assistant** | `cppalliance/runvil-assistant` | `rv-assistant` | Thread-first multi-chat desktop/tray app and `exec` agent harness |
| **Runvil Workshop** | `cppalliance/runvil-workshop` | `rv-workshop` | Folder- and editor-centered native Rust IDE |
| **Runvil Nexus** | `cppalliance/runvil-nexus` | `rv-nexus` | Self-hosted team collaboration server |
| **TeachPad** | `cppalliance/teachpad` | `teachpad` | Structured lesson pack and local-voice tutor app |

### Does `runvil-agent` belong inside `runvil-core`?

**Yes - keep `runvil-agent` in `runvil-core/crates-apps/agent` (excluded from the library workspace members, exactly as `runvil-core/Cargo.toml` configures it today).** **High confidence** - `runvil-agent` is the reference host for the Runvil prompting language and harness; every change to prompt frontmatter, Lua stdlib, `Effect` variants, or journal format requires lockstep updates and integration tests in `runvil-agent`. Keeping `crates-apps/agent` in the same repository eliminates two-repo version-bump ping-pong on every language change while keeping `crates-apps` excluded from downstream library consumers (`rv-assistant`, `rv-workshop`, `teachpad`), which pull only `crates/*` and `crates-host/*`!

### How `crates-host` and `crates-apps/agent` divide daemon ownership

Look at `agent-service/Cargo.toml` today: its only dependencies are `serde`, `serde_json`, `thiserror`, `tokio`, and `sysinfo`. Nothing in daemon discovery (`daemon.json`), lock acquisition (`daemon.lock`), `/health` probing, or detached `runvil serve` auto-start depends on the Lua Engine or Harness!

Moving the daemon discovery/auto-start primitive into `runvil-core/crates-host/host-daemon` (re-exported by `runvil-host`) while `host-client` gains `GatewayBroker` (`POST /runvil/v1/infer`) gives every app in the suite one-call access to the shared `runvil serve` daemon without importing `runvil-engine` or `runvil-harness`:

- **`crates-host/host-daemon` (new leaf in `runvil-core`):** Owns `~/.runvil/run/daemon.json`, `daemon.lock`, `/health` verification, locating `runvil`, and `ensure_running()` (spawning detached `runvil serve` if no healthy daemon is up).
- **`crates-host/host-client` (`runvil-core`):** Owns both `DirectBroker` (used inside `runvil serve` and explicit `--no-daemon` runs) and `GatewayBroker` (used by `runvil` CLI, `rv-assistant`, `rv-workshop`, and `teachpad` to talk to `http://127.0.0.1:8190/runvil/v1/infer` or a remote Runvil Gateway).
- **`crates-apps/agent` (`runvil`):** Links `DirectBroker` into `runvil serve` and exposes **all** endpoints on its single port (`127.0.0.1:8190`).

---

## 2. One daemon, one port: the shared `/runvil/v1/infer` architecture

### The startup rule for every Runvil process

Every live Runvil client (`runvil` CLI, `rv-assistant`, `rv-workshop`, `teachpad`) begins with the exact same three-step bootstrap inside `runvil-host`:

1. **Is `runvil serve` running?** Read `~/.runvil/run/daemon.json` and probe `GET /health` to verify PID liveness.
2. **If not, start it:** Acquire `daemon.lock`, spawn a detached `runvil serve` background process (no admin rights or OS service registration required), wait ~100 ms for `/health`, and read its port and bearer token.
3. **Route all cloud calls through that single process:** Construct a `GatewayBroker` pointed at `http://127.0.0.1:<port>/runvil/v1/infer` authenticated with the local bearer token from `daemon.json`.

```mermaid
flowchart LR
    CLI[runvil CLI] --> SRV[runvil serve]
    AST[rv-assistant] --> SRV
    WKS[rv-workshop] --> SRV
    MCP[MCP Clients] --> SRV
    SRV -->|:8190| POOL[BrokerPool]
    POOL --> PROV[LLM Endpoints]
```

### Single-port HTTP surface on `runvil serve` (127.0.0.1:8190)

Following `runvil-core` design principles, industry-standard wire contracts use their established paths (`/mcp`, `/v1/models`, `/openapi.json`, `/health`), while Runvil-native routes live under `/runvil/v1/*` with their own independent version namespace. All routes share **one** TCP listener (`DEFAULT_PORT = 8190`, override via `--port` or `RUNVIL_SERVE_PORT`), **one** bearer token in `daemon.json`, **one** `BrokerPool`, **one** `KeyStore` / credential cache, and **one** Brave Search rate limiter:

| Route on `127.0.0.1:8190` | Standard / Namespace | Purpose |
| --- | --- | --- |
| `POST /mcp`, `GET /mcp`, `DELETE /mcp` | MCP Streamable HTTP | Authoring & debug MCP server (`runvil_run`, `runvil_check`, `runvil_replay`, `runvil_inspect`, `runvil_doc`, etc.) |
| `POST /mcp/<catalog>`, `GET /mcp/<catalog>`, `DELETE /mcp/<catalog>` | MCP Streamable HTTP | Published prompt-catalog MCP endpoints where each Runvil `.md` prompt in a configured directory appears directly as a callable MCP tool |
| `GET /v1/models` | Industry standard (`{"object":"list","data":[...]}`) | Unified provider model discovery with Runvil capability metadata (`?provider=<id>&discover=true\|false`) |
| `POST /runvil/v1/infer` | Runvil `v1` | Universal lossless Runvil inference RPC (JSON `InferenceResponse` or SSE stream of `InferenceEvent` + `InferenceResponse`) |
| `POST /runvil/v1/search` | Runvil `v1` | Rate-limited web search forwarding so concurrent apps share one per-key Brave RPS budget |
| `POST /runvil/v1/shutdown` | Runvil `v1` | Authenticated graceful drain / idle-check shutdown control |
| `GET /openapi.json` | OpenAPI 3.1 | Machine-readable OpenAPI 3.1 schema covering all HTTP routes and embedded MCP operation schemas |
| `GET /health` | Standard probe | Unauthenticated PID, `build_id`, version, and active-job readiness probe |

### Why this solves rate limits, credentials, security, and CI at once

- **Single owner of rate limits and retries:** Whether `rv-assistant` has 4 active chats, `rv-workshop` is streaming an edit, and a terminal is running a 16-way `tasks.fanout` prompt in `runvil`, every request to Gemini, Anthropic, OpenAI, Unsloth, or Brave passes through one `BrokerPool` with shared per-credential concurrency, pacing, HTTP/2 connection reuse, and `429 Retry-After` backoff.
- **Zero raw API keys in GUI processes:** Only `runvil serve` reads the OS keyring / encrypted vault. Renderer windows and tool subprocesses inside `rv-assistant` or `rv-workshop` never hold provider secrets in memory. Adding a key or custom Unsloth endpoint in `runvil login` becomes visible to every running app immediately.
- **Same `GatewayBroker` scales from localhost to team gateway:** Pointing `RUNVIL_GATEWAY_URL` at a self-hosted team Runvil Gateway uses the exact same `/runvil/v1/infer` wire protocol (`2026-12-23-shared-inference-client.md`), preserving Anthropic thinking block signatures, Gemini replay metadata, and OpenAI `continuation` handles without lossy Chat Completions translation, and allowing reverse proxies to forward `/runvil/*` cleanly without colliding with `/v1/*`.
- **GitHub Actions works without OS services:** CI runners often lack `systemd --user`, macOS `Aqua` GUI sessions, or persistent Windows logon tasks. Because `ensure_running()` spawns an ordinary unprivileged user process (`runvil serve --idle-timeout 1800`) when no service is installed - and `--no-daemon` remains available for strict single-shot containers - `cppalliance/runvil-agent@v0` works out of the box on Linux, macOS, and Windows runners.

---

## 3. Unified CLI, MCP, and desktop lifecycle contracts

### 3.1 File, inline `--source`, and `stdin` prompts in `runvil`

MCP (`runvil_run` and `runvil_check`) and `runvil daemon` already accept either `prompt` (file path / workspace prompt name) or `source` (standalone Runvil Markdown). We bring top-level `runvil` into 100% symmetry using `--source` and `-` (`stdin`):

````bash
# 1. Run a prompt file from disk (existing default; routes inference via runvil serve)
runvil review.md --input "Check overload lifetimes"
runvil --prompt review.md --input-file payload.json

# 2. Pass exact Runvil Markdown inline on the command line (--source)
prompt='---
name: summarize-diff
description: Summarize staged changes
runvil: 0
---

Summarize the following diff in three bullets:

{{args.input}}

```lua
return models.infer(prose)
```
'
runvil --source "$prompt" --input "$(git diff --staged)"

# 3. Validate inline Runvil Markdown offline without creating a temp file
runvil --check --source "$prompt"

# 4. Pipe exact Runvil Markdown via stdin (`-` or `--source -`)
cat review.md | runvil - --input "Check overload lifetimes"
runvil --source - --check <<'EOF'
---
name: smoke
description: Offline syntax check
runvil: 0
---

```lua
return models.infer("hello")
```
EOF
````

The MCP contract (`runvil_run` and `runvil_check`) uses the identical `source` parameter:

```json
{
  "name": "runvil_run",
  "arguments": {
    "source": "---\nname: summarize-diff\ndescription: Summarize staged changes\nrunvil: 0\n---\n\nSummarize the following diff in three bullets:\n\n{{args.input}}\n\n```lua\nreturn models.infer(prose)\n```\n",
    "input": "diff --git a/src/lib.rs b/src/lib.rs ...",
    "workdir": "repo",
    "model": "unsloth/qwen3-coder-30b"
  }
}
```

```json
{
  "name": "runvil_check",
  "arguments": {
    "source": "---\nname: summarize-diff\ndescription: Summarize staged changes\nrunvil: 0\n---\n\n```lua\nreturn models.infer('hello')\n```\n"
  }
}
```

**Boundary rules:**
- **Exact Markdown:** `--source` and `-` require complete Runvil Markdown (`runvil: 0`), identical to `.md` files and MCP `source`.
- **Mutual exclusion:** Passing more than one of `<PROMPT_FILE>`, `--prompt`, or `--source` fails at parse time (exit code 2). Matching MCP, `--source` rejects `--workspace` and `--include-dir`.
- **Single owner of `stdin`:** Combining `-` (or `--source -`) with `--input-file -` fails immediately before reading `stdin`. Explicit `-` is required so omitted arguments in non-TTY CI scripts fail fast instead of hanging on `stdin`.

---

### 3.2 Two MCP surfaces on `runvil`: authoring (`/mcp`) vs. prompts-as-tools (`/mcp/<catalog>`)

Runvil YAML frontmatter (`name`, `title`, `description`, `args`, and the four MCP `annotations` hints `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) already compiles directly into `Prompt::tool_info() -> &Arc<ToolDescriptor>` (`crates-engine/runvil-prompt/src/frontmatter.rs`). That unlocks two distinct MCP modes on the same daemon:

1. **Authoring & Debug MCP (`/mcp` and `runvil mcp`):**
   - Exposes the 13 host operations (`runvil_run`, `runvil_check`, `runvil_replay`, `runvil_inspect`, `runvil_doc`, etc.) where a prompt is passed **as data** (`"prompt": "review.md"`). Built for developers and coding agents writing and debugging Runvil programs.
2. **Published Prompt-Catalog MCP (`/mcp/<catalog>` and `runvil mcp --catalog <slug>` / `--workspace <dir>`):**
   - Points `runvil` at a directory of `.md` prompts (plus optional `runvil.toml`) and exposes **each published prompt directly as an MCP tool**. Callers never see `runvil_run`, `runvil_export`, or filesystem paths - they simply call `check_overload_lifetimes({ "header": "..." })` like any native MCP function!

````bash
# 1. Start `runvil serve` with named prompt catalogs mounted at /mcp/<catalog>
runvil serve \
  --catalog wg21=./wg21-prompts \
  --catalog mrdocs=./mrdocs-checks

# 2. Or bridge a prompt directory / named catalog over stdio for stdio-only MCP clients
runvil mcp --catalog wg21
runvil mcp --workspace ./wg21-prompts
````

Given a prompt file `./wg21-prompts/check-overloads.md`:

````markdown
---
name: check_overload_lifetimes
title: Check C++ overload lifetime wording
description: Verify that const& and && overloads document view vs owned lifetime rules.
runvil: 0
args:
  declaration:
    type: string
    description: C++ declaration block to review
    required: true
annotations:
  readOnlyHint: true
  destructiveHint: false
  idempotentHint: true
  openWorldHint: false
---

Review this declaration for view vs owned storage wording:

{{args.declaration}}

```lua
return models.infer(prose)
```
````

Calling `tools/list` on `http://127.0.0.1:8190/mcp/wg21` advertises `check_overload_lifetimes` directly from `Prompt::tool_info()`, and calling `tools/call` executes the prompt inside that directory's locked `Workspace` (`runvil.toml`):

```json
{
  "method": "tools/call",
  "params": {
    "name": "check_overload_lifetimes",
    "arguments": {
      "declaration": "std::string_view name() const &;\nstd::string name() &&;"
    }
  }
}
```

**Isolation and catalog rules:**
- **Entry-prompt filtering:** An optional `publish = ["check-overloads.md", ...]` list in `runvil.toml` (defaulting to top-level `.md` prompts not prefixed with `_`) keeps internal helper sub-prompts (`prompts:` includes) private while still allowing entry tools to call them via `execute`.
- **Workspace jailing & scoped credentials:** Each `/mcp/<catalog>` endpoint is hermetically confined to its `Workspace` (`[models]`, `[plugins].enable`, `[mcp].servers`, and `[files]` grants in `runvil.toml`) and can carry its own scoped bearer token when offered to other programs or agents over a network, without ever granting access to `/mcp` or `/runvil/v1/*`.
- **Progress & MCP Tasks:** Long-running prompt tools automatically stream `notify_progress` updates and support MCP 2026 async Tasks (`io.modelcontextprotocol/tasks`) using the existing `agent-mcp` job machinery.

---

### 3.3 Non-interactive coding agent turns (`runvil exec` -> `rv-assistant exec`)

`runvil` is the single command users type in a terminal. For freehand multi-step coding tasks (the equivalent of `codex exec`), `runvil exec` delegates cleanly to `rv-assistant exec`:

```bash
# Single CLI entry point for freehand coding tasks
runvil exec "Fix the failing clippy lint in crates/assistant-server and run cargo test"

# Pipe task instructions via stdin (`-`)
cat task-spec.md | runvil exec - -C my-project --model unsloth/qwen3-coder-30b

# Structured JSONL event stream on stdout for scripts and CI
runvil exec --json "List all public functions missing doc comments" > events.jsonl

# Resume a previous Runvil Assistant thread from bash (including threads started in the GUI)
runvil exec resume --last "Now add a regression test for the empty-slice case"
runvil exec resume 01984de2-8f74-7c91-a3b2-5c5e937cf318 "Update CHANGELOG.md"
```

- **Stream contract:** In default mode, `stdout` receives **only** the final assistant message text; progress and diagnostics go to `stderr`. In `--json` mode, `stdout` emits one JSONL event per line.
- **Zero cross-repo Cargo coupling:** `runvil` resolves `rv-assistant` (`RUNVIL_ASSISTANT_BIN` -> directory of `current_exe()` -> `PATH`), spawns `rv-assistant exec <args...>` with inherited/piped `stdin`/`stdout`/`stderr`, forwards `Ctrl+C`, and returns its exact exit code.
- **Shared inference & thread history:** `rv-assistant exec` connects its `GatewayBroker` to `runvil serve` (`127.0.0.1:8190/runvil/v1/infer`) and reads/writes the same `assistant-threads` journal store as the desktop app (attaching to a live `rv-assistant` loopback server if one is running on that profile, or running `assistant-server` in-process for the turn and exiting).

---

### 3.4 `rv-assistant` desktop window, tray, and shutdown lifecycle

Unlike Codex Desktop (which needs two processes because Electron is Node/Chromium and `codex.exe` is Rust), `rv-assistant` is already Rust (Tauri v2 + `assistant-server` + portable `ui/`):

```bash
# Open or focus the Runvil Assistant window (auto-starts runvil serve if needed)
rv-assistant

# Start the Assistant host silently in the tray without opening a window
rv-assistant --background

# Inspect or stop a running background Assistant host
rv-assistant status
rv-assistant stop

# Manage the shared Runvil Agent inference/MCP daemon
runvil service status
runvil service stop
```

1. **Close-to-tray destroys WebView2:** Clicking the window `X` destroys the `WebviewWindow` (freeing hundreds of megabytes of `msedgewebview2.exe` renderer/GPU RAM) while keeping `assistant-server` alive inside `rv-assistant` so active turns, approvals, and MCP tool calls keep running.
2. **Instant window reopen:** Clicking the tray icon or launching `rv-assistant` again builds a fresh `WebviewWindow` connected to `server.origin()`, rehydrating live turns and pending approvals over WebSocket.
3. **Clean exit options (both preserved):**
   - **Explicit Quit:** Tray menu -> **Quit Runvil Assistant** (confirming if turns are active), `Ctrl+Q`, or `rv-assistant stop`.
   - **Optional Idle Auto-Exit:** Configurable idle lease that exits `rv-assistant` automatically once `open_windows == 0 && active_turns == 0` continuously for the grace window.
   - Note that stopping `rv-assistant` leaves `runvil serve` healthy for `runvil` CLI or `rv-workshop` (which itself idles out after 30 minutes when auto-started, or stays resident if installed via `runvil service install`).

---

## 4. Implementation outline (ordered by prerequisite dependency and low-to-high risk)

Every step below is an integer-numbered, self-contained deliverable that compiles cleanly, passes CI, and leaves every repository in a working, shippable state before the next step begins.

### Step 1: Add `--source` and `stdin` (`-`) prompt flags to `runvil` CLI
- **Repository:** `runvil-core/crates-apps/agent`
- **Dependencies:** None (uses `RunRequest::source` and `Origin::Source`, which already power MCP `runvil_run` / `runvil_check`).
- **Risk:** Very low - isolated to CLI argument parsing and boundary validation in `crates/runvil-agent/src/cli.rs` and `main.rs` (note: `main.rs:206` already has partial `-` stdin plumbing ready to complete!).
- **Work:**
  - Add `--source <MARKDOWN | ->` to `RawPromptArg` alongside `<PROMPT_FILE>` (supporting `-`) and `--prompt <PATH>`, mutually exclusive via Clap `ArgGroup`.
  - Enforce identical validation to MCP: reject `--source` with `--workspace` or `--include-dir`, and reject `-` / `--source -` combined with `--input-file -`.
  - Add integration tests in `tests/it/check_and_run.rs` for `--source`, `--check --source`, piped `-`, journal source archiving, and conflict diagnostics.

### Step 2: Extract `host-daemon` into `runvil-core/crates-host/`
- **Repository:** `runvil-core` (`crates-host/host-daemon`, `crates-host/runvil-host`, and `crates-apps/agent/crates/agent-service`)
- **Dependencies:** None.
- **Risk:** Low - pure crate factoring within `runvil-core` with zero wire-protocol or behavior changes.
- **Work:**
  - Move daemon runtime discovery (`daemon.json` read/write, bearer token, `DaemonLock` stale-reclaiming lockfile, `/health` probe, `runvil` binary resolution, and detached `ensure_running()` spawn) from `crates-apps/agent/crates/agent-service` into `crates-host/host-daemon` and re-export it from `runvil-host`.
  - Keep OS service manifest installers (`schtasks`, `launchctl`, `systemd --user`) in `agent-service` on top of `host-daemon` so library consumers (`rv-assistant`, `rv-workshop`, `teachpad`) get ultra-lean discovery and auto-start without pulling OS service-management code.
  - Keep all existing `agent-service` and `daemon_contract` tests green.

### Step 3: Export OpenAPI 3.1 and MCP tool schemas via `runvil schema` and `GET /openapi.json`
- **Repository:** `runvil-core/crates-apps/agent` (`crates/agent-mcp`, `crates/runvil-agent`, and `help/agent/cli.md`)
- **Dependencies:** None (reuses `agent_host::operations()` and `schemars`, already in `crates-apps/agent/Cargo.lock`).
- **Risk:** Low - single live surface (no experimental vs stable split or precomputed zstd fixtures), generated directly in memory from the live Rust route table and `agent_host::operations()`.
- **Work:**
  - Build one OpenAPI 3.1 document generator in `agent-mcp` covering all current `runvil serve` HTTP routes (`/health`, `/mcp`, `/internal/shutdown`, `/openapi.json`) plus the `agent_host::operations()` MCP tool input schemas (exported via an `x-runvil-mcp-tools` extension or `--mcp` mode).
  - Add `runvil schema [--out <FILE>]` in `crates/runvil-agent` to emit the schema offline to `stdout` (or write atomically to `<FILE>`) for client codegen, contract tests, and agent inspection, and mount `GET /openapi.json` on `runvil serve` using the exact same generator.
  - Update `help/agent/cli.md` and add a route-coverage contract test verifying that every HTTP route matched in `server.rs` and every operation in `agent_host::operations()` appears in the emitted document.

### Step 4: Define lossless `/runvil/v1/infer` and standard `/v1/models` wire types in `runvil-core`
- **Repository:** `runvil-core` (`crates/runvil-types`, `crates/runvil-context`, `crates-host/host-providers`, `crates-host/host-client`)
- **Dependencies:** None (can run immediately after or alongside Step 3; implements `2026-12-23-shared-inference-client.md`).
- **Risk:** Low-to-medium - additive types and unit-tested mock-server serialization before switching live callers.
- **Work:**
  - Finalize the serializable `InferenceRequest`, `InferenceResponse`, `InferenceEvent` (SSE framing), and `ProviderData` block-replay types so Anthropic thinking signatures, Gemini replay tokens, and OpenAI `continuation` handles round-trip bit-for-bit across JSON, gating `schemars::JsonSchema` derives behind an additive `schema` Cargo feature so vocabulary crates stay lean.
  - Implement `GatewayBroker` in `host-client` implementing the same `InferenceBroker` trait as `DirectBroker`, speaking `POST /runvil/v1/infer` (streaming SSE + non-streaming JSON) and standard `GET /v1/models` (`{"object":"list","data":[...]}`) with bearer-token authentication.
  - Verify with mock Anthropic/Gemini/OpenAI streams that `DirectBroker` and `GatewayBroker` produce byte-identical upstream provider requests on turn 2+.

### Step 5: Serve `/v1/models`, `/runvil/v1/infer`, and `/runvil/v1/search` on `runvil serve`'s single port
- **Repository:** `runvil-core/crates-apps/agent` (`crates/agent-mcp/src/server.rs` and `crates/agent-host`)
- **Dependencies:** Steps 2, 3, and 4.
- **Risk:** Low-to-medium - extends the existing Hyper HTTP router on `127.0.0.1:8190` alongside `/mcp`, `/openapi.json`, and `/health` without adding a second port.
- **Work:**
  - Mount `GET /v1/models`, `POST /runvil/v1/infer`, `POST /runvil/v1/search`, and `POST /runvil/v1/shutdown` on the existing `agent-mcp` loopback HTTP server (`127.0.0.1:8190`), guarded by constant-time bearer-token verification, and register all four routes and their Step 4 `JsonSchema` payloads in the Step 3 OpenAPI 3.1 generator.
  - Back all routes with `agent-host`'s single `SharedRuntime` (`BrokerPool` + `KeyStore` + per-key Brave Search rate limiter), reloading credentials cleanly when `runvil auth` / `runvil login` updates the store.
  - Add integration tests proving concurrent `/mcp` jobs and `/runvil/v1/infer` streams share one port, one rate limiter, graceful drain on `/runvil/v1/shutdown`, and complete `/openapi.json` route coverage.

### Step 6: Route `runvil` CLI runs through `runvil serve` by default (with `--no-daemon` escape hatch)
- **Repository:** `runvil-core/crates-apps/agent` (`crates/runvil-agent` and `crates/agent-host`)
- **Dependencies:** Steps 2, 4, and 5.
- **Risk:** Low-to-medium - dogfoods `ensure_running()` + `GatewayBroker` inside `runvil` itself before rolling out to downstream repositories, with `--no-daemon` available for isolated containers.
- **Work:**
  - Update `runvil` CLI live prompt execution (`run`, `replay`, `continue`, `step`, `models`) to call `host_daemon::ensure_running()` and use `GatewayBroker` against `127.0.0.1:8190/runvil/v1/infer` by default.
  - Add `--no-daemon` (and honor `RUNVIL_NO_DAEMON=1`) to run with an in-process `DirectBroker` when explicitly requested.
  - Verify in `cppalliance/runvil-agent` CI on Linux, macOS, and Windows that unprivileged auto-start works in GitHub Actions steps with zero OS service installation.

### Step 7: Mount configurable prompt-catalog MCP endpoints (`/mcp/<catalog>`) on `runvil serve`
- **Repository:** `runvil-core/crates-apps/agent` (`crates/agent-host`, `crates/agent-mcp`, `crates/agent-auth`, `crates/runvil-agent`)
- **Dependencies:** Steps 3, 5, and 6 (`Prompt::tool_info()` and `Workspace` already exist in `runvil-core` / `agent-host`).
- **Risk:** Low-to-medium - additive `rmcp::ServerHandler` implementation alongside the existing `/mcp` authoring handler on port `8190`.
- **Work:**
  - Add optional `publish` entry-prompt filtering to `runvil.toml` (`workspace.rs`) so helper includes stay private while published prompts map 1-to-1 from `Prompt::tool_info()` (`name`, `title`, `description`, `input_schema`, and MCP `ToolAnnotations`) into `rmcp::model::Tool` definitions.
  - Implement a catalog `ServerHandler` in `agent-mcp` mounted at `/mcp/<catalog>` (configured via `--catalog <slug>=<dir>` and persistent catalog settings in `runvil auth`, with optional per-catalog bearer tokens), executing each tool call inside that catalog's locked `Workspace` with MCP progress notifications and async Tasks support, and include each mounted `/mcp/<catalog>` route and its published `Prompt::tool_info()` tool schemas in `GET /openapi.json` (and in `runvil schema --catalog <slug>=<dir>`).
  - Extend `runvil mcp` with `--catalog <slug>` and `--workspace <dir>` so stdio-only MCP clients can mount a prompt directory as native MCP functions in one command.
  - Add integration tests verifying `tools/list` schema/annotation fidelity, `tools/call` execution, private helper exclusion, and token/workspace isolation between `/mcp/<catalog>` and `/mcp`.

### Step 8: Switch `runvil-assistant` binary name to `rv-assistant` and adopt `GatewayBroker`
- **Repository:** `cppalliance/runvil-assistant` (and same pattern ready for `cppalliance/runvil-workshop`)
- **Dependencies:** Steps 2, 4, and 5 landed in `runvil-core` (can run in parallel with Step 7).
- **Risk:** Low - `runvil-assistant` keeps its repository name and `assistant-*` internal crate names; only the output binary name (`rv-assistant`) and `assistant-inference` broker initialization change.
- **Work:**
  - Set binary target name to `rv-assistant` while keeping `runvil-assistant` repo and `assistant-*` crate names intact.
  - Bump the `runvil-core` rev in `runvil-assistant/Cargo.toml` and update `assistant-inference` so startup calls `runvil_host::daemon::ensure_running()` and connects via `GatewayBroker` to `runvil serve` (`127.0.0.1:8190/runvil/v1/infer`).
  - Verify that `rv-assistant` and `runvil` CLI running simultaneously share the single `runvil serve` process, model catalog, and rate limits, without `rv-assistant` ever touching raw API keys.

### Step 9: Remove host GUI modal from `assistant-server` and add destroy-to-tray lifecycle
- **Repository:** `cppalliance/runvil-assistant` (`crates/rv-assistant` / `crates/runvil-assistant`, `crates/assistant-server`, `ui/src/shell/`)
- **Dependencies:** Step 8 (logically independent of `GatewayBroker`, ordered here so binary naming is settled first).
- **Risk:** Medium - touches Tauri window lifecycle, WebView2 teardown/recreation, and single-instance coordination.
- **Work:**
  - Move `rfd::FileDialog` folder picking out of `assistant-server` (`with_project_picker`) into a client-side Tauri command in `ui/src/shell/` that sends the chosen path string over `assistant-protocol`, making `assistant-server` 100% headless-clean.
  - Add system tray icon (`Open Runvil Assistant`, running-turn status, `Quit Runvil Assistant`), single-instance activation, `rv-assistant --background`, `rv-assistant status`, and `rv-assistant stop`.
  - Intercept window close (`X`) to **destroy** the `WebviewWindow` (releasing WebView2 processes) while keeping `assistant-server` running (`api.prevent_exit()`), plus support optional idle auto-exit when `open_windows == 0 && active_turns == 0`.
  - Test closing the window mid-turn and reopening from the tray to confirm seamless live turn and approval rehydration.

### Step 10: Implement `rv-assistant exec` (headless non-interactive coding turns & `resume`)
- **Repository:** `cppalliance/runvil-assistant`
- **Dependencies:** Steps 8 and 9 (`assistant-server` is now headless-clean and backed by `runvil serve`).
- **Risk:** Medium - new CLI surface and JSONL event stream contract, isolated from GUI code paths.
- **Work:**
  - Before booting Tauri/WebView2 in `main.rs`, dispatch `rv-assistant exec [OPTIONS] [PROMPT | -]` and `rv-assistant exec resume [--last | <THREAD_ID>] [PROMPT]`.
  - Support `-C` / `--cd <DIR>`, `-m` / `--model <SLUG>`, `--json` (JSONL event stream on `stdout`), and `-o` / `--output-last-message <FILE>`, enforcing `#![deny(clippy::print_stdout)]` so default `stdout` emits strictly the final assistant message.
  - Attach to the live `rv-assistant` loopback server if running on `RUNVIL_ASSISTANT_DATA_DIR` (so turns appear live in the GUI), or run `assistant-server` in-process for the turn (still using `runvil serve` for `/runvil/v1/infer`!) and exit cleanly.

### Step 11: Wire `runvil exec` passthrough in `runvil-agent`
- **Repository:** `runvil-core/crates-apps/agent` (`crates/runvil-agent`)
- **Dependencies:** Step 10.
- **Risk:** Very low - ~30 lines of external-subcommand process spawning with zero Cargo dependency on `runvil-assistant`.
- **Work:**
  - Add `RawCommand::Exec` (`trailing_var_arg = true`, `allow_hyphen_values = true`) to `crates/runvil-agent/src/cli.rs`.
  - Resolve `rv-assistant` (`RUNVIL_ASSISTANT_BIN` -> sibling of `current_exe()` -> `PATH`), spawn `rv-assistant exec <args...>` with inherited/piped `stdin`/`stdout`/`stderr` (which also avoids Windows GUI-subsystem console detachment), forward `Ctrl+C`, and return its exact exit code.
  - Add CI tests with a mock `rv-assistant` stub plus end-to-end verification of `runvil exec "..."` and `cat task.md | runvil exec -`.

### Step 12: Roll out `GatewayBroker` + `rv-workshop` to `runvil-workshop` (and `teachpad`)
- **Repository:** `cppalliance/runvil-workshop` (and `cppalliance/teachpad`)
- **Dependencies:** Steps 2, 4, and 5.
- **Risk:** Low - mechanical adoption of the already-proven `runvil-host` bootstrapper from Step 8.
- **Work:**
  - Switch `runvil-workshop` (binary `rv-workshop`) and `teachpad` from in-process `DirectBroker` to `runvil_host::daemon::ensure_running()` + `GatewayBroker`.
  - At completion, **every** Runvil tool on the user's machine (`runvil`, `rv-assistant`, `rv-workshop`, `teachpad`, authoring `/mcp` clients, and published `/mcp/<catalog>` consumers) routes through the single `runvil serve` process on port `8190`.


