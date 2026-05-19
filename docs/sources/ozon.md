# Ozon Source

## Purpose

This document describes how `Ozon` data is used in the project.

The current version should be treated as a checked business and technical source contract for the first implementation wave.

It combines:

- already established project business rules;
- live token checks performed on `2026-05-18`.

## Role In The System

Expected source of:

- orders and sales events;
- returns and cancellations where relevant;
- marketplace inventory data;
- offer and posting context where relevant;
- financial and economics context.

At the current stage, `Ozon` should be treated as a required marketplace truth source for:

- daily sales reconstruction;
- marketplace-side stock reconstruction;
- product and offer mapping;
- financial reporting context.

As with `Wildberries`, the source is not considered sufficiently covered for MVP unless four first-wave source blocks are addressed:

- product or offer layer;
- transaction and event layer;
- stock layer;
- financial and economics layer.

## Working Mapping Assumption

The current working assumption is now strengthened by live samples and business confirmation.

- `offer_id` in `Ozon` is the closest analogue to the seller-defined article key;
- `product_id` is the marketplace-generated secondary identifier;
- `sku` may appear in stock and return-related layers as an additional platform identifier.

Business confirmation now states:

- `offer_id` is treated as equal to the internal seller article that maps to internal `SKU`.

At the current stage, the safest preliminary rule is:

- primary business mapping key: `offer_id`;
- mandatory secondary identifier: `product_id`;
- optional supporting platform identifier: `sku`.

Observed live examples on `2026-05-18` included:

- `offer_id = FG-MV-GZ-GDZ01`, `product_id = 580334781`
- `offer_id = FG-AM-SH-AFG01`, `product_id = 580334789`
- `offer_id = FG-SH-TN-TMT02`, `product_id = 580334790`

Cross-account checks on the second `Ozon` account also returned `200` for:

- `POST /v3/product/list`
- `POST /v3/posting/fbs/list`
- `POST /v3/posting/fbo/list`
- `POST /v4/product/info/stocks`
- `POST /v1/returns/list`
- `POST /v3/finance/transaction/list`

This suggests that the first-wave contract does not appear account-specific.

`Legal entity` should be treated the same way as for `Wildberries`:

- it is defined by account context, not inferred from order or product rows.

## Sales And Fulfillment Model

The same canonical project semantics still apply:

- order;
- purchased sale;
- cancellation;
- return.

However, `Ozon` appears to differ materially from `Wildberries` in one important way:

- instead of one mixed operational family with later `FBS`/`FBW` interpretation from warehouse metadata,
- `Ozon` already exposes separate posting families for different fulfillment schemas.

The checked posting families are:

- `POST /v3/posting/fbo/list`
- `POST /v3/posting/fbs/list`
- `POST /v2/posting/fbo/get`
- `POST /v3/posting/fbs/get`

This strongly suggests that `Ozon` fulfillment context may be determined more directly from source stream choice.

The preliminary working interpretation is:

- `FBO` is the marketplace-warehouse flow;
- `FBS` is the seller-warehouse flow.

Business confirmation now states:

- `Ozon FBO` should be treated the same way as `WB FBW`;
- `Ozon FBS` should be treated the same way as `WB FBS`.

At the current stage, the transaction and event layer should preserve:

- separate `FBO` posting history;
- separate `FBS` posting history;
- separate returns flow;
- separate financial flow.

It must not collapse `FBO` and `FBS` too early.

Business confirmation now states:

- first-wave demand and sales interpretation should rely on posting lifecycle rather than on finding a separate dedicated sales entity.

As with the general project contract, the primary business date for demand analysis should remain the order date rather than the later financial settlement date.

For the first implementation wave, the canonical order-date rule is now fixed as:

- `FBO` -> `created_at`
- `FBS` -> `in_process_at`

This rule reflects current source evidence and business confirmation.

Observed example on `2026-05-18` for `FBS` posting `82800946-0042-1`:

- `status = delivered`
- `substatus = posting_received`
- `in_process_at = 2026-05-14T12:01:17Z`
- `shipment_date = 2026-05-14T16:00:00Z`
- `delivering_date = 2026-05-14T15:37:17Z`
- `fact_delivery_date = 2026-05-14T15:37:17.623600Z`

This confirms that for `FBS`, `in_process_at` is the earliest reliable lifecycle date currently observed in the checked posting detail.

## Product Or Offer Layer

The checked first-wave product probe is:

- `POST /v3/product/list`

This endpoint returned `200` during live checks on `2026-05-18`.

Observed sample fields included:

- `offer_id`
- `product_id`
- `archived`
- `has_fbo_stocks`
- `has_fbs_stocks`
- `is_discounted`
- `quants`

