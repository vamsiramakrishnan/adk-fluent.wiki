# The Codegen Pipeline

`adk-fluent` wraps ADK dynamically. Google ADK has 130+ different types of agents and builders, many with complex nested signatures. Hand-writing wrappers for each would lead to constant maintenance debt.

## How it works

The pipeline consists of three core Python scripts executed via `just`:

1. **`just scan` (`scripts/scanner.py`)**: 
   Inspects the installed `google-adk` package via reflection, extracts all Pydantic models, their fields, types, and defaults, and dumps the exact ground-truth to `manifest.json`.
2. **`just seed` (`scripts/seed_generator.py`)**:
   Reads `manifest.json` and creates a `seed.toml` file. This lets humans inject documentation aliases and overrides, blending human logic with machine truth.
3. **`just generate` (`scripts/generator.py`)**:
   Consumes `seed.toml` and `manifest.json` to write out completely type-safe `.py` runtime classes and `.pyi` stubs to `src/adk_fluent/`. It also generates unit test scaffolds automatically.

## Pipeline Architecture

```mermaid
graph TD
    A[installed google-adk] -->|scanner.py| B(manifest.json)
    B -->|seed_generator.py| C(seed.toml)
    D[seed.manual.toml] -->|merge| C
    B -->|generator.py| E[src/adk_fluent/*.py]
    C -->|generator.py| E
    B -->|generator.py| F[src/adk_fluent/*.pyi]
    C -->|generator.py| F
    B -->|generator.py| G[tests/generated/*.py]
```

## Running the Pipeline

If you update the codegen logic, re-run the pipeline to see your changes:

```bash
just generate
just typecheck
```

*Note: Run `just check-gen` to verify generated files are up-to-date. This regenerates and diffs against committed files -- if the diff is non-empty, the generated files need updating.*
