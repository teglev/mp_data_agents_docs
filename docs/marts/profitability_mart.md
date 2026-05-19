# Profitability Mart

## Purpose

This mart provides profitability context for product evaluation and replenishment prioritization.

## Grain

To be defined explicitly before implementation.

## Main Contents

Expected contents:

- revenue;
- cost basis;
- margin or profit metrics;
- marketplace and legal-entity breakdown where required.

## MoySklad Inputs

The `MoySklad`-derived inputs for this mart are:

- `ms_actual_profitability_by_sku_period`;
- `stg.ms_commissioner_report_positions`;
- `ms_commissioner_sales_returns`;
- `ms_current_reference_cost_by_sku`.

Actual historical profitability must use factual sale cost from `MoySklad` profitability data.

Modeled profitability must use a separate current reference cost input and must not overwrite factual historical sale cost.

For `ms_actual_profitability_by_sku_period` and `ms_commissioner_sales_returns`, `marketplace` and `legal_entity` are mandatory dimensions rather than optional enrichment.

The mart must not infer marketplace or legal entity only from free-text document names at query time. Those mappings must come from curated mapping tables established earlier in the pipeline.

## Open Items

- final grain;
- period logic;
- source-of-truth for cost;
- treatment of returns and commissions.
