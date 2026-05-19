# Popculture

## Purpose

This project builds a decision-support system for a marketplace seller operating across multiple channels, legal entities, and warehouses.

The first product focus is replenishment recommendations at the internal `SKU` level.

The system should help answer:

- what should be purchased now;
- in what quantity;
- with what priority;
- under limited capital and changing inventory dynamics.

## Product Flow

The core project flow is:

`sources -> contracts -> marts -> reports -> business decision`

Where:

- `sources` define what data can be collected from external systems;
- `contracts` define canonical business meaning and calculation rules;
- `marts` define analytical output layers;
- `reports` define user-facing decision artifacts.

## Current Scope

The current project scope is documented in:

- [docs/core/product_brief.md](/Users/pavelteglev/Desktop/popculture/docs/core/product_brief.md)
- [docs/core/system_scope.md](/Users/pavelteglev/Desktop/popculture/docs/core/system_scope.md)
- [docs/core/replenishment_logic.md](/Users/pavelteglev/Desktop/popculture/docs/core/replenishment_logic.md)

## Documentation Structure

- `docs/core/` product frame, boundaries, and roadmap
- `docs/sources/` source-system documentation
- `docs/contracts/` canonical entities, semantics, and decision contracts
- `docs/marts/` analytical marts
- `docs/reports/` user-facing reports and outputs

## Working Principle

This project follows a `document first, then build` approach.

Before implementing new logic, the relevant behavior must be documented in the appropriate project documents.
