# MoySklad Source

## Purpose

This document describes how `MoySklad` is used as a source in the project.

The current version reflects source-review findings confirmed from live checks on `2026-05-17`.

## Role In The System

`MoySklad` is one of the main internal operational sources in the project.

At the current stage, it is important primarily as a source of:

- warehouse inventory data;
- warehouse movement data;
- shipment data from the main warehouse to marketplace commissioners;
- commissioner reporting data used for factual sales and returns interpretation;
- factual product cost and profitability context.

`MoySklad` is not treated as the single source of truth for every product attribute.

However, it is a key source for internal stock reality, cost context, and warehouse-side operational history.

## Access Note

`MoySklad` API access requires compressed response handling.

During live checks on `2026-05-17`, requests without `Accept-Encoding: gzip` or equivalent compressed handling returned `415`.

This should be treated as a required implementation note for the ingestion layer rather than as an optional optimization.

## Warehouses

`MoySklad` contains multiple warehouse types.

At the current stage, the main operational warehouse is:

- `Розничный склад Агат`

This is the main warehouse from which stock is transferred to marketplaces.

For the MVP analytical model, `Розничный склад Агат` is the only central own-warehouse stock location.

Other internal warehouses are not treated as equal analytical stock pools.

Instead, they matter primarily as sources of inflow to or outflow from `Розничный склад Агат`.

For marketplace sales availability, the key stock interpretation rule is:

- only stock in the status `available` should be treated as sellable for marketplace transfer;
- stock held in reserve must not be treated as available for marketplace sales;
- if stock exists physically but is reserved, the effective marketplace-facing stock from `Agat` should be treated as `0`, unless the marketplaces already hold their own stock for that `SKU`.

For the MVP, `available` stock on `Розничный склад Агат` may be treated as the canonical signal of current own-warehouse inventory.

The stock report includes at least the following relevant balance states:

- stock;
- reserve;
- awaiting;
- available.

## Cost And Price

The stock report in `MoySklad` contains estimated cost information.

This cost information is relevant to the project.

At the current stage, this stock-report cost should be treated as a current reference cost signal for inventory context.

The stock report also contains a price field, but that price must not be used in project calculations.

For this project, the price shown in the stock report is non-canonical and should be ignored in analytical calculations.

## Returns

`MoySklad` contains return-related flows that may affect warehouse interpretation.

Returns may arrive directly to `Розничный склад Агат`.

Under the newer operating process, returns may first go to:

- `Стеллаж с возвратами`

and only later move back into the main warehouse flow.

This return-routing behavior is important to preserve in source documentation even if its analytical impact is not yet fully defined.

For the MVP, these additional warehouses are relevant mainly because they explain stock movements affecting `Розничный склад Агат`.

## Commissioner Model

`MoySklad` contains data about goods transferred to commissioners, which in this project correspond to marketplaces.

This is represented through reports such as:

- goods on consignment or goods transferred to commissioners;
- commissioner reports;
- shipments to commissioner warehouses.

There is no single generic commissioner warehouse in business terms.

For the project, commissioner contexts must be treated as separate pairs such as:

- `IP Frost - Ozon`
- `IP Frost - Wildberries`
- `IP Frost - Yandex Market`
- `IP Vitu - Ozon`
- `IP Vitu - Wildberries`

These commissioner warehouse contexts are important for later reconstruction of what was historically available on marketplace-side stock.

That reconstruction logic is complex and must be designed separately.

## Sales, Returns, And Shipments Through Commissioners

When a marketplace order occurs, the item is transferred from `Agat` to the relevant commissioner context.

From there, it may:

- be sold through the commissioner report flow;
- be returned from the customer into commissioner-side stock;
- in rarer cases move back toward the seller's own warehouse flow.

Commissioner reports are created periodically:

- typically weekly for `Ozon` and `Wildberries`;
- typically monthly for `Yandex Market`.

These reports are important because they describe what was sold and what was returned on the marketplace side.

## Profitability And Factual Cost

`MoySklad` is an important source of factual cost at the moment of sale.

This matters because stock on hand may contain units with different costs, while the factual cost fixed at the sale moment becomes the relevant truth for profitability analysis.

The profitability report built on top of commissioner reporting is therefore important to the project.

At the current stage, it should support at least:

- factual cost per sold unit;
- profit per unit;
- aggregate profitability for the selected period.

For analytical sales economics, factual unit cost and profit should be taken from profitability and commissioner-report-based logic rather than from the stock balance report.

The project is expected to use:

- weekly profitability views for recent incomplete-period analysis;
- calendar-month profitability views for historical storage and stable period analysis.

