# Framework Comparison

How adk-fluent compares to LangGraph, CrewAI, and native ADK for common agent patterns.

## At a Glance

| Feature | LangGraph | CrewAI | Native ADK | adk-fluent |
|---------|-----------|--------|------------|------------|
| Lines per agent | 15-25 | 10-15 | 8-15 | 1-3 |
| Pipeline composition | StateGraph + edges | Crew sequential | SequentialAgent | `>>` operator |
| Parallel execution | Fan-out nodes + edges | Crew parallel | ParallelAgent | `\|` operator |
| Conditional routing | conditional_edges | N/A (LLM decides) | Custom BaseAgent | `Route()` builder |
| Loops | Conditional back-edges | N/A | LoopAgent | `* N` or `* until()` |
| Typed output | Pydantic via output_parser | Pydantic | output_schema | `@ Schema` |
| Built-in testing | No | No | No | `.mock()`, `.test()` |
| Visualization | LangGraph Studio | No | No | `.explain()`, Mermaid |
| Result type | LangGraph Runnable | CrewOutput | ADK Agent | ADK Agent (native) |

## Document Processing Pipeline

A contract review system: extract terms, analyze risks, summarize.

### LangGraph (~35 lines)

```python
class ContractState(TypedDict):
    document: str
    terms: str
    risks: str
    summary: str

def extract_terms(state): ...
def analyze_risks(state): ...
def summarize(state): ...

graph = StateGraph(ContractState)
graph.add_node("extract", extract_terms)
graph.add_node("analyze", analyze_risks)
graph.add_node("summarize", summarize)
graph.add_edge(START, "extract")
graph.add_edge("extract", "analyze")
graph.add_edge("analyze", "summarize")
graph.add_edge("summarize", END)
app = graph.compile()
```

### adk-fluent (1 expression)

```python
from adk_fluent import Agent

extractor = Agent("extractor", "gemini-2.5-flash").instruct("Extract key terms.")
analyst = Agent("analyst", "gemini-2.5-flash").instruct("Analyze legal risks.")
summarizer = Agent("summarizer", "gemini-2.5-flash").instruct("Write executive summary.")

pipeline = extractor >> analyst >> summarizer
```

[Cookbook example →](https://github.com/vamsiramakrishnan/adk-fluent/blob/master/examples/cookbook/04_sequential_pipeline.py)

## Multi-Source Research with Quality Loop

Decompose a query, search 3 sources in parallel, synthesize, review in a loop.

### LangGraph (~55 lines)

```python
class ResearchState(TypedDict):
    query: str
    web_results: str
    academic_results: str
    news_results: str
    synthesis: str
    quality_score: float

def analyze_query(state): ...
def search_web(state): ...
def search_academic(state): ...
def search_news(state): ...
def synthesize(state): ...
def review_quality(state): ...
def should_continue(state):
    return "revise" if state["quality_score"] < 0.85 else "report"

graph = StateGraph(ResearchState)
graph.add_node("analyze", analyze_query)
# ... 8 add_node calls, 10+ add_edge calls
graph.add_conditional_edges("review", should_continue)
app = graph.compile()
```

### adk-fluent (1 expression)

```python
research = (
    analyzer
    >> (web | papers | news)
    >> synthesizer
    >> (reviewer >> reviser) * until(lambda s: s["quality_score"] >= 0.85)
    >> writer @ ResearchReport
)
```

[Cookbook example →](https://github.com/vamsiramakrishnan/adk-fluent/blob/master/examples/cookbook/55_deep_research.py)

## Customer Support Triage

Classify customer intent and route to the right specialist.

### LangGraph (~45 lines)

```python
class SupportState(TypedDict):
    message: str
    intent: str
    response: str

def classify(state): ...
def handle_billing(state): ...
def handle_technical(state): ...
def route_intent(state):
    return state["intent"]

graph = StateGraph(SupportState)
graph.add_node("classify", classify)
graph.add_node("billing", handle_billing)
graph.add_node("technical", handle_technical)
graph.add_node("general", handle_general)
graph.add_conditional_edges("classify", route_intent, {...})
app = graph.compile()
```

### adk-fluent (1 expression)

```python
from adk_fluent import Agent, S, C
from adk_fluent._routing import Route

support = (
    S.capture("message")
    >> classifier
    >> Route("intent")
        .eq("billing", billing)
        .eq("technical", technical)
        .otherwise(general)
)
```

[Cookbook example →](https://github.com/vamsiramakrishnan/adk-fluent/blob/master/examples/cookbook/56_customer_support_triage.py)

## When to Use Each

### Use LangGraph when
- You need fine-grained control over graph execution and state transitions
- Your workflow has complex conditional paths beyond sequential/parallel/routing
- You want LangGraph Studio for visual debugging
- You're in the LangChain ecosystem

### Use CrewAI when
- You want role-based agent personas with rich backstories
- Your workflow is primarily sequential with LLM-driven delegation
- You prefer a higher-level abstraction over graph construction

### Use native ADK when
- You need custom `BaseAgent` subclasses with `_run_async_impl`
- You're building framework-level tooling around ADK
- You need direct access to ADK internals not exposed through builders

### Use adk-fluent when
- You want the shortest path from idea to working agent topology
- You need declarative pipelines, fan-out, loops, and routing
- You want `.mock()` and `.test()` for deterministic testing without API calls
- You want native ADK objects compatible with `adk web`, `adk run`, and `adk deploy`
