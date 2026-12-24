---
produced: 2026-12-23
title: A shared inference client and conversation format for Runvil Agent and Gateway
---

# One inference client for Runvil Agent and Gateway

**Proposal:** Make the Rust interface for a model call double as Runvil's native network protocol. The Agent and Gateway link the same inference crate. For a direct call, the Agent translates between Runvil and the model provider. For a Gateway call, the Agent sends the same request as JSON and the Gateway runs the same translator.

The design question is what information that interface must preserve. A conversation that looks complete to a reader can be missing something the model needs on its very next call.

## Why the second call can fail

Suppose a prompt asks Claude which version the project ships. Claude replies with three parts, called *blocks*. Here is the relevant part of an Anthropic Messages reply, with a stand-in signature:

```json
{
  "role": "assistant",
  "content": [
    {"type": "thinking", "thinking": "", "signature": "sig-A"},
    {"type": "text", "text": "I'll check VERSION."},
    {"type": "tool_use", "id": "toolu_7", "name": "read_file", "input": {"path": "VERSION"}}
  ]
}
```

Runvil reads the file. To get the answer, it sends Claude the conversation so far, including Claude's own reply, followed by the file contents. [Anthropic's replay rules](evidence/2026-11-22-conduct-research-openrouter-vendor-anthropic.md) can require all three blocks in order, even the one whose text is empty. The signature belongs to that block.

Runvil already speaks Anthropic's `/v1/messages` protocol. The loss happens **inside Runvil**:

- On the way out, `project_messages` and `DirectClient::complete` build an OpenAI Chat Completions request before choosing a provider. The Anthropic translator has to reconstruct blocks from separate text and tool-call fields.
- On the way back, `AnthropicStream` translates the reply into OpenAI-style pieces and drops the signature. Then `CompletionResult` offers a choice of `Text` **or** `ToolCalls`. The example contains both. The journal records that same choice.

Saving a signature on a tool call, as Runvil already does for Gemini, solves one case. It cannot tell us where two signed blocks sat among text and several calls.

## One crate, two routes

The [November proposal](2026-11-22-openrouter-universal-api-deep-dive.md) put translation in the Gateway. Direct calls need it too. Evolve `runvil-client` into the shared inference crate, provisionally called `runvil-inference`. Keep the provider translators in `runvil-providers`. Define the data types and broker trait in `runvil-types` and re-export them from the inference crate so a Rust application can use it independently of the Engine.

A *broker* is the object the Engine asks for one model reply. The Agent chooses between two implementations:

- **`DirectBroker`** selects a translator, builds the provider's native request, sends it using the local credentials and decodes the reply. The shared client handles HTTP, rate limits and retries.
- **`GatewayBroker`** serializes the request to `POST /v1/infer` and decodes Runvil's replies. The Gateway authenticates the caller, resolves the model name, applies policy and calls `DirectBroker` with its own credentials.

In both cases the Agent runs `read_file` and decides when to ask the model again. Adding a provider means implementing its translator once.

## The Rust conversation model

The shared description of a conversation is the *intermediate representation* (IR). Each message owns one ordered list of blocks. The text a script reads and the calls the Engine executes are views of that list. These are proposed Rust declarations, with constructors, serialization attributes and some supporting types omitted.

```rust
pub struct Message {
    pub role: Role,
    pub blocks: Vec<Block>,
    pub replay: Option<ProviderData>,
}

pub struct Block {
    pub kind: BlockKind,
    pub replay: Option<ProviderData>,
}

pub enum BlockKind {
    Text { text: String, citations: Vec<Citation> },
    Image(Image),
    Document(Document),
    Reasoning { text: Option<String> },
    ToolCall(ToolCall),
    ToolResult(ToolResult),
    Refusal { text: String },
    Opaque(ProviderData),
}

pub struct ProviderData {
    pub provider: ProviderId,
    pub format: String,
    pub payload: serde_json::Value,
}
```

There are three ways to represent a provider feature:

1. **Translate what Runvil understands.** A request to read a file becomes a `ToolCall` whether Claude calls it a `tool_use` or Gemini calls it a `functionCall`.
2. **Attach what the provider needs back.** The signature on Claude's thinking block goes in that block's `replay` field. Gemini can attach a signature to a different kind of block. The Engine preserves both in place.
3. **Preserve a whole block when only the provider understands it.** Anthropic's redacted thinking is an example. `Opaque` holds the original data in its original position. The translator accepts only recognized, size-limited formats and checks compatibility before sending them back.

```rust
pub enum Executor { Client, Provider }

pub struct ToolCall {
    pub id: String,
    pub name: String,
    pub arguments: serde_json::Map<String, serde_json::Value>,
    pub executor: Executor,
}

pub struct ToolResult {
    pub call_id: String,
    pub content: Vec<ResultPart>,
    pub is_error: bool,
}
```

The ID pairs each result with its call, even when several tools run in parallel. `ResultPart` allows a tool to return text and images together. `executor` tells the Engine which calls to run locally. A web search the provider already performed belongs in the history and must not run a second time.

## The broker contract

