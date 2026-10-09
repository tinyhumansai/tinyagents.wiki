# Capabilities

An index of what each TinyAgents crate exposes, with a link to the page that
documents it. Start here, find the crate you need, and follow the link.

The workspace has no facade crate:
[Harness](Harness), [Graph runtime](Graph-Runtime), [Registry](Registry),
the task and orchestration crates (`tinyagents-tasks`,
`tinyagents-orchestration`), session, runtime, definition and live are separate
crates, plus [Providers](Providers) at the leaves and testkit/conformance
helpers for tests. See [Architecture](Architecture) for how they depend on each other.

## Harness — model calls, tools, control

| Capability | What it does | Where |
| --- | --- | --- |
| Agent loop | Default model→tool→model loop with run identity + limits | [Harness](Harness#the-agent-loop-agent_loop) |
| Provider-neutral model calls | One `ChatModel` trait; `ModelRequest`/`ModelResponse` across hosts | [Harness](Harness#provider-neutral-model-calls) |
| Model resolution & selection | `ModelRegistry` resolves a call via `ModelSelection`/capabilities | [Harness](Harness#provider-neutral-model-calls) |
| Typed tools | `Tool` trait with JSON schemas and a `ToolRegistry`; nested `call_tool` (off by default) | [Harness](Harness#typed-tools-tool) |
| Middleware hooks | before/after hooks around agent, model, and tool calls | [Harness](Harness#middleware-middleware) |
| Structured output | Extract a typed value via a provider-appropriate strategy | [Harness](Harness#structured-output-structured) |
| Streaming | Model-delta and event streaming through the loop | [Harness](Harness#streaming-stream) |
| Usage & cost | Token accounting and pricing roll-ups across the run tree | [Harness](Harness#usage-and-cost-cost) |
| Limits, retry, failover | Fail-closed caps, backoff, reason-aware failover, rate limiting | [Harness](Harness#limits-retry-fallback-limits-retry) |
| Response & prompt cache | Local response cache + provider prompt/KV-cache layout | [Harness](Harness#cache-cache) |
| Memory & embeddings | Thread memory, vector stores, retrievers | [Harness](Harness#memory-memory) |
| Sub-agents (agents as tools) | `tinyagents-orchestration`: `SubagentDriver`, spawn admission, job registry, completion routing | [Harness](Harness#sub-agents) |
| Steering | Typed runtime control (pause/resume/redirect, opt-in `SwitchModel`) of a running agent | [Harness](Harness#steering-steering) |
| Summarization | Context-window-aware transcript compaction | [Harness](Harness#summarization-summarization) |
| Events & run status | In-memory event spine (`TurnStarted`/`TurnCompleted`/`MessageAppended`, tool progress) + run status + typed `TerminalOutcome` | [Harness](Harness#events-and-observability-events-observability) |
| Durable observability | Journals, status stores, sinks, latency metrics | [Harness](Harness#events-and-observability-events-observability) |
| Testkit | Fakes, recorders, trajectory assertions | [Harness](Harness#testkit-testkit) |
| Loop detection | Staged nudge/warn/block/halt on stalled or repeating tool calls | [Harness](Harness#loop-detection-no_progress) |

## Graph runtime — durable typed workflows

| Capability | What it does | Where |
| --- | --- | --- |
| Nodes & edges | Named nodes wired by static/conditional edges over typed state | [Graph Runtime](Graph-Runtime#building-a-graph-graphbuilderstate-update) |
| Dynamic routing | `Command.goto` + routing precedence resolve next targets | [Graph Runtime](Graph-Runtime#routing-precedence) |
| `Send` fan-out (map-reduce) | Schedule nodes with per-invocation args for the map step | [Graph Runtime](Graph-Runtime#node-results-updates-commands-interrupts) |
| Reducers & channels | Merge branch updates deterministically; channel-per-field state | [Graph Runtime](Graph-Runtime#typed-state-reducers-and-channels) |
| Parallel fan-out | Run multi-node supersteps concurrently, folded in index order | [Graph Runtime](Graph-Runtime#parallel-fan-out) |
| Checkpoints & durability | Persist at superstep boundaries; in-memory/file/SQLite backends | [Graph Runtime](Graph-Runtime#checkpoints-durability-and-time-travel-tinyagents_graphcheckpoint) |
| Time travel | Read/fork/update state history against a checkpointer | [Graph Runtime](Graph-Runtime#checkpoints-durability-and-time-travel-tinyagents_graphcheckpoint) |
| Interrupts & resume | Human-in-the-loop pause and resume with a payload | [Graph Runtime](Graph-Runtime#interrupts-and-resume) |
| Subgraphs | Embed a compiled graph as a node | [Graph Runtime](Graph-Runtime#subgraphs-tinyagents_graphsubgraph) |
| Sub-agent nodes (deprecated) | Embed a harness agent as a graph node; use `SubagentDriver` instead | [Graph Runtime](Graph-Runtime#sub-agent-nodes-tinyagents_graphsubagent_node) |
| Recursion policy | Bound depth, per-node visits, and total steps for sub-agent/subgraph chains | [Graph Runtime](Graph-Runtime#nesting-limits-and-the-run-tree-tinyagents_graphrecursion) |
| Orchestration tools | Model-callable child-task supervision (`orchestrate_*`), task stores, detached-task registry, completion router; now in `tinyagents-tasks` | [Graph Runtime](Graph-Runtime#orchestration-tools-tinyagents_tasks) |
| Goals and todos | A durable `ThreadGoal` and a `TodoList` checklist, exposed as harness tools | [Goals and Todos](Goals-and-Todos) |
| Streaming & events | `GraphEvent`s + `StreamMode` projections | [Graph Runtime](Graph-Runtime#streaming-and-events-tinyagents_graphstream) |
| Durable graph observability | Journals, status store, latency metrics | [Graph Runtime](Graph-Runtime#durable-observability-tinyagents_graphobservability) |
| Topology export | JSON/Mermaid export of a graph's structure | [Graph Runtime](Graph-Runtime#topology-export-and-visualization-tinyagents_graphexport) |
| Graph testkit | Deterministic node doubles + graph assertions | [Graph Runtime](Graph-Runtime#testkit-tinyagents_graphtestkit) |

## Registry — named capability catalog

| Capability | What it does | Where |
| --- | --- | --- |
| Component identity | `ComponentId`/`ComponentKind`/`ComponentMetadata` describe capabilities | [Registry](Registry#component-identity-component) |
| Capability registry | Register/resolve models, tools, graphs, agents by name | [Registry](Registry#the-capability-registry-capability) |
| Bind `.rag` by name | Validate agent-authored `.rag` source against registered capabilities before it runs | [Registry](Registry#binding-rag-capabilities-by-name) |
| Model catalog | Offline pricing, context windows, capability facts | [Registry](Registry#the-model-catalog-catalog) |
| Model router | Declarative workload tiers mapped onto registered models with fallback chains | [Registry](Registry) |

## Expressive language `.rag`

| Capability | What it does | Where |
| --- | --- | --- |
| `.rag` blueprints (removed from `main`) | Historical: declarative workflow source; the language crate is no longer in the workspace | [Expressive Language (.rag)](Expressive-Language-RAG) |

## Providers — model backends at the leaves

| Capability | What it does | Where |
| --- | --- | --- |
| Offline mock model | Deterministic, network-free default build | [Providers](Providers#offline-by-default) |
| OpenAI + compatible hosts | One adapter for OpenAI and OpenAI-compatible endpoints (Anthropic compat, Ollama, DeepSeek, Groq, xAI, OpenRouter, Together, Mistral) | [Providers](Providers#provider-kinds-and-specs) |
| List available models | `OpenAiModel::list_models()` — runtime model discovery via `GET /models` | [Providers](Providers#4-discover-available-models) |
| Provider inference | Resolve a provider from a model string | [Providers](Providers#provider-selection-from-a-model-string) |
| Capability profiles | Reject impossible requests; pick capability-satisfying fallbacks | [Providers](Providers#capability-profiles-and-the-model-registry) |

## Session — durable history

| Capability | What it does | Where |
| --- | --- | --- |
| Session and message history | SQLite-backed (WAL + FTS5) sessions, messages, tool calls, cost metadata, parent/child lineage | `tinyagents-session` crate docs (`crates/tinyagents-session/README.md`) |
| Run ledger | Durable state for background agent/workflow execution | `tinyagents-session` crate docs |

## Testing — testkit & conformance

| Capability | What it does | Where |
| --- | --- | --- |
| Harness testkit | Scripted models, fake tools, trajectory asserts | [Harness](Harness#testkit-testkit) |
| Graph testkit | Node doubles + fluent graph assertions | [Graph Runtime](Graph-Runtime#testkit-tinyagents_graphtestkit) |
| Storage conformance | Reusable contracts for task stores and checkpointers | [Graph Runtime](Graph-Runtime#testkit-tinyagents_graphtestkit) |

## See also

- [Home](Home) — orientation and the crate overview.
- [Examples](Examples) — runnable end-to-end demonstrations.
- [Architecture](Architecture) — how the crates compose.
