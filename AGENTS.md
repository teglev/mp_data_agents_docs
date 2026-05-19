# AGENTS.md

## Mission

Build a decision-support system for marketplace operations centered on the internal `SKU`.

The first priority is replenishment recommendations that improve capital turnover, support in-stock availability, and avoid excess inventory.

## Default Reading Order

Before making changes, read in this order:

1. [README.md](/Users/pavelteglev/Desktop/popculture/README.md)
2. [docs/core/product_brief.md](/Users/pavelteglev/Desktop/popculture/docs/core/product_brief.md)
3. [docs/core/system_scope.md](/Users/pavelteglev/Desktop/popculture/docs/core/system_scope.md)
4. [docs/core/replenishment_logic.md](/Users/pavelteglev/Desktop/popculture/docs/core/replenishment_logic.md)

Then read the specific file inside:

- `docs/sources/` for source behavior;
- `docs/contracts/` for canonical definitions;
- `docs/marts/` for mart design;
- `docs/reports/` for user-facing outputs.

## Required Workflow

Follow this order:

1. Understand the relevant existing docs.
2. If business logic is missing or ambiguous, update docs first.
3. Only then implement code, SQL, schemas, or pipelines.
4. Keep docs and implementation aligned in the same change.

## Documentation Routing Rules

Use:

- `docs/core/` for project boundaries, product logic, and roadmap
- `docs/sources/` for external system behavior and extraction constraints
- `docs/contracts/` for canonical definitions, entity semantics, and calculation rules
- `docs/marts/` for analytical output models
- `docs/reports/` for decision-ready user outputs

Do not place implementation details in `docs/core/` unless they affect system boundaries or product behavior.

## Non-Negotiable Rules

- Do not invent business semantics in code without documenting them.
- Do not change the meaning of `SKU`, inventory, sales, returns, profitability, or recommendation status implicitly.
- Do not create a mart before its contract is defined.
- Do not create a report before its source mart and decision purpose are defined.
- Keep recommendation logic explainable.

## Definition Of Done

A change is complete only when:

- the relevant docs are updated;
- the implementation matches the docs;
- the output contract remains understandable and traceable.