```rust
pub struct InferenceRequest {
    pub model: ModelId,
    pub messages: Vec<Message>,
    pub tools: Vec<ToolDefinition>,
    pub options: InferenceOptions,
    pub continuation: Option<Continuation>,
}

pub struct InferenceResponse {
    pub model: ModelId,
    pub output: Vec<Message>,
    pub stop_reason: StopReason,
    pub usage: Option<Usage>,
    pub continuation: Option<Continuation>,
}

pub trait InferenceBroker: Send + Sync {
    fn models(&self) -> BoxFuture<'static, Result<ModelCatalog, Error>>;
    fn supports_streaming(&self) -> bool;

    fn infer(
        &self,
        request: InferenceRequest,
        on_event: Option<EventSink>,
    ) -> BoxFuture<'static, Result<InferenceResponse, Error>>;
}
```

`options` describes this call: output limit, thinking budget, tool choice and response format. `output` is a list because OpenAI Responses can return several distinct items in one call. Each item keeps its identity in `Message.replay` and its own ordered blocks. `stop_reason` tells the caller whether the model finished, requested a tool or hit a limit.

`continuation` is a provider's handle for work stored on its servers, such as OpenAI's previous response ID. It belongs to a particular conversation history. Replacing earlier messages or changing providers can invalidate it. The broker can resend the full history when that is sufficient, or report which feature prevents continuation.

The existing `harness-client` adapter connects the Harness's `chat` method to `infer`. The round ID and callback stay local. The richer reply must reach the Engine and journal intact.

## What crosses the network

Here is the proposed **second** request to `POST /v1/infer`. The Agent has read `VERSION` and appended the result. On the direct route the same data goes straight to `DirectBroker` as an `InferenceRequest`.

```json
{
  "model": "claude",
  "messages": [
    {"role": "user", "blocks": [
      {"type": "text", "text": "Which version do we ship?"}
    ]},
    {"role": "assistant", "blocks": [
      {"type": "reasoning", "text": "", "replay": {
        "provider": "anthropic", "format": "thinking.v1", "payload": {"signature": "sig-A"}
      }},
      {"type": "text", "text": "I'll check VERSION."},
      {"type": "tool_call", "executor": "client", "id": "toolu_7",
       "name": "read_file", "arguments": {"path": "VERSION"}}
    ]},
    {"role": "tool", "blocks": [
      {"type": "tool_result", "call_id": "toolu_7", "is_error": false,
       "content": [{"type": "text", "text": "1.4.0"}]}
    ]}
  ],
  "tools": [{
    "name": "read_file",
    "input_schema": {"type": "object", "properties": {"path": {"type": "string"}}, "required": ["path"]}
  }],
  "options": {"max_tokens": 4096, "thinking": {"type": "adaptive"}}
}
```

The Anthropic translator reconstructs the three original assistant blocks and puts the file contents in a `tool_result` block in the next user message. Gemini would put a `functionResponse` in a user message. Chat Completions would send a separate tool message. Only the translator needs to know these rules.

### Streaming the reply

```rust
pub type EventSink = Arc<dyn Fn(InferenceEvent) + Send + Sync>;

pub enum InferenceEvent {
    MessageStart { index: u32, role: Role },
    BlockStart { at: BlockIndex, kind: BlockType },
    BlockDelta { at: BlockIndex, piece: Delta },
    BlockEnd { at: BlockIndex },
    MessageEnd { index: u32 },
    Usage(Usage),
}
```

`BlockIndex` identifies the message and block a piece belongs to. The translator assembles the complete reply while the callback delivers live updates. A signature may arrive after the text. Tool arguments may arrive in fragments. The Engine dispatches tools only from the validated, finished reply.

The Gateway sends the same updates as server-sent events, followed by one complete `InferenceResponse` or an error. `GatewayBroker` forwards updates to the callback and returns the final result. This lets a caller ignore every live update and still get everything needed for the next call.

## What changes for Lua authors

An existing prompt with `read_file` available still looks like this:

```lua
messages:user("Which version do we ship?")
models.loop()
return messages[#messages].content
```

In this example `messages[2].content` is “I'll check VERSION.” and `messages[2].tool_calls[1].name` is `read_file`. The Rust-backed `messages` object retains the signed block too. A read-only `messages[2].blocks` view can expose ordered public content and citations to advanced scripts. Replay data stays private to Rust, and Lua's `meta` stays local.

The Engine still checks that each client tool call receives exactly one result. Each translator decides when it can safely join adjacent messages. The journal saves the ordered reply, including replay data. Compaction keeps a retained tool exchange together and invalidates any continuation that depended on a rewritten history.

## First implementation and acceptance test

Start with Anthropic Messages, Gemini and existing Chat Completions behavior. Keep `/v1/chat/completions` for compatibility. Version the new `/v1/infer` JSON contract so the Agent and Gateway can upgrade separately. If a route cannot preserve a required feature, report it before sending a damaged conversation.

Use a recorded Claude stream to run the example directly, through the Gateway and from a journal restored after the first reply. Compare the **next request received by a mock Anthropic server** in all three cases. It must contain the empty thinking block, its signature, the visible text, the call and the matching file result in order. Also test a Gemini signature on a different block and an ordinary Chat Completions prompt against its current request.

OpenAI Responses is the next test of item boundaries and continuation. Managing provider-hosted files, jobs and execution environments is separate work.

Confidence: high on the shared broker design because both routes already exist. Medium on cross-provider portability because some continuations depend on state only the original provider holds.
