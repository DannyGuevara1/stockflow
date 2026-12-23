# Product brief

**Status:** Draft for review  
**Version:** 0.1 — 2026-12-22

## Problem

Small manufacturers may track stock, material consumption, and production orders in separate spreadsheets. This can make it difficult to determine whether an order can be manufactured, prevent duplicate material allocations, reconcile differences between recorded and physical inventory, or identify responsibility for changes.

StockFlow is intended to provide one reliable source of operational inventory and production information.

## Target users

| Persona | Primary objective |
| --- | --- |
| Administrator | Manage access and configure the catalog |
| Inventory operator | Record stock receipts and adjustments |
| Production planner | Check material availability and manage work orders |
| Read-only viewer | Review stock, order status, and operational history |

These personas are initial hypotheses, not findings from customer interviews.

## MVP scope

A single organization and warehouse; discrete manufacturing using whole-unit quantities; raw materials and finished products; a bill of materials per finished product; transaction-safe inventory reservations and production completion; role-based access; an audit trail; a responsive operational dashboard.

Example scenario: a fictional keyboard manufacturer receives components and creates an order for ten keyboards. The system calculates material demand from the bill of materials, reserves components only if sufficient stock is available, and records material consumption and finished goods when production completes.

## Non-goals

Billing, payments, procurement automation, multi-warehouse transfers, customer order management, predictive forecasting, AI, microservices, and production scheduling optimization are out of scope for the first release.

## Success criteria

- Two concurrent reservation requests cannot allocate more stock than is physically recorded.
- A failed multi-material reservation leaves all stock balances unchanged.
- Completing an order consumes reserved inputs and adds finished goods as one atomic operation.
- Authorized users can trace stock changes to their actor, timestamp, reason, and reference.
- A new developer can run the eventual application and automated tests using documented setup instructions.

## Discovery questions

- Are raw materials always counted in whole units? Are weights or lengths required?
- Can work orders complete partially, or only in full?
- How are damaged components and discrepancies handled?
- When should reserved materials be consumed: at start or completion?
- Can a bill of materials change after a work order is created?
- Which roles may approve stock adjustments and cancel work orders?
- What volume of items and orders should the first release support?

The roadmap assumes a small controlled demonstration environment until these questions are resolved.
