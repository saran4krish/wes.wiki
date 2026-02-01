# Algorithm Engine

The Algorithm Engine module provides warehouse optimization algorithms for pick path routing, putaway location suggestion, wave grouping, task assignment, and distance calculation. All algorithms reside in the `com.wes.algorithm` package and are exposed through a unified REST controller.

## Package Structure

```
com.wes.algorithm
  controller/
    AlgorithmController.java        -- Unified REST API for all algorithms
  service/
    PickPathOptimizer.java          -- Pick route optimization (3 strategies)
    LocationDistanceCalculator.java -- Distance calculations (Manhattan, Euclidean)
    PutawayLocationSuggester.java   -- Scored putaway location recommendations
    WaveGroupingService.java        -- Order-to-wave grouping suggestions
    TaskAssignmentOptimizer.java    -- Workload-balanced operator assignment
  dto/
    PickRouteRequest.java           -- Input for pick path optimization
    PickRouteResponse.java          -- Ordered task IDs + total distance
    LocationCoordinate.java         -- Location coordinate DTO
    PutawaySuggestionRequest.java   -- Input for putaway suggestion
    PutawaySuggestionResponse.java  -- Ranked location suggestions
    WaveGroupRequest.java           -- Input for wave grouping
    WaveGroupResponse.java          -- Suggested wave groups
  entity/enums/
    PathStrategy.java               -- NEAREST_NEIGHBOR, S_SHAPE, PICK_SEQUENCE
    AllocationStrategy.java         -- FEFO, FIFO, LIFO, NEAREST
```

## PickPathOptimizer

`PickPathOptimizer` reorders a list of `PickTask` entities to minimize travel distance. It supports three strategies defined by the `PathStrategy` enum.

### PathStrategy Enum

```java
public enum PathStrategy {
    NEAREST_NEIGHBOR, S_SHAPE, PICK_SEQUENCE
}
```

### Strategy Details

| Strategy | Algorithm | Best For |
|----------|-----------|----------|
| `PICK_SEQUENCE` | Sort by `location.pickSequence` ASC (nulls last) | Pre-configured sequential pick paths |
| `S_SHAPE` | Group by aisle (TreeMap), sort bays ascending; reverse bay order on odd-indexed aisles to create serpentine traversal | Wide warehouses with many aisles |
| `NEAREST_NEIGHBOR` | Greedy: start at first task, always visit closest unvisited task next | General-purpose when no layout metadata exists |

### Strategy Comparison Diagram

```mermaid
flowchart LR
    subgraph PICK_SEQUENCE
        PS1[Sort tasks by<br/>pickSequence ASC]
        PS2[Nulls go last]
        PS1 --> PS2
    end

    subgraph S_SHAPE
        SS1[Group by aisle<br/>TreeMap ordering]
        SS2[Sort bays ASC<br/>within each aisle]
        SS3[Reverse bay order<br/>on odd-indexed aisles]
        SS1 --> SS2 --> SS3
    end

    subgraph NEAREST_NEIGHBOR
        NN1[Start at first task]
        NN2[Find closest<br/>unvisited task]
        NN3[Move to closest<br/>and repeat]
        NN1 --> NN2 --> NN3
        NN3 -->|remaining > 0| NN2
    end
```

### Key Methods

```java
public class PickPathOptimizer {

    // Load tasks by ID and delegate to optimize()
    @Transactional(readOnly = true)
    public PickRouteResponse optimizeByIds(List<Long> taskIds, PathStrategy strategy);

    // Core optimization: reorder tasks using the given strategy, compute total distance
    public PickRouteResponse optimize(List<PickTask> tasks, PathStrategy strategy);

    // Sum pairwise distances for an ordered task list
    public double computeTotalDistance(List<PickTask> orderedTasks);
}
```

- If `strategy` is `null`, defaults to `NEAREST_NEIGHBOR`.
- Returns `PickRouteResponse` containing `orderedTaskIds`, `totalDistance`, and the effective `strategy`.
- Empty or null input returns an empty response with distance `0.0`.

### Request / Response DTOs

**PickRouteRequest**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `warehouseId` | `Long` | `@NotNull` | Target warehouse |
| `pickTaskIds` | `List<Long>` | `@NotEmpty` | Pick task IDs to optimize |
| `strategy` | `PathStrategy` | Optional | Defaults to `NEAREST_NEIGHBOR` if null |

**PickRouteResponse**

| Field | Type | Description |
|-------|------|-------------|
| `orderedTaskIds` | `List<Long>` | Task IDs in optimized traversal order |
| `totalDistance` | `double` | Total travel distance for the route |
| `strategy` | `PathStrategy` | The strategy that was applied |

## LocationDistanceCalculator

Computes distance between two `Location` entities. Used internally by `PickPathOptimizer` and exposed directly via the API for ad-hoc queries.

### Distance Methods

