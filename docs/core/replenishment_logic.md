# Replenishment Logic

## Purpose

This document defines how the replenishment recommendation engine works.

Its goal is to translate the product scope into a concrete decision model that can answer which SKUs should be purchased, in what quantity, and with what priority.

## 1. Decision Question

### Core Decision

The replenishment engine must determine which `SKU`s should be purchased now, in what quantity, and with what priority over the selected planning horizon.

### Optimization Goal

The optimization goal is to maximize expected profit and capital turnover while keeping inventory lean and avoiding out-of-stock.

### Recommendation Level

At the first stage, the recommendation must be produced at the `SKU` level and presented in a consolidated business view.

## 2. Inputs

### Required Source Data

The replenishment engine must use at least the following required source data:

- current inventory;
- historical inventory;
- orders by status;
- in-transit shipments;
- historical profitability data.

### Scenario Parameters

At the first stage, the replenishment scenario must support at least the following input parameters:

- planning horizon;
- expected arrival date or replenishment lead time.

### Constraints

No additional hard constraints are fixed at this stage.

Additional constraints such as supplier rules, MOQ, purchase multiples, or budget limits may be introduced later as separate extensions.

## 3. Sales Velocity Logic

### Base Sales Fact

The base sales fact for replenishment logic is orders that are interpreted as actually purchased by the customer.

The exact status name may differ across source systems and marketplaces, but the business meaning must remain the same.

### Time Reference

Sales used in replenishment logic must be assigned to the order date rather than to the final purchase confirmation date.

### In-Stock Day Handling

Sales velocity must be calculated only over days when the SKU was actually in stock.

### Seasonality Handling

At the first stage, the model must distinguish the New Year season (`December-January`) from the normal season.

### Recent Trend Handling

Recent trend handling must be calibrated empirically after historical data is collected and tested on real scenarios.

## 4. Inventory Projection Logic

### Current Inventory

Current inventory must be assembled from the relevant source depending on location type, with `MoySklad` used for the main warehouse and marketplace APIs used for marketplace warehouses.

### In-Transit Shipments

In-transit shipments must be modeled as explicit incoming inventory events with quantity and expected arrival date.

### Projected Inventory at Arrival Date

Projected inventory at arrival date must be calculated as a time-based inventory projection that applies expected sales and inbound shipments in chronological order up to the target arrival date.

### Out-of-Stock Risk

Out-of-stock risk exists when projected inventory reaches zero before the target replenishment arrives.

## 5. Replenishment Need Logic

### Target Need

Target need is the expected demand over the selected target period.

### Recommended Purchase Quantity

Recommended purchase quantity is the target need minus the projected inventory available at the start of that period, which is the projected inventory at replenishment arrival.

### Minimum Recommendation Conditions

Recommended purchase quantity must not be negative.

If projected inventory at replenishment arrival is greater than or equal to target need, recommended purchase quantity must be `0`.

## 6. Prioritization Logic

### Priority Score

At the current stage, `priority_score` should be treated as a function of the following factors:

`priority_score = f(expected_profit, profitability_ratio, expected_sales, recommended_purchase_quantity, purchase_cost)`

The exact formula must be defined later based on real historical data and empirical testing.

### Recommendation Status

At the first stage, the recommendation status must use a simple practical classification:

- `buy first priority`;
- `buy second priority`;
- `do not buy`.

## 7. Recommendation Output

### Output Entity

The replenishment engine must produce a full recommendation table covering the full SKU universe included in the scenario.

### Minimum Output Fields

The minimum output fields for each `SKU` must include:

- `SKU`;
- current inventory;
- projected inventory at replenishment arrival;
- target need for the selected period;
- recommended purchase quantity;
- `priority score`;
- recommendation status;
- explanation metrics.

### Explanation Metrics

The exact explanation metrics are intentionally left open at this stage and will be defined later after historical data is collected and tested.

The output must include not only recommended SKUs, but also SKUs that were evaluated and explicitly not recommended for purchase.

This is required so that the user can clearly distinguish between:

- a SKU that was intentionally not recommended;
- a SKU that was missing from the calculation.

## 8. Open Questions

The main open questions at the current stage are:

- the exact sales velocity model;
- the exact recent trend adjustment logic;
- the exact `priority_score` formula;
- the final explanation metrics set;
- the conditions that separate `buy first priority`, `buy second priority`, and `do not buy`.