These weekly and monthly profitability views should be treated as part of the target data contract derived from `MoySklad`-based profitability data.

## Movements

`MoySklad` movement data is also important and should be preserved.

Movements may help identify:

- when stock was accepted from supply into warehouse;
- when stock moved between internal warehouse contexts;
- when returns changed warehouse state;
- other operational transitions relevant to stock interpretation.

## Shipments

Shipments from `Розничный склад Агат` to commissioner warehouses are a key source document.

These shipments represent units handed over to marketplaces.

Those units may later:

- be sold;
- be cancelled or not purchased;
- remain on marketplace-side stock;
- return through marketplace return flows.

At the current stage, shipment data should not automatically be treated as a canonical direct measure of marketplace-side available inventory.

Instead, shipments should be treated as an important source signal for later reconstruction of marketplace-side stock history.

## Observed Account Structure

The API review performed on 2026-05-14 confirmed that the account contains:

- 9 warehouses;
- 3 own legal entities;
- 22 counterparties;
- 2018 products;
- 60 product folders;
- 0 product variants;
- 512 received commissioner reports;
- 4666 shipment documents;
- 1688 sales return documents;
- 5003 customer order documents;
- 665 stock movement documents;
- 37 supply documents;
- 35 purchase order documents;
- 74 stock capitalization documents;
- 58 stock write-off documents;
- 9 inventory count documents.

The key warehouse names observed through the API include:

- `Розничный Склад Агат`;
- `Стеллаж с возвратами`;
- `Техническая упаковка`;
- `Склад с бракованным товаром`;
- `Склад Авито`;
- technical transfer warehouses.

The account also contains marketplace counterparties such as:

- `Магазин на Wildberries`;
- `OZON FBO`;
- `Маркетплейс от Яндекс.Маркета`;
- `Avito`;
- `СберМегаМаркет`.

These observed names are source-system labels. The processed layer must map them into canonical marketplace, legal-entity, and location-type dimensions rather than relying on free-text names inside calculations.

## Confirmed First-Wave Checked Endpoints

The following first-wave endpoints returned `200` during live checks on `2026-05-17`:

- `GET https://api.moysklad.ru/api/remap/1.2/entity/product?limit=1`
- `GET https://api.moysklad.ru/api/remap/1.2/report/stock/all?limit=1`
- `GET https://api.moysklad.ru/api/remap/1.2/entity/move?limit=1`
- `GET https://api.moysklad.ru/api/remap/1.2/entity/demand?limit=1`
- `GET https://api.moysklad.ru/api/remap/1.2/entity/salesreturn?limit=1`
- `GET https://api.moysklad.ru/api/remap/1.2/entity/commissionreportin?limit=1`
- `GET https://api.moysklad.ru/api/remap/1.2/report/profit/byproduct?limit=1&momentFrom=2026-05-01%2000:00:00&momentTo=2026-05-17%2023:59:59`

## Required Raw Extraction

The raw layer must preserve `MoySklad` data close to the API shape.

Every raw table must store at least:

- source object `id`;
- source object `meta.href`;
- source object `type`;
- source `updated` timestamp where present;
- extraction timestamp;
- raw JSON payload;
- deletion or archival signal where present.

### Reference Entities

The required raw reference entities are:

- `entity/product`;
- `entity/productfolder`;
- `entity/store`;
- `entity/organization`;
- `entity/counterparty`;
- `entity/uom`;
- `entity/currency`;
- optional product metadata attributes from `entity/product/metadata` when easily available.

Product extraction is required because `article` currently carries the strongest candidate for the internal `SKU` code.

Product folders are required for source-side category context, but they must not become the canonical category contract by themselves.

Counterparties are required because marketplace commissioners are represented as counterparties in `MoySklad`.

Product metadata attributes are not a required first-wave source block beyond fields that are easy to preserve during product extraction.

`Barcode` is currently only an optional enrichment field.

The checked `product` source includes fields such as:

- `accountId`
- `archived`
- `article`
- `attributes`
- `barcodes`
- `buyPrice`
- `code`
- `country`
- `description`
- `externalCode`
- `group`
- `id`
- `meta`
- `name`
- `owner`
- `pathName`
- `productFolder`
- `salePrices`
- `uom`
- `updated`
- `volume`
- `weight`

Observed examples confirm that:

- `article` is present and usable for `SKU` mapping
- `pathName` carries useful source-side catalog context
- `barcodes` exist but remain optional first-wave enrichment

