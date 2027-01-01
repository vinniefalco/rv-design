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
editor = "runpod/deepseek-v4-flash"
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

`grades[2][1]` is the second clerk's result for the first criterion, regardless of completion order. Send one entry or 100 without editing the prompt. The operator decides whether two clerks represent independent model families.

## What the prompt declares

### One signature for the whole program

Put YAML in the opening header, a final top-level fence marked `yaml runvil`, or both. Merge the two maps before validating required keys. Reject duplicate keys with both locations, including a repeated `models` key. Ordinary or nested YAML examples stay prose. Exclude metadata from the body and preserve original source locations.

During `Prompt::parse`, compute `Prompt::model_requirements()` once from the entry and `Prompt::linked()`. Visit each reachable prompt once, including untaken branches. Names follow `is_alias` and match exactly across the graph. A child can use `judge` declared by its parent. Run alone, the child sees only its own graph. Each `execute` still requires a direct link.

MCP and CLI return the same JSON signature: entry name, description, argument schema, combined `models` requirements, required Packs and linked prompts. Include descriptions, bounds, defaults and declaration locations. Child arguments belong to `execute`. Inspection and launch use the same parsed contract and workspace visibility. Inspection needs no credentials, provider discovery or trial inputs.

### Shape and constraints

- **Scalar:** `judge: {}` requires one handle. `multiple` defaults to false. Bounds apply only to arrays.
- **Array:** `multiple: true` requires an ordered list. `min` defaults to 1 and `max` is unbounded. Bounds are nonnegative integers with `min <= max`. With `min: 0`, an omitted binding yields an empty array. Never wrap a scalar or unwrap a singleton.
- **Shared name:** use the largest `min_context`, intersect array bounds and combine required capabilities after applying each declaration's defaults. An opt-out in one prompt cannot weaken another's requirements. Reject incompatible shapes, empty intersections and contradictory requirements at parse time. Name both sources.
- **Fallback:** `judge: { fallback: writer }` permits self-review only when `judge` has no assignment. Both names must be declared scalars. All declarations of `judge` must agree on fallback. Reject cycles at parse time. Check the substitute against the judge's requirements. An invalid assignment fails.

### Capabilities

```yaml
models:
  summarizer: { requires: [no-tools] }
  artist: { requires: [images, no-text] }
  reviewer: { requires: [vision] }
```

Text output and tool calling are required by default. `no-tools` makes tools optional. `vision` adds image input. `images` adds image output. `no-text` removes the text output requirement and its implicit tools requirement, so the artist can take a written brief and return an image. Opt-outs permit extra capabilities.

Validate required combinations: a reviewer needs vision and tools together. The existing `ModelDescriptor.images` and Lua `handle.images` describe **input**. They are evidence for `vision`, never for generation. The `chat` label alone proves neither tool support nor vision. A description helps an operator choose; it cannot prove compatibility.

**Assume tool support when the provider is silent.** Keep `Unknown` in the frozen catalog and let the binding proceed. Reuse `ModelDescriptor::validate_tools` with the effective settings. It already accepts `Unknown`, rejects `Unsupported` and enforces `WithoutThinking`.

**Optional Host check:** `probe_tools` makes one potentially billable request to the selected deployment with the chosen settings. Offer a single zero-argument tool, `ping`, and ask “Call ping once.” Check the finished reply for a structured `ping({})` call and stop there. A valid call confirms basic tool calling for those settings. An explicit rejection of tool support rules it out. A text reply or timeout is inconclusive. This is an opt-in Host feature: Runvil Agent can probe endpoints it manages and cache results for the lifetime of the Host process (keyed by route, API dialect and effective settings), so every prompt benefits without adding extra calls to individual runs, launches or replays.

### Upstream metadata enrichment

Keep `runvil-cloud-providers` as the single upstream source for remote model metadata, so facts proven once apply everywhere instead of living in separate tables across `runvil-cloud-providers` and `runvil-core`.

- **Checked-in overlay with provenance:** merge a repository-reviewed supplement file into `cloud-provider-models.json` during the weekly `models.yml` build. Tag each fact with its proof level (`api`, `probe`, `docs` with cited URL and date, or `manual`) and scope it by API dialect as well as model ID (for example, Chat Completions and OpenAI Responses can differ on tool restrictions). Stronger proof wins and sparse list fetches never overwrite stronger facts.
- **Two-workflow boundary:** keep `models.yml` strictly deterministic with the publishing keys, schema check and secret scan. Run a separate enrichment workflow (for example, a Runvil prompt with web search and fetch) on new or incomplete model IDs only, isolated from the publishing secrets. It opens a PR against the checked-in overlay rather than writing directly to the rolling release asset, preventing hallucinated limits or prompt-injected pages from reaching every user.
- **Upstream fixes first:** parse the OpenRouter listing fields currently ignored (`supported_parameters`, `default_parameters`, `supported_voices`), and distinguish unknown metadata from confirmed false booleans in `ModelEntry` so enrichment knows which rows genuinely lack facts.
- **One consumer path:** refresh `runvil-core`'s offline profiles (`crates-host/host-providers/src/profiles.rs`) from the enriched sheet rather than hand-maintaining vendor entries in two repositories.

