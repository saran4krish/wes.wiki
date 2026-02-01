# Getting Started

## Prerequisites

Ensure the following tools are installed on your development machine:

| Tool | Required Version | Purpose |
|------|-----------------|---------|
| **Java JDK** | 21 (LTS) | Backend runtime |
| **Maven** | 3.9+ | Backend build tool |
| **MySQL** | 8.0+ | Primary database |
| **Node.js** | 20+ (LTS) | Frontend runtime |
| **npm** | 10+ | Frontend package manager |
| **Git** | 2.x+ | Source control |

## Database Setup

Create the database and application user in MySQL:

```sql
-- Connect as root or admin user
CREATE DATABASE wes_db
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

CREATE USER 'wes_user'@'localhost' IDENTIFIED BY 'wes_password';

GRANT ALL PRIVILEGES ON wes_db.* TO 'wes_user'@'localhost';

FLUSH PRIVILEGES;
```

> **Note:** The credentials above match the defaults in `application-local.yml`. For production environments, use strong passwords and restrict privileges appropriately.

## Backend Setup

Clone the repository and start the Spring Boot application:

```bash
# Navigate to the project root
cd wes

# Build and run with the local profile (default)
mvn spring-boot:run

# Or build first, then run the JAR
mvn clean package -DskipTests
java -jar target/wes-0.1.0-SNAPSHOT.jar
```

The backend starts on **port 8080** by default. Flyway will automatically execute all database migrations on startup, creating the schema and seed data.

## Frontend Setup

```bash
# Navigate to the frontend directory
cd wes-ui

# Install dependencies
npm install

# Start the development server
npm run dev
```

The frontend development server starts on **port 3000** with a proxy configured to forward `/api` and `/ws` requests to the backend at `http://localhost:8080`.

```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

## Access Points

| Service | URL | Description |
|---------|-----|-------------|
| **REST API** | `http://localhost:8080/api/v1/` | Backend API base URL |
| **Swagger UI** | `http://localhost:8080/swagger-ui.html` | Interactive API documentation |
| **OpenAPI Spec** | `http://localhost:8080/api-docs` | OpenAPI 3.0 JSON specification |
| **Frontend UI** | `http://localhost:3000` | React application |
| **WebSocket** | `ws://localhost:8080/ws` | STOMP over SockJS endpoint |

## Configuration Files

The application uses Spring Boot's profile-based configuration system:

### `application.yml` (Default)

The base configuration shared across all profiles:

```yaml
spring:
  application:
    name: wes
  profiles:
    active: local
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        physical_naming_strategy: org.hibernate.boot.model.naming.CamelCaseToUnderscoresNamingStrategy
        format_sql: true
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true

server:
  port: 8080

springdoc:
  api-docs:
    path: /api-docs
  swagger-ui:
    path: /swagger-ui.html
    tags-sorter: alpha
    operations-sorter: alpha
```

Key settings:
- **`open-in-view: false`** -- Disables the Open Session in View anti-pattern for better performance.
- **`ddl-auto: validate`** -- Hibernate validates the schema against entities but does not modify it (Flyway manages migrations).
- **`CamelCaseToUnderscoresNamingStrategy`** -- Automatically maps camelCase Java fields to snake_case database columns.

### `application-local.yml` (Local Development)

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/wes_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
    username: wes_user
    password: wes_password
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
  jpa:
    show-sql: true

logging:
  level:
    com.wes: DEBUG
    org.hibernate.SQL: DEBUG
```

### `application-test.yml` (Testing with H2)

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

Key differences:
- Uses an **in-memory H2 database** with MySQL compatibility mode.
- **`ddl-auto: create-drop`** -- Hibernate creates the schema from entity annotations and drops it after tests.
- **Flyway is disabled** -- Schema is managed by Hibernate for test isolation.

## Project Directory Structure

```
wes/
├── pom.xml                          # Maven build configuration
├── src/
│   ├── main/
│   │   ├── java/com/wes/
│   │   │   ├── WesApplication.java  # Spring Boot entry point
│   │   │   ├── algorithm/           # Algorithm module
│   │   │   ├── common/              # Shared base classes
│   │   │   ├── container/           # Container module
│   │   │   ├── inbound/             # Inbound module
│   │   │   ├── inventory/           # Inventory module
│   │   │   ├── master/              # Master data module
│   │   │   ├── outbound/            # Outbound module
│   │   │   ├── putaway/             # Putaway module
│   │   │   └── station/             # Station module
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-local.yml
│   │       └── db/migration/        # Flyway SQL migrations
│   └── test/
│       └── resources/
│           └── application-test.yml
├── wes-ui/                          # React frontend
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── src/                         # Frontend source code
└── docs/                            # Documentation
```

