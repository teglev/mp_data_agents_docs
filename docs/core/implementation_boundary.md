# First-Wave Implementation Boundary

## Purpose

This document defines the first implementation boundary for confirmed sources only.

At the current stage, confirmed sources are:

- `MoySklad`
- `Wildberries`
- `Ozon`
- `Yandex Market`

## Boundary Principle

The first wave should implement only:

- raw extraction that is already confirmed in source docs;
- staging and processed layers that are required for stock, sales, and profitability reconstruction from confirmed sources;
- no inbound or procurement behavior that is still blocked;
- no replenishment mart implementation beyond what is needed to prepare source-ready inputs.

## Confirmed First-Wave Raw Source Scope

### MoySklad Raw Scope

Confirmed raw reference entities:

- `entity/product`
- `entity/productfolder`
- `entity/store`
- `entity/organization`
- `entity/counterparty`
- `entity/uom`
- `entity/currency`

Confirmed raw inventory reports:

- `report/stock/all`
- `report/stock/bystore`
- `report/turnover/all`

Confirmed raw operational documents with positions:

- `entity/move`
- `entity/demand`
- `entity/salesreturn`
- `entity/commissionreportin`
- `entity/loss`
- `entity/inventory`

Confirmed raw profitability source:

- `report/profit/byproduct`

Confirmed live-checked endpoint groups on `2026-05-17`:

- `entity/product`
- `report/stock/all`
- `entity/move`
- `entity/demand`
- `entity/salesreturn`
- `entity/commissionreportin`
- `report/profit/byproduct`

Not in confirmed first-wave raw scope:

- `entity/customerorder`
- `entity/variant`
- price-type and price-truth entities
- broad product metadata attributes beyond easy optional enrichment

### Wildberries Raw Scope

Confirmed first-wave raw source blocks:

- seller-account metadata from `common-api/v1/seller-info`
- product or offer layer from `content/v2/get/cards/list`
- transaction and event layer for deepest available `orders` history
- transaction and event layer for deepest available `sales` history
- transaction and event layer for deepest available `returns` history
- current stocks snapshot from `supplier/stocks`
- `FBW` daily stock history through `STOCK_HISTORY_DAILY_CSV`
- weekly `Financial Reports / Sales Realization Report`

Confirmed required raw Wildberries identifiers and dimensions:

- seller account context
- `seller article`
- `nmID`
- `srid` where present
- `FBS` versus `FBW` markers where available

Optional only:

- `barcode`

### Ozon Raw Scope

Confirmed first-wave raw source blocks:

- product list from `v3/product/list`
- optional rich product details from `v4/product/info/attributes`
- `FBO` postings from `v3/posting/fbo/list`
- `FBO` posting detail from `v2/posting/fbo/get`
- `FBS` postings from `v3/posting/fbs/list`
- `FBS` posting detail from `v3/posting/fbs/get`
- returns from `v1/returns/list`
- current stock state from `v4/product/info/stocks`
- financial operations from `v3/finance/transaction/list`
- manual-import historical stock supplement from `Оборотная ведомость по товарам`

Confirmed required raw Ozon identifiers and dimensions:

- account context
- `offer_id` as seller-side article key
- `product_id` as mandatory marketplace identifier
- `sku` as supporting platform identifier where present
- `FBO` versus `FBS` distinction from source route and source fields

### Yandex Market Raw Scope

Confirmed first-wave raw source blocks:

- campaigns and account partition metadata from `GET /campaigns`
- offer layer from `POST /v2/campaigns/{campaignId}/offers`
- seller-to-market mapping layer from `POST /v2/businesses/{businessId}/offer-mappings`
- primary order lifecycle from `POST /v1/businesses/{businessId}/orders`
- supporting campaign order feed from `GET /v2/campaigns/{campaignId}/orders`
- returns from `GET /v2/campaigns/{campaignId}/returns`
- stock-like supporting signal from `POST /v2/campaigns/{campaignId}/offers/stocks`
- operational SKU report from `POST /v2/campaigns/{campaignId}/stats/skus`
- async finance and realization reports from:
  - `POST /v2/reports/goods-realization/generate`
  - `GET /v2/reports/info/{reportId}`
- supporting report families for first-wave history and economics:
  - `POST /v2/reports/united-orders/generate`
  - `POST /v2/reports/united-returns/generate`

Confirmed required raw Yandex identifiers and dimensions:

- `businessId`
- `campaignId`
- `placementType`
- `offerId`
- `shopSku`
- `marketSku`
- `orderId`
- `return.id`

## Confirmed First-Wave Staging And Processed Scope

### MoySklad Staging And Processed Scope

