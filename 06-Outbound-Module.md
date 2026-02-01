# Outbound Module

The Outbound module manages the complete lifecycle of customer order fulfillment -- from order creation through stock allocation, wave planning, pick task execution, shipment packing, and shipping. It coordinates with the Inventory module for stock allocation and the Station module for task assignment.

**Package:** `com.wes.outbound`

## OutboundOrder

Represents a customer order that needs to be fulfilled from warehouse inventory.

**Entity:** `com.wes.outbound.entity.OutboundOrder`
**Table:** `obd_outbound_order`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `orderNumber` | `String` | `order_number` VARCHAR(50) | NOT NULL, UNIQUE | Unique customer order reference number |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Fulfillment warehouse |
| `customerCode` | `String` | `customer_code` VARCHAR(50) | NOT NULL | Customer identifier code |
| `customerName` | `String` | `customer_name` VARCHAR(200) | Nullable | Customer display name |
| `priority` | `Integer` | `priority` INT | Default `0` | Order priority (lower value = higher priority) |
| `requiredShipDate` | `LocalDate` | `required_ship_date` DATE | Nullable | Date by which the order must ship |
| `status` | `OutboundOrderStatus` | `status` VARCHAR(30) | NOT NULL, Default `CREATED` | Current order status |
| `notes` | `String` | `notes` VARCHAR(500) | Nullable | Free-text notes |
| `lines` | `List<OutboundOrderLine>` | -- | One-to-Many, cascade ALL, orphanRemoval | Order line items |

*Plus all inherited `BaseEntity` fields.*

### OutboundOrder Status Lifecycle

**OutboundOrderStatus Enum:**

```java
public enum OutboundOrderStatus {
    CREATED, ALLOCATED, PICKING, PICKED, SHIPPED, COMPLETED, CANCELLED
}
```

```mermaid
stateDiagram-v2
    [*] --> CREATED : Order created
    CREATED --> ALLOCATED : allocate() -- Stock allocated, pick tasks generated
    CREATED --> CANCELLED : cancel()
    ALLOCATED --> PICKING : startPicking() -- First pick task started
    ALLOCATED --> CANCELLED : cancel() -- Deallocates stock, cancels pick tasks
    PICKING --> PICKED : completePicking() -- All pick tasks completed
    PICKED --> SHIPPED : ship() -- Shipment dispatched
    SHIPPED --> COMPLETED : complete() -- Delivery confirmed
    COMPLETED --> [*]
    CANCELLED --> [*]

    note right of CREATED
        Initial state. Lines defined
        but no stock allocated yet.
    end note

    note right of ALLOCATED
        Stock reserved for all lines.
        Pick tasks generated.
    end note

    note right of PICKING
        At least one pick task
        is in progress.
    end note

    note right of PICKED
        All pick tasks completed
        or short-picked.
    end note
```

**Status transition rules (enforced in entity):**

| From | To | Method | Business Rule |
|------|----|--------|---------------|
| -- | `CREATED` | Order creation | Default initial state |
| `CREATED` | `ALLOCATED` | `allocate()` | Stock allocated, pick tasks generated for all lines |
| `CREATED` | `CANCELLED` | `cancel()` | Manual cancellation before allocation |
| `ALLOCATED` | `PICKING` | `startPicking()` | First pick task assigned or started |
| `ALLOCATED` | `CANCELLED` | `cancel()` | Deallocates stock, cancels pending/assigned pick tasks |
| `PICKING` | `PICKED` | `completePicking()` | All pick tasks in terminal state (COMPLETED/SHORT_PICKED/CANCELLED) |
| `PICKED` | `SHIPPED` | `ship()` | Shipment dispatched |
| `SHIPPED` | `COMPLETED` | `complete()` | Delivery confirmed |

**Important constraints:**
- An order can only be cancelled from `CREATED` or `ALLOCATED` status.
- An order can only be soft-deleted when in `CREATED` status.
- Allocation fails with `BusinessException` if insufficient stock is available for any line item.
- The `PICKING` transition is triggered automatically by the `PickTaskService` when the first pick task is assigned or started.
- The `PICKED` transition is triggered automatically when all pick tasks for the order reach a terminal state.

