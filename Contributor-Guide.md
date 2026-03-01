# Contributor Guide

Welcome to the `adk-fluent` contributor guide! 

This repository relies heavily on code generation. If you're looking to modify the fluent API or add support for new ADK agents, you need to understand our generation pipeline. 

## The Golden Rule: The Codegen Trap
**Never manually edit files in `src/adk_fluent/` or `tests/generated/`.**
These files are completely erased and rewritten every time `just generate` is run.

To verify generated files are up-to-date, run `just check-gen`. This regenerates and diffs against committed files -- if the diff is non-empty, the generated files need updating.

## Adding a New Builder
If a new agent type is added to `google-adk`, here is how you expose it in the fluent API:

1. **Scan the new ADK version**:
   Ensure your local virtual environment has the latest `google-adk` version installed.
   Run: `just scan`
   *This updates `manifest.json` with the new Pydantic schema.*

2. **Add it to the Seed File**:
   Open `seeds/seed.manual.toml`. Add a configuration block for the new builder.
   ```toml
   [builders.NewAgent]
   source_class = "google.adk.agents.NewAgent"
   output_module = "new_agent"
   doc = "Fluent builder for the new ADK agent."
   
   [builders.NewAgent.aliases]
   config = "configuration_model"
   ```

3. **Generate**:
   Run `just generate`.
   The script will merge your manual seed with the manifest, emit `src/adk_fluent/new_agent.py`, create type stubs, and scaffold tests.

4. **Verify**:
   Run `just test` to verify the generated test scaffold passes.

5. **Full CI check**:
   Run `just ci` to run the full local CI pipeline (preflight + check-gen + test).

## Adding a "Hand-Written" Feature
If you need to add custom logic that isn't a direct 1:1 mapping to a Pydantic model (like the `C` module or the `S` module), you edit the `_` prefixed files in `src/adk_fluent/`.

* `src/adk_fluent/_base.py`: The `BuilderBase` class and workflow primitives.
* `src/adk_fluent/_transforms.py`: The `S` module.
* `src/adk_fluent/_context.py`: The `C` module.
* `src/adk_fluent/_visibility.py`: Event visibility inference.

These files are **not** overwritten by the generator. They are safe to edit.

