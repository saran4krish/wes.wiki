# Master Data Module

The Master Data module defines the foundational reference entities used across all other modules. These entities represent the physical warehouse infrastructure (warehouses, zones, locations) and the items being managed.

**Package:** `com.wes.master`

## Warehouse

Represents a physical warehouse facility.

**Entity:** `com.wes.master.entity.Warehouse`
**Table:** `mst_warehouse`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `code` | `String` | `code` VARCHAR(20) | NOT NULL, UNIQUE | Unique warehouse code identifier |
| `name` | `String` | `name` VARCHAR(100) | NOT NULL | Human-readable warehouse name |
| `addressLine1` | `String` | `address_line1` VARCHAR(255) | Nullable | Primary street address |
| `addressLine2` | `String` | `address_line2` VARCHAR(255) | Nullable | Secondary address line (suite, floor, etc.) |
| `city` | `String` | `city` VARCHAR(100) | Nullable | City name |
| `state` | `String` | `state` VARCHAR(50) | Nullable | State or province |
| `postalCode` | `String` | `postal_code` VARCHAR(20) | Nullable | Postal / ZIP code |
| `country` | `String` | `country` VARCHAR(3) | Nullable | ISO 3166-1 alpha-3 country code |
| `timezone` | `String` | `timezone` VARCHAR(50) | Nullable | IANA timezone identifier (e.g., `America/New_York`) |
| `active` | `Boolean` | `active` BOOLEAN | NOT NULL, Default `TRUE` | Whether the warehouse is active |

*Plus all inherited fields from `BaseEntity`: `id`, `version`, `createdAt`, `updatedAt`, `createdBy`, `updatedBy`, `deleted`, `deletedAt`*

**Annotations:**
- `@SQLRestriction("deleted = false")` -- Automatically excludes soft-deleted records from all queries.
- Unique constraint on `code` enforced at both the database and JPA levels.

## Zone

Represents a functional area within a warehouse (e.g., receiving dock, storage area, picking zone).

**Entity:** `com.wes.master.entity.Zone`
**Table:** `mst_zone`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Parent warehouse |
| `code` | `String` | `code` VARCHAR(20) | NOT NULL | Zone code (unique per warehouse) |
| `name` | `String` | `name` VARCHAR(100) | NOT NULL | Zone display name |
| `zoneType` | `ZoneType` | `zone_type` VARCHAR(20) | NOT NULL | Functional zone classification |
| `active` | `Boolean` | `active` BOOLEAN | NOT NULL, Default `TRUE` | Whether the zone is active |

*Plus all inherited `BaseEntity` fields.*

**Unique constraint:** Composite unique key on `(warehouse_id, code)` -- zone codes must be unique within a warehouse.

**ZoneType Enum:**

```java
public enum ZoneType {
    RECEIVING,      // Incoming goods receiving area
    STORAGE,        // General storage area
    PICKING,        // Order picking zone
    SHIPPING,       // Outbound shipping dock area
    STAGING,        // Staging area for goods in transit between zones
    QC,             // Quality control inspection area
    HAZMAT,         // Hazardous materials storage
    REFRIGERATED,   // Temperature-controlled cold storage
    RETURNS         // Returns processing area
}
```

## Location

Represents a specific physical position within a zone where inventory can be stored.

**Entity:** `com.wes.master.entity.Location`
**Table:** `mst_location`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Parent warehouse |
| `zone` | `Zone` (FK) | `zone_id` BIGINT | NOT NULL, FK -> `mst_zone` | Parent zone |
| `barcode` | `String` | `barcode` VARCHAR(50) | NOT NULL | Scannable location barcode (unique per warehouse) |
| `locationType` | `LocationType` | `location_type` VARCHAR(20) | NOT NULL | Physical location classification |
| `length` | `BigDecimal` | `length` DECIMAL(10,2) | Nullable | Location length dimension |
| `width` | `BigDecimal` | `width` DECIMAL(10,2) | Nullable | Location width dimension |
| `height` | `BigDecimal` | `height` DECIMAL(10,2) | Nullable | Location height dimension |
| `maxWeight` | `BigDecimal` | `max_weight` DECIMAL(10,2) | Nullable | Maximum weight capacity |
| `pickSequence` | `Integer` | `pick_sequence` INT | Nullable | Sequence number for pick path ordering |
| `aisle` | `String` | `aisle` VARCHAR(10) | Nullable | Aisle identifier (e.g., "A", "B", "C") |
| `bay` | `Integer` | `bay` INT | Nullable | Bay number within the aisle |
| `levelNum` | `Integer` | `level_num` INT | Nullable | Vertical level number (shelf height) |
| `xCoord` | `BigDecimal` | `x_coord` DECIMAL(10,2) | Nullable | X coordinate for distance calculations |
| `yCoord` | `BigDecimal` | `y_coord` DECIMAL(10,2) | Nullable | Y coordinate for distance calculations |
| `active` | `Boolean` | `active` BOOLEAN | NOT NULL, Default `TRUE` | Whether the location is active |

