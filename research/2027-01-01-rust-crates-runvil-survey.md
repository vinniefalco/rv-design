---
produced: 2027-01-01
title: Permissively Licensed Rust Crates Survey for Runvil, Runvil Assistant, and Runvil Workshop
---

# Permissively Licensed Rust Crates Survey for Runvil

## Executive Summary

Across two five-agent research passes verified live against crates.io, upstream manifests, and the lockfiles of `runvil-core`, `runvil-assistant`, and `runvil-workshop` on January 1, 2027, the biggest immediate wins come from adopting a small set of clean, actively maintained permissive crates while keeping Runvil's strongest existing infrastructure untouched. You do not need external LLM client frameworks, heavyweight vector databases, or elevated Windows sandbox services. Instead, Runvil's largest leverage comes from adding `frizbee` for fuzzy picking, `ignore` + `globset` for gitignore-aware scanning, `notify` for live watching, `similar` + `diffy` for in-memory diffs and patches, selective `gix` plumbing for pure-Rust Git metadata, `cap-std` + `cap-fs-ext` for handle-relative file confinement, `backon` + `governor` + `hickory-resolver` for network resilience and async DNS, `tiktoken-rs` + `minijinja` + `jsonschema` + `jsonrepair-rs` for model-facing boundaries, `sqlite-vec` + `text-splitter` + `calamine` + `pdf-extract` for local RAG and document ingestion, `moka` + `insta` + `proptest` for harness caching and testing, and upgrading already-locked `tokenizers` (to 1.0.1), `rmcp` (to 3.17.1), `htmd` (to 0.8.1), `pulldown-cmark` (to 0.13.6), and `zbus-secret-service-keyring-store` (to 2.1.1).

The surveys also uncovered real hygiene and supply-chain risks already sitting inside your dependency graphs or commonly recommended in the Rust ecosystem. Most notably, all three workspaces carry stale `serde_yaml_ng` 0.10.0 pulling unmaintained `unsafe-libyaml` (`RUSTSEC-2024-0449`), and several popular AI/protocol crates either secretly bundle copyleft code or data (`psl`, `publicsuffix`, `stitch-pty`, `heed`) or hard-pin `ring` against your `aws-lc-rs`-only CI gate (`jsonrpsee`, `rust-mcp-sdk`, `pmcp`).

## General Advice Before Adding Any Crate

- **Respect Runvil's actual workspace invariants:** `runvil-core`, `runvil-assistant`, and `runvil-workshop` are all BSL-1.0 on Rust edition 2024.
- **Keep one TLS crypto backend (`aws-lc-rs`) and keep `ring` out:** `runvil-core` and `runvil-workshop` pin `reqwest` 0.13 with default features off and `aws-lc-rs` + `rustls-platform-verifier`. Never enable `tls-ring` or `*-ring` features on new crates, and avoid crates that pull `reqwest` 0.12 or hard-pin `ring`.
- **Protect canonical JSON serialization for replay:** All three `deny.toml` files ban `serde_json`'s `preserve_order` feature so recorder and replay JSON stays canonically key-sorted. Always pass `default-features = false` to `schemars` and `jsonschema`, and watch out for crates like `genai` or `figment` that turn `preserve_order` on.
- **Keep `unsafe` isolated at Runvil's existing boundaries:** `runvil-assistant` enforces `unsafe_code = "forbid"`, while `runvil-core` and `runvil-workshop` enforce `unsafe_code = "deny"`. Put Win32 Job Objects, ConPTY, `seccompiler`, `sqlite-vec` auto-extension registration, and `cap-std`/`mxc-sdk` code inside `runvil-core` (for example `crates-plugins/terminal` or a dedicated helper crate), keeping `runvil-assistant` pure safe Rust.
- **Prefer zero-new-crate wins first:** Before adding dependencies, use stdlib `std::fs::File::try_lock` (stabilized in Rust 1.89) in `host-daemon`, read `sysinfo::Process::start_time()` to guard `assistant.json` and `daemon.json` against PID reuse, promote already-transitive `process-wrap`, `zeroize`, `serde_path_to_error`, `unicode-width`, `unicode-segmentation`, and `owo-colors`, and deduplicate the Windows sharing-violation atomic-rename retry loop over `tempfile`.
- **Watch Tauri 2.11 plugin version skew:** Both desktop apps pin `tauri` 2.11, whereas the latest `tauri-plugin-clipboard-manager` (2.5.0), `tauri-plugin-global-shortcut` (2.4.1), and `tauri-plugin-autostart` (2.7.0) require `tauri` 2.12, and `tauri-plugin-window-state` (2.5.1) / `tauri-plugin-dialog` (2.9.0) require `tauri` 2.13. Calling the underlying Rust crates (`arboard`, `notify-rust`, `global-hotkey`, `auto-launch`, `keepawake`) directly avoids forced Tauri minor bumps and keeps webview IPC capabilities tight.
- **Keep Runvil's own code where it is already stronger:** Do not replace `host-providers`/`host-client` with generic LLM SDKs, do not replace `host-client/src/pacer.rs` with a generic rate limiter, do not replace `runvil-prompt` with a general template engine, do not replace hardened `mlua` Lua 5.5 + `bashkit` with redundant scripting engines, and do not copy Codex's `LocalSystem` `windows-sandbox-service`, vendored `bwrap`/`smoltcp`, or Starlark `execpolicy`.
- **Keep heavy optional crates target-gated and out of core:** Gate Linux-only (`seccompiler`, `landlock`), Windows-only (`cap-fs-ext`, `win32job`), and optional ML/embedding (`fastembed`, `candle-core`, `ort`) dependencies behind target tables or plugin crates so ordinary Windows debug builds stay fast.

## Quick Index by Single Owner (Plugin / Area)

For crates that belong to exactly one plugin or area, jump straight here; multi-repo crates are grouped at the bottom.

| Single Owner | Crates | Action |
| --- | --- | --- |
| `plugin-terminal` | `seccompiler`, `landlock`, `win32job` (`portable-pty`, `mxc-sdk`) | Adopt `seccompiler` (Linux), keep existing PTY/MXC; `landlock`/`win32job` optional |
| `plugin-web` | `hickory-resolver` (`readabilityrs`/`scraper`) | Adopt `hickory-resolver`; resolve MPL-2.0 `readabilityrs` |
| `plugin-rag` | `fastembed`, `candle-core`, `ort` | Keep local embedding ML optional |
| `host-client` | `backon`, `governor` | Adopt `backon` for retry/jitter loops and `governor` for fixed-rate throttling; keep `pacer.rs` |
| `host-daemon` | `std::fs::File::try_lock`, `sysinfo` | Replace mtime lockfile with `File::try_lock`; add `Process::start_time()` to `daemon.json` |
| `host-keys` / `agent-auth` | `zeroize` | Promote `zeroize` to direct |
| `runvil-markdown` | `serde-saphyr` | Replace stale `serde_yaml_ng` (`RUSTSEC-2024-0449`) |
| `runvil-workshop` (only) | `turso` | Keep exact pin `=0.7.2` (`default-features = false`); evaluate native SQL vectors first |
| `runvil-cloud-providers` | `jsonschema`, `schemars`, `backon`, `governor`, `reqwest` 0.13 | Keep `jsonschema` (`default-features = false`); adopt `backon`/`governor` for provider probing; check transitive `ring` |
| `runvil` (desktop suite installer) | `fs4`, `pulldown-cmark`, `etcetera`, `flate2`, `tar`, `tempfile` | Keep `fs4` 0.13.1; bump `pulldown-cmark` 0.12 to 0.13.6; optionally swap `dirs` for `etcetera` |
| `runvil-nexus` (multi-tenant server) | `sqlx`, `psl`, `ring`, `reqwest` 0.12, `etcetera`, `governor`, `moka`, `tracing-opentelemetry` | Audit `psl` (MPL-2.0 data) and `ring`/`reqwest` 0.12; adopt `governor`/`moka` as traffic grows |
| `runvil-look` | None (zero-dependency CSS/JS asset crate) | Keep zero dependencies |
| Future standalone TUI | `ratatui`, `crossterm`, `ratatui-textarea`, `tui-input`, `tui-markdown`, `tui-scrollview`, `ansi-to-tui`, `unicode-truncate`, `throbber-widgets-tui` | Adopt together when building the loopback WS TUI client |
| Shared across multiple repos | `frizbee`, `ignore`, `globset`, `notify`, `similar`, `diffy`, `gix`, `cap-std`, `process-wrap`, `moka`, `insta`, `proptest`, `sqlite-vec`, `text-splitter`, `calamine`, `pdf-extract`, `jsonrepair-rs`, `jsonschema`, `tiktoken-rs` | See domain sections below |

## Coverage Across All 7 Rust Repositories

When replacing a crate (such as `serde_yaml_ng` -> `serde-saphyr`), apply the same choice across every repo that carries it:

| Repository | `serde_yaml_ng` | `dirs` / `option-ext` | `colored` | `is-terminal` | `readabilityrs` / `scraper` | `cssparser` / `selectors` | `jsonschema` | `ring` | `psl` | `fs4` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `runvil-core` | yes | no | yes | yes | yes | yes | no | no | no | no |
| `runvil-assistant` | yes | yes | no | no | yes | yes | no | no | no | no |
| `runvil-workshop` | yes | yes | no | no | yes | yes | no | no | no | no |
| `runvil` | no | yes | no | no | no | yes (via `wry`) | no | no | no | yes (0.13.1) |
| `runvil-cloud-providers` | no | no | no | no | no | no | yes (0.60.2) | trans. (`quinn-proto`/`rustls-webpki`) | no | no |
| `runvil-look` | no | no | no | no | no | no | no | no | no | no |
| `runvil-nexus` | no | no (`etcetera` 0.8.0 trans.) | no | no | no | no | no | yes (0.17.14) | yes (2.1.284) | no |

---

## Good Crates: Search, Traversal, Globbing, Watching, and Indexing

### `frizbee`

**A zero-dependency, pure-Rust SIMD fuzzy matcher that cleanly replaces MPL-2.0 `nucleo-matcher` for file, command, and chat pickers.**

Verdict: **Adopt** (0.13.0, MIT, MSRV 1.89, edition 2024, not yet in `runvil-*`). `frizbee` delivers Smith-Waterman fuzzy ranking with typo tolerance, affine gap and word-boundary bonuses, multi-term query syntax, runtime AVX2/SSE/NEON CPU dispatch, and optional parallel matching across `runvil-assistant` (quick-open, `@` mentions, command palette, thread filter) and `runvil-workshop` (workspace and prompt pickers). It uses isolated unsafe SIMD intrinsics tested under Miri; enable the `safe_read` feature only if running AddressSanitizer (at a modest slowdown without AVX-512). Because it is pre-1.0 with frequent breaking minor releases, pin tightly to a minor version.

