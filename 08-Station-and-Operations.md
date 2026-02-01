# Station & Operations

The Station module manages operator work stations, operator sessions, and general-purpose operation tasks. It provides real-time WebSocket communication to push live updates to operator workstation screens, enabling responsive, event-driven warehouse operations.

**Package:** `com.wes.station`

## WorkStation

Represents a physical or logical work station in the warehouse where operators perform tasks such as picking, packing, labeling, or quality control.

**Entity:** `com.wes.station.entity.WorkStation`
**Table:** `stn_work_station`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `stationCode` | `String` | `station_code` VARCHAR(50) | NOT NULL, UNIQUE | Unique station identifier |
| `name` | `String` | `name` VARCHAR(100) | Nullable | Human-readable station name |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Parent warehouse |
| `zone` | `Zone` (FK) | `zone_id` BIGINT | Nullable, FK -> `mst_zone` | Zone where the station is located |
| `status` | `WorkStationStatus` | `status` VARCHAR(20) | NOT NULL, Default `OFFLINE` | Current station status |
| `stationType` | `WorkStationType` | `station_type` VARCHAR(20) | NOT NULL | Functional classification of the station |
| `currentOperatorId` | `String` | `current_operator_id` VARCHAR(100) | Nullable | Currently logged-in operator ID |
| `currentOperatorName` | `String` | `current_operator_name` VARCHAR(200) | Nullable | Currently logged-in operator display name |

*Plus all inherited `BaseEntity` fields.*

**WorkStationStatus Enum:**

```java
public enum WorkStationStatus {
    OFFLINE,   // Station is powered off or not available
    IDLE,      // Station is active but no operator is logged in
    ACTIVE,    // Station is active with a logged-in operator
    PAUSED     // Station is temporarily paused (operator on break)
}
```

**WorkStationType Enum:**

```java
public enum WorkStationType {
    RECEIVING,    // Inbound goods receiving station
    PUTAWAY,      // Putaway task execution station
    PICKING,      // Order picking station
    PACKING,      // Shipment packing station
    SHIPPING,     // Shipping/dispatch station
    QC,           // Quality control inspection station
    GENERAL       // General-purpose station
}
```

> **Note:** The actual source code uses `RECEIVING`, `PUTAWAY`, `PICKING`, `PACKING`, `SHIPPING`, `QC`, `GENERAL` -- which differs from the spec's `PICKING`, `PACKING`, `LABELING`, `SORTING`, `VERIFICATION`, `INSPECTION` values. The codebase has broader coverage of warehouse operation types.

### WorkStation State Machine

```mermaid
stateDiagram-v2
    [*] --> OFFLINE : Station created
    OFFLINE --> IDLE : activate()
    IDLE --> ACTIVE : login(operatorId, operatorName)
    ACTIVE --> PAUSED : pause()
    PAUSED --> ACTIVE : resume()
    ACTIVE --> IDLE : logout()
    PAUSED --> IDLE : logout()
    IDLE --> OFFLINE : deactivate()
    ACTIVE --> OFFLINE : deactivate()
    PAUSED --> OFFLINE : deactivate()

    note right of OFFLINE
        Station is not available.
        Must be activated first.
    end note

    note right of IDLE
        Station active, no operator.
        Ready for login.
    end note

    note right of ACTIVE
        Operator logged in and
        actively working.
    end note

    note right of PAUSED
        Operator on break.
        Can resume or logout.
    end note
```

**Status transition rules (enforced in entity):**

| From | To | Method | Side Effects |
|------|----|--------|-------------|
| -- | `OFFLINE` | Station creation | Default initial state |
| `OFFLINE` | `IDLE` | `activate()` | Station becomes available |
| `IDLE` | `ACTIVE` | `login(operatorId, operatorName)` | Sets `currentOperatorId` and `currentOperatorName`; creates `OperatorSession` |
| `ACTIVE` | `PAUSED` | `pause()` | Operator on break |
| `PAUSED` | `ACTIVE` | `resume()` | Operator resumes work |
| `ACTIVE` | `IDLE` | `logout()` | Clears `currentOperatorId` and `currentOperatorName`; ends `OperatorSession` |
| `PAUSED` | `IDLE` | `logout()` | Clears operator fields; ends session |
| `IDLE` | `OFFLINE` | `deactivate()` | Station goes offline |
| `ACTIVE` | `OFFLINE` | `deactivate()` | Ends active session, clears operator fields |
| `PAUSED` | `OFFLINE` | `deactivate()` | Ends active session, clears operator fields |