*Plus all inherited `BaseEntity` fields.*

**Unique constraint:** Composite unique key on `(warehouse_id, barcode)` -- barcodes must be unique within a warehouse.

**Database indexes:**
- `idx_location_zone` on `zone_id`
- `idx_location_type` on `location_type`
- `idx_location_pick_seq` on `pick_sequence`

**LocationType Enum:**

```java
public enum LocationType {
    RECEIVING_DOCK,  // Dock door for receiving inbound shipments
    STORAGE_BIN,     // Standard storage bin location
    PICK_FACE,       // Forward pick face for order picking
    SHIPPING_DOCK,   // Dock door for outbound shipping
    STAGING_LANE,    // Staging lane for temporary holding
    QC_AREA,         // Quality control inspection area
    FLOOR,           // Floor-level storage position
    RACK             // Rack-level storage position
}
```

## Item

Represents a stock-keeping unit (SKU) -- a product that can be received, stored, and shipped.

**Entity:** `com.wes.master.entity.Item`
**Table:** `mst_item`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `sku` | `String` | `sku` VARCHAR(50) | NOT NULL, UNIQUE | Unique stock-keeping unit code |
| `description` | `String` | `description` VARCHAR(255) | NOT NULL | Item description |
| `baseUom` | `UnitOfMeasure` | `base_uom` VARCHAR(20) | NOT NULL | Base unit of measure |
| `itemType` | `ItemType` | `item_type` VARCHAR(20) | NOT NULL | Item classification |
| `weight` | `BigDecimal` | `weight` DECIMAL(10,2) | Nullable | Unit weight |
| `length` | `BigDecimal` | `length` DECIMAL(10,2) | Nullable | Unit length dimension |
| `width` | `BigDecimal` | `width` DECIMAL(10,2) | Nullable | Unit width dimension |
| `height` | `BigDecimal` | `height` DECIMAL(10,2) | Nullable | Unit height dimension |
| `barcodes` | `List<String>` | `barcodes` JSON | Nullable | List of scannable barcodes (UPC, EAN, etc.) |
| `lotTrackingRequired` | `Boolean` | `lot_tracking_required` BOOLEAN | Nullable | Whether lot/batch tracking is required |
| `serialTrackingRequired` | `Boolean` | `serial_tracking_required` BOOLEAN | Nullable | Whether serial number tracking is required |
| `temperatureControlled` | `Boolean` | `temperature_controlled` BOOLEAN | Nullable | Whether the item requires temperature control |
| `active` | `Boolean` | `active` BOOLEAN | NOT NULL, Default `TRUE` | Whether the item is active |

*Plus all inherited `BaseEntity` fields.*

**Database indexes:**
- `idx_item_type` on `item_type`

**UnitOfMeasure Enum:**

```java
public enum UnitOfMeasure {
    EA,      // Each (individual piece)
    CASE,    // Case (box containing multiple units)
    PALLET,  // Full pallet
    BOX,     // Box
    PACK     // Pack (multi-unit bundle)
}
```

**ItemType Enum:**

```java
public enum ItemType {
    STANDARD,    // Standard item with no special handling
    HAZMAT,      // Hazardous material requiring special handling
    REFRIGERATED,// Temperature-controlled item
    FRAGILE,     // Fragile item requiring careful handling
    HIGH_VALUE,  // High-value item requiring security tracking
    OVERSIZED    // Oversized item requiring special storage
}
```

## Supplier

Represents a vendor or supplier that provides goods for inbound orders.

