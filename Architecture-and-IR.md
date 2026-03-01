# Architecture & Intermediate Representation (IR)

`adk-fluent` decouples the fluent builder API from Google ADK through an **Intermediate Representation (IR)**. 

When you write a fluent pipeline, you aren't directly constructing ADK agents. Instead, you are building an immutable, introspectable syntax tree.

## The Compilation Pipeline

```text
[ Fluent Chain ]  ──to_ir()──>  [ Frozen Dataclass IR Tree ]  ──to_app()──>  [ Native ADK App ]
```

## Why an IR?

1. **Introspection**: You can analyze the graph *before* execution to infer context dependencies, event visibility, and type contracts.
2. **Pluggable Backends**: You can compile the exact same fluent code to ADK, to a Mermaid diagram string, or to an A2A (Agent-to-Agent) deployment manifest.
3. **Immutability**: IR nodes are frozen dataclasses, making them perfectly safe to cache, clone, and traverse.

## Builder to Node Mapping

Every builder maps to an IR node type:

| Builder | IR Node | ADK Target |
|---------|---------|----------|
| `Agent` | `AgentNode` | `LlmAgent` |
| `Pipeline` / `>>` | `SequenceNode` | `SequentialAgent` |
| `FanOut` / `\|` | `ParallelNode` | `ParallelAgent` |
| `Loop` / `*` | `LoopNode` | `LoopAgent` |
| `>> fn` | `TransformNode` | `FnAgent` (custom) |
| `tap(fn)` | `TapNode` | `TapAgent` (custom) |
| `a // b` | `FallbackNode` | `FallbackAgent` (custom) |
| `race(a, b)` | `RaceNode` | `RaceAgent` (custom) |
| `gate(pred)` | `GateNode` | `GateAgent` (custom) |
| `Route(...)` | `RouteNode` | `_RouteAgent` (custom) |
| `dispatch(a)` | `DispatchNode` | Background fire-and-forget |
