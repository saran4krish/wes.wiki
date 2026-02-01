# Inventory & Container Management

The Inventory module tracks stock levels across warehouse locations and containers. The Container module manages the lifecycle of physical containers used to hold and transport goods within the warehouse. These modules are foundational -- referenced by both the Inbound and Outbound modules.

## Stock

Represents a quantity of a specific item held at a specific location, optionally within a container. Stock records track both total quantity and allocated quantity to support concurrent order fulfillment.

**Entity:** `com.wes.inventory.entity.Stock`
**Table:** `inv_stock`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Warehouse where stock is held |
| `location` | `Location` (FK) | `location_id` BIGINT | NOT NULL, FK -> `mst_location` | Physical location of the stock |
| `item` | `Item` (FK) | `item_id` BIGINT | NOT NULL, FK -> `mst_item` | Item (SKU) being tracked |
| `containerId` | `Long` | `container_id` BIGINT | Nullable | Container holding the stock (if applicable) |
| `quantity` | `BigDecimal` | `quantity` DECIMAL(18,4) | NOT NULL, Default `0` | Total quantity on hand |
| `allocatedQty` | `BigDecimal` | `allocated_qty` DECIMAL(18,4) | NOT NULL, Default `0` | Quantity reserved for outbound orders |
| `lotNumber` | `String` | `lot_number` VARCHAR(50) | Nullable | Lot/batch number (for lot-tracked items) |
| `expirationDate` | `LocalDate` | `expiration_date` DATE | Nullable | Expiration date (for perishable items) |
| `status` | `StockStatus` | `status` VARCHAR(20) | NOT NULL, Default `AVAILABLE` | Current stock status |
| `attributes` | `Map<String, Object>` | `attributes` JSON | Nullable | Extensible JSON attributes for custom metadata |

*Plus all inherited `BaseEntity` fields.*

**StockStatus Enum:**

```java
public enum StockStatus {
    AVAILABLE,    // Stock available for allocation and picking
    HOLD,         // Stock on hold (cannot be allocated)
    DAMAGED,      // Damaged stock requiring inspection
    QUARANTINE,   // Stock quarantined pending quality check
    IN_TRANSIT    // Stock in transit between locations
}
```

> **Note:** The actual source code uses `AVAILABLE`, `HOLD`, `DAMAGED`, `QUARANTINE`, and `IN_TRANSIT` -- which differs from the spec's `ALLOCATED`, `RESERVED`, and `EXPIRED` values. The allocation tracking is handled by the `allocatedQty` field rather than a separate status value, and expiration is tracked by the `expirationDate` field.

### Stock Operations

The `Stock` entity encapsulates core domain operations:

```java
// Returns the quantity available for allocation
public BigDecimal getAvailableQty() {
    return quantity.subtract(allocatedQty);
}

// Reserve stock for an outbound order
public void allocate(BigDecimal qty) {
    if (qty.compareTo(getAvailableQty()) > 0) {
        throw new BusinessException("Cannot allocate " + qty + ": only " + getAvailableQty() + " available");
    }
    this.allocatedQty = this.allocatedQty.add(qty);
}

// Release a stock reservation
public void deallocate(BigDecimal qty) {
    if (qty.compareTo(this.allocatedQty) > 0) {
        throw new BusinessException("Cannot deallocate " + qty + ": only " + this.allocatedQty + " allocated");
    }
    this.allocatedQty = this.allocatedQty.subtract(qty);
}

// Adjust the total quantity (positive for increase, negative for decrease)
public void adjustQuantity(BigDecimal adjustment) {
    BigDecimal newQty = this.quantity.add(adjustment);
    if (newQty.compareTo(BigDecimal.ZERO) < 0) {
        throw new BusinessException("Stock quantity cannot go below zero");
    }
    this.quantity = newQty;
}
```

## StockMovement

An immutable transaction log recording every stock quantity change. Each receiving, picking, transfer, adjustment, or shipping operation creates a movement record for full audit traceability.

**Entity:** `com.wes.inventory.entity.StockMovement`
**Table:** `inv_stock_movement`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Warehouse context |
| `item` | `Item` (FK) | `item_id` BIGINT | NOT NULL, FK -> `mst_item` | Item moved |
| `fromLocationId` | `Long` | `from_location_id` BIGINT | Nullable | Source location (null for receiving from external) |
| `toLocationId` | `Long` | `to_location_id` BIGINT | Nullable | Destination location (null for shipping out) |
| `quantity` | `BigDecimal` | `quantity` DECIMAL(18,4) | NOT NULL | Quantity moved |
| `movementType` | `MovementType` | `movement_type` VARCHAR(30) | NOT NULL | Type of movement |
| `referenceType` | `String` | `reference_type` VARCHAR(30) | Nullable | Type of the reference entity (e.g., `InboundOrder`, `Shipment`) |
| `referenceId` | `Long` | `reference_id` BIGINT | Nullable | ID of the reference entity |
| `lotNumber` | `String` | `lot_number` VARCHAR(50) | Nullable | Lot number (if applicable) |
| `reason` | `String` | `reason` VARCHAR(255) | Nullable | Reason for the movement (used for adjustments) |