`entity/variant` remains on the watch list, but it is not part of the required first-wave extraction because no variants were observed in the reviewed account.

### Inventory Reports

The required raw inventory reports are:

- `report/stock/all`;
- `report/stock/bystore`;
- `report/turnover/all`.

`report/stock/all` must be stored as a point-in-time stock snapshot at extraction time.

`report/stock/bystore` must be stored as a point-in-time stock snapshot by source warehouse at extraction time.

The stock snapshot must preserve at least:

- product reference;
- `article`;
- `code`;
- source folder;
- `stock`;
- `reserve`;
- `inTransit`;
- `quantity` or equivalent total balance field where provided;
- `price`;
- `salePrice`;
- `stockDays` where provided.

For analytical inventory calculations, `available` must be derived as `stock - reserve` unless a more explicit source field is available in the selected endpoint.

The checked `stock/all` source includes fields such as:

- `article`
- `code`
- `externalCode`
- `folder`
- `image`
- `inTransit`
- `meta`
- `name`
- `price`
- `quantity`
- `reserve`
- `salePrice`
- `stock`
- `stockDays`
- `uom`

Observed examples confirm that:

- `stock`
- `reserve`
- `inTransit`
- `price`
- `salePrice`
- `stockDays`

are available directly in the checked source.

`report/turnover/all` must be stored as a period-based report. It is not a substitute for daily stock snapshots, but it is useful for backfills, reconciliation, and historical stock movement validation.

### Operational Documents

The required raw document headers and positions are:

- `entity/move` and `entity/move/{id}/positions`;
- `entity/demand` and `entity/demand/{id}/positions`;
- `entity/salesreturn` and `entity/salesreturn/{id}/positions`;
- `entity/commissionreportin` and `entity/commissionreportin/{id}/positions`;
- `entity/loss` and `entity/loss/{id}/positions`;
- `entity/inventory` and `entity/inventory/{id}/positions`.

The following procurement and inbound-related documents remain blocked pending business clarification and are not part of the confirmed first-wave source scope:

- `entity/purchaseorder` and `entity/purchaseorder/{id}/positions`;
- `entity/supply` and `entity/supply/{id}/positions`;
- `entity/enter` and `entity/enter/{id}/positions`.

`entity/customerorder` is not part of the confirmed first-wave source scope for the current MVP.

The checked document header sources include the following observed fields:

- `move`
  - `accountId`
  - `applicable`
  - `created`
  - `description`
  - `externalCode`
  - `files`
  - `group`
  - `id`
  - `meta`
  - `moment`
  - `name`
  - `organization`
  - `owner`
  - `positions`
  - `printed`
  - `published`
  - `rate`
  - `shared`
  - `sourceStore`
  - `sum`
  - `targetStore`
  - `updated`
- `demand`
  - `accountId`
  - `agent`
  - `applicable`
  - `contract`
  - `created`
  - `customerOrder`
  - `externalCode`
  - `files`
  - `group`
  - `id`
  - `meta`
  - `moment`
  - `name`
  - `organization`
  - `organizationAccount`
  - `owner`
  - `payedSum`
  - `positions`
  - `printed`
  - `published`
  - `rate`
  - `shared`
  - `store`
  - `sum`
  - `updated`
  - `vatEnabled`
- `salesreturn`
  - `agent`
  - `demand`
  - `organization`
  - `store`
  - plus the common document fields above
- `commissionreportin`
  - `agent`
  - `commissionPeriodStart`
  - `commissionPeriodEnd`
  - `commitentSum`
  - `organization`
  - `payments`
  - `positions`
  - `returnToCommissionerPositions`
  - `rewardPercent`
  - `rewardType`
  - plus the common document fields above

These checked fields support the already documented first-wave needs for:

- store-to-store movement tracing
- own-warehouse to commissioner shipment interpretation
- return-flow interpretation
- period-based commissioner settlement interpretation

Document headers must preserve:

- document `id`;
- document number or name;
- document status or state where present;
- `moment`;
- `created`;
- `updated`;
- source organization;
- source counterparty or agent where present;
- source store, target store, or agent store where present;
- applicable rate, sum, and applicable document links.

Document positions must preserve:

- position `id`;
- parent document `id`;
- product or assortment reference;
- source `article` where present or resolvable;

### Profitability Report

The checked profitability source is:

- `GET https://api.moysklad.ru/api/remap/1.2/report/profit/byproduct`

The checked report includes fields such as:

- `assortment`
- `margin`
- `profit`
- `returnCost`
- `returnCostSum`
- `returnPrice`
- `returnQuantity`
- `returnSum`
- `salesMargin`
- `sellCost`
- `sellCostSum`
- `sellPrice`
- `sellQuantity`
- `sellSum`

