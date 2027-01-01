---
produced: 2026-12-30
title: Upstream model metadata enrichment in runvil-cloud-providers
---

# Upstream model metadata enrichment

**Proposal.** Keep `runvil-cloud-providers` as the single upstream source of remote model metadata. Enrich sparse provider listings through a repository-reviewed overlay file maintained by an isolated PR-opening workflow, then feed `runvil-core` offline profiles from that published sheet.

Facts proven once in the upstream catalog benefit every Runvil installation without hand-maintaining duplicate vendor tables across `runvil-cloud-providers` and `runvil-core`, and without probing remote providers on every user run.

## The gap today

- `runvil-cloud-providers/.github/workflows/models.yml` builds `shared-cloud-providers` weekly (and on dispatch) with 14 `*_API_KEY` secrets, merges fresh provider responses with the previous `cloud-provider-models.json`, validates against `schema/sheet.schema.json` in `crates/runvil-cloud-providers/src/validate.rs`, scans for secret leaks, and overwrites the rolling `models` release asset when any provider's `models` array changes.
- Sparse provider endpoints leave most fields blank. OpenAI (`src/providers/openai.rs`) returns only IDs and creation timestamps; Gemini (`src/providers/gemini.rs`) omits image/audio/video input flags, structured outputs, effort levels, and release dates.
- `ModelEntry` (`src/sheet-types.rs`) stores modalities and capabilities as plain booleans, so omitted fields serialize as `false`. Neither a human nor an automation job can tell "provider did not report this" from "confirmed unsupported."
- `runvil-core/crates-host/host-providers/src/profiles.rs` bridges those gaps with hand-maintained Rust tables (including Gemini 4 and OpenAI Chat Completions vs. Responses differences), creating two sources of truth.

## First fixes: recover free API facts

Before adding inference or web research, fix two representation gaps inside `crates/runvil-cloud-providers`:

1. **Parse ignored OpenRouter fields.** `src/providers/openrouter.rs` currently ignores `supported_parameters`, `default_parameters`, and `supported_voices`. Reading them supplies direct API evidence for tool calling, reasoning controls, and voices.
2. **Distinguish unknown from confirmed false.** Represent capability and modality facts in `ModelEntry` so omitted provider data stays unknown instead of becoming `false`. Preserve additive wire compatibility where possible (`#[serde(default)]` on additive fields, bumping `ACCEPTED_SHEET_SCHEMA_VERSION` only for removals or renames).

Once unknown fields are explicit, enrichment can target only entries that genuinely lack facts.

## Checked-in overlay with provenance

Store verified supplements in a checked-in overlay file inside `runvil-cloud-providers`, merged into `cloud-provider-models.json` when `shared-cloud-providers` builds the sheet.

- **Key by provider, API dialect, and model ID.** The same upstream model ID can behave differently across wire dialects (for example, Chat Completions vs. OpenAI Responses tool restrictions in `runvil-core/crates-host/host-providers/src/profiles.rs`).
- **Tag every fact with its proof level:**
  - `api` - reported directly by the provider's model listing endpoint.
  - `probe` - verified by a minimal live test such as `probe_tools` (see [model parameters and bindings](2026-12-30-model-parameters-and-bindings.md#capabilities)).
  - `docs` - extracted from official vendor documentation, carrying the source URL and review date.
  - `manual` - curated by a maintainer with a short note.
- **Monotonic merge rule:** stronger proof wins, and a sparse `/models` fetch never overwrites a stronger overlay fact. Keep `models.yml` change detection comparing `.providers | with_entries(.value |= .models)` so merging an overlay PR automatically republishes the rolling asset.

## Two-workflow security boundary

Never give an LLM or web-fetching agent access to the 14 publishing secrets or write permission on the rolling release asset. Split publishing and research into two workflows:

1. **`models.yml` (deterministic publisher).** Holds the 14 `*_API_KEY` secrets, queries raw provider list endpoints, applies the checked-in overlay, runs the schema gate and secret-leak scan, and updates the rolling release asset. Runs zero inference and fetches zero web pages.
2. **`enrich.yml` (PR-opening researcher).** Triggers on schedule or after new/incomplete model IDs appear in the published sheet. Runs with zero publishing secrets (only its own research/inference credential, plus optional single-provider probe keys if live probing is enabled). A Runvil prompt using `web/search` and `web/fetch` researches only the missing fields, validates proposed entries against the sheet schema, and opens a pull request against the checked-in overlay.

Human review (or strict automated checks on the PR) prevents hallucinated context windows, bogus `effort_levels`, or prompt-injected vendor pages from reaching shipped Runvil clients.

## Consuming the enriched sheet in `runvil-core`

- Refresh `runvil-core/crates-host/host-providers/src/profiles.rs` from the published enriched `cloud-provider-models.json` instead of editing separate per-vendor tables by hand.
- Keep Host-side probing (`probe_tools`) as an opt-in local fallback for private endpoints, custom deployments, and brand-new models not yet merged into the upstream overlay.

## Verification checks

1. **Unknown vs. false:** a sparse provider response (OpenAI or Gemini fixture) preserves unknown fields instead of emitting `false`, and an overlay row fills only those unknown fields without clobbering `api`-level facts.
2. **Dialect scoping:** an OpenAI model carries distinct tool restrictions for Chat Completions and OpenAI Responses without collision.
3. **Workflow isolation:** `enrich.yml` cannot access `models.yml` secrets or upload release assets; merging an overlay PR causes `models.yml` change detection to report `changed=true` and pass the schema and secret-leak gates.
