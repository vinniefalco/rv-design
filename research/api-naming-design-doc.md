# Public API naming survey and draft vocabulary

## Scope and method

- Full symbol inventory: `cabinet/_research/2027-01-01-vibelight-public-api-inventory.md`
- Source crates surveyed: 16 crates across `crates-engine`, `crates-harness`, and `crates-host`
- Facades excluded: `runvil-engine`, `runvil-harness`, and `runvil-host`
- Public items counted: 426 non-module symbols (plus 18 public modules), deduplicated by defining crate
- Reference counts: measured across `runvil-core` Rust source files as a rough frequency signal (generic names like `Path`, `Kind`, `Request`, `Record`, `Answer`, and `Event` include matches from other crates and `std`, so treat those ranks as directional rather than exact)
- Status: survey and proposal only; zero code changes made

## Rules we are designing toward

1. Names are PascalCase for types and traits, 1 to 3 words total.
2. Shorter names go to the most frequently used symbols; rarer symbols can take 2 or 3 words.
3. One concrete vocabulary of 12 to 20 recurring words is combined consistently across all 16 crates.
4. No redundant crate prefixes when the crate path already scopes the symbol (exceptions: symbols routinely imported flat across crates or re-exported into facades).
5. C-ABI exports (`harness-test-plugin`) and wire-protocol constants (`event::*`) keep their external contracts unless versioned separately.

## Findings from the inventory

### Direct name collisions across source crates

| Symbol | Crate A | Crate B | Notes |
| --- | --- | --- | --- |
| `Block` | `runvil-markdown` (enum) | `runvil-prompt` (enum) | Markdown block vs prompt block |
| `Step` | `runvil-markdown` (struct) | `runvil-runtime` (enum) | Markdown selector step vs run loop step |
| `test_support` | `runvil-lua` (mod) | `runvil-prompt` (mod), `runvil-runtime` (mod) | Test-only helper modules |

### Near-collisions and split nouns

- `Recording` (`harness-runner`) vs `RunRecording` (`runvil-harness-journal`): two different types with nearly the same name in adjacent harness crates.
- `Config`, `Params`, `Setup`, and `Options`: 4 words for the same job (`BrokerConfig`, `DaemonConfig`, `GatewayConfig`, `RunParams`, `RunSetup`, `RecordingOptions`).
- `Info`, `Meta`, `Spec`, and `Entry`: 4 words for descriptive metadata (`DaemonInfo`, `PluginInfo`, `RunInfo`, `RunMeta`, `McpServerSpec`, `OAuthPkceSpec`, `ProviderSpec`, `ModelsListEntry`, `ProviderEntry`, `RegistryEntry`, `RosterEntry`).
- `Status`, `State`, and `Phase`: 3 words for lifecycle snapshots (`CredentialStatus`, `McpServerStatus`, `RunStatus`, `TaskStatus`, `ModelSourceState`, `ProseState`, `TaskPhase`).
- `Outcome`, `Report`, `Result`, and `Response`: 4 words for completed outputs (`AdhocToolOutcome`, `ChatOutcome`, `ToolCallOutcome`, `PluginReport`, `RunReport`, `RunUsageReport`, `ChatResult`, `SearchResult`, `SearchResults`, `GatewayErrorResponse`, `ModelsListResponse`).
- `Error` vs `Failure`: `DaemonError`, `JournalError`, `RegistryError` vs `InjectFailure`, `SearchFailure`.
- `Set`, `Pool`, `Catalog`, and `List`: 4 words for collections (`PluginSet`, `PromptSet`, `ToolSet`, `PackToolSets`, `BrokerPool`, `PackCatalog`, `ToolCatalog`, `MessageList`).
- `Input` vs `Request`: `InferInput`, `McpServerInput`, `McpTargetInput` vs `Request`, `SearchRequest`, `InferWireRequest`.
- Plural noun inside a type name: `ModelsListEntry`, `ModelsListResponse`, `SearchResults`.

### Highest-frequency public types (rough reference counts in `runvil-core`)

Top single-word and two-word anchors already follow the "short for common" rule well:

