# Decision Log

## Purpose

This file records high-impact decisions that shape the project model, source contracts, and implementation direction.

Keep entries short and durable.

## Decisions

- 2026-05-17 `DEC-001`: Internal `SKU` is the canonical physical inventory unit.
  Impact: recommendation, inventory, and profitability logic center on internal `SKU`.

- 2026-05-17 `DEC-002`: `TX` variants are separate `SKU`s and are excluded from replenishment.
  Impact: non-replenishable items must be filtered before replenishment mart generation.

- 2026-05-17 `DEC-003`: Legal entity does not redefine `SKU` identity.
  Impact: one physical product remains one internal `SKU` across multiple legal entities.

- 2026-05-17 `DEC-004`: `Order` and `sale` are separate concepts; `sale` is a purchased order.
  Impact: full order lifecycle must be preserved even when replenishment uses purchased demand only.

- 2026-05-17 `DEC-005`: Sales analysis uses order date as the primary business date.
  Impact: demand and velocity calculations must anchor to order date rather than later settlement dates.

- 2026-05-17 `DEC-006`: Historical inventory must distinguish observed snapshot history from reconstructed history.
  Impact: inventory reconstruction cannot assume every source provides true daily balance history.

- 2026-05-17 `DEC-007`: Undated inbound is visible in reports but must not affect replenishment projection.
  Impact: only dated inbound can participate in time-based inventory projection.

- 2026-05-17 `DEC-008`: `MoySklad` `available` stock on `Розничный склад Агат` is the canonical own-warehouse stock signal for MVP.
  Impact: replenishment uses curated Agat available stock rather than generic raw stock fields.

- 2026-05-17 `DEC-009`: Actual sale cost and current modeled cost must remain separate.
  Impact: retrospective profitability and replenishment costing cannot share one generic `cost` field.

- 2026-05-17 `DEC-010`: `MoySklad` observed stock snapshots and curated daily Agat stock are different layers.
  Impact: snapshot history keeps timestamp grain; daily Agat stock is a curated business-facing layer.

- 2026-05-17 `DEC-011`: `MoySklad` inbound and procurement interpretation is blocked pending business clarification.
  Impact: `purchaseorder`, `supply`, and `enter` are not part of the confirmed first-wave source scope.

- 2026-05-17 `DEC-012`: `MoySklad` profitability aggregates must always include `marketplace` and `legal_entity`.
  Impact: profitability grain is fixed; unresolved context is a QA error, not a nullable normal state.

- 2026-05-17 `DEC-013`: `Wildberries` stock truth is canonical only for `FBW`.
  Impact: `FBS` stock on hand remains sourced from seller-side systems such as `MoySklad`.

- 2026-05-17 `DEC-014`: `Wildberries` historical `FBW` stock must be reconstructed event-first, not snapshot-first.
  Impact: snapshots are validation and recent-history support, not the backbone of long-range stock history.

- 2026-05-17 `DEC-015`: `Wildberries` financial reports are economics-first, not primary sales truth.
  Impact: sales truth must come from event/order flows while finance reports supply commissions, logistics, and related economics.

- 2026-05-18 `DEC-016`: `Ozon` uses `offer_id` as the primary seller-article mapping key, and first-wave demand date is schema-specific.
  Impact: `offer_id` maps to internal `SKU`; `FBO` uses `created_at` as canonical order date and `FBS` uses `in_process_at`.

- 2026-05-18 `DEC-017`: `Ozon` purchased sale is defined by posting lifecycle, not a separate sales feed.
  Impact: first-wave `Ozon` sales logic treats `status=delivered` plus `substatus=posting_received` as canonical purchased sale.

- 2026-05-18 `DEC-018`: `Ozon` historical stock supplement may use manual turnover reports until API automation is confirmed.
  Impact: `Оборотная ведомость по товарам` is a valid manual-import source for historical `FBO` stock evidence.

- 2026-05-18 `DEC-019`: The current `Yandex Market` account is modeled as `FBS`-only and not as a persistent marketplace-stock pool.
  Impact: seller-side stock truth remains in `MoySklad`; `Yandex` stock-like endpoints are supporting signals rather than core marketplace-stock truth.

- 2026-05-18 `DEC-020`: `Yandex Market` canonical purchased sale is derived from order lifecycle, not from a separate sales stream.
  Impact: first-wave `Yandex` sales logic treats `status=DELIVERED` plus `substatus=DELIVERY_SERVICE_DELIVERED` as canonical purchased sale and uses `creationDate` as order date.

- 2026-05-18 `DEC-021`: `Wildberries` `FBW` stock-history extraction is temporarily removed from the critical path for reconstruction readiness.
  Impact: the team may proceed into reconstruction after closing `Ozon` and corrected `MoySklad` historical raw coverage; `WB FBW` stock history remains a later validation and enrichment layer rather than a blocker.

- 2026-05-18 `DEC-022`: The only hard blockers that must stop further progress without owner input are `MoySklad` inbound receipts/procurement semantics and true marketplace-side `FBW`/`FBO` stock-balance semantics.
  Impact: all other raw, staging, QA, and reconstruction work should continue without waiting on these topics, but work that depends on these semantics must not proceed past the blocker boundary.
