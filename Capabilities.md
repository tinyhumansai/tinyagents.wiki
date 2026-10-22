# Capabilities

| Capability | Owner |
| --- | --- |
| Provider-neutral model calls and tool loops | [`tinyagents-harness`](Harness) |
| Middleware, limits, retries, and caching | [`tinyagents-harness`](Harness) |
| Structured output and typed tool schemas | [`tinyagents-harness`](Harness) |
| Model, tool, and agent catalogs | [`tinyagents-registry`](Registry) |
| Per-thread goals and ordered todos | [`tinyagents-harness-tools`](Goals-and-Todos) |
| Durable transcripts and run history | [`tinyagents-session`](Development) |
| Detached sub-agent jobs, cancellation, and steering | [`tinyagents-orchestration`](Harness) |
| Host-neutral stateful turns | [`tinyagents-runtime`](Development) |

Hosts retain authentication, authorization, persistence selection, sandboxing,
and product presentation.
