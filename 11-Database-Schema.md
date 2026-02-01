# Database Schema

WES uses MySQL 8+ with Flyway for schema versioning. The database schema is organized by module using table name prefixes.

## Table Prefix Convention

| Prefix | Module | Description |
|--------|--------|-------------|
| `mst_` | Master Data | Warehouses, zones, locations, items, suppliers, carriers |
| `inv_` | Inventory | Stock records and stock movements |
| `cnt_` | Container | Containers and container movements |
| `ibd_` | Inbound | Inbound orders, order lines, receive records |
| `ptw_` | Putaway | Putaway tasks |
| `obd_` | Outbound | Outbound orders, order lines, waves, pick tasks, shipments, shipment lines |
| `stn_` | Station | Work stations, operator sessions, operation tasks |

## Flyway Migrations

Migrations are located at `src/main/resources/db/migration/` and are applied in version order:

| Version | File | Description |
|---------|------|-------------|
| V1 | `V1__master_data_tables.sql` | Core master data tables (`mst_warehouse`, `mst_zone`, `mst_location`, `mst_item`, `mst_supplier`, `mst_carrier`) + inventory tables (`inv_stock`, `inv_stock_movement`) |
| V2 | `V2__seed_data.sql` | Seed data for warehouses, zones, locations, items, suppliers, carriers, and initial stock |
| V3 | `V3__container_tables.sql` | Container tables (`cnt_container`, `cnt_container_movement`) + FK from `inv_stock` to `cnt_container` |
| V4 | `V4__container_seed_data.sql` | Seed data for containers |
| V5 | `V5__inbound_tables.sql` | Inbound tables (`ibd_inbound_order`, `ibd_inbound_order_line`, `ibd_receive_record`) |
| V6 | `V6__putaway_tables.sql` | Putaway table (`ptw_putaway_task`) |
| V7 | `V7__station_tables.sql` | Station tables (`stn_work_station`, `stn_operator_session`, `stn_operation_task`) |
| V8 | `V8__station_seed_data.sql` | Seed data for work stations |
| V9 | `V9__outbound_tables.sql` | Outbound tables (`obd_outbound_order`, `obd_outbound_order_line`, `obd_wave`, `obd_wave_order`, `obd_pick_task`, `obd_shipment`, `obd_shipment_line`) |
| V10 | `V10__outbound_seed_data.sql` | Seed data for outbound orders |
| V11 | `V11__location_coordinates.sql` | Adds coordinate columns to `mst_location` (`aisle`, `bay`, `level_num`, `x_coord`, `y_coord`) for algorithm module |
| V12 | `V12__location_coordinate_seed.sql` | Seed data for location coordinates |

## Complete Table Inventory

| Table | Prefix | Module | Primary Key | Key Constraints |
|-------|--------|--------|-------------|-----------------|
| `mst_warehouse` | `mst_` | Master | `id` (BIGINT AI) | UNIQUE on `code` |
| `mst_zone` | `mst_` | Master | `id` (BIGINT AI) | UNIQUE on `(warehouse_id, code)`, FK to `mst_warehouse` |
| `mst_location` | `mst_` | Master | `id` (BIGINT AI) | UNIQUE on `(warehouse_id, barcode)`, FK to `mst_warehouse`, `mst_zone` |
| `mst_item` | `mst_` | Master | `id` (BIGINT AI) | UNIQUE on `sku` |
| `mst_supplier` | `mst_` | Master | `id` (BIGINT AI) | UNIQUE on `code` |
| `mst_carrier` | `mst_` | Master | `id` (BIGINT AI) | UNIQUE on `code` |
| `inv_stock` | `inv_` | Inventory | `id` (BIGINT AI) | FK to `mst_warehouse`, `mst_location`, `mst_item`, `cnt_container` |
| `inv_stock_movement` | `inv_` | Inventory | `id` (BIGINT AI) | FK to `mst_warehouse`, `mst_item` |
| `cnt_container` | `cnt_` | Container | `id` (BIGINT AI) | UNIQUE on `container_code`, FK to `mst_warehouse`, `mst_location` |
| `cnt_container_movement` | `cnt_` | Container | `id` (BIGINT AI) | FK to `cnt_container`, `mst_warehouse` |
| `ibd_inbound_order` | `ibd_` | Inbound | `id` (BIGINT AI) | UNIQUE on `order_number`, FK to `mst_warehouse`, `mst_supplier` |
| `ibd_inbound_order_line` | `ibd_` | Inbound | `id` (BIGINT AI) | FK to `ibd_inbound_order`, `mst_item` |
| `ibd_receive_record` | `ibd_` | Inbound | `id` (BIGINT AI) | FK to `ibd_inbound_order_line`, `mst_warehouse`, `mst_item`, `cnt_container`, `mst_location` |
| `ptw_putaway_task` | `ptw_` | Putaway | `id` (BIGINT AI) | FK to `cnt_container`, `mst_warehouse`, `mst_location` (source + target) |
| `obd_outbound_order` | `obd_` | Outbound | `id` (BIGINT AI) | UNIQUE on `order_number`, FK to `mst_warehouse` |
| `obd_outbound_order_line` | `obd_` | Outbound | `id` (BIGINT AI) | FK to `obd_outbound_order`, `mst_item` |
| `obd_wave` | `obd_` | Outbound | `id` (BIGINT AI) | UNIQUE on `wave_number`, FK to `mst_warehouse` |
| `obd_wave_order` | `obd_` | Outbound | `(wave_id, order_id)` | Composite PK, FK to `obd_wave`, `obd_outbound_order` |
| `obd_pick_task` | `obd_` | Outbound | `id` (BIGINT AI) | UNIQUE on `task_code`, FK to `obd_wave`, `obd_outbound_order`, `obd_outbound_order_line`, `mst_warehouse`, `mst_item`, `mst_location` |
| `obd_shipment` | `obd_` | Outbound | `id` (BIGINT AI) | UNIQUE on `shipment_number`, FK to `obd_outbound_order`, `mst_warehouse`, `mst_carrier` |
| `obd_shipment_line` | `obd_` | Outbound | `id` (BIGINT AI) | FK to `obd_shipment`, `obd_outbound_order_line`, `mst_item` |
| `stn_work_station` | `stn_` | Station | `id` (BIGINT AI) | UNIQUE on `station_code`, FK to `mst_warehouse`, `mst_zone` |
| `stn_operator_session` | `stn_` | Station | `id` (BIGINT AI) | FK to `stn_work_station` |
| `stn_operation_task` | `stn_` | Station | `id` (BIGINT AI) | UNIQUE on `task_code`, FK to `mst_warehouse`, `stn_work_station` |

