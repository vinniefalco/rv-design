---
produced: 2026-12-30
title: Model parameters and bindings for Runvil prompts
---

# Model parameters and bindings

**Proposal.** The prompt declares named jobs. The operator assigns a model or an ordered list of models to each job. The Engine computes the complete set of names at parse time. Lua can choose among them at runtime.

The shortest prompt stays short. `return models.infer(prose)` uses the current selection, initially the caller's default.

## Configure a pipeline once

The WG21 editorial pipeline writes an article, checks the facts and packages the result. Today `write-editorial.md` uses the current model, `strong` and `fast`. Name the jobs instead:

```yaml
models:
  writer: { min_context: 65536 }
  judge: {}
  editor: { description: Produce headlines and takeaways. }
```

Bind them in the workspace's `runvil.toml`:

```toml
[models]
writer = "openai-responses/gpt-6.3-astra"
judge = "gemini/gemini-helium"
editor = "runpod/ep-editorial/deepseek-v4-flash"
```

Select `models.use("writer")` before the revision loop. In Check, replace `models.loop(models.get("strong"))` with `models.loop(models.get("judge"))`. Each check gets a fresh conversation. The writer keeps its draft history and selection for the next revision. Supplement uses `models.get("editor")` in place of `models.get("fast")`.

## Choose a panel for one run

Paperweight uses `default` and `fast` as two independent clerks. In Experiment 020, lower reasoning effort improved some measures. To compare efforts on the same deployment, replace the two lookups and the comparison of `model_id` strings with one parameter:

```yaml
models:
  clerks:
    multiple: true
    description: Grade each disclosure independently.
```

An agent opens a workspace with `runvil_open`, takes an exact filename from `prompts` and reuses the returned `workspace_id` for inspection and launch.

1. Inspect the signature with the proposed `runvil_describe({"workspace_id":"pw","prompt":"paperweight.md"})` or `runvil describe paperweight.md` in the workspace.
2. Call `runvil_models({})` to find candidate deployments. Use the full `slug` and check advertised `effort_levels`. A listing can be incomplete. The operator chooses subjects; Runvil validates the choices.
3. Call `runvil_run` with the same workspace and filename. Extend its existing `roles` field to accept settings and arrays. This replaces the clerk list for one run and leaves the saved workspace unchanged.

```json
{
  "workspace_id": "pw",
  "prompt": "paperweight.md",
  "input": { "paper": "Full paper text goes here." },
  "journal": "trials.db",
  "roles": {
    "clerks": [
      { "model": "gemini/gemini-helium", "effort": "low" },
      { "model": "gemini/gemini-helium", "effort": "high" }
    ]
  }
}
```

The grading stage runs one fanout per clerk:

```lua
local grades = {}
for i, clerk in ipairs(models.get("clerks")) do
    grades[i] = tasks.fanout(clerk, "GradeDirect", criteria)
end
```

`grades[2][1].text` is the second clerk's result for the first criterion, regardless of completion order. Send one entry or 100 without editing the prompt. The operator decides whether two clerks represent independent model families.

## What the prompt declares

### One signature for the whole program

Put YAML in the opening header, a final top-level column-0 `yaml` fence (already supported in `runvil-prompt`; follow a trailing prose `yaml` example with `---`), or both. Merge the two maps before validating required keys. Retain the first key's line so duplicate keys across header and tail report both locations, including a repeated `models` key. Exclude metadata from the body and preserve original source locations.

During `Prompt::parse`, compute `Prompt::model_requirements()` once on the entry `Prompt` from the entry and `Prompt::linked()` (child `Prompt`s inside `root.linked` store empty `linked` maps, so graph-wide requirements live on the root and pass through `SharedState`). Visit each reachable prompt once, including untaken branches. Names use lowercase ASCII aliases (`[a-z][a-z0-9_-]{0,63}`, matching `runvil.toml` and CLI flags) and match exactly across the graph. A child can use `judge` declared by its parent. Run alone, the child sees only its own graph. Each `execute` still requires a direct link.

