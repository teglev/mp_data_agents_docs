# Status

## Purpose

This file provides a short operational snapshot of where the project stands now.

## Current Date

- `2026-05-18`

## Current State

- Core product frame is established.
- Canonical `SKU`, sales, inventory, and replenishment contracts are documented.
- `MoySklad` source contract is documented to a first-wave MVP level.
- `Wildberries` source contract is documented to a first-wave MVP level.
- `Ozon` source contract is documented to a first-wave MVP level.
- `Yandex Market` source contract is documented to a first-wave MVP level.
- `MoySklad`, `Wildberries`, `Ozon`, and `Yandex Market` checked technical contracts are validated against live endpoints.
- First-wave DDL foundation for `ops`, `raw`, and curated `stg` mapping tables exists and applies successfully.
- First-wave staging SQL skeletons exist for confirmed `MoySklad`, `Wildberries`, `Ozon`, and `Yandex Market` outputs.
- The first controlled raw load into the local database has been completed.
- QA smoke checks and operational smoke-run scripts exist.
- Confirmed `Ozon` and `Yandex Market` raw DDL and raw-ingestion runtime now exist.
- Controlled raw writes for confirmed `Ozon` and `Yandex Market` streams have succeeded against the local database.
- All four marketplace and core source contracts now exist at first-wave checked-contract level.
- `Wildberries` `FBW` stock history remains useful, but it is no longer treated as a critical-path blocker for entering reconstruction.
- The current hard-stop boundary is now explicit:
  - `MoySklad` inbound and goods-receipt semantics
  - true marketplace-side `FBW` and `FBO` stock-balance semantics
- Corrected `MoySklad` historical raw coverage is now proven across the key document and profitability streams from `2024-01-01` through the current horizon.
- `Ozon` staging views for reference, transactions, returns, current stocks, and finance now resolve against live raw data rather than empty stubs.

## Completed Recently

- Defined `MoySklad` first-wave source scope for reconstruction.
- Separated observed stock snapshot history from curated daily Agat stock.
- Fixed profitability grain for `MoySklad` marketplace and legal-entity context.
- Defined `Wildberries` first-wave source blocks:
  - product or offer layer
  - transaction and event layer
  - stock layer
  - financial reports layer
- Fixed `Wildberries` business rules for `FBS` versus `FBW`.
- Applied raw DDL for confirmed `MoySklad` and `Wildberries` tables.
- Applied staging view skeletons for confirmed `MoySklad` and `Wildberries` outputs.
- Loaded controlled raw samples into Postgres for:
  - `wildberries seller-info`
  - `wildberries product-cards`
  - `wildberries orders`
  - `wildberries sales`
  - `wildberries returns`
  - `wildberries current-stocks`
  - `wildberries realization-report`
  - `moysklad products`
  - `moysklad stock-all`
  - `moysklad stock-bystore`
  - `moysklad moves`
  - `moysklad demands`
  - `moysklad salesreturns`
  - `moysklad commissionreportins`
  - `moysklad losses`
  - `moysklad inventories`
  - `moysklad profit-byproduct`
- Executed staging and smoke-check scripts successfully against local Postgres.
- Defined and validated the first-wave `Ozon` source contract, including `FBO`/`FBS`, returns, stocks, finance, and manual historical stock supplement.
- Defined and validated the first-wave `Yandex Market` source contract, including `FBS` lifecycle, returns, offer mappings, stock-like supporting signals, and async reports.
- Added pre-raw-loading staging interface stubs for confirmed `Ozon` and `Yandex Market` outputs.
- Added raw DDL for confirmed `Ozon` streams.
- Added raw DDL for confirmed `Yandex Market` streams.
- Added controlled-load runtime for confirmed `Ozon` streams:
  - `product-list`
  - `product-attributes`
  - `postings-fbo`
  - `posting-fbo-details`
  - `postings-fbs`
  - `posting-fbs-details`
  - `returns`
  - `current-stocks`
  - `finance-transactions`
- Added controlled-load runtime for confirmed `Yandex Market` streams:
  - `campaigns`
  - `offers`
  - `offer-mappings`
  - `orders-business`
  - `orders-campaign`
  - `returns`
  - `offer-stocks-supporting`
  - `stats-skus`
  - `goods-realization-report`
  - `united-orders-report`
  - `united-returns-report`
- Added manual-import loader path for `Ozon` turnover stock supplement into `raw.oz_turnover_stock_history_manual`.
- Reclassified `Wildberries` `FBW` stock-history extraction from a reconstruction blocker to a later validation and enrichment layer.
- Applied live-backed `Ozon` staging views for:
  - `stg.oz_product_offer_map`
  - `stg.oz_postings_fbo`
  - `stg.oz_postings_fbs`
  - `stg.oz_posting_status_interpretation`
  - `stg.oz_returns`
  - `stg.oz_current_stocks`
  - `stg.oz_turnover_stock_history_manual`
  - `stg.oz_finance_transactions`
- Fixed `Ozon` detail ingestion so that:
  - posting-detail fetches no longer truncate to the first `limit` posting numbers in a window;
  - detail fetches use retry logic for transient transport failures;
  - historical detail backfill now runs on weekly windows instead of monthly windows.

## In Progress

- Closing the remaining `Ozon` historical raw gap, especially `posting-fbs-details`, through the current horizon.

## Blocked

- `MoySklad` inbound and procurement interpretation:
  - purchase orders
  - supplies
  - goods receipts
- This is blocked pending clarification from the business owner.
- Marketplace-side true `FBW` / `FBO` stock-balance semantics are blocked pending owner guidance and must stop further work that depends on final marketplace inventory truth.
- `Ozon` `posting-fbs-details` historical completion is still incomplete because one current-horizon window is failing with intermittent SSL transport errors.

## Next Steps

1. Close the remaining `Ozon` historical raw gap, especially `posting-fbs-details`, through the current horizon.
2. Push non-blocked staging and QA work forward using the now-proven corrected `MoySklad` historical raw layer.
3. Start event-based reconstruction work that does not depend on inbound receipts or final marketplace-side stock-balance semantics.
4. Stop at the blocker boundary before advancing marketplace-balance truth logic or inbound-dependent reconstruction logic.

## Implementation Readiness

The project is now ready for controlled raw loading on confirmed `MoySklad`, `Wildberries`, `Ozon`, and `Yandex Market` scope.

For `Ozon` and `Yandex Market`, the following are already true:

- checked source contracts exist;
- raw/staging boundary is defined;
- raw DDL exists;
- raw-ingestion runtime exists;
- controlled raw writes into local Postgres have succeeded.

Before broader implementation continues past the blocker boundary, the team still needs:

- inbound and procurement clarification for `MoySklad`;
- final owner-approved semantics for true marketplace-side `FBW` / `FBO` stock balances;
- completion of the remaining critical historical raw coverage for `Ozon`;
- maturation of the QA contract from smoke checks into full reconstruction QA.
