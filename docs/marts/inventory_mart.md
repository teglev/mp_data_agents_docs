# Inventory Mart

## Purpose

This mart provides a unified inventory view across internal and marketplace locations.

## Grain

To be defined explicitly before implementation.

## Main Contents

Expected contents:

- current inventory by relevant location;
- inventory history;
- in-transit inventory;
- derived availability signals.

## MoySklad Inputs

The `MoySklad`-derived inputs for this mart are:

- `ms_stock_snapshot_by_sku_store_ts`;
- `ms_agat_available_stock_daily`;
- `ms_inventory_movement_ledger`;
- optional later-stage `ms_inventory_reconciliation_daily`.

For the seller's own main warehouse, the primary current inventory input is `ms_agat_available_stock_daily`.

The mart must preserve the difference between:

- observed stock snapshots;
- movement-ledger reconstruction;
- dated expected inbound inventory;
- undated expected inbound inventory.

The exact inbound aggregate contract is still blocked pending clarification of `MoySklad` procurement and goods-receipt workflows.

Only dated expected inbound inventory may participate in time-based replenishment projection once that inbound contract is finalized.

## Open Items

- final grain;
- location model;
- snapshot versus event strategy;
- reconciliation rules.
