# TinyAgents

TinyAgents is a provider-neutral Rust agent harness for model calls, tools,
middleware, structured output, streaming, retries, caching, and usage tracking.
It is organized as focused crates so hosts can compose the runtime with their
own authentication, persistence, and product policy.

## Crates

- [`tinyagents-harness`](https://github.com/tinyhumansai/tinyagents/tree/main/crates/tinyagents-harness) — model and tool loop, providers, middleware, runtime, and event APIs.
- [`tinyagents-harness-tools`](https://github.com/tinyhumansai/tinyagents/tree/main/crates/tinyagents-harness-tools) — goals, todos, skills, time, clarification, and reusable tool implementations.
- [`tinyagents-registry`](https://github.com/tinyhumansai/tinyagents/tree/main/crates/tinyagents-registry) — named models, tools, agents, and capability metadata.
- [`tinyagents-session`](https://github.com/tinyhumansai/tinyagents/tree/main/crates/tinyagents-session) — transcripts, session history, and run ledger.
- [`tinyagents-orchestration`](https://github.com/tinyhumansai/tinyagents/tree/main/crates/tinyagents-orchestration) — detached sub-agent work and lifecycle controls.

Start with the [Quick Start](Quick-Start), then see the
[Harness](Harness), [Goals and Todos](Goals-and-Todos), and
[Development](Development) pages.
