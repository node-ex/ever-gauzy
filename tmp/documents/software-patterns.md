# Ever Gauzy Platform -- Software Patterns

This document catalogs all software patterns identified across the Ever Gauzy platform, organized by category: architectural styles, architectural patterns (backend and frontend), enterprise integration patterns, design patterns (well-known and custom), and cross-component patterns.

---

## Table of Contents

- [1. Architectural Styles](#1-architectural-styles)
  - [1.1 Monorepo](#11-monorepo)
  - [1.2 Modular Monolith](#12-modular-monolith)
  - [1.3 Plugin Architecture](#13-plugin-architecture)
  - [1.4 Layered Architecture](#14-layered-architecture)
  - [1.5 Client-Server](#15-client-server)
  - [1.6 Three-Tier Architecture](#16-three-tier-architecture)
  - [1.7 Component-Based SPA](#17-component-based-spa)
  - [1.8 Event-Driven (Internal / In-Process)](#18-event-driven-internal--in-process)
  - [1.9 CQRS (Partial)](#19-cqrs-partial)
  - [1.10 Multi-Tenancy](#110-multi-tenancy)
  - [1.11 Dual-ORM Abstraction](#111-dual-orm-abstraction)
- [2. Architectural Patterns -- Backend](#2-architectural-patterns----backend)
  - [2.1 Controller-Service-Repository Layering](#21-controller-service-repository-layering)
  - [2.2 Dual-ORM Repository Pattern](#22-dual-orm-repository-pattern)
  - [2.3 CQRS (Command/Query Separation)](#23-cqrs-commandquery-separation)
  - [2.4 Guard/Interceptor/Pipe Pipeline](#24-guardinterceptorpipe-pipeline)
  - [2.5 Middleware Pipeline](#25-middleware-pipeline)
  - [2.6 Plugin System](#26-plugin-system)
  - [2.7 Three Coexisting Event Dispatch Mechanisms](#27-three-coexisting-event-dispatch-mechanisms)
  - [2.8 Configuration / Bootstrap Pattern](#28-configuration--bootstrap-pattern)
  - [2.9 Multi-Tenancy via Entity Hierarchy](#29-multi-tenancy-via-entity-hierarchy)
  - [2.10 Factory Pattern (Controllers)](#210-factory-pattern-controllers)
- [3. Architectural Patterns -- Frontend](#3-architectural-patterns----frontend)
  - [3.1 Component Architecture (Smart/Dumb Split)](#31-component-architecture-smartdumb-split)
  - [3.2 State Management (Akita)](#32-state-management-akita)
  - [3.3 Routing Pattern (Lazy Loading)](#33-routing-pattern-lazy-loading)
  - [3.4 Service Layer Pattern](#34-service-layer-pattern)
  - [3.5 HTTP Interceptor Chain](#35-http-interceptor-chain)
  - [3.6 Module Organization](#36-module-organization)
  - [3.7 Extension / Plugin System](#37-extension--plugin-system)
  - [3.8 Form Patterns](#38-form-patterns)
  - [3.9 Table / Grid Pattern](#39-table--grid-pattern)
- [4. Enterprise Integration Patterns](#4-enterprise-integration-patterns)
  - [4.1 Anti-Corruption Layer / Translator](#41-anti-corruption-layer--translator)
  - [4.2 Correlation Identifier / Entity Map](#42-correlation-identifier--entity-map)
  - [4.3 Publish-Subscribe](#43-publish-subscribe)
  - [4.4 Content-Based Router / Message Filter](#44-content-based-router--message-filter)
  - [4.5 Webhook Subscriber (Recipient List)](#45-webhook-subscriber-recipient-list)
  - [4.6 Event-Carried State Transfer](#46-event-carried-state-transfer)
  - [4.7 Polling Consumer](#47-polling-consumer)
  - [4.8 Service Gateway](#48-service-gateway)
  - [4.9 Protocol Bridge / Emulation](#49-protocol-bridge--emulation)
  - [4.10 Retry / Guaranteed Delivery](#410-retry--guaranteed-delivery)
  - [4.11 Token Refresh / OAuth State Machine](#411-token-refresh--oauth-state-machine)
  - [4.12 Inbound Webhook / Event-Driven Consumer](#412-inbound-webhook--event-driven-consumer)
  - [4.13 Throttling / Rate Limiter](#413-throttling--rate-limiter)
- [5. Design Patterns -- Well-Known (GoF and Beyond)](#5-design-patterns----well-known-gof-and-beyond)
  - [5.1 Strategy Pattern](#51-strategy-pattern)
  - [5.2 Observer Pattern](#52-observer-pattern)
  - [5.3 Decorator Pattern (Structural)](#53-decorator-pattern-structural)
  - [5.4 Template Method Pattern](#54-template-method-pattern)
  - [5.5 Singleton Pattern](#55-singleton-pattern)
  - [5.6 Builder Pattern](#56-builder-pattern)
  - [5.7 Facade Pattern](#57-facade-pattern)
  - [5.8 Proxy Pattern](#58-proxy-pattern)
  - [5.9 Command Pattern](#59-command-pattern)
  - [5.10 Chain of Responsibility](#510-chain-of-responsibility)
- [6. Design Patterns -- Custom / Project-Specific](#6-design-patterns----custom--project-specific)
  - [6.1 MultiORM Decorator Composition](#61-multiorm-decorator-composition)
  - [6.2 Tenant Entity Hierarchy](#62-tenant-entity-hierarchy)
  - [6.3 RequestContext CLS Pattern](#63-requestcontext-cls-pattern)
  - [6.4 PaginationFilterBaseComponent](#64-paginationfilterbasecomponent)
  - [6.5 DB-Dialect Adaptation](#65-db-dialect-adaptation)
  - [6.6 Desktop Offline Mode State Machine](#66-desktop-offline-mode-state-machine)
- [7. Cross-Component Patterns](#7-cross-component-patterns)
  - [7.1 Shared Contracts](#71-shared-contracts)
  - [7.2 Shared Constants](#72-shared-constants)
  - [7.3 Shared Enums as Cross-Tier Protocol](#73-shared-enums-as-cross-tier-protocol)
  - [7.4 Pagination Envelope](#74-pagination-envelope)
  - [7.5 Cross-Tab BroadcastChannel](#75-cross-tab-broadcastchannel)
  - [7.6 Electron IPC Channels](#76-electron-ipc-channels)
  - [7.7 TypeScript Path Aliases](#77-typescript-path-aliases)
  - [7.8 Nx Build DAG](#78-nx-build-dag)
  - [7.9 Shared Webpack Externals](#79-shared-webpack-externals)
  - [7.10 Multi-ORM Isolation Boundary](#710-multi-orm-isolation-boundary)
  - [7.11 Nx Module Boundaries](#711-nx-module-boundaries)
  - [7.12 Prettier / Commitlint / CSpell](#712-prettier--commitlint--cspell)
  - [7.13 MCP Enum Re-declaration](#713-mcp-enum-re-declaration)
- [8. Anti-Patterns and Inconsistencies](#8-anti-patterns-and-inconsistencies)
- [9. Summary](#9-summary)

---

## 1. Architectural Styles

### 1.1 Monorepo

**Description:** The entire platform lives in a single Git repository managed by Nx 21.5.1 + Lerna 8.1.9 + Yarn workspaces. Contains 12 deployable applications, 17 core libraries, and 38 plugins.

**Evidence:**

- Root `package.json` declares `workspaces` covering `apps/*`, `packages/*`, and `packages/plugins/*`
- `nx.json` at `/home/propolis/Workspaces/code/aa_codebase-exploration/ever-gauzy/nx.json` configures task caching, parallel execution (8 threads), and affected build base (`develop`)
- `lerna.json` at `/home/propolis/Workspaces/code/aa_codebase-exploration/ever-gauzy/lerna.json` with `useNx: true`
- `tsconfig.json` defines 65 TypeScript path aliases mapping every `@gauzy/*` package

**Scope:** Platform-wide

---

### 1.2 Modular Monolith

**Description:** The NestJS backend is structured as a modular monolith with ~145 domain modules in `packages/core/src/lib/`, each with its own module, controller, service, entity, and repository files. Modules are composed at runtime via NestJS dependency injection.

**Evidence:**

- ~145 directories under `packages/core/src/lib/`, each representing a bounded context (employee, time-tracking, tasks, invoices, etc.)
- Each module follows the NestJS `@Module()` pattern with explicit `imports`, `providers`, `controllers`, `exports`
- No inter-process communication between modules -- all calls are in-process via DI

**Scope:** Backend (NestJS API)

---

### 1.3 Plugin Architecture

**Description:** 38 plugins (21 backend + 17 frontend) extend the core platform. Backend plugins use the `@GauzyCorePlugin()` decorator with lifecycle hooks. Frontend plugins register routes and navigation items dynamically.

**Evidence:**

- Plugin framework: `packages/plugin/src/lib/plugin.ts` defines `@GauzyCorePlugin` decorator
- Plugin loader: `packages/plugin/src/lib/plugin.module.ts` -- `PluginModule.init()` dynamically loads plugins via `ModuleRef.get()`
- 20 plugins implement `IOnPluginBootstrap` / `IOnPluginDestroy` lifecycle hooks
- Frontend: `PageRouteRegistryService` and `addNavMenuItem()` allow runtime route/menu registration

**Scope:** Backend + Frontend

---

### 1.4 Layered Architecture

**Description:** The backend follows a three-layer pattern: Controller -> Service -> Repository. The frontend follows: Component -> Service -> HTTP Client.

**Evidence:**

- Backend: `CrudController<T>` -> `TenantAwareCrudService<T>` -> dual-ORM repositories (TypeORM + MikroORM)
- 110 controllers extend `CrudController<T>`, 133 services extend `TenantAwareCrudService<T>`
- Frontend: smart components delegate to injected services that wrap `HttpClient`

**Scope:** Platform-wide

---

### 1.5 Client-Server

**Description:** Clear separation between client applications (Angular SPA, Electron apps) and the NestJS API server communicating over HTTP REST.

**Evidence:**

- Angular SPA (`apps/gauzy`) communicates with API (`apps/api`) via HTTP at `localhost:4200` -> `localhost:3000`
- Desktop apps can connect to either embedded local API or remote Gauzy server
- MCP clients connect to MCP server via JSON-RPC over HTTP/SSE or WebSocket

**Scope:** Platform-wide

---

### 1.6 Three-Tier Architecture

**Description:** Presentation tier (Angular/Electron), application tier (NestJS), and data tier (PostgreSQL/MySQL/SQLite).

**Evidence:**

- Frontend: Angular SPA + Electron apps
- Application: NestJS API with ~219 controllers
- Data: Triple-ORM database module (`DatabaseModule`) initializing TypeORM, MikroORM, and Knex with support for PostgreSQL, MySQL, and SQLite

**Scope:** Platform-wide

---

### 1.7 Component-Based SPA

**Description:** The Angular frontend is built with reusable UI components, lazy-loaded feature modules, and a component hierarchy managed by Angular's change detection.

**Evidence:**

- 40+ lazy-loaded page modules via `loadChildren` in routing
- Nebular 16 component framework + Angular Material 20 + Bootstrap 4
- `@gauzy/ui-core` contains 7 sub-libraries of shared components

**Scope:** Frontend (Angular)

---

### 1.8 Event-Driven (Internal / In-Process)

**Description:** Three independent event dispatch mechanisms operate within the backend, all in-process (no external message broker).

**Evidence:**

- NestJS CQRS `EventBus` -- 14 `@EventsHandler` implementations
- Custom RxJS `EventBus` at `packages/core/src/lib/event-bus/event-bus.ts` -- 5 event types, 32 publish sites, 5+ subscribers
- TypeORM entity subscribers -- 62 `@EventSubscriber()` classes

**Scope:** Backend

---

### 1.9 CQRS (Partial)

**Description:** Write operations use CQRS commands (~208 handlers), but reads go directly to services. No separate read/write data stores.

**Evidence:**

- ~208 command handlers in `packages/core/` and `packages/plugins/`
- ~82 query handlers (less consistently used)
- All commands and queries share the same database
- No event sourcing

**Scope:** Backend

---

### 1.10 Multi-Tenancy

**Description:** All data is tenant-isolated via entity inheritance hierarchy (`TenantBaseEntity` -> `TenantOrganizationBaseEntity`) with automatic tenant ID injection from request context.

**Evidence:**

- `TenantBaseEntity` at `packages/core/src/lib/core/entities/tenant-base.entity.ts` -- 14 entities extend directly
- `TenantOrganizationBaseEntity` at `packages/core/src/lib/core/entities/tenant-organization-base.entity.ts` -- 130 entities extend it
- `TenantAwareCrudService` auto-injects `tenantId` from `RequestContext` -- 133 services

**Scope:** Backend

---

### 1.11 Dual-ORM Abstraction

**Description:** Custom composite decorators (`@MultiORMEntity`, `@MultiORMColumn`, etc.) apply both TypeORM and MikroORM decorators to single entity definitions. Runtime ORM selection via `switch(this.ormType)`.

**Evidence:**

- 9 MultiORM decorator types in `packages/core/src/lib/core/decorators/entity/`
- 150+ entity files use these decorators
- Every service branches on `MultiORMEnum.TypeORM` / `MultiORMEnum.MikroORM` at runtime

**Scope:** Backend (entities and services)

---

## 2. Architectural Patterns -- Backend

### 2.1 Controller-Service-Repository Layering

**Description:** The core backend pattern. Abstract base classes provide standardized CRUD operations with 8 endpoints per controller.

**Implementation:**

| Layer | Base Class | Subclass Count | File |
|-------|-----------|----------------|------|
| Controller | `CrudController<T>` | 110 | `packages/core/src/lib/core/crud/crud.controller.ts` |
| Controller (factory) | `CrudFactory<T>()` | 7 | `packages/core/src/lib/core/crud/crud.factory.ts` |
| Service | `CrudService<T>` | 12 | `packages/core/src/lib/core/crud/crud.service.ts` |
| Service (tenant-aware) | `TenantAwareCrudService<T>` | 133 | `packages/core/src/lib/core/crud/tenant-aware-crud.service.ts` |
| Repository (TypeORM) | `Repository<T>` | ~150 | Per-entity in `repository/type-orm-*.repository.ts` |
| Repository (MikroORM) | `MikroOrmBaseEntityRepository<T>` | ~150 | Per-entity in `repository/mikro-orm-*.repository.ts` |

`CrudController<T>` provides 9 standard CRUD endpoints: `count`, `getAll` (pagination), `findAll`, `findById`, `create`, `update`, `delete`, `softDelete`, `softRecover`.

`TenantAwareCrudService<T>` auto-injects `tenantId` and optionally `employeeId` from `RequestContext` into all queries.

---

### 2.2 Dual-ORM Repository Pattern

**Description:** Every domain entity has paired TypeORM and MikroORM repository implementations. Services accept both and branch at runtime.

**Implementation:**

- **TypeORM:** `TypeOrmXxxRepository extends Repository<T>` with `@InjectRepository(T)`
- **MikroORM:** `MikroOrmXxxRepository extends MikroOrmBaseEntityRepository<T>` with `EntityManager`
- **Service branching:** `switch(this.ormType) { case MultiORMEnum.TypeORM: ... case MultiORMEnum.MikroORM: ... }`
- **Query builder abstraction:** `multiORMCreateQueryBuilder()` factory at `packages/core/src/lib/core/orm/query-builder/query-builder.factory.ts`

**Files:**

- Example: `packages/core/src/lib/user/repository/type-orm-user.repository.ts`
- Example: `packages/core/src/lib/user/repository/mikro-orm-user.repository.ts`

---

### 2.3 CQRS (Command/Query Separation)

**Description:** Write operations are encapsulated as Command objects and dispatched via `CommandBus.execute()`. ~208 command handlers and ~82 query handlers.

**Implementation:**

- Command: immutable data object implementing `ICommand`
- Handler: `@CommandHandler(SomeCommand)` implementing `ICommandHandler<SomeCommand>`
- Dispatch: `this.commandBus.execute(new SomeCommand(...))`
- Event handlers (fire-and-forget): 14 `@EventsHandler` implementations

**Key files:**

- `packages/core/src/lib/time-tracking/timer/commands/handlers/start-timer.handler.ts`
- `packages/core/src/lib/tasks/commands/handlers/task-create.handler.ts`
- `packages/plugins/integration-github/src/lib/github/commands/handlers/task.update-or-create.handler.ts`

---

### 2.4 Guard/Interceptor/Pipe Pipeline

**Description:** NestJS request pipeline with guards (authentication, authorization, feature flags), interceptors (transforms, error handling, caching), and pipes (validation, transformation).

**Implementation:**

- **Global AuthGuard** applied to all routes, overridable with `@Public()` decorator
- **Permission guards:** Check `PermissionsEnum` values from `@Permissions()` metadata against `RequestContext`
- **Role guards:** Check `RolesEnum` values from `@Roles()` metadata
- **Feature flag guards:** Check `@FeatureFlag()` metadata against Unleash/database toggles
- **Validation pipes:** `AbstractValidationPipe` with DTO-based validation via `class-validator`

**Key files:**

- `packages/core/src/lib/shared/guards/permission.guard.ts`
- `packages/core/src/lib/shared/guards/role.guard.ts`
- `packages/core/src/lib/shared/guards/feature-flag.guard.ts`
- `packages/core/src/lib/core/crud/crud.factory.ts` -- validation pipe integration

---

### 2.5 Middleware Pipeline

**Description:** Express/NestJS middleware for cross-cutting concerns applied before the guard/interceptor pipeline.

**Implementation:**

- PostHog analytics middleware (`packages/plugins/posthog/src/lib/posthog-request.middleware.ts`) -- captures every API request
- Trace ID middleware for distributed tracing
- CORS, Helmet (production), body parsing (50MB limit), cookie parser, session middleware

**Key file:** `packages/core/src/lib/bootstrap/index.ts`

---

### 2.6 Plugin System

**Description:** `@GauzyCorePlugin()` decorator extends NestJS `@Module()` with plugin metadata and lifecycle hooks.

**Implementation:**

- `@GauzyCorePlugin({ imports, controllers, providers, entities, subscribers })` at `packages/plugin/src/lib/plugin.ts`
- `PluginModule.init()` dynamically loads all registered plugins at `packages/plugin/src/lib/plugin.module.ts`
- Lifecycle hooks: `IOnPluginBootstrap.onPluginBootstrap()` and `IOnPluginDestroy.onPluginDestroy()`
- 20 plugins implement lifecycle hooks

**Key files:**

- `packages/plugins/integration-ai/src/lib/integration-ai.plugin.ts`
- `packages/plugins/jitsu-analytics/src/lib/jitsu-analytics.plugin.ts`
- `packages/plugins/integration-zapier/src/lib/integration-zapier.plugin.ts`

---

### 2.7 Three Coexisting Event Dispatch Mechanisms

**Description:** The backend has three independent event systems that operate without coordination.

**Implementation:**

| System | Mechanism | Count | Usage |
|--------|-----------|-------|-------|
| NestJS CQRS EventBus | `EventBus.publish()` + `@EventsHandler()` | 14 handlers | Cross-plugin side effects (Zapier, Make.com, activity logging, mentions) |
| Custom RxJS EventBus | `Subject<BaseEvent>` + `ofType()` filtering | 5 event types, 32 publish sites, 5+ subscribers | Integration event routing (GitHub, AI), account registration |
| TypeORM Entity Subscribers | `@EventSubscriber()` lifecycle hooks | 62 subscribers | Entity-level side effects (audit, Jitsu analytics, thumbnails) |

**Key files:**

- `packages/core/src/lib/event-bus/event-bus.ts` -- RxJS EventBus
- `packages/core/src/lib/core/entities/subscribers/base-entity-event.subscriber.ts` -- Entity subscriber base

---

### 2.8 Configuration / Bootstrap Pattern

**Description:** Single centralized `bootstrap()` function orchestrating all application startup.

**Implementation:**

- `bootstrap()` at `packages/core/src/lib/bootstrap/index.ts`
- Configures: `NestFactory.create()`, global prefix `/api`, 50MB body limit, Helmet (prod), CORS, Redis sessions, global `AuthGuard`, Swagger docs, entity registration, auto-seeding
- All app-level entry points delegate to this: `apps/api/src/main.ts` calls `bootstrap(pluginConfig)`
- Environment loading order: `.env` (highest, override) -> `.env.local` (fallback)

---

### 2.9 Multi-Tenancy via Entity Hierarchy

**Description:** Six-level entity hierarchy enforcing multi-tenancy at the data model level.

**Implementation:**

```
Model                              (dynamic property assignment)
  -> SoftDeletableBaseEntity       (deletedAt)
    -> AccessTimestamps            (createdAt, updatedAt)
      -> BaseEntityActionByUser    (createdByUser, updatedByUser, deletedByUser)
        -> BaseEntity              (id: UUID, isActive, isArchived)
          -> TenantBaseEntity      (tenant, tenantId)
            -> TenantOrganizationBaseEntity (organization, organizationId)
```

**Key files:**

- `packages/core/src/lib/core/entities/base.entity.ts` -- lines 18-201
- `packages/core/src/lib/core/entities/tenant-base.entity.ts` -- lines 10-27
- `packages/core/src/lib/core/entities/tenant-organization-base.entity.ts` -- lines 10-33

---

### 2.10 Factory Pattern (Controllers)

**Description:** Runtime controller class generation via factory functions for dynamic routing.

**Implementation:**

- `CrudFactory<T>()` generates controller classes with DTO-based validation -- 7 controllers use it
- `getControllerClass()` in Jira integration generates controllers with configurable paths at `packages/plugins/integration-jira/src/lib/jira.controller.ts`
- GitHub Probot uses `ProbotDiscovery` for dynamic webhook handler mounting

---

## 3. Architectural Patterns -- Frontend

### 3.1 Component Architecture (Smart/Dumb Split)

**Description:** Page-level "smart" components managing state and data fetching, delegating display to presentational "dumb" components.

**Implementation:**

- Smart components (page-level): inject services, manage subscriptions, handle routing
- Dumb components (shared): `@Input()`/`@Output()` only, pure display
- 40+ page modules in `apps/gauzy/src/app/pages/`
- 7 sub-libraries of shared components in `packages/ui-core/`

---

### 3.2 State Management (Akita)

**Description:** Akita stores for global application state with persistence.

**Implementation:**

- Central `Store` facade at `packages/ui-core/core/src/lib/services/store/store.service.ts` (669 lines) wrapping `AppStore` + `PersistStore`
- `persistState({ key: '_gauzyStore' })` for local persistence
- Domain-specific stores for employees, teams, projects, timesheets
- Production: `enableAkitaProdMode()`

---

### 3.3 Routing Pattern (Lazy Loading)

**Description:** Comprehensive lazy loading with 150+ `loadChildren` dynamic imports.

**Implementation:**

- 6 `RouterModule.forRoot()` registrations and 104 `RouterModule.forChild()` registrations
- `pages-routing.module.ts` at `apps/gauzy/src/app/pages/pages-routing.module.ts` (651 lines) with all routes using `loadChildren`
- Route `data.selectors` for UI filter configuration
- `PageRouteRegistryService` for dynamic plugin-driven route registration at runtime

---

### 3.4 Service Layer Pattern

**Description:** Angular services as the data access layer wrapping `HttpClient` with domain-specific methods.

**Implementation:**

- Services injected into components via constructor injection
- HTTP calls via Angular `HttpClient` with RxJS observable chains
- Base URL injection via `API_PREFIX` interceptor
- Domain services: `EmployeesService`, `TasksService`, `OrganizationProjectsService`, etc.

---

### 3.5 HTTP Interceptor Chain

**Description:** 6 interceptors in the web app forming a request/response transformation chain.

**Implementation:**

| Order | Interceptor | Purpose | File |
|-------|------------|---------|------|
| 1 | API Interceptor | Prepend API base URL | `packages/ui-core/core/src/lib/interceptors/api.interceptor.ts` |
| 2 | Token Interceptor | Inject JWT Bearer token | `packages/ui-core/core/src/lib/interceptors/token.interceptor.ts` |
| 3 | Language Interceptor | Inject Accept-Language header | `packages/ui-core/core/src/lib/interceptors/language.interceptor.ts` |
| 4 | Tenant Interceptor | Inject Tenant-Id and Organization-Id headers | `packages/ui-core/core/src/lib/interceptors/tenant.interceptor.ts` |
| 5 | HubStaff Token Interceptor | Inject HubStaff Bearer token | `packages/ui-core/core/src/lib/interceptors/hubstaff-token-interceptor.ts` |
| 6 | Auth Refresh Interceptor | Handle 401 with token refresh + request queuing | `packages/ui-core/core/src/lib/interceptors/auth-refresh.interceptor.ts` |

Desktop timer adds 4 more: server error (retry), unauthorized, timeout, organization, activity-watch.

---

### 3.6 Module Organization

**Description:** Feature modules encapsulating related components, services, and routing.

**Implementation:**

- Each page module is a self-contained Angular module with its own routing
- Shared modules in `packages/ui-core/shared/` export reusable components
- Core module in `packages/ui-core/core/` provides singleton services
- Plugin modules register dynamically via `PageRouteRegistryService`

---

### 3.7 Extension / Plugin System

**Description:** Frontend plugins extend the application at runtime by registering routes, navigation items, and sidebar widgets.

**Implementation:**

- `PageRouteRegistryService.registerPageRoute()` for dynamic route registration at `packages/ui-core/core/src/lib/services/page/page-route-registry.service.ts`
- `addNavMenuSection()` and `addNavMenuItem()` via `provideAppInitializer()` at `packages/ui-core/core/src/lib/extension/add-nav-menu-item.ts`
- `registerSidebarWidget()` for sidebar extensions
- 17 frontend plugins use these extension points

---

### 3.8 Form Patterns

**Description:** Angular Reactive Forms with FormBuilder, FormGroup/FormArray, and custom validators.

**Implementation:**

- Reactive Forms via `FormBuilder` for complex forms (employee profile, invoice creation, project settings)
- Template-driven forms (`ngModel`) in simpler cases
- Custom form validation with `class-validator` DTOs (mirroring backend validation)

---

### 3.9 Table / Grid Pattern

**Description:** Standardized data table component used across 109 files.

**Implementation:**

- `angular2-smart-table` component for paginated, sortable, filterable data grids
- Custom column renderers for specialized display (avatars, badges, actions)
- `PaginationFilterBaseComponent` base class (56 subclasses) standardizing pagination state
- Server-side pagination via `IPagination<T>` API responses

**Key file:** `packages/ui-core/shared/src/lib/smart-data-layout/pagination/pagination-filter-base.component.ts`

---

## 4. Enterprise Integration Patterns

### 4.1 Anti-Corruption Layer / Translator

**Catalogue reference:** DDD (Evans) "Anti-Corruption Layer"; Hohpe/Woolf "Message Translator"

**Problem it solves:** Prevents external system data models (GitHub, HubStaff, Upwork) from corrupting the internal Gauzy domain model.

**Implementation:** Two-layer transformation:

- **Layer 1 -- Per-integration translators:** Each integration plugin transforms external data to Gauzy entities
  - GitHub: `GithubSyncService.mapIssuePayload()` at `packages/plugins/integration-github/src/lib/github/github-sync.service.ts`:419-517
  - HubStaff: `HubstaffService.syncTasks()` at `packages/plugins/integration-hubstaff/src/lib/hubstaff.service.ts`:592-640
  - Upwork: `UpworkService` wraps the Upwork SDK router classes
- **Layer 2 -- Centralized `IntegrationMapSync*` handlers** that create/update Gauzy entities from normalized data:
  - 10 sync handlers in `packages/core/src/lib/integration-map/commands/handlers/` covering Task, Issue, Project, Organization, Label, Screenshot, Activity, TimeLog, TimeSlot, and generic Entity sync

**External systems:** GitHub, HubStaff, Upwork

**Usage:** Very high. Every integration uses at least some of the 10 `IntegrationMapSync*` handlers.

---

### 4.2 Correlation Identifier / Entity Map

**Catalogue reference:** Hohpe/Woolf "Correlation Identifier"; Fowler "Identity Map"

**Problem it solves:** Correlates external entity IDs (`sourceId`) with internal Gauzy IDs (`gauzyId`) to determine create vs. update during synchronization.

**Implementation:** `IntegrationMap` entity at `packages/core/src/lib/integration-map/integration-map.entity.ts`

Key fields: `entity` (IntegrationEntity enum), `sourceId` (external ID), `gauzyId` (Gauzy ID), `integrationId` (which integration tenant).

Every sync handler follows: look up existing mapping -> if found, update -> if not found, create entity and create mapping.

**External systems:** All integrations

**Usage:** Extremely high. Central data structure of the entire integration framework.

---

### 4.3 Publish-Subscribe

**Catalogue reference:** Hohpe/Woolf "Publish-Subscribe Channel"

**Problem it solves:** Decouples event producers from consumers so new integrations can subscribe without modifying producers.

**Implementation:** Two independent pub-sub systems:

- **NestJS CQRS EventBus:** `EventBus.publish()` + `@EventsHandler()`. Timer events flow to Zapier (2 handlers) and Make.com (3 handlers).
- **Custom RxJS EventBus:** `Subject<BaseEvent>` + `ofType()` filtering. `GithubEventSubscriber` subscribes to `IntegrationEvent` and `TaskEvent`. `IntegrationAIEventSubscriber` subscribes to `ScreenshotEvent`.

**External systems:** Zapier, Make.com, GitHub, Gauzy AI

**Usage:** Very high. 5+ CQRS event handlers, 5+ RxJS subscribers, 32 `eventBus.publish()` call sites.

---

### 4.4 Content-Based Router / Message Filter

**Catalogue reference:** Hohpe/Woolf "Content-Based Router"

**Problem it solves:** Routes events from a shared channel to specific handlers based on event content.

**Implementation:**

- **Type-based routing:** `eventBus.ofType(EventClass)` at `packages/core/src/lib/event-bus/event-bus.ts`:37-42 -- filters by constructor identity
- **Content-based filtering:** `GithubEventSubscriber` adds `filter((event) => event.entity.integration.provider === IntegrationEnum.GITHUB)`
- **Entity setting-based routing:** `HubstaffService.autoSync()` uses `switch(setting.entity)` to route sync operations

**External systems:** All integrations

---

### 4.5 Webhook Subscriber (Recipient List)

**Catalogue reference:** Hohpe/Woolf "Observer" + "Recipient List"

**Problem it solves:** External automation platforms need real-time event notifications via HTTP callbacks.

**Implementation:**

- **Zapier:** `ZapierWebhookService` at `packages/plugins/integration-zapier/src/lib/zapier-webhook.service.ts` -- subscriber registry with fan-out delivery. Individual failures are swallowed (`catchError` returns `of(null)`).
- **Make.com:** `WebhookService` at `packages/plugins/integration-make-com/src/lib/webhook.service.ts` -- single configured endpoint per tenant (not a subscriber list).

**External systems:** Zapier, Make.com

---

### 4.6 Event-Carried State Transfer

**Catalogue reference:** Martin Fowler "Event-Carried State Transfer"

**Problem it solves:** Receiving systems need enough data to act without callback queries.

**Implementation:** Events carry full entity state (not just IDs):

- Zapier: `ZapierTimerStartedHandler` passes `event.timeLog` (full `ITimeLog` object)
- Make.com: `TimerStartedHandler` passes `event.timeLog` as payload

**External systems:** Zapier, Make.com

---

### 4.7 Polling Consumer

**Catalogue reference:** Hohpe/Woolf "Polling Consumer"

**Problem it solves:** External systems don't push all entity types in real-time.

**Implementation:**

- **HubStaff (pure pull):** `HubstaffService.autoSync()` at `packages/plugins/integration-hubstaff/src/lib/hubstaff.service.ts`:1433-1535 -- pulls organizations, projects, activities with paginated API calls
- **GitHub (hybrid):** `GithubSyncService.autoSyncGithubIssues()` for bulk pull; Probot webhooks for real-time
- No `setInterval` or `@Cron` in integration plugins -- polling is user-initiated

**External systems:** HubStaff (pure pull), GitHub (hybrid pull + push)

---

### 4.8 Service Gateway

**Catalogue reference:** Hohpe/Woolf "Messaging Gateway"; Fowler "Service Gateway"

**Problem it solves:** Centralized management of integration instances, settings, and entity mappings.

**Implementation:** Integration framework in `packages/core/src/lib/integration*/`:

- `IntegrationTenantService` -- per-tenant integration instances
- `IntegrationSettingService` -- OAuth tokens, client IDs, webhook URLs
- `IntegrationMapService` -- central correlation identifier store
- `IntegrationEntitySetting` -- configures which entity types to sync

All plugins delegate via CQRS commands: `IntegrationTenantUpdateOrCreateCommand`, `IntegrationMapSyncEntityCommand`, etc.

**Note:** No centralized API gateway proxy -- each plugin has its own HTTP client. The "gateway" is at the data/configuration level.

---

### 4.9 Protocol Bridge / Emulation

**Catalogue reference:** Hohpe/Woolf "Channel Adapter"

**Problem it solves:** Allows WakaTime IDE plugins to send data to Gauzy without client-side changes.

**Implementation:** `WakatimeController` at `packages/plugins/integration-wakatime/src/lib/wakatime.controller.ts`

- Implements WakaTime API at `/v1/users/current/wakatime`
- Emulates: `GET /summaries`, `POST /heartbeats.bulk` (HTTP 202), `POST /heartbeats`
- External interface matches WakaTime's API contract exactly; internal processing uses Gauzy's domain model

**External systems:** WakaTime-compatible IDE plugins (VS Code, JetBrains, etc.)

---

### 4.10 Retry / Guaranteed Delivery

**Catalogue reference:** Hohpe/Woolf "Guaranteed Delivery"

**Problem it solves:** Desktop apps must deliver API calls even with unreliable networks.

**Implementation:** `DesktopQueue` at `packages/desktop-activity/src/lib/desktop-queue.ts`

- 6 persistent queues (3 primary + 3 retry), SQLite-backed via `QueueStore`
- Retry queues: **20 max retries** with **15-second delay**
- Online/offline awareness: worker polls every 15 seconds; queues pause/resume based on connectivity
- Additional: `ServerErrorInterceptor` with `retry(1)` for HTTP requests

---

### 4.11 Token Refresh / OAuth State Machine

**Catalogue reference:** OAuth 2.0 (RFC 6749)

**Problem it solves:** Integration OAuth tokens expire and must be refreshed transparently.

**Implementation:**

- **HubStaff (backend):** `HubstaffService.refreshToken()` -- posts to HubStaff token endpoint, updates stored settings
- **HubStaff (frontend):** `HubstaffTokenInterceptor` -- "serialize refresh" pattern with `BehaviorSubject` to queue concurrent 401 requests
- **Upwork:** `UpworkService.getAccessTokenSecretPair()` -- full OAuth 1.0a dance; tokens "live forever"
- **GitHub:** Octokit App SDK handles installation token refresh automatically

**External systems:** HubStaff (OAuth2), Upwork (OAuth 1.0a), GitHub (App JWT)

---

### 4.12 Inbound Webhook / Event-Driven Consumer

**Catalogue reference:** Hohpe/Woolf "Event-Driven Consumer"

**Problem it solves:** Receive real-time notifications from external systems.

**Implementation:**

- **GitHub (Probot):** `GitHubHooksController` at `packages/plugins/integration-github/src/lib/github/github.hooks.controller.ts` -- custom `@Hook(['event.type'])` decorator, 5 event handlers (installation.deleted, issues.opened/edited/labeled/unlabeled), bot guard prevents infinite loops
- **Jira:** `getControllerClass()` factory at `packages/plugins/integration-jira/src/lib/jira.controller.ts` -- webhook events and lifecycle callbacks (installed, uninstalled). **Note:** Handlers are stubbed with `console.log` and TODO comments.

**External systems:** GitHub (fully implemented), Jira (scaffolded/incomplete)

---

### 4.13 Throttling / Rate Limiter

**Catalogue reference:** Nygard "Stability Patterns"

**Problem it solves:** Respects external API rate limits during bulk sync.

**Implementation:** `GithubSyncService.syncingGithubIssues()` at `packages/plugins/integration-github/src/lib/github/github-sync.service.ts`:304

- `await sleep(delay)` between issue syncs: 100ms for auto-sync, 0ms for manual sync
- Pagination (100 per page) acts as implicit throttling

---

## 5. Design Patterns -- Well-Known (GoF and Beyond)

### 5.1 Strategy Pattern

**Category:** Behavioural | **Instance count:** ~28

**Problem it solves:** Allows interchangeable algorithms behind a common interface.

**Instances:**

| Family | Count | Key Files |
|--------|-------|-----------|
| Desktop update strategies | 4 (abstract + 3 concrete) | `packages/desktop-lib/src/lib/strategies/abstracts/update-strategy.ts` |
| Desktop download strategies | 3 (abstract + 3 concrete) | `packages/desktop-lib/src/lib/strategies/abstracts/download-strategy.ts` |
| Desktop database providers | 5 (abstract + 4 concrete) | `packages/desktop-lib/src/lib/offline/databases/provider-factory.ts` |
| File storage providers | 6 providers | `packages/core/src/lib/core/file-storage/file-storage.ts`:67-95 |
| Passport auth strategies | 9 providers | `packages/auth/src/lib/google.strategy.ts` (and 8 others) |
| Network connectivity states | 3 concrete + context | `packages/desktop-lib/src/lib/contexts/network-state-manager.ts` |

---

### 5.2 Observer Pattern

**Category:** Behavioural | **Instance count:** ~73

**Problem it solves:** One-to-many notifications when state changes.

**Instances:**

| Family | Count | Key Files |
|--------|-------|-----------|
| Custom RxJS EventBus | 1 | `packages/core/src/lib/event-bus/event-bus.ts` |
| Node.js EventEmitter subclasses | 8 | `KeyboardMouse`, `PluginEventManager`, `TranslateEventManager`, `ErrorEventManager`, `DesktopActiveWindow`, `DesktopOfflineModeHandler`, `DesktopServer`, `SessionMonitor` |
| BroadcastChannel (cross-tab) | 1 | `packages/ui-core/core/src/lib/services/workspace/workspace-sync.service.ts` |
| TypeORM entity subscribers | 62 | `packages/core/src/lib/core/entities/subscribers/base-entity-event.subscriber.ts` |

---

### 5.3 Decorator Pattern (Structural)

**Category:** Structural | **Instance count:** ~14

**Problem it solves:** Attaches additional responsibilities dynamically without altering the interface.

**Instances:**

| Family | Count | Key Files |
|--------|-------|-----------|
| CDN update decorators | 3 (1 abstract + 2 concrete) | `packages/desktop-lib/src/lib/decorators/abstracts/base-cdn-decorator.ts` |
| Dialog decorators | 8 (1 abstract + 7 concrete) | `packages/desktop-lib/src/lib/decorators/abstracts/base-desktop-dialog-decorator.ts` |
| Power manager decorators | 3 (1 abstract + 2 concrete) | `packages/desktop-lib/src/lib/decorators/abstracts/base-power-manager-decorator.ts` |

---

### 5.4 Template Method Pattern

**Category:** Behavioural | **Instance count:** ~62

**Problem it solves:** Defines the skeleton of an algorithm in a base class, deferring steps to subclasses.

**Primary instance:** `EntityEventSubscriber` defines 7 `protected abstract` lifecycle methods that 59 subscriber subclasses override.

- Abstract base: `packages/core/src/lib/core/entities/subscribers/entity-event.subscriber.ts` (7 abstract methods)
- Default implementations: `packages/core/src/lib/core/entities/subscribers/base-entity-event.subscriber.ts` (empty defaults)
- 59 concrete subscriber subclasses across `packages/core/` and `packages/plugins/`

**Other instances:**

- `InstallationValidator` with `protected abstract doValidate()` -- Chain of Responsibility + Template Method hybrid
- `BaseWorkspaceAuthComponent` with `protected abstract handleConfirmationResponse()`

---

### 5.5 Singleton Pattern

**Category:** Creational | **Instance count:** 19+ explicit

**Implementations (explicit `private static _instance` / `getInstance()`):**

| Singleton | File |
|-----------|------|
| `ProviderFactory` | `packages/desktop-lib/src/lib/offline/databases/provider-factory.ts` |
| `BetterSqliteProvider` | `packages/desktop-lib/src/lib/offline/databases/better-sqlite-provider.ts` |
| `SqliteProvider`, `PostgresProvider`, `MysqlProvider` | Same directory |
| `DesktopOfflineModeHandler` | `packages/desktop-lib/src/lib/offline/desktop-offline-mode-handler.ts` |
| `PluginEventManager` | `packages/desktop-lib/src/lib/plugin-system/events/plugin-event.manager.ts` |
| `PluginManager` | `packages/desktop-lib/src/lib/plugin-system/data-access/plugin-manager.ts` |
| `WindowManager` | `packages/desktop-core/src/lib/window-manager/concretes/window.manager.ts` |
| `GauzyApiClient` | `packages/mcp-server/src/lib/common/api-client.ts` |
| `AuthManager` | `packages/mcp-server/src/lib/common/auth-manager.ts` |
| `SecurityLogger` | `packages/mcp-server/src/lib/common/security-logger.ts` |
| `SessionManager` | `packages/mcp-server/src/lib/session/session-manager.ts` |
| `ConfigManager` | `packages/auth/src/lib/mcp/utils/config-manager.ts` |
| `KeyboardMouseActivityStores` | `packages/desktop-activity/src/lib/kb-mouse-activity-stores.ts` |
| `KeyboardMouseEventCounter` | `packages/desktop-activity/src/lib/kb-mouse-event-counter.ts` |
| `ActivityWindow` | `packages/desktop-activity/src/lib/activity-window.ts` |
| `KbMouseTimer` | `packages/desktop-activity/src/lib/kb-mouse-timer.ts` |
| `KbMouseActivityPool` | `packages/desktop-activity/src/lib/kb-mouse-activity-pool.ts` |

Additionally, all Angular `providedIn: 'root'` services and NestJS `@Injectable()` singleton-scope services are framework-level singletons.

---

### 5.6 Builder Pattern

**Category:** Creational | **Instance count:** 12

| Builder | File | Purpose |
|---------|------|---------|
| `InstallationValidationChainBuilder` | `packages/desktop-ui-lib/.../installation-validation-chain.builder.ts` | Plugin validation chains |
| `PluginFormDataBuilder` | `packages/desktop-ui-lib/.../builders/form-data.builder.ts` | Plugin upload FormData |
| `PluginSubscriptionPlanBuilder` | `packages/plugins/registry/.../plugin-subscription-plan.entity.ts` | Subscription plan entities |
| `ResponseBuilder` (MCP auth) | `packages/auth/src/lib/mcp/utils/response-builder.ts` | HTTP responses |
| `ResponseBuilder` (MCP server) | `packages/mcp-server/src/lib/common/auth-types.ts` | Auth responses |
| `NavMenuBuilderService` | `packages/ui-core/core/src/lib/services/nav-builder/nav-menu-builder.service.ts` | Dynamic navigation menus |
| `DateRangePickerBuilderService` | `packages/ui-core/core/src/lib/services/selector-builder/date-range-picker-builder.service.ts` | Date picker state |
| `SelectorBuilderService` | `packages/ui-core/core/src/lib/services/selector-builder/selector-builder.service.ts` | Selector configurations |
| `NavigationBuilderService` | `packages/ui-core/core/src/lib/services/navigation-builder/navigation-builder.service.ts` | Navigation trees |
| `SubscriptionPlanFormBuilderService` | `packages/desktop-ui-lib/.../subscription-plan-form-builder.service.ts` | Reactive forms |
| `MikroOrmQueryBuilder` | `packages/core/src/lib/core/orm/query-builder/mikro-orm-query-builder.ts` | Query construction |
| `TypeOrmQueryBuilder` | `packages/core/src/lib/core/orm/query-builder/typeorm-query-builder.ts` | Query construction |

---

### 5.7 Facade Pattern

**Category:** Structural | **Instance count:** 4 explicit + 145 implicit

**Explicit facades:**

| Facade | File |
|--------|------|
| `PluginUserAssignmentFacade` | `packages/desktop-ui-lib/.../facades/plugin-user-assignment.facade.ts` |
| `UserManagementFacade` | `packages/desktop-ui-lib/.../facades/user-management.facade.ts` |
| `PluginSubscriptionAccessFacade` | `packages/desktop-ui-lib/.../+state/plugin-subscription-access.facade.ts` |
| `PluginSubscriptionFacade` | `packages/desktop-ui-lib/.../+state/plugin-subscription.facade.ts` |

**Implicit facades:** `CrudService<T>` acts as a facade over the dual-ORM repository system, hiding `switch(this.ormType)` branching logic. 145 services inherit this.

---

### 5.8 Proxy Pattern

**Category:** Structural | **Instance count:** ~19

| Proxy Type | Location |
|-----------|----------|
| Desktop reverse proxy | `packages/desktop-lib/src/lib/decorators/abstracts/base-reverse-proxy.ts` -- wraps `http-proxy` for embedded API |
| MCP API client | `packages/mcp-server/src/lib/common/api-client.ts` -- intercepts requests for auth injection, 401 handling |
| Angular HTTP interceptors | 17 interceptors act as proxies around HTTP requests (token injection, tenant headers, auth refresh) |

---

### 5.9 Command Pattern

**Category:** Behavioural | **Instance count:** ~208

CQRS Command objects are textbook GoF Command pattern. Each command is an immutable data object implementing `ICommand`; a separate handler processes it.

```typescript
// Example: packages/core/src/lib/time-tracking/timer/commands/start-timer.command.ts
export class StartTimerCommand implements ICommand {
    constructor(public readonly input: ITimerToggleInput) {}
}
```

Dispatched via `this.commandBus.execute(new StartTimerCommand(input))`.

---

### 5.10 Chain of Responsibility

**Category:** Behavioural | **Instance count:** 1 explicit + ~17 implicit

**Explicit:** Plugin installation validation chain at `packages/desktop-ui-lib/.../installation-validator.abstract.ts` with `setNext()` method and chain traversal.

**Implicit:**
- Angular HTTP interceptor chain (6 web + 10 desktop timer)
- NestJS guard chains (`@UseGuards(Guard1, Guard2, Guard3)`)
- NestJS middleware pipeline

---

## 6. Design Patterns -- Custom / Project-Specific

### 6.1 MultiORM Decorator Composition

**Problem it solves:** Write entity definitions once for both TypeORM and MikroORM.

**How it works:** Each `MultiORM*` function accepts a unified options object, normalizes it, and applies both ORM decorators.

**Key files:**

| Decorator | File |
|-----------|------|
| `MultiORMEntity` | `packages/core/src/lib/core/decorators/entity/entity.decorator.ts` |
| `MultiORMColumn` | `packages/core/src/lib/core/decorators/entity/column.decorator.ts` |
| `MultiORMManyToOne` | `packages/core/src/lib/core/decorators/entity/relations/many-to-one.decorator.ts` |
| `MultiORMOneToMany` | `packages/core/src/lib/core/decorators/entity/relations/one-to-many.decorator.ts` |
| `MultiORMManyToMany` | `packages/core/src/lib/core/decorators/entity/relations/many-to-many.decorator.ts` |
| `MultiORMOneToOne` | `packages/core/src/lib/core/decorators/entity/relations/one-to-one.decorator.ts` |
| Column index, embedded, virtual | Same directory |

Pattern at work (`MultiORMColumn`):
```typescript
return (target: any, propertyKey: string) => {
    TypeORMColumn({ type, ...options })(target, propertyKey);
    MikroORMColumn(parseMikroOrmColumnOptions({ type, options }))(target, propertyKey);
};
```

**Components using it:** Every entity in the codebase (~150+ files).

---

### 6.2 Tenant Entity Hierarchy

**Problem it solves:** Enforces multi-tenancy at the entity level with cascade deletes and audit tracking.

**Hierarchy:** See Section 2.9 above.

**Adoption:** 130 entities extend `TenantOrganizationBaseEntity`, 14 extend `TenantBaseEntity` directly.

---

### 6.3 RequestContext CLS Pattern

**Problem it solves:** Provides ambient request context (user, tenant, permissions, language) throughout the request lifecycle without explicit parameter passing.

**Implementation:** `RequestContext` at `packages/core/src/lib/core/context/request-context.ts` using `nestjs-cls`/`ClsService` for async context propagation.

Static methods: `currentUser()`, `currentTenantId()`, `currentEmployeeId()`, `hasPermission()`, `currentLanguage()`.

**Usage:** All 133 `TenantAwareCrudService` instances use `RequestContext.currentTenantId()` for automatic tenant filtering.

---

### 6.4 PaginationFilterBaseComponent

**Problem it solves:** Standardizes pagination state management across all paginated list pages.

**Implementation:** `PaginationFilterBaseComponent` at `packages/ui-core/shared/src/lib/smart-data-layout/pagination/pagination-filter-base.component.ts`

Provides: `activePage`, `totalItems`, `itemsPerPage`, `pagination$` (BehaviorSubject), `subject$` (refresh trigger), `_filters` (query state), `refreshPagination()`, `setPagination()`, `getPagination()`.

**Adoption:** 56 concrete page components extend this base.

---

### 6.5 DB-Dialect Adaptation

**Problem it solves:** Adapts SQL queries and migrations across PostgreSQL, MySQL, and SQLite.

**Two levels:**

1. **Runtime:** `prepareSQLQuery()` at `packages/core/src/lib/database/database.helper.ts` -- replaces double quotes with backticks for MySQL
2. **Migration-time:** 100+ migration files use `switch(queryRunner.connection.options.type)` with separate methods per dialect (`sqliteUpQueryRunner`, `postgresUpQueryRunner`, `mysqlUpQueryRunner`)

---

### 6.6 Desktop Offline Mode State Machine

**Problem it solves:** Manages online/offline state transitions for desktop apps with event notification.

**Implementation:** `DesktopOfflineModeHandler` at `packages/desktop-lib/src/lib/offline/desktop-offline-mode-handler.ts`

A Singleton + Observer + State Machine hybrid:
- **State:** `_isEnabled` boolean tracks online/offline
- **Transitions:** `connectivity()` probes API server and transitions to offline (`emit('offline')`) or restores (`emit('connection-restored')`)
- **Timer-based probing:** `trigger()` starts `setInterval` at 40-second intervals
- **Guard conditions:** `restore()` checks `_isEnabled` before transitioning, preventing redundant restores

---

## 7. Cross-Component Patterns

### 7.1 Shared Contracts

**Pattern:** `@gauzy/contracts` -- the single source of truth for all domain types.

**Scope:** **2,697 files** across ALL tiers import from it.

**Contents:** ~155 model/interface files defining every domain entity interface, input/filter types, and related enums. Entity hierarchy rooted in `IBaseEntityModel` -> `IBasePerTenantEntityModel` -> `IBasePerTenantAndOrganizationEntityModel`.

**Enforcement:** TypeScript compiler via path alias `"@gauzy/contracts": ["./packages/contracts/src/index.ts"]` in `tsconfig.json`.

**Exception:** MCP server does NOT import from `@gauzy/contracts` -- re-declares enums in Zod schemas (see 7.13).

**Key files:**
- `packages/contracts/src/lib/base-entity.model.ts`
- `packages/contracts/src/lib/core.model.ts`
- `packages/contracts/src/lib/employee.model.ts`

---

### 7.2 Shared Constants

**Pattern:** `@gauzy/constants` -- zero-dependency foundation package.

**Scope:** 39 files across backend, frontend, and desktop tiers.

**Contents:** 7 constant files: API defaults, AI config token, code lengths, GitHub sync tags, organization defaults, reflect-metadata keys, task defaults.

**Cross-component significance:** `reflect-metadata.ts` defines keys (`PUBLIC_METHOD_METADATA`, `ROLES_METADATA`, `PERMISSIONS_METADATA`, `FEATURE_METADATA`) used by both decorator definitions and guard implementations.

**Key file:** `packages/constants/src/lib/reflect-metadata.ts`

---

### 7.3 Shared Enums as Cross-Tier Protocol

**Pattern:** Shared enum values enforce consistent vocabulary across backend guards, frontend guards, and all UI components.

**Key enums:**

| Enum | Values | Cross-tier usage |
|------|--------|-----------------|
| `PermissionsEnum` | 233 values | Backend guards, frontend guards, UI components (281+ occurrences across 72 files) |
| `RolesEnum` | 8 roles | Backend auth, frontend auth, desktop auth |
| `TaskStatusEnum` | Open/In Progress/Done/etc. | Backend, frontend, desktop, plugins, MCP |
| `InvoiceStatusTypesEnum` | Draft/Sent/Viewed/Paid/etc. | Backend seeds/DTOs, frontend components |

**Enforcement:** TypeScript type checking -- wrong enum values produce compile-time errors.

---

### 7.4 Pagination Envelope

**Pattern:** Standard API response shape `IPagination<T> = { items: T[], total: number }`.

**Definition:** `packages/contracts/src/lib/core.model.ts`:21-31

**Supporting types:** `IPaginationInput` (limit, page), `IPaginationParam` (take, skip, order, where, withDeleted), `IListQueryInput<T>` (relations, findInput, where).

**Usage:** Backend controllers produce it; frontend services/components consume it. 30+ files across both tiers.

---

### 7.5 Cross-Tab BroadcastChannel

**Pattern:** Browser `BroadcastChannel` API for workspace operation sync across tabs.

**Implementation:** `WorkspaceSyncService` at `packages/ui-core/core/src/lib/services/workspace/workspace-sync.service.ts`

Channel name: `'gauzy-workspace-sync'`. Operations: CREATED, SWITCHED, SIGNIN, UPDATED, DELETED. Self-deduplication via `sessionStorage`-backed tab ID.

**Scope:** Frontend only.

---

### 7.6 Electron IPC Channels

**Pattern:** `ipcMain.on()`/`ipcMain.handle()` channel names for Electron renderer-to-main communication.

**Scope:** 209 registrations across 16 files.

**Issue:** Channel names are **hardcoded string literals** on both sides. No shared `IPC_CHANNELS` constant file exists. Channel names must be kept in sync manually.

**Key file:** `packages/desktop-lib/src/lib/desktop-ipc.ts`

---

### 7.7 TypeScript Path Aliases

**Pattern:** 65 path aliases in `tsconfig.json` mapping every `@gauzy/*` package to source entry points.

**Purpose:** Primary mechanism ensuring cross-package imports resolve correctly. Also documents the complete list of importable packages.

**Key file:** `tsconfig.json`:6-68

---

### 7.8 Nx Build DAG

**Pattern:** Nx `dependsOn: [^build]` configuration ensures shared libraries build before consuming applications.

**Configuration:** `nx.json`:137-188 -- all build targets have caching enabled. Parallelism: 8.

---

### 7.9 Shared Webpack Externals

**Pattern:** Common webpack externals configuration excluding ~70 optional dependencies from NestJS backend bundles.

**Key file:** `tools/build/webpack.config.js` (83 lines)

---

### 7.10 Multi-ORM Isolation Boundary

**Pattern:** MultiORM decorators and TypeORM/MikroORM imports are confined to backend code only.

**Boundary:** Used in `packages/core/src/lib/` (~170 files) and `packages/plugins/*/src/lib/` (~30 files). Zero usage in frontend, desktop, or MCP code.

**Desktop data access:** Uses Knex exclusively with its own independent migration system (40 Knex migrations), DAO layer, and provider factory. While desktop imports `@gauzy/contracts` for shared domain interfaces, it never imports ORM-related code.

---

### 7.11 Nx Module Boundaries

**Pattern:** ESLint `@nrwl/nx/enforce-module-boundaries` rule in `.eslintrc.json`.

**Configuration:** `sourceTag: "*"` depending on `"*"` -- effectively a **no-op** that enforces buildable dependency correctness but does NOT restrict which packages can depend on which. No layered tag-based enforcement exists.

---

### 7.12 Prettier / Commitlint / CSpell

**Pattern:** Code formatting, commit message, and spell checking enforcement.

- **Prettier:** `.prettierrc` -- 120-char lines, single quotes, tabs (width 4), trailing commas off
- **Commitlint:** `commitlint.config.js` -- `@commitlint/config-conventional` + `@commitlint/config-lerna-scopes`
- **CSpell:** `.cspell.json` -- 830+ custom dictionary words

**Enforcement:** Pre-commit hooks (Husky) and CI.

---

### 7.13 MCP Enum Re-declaration

**Pattern:** MCP server re-declares enum values in Zod schemas instead of importing from `@gauzy/contracts`.

**Files:** `packages/mcp-server/src/lib/input-schemas.ts`, `packages/mcp-server/src/lib/schema.ts`

**Reason:** "To avoid TypeScript compilation overhead from complex Zod schema type inference" (per file comment).

**Risk:** MCP enum values can drift from canonical contracts definitions since they are maintained independently.

---

## 8. Anti-Patterns and Inconsistencies

The following inconsistencies were observed during the pattern exploration. These are documented as observations, not recommendations.

### 8.1 Three Uncoordinated Event Systems

The backend has three independent event dispatch mechanisms (NestJS CQRS EventBus, custom RxJS EventBus, TypeORM entity subscribers) that operate without coordination. There is no documentation explaining when to use which system, and some events are published to multiple systems independently.

### 8.2 MCP Enum Drift Risk

The MCP server re-declares enum values in Zod schemas (`packages/mcp-server/src/lib/input-schemas.ts`) instead of importing from `@gauzy/contracts`. These declarations can drift from canonical values without compile-time detection.

### 8.3 Nx Module Boundaries No-Op

The `enforce-module-boundaries` rule is configured with `sourceTag: "*"` -> `"*"`, making it effectively unenforced. Any package can import from any other package without restriction.

### 8.4 Electron IPC Channel Strings

The 209 IPC channel registrations use hardcoded string literals on both main and renderer sides. No shared constants file exists, making channel name synchronization entirely convention-based.

### 8.5 Jira Integration Stubbed Handlers

The Jira Atlassian Connect webhook handlers at `packages/plugins/integration-jira/src/lib/jira.controller.ts` are scaffolded with `console.log(JSON.stringify(body))` and TODO comments. The integration receives webhooks but does not process them.

### 8.6 GraphQL Vestigial Surface

Only 1 GraphQL resolver exists (for `Role`), despite full Apollo/NestJS GraphQL infrastructure being configured. The platform is REST-first with 219 controllers; the GraphQL surface appears vestigial.

### 8.7 No Circuit Breaker

No circuit breaker pattern was found in the codebase. External API calls rely on error catching, retry queues (desktop), and offline mode detection rather than proactive circuit breaking.

### 8.8 No Dead Letter Queue

Failed webhook deliveries to Zapier/Make.com are logged and swallowed. No dead letter queue or poison message handling exists for permanently failing deliveries.

### 8.9 No Standardized Error Response Shape

Backend uses NestJS built-in exceptions (`BadRequestException`, `NotFoundException`) without a custom global exception filter. Error responses follow NestJS defaults `{ statusCode, message, error }` without a documented error contract.

### 8.10 No Server-to-Browser Real-Time Push

Despite `@nestjs/websockets` and `@nestjs/platform-socket.io` being listed as dependencies, no WebSocket gateway exists for pushing real-time updates to browser clients. WebSocket/SSE exists only in the MCP tier for AI agent communication.

---

## 9. Summary

### Pattern Counts by Category

| Category | Count |
|----------|-------|
| Architectural Styles | 11 |
| Backend Architectural Patterns | 10 |
| Frontend Architectural Patterns | 9 |
| Enterprise Integration Patterns | 13 |
| Well-Known Design Patterns (GoF) | 10 |
| Custom / Project-Specific Design Patterns | 6 |
| Cross-Component Patterns | 13 |
| Anti-Patterns / Inconsistencies | 10 |
| **Total** | **82** |

### Most Impactful Patterns

| Pattern | Impact | Reason |
|---------|--------|--------|
| Shared Contracts (`@gauzy/contracts`) | Critical | 2,697 files -- single source of truth for all domain types |
| Dual-ORM Abstraction | Critical | Defines every entity and service pattern in the backend |
| Controller-Service-Repository | Critical | Structural backbone of the entire backend (110 + 145 + 300 classes) |
| Multi-Tenancy Entity Hierarchy | Critical | 144 entities enforce tenant isolation at the data model level |
| CQRS (Command Pattern) | High | 208 command handlers structure all write operations |
| Plugin Architecture | High | 38 plugins extend the platform without core modification |
| Lazy-Loaded Routing | High | 150+ dynamic imports enable the large Angular SPA to load incrementally |
| Shared Enums | High | PermissionsEnum (233 values) enforces consistent authorization vocabulary across all tiers |
| Anti-Corruption Layer | High | Isolates external data models from the Gauzy domain across all integrations |
| Correlation Identifier | High | Central data structure enabling all integration sync operations |

### Patterns NOT Found

| Pattern | Notes |
|---------|-------|
| Circuit Breaker | No implementation; relies on retry queues and offline detection |
| Message Queue (external) | No Bull/BullMQ, RabbitMQ, Kafka, or Redis pub/sub; all messaging is in-process |
| Event Sourcing | No event store; standard CRUD operations |
| Saga / Choreography | No distributed transaction coordination |
| Backend-for-Frontend (BFF) | Single API serves all clients |
| Micro-frontends | Single Angular SPA with lazy modules |
| Dead Letter Channel | Failed webhook deliveries are swallowed |
| Idempotent Receiver (explicit) | IntegrationMap provides implicit idempotency via lookup-before-create |
| Service Mesh | No sidecar proxies; direct HTTP calls between services |
| Server-to-Browser WebSockets | Dependencies listed but not implemented |