**Applies to:** `runvil-assistant` (adopt for quick-open, `@` mentions, command palette, thread filter), `runvil-workshop` (adopt for workspace and prompt pickers). Not needed by `runvil-core`, `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `ignore`

**The battle-tested ripgrep walker that gives Runvil accurate, parallel `.gitignore`-aware directory traversal.**

Verdict: **Adopt** (0.4.35, Unlicense OR MIT, MSRV 1.88, not yet in `runvil-*`). Built by BurntSushi, `ignore` accurately implements nested `.gitignore`, `.git/info/exclude`, global ignore files, `.ignore`, negation rules, anchoring, and parallel walking via `WalkParallel`, reusing almost entirely crates already in `runvil-core/Cargo.lock` (`walkdir` 2.x, `crossbeam-deque`, `memchr`, `regex-automata`, `same-file`, `winapi-util`). It directly powers host-side indexing and workspace browsing in `runvil-assistant` and `runvil-workshop` without shelling out to `git ls-files`. Keep `walkdir` on 2.5.x so Cargo does not compile two majors, and note that `plugin-std` runs over the virtual `Source` trait rather than raw OS paths, so use `GitignoreBuilder` there if you want ignore filtering inside VFS tools.

**Applies to:** `runvil-assistant`, `runvil-workshop` (adopt for host-side indexing and workspace browsing), `runvil-core` (optional `GitignoreBuilder` in `plugin-std`). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `globset`

**A fast compiled multi-glob matcher that evaluates dozens of path patterns in a single linear pass.**

Verdict: **Adopt** (0.4.22, Unlicense OR MIT, MSRV 1.88, not yet in `runvil-*`). `globset` handles `*`, `?`, `**`, character classes, brace alternations like `*.{rs,toml}`, cross-platform separators, and non-UTF-8 byte paths via `bstr`. It helps `runvil-assistant` and `runvil-workshop` filter search results and watcher exclusions, and can eventually replace duplicated hand-rolled globbers in `runvil-core/crates/runvil-vfs/src/glob.rs` and `plugin-std/src/matcher.rs` where full glob syntax is desired. Keep `validate_glob_pattern` in `runvil-vfs` if you still need its stricter backslash-free virtual-path grammar.

**Applies to:** `runvil-core` (optional replacement in `runvil-vfs`/`plugin-std`), `runvil-assistant`, `runvil-workshop` (search and watcher exclusions). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `walkdir`

**A tiny, rock-solid recursive directory walker already present across every Runvil lockfile.**

Verdict: **Keep existing 2.5.x** (2.5.0/2.5.1 in all lockfiles; latest 3.1.1, Unlicense OR MIT, MSRV 1.85). Use `walkdir` for simple recursive scans that do not need `.gitignore` rules. Version 3.0 is a TOCTOU-safe handle-relative rewrite with its own `Metadata` types, but stay on 2.5.x whenever `ignore` 0.4.35 is present so you avoid duplicate major versions and `Metadata` conversion wrappers.

**Applies to:** `runvil-core` (2.5.1), `runvil-assistant` (2.5.1), `runvil-workshop` (2.5.0), `runvil` (2.5.1), `runvil-cloud-providers` (2.5.0) - already present in lockfiles, keep on 2.5.x. Not present or needed in `runvil-look` or `runvil-nexus`.

### `notify` (with `notify-debouncer-full` / `notify-debouncer-mini`)

**The standard cross-platform OS filesystem watcher and event debouncer for live file trees, diffs, and caches.**

Verdict: **Adopt** (`notify` 9.0.1 CC0-1.0, `notify-debouncer-full` / `mini` 0.8.0 MIT OR Apache-2.0, MSRV 1.91, not yet in `runvil-*`). `notify` uses `ReadDirectoryChangesW` on Windows, `FSEvents` on macOS, `inotify` on Linux, and a polling fallback for network drives, avoiding fragile hand-rolled OS watcher code. Pair it with `notify-debouncer-full` in `runvil-assistant` and `runvil-workshop` when you need rename stitching and deleted-tree coalescing for live trees or search indexes, or `notify-debouncer-mini` for simple cache invalidation. Watch for the v9/0.8 API delivering `DebouncedEventBatch::Events` versus `DebouncedEventBatch::Rescan` on queue overflow, and map all emitted events back to virtual `/project/...` paths before exposing them to the UI.

**Applies to:** `runvil-assistant`, `runvil-workshop` (adopt for live file trees, diffs, and search-index invalidation). Not needed by `runvil-core`, `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `rusqlite` (bundled FTS5)

**Zero-new-dependency, ACID, BM25-ranked full-text search already compiled into `runvil-core` and `runvil-assistant`.**

Verdict: **Adopt / keep existing** (0.44.0, MIT; bundled SQLite 3.55.0 public domain, MSRV 1.89, already in `runvil-core` and `runvil-assistant`). Because `libsqlite3-sys` 0.41.0 enables `-DSQLITE_ENABLE_FTS5` automatically whenever `bundled` is turned on, you get incremental full-text search with `MATCH`, `bm25()`, `snippet()`, and `highlight()` for chats and docs at zero extra compile cost. Skip adding `rusqlite` to `runvil-workshop`, which intentionally stays on pure-Rust `turso` to avoid a second database engine and C compile there.

**Applies to:** `runvil-core`, `runvil-assistant` (already locked at 0.44.0). Skip in `runvil-workshop` (uses `turso`) and `runvil-nexus` (uses `sqlx` with Postgres). Not needed by `runvil`, `runvil-cloud-providers`, or `runvil-look`.

### `grep-searcher` + `grep-regex` (+ `grep-matcher`)

**The actual ripgrep line-search engine, worth adopting as soon as Runvil bumps its MSRV floor from 1.95 to 1.96.**

Verdict: **Defer until MSRV 1.96** (`grep-searcher` 0.1.18, `grep-regex` 0.1.15, `grep-matcher` 0.1.10, Unlicense OR MIT, not yet in `runvil-*`). These crates provide production ripgrep semantics including context-line coalescing, NUL-byte binary detection, UTF-16 BOM transcoding, and `search_slice` over VFS buffers. Do not pull them today unless raising `rust-version` to 1.96+ (or pinning older 2025 releases), and leave the `pcre2` feature disabled to stay pure Rust.

**Applies to:** `runvil-core` (`plugin-std` / VFS search), `runvil-assistant`, `runvil-workshop` (note: `runvil-core` and `runvil-assistant` have since moved to `rust-version = "1.100.1"`, so the MSRV blocker only remains if targeting an older floor). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `encoding_rs_io`

**A tiny streaming reader adapter that decodes UTF-16 and legacy encodings over already-locked `encoding_rs`.**

Verdict: **Adopt when reading non-UTF-8** (0.1.8, MIT OR Apache-2.0, not yet in `runvil-*`). Useful for streaming Windows UTF-16LE logs or docs into UTF-8 search buffers in `runvil-assistant` and `runvil-workshop` without waiting for `grep-searcher`.

**Applies to:** `runvil-core` (where `encoding_rs` is direct), `runvil-assistant`, `runvil-workshop` (for non-UTF-8 logs and docs). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `tantivy`

**A Lucene-class pure-Rust inverted search index reserved for when SQLite FTS5 outgrows desktop scale.**

Verdict: **Defer / consider** (0.27.0, MIT, MSRV 1.88, not yet in `runvil-*`). Offers faceted aggregations, fast columnar fields, fuzzy queries, and custom tokenizers in pure Rust, but carries 40+ required crates, pre-1.0 index format churn, and a `base64` 0.23 conflict against Runvil's `base64` 0.22. Wait until SQLite FTS5 actually hits a measured bottleneck.

**Applies to:** `runvil-assistant`, `runvil-workshop`, `runvil-core` (defer unless SQLite FTS5 or `turso` outgrows desktop scale). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus` (which uses Postgres via `sqlx`).

### `strsim`

**Zero-dependency edit-distance scoring already in `runvil-assistant` and `runvil-workshop` for tiny typo hints.**

Verdict: **Reuse if tiny** (0.11.1, MIT, MSRV 1.56, transitive in `runvil-assistant` and `runvil-workshop`). Good for "did you mean X?" across small lists like tool names or CLI flags, but do not use it for interactive file pickers where `frizbee`'s boundary weighting and highlight indices belong.

**Applies to:** `runvil-assistant` (0.11.1 trans.), `runvil-workshop` (0.11.1 trans.), `runvil-nexus` (0.11.1 trans.) - reuse where already locked for tiny typo hints. Not needed by `runvil-core`, `runvil`, `runvil-cloud-providers`, or `runvil-look`.

### `simsearch` / `rapidfuzz` / `dua-core` / `wildmatch` / `fst` / `glob`

**Small niche alternatives that are useful only for specific narrow jobs.**

`simsearch` (0.4.0, MIT, MSRV 1.85) wraps `strsim` for tiny static autocomplete catalogs, while `rapidfuzz` (0.5.0, MIT OR Apache-2.0) offers batch edit-distance scoring if `strsim` is ever too slow. `dua-core` (7.1.0, MIT, MSRV 1.88) is the maintained successor to `jwalk` for parallel walks without `.gitignore` rules (like disk-usage inventory). `wildmatch` (2.7.0, MIT) handles path-unaware `*`/`?` string masks for model or tool allowlists, `fst` (0.4.7, Unlicense OR MIT) builds compact immutable ordered maps over millions of static keys, and already-transitive `glob` (0.3.4, MIT OR Apache-2.0) handles legacy single-pattern cwd globs. In almost every case, `frizbee` + `ignore` + `globset` cover the job better.

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop` (niche fallbacks only; `wildmatch` could also apply to `runvil-cloud-providers` or `runvil-nexus` if simple wildcard allowlists are ever needed). Not needed by `runvil` or `runvil-look`.

---

## Good Crates: Git, Diffs, Patching, Worktrees, and Syntax/AST Parsing

### `similar`

**A zero-dependency, pure-Rust diff engine and unified diff generator covering Myers, Patience, Histogram, move detection, and 3-way merge.**

Verdict: **Adopt** (3.3.0, Apache-2.0, MSRV 1.85, edition 2024, not yet in `runvil-*`). `similar` 3.x works completely in memory on strings or byte slices (fitting `runvil-vfs` with zero disk access), handles CRLF and Git indent heuristics, formats clean unified diffs, highlights inline word/char changes, and provides structured 3-way line merging with diff3 markers. It directly improves `plugin-std` edit previews, `runvil-assistant` approval and transcript diffs, and `runvil-workshop` side-by-side diff UIs without spawning `git` or writing brittle Myers diff code.

**Applies to:** `runvil-core` (`plugin-std` edit previews), `runvil-assistant` (approval and transcript diffs), `runvil-workshop` (side-by-side diff UIs). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `diffy`

**A tiny, pure-Rust `no_std` crate for parsing, dry-run validating, applying, and 3-way merging unified and multi-file Git patches in memory.**

Verdict: **Adopt** (0.5.2, MIT OR Apache-2.0, MSRV 1.85, edition 2024, not yet in `runvil-*`). With just one mandatory dependency (`hashbrown`), `diffy` provides `patch_set::PatchSet` for streaming multi-file `git diff` output, fuzzy hunk offset recovery, non-UTF-8 byte APIs, optional pure-Rust binary patch support via `zlib-rs`, and diff3 merging. It is the single best enabler for a VFS-safe `std/patch` tool in `plugin-std` and safe dry-run previews in `runvil-assistant` and `runvil-workshop`. Always validate every `FileOperation` target path through `runvil-vfs`, and keep system `git apply` only for real checkout updates that need index stage/mode parity.

**Applies to:** `runvil-core` (`plugin-std` `std/patch`), `runvil-assistant`, `runvil-workshop` (dry-run previews). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `gix` and modular `gix-*` crates

**The pure-Rust Git implementation (MIT OR Apache-2.0) that matches Runvil's exact 1.95 MSRV floor with zero `libgit2` GPL risk.**

Verdict: **Adopt selectively** (`gix` 0.91.0, `gix-discover` 0.58.0, `gix-ignore` 0.25.0, `gix-config` 0.63.0, `gix-revision` 0.53.0, `gix-status` 0.38.0, `gix-worktree` 0.60.0, `gix-diff` 0.71.0, `gix-url` 0.41.0, `gix-quote` 0.10.2; all MIT OR Apache-2.0, MSRV 1.95 except `gix-url`/`gix-quote` at 1.88, not yet in `runvil-*`). Use narrow plumbing crates (`gix-discover`, `gix-ignore`, `gix-quote`, `gix-url`) for fast, hook-free repo detection, ignore rules, and ANSI-C path unquoting, and isolate `gix` (`default-features = false, features = ["sha1"]`) inside one host-side adapter crate for baseline tree snapshots (`last-turn` diffs), `status`, `merge_base`, and `is_ancestor` without spawning Windows subprocesses. Keep system `git` CLI for `git apply` (`gix-apply` is still incomplete), submodules, sparse index, and credential-backed remotes, and expect monthly breaking minor releases from `gix`.

**Applies to:** `runvil-core` (host-side Git adapter crate), `runvil-assistant`, `runvil-workshop` (repo detection, status, `last-turn` diffs). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `bstr`

**Byte-oriented string primitives already present in `runvil-core` and `runvil-workshop` for non-UTF-8 Git paths and diffs.**

Verdict: **Keep existing / adopt in `runvil-assistant` when adding Git** (1.13.0 transitive in `runvil-core` and `runvil-workshop`, latest 1.14.0, MIT OR Apache-2.0, MSRV 1.65). Prevents panics or lossy conversion when handling raw Git filenames and diff bytes. Disable default features if Unicode helpers are unneeded to drop `regex-automata`.

**Applies to:** `runvil-core` (1.14.0 trans.), `runvil-workshop` (1.13.0 trans.), `runvil-assistant` (adopt when adding Git/diff handling). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `brush-parser`

**A pure-Rust bash parser for inspecting shell commands in approval policies without pulling in C `tree-sitter` toolchains.**

Verdict: **Consider** (0.5.0, MIT, MSRV 1.88, not yet in `runvil-*`). Compiles cleanly on Windows without a C compiler and optionally reuses `winnow` (already in all three lockfiles). Great for parsing pipelines, redirects, and destructive subcommands before prompting the user; note it covers POSIX/bash only, not PowerShell.

