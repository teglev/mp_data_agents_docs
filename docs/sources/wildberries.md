# Wildberries Source

## Purpose

This document describes how `Wildberries` data is used in the project.

The current version reflects source-review findings confirmed from official `Wildberries` documentation and live token checks on `2026-05-17`.

## Role In The System

Expected source of:

- orders and sales events;
- returns and cancellations where relevant;
- marketplace inventory and warehouse data;
- pricing or offer-level context where relevant.

At the current stage, `Wildberries` is a required source for:

- daily sales reconstruction;
- marketplace-side stock reconstruction;
- product and offer mapping;
- financial reporting context.

For MVP, the `Wildberries` source is not considered sufficiently covered unless all four first-wave source blocks are addressed:

- product or offer layer;
- transaction and event layer;
- stock layer;
- financial reports layer.

At the current stage, this document should be treated as a checked business and technical source contract for the first implementation wave.

For MVP, financial reports are required primarily as an economics layer rather than as the primary source of sales truth.

The primary business mapping key is `seller article` / `supplierArticle`.

For the product or content layer, the same seller-side article key appears as `vendorCode`.

The first-wave implementation must therefore normalize:

- `vendorCode` from the content source;
- `supplierArticle` from operational and statistics sources;

into one canonical seller-article key used for internal `SKU` mapping.

`nmID` is a required secondary identifier.

`Barcode` is only an optional enrichment field at this stage.

`Legal entity` for `Wildberries` data is defined by seller account context rather than inferred from product or order fields.

The checked seller-account metadata source is:

- `GET https://common-api.wildberries.ru/api/v1/seller-info`

This endpoint returned `200` during live checks on `2026-05-17` and should be used as the first-wave seller-account metadata source for:

- source partitioning;
- seller-account identification;
- legal-entity mapping support.

At the first stage, the minimum required product or offer layer should include:

- `seller article`;
- `nmID`;
- product name;
- brand;
- category;
- dimensions and weight where available.

The confirmed first-wave product probe is:

- `POST https://content-api.wildberries.ru/content/v2/get/cards/list`

At the first stage, product data may be extracted in a source-native shape close to how `Wildberries` provides it, as long as it preserves the required fields for mapping and analysis.

Observed live sample fields on `2026-05-17` included:

- `nmID`
- `vendorCode`
- `title`
- `brand`
- `subjectID`
- `subjectName`
- `dimensions`
- `sizes`
- `characteristics`
- `createdAt`
- `updatedAt`

The source model must distinguish between:

- observed current marketplace stock from API snapshots;
- reconstructed historical marketplace stock built from source events and supporting systems.

Observed `Wildberries` stock snapshots are useful for current state, recent history, and validation, but they are not sufficient as the backbone of historical stock reconstruction.

The MVP historical stock model for `Wildberries`, especially for `FBW`, must therefore be designed as an event-based reconstruction model rather than a snapshot-only model.

## Sales And Fulfillment Model

For MVP analytics, `Wildberries` sales-side entities must be separated rather than collapsed into one generic sales feed.

At minimum, the source contract must distinguish:

- orders;
- completed sales or purchases;
- returns;
- cancellations.

The source contract must also distinguish fulfillment models:

- `FBS` orders fulfilled from the seller's own stock;
- `FBW` orders fulfilled from `Wildberries` warehouse stock.

This distinction is required because `FBS` and `FBW` orders represent different inventory origins and must be interpreted differently in stock and sales reconstruction.

For daily sales reconstruction, the primary business date is the order date rather than the later buyout, payment, or financial finalization date.

`Return` must be treated as a separate business flow after sale rather than as a generic negative sale record.

`Cancellation` must also be treated as a separate business flow and must not be merged with either sale or return.

Where source data allows it, cancellation handling should preserve the resulting stock destination, such as:

- returned to the seller-side stock flow;
- returned to marketplace-side stock.

For `FBW`, the base historical stock reconstruction should rely on stock-changing events such as:

- stock arrival into `Wildberries`;
- sale;
- return;
- cancellation;
- other stock-changing marketplace events where available.

For `FBS`, the reconstruction logic is different.

For `FBS`:

- seller-side stock truth comes from the seller's own warehouse systems such as `MoySklad`;
- `Wildberries` provides order, sale, return, and cancellation events;
- seller-side on-hand stock must not be treated as canonical from `Wildberries` data alone.

The confirmed first-wave transaction sources are:

- `GET https://statistics-api.wildberries.ru/api/v1/supplier/orders`
- `GET https://statistics-api.wildberries.ru/api/v1/supplier/sales`
- `GET https://seller-analytics-api.wildberries.ru/api/v1/analytics/goods-return`

`Wildberries` therefore has both:

- an `orders` stream;
- a separate `sales` stream;
- a separate returns report.

The older hypothesis that sale may exist only as an interpreted order status is no longer sufficient.

At the same time, canonical project semantics must still distinguish:

- order;
- purchased sale;
- cancellation;
- return.

Implementation must therefore preserve the separate raw source streams and define processed reconciliation rules between them rather than collapsing them immediately.

At the first stage, the transaction and event layer must obtain:

- the deepest available `orders` history;
- the deepest available `sales` history;
- the deepest available `returns` history.

The official statistics-report family for `orders` and `sales` documents a `90-day` retention window.

This means:

- `orders` and `sales` are required current and recent-history sources;
- they are not sufficient as the only long-term historical backbone unless older history is preserved by the project itself.

Observed live sample fields on `2026-05-17` included:

