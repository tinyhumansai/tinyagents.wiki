# Quick Start

This page covers the shortest path from checkout to a running TinyAgents graph.

## Install From Git

Until the crate is published, depend on the repository directly:

```toml
[dependencies]
tinyagents = { git = "https://github.com/tinyhumansai/rustagents" }
```

For local development inside this repository:

```toml
[dependencies]
tinyagents = { path = "." }
```

## Clone And Test

```sh
git clone git@github.com:tinyhumansai/rustagents.git
cd rustagents
cargo test
```

Useful local checks:

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo build --all-targets
cargo test
```

## Run The Local Graph Example

The local graph example does not need provider credentials:

```sh
cargo run --example basic_graph
```

It builds a two-node graph:

```mermaid
flowchart TD
    Start((START)) --> Agent[agent]
    Agent -->|needs_tool| Tool[tool]
    Tool --> Agent
    Agent -->|done| End((END))
```

The graph threads typed Rust state through each node, uses conditional routing
after the `agent` node, and exits when the state no longer needs the tool.

## Run An OpenAI-Backed Example

```sh
export OPENAI_API_KEY=...
cargo run --features openai --example openai_chat
```

Optional environment variables:

```sh
export OPENAI_MODEL=gpt-4.1-mini
export OPENAI_BASE_URL=https://api.openai.com/v1
```

The OpenAI feature also powers OpenAI-compatible providers through provider
specs and helper constructors. See [Providers](Providers).

## Repository Layout

- `src/graph/`: durable graph runtime.
- `src/harness/`: model, tool, middleware, event, usage, provider, and testkit
  primitives.
- `src/language/`: `.rag` parsing, compiling, and registry binding.
- `src/registry/`: capability catalog and model catalog.
- `examples/`: runnable examples.
- `docs/spec/`: contributor-facing system specification.
- `wiki/`: GitHub wiki source, tracked as a submodule.