**Applies to:** `runvil-core` (`plugin-terminal` / `plugin-bashkit` command inspection), `runvil-assistant`, `runvil-workshop` (approval policies). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `gix-imara-diff`

**The maintained gitoxide fork of `imara-diff` to keep in reserve if pathological diffs ever slow down `similar`.**

Verdict: **Consider on measured need** (0.3.4, Apache-2.0, MSRV 1.88, not yet in `runvil-*`). Better worst-case bounds on adversarial inputs than `similar`, though narrower in API (no word diffs, move detection, or 3-way merge). Automatically pulled if `gix-diff`'s `blob` feature is enabled.

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop` (reserve fallback for `similar`). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `tree-sitter` (+ `tree-sitter-highlight` and MIT grammars)

**Incremental multi-language AST parsing and highlighting, best deferred and isolated because of C grammar compilation.**

Verdict: **Consider / defer** (0.27.3, MIT, MSRV 1.90, not yet in `runvil-*`). Verified MIT grammars include `tree-sitter-rust`, `tree-sitter-bash`, `tree-sitter-powershell`, `tree-sitter-python`, `tree-sitter-typescript`, `tree-sitter-json`, `tree-sitter-toml-ng`, `tree-sitter-yaml`, `tree-sitter-md`, `tree-sitter-c`, `tree-sitter-cpp`, and `tree-sitter-lua`. Useful later for AST-aware context trimming, PowerShell approval parsing, or a native TUI highlighter, but keep it out of core crates so they stay pure Rust and `unsafe_code = "deny"`.

**Applies to:** `runvil-assistant`, `runvil-workshop`, `runvil-core` (isolated plugin only, not core engine crates). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `arborium` / `ast-grep-core` / `rowan` / `dissimilar` / `unidiff` / `syntect` + `two-face`

**Specialized syntax, AST, and diff helpers to adopt only when a concrete feature calls for them.**

`arborium` (2.18.2, MIT OR Apache-2.0) bundles ~70 permissive tree-sitter grammars for one-crate highlighting (disable unused languages and audit `LICENSES.md`). `ast-grep-core` (0.51.4, MIT, MSRV 1.90) enables structural code search/codemods once you commit to `tree-sitter` 0.27. `rowan` (0.17.0, MIT OR Apache-2.0) helps only if building a custom lossless CST editor for prompts or configs. `dissimilar` (1.0.11, Apache-2.0) and `unidiff` (0.4.1, MIT) are redundant once `similar` and `diffy` are in place. `syntect` (5.3.0, MIT) paired with `two-face` (0.5.3+bat-0.27.0, MIT OR Apache-2.0) works for TUI code highlighting only if you keep it optional behind a feature flag and select `syntect-fancy` (avoiding C `onig`) while watching the `bincode` advisory noted below.

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop` (situational only; e.g. future TUI highlighting or AST tools). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

---

## Good Crates: PTY, Process-Tree Containment, Capability FS, and OS Sandboxing

### `cap-std` + Windows-only `cap-fs-ext`

**Handle-relative capability filesystem APIs that eliminate check-then-use `fs::canonicalize` TOCTOU symlink races.**

Verdict: **Adopt** (`cap-std` 4.0.3 and `cap-fs-ext` 4.0.3, Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT, not yet in `runvil-*`). Today `runvil-vfs`, `workshop-workspace`, and `plugin-terminal/src/workspace.rs` all validate confinement with check-then-use canonicalization and prefix checks. `cap-std::fs::Dir` resolves every open relative to the held directory handle (safe even inside `unsafe_code = "forbid"` crates like `runvil-assistant`), and `cap-fs-ext` adds stable by-handle Windows volume/file-index identity without nightly Rust, reusing `rustix` 1.x and `windows-sys` 0.60/0.61 already locked in your repos. Gate `cap-fs-ext` to Windows and add targeted tests for junctions, ADS, and UNC aliases.

