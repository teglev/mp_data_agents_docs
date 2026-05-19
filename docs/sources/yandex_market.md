# Yandex Market Source

## Purpose

This document describes how `Yandex Market` data is used in the project.

The current version should be treated as a checked business and technical source contract for the first implementation wave.

It combines:

- already established project business rules;
- live token checks performed on `2026-05-18`.

## Role In The System

Expected source of:

- orders and sales events;
- offer and order context where relevant;
- returns and cancellation context where relevant;
- pricing and finance context where relevant.

At the current stage, `Yandex Market` must not be modeled as if it had the same long-lived marketplace-stock behavior as `Wildberries FBW` or `Ozon FBO`.

Business clarification now states:

- the project does not use a `Yandex` analogue of `FBY` / `FBW` / `FBO`;
- goods are not expected to sit in a persistent marketplace-warehouse stock pool in the same way;
- an item is either sold through the marketplace flow or returned back to the seller side.

This means that first-wave `Yandex Market` modeling should start from:

- order and sales lifecycle;
- returns and reverse flow;
- seller-side stock truth from internal systems such as `MoySklad`;
- finance and settlement context where relevant.

It should not assume a marketplace-side inventory truth layer equivalent to `WB FBW` or `Ozon FBO` unless later source review proves otherwise.

Live account checks now confirm:

- `campaignId = 87451672`
- `businessId = 114035980`
- `placementType = FBS`
- `apiAvailability = AVAILABLE`

This means the current checked account should be modeled as `FBS-like only` unless future source review discovers an additional campaign with materially different placement behavior.

## Working Mapping Assumption

Current live evidence shows three related seller-side identifiers:

- `offerId`
- `shopSku`
- seller article embedded in offer data

The first-wave rule should be:

- canonical seller article key = normalized seller-side article
- `offerId` and `shopSku` should be treated as equivalent seller-side identifiers when both are present
- `marketSku` is the marketplace-generated secondary identifier

Observed live evidence:

- `v1/businesses/{businessId}/orders` exposes `items[].offerId`
- `v2/campaigns/{campaignId}/returns` exposes `items[].shopSku`
- `v2/businesses/{businessId}/offer-mappings` exposes:
  - `offer.offerId`
  - `offer.vendorCode`
  - `mapping.marketSku`

Observed live examples on `2026-05-18` included:

- `offer.offerId = FG-DM-ZP-ZPG01`
- `offer.vendorCode = FG-DM-ZP-ZPG01`
- `mapping.marketSku = 4687717272`

This is strong evidence that the first-wave product mapping contract should use:

- primary seller-side key: normalized `offerId` / `shopSku`
- mandatory secondary marketplace key: `marketSku`

`Legal entity` should be treated consistently with the other marketplaces:

- it comes from account and campaign context, not from order or item rows.

## Product And Offer Layer

The checked first-wave product and offer probes are:

- `POST /v2/campaigns/{campaignId}/offers`
- `POST /v2/businesses/{businessId}/offer-mappings`
- `POST /v2/campaigns/{campaignId}/stats/skus`

Observed useful fields from `offer-mappings` included:

- `offer.offerId`
- `offer.vendorCode`
- `offer.name`
- `offer.category`
- `offer.barcodes`
- `offer.weightDimensions`
- `offer.basicPrice`
- `offer.campaigns`
- `mapping.marketSku`
- `mapping.marketCategoryId`
- `mapping.marketCategoryName`

Observed useful fields from `stats/skus` included:

- `shopSku`
- `marketSku`
- `name`
- `price`
- `categoryId`
- `categoryName`
- `weightDimensions`
- `warehouses`
- `tariffs`
- `pictures`

This makes `Yandex Market` product context richer than the first-wave product layer in `Ozon` and closer to a hybrid of:

- seller assortment mapping;
- marketplace category mapping;
- operational SKU metrics.

For the first implementation wave, the product and offer layer should therefore preserve:

- seller article mapping through `offerId` and `shopSku`
- marketplace identifier through `marketSku`
- category and dimension context
- basic price and placement status

## Orders And Sales Lifecycle

The checked first-wave order probes are:

- `POST /v1/businesses/{businessId}/orders`
- `GET /v2/campaigns/{campaignId}/orders`

The preferred first-wave order source should be:

- `POST /v1/businesses/{businessId}/orders`

because it already exposes business-level order lifecycle with item and delivery context.

Observed useful fields included:

- `orderId`
- `campaignId`
- `programType`
- `externalOrderId`
- `status`
- `substatus`
- `creationDate`
- `updateDate`
- `paymentType`
- `paymentMethod`
- `items`
- `prices`
- `delivery`
- `cancelRequested`
- `sourcePlatform`

Observed item-level fields included:

- `id`
- `offerId`
- `offerName`
- `count`
- `prices`

Observed delivery fields included:

- `delivery.type`
- `deliveryPartnerType`
- `dispatchType`
- `delivery.shipment.id`
- `delivery.shipment.shipmentDate`

At the current stage, the canonical order-date rule can be fixed without user escalation:

- canonical order date = `creationDate`

This is the earliest reliable observed business date in the checked order feed and is consistent with the broader project rule to anchor demand to order creation rather than later settlement.

For the first implementation wave, the canonical purchased-sale rule should be:

- `status = DELIVERED`
- `substatus = DELIVERY_SERVICE_DELIVERED`