**Entity:** `com.wes.master.entity.Supplier`
**Table:** `mst_supplier`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `code` | `String` | `code` VARCHAR(20) | NOT NULL, UNIQUE | Unique supplier code |
| `name` | `String` | `name` VARCHAR(100) | NOT NULL | Supplier business name |
| `contactName` | `String` | `contact_name` VARCHAR(100) | Nullable | Primary contact person name |
| `contactEmail` | `String` | `contact_email` VARCHAR(100) | Nullable | Contact email address |
| `contactPhone` | `String` | `contact_phone` VARCHAR(30) | Nullable | Contact phone number |
| `address` | `String` | `address` VARCHAR(255) | Nullable | Supplier address |
| `active` | `Boolean` | `active` BOOLEAN | NOT NULL, Default `TRUE` | Whether the supplier is active |

*Plus all inherited `BaseEntity` fields.*

## Carrier

Represents a shipping carrier used for outbound shipments.

**Entity:** `com.wes.master.entity.Carrier`
**Table:** `mst_carrier`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `code` | `String` | `code` VARCHAR(20) | NOT NULL, UNIQUE | Unique carrier code |
| `name` | `String` | `name` VARCHAR(100) | NOT NULL | Carrier business name |
| `scacCode` | `String` | `scac_code` VARCHAR(50) | Nullable | Standard Carrier Alpha Code (SCAC) |
| `trackingUrlTemplate` | `String` | `tracking_url_template` VARCHAR(255) | Nullable | URL template for tracking (e.g., `https://carrier.com/track/{trackingNumber}`) |
| `active` | `Boolean` | `active` BOOLEAN | NOT NULL, Default `TRUE` | Whether the carrier is active |

*Plus all inherited `BaseEntity` fields.*

## REST API Endpoints

### WarehouseController

**Base Path:** `/api/v1/warehouses`

| Method | Path | Description | Request Body | Response |
|--------|------|-------------|-------------|----------|
| `GET` | `/api/v1/warehouses` | List all warehouses (paginated) | -- | `Page<WarehouseDto>` |
| `GET` | `/api/v1/warehouses/{id}` | Get a warehouse by ID | -- | `WarehouseDto` |
| `POST` | `/api/v1/warehouses` | Create a new warehouse | `WarehouseDto` | `WarehouseDto` (201) |
| `PUT` | `/api/v1/warehouses/{id}` | Update a warehouse | `WarehouseDto` | `WarehouseDto` |
| `DELETE` | `/api/v1/warehouses/{id}` | Soft-delete a warehouse | -- | 204 No Content |

> **Note:** Zone and Location endpoints are managed through the warehouse context. The current implementation has WarehouseController handling warehouses directly, with zones and locations accessible via their respective repositories and services.

### ItemController

**Base Path:** `/api/v1/items`

| Method | Path | Description | Request Body | Response |
|--------|------|-------------|-------------|----------|
| `GET` | `/api/v1/items` | List all items (paginated) | -- | `Page<ItemDto>` |
| `GET` | `/api/v1/items/{id}` | Get an item by ID | -- | `ItemDto` |
| `GET` | `/api/v1/items/sku/{sku}` | Get an item by SKU | -- | `ItemDto` |
| `POST` | `/api/v1/items` | Create a new item | `ItemDto` | `ItemDto` (201) |
| `PUT` | `/api/v1/items/{id}` | Update an item | `ItemDto` | `ItemDto` |
| `DELETE` | `/api/v1/items/{id}` | Soft-delete an item | -- | 204 No Content |

## Database Tables Summary

| Table | Description | Key Indexes |
|-------|-------------|-------------|
| `mst_warehouse` | Warehouse master records | UNIQUE on `code` |
| `mst_zone` | Zone definitions within warehouses | UNIQUE on `(warehouse_id, code)` |
| `mst_location` | Physical storage locations | UNIQUE on `(warehouse_id, barcode)`, INDEX on `zone_id`, `location_type`, `pick_sequence` |
| `mst_item` | Item/SKU master records | UNIQUE on `sku`, INDEX on `item_type` |
| `mst_supplier` | Supplier master records | UNIQUE on `code` |
| `mst_carrier` | Carrier master records | UNIQUE on `code` |

All master data tables include the standard `BaseEntity` columns (`id`, `version`, `created_at`, `updated_at`, `created_by`, `updated_by`, `deleted`, `deleted_at`) and use the InnoDB engine with `utf8mb4_unicode_ci` collation.