## OutboundOrderLine

Represents a line item within an outbound order, specifying an item and quantity to fulfill.

**Entity:** `com.wes.outbound.entity.OutboundOrderLine`
**Table:** `obd_outbound_order_line`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `outboundOrder` | `OutboundOrder` (FK) | `outbound_order_id` BIGINT | NOT NULL, FK -> `obd_outbound_order` | Parent outbound order |
| `item` | `Item` (FK) | `item_id` BIGINT | NOT NULL, FK -> `mst_item` | Item to be fulfilled |
| `orderedQty` | `BigDecimal` | `ordered_qty` DECIMAL(18,4) | NOT NULL | Quantity ordered by the customer |
| `allocatedQty` | `BigDecimal` | `allocated_qty` DECIMAL(18,4) | NOT NULL, Default `0` | Quantity of stock allocated |
| `pickedQty` | `BigDecimal` | `picked_qty` DECIMAL(18,4) | NOT NULL, Default `0` | Quantity actually picked |
| `shippedQty` | `BigDecimal` | `shipped_qty` DECIMAL(18,4) | NOT NULL, Default `0` | Quantity shipped |
| `status` | `OutboundLineStatus` | `status` VARCHAR(30) | NOT NULL, Default `PENDING` | Current line status |

*Plus all inherited `BaseEntity` fields.*

**OutboundLineStatus Enum:**

```java
public enum OutboundLineStatus {
    PENDING, ALLOCATED, PARTIALLY_ALLOCATED, PICKING, PICKED, SHIPPED, CANCELLED
}
```

> **Note:** The actual source code includes `PARTIALLY_ALLOCATED` and `PICKING` statuses in addition to the core statuses. The `PICKING` status is set when some but not all pick tasks for the line are complete. `PARTIALLY_ALLOCATED` supports scenarios where only partial stock is available.

## Wave

Represents a wave -- a grouping of outbound orders that are released together for picking. Waves enable batch processing of orders to optimize pick path efficiency and resource utilization.

**Entity:** `com.wes.outbound.entity.Wave`
**Table:** `obd_wave`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `waveNumber` | `String` | `wave_number` VARCHAR(50) | NOT NULL, UNIQUE | Auto-generated unique wave identifier (e.g., `WV-a1b2c3d4e5f6`) |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Warehouse context |
| `status` | `WaveStatus` | `status` VARCHAR(30) | NOT NULL, Default `PENDING` | Current wave status |
| `priority` | `Integer` | `priority` INT | Default `0` | Wave priority (lower value = higher priority) |
| `releasedAt` | `Instant` | `released_at` TIMESTAMP(6) | Nullable | Timestamp when the wave was released |
| `completedAt` | `Instant` | `completed_at` TIMESTAMP(6) | Nullable | Timestamp when the wave was completed |
| `orders` | `List<OutboundOrder>` | -- | Many-to-Many via `obd_wave_order` | Orders grouped in this wave |

*Plus all inherited `BaseEntity` fields.*

**Join table:** `obd_wave_order` with columns `wave_id` (FK -> `obd_wave`) and `order_id` (FK -> `obd_outbound_order`).

### Wave Status Lifecycle

**WaveStatus Enum:**

```java
public enum WaveStatus {
    PENDING, RELEASED, IN_PROGRESS, COMPLETED, CANCELLED
}
```

```mermaid
stateDiagram-v2
    [*] --> PENDING : Wave created with orders
    PENDING --> RELEASED : release() -- Allocates orders, generates pick tasks
    PENDING --> CANCELLED : cancel()
    RELEASED --> IN_PROGRESS : start() -- First pick task assigned/started
    RELEASED --> CANCELLED : cancel()
    IN_PROGRESS --> COMPLETED : complete() -- All pick tasks finished
    COMPLETED --> [*]
    CANCELLED --> [*]

    note right of PENDING
        Orders grouped but not
        yet released for picking.
    end note

    note right of RELEASED
        All orders allocated.
        Pick tasks generated and
        awaiting assignment.
    end note

    note right of IN_PROGRESS
        At least one pick task
        is being executed.
    end note
```

**Status transition rules (enforced in entity):**