*Plus all inherited `BaseEntity` fields.*

**MovementType Enum:**

```java
public enum MovementType {
    RECEIVE,       // Goods received from supplier
    PUT_AWAY,      // Moved from receiving to storage
    PICK,          // Picked for outbound order
    TRANSFER,      // Moved between locations
    ADJUSTMENT,    // Manual quantity adjustment
    CYCLE_COUNT,   // Quantity change from cycle count
    SHIP           // Shipped to customer (stock deducted)
}
```

> **Note:** The actual source code includes `PUT_AWAY`, `CYCLE_COUNT`, and `SHIP` movement types in addition to the spec's `RECEIVE`, `PICK`, `TRANSFER`, `ADJUSTMENT`, and `RETURN`. The `RETURN` type is not present in the current codebase.

## Container

Represents a physical container (LPN, tote, pallet, carton, or box) used to hold and transport goods within the warehouse.

**Entity:** `com.wes.container.entity.Container`
**Table:** `cnt_container`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `containerCode` | `String` | `container_code` VARCHAR(50) | NOT NULL, UNIQUE | Unique container barcode/identifier |
| `containerType` | `ContainerType` | `container_type` VARCHAR(20) | NOT NULL | Physical container classification |
| `containerStatus` | `ContainerStatus` | `container_status` VARCHAR(20) | NOT NULL, Default `EMPTY` | Current container state |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Home warehouse |
| `location` | `Location` (FK) | `location_id` BIGINT | Nullable, FK -> `mst_location` | Current location (null when in transit) |
| `locationCode` | `String` | `location_code` VARCHAR(50) | Nullable | Denormalized location barcode for quick reference |
| `length` | `BigDecimal` | `length` DECIMAL(10,2) | Nullable | Container length dimension |
| `width` | `BigDecimal` | `width` DECIMAL(10,2) | Nullable | Container width dimension |
| `height` | `BigDecimal` | `height` DECIMAL(10,2) | Nullable | Container height dimension |
| `maxWeight` | `BigDecimal` | `max_weight` DECIMAL(10,2) | Nullable | Maximum weight capacity |
| `currentWeight` | `BigDecimal` | `current_weight` DECIMAL(10,2) | Default `0` | Current weight of contents |
| `empty` | `Boolean` | `empty` BOOLEAN | NOT NULL, Default `TRUE` | Whether the container is empty |
| `locked` | `Boolean` | `locked` BOOLEAN | NOT NULL, Default `FALSE` | Whether the container is locked |

*Plus all inherited `BaseEntity` fields.*

**ContainerType Enum:**

```java
public enum ContainerType {
    LPN,      // License Plate Number container
    TOTE,     // Reusable plastic tote
    PALLET,   // Full pallet
    CARTON,   // Cardboard carton
    BOX       // General box
}
```

> **Note:** The actual source code uses `LPN`, `TOTE`, `PALLET`, `CARTON`, `BOX` -- which differs from the spec's `BOX`, `PALLET`, `TOTE`, `CART`, `BIN` values. The codebase uses `LPN` and `CARTON` instead of `CART` and `BIN`.

**ContainerStatus Enum:**

```java
public enum ContainerStatus {
    EMPTY,           // Container is empty and available
    IN_USE,          // Container is holding goods
    LOCKED,          // Container is locked (e.g., pending QC)
    IN_TRANSIT,      // Container is being moved between locations
    OUT_OF_SERVICE   // Container is disabled/damaged
}
```

### Container State Machine

