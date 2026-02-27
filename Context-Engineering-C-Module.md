# Context Engineering (The C Module)

In a multi-agent DAG, each agent has a different view of the world. ADK provides three independent communication channels (conversation history, session state, instruction templating) that developers typically manage manually.

**Context Engineering** (the `C` module) allows you to declaratively map those channels, transforming the context an agent sees.

## The Problem

```python
pipeline = classifier.outputs("intent") >> booker.instruct("Intent is {intent}")
```
By default, ADK appends the classifier's text to the conversation history. But `booker` *also* injects `{intent}` into its instruction prompt. The LLM sees the data twice, causing prompt pollution.

## The Solution

The `C` module defines exactly what conversation history is passed into the agent.

```python
from adk_fluent import C

booker.context(C.user_only())
```

## Primitives Reference

### Core (Phase A)

| Transform | Description |
|---|---|
| `C.default()` | Full conversation history (ADK default) |
| `C.none()` | No conversation history; context purely from state/instruction |
| `C.user_only()` | Only user messages (strips intermediate agent text) |
| `C.from_agents("a", "b")` | Include outputs from named agents + user |
| `C.exclude_agents("a")` | Full history minus named agents |
| `C.window(n=5)` | The last N turns |
| `C.from_state("key")` | Read context directly from state keys |
| `C.capture("key")` | Bridge user messages into session state |

### Selection & Compression (Phase B)

| Transform | Description |
|---|---|
| `C.select(author="user")` | Filter events by author, role, or custom predicate |
| `C.recent(n=10)` | Keep only the N most recent events |
| `C.compact()` | Merge consecutive same-author events into single blocks |
| `C.dedup()` | Remove exact-duplicate events |
| `C.truncate(max_tokens=2000)` | Hard-truncate events to a token budget |
| `C.project(*keys)` | Keep only named fields from structured event data |
| `C.fit(max_tokens=4000)` | Smart budget fitting (truncate strategy by default) |
| `C.fresh(max_age_seconds=300)` | Drop events older than a time threshold |
| `C.redact(*patterns)` | Regex-based PII/secret redaction |

### LLM-Powered (Phase C)

| Transform | Description |
|---|---|
| `C.summarize(scope="all")` | LLM-powered summarization with scope filtering (`"all"`, `"user"`, `"tool_results"`) |
| `C.relevant(query="...", top_k=5)` | LLM-scored relevance ranking; keeps the top-K most relevant events |
| `C.extract(schema={...}, key="k")` | Extract structured data from events into session state via JSON schema |
| `C.distill(key="facts")` | Extract atomic facts from conversation into session state |
| `C.validate(checks=("completeness",))` | Multi-check validation: `completeness`, `freshness`, `token_efficiency`, `contradictions` |
| `C.dedup(strategy="semantic")` | LLM-powered semantic deduplication (vs default `"exact"`) |
| `C.fit(strategy="cascade")` | Multi-stage budget fitting: compact, dedup, truncate, summarize, hard-truncate |

## Composition

C atoms compose with Python operators to build pipelines:

```python
# Combine blocks side-by-side with +
context = C.user_only() + C.from_state("notes")

# Pipe one transform into another with |
context = C.window(20) | C.compact() | C.summarize()
```

`+` creates a **CComposite** (runs all blocks, concatenates results). `|` creates a **CPipe** (runs the source, feeds output through the transform).

### Composition Example

```python
from adk_fluent import Agent, C

# A research agent gets: last 20 events, compacted and deduplicated,
# plus any extracted facts from state
researcher = (
    Agent("researcher")
    .model("gemini-2.5-flash")
    .instruct("Research the topic using provided context.")
    .context(
        (C.window(20) | C.compact() | C.dedup())
        + C.from_state("facts")
    )
)
```

### LLM-Powered Example

```python
# Summarize tool results, extract key entities, validate completeness
analyst = (
    Agent("analyst")
    .instruct("Analyze the data.")
    .context(
        C.summarize(scope="tool_results")
        + C.extract(schema={"entities": "list[str]"}, key="entities")
        + C.validate(checks=("completeness", "contradictions"))
    )
)

# Smart budget fitting: tries compact -> dedup -> truncate -> summarize
concise = (
    Agent("concise")
    .context(C.fit(max_tokens=2000, strategy="cascade"))
)
```

## Usage

```python
pipeline = (
    C.capture("user_msg")
    >> Agent("classifier").save_as("intent")
    >> Route("intent").eq("booking",
        Agent("booker")
            .instruct("Help book: {user_msg}. Found intent: {intent}")
            .context(C.none())
    )
)
```
In this pipeline, `booker` takes `C.none()` because it is injected perfectly with state data.