**Important constraints:**
- An operator can only log in when the station is `IDLE`.
- `deactivate()` can be called from any status except `OFFLINE` -- it automatically ends any active operator session.
- A station can only be soft-deleted when in `OFFLINE` status.

## OperatorSession

Represents an operator's login session at a work station. Sessions track when operators log in and out, providing audit trail and productivity metrics.

**Entity:** `com.wes.station.entity.OperatorSession`
**Table:** `stn_operator_session`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `workStation` | `WorkStation` (FK) | `work_station_id` BIGINT | NOT NULL, FK -> `stn_work_station` | Station where the session occurred |
| `operatorId` | `String` | `operator_id` VARCHAR(100) | NOT NULL | Operator identifier |
| `operatorName` | `String` | `operator_name` VARCHAR(200) | Nullable | Operator display name |
| `status` | `OperatorSessionStatus` | `status` VARCHAR(20) | NOT NULL, Default `ACTIVE` | Current session status |
| `loginTime` | `Instant` | `login_time` TIMESTAMP(6) | NOT NULL | Timestamp when operator logged in |
| `logoutTime` | `Instant` | `logout_time` TIMESTAMP(6) | Nullable | Timestamp when operator logged out |

*Plus all inherited `BaseEntity` fields.*

**OperatorSessionStatus Enum:**

```java
public enum OperatorSessionStatus {
    ACTIVE,     // Session is currently active
    ENDED       // Session has ended (operator logged out)
}
```

> **Note:** The actual source code uses `ACTIVE` and `ENDED` -- which differs from the spec's `ACTIVE`, `PAUSED`, `LOGGED_OUT` values.

**Login/Logout flow:**

1. **Login:** When an operator logs in via `POST /api/v1/stations/{id}/login`, the `WorkStationService`:
   - Transitions the station from `IDLE` to `ACTIVE`
   - Creates a new `OperatorSession` with status `ACTIVE` and `loginTime = Instant.now()`
   - Sets `currentOperatorId` and `currentOperatorName` on the station
   - Publishes `WorkStationStatusChangedEvent` and `OperatorLoggedInEvent`

2. **Logout:** When an operator logs out via `POST /api/v1/stations/{id}/logout`, the service:
   - Finds the active session for the station
   - Calls `session.end()` which sets `status = ENDED` and `logoutTime = Instant.now()`
   - Transitions the station from `ACTIVE`/`PAUSED` to `IDLE`
   - Clears `currentOperatorId` and `currentOperatorName`
   - Publishes `WorkStationStatusChangedEvent` and `OperatorLoggedOutEvent`

3. **Force logout (deactivation):** When a station is deactivated, any active session is automatically ended.

## OperationTask

Represents a general-purpose operation task that can be assigned to an operator at a work station. Operation tasks cover a broad range of warehouse activities beyond picking and putaway.

**Entity:** `com.wes.station.entity.OperationTask`
**Table:** `stn_operation_task`

| Field | Type | Column | Constraints | Description |
|-------|------|--------|-------------|-------------|
| `taskCode` | `String` | `task_code` VARCHAR(50) | NOT NULL, UNIQUE | Auto-generated unique task code (e.g., `OT-a1b2c3d4e5f6`) |
| `taskType` | `OperationTaskType` | `task_type` VARCHAR(20) | NOT NULL | Type of operation |
| `status` | `OperationTaskStatus` | `status` VARCHAR(20) | NOT NULL, Default `PENDING` | Current task status |
| `warehouse` | `Warehouse` (FK) | `warehouse_id` BIGINT | NOT NULL, FK -> `mst_warehouse` | Warehouse context |
| `station` | `WorkStation` (FK) | `station_id` BIGINT | Nullable, FK -> `stn_work_station` | Assigned work station (set during assignment) |
| `containerId` | `Long` | `container_id` BIGINT | Nullable | Container involved in the task |
| `sourceLocationId` | `Long` | `source_location_id` BIGINT | Nullable | Source location for the task |
| `targetLocationId` | `Long` | `target_location_id` BIGINT | Nullable | Target location for the task |
| `assignedTo` | `String` | `assigned_to` VARCHAR(100) | Nullable | Operator assigned to the task |
| `priority` | `Integer` | `priority` INT | NOT NULL, Default `0` | Task priority (lower value = higher priority) |
| `assignedAt` | `Instant` | `assigned_at` TIMESTAMP(6) | Nullable | Timestamp when the task was assigned |
| `startedAt` | `Instant` | `started_at` TIMESTAMP(6) | Nullable | Timestamp when the task was started |
| `completedAt` | `Instant` | `completed_at` TIMESTAMP(6) | Nullable | Timestamp when the task was completed |