- `orders`
  - `supplierArticle`
  - `nmId`
  - `barcode`
  - `srid`
  - `date`
  - `lastChangeDate`
  - `warehouseName`
  - `warehouseType`
  - `isCancel`
  - `incomeID`
  - `isRealization`
  - `isSupply`
- `sales`
  - `supplierArticle`
  - `nmId`
  - `barcode`
  - `srid`
  - `date`
  - `lastChangeDate`
  - `warehouseName`
  - `warehouseType`
  - `saleID`
  - `forPay`
  - `paymentSaleAmount`
  - `isRealization`
  - `isSupply`
- `returns`
  - `nmId`
  - `barcode`
  - `srid`
  - `orderDt`
  - `status`
  - `returnType`
  - `completedDt`
  - `readyToReturnDt`
  - `orderId`
  - `dstOfficeId`

`warehouseType` is now a strong candidate field for `FBS` versus `FBW` interpretation.

However, it must still be validated across more than one account and sample window before it is treated as the full final fulfillment-rule contract.

`isCancel` is also observed in `orders`, but final cancellation semantics still require processed-layer validation.

## Financial Reports

`Wildberries` financial reports are required primarily for economics:

- commissions;
- logistics;
- penalties where relevant;
- other realized marketplace-side cost components.

They may also contain useful information related to cancellation handling, such as reverse-logistics effects.

These reports must therefore be reviewed not only for margin analysis, but also for potentially useful cancellation-side operational signals.

At the first stage, the key required financial source is the `Financial Reports / Sales Realization Report`.

The confirmed first-wave report is:

- `GET https://statistics-api.wildberries.ru/api/v5/supplier/reportDetailByPeriod`

This report should be extracted on a weekly basis.

Observed live sample fields on `2026-05-17` included:

- `barcode`
- `srid`
- `report_type`
- `realizationreport_id`
- `rrd_id`
- `order_dt`
- `sale_dt`
- `quantity`
- `delivery_rub`
- `penalty`
- `commission_percent`
- `ppvz_for_pay`
- `return_amount`
- `subject_name`
- `brand_name`
- `nm_id`

This confirms that the realization report is a valid first-wave economics source for:

- commissions;
- logistics;
- penalties;
- realized pay-to-seller values;
- return-related economics context.

## Stock Layer

For `Wildberries`, the stock layer is now partially confirmed technically, but some interpretation questions still remain open.

The confirmed current-stock endpoint is:

- `GET https://statistics-api.wildberries.ru/api/v1/supplier/stocks`

This endpoint is deprecated in official documentation, but it is still live and returned `200` during the live check on `2026-05-17`.

It should therefore be treated as:

- a usable current-state source;
- a useful recent validation source;
- not the preferred long-term backbone for marketplace stock history.

Observed live sample fields on `2026-05-17` included:

- `supplierArticle`
- `nmId`
- `barcode`
- `quantity`
- `quantityFull`
- `inWayToClient`
- `inWayFromClient`
- `warehouseName`
- `Price`
- `Discount`
- `isRealization`
- `isSupply`

The documented route for daily stock history is:

- `POST https://seller-analytics-api.wildberries.ru/api/v2/nm-report/downloads`
- report type `STOCK_HISTORY_DAILY_CSV`
- download via `GET /api/v2/nm-report/downloads/file/{downloadId}`

This stock-history daily CSV should be treated as the confirmed first-wave route for daily `Wildberries` stock history.

The documented stock-history route supports up to roughly `3 months` of daily history.

This means:

- stock history must be extracted for all products at the maximum available depth;
- the project must persist this history itself if longer retention is required;
- daily project-side stock preservation remains necessary.

For stock truth, `Wildberries` is the required source only for `FBW` inventory.

`FBS` stock on hand must not be treated as canonical from `Wildberries`.

In addition to historical extraction, the project should later establish a daily stock snapshot process so that marketplace stock can be preserved continuously rather than only reconstructed retrospectively.

## First-Wave Extraction Goals

The first-wave source review and extraction work for `Wildberries` must cover at least:

- extract the main product or offer layer from `content/v2/get/cards/list`;
- preserve `seller article` as the primary mapping key and `nmID` as a mandatory secondary identifier;
- extract the deepest available `orders` history;
- extract the deepest available `sales` history;
- extract the deepest available `returns` history;
- preserve separate raw streams for `orders`, `sales`, and `returns`;
- confirm the processed reconciliation rule between `orders`, `sales`, and `returns`;
- validate how `FBS` and `FBW` are identified in source data, with `warehouseType` as a strong candidate field;
- extract current stocks from `supplier/stocks` for current-state and validation use;
- extract `FBW` stock history at the maximum available depth through `STOCK_HISTORY_DAILY_CSV`;
- extract the weekly `Financial Reports / Sales Realization Report`;
- preserve the useful economics fields for commissions, logistics, penalties, and cancellation-related reverse-logistics effects.

## Main Questions To Define

- final processed reconciliation rule between `orders`, `sales`, and `returns`;
- final purchased-sale criteria in canonical project semantics;
- final cancellation rule in canonical project semantics;
- final field-level rule for `FBS` versus `FBW`;
- how `Wildberries` stock and stock-change signals are combined with internal systems for reconstruction.

## Open Items

- exact status mapping from source events into canonical order, sale, return, and cancellation semantics;
- final field-level rule for `FBS` versus `FBW` across accounts and samples;
- exact stock-event model available for `FBW` reconstruction beyond current stocks and daily stock-history feeds;
- reconciliation rules against internal systems;
- final extraction schedule after initial source bootstrapping.
