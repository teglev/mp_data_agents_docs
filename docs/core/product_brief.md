# Product Brief

## Purpose

This document captures the initial product frame at the start of the project. Its purpose is to:

- briefly define who the system is built for;
- document the available data sources;
- define which business decisions the system must support;
- establish the core data flow from raw sources to business decisions;
- list the open questions to be refined in the next documents.

## Primary User

The primary user of the product is a marketplace seller with the following characteristics:

- they have their own warehouse;
- they have their own accounting or inventory system;
- they sell across multiple marketplaces;
- they have a large catalog, with more than 1,000 SKUs in the database;
- they operate through multiple legal entities.

In practice, this means the user is no longer solving the problem of "how to start selling", but the problem of "how to efficiently manage assortment, inventory, pricing, and working capital in a complex multi-channel structure".

## Data Sources

At the current stage, the main data sources are expected to be:

- MoySklad API;
- Wildberries API;
- Ozon API;
- Yandex Market API.

These sources should become the foundation of a unified data layer on top of which analytical models, marts, reports, and business recommendations are built.

## Business Decisions the Data Layer Must Support

The system must support the following classes of business decisions:

- ABC/XYZ analysis;
- sales analysis for a selected period with filters by marketplace and legal entity;
- deciding which products to replenish;
- deciding which products to liquidate;
- identifying which products actually generate money;
- regulating sales velocity through price changes.

These are not just analytics functions. The ultimate goal of the system is to help the user make decisions that improve capital turnover efficiency.

## Data Marts

The exact set of marts should be designed in the next planning iterations.

At the principle level, marts should:

- be resilient to differences between marketplaces and legal entities;
- support analysis of products, sales, inventory, replenishment, prices, and margins;
- be convenient for building reports and exporting to Excel or a BI layer.

## Reports

The exact set of reports should be designed in the next planning iterations.

At the principle level, reports should answer questions such as:

- where money is frozen;
- which products turn fast and which turn slowly;
- which SKUs require replenishment;
- which SKUs require liquidation;
- which products generate profit;
- where pricing is too slow or too aggressive relative to sales velocity and inventory levels.

## MVP

The MVP boundaries are not yet fully defined and must be finalized through further discussion.

The preliminary principle is that the MVP should include the minimum set of data, marts, and reports required to support the first practical decisions related to inventory and working capital management.

## Core Project Formula

The core product logic is:

`Raw data -> normalization -> working tables -> marts -> reports -> Excel/visualization -> business decision`

This formula defines the main production flow of the system. The product does not end at data collection or analytics. Its purpose is to drive data all the way to a concrete management action.

## Next Questions to Define

The next documents should define:

- the target set of marts;
- the target set of reports;
- MVP criteria;
- key product metrics;
- the decision model for replenishment, liquidation, and pricing;
- system design rules for agent-driven development in Codex.