*Plus all inherited `BaseEntity` fields.*

**OperationTaskType Enum:**

```java
public enum OperationTaskType {
    RECEIVE,     // Goods receiving task
    PUTAWAY,     // Putaway task
    PICK,        // Picking task
    PACK,        // Packing task
    SHIP,        // Shipping task
    QC,          // Quality control task
    TRANSFER,    // Stock/container transfer task
    GENERAL      // General-purpose task
}
```

> **Note:** The actual source code uses `RECEIVE`, `PUTAWAY`, `PICK`, `PACK`, `SHIP`, `QC`, `TRANSFER`, `GENERAL` -- which differs from the spec's `MOVE_CONTAINER`, `VERIFY_CONTENTS`, `LABEL_CONTAINER`, `CONSOLIDATE`, `QC_CHECK` values.

**OperationTaskStatus Enum:**

```java
public enum OperationTaskStatus {
    PENDING, QUEUED, ASSIGNED, IN_PROGRESS, COMPLETED, CANCELLED
}
```

### OperationTask State Machine

```mermaid
stateDiagram-v2
    [*] --> PENDING : Task created
    PENDING --> QUEUED : queue()
    PENDING --> CANCELLED : cancel()
    QUEUED --> ASSIGNED : assign(operator, station)
    QUEUED --> CANCELLED : cancel()
    ASSIGNED --> IN_PROGRESS : start()
    ASSIGNED --> CANCELLED : cancel()
    IN_PROGRESS --> COMPLETED : complete()
    COMPLETED --> [*]
    CANCELLED --> [*]

    note right of PENDING
        Task created, not yet
        queued for processing.
    end note

    note right of QUEUED
        Task in the priority queue,
        awaiting assignment.
    end note

    note right of ASSIGNED
        Operator and station assigned.
        Sets assignedTo, station,
        assignedAt.
    end note

    note right of IN_PROGRESS
        Operator actively working.
        Sets startedAt.
        Cannot be cancelled.
    end note

    note right of COMPLETED
        Task finished successfully.
        Sets completedAt.
    end note
```

**Status transition rules (enforced in entity):**

| From | To | Method | Business Rule |
|------|----|--------|---------------|
| -- | `PENDING` | Task creation | Default initial state |
| `PENDING` | `QUEUED` | `queue()` | Task enters the priority queue |
| `PENDING` | `CANCELLED` | `cancel()` | Task not yet queued |
| `QUEUED` | `ASSIGNED` | `assign(operator, station)` | Sets `assignedTo`, `station`, `assignedAt` |
| `QUEUED` | `CANCELLED` | `cancel()` | Task not yet assigned |
| `ASSIGNED` | `IN_PROGRESS` | `start()` | Sets `startedAt` |
| `ASSIGNED` | `CANCELLED` | `cancel()` | Task not yet started |
| `IN_PROGRESS` | `COMPLETED` | `complete()` | Sets `completedAt` |

**Important constraints:**
- A task in `IN_PROGRESS` status **cannot** be cancelled.
- A task in `COMPLETED` or `CANCELLED` status **cannot** be cancelled.
- Tasks can only be soft-deleted when in `PENDING` or `CANCELLED` status.
- **Priority-based queuing:** Tasks are created with a `priority` field (default `0`). Lower values indicate higher priority. When tasks are queued and assigned, the priority can be used to determine execution order. The queue can be filtered and sorted by priority via the list API.

## WebSocket Real-Time Event Broadcasting

The Station module uses WebSocket (STOMP over SockJS) to push real-time event notifications to operator workstation screens. The `StationEventListener` listens for domain events and forwards them as `StationMessage` DTOs to subscribed WebSocket clients.

### STOMP Topics

| Topic | Description | Message Types |
|-------|-------------|--------------|
| `/topic/stations/{stationId}` | Events for a specific work station | `STATION_STATUS_CHANGED`, `OPERATOR_LOGGED_IN`, `OPERATOR_LOGGED_OUT` |
| `/topic/tasks/{taskId}` | Events for a specific operation task | `TASK_STATUS_CHANGED` |