| From | To | Method | Business Rule |
|------|----|--------|---------------|
| -- | `PENDING` | Wave creation | Default initial state, orders added |
| `PENDING` | `RELEASED` | `release()` | Sets `releasedAt`, allocates all CREATED orders via `allocateForWave()` |
| `PENDING` | `CANCELLED` | `cancel()` | Wave not yet released |
| `RELEASED` | `IN_PROGRESS` | `start()` | Triggered automatically when first pick task is assigned/started |
| `RELEASED` | `CANCELLED` | `cancel()` | Wave released but no tasks started |
| `IN_PROGRESS` | `COMPLETED` | `complete()` | Sets `completedAt`, triggered when all pick tasks reach terminal state |

**Wave management:**
- **Creating a wave:** Group multiple `CREATED` outbound orders into a wave via `POST /api/v1/waves` with a list of order IDs. Only orders in `CREATED` status can be added.
- **Releasing a wave:** Triggers stock allocation for all orders in the wave, generating pick tasks linked to the wave. Each order transitions from `CREATED` to `ALLOCATED`.
- **Automatic transitions:** The `PickTaskService` automatically transitions the wave from `RELEASED` to `IN_PROGRESS` when the first pick task starts, and from `IN_PROGRESS` to `COMPLETED` when all pick tasks reach a terminal state.

## PickTask

Represents an individual pick instruction -- directing an operator to pick a specific quantity of an item from a source location for an outbound order line.

**Entity:** `com.wes.outbound.entity.PickTask`
**Table:** `obd_pick_task`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `taskCode` | `String` | `task_code` VARCHAR(50) | NOT NULL, UNIQUE | Auto-generated unique task code (e.g., `PT-a1b2c3d4e5f6`) |
| `wave` | `Wave` (FK) | `wave_id` BIGINT | Nullable, FK -> `obd_wave` | Wave this task belongs to (null for direct allocation) |
| `outboundOrder` | `OutboundOrder` (FK) | `outbound_order_id` BIGINT | NOT NULL, FK -> `obd_outbound_order` | Parent outbound order |
| `outboundOrderLine` | `OutboundOrderLine` (FK) | `outbound_order_line_id` BIGINT | NOT NULL, FK -> `obd_outbound_order_line` | Order line being fulfilled |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Warehouse context |
| `item` | `Item` (FK) | `item_id` BIGINT | NOT NULL, FK -> `mst_item` | Item to pick |
| `sourceLocation` | `Location` (FK) | `source_location_id` BIGINT | NOT NULL, FK -> `mst_location` | Location to pick from |
| `targetLocationId` | `Long` | `target_location_id` BIGINT | Nullable | Target location (e.g., staging lane) |
| `stockId` | `Long` | `stock_id` BIGINT | NOT NULL | Reference to the allocated stock record |
| `requestedQty` | `BigDecimal` | `requested_qty` DECIMAL(18,4) | NOT NULL | Quantity requested to pick |
| `pickedQty` | `BigDecimal` | `picked_qty` DECIMAL(18,4) | NOT NULL, Default `0` | Quantity actually picked |
| `assignedTo` | `String` | `assigned_to` VARCHAR(100) | Nullable | Operator assigned to the task |
| `stationId` | `Long` | `station_id` BIGINT | Nullable | Work station for the pick operation |
| `status` | `PickTaskStatus` | `status` VARCHAR(30) | NOT NULL, Default `PENDING` | Current task status |
| `priority` | `Integer` | `priority` INT | Default `0` | Task priority (inherited from order priority) |
| `assignedAt` | `Instant` | `assigned_at` TIMESTAMP(6) | Nullable | Timestamp when operator was assigned |
| `startedAt` | `Instant` | `started_at` TIMESTAMP(6) | Nullable | Timestamp when picking started |
| `completedAt` | `Instant` | `completed_at` TIMESTAMP(6) | Nullable | Timestamp when picking completed |

*Plus all inherited `BaseEntity` fields.*

### PickTask Status Lifecycle

**PickTaskStatus Enum:**

```java
public enum PickTaskStatus {
    PENDING, ASSIGNED, IN_PROGRESS, COMPLETED, SHORT_PICKED, CANCELLED
}
```