Observed examples confirm that first-wave profitability extraction can directly preserve:

- `profit`
- `margin`
- `sellQuantity`
- `sellPrice`
- `sellCost`
- `returnQuantity`

for the later processed profitability layer.
- quantity;
- price;
- discount;
- VAT fields where present;
- cost-related fields where present;
- reserve-related fields where present;
- links to related entities where present.

`entity/commissionreportout` is not required for the current MVP because the API review found no records, but the endpoint should remain on the watch list.

### Profitability Reports

The required raw profitability report is:

- `report/profit/byproduct`.

This report must be extracted by explicit period windows and stored as a period snapshot.

The raw payload must preserve at least:

- report period;
- product reference;
- `article`;
- sold quantity;
- average sell price;
- factual sell cost;
- sell sum;
- sell cost sum;
- return quantity;
- return sum;
- return cost sum;
- profit;
- margin;
- sales margin.

This report is the first canonical source candidate for factual cost and actual historical profitability.

## Required MoySklad-Derived Aggregates

The project should build the following processed aggregates from `MoySklad` raw data.

### SKU And Mapping Aggregates

`ms_sku_assortment_map`

Grain: one row per `MoySklad` assortment object.

Purpose: map `MoySklad` products to internal `SKU`.

Required fields:

- `moysklad_product_id`;
- `moysklad_article`;
- internal `SKU` candidate;
- product name;
- source product code;
- product folder path;
- brand attribute where present;
- replenishment eligibility candidate;
- archived flag.

`moysklad_article` is the initial candidate for internal `SKU`, but the processed model must allow manual overrides and duplicate-resolution rules.

The default rule is `moysklad_article -> internal SKU` as a `1:1` mapping.

Duplicate `article` values in `MoySklad` must be treated as a data quality error rather than as a normal business case.

### Location And Commissioner Aggregates

`ms_location_context_map`

Grain: one row per `MoySklad` warehouse.

Purpose: classify source warehouses into canonical location contexts.

Required fields:

- `moysklad_store_id`;
- source warehouse name;
- parent warehouse group;
- canonical location type;
- own-warehouse availability flag;
- replenishment-relevant inventory flag;
- technical warehouse flag;
- return-routing warehouse flag.

The first-pass classification may be proposed automatically from warehouse names, but the mapping must be manually reviewed.

After review, this table becomes a curated mapping table and must not depend on free-text warehouse-name logic inside downstream calculations.

`ms_commissioner_context_map`

Grain: one row per commissioner counterparty and legal-entity mapping.

Purpose: map marketplace-related counterparties into `marketplace + legal entity` contexts.

Required fields:

- `moysklad_counterparty_id`;
- source counterparty name;
- canonical marketplace;
- canonical legal entity where derivable;
- commissioner flow type;
- active flag;
- mapping confidence or manual confirmation flag.

The first-pass classification may be proposed automatically from counterparty names, but the mapping must be manually reviewed.

After review, this table becomes a curated mapping table and must not depend on free-text counterparty-name logic inside downstream calculations.

### Inventory Aggregates

`ms_stock_snapshot_by_sku_store_ts`

Grain: one row per extraction timestamp, internal `SKU`, and `MoySklad` warehouse.

Purpose: preserve observed own-warehouse inventory history.

Required metrics:

- stock;
- reserve;
- available stock;
- in-transit quantity reported by `MoySklad`;
- source stock value;
- current reference cost from stock report.

This is an observed snapshot layer and must preserve every extracted point-in-time snapshot.

It must not collapse multiple snapshots from the same day into one row at this layer.

`ms_agat_available_stock_daily`

Grain: one row per calendar day and internal `SKU`.

Purpose: provide the curated canonical own-warehouse inventory input for replenishment.

Required metrics:

- `Agat` stock;
- `Agat` reserve;
- `Agat` available stock;
- stock value at current reference cost;
- source extraction timestamp.

This is not a raw snapshot history table.

It is a business-facing daily layer derived from the observed `MoySklad` stock snapshots for `Розничный склад Агат`.

The exact rule for selecting the canonical daily snapshot remains an open item until the extraction schedule is stabilized.

`ms_inventory_movement_ledger`

Grain: one row per document-position effect and inventory direction.

Purpose: provide a traceable event ledger for inventory history and reconciliation.

Required fields:

- event date;
- source document type;
- source document id;
- source position id;
- internal `SKU`;
- source warehouse;
- target warehouse;
- organization;
- counterparty;
- movement direction;
- affected warehouse;
- quantity delta;
- source amount;
- source cost where present.