### StationEventListener

**Source:** `com.wes.station.listener.StationEventListener`

The listener handles the following domain events:

| Domain Event | WebSocket Topic | Message Type |
|-------------|----------------|--------------|
| `WorkStationStatusChangedEvent` | `/topic/stations/{stationId}` | `STATION_STATUS_CHANGED` |
| `OperatorLoggedInEvent` | `/topic/stations/{stationId}` | `OPERATOR_LOGGED_IN` |
| `OperatorLoggedOutEvent` | `/topic/stations/{stationId}` | `OPERATOR_LOGGED_OUT` |
| `OperationTaskStatusChangedEvent` | `/topic/tasks/{taskId}` | `TASK_STATUS_CHANGED` |

### StationMessage DTO

All WebSocket messages use the `StationMessage` DTO format:

```java
public class StationMessage {
    private String type;                  // Message type identifier
    private Long stationId;               // Associated station ID (nullable for task events)
    private Map<String, Object> payload;  // Event-specific data
    private Instant timestamp;            // When the message was created
}
```

**Example WebSocket message (station status change):**

```json
{
    "type": "STATION_STATUS_CHANGED",
    "stationId": 1,
    "payload": {
        "stationCode": "STN-PICK-001",
        "oldStatus": "IDLE",
        "newStatus": "ACTIVE"
    },
    "timestamp": "2024-03-15T10:30:00Z"
}
```

**Example WebSocket message (operator logged in):**

```json
{
    "type": "OPERATOR_LOGGED_IN",
    "stationId": 1,
    "payload": {
        "stationCode": "STN-PICK-001",
        "operatorId": "operator-john"
    },
    "timestamp": "2024-03-15T10:30:00Z"
}
```

**Example WebSocket message (task status changed):**

```json
{
    "type": "TASK_STATUS_CHANGED",
    "stationId": null,
    "payload": {
        "taskId": 42,
        "taskCode": "OT-a1b2c3d4e5f6",
        "oldStatus": "ASSIGNED",
        "newStatus": "IN_PROGRESS"
    },
    "timestamp": "2024-03-15T10:35:00Z"
}
```

## REST API Endpoints

### WorkStationController

**Base Path:** `/api/v1/stations`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `POST` | `/api/v1/stations` | Create a new work station | `CreateWorkStationRequest` | -- | `WorkStationDto` (201) |
| `GET` | `/api/v1/stations` | List work stations with optional filters | -- | `warehouseId` (Long), `status` (WorkStationStatus), `stationType` (WorkStationType), `page`, `size`, `sort` | `Page<WorkStationDto>` |
| `GET` | `/api/v1/stations/{id}` | Get work station by ID | -- | -- | `WorkStationDto` |
| `GET` | `/api/v1/stations/code/{stationCode}` | Get work station by station code | -- | -- | `WorkStationDto` |
| `PUT` | `/api/v1/stations/{id}` | Update work station metadata | `UpdateWorkStationRequest` | -- | `WorkStationDto` |
| `DELETE` | `/api/v1/stations/{id}` | Soft-delete work station (OFFLINE only) | -- | -- | 204 No Content |
| `POST` | `/api/v1/stations/{id}/activate` | Activate station (OFFLINE -> IDLE) | -- | -- | `WorkStationDto` |
| `POST` | `/api/v1/stations/{id}/deactivate` | Deactivate station (any -> OFFLINE) | -- | -- | `WorkStationDto` |
| `POST` | `/api/v1/stations/{id}/login` | Operator login (IDLE -> ACTIVE) | `OperatorLoginRequest` | -- | `WorkStationDto` |
| `POST` | `/api/v1/stations/{id}/logout` | Operator logout (ACTIVE/PAUSED -> IDLE) | -- | -- | `WorkStationDto` |
| `POST` | `/api/v1/stations/{id}/pause` | Pause station (ACTIVE -> PAUSED) | -- | -- | `WorkStationDto` |
| `POST` | `/api/v1/stations/{id}/resume` | Resume station (PAUSED -> ACTIVE) | -- | -- | `WorkStationDto` |
| `GET` | `/api/v1/stations/{id}/sessions` | List operator sessions for a station | -- | `page`, `size`, `sort` | `Page<OperatorSessionDto>` |

