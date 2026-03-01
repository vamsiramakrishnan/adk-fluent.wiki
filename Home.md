# adk-fluent

A fluent builder API for Google's Agent Development Kit (ADK). Compose multi-agent systems with chainable syntax, operator algebra, and zero-cost abstractions.

## Quick Start

```python
from adk_fluent import Agent

# One line to create, one line to run
agent = Agent("helper", "gemini-2.5-flash").instruct("You are a helpful assistant.")
print(agent.ask("What is the capital of France?"))
# => The capital of France is Paris.
```

For ADK integration, `.build()` returns native ADK objects:

```python
from adk_fluent import Agent
from adk_fluent._routing import Route

pipeline = (
    Agent("classifier", "gemini-2.5-flash")
        .instruct("Classify the user's intent.")
        .writes("intent")
    >> Route("intent").eq("booking",
        Agent("booker", "gemini-2.5-flash")
            .instruct("Help the user book.")
    )
).build()
```

## Key Concepts

* [Getting Started](Getting-Started)
* [Expression Algebra](Expression-Algebra)
* [Builder Mechanics](Builder-Mechanics)
* [Context Engineering (C Module)](Context-Engineering-C-Module)
* [State Transforms (S Module)](State-Transforms-(S-Module))
* [Routing & Control](Routing-and-Control)
* [Framework Comparison](Framework-Comparison)

## Resources

* [Cookbook Directory](Cookbook-Directory) -- 66 executable examples
* [API Reference](https://vamsiramakrishnan.github.io/adk-fluent/)
* [GitHub Repository](https://github.com/vamsiramakrishnan/adk-fluent)