```mermaid
stateDiagram-v2
    [*] --> PENDING : Task created during allocation
    PENDING --> ASSIGNED : assign(operator, stationId)
    PENDING --> CANCELLED : cancel()
    ASSIGNED --> IN_PROGRESS : start()
    ASSIGNED --> CANCELLED : cancel()
    IN_PROGRESS --> COMPLETED : complete(pickedQty) -- Full quantity picked
    IN_PROGRESS --> SHORT_PICKED : shortPick(pickedQty) -- Partial quantity picked
    COMPLETED --> [*]
    SHORT_PICKED --> [*]
    CANCELLED --> [*]

    note right of PENDING
        Task generated during
        order allocation.
    end note

    note right of ASSIGNED
        Operator assigned.
        Sets assignedTo, stationId,
        and assignedAt.
    end note

    note right of IN_PROGRESS
        Operator actively picking.
        Sets startedAt timestamp.
        Cannot be cancelled.
    end note

    note right of COMPLETED
        Full requestedQty picked.
        pickedQty == requestedQty.
    end note

    note right of SHORT_PICKED
        Partial pick due to
        stock shortage at location.
        pickedQty < requestedQty.
    end note
```

**Status transition rules (enforced in entity):**

| From | To | Method | Business Rule |
|------|----|--------|---------------|
| -- | `PENDING` | Order allocation | Created automatically during stock allocation |
| `PENDING` | `ASSIGNED` | `assign(operator, stationId)` | Sets `assignedTo`, `stationId`, `assignedAt` |
| `PENDING` | `CANCELLED` | `cancel()` | Task not yet started |
| `ASSIGNED` | `IN_PROGRESS` | `start()` | Sets `startedAt` timestamp |
| `ASSIGNED` | `CANCELLED` | `cancel()` | Task not yet started |
| `IN_PROGRESS` | `COMPLETED` | `complete(pickedQty)` | `pickedQty` must equal `requestedQty`; sets `completedAt` |
| `IN_PROGRESS` | `SHORT_PICKED` | `shortPick(pickedQty)` | `pickedQty` must be less than `requestedQty`; sets `completedAt` |

**Important constraints:**
- A task in `IN_PROGRESS` status **cannot** be cancelled (the operator is actively picking).
- The `complete()` method enforces that `pickedQty == requestedQty` -- if less was picked, use `shortPick()`.
- The `shortPick()` method enforces that `pickedQty < requestedQty`.
- When a pick task is assigned or started, the `PickTaskService` checks if the parent order should transition to `PICKING` and if the parent wave should transition to `IN_PROGRESS`.
- When a pick task completes or is short-picked, the `PickTaskService` updates the order line's `pickedQty` and checks if the order should transition to `PICKED` and if the wave should transition to `COMPLETED`.

## Shipment

Represents a physical shipment dispatched from the warehouse for an outbound order.

**Entity:** `com.wes.outbound.entity.Shipment`
**Table:** `obd_shipment`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `shipmentNumber` | `String` | `shipment_number` VARCHAR(50) | NOT NULL, UNIQUE | Auto-generated unique shipment number (e.g., `SH-a1b2c3d4e5f6`) |
| `outboundOrder` | `OutboundOrder` (FK) | `outbound_order_id` BIGINT | NOT NULL, FK -> `obd_outbound_order` | Parent outbound order |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Shipping warehouse |
| `carrier` | `Carrier` (FK) | `carrier_id` BIGINT | Nullable, FK -> `mst_carrier` | Shipping carrier |
| `trackingNumber` | `String` | `tracking_number` VARCHAR(100) | Nullable | Carrier tracking number |
| `status` | `ShipmentStatus` | `status` VARCHAR(30) | NOT NULL, Default `CREATED` | Current shipment status |
| `totalWeight` | `BigDecimal` | `total_weight` DECIMAL(10,2) | Nullable | Total shipment weight |
| `shippedAt` | `Instant` | `shipped_at` TIMESTAMP(6) | Nullable | Timestamp when shipment was dispatched |
| `notes` | `String` | `notes` VARCHAR(500) | Nullable | Free-text notes |
| `lines` | `List<ShipmentLine>` | -- | One-to-Many, cascade ALL, orphanRemoval | Shipment line items |

