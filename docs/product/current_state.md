# Current State

## Purpose

This document is the short management-level entry point into the project.

Its purpose is to make it easy to understand what has already been defined, what is currently in focus, what remains open, and what should happen next without reading the full technical documentation set.

## Product Goal

The current product goal is to help marketplace sellers make better replenishment decisions in order to improve profitability and capital turnover without creating excess inventory or going out of stock.

## Current MVP Focus

The current MVP focus is to build the first consolidated replenishment recommendation at the internal `SKU` level.

This means the first version must be able to:

- assemble a unified picture of sales and inventory;
- account for the main warehouse, marketplace warehouses, and in-transit shipments;
- calculate target need for a selected period;
- recommend purchase quantity;
- rank `SKU`s by priority;
- explicitly show which `SKU`s are not recommended for purchase.

## What Is Already Defined

At the current stage, the following has already been defined:

- the central object of the system is the internal `SKU`;
- one `SKU` may be linked to multiple marketplaces and multiple legal entities;
- for the main warehouse, the source of truth for current inventory is `MoySklad`;
- for marketplace warehouses, the source of truth for current inventory is the marketplaces themselves;
- historical marketplace inventory may initially be reconstructed through calculation;
- for replenishment logic, the base sales fact is purchased orders assigned to the order date;
- sales velocity must be calculated only over days when the product was actually in stock;
- the MVP must account for at least basic seasonality: New Year season versus normal period;
- in-transit inventory is treated as a separate entity and must be tracked by arrival date;
- replenishment recommendations are produced at the `SKU` level and shown in a consolidated business view in the first version;
- the replenishment output must include all `SKU`s included in the scenario, including those explicitly not recommended for purchase;
- the recommendation output already has a fixed core field set: current inventory, projected inventory, target need, recommended purchase quantity, priority score, and recommendation status;
- budget-constrained allocation is not part of the current replenishment engine and is deferred as a future extension.

## What Is Still Open

The following items are still not fully defined:

- the exact sales velocity formula;
- the exact recent trend logic;
- the exact `priority score` formula;
- the thresholds between `buy first priority`, `buy second priority`, and `do not buy`;
- the final returns model by source;
- the full status mapping logic by marketplace;
- the exact explanation metrics set in replenishment output;
- the exact field set and final structure of the replenishment mart;
- the final user-facing shape of the replenishment report.

## Main Risks

The main risks at the current stage are:

- differences in statuses and event logic across marketplaces may make the unified sales model difficult to stabilize;
- replenishment logic quality depends heavily on correct inventory history reconstruction;
- without empirical validation on real data, velocity and priority logic may look correct on paper but perform poorly in practice;
- the returns model is not yet formalized and may affect both demand interpretation and profitability;
- documentation has already become multilayered, so without a short product layer the project will become harder to manage and read.

## Current Document Map

The key documents to rely on at this stage are:

Product and core decision layer:

- `Product Brief`
- `System Scope`
- `Replenishment Logic`

Contract layer:

- `SKU Model Contract`
- `Sales And Inventory Contracts`
- `Replenishment Contract`

Key source layer:

- `MoySklad Source`
- `Wildberries Source`
- `Ozon Source`
- `Yandex Market Source`

Key output layer:

- `Replenishment Mart`
- `Replenishment Report`

## Recommended Next Step

The recommended next step is to build a short product documentation layer that sits above the technical documents and provides a management-level view of the project.

This `Current State` document is the first document in that layer.

After this, the next logical documents are:

- `MVP Scope`
- `Decision Map`
- `Decision Log`
