# Registry

The registry (`crates/tinyagents-registry/`) is the named capability catalog.
Models, tools, agents, graph descriptors, routers, reducers, and stores are
registered under stable names rather than hidden in process-global state.

`CapabilityRegistry<State>` stores executable model and tool handles,
declarative agent definitions, and metadata for descriptor-only component
kinds. Registrations are partitioned by `ComponentKind`, so the same string can
name a model and a tool without collision. Aliases are also kind-scoped.

The main operations are:

- `register_model`, `register_tool`, and `register_agent` for typed values;
- `register_router`, `register_reducer`, and `register_descriptor` for named
  descriptors;
- `model`, `tool`, and `agent` for typed lookup;
- `has`, `names`, `names_including_aliases`, and `metadata` for discovery;
- `to_model_registry` and `to_tool_registry` for harness handoff;
- `snapshot` and `diagnostics` for serializable introspection.

The registry also includes an offline `ModelCatalog` for model prices, context
windows, and capability facts, plus `ModelRouter` for workload aliases and
ordered fallback chains.

Cargo feature: `tracing` only.

## See also

- [Architecture](Architecture)
- [Harness](Harness)
- [Graph Runtime](Graph-Runtime)