*Plus all inherited `BaseEntity` fields.*

### ShipmentLine

**Entity:** `com.wes.outbound.entity.ShipmentLine`
**Table:** `obd_shipment_line`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `shipment` | `Shipment` (FK) | `shipment_id` BIGINT | NOT NULL, FK -> `obd_shipment` | Parent shipment |
| `outboundOrderLine` | `OutboundOrderLine` (FK) | `outbound_order_line_id` BIGINT | NOT NULL, FK -> `obd_outbound_order_line` | Order line being shipped |
| `item` | `Item` (FK) | `item_id` BIGINT | NOT NULL, FK -> `mst_item` | Shipped item |
| `quantity` | `BigDecimal` | `quantity` DECIMAL(18,4) | NOT NULL | Quantity shipped |

*Plus all inherited `BaseEntity` fields.*

### Shipment Status Lifecycle

**ShipmentStatus Enum:**

```java
public enum ShipmentStatus {
    CREATED, PACKING, PACKED, SHIPPED, CANCELLED
}
```

```mermaid
stateDiagram-v2
    [*] --> CREATED : Shipment created for order
    CREATED --> PACKING : startPacking() -- Begin packing process
    CREATED --> CANCELLED : cancel()
    PACKING --> PACKED : pack() -- Packing complete (requires lines)
    PACKING --> CANCELLED : cancel()
    PACKED --> SHIPPED : ship() -- Dispatched to carrier
    SHIPPED --> [*]
    CANCELLED --> [*]

    note right of CREATED
        Shipment created. Lines
        can be added.
    end note

    note right of PACKING
        Actively being packed.
        Lines can still be added.
    end note

    note right of PACKED
        Packing complete.
        Cannot add more lines.
        Ready for dispatch.
    end note

    note right of SHIPPED
        Dispatched. Stock deducted,
        movements recorded,
        order status updated.
    end note
```

**Status transition rules (enforced in entity):**

| From | To | Method | Business Rule |
|------|----|--------|---------------|
| -- | `CREATED` | Shipment creation | Default initial state |
| `CREATED` | `PACKING` | `startPacking()` | Begin packing process |
| `CREATED` | `CANCELLED` | `cancel()` | Shipment not yet packed |
| `PACKING` | `PACKED` | `pack()` | Must have at least one shipment line |
| `PACKING` | `CANCELLED` | `cancel()` | Shipment not yet packed |
| `PACKED` | `SHIPPED` | `ship()` | Sets `shippedAt`; deducts stock, creates stock movements, updates order line `shippedQty`, and transitions order to `SHIPPED` |

**Important constraints:**
- Lines can only be added when the shipment is in `CREATED` or `PACKING` status.
- The `pack()` method requires at least one shipment line.
- A shipment can only be cancelled from `CREATED` or `PACKING` status.
- A shipment can only be soft-deleted when in `CREATED` status.
- When a shipment is shipped, the `ShipmentService` performs the following side effects:
  - Deallocates stock for completed pick tasks
  - Deducts the picked quantity from stock
  - Creates `StockMovement` records with `movementType = SHIP`
  - Updates each order line's `shippedQty` and sets status to `SHIPPED`
  - Transitions the parent outbound order to `SHIPPED` if it was in `PICKED` status

## Outbound Flow

The following sequence diagram shows the end-to-end outbound fulfillment process from order creation through shipping:

```mermaid
sequenceDiagram
    participant Client
    participant OrderCtrl as OutboundOrderController
    participant OrderSvc as OutboundOrderService
    participant WaveCtrl as WaveController
    participant WaveSvc as WaveService
    participant PickCtrl as PickTaskController
    participant PickSvc as PickTaskService
    participant ShipCtrl as ShipmentController
    participant ShipSvc as ShipmentService
    participant StockRepo as StockRepository
    participant Events as DomainEventPublisher

    Note over Client, Events: 1. Create Outbound Order
    Client->>OrderCtrl: POST /api/v1/outbound-orders
    OrderCtrl->>OrderSvc: create(request)
    OrderSvc-->>Client: OutboundOrderDto (CREATED)

    Note over Client, Events: 2. Create Wave (optional)
    Client->>WaveCtrl: POST /api/v1/waves {orderIds}
    WaveCtrl->>WaveSvc: create(request)
    WaveSvc-->>Client: WaveDto (PENDING)

    Note over Client, Events: 3. Release Wave (allocates stock + generates pick tasks)
    Client->>WaveCtrl: POST /api/v1/waves/{id}/release
    WaveCtrl->>WaveSvc: release(id)
    WaveSvc->>OrderSvc: allocateForWave(orderId, waveId)
    OrderSvc->>StockRepo: findAvailableForAllocation()
    OrderSvc->>StockRepo: stock.allocate(qty)
    OrderSvc->>OrderSvc: Create PickTask per stock allocation
    OrderSvc->>Events: publish(StockAllocatedEvent)
    OrderSvc->>Events: publish(OutboundOrderStatusChangedEvent)
    WaveSvc->>Events: publish(WaveStatusChangedEvent)
    WaveSvc-->>Client: WaveDto (RELEASED)

    Note over Client, Events: 4. Assign and Execute Pick Tasks
    Client->>PickCtrl: POST /api/v1/pick-tasks/{id}/assign
    PickCtrl->>PickSvc: assign(id, request)
    PickSvc->>PickSvc: Order -> PICKING, Wave -> IN_PROGRESS
    PickSvc->>Events: publish(PickTaskStatusChangedEvent)

    Client->>PickCtrl: POST /api/v1/pick-tasks/{id}/start
    Client->>PickCtrl: POST /api/v1/pick-tasks/{id}/complete
    PickCtrl->>PickSvc: complete(id, request)
    PickSvc->>PickSvc: Update line pickedQty
    PickSvc->>PickSvc: Check order -> PICKED, wave -> COMPLETED
    PickSvc->>Events: publish(PickTaskStatusChangedEvent)

    Note over Client, Events: 5. Create Shipment and Ship
    Client->>ShipCtrl: POST /api/v1/shipments
    ShipCtrl->>ShipSvc: create(request)
    Client->>ShipCtrl: POST /api/v1/shipments/{id}/lines
    Client->>ShipCtrl: POST /api/v1/shipments/{id}/start-packing
    Client->>ShipCtrl: POST /api/v1/shipments/{id}/pack
    Client->>ShipCtrl: POST /api/v1/shipments/{id}/ship
    ShipCtrl->>ShipSvc: ship(id, request)
    ShipSvc->>StockRepo: stock.deallocate() + adjustQuantity()
    ShipSvc->>ShipSvc: Create StockMovement (SHIP)
    ShipSvc->>ShipSvc: Update order line shippedQty
    ShipSvc->>ShipSvc: Order -> SHIPPED
    ShipSvc->>Events: publish(ShipmentStatusChangedEvent)
    ShipSvc->>Events: publish(OutboundOrderStatusChangedEvent)
    ShipSvc-->>Client: ShipmentDto (SHIPPED)
```

## REST API Endpoints

### OutboundOrderController

**Base Path:** `/api/v1/outbound-orders`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `POST` | `/api/v1/outbound-orders` | Create a new outbound order with lines | `CreateOutboundOrderRequest` | -- | `OutboundOrderDto` (201) |
| `GET` | `/api/v1/outbound-orders` | List outbound orders with optional filters | -- | `warehouseId` (Long), `status` (OutboundOrderStatus), `customerCode` (String), `page`, `size`, `sort` | `Page<OutboundOrderDto>` |
| `GET` | `/api/v1/outbound-orders/{id}` | Get outbound order by ID | -- | -- | `OutboundOrderDto` |
| `GET` | `/api/v1/outbound-orders/number/{orderNumber}` | Get outbound order by order number | -- | -- | `OutboundOrderDto` |
| `PUT` | `/api/v1/outbound-orders/{id}` | Update outbound order metadata | `UpdateOutboundOrderRequest` | -- | `OutboundOrderDto` |
| `DELETE` | `/api/v1/outbound-orders/{id}` | Soft-delete an outbound order (CREATED only) | -- | -- | 204 No Content |
| `POST` | `/api/v1/outbound-orders/{id}/allocate` | Allocate stock for the order (generates pick tasks) | -- | -- | `OutboundOrderDto` |
| `POST` | `/api/v1/outbound-orders/{id}/cancel` | Cancel the outbound order | -- | -- | `OutboundOrderDto` |