## Entity Relationship Diagram

```mermaid
erDiagram
    mst_warehouse ||--o{ mst_zone : contains
    mst_warehouse ||--o{ mst_location : contains
    mst_zone ||--o{ mst_location : contains
    mst_warehouse ||--o{ inv_stock : holds
    mst_location ||--o{ inv_stock : stores
    mst_item ||--o{ inv_stock : tracked_as
    cnt_container ||--o{ inv_stock : contains
    mst_warehouse ||--o{ inv_stock_movement : records
    mst_item ||--o{ inv_stock_movement : tracks

    mst_warehouse ||--o{ cnt_container : manages
    mst_location ||--o{ cnt_container : holds
    cnt_container ||--o{ cnt_container_movement : tracks

    mst_warehouse ||--o{ ibd_inbound_order : receives
    mst_supplier ||--o{ ibd_inbound_order : supplies
    ibd_inbound_order ||--o{ ibd_inbound_order_line : contains
    mst_item ||--o{ ibd_inbound_order_line : references
    ibd_inbound_order_line ||--o{ ibd_receive_record : generates

    cnt_container ||--o{ ptw_putaway_task : moved_by
    mst_warehouse ||--o{ ptw_putaway_task : within

    mst_warehouse ||--o{ obd_outbound_order : fulfills
    obd_outbound_order ||--o{ obd_outbound_order_line : contains
    mst_item ||--o{ obd_outbound_order_line : references
    mst_warehouse ||--o{ obd_wave : organizes
    obd_wave ||--o{ obd_wave_order : groups
    obd_outbound_order ||--o{ obd_wave_order : included_in
    obd_wave ||--o{ obd_pick_task : generates
    obd_outbound_order ||--o{ obd_pick_task : fulfills
    obd_outbound_order_line ||--o{ obd_pick_task : picks
    mst_item ||--o{ obd_pick_task : references
    mst_location ||--o{ obd_pick_task : source
    obd_outbound_order ||--o{ obd_shipment : ships
    mst_carrier ||--o{ obd_shipment : delivers
    obd_shipment ||--o{ obd_shipment_line : contains

    mst_warehouse ||--o{ stn_work_station : operates
    mst_zone ||--o{ stn_work_station : located_in
    stn_work_station ||--o{ stn_operator_session : logs
    mst_warehouse ||--o{ stn_operation_task : manages
    stn_work_station ||--o{ stn_operation_task : assigned_to
```

## Common Column Patterns

All tables follow consistent patterns from `BaseEntity`:

| Column | Type | Description |
|--------|------|-------------|
| `id` | `BIGINT AUTO_INCREMENT` | Primary key |
| `version` | `INT` / `BIGINT` | Optimistic locking version |
| `deleted` | `BOOLEAN DEFAULT FALSE` | Soft delete flag |
| `deleted_at` | `TIMESTAMP(6) NULL` | Soft delete timestamp |
| `created_at` | `TIMESTAMP(6)` | Record creation time |
| `updated_at` | `TIMESTAMP(6)` | Last update time (auto-updated) |
| `created_by` | `VARCHAR(100)` | Audit: creator |
| `updated_by` | `VARCHAR(100)` | Audit: last modifier |

All tables use InnoDB engine with `utf8mb4_unicode_ci` collation.

