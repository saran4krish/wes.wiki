# Architecture

## Domain-Driven Design (DDD) Bounded Contexts

WES follows Domain-Driven Design principles, organizing the codebase into bounded contexts. Each module represents a distinct business domain with its own entities, repositories, services, and controllers. Modules communicate through domain events rather than direct service-to-service calls where possible.

| Bounded Context | Package | DB Table Prefix | Description |
|----------------|---------|----------------|-------------|
| **Common** | `com.wes.common` | -- | Base entity, domain events, exceptions, configuration |
| **Master Data** | `com.wes.master` | `mst_` | Warehouses, zones, locations, items, suppliers, carriers |
| **Inbound** | `com.wes.inbound` | `ibd_` | Inbound orders (ASN/PO), order lines, receive records |
| **Putaway** | `com.wes.putaway` | `ptw_` | Putaway task creation, assignment, and execution |
| **Outbound** | `com.wes.outbound` | `obd_` | Outbound orders, waves, pick tasks, shipments |
| **Inventory** | `com.wes.inventory` | `inv_` | Stock levels, stock movements, allocation tracking |
| **Container** | `com.wes.container` | `cnt_` | Container lifecycle, container movements |
| **Station** | `com.wes.station` | `stn_` | Work stations, operator sessions, operation tasks |
| **Algorithm** | `com.wes.algorithm` | -- | Pick path optimization, putaway suggestion, wave grouping |

## Package Structure

Each bounded context module follows a consistent internal package structure:

```
com.wes.{module}/
├── controller/        # REST API endpoints (@RestController)
├── dto/               # Data Transfer Objects (request/response)
├── entity/            # JPA entities (@Entity)
│   └── enums/         # Domain enumerations
├── event/             # Domain events (extends DomainEvent)
├── listener/          # Event listeners (@EventListener) [where applicable]
├── repository/        # Spring Data JPA repositories
├── service/           # Business logic (@Service)
└── config/            # Module-specific configuration [where applicable]
```

**Conventions:**
- Controllers accept DTOs and return DTOs -- never expose entities directly.
- Services contain all business logic and transaction boundaries.
- Entities encapsulate domain behavior (state transitions, validations).
- Events decouple modules by publishing actions through Spring's `ApplicationEventPublisher`.

## BaseEntity

All domain entities extend `BaseEntity`, which provides common fields for identity, auditing, versioning, and soft deletion.

**Source:** `com.wes.common.entity.BaseEntity`

```java
@Getter @Setter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Version
    private Integer version = 0;

    @CreatedDate
    @Column(nullable = false, updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    @Column(nullable = false)
    private Instant updatedAt;

    @CreatedBy
    @Column(nullable = false, updatable = false, length = 100)
    private String createdBy;

    @LastModifiedBy
    @Column(nullable = false, length = 100)
    private String updatedBy;

    @Column(nullable = false)
    private Boolean deleted = false;

    private Instant deletedAt;

    public void softDelete() {
        this.deleted = true;
        this.deletedAt = Instant.now();
    }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | `Long` | Auto-generated primary key (`IDENTITY` strategy) |
| `version` | `Integer` | Optimistic locking version counter (`@Version`) |
| `createdAt` | `Instant` | Timestamp of entity creation (`@CreatedDate`) |
| `updatedAt` | `Instant` | Timestamp of last modification (`@LastModifiedDate`) |
| `createdBy` | `String(100)` | User who created the entity (`@CreatedBy`) |
| `updatedBy` | `String(100)` | User who last modified the entity (`@LastModifiedBy`) |
| `deleted` | `Boolean` | Soft-delete flag (default `false`) |
| `deletedAt` | `Instant` | Timestamp of soft deletion |

**Key behaviors:**
- **Optimistic Locking:** The `@Version` field prevents lost updates in concurrent scenarios. JPA throws `OptimisticLockException` if two transactions modify the same entity simultaneously.
- **JPA Auditing:** `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, and `@LastModifiedBy` are automatically populated via `AuditingEntityListener`. The auditor is resolved by a `JpaAuditingConfig` bean (currently returns `"SYSTEM"`).
- **Soft Delete:** Entities are never physically deleted. The `softDelete()` method sets `deleted = true` and records `deletedAt`. All entities use `@SQLRestriction("deleted = false")` to automatically filter out soft-deleted records from queries.