> **Note:** The actual base path is `/api/v1/stations` rather than `/api/v1/work-stations` as mentioned in the spec.

**CreateWorkStationRequest:**

```json
{
    "stationCode": "STN-PICK-001",
    "name": "Picking Station 1",
    "warehouseId": 1,
    "zoneId": 3,
    "stationType": "PICKING"
}
```

**OperatorLoginRequest:**

```json
{
    "operatorId": "operator-john",
    "operatorName": "John Smith"
}
```

### OperationTaskController

**Base Path:** `/api/v1/operation-tasks`

| Method | Path | Description | Request Body | Query Parameters | Response |
|--------|------|-------------|-------------|-----------------|----------|
| `POST` | `/api/v1/operation-tasks` | Create a new operation task | `CreateOperationTaskRequest` | -- | `OperationTaskDto` (201) |
| `GET` | `/api/v1/operation-tasks` | List operation tasks with optional filters | -- | `warehouseId` (Long), `status` (OperationTaskStatus), `taskType` (OperationTaskType), `assignedTo` (String), `stationId` (Long), `page`, `size`, `sort` | `Page<OperationTaskDto>` |
| `GET` | `/api/v1/operation-tasks/{id}` | Get operation task by ID | -- | -- | `OperationTaskDto` |
| `POST` | `/api/v1/operation-tasks/{id}/queue` | Queue task (PENDING -> QUEUED) | -- | -- | `OperationTaskDto` |
| `POST` | `/api/v1/operation-tasks/{id}/assign` | Assign task (QUEUED -> ASSIGNED) | `AssignOperationTaskRequest` | -- | `OperationTaskDto` |
| `POST` | `/api/v1/operation-tasks/{id}/start` | Start task (ASSIGNED -> IN_PROGRESS) | -- | -- | `OperationTaskDto` |
| `POST` | `/api/v1/operation-tasks/{id}/complete` | Complete task (IN_PROGRESS -> COMPLETED) | -- | -- | `OperationTaskDto` |
| `POST` | `/api/v1/operation-tasks/{id}/cancel` | Cancel task | -- | -- | `OperationTaskDto` |
| `DELETE` | `/api/v1/operation-tasks/{id}` | Soft-delete task (PENDING/CANCELLED only) | -- | -- | 204 No Content |

**CreateOperationTaskRequest:**

```json
{
    "taskType": "TRANSFER",
    "warehouseId": 1,
    "containerId": 101,
    "sourceLocationId": 5,
    "targetLocationId": 42,
    "priority": 3
}
```

**AssignOperationTaskRequest:**

```json
{
    "assignedTo": "operator-john",
    "stationId": 1
}
```

## Domain Events

### WorkStationStatusChangedEvent

Published when a work station status transitions.

```java
public class WorkStationStatusChangedEvent extends DomainEvent {
    private final Long stationId;
    private final String stationCode;
    private final WorkStationStatus oldStatus;
    private final WorkStationStatus newStatus;
}
```

### OperatorLoggedInEvent

Published when an operator logs in to a work station.

```java
public class OperatorLoggedInEvent extends DomainEvent {
    private final Long stationId;
    private final String stationCode;
    private final String operatorId;
}
```

### OperatorLoggedOutEvent

Published when an operator logs out from a work station.

```java
public class OperatorLoggedOutEvent extends DomainEvent {
    private final Long stationId;
    private final String stationCode;
    private final String operatorId;
    private final Long sessionId;
}
```

### OperationTaskStatusChangedEvent

Published when an operation task status transitions.

```java
public class OperationTaskStatusChangedEvent extends DomainEvent {
    private final Long taskId;
    private final String taskCode;
    private final OperationTaskStatus oldStatus;
    private final OperationTaskStatus newStatus;
}
```

## Database Tables Summary

| Table | Description | Key Indexes |
|-------|-------------|-------------|
| `stn_work_station` | Work station definitions and state | UNIQUE on `station_code`, FK on `warehouse_id`, `zone_id` |
| `stn_operator_session` | Operator login/logout session audit trail | FK on `work_station_id` |
| `stn_operation_task` | General-purpose operation task tracking | UNIQUE on `task_code`, FK on `warehouse_id`, `station_id` |

All tables use the InnoDB engine with `utf8mb4_unicode_ci` collation and include standard `BaseEntity` audit columns.