**CreateOutboundOrderRequest:**

```json
{
    "orderNumber": "ORD-2024-001",
    "warehouseId": 1,
    "customerCode": "CUST-100",
    "customerName": "Acme Corporation",
    "priority": 1,
    "requiredShipDate": "2024-04-01",
    "notes": "Express shipping requested",
    "lines": [
        {
            "itemId": 1,
            "orderedQty": 50.0000
        },
        {
            "itemId": 2,
            "orderedQty": 25.0000
        }
    ]
}
```

**UpdateOutboundOrderRequest:**

```json
{
    "customerName": "Acme Corporation Updated",
    "requiredShipDate": "2024-04-05",
    "priority": 2,
    "notes": "Updated notes"
}
```

### WaveController

**Base Path:** `/api/v1/waves`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `POST` | `/api/v1/waves` | Create a new wave with orders | `CreateWaveRequest` | -- | `WaveDto` (201) |
| `GET` | `/api/v1/waves` | List waves with optional filters | -- | `warehouseId` (Long), `status` (WaveStatus), `page`, `size`, `sort` | `Page<WaveDto>` |
| `GET` | `/api/v1/waves/{id}` | Get wave by ID | -- | -- | `WaveDto` |
| `GET` | `/api/v1/waves/{id}/pick-tasks` | List pick tasks for a wave | -- | `page`, `size`, `sort` | `Page<PickTaskDto>` |
| `POST` | `/api/v1/waves/{id}/release` | Release wave (allocates orders, generates pick tasks) | -- | -- | `WaveDto` |
| `POST` | `/api/v1/waves/{id}/complete` | Mark wave as completed | -- | -- | `WaveDto` |
| `POST` | `/api/v1/waves/{id}/cancel` | Cancel wave | -- | -- | `WaveDto` |

**CreateWaveRequest:**

```json
{
    "warehouseId": 1,
    "priority": 1,
    "orderIds": [1, 2, 3]
}
```

### PickTaskController

**Base Path:** `/api/v1/pick-tasks`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `GET` | `/api/v1/pick-tasks` | List pick tasks with optional filters | -- | `warehouseId` (Long), `status` (PickTaskStatus), `assignedTo` (String), `waveId` (Long), `orderId` (Long), `page`, `size`, `sort` | `Page<PickTaskDto>` |
| `GET` | `/api/v1/pick-tasks/{id}` | Get pick task by ID | -- | -- | `PickTaskDto` |
| `POST` | `/api/v1/pick-tasks/{id}/assign` | Assign pick task to operator | `AssignPickTaskRequest` | -- | `PickTaskDto` |
| `POST` | `/api/v1/pick-tasks/{id}/start` | Start pick task execution | -- | -- | `PickTaskDto` |
| `POST` | `/api/v1/pick-tasks/{id}/complete` | Complete pick task (full quantity) | `CompletePickTaskRequest` | -- | `PickTaskDto` |
| `POST` | `/api/v1/pick-tasks/{id}/short-pick` | Short-pick task (partial quantity) | `CompletePickTaskRequest` | -- | `PickTaskDto` |
| `POST` | `/api/v1/pick-tasks/{id}/cancel` | Cancel pick task | -- | -- | `PickTaskDto` |

**AssignPickTaskRequest:**

```json
{
    "assignedTo": "operator-john",
    "stationId": 1
}
```

**CompletePickTaskRequest:**

```json
{
    "pickedQty": 50.0000
}
```

### ShipmentController

