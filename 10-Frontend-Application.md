# Frontend Application

The WES frontend is a single-page application built with React 19 and TypeScript, providing a comprehensive warehouse operations dashboard and management interface.

## Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| React | ^19.2.0 | UI framework |
| TypeScript | ~5.9.3 | Type-safe development |
| Vite | ^7.2.4 | Build tool and dev server |
| Tailwind CSS | ^4.1.18 | Utility-first CSS framework |
| shadcn/ui (Radix UI) | Various | Accessible component primitives (Dialog, Select, Tabs, Tooltip, etc.) |
| TanStack Query | ^5.90.20 | Server state management and data fetching |
| TanStack Table | ^8.21.3 | Headless table with sorting, pagination |
| Axios | ^1.13.4 | HTTP client |
| React Router | ^7.13.0 | Client-side routing |
| Recharts | ^3.7.0 | Charting library (PieChart, BarChart) |
| Sonner | ^2.0.7 | Toast notifications |
| Lucide React | ^0.563.0 | Icon library |

## Project Structure

```
wes-ui/src/
  main.tsx                          -- App entry point (React.StrictMode + root render)
  App.tsx                           -- Router + QueryClientProvider + Toaster setup
  index.css                         -- Global CSS (Tailwind imports)
  lib/
    utils.ts                        -- Utility functions (cn for className merging)
  api/
    client.ts                       -- Axios instance with base URL + error interceptor
    warehouses.ts                   -- Warehouse API functions
    items.ts                        -- Item API functions
    inventory.ts                    -- Inventory/stock API functions
    containers.ts                   -- Container API functions
    inbound-orders.ts               -- Inbound order API functions
    putaway-tasks.ts                -- Putaway task API functions
    outbound-orders.ts              -- Outbound order API functions
    waves.ts                        -- Wave API functions
    pick-tasks.ts                   -- Pick task API functions
    shipments.ts                    -- Shipment API functions
    stations.ts                     -- Work station API functions
    operation-tasks.ts              -- Operation task API functions
    algorithms.ts                   -- Algorithm API functions
  types/
    common.ts                       -- Page, PageParams, and shared types
    warehouse.ts                    -- Warehouse DTOs
    item.ts                         -- Item DTOs
    inventory.ts                    -- Stock DTOs
    container.ts                    -- Container DTOs
    inbound.ts                      -- Inbound order DTOs
    putaway.ts                      -- Putaway task DTOs
    outbound.ts                     -- Outbound order, wave, pick task, shipment DTOs
    station.ts                      -- Work station, operator session DTOs
    algorithm.ts                    -- Algorithm request/response DTOs
  components/
    ui/                             -- shadcn/ui base components
      button.tsx                    badge.tsx                 card.tsx
      input.tsx                     label.tsx                 table.tsx
      select.tsx                    dialog.tsx                separator.tsx
      scroll-area.tsx               skeleton.tsx              tooltip.tsx
      dropdown-menu.tsx             tabs.tsx                  textarea.tsx
      sheet.tsx
    layout/
      AppLayout.tsx                 -- Sidebar + content outlet
      Sidebar.tsx                   -- Navigation sidebar with grouped nav items
      PageHeader.tsx                -- Page title, description, and action buttons
    shared/
      DataTable.tsx                 -- Generic paginated + sortable table
      FilterBar.tsx                 -- Configurable filter bar (select, text)
      StatusBadge.tsx               -- Color-coded status badges
      DetailField.tsx               -- Label/value pair for detail pages
      DetailSection.tsx             -- Card with grid of DetailFields
      FormModal.tsx                 -- Dialog form with submit/cancel
      ConfirmDialog.tsx             -- Destructive action confirmation dialog
      LoadingSpinner.tsx            -- Centered loading spinner
      EmptyState.tsx                -- Empty results placeholder
      ErrorAlert.tsx                -- Error message display
      StatusTimeline.tsx            -- Step-by-step status progression
      EntityLink.tsx                -- Styled router link to entity detail
  hooks/
    useDashboardData.ts             -- Dashboard KPI aggregation hook
  pages/
    DashboardPage.tsx               -- Main dashboard with KPIs + charts
    master/
      WarehousesPage.tsx            WarehouseDetailPage.tsx
      ItemsPage.tsx                 ItemDetailPage.tsx
      ZonesLocationsPage.tsx        LocationDetailPage.tsx
      CarriersPage.tsx              CarrierDetailPage.tsx
    inbound/
      InboundOrdersPage.tsx         InboundOrderDetailPage.tsx
    putaway/
      PutawayTasksPage.tsx          PutawayTaskDetailPage.tsx
    outbound/
      OutboundOrdersPage.tsx        OutboundOrderDetailPage.tsx
      WavesPage.tsx                 WaveDetailPage.tsx
      PickTasksPage.tsx             PickTaskDetailPage.tsx
      ShipmentsPage.tsx             ShipmentDetailPage.tsx
    inventory/
      StockOverviewPage.tsx
      ContainersPage.tsx            ContainerDetailPage.tsx
    operations/
      WorkStationsPage.tsx          WorkStationDetailPage.tsx
      OperationTasksPage.tsx        OperationTaskDetailPage.tsx
    algorithms/
      PickPathPage.tsx              PutawaySuggestionPage.tsx
      WaveGroupingPage.tsx
```