## What the caller supplies

Workspace `[models]` and MCP `roles` accept the same values for run and replay: a full `endpoint/model` string, an object with `model` and invocation options, or an array of either for a collection.

Resolve each name from the request, then workspace, then Host defaults. The first assignment wins in full, including an explicit empty array. Reject unknown request names. Ignore workspace defaults for other programs. The existing `model` argument supplies the default when the request omits `roles.default`.

The Host resolves permitted routes and freezes the run catalog. Preserve list order and duplicates separately from the catalog's unique `ModelId` values. `models.available()` enumerates those deployments, while `models.get("clerks")` returns the configured subjects. Discovery never adds roles.

Before the first section of a fresh run, validate every binding and member. Use `runvil_types::Error` to identify the source, role, one-based member index and mismatch. Example: “clerks[2].effort requested xhigh; local/reviewer supports low and high.” Correct the assignment and resubmit. A binding failure runs no prompt code.

### Settings versus requirements

`min_context` constrains the model window. The usable input budget still depends on output reserves and endpoint limits. A declared `thinking: true` or `thinking: false` constrains every invocation. A binding cannot override either requirement.

Apply provider defaults, then binding options, then explicit Lua overrides. Keep production defaults in the workspace. Derive a handle with `models.get(clerk, { effort = "low" })`. Reuse `ModelBindingOptions`: changing `thinking`, `effort` or `thinking_budget` replaces that group; `temperature` and `max_tokens` inherit independently. Require literal levels exactly. Resolve `highest` on the chosen deployment. Record both requested and effective settings.

## What Lua sees

**Declarations are static. Lookups are dynamic.** A linked prompt can call `models.get(args.reviewer)`. If the value is `"judge"`, it gets the declared handle. If it is `"judeg"`, the lookup raises at that line and lists valid names. Check every string passed to `get` or `use` when the call runs. Parsing an untaken branch cannot promise to catch a typo.

- `models.get(name)` returns the declared shape. For an array, select a member before applying options or passing it to `use`, `infer`, `loop` or `tasks.fanout`. A failed `use` leaves the current selection intact.
- `models.use` selects one handle across sections. A one-call override leaves that selection alone. `call` and spawned tasks copy the choice at creation. `execute` starts on the child's default. A new section starts a new conversation.
- `default` is always scalar. Declaring `default: {}` requires it at launch and permits explicit lookup. Otherwise the caller may supply an initial selection for calls that omit a handle. Tools-only and panel-only prompts can start without one. An implicit call with no selection fails at that call, even if the panel has one member.

## Repeat a trial or continue a run

Use a fresh run for an independent trial. If the wait expires, follow the returned `job_id` with `runvil_get_job`. Cancellation can leave completed writes and provider attempts. Inspect the recording before retrying. With `runvil_inspect` pass the journal, returned `run_id` and `rounds: true`. Each attempt should identify the job, member position within its snapshot, actual deployment and settings.

Reuse the Journal's frozen snapshot attachments (storing each ordered catalog once alongside any replacement controls while `models.available()`, `models.get()`, `models.use()` and `models.current()` resolve locally in the Engine). Replay restores saved answers offline. On a fork, validate replacements before live dispatch, including unanswered requests. Existing handles keep their observed metadata. Fresh lookups see the active snapshot.

**Proposed binding rule:** a scalar role follows its new assignment. A saved panel member keeps its exact deployment and requested settings, like an explicit catalog choice. Reordering a panel must never redirect a saved `clerks[2]`. If that subject disappears, fail before dispatch. To change the subjects in a loop that already fetched its array, fork before the lookup or start a new trial.

## Review and implementation checks

1. **Parser and Agent:** compare CLI and MCP signatures for header-only, footer-only and split metadata. Include a cycle, a shared descendant and an untaken child. Reject conflicting declarations with both locations. Accept `models.get(args.reviewer)` and test both a declared name and a typo at runtime.
2. **Binding:** migrate lookups of `strong`, `fast`, `small` and `creative` to ordinary declarations. Where default substitution was intentional, declare the fallback. Test missing versus invalid assignments, a failed `use`, and a child launched on its own.
3. **Panels:** test omitted and explicitly empty optional lists, one member and 100 members. Run the Paperweight example with one slug at two efforts. Verify both results, the unchanged workspace, and attribution after a fork reorders or removes members.
4. **Capabilities:** reject a vision-only artist and a reviewer that disables tools with images. Check actual offers even with `no-tools`. Verify that missing metadata permits launch without a probe, that printing “ping” fails to confirm support, and that a Host-cached probe applies across runs without re-probing.

Keep the existing inference, task and replay operations. The change concerns their inputs. Media transport and image result storage are separate work.

## Implementation sequence

Order the work from the most obvious, foundation-level cleanups to the pieces that still carry open design choices, so every step ships a coherent, testable state on its own.

### 1. Declared scalar jobs and one structured selection identity