| Method | Formula | Use Case |
|--------|---------|----------|
| `calculateManhattan(from, to)` | &#124;x2-x1&#124; + &#124;y2-y1&#124; | Default. Models aisle-based travel where diagonal movement is not possible |
| `calculateEuclidean(from, to)` | sqrt((x2-x1)^2 + (y2-y1)^2) | Straight-line distance estimation |
| `calculate(from, to)` | Delegates to `calculateManhattan` | Standard entry point |

### Fallback Logic

If either location lacks `xCoord`/`yCoord` coordinates, the calculator falls back to `pickSequence` difference:

```java
private double fallbackDistance(Location from, Location to) {
    if (from.getPickSequence() != null && to.getPickSequence() != null) {
        return Math.abs(from.getPickSequence() - to.getPickSequence());
    }
    return Double.MAX_VALUE;
}
```

Returning `Double.MAX_VALUE` ensures locations without coordinates or pick sequences are deprioritized in nearest-neighbor routing.

### Distance Calculation Flowchart

```mermaid
flowchart TD
    A[calculate from, to] --> B{Both have<br/>x,y coords?}
    B -->|Yes| C[Manhattan distance<br/>dx + dy]
    B -->|No| D{Both have<br/>pickSequence?}
    D -->|Yes| E[Absolute difference<br/>of pickSequence]
    D -->|No| F[Return MAX_VALUE]
```

## PutawayLocationSuggester

Recommends optimal putaway locations by scoring candidate locations on three dimensions. Returns up to 5 suggestions ranked by total score.

### Candidate Selection

Queries all active locations in the warehouse with type `STORAGE_BIN` or `PICK_FACE`:

```java
locationRepository.findByWarehouseIdAndActiveAndLocationTypeIn(
    warehouseId, true,
    List.of(LocationType.STORAGE_BIN, LocationType.PICK_FACE));
```

### Scoring System (100-point scale)

| Factor | Max Points | Logic |
|--------|-----------|-------|
| **Zone Affinity** | 40 | `STORAGE` zone = 40, `PICKING` zone = 30, other = 10 |
| **Proximity** | 30 | `30 * (1 - pickSequence / maxPickSequence)` -- lower sequence = higher score |
| **Capacity** | 30 | `30 * (remainingWeight / maxWeight)` -- more remaining capacity = higher score. No weight limit = 15 (neutral). Full location = 0 |

### Scoring Flowchart

```mermaid
flowchart TD
    A[Get candidate locations<br/>STORAGE_BIN + PICK_FACE] --> B[For each candidate]
    B --> C[Zone Affinity Score<br/>STORAGE=40, PICKING=30, other=10]
    B --> D[Proximity Score<br/>30 x 1 - seq/maxSeq]
    B --> E[Capacity Score<br/>30 x remaining/maxWeight]
    C --> F[Total = zone + proximity + capacity]
    D --> F
    E --> F
    F --> G[Sort by total DESC]
    G --> H[Return top 5]
```

### Request / Response DTOs

**PutawaySuggestionRequest**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `warehouseId` | `Long` | `@NotNull` | Target warehouse |
| `itemId` | `Long` | `@NotNull` | Item to putaway |
| `quantity` | `BigDecimal` | `@NotNull @Positive` | Quantity to store |
| `sourceZoneId` | `Long` | Optional | Hint for source zone |

**PutawaySuggestionResponse**

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | `List<SuggestedLocation>` | Ranked location suggestions (max 5) |

**SuggestedLocation**

| Field | Type | Description |
|-------|------|-------------|
| `locationId` | `Long` | Location primary key |
| `barcode` | `String` | Location barcode |
| `zoneName` | `String` | Parent zone name |
| `score` | `double` | Composite score (0-100) |
| `reason` | `String` | Score breakdown (e.g., "zone=40, proximity=25, capacity=20") |

## WaveGroupingService

Groups `CREATED` outbound orders into suggested waves based on a configurable grouping strategy. Supports chunking large groups into multiple waves.

### Grouping Strategies

| Strategy | Group Key | Description |
|----------|-----------|-------------|
| `BY_CUSTOMER` | `customerCode` | Default. Groups orders by customer code |
| `BY_SHIP_DATE` | `requiredShipDate` (as string) | Groups by required ship date. Orders with no date grouped under `"NO_DATE"` |
| `BY_ZONE` | `customerCode` (proxy) | Currently uses customer code as a proxy for zone grouping |

### Chunking Logic

Each group is split into chunks of `maxOrdersPerWave` (default: 20). For example, if customer "ACME" has 45 orders and `maxOrdersPerWave` is 20, three waves are created (20, 20, 5).

### Request / Response DTOs

**WaveGroupRequest**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `warehouseId` | `Long` | `@NotNull` | Target warehouse |
| `maxOrdersPerWave` | `Integer` | Optional | Max orders per wave (default: 20) |
| `groupBy` | `String` | Optional | `BY_CUSTOMER`, `BY_SHIP_DATE`, `BY_ZONE` (default: `BY_CUSTOMER`) |