## API Client Pattern

The API client is configured in `api/client.ts` using Axios:

```typescript
const client = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || '/api/v1',
  headers: { 'Content-Type': 'application/json' },
});
```

A response interceptor handles errors globally:
- **422 (Validation Error)**: Displays a toast with the error message via Sonner.
- **5xx (Server Error)**: Displays a toast with the server error message.
- All errors are re-thrown so individual callers can handle them if needed.

Each domain module has its own API file following a consistent pattern:

```typescript
// Example: api/warehouses.ts
export const warehouseApi = {
  list: (params?: WarehouseListParams) =>
    client.get<Page<WarehouseDto>>('/warehouses', { params }).then((r) => r.data),

  getById: (id: number) =>
    client.get<WarehouseDto>(`/warehouses/${id}`).then((r) => r.data),

  create: (data: CreateWarehouseRequest) =>
    client.post<WarehouseDto>('/warehouses', data).then((r) => r.data),

  update: (id: number, data: UpdateWarehouseRequest) =>
    client.put<WarehouseDto>(`/warehouses/${id}`, data).then((r) => r.data),

  delete: (id: number) =>
    client.delete<void>(`/warehouses/${id}`).then((r) => r.data),
};
```

TanStack Query is used for server state management with a default stale time of 30 seconds:

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: { staleTime: 30_000, retry: 1 },
  },
});
```

## Shared Components

### DataTable

Generic, paginated, sortable table built on TanStack Table. Accepts column definitions, data, and pagination callbacks. Features:
- Server-side pagination with first/prev/next/last navigation
- Client-side column sorting via `getSortedRowModel`
- Configurable page sizes (10, 20, 50)
- Loading skeleton state
- Row click handler for navigation to detail pages

### FilterBar

Configurable filter bar supporting `select` and `text` filter types. Each filter is defined by a `FilterConfig` object:

```typescript
interface FilterConfig {
  key: string;
  label: string;
  type: 'select' | 'text';
  options?: { label: string; value: string }[];
  placeholder?: string;
}
```

Includes a "Clear" button that appears when any filter is active.

### StatusBadge

Maps status strings to color-coded Badge variants:
- **Success (green)**: `COMPLETED`, `SHIPPED`, `AVAILABLE`, `ACTIVE`, `ENDED`, `RECEIVED`
- **Warning (amber)**: `IN_PROGRESS`, `PACKING`, `ASSIGNED`, `PAUSED`, `ALLOCATED`, `RECEIVING`, `PARTIAL`, `QUEUED`, `WAVE_ASSIGNED`, `SHORT_PICKED`, `OCCUPIED`, `IN_TRANSIT`
- **Destructive (red)**: `CANCELLED`, `DISABLED`, `OUT_OF_SERVICE`, `DAMAGED`, `QUARANTINE`
- **Default (dark)**: `CREATED`, `PENDING`, `PACKED`
- **Secondary (gray)**: `OFFLINE`, `EMPTY`, `RELEASED`, `IDLE`, `LOCKED`

### FormModal

Reusable dialog form with `title`, `description`, `children` (form fields), `onSubmit`, loading state with spinner, and configurable submit label.

### ConfirmDialog

Destructive action confirmation dialog with customizable `variant` (`default` or `destructive`), confirmation label, and loading state.

### StatusTimeline

Visual step progression indicator. Highlights completed steps in green, current step in primary color, and cancelled state in red. Steps are connected by colored lines.

### Other Shared Components

| Component | Description |
|-----------|-------------|
| `DetailField` | Label/value pair (`<dt>`/`<dd>`) for entity detail pages |
| `DetailSection` | Card wrapper with title and 2-column grid of DetailFields |
| `LoadingSpinner` | Centered animated spinner using Lucide `Loader2` icon |
| `EmptyState` | Empty results placeholder with `Inbox` icon and message |
| `ErrorAlert` | Red error banner with `AlertCircle` icon |
| `EntityLink` | Styled React Router `<Link>` for navigating to entity detail pages |

## Layout Components

### AppLayout

Top-level layout wrapping all routes. Uses a flex container with a fixed-width `Sidebar` and a scrollable `<main>` content area rendered via React Router's `<Outlet />`.

### Sidebar

Fixed 264px-wide navigation sidebar organized into seven groups:

| Group | Items |
|-------|-------|
| (ungrouped) | Dashboard |
| MASTER DATA | Warehouses, Items, Zones & Locations, Carriers |
| INBOUND | Inbound Orders, Putaway Tasks |
| OUTBOUND | Outbound Orders, Waves, Pick Tasks, Shipments |
| INVENTORY | Stock Overview, Containers |
| OPERATIONS | Work Stations, Operation Tasks |
| ALGORITHMS | Pick Path, Putaway Suggestions, Wave Grouping |

Each item uses a Lucide icon and `NavLink` with active state highlighting.

### PageHeader

Displays page title (`<h1>`), optional description, and optional action buttons (e.g., "Create" button).

## Page Catalog

### Dashboard

The `DashboardPage` displays a comprehensive warehouse operations overview:

**Row 1 -- KPI Cards** (4 cards in a responsive grid):
- Pending Orders (CREATED status count)
- Active Pick Tasks (ASSIGNED + IN_PROGRESS count)
- Active Stations (from station API query)
- Low Stock Alerts (placeholder, TODO)

**Row 2 -- Charts** (2-column grid):
- Order Status Distribution -- Recharts `PieChart` (donut) with per-status colors
- Pick Task Status -- Recharts `BarChart` with per-status colors

**Row 3 -- Recent Orders Table**: Last 5 outbound orders with order number (linked), customer, status badge, ship date, and created date.

The `useDashboardData` hook aggregates data from multiple API calls using TanStack Query.

### Master Data Pages

| Page | Route | Description |
|------|-------|-------------|
| `WarehousesPage` | `/warehouses` | Paginated warehouse list with CRUD |
| `WarehouseDetailPage` | `/warehouses/:id` | Warehouse details, zones, and locations |
| `ItemsPage` | `/items` | Paginated item list with filters |
| `ItemDetailPage` | `/items/:id` | Item details and attributes |
| `ZonesLocationsPage` | `/locations` | Zone/location tree with filters |
| `LocationDetailPage` | `/locations/:id` | Location details and stock |
| `CarriersPage` | `/carriers` | Carrier list |
| `CarrierDetailPage` | `/carriers/:id` | Carrier details |

### Inbound Pages

| Page | Route | Description |
|------|-------|-------------|
| `InboundOrdersPage` | `/inbound-orders` | Inbound order list with status filter |
| `InboundOrderDetailPage` | `/inbound-orders/:id` | Order details, lines, receive actions |
| `PutawayTasksPage` | `/putaway-tasks` | Putaway task list with status filter |
| `PutawayTaskDetailPage` | `/putaway-tasks/:id` | Task details, assign, start, complete |

### Outbound Pages

| Page | Route | Description |
|------|-------|-------------|
| `OutboundOrdersPage` | `/outbound/orders` | Outbound order list with status/customer filters |
| `OutboundOrderDetailPage` | `/outbound/orders/:id` | Order details, lines, allocate/wave actions |
| `WavesPage` | `/outbound/waves` | Wave list with status filter |
| `WaveDetailPage` | `/outbound/waves/:id` | Wave details, orders, pick tasks |
| `PickTasksPage` | `/outbound/pick-tasks` | Pick task list with status/assignee filters |
| `PickTaskDetailPage` | `/outbound/pick-tasks/:id` | Task details, assign, start, complete, short-pick |
| `ShipmentsPage` | `/outbound/shipments` | Shipment list with status filter |
| `ShipmentDetailPage` | `/outbound/shipments/:id` | Shipment details, lines, pack, ship |

### Inventory Pages

| Page | Route | Description |
|------|-------|-------------|
| `StockOverviewPage` | `/stock` | Stock levels with warehouse/item/status filters |
| `ContainersPage` | `/containers` | Container list with status/type filters |
| `ContainerDetailPage` | `/containers/:id` | Container details, contents, movements |

### Operations Pages

| Page | Route | Description |
|------|-------|-------------|
| `WorkStationsPage` | `/stations` | Work station list with status filter |
| `WorkStationDetailPage` | `/stations/:id` | Station details, operator login/logout |
| `OperationTasksPage` | `/operation-tasks` | Operation task list with status/type filters |
| `OperationTaskDetailPage` | `/operation-tasks/:id` | Task details, assign, start, complete |

### Algorithm Pages

| Page | Route | Description |
|------|-------|-------------|
| `PickPathPage` | `/algorithms/pick-path` | Interactive pick path optimizer with strategy selection |
| `PutawaySuggestionPage` | `/algorithms/putaway` | Putaway suggestion form with scored results |
| `WaveGroupingPage` | `/algorithms/wave-grouping` | Wave grouping configurator with suggested groups |

## Routing Structure

All routes are defined in `App.tsx` and wrapped in `AppLayout` (which provides the sidebar):

```mermaid
flowchart TD
    Root["BrowserRouter"]
    Root --> Layout["AppLayout<br/>(Sidebar + Outlet)"]
    Layout --> Dash["/ -> DashboardPage"]

    Layout --> MD["Master Data"]
    MD --> W1["/warehouses"]
    MD --> W2["/warehouses/:id"]
    MD --> I1["/items"]
    MD --> I2["/items/:id"]
    MD --> L1["/locations"]
    MD --> L2["/locations/:id"]
    MD --> C1["/carriers"]
    MD --> C2["/carriers/:id"]

    Layout --> IB["Inbound"]
    IB --> IB1["/inbound-orders"]
    IB --> IB2["/inbound-orders/:id"]
    IB --> PT1["/putaway-tasks"]
    IB --> PT2["/putaway-tasks/:id"]

    Layout --> OB["Outbound"]
    OB --> OB1["/outbound/orders"]
    OB --> OB2["/outbound/orders/:id"]
    OB --> WV1["/outbound/waves"]
    OB --> WV2["/outbound/waves/:id"]
    OB --> PK1["/outbound/pick-tasks"]
    OB --> PK2["/outbound/pick-tasks/:id"]
    OB --> SH1["/outbound/shipments"]
    OB --> SH2["/outbound/shipments/:id"]

    Layout --> INV["Inventory"]
    INV --> SK["/stock"]
    INV --> CN1["/containers"]
    INV --> CN2["/containers/:id"]

    Layout --> OPS["Operations"]
    OPS --> ST1["/stations"]
    OPS --> ST2["/stations/:id"]
    OPS --> OT1["/operation-tasks"]
    OPS --> OT2["/operation-tasks/:id"]

    Layout --> ALG["Algorithms"]
    ALG --> PP["/algorithms/pick-path"]
    ALG --> PW["/algorithms/putaway"]
    ALG --> WG["/algorithms/wave-grouping"]
```

