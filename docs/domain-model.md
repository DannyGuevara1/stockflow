# Domain model

**Status:** Conceptual proposal

## Core entities

| Entity | Responsibility |
| --- | --- |
| User | Identity and role information |
| Item | Unique SKU, name, classification (raw material or finished product), active status |
| StockBalance | On-hand and reserved quantities for one item in the MVP warehouse |
| InventoryMovement | Immutable signed change in on-hand quantity, including reason, actor and reference |
| BillOfMaterials | Definition of material requirements for one finished item |
| BOMLine | Input item and quantity required per finished unit |
| ProductionOrder | Requested finished item, quantity, state, and immutable requirements snapshot |
| Reservation | Positive quantity committed to an order for a specific material and its lifecycle |
| AuditEvent | Actor, action, entity, timestamp, and correlation ID |
| IdempotencyRecord | Scope, operation, key, request fingerprint and stored result |

```mermaid
erDiagram
    ITEM ||--|| STOCK_BALANCE : tracks
    ITEM ||--o{ INVENTORY_MOVEMENT : records
    ITEM ||--o{ BILL_OF_MATERIALS : defines
    BILL_OF_MATERIALS ||--|{ BOM_LINE : contains
    ITEM ||--o{ BOM_LINE : supplies
    ITEM ||--o{ PRODUCTION_ORDER : produces
    PRODUCTION_ORDER ||--o{ RESERVATION : holds
    ITEM ||--o{ RESERVATION : allocated
    USER ||--o{ INVENTORY_MOVEMENT : performs
    USER ||--o{ AUDIT_EVENT : triggers
```

## Inventory semantics

- On hand: physical quantity recorded in the system.
- Reserved: on-hand quantity committed to active production orders.
- Available: on hand minus reserved.
- A reservation changes reserved quantity but does not consume physical stock.
- Completion consumes the reserved input quantities, reduces the associated reservations, and receives finished output in a single transaction.

Inventory movements record physical stock changes; reservation records and audit events capture allocation changes. Balances must remain consistent with their corresponding committed operations.

## Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Reserved: reserve materials
    Draft --> Cancelled: cancel
    Reserved --> InProgress: start
    Reserved --> Cancelled: release reservations
    InProgress --> Completed: consume inputs and receive output
    Completed --> [*]
    Cancelled --> [*]
```

The initial MVP assumes full completion and disallows cancellation after production starts. These constraints simplify reconciliation and must be reviewed during discovery.

## Invariants

1. On-hand and reserved quantities must be non-negative integers, with reserved no greater than on hand.
2. A work order may only reach Reserved if all of its required materials are reserved.
3. Each order can complete at most once.
4. The material snapshot used for an order cannot silently change when the catalog BOM changes.
5. Stock mutations and their associated movements or reservation updates commit together.

## Example

A BOM requires one case, one PCB and 75 switches per keyboard. An order for 10 keyboards requires 10 cases, 10 PCBs and 750 switches. If any component is short, the order stays Draft and no material is reserved.

This is a conceptual model. Physical database keys, constraints, indexes and the exact audit schema will be designed after discovery.