This means the first-wave product layer can likely support:

- seller-side article mapping through `offer_id`;
- marketplace-side product identifier through `product_id`;
- preliminary stock-presence flags for `FBO` and `FBS`.

The product list is source-useful, but it is thinner than the `Wildberries` content layer currently used in the project.

There is also a checked richer product-detail endpoint:

- `POST /v4/product/info/attributes`

This endpoint also returned `200` during live checks on `2026-05-18`.

Observed sample fields included:

- `id`
- `offer_id`
- `name`
- `barcode`
- `height`
- `depth`
- `width`
- `weight`
- `description_category_id`
- `type_id`
- `attributes`
- `sku`
- `barcodes`

However, business confirmation now states:

- rich product attributes are not required for the first implementation wave;
- first-wave `Ozon` product contract may stay minimal and centered on `offer_id`, `product_id`, and stock/sales-linked fields.

## Transaction And Event Layer

The live-checked first-wave transaction probes are:

- `POST /v3/posting/fbo/list`
- `POST /v3/posting/fbs/list`

Both returned `200` during live checks on `2026-05-18`.

Observed `FBO` posting sample fields included:

- `posting_number`
- `order_id`
- `order_number`
- `status`
- `substatus`
- `created_at`
- `in_process_at`
- `products`
- `analytics_data`
- `financial_data`
- `cancellation`
- `legal_info`

Observed `FBS` posting sample fields included:

- `posting_number`
- `order_id`
- `order_number`
- `products`
- `barcodes`
- `status`
- `cancellation`
- `financial_data`
- `analytics_data`
- `legal_info`

This is already a notable contrast with `Wildberries`:

- `Ozon` appears to put much more lifecycle and fulfillment context directly into posting records;
- `Wildberries` required combining separate `orders`, `sales`, and fulfillment hints.

At the current stage, the working assumption is:

- purchased sale semantics will be derived from posting lifecycle first;
- separate sales entity discovery is not required before first-wave modeling unless later source review proves it necessary.

For the first implementation wave, the canonical purchased-sale rule is now fixed as:

- `status = delivered`
- `substatus = posting_received`

This rule is currently observed consistently in both checked `FBO` and `FBS` samples and is preferred over the broader rule `status = delivered` alone.

## Returns

The checked first-wave returns probe is:

- `POST /v1/returns/list`

This endpoint returned `200` during live checks on `2026-05-18`.

Observed sample fields included:

- `id`
- `order_id`
- `order_number`
- `posting_number`
- `return_reason_name`
- `type`
- `schema`
- `source_id`
- `product`
- `logistic`
- `storage`
- `target_place`

Observed nested `product` fields included:

- `offer_id`
- `sku`
- `name`
- `price`
- `quantity`
- `commission`
- `commission_percent`

This suggests that, unlike the current `Wildberries` source model, `Ozon` provides a more explicit returns entity with stronger economics linkage already attached.

That is useful for:

- return reconstruction;
- item-level reverse flow interpretation;
- economics and commission context.

Observed return samples also showed that:

- `type` can already be `Cancellation`
- `schema` can already distinguish `Fbo` versus `Fbs`

This means `Ozon` returns should remain a first-class source and must not be collapsed into a generic negative-sales adjustment too early.

There is now also an important checked extraction constraint from implementation work:

- in the current observed environment, `POST /v1/returns/list` does not behave like a reliably windowed historical endpoint for backfill purposes;
- repeated monthly runs returned the same full-history footprint rather than clean month-scoped slices.

So for the current implementation wave, the safer operational rule is:

- treat `Ozon` returns extraction as a full-history snapshot capture;
- do not assume date-window filters are trustworthy for incremental historical slicing until the source behavior is proven otherwise.

## Stock Layer

The checked first-wave stock probe is:

- `POST /v4/product/info/stocks`

This endpoint returned `200` during live checks on `2026-05-18`.

Observed sample top-level fields included:

- `offer_id`
- `product_id`
- `stocks`

Observed nested stock fields included:

- `present`
- `reserved`
- `shipment_type`
- `sku`
- `type`
- `warehouse_ids`

This is another important contrast with `Wildberries`:

- `Ozon` appears to expose stock as a product-stock structure rather than only as a recent historical snapshot feed;
- `shipment_type` looks like a plausible field for fulfillment-schema interpretation;
- warehouse-level stock context may be more explicit.

At the same time, historical depth is not yet confirmed.

So the current first-wave rule should be:

- `Ozon` stock endpoint is a valid current-state stock source;
- historical stock reconstruction may still require separate retention logic or project-side preservation;
- `FBO` and `FBS` inventory must remain distinct in processed layers until the exact semantics are confirmed.