```mermaid
stateDiagram-v2
    [*] --> EMPTY : Container created
    EMPTY --> IN_USE : occupy()
    IN_USE --> EMPTY : release()
    IN_USE --> LOCKED : lock()
    IN_USE --> IN_TRANSIT : markInTransit()
    LOCKED --> EMPTY : unlock()
    IN_TRANSIT --> IN_USE : arriveAtLocation(location)
    EMPTY --> OUT_OF_SERVICE : disable()
    IN_USE --> OUT_OF_SERVICE : disable()
    LOCKED --> OUT_OF_SERVICE : disable()
    IN_TRANSIT --> OUT_OF_SERVICE : disable()
    OUT_OF_SERVICE --> EMPTY : enable()

    note right of EMPTY
        Container is empty.
        empty=true, locked=false.
    end note

    note right of IN_USE
        Container holds goods.
        empty=false.
    end note

    note right of LOCKED
        Container locked for
        inspection or QC.
        locked=true.
    end note

    note right of IN_TRANSIT
        Being moved. Location
        set to null.
    end note

    note right of OUT_OF_SERVICE
        Disabled. Can be
        re-enabled to EMPTY.
    end note
```

**State transition rules (enforced in entity):**

| From | To | Method | Side Effects |
|------|----|--------|-------------|
| -- | `EMPTY` | Container creation | Default initial state |
| `EMPTY` | `IN_USE` | `occupy()` | Sets `empty = false` |
| `IN_USE` | `EMPTY` | `release()` | Sets `empty = true` |
| `IN_USE` | `LOCKED` | `lock()` | Sets `locked = true` |
| `IN_USE` | `IN_TRANSIT` | `markInTransit()` | Clears `location` and `locationCode` |
| `LOCKED` | `EMPTY` | `unlock()` | Sets `locked = false`, `empty = true` |
| `IN_TRANSIT` | `IN_USE` | `arriveAtLocation(location)` | Sets `location` and `locationCode` |
| Any (except OUT_OF_SERVICE) | `OUT_OF_SERVICE` | `disable()` | -- |
| `OUT_OF_SERVICE` | `EMPTY` | `enable()` | Sets `empty = true`, `locked = false` |

## ContainerMovement

An immutable transaction log recording container location changes.

**Entity:** `com.wes.container.entity.ContainerMovement`
**Table:** `cnt_container_movement`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `container` | `Container` (FK) | `container_id` BIGINT | NOT NULL, FK -> `cnt_container` | Container that was moved |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Warehouse context |
| `fromLocationId` | `Long` | `from_location_id` BIGINT | Nullable | Previous location (null for first placement) |
| `toLocationId` | `Long` | `to_location_id` BIGINT | Nullable | New location (null when leaving warehouse) |
| `movementType` | `ContainerMovementType` | `movement_type` VARCHAR(30) | NOT NULL | Type of container movement |
| `referenceType` | `String` | `reference_type` VARCHAR(30) | Nullable | Type of the reference entity |
| `referenceId` | `Long` | `reference_id` BIGINT | Nullable | ID of the reference entity |
| `reason` | `String` | `reason` VARCHAR(255) | Nullable | Reason for the movement |

*Plus all inherited `BaseEntity` fields.*

**ContainerMovementType Enum:**

```java
public enum ContainerMovementType {
    INBOUND,    // Container arriving with inbound goods
    PUTAWAY,    // Container moved from receiving to storage
    PICK,       // Container moved for picking
    TRANSFER,   // Container transferred between locations
    OUTBOUND,   // Container leaving for outbound shipping
    RETURN      // Container returned (e.g., empty pallet return)
}
```

> **Note:** The actual source code uses `INBOUND`, `PUTAWAY`, `PICK`, `TRANSFER`, `OUTBOUND`, `RETURN` -- which differs from the spec's `INBOUND`, `OUTBOUND`, `TRANSFER`, `PICKING`, `PUTAWAY` values.

## REST API Endpoints

### StockController

**Base Path:** `/api/v1/inventory/stock`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `GET` | `/api/v1/inventory/stock` | Get available stock by warehouse and item | -- | `warehouseId` (Long, required), `itemId` (Long, required) | `List<StockDto>` |
| `GET` | `/api/v1/inventory/stock/location/{locationId}` | Get all stock at a location | -- | -- | `List<StockDto>` |
| `GET` | `/api/v1/inventory/stock/available` | Get total available quantity for an item | -- | `warehouseId` (Long, required), `itemId` (Long, required) | `BigDecimal` |
| `POST` | `/api/v1/inventory/stock/{id}/allocate` | Allocate stock quantity | -- | `qty` (BigDecimal, required) | `void` |
| `POST` | `/api/v1/inventory/stock/{id}/deallocate` | Release stock allocation | -- | `qty` (BigDecimal, required) | `void` |
| `POST` | `/api/v1/inventory/stock/adjust` | Adjust stock quantity (creates StockMovement) | `StockAdjustmentRequest` | -- | `StockDto` |

> **Note:** The actual base path is `/api/v1/inventory/stock` rather than `/api/v1/stock` as mentioned in the spec.

