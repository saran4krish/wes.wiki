# Overview

## What is WES?

WES (Warehouse Execution System) is a comprehensive warehouse management and execution platform designed to orchestrate and optimize warehouse operations in real time. It manages the complete lifecycle of warehouse activities, from receiving inbound shipments and directing putaway operations to orchestrating outbound order fulfillment, pick path optimization, and shipping.

The system is purpose-built to:

- **Manage inbound operations** -- receiving goods against advance shipping notices (ASNs) or purchase orders, and directing putaway to optimal storage locations.
- **Track inventory** -- maintaining real-time stock levels across warehouse locations and containers, with full lot and serial tracking capabilities.
- **Execute outbound fulfillment** -- processing outbound orders through wave planning, stock allocation, pick task generation, packing, and shipment dispatch.
- **Optimize warehouse workflows** -- leveraging algorithmic modules for putaway location suggestion, pick path optimization, wave grouping, and task assignment.
- **Provide real-time visibility** -- delivering live updates to operator workstations via WebSocket communication for station-based operations.

## Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **Backend Framework** | Spring Boot | 3.3.7 |
| **Language (Backend)** | Java | 21 (LTS) |
| **Database** | MySQL | 8.0+ |
| **ORM** | Spring Data JPA / Hibernate | 6.x |
| **Database Migrations** | Flyway | Bundled with Spring Boot |
| **Caching** | Caffeine (via Spring Cache) | Bundled |
| **API Documentation** | SpringDoc OpenAPI (Swagger) | 2.6.0 |
| **WebSocket** | Spring WebSocket (STOMP/SockJS) | Bundled |
| **Frontend Framework** | React | 19.2 |
| **Language (Frontend)** | TypeScript | 5.9 |
| **Build Tool (Frontend)** | Vite | 7.x |
| **CSS Framework** | Tailwind CSS | 4.x |
| **State Management** | TanStack React Query | 5.x |
| **Data Tables** | TanStack React Table | 8.x |
| **UI Components** | Radix UI Primitives | Latest |
| **HTTP Client** | Axios | 1.x |
| **Routing** | React Router DOM | 7.x |
| **Code Generation** | Lombok | Latest |
| **Testing (Backend)** | JUnit 5, Spring Boot Test, H2 | Bundled |

## System Architecture

The following diagram illustrates the high-level system architecture, showing how the React frontend communicates with the Spring Boot backend through REST APIs and WebSockets.

```mermaid
graph TB
    subgraph "Frontend - React 19 + TypeScript"
        UI["React UI<br/>(Vite + Tailwind CSS)"]
        RQ["TanStack React Query<br/>(Server State)"]
        WS_CLIENT["WebSocket Client<br/>(SockJS + STOMP)"]
    end

    subgraph "API Layer"
        REST["REST API Controllers<br/>(Spring MVC)"]
        SWAGGER["Swagger UI<br/>(SpringDoc OpenAPI 2.6)"]
        WS_SERVER["WebSocket Endpoint<br/>(/ws - STOMP over SockJS)"]
    end

    subgraph "Backend - Spring Boot 3.3.7 / Java 21"
        SVC["Service Layer<br/>(Business Logic + Domain Events)"]
        VALID["Validation<br/>(Jakarta Bean Validation)"]
        CACHE["Cache Layer<br/>(Caffeine)"]
        EVENTS["Domain Event Publisher<br/>(ApplicationEventPublisher)"]
    end

    subgraph "Data Layer"
        REPO["JPA Repositories<br/>(Spring Data JPA)"]
        FLYWAY["Flyway Migrations"]
    end

    subgraph "Storage"
        DB[("MySQL 8.0<br/>wes_db")]
    end

    UI -- "HTTP (Axios)" --> REST
    UI --> RQ
    RQ -- "HTTP (Axios)" --> REST
    WS_CLIENT -- "STOMP/SockJS" --> WS_SERVER
    SWAGGER -- "Documents" --> REST
    REST -- "Delegates" --> SVC
    SVC --> VALID
    SVC --> CACHE
    SVC --> EVENTS
    EVENTS -- "Publishes" --> WS_SERVER
    SVC --> REPO
    REPO --> DB
    FLYWAY -- "Manages Schema" --> DB

    style UI fill:#61dafb,stroke:#333,color:#000
    style DB fill:#f5a623,stroke:#333,color:#000
    style REST fill:#6db33f,stroke:#333,color:#fff
    style SVC fill:#6db33f,stroke:#333,color:#fff
```

## Module Dependency Diagram

WES is organized into 9 bounded-context modules. The following diagram shows inter-module dependencies:

```mermaid
graph TD
    COMMON["Common<br/>(BaseEntity, Events, Exceptions)"]
    MASTER["Master Data<br/>(Warehouse, Zone, Location, Item, Supplier, Carrier)"]
    CONTAINER["Container<br/>(Container, ContainerMovement)"]
    INBOUND["Inbound<br/>(InboundOrder, ReceiveRecord)"]
    PUTAWAY["Putaway<br/>(PutawayTask)"]
    INVENTORY["Inventory<br/>(Stock, StockMovement)"]
    OUTBOUND["Outbound<br/>(OutboundOrder, Wave, PickTask, Shipment)"]
    STATION["Station<br/>(WorkStation, OperationTask, OperatorSession)"]
    ALGORITHM["Algorithm<br/>(PickPath, Putaway Suggestion, Wave Grouping)"]

    MASTER --> COMMON
    CONTAINER --> COMMON
    CONTAINER --> MASTER
    INBOUND --> COMMON
    INBOUND --> MASTER
    INBOUND --> CONTAINER
    INBOUND --> INVENTORY
    PUTAWAY --> COMMON
    PUTAWAY --> MASTER
    PUTAWAY --> CONTAINER
    INVENTORY --> COMMON
    INVENTORY --> MASTER
    OUTBOUND --> COMMON
    OUTBOUND --> MASTER
    OUTBOUND --> INVENTORY
    OUTBOUND --> CONTAINER
    STATION --> COMMON
    STATION --> MASTER
    ALGORITHM --> COMMON
    ALGORITHM --> MASTER
    ALGORITHM --> INVENTORY

    style COMMON fill:#e8e8e8,stroke:#333,color:#000
    style MASTER fill:#4a90d9,stroke:#333,color:#fff
    style CONTAINER fill:#7b68ee,stroke:#333,color:#fff
    style INBOUND fill:#50c878,stroke:#333,color:#000
    style PUTAWAY fill:#87ceeb,stroke:#333,color:#000
    style INVENTORY fill:#ffa500,stroke:#333,color:#000
    style OUTBOUND fill:#ff6347,stroke:#333,color:#fff
    style STATION fill:#dda0dd,stroke:#333,color:#000
    style ALGORITHM fill:#f0e68c,stroke:#333,color:#000
```

