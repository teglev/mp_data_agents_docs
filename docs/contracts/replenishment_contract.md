# Replenishment Contract

## Purpose

This document defines the minimum contract for replenishment recommendations.

## Decision Question

For each internal `SKU`, the system must answer:

- whether to buy now;
- how much to buy;
- how strongly that `SKU` should be prioritized.

## Minimum Inputs

The recommendation depends on at least:

- current inventory;
- projected inventory at arrival date;
- expected demand over the selected period;
- in-transit inventory;
- historical profitability context.

## Minimum Output

Each evaluated `SKU` must include at least:

- `SKU`;
- current inventory;
- projected inventory at arrival date;
- target need;
- recommended purchase quantity;
- `priority_score`;
- recommendation status;
- explanation metrics.

The replenishment output must cover the full `SKU` universe included in the scenario.

This means every evaluated `SKU` must appear in the output, even when the recommendation is not to purchase.

The output must allow the user to distinguish between:

- a `SKU` that was evaluated and intentionally marked as not recommended for purchase;
- a `SKU` that was missing from the calculation due to data or processing issues.

## Initial Status Set

At the first stage, the recommendation status must use:

- `buy first priority`;
- `buy second priority`;
- `do not buy`.

`Do not buy` means the `SKU` was evaluated and is explicitly not recommended for purchase in the current recommendation output.

This status is important because the report must show not only what should be purchased, but also which `SKU`s were considered and rejected.

This allows the user to understand why a specific `SKU` is not being purchased rather than assuming it was omitted from the calculation.

At the current stage, the recommendation statuses are fixed as practical output labels without final threshold logic.

The exact threshold rules separating `buy first priority`, `buy second priority`, and `do not buy` must be defined later.

## Recommendation Quantity

At the first stage, `recommended purchase quantity` is represented as a final unit quantity for the internal `SKU`.

No order multiple, MOQ, or supplier rounding logic is required in the initial contract.

Order multiple handling is expected to become a near-term extension of the replenishment model.

## Priority Score

`Priority_score` should be produced for all evaluated `SKU`s where calculation is possible.

This includes `SKU`s that end up with the status `do not buy`.

Missing `priority_score` is acceptable only when the score is genuinely not computable for that `SKU` under the available data or business rules.

The absence of `priority_score` must not be treated as a normal default state.

## Open Items

- exact `priority_score` formula;
- final explanation metrics;
- status thresholds;

## Future Extensions

- order multiple handling;
- MOQ and supplier rounding constraints;
- budget-constrained allocation behavior.