Observed live non-sale lifecycle states included:

- `DELIVERY / DELIVERY_SERVICE_RECEIVED`
- `PICKUP / PICKUP_SERVICE_RECEIVED`
- `CANCELLED / ...`

So these must remain distinct and must not be collapsed into purchased sale.

For the first implementation wave, cancellation can already be treated as:

- `status = CANCELLED`

while preserving raw `substatus` for later refinement.

## Returns

The checked first-wave returns probe is:

- `GET /v2/campaigns/{campaignId}/returns`

Observed useful fields included:

- `id`
- `orderId`
- `creationDate`
- `updateDate`
- `shipmentRecipientType`
- `shipmentStatus`
- `refundStatus`
- `refundAmount`
- `amount`
- `returnType`
- `items`

Observed item-level fields included:

- `marketSku`
- `shopSku`
- `count`
- `instances[].status`
- `tracks[].trackCode`
- `decisions[]` where present

This is a materially useful returns source because it distinguishes:

- `UNREDEEMED`
- `RETURN`

and also carries reverse-flow and refund context.

The first-wave rule should therefore be:

- keep returns as a separate first-class source entity
- do not collapse them into negative sales
- do not treat order cancellation and post-sale return as the same business event

## Stock-Like Layer

The checked stock-like probes are:

- `POST /v2/campaigns/{campaignId}/offers/stocks`
- `POST /v2/campaigns/{campaignId}/stats/skus`

Observed live stock fields included:

- `warehouseId`
- `offerId`
- `stocks[].type`
- `stocks[].count`
- warehouse stock types such as:
  - `FIT`
  - `FREEZE`
  - `AVAILABLE`

This confirms that `Yandex Market` exposes a stock-like API surface.

However, under the current business model and live campaign type, this layer should be interpreted as:

- seller-published availability and warehouse-state signal
- useful for diagnostics and reconciliation
- not a core marketplace-stock truth layer analogous to `WB FBW` or `Ozon FBO`

So the first-wave rule should be:

- seller-side stock truth remains in `MoySklad`
- `Yandex Market` stock-like endpoints are optional supporting signals, not the backbone of inventory truth

## Finance And Reports

`Yandex Market` differs from `Wildberries` and `Ozon` by having a stronger async-report surface.

The checked live finance/report probes are:

- `POST /v2/reports/goods-realization/generate`
- `GET /v2/reports/info/{reportId}`

Observed live behavior:

- `goods-realization/generate` returned `200` with a `reportId`
- `reports/info/{reportId}` returned a completed report status and downloadable file URL

Additional report routes are doc-confirmed and at least partially live-confirmed through access and rate-limit responses:

- `POST /v2/reports/united-orders/generate`
- `POST /v2/reports/united-returns/generate`
- `POST /v2/reports/goods-turnover/generate`
- `POST /v2/reports/stocks-on-warehouses/generate`
- `POST /v2/reports/united-netting/generate`
- `POST /v2/reports/united-marketplace-services/generate`

For the first implementation wave, the economics layer should be modeled conservatively as:

- inline order prices from the order feed
- realized finance and settlement context from generated reports

The first-wave minimum finance/report contract should therefore include:

- `goods-realization`
- `united-orders`
- `united-returns`

while the broader marketplace-services and netting reports can remain useful extensions rather than hard blockers.

## Confirmed First-Wave Checked Endpoints

The following endpoint groups are now confirmed as relevant to the first-wave source contract:

- `GET /campaigns`
- `POST /v2/campaigns/{campaignId}/offers`
- `POST /v2/businesses/{businessId}/offer-mappings`
- `POST /v1/businesses/{businessId}/orders`
- `GET /v2/campaigns/{campaignId}/orders`
- `GET /v2/campaigns/{campaignId}/returns`
- `POST /v2/campaigns/{campaignId}/offers/stocks`
- `POST /v2/campaigns/{campaignId}/stats/skus`
- `POST /v2/reports/goods-realization/generate`
- `GET /v2/reports/info/{reportId}`

## What Looks Similar To Other Marketplaces

- legal entity comes from account and campaign context
- order, cancellation, and return must remain separate business semantics
- seller-side article mapping is required for canonical `SKU` join
- finance and settlement should be modeled separately from raw demand lifecycle

## What Looks Different From Wildberries And Ozon

- the checked account is `FBS`-only
- there is no checked evidence of a persistent marketplace-stock pool similar to `WB FBW` or `Ozon FBO`
- there is no separate first-wave sales stream like `Wildberries sales`
- there is no separate `FBO`/`FBS` posting family like `Ozon`
- the report surface is stronger and more operationally important than in `Wildberries`
- the product and offer layer exposes both seller mapping and marketplace mapping in a single contract

## Main Questions To Define

- whether additional non-`FBS` Yandex campaigns exist in the business and need separate modeling;
- whether stock-like endpoints should be loaded in first wave or kept as optional supporting signals only;
- which report families beyond `goods-realization`, `united-orders`, and `united-returns` should enter first-wave economics implementation;
- how far historical backfill is needed for orders, returns, and generated reports.

## Open Items

- extraction schedule;
- rate limits and history coverage;
- report-generation cadence and retention policy;
- reconciliation rules across:
  - orders;
  - returns;
  - reports;
  - `MoySklad` seller-side inventory and commissioner flows where relevant.
