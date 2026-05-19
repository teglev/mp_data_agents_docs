# Replenishment Mart

## Purpose

This mart provides the analytical base for replenishment recommendations.

## Grain

Target grain at the first stage:

- one row per internal `SKU` per calculation scenario.

The MVP mart is a consolidated recommendation view.

It must not use marketplace or legal entity as part of the final output grain.

Marketplace and legal-entity data may contribute to the calculation, but the final mart row represents the consolidated replenishment position of the internal `SKU` for the selected scenario.

## Main Contents

The mart should eventually include:

- scenario parameters;
- current inventory;
- sales velocity used in projection;
- projected inventory at arrival date;
- target need;
- recommended purchase quantity;
- profitability context;
- `priority_score`;
- recommendation status.

The mart should not be limited to final recommendation labels.

It should also preserve the main calculation context required to explain how the recommendation was produced.

At minimum, this includes:

- selected planning horizon;
- planned replenishment arrival date;
- current inventory position;
- relevant dated in-transit context where available;
- sales velocity used for stock reduction in the projection.

At the current stage, current inventory in the mart should be stored as one consolidated inventory value per `SKU` for the selected scenario.

Projected inventory at replenishment arrival should also be stored as one final projected value per `SKU` for the selected scenario.

The mart does not need to store the full day-by-day projection path at the current stage.

`Target need` should be stored as one final demand value for the selected period.

At the current stage, the mart does not need to preserve a separate internal breakdown of `target need` components.

`Profitability context` in the mart should remain minimal at the first stage.

The mart should include only the key profitability fields required for recommendation logic and explanation, rather than the full detailed sales economics model.

Only replenishment-eligible `SKU`s should enter the replenishment mart.

`SKU`s excluded from replenishment by master-data rule, such as `TX` variants, must not appear in this mart.

At the current stage, no separate explicit `out-of-stock risk` field is required in the mart.

This risk is considered sufficiently represented through projected inventory and the final recommendation output.

The mart should follow an explainable and decomposable design.

This means the user should be able to see not only the final recommendation result, but also the main components from which the result was derived.

For sales velocity, the mart should eventually preserve both:

- the final sales velocity used in projection;
- the main intermediate components used to derive it, such as seasonal, base, and recent components.

## Dependencies

Depends on:

- canonical `SKU` model;
- sales and inventory contracts;
- replenishment contract;
- source data from marketplaces and internal systems.

The first `MoySklad`-derived dependencies are:

- `ms_sku_assortment_map`;
- `ms_agat_available_stock_daily`;
- `ms_actual_profitability_by_sku_period`;
- `ms_current_reference_cost_by_sku`.

The exact `MoySklad` inbound aggregate contract remains blocked pending clarification of procurement and goods-receipt workflows.

The replenishment mart may use `MoySklad` marketplace-side commissioner flows as supporting history, but fresh marketplace warehouse availability must still come from marketplace APIs according to the inventory source-of-truth rule.

## Open Items

- final field list;
- scenario parameter handling;
- refresh logic;
- history retention strategy.