MCP and CLI return the same JSON signature: entry name, description, argument schema, combined `models` requirements, required Packs and linked prompts. Include descriptions, bounds, defaults and per-role declaration locations. Child arguments belong to `execute`. Inspection and launch use the same parsed contract and workspace visibility. Inspection needs no credentials, Plugin loading, provider discovery or trial inputs.

### Shape and constraints

- **Scalar:** `judge: {}` requires one handle. `multiple` defaults to false. Bounds apply only to arrays.
- **Array:** `multiple: true` requires an ordered list. `min` defaults to 1 and `max` is unbounded. Bounds are nonnegative integers with `min <= max`. With `min: 0`, an omitted binding yields an empty array. Never wrap a scalar or unwrap a singleton.
- **Shared name:** use the largest `min_context`, intersect array bounds and combine required capabilities after applying each declaration's defaults. An opt-out in one prompt cannot weaken another's requirements. Reject incompatible shapes, empty intersections and contradictory requirements at parse time. Name both sources.
- **Fallback:** `judge: { fallback: writer }` permits self-review only when `judge` has no assignment. Both names must be declared scalars (rejecting `default` as a cycle or `multiple: true` target). All declarations of `judge` must agree on fallback. Reject cycles at parse time. Check the substitute against the judge's requirements. An invalid assignment fails.

### Capabilities

```yaml
models:
  summarizer: { requires: [no-tools] }
  artist: { requires: [images, no-text] }
  reviewer: { requires: [vision] }
```

Text output and tool calling are required by default. `no-tools` makes tools optional. `vision` adds image input. `images` adds image output. `no-text` removes the text output requirement and its implicit tools requirement, so the artist can take a written brief and return an image. Opt-outs permit extra capabilities.

Validate required combinations: a reviewer needs vision and tools together. The existing `ModelDescriptor.images` and Lua `handle.images` describe **input**. They are evidence for `vision`, never for generation. The `chat` label alone proves neither tool support nor vision. A description helps an operator choose; it cannot prove compatibility.

**Assume tool support when the provider is silent.** Keep `ModelControlSupport::Unknown` in the frozen catalog and let the binding proceed. Validate via `ModelBinding::effective_options` (which selects effective reasoning settings before calling `ModelDescriptor::validate_tools`), while avoiding false launch rejections on `WithoutThinking` deployments whose `Switchable` thinking defaults on when the binding itself has not locked `thinking: true` (Lua can still pass `{ thinking = false }` per round, and `admit_chat` enforces tool compatibility on every actual tool round).

**Optional Host check:** `probe_tools` makes one potentially billable request to the selected deployment with the chosen settings. Offer a single zero-argument tool, `ping`, and ask “Call ping once.” Check the finished reply for a structured `ping({})` call and stop there. A valid call confirms basic tool calling for those settings. An explicit rejection of tool support rules it out. A text reply or timeout is inconclusive. This is an opt-in Host feature: Runvil Agent can probe endpoints it manages and cache results for the lifetime of the Host process (keyed by route, API dialect and effective settings), so every prompt benefits without adding extra calls to individual runs, launches or replays.

### Upstream metadata enrichment

