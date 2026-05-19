# Work Queue

## Purpose

This file tracks active and upcoming project tasks in a compact operational format.

Use one row per task.

## Status Rules

Allowed statuses:

- `todo`
- `in_progress`
- `blocked`
- `review`
- `done`

## Queue

| id | title | owner | status | depends_on | artifact |
| --- | --- | --- | --- | --- | --- |
| CORE-001 | Stabilize core product frame and scope | agent | done | - | docs/core/product_brief.md, docs/core/system_scope.md, docs/core/replenishment_logic.md |
| CONTRACT-001 | Define canonical SKU model | agent | done | CORE-001 | docs/contracts/sku_model.md |
| CONTRACT-002 | Define sales and inventory contracts | agent | done | CORE-001 | docs/contracts/sales_inventory_contracts.md |
| CONTRACT-003 | Define replenishment contract | agent | done | CONTRACT-001, CONTRACT-002 | docs/contracts/replenishment_contract.md |
| SOURCE-MS-001 | Define MoySklad source contract for MVP reconstruction | agent | done | CONTRACT-001, CONTRACT-002, CONTRACT-003 | docs/sources/moysklad.md |
| SOURCE-WB-001 | Define Wildberries source contract for MVP reconstruction | agent | done | CONTRACT-001, CONTRACT-002, CONTRACT-003 | docs/sources/wildberries.md |
| SOURCE-OZ-001 | Define Ozon source contract for MVP reconstruction | agent | done | CONTRACT-001, CONTRACT-002 | docs/sources/ozon.md |
| SOURCE-YM-001 | Define Yandex Market source contract for MVP reconstruction | agent | done | CONTRACT-001, CONTRACT-002 | docs/sources/yandex_market.md |
| SOURCE-MS-002 | Clarify MoySklad inbound and procurement flow | owner | blocked | SOURCE-MS-001 | docs/sources/moysklad.md |
| MART-001 | Refine first-wave replenishment mart contract after source review | agent | todo | SOURCE-MS-001, SOURCE-WB-001, SOURCE-OZ-001, SOURCE-YM-001 | docs/marts/replenishment_mart.md |
| REPORT-001 | Define replenishment report contract | agent | todo | MART-001 | docs/reports/replenishment_report.md |
| IMPL-001 | Define first-wave raw and staging DDL boundary | data_engineer | review | SOURCE-MS-001, SOURCE-WB-001, SOURCE-OZ-001, SOURCE-YM-001 | docs/core/status.md |
| IMPL-001A | Create first-wave DDL foundation for raw and staging layers | data_engineer | done | IMPL-001 | sql/ddl |
| IMPL-001B | Create shared runtime skeleton and source config skeletons | agent | done | IMPL-001 | python/common, configs/sources |
| IMPL-001C | Create raw ingestion skeletons for confirmed MoySklad and Wildberries source groups | agent | done | IMPL-001A, IMPL-001B | python/ingest |
| IMPL-001D | Create first-wave staging SQL skeletons for all confirmed source outputs | data_engineer | done | IMPL-001A | sql/staging |
| IMPL-001E | Create QA skeleton and smoke-run entrypoints | agent | done | IMPL-001A, IMPL-001B, IMPL-001C, IMPL-001D | sql/qa, scripts/dev, tests |
| QA-001 | Define first-wave QA checks for reconstruction | agent | done | IMPL-001 | docs/core/status.md |
| IMPL-001F | Create raw DDL expansion for confirmed Ozon and Yandex Market streams | data_engineer | done | IMPL-001A | sql/ddl |
| IMPL-001G | Extend raw ingestion skeletons from MoySklad and Wildberries to Ozon and Yandex Market | agent | done | IMPL-001B, IMPL-001F | python/ingest |
| IMPL-001H | Apply Ozon and Yandex Market staging stubs and rerun SQL smoke checks | data_engineer | done | IMPL-001D, IMPL-001F, IMPL-001G | sql/staging, sql/qa |
| RAW-001 | Close critical historical raw coverage for Ozon and corrected MoySklad streams since 2024-01-01 | agent | in_progress | IMPL-001G | ops.ingestion_runs, raw |
| RAW-002 | Return to Wildberries FBW stock-history extraction as validation layer | agent | todo | RAW-001 | raw.wb_fbw_stock_history_daily |
| RECON-001 | Start first event-based FBO and FBW reconstruction after critical raw coverage closes | agent | todo | RAW-001 | sql/staging, sql/marts |
| BLOCK-001 | Clarify MoySklad inbound receipts and procurement semantics | owner | blocked | SOURCE-MS-002 | docs/sources/moysklad.md |
| BLOCK-002 | Clarify final marketplace-side FBW and FBO stock-balance semantics | owner | blocked | SOURCE-WB-001, SOURCE-OZ-001 | docs/sources/wildberries.md, docs/sources/ozon.md |
