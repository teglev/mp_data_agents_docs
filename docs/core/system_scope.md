# System Scope

## Purpose

This document defines the boundaries of the system, its key entities, supported processes, and the decisions the product must support.

This document is filled iteratively. At the start, it is more important to define the system boundaries correctly than to fully detail every section immediately.

## 1. Product Boundaries

### What the System Does

In the base scope, the system must:

- collect data from internal and external sources;
- normalize the data into a unified working model;
- calculate key metrics for sales, inventory, cost, profitability, and turnover;
- produce working tables, marts, and reports;
- generate recommendations for replenishment, liquidation, and pricing.

### What the System Does Not Do

In the base scope, the system must not:

- execute recommendations automatically;
- replace `MoySklad` as the accounting system;
- replace operational work inside marketplace back offices;
- act as a full `ERP`, `OMS`, or `WMS`.

### Where Recommendation Ends and User Action Begins

At the current stage, the product must generate recommendations rather than execute actions automatically.

This means:

- the system analyzes data;
- the system calculates signals and recommendations;
- the system prepares reports and marts for decision-making;
- the final action remains with the user or the operations team.

Automatic execution may be considered as a future expansion, but it is not part of the current base scope.

## 2. Central Object of Control

### Main Product Entity

The central object of control in the product is the internal `SKU`.

The system must aggregate sales, inventory, replenishment, prices, cost, turnover, and recommendations around the SKU.

This means the product primarily helps make decisions not at the level of an abstract marketplace card, but at the level of the internal inventory unit managed by the seller.

### Relationship Between Product, SKU, Card, and Offer

One internal `SKU` can be linked to multiple external entities at the same time.

This applies to:

- different marketplaces;
- different legal entities.

For the current pilot business, this is already confirmed by the real operating structure:

- `IP Frost (Popculture)`;
- `IP Vitu (Playtime)`;
- Wildberries: both legal entities sell there, with partial product overlap;
- Ozon: both legal entities sell there, with partial product overlap;
- Yandex Market: only `IP Frost (Popculture)` sells there.

This means the system must be able to:

- link one SKU to multiple sales channels;
- separate sales, inventory, prices, and financial results by legal entity;
- analyze a product both at the consolidated level and at the level of a specific marketplace and legal entity.

## 3. Core Business Entities

### Reference Data and Dimensions

The system model must include at least the following reference entities and dimensions:

- internal `SKU`;
- marketplace;
- legal entity;
- warehouse;
- location type;
- category;
- brand;
- period;
- external marketplace offer or card.

### Operational Entities

The system's operational model must include at least the following entities:

- orders;
- sales;
- returns;
- inventory;
- shipments;
- in-transit inventory.

`In-transit inventory` must be treated as a separate system entity rather than an implicit adjustment inside calculations.

This is required for accurate forecasting of available inventory and replenishment need.

### Calculated Entities

The system must include at least the following calculated entities:

- sales velocity;
- turnover;
- actual profitability;
- modeled profitability;
- `out-of-stock` risk;
- dead stock indicator;
- recommended replenishment quantity;
- `priority score`;
- replenishment recommendation status.

## 4. Supported Business Processes

### Sales

The sales process is part of the system scope as the base source of demand, revenue, turnover velocity, and subsequent product performance analysis.

At the same time, the system must distinguish between:

- an order as an event in the demand lifecycle;
- an actual sale as a purchased item;
- a cancellation;
- a return;
- other meaningful order statuses if they affect inventory reconstruction.

For sales calculation as a business metric and for measuring sell-through velocity, the base fact must be actually purchased items.

Preliminarily, this should be determined:

- by marketplace order statuses;
- with reconciliation against commission agent reports.

For historical inventory reconstruction and inventory movement tracking, the system must use orders across all meaningful statuses, not only purchased sales.

For replenishment logic and sales velocity calculation, the base unit must be orders with the status `purchased`.

At the same time, the time reference for such sales must be the order date, not the later final purchase confirmation date.

At the first stage, the system must not rely on simple averaging without context.

For sales velocity calculation in the MVP, it must at minimum account for:

- the difference between the New Year season `December-January` and the normal season;
- recent data;
- month-over-month comparison where enough history exists.

The system must also reconstruct and store inventory history in order to calculate sales velocity correctly relative to days when the product was actually in stock.

This means sales velocity must not be diluted by days when the product was not available.

Example principle:

- if a product was in stock for 15 days and sold 15 units during that time, the extrapolated velocity must be `1 unit per day`, not the diluted average `15 units / 30 calendar days = 0.5 units per day`.

### Inventory Management

Inventory management is part of the system scope as a separate control loop for product availability, inventory allocation, and identification of frozen capital.

### Replenishment

Replenishment is part of the system scope as the decision loop for determining which products should be purchased and in what quantity.

### Pricing

Pricing management is part of the system scope as a control loop for regulating sales velocity and product economics through price recommendations.