## Domain Event System

WES uses a lightweight domain event system built on Spring's `ApplicationEventPublisher` to decouple modules and enable reactive workflows.

### DomainEvent (Abstract Base)

```java
@Getter
public abstract class DomainEvent {

    private final String eventId;          // UUID, unique per event
    private final Instant occurredAt;      // Timestamp of event creation
    private final String aggregateId;      // ID of the entity that produced the event
    private final String aggregateType;    // Type name of the aggregate root

    protected DomainEvent(String aggregateId, String aggregateType) {
        this.eventId = UUID.randomUUID().toString();
        this.occurredAt = Instant.now();
        this.aggregateId = aggregateId;
        this.aggregateType = aggregateType;
    }
}
```

### DomainEventPublisher

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class DomainEventPublisher {

    private final ApplicationEventPublisher applicationEventPublisher;

    public void publish(DomainEvent event) {
        log.debug("Publishing domain event: {} for aggregate {}:{}",
                event.getClass().getSimpleName(),
                event.getAggregateType(),
                event.getAggregateId());
        applicationEventPublisher.publishEvent(event);
    }
}
```

### Domain Events by Module

| Module | Event Class | Trigger |
|--------|------------|---------|
| **Inbound** | `InboundOrderStatusChangedEvent` | Order status transitions (CREATED, IN_PROGRESS, COMPLETED, CANCELLED) |
| **Inbound** | `GoodsReceivedEvent` | Goods received against an inbound order line |
| **Putaway** | `PutawayTaskStatusChangedEvent` | Putaway task status transitions |
| **Putaway** | `PutawayCompletedEvent` | Putaway task completed (carries container and location IDs) |
| **Outbound** | `OutboundOrderStatusChangedEvent` | Outbound order status transitions |
| **Outbound** | `PickTaskStatusChangedEvent` | Pick task status transitions |
| **Outbound** | `ShipmentStatusChangedEvent` | Shipment status transitions |
| **Outbound** | `WaveStatusChangedEvent` | Wave status transitions |
| **Outbound** | `StockAllocatedEvent` | Stock allocated for outbound order lines |
| **Inventory** | `StockChangedEvent` | Stock quantity or status changes |
| **Container** | `ContainerStateChangedEvent` | Container status transitions |
| **Container** | `ContainerLocationChangedEvent` | Container moved to a new location |
| **Container** | `ContainerStockClearEvent` | Container stock cleared |
| **Station** | `WorkStationStatusChangedEvent` | Work station status transitions |
| **Station** | `OperationTaskStatusChangedEvent` | Operation task status transitions |
| **Station** | `OperatorLoggedInEvent` | Operator logged into a work station |
| **Station** | `OperatorLoggedOutEvent` | Operator logged out of a work station |

**Event flow example (Goods Receiving):**

```mermaid
sequenceDiagram
    participant Client
    participant InboundController
    participant InboundService
    participant EventPublisher
    participant StationListener

    Client->>InboundController: POST /api/v1/inbound-orders/{id}/receive
    InboundController->>InboundService: receiveGoods(id, request)
    InboundService->>InboundService: Create ReceiveRecord
    InboundService->>InboundService: Update/Create Stock
    InboundService->>InboundService: Create StockMovement
    InboundService->>InboundService: Update Container status
    InboundService->>InboundService: Update line receivedQty
    InboundService->>InboundService: Update order status from lines
    InboundService->>EventPublisher: publish(GoodsReceivedEvent)
    EventPublisher->>StationListener: onGoodsReceived(event)
    StationListener->>StationListener: Send WebSocket notification
    InboundService-->>InboundController: InboundOrderDto
    InboundController-->>Client: 200 OK