Confirmed source-specific staging or processed outputs:

- `ms_sku_assortment_map`
  - default rule: `moysklad_article -> internal SKU` is `1:1`
  - duplicate article is a QA error, not normal behavior
  - must preserve article-based key normalization from checked `product` fields
- `ms_location_context_map`
  - initial classification may start from source names
  - requires manual validation and then becomes curated
- `ms_commissioner_context_map`
  - initial classification may start from source names
  - requires manual validation and then becomes curated
- `ms_stock_snapshot_by_sku_store_ts`
  - observed stock history by extraction timestamp
  - built from checked `report/stock/all` and warehouse-aware stock sources
- `ms_agat_available_stock_daily`
  - curated daily own-warehouse stock input for replenishment
- `ms_inventory_movement_ledger`
  - normalized directional movement ledger
  - one movement becomes `outflow` and `inflow`
  - one-sided documents stay one directional row
  - depends on checked `move`, `demand`, `salesreturn`, `loss`, and `inventory` document groups
- `stg.ms_commissioner_report_positions`
  - detailed traceability layer by commissioner-report position
- `ms_commissioner_sales_returns`
  - aggregated business layer
  - grain: `period + SKU + marketplace + legal_entity`
- `ms_actual_profitability_by_sku_period`
  - grain: `period + SKU + marketplace + legal_entity`

Confirmed required processed interpretations:

- `available` stock on `Розничный склад Агат` is the canonical own-warehouse current stock signal
- `marketplace` and `legal_entity` are mandatory for commissioner sales and profitability outputs
- `commissionreportin` is not the primary daily sales source
- `commissionreportin` is a settlement, confirmation, and profitability-support source

### Wildberries Staging And Processed Scope

Confirmed source-specific staging or processed outputs:

- `wb_seller_accounts`
  - checked seller-account metadata layer for source partitioning and legal-entity mapping support
- `wb_product_offer_map`
  - normalizes `vendorCode` and `supplierArticle` into one canonical seller-article key
  - preserves `nmID` as mandatory secondary identifier
- `wb_orders`
  - deepest available order history in source-native shape
- `wb_sales`
  - deepest available sales history in source-native shape
- `wb_returns`
  - deepest available returns history in source-native shape
- `wb_order_sales_reconciliation`
  - preserves the relationship between `orders`, `sales`, and `returns`
- `wb_status_interpretation`
  - derives canonical order, sale, and cancellation semantics from confirmed raw streams
- `wb_fulfillment_context`
  - preserves `FBS` versus `FBW` distinction
- `wb_current_stocks`
  - current-state stock snapshot from deprecated but live stocks endpoint
- `wb_fbw_stock_history`
  - historical `FBW` stock source layer from WB stock history
- `wb_financial_realization_weekly`
  - weekly realized economics layer

Confirmed required processed interpretations:

- `seller article` maps to internal `SKU`
- `legal_entity` comes from seller account context
- `FBS` seller-side stock truth does not come from Wildberries
- `FBW` stock truth must be modeled separately from `FBS`
- sales-side entities must remain separated into order, sale, cancellation, and return semantics

### Ozon Staging And Processed Scope

Confirmed source-specific staging or processed outputs should include:

- `oz_seller_accounts`
  - seller-account and legal-entity mapping support from credential context
- `oz_product_offer_map`
  - normalizes `offer_id` as canonical seller-side article key
  - preserves `product_id` as mandatory secondary identifier
  - preserves `sku` where available
- `oz_postings_fbo`
  - deepest available `FBO` posting history in source-native shape
- `oz_postings_fbs`
  - deepest available `FBS` posting history in source-native shape
- `oz_posting_status_interpretation`
  - derives canonical order, purchased sale, and cancellation semantics from posting lifecycle
- `oz_returns`
  - preserves explicit returns lifecycle as a separate source entity
- `oz_current_stocks`
  - current-state stock layer from `v4/product/info/stocks`
- `oz_finance_transactions`
  - economics-first transaction ledger
- `oz_turnover_stock_history_manual`
  - manual-import historical `FBO` stock supplement from turnover reports

Confirmed required processed interpretations:

- `offer_id` maps to internal `SKU`
- `FBO` marketplace stock truth is the critical `Ozon` marketplace stock signal
- `FBS` seller-side stock truth does not come from `Ozon`
- canonical purchased sale is `status=delivered` and `substatus=posting_received`
- canonical order date is schema-specific:
  - `FBO` uses `created_at`
  - `FBS` uses `in_process_at`

### Yandex Market Staging And Processed Scope

Confirmed source-specific staging or processed outputs should include:

- `ym_campaign_accounts`
  - account, business, and campaign partitioning support