**Applies to:** `runvil-core` (`runvil-vfs`, `plugin-terminal`), `runvil-assistant` (safe under `unsafe_code = "forbid"`), `runvil-workshop` (`workshop-workspace`), and optionally `runvil` (`suite-engine` if extracting archives into user-chosen install paths). Not needed by `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `process-wrap`

**Already-locked cross-platform subprocess wrapper that gives Windows kill-on-close Job Objects and Unix process groups with a safe API.**

Verdict: **Adopt directly** (11.1.0, Apache-2.0 OR MIT, MSRV 1.88, already transitive in all three repos via `rmcp`). Promoting `process-wrap` to a direct dependency in `plugin-terminal`, `runvil-core`, `runvil-assistant`, and `runvil-workshop` replaces hand-rolled `libc::kill(-pid, ...)` calls on Unix and prevents orphaned grandchild processes on Windows when cancelling or timing out non-PTY tools, all usable even under `unsafe_code = "forbid"` and with zero `LocalSystem` services. Note it wraps `std`/`tokio` `Command` rather than `portable-pty`'s `CommandBuilder`.

**Applies to:** `runvil-core` (11.1.0 trans., promote in `plugin-terminal` and host), `runvil-assistant` (11.1.0 trans., promote), `runvil-workshop` (11.1.0 trans., promote). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `seccompiler`

**Structured, kernel-table-verified Linux seccomp BPF compilation replacing hand-encoded raw bytecode in `plugin-terminal`.**

Verdict: **Adopt (Linux target only)** (0.5.0, Apache-2.0 OR BSD-3-Clause, not yet in `runvil-*`). Originating from Firecracker/`rust-vmm`, `seccompiler` replaces the fragile ~60-line raw BPF opcode array in `plugin-terminal/src/linux.rs` with readable Rust rules generated from Linux 6.12 syscall tables and adds `riscv64` support out of the box. Disable the default `json` feature since `plugin-terminal` constructs filters in Rust.

**Applies to:** `runvil-core` (`crates-plugins/terminal`, Linux target only). Reused indirectly by `runvil-assistant` and `runvil-workshop` via `plugin-terminal`. Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `portable-pty` & `mxc-sdk`

**Your existing MIT-licensed terminal and Windows native-container foundation in `plugin-terminal`.**

Verdict: **Keep existing** (`portable-pty` 0.9.0 MIT; `mxc-sdk` 1.3.0 MIT; both direct in `runvil-core/crates-plugins/terminal`). `portable-pty` remains the cleanest cross-platform PTY choice without dragging in `conpty` 0.7.0's older `windows` 0.54 line, though its blocking API requires `spawn_blocking` and the `\x1b[1;1R` ConPTY startup quirk. `mxc-sdk` delivers real Windows 11 24H2+ native PSEC containment (filesystem allow/deny, WFP network block, kill-on-close Job Objects) with zero admin prompts or `LocalSystem` services, failing closed cleanly on older Windows builds.

**Applies to:** `runvil-core` (`crates-plugins/terminal`, direct). Used transitively by `runvil-assistant` and `runvil-workshop` via `plugin-terminal`. Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `dunce`

**Zero-dependency Windows extended-length path (`\\?\`) simplifier already locked in every repo.**

Verdict: **Keep existing** (1.0.5, CC0-1.0 OR MIT-0 OR Apache-2.0, direct in `runvil-workshop` and `plugin-terminal`). Never treat it as a security boundary on its own.

**Applies to:** `runvil-core` (1.0.5, direct in `plugin-terminal`), `runvil-assistant` (1.0.5 trans.), `runvil-workshop` (1.0.5 direct), `runvil` (1.0.5 trans.). Not present or needed in `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `landlock`

**Optional Linux-only defense-in-depth layered inside Bubblewrap (or clearly labeled fallback when user namespaces are blocked).**

Verdict: **Consider (Linux target only)** (0.4.8, MIT OR Apache-2.0, MSRV 1.77, not yet in `runvil-*`). Wraps Linux 5.13+ Landlock syscalls safely for extra scoping like abstract Unix sockets on Linux 6.12+. Landlock alone cannot mask non-existent protected subpaths (`.git`, `.agents`, `.codex`, `.aws`) inside writable roots as tightly as mount namespaces, so pair it with Bubblewrap rather than replacing it silently.

**Applies to:** `runvil-core` (`crates-plugins/terminal`, Linux target only). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `win32job` / `rustix` / `same-file` / `which` / `camino` / `windows-sys` / `nix`

**Targeted OS helpers that fit existing lockfile generations.**

`win32job` (2.1.0, MIT OR Apache-2.0) wraps Windows Job Objects using `windows` 0.62 (already locked) when you need memory/process-count caps or want to attach an existing PTY PID without `mxc-sdk`. `rustix` (1.1.7, Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT, MSRV 1.65, already transitive) should be preferred over `nix` (0.32.0, MIT) for new Unix syscall code in `plugin-terminal`. `same-file` (1.0.6, Unlicense OR MIT, already transitive) works for quick path-identity overlap checks before migrating to `cap-fs-ext`. `which` (8.0.7, MIT, already transitive) helps find user tools cleanly, though never for untrusted PATH resolution inside `terminal-sandbox`. `camino` (1.2.6, MIT OR Apache-2.0, already transitive) pairs with `cap-std/fs_utf8` and `mxc-sdk` UTF-8 boundaries. Stick to already-locked `windows-sys` (0.61/0.101, MIT OR Apache-2.0) inside `runvil-core` when a safe wrapper does not cover a Win32 primitive.

**Applies to:** `runvil-core` (primary user of `plugin-terminal` OS helpers), `runvil-assistant`, `runvil-workshop`, and `runvil` (`same-file` 1.0.6 is already transitive in `runvil`). Not needed by `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

---

## Good Crates: Daemon Lifecycle, Local IPC, Storage, Config, and Codegen

### `sysinfo`

**Already-locked process lookup crate needed to close PID-reuse false positives in `assistant.json` and `daemon.json`.**

Verdict: **Keep and upgrade** (0.37.2 locked in all three repos; latest 0.40.5, MIT, MSRV 1.95). `runvil-assistant/crates/runvil-assistant/src/instance.rs` records only `port`, `pid`, `origin`, and `token`, and `host-daemon` checks existence without `Process::start_time()`. Record `process_start_time: u64` alongside `pid` before trusting, focusing, stopping, or removing discovery files. Keep `default-features = false, features = ["system"]`.

**Applies to:** `runvil-core` (already upgraded to 0.40.5), `runvil-assistant` (0.37.2, upgrade to 0.40.5), `runvil-workshop` (0.37.2, upgrade to 0.40.5). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `interprocess`

**Unified cross-platform local IPC over Unix domain sockets and Windows named pipes if moving CLI control off loopback TCP.**

Verdict: **Consider** (2.4.11, 0BSD OR Apache-2.0, MSRV 1.75, not yet in `runvil-*`). Provides a clean async `tokio` `local_socket` layer replacing custom `cfg(unix)`/`cfg(windows)` framing, avoiding port allocation noise and firewall prompts for CLI-to-daemon control. Today `host-daemon` and `assistant-server` speak loopback HTTP/WS cleanly, so adopt only if moving CLI control to local sockets; note `0BSD` is already allowed in all three `deny.toml` files.

**Applies to:** `runvil-core` (`host-daemon`), `runvil-assistant` (`assistant-server`), `runvil-workshop` (only if moving CLI control off loopback TCP). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `redb`

**A clean, pure-Rust embedded ACID key-value store if you ever need a local KV database without SQL.**

Verdict: **Consider** (5.0.1, MIT OR Apache-2.0, MSRV 1.90, not yet in `runvil-*`). Copy-on-write B+trees, single-file storage, zero C toolchain, cross-platform Windows support. Do not migrate existing `rusqlite` journals or `turso` workspaces; adopt `redb` only for a new non-SQL cache or index. (`fjall` 3.1.13, MIT OR Apache-2.0, is a write-heavy LSM alternative, though less mature than `redb`.)

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop` (only for a new non-SQL local KV cache). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus` (uses Postgres via `sqlx`).

### `turso`

**The async pure-Rust SQLite rewrite already powering `runvil-workshop`, including native SQL vector search.**

Verdict: **Keep exact pin** (`=0.7.2` in `runvil-workshop`, `default-features = false`; latest stable 0.8.4, MIT). Keeping default features off avoids pulling `mimalloc` as a global allocator and avoids `fts` pulling in Tantivy. Because `turso` 0.7+ already ships native exact SQL vector types (`vector32`, `vector64`, `vector8`, `vector1bit`) and cosine/L2/dot distance functions, test it in `runvil-workshop` before adding a second vector engine there. Do not replace `rusqlite` in `runvil-core`/`runvil-assistant` while `turso` remains pre-1.0.

**Applies to:** `runvil-workshop` (already locked at `=0.7.2`, keep exact pin). Not needed by `runvil-core`, `runvil-assistant` (both use `rusqlite`), `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus` (uses `sqlx` Postgres).

### `tempfile`

**Battle-tested temp file and atomic rename primitive already direct in all three workspaces.**

Verdict: **Keep existing** (3.27.0, MIT OR Apache-2.0, MSRV 1.63). Deduplicate the Windows sharing-violation retry loop (20/40/80/160 ms on errors 5, 32, 33) currently copied across `runvil-assistant/crates/runvil-assistant/src/instance.rs` and `assistant-server/src/drafts.rs` instead of adding `atomic-write-file` or `atomicwrites`.

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop`, `runvil`, `runvil-nexus` (all already depend on `tempfile` 3.x). Not needed by `runvil-cloud-providers` or `runvil-look`.

### `serde_path_to_error` + `serde_ignored`

**Zero-bloat config diagnostics pairing exact decode error paths with non-fatal unknown-key warnings.**

Verdict: **Promote `serde_path_to_error` / adopt `serde_ignored`** (`serde_path_to_error` 0.1.20 already transitive in all three repos; `serde_ignored` 0.1.14 not yet in `runvil-*`; both MIT OR Apache-2.0, MSRV 1.61). Keep `#[serde(deny_unknown_fields)]` strictly on wire protocol types (`assistant-protocol`, IPC messages) and use `serde_ignored` on user-editable TOML/JSON configs so forward-compatibility emits warnings instead of crashing older binaries. Keep `toml` (1.2.3), `toml_edit`, and `serde_spanned` (1.1.3) for byte-span errors.

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop`, `runvil-nexus` (`serde_path_to_error` 0.1.20 already transitive in all four; promote for config/API errors and adopt `serde_ignored` for user-editable TOML/JSON). `runvil-cloud-providers` (optional for sheet decoding) and `runvil` (optional for installer config). Not needed by `runvil-look`.

### `etcetera`

**MPL-free standard OS directory helper replacing `dirs` / `dirs-sys` if you tighten `deny.toml` against MPL-2.0.**

Verdict: **Adopt if dropping `dirs`** (0.11.0, MIT OR Apache-2.0, MSRV 1.87, not yet in `runvil-*`). Unlike `dirs` (which pulls MPL-2.0 `option-ext` via `dirs-sys`), `etcetera` has zero MPL-2.0 dependencies and supports XDG, Apple, and Windows Known Folders (`windows-sys` 0.61).

**Applies to:** `runvil-assistant`, `runvil-workshop`, `runvil` (adopt when dropping `dirs` / `option-ext`), `runvil-nexus` (already transitive at 0.8.0). Not needed by `runvil-core`, `runvil-cloud-providers`, or `runvil-look`.

### `schemars` + `ts-rs`

**Your existing JSON Schema and TypeScript wire-contract generators across Runvil.**

Verdict: **Keep existing** (`schemars` 1.2.3 MIT in `runvil-core` with `default-features = false` to avoid `preserve_order`; `ts-rs` 12.0.1 MIT dev-dep in `assistant-protocol`). Unify duplicate `schemars` 0.8/0.9 copies in `runvil-workshop` as `tauri-build`/`serde_with` update. (`ts-rs` tracking issues filed for `runvil-workshop#88` and `runvil-nexus#1`.)

**Applies to:** `runvil-core` (`schemars` 1.2.3, `default-features = false`), `runvil-cloud-providers` (`schemars` 1.2.3 direct - switch to `default-features = false` to match `runvil-core`), `runvil-workshop` (`schemars` 0.8/0.9/1.2 trans.; `ts-rs` planned), `runvil-assistant` (`ts-rs` 12.0.1 direct dev-dep), `runvil-nexus` (`schemars` 0.9/1.2 trans.; `ts-rs` planned). Not needed by `runvil` or `runvil-look`.

### `thiserror` + `anyhow` + `annotate-snippets`

**Your existing error stack paired with lightweight rustc-style CLI source-span rendering.**

Verdict: **Keep `thiserror` 2.x / `anyhow` 1.x; adopt `annotate-snippets` for CLI spans** (`thiserror` 2.0.31, `anyhow` 1.0.106, `annotate-snippets` 0.12.18, all MIT OR Apache-2.0). `annotate-snippets` is maintained under `rust-lang`, uses `anstyle` and `unicode-width`, and formats underlined snippets for prompt/config checks (`runvil_check`) without adopting a heavy error-report framework. (`miette` 7.6.0 Apache-2.0 is already transitive in `runvil-workshop` via `turso_core`.)

**Applies to:** `thiserror` 2.x in `runvil-core`, `runvil-assistant`, `runvil-workshop`, `runvil`, `runvil-cloud-providers`, `runvil-nexus`; `anyhow` 1.x in `runvil-core`, `runvil-assistant`, `runvil-workshop`, `runvil`, `runvil-nexus`; `annotate-snippets` in `runvil-core` (for `runvil_check` and CLI spans). Not needed by `runvil-look`.

### `fs4` / `fd-lock` / `fs-err` / `confique` / `figment` / `config`

**Optional narrow utilities when stdlib or existing deps fall short.**

`fs4` (1.1.1, MIT OR Apache-2.0) and `fd-lock` (4.0.4) add async or RAII lock wrappers if `std::fs::File::try_lock` ever feels repetitive; `fs-err` (3.3.3, MIT OR Apache-2.0) attaches path context to `std::fs` errors with almost zero deps. `confique` (0.5.0, MIT OR Apache-2.0) handles layered config plus documented TOML template generation. `figment` (0.11.0) works only if you keep its `preserve_order` feature off.

**Applies to:** `runvil` (already uses `fs4` 0.13.1 directly for cross-platform free disk space reporting without `unsafe`), `runvil-core`, `runvil-assistant`, `runvil-workshop` (optional `fs-err`/`confique` if needed), `runvil-nexus` (optional `confique`/`figment` with `preserve_order` off). Not needed by `runvil-cloud-providers` or `runvil-look`.

---

## Good Crates: TUI Client, Markdown, Unicode, Desktop OS Polish, and CLI

### `ratatui` + `crossterm` + `ratatui-textarea` + `tui-scrollview`

**The cohesive, MIT-licensed Rust stack for a standalone TUI client talking to `rv-assistant` over loopback WebSocket.**

Verdict: **Adopt when building a TUI** (`ratatui` 0.30.2 MIT, `crossterm` 0.29.0 MIT, `ratatui-textarea` 0.9.5 MIT, `tui-scrollview` 0.6.8 MIT OR Apache-2.0, not yet in `runvil-*`). Reuses already-locked `tokio-tungstenite` 0.29. `ratatui-textarea` is the maintained Ratatui org fork replacing stale `tui-textarea` for multi-line prompt composition, while `tui-input` (0.15.6, MIT) handles single-line search/rename fields. Keep a single `crossterm` 0.29 line aligned with `ratatui` 0.30 to avoid duplicate event queues and broken raw-mode teardown. Add `ansi-to-tui` (9.0.0, MIT) only if rendering ANSI-colored tool output, and `throbber-widgets-tui` (0.11.1, Zlib) for a lightweight spinner.

**Applies to:** Future standalone TUI client talking to `runvil-assistant` (not any of the other 6 repos today).

### `tui-markdown`

**Renders streaming assistant Markdown directly into Ratatui `Text` widgets.**

Verdict: **Adopt with TUI (`default-features = false`)** (0.3.15, MIT OR Apache-2.0, MSRV 1.88, not yet in `runvil-*`). Disabling default features skips `syntect` bloat and C `onig` builds; pair with upgrading `pulldown-cmark` from 0.12.2 to 0.13.6 so the whole workspace shares one parser version.

**Applies to:** Future standalone TUI client talking to `runvil-assistant` (not needed by `runvil-core`, `runvil-workshop`, `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`).

### `pulldown-cmark`

**The fast, pure-Rust CommonMark + GFM pull parser already shared by `runvil-core` and `runvil-workshop`.**

Verdict: **Keep existing (0.13.6)** (MIT, MSRV 1.71.1, `default-features = false`). (`comrak` 1.5.0, BSD-2-Clause, is worth considering only if you need mutable round-trip GFM AST rewriting.)

**Applies to:** `runvil-core` (0.13.6 direct), `runvil-workshop` (0.13 direct, plus 0.12.2 trans.), `runvil` (0.12.2 direct in `build-xtask` doctest scan - bump to 0.13.6 to align). Not needed by `runvil-assistant`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `serde-saphyr` (with `yaml_serde` / `noyalib` alternatives)

**2027-01-02 implementation update:** [Core PR 229](https://github.com/cppalliance/runvil-core/pull/229) replaces `serde_yaml_ng` with `serde-saphyr` 3.2.0 in Markdown, prompts, help pages and eight Plugin builds. Core's updated lockfile drops `unsafe-libyaml`. The feature baseline enables only `deserialize` for `serde-saphyr`. Frontmatter and Plugin tests, Clippy, formatting, cargo-deny and feature-check passed locally. Assistant and Workshop still lock the old decoder through their pinned Core revision. The dependency table and verdict below describe the original survey.

**Pure-Rust, actively maintained YAML replacement for stale `serde_yaml_ng` (`RUSTSEC-2024-0449`).**

Verdict: **Adopt to replace `serde_yaml_ng`** (`serde-saphyr` 3.2.0, MIT OR Apache-2.0, MSRV 1.89, not yet in `runvil-*`). All three workspaces lock `serde_yaml_ng` 0.10.0, which pulls unmaintained `unsafe-libyaml`. `serde-saphyr` uses pure-Rust `granit-parser` with panic-free parsing and clear errors, ideal for typed `SKILL.md` / frontmatter structs. If `runvil-markdown` needs a drop-in generic `Value` DOM instead, use `yaml_serde` (0.10.7, MIT OR Apache-2.0; audit `libyaml-rs` unsafe posture first) or `#![forbid(unsafe_code)]` `noyalib` (0.0.65, MIT OR Apache-2.0, still pre-0.1).

**Applies to:** `runvil-core` (direct in `runvil-markdown`), `runvil-assistant` (via `runvil-core`), `runvil-workshop` (via `runvil-core`). Not present or needed in `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `unicode-width`, `unicode-segmentation`, and `unicode-truncate`

**Grapheme-safe, CJK-accurate display-width math for terminal and CLI layouts.**

Verdict: **Promote existing / adopt `unicode-truncate`** (`unicode-width` 0.2.3 and `unicode-segmentation` 1.14.0 already transitive; `unicode-truncate` 3.0.0 not yet in `runvil-*`; all MIT OR Apache-2.0). Prevents splitting emoji or misaligning wide characters in thread titles, tables, and status bars. (`textwrap` 0.16.4 MIT helps word wrapping with `default-features = false` to skip `icu_segmenter`, and `unicode-security` 0.1.4 / `unicode-bidi` 0.3.18 cover UAX #39 confusable detection and RTL reordering.)

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop` (CLI/TUI layout), and `runvil` (`unicode-segmentation` 1.14.0 already transitive). Not needed by `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `keepawake`, `notify-rust`, `arboard`, `global-hotkey`, and `auto-launch`

**Lean Rust-side desktop polish crates that avoid forcing Tauri 2.12/2.13 upgrades.**

Verdict: **Adopt directly as features ship** (`keepawake` 0.6.1 MIT, `notify-rust` 4.19.1 MIT OR Apache-2.0, `arboard` 3.7.0 MIT OR Apache-2.0, `global-hotkey` 0.11.0 Apache-2.0 OR MIT, `auto-launch` 0.6.1 MIT; none yet in `runvil-*`). Calling these from Rust inside `rv-assistant` keeps webview IPC capabilities tight while delivering sleep inhibition while `active_turns > 0` (`keepawake`), background completion alerts (`notify-rust`), TUI/native clipboard (`arboard`), global summon hotkey (`global-hotkey`), and login startup paired with `--background` (`auto-launch`). On Windows Modern Standby battery, `ES_SYSTEM_REQUIRED` handles idle sleep reliably though OS policy can ignore `ES_AWAYMODE_REQUIRED`.

**Applies to:** `runvil-assistant` (primary target), `runvil-workshop` (optional desktop polish). Not needed by `runvil-core`, `runvil` (installer only), `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `clap` + `clap_complete` + `anstream` + `owo-colors`

**Standard permissive CLI ergonomics, PowerShell/shell completions, and ANSI-safe colors.**

Verdict: **Promote when CLI grows** (`clap` 4.6.10, `clap_complete` 4.6.12, `anstream` 1.0.1, all MIT OR Apache-2.0; `owo-colors` 4.4.2 MIT, already transitive at 3.5.0 in `runvil-workshop`). `owo-colors` replaces MPL-2.0 `colored`, and `anstream::adapter::strip_str` replaces stale `strip-ansi-escapes` while reusing `anstyle` already in your lockfiles. Use stdlib `std::io::IsTerminal` instead of `is-terminal`. (`indicatif` 0.18.6, `comfy-table` 8.0.1, `cliclack` 0.5.8, and `rustyline` 19.0.0 are all solid MIT options if you later build batch CLI tools or a scrollback REPL.)

**Applies to:** `runvil-core` (`clap` direct; replace `colored` and `is-terminal`), `runvil-assistant`, `runvil-workshop` (`owo-colors` 3.5.0 trans.). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

---

## Good Crates: Model APIs, Tokenizers, Prompt Templating, and Structured Output

### `tiktoken-rs`

**Zero-I/O, pure-Rust OpenAI BPE tokenizer that upgrades `runvil-context`'s rough character-ratio estimate.**

Verdict: **Adopt** (0.12.2, MIT, MSRV 1.85, edition 2024, not yet in `runvil-*`). Zero HTTP/TLS deps, matches Runvil's `base64` 0.22 line, covers `o200k_base`, `o200k_harmony`, `cl100k_base`, `p50k_base`, and `r50k_base`, and includes `count_ordinary_up_to` budget checks plus `try_encode_unstable` for streaming prefixes. Keep the existing heuristic fallback for non-OpenAI families (Anthropic, Gemini) where exact public tokenizers differ. (`bpe` 0.2.3 + `bpe-openai` 0.3.3 MIT are fast chunking alternatives if you only need `cl100k`/`o200k`; `kitoken` 0.11.1 BSD-2-Clause handles SentencePiece/Mistral Tekken with lower adoption.)

**Applies to:** `runvil-core` (`runvil-context`), and transitively `runvil-assistant` and `runvil-workshop`; `runvil-nexus` (optional for `nexus-inference` usage/budget accounting). Not needed by `runvil`, `runvil-cloud-providers`, or `runvil-look`.

### `tokenizers`

**Hugging Face's flagship tokenizer crate - version 1.0.1 drops C/C++ `onig` and `esaxx-rs` completely for pure-Rust SIMD.**

Verdict: **Keep existing (1.0.1 in `plugin-rag`)** (Apache-2.0, edition 2024). Note `toktrie_hf_tokenizers` 1.11.0 still pins `^0.23.2` and `xgrammar-rs` 0.2.8 pins `^0.22`, so keep those separate until they adopt 1.x.

**Applies to:** `runvil-core` (`plugin-rag`, already at 1.0.1). Not needed by `runvil-assistant`, `runvil-workshop`, `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `minijinja` (+ optional `minijinja-contrib`)

**Zero-dependency, pure-Rust Jinja2 renderer for Hugging Face `chat_template` strings alongside (never replacing) `runvil-prompt`.**

Verdict: **Adopt where Jinja2 is needed** (3.1.0, Apache-2.0, MSRV 1.70, not yet in `runvil-*`). Keep `runvil-prompt` strictly for Runvil's own Markdown prompt files and `{{...}}` placeholders; use `minijinja` only when rendering external Jinja2 / Hugging Face chat templates in local inference or companion apps. Add `minijinja-contrib` (`pycompat`) only if a template invokes Python string/list methods. (`tera` 2.5.0 MIT is an MIT-only runner-up with slight Jinja2 divergences; `askama` 0.16.1 is compile-time only.)

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop` (only where Hugging Face Jinja2 `chat_template` rendering is needed), `runvil-nexus` (optional for server-side email/HTML templates if outgrowing plain builders). Not needed by `runvil`, `runvil-cloud-providers`, or `runvil-look`.

### `jsonschema`

**Pure-Rust Draft 4 through 2020-12 JSON Schema validator for tool schemas and structured model outputs.**

Verdict: **Adopt with `default-features = false`** (0.68.0, MIT, MSRV 1.85, edition 2024, not yet in `runvil-*`). Validates dynamic MCP/tool `output_schema` payloads and structured model responses beyond `runvil-prompt`'s custom subset, with an optional `json-text` mode for zero-DOM validation. Critical trap: **always set `default-features = false`** because defaults pull `resolve-http`, blocking `reqwest`, and `rustls` (and optional `tls-ring` exists).

**Applies to:** `runvil-cloud-providers` (already direct at 0.60.2 with `default-features = false`), `runvil-core` (adopt for dynamic MCP/tool `output_schema` and structured outputs), `runvil-assistant`, `runvil-workshop` (via `runvil-core` or direct), `runvil-nexus` (optional for API/config validation). Not needed by `runvil` or `runvil-look`.

### `jsonrepair-rs` (+ `partial-json-fixer`)

**Zero-dependency, pure-Rust JSON repair strictly as an explicit, logged fallback for malformed untrusted LLM output.**

Verdict: **Adopt (explicit fallback only)** (`jsonrepair-rs` 0.2.10, MIT, MSRV 1.70, zero default deps; `partial-json-fixer` 0.5.5, MIT, zero deps; neither yet in `runvil-*`). `jsonrepair-rs` fixes quotes, unquoted keys, missing/trailing commas, comments, Markdown fences, truncated JSON, and Python/JS literals (`True`/`None`/`undefined`), plus strict mode and position errors. Always keep strict `serde_json::from_str` as the primary path, never silently repair wire/journal/replay records, always re-validate repaired JSON with `serde_json`/`jsonschema`, and log a tracing event when repair fires. Use `partial-json-fixer` strictly for non-authoritative streaming UI previews of incomplete JSON arguments.

**Applies to:** `runvil-core` (explicit fallback on malformed LLM output), `runvil-assistant`, `runvil-workshop` (`partial-json-fixer` for streaming UI previews). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `llguidance` / `xgrammar-rs` / `mistralrs`

**Optional local-inference crates to keep on the bench unless Runvil runs in-process model sampling.**

`llguidance` (1.11.0, MIT, MSRV 1.87, pure Rust) and `xgrammar-rs` (0.2.8, Apache-2.0, MSRV 1.85, pure-Rust Windows-friendly port with 0 dependents) matter only when the host controls token logits during sampling; hosted APIs already enforce JSON Schema server-side. `mistralrs` (0.8.1, MIT, MSRV 1.88) enables in-process local weights at the cost of a huge compile footprint and competing agent stack; keep it out of `runvil-core`.

**Applies to:** Future optional local-inference plugin only (keep out of `runvil-core`, `runvil-assistant`, `runvil-workshop`, `runvil`, `runvil-cloud-providers`, `runvil-look`, and `runvil-nexus`).

---

## Good Crates: Network Protocols, Streaming, Resilience, TLS, and DNS

### `backon`

**Clean, idiomatic exponential backoff and jitter builder that removes duplicated retry loops in `host-client` and `plugin-web`.**

Verdict: **Adopt** (1.7.1, Apache-2.0, MSRV 1.85, edition 2024, not yet in `runvil-*`). Replaces duplicated sleep/jitter boilerplate in `runvil-core/crates-host/host-client/src/retry.rs` and `plugin-web/src/host_client/retry.rs` while preserving Runvil's custom `Retry-After`, Go-duration, and JSON error-body delay parsing via `.adjust(...)` and `.when(...)`. (`tokio-retry` 0.3.2 MIT is revived and tiny, though lacks `.adjust(...)`.)

**Applies to:** `runvil-core` (`host-client` and `plugin-web`), `runvil-cloud-providers` (adopt for provider HTTP fetch/probe retries), `runvil-nexus` (adopt for `nexus-inference` / `nexus-mail` / OIDC retries). Reused indirectly by `runvil-assistant` and `runvil-workshop` via `runvil-core`. Not needed by `runvil` or `runvil-look`.

### `governor`

**Lock-free GCRA fixed-rate limiter for per-host and per-client request throttling.**

Verdict: **Adopt** (0.10.4, MIT, not yet in `runvil-*`). Use for simple fixed-rate limits (per-host fetch/search throttling in `plugin-web`, per-client WS/API limits in `runvil-assistant`/`runvil-workshop`). Do **not** replace `host-client/src/pacer.rs`, which handles adaptive LLM token budgets, KV-cache probes, and AIMD header feedback. (`tower_governor` 0.8.0 is only needed if exposing APIs to untrusted LAN clients.)

**Applies to:** `runvil-core` (`plugin-web`), `runvil-assistant`, `runvil-workshop` (per-client WS/API limits), `runvil-cloud-providers` (per-provider fetch rate limits), `runvil-nexus` (multi-tenant API/OAuth rate limiting, with `tower_governor` if desired). Not needed by `runvil` or `runvil-look`.

### `hickory-resolver`

**Pure-Rust async DNS stub resolver replacing blocking-pool `tokio::net::lookup_host` in `plugin-web`.**

Verdict: **Adopt** (0.26.4, MIT OR Apache-2.0, MSRV 1.88, not yet in `runvil-*`). Gives deterministic async resolution without tying up Tokio blocking threads, explicit TTL/no-cache control for DNS-rebinding defense, CNAME inspection, and custom nameserver policies. Reads Windows system DNS cleanly. Never enable `*-ring` features; use `*-aws-lc-rs` if enabling DoH/DoT/DoQ/DNSSEC.

**Applies to:** `runvil-core` (`plugin-web`), and optionally `runvil-nexus` if doing server-side outbound URL fetches requiring SSRF/DNS-rebinding defense. Not needed by `runvil-assistant`, `runvil-workshop`, `runvil`, `runvil-cloud-providers`, or `runvil-look`.

### Existing network stack (`reqwest`, `hyper`, `axum`, `tokio-tungstenite`, `ipnet`, `url`, `tower`, `rustls`, `aws-lc-rs`, `prost`)

**Your already-locked production network foundation is clean, modern, and aligned with Runvil's policies.**

Verdict: **Keep existing.** Keep `reqwest` 0.13 (latest 0.13.6, MIT OR Apache-2.0) with `aws-lc-rs` and `rustls-platform-verifier`; keep `tokio-tungstenite` at 0.29 (MIT) until `axum` 0.8.9 moves to 0.30; keep `ipnet` (2.12.3), `url` (2.5.9), `tower` (0.5.3), `tower-http` (0.6.11 trans. / 0.7.1 latest), and `prost` (0.14.4 in `runvil-workshop`). `sse-stream` (0.2.6 via `rmcp`, latest 0.3.0, MIT OR Apache-2.0) is already in your lockfiles if you later want to replace `host-client`'s custom `SseScanner`.

**Applies to:** `runvil-core` (`reqwest` 0.13, `aws-lc-rs`, `axum`, `hyper`, `ipnet`, `url`), `runvil-assistant` (`axum`, `tokio-tungstenite`), `runvil-workshop` (`reqwest` 0.13, `axum`, `tokio-tungstenite`, `tower`, `url`, `prost`), `runvil-cloud-providers` (`reqwest` 0.13, `aws-lc-rs`, `ipnet`, `url`; note transitive `ring` 0.17.14 via `quinn-proto`/`rustls-webpki`), `runvil-nexus` (`axum` 0.8.9, `tokio-tungstenite` 0.29, `tower` 0.5, `tower-http` 0.6.11, `ipnet`, `url`, currently on `reqwest` 0.12.28 + direct `ring` 0.17.14). Not needed by `runvil` or `runvil-look`.

### `hudsucker` / `tonic` + `tonic-prost` / `egress-guard` / `urlpattern` / `h3`

**Permissive specialized network crates to keep on the bench.**

`hudsucker` (0.25.0, MIT OR Apache-2.0, MSRV 1.86) is a lightweight pure-Rust MITM HTTP/HTTPS proxy (~2,045 LOC) if Runvil ever needs an egress firewall injecting auth headers without exposing keys to child subprocesses (far cleaner than `rama`). `tonic` + `tonic-prost` (0.14.11, MIT, MSRV 1.88) supports `tls-aws-lc` for future gRPC/OTLP (never enable `tls-ring`). `egress-guard` (0.2.3, MIT OR Apache-2.0, zero-dep core) is a promising design reference for port-aware `hyper-util` connect-time SSRF pinning once it matures. `urlpattern` (0.6.0, MIT, already transitive via `tauri-utils`) covers browser-style URL permission rules, and `h3` / `h3-quinn` (0.0.9 / 0.0.12, MIT) wait until HTTP/3 is actually needed.

**Applies to:** `runvil-core` (`plugin-web` / `host-client` reference), `runvil-assistant`, `runvil-workshop` (`urlpattern` transitive via `tauri-utils`), `runvil-nexus` (optional `tonic` for gRPC/OTLP or `egress-guard` reference if adding outbound user-URL fetches). Not needed by `runvil`, `runvil-cloud-providers`, or `runvil-look`.

---

## Good Crates: MCP, ACP, A2A, LSP, Observability, and Secret Hygiene

### `rmcp`

**The official MCP Rust SDK already integrated across `runvil-core`, `runvil-assistant`, and `runvil-workshop`.**

Verdict: **Keep existing (3.17.1 in `runvil-core`)** (Apache-2.0, MSRV 1.88; `runvil-assistant` and `runvil-workshop` still at 3.17.0). (`turbomcp` 4.1.0 MIT, MSRV 1.95, is the strongest permissive backup, though it pulls `tokio-tungstenite` 0.30 and is not worth migrating away from `rmcp`.)

**Applies to:** `runvil-core` (3.17.1), `runvil-assistant` (3.17.0), `runvil-workshop` (3.17.0) - keep existing. Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `agent-client-protocol` (+ `agent-client-protocol-rmcp` / `-http`)

**The official ACP SDK for hosting or connecting to external coding agents, unifying cleanly with `rmcp` 3.17.x.**

Verdict: **Adopt when adding ACP** (5.10.0, Apache-2.0, MSRV 1.88, not yet in `runvil-*`). Lean core supporting `Client`, `Agent`, `Proxy`, and `Conductor` roles across v1 and preview v2. Uses `CREATE_NO_WINDOW` on Windows, though wrapper launchers like `npx`/`uvx` still need a Windows Job Object (`process-wrap`) so grandchildren do not orphan on close. `agent-client-protocol-rmcp` (`rmcp_3` feature) bridges `rmcp` 3.x directly.

**Applies to:** `runvil-core` (adapter/plugin), `runvil-assistant`, `runvil-workshop` (when adding ACP support). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `a2a-lf` (+ `a2a-client-lf` / `a2a-server-lf`)

**The official Linux Foundation A2A SDK built directly on `axum` 0.8.**

Verdict: **Adopt when adding A2A** (`a2a-lf` 0.4.3, `a2a-client-lf` 0.3.1, `a2a-server-lf` 0.6.1, Apache-2.0, MSRV 1.85, not yet in `runvil-*`). Pure Rust core matching Runvil's `axum` 0.8 HTTP/JSON-RPC stack; double-check `ring` does not enter if enabling optional client HTTP defaults, and skip `a2a-grpc` unless gRPC is required.

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop`, `runvil-nexus` (all use `axum` 0.8, if adding A2A agent endpoints). Not needed by `runvil`, `runvil-cloud-providers`, or `runvil-look`.

### `gen-lsp-types` + `tower-lsp-server` (+ `async-lsp` / `lsp-server`)

**The maintained modern LSP stack replacing abandoned `lsp-types` and `tower-lsp`.**

Verdict: **Adopt when adding LSP** (`gen-lsp-types` 0.11.0 MIT with `features = ["url"]`; `tower-lsp-server` 0.23.0 stable / 0.24.0-rc.1 MIT OR Apache-2.0, MSRV 1.85; not yet in `runvil-*`). `tower-lsp-server` 0.24 switches from `ls-types` to `gen-lsp-types` and adds LSP 3.18 features. If building an LSP **client** (talking to `rust-analyzer`/`clangd`), use `async-lsp` (0.2.4, MIT OR Apache-2.0, noting its `stdio` module is Unix-only so wrap `tokio::io` on Windows). For minimal synchronous stdio servers, verify `lsp-server` 0.10.0 compiles on Rust 1.95 (its parent workspace targets 1.98).

**Applies to:** `runvil-core` (LSP plugin/host), `runvil-assistant`, `runvil-workshop` (when adding LSP features). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `zeroize` (+ optional `secrecy`) and `keyring-core` stores

**In-memory secret wiping and native OS credential storage already mostly in your lockfiles.**

Verdict: **Promote `zeroize` directly** (`zeroize` 1.9.2 Apache-2.0 OR MIT, transitive in all three repos; `zbus-secret-service-keyring-store` 2.1.1 MIT OR Apache-2.0). `zeroize` 1.9.1+ already gives `Zeroizing` an opaque `Debug` impl; add `secrecy` (0.10.3, Apache-2.0 OR MIT) only if you also want `expose_secret()` gating. Keep `keyring-core` + direct platform stores (`windows-native-keyring-store` 1.1.0 with `default-features = false`, `apple-native-keyring-store` 1.0.3, `zbus-secret-service-keyring-store` 2.1.1) instead of the umbrella `keyring` crate.

**Applies to:** `zeroize` already transitive in `runvil-core` (1.9.2), `runvil-assistant` (1.9.2), `runvil-workshop` (1.9.0), `runvil-cloud-providers` (1.9.0), `runvil-nexus` (1.9.2) - promote for API keys, OAuth tokens, and signing secrets; `keyring-core` stores apply to `runvil-core` (`host-keys`, `agent-auth`), `runvil-assistant`, `runvil-workshop` (desktop OS keyrings). Not needed by `runvil` or `runvil-look`.

### `tracing-opentelemetry` + `opentelemetry` / `opentelemetry_sdk` / `opentelemetry-otlp`

**Opt-in OTLP telemetry bridge keeping all Runvil engine libraries purely on `tracing`.**

Verdict: **Consider behind an opt-in app feature** (`tracing-opentelemetry` 0.34.0 MIT; `opentelemetry*` 0.33.1 Apache-2.0; MSRV 1.75; not yet in `runvil-*`). Use `http-proto` + `reqwest-rustls` (never `tls-ring`; `opentelemetry-http` moved to `aws-lc-sys` in 0.32). Do **not** adopt `opentelemetry-semantic-conventions` for GenAI attributes (all `gen_ai.*` constants were deprecated there and moved to `semantic-conventions-genai` v0.1.0, which has no Rust crate yet).

**Applies to:** `runvil-nexus` (strongest fit for multi-tenant server observability), `runvil-assistant`, `runvil-workshop` (opt-in app feature). Keep out of `runvil-core` libraries, `runvil-cloud-providers`, `runvil`, and `runvil-look`.

---

## Good Crates: Local Embeddings, Vector Search, Chunking, Web, and Document Extraction

### `sqlite-vec`

**Minimal C-compiled vector extension adding exact vector search right inside `runvil-core` and `runvil-assistant`'s existing `rusqlite` SQLite database.**

Verdict: **Adopt** (0.1.9 stable / 0.1.10-alpha.4, MIT OR Apache-2.0, zero runtime deps, `cc` build dep, not yet in `runvil-*`). Gives single-file ACID storage of vectors, metadata, and FTS5 together without introducing a second database engine. Register via `rusqlite::auto_extension::register_auto_extension` inside a tiny isolated `unsafe` adapter outside `unsafe_code = "forbid"` crates, and ensure `CC` points to MSVC `cl.exe` on Windows.

**Applies to:** `runvil-core` (isolated `unsafe` adapter for `plugin-rag`), `runvil-assistant` (via `runvil-core` `rusqlite`). Skip in `runvil-workshop` (uses `turso` native vectors) and `runvil-nexus` (uses Postgres via `sqlx`). Not needed by `runvil`, `runvil-cloud-providers`, or `runvil-look`.

### `text-splitter`

**Pure-Rust, Unicode-aware semantic chunker for RAG and document ingestion.**

Verdict: **Adopt** (0.33.6, MIT, MSRV 1.90, not yet in `runvil-*`). Splits cleanly by characters, sentences, paragraphs, and (with optional `markdown` feature) Markdown blocks via `pulldown-cmark` 0.13 - aligning with the `pulldown-cmark` 0.13.6 upgrade above. Avoid its `tokenizers-onig` feature on Windows (use `tokenizers-fancy-regex` or `tiktoken-rs`).

**Applies to:** `runvil-core` (`plugin-rag`), `runvil-assistant`, `runvil-workshop` (RAG/document ingestion). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `calamine`

**The gold-standard pure-Rust spreadsheet reader (XLS, XLSX, XLSM, XLSB, ODS) matching your exact `zip` and `quick-xml` versions.**

Verdict: **Adopt** (0.41.0, MIT, MSRV 1.89, not yet in `runvil-*`). Reuses `zip` 9.10.1 and `quick-xml` 0.42.0 already present in `runvil-core` and `runvil-assistant` with zero new major-version duplicates.

**Applies to:** `runvil-core` (`plugin-rag` / document extraction), `runvil-assistant`, `runvil-workshop`. Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `pdf-extract` (+ `lopdf`, `pdf_oxide`, `pdf-inspector`, `pdfium-render`)

**Pure-Rust PDF text extraction with explicit panic/size guardrails.**

Verdict: **Adopt `pdf-extract` (guarded)** (0.12.1, MIT, not yet in `runvil-*`). Decodes CMap/ToUnicode/Type1/TrueType encodings (~85% accuracy in late-2026 benchmarks) cleanly on Windows. Wrap every call in `std::panic::catch_unwind` with file-size, page, and timeout limits because malformed or 100 MB PDFs can panic or stall. Keep `lopdf` (0.48.0, MIT) for low-level object/page metadata, `pdf_oxide` (0.3.83, MIT OR Apache-2.0, 38 deps) if Markdown/table fidelity or encrypted PDFs matter, `pdf-inspector` (1.27.2, MIT) for scanned-vs-text classification, and `pdfium-render` (0.9.8, MIT OR Apache-2.0) only if rendering page images for vision models.

**Applies to:** `runvil-core` (`plugin-rag` / document extraction), `runvil-assistant`, `runvil-workshop`. Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `htmd` (+ `quick-xml`, `zip`, `html2text`, `roxmltree`)

**Your existing MPL-free HTML-to-Markdown and Office-XML container foundation.**

Verdict: **Keep existing (0.8.1)** (`htmd` Apache-2.0, `quick-xml` 0.42/0.43 MIT, `zip` 9.10.1 MIT with `default-features = false, features = ["deflate-flate2"]`). Pair `zip` + `quick-xml` directly for DOCX/PPTX/EPUB text extraction. `html2text` (0.17.5, MIT) and `roxmltree` (0.21.3, MIT OR Apache-2.0) are clean fallbacks if plain-text wrapping or small XML DOM traversal is needed.

**Applies to:** `runvil-core` (`htmd` 0.8.1, `zip` 9.0.4+, `quick-xml`), `runvil-assistant` (`htmd` 0.5.6 trans., bump via `runvil-core`), `runvil-workshop` (`htmd` 0.5.6 trans., bump via `runvil-core`). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `fastembed` (+ `candle-core`, `ort`, `usearch`, `hnsw_rs`, `hannoy`)

**Optional local-embedding and ANN-index crates to isolate in a feature-gated plugin.**

Verdict: **Consider behind optional plugin/feature** (`fastembed` 10.0.0 Apache-2.0 MSRV 1.94; `candle-core` 0.11.1 MIT OR Apache-2.0; `ort` 2.0.0-rc.15 MIT OR Apache-2.0; `usearch` 2.26.6 Apache-2.0 C++17; `hnsw_rs` 0.3.5 MIT OR Apache-2.0 pure Rust; `hannoy` 0.3.0 MIT). Configure `fastembed` with `default-features = false`, `hf-hub-rustls-tls` (`aws-lc-rs`, no `ring`), `fancy-regex` (no C `onig`), leave `mkl` and `image-models` off, and pick either `ort-load-dynamic` or pure-Rust Candle text models. Reach for `usearch` or `hnsw_rs` only once exact scan in `sqlite-vec`/`turso` outgrows hundreds of thousands of vectors.

**Applies to:** `runvil-core` (optional feature-gated `plugin-rag`), used optionally by `runvil-assistant` and `runvil-workshop`. Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

---

## Good Crates: Sandboxed Scripting, Caches, Concurrency, and Testing

### `mlua` + `lua-src` & `bashkit`

**Your existing hardened Lua 5.5 and virtual bash sandboxes.**

Verdict: **Keep existing and unify drift** (`mlua` 0.12.0/0.12.3 MIT, `lua-src` 550.1.1/551.1.1 MIT, `bashkit` 0.21.0 locked / 0.26.0 latest MIT). Align all lockfiles on `mlua` 0.12.3 / `lua-src` 551.1.1 (Lua 5.5.1 fixes) and track `bashkit` toward 0.26.x with Python features disabled. Keep `runvil-lua`'s stripped globals, memory limits, and hooks intact.

**Applies to:** `runvil-core` (`mlua` 0.12.3, `lua-src` 551.1.1, `bashkit` 0.21.1), `runvil-workshop` (`mlua` 0.12.3, `lua-src` 551.1.1, `bashkit` 0.21.0). Not needed by `runvil-assistant` (unless enabling those plugins), `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

### `moka` (+ `quick_cache`, `papaya`, `tokio-util`, `futures-concurrency`)

**Bounded async caching and `.await`-safe lock-free concurrency primitives.**

Verdict: **Adopt `moka`; keep `tokio-util` (unify 0.7.20)** (`moka` 0.12.16 `(MIT OR Apache-2.0) AND Apache-2.0`, MSRV 1.71.1; `quick_cache` 1.0.0 MIT, MSRV 1.95; `papaya` 0.2.5 MIT, MSRV 1.72; `tokio-util` 0.7.20 MIT; `futures-concurrency` 7.7.1 MIT OR Apache-2.0). Use `moka::future::Cache` with explicit capacity, TTLs, and `try_get_with` request coalescing for model/MCP/web caches; use `quick_cache` when TTLs are unneeded; use `papaya` instead of `dashmap` whenever a concurrent map is touched across `.await` points.

**Applies to:** `runvil-core` (`tokio-util` 0.7.20; adopt `moka`/`papaya` for MCP/web/model caches), `runvil-assistant` (`tokio-util` 0.7.20), `runvil-workshop` (`tokio-util` 0.7.20), `runvil-cloud-providers` (`tokio-util` 0.7.19 trans., optional `moka` for fetched sheets), `runvil-nexus` (adopt `moka`/`papaya` for OAuth/JWKS/session/tenant caches). Not needed by `runvil` or `runvil-look`.

### `insta` + `proptest` (+ `criterion`, `wiremock`)

**Snapshot and property-based testing tools for prompt, protocol, parser, and repair invariants.**

Verdict: **Adopt `insta` and `proptest` as dev-deps** (`insta` 1.49.0 Apache-2.0, `proptest` 1.12.0 MIT OR Apache-2.0, `criterion` 0.8.2 Apache-2.0 OR MIT, `wiremock` 0.6.5 MIT OR Apache-2.0). `insta` excels at redacting timestamps/UUIDs in prompt, protocol, and diagnostic snapshots; `proptest` verifies parser, sandbox, and `jsonrepair-rs` round-trip invariants (pulls `rand` 0.10 dev-only alongside workspace `rand` 0.9, harmless warning). Keep `axum` 0.8 for local mock servers unless declarative `wiremock` matchers cut meaningful boilerplate.

**Applies to:** `runvil-core` (`criterion` already direct; adopt `insta`/`proptest`), `runvil-assistant`, `runvil-workshop`, `runvil-cloud-providers` (snapshot/property tests for rendered model sheets), `runvil-nexus` (OAuth/API contract snapshots and tests), and optionally `runvil` (installer manifest/payload tests). Not needed by `runvil-look`.

### `wasmi` / `rquickjs` / `starlark` / `json5` / `llm_json` / `jsonrepair`

**Secondary scripting and config tools to consider only for a concrete new requirement.**

`wasmi` (2.0.6, MIT OR Apache-2.0, pure Rust, pin >= 2.0.6 for a Windows x86_64 LLVM FastISel crash fix) is the lightest Wasm sandbox without Cranelift. `rquickjs` (0.15.0, MIT) is the strongest JS code-mode option, though `quickjs-ng` marks Windows MSVC experimental and recommends an 8 MB stack. `starlark` (0.14.3, Apache-2.0) fits deterministic policy expressions only and enables `serde_json`'s `arbitrary_precision` globally. `json5` (1.3.9, MIT) fits human-edited config files (not LLM output), while `llm_json` (1.0.3, MIT, pulls `clap` + `thiserror` 1) and `jsonrepair` (0.1.0, MIT OR Apache-2.0, streaming) trail `jsonrepair-rs`.

**Applies to:** `runvil-core`, `runvil-assistant`, `runvil-workshop` (secondary options only for a concrete new requirement). Not needed by `runvil`, `runvil-cloud-providers`, `runvil-look`, or `runvil-nexus`.

---

## Advisories, License Traps, and Supply-Chain Hazards

### `serde_yaml_ng` / `unsafe-libyaml` (`RUSTSEC-2024-0449`)

**Active unmaintained-dependency advisory sitting in all three Runvil workspaces today.**

`serde_yaml_ng` 0.10.0 (MIT, last updated May 2024) is locked in `runvil-core`, `runvil-assistant`, and `runvil-workshop`, and pulls in `unsafe-libyaml`, which `RUSTSEC-2024-0449` flags as unmaintained. Because `runvil-core/crates-engine/runvil-markdown/src/parse/frontmatter.rs` isolates YAML decoding cleanly, migrating to pure-Rust `serde-saphyr` 3.2.0 (for typed frontmatter / `SKILL.md` structs) or `yaml_serde` 0.10.7 / `noyalib` 0.0.65 (if a generic `Value` DOM is needed) removes this advisory cleanly across every workspace.

### `option-ext` via `dirs` / `dirs-sys` (existing transitive MPL-2.0)

**Hidden MPL-2.0 dependency already pulled into `runvil-assistant` and `runvil-workshop` by the MIT/Apache `dirs` crate.**

`dirs` 7.0.0 (`runvil-assistant/Cargo.lock`) and 6.0.0 (`runvil-workshop/Cargo.lock`) are themselves MIT OR Apache-2.0, but both depend on `dirs-sys` 0.5.0, which unconditionally pulls `option-ext` 0.2.0 (MPL-2.0). The maintainer declined to remove it. It only passes CI today because all three `deny.toml` files currently include `MPL-2.0` in `[licenses].allow`. Swap direct directory callers to `etcetera` 0.11.0 (MIT OR Apache-2.0) or keep small platform-folder helpers (like `default_data_dir()` in `instance.rs`) before tightening `deny.toml`.

### `cssparser` and `selectors` via `readabilityrs` / `scraper` (existing transitive MPL-2.0)

**Every Rust CSS-selector HTML crate unconditionally pulls Servo's MPL-2.0 `cssparser` and `selectors`.**

`plugin-web` currently depends on `readabilityrs` 0.1.4/0.1.5 (Apache-2.0), which depends on `scraper` (ISC), which pulls `cssparser` (MPL-2.0) and `selectors` (MPL-2.0). The exact same MPL-2.0 trap applies to `dom_query`, `lol_html`, and `dom_smoothie`. If you remove `MPL-2.0` from `runvil-core/deny.toml`, replace `readabilityrs` with a small custom `html5ever` + `ego-tree` boilerplate stripper feeding `htmd` 0.8.1 (which is completely MPL-free).

### `psl` and `publicsuffix` (hidden MPL-2.0 data / license washing)

**Crates that claim MIT/Apache-2.0 on crates.io while compiling or requiring Mozilla's MPL-2.0 Public Suffix List.**

`psl` 2.1.284 compiles Mozilla's MPL-2.0 `public_suffix_list.dat` directly into `src/list.rs` after stripping the MPL-2.0 header from `data/rules.txt`, making its effective license `(MIT OR Apache-2.0) AND MPL-2.0` - a trap `cargo-deny` misses completely. `publicsuffix` 2.3.0 keeps the crate parser clean but requires shipping the external MPL-2.0 list at runtime. Do not bundle either crate without an explicit documented MPL-2.0 data exception.

### `stitch-pty` (tainted provenance)

**Declares MIT OR Apache-2.0 in Cargo metadata while embedding roughly 1,200 lines of LGPL-3.0 `pyte` code.**

`stitch-pty` 0.9.1 passes automated SPDX scanners because its `Cargo.toml` claims MIT OR Apache-2.0, yet its own README discloses directly embedded LGPL-3.0 code. Avoid it completely and keep `portable-pty` 0.9.0 in `plugin-terminal`.

### `heed` / `lmdb-master-sys` (`OLDAP-2.8` license trap)

**Crates.io summarizes `heed` as MIT while upstream manifests require the OpenLDAP Public License.**

`heed` 0.23.1 specifies `MIT AND OpenLDAP Public License`, and `lmdb-master-sys` 0.2.6 specifies `Apache-2.0 AND OpenLDAP Public License` (`OLDAP-2.8`), which falls outside both the strict permissive allowlist and every `runvil-*/deny.toml`. Skip LMDB/heed entirely in favor of `rusqlite`, `turso`, or pure-Rust `redb`.

### `bincode` via `syntect` (`RUSTSEC-2025-0141`)

**Unmaintained serialization dependency pulled by `syntect`'s default dump/syntax/theme features.**

`syntect` 5.3.0's `dump-load`/`default-syntaxes`/`default-themes` features pull unmaintained `bincode` 1.x (`bincode` 3.0.0 is a tombstone crate that intentionally fails to compile), forcing `codex/codex-rs/deny.toml` to carry a permanent advisory waiver. Avoid `syntect` dump features where possible, or gate `syntect` behind an optional TUI-only feature with `regex-fancy`.

### `bm25` / `fxhash` (`RUSTSEC-2025-0057`)

**Mandatory dependency on unmaintained `fxhash` 0.2.1 with no patched release.**

`bm25` 2.3.2 pulls `fxhash` 0.2.1 unconditionally, causing advisory failures (`codex/codex-rs/deny.toml` had to ignore `RUSTSEC-2025-0057`). Use already-bundled SQLite FTS5 `bm25()` instead.

### `serde_yml` (`RUSTSEC-2025-0068`)

**Deprecated compatibility shim forwarding to `noyalib`.**

Do not add `serde_yml` 0.0.13; depend directly on `serde-saphyr` 3.2.0, `yaml_serde` 0.10.7, or `noyalib` 0.0.65.

### `ring` and `native-tls` / `openssl-sys` leakage

**Permissively licensed TLS/crypto backends that break Runvil's single-backend `aws-lc-rs` policy.**

`ring` 0.17.14 is Apache-2.0 AND ISC, yet `runvil-core` and `runvil-workshop` CI forbid `ring` in normal dependency graphs to avoid dual crypto builds; watch `jsonrpsee`, `rust-mcp-sdk`, `pmcp`, and `*-ring` features closely. Meanwhile `native-tls` 0.2.18 (currently entering transitively via `mxc-sdk` -> `ureq`) pulls `openssl-sys` on Linux; check whether `mxc-sdk` can switch its `ureq` feature to `rustls`.

### `chrono` (`RUSTSEC-2026-0543` noted in Codex)

**Date/time dependency conflict flagged in Codex's audit; Runvil standardizes on `time` and `jiff`.**

Avoid pulling extra crates (like `gitpatch` or `typeshare`) that force `chrono` 0.4 into the workspace graph alongside `time` and `jiff`.

### `model2vec-rs` and `ollama-rs` (crates.io `non-standard` license metadata)

**MIT in GitHub `LICENSE` files, but flagged as `non-standard` on crates.io because of `license-file` metadata.**

Both crates trip strict SPDX-only `cargo-deny` checks unless manually excepted, and neither is needed because `fastembed` 10.0.0 already ships Model2Vec under Apache-2.0 and `host-providers` already handles Ollama's OpenAI-compatible endpoint.

### `opentelemetry-semantic-conventions` (deprecated GenAI constants)

**All `gen_ai.*` constants were deprecated and moved out with no Rust crate replacement yet.**

OTel core semconv v1.42.0 (June 2026) deprecated every `gen_ai.*` constant and moved them to `semantic-conventions-genai` v0.1.0 (November 2026) with 20 breaking renames. Define a small internal constants module matching v0.1.0 rather than depending on deprecated constants.

### `zstd` (`RUSTSEC-2026-0391` watch)

**Only relevant if enabling `zstd-http` on `opentelemetry-otlp` 0.33.1.**

Wait for `opentelemetry-otlp`'s next release updating `zstd` to 0.14.3 if you ever turn on `zstd-http`.

---

## Rejected Crates (One Sentence Each)

### Copyleft / Non-Permissive License Rejections

- **`nucleo`** (0.5.0) - Rejected because it is MPL-2.0; use `frizbee` (MIT) instead.
- **`nucleo-matcher`** (0.3.1) - Rejected because it is MPL-2.0; use `frizbee` (MIT) instead.
- **`parsepatch`** (0.3.3) - Rejected because it is MPL-2.0; use `diffy` 0.5.2 instead.
- **`tree-house`** (0.4.0) - Rejected because it is MPL-2.0; use `tree-sitter-highlight` or `arborium` instead.
- **`helix-core` / `helix-vcs`** - Rejected because the Helix workspace is MPL-2.0.
- **`yawc`** (0.6.1) - Rejected because it is MPL-2.0; keep `tokio-tungstenite` 0.29.
- **`colored`** (3.1.1) - Rejected because it is MPL-2.0; use `owo-colors` (MIT) or `anstream` instead.
- **`ratatui-markdown`** (0.3.7) - Rejected because it switched to `LicenseRef-sysl-1.0` in June 2026; use `tui-markdown` instead.
- **`sublime_fuzzy`** (0.7.0) - Rejected for a non-standard crates.io license and being unmaintained since 2020.
- **`tensa-guidance`** (0.15.0) - Rejected for a non-standard license and MSRV 1.100 exceeding Runvil's 1.95 floor.
- **`git2` / `libgit2-sys`** (0.22.0 / 0.19.0+2.0.0) - Rejected because bundled C `libgit2` is GPL-2.0-only with linking exception; use `gix` or system `git` instead.
- **`mergiraf`** (0.20.0) - Rejected because it is GPL-3.0-only; use `similar` or `diffy` for 3-way merge.
- **`diff-parse`** (0.2.0) - Rejected because it is GPL-3.0-or-later; use `diffy` instead.
- **`threeway_merge`** (0.1.20) - Rejected because its conjunctive `MIT AND LGPL-2.1-or-later` requires LGPL compliance; use `similar` or `diffy`.
- **`html2md`** (0.2.17) - Rejected because it is GPL-3.0+; keep `htmd` (Apache-2.0).
- **`mupdf`** (0.8.0) - Rejected because it is AGPL-3.0; use `pdf-extract` or `pdf_oxide`.
- **`hakoniwa`** (1.8.1) - Rejected because the library is LGPL-3.0 and the CLI is GPL-3.0.
- **`syd`** (3.49.1) - Rejected because it is GPL-3.0.
- **`ai-jail`** (3.10.3) - Rejected because it is GPL-3.0-only.
- **`cageforge-bwrap`** (0.15.0) - Rejected because it is `Apache-2.0 AND LGPL-2.1-or-later`; invoke system `bwrap` instead.
- **`proc-sandbox`** (0.1.0) - Rejected because it is `GPL-3.0-or-later OR LicenseRef-Royalty-Free`.
- **`cargo-green`** (0.30.0) - Rejected because it is AGPL-3.0-or-later.
- **`birdcage`** (0.8.1) - Rejected because it is GPL-3.0-or-later and stale since 2024.
- **`tty`** (0.5.0) - Rejected because it is LGPL-3.0, nightly-only, and stale since 2016.
- **`product-os-jsonrpc`** (0.0.1) - Rejected because it is GPL-3.0-only.
- **`ironclad-ai-agent`** (0.6.19) - Rejected because it is GPL-3.0.
- **`lspmux`** (0.3.0) - Rejected because it is EUPL-1.2 copyleft.
- **`lsp-core`** (0.3.4-discontinued) - Rejected as discontinued and formerly AGPL-3.0.
- **`warpdotdev/warp`** - Rejected as AGPL-3.0-only; do not port internal crates.

### `ring` / TLS / Runtime / Dependency-Weight Rejections

- **`jsonrpsee`** (0.26.2) - Rejected because TLS client features hard-pin `ring` against Runvil's `aws-lc-rs`-only CI gate.
- **`rust-mcp-sdk`** (2.4.0) - Rejected because it pulls `reqwest` 0.12 and `ring` while Runvil already ships `rmcp`.
- **`pmcp`** (2.29.0) - Rejected because `streamable-http` directly depends on `ring` 0.17.
- **`async-anthropic`** (0.7.0) - Rejected because it pins `reqwest` 0.12 and is superseded by official `anthropic` and `host-providers`.
- **`lc-providers`** (0.37.0) - Rejected because it has tiny adoption, pins `reqwest` 0.12, and duplicates `host-providers`.
- **`langchain_rust`** (8.0.0) - Rejected for severe dependency bloat including leaking `mockito` 1.7 into runtime deps.
- **`llm-repair`** (0.7.1) - Rejected because it drags `async-openai` 0.29 and `rustpython-parser` 0.4 as mandatory deps.
- **`xgrammar`** (by furiosa-ai, 0.7.0) - Rejected because it requires C++/`clang++`/CMake and is Linux-only.
- **`outlines-core`** (0.2.14) - Rejected for heavy default networking (`hf-hub` + `tokenizers/http`).
- **`lancedb`** (0.42.1) - Rejected for 22 to 53 minute Windows CI compile weight and an imminent MSRV 1.98 bump.
- **`conpty`** (0.7.0) - Rejected because it pins legacy `windows` 0.54 alongside your 0.61/0.62/0.101 lines.
- **`dashmap`** (6.2.1) - Rejected for async harnesses because holding sharded guards across `.await` silently deadlocks Tokio; use `papaya`.
- **`cyper`** (0.9.0) - Rejected because it targets the `compio` runtime rather than Tokio.
- **`leaky-bucket`** (1.1.5) - Rejected as single-key and less capable than `governor`.
- **`a2a-grpc`** (0.4.1) - Rejected unless a gRPC-only A2A peer is actually required.
- **`gray_matter`** (0.3.2) - Rejected because `runvil-markdown` already splits frontmatter and `gray_matter` clashes on `toml` 0.9 vs 1.x.
- **`docx-rs`** (0.4.22) - Rejected for document extraction because it is primarily a writer; use `zip` + `quick-xml`.
- **`termion`** (4.0.6) - Rejected because it is Unix-only and breaks Windows builds.
- **`keyring`** (4.2.0) - Rejected because upstream advises depending directly on `keyring-core` and platform stores (as Runvil already does).
- **`sqlx`** (0.9.1) - Rejected for local desktop apps as unnecessary weight over `rusqlite` and `turso`.
- **`atomic-write-file`** (0.3.1) - Rejected because it lacks Windows sharing-violation retries and pulls duplicate `rand` 0.10.
- **`atomicwrites`** (0.4.4) - Rejected because it duplicates `tempfile` and pins stale `rustix` 0.38 and `windows-sys` 0.52.
- **`tauri-plugin-window-state`** (2.5.1) - Rejected for Workshop (uses server-backed geometry) and requires Tauri 2.13.
- **`reqwest-retry`** (0.9.1) - Rejected as too rigid for LLM `Retry-After` / Go-duration / quota headers; use `backon`.
- **`reqwest-ssrf-guard` / `url_jail` / `antissrf`** - Rejected as inferior to `plugin-web`'s existing connect-time `GuardedResolver` (and `antissrf`'s publisher account is deleted).
- **`http-mitm-proxy`** (0.18.0) - Rejected as low-adoption compared to `hudsucker`.
- **`webpki-roots`** (1.0.12) - Rejected for direct desktop use because `rustls-platform-verifier` already handles OS trust stores.
- **`rhai` / `boa_engine` / `rune`** - Rejected as redundant with Runvil's hardened `mlua` Lua 5.5 sandbox (and slower or heavier per instance).
- **`handlebars` / `liquid`** - Rejected for syntax mismatch with Jinja2 / Hugging Face chat templates; use `minijinja`.
- **`skim`** (6.1.0) - Rejected as a library dep because it pulls a full TUI stack just to wrap `frizbee`.
- **`codync-sandbox` / `ai-sandbox` / `nanosandbox` / `openpaw-sandbox`** - Rejected as low-adoption wrappers overlapping `plugin-terminal`'s owned backends.
- **`a2a-protocol-sdk` / `ra2a`** - Rejected in favor of the official Linux Foundation `a2a-lf` crates.
- **`llm`** (by graniet, 1.3.8) - Rejected because it overlaps `host-providers`, `runvil-prompt`, and `runvil-engine`.
- **`milli`** (0.1.0) - Rejected as an abandoned crates.io stub whose active code drags in LMDB/`heed`.
- **`addr`** (0.15.6) - Rejected as stale since 2022 and tainted by Public Suffix List licensing.

### Superseded, Stale, or Unmaintained Crates

- **`fuzzy-matcher`** (0.3.7) - Rejected as stale since 2020; use `frizbee`.
- **`jwalk`** (0.9.0) - Rejected because the author explicitly marks it unmaintained in favor of `dua-core`.
- **`globwalk`** (0.9.1) - Rejected as perpetual maintenance mode wrapping `ignore` + `walkdir`.
- **`eventsource-stream`** (0.2.3) - Rejected as stale since 2022; use `sse-stream`.
- **`reqwest-eventsource`** (0.6.0) - Rejected as lagging `reqwest` 0.13 and built on stale `eventsource-stream`.
- **`tokio_sse_codec`** (0.0.2) - Rejected as a stagnant 0.0.x crate; use `sse-stream`.
- **`async-sse`** (5.1.0) - Rejected as stale since 2021 and `futures-io`-based.
- **`rquest`** (0.0.0) - Rejected as a retired placeholder renamed to `wreq`.
- **`tokio-retry2`** (0.9.1) - Rejected as redundant now that `backon` 1.7 and revived `tokio-retry` 0.3.2 exist.
- **`failsafe`** (1.3.0) - Rejected as quiet since 2024 and non-Tower-native.
- **`trust-dns-resolver`** (0.23.2) - Rejected as renamed to `hickory-resolver`.
- **`mcp-core`** (0.1.50) - Rejected as unmaintained in favor of official `rmcp`.
- **`ls-types`** (0.0.6) - Rejected as transitional and replaced by `gen-lsp-types`.
- **`lsp-types`** (0.97.0) - Rejected as unmaintained since June 2024; use `gen-lsp-types`.
- **`tower-lsp`** (0.20.0) - Rejected as maintenance mode since 2023; use `tower-lsp-server`.
- **`jsonrpc-core`** (18.0.0) - Rejected as officially unmaintained with known advisories.
- **`anthropic-sdk-rust`** (0.1.1) - Rejected as unofficial and unmaintained since June 2025.
- **`jsonrepair` / `json-repair`** (0.1.0 / 0.4.0) - Rejected as stale compared with `jsonrepair-rs` (note `fix-json` / `fix_json` return 404 on crates.io).
- **`serde_json_lenient`** (0.2.4) - Rejected as stale since 2024 and aimed at config files rather than LLM output repair.
- **`instant-distance`** (0.6.1) - Rejected as unmaintained since 2023; use `sqlite-vec` or `hnsw_rs`.
- **`readability`** (0.3.0) - Rejected as unmaintained since 2023.
- **`fs2`** (0.4.3) - Rejected as unmaintained since 2018; use `std::fs::File::try_lock` or `fs4`.
- **`single-instance`** (0.3.3) - Rejected as unmaintained since 2021; pulls stale `nix` 0.23 and `winapi` 0.3.
- **`parity-tokio-ipc`** (0.9.0) - Rejected as unmaintained since 2021; use `interprocess` or native Tokio.
- **`sled`** (0.34.7) - Rejected because its last stable release is from 2021; use `redb` or `rusqlite`.
- **`command-group`** (5.0.1) - Rejected as officially superseded by `process-wrap`.
- **`os_pipe`** (1.2.4) - Rejected because Rust 1.87 stabilized `std::io::pipe`.
- **`openat`** (0.1.21) - Rejected as stale since 2021; use `cap-std` or `rustix`.
- **`tui-textarea`** (0.7.0) - Rejected as unmaintained; use `ratatui-textarea` 0.9.5.
- **`cursive`** (0.21.1) - Rejected as stagnant and pinning old `crossterm` / `unicode-width`.
- **`nosleep`** (0.2.1) - Rejected as stagnant; use `keepawake` 0.6.1.
- **`winrt-notification`** (0.5.1) - Rejected as stagnant and pinning `windows` 0.24; use `notify-rust`.
- **`markdown-it`** (0.6.1) - Rejected as stagnant with heavy defaults; keep `pulldown-cmark`.
- **`strip-ansi-escapes`** (0.2.1) - Rejected as quiet; use `anstream::adapter::strip_str`.
- **`patch` / `gitpatch` / `diffy-imara` / `merge3` / `difflib` / `velody-merge` / `diff-match-patch-rs`** - Rejected as stale, `chrono`-pulling, or superseded by `similar` 3.3.0 and `diffy` 0.5.2.
- **`inkjet`** (0.11.1) - Rejected as stale since 2024; use `arborium` or `tree-sitter-highlight`.
- **`divan`** (0.1.21) - Rejected as stale since 2025 and redundant with existing `criterion`.


