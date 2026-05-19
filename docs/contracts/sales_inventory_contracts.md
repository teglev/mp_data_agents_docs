# Sales And Inventory Contracts

## Purpose

This document defines the canonical meaning of sales and inventory entities used by the system.

## Sales

The project must distinguish between:

- order;
- purchased sale;
- cancellation;
- return.

`Order` is the canonical operational demand entity.

An `order` is a customer order created in the source system and tracked through its lifecycle.

Different marketplaces may use different status names, but those statuses must be normalized in processed data into a unified status model.

At minimum, the unified model must distinguish:

- in progress or in transit order;
- cancelled order;
- purchased order;
- returned order.

`Sale` is not a separate raw event type.

`Sale` is an `order` in the status `purchased`.

For replenishment logic, the base sales fact is `sale`, but the system must store and process the broader `order` lifecycle.

This means:

- all meaningful `order`s must be collected and stored;
- replenishment demand logic uses `sale`;
- historical operational reconstruction may depend on the full `order` state history.

For sales analysis and replenishment logic, `sale` must be assigned to the order date rather than to the later purchase confirmation date.

At the same time, the system must preserve multiple timestamps for the same `order`.

At minimum, the model must support:

- order creation date;
- shipment date;
- payment or purchase date.

The order date is the primary business date for demand analysis, but all relevant dates must remain available in the processed model.

## Returns

`Return` must be treated as a business concept distinct from cancellation.

Cancellation means the order did not become a completed sale.

Return means the item was purchased and later came back through a reverse flow.

At the current stage, the project must not assume that returns are represented the same way across all systems.

Possible representations may include:

- an order reaching a returned status;
- a separate return entity;
- a separate reverse movement in the internal system.

For example, `MoySklad` may represent the relevant flow through separate events rather than order statuses.

The final technical return model must therefore be defined source by source.

Until that source review is completed, the contract only fixes the business distinction:

- cancellation is not a sale;
- return is a reversal after sale.

## Inventory

The project must distinguish between:

- current inventory;
- historical inventory;
- in-transit inventory.

The inventory model must also distinguish between location contexts.

At minimum, the canonical model must separate:

- inventory on the seller's own warehouse;
- inventory on marketplace warehouses.

At the same time, replenishment logic must be able to use a consolidated inventory view across all relevant locations for the same internal `SKU`.

This means location-level inventory remains distinguishable in the model, but replenishment calculation may aggregate relevant inventory across locations into a unified current inventory position.

`In-transit inventory` is a first-class system entity and must not be hidden inside derived calculations.

`In-transit inventory` may exist before an arrival date is known.

At the current stage, the contract must allow at least two business states for in-transit inventory:

- expected inbound with no arrival date;
- inbound with a known expected arrival date.

In practical terms, this corresponds to a transition such as:

- no arrival date assigned;
- arrival date assigned and shipment considered en route.

This distinction is important because replenishment logic can use dated inbound inventory differently from undated expected inbound inventory.

Undated expected inbound inventory must remain visible as reference information in reports.

However, inbound inventory with no known arrival date must not affect inventory projection or replenishment calculation.

Only inbound inventory with a usable expected arrival date may participate in time-based replenishment projection.

At the current stage, these three inventory concepts are sufficient for the canonical model.

No broader inventory taxonomy is required before implementation of the first replenishment flow.

## Historical Inventory

`Historical inventory` must be treated as a distinct analytical construct rather than assumed to exist directly in all source systems.

At the current stage, the project needs two different mechanisms:

1. Capture current reality through regular inventory snapshots.
2. Reconstruct historical inventory where direct history is not available.

For current-state tracking, the base approach is daily snapshots of inventory state.

For example, a daily warehouse snapshot can show whether a `SKU` was in stock on a given date.

At the current stage, the contract fixes the daily snapshot principle without locking the exact snapshot timestamp.

For historical reconstruction, the approach may differ by source.

`MoySklad` may support more direct daily stock history capture.

Marketplace warehouse inventory often does not provide reliable historical daily balances, so historical stock for marketplace locations may need to be reconstructed indirectly.

This means the contract must distinguish between:

- observed inventory history from stored snapshots;
- reconstructed inventory history derived from available source events and logic.

The exact reconstruction method must be defined source by source.

## Implementation Staging

Daily snapshots are the target operating model for observed inventory history.

However, the project may initially rely on reconstructed or calculated inventory history before a stable cloud-based snapshot process is in place.

This means early implementations may temporarily depend more heavily on calculated history, while preserving the contract goal of moving to regular observed snapshots later.

## Key Modeling Rules

- sales velocity must be calculated against in-stock days;
- inventory history must support time-based projection;
- marketplace and internal inventory contexts must remain distinguishable.

## Open Items

- final status mapping by source;
- final event grain;
- whether order status history is stored as snapshots, events, or both;
- final return modeling by source;
- final historical inventory reconstruction method by source;
- reconciliation logic across systems.