- Core anchors: `Host` (1327), `Plugin` (1243), `Event` (823), `Harness` (644), `Effect` (575), `Record` (561), `Run` (550), `Answer` (527), `Step` (501), `Prompt` (373), `Journal` (298), `Model` (264), `Session` (197), `Timer` (190), `Canceled` (184), `Endpoint` (161), `Section` (156)
- High-traffic two-word types: `EffectAnswer` (499), `RunId` (497), `RecordKind` (435), `JournalError` (344), `ErrorKind` (308), `ForkPoint` (306), `TaskId` (283), `MemoryRecorder` (272), `SectionVm` (235), `RunSetup` (214), `HostResources` (191), `EffectId` (187), `VfsReceipt` (181), `DaemonError` (173), `CancelHandle` (167), `ChainId` (150)

## Proposed 18-word core vocabulary (draft)

Every word below earns its place by replacing at least 2 competing synonyms in the current codebase.

| Word | Role | Absorbs |
| --- | --- | --- |
| `Id` | Opaque stable identifier | `Key` (when identifying) |
| `Handle` | Live control or cancellation token | - |
| `Ref` | Lightweight pointer or declaration reference | - |
| `Info` | Read-only summary metadata | `Meta` |
| `Spec` | Declared or desired definition | `Entry` (when defining a resource) |
| `Config` | Runtime parameters and options | `Params`, `Setup`, `Options` |
| `Limits` | Numeric caps and quotas | - |
| `State` | Current lifecycle snapshot | `Status`, `Phase` |
| `Kind` | Closed discriminator enum | `Choice` (when tagging variants) |
| `Result` | Completed output of an action | `Outcome`, `Response` (when internal) |
| `Report` | Human- or host-facing summary | - |
| `Error` | Failure type | `Failure` (when representing an error) |
| `Record` | Immutable logged fact | - |
| `Set` | Named or unordered collection | `Pool`, `Catalog` (open question below) |
| `Source` | Origin of data, prompts, plugins, or secrets | - |
| `Input` | Caller-supplied payload or request | `Request` (or flip to `Request`) |
| `Call` | Single invocation of a tool or model | - |
| `Store` | Stateful container with read/write access | - |

Total: 18 words. Combined with domain nouns (`Run`, `Prompt`, `Task`, `Tool`, `Pack`, `Plugin`, `Model`, `Host`, `Section`, `Effect`, `Daemon`, `Mcp`, `Broker`, `Client`, `Provider`), most symbols compress cleanly to 1 to 3 words.

## Candidate renaming table (high-leverage clusters)

This table shows proposed candidates for the clusters with the most friction. Rare crate-internal helpers stay unchanged until we agree on the vocabulary.

### Collisions and near-collisions

| Current symbol | Crate | Candidate | Reason |
| --- | --- | --- | --- |
| `Block` | `runvil-markdown` | `MdBlock` | Disambiguates from `runvil-prompt::Block` |
| `Block` | `runvil-prompt` | `PromptBlock` or keep `Block` | Keep shortest name on whichever crate is imported more often |
| `Step` | `runvil-markdown` | `PathStep` | Disambiguates from `runvil-runtime::Step` (501 refs) |
| `Step` | `runvil-runtime` | `Step` (keep) | Hot loop enum; deserves 1 word |
| `Recording` | `harness-runner` | `RunRecordSet` or `RunLog` | Avoids clash with `runvil-harness-journal::RunRecording` |
| `RunRecording` | `runvil-harness-journal` | `StoredRun` or `RunArchive` | Separates journal storage type from in-memory harness type |

### Config / Params / Setup / Options -> `Config`

| Current symbol | Crate | Candidate |
| --- | --- | --- |
| `RunParams` | `runvil-runtime` | `RunConfig` |
| `RunSetup` | `harness-runner` | `RunConfig` (or `LaunchConfig` to separate from engine `RunConfig`) |
| `RecordingOptions` | `runvil-harness-journal` | `RecordConfig` |
| `BrokerConfig` | `host-client` | `BrokerConfig` (keep) |
| `DaemonConfig` | `host-daemon` | `DaemonConfig` (keep) |
| `GatewayConfig` | `host-client` | `GatewayConfig` (keep) |

