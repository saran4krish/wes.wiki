# Testing

## Test Architecture

The WES project employs a three-tier testing strategy:

| Tier | Type | Description | Annotations |
|------|------|-------------|-------------|
| **Unit** | Service & entity tests | Test individual classes with mocked dependencies | `@ExtendWith(MockitoExtension.class)` |
| **Controller** | Spring MVC tests | Test REST endpoints with full Spring context | `@SpringBootTest`, `@AutoConfigureMockMvc`, `@ActiveProfiles("test")` |
| **Integration** | End-to-end flow tests | Test multi-step business workflows through the API | `@SpringBootTest`, `@AutoConfigureMockMvc`, `@ActiveProfiles("test")` |

All tests use JUnit 5 (Jupiter), AssertJ for assertions, and Mockito for mocking.

## Test Profile Configuration

Tests use the `test` profile defined in `src/test/resources/application-test.yml`:

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;MODE=MySQL
    driver-class-name: org.h2.Driver
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
  flyway:
    enabled: false

logging:
  level:
    com.wes: DEBUG
```

Key characteristics:
- **H2 in-memory database** in MySQL compatibility mode (`MODE=MySQL`)
- **Hibernate `create-drop`** schema management -- schema is created from JPA entities on startup and dropped on shutdown
- **Flyway disabled** -- avoids MySQL-specific DDL syntax conflicts with H2
- **SQL logging enabled** for debugging
- **DEBUG-level logging** for `com.wes` package

## Test Class Catalog

### Common Module Tests

| Test Class | Type | Tests |
|------------|------|-------|
| `WesApplicationTests` | Context | Verifies Spring context loads |
| `BaseEntityTest` | Unit | BaseEntity audit column behavior |
| `DomainEventPublisherTest` | Unit | Event publishing and listener invocation |
| `GlobalExceptionHandlerTest` | Unit | Exception-to-HTTP response mapping |

### Master Data Module Tests

| Test Class | Type | Tests |
|------------|------|-------|
| `WarehouseControllerTest` | Controller | Warehouse CRUD, validation, soft delete |
| `MasterDataIntegrationTest` | Integration | Full warehouse/item CRUD lifecycle, zone/location creation |

### Inventory Module Tests

| Test Class | Type | Tests |
|------------|------|-------|
| `StockServiceTest` | Unit | Stock creation, adjustment, allocation |

### Container Module Tests

| Test Class | Type | Tests |
|------------|------|-------|
| `ContainerStateTest` | Unit | Container state machine transitions |
| `ContainerControllerTest` | Controller | Container CRUD, move, lock/unlock |
| `ContainerIntegrationTest` | Integration | Container lifecycle with stock and movements |

### Inbound Module Tests

| Test Class | Type | Tests |
|------------|------|-------|
| `InboundOrderStatusTest` | Unit | Inbound order status transitions |
| `InboundOrderControllerTest` | Controller | Order creation, receiving, status changes |
| `InboundPutawayIntegrationTest` | Integration | Full inbound-to-putaway flow |

### Putaway Module Tests

| Test Class | Type | Tests |
|------------|------|-------|
| `PutawayTaskStatusTest` | Unit | Putaway task status transitions |
| `PutawayTaskControllerTest` | Controller | Task creation, assignment, start, complete |

### Outbound Module Tests

| Test Class | Type | Tests |
|------------|------|-------|
| `OutboundOrderStatusTest` | Unit | Outbound order status transitions |
| `WaveStatusTest` | Unit | Wave status transitions |
| `PickTaskStatusTest` | Unit | Pick task status transitions |
| `ShipmentStatusTest` | Unit | Shipment status transitions |
| `OutboundOrderControllerTest` | Controller | Order CRUD, allocation, wave assignment |
| `WaveControllerTest` | Controller | Wave creation, release, completion |
| `PickTaskControllerTest` | Controller | Pick task assignment, start, complete, short-pick |
| `ShipmentControllerTest` | Controller | Shipment creation, packing, shipping |
| `OutboundIntegrationTest` | Integration | Full outbound lifecycle: order -> allocate -> wave -> pick -> ship |

### Station Module Tests

| Test Class | Type | Tests |
|------------|------|-------|
| `WorkStationStatusTest` | Unit | Work station status transitions |
| `OperationTaskStatusTest` | Unit | Operation task status transitions |
| `WorkStationControllerTest` | Controller | Station CRUD, operator login/logout |
| `OperationTaskControllerTest` | Controller | Task creation, assignment, status transitions |
| `StationIntegrationTest` | Integration | Station-operator session lifecycle |

### Algorithm Module Tests

| Test Class | Type | Tests |
|------------|------|-------|
| `PickPathOptimizerTest` | Unit | All three strategies (PICK_SEQUENCE, S_SHAPE, NEAREST_NEIGHBOR), edge cases (empty, null, single task), total distance computation |
| `LocationDistanceCalculatorTest` | Unit | Manhattan and Euclidean calculations, fallback logic |
| `PutawayLocationSuggesterTest` | Unit | Scoring system, candidate filtering, top-5 limiting |
| `WaveGroupingServiceTest` | Unit | BY_CUSTOMER and BY_SHIP_DATE grouping, chunk splitting |
| `TaskAssignmentOptimizerTest` | Unit | Proximity and workload scoring, empty cases |
| `AllocationStrategyTest` | Unit | Allocation strategy enum behavior |
| `AlgorithmControllerTest` | Controller | All 5 algorithm endpoints |
| `AlgorithmIntegrationTest` | Integration | Full pick path optimization with stock allocation, putaway suggestion with scored results, wave grouping with multiple customers |

## Test Coverage Summary

| Module | Unit Tests | Controller Tests | Integration Tests |
|--------|-----------|-----------------|------------------|
| Common | 3 | -- | -- |
| Master Data | -- | 1 | 1 |
| Inventory | 1 | -- | -- |
| Container | 1 | 1 | 1 |
| Inbound | 1 | 1 | 1 |
| Putaway | 1 | 1 | -- |
| Outbound | 4 | 4 | 1 |
| Station | 2 | 2 | 1 |
| Algorithm | 6 | 1 | 1 |
| **Total** | **19** | **11** | **6** |

## Running Tests

```bash
# Run all tests
./mvnw test

# Run a specific test class
./mvnw test -Dtest=PickPathOptimizerTest

# Run all tests in a package
./mvnw test -Dtest="com.wes.algorithm.**"

# Run all integration tests
./mvnw test -Dtest="com.wes.integration.**"

# Run tests with verbose output
./mvnw test -Dsurefire.useFile=false

# Run a specific test method
./mvnw test -Dtest="PickPathOptimizerTest#shouldSortBySShapeWithAlternatingBayDirection"
```

