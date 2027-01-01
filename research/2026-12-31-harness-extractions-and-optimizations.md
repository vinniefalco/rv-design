---
produced: 2026-12-31
title: Harness extractions and synchronous Journal optimizations
---

# Harness extractions and synchronous Journal optimizations

Engine scheduler internal hygiene:

- **Engine scheduler hygiene pass:** Review [scheduler.rs](runvil-core/crates-engine/runvil-runtime/src/execute/scheduler.rs) and its submodules (`chain.rs`, `tasks.rs`, `chat.rs`, `effects.rs`, `tool_call.rs`, `models.rs`) for internal factoring and readability hygiene while keeping it strictly internal to `runvil-runtime` (`admission.rs` was already factored into `TaskQueue`).

Ranked follow-up extractions to shrink the Harness into smaller, independently testable building blocks usable without the Engine or prompt runner:

1. **Model selection precedence:** Centralize role-to-deployment resolution in `runvil-context` (or a dedicated model-binding leaf, since `runvil-types` stays limited to pure vocabulary and intrinsic validation) so the Engine, Harness and Host stop maintaining separate copies of selection and fallback rules. **High confidence** - arbitrary prompt-declared bindings make a single owner for resolution rules especially valuable.
2. **Request budget validation:** Move the reusable issued-request input-limit calculation from [harness-runner/src/models.rs](runvil-core/crates-harness/harness-runner/src/models.rs) into `runvil-context`, preserving the distinction between raw message estimates and projected conversations. **High confidence** - token estimation and context accounting primitives already live in `runvil-context`.
3. **Pack tool validation:** Move tool-ID containment and duplicate-tool filtering from [harness-runner/src/packs.rs](runvil-core/crates-harness/harness-runner/src/packs.rs) beside [host-plugins](runvil-core/crates-host/host-plugins/src/scope.rs), while keeping prompt roster ordering and replay policy in the Harness. **Medium confidence** - independent Hosts first need confirmation that they want the same drop-and-warn rejection behavior.
4. **Help rendering:** Extract pure index, card and tool formatting from the ~1,253-line [harness-runner/src/help.rs](runvil-core/crates-harness/harness-runner/src/help.rs) module toward [runvil-help-pages](runvil-core/crates/runvil-help-pages/), passing plain descriptor data instead of `PluginSet` or Engine types. **Medium confidence** - heading-shift helpers currently come from `runvil-engine::markdown`.
5. **Prompt source indexing:** Separate filesystem lookup, duplicate detection and directory rescanning in [harness-runner/src/prompt_finders.rs](runvil-core/crates-harness/harness-runner/src/prompt_finders.rs) from the thin `runvil_engine::PromptFinder` trait adapter. **Low confidence** - wait until a second non-Engine caller actually needs the source index.

Subagent optimization and measurement tasks enabled by the synchronous Journal and phase-separated Harness (keep only measured wins, and always report code eliminated separately from code relocated across modules):

1. **Audit recorder allocation, borrowing and lock overhead:** Verify that synchronous `RunRecorder` calls eliminate boxed recorder futures, borrow `&Record` payloads instead of cloning JSON for observers, and avoid asynchronous mutexes or nested runtime construction; measure peak memory, production code size, public API item count and direct dependency count before and after any cleanup.
2. **Cache SQLite statements and batch eligible step writes:** Audit `runvil-journal` and `runvil-harness-journal` to ensure hot write and query paths use cached prepared statements and group adjacent writes only where durability and callback visibility rules permit (never combining an external intent with its later outcome); measure total SQLite transaction count and wall time on a file-backed fanout run.
3. **Eliminate duplicate answer decoding and redundant replay work:** Trace fork preparation and synchronous replay to verify recorded answers are decoded once rather than twice, live performer futures are never constructed during replay, and replay stalls fail deterministically with zero timers; measure end-to-end replay execution time and peak memory on a long recorded run.
4. **Isolate metadata updates and bound lineage/output scans:** Check that updating mutable run metadata never clones immutable prompt sources, early forks visit rows proportional only to the selected prefix plus ancestor depth, and terminal/inspection output materialization avoids scanning full `Chat` conversation histories unnecessarily; measure records visited on an early fork of a large run and terminal materialization time.
5. **Verify zero-await live dispatch and single-shot model preparation:** Confirm that model discovery and role resolution run once before live execution rather than per round, and that eligible live `Effect::Chat` requests poll `broker.infer` immediately after synchronous binding; measure latency from Engine `Effect::Chat` issuance to the first provider poll.