**WaveGroupResponse**

| Field | Type | Description |
|-------|------|-------------|
| `waves` | `List<SuggestedWave>` | Suggested wave groups |

**SuggestedWave**

| Field | Type | Description |
|-------|------|-------------|
| `orderIds` | `List<Long>` | Order IDs in this wave |
| `orderCount` | `int` | Number of orders |
| `groupKey` | `String` | The grouping key value (e.g., customer code or ship date) |
| `reason` | `String` | Human-readable reason (e.g., "Grouped by customer: ACME") |

## TaskAssignmentOptimizer

Recommends pick task-to-operator assignments for a warehouse by balancing proximity and workload. Returns a `Map<Long, String>` of `pickTaskId -> operatorId`.

### Assignment Algorithm

1. **Load candidates**: Fetch up to 100 `PENDING` pick tasks and up to 100 `ACTIVE` work stations with logged-in operators.
2. **Compute current workload**: For each operator, count tasks in `ASSIGNED` or `IN_PROGRESS` status.
3. **Score each (task, operator) pair** on two factors:

| Factor | Weight | Logic |
|--------|--------|-------|
| **Proximity** | 50% | Same zone type between station and task source location = 50 points; different zone type = 25 points |
| **Workload** | 50% | `50 * (1 - currentLoad / (maxWorkload + 1))` -- fewer assigned tasks = higher score |

4. **Assign**: Each task goes to the operator with the highest combined score.
5. **Incremental update**: After each assignment, the in-memory workload counter is incremented so subsequent assignments account for newly assigned work.

### Assignment Flow Diagram

```mermaid
flowchart TD
    A[Load PENDING pick tasks<br/>max 100] --> B{Any tasks?}
    B -->|No| Z[Return empty map]
    B -->|Yes| C[Load ACTIVE stations<br/>with operators]
    C --> D{Any operators?}
    D -->|No| Z
    D -->|Yes| E[Count current workload<br/>per operator]
    E --> F[For each pending task]
    F --> G[Score each operator:<br/>proximity 50% + workload 50%]
    G --> H[Assign to highest-scoring<br/>operator]
    H --> I[Update in-memory<br/>workload counter]
    I --> F
    F -->|All assigned| J[Return assignment map]
```

## AllocationStrategy Enum

Defines stock allocation strategies used during outbound order allocation:

```java
public enum AllocationStrategy {
    FEFO,    // First Expired, First Out
    FIFO,    // First In, First Out
    LIFO,    // Last In, First Out
    NEAREST  // Nearest location to pick point
}
```

## REST API Endpoints

All algorithm endpoints are exposed under `/api/v1/algorithms` via `AlgorithmController`.

| Method | Path | Description | Request Body |
|--------|------|-------------|--------------|
| `POST` | `/api/v1/algorithms/pick-path` | Compute optimal pick route for given tasks | `PickRouteRequest` |
| `POST` | `/api/v1/algorithms/putaway-suggestion` | Get ranked putaway location suggestions | `PutawaySuggestionRequest` |
| `POST` | `/api/v1/algorithms/wave-grouping` | Get suggested wave groups for CREATED orders | `WaveGroupRequest` |
| `POST` | `/api/v1/algorithms/task-assignment` | Get recommended task-to-operator assignments | Query param: `warehouseId` |
| `GET` | `/api/v1/algorithms/distance` | Calculate distance between two locations | Query params: `fromId`, `toId` |

### Example: Pick Path Optimization

```java
// Request
POST /api/v1/algorithms/pick-path
{
    "warehouseId": 1,
    "pickTaskIds": [101, 102, 103, 104],
    "strategy": "S_SHAPE"
}

// Response
{
    "orderedTaskIds": [101, 103, 104, 102],
    "totalDistance": 42.5,
    "strategy": "S_SHAPE"
}
```

### Example: Putaway Suggestion

```java
// Request
POST /api/v1/algorithms/putaway-suggestion
{
    "warehouseId": 1,
    "itemId": 5,
    "quantity": 100,
    "sourceZoneId": 2
}

// Response
{
    "suggestions": [
        {
            "locationId": 10,
            "barcode": "A-01-01-A",
            "zoneName": "Storage Zone A",
            "score": 85.0,
            "reason": "zone=40, proximity=25, capacity=20"
        },
        ...
    ]
}
```

### Example: Wave Grouping

```java
// Request
POST /api/v1/algorithms/wave-grouping
{
    "warehouseId": 1,
    "maxOrdersPerWave": 15,
    "groupBy": "BY_CUSTOMER"
}

// Response
{
    "waves": [
        {
            "orderIds": [1, 5, 9],
            "orderCount": 3,
            "groupKey": "ACME",
            "reason": "Grouped by customer: ACME"
        },
        {
            "orderIds": [2, 7],
            "orderCount": 2,
            "groupKey": "GLOBEX",
            "reason": "Grouped by customer: GLOBEX"
        }
    ]
}
```

