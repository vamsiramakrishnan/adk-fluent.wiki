# Context Engineering (The C Module)

In a multi-agent DAG, each agent has a different view of the world. ADK provides three independent communication channels (conversation history, session state, instruction templating) that developers typically manage manually.

**Context Engineering** (the `C` module) allows you to declaratively map those channels, transforming the context an agent sees.

## The Problem

\`\`\`python
pipeline = classifier.outputs("intent") >> booker.instruct("Intent is {intent}")
\`\`\`
By default, ADK appends the classifier's text to the conversation history. But `booker` *also* injects `{intent}` into its instruction prompt. The LLM sees the data twice, causing prompt pollution.

## The Solution

The `C` module defines exactly what conversation history is passed into the agent.

\`\`\`python
from adk_fluent import C

booker.context(C.user_only())
\`\`\`

### Core Primitives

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

### Usage

\`\`\`python
pipeline = (
    C.capture("user_msg")
    >> Agent("classifier").outputs("intent")
    >> Route("intent").eq("booking",
        Agent("booker")
            .instruct("Help book: {user_msg}. Found intent: {intent}")
            .context(C.none())
    )
)
\`\`\`
In this pipeline, `booker` takes `C.none()` because it is injected perfectly with state data.
