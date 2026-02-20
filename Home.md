# 🌊 Welcome to adk-fluent

`adk-fluent` is a type-safe, fluent builder API for Google's Agent Development Kit (ADK). It lets you compose complex, multi-agent LLM systems with intuitive, chainable syntax, robust cross-channel contract checking, and intelligent code generation.

The expression graph is the product. ADK is the backend. The IR evolves with ADK automatically. Every cross-cutting concern — telemetry, evaluation, context — extends ADK's existing infrastructure rather than replacing it.

## 🚀 Quick Start

\`\`\`python
from adk_fluent import Agent
from adk_fluent._routing import Route

pipeline = (
    Agent("classifier")
        .model("gemini-2.5-flash")
        .instruct("Classify the user's intent.")
        .outputs("intent")
    >> Route("intent").eq("booking",
        Agent("booker")
            .model("gemini-2.5-flash")
            .instruct("Help the user book.")
    )
)

app = pipeline.to_app()
\`\`\`

## 📖 Key Concepts
* [Architecture & Intermediate Representation (IR)](Architecture-and-IR)
* [Context Engineering (C Module)](Context-Engineering-C-Module)
* [State Transforms (S Module)](State-Transforms-(S-Module))
* [Routing & Transfer Control](Routing-and-Control)
* [Evaluation Harness](Evaluation-Harness)