Business confirmation now states:

- only `FBO` stock truth is critical from `Ozon`;
- `FBS` seller-side stock truth should come from internal systems such as `MoySklad`, not from `Ozon`.

This means the first-wave stock interpretation should follow the same high-level logic as `WB`:

- marketplace stock truth from `Ozon` is required for `FBO`;
- own-stock truth for `FBS` is not canonical from `Ozon`.

The observed stock shape already carries both:

- stock quantity context such as `present` and `reserved`
- fulfillment/storage context such as `type`, `shipment_type`, and `warehouse_ids`

This makes the `Ozon` stock source more structured than the currently used `Wildberries` current-stock layer.

## Historical Stock Supplement

In addition to API sources, `Ozon` has a useful analytical report:

- `Оборотная ведомость по товарам`

This report is not yet confirmed as API-accessible.

If it is not available by API, manual export is still considered acceptable as a historical snapshot supplement.

At the current stage, this report may be more useful than the first-wave `Wildberries` stock-history situation because:

- it can be generated for arbitrary periods;
- it already behaves like a stock-and-movements historical snapshot source;
- it may help bridge the gap before a full API-based historical stock model is established.

Observed sample spreadsheet structure included:

- `SKU`
- `Название склада`
- `Артикул`
- `Название товара`
- `Остаток на начало периода`
- `Приход`
- `Приход из поставок`
- `Расход`
- `Расход отгруженный в доставку`
- `Остаток на конец периода`
- `Валидный сток на конец периода`
- `Невалидный сток на конец периода`

This strongly suggests that the report can serve as:

- historical `FBO` stock snapshot evidence;
- location-level stock and movement summary by period;
- a supplemental reconciliation layer for API-based stock interpretation.

It should therefore be preserved in the source contract as a valid historical-stock supplement pending API confirmation.

At the current stage, the report should be treated as:

- `manual-import historical stock supplement`

until an API or automated export route is confirmed.

## Financial And Economics Layer

The checked first-wave financial probe is:

- `POST /v3/finance/transaction/list`

This endpoint returned `200` during live checks on `2026-05-18`.

Observed sample fields included:

- `operation_id`
- `operation_date`
- `operation_type`
- `operation_type_name`
- `amount`
- `type`
- `sale_commission`
- `delivery_charge`
- `return_delivery_charge`
- `accruals_for_sale`
- `services`
- `posting`
- `items`

Observed nested `posting` fields included:

- `posting_number`
- `order_date`
- `warehouse_id`
- `delivery_schema`

This indicates that `Ozon` finance data may be richer and more transaction-like than the first-wave `Wildberries` realization report.

For MVP, the financial layer should be treated primarily as:

- economics truth;
- commission and logistics context;
- return-delivery and reverse-flow economics context.

It should not yet be treated automatically as the sole primary sales truth.

Business confirmation now states:

- `v3/finance/transaction/list` is sufficient as the first-wave `Ozon` economics layer;
- no additional `Ozon` finance report is required before first implementation.

## Confirmed First-Wave Checked Endpoints

The following endpoint groups returned `200` during live checks on `2026-05-18`:

- `POST /v3/product/list`
- `POST /v4/product/info/attributes`
- `POST /v3/posting/fbo/list`
- `POST /v2/posting/fbo/get`
- `POST /v3/posting/fbs/list`
- `POST /v3/posting/fbs/get`
- `POST /v1/returns/list`
- `POST /v4/product/info/stocks`
- `POST /v3/finance/transaction/list`

## What Looks Similar To Wildberries

- account-context-based legal entity mapping;
- need to preserve separate business semantics for order, sale, cancellation, and return;
- need for separate source blocks: product, transaction, stock, finance;
- need to keep seller-side and marketplace-side inventory contexts distinct;
- likely need for project-side preservation of historical data beyond marketplace retention windows.

## What Already Looks Different From Wildberries

- `Ozon` has explicit separate posting families for `FBO` and `FBS`;
- `Ozon` returns appear to be a first-class entity with strong product and economics context;
- `Ozon` stock endpoint exposes structured stock state with nested stock records;
- `Ozon` finance layer appears more operation-centric than the `Wildberries` realization-report model;
- `Ozon` product list appears thinner than the current `Wildberries` content layer and may require extra detail endpoints.

## Open Items

- extraction schedule and retention window policy;
- historical depth and backfill rules;
- final contract for using `Оборотная ведомость по товарам` as historical stock supplement;
- reconciliation rules across:
  - postings;
  - returns;
  - finance operations;
  - `MoySklad` commissioner flows.