### Dead Stock Management

Dead stock management is part of the system scope as a separate management loop.

Dead stock must not be defined by a single simplistic rule, such as no sales over a period.

The product adopts a combined approach to dead stock identification.

Over time, the dead stock model should take multiple factors into account, including:

- inventory volume;
- sales velocity;
- how long the product has remained in stock;
- cash return on invested capital;
- when relevant, margin and other economic indicators.

The exact formula and thresholds for dead stock will be defined separately.

## 5. Decision Layer

### Replenishment Decisions

The priority decision loop for the first MVP is replenishment with consideration of sales velocity and profitability.

The system should aim to answer the core business question:

`what should we buy now so that over a chosen period we maximize profit, turn capital as efficiently as possible, keep inventory minimal, and avoid going out of stock`

This implies that replenishment recommendations must not be driven only by demand or only by current inventory.

They must account for all of the following at once:

- current and projected sales velocity;
- product profitability;
- the desired planning horizon;
- current and expected inventory;
- `out-of-stock` risk;
- the need to minimize excess inventory.

In the base model, `out-of-stock` must be treated as the risk that a product will run out before the next replenishment arrives.

Replenishment recommendations must not only calculate need per SKU, but also rank SKUs by priority for capital allocation.

In other words, the system must answer not only `how much should be bought`, but also `what should be bought first`.

At the first stage, the recommendation must assign each SKU a simple practical status, for example:

- buy first priority;
- buy second priority;
- do not buy.

At the same time, the internal model should already include a numeric `priority score`, which then drives both the practical status and the recommendation sorting.

At the first stage, replenishment recommendations must be generated at the `SKU` level.

Supplier information, supplier prices, lead times, constraints, and reliability are considered a later stage of model development.

Replenishment recommendations must also account for inventory dynamics over time, not only the current inventory snapshot at the calculation date.

When calculating replenishment need, the system must account for:

- current inventory;
- a user-defined planning horizon;
- the lead time of a new replenishment;
- already expected in-transit shipments and their arrival dates;
- expected sales velocity across the full horizon.

This means replenishment need must be calculated against the inventory expected at the arrival date of the new shipment, not against inventory on the calculation date.

The minimum result of a replenishment recommendation for one `SKU` must include:

- `SKU`;
- current inventory;
- expected inventory at arrival date;
- target need for the selected period;
- recommended replenishment quantity;
- `priority score`;
- recommendation status;
- a short explanation through a set of supporting metrics.

The short explanation must be expressed not as abstract text, but as metrics that let the user quickly verify where the recommendation came from.

At the current stage, the following metrics can be used as a preliminary reference, but this set must be reviewed explicitly before implementation:

- days in stock;
- days with sales;
- total sales over 12 months;
- sales over 12 months excluding the New Year season;
- average sales velocity excluding the New Year season;
- sales velocity over the last 2 weeks based only on in-stock days, excluding the New Year season;
- sales velocity over the last 1 month based only on in-stock days, excluding the New Year season.

The exact set of these metrics should be defined later, closer to the design of the replenishment recommendation mart and report.

The final replenishment recommendation must exist in the system as a separate mart or recommendation table, not only as a visual report.

This is needed so that the same calculated entity can later be used:

- in reports;
- in Excel exports;
- in later automation;
- in scenario comparison.

### Liquidation Decisions

The system must support a separate decision loop for product liquidation.

This loop must be aimed at releasing capital from products that slow down turnover or become dead stock.

The exact liquidation recommendation model will be defined in later iterations, but the scope already includes the task of identifying products that require accelerated sell-through.

### Profitability Decisions

The system must support two different profitability analysis loops.

`1. Actual profitability`

This is used for retrospective analysis of completed sales.

Data source:

- profitability report from `MoySklad`.

This loop reflects actual historical results and should be used to answer which products actually generated money over the selected period.

`2. Modeled profitability`

This is used for forecasting and recommendation scenarios.

This loop must account for all potential costs that affect the economics of a sale.

The exact cost structure and calculation rules will be developed separately, including marketplace-specific differences.

Therefore, the system must not mix actual profit and modeled profitability into one metric without an explicit scenario context.

### Pricing Decisions

Price recommendations must not be formed at the abstract product level, but in a concrete sales context.

The minimum level for a pricing decision is:

- `internal SKU + marketplace + legal entity`.

This is necessary because:

- the same SKU may be sold across different marketplaces;
- the same SKU may be sold through different legal entities;
- sales conditions, economics, and the acceptable price level may differ across those contexts.

If needed, the model may later be refined to the level of a specific external offer or card, but the base unit of price recommendation in the system must be the `SKU + marketplace + legal entity` context.

## 6. Analysis Dimensions

### Required Dimensions

The system must support analysis at least across the following required dimensions:

- `SKU`;
- marketplace;
- legal entity;
- period;
- warehouse or location type;
- category;
- brand;
- consolidated all-channel level.

### Priority Filters

For the first marts and reports, the following filters must be treated as priority:

- period;
- marketplace;
- legal entity;
- brand;
- category;
- `SKU`;
- `has inventory / no inventory` flag;
- `has sales / no sales` flag.

## 7. Sources of Truth and Assumptions

### Source of Truth for Inventory

The inventory model in the system must be split by location type.

For the main warehouse, the source of truth is `MoySklad`.

For marketplace warehouses, the source of truth is the marketplaces themselves.

Therefore, the system does not have one universal source of truth for all inventory at once. The source of truth depends on warehouse type.

Inventory collection and calculation are also split into two separate loops:

- historical inventory reconstruction;
- fresh operational inventory data.

Historical reconstruction of marketplace inventory must be performed through calculation based on:

- `MoySklad` data;
- sales data;
- additional reconstruction rules to be defined separately.

Fresh marketplace inventory must be loaded directly from marketplace APIs.

This leads to several important system requirements:

- calculated historical inventory and fresh factual inventory snapshots must be stored separately;
- the inventory source must be explicitly distinguishable in the data model and marts;
- the system must provide reconciliation mechanisms between reconstructed and factual inventory.

### Source of Truth for Cost

The system must support two fundamentally different cost scenarios.

`1. Actual cost for completed sales analysis`

This scenario is used for analysis of actual profitability of completed sales over a selected period.

Data source:

- actual profitability reports from `MoySklad`;
- these are typically loaded periodically, approximately once per week.

In this scenario, cost is attached to completed sales and used as a historical fact for retrospective analysis.

`2. Theoretical cost for modeled profitability`

This scenario is used for forecast or modeled profitability analysis, where the system evaluates product economics based on defined parameters.

Data source:

- cost from the latest batch for each product in `MoySklad`.

In this scenario, cost is used as the calculation base for models that will later include marketplace commissions, logistics, and other unit economics components.

Therefore, the product must not use a single generic "cost" field without context.

The system must explicitly distinguish:

- actual cost of sale;
- current modeled SKU cost.

### Rules for Linking Data Across Systems

Cross-system data linking must be built around the internal `SKU` as the central object of control.

This means:

- sales, inventory, prices, and other external data must be linked to the internal `SKU`;
- one `SKU` may have multiple links to external entities;
- the link must account for at least marketplace and legal entity;
- when needed, the link must be refined to the level of a specific external offer or card.

### Data Quality Constraints

At the current stage, the system must account for the following baseline data quality constraints:

- order statuses and their interpretation logic may differ across marketplaces;
- actual profitability and actual cost data do not arrive in real time, but periodically;
- historical marketplace inventory is partially reconstructed through calculation rather than loaded from a direct source;
- sales velocity calculations are sensitive to the quality of inventory history reconstruction and in-stock day detection;
- modeled profitability will depend on marketplace-specific rules that still need to be formalized.

## 8. MVP Boundaries

### What Is Definitely Included in the MVP

The MVP must immediately include all key loops of the current business:

- both legal entities;
- all used marketplaces;
- the main warehouse;
- marketplace warehouses;
- a consolidated inventory movement model across all of these contexts.

Reason: if only one marketplace or one legal entity is included, the model of main-warehouse inventory and inventory movement will be distorted, and some flows will appear unexplained or "magical".

### What Is Definitely Not Included in the MVP

The MVP definitely does not include:

- automatic execution of recommendations;
- a full supplier loop as a separate decision model;
- full detailed marketplace-specific `unit economics` by all rules of each marketplace;
- complex automatic price optimization.

### Open MVP Questions

At the current stage, the open MVP questions are:

- the exact `priority score` formula;
- the exact set of metrics used in the replenishment recommendation explanation;
- the exact seasonal adjustment logic;
- the exact modeled profitability model;
- the exact structure of the replenishment recommendation mart and its related reports.

At the same time, it is already fixed at the conceptual level that `priority score` must be built around capital allocation efficiency.

At first approximation, it must include at least the following factors:

- expected sales;
- profitability, meaning profit relative to purchase investment;
- expected profit volume;
- expected investment volume.

The core purpose of `priority score` is to help determine how to invest limited purchasing capital as efficiently as possible.

The minimum sufficient MVP result is:

- the system collects data from the key sources;
- the system reconstructs a unified picture of sales and inventory;
- the system accounts for the multi-context business structure: marketplaces, legal entities, the main warehouse, and marketplace warehouses;
- the system produces a meaningful replenishment recommendation;
- the recommendation accounts for planning horizon, in-transit shipments, expected sales velocity, and `out-of-stock` risk.

At the first stage, the recommendation must be produced at the consolidated business level.

At the second stage, the system must be able to generate recommendations for a specific sales context:

- `legal entity + marketplace`.