```

## Exception Handling

WES provides a centralized exception handling strategy using Spring's `@RestControllerAdvice` and the RFC 7807 `ProblemDetail` response format.

### Exception Classes

| Exception | HTTP Status | Purpose |
|-----------|------------|---------|
| `BusinessException` | 422 Unprocessable Entity | Business rule violations (e.g., invalid state transitions) |
| `EntityNotFoundException` | 404 Not Found | Requested entity does not exist |
| `ValidationException` | 400 Bad Request | Custom validation errors with field-level error map |
| `MethodArgumentNotValidException` | 400 Bad Request | Jakarta Bean Validation constraint violations |

### GlobalExceptionHandler

The `GlobalExceptionHandler` (`@RestControllerAdvice`) catches all exceptions and returns standardized `ProblemDetail` responses:

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EntityNotFoundException.class)
    public ProblemDetail handleEntityNotFound(EntityNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND, ex.getMessage());
        problem.setTitle("Not Found");
        problem.setType(URI.create("https://wes.com/errors/not-found"));
        return problem;
    }

    @ExceptionHandler(BusinessException.class)
    public ProblemDetail handleBusinessException(BusinessException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage());
        problem.setTitle("Business Rule Violation");
        problem.setType(URI.create("https://wes.com/errors/business-rule"));
        return problem;
    }

    @ExceptionHandler(ValidationException.class)
    public ProblemDetail handleValidationException(ValidationException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST, ex.getMessage());
        problem.setTitle("Validation Error");
        problem.setType(URI.create("https://wes.com/errors/validation"));
        problem.setProperty("errors", ex.getErrors());
        return problem;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleMethodArgumentNotValid(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
                .forEach(error -> errors.put(error.getField(), error.getDefaultMessage()));
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST, "Request validation failed");
        problem.setTitle("Validation Error");
        problem.setType(URI.create("https://wes.com/errors/validation"));
        problem.setProperty("errors", errors);
        return problem;
    }
}
```

**Example error response:**

```json
{
    "type": "https://wes.com/errors/not-found",
    "title": "Not Found",
    "status": 404,
    "detail": "Warehouse with id 999 not found",
    "instance": "/api/v1/warehouses/999"
}
```

**Validation error response with field errors:**

```json
{
    "type": "https://wes.com/errors/validation",
    "title": "Validation Error",
    "status": 400,
    "detail": "Request validation failed",
    "errors": {
        "orderNumber": "must not be blank",
        "warehouseId": "must not be null"
    }
}
```

## WebSocket Configuration

WES uses STOMP (Simple Text Oriented Messaging Protocol) over SockJS for real-time communication with operator work stations.

**Source:** `com.wes.station.config.WebSocketConfig`

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic");
        config.setApplicationDestinationPrefixes("/app");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOriginPatterns("*").withSockJS();
    }
}
```

| Setting | Value | Description |
|---------|-------|-------------|
| **WebSocket Endpoint** | `/ws` | Connection endpoint for STOMP/SockJS clients |
| **Message Broker Prefix** | `/topic` | Prefix for messages broadcast to subscribers |
| **Application Prefix** | `/app` | Prefix for messages sent from clients to the server |
| **Allowed Origins** | `*` (development) | CORS policy for WebSocket connections |
| **Transport** | SockJS | Provides fallback transport options for older browsers |

**Usage in the Station module:**

The `StationEventListener` listens for domain events and forwards relevant updates to subscribed WebSocket clients via the `/topic/station/{stationId}` channels. This enables real-time updates on operator workstation screens, such as:

- New task assignments
- Task status changes
- Container arrivals at work stations
- Operator session updates

**Frontend connection (simplified):**

```typescript
import SockJS from 'sockjs-client';
import { Client } from '@stomp/stompjs';

const client = new Client({
    webSocketFactory: () => new SockJS('http://localhost:8080/ws'),
    onConnect: () => {
        client.subscribe('/topic/station/1', (message) => {
            const data = JSON.parse(message.body);
            // Handle real-time station update
        });
    },
});
client.activate();
```