Replace the closed five-role `ModelRole` enum (`default`, `strong`, `small`, `fast`, `creative`) with declared scalar job names in existing opening frontmatter, and unify how a selection is represented from Lua all the way through the Journal without adding new Markdown syntax or CLI/MCP commands yet.

- Require role names passed to `models.get` and `models.use` to be declared in opening-frontmatter `models:` across the reachable prompt graph (`Prompt::model_requirements()`, including scalar `fallback`), while keeping the zero-ceremony path (`return models.infer(prose)` using the caller's initial default selection); only the 5 shipped `.md` prompts in `runvil-core` (plus 4 help pages and 5 sibling-repo prompts) that explicitly call `strong`, `fast`, `small` or `creative` need frontmatter declarations.
- Carry one structured selection type inside `ModelBinding` end-to-end across Lua, the Engine, the Harness and the Journal; consider the step complete only when zero parallel representations or `alias` string-sniffing helpers (`target_of`, `role_of`, `ModelRole::ALL` checks in `bound_request`, or `server/name` splitting) remain.
- Keep replay projection in `runvil-harness-journal` (`projection.rs`) requiring exact matches on structured selection identity, declared requirements, requested options (for example `"highest"` vs `"high"`, even when both resolve identically today), conversation messages and tool definitions, while skipping deployment/diagnostic fields (`id`, `description`, `context`, `max_output`, `provider`, effective `options`, `render_info`, `attribution`) strictly at their exact binding/answer schema positions - never stripping `"model"` keys inside prompt messages, tool arguments or schemas.

### 2. Signature inspection and trailing YAML metadata

Add standalone program signature inspection and optional trailing metadata fences once declared job names and cross-graph requirements are already working in the Engine.

- Expose the combined parsed contract (entry name, description, argument schema, aggregated `models` requirements with descriptions and source locations, required Packs, and linked prompts) through `runvil describe` on the CLI and `runvil_describe` over MCP, requiring zero credentials or provider discovery.
- Support optional trailing top-level `yaml runvil` fences merged with opening frontmatter before validation, rejecting duplicate keys with both source locations while leaving ordinary or nested YAML blocks as prose.

### 3. Independent Host catalogs and binding options

Invert the Host broker setup so the catalog establishes which deployments exist, and job bindings select entries (plus per-binding invocation defaults) from that catalog.

- Decouple `ModelCatalog` construction in `host-client` and `agent-host` from the set of bound roles, allowing a Host to expose 100 deployments to `models.available()` while binding only three named jobs.
- Centralize role-to-deployment resolution precedence in one shared facility (`request` -> `workspace` -> `Host defaults`) instead of duplicating lookup rules across the Engine, Harness and Host.
- Support object bindings with invocation options (`effort`, `thinking`, `thinking_budget`, `temperature`, `max_tokens`) layered between provider defaults and explicit Lua overrides, recording requested options separately from resolved effective options.

### 4. Ordered model panels (`multiple: true`)

Extend job declarations and caller bindings from single handles to ordered lists so evaluation and ensemble prompts can fan out over any number of subjects without prompt edits.

- Add `multiple: true` with `min`/`max` bounds intersection across linked prompts, returning an ordered Lua table from `models.get(name)` while keeping scalar and array shapes strictly distinct.
- Preserve duplicate deployments with distinct settings (such as the same model slug at `low` and `high` effort) separately from the catalog's unique `ModelId` entries.
- Pin saved panel members to their exact deployment and requested settings in the Journal so reordering or resizing a panel on a fork never silently redirects an earlier `clerks[2]` handle.

### 5. Capability requirements and optional Host tool probing

Add declarative modality and tool-support gates once scalar and panel bindings are stable, keeping silent provider metadata permissive by default while upstream enrichment matures.

- Parse and merge `requires` flags (`no-tools`, `vision`, `images`, `no-text`), separating image input (`vision`) from image generation (`images`) and validating combinations before the first section runs.
- Preserve three-state capability knowledge (`Supported`, `Unsupported`, `Unknown`) from the enriched upstream catalog so unknown tool support continues to launch while confirmed mismatches fail fast.
- Add opt-in Host-cached `probe_tools` verification keyed by route, API dialect and effective settings, keeping probes completely out of ordinary run, launch and replay paths.

### 6. Fork catalog-transition boundary audit

Revisit and lock down the exact execution boundary where a replacement catalog takes effect on a forked run, closing any remaining replay or concurrency edge cases.

- Weigh suspension-boundary catalog replacement against section-entry catalog acquisition, testing that mid-section capability reads (`model.context`, `effort_levels`) cannot contradict subsequent dispatches in the same section.
- Verify fork/join behavior when a parent section suspends on child tasks across a catalog swap: child tasks must enter new sections and finish without deadlocking, and the resumed parent's catalog and saved Lua handles must follow one explicit rule.
- Lock in multi-hop nested fork replay (`A -> B -> C`) and verify the three per-round identities (issued request selection, live dispatch deployment for cutoff-pending requests, and provider-reported model in `attribution`).

