# Replenishment Report

## Purpose

This report presents the replenishment recommendation output in a decision-ready form.

## Main Questions Answered

- what should be bought now;
- what should be bought first;
- where out-of-stock risk is highest;
- which `SKU`s are explicitly not recommended for purchase.

## Expected Inputs

- replenishment mart;
- profitability context;
- scenario parameters where relevant.

## Expected Output Shape

The report should clearly show:

- `SKU`;
- current inventory;
- projected inventory;
- target need;
- recommended purchase quantity;
- priority score;
- recommendation status;
- explanation fields.

## Open Items

- final layout;
- sorting logic;
- required filters;
- Excel export format.