**Base Path:** `/api/v1/shipments`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `POST` | `/api/v1/shipments` | Create a new shipment for an order | `CreateShipmentRequest` | -- | `ShipmentDto` (201) |
| `GET` | `/api/v1/shipments` | List shipments with optional filters | -- | `warehouseId` (Long), `status` (ShipmentStatus), `orderId` (Long), `carrierId` (Long), `page`, `size`, `sort` | `Page<ShipmentDto>` |
| `GET` | `/api/v1/shipments/{id}` | Get shipment by ID | -- | -- | `ShipmentDto` |
| `POST` | `/api/v1/shipments/{id}/lines` | Add a line to the shipment | `AddShipmentLineRequest` | -- | `ShipmentDto` |
| `POST` | `/api/v1/shipments/{id}/start-packing` | Begin packing (CREATED -> PACKING) | -- | -- | `ShipmentDto` |
| `POST` | `/api/v1/shipments/{id}/pack` | Mark as packed (PACKING -> PACKED) | -- | -- | `ShipmentDto` |
| `POST` | `/api/v1/shipments/{id}/ship` | Ship the shipment (PACKED -> SHIPPED) | `ShipShipmentRequest` (optional) | -- | `ShipmentDto` |
| `POST` | `/api/v1/shipments/{id}/cancel` | Cancel shipment | -- | -- | `ShipmentDto` |
| `DELETE` | `/api/v1/shipments/{id}` | Soft-delete shipment (CREATED only) | -- | -- | 204 No Content |

**CreateShipmentRequest:**

```json
{
    "outboundOrderId": 1,
    "carrierId": 1,
    "trackingNumber": "1Z999AA10123456784",
    "notes": "Handle with care"
}
```

**AddShipmentLineRequest:**

```json
{
    "outboundOrderLineId": 1,
    "quantity": 50.0000
}
```

**ShipShipmentRequest (optional):**

```json
{
    "trackingNumber": "1Z999AA10123456784",
    "weight": 25.50
}
```

## Domain Events

### OutboundOrderStatusChangedEvent

Published when the outbound order status changes.

```java
public class OutboundOrderStatusChangedEvent extends DomainEvent {
    private final Long orderId;
    private final String orderNumber;
    private final OutboundOrderStatus oldStatus;
    private final OutboundOrderStatus newStatus;
}
```

### WaveStatusChangedEvent

Published when the wave status changes.

```java
public class WaveStatusChangedEvent extends DomainEvent {
    private final Long waveId;
    private final String waveNumber;
    private final WaveStatus oldStatus;
    private final WaveStatus newStatus;
}
```

### PickTaskStatusChangedEvent

Published when a pick task status changes.

```java
public class PickTaskStatusChangedEvent extends DomainEvent {
    private final Long taskId;
    private final String taskCode;
    private final PickTaskStatus oldStatus;
    private final PickTaskStatus newStatus;
}
```

### ShipmentStatusChangedEvent

Published when a shipment status changes.

```java
public class ShipmentStatusChangedEvent extends DomainEvent {
    private final Long shipmentId;
    private final String shipmentNumber;
    private final ShipmentStatus oldStatus;
    private final ShipmentStatus newStatus;
}
```

### StockAllocatedEvent

Published when stock is allocated for an outbound order line during allocation.

```java
public class StockAllocatedEvent extends DomainEvent {
    private final Long orderId;
    private final Long orderLineId;
    private final Long stockId;
    private final Long itemId;
    private final BigDecimal quantity;
}
```

## Database Tables Summary

| Table | Description | Key Indexes |
|-------|-------------|-------------|
| `obd_outbound_order` | Outbound order header | UNIQUE on `order_number` |
| `obd_outbound_order_line` | Outbound order line items | FK on `outbound_order_id`, FK on `item_id` |
| `obd_wave` | Wave grouping of orders | UNIQUE on `wave_number` |
| `obd_wave_order` | Join table: wave <-> order (Many-to-Many) | FK on `wave_id`, FK on `order_id` |
| `obd_pick_task` | Individual pick task instructions | UNIQUE on `task_code`, FK on `wave_id`, `outbound_order_id`, `outbound_order_line_id`, `warehouse_id`, `item_id`, `source_location_id` |
| `obd_shipment` | Shipment header | UNIQUE on `shipment_number`, FK on `outbound_order_id`, `warehouse_id`, `carrier_id` |
| `obd_shipment_line` | Shipment line items | FK on `shipment_id`, `outbound_order_line_id`, `item_id` |

All tables use the InnoDB engine with `utf8mb4_unicode_ci` collation and include standard `BaseEntity` audit columns.

