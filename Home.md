# WES - Warehouse Execution System

WES is a comprehensive warehouse management and execution platform built with **Spring Boot 3.3.7** (Java 21) and **React 19** (TypeScript). It orchestrates and optimizes warehouse operations in real time, managing the complete lifecycle from inbound receiving and putaway through outbound order fulfillment, pick path optimization, and shipping.

Key capabilities include domain-driven modular architecture, real-time WebSocket communication for operator workstations, algorithmic optimization for pick paths, putaway locations, and wave grouping, and a full-featured React dashboard.

---

## Getting Started

- [Overview](01-Overview) -- What is WES, technology stack, system architecture, and module dependencies
- [Getting Started](02-Getting-Started) -- Prerequisites, database setup, backend/frontend setup, configuration files, and project structure
- [Architecture](03-Architecture) -- DDD bounded contexts, package structure, BaseEntity, domain events, exception handling, and WebSocket configuration

## Core Modules

- [Master Data Module](04-Master-Data-Module) -- Warehouses, zones, locations, items, suppliers, and carriers
- [Inbound and Putaway](05-Inbound-and-Putaway) -- Inbound orders, receiving flow, putaway tasks, and domain events
- [Outbound Module](06-Outbound-Module) -- Outbound orders, waves, pick tasks, shipments, and the end-to-end fulfillment flow
- [Inventory and Container Management](07-Inventory-and-Container-Management) -- Stock tracking, stock movements, containers, and container movements
- [Station and Operations](08-Station-and-Operations) -- Work stations, operator sessions, operation tasks, and WebSocket real-time broadcasting

## Algorithms and Optimization

- [Algorithm Engine](09-Algorithm-Engine) -- Pick path optimization, putaway location suggestion, wave grouping, task assignment, and distance calculation

## Frontend and Infrastructure

- [Frontend Application](10-Frontend-Application) -- React/TypeScript SPA structure, API client pattern, shared components, layout, page catalog, and routing
- [Database Schema](11-Database-Schema) -- Table prefix conventions, Flyway migrations, complete table inventory, and ER diagram
- [Testing](12-Testing) -- Test architecture, test profile configuration, test class catalog, coverage summary, and running tests