**StockAdjustmentRequest:**

```json
{
    "stockId": 1,
    "adjustmentQty": -5.0000,
    "reason": "Cycle count correction"
}
```

### ContainerController

**Base Path:** `/api/v1/containers`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `GET` | `/api/v1/containers` | List containers with optional filters | -- | `warehouseId` (Long), `status` (ContainerStatus), `page`, `size`, `sort` | `Page<ContainerDto>` |
| `GET` | `/api/v1/containers/{id}` | Get container by ID | -- | -- | `ContainerDto` |
| `GET` | `/api/v1/containers/code/{containerCode}` | Get container by container code | -- | -- | `ContainerDto` |
| `GET` | `/api/v1/containers/{id}/movements` | Get container movement history | -- | `page`, `size`, `sort` | `Page<ContainerMovementDto>` |
| `POST` | `/api/v1/containers` | Create a new container | `CreateContainerRequest` | -- | `ContainerDto` (201) |
| `PUT` | `/api/v1/containers/{id}` | Update container metadata | `UpdateContainerRequest` | -- | `ContainerDto` |
| `DELETE` | `/api/v1/containers/{id}` | Soft-delete a container | -- | -- | 204 No Content |
| `POST` | `/api/v1/containers/{id}/occupy` | Mark container as in use (EMPTY -> IN_USE) | -- | -- | `ContainerDto` |
| `POST` | `/api/v1/containers/{id}/release` | Release container to empty (IN_USE -> EMPTY) | -- | -- | `ContainerDto` |
| `POST` | `/api/v1/containers/{id}/lock` | Lock container (IN_USE -> LOCKED) | -- | -- | `ContainerDto` |
| `POST` | `/api/v1/containers/{id}/unlock` | Unlock container (LOCKED -> EMPTY) | -- | -- | `ContainerDto` |
| `POST` | `/api/v1/containers/{id}/move` | Move container to a new location | `MoveContainerRequest` | -- | `ContainerDto` |
| `POST` | `/api/v1/containers/{id}/transit` | Mark container as in transit (IN_USE -> IN_TRANSIT) | -- | -- | `ContainerDto` |
| `POST` | `/api/v1/containers/{id}/arrive` | Container arrives at location (IN_TRANSIT -> IN_USE) | `MoveContainerRequest` | -- | `ContainerDto` |
| `POST` | `/api/v1/containers/{id}/disable` | Disable container (any -> OUT_OF_SERVICE) | -- | -- | `ContainerDto` |
| `POST` | `/api/v1/containers/{id}/enable` | Re-enable container (OUT_OF_SERVICE -> EMPTY) | -- | -- | `ContainerDto` |

**MoveContainerRequest:**

```json
{
    "locationId": 42
}
```

## Domain Events

### StockChangedEvent

Published when stock quantity or allocation changes.

```java
public class StockChangedEvent extends DomainEvent {
    private final Long warehouseId;
    private final Long itemId;
    private final Long locationId;
    private final BigDecimal quantityChange;
    private final String changeType;       // e.g., "ALLOCATION", "DEALLOCATION", "ADJUSTMENT"
}
```

### ContainerStateChangedEvent

Published when a container's status transitions.

```java
public class ContainerStateChangedEvent extends DomainEvent {
    private final Long containerId;
    private final String containerCode;
    private final ContainerStatus oldStatus;
    private final ContainerStatus newStatus;
}
```

### ContainerLocationChangedEvent

Published when a container is moved to a new location.

```java
public class ContainerLocationChangedEvent extends DomainEvent {
    private final Long containerId;
    private final String containerCode;
    private final Long warehouseId;
    private final Long oldLocationId;
    private final Long newLocationId;
}
```

### ContainerStockClearEvent

Published when a container's stock reference is cleared (e.g., when unlocked).

```java
public class ContainerStockClearEvent extends DomainEvent {
    private final Long containerId;
    private final String containerCode;
}
```

## Database Tables Summary

| Table | Description | Key Indexes |
|-------|-------------|-------------|
| `inv_stock` | Stock levels per location/item/container | FK on `warehouse_id`, `location_id`, `item_id` |
| `inv_stock_movement` | Immutable stock movement transaction log | FK on `warehouse_id`, `item_id` |
| `cnt_container` | Container master records and state | UNIQUE on `container_code`, FK on `warehouse_id`, `location_id` |
| `cnt_container_movement` | Container movement history | FK on `container_id`, `warehouse_id` |

All tables use the InnoDB engine with `utf8mb4_unicode_ci` collation and include standard `BaseEntity` audit columns.

