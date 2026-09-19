# Architecture

TinyAgents is a provider-neutral agent harness for Rust plus a durable typed
state-graph runtime. Consumers depend directly on the focused crates they use;
there is no facade crate.

| Crate | Responsibility |
| --- | --- |
| `tinyagents-harness` | Model calls, tools, middleware, structured output, streaming, limits, caching, memory, and sub-agents |
| `tinyagents-graph` | Typed graph construction and execution, checkpoints, interrupts, subgraphs, orchestration, and observability |
| `tinyagents-registry` | Named models, tools, agents, graph descriptors, routers, reducers, and model metadata |
| `tinyagents-session` | Durable SQLite-backed session history and run ledger |
| `tinyagents-runtime` | Host-neutral stateful turns over the harness and append-only transcript seam |
| `tinyagents-tracing` | Shared opt-in tracing macros |

The harness owns nondeterministic provider and tool work. The graph owns
deterministic state movement and durability. The registry maps stable names to
host-approved capabilities. Session and runtime crates provide persistence and
turn sequencing without changing those boundaries.

A graph node may invoke an `AgentHarness`; the harness does not depend on the
graph and can run independently. Compiled graphs can embed other compiled
graphs, while harness agents can expose child agents as tools. Both preserve
run lineage, limits, cancellation, and observability.

## See also

- [Harness](Harness)
- [Graph Runtime](Graph-Runtime)
- [Registry](Registry)
- [Capabilities](Capabilities)