This ledger must not replace observed daily snapshots. It is used for backfill, reconciliation, and explanation of inventory changes.

Every movement record must be normalized into directional stock effects.

For example:

- internal transfer documents produce separate `outflow` and `inflow` rows;
- one-sided warehouse effects such as write-offs or capitalizations produce one directional row;
- inventory adjustments must also be expressed through directional quantity changes.

### In-Transit And Purchase Aggregates

`ms_expected_inbound`

This block is intentionally not finalized.

The inbound and procurement interpretation for `MoySklad` remains blocked pending business clarification of supplier-order and goods-receipt workflows.

The project must not yet assume that purchase orders, supplies, goods receipts, and in-transit inventory can be merged into one business meaning.

### Sales, Returns, And Profitability Aggregates

`stg.ms_commissioner_report_positions`

Grain: one row per commissioner-report position.

Purpose: preserve traceable detailed commissioner-report lines before business aggregation.

Required fields:

- commissioner report id;
- commissioner report position id;
- internal `SKU`;
- commissioner counterparty;
- legal entity;
- marketplace;
- report period start;
- report period end;
- sold quantity;
- returned quantity;
- gross sales amount;
- return amount.

`ms_commissioner_sales_returns`

Grain: one row per report period, internal `SKU`, marketplace, and legal entity.

Purpose: normalize `MoySklad` commissioner-report sales and returns for factual marketplace-side interpretation.

Required metrics:

- sold quantity;
- returned quantity;
- gross sales amount;
- return amount;
- commissioner counterparty;
- organization;
- report period start;
- report period end.

For this aggregate, `marketplace` and `legal_entity` are mandatory dimensions.

Records without resolved `marketplace` and `legal_entity` are invalid and must fail QA rather than being stored as unknown business context.

`ms_actual_profitability_by_sku_period`

Grain: one row per period, internal `SKU`, marketplace, and legal entity.

Purpose: provide factual historical profitability for reports and replenishment prioritization.

Required metrics:

- sold quantity;
- returned quantity;
- sell sum;
- sell cost sum;
- return sum;
- return cost sum;
- factual gross profit;
- margin;
- sales margin;
- factual unit cost;
- factual profit per unit.

For this aggregate, `marketplace` and `legal_entity` are mandatory dimensions.

Records without resolved `marketplace` and `legal_entity` are invalid and must fail QA rather than being stored as unknown business context.

`ms_current_reference_cost_by_sku`

Grain: one row per internal `SKU` as of extraction date.

Purpose: provide the current modeled cost input from stock or latest inbound context.

Required metrics:

- current reference unit cost from stock report;
- latest inbound unit cost where derivable;
- selected modeled cost;
- cost source;
- cost source date.

Actual sale cost and current modeled cost must remain separate fields and must not be collapsed into a generic cost metric.

### Reconciliation Aggregates

`ms_inventory_reconciliation_daily`

Grain: one row per date, internal `SKU`, and location context.

Purpose: compare observed snapshots, movement-ledger reconstruction, commissioner reports, and marketplace API inventory where applicable.

Required metrics:

- observed stock;
- reconstructed stock;
- marketplace factual stock where available;
- difference quantity;
- difference value;
- reconciliation status;
- most likely source of difference where derivable.

This is a target control layer rather than a required first-wave MVP aggregate.

For the MVP, lightweight reconciliation logic and QA checks are still required for historical inventory reconstruction even if this full aggregate is not implemented immediately.

## Main Questions To Define

- which warehouse locations participate in the MVP analytical model;
- how commissioner contexts are mapped into canonical legal-entity and marketplace dimensions;
- how goods-on-consignment balances are transformed into marketplace-side inventory history;
- how shipment, commissioner report, and profitability data are linked at `SKU` level;
- how return routes through `Стеллаж с возвратами`, `Техническая упаковка`, and other technical warehouses should affect analytical inventory logic;
- which timestamps from each document type are required in the processed layer.

## Open Items

- final stable identifier strategy for `MoySklad` products, documents, warehouses, and commissioners;
- extraction schedule;
- backfill strategy;
- daily snapshot selection rule for `ms_agat_available_stock_daily`;
- exact treatment of technical warehouses in analytical stock;
- final method for historical marketplace stock reconstruction from commissioner-side data;
- final interpretation of cancellation versus return flows inside `MoySklad` documents;
- inbound and procurement interpretation for purchase orders, supplies, and goods receipts;
- reconciliation rules.
