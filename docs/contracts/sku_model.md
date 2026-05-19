# SKU Model Contract

## Purpose

This document defines the internal `SKU` as the central object of control in the system.

## Canonical Meaning

An internal `SKU` is the main unit around which the system aggregates:

- sales;
- inventory;
- in-transit stock;
- profitability;
- replenishment recommendations.

An internal `SKU` represents the actual item unit used for stock accounting and operational control.

The canonical `SKU` meaning is physical and inventory-based rather than purely commercial or marketplace-facing.

## Required Properties

The `SKU` contract must eventually define:

- internal `SKU` identifier;
- link to product or item master;
- item condition or inventory class where relevant;
- legal-entity relationships where applicable;
- marketplace offer or card mappings.

At the MVP stage:

- brand is not a required canonical attribute;
- marketplace category must not be treated as a canonical category source because category systems differ across marketplaces.

Marketplace-specific categories should later be stored in marketplace product mapping tables rather than forced into the canonical `SKU` definition.

## Key Modeling Rule

One internal `SKU` may map to multiple external marketplace entities across multiple legal entities.

The internal `SKU` remains the canonical aggregation key for decision-making.

Legal entity must not redefine the identity of the internal `SKU`.

If the same physical item is sold by multiple legal entities, it remains one internal `SKU` linked to multiple legal-entity contexts.

This means:

- legal entity is a reporting and operational dimension;
- legal entity is not part of the canonical `SKU` key;
- consolidated analysis across legal entities must be possible without merging duplicate `SKU`s later.

## Channel Mapping

The project must support a unified mapping layer between the internal `SKU` and product identifiers in each operating system.

At minimum, mapping should eventually support:

- internal `SKU`;
- `Wildberries` product identifier;
- `Ozon` product identifier;
- `Yandex Market` product identifier;
- `MoySklad` product identifier.

For each marketplace and for `MoySklad`, two identifier types may matter:

- the seller-provided code, based on the internal `SKU`;
- the system-generated platform identifier, typically numeric.

Both identifiers may be needed for ingestion, reconciliation, and reporting.

This means the project should later maintain a unified mapping table in the form of:

- internal `SKU`;
- `Wildberries` identifier(s);
- `Ozon` identifier(s);
- `Yandex Market` identifier(s);
- `MoySklad` identifier(s).

Marketplace-specific product tables may also store channel-specific attributes such as marketplace category.

## Condition Variants

Different condition variants must be modeled as different internal `SKU`s when they are operationally different stock units.

Example:

- `FG-VG-UN-ND01` is the base warehouse version;
- `FG-VG-UN-ND01TX` is a defective or clearance version, typically missing factory packaging.

These variants must not be merged into one `SKU` even if they are commercially related.

The `TX` variant is:

- sold separately;
- tracked separately in inventory;
- excluded from replenishment purchasing logic.

This means replenishment eligibility is not implied by the existence of a `SKU`.

A `SKU` may exist in the master model but be marked as non-replenishable by business rule.

At the current stage, the condition model is intentionally minimal.

The system only needs to distinguish between:

- standard sellable `SKU`;
- `TX` condition variant sold separately and excluded from replenishment.

No broader condition taxonomy is required at this stage.

## Replenishment Eligibility

The `SKU` contract must support the distinction between:

- `SKU`s that can participate in normal replenishment;
- `SKU`s that can be sold but must never be recommended for purchase.

This distinction must be available before recommendation logic is calculated.

At the current stage, no separate active or inactive lifecycle flag is required in the canonical `SKU` definition beyond the replenishment eligibility distinction.

## Structured SKU Code

The internal `SKU` code itself contains product meaning and should be treated as a potentially valuable analytical signal.

Example:

- `FG-VG-UN-ND01`
- `FG` product type
- `VG` franchise family context
- `UN` series or universe marker
- `ND` character or item marker
- `01` version marker

This structure is not part of the active replenishment MVP logic, but it should be documented because it may later support higher-level demand analysis.

Example future question:

- whether one specific item is underperforming;
- or whether the full `Uncharted` series is losing demand.

At the current stage, only the first product-type prefix needs to be fixed explicitly:

- `FG` = figurine
- `SR` = sticker set
- `CT` = construction set
- `KC` = keychain

These prefixes may later become part of an internal analytical taxonomy.

## Open Items

- final key structure;
- exact replenishment eligibility field or flag;
- whether structured `SKU` parsing should become a formal contract field;
- rules for duplicate or merged mappings;
- lifecycle rules for archived or inactive `SKU`s.
