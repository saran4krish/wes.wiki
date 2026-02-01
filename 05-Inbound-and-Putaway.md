# Inbound & Putaway

The Inbound module manages the receiving of goods into the warehouse from suppliers. The Putaway module handles the movement of received goods from receiving locations to their designated storage locations.

## InboundOrder

Represents an inbound shipment, typically corresponding to a purchase order (PO) or advance shipping notice (ASN).

**Entity:** `com.wes.inbound.entity.InboundOrder`
**Table:** `ibd_inbound_order`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `orderNumber` | `String` | `order_number` VARCHAR(50) | NOT NULL, UNIQUE | Unique order/ASN reference number |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Destination warehouse |
| `supplier` | `Supplier` (FK) | `supplier_id` BIGINT | NOT NULL, FK -> `mst_supplier` | Goods supplier |
| `expectedArrivalDate` | `LocalDate` | `expected_arrival_date` DATE | Nullable | Expected date of arrival |
| `actualArrivalDate` | `LocalDate` | `actual_arrival_date` DATE | Nullable | Actual date goods arrived |
| `status` | `InboundOrderStatus` | `status` VARCHAR(20) | NOT NULL, Default `CREATED` | Current order status |
| `notes` | `String` | `notes` VARCHAR(500) | Nullable | Free-text notes |
| `lines` | `List<InboundOrderLine>` | -- | One-to-Many, cascade ALL | Order line items |

*Plus all inherited `BaseEntity` fields.*

**Database indexes:**
- `idx_ibd_order_warehouse` on `warehouse_id`
- `idx_ibd_order_supplier` on `supplier_id`
- `idx_ibd_order_status` on `status`
- `idx_ibd_order_expected` on `expected_arrival_date`

### InboundOrder Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> CREATED : Order created
    CREATED --> IN_PROGRESS : First goods received
    CREATED --> CANCELLED : Cancel order
    IN_PROGRESS --> COMPLETED : All lines fully/over received
    IN_PROGRESS --> CANCELLED : Cancel order
    COMPLETED --> [*]
    CANCELLED --> [*]

    note right of CREATED
        Initial state when order is
        created with line items.
    end note

    note right of IN_PROGRESS
        At least one line has
        received goods.
    end note

    note right of COMPLETED
        All lines are FULLY_RECEIVED
        or OVER_RECEIVED.
    end note
```

**Status transition rules (enforced in entity):**

| From | To | Trigger | Condition |
|------|----|---------|-----------|
| -- | `CREATED` | Order creation | Always |
| `CREATED` | `IN_PROGRESS` | `startReceiving()` | Called when first goods are received |
| `CREATED` | `CANCELLED` | `cancel()` | Manual cancellation |
| `IN_PROGRESS` | `COMPLETED` | `complete()` | All lines fully or over received |
| `IN_PROGRESS` | `CANCELLED` | `cancel()` | Manual cancellation |

The `updateStatusFromLines()` method automatically transitions the order status based on the aggregate state of its lines:
- If any line has received goods and the order is `CREATED`, it transitions to `IN_PROGRESS`.
- If all lines are `FULLY_RECEIVED` or `OVER_RECEIVED` and the order is `IN_PROGRESS`, it transitions to `COMPLETED`.

## InboundOrderLine

Represents a line item within an inbound order, specifying an expected item and quantity.

**Entity:** `com.wes.inbound.entity.InboundOrderLine`
**Table:** `ibd_inbound_order_line`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `inboundOrder` | `InboundOrder` (FK) | `inbound_order_id` BIGINT | NOT NULL, FK -> `ibd_inbound_order` | Parent inbound order |
| `item` | `Item` (FK) | `item_id` BIGINT | NOT NULL, FK -> `mst_item` | Item to be received |
| `lineNumber` | `Integer` | `line_number` INT | Nullable | Sequential line number within the order |
| `expectedQty` | `BigDecimal` | `expected_qty` DECIMAL(18,4) | NOT NULL | Expected quantity to receive |
| `receivedQty` | `BigDecimal` | `received_qty` DECIMAL(18,4) | NOT NULL, Default `0` | Quantity received so far |
| `status` | `InboundLineStatus` | `status` VARCHAR(30) | NOT NULL, Default `PENDING` | Current line status |

*Plus all inherited `BaseEntity` fields.*

**Database indexes:**
- `idx_ibd_line_order` on `inbound_order_id`
- `idx_ibd_line_item` on `item_id`
- `idx_ibd_line_status` on `status`

### InboundOrderLine Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING : Line created
    PENDING --> PARTIALLY_RECEIVED : Partial goods received<br/>(receivedQty > 0 AND < expectedQty)
    PENDING --> FULLY_RECEIVED : Exact quantity received<br/>(receivedQty == expectedQty)
    PENDING --> OVER_RECEIVED : Over quantity received<br/>(receivedQty > expectedQty)
    PENDING --> CANCELLED : Cancel line
    PARTIALLY_RECEIVED --> FULLY_RECEIVED : More goods received<br/>(receivedQty == expectedQty)
    PARTIALLY_RECEIVED --> OVER_RECEIVED : More goods received<br/>(receivedQty > expectedQty)
    PARTIALLY_RECEIVED --> CANCELLED : Cancel line
    FULLY_RECEIVED --> [*]
    OVER_RECEIVED --> [*]
    CANCELLED --> [*]
```