### Info / Meta / Spec / Entry -> `Info` and `Spec`

| Current symbol | Crate | Candidate |
| --- | --- | --- |
| `RunMeta` | `harness-runner` | `RunInfo` (or `RunHeader`) |
| `RunInfo` | `runvil-harness-journal` | `RunInfo` (check overlap with `RunMeta`) |
| `ModelsListEntry` | `host-client` | `ModelEntry` or `ModelInfo` |
| `ModelsListResponse` | `host-client` | `ModelList` or `ModelPage` |
| `ProviderEntry` | `host-keys` | `ProviderSpec` (align with `host-providers::ProviderSpec` or `ProviderInfo`) |
| `RegistryEntry` | `host-mcp-registry` | `RegistrySpec` or `RegistryInfo` |
| `RosterEntry` | `runvil-lua` | `PackState` or `RosterInfo` |

### Status / State / Phase -> `State`

| Current symbol | Crate | Candidate |
| --- | --- | --- |
| `RunStatus` | `runvil-harness-journal` | `RunState` |
| `TaskStatus` | `runvil-lua` | `TaskState` |
| `TaskPhase` | `runvil-lua` | `TaskState` (merge naming if distinct: `TaskStep` or `TaskStage`) |
| `CredentialStatus` | `host-keys` | `CredentialState` |
| `McpServerStatus` | `host-keys` | `McpState` |
| `ModelSourceState` | `host-keys` | `ModelSourceState` (keep) |

### Outcome / Result / Response / Failure -> `Result` and `Error`

| Current symbol | Crate | Candidate |
| --- | --- | --- |
| `AdhocToolOutcome` | `runvil-lua` | `AdhocResult` |
| `ChatOutcome` | `runvil-lua` | `ChatResult` (watch collision with existing `ChatResult` struct) |
| `ToolCallOutcome` | `runvil-lua` | `ToolResult` |
| `InjectFailure` | `runvil-lua` | `InjectError` |
| `SearchFailure` | `host-client` | `SearchError` |
| `GatewayErrorResponse` | `host-client` | `GatewayError` |
| `SearchResults` | `host-client` | `SearchResultSet` or `SearchPage` |

### Collections: Set / Pool / Catalog / List -> `Set`

| Current symbol | Crate | Candidate |
| --- | --- | --- |
| `BrokerPool` | `host-client` | `BrokerSet` (or keep `Pool` if pooled resource semantics matter) |
| `ToolCatalog` | `runvil-engine-types` | `ToolSet` (check overlap with `runvil-lua::ToolSet`) |
| `PackCatalog` | `host-plugins` | `PackSet` |
| `PackToolSets` | `runvil-runtime` | `PackTools` |

## Open decisions to settle together

1. `Config` vs `Params` vs `Setup`: collapse all 3 into `Config` (with `RunConfig` in runtime and `LaunchConfig` in harness), or keep `Setup` for harness?
2. `Input` vs `Request`: pick one word for caller-supplied payloads across `host-client`, `host-keys`, and `runvil-lua`.
3. `Catalog` vs `Set`: keep `Catalog` as a 19th word for searchable registries, or fold it into `Set`?
4. `Outcome` vs `Result`: in `runvil-lua`, `ChatOutcome` (enum) and `ChatResult` (struct) both exist today; if `Outcome` becomes `Result`, the struct needs a distinct name (for example `ChatReply`).
5. `runvil-markdown` and `runvil-harness-journal` crate-internal naming: do you want a full 426-symbol renaming table once the 18-word vocabulary is locked, or only for public types and traits?

## What stays unchanged for now

- All source code in `runvil-core` (survey only).
- `harness-test-plugin` exported C-ABI function names (ABI boundary).
- `runvil-engine-types::event::*` constant names (serialized event names).
- `runvil-engine`, `runvil-harness`, and `runvil-host` facade re-exports (they follow their source crates automatically once renamed).

*2027-01-01 05:25 - gemini-helium*