`runvil-cloud-providers` (schema v2) and `runvil-core` (`crates-host/host-providers/src/sheet.rs` + `runvil serve`'s 24-hour ETag updater in `agent-mcp/src/model_sheet.rs`) already ship OpenRouter parameter/voice parsing, `Option<bool>` capabilities, checked-in per-provider `overrides/<provider>.json` with `Manual`/`Researched` provenance and dialect deltas, and embedded `cloud-provider-models.json.gz` profiles.

Remaining metadata plumbing needed for `requires`:

- **Distinguish `Unknown` from `Unsupported` across all capabilities and modalities:** Keep every input modality (`images`, `pdf_input`, `video_input`, `audio_input`) as `Option<bool>` (`None` = unknown, `Some(false)` = confirmed unsupported, `Some(true)` = supported) and represent `output_modalities` as `Option<Vec<OutputModality>>` (`None` = unresearched/unknown, `Some([Text])` = confirmed text-only) across `runvil-cloud-providers`, `host-providers/src/sheet.rs` (including non-`chat` workloads), and `ModelDescriptor` in `runvil-types` so unresearched/custom models stay usable while confirmed mismatches fail cleanly (and `--gaps` never re-flags confirmed text-only models).
- **Expose full capabilities in `runvil_models`:** Expand `DiscoveredModel` (`agent-auth/src/verify.rs`) so MCP `runvil_models` surfaces tri-state `images`, `pdf_input`, `video_input`, `audio_input`, `output_modalities`, `voices`, `deprecation` and `controls` (matching `/v1/models`'s `ModelDescriptor` wire data) instead of omitting them.
- **Refuse or surface retired / auto-rerouted slugs:** Propagate `deprecation` (`status`, `date`, `replacement`) from `runvil-cloud-providers` into `ModelSheet` and `ModelDescriptor` so shut-down slugs that silently reroute server-side (such as `gemini-2.5-pro` -> `gemini-3.8-flash` and `gemini-2.5-flash` -> `gemini-3.5-flash-lite`) are flagged or refused before polluting trials.

### Provider display names and invocation badges

Provide one shared display-name formatter across Agent (`runvil models`, `runvil inspect`, `runvil login`), Assistant, and Workshop so UIs and reports show clean human labels such as `Gemini Carbon 1M Low` instead of raw slugs or `Direct OpenAI model \`...\`` fallbacks.

- **Per-provider base title:** Normalize `(provider, model_id, upstream_display_name)` in `host-providers` (with optional `display_name` overrides in `cloud-provider-models.json`), stripping vendor prefixes (`Google: `), release date suffixes (`-20261022`), quantization/repo noise (`org/...`), and casing brand/family names (`GPT`, `Claude`, `Gemini`, `DeepSeek`, `Llama`, `Qwen`) consistently even when an endpoint returns only raw IDs.
- **Composable context and reasoning badges:** Format known context windows compactly (`1_048_576` / `1_000_000` -> `1M`, `200_000` -> `200K`, `128_000` -> `128K`) and append the resolved effective reasoning setting when bound (`Low`, `Medium`, `High`, `Max`, `Off` when `thinking == false`, or a compact token budget such as `16K`), so model pickers render `Gemini Carbon 1M` while two panel clerks on the same slug at different efforts render distinctly as `Gemini Carbon 1M Low` and `Gemini Carbon 1M High`.

## What the caller supplies

Workspace `[models]` and MCP `roles` accept the same values for run and replay: a full `endpoint/model` string, an object with `model` and invocation options, or an array of either for a collection. On the CLI, `--role name=endpoint/model` repeats in order to form a panel array (`--role clerks=a/m1 --role clerks=a/m2`), or accepts inline JSON for per-binding options. Machine-wide OS keyring storage (`host-keys`, `runvil models`, and the `runvil login` console) stores only the global `default` model; prompt-specific job names live in workspace `runvil.toml` or per-run inputs.

Resolve each declared name from the request, then workspace, then Host `default` (where applicable). The first assignment wins in full, including an explicit empty array. Reject unknown request names. Ignore workspace entries for jobs outside the entry prompt's graph (`Prompt::model_requirements()`), rather than resolving every key in `runvil.toml` unconditionally. The existing `model` argument supplies `default` when the request omits `roles.default`. Update `GatewayBroker`, `/v1/models` (`ModelsListResponse`), OpenAPI schemas, `WorkspaceInfo.models`, and `/mcp/<catalog>` together since live CLI runs route through `runvil serve` by default.

The Host resolves permitted routes and freezes the run catalog. Preserve list order and duplicates separately from the catalog's unique `ModelId` values. `models.available()` enumerates those deployments, while `models.get("clerks")` returns the configured subjects. Discovery never adds roles.

Before the first section of a fresh run, validate every declared binding and panel member (removing `fill_model_set`'s current early return when `default` is unbound). Wrap `runvil_types::Error` with the source, role, one-based member index and mismatch. Example: “clerks[2].effort requested xhigh; local/reviewer supports low and high.” Correct the assignment and resubmit. A binding failure runs no prompt code.

### Settings versus requirements

`min_context` constrains the model window. The usable input budget still depends on output reserves and endpoint limits. A declared `thinking: true` or `thinking: false` constrains every invocation. A binding cannot override either requirement.

Apply provider defaults, then caller binding options, then explicit Lua overrides. Store caller binding defaults on `ModelBinding` separately from `required_thinking` (so a caller binding with `{ thinking = false }` never locks `required_thinking` against Lua overrides) and separately from Lua-requested `invocation` options (so `thinking = "default"` resets Lua overrides back to the binding/requirement baseline, and replay comparison in `projection.rs` checks only prompt/Lua-requested options rather than rejecting scalar role option swaps on a fork). Keep production defaults in the workspace. Derive a handle with `models.get(clerk, { effort = "low" })`. Reuse `ModelBindingOptions`: changing `thinking`, `effort` or `thinking_budget` replaces that group; `temperature` and `max_tokens` inherit independently. Require literal levels exactly. Resolve `highest` on the chosen deployment. Record requested and effective settings separately.

## What Lua sees

**Declarations are static. Lookups are dynamic.** A linked prompt can call `models.get(args.reviewer)`. If the value is `"judge"`, it gets the declared handle. If it is `"judeg"`, the lookup raises at that line and lists valid names. Check every string passed to `get` or `use` when the call runs. Parsing an untaken branch cannot promise to catch a typo.

- `models.get(name)` returns the declared shape. For an array, select a member before applying options or passing it to `use`, `infer`, `loop` or `tasks.fanout`. A failed `use` leaves the current selection intact.
- `models.use` selects one handle across sections. A one-call override leaves that selection alone. `call` and spawned tasks copy the choice at creation. `execute` resets the child chain to the run's `default` selection (clearing any caller `models.use` override). A new section starts a new conversation.
- `default` is always scalar. Declaring `default: {}` requires it at launch; `models.get("default")` and `models.use("default")` resolve the run's `default` when present and raise when omitted. Without `default: {}`, the caller may still supply an initial `default` selection for calls that omit a handle, while tools-only and panel-only prompts can start with no `default` at all (remove all three `catalog.models().first()` fallbacks in `scheduler/models.rs`, `harness-runner/src/harness.rs` and `harness-runner/src/models.rs`, plus `BrokerConfig::build`'s non-empty role gate). An implicit call with no selection fails at that call, even if a panel has one member.

## Repeat a trial or continue a run

Use a fresh run for an independent trial. If the wait expires, follow the returned `job_id` with `runvil_get_job`. Cancellation can leave completed writes and provider attempts. Inspect the recording before retrying. With `runvil_inspect` pass the journal, returned `run_id` and `rounds: true`. Extend `session/rounds.rs` and `inspect.rs` so each attempt identifies the job name, one-based member position (for panels), full `<server>/<name>` deployment slug, provider-reported model and effective settings.

Reuse the Journal's frozen snapshot attachments (storing each ordered catalog once alongside any replacement controls while `models.available()`, `models.get()`, `models.use()` and `models.current()` resolve locally in the Engine). Replay restores saved answers offline. On a fork, validate replacements before live dispatch, including unanswered requests. Existing handles keep their observed metadata. Fresh lookups see the active snapshot.

**Proposed binding rule:** a scalar role follows its new assignment. A saved panel member keeps its exact deployment and caller binding settings across live continuation (re-resolving by `ModelId` + pinned binding options in `Scheduler::set_models` and `LiveRouting::bind`, while matching `(role, index)` during prefix replay in `projection.rs`). Reordering a panel must never redirect a saved `clerks[2]`. If that subject disappears from the catalog, fail before dispatch. To change the subjects in a loop that already fetched its array, fork before the lookup or start a new trial.

## Review and implementation checks

1. **Parser and Agent:** compare CLI and MCP signatures for header-only, footer-only and split metadata. Include a cycle, a shared descendant and an untaken child. Reject conflicting declarations with both locations. Accept `models.get(args.reviewer)` and test both a declared name and a typo at runtime.
2. **Binding:** migrate lookups of `strong`, `fast`, `small` and `creative` to ordinary declarations. Where default substitution was intentional, declare the fallback. Test missing versus invalid assignments, a failed `use`, and a child launched on its own.
3. **Panels:** test omitted and explicitly empty optional lists, one member and 100 members. Run the Paperweight example with one slug at two efforts. Verify both results, the unchanged workspace, and attribution after a fork reorders or removes members.
4. **Capabilities:** reject a vision-only artist and a reviewer that disables tools with images. Check actual offers even with `no-tools`. Verify that missing metadata permits launch without a probe, that printing “ping” fails to confirm support, and that a Host-cached probe applies across runs without re-probing.

Keep the existing inference, task and replay operations. The change concerns their inputs. Media transport and image result storage are separate work.

## Implementation plan

Each step below is a single-focus, shippable commit sequence in strict dependency order, starting in the upstream catalog repo and `runvil-core` leaf crates before touching transport catalogs, the `ModelRole` swap, binding options, panels, capability gates, and fork boundaries. Every step leaves its repository compiling and tested.

### 1. Upstream `runvil-cloud-providers` catalog enrichment

Finish the upstream catalog improvements in `runvil-cloud-providers` first so `runvil-core` ingests clean display names, complete three-state (`Supported` / `Unsupported` / `Unknown`) modality metadata, and deprecation/reroute records from one published `.json.gz` artifact.

- **Per-provider base `display_name` synthesis (`src/taxonomy.rs`, `src/providers/*`, `overrides/*.json`):** Generate clean human titles (instead of raw slugs) for the 9 IDs-only providers (`openai`, `deepseek`, `xai`, `groq`, `qwen`, `meta`, `minimax`, `stepfun`, `nvidia`), normalize aggregator prefixes/date suffixes, and support `display_name` overrides.
- **Three-state output modalities, full `--gaps` checks, and deprecations (`src/sheet_types.rs`, `src/gaps.rs`, `overrides/*.json`, `.github/workflows/enrich.yml`):** Switch `output_modalities` from `Vec<String>` to `Option<Vec<OutputModality>>` (`None` = unknown vs `Some([Text])` = confirmed text-only), expand `gaps.rs` to check `pdf_input`, `video_input`, `audio_input`, `output_modalities` and non-chat workload fields (`voices` on TTS, `languages` on STT/TTS, `images` on image/video models), mark retired/auto-rerouted slugs (such as `gemini-2.5-pro` and `gemini-2.5-flash` shut down 2026-12-01) with `deprecation`, wire up the isolated PR-opening `enrich.yml` workflow, and publish a fresh `cloud-provider-models.json.gz`.
- **Working milestone:** `runvil-cloud-providers` publishes a validated `cloud-provider-models.json.gz` with synthesized display names, explicit `Unknown` vs `Unsupported` across every input/output modality, full workload gap detection, and deprecation/reroute records.

### 2. `runvil-core` sheet ingestion, badge formatting, and frontmatter spans

Consume the updated upstream sheet in `runvil-core`'s leaf crates and add dual-location YAML span tracking, with zero breaking changes to existing 5-role bindings or journals.

- **Three-state modalities & display-badge formatter (`runvil-types`, `host-providers`, `agent-auth`):** Vendor the refreshed `cloud-provider-models.json.gz`, carry `Option<bool>` input modalities (`images`, `pdf_input`, `video_input`, `audio_input`), `Option<Vec<OutputModality>>`, non-`chat` workloads (`speech`, `transcription`, `image`, `video`, `embedding`, `classifier`), `tool_calling`, and `deprecation` through `host-providers/src/sheet.rs`, `ModelDescriptor`, and `DiscoveredModel` (`runvil_models`), and add the shared context + reasoning badge formatter (`Gemini Carbon 1M Low`).
- **Dual-location frontmatter spans (`runvil-prompt`):** Retain first-seen line numbers in `record_key_line` and record per-entry line spans inside `models:` so duplicate keys across opening `---` frontmatter and trailing column-0 `yaml` fences (or conflicting declarations across linked prompts) report both source locations.
- **Working milestone:** `runvil models` and `/v1/models` surface full capability/deprecation metadata and formatted display names, and `runvil-prompt` reports exact dual-span diagnostics while all existing runs continue unchanged.

### 3. Independent Host and Gateway catalogs

Decouple catalog membership from bound roles across `host-client`, `GatewayBroker`, and `agent-host` while the 5-role enum is still in place, isolating routing/gateway plumbing from the `ModelRole` swap.

- **Explicit catalog registration (`host-client`, `agent-host`):** Allow `BrokerConfig`, `GatewayBroker` (`/v1/models`), and `agent-host` to register all configured/discovered deployments into `ModelCatalog` independently of which roles are bound, removing `BrokerConfig::build`'s non-empty role gate and all three silent `catalog.models().first()` fallbacks (`scheduler/models.rs`, `harness-runner/src/harness.rs`, `harness-runner/src/models.rs`).
- **Single precedence owner (`runvil-context` / `agent-host`):** Centralize role-to-deployment resolution (`request` -> `workspace` -> `Host default`) into one shared helper instead of three separate implementations.
- **Working milestone:** Both direct and `runvil serve` gateway runs expose 100 configured models through `models.available()` when only `default` (or zero roles on a tools-only prompt) is bound, and an unbound implicit `models.infer(prose)` fails cleanly at the call site.

### 4. Declared scalar jobs and one structured selection identity

Perform the focused cross-workspace swap from the closed 5-role `ModelRole` enum to lowercase declared scalar job names (`[a-z][a-z0-9_-]{0,63}`) and one structured selection type, keeping bindings as plain `endpoint/model` strings in this step.

- **Structured selection end-to-end (`runvil-types`, `runvil-lua`, `runvil-runtime`, `harness-runner`, `runvil-harness-journal`):** Replace `ModelRole` and every `alias` string-sniffing helper (`target_of`, `role_of`, `ModelRole::ALL` in `projection.rs`, `server/name` splitting) with one structured selection enum on `ModelBinding`; bump the journal `"models"` attachment format, trim `host-keys` / `runvil login` down to global `default` only, and update `/v1/models`, OpenAPI, `WorkspaceInfo.models`, `/mcp/<catalog>`, and the 4 shipped prompts in `runvil-core/prompts/` (`analyst-example.md`, `budgeted-draft.md`, `review-effort.md`, `review-portable.md`) plus `optimize.md` and help pages.
- **Graph requirements (`runvil-prompt`, `runvil-runtime`):** Compute `Prompt::model_requirements()` once on the root `Prompt` (shared via `SharedState`, including scalar `fallback`, removing `fill_model_set`'s early return when `default` is absent, and ignoring unrelated `runvil.toml` keys).
- **Working milestone:** Prompts declare arbitrary scalar jobs (`writer`, `judge`, `editor`), scalar role swaps replay cleanly across forks, and zero parallel selection representations or `alias` string parsers remain anywhere in `runvil-core`.

### 5. Per-binding invocation options and `describe`

Layer caller-supplied per-binding invocation defaults (`{ model, effort, thinking, ... }`) and static signature inspection onto Step 4's declared scalar jobs.

- **Three-layer options (`runvil-types`, `runvil-runtime`, `runvil-harness-journal`, `agent-host`, `runvil-agent`):** Accept `{ model, effort, thinking, thinking_budget, temperature, max_tokens }` objects in `runvil.toml`, MCP `roles`, and CLI `--role`, storing caller binding defaults on `ModelBinding` separately from `required_thinking` and Lua `invocation` overrides (so `thinking = "default"` resets Lua overrides cleanly and `projection.rs` compares only prompt/Lua-requested options across forks).
- **Static signature inspection (`agent-host`, `agent-mcp`, `runvil-agent`):** Ship `runvil describe` (`runvil daemon describe` + `agent_host::operations()` / OpenAPI) and `runvil_describe` returning entry metadata, argument schema, merged `models` requirements with descriptions and per-role source spans, required Packs, and linked prompts with zero credentials or Plugin loading.
- **Working milestone:** Operators inspect any prompt graph's contract offline via `runvil describe` / `runvil_describe` and configure per-job reasoning/sampling defaults in `runvil.toml` or MCP `roles` without touching prompt source.

### 6. Ordered model panels (`multiple: true`) and round attribution

Extend declared jobs and caller bindings from single handles to ordered lists so evaluation pipelines like Paperweight can fan out across arbitrary panels.

- **Panel declarations & inputs (`runvil-prompt`, `runvil-lua`, `agent-host`, `runvil-agent`):** Add `multiple: true` with `min`/`max` bounds intersection across linked prompts, repeated `--role name=slug` / JSON array parsing on the CLI, array bindings in `runvil.toml` and MCP `roles`, and ordered Lua handle tables from `models.get(name)` (preserving duplicate `ModelId`s with distinct binding options separately from `ModelCatalog`).
- **Pinned continuation & round inspection (`runvil-runtime`, `harness-runner`, `runvil-harness-journal`, `agent-host`):** Match `(role, index)` during prefix replay in `projection.rs`, re-resolve saved panel handles by exact `ModelId` + pinned caller options in `Scheduler::set_models` and `LiveRouting::bind` (failing before dispatch if removed), and extend `session/rounds.rs` + `runvil_inspect` (`rounds: true`) to report job name, one-based member index, full `<server>/<name>` slug, provider-reported model, formatted display badge (`Gemini Carbon 1M Low` vs `Gemini Carbon 1M High`) and effective settings.
- **Working milestone:** Paperweight runs one slug at two efforts or 100 distinct models without prompt edits, `runvil_inspect` attributes every clerk round, and reordering `clerks` on a fork never redirects an earlier `clerks[2]` handle.

### 7. Capability gates (`requires`) and opt-in `probe_tools`

Add declarative modality/tool validation and optional Host-cached live tool probing over Step 2's enriched descriptors.

- **Declarative capability checks (`runvil-prompt`, `runvil-types`, `runvil-runtime`):** Parse and merge `requires` (`no-tools`, `vision`, `images`, `no-text`), separating image input (`vision`) from image generation (`images`), rejecting retired/rerouted slugs where appropriate, and validating bindings via `effective_options` before the first section runs (without falsely rejecting `Switchable` `WithoutThinking` models before Lua runs, while keeping per-round `admit_chat` checks on actual tool offers).
- **Host-cached tool probe (`agent-host`):** Add opt-in process-cached `probe_tools` (`ping({})`) keyed by route, API dialect and effective settings, keeping probes completely out of ordinary run, launch and replay paths.
- **Working milestone:** Incompatible bindings fail before prompt code runs while silent/unknown provider metadata continues to launch, and opt-in `probe_tools` caches confirmed tool support across runs.

### 8. Fork catalog-transition boundary audit

Close out the series by auditing and locking down the exact execution boundary where a replacement catalog takes effect on a forked run.

- **Transition boundary (`runvil-runtime`, `harness-runner`, `runvil-harness-journal`):** Weigh suspension-boundary catalog replacement against section-entry catalog acquisition so mid-section capability reads (`model.context`, `effort_levels`) cannot contradict subsequent dispatches in the same section.
- **Fork/join and nested lineage verification (`runvil-harness-journal`):** Verify non-deadlocking child completion and resumed-parent catalog/handle behavior across fork/join, and lock in `A -> B -> C` multi-hop fork replay tests.
- **Working milestone:** Every mid-section capability read, fork/join wakeup, and multi-hop catalog replacement scenario follows one explicit, documented rule with deterministic replay tests.