**Status transition logic (in `recalculateStatus()`):**

| Status | Condition |
|--------|-----------|
| `PENDING` | `receivedQty == 0` |
| `PARTIALLY_RECEIVED` | `0 < receivedQty < expectedQty` |
| `FULLY_RECEIVED` | `receivedQty == expectedQty` |
| `OVER_RECEIVED` | `receivedQty > expectedQty` |
| `CANCELLED` | Manually cancelled (only from `PENDING` or `PARTIALLY_RECEIVED`) |

## ReceiveRecord

An immutable transaction log recording each individual goods receiving event. Each time goods are received against a line, a new `ReceiveRecord` is created.

**Entity:** `com.wes.inbound.entity.ReceiveRecord`
**Table:** `ibd_receive_record`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `inboundOrderLine` | `InboundOrderLine` (FK) | `inbound_order_line_id` BIGINT | NOT NULL, FK -> `ibd_inbound_order_line` | Associated order line |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Receiving warehouse |
| `item` | `Item` (FK) | `item_id` BIGINT | NOT NULL, FK -> `mst_item` | Received item |
| `container` | `Container` (FK) | `container_id` BIGINT | NOT NULL, FK -> `cnt_container` | Container goods were placed into |
| `location` | `Location` (FK) | `location_id` BIGINT | NOT NULL, FK -> `mst_location` | Receiving location |
| `quantity` | `BigDecimal` | `quantity` DECIMAL(18,4) | NOT NULL | Quantity received in this transaction |
| `lotNumber` | `String` | `lot_number` VARCHAR(50) | Nullable | Lot/batch number (if lot-tracked) |
| `expirationDate` | `LocalDate` | `expiration_date` DATE | Nullable | Expiration date (if applicable) |
| `receivedAt` | `Instant` | `received_at` TIMESTAMP(6) | NOT NULL | Exact timestamp of receiving |

*Plus all inherited `BaseEntity` fields.*

**Database indexes:**
- `idx_ibd_receive_line` on `inbound_order_line_id`
- `idx_ibd_receive_container` on `container_id`
- `idx_ibd_receive_received` on `received_at`

## Receiving Flow

The complete flow when goods are received against an inbound order:

```mermaid
flowchart TD
    A["1. Create InboundOrder<br/>POST /api/v1/inbound-orders"] --> B["2. Receive Goods<br/>POST /api/v1/inbound-orders/{id}/receive"]
    B --> C["3. Validate order status<br/>(must be CREATED or IN_PROGRESS)"]
    C --> D["4. Validate line belongs to order<br/>and is not CANCELLED"]
    D --> E["5. Create ReceiveRecord<br/>(immutable transaction log)"]
    E --> F["6. Find or Create Stock<br/>(inv_stock table)"]
    F --> G["7. Create StockMovement<br/>(movement_type = RECEIVE)"]
    G --> H["8. Update Container status<br/>(EMPTY -> OCCUPIED if needed)"]
    H --> I["9. Create ContainerMovement<br/>(movement_type = INBOUND)"]
    I --> J["10. Update line receivedQty<br/>and recalculate line status"]
    J --> K["11. Update order status<br/>from aggregate line statuses"]
    K --> L["12. Publish GoodsReceivedEvent"]
    L --> M["13. Event listeners can<br/>auto-generate PutawayTasks"]

    style A fill:#4a90d9,stroke:#333,color:#fff
    style B fill:#50c878,stroke:#333,color:#000
    style L fill:#ffa500,stroke:#333,color:#000
    style M fill:#87ceeb,stroke:#333,color:#000
```