- `ym_product_offer_map`
  - normalizes `offerId` and `shopSku` into one canonical seller-side article key
  - preserves `marketSku` as the mandatory marketplace identifier
- `ym_orders`
  - deepest available primary order lifecycle from business orders feed
- `ym_orders_campaign_feed`
  - supporting compatibility and cross-check layer from campaign orders feed
- `ym_order_status_interpretation`
  - derives canonical order, purchased sale, and cancellation semantics from order lifecycle
- `ym_returns`
  - preserves explicit returns and non-purchase lifecycle separately from orders
- `ym_offer_stocks_supporting`
  - supporting stock-like signal, not core marketplace-stock truth
- `ym_sku_operational_stats`
  - operational SKU report with dimensions, category, tariffs, and warehouse counts
- `ym_goods_realization_reports`
  - async realized economics and settlement layer
- `ym_united_orders_reports`
  - report-based order history supplement
- `ym_united_returns_reports`
  - report-based returns history supplement

Confirmed required processed interpretations:

- canonical seller article key is normalized from `offerId` and `shopSku`
- `marketSku` is the marketplace-generated secondary key
- `Yandex Market` seller-side stock does not replace `MoySklad` as stock truth
- canonical purchased sale is `status=DELIVERED` and `substatus=DELIVERY_SERVICE_DELIVERED`
- canonical order date is `creationDate`
- `Yandex Market` current account should be modeled as `FBS`-like rather than as a persistent marketplace-stock pool

## Blocked Areas

### MoySklad Blocked

The following areas remain blocked and must not be implemented as confirmed business logic yet:

- `entity/purchaseorder`
- `entity/supply`
- `entity/enter`
- any processed `expected inbound` model that assumes business meaning for procurement stages
- any replenishment projection logic that uses undiscussed procurement semantics

These areas depend on business-owner clarification of procurement and inbound behavior.

### Wildberries Open But Not Confirmed Technically

The following areas are not blocked by business semantics, but remain open pending source review:

- exact status names for purchased sale and cancellation
- final field-level rule used to distinguish `FBS` and `FBW`
- exact `FBW` stock-event model beyond current stocks and daily stock-history feeds

These may be implemented only after the remaining field-level validation is complete.

## What Can Be Implemented Now

Implement now:

- raw `MoySklad` extraction for confirmed reference entities
- raw `MoySklad` extraction for confirmed inventory reports
- raw `MoySklad` extraction for confirmed operational documents and positions
- raw `MoySklad` extraction for `report/profit/byproduct`
- raw `MoySklad` extraction must handle compressed responses correctly
- raw `Wildberries` extraction for products, orders, sales, returns, current stocks, `FBW` stock history, and weekly realization report
- raw `Wildberries` seller-account metadata extraction
- raw `Ozon` extraction for product list, posting lists and details, returns, current stocks, and finance transactions
- raw `Ozon` manual-import landing for `Оборотная ведомость по товарам`
- raw `Yandex Market` extraction for campaigns, offers, offer mappings, business orders, campaign orders, returns, stock-like signals, SKU stats, and first-wave async reports
- staging normalization for confirmed mapping tables
- observed stock history layer for `MoySklad`
- curated `Agat` daily stock layer
- normalized `MoySklad` movement ledger
- commissioner traceability and aggregated sales-returns layers
- `MoySklad` profitability layer with fixed grain
- `Wildberries` order, sales, return, product, current-stock, and stock-history staging layers
- `Wildberries` seller-account-aware source partitioning
- `Ozon` product, posting, returns, stock, and finance staging layers
- `Ozon` seller-account-aware source partitioning
- `Ozon` manual historical-stock supplement landing and normalization
- `Yandex Market` campaign, offer-map, orders, returns, stock-supporting, SKU-stats, and async-report staging layers
- `Yandex Market` business-account and campaign-aware source partitioning

## What Must Wait

Wait for clarification or later source review:

- `MoySklad` procurement and inbound interpretation
- any first-wave `expected inbound` processed table
- consolidated replenishment-ready inventory across all marketplaces
- final cross-source reconstruction mart
- full replenishment implementation beyond source-ready inputs

## Recommended First DDL Wave Boundaries

### Raw DDL Wave

The first raw DDL wave should cover only confirmed raw capture tables for:

- `raw.ms_products`
- `raw.ms_productfolders`
- `raw.ms_stores`
- `raw.ms_organizations`
- `raw.ms_counterparties`
- `raw.ms_uom`
- `raw.ms_currencies`
- `raw.ms_stock_all_snapshots`
- `raw.ms_stock_bystore_snapshots`
- `raw.ms_turnover_all_reports`
- `raw.ms_moves`
- `raw.ms_move_positions`
- `raw.ms_demands`
- `raw.ms_demand_positions`
- `raw.ms_salesreturns`
- `raw.ms_salesreturn_positions`
- `raw.ms_commissionreportins`
- `raw.ms_commissionreportin_positions`
- `raw.ms_losses`
- `raw.ms_loss_positions`
- `raw.ms_inventories`
- `raw.ms_inventory_positions`
- `raw.ms_profit_byproduct_reports`
- `raw.wb_product_cards`
- `raw.wb_seller_info_snapshots`
- `raw.wb_orders`
- `raw.wb_sales`
- `raw.wb_returns`
- `raw.wb_current_stocks`
- `raw.wb_fbw_stock_history_daily`
- `raw.wb_sales_realization_report_rows`
- `raw.oz_product_list`
- `raw.oz_product_attributes`
- `raw.oz_postings_fbo`
- `raw.oz_posting_fbo_details`
- `raw.oz_postings_fbs`
- `raw.oz_posting_fbs_details`
- `raw.oz_returns`
- `raw.oz_current_stocks`
- `raw.oz_finance_transactions`
- `raw.oz_turnover_stock_history_manual`
- `raw.ym_campaigns`
- `raw.ym_offers`
- `raw.ym_offer_mappings`
- `raw.ym_orders_business`
- `raw.ym_orders_campaign`
- `raw.ym_returns`
- `raw.ym_offer_stocks_supporting`
- `raw.ym_stats_skus`
- `raw.ym_goods_realization_report_jobs`
- `raw.ym_goods_realization_report_rows`
- `raw.ym_united_orders_report_jobs`
- `raw.ym_united_orders_report_rows`
- `raw.ym_united_returns_report_jobs`
- `raw.ym_united_returns_report_rows`

Raw-table design should preserve source payload shape and source identifiers close to the documented raw-first contract.

The `MoySklad` ingestion implementation must also handle compressed API responses as a required access behavior.

### Staging DDL Wave

The first staging DDL wave should be split into two parts.

Part 1: curated mapping and manual-control tables that are safe to create immediately:

- `stg.ms_sku_assortment_overrides`
- `stg.ms_location_context_map`
- `stg.ms_commissioner_context_map`
- `stg.wb_seller_account_map`

Part 2: source-specific normalized outputs to create after raw ingestion skeletons are in place:

- `stg.ms_sku_assortment_map`
- `stg.ms_stock_snapshot_by_sku_store_ts`
- `stg.ms_agat_available_stock_daily`
- `stg.ms_inventory_movement_ledger`
- `stg.ms_commissioner_report_positions`
- `stg.ms_commissioner_sales_returns`
- `stg.ms_actual_profitability_by_sku_period`
- `stg.wb_seller_accounts`
- `stg.wb_product_offer_map`
- `stg.wb_orders`
- `stg.wb_sales`
- `stg.wb_returns`
- `stg.wb_order_sales_reconciliation`
- `stg.wb_status_interpretation`
- `stg.wb_fulfillment_context`
- `stg.wb_current_stocks`
- `stg.wb_fbw_stock_history`
- `stg.wb_financial_realization_weekly`
- `stg.oz_seller_account_map`
- `stg.oz_seller_accounts`
- `stg.oz_product_offer_map`
- `stg.oz_postings_fbo`
- `stg.oz_postings_fbs`
- `stg.oz_posting_status_interpretation`
- `stg.oz_returns`
- `stg.oz_current_stocks`
- `stg.oz_finance_transactions`
- `stg.oz_turnover_stock_history_manual`
- `stg.ym_campaign_accounts`
- `stg.ym_product_offer_map`
- `stg.ym_orders`
- `stg.ym_orders_campaign_feed`
- `stg.ym_order_status_interpretation`
- `stg.ym_returns`
- `stg.ym_offer_stocks_supporting`
- `stg.ym_sku_operational_stats`
- `stg.ym_goods_realization_reports`
- `stg.ym_united_orders_reports`
- `stg.ym_united_returns_reports`

The staging DDL wave should not yet include:

- inbound or procurement staging from `MoySklad`
- cross-marketplace canonical marts
- replenishment output tables

## Implementation Notes

- `IMPL-001` should be treated as implementable for confirmed `MoySklad`, `Wildberries`, `Ozon`, and `Yandex Market` scope.
- `QA-001` should be defined against this boundary, especially for duplicate articles, missing SKU mapping, invalid commissioner context, and stock-history traceability.
- This boundary is intentionally narrower than the full MVP because `MoySklad` inbound semantics are not yet stable and cross-source reconstruction marts are not yet finalized.