**ReceiveGoodsRequest payload:**

```json
{
    "lineId": 1,
    "containerId": 101,
    "locationId": 5,
    "quantity": 100.0000,
    "lotNumber": "LOT-2024-001",
    "expirationDate": "2025-12-31"
}
```

**What happens during receiving:**

1. **Validation:** The order must be in `CREATED` or `IN_PROGRESS` status. The line must belong to the order and not be `CANCELLED`.
2. **ReceiveRecord creation:** An immutable log entry is created, capturing the exact quantity, container, location, lot, and timestamp.
3. **Stock update:** The system looks for an existing stock record matching the warehouse, location, item, container, and lot number. If found, the quantity is adjusted; otherwise, a new stock record is created with `AVAILABLE` status.
4. **StockMovement creation:** A movement record is created with `movement_type = RECEIVE`, `from_location_id = null` (external), and `to_location_id` set to the receiving location.
5. **Container update:** If the container was `EMPTY`, its status transitions to `OCCUPIED`. A `ContainerStateChangedEvent` is published.
6. **ContainerMovement creation:** A container movement record is created with `movement_type = INBOUND`.
7. **Line update:** The received quantity is added to the line's `receivedQty`, and the line status is recalculated.
8. **Order status update:** The `updateStatusFromLines()` method checks if the order should transition to `IN_PROGRESS` or `COMPLETED`.
9. **Event publication:** A `GoodsReceivedEvent` is published, which can trigger downstream processes (e.g., automatic putaway task generation).

## Domain Events

### InboundOrderStatusChangedEvent

Published when the order status changes.

```java
public class InboundOrderStatusChangedEvent extends DomainEvent {
    private final Long orderId;
    private final String orderNumber;
    private final InboundOrderStatus oldStatus;
    private final InboundOrderStatus newStatus;
}
```

### GoodsReceivedEvent

Published when goods are received against a line.

```java
public class GoodsReceivedEvent extends DomainEvent {
    private final Long orderId;
    private final Long lineId;
    private final Long itemId;
    private final Long containerId;
    private final Long locationId;
    private final BigDecimal quantity;
}
```

## PutawayTask

Represents a task to move a container from a source location (typically a receiving dock) to a target storage location.

**Entity:** `com.wes.putaway.entity.PutawayTask`
**Table:** `ptw_putaway_task`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `container` | `Container` (FK) | `container_id` BIGINT | NOT NULL, FK -> `cnt_container` | Container to be moved |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Warehouse context |
| `sourceLocation` | `Location` (FK) | `source_location_id` BIGINT | NOT NULL, FK -> `mst_location` | Current container location (origin) |
| `targetLocation` | `Location` (FK) | `target_location_id` BIGINT | NOT NULL, FK -> `mst_location` | Destination storage location |
| `assignedTo` | `String` | `assigned_to` VARCHAR(100) | Nullable | Operator username or ID assigned to the task |
| `priority` | `Integer` | `priority` INT | NOT NULL, Default `5` | Task priority (1 = highest, 10 = lowest) |
| `status` | `PutawayTaskStatus` | `status` VARCHAR(20) | NOT NULL, Default `PENDING` | Current task status |
| `startedAt` | `Instant` | `started_at` TIMESTAMP(6) | Nullable | Timestamp when execution started |
| `completedAt` | `Instant` | `completed_at` TIMESTAMP(6) | Nullable | Timestamp when execution completed |

*Plus all inherited `BaseEntity` fields.*

**Database indexes:**
- `idx_ptw_task_container` on `container_id`
- `idx_ptw_task_warehouse` on `warehouse_id`
- `idx_ptw_task_status` on `status`
- `idx_ptw_task_assigned` on `assigned_to`
- `idx_ptw_task_priority` on `priority`

### PutawayTask Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING : Task created
    PENDING --> ASSIGNED : Assign operator
    PENDING --> CANCELLED : Cancel task
    ASSIGNED --> IN_PROGRESS : Operator starts task
    ASSIGNED --> CANCELLED : Cancel task
    IN_PROGRESS --> COMPLETED : Operator completes task
    COMPLETED --> [*]
    CANCELLED --> [*]

    note right of PENDING
        Task created, awaiting
        operator assignment.
    end note

    note right of ASSIGNED
        Operator assigned but
        has not started yet.
    end note

    note right of IN_PROGRESS
        Operator is actively
        moving the container.
        Cannot be cancelled.
    end note

    note right of COMPLETED
        Container successfully
        moved to target location.
    end note
```

**Status transition rules (enforced in entity):**

| From | To | Method | Business Rule |
|------|----|--------|---------------|
| -- | `PENDING` | Task creation | Default initial state |
| `PENDING` | `ASSIGNED` | `assign(operator)` | Sets `assignedTo` field |
| `PENDING` | `CANCELLED` | `cancel()` | Task not yet started |
| `ASSIGNED` | `IN_PROGRESS` | `start()` | Sets `startedAt` timestamp |
| `ASSIGNED` | `CANCELLED` | `cancel()` | Task not yet started |
| `IN_PROGRESS` | `COMPLETED` | `complete()` | Sets `completedAt` timestamp |

**Important constraints:**
- A task in `IN_PROGRESS` status **cannot** be cancelled (the operator is actively working).
- A `COMPLETED` task **cannot** be cancelled (the work is done).
- An `ASSIGNED` task must be `start()`ed before it can be `complete()`d.

### Putaway Domain Events

**PutawayTaskStatusChangedEvent:**

```java
public class PutawayTaskStatusChangedEvent extends DomainEvent {
    private final Long taskId;
    private final PutawayTaskStatus oldStatus;
    private final PutawayTaskStatus newStatus;
}
```

**PutawayCompletedEvent:**

```java
public class PutawayCompletedEvent extends DomainEvent {
    private final Long taskId;
    private final Long containerId;
    private final Long sourceLocationId;
    private final Long targetLocationId;
}
```

The `PutawayCompletedEvent` carries the container and location IDs needed by downstream processes (e.g., updating stock location, updating container location).

## REST API Endpoints

### InboundOrderController

**Base Path:** `/api/v1/inbound-orders`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `GET` | `/api/v1/inbound-orders` | List inbound orders with optional filters | -- | `warehouseId` (Long), `supplierId` (Long), `status` (InboundOrderStatus), `page`, `size`, `sort` | `Page<InboundOrderDto>` |
| `GET` | `/api/v1/inbound-orders/{id}` | Get inbound order by ID with all lines | -- | -- | `InboundOrderDto` |
| `POST` | `/api/v1/inbound-orders` | Create a new inbound order with lines | `CreateInboundOrderRequest` | -- | `InboundOrderDto` (201) |
| `PUT` | `/api/v1/inbound-orders/{id}` | Update inbound order metadata | `UpdateInboundOrderRequest` | -- | `InboundOrderDto` |
| `DELETE` | `/api/v1/inbound-orders/{id}` | Soft-delete an inbound order | -- | -- | 204 No Content |
| `POST` | `/api/v1/inbound-orders/{id}/receive` | Receive goods against an order line | `ReceiveGoodsRequest` | -- | `InboundOrderDto` |
| `POST` | `/api/v1/inbound-orders/{id}/cancel` | Cancel an inbound order | -- | -- | `InboundOrderDto` |
| `GET` | `/api/v1/inbound-orders/{id}/receive-records` | Get receiving history for an order | -- | `page`, `size`, `sort` | `Page<ReceiveRecordDto>` |

**CreateInboundOrderRequest:**

```json
{
    "orderNumber": "ASN-2024-001",
    "warehouseId": 1,
    "supplierId": 1,
    "expectedArrivalDate": "2024-03-15",
    "notes": "Urgent shipment",
    "lines": [
        {
            "itemId": 1,
            "expectedQty": 500.0000
        },
        {
            "itemId": 2,
            "expectedQty": 200.0000
        }
    ]
}
```

**InboundOrderDto (Response):**

```json
{
    "id": 1,
    "orderNumber": "ASN-2024-001",
    "warehouseId": 1,
    "supplierId": 1,
    "supplierName": "Acme Supplies",
    "expectedArrivalDate": "2024-03-15",
    "actualArrivalDate": null,
    "status": "CREATED",
    "notes": "Urgent shipment",
    "lines": [
        {
            "id": 1,
            "itemId": 1,
            "itemSku": "SKU-WIDGET-001",
            "lineNumber": 1,
            "expectedQty": 500.0000,
            "receivedQty": 0.0000,
            "status": "PENDING"
        },
        {
            "id": 2,
            "itemId": 2,
            "itemSku": "SKU-GADGET-002",
            "lineNumber": 2,
            "expectedQty": 200.0000,
            "receivedQty": 0.0000,
            "status": "PENDING"
        }
    ],
    "createdAt": "2024-03-10T08:30:00Z"
}
```

**Business rules:**
- Creating an order requires a unique `orderNumber`.
- Orders can only be updated or deleted when in `CREATED` status.
- Goods can only be received when the order is in `CREATED` or `IN_PROGRESS` status.
- Cancellation is allowed from `CREATED` or `IN_PROGRESS` status. Cancelling an order also cancels all `PENDING` and `PARTIALLY_RECEIVED` lines.

### PutawayTaskController

**Base Path:** `/api/v1/putaway-tasks`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `GET` | `/api/v1/putaway-tasks` | List putaway tasks with optional filters | -- | `warehouseId` (Long), `status` (PutawayTaskStatus), `assignedTo` (String), `page`, `size`, `sort` | `Page<PutawayTaskDto>` |
| `GET` | `/api/v1/putaway-tasks/{id}` | Get putaway task by ID | -- | -- | `PutawayTaskDto` |
| `POST` | `/api/v1/putaway-tasks` | Create a single putaway task | `CreatePutawayTaskRequest` | -- | `PutawayTaskDto` (201) |
| `POST` | `/api/v1/putaway-tasks/generate` | Auto-generate putaway tasks for containers at receiving locations | `GeneratePutawayTasksRequest` | -- | `List<PutawayTaskDto>` |
| `POST` | `/api/v1/putaway-tasks/{id}/assign` | Assign a putaway task to an operator | `AssignPutawayTaskRequest` | -- | `PutawayTaskDto` |
| `POST` | `/api/v1/putaway-tasks/{id}/start` | Start executing a putaway task | -- | -- | `PutawayTaskDto` |
| `POST` | `/api/v1/putaway-tasks/{id}/complete` | Complete a putaway task | -- | -- | `PutawayTaskDto` |
| `POST` | `/api/v1/putaway-tasks/{id}/cancel` | Cancel a putaway task | -- | -- | `PutawayTaskDto` |
| `DELETE` | `/api/v1/putaway-tasks/{id}` | Soft-delete a putaway task | -- | -- | 204 No Content |

**CreatePutawayTaskRequest:**

```json
{
    "containerId": 101,
    "warehouseId": 1,
    "sourceLocationId": 5,
    "targetLocationId": 42,
    "priority": 3
}
```

**GeneratePutawayTasksRequest:**

```json
{
    "warehouseId": 1,
    "targetZoneId": 2
}
```

This endpoint scans for containers at receiving locations in the specified warehouse and automatically generates putaway tasks, directing them to the target zone (or using the algorithm module's putaway location suggestion if no target zone is specified).

**AssignPutawayTaskRequest:**

```json
{
    "assignedTo": "operator-john"
}
```

## Database Tables Summary

| Table | Description | Key Indexes |
|-------|-------------|-------------|
| `ibd_inbound_order` | Inbound order / ASN header | UNIQUE on `order_number`, INDEX on `warehouse_id`, `supplier_id`, `status`, `expected_arrival_date` |
| `ibd_inbound_order_line` | Inbound order line items | INDEX on `inbound_order_id`, `item_id`, `status` |
| `ibd_receive_record` | Immutable goods receiving transaction log | INDEX on `inbound_order_line_id`, `container_id`, `received_at` |
| `ptw_putaway_task` | Putaway task assignments and tracking | INDEX on `container_id`, `warehouse_id`, `status`, `assigned_to`, `priority` |

All tables use the InnoDB engine with `utf8mb4_unicode_ci` collation and include standard `BaseEntity` audit columns.

