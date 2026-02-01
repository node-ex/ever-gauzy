# Ever Gauzy Platform -- Technical Areas and Cross-Cutting Concerns

**Generated:** 2026-02-01

---

## Table of Contents

- [Section 1: General Concerns](#section-1-general-concerns)
  - [G1: Frameworks / Meta Frameworks](#g1-frameworks--meta-frameworks)
  - [G2: Environment Variables / Secrets](#g2-environment-variables--secrets)
  - [G3: Communication](#g3-communication)
  - [G4: Data Validation](#g4-data-validation)
  - [G5: Data Serialization](#g5-data-serialization)
  - [G6: Data Mapping](#g6-data-mapping)
  - [G7: Data Synchronization](#g7-data-synchronization)
  - [G8: Data Backup](#g8-data-backup)
  - [G9: i18n/l10n](#g9-i18nl10n)
  - [G10: User Analytics](#g10-user-analytics)
  - [G11: Error Tracking](#g11-error-tracking)
  - [G12: Error Handling](#g12-error-handling)
  - [G13: Telemetry](#g13-telemetry)
  - [G14: Logging](#g14-logging)
  - [G15: Security](#g15-security)
  - [G16: Notifications](#g16-notifications)
  - [G17: Dependency Management](#g17-dependency-management)
  - [G18: Configuration](#g18-configuration)
  - [G19: Event Management](#g19-event-management)
  - [G20: Concurrency](#g20-concurrency)
  - [G21: Parallelism](#g21-parallelism)
  - [G22: Documentation](#g22-documentation)
  - [G23: Datetime Management](#g23-datetime-management)
  - [G24: File Upload](#g24-file-upload)
  - [G25: File Download](#g25-file-download)
  - [G26: Feature Flags](#g26-feature-flags)
  - [G27: Other Technical Concerns](#g27-other-technical-concerns)
- [Section 2: Frontend Concerns](#section-2-frontend-concerns)
  - [F1: Client-Side Routing](#f1-client-side-routing)
  - [F2: Styling Architecture](#f2-styling-architecture)
  - [F3: State Management](#f3-state-management)
  - [F4: Form Management](#f4-form-management)
  - [F5: Fonts](#f5-fonts)
  - [F6: Icon Libraries](#f6-icon-libraries)
  - [F7: Animations/Transitions](#f7-animationstransitions)
  - [F8: Graphics (2D/3D)](#f8-graphics-2d3d)
  - [F9: Image Management](#f9-image-management)
  - [F10: SEO](#f10-seo)
  - [F11: Printing](#f11-printing)
  - [F12: Accessibility (a11y)](#f12-accessibility-a11y)
  - [F13: Other Technical Concerns (Frontend)](#f13-other-technical-concerns-frontend)
- [Section 3: Backend Concerns](#section-3-backend-concerns)
  - [B1: Entrypoints](#b1-entrypoints)
  - [B2: Middleware](#b2-middleware)
  - [B3: Request Management](#b3-request-management)
  - [B4: Request Routing](#b4-request-routing)
  - [B5: Response Management](#b5-response-management)
  - [B6: Public API Management](#b6-public-api-management)
  - [B7: Caching](#b7-caching)
  - [B8: Application Lifecycle](#b8-application-lifecycle)
  - [B9: DX Tools](#b9-dx-tools)
  - [B10: Persistence](#b10-persistence)
  - [B11: Search](#b11-search)
  - [B12: Scheduling](#b12-scheduling)
  - [B13: Queues/Jobs](#b13-queuesjobs)
  - [B14: Multi-tenancy](#b14-multi-tenancy)
  - [B15: Health Checks](#b15-health-checks)
  - [B16: Data Streaming](#b16-data-streaming)
  - [B17: Other Technical Concerns (Backend)](#b17-other-technical-concerns-backend)
- [Summary](#summary)

---

## Section 1: General Concerns

### G1: Frameworks / Meta Frameworks

**Purpose:** Main framework selection, bootstrap patterns, and framework-specific configuration for all application tiers.

**Implementation:**

The platform uses four distinct framework stacks:

1. **Backend: NestJS 11** -- Core API uses `NestFactory.create<NestExpressApplication>()` via a centralized `bootstrap()` function in `@gauzy/core`. Configures: global route prefix `/api`, `AuthGuard` as global guard, CORS, Helmet (production), body parser (50MB limit), Redis/in-memory sessions, Swagger, and auto-seeding. Individual apps call `bootstrap(pluginConfig)` with their plugin configuration.

2. **Frontend: Angular 20** -- SPA bootstrapped with `platformBrowser().bootstrapModule(AppModule)`. Uses Akita state management (`persistState({key: '_gauzyStore'})`, `akitaConfig({resettable: true})`), and Nebular 16 as the UI framework.

3. **Desktop: Electron 38** -- Five Electron main processes using `app.whenReady()` / `app.on('ready')` with extensive `ipcMain.on()`/`ipcMain.handle()` registrations. Fork embedded NestJS API via `child_process.fork()`.

4. **MCP: Express + MCP SDK** -- MCP Auth uses raw Express (`NestFactory.create(AppModule)`), MCP Server uses `@modelcontextprotocol/sdk` with transport factory (stdio/HTTP/WebSocket).

Key patterns: `useContainer(app.select(ValidatorModule), { fallbackOnErrors: true })` links `class-validator` to NestJS DI; OpenTelemetry tracing initialized before any module imports; `@GauzyCorePlugin()` decorator extending `@Module()` for plugin lifecycle.

**Location:** `apps/api/src/main.ts`, `packages/core/src/lib/bootstrap/index.ts`, `apps/gauzy/src/main.ts`, `apps/desktop/src/index.ts`, `apps/mcp/src/index.ts`

---

### G2: Environment Variables / Secrets

**Purpose:** Loading, accessing, and managing environment configuration and secrets across all tiers.

**Implementation:**

**Three-layer env loading (backend):**

1. `apps/api/src/load-env.ts` -- Uses `dotenv` to load `.env` (with `override: true`) then `.env.local` (without override). `.env` always wins over `.env.local`.
2. `packages/config/src/lib/environments/environment.helper.ts` -- Standalone `dotenv.config()` for library-level access.
3. `packages/config/src/lib/environments/environment.ts` -- Master environment object reading 150+ `process.env.*` variables with typed defaults covering: JWT secrets, DB connections, OAuth providers (9 providers), file storage (AWS/Wasabi/DO/Cloudinary), analytics (Sentry/Jitsu/PostHog), rate limiting, OpenSearch, and feature flags.

**NestJS ConfigModule:** `@gauzy/config` wraps `@nestjs/config`'s `ConfigModule.forRoot()` with `isGlobal: true`, `cache: true`, loading 11 config namespaces via `registerAs()`: `app`, `facebook`, `github`, `google`, `keycloak`, `linkedin`, `microsoft`, `setting`, `twitter`, `jira`, `zapier`.

**Custom ConfigService:** Wraps both `ApplicationPluginConfig` (plugin/ORM config) and `IEnvironment` (env vars), providing typed getters for DB options (TypeORM, MikroORM, Knex), asset options, and environment values.

**Frontend:** `@gauzy/ui-config` provides Angular environment tokens and services. Environment files generated at build time by `.scripts/configure.ts`.

**Secrets management:** All secrets are env-var-based with hardcoded dev defaults (e.g., `JWT_SECRET || 'secretKey'`). No vault or KMS integration. GitHub's private key is Base64-decoded from env.

**Env files:** `.env.local` (default dev, committed), `.env.sample` (reference template), `.env.compose` (Docker production), `.env.demo.compose` (Docker demo), `.env.docker` (Docker-specific), `.env` (custom overrides, gitignored, highest priority).

**Location:** `apps/api/src/load-env.ts`, `packages/config/src/lib/environments/environment.ts`, `packages/config/src/lib/config.module.ts`, `packages/config/src/lib/config.service.ts`, `packages/config/src/lib/config/` (11 namespace configs)

---

### G3: Communication

**Purpose:** Inter-service and external HTTP clients, WebSocket/SSE transports, and message passing.

**Implementation:**

**Backend HTTP clients:**

1. **`@nestjs/axios` (HttpService)** -- Primary backend HTTP client (30+ files). Wraps axios with RxJS Observables, converted via `firstValueFrom()`/`lastValueFrom()`. Used for: HubStaff API, Gauzy Cloud, Zapier/Make.com webhooks, ActivePieces, OAuth token verification.
2. **Apollo Client (GraphQL)** -- Full Apollo Client with `cross-fetch` for outgoing GraphQL to Gauzy AI microservice. Custom `ApolloLink` injecting `X-APP-ID`, `X-API-KEY` headers.
3. **Octokit** -- GitHub API calls with per-installation auth.
4. **Upwork API SDK** -- Third-party `upwork-api` package with OAuth 1.0a.

**MCP communication:**

5. **Direct Axios singleton** -- `GauzyApiClient` with request interceptor for Bearer token injection and response interceptor for 401 retry.
6. **WebSocket transport** -- `ws` library for JSON-RPC 2.0 bidirectional messaging with heartbeat (30s), compression, and session management.
7. **HTTP+SSE transport** -- Express routes `POST /sse` for JSON-RPC requests, `GET /sse/events` for SSE event stream with 15-second keep-alive pings.

**Desktop HTTP clients:**

8. **`node-fetch`** -- Electron Agent main process and Jitsu SDK.
9. **`undici`** -- Connectivity probes with configurable timeouts.

**Notable absence:** No server-side WebSockets to browser clients. `@nestjs/websockets` and `@nestjs/platform-socket.io` are in dependencies but not used. No message queues (Bull/RabbitMQ/Kafka).

**Location:** `packages/plugins/integration-hubstaff/src/lib/hubstaff.service.ts`, `packages/plugins/integration-ai/src/lib/gauzy-ai.service.ts`, `packages/mcp-server/src/lib/transports/`, `packages/mcp-server/src/lib/common/api-client.ts`, `packages/core/src/lib/gauzy-cloud/gauzy-cloud.service.ts`

---

### G4: Data Validation

**Purpose:** Input validation at API boundaries and within services.

**Implementation:**

**Backend (NestJS):**

1. **`class-validator` decorators** -- Primary validation library (206+ occurrences across 200+ files). Decorators: `@IsString()`, `@IsNotEmpty()`, `@IsOptional()`, `@IsUUID()`, `@IsEnum()`, `@IsEmail()`, `@IsNumber()`, `@IsBoolean()`, `@Matches()`, `@MinLength()`, `@MaxLength()`, `@ArrayMinSize()`, `@ValidateNested()`.
2. **`ValidationPipe`** -- Applied at method level via `@UsePipes(new ValidationPipe({...}))` and through `AbstractValidationPipe`.
3. **`AbstractValidationPipe`** -- Custom extension routing validation to specific DTO types based on argument metadata type (body, query, param). Used by `CrudFactory`.
4. **`CrudFactory` pattern** -- Factory function accepting `queryDTO`, `createDTO`, `updateDTO`, `countQueryDTO` type parameters with `AbstractValidationPipe` wiring.
5. **DTO pattern** -- ~200+ DTO files following `create-*.dto.ts`, `update-*.dto.ts`, `*-query.dto.ts` naming. DTOs extend: `TenantBaseDTO`, `TenantOrganizationBaseDTO`, `BaseQueryDTO`.

**MCP (Zod):**

6. **Zod schemas** -- MCP server uses Zod for tool input validation (15+ files). Schemas passed to `registerTool()` helper.

**Location:** `packages/core/src/lib/shared/pipes/abstract-validation.pipe.ts`, `packages/core/src/lib/core/crud/crud.factory.ts`, `packages/core/src/lib/**/dto/`, `packages/mcp-server/src/lib/tools/tool-helper.ts`

---

### G5: Data Serialization

**Purpose:** Controlling what data is exposed in API responses, role-based field visibility, and object transformation.

**Implementation:**

1. **`class-transformer`** -- Used across 40+ files. Key decorators: `@Exclude()`, `@Expose()`, `@Transform()`, `@Type()`. Present in entity definitions (hide sensitive fields) and DTOs (type conversion).
2. **Custom `SerializerInterceptor`** -- Extends NestJS's `ClassSerializerInterceptor`. Extracts user role from JWT token and passes it as a group to `instanceToPlain(data, { groups: [role] })`, enabling role-based field serialization.
3. **`instanceToPlain()` / `plainToInstance()`** -- Used directly in services and DTOs for manual transformation.
4. **Entity-level `@Exclude()`** -- Sensitive entity fields: `hash` (password) on `User`, custom SMTP credentials, API keys.
5. **`@Transform()` decorators** -- Type coercion in DTOs (e.g., string query params to booleans).

**Location:** `packages/core/src/lib/core/interceptors/serializer.interceptor.ts`, `packages/core/src/lib/user/user.entity.ts`, `packages/core/src/lib/core/dto/base-query.dto.ts`

---

### G6: Data Mapping

**Purpose:** DTO-to-entity and entity-to-response mapping, object transformation between layers.

**Implementation:**

No dedicated mapping library (no AutoMapper). Mapping is achieved through implicit patterns:

1. **Direct assignment / spread operator** -- Services assign DTO fields to entities directly. `CrudService.create()` accepts `DeepPartial<T>` and passes it to the ORM repository.
2. **class-transformer integration** -- `plainToInstance()` and `instanceToPlain()` serve as de facto mapping functions. `ValidationPipe` with `transform: true` implicitly maps request bodies to DTO instances.
3. **DTO inheritance hierarchy** -- DTOs extend base classes (`TenantBaseDTO`, `TenantOrganizationBaseDTO`) carrying common tenant/organization context.
4. **Desktop offline DTO/Model layer** -- More explicit mapping with separate `dto/` and `models/` directories. Models have `toObject()` methods.
5. **`boolean-mapper`** -- Utility for converting boolean-like values (strings, numbers) to booleans.
6. **Frontend store `mapTo()` methods** -- Akita stores use `mapTo()` for transforming API responses to store models.

**Location:** `packages/utils/src/lib/boolean-mapper.ts`, `packages/desktop-lib/src/lib/offline/models/`, `packages/desktop-lib/src/lib/offline/dto/`, `packages/ui-core/core/src/lib/services/tasks/`

---

### G7: Data Synchronization

**Purpose:** Cross-system data sync between the platform and external systems, and between desktop offline storage and the API.

**Implementation:**

**Desktop offline-to-API sync:**

1. **Offline sync with `synced` flag** -- Desktop apps store data locally in SQLite. Each record has `synced: boolean` (default `false`). Methods like `backedUpNoSynced()`, `findAllSynced(false)`, `countNoSynced()` identify unsynced records. After API upload, records marked `synced: true`.
2. **Task queue system** -- 6 persistent queues (timer, timeslot, screenshot -- primary + retry) backed by SQLite via `better-queue`. Queues pause when offline, resume on connectivity. Retry: max 20, 15s delay.
3. **Offline mode handler** -- Singleton `EventEmitter` managing online/offline state. Pings API server (40s interval). Emits `connection-restored` to trigger sync.
4. **BroadcastChannel sync** -- `WorkspaceSyncService` synchronizes workspace operations across browser tabs (CREATED, SWITCHED, SIGNIN, UPDATED, DELETED).

**Integration sync (external systems):**

5. **GitHub bidirectional sync** -- CQRS command handlers for repository and issue synchronization.
6. **HubStaff data pull** -- Pulls organizations, projects, activities, time slots, screenshots.
7. **Upwork data import** -- Imports work diaries, contracts, financial data.

**Location:** `packages/desktop-lib/src/lib/offline/services/interval.service.ts`, `packages/desktop-lib/src/lib/offline/desktop-offline-mode-handler.ts`, `packages/desktop-activity/src/lib/desktop-queue.ts`, `packages/ui-core/core/src/lib/services/workspace/workspace-sync.service.ts`, `packages/plugins/integration-github/src/lib/github/github-sync.service.ts`

---

### G8: Data Backup

**Purpose:** Database backup, data export, snapshot mechanisms.

**Implementation:**

No dedicated database backup mechanism (no `pg_dump`, no automated snapshots, no backup scheduler). The platform has a comprehensive **data export/import** system instead:

1. **Export service** -- Exports all organization data to CSV files using `csv-writer`, archives to ZIP using `archiver`. Creates per-export UUID directories.
2. **Import service** -- Uploads ZIP files, parses CSV, imports with CLEAN or merge mode. CQRS `ImportEntityFieldMapOrCreateCommand` for field mapping.
3. **Import history** -- `ImportHistory` entity tracks import operations. `ImportRecord` tracks individual records per import.

The system is an organizational data portability tool, not a disaster recovery mechanism. No scheduled backup, no point-in-time recovery, no incremental backup.

**Location:** `packages/core/src/lib/export-import/export/export.service.ts`, `packages/core/src/lib/export-import/import/import.service.ts`, `packages/core/src/lib/export-import/import-history/`

---

### G9: i18n/l10n

**Purpose:** Multi-language translation management, locale handling, and language switching across all tiers.

**Implementation:**

**Frontend (Angular):**

1. **`@ngx-translate/core`** -- Primary translation library. `TranslateModule.forRoot()` with `HttpLoaderFactory` loading JSON from `./assets/i18n/{lang}.json`.
2. **14 translation files** -- `en`, `bg`, `he`, `ru`, `fr`, `es`, `zh`, `de`, `pt`, `it`, `nl`, `pl`, `ar`, `ach`.
3. **`I18nService`** -- Wraps `TranslateService` with reactive `preferredLanguage$` observable, browser language detection.
4. **`LanguageInterceptor`** -- HTTP interceptor injecting `Language` header on every API request.
5. **Custom compiler/parser** -- Handlebars-style translation compilation and missing translation handling.
6. **`TranslationBaseComponent`** -- Base component class providing translation utilities via inheritance.

**Backend (NestJS):**

7. **`nestjs-i18n`** -- `I18nModule.forRoot()` with `HeaderResolver(['language'])` for language detection from HTTP headers, fallback to English.
8. **`LanguagesEnum`** -- 13 languages: `en`, `bg`, `he`, `ru`, `fr`, `es`, `zh`, `de`, `pt`, `it`, `nl`, `pl`, `ar`.
9. **`RequestContext.getLanguageCode()`** -- Extracts Language header from the current request.
10. **Email template localization** -- All 15+ email-sending methods accept `languageCode: LanguagesEnum` to select language-appropriate templates.
11. **User `preferredLanguage`** -- Stored per user in the database as fallback.

**Desktop:** `packages/desktop-lib/src/lib/translation/` handles language loading and preference persistence.

**Location:** `packages/ui-core/i18n/` (entire i18n library), `packages/ui-core/i18n/assets/i18n/` (14 JSON files), `packages/ui-core/core/src/lib/interceptors/language.interceptor.ts`, `packages/contracts/src/lib/user.model.ts:212-226` (LanguagesEnum), `packages/core/src/lib/email-send/email.service.ts`, `packages/desktop-lib/src/lib/translation/`

---

### G10: User Analytics

**Purpose:** Tracks user behavior, page views, and entity-level events across the platform using multiple analytics services with multi-tenant support.

**Implementation:**

- **PostHog (Backend Plugin):** `posthog-node` SDK. Multi-tenant client caching. Middleware on every request calls `identify()` with IP, user-agent, URL. Error interceptor captures exceptions. Trace middleware tracks request lifecycle. Configurable per-tenant via `resolvedSettings`.
- **PostHog (Frontend Plugin):** Angular directives (`[phTrack]`, `[phFormTrack]`) for declarative event tracking. `PostHogServiceManager` manages client-side JS SDK.
- **Jitsu Analytics (Backend Plugin):** `@jitsu/js` SDK. Global TypeORM entity subscriber (`JitsuEventsSubscriber`) automatically pushes every entity create/update/delete to Jitsu. Multi-tenant client caching.
- **Jitsu Analytics (Frontend):** `JitsuService` tracks page views on `NavigationEnd`, user identification, and custom events.
- **Google Analytics (Frontend, Legacy):** `AnalyticsService` wraps `ga()`. Currently disabled (`enabled = false`).

**Location:** `packages/plugins/posthog/src/lib/` (backend), `packages/plugins/posthog-ui/src/lib/` (frontend), `packages/plugins/jitsu-analytics/src/lib/` (backend), `packages/ui-core/core/src/lib/services/analytics/` (frontend)

---

### G11: Error Tracking

**Purpose:** Captures and reports application errors to external monitoring services across all tiers.

**Implementation:**

- **Sentry (Backend Plugin):** `@sentry/node` + `@sentry/nestjs`. `SentryPlugin` registers `APP_INTERCEPTOR` for REST (`SentryCustomInterceptor`) and GraphQL (`GraphqlInterceptor`). `SentryService` extends `ConsoleLogger`, forwarding log/error/warn/debug calls to Sentry. Middleware pair (`SentryRequestMiddleware` + `SentryTraceMiddleware`) applied to all routes. Multi-tenant enablement via `resolvedSettings.sentryEnabled`.
- **Sentry (Frontend):** `SentryErrorHandler` implements Angular `ErrorHandler`, calling `Sentry.captureException()` and `Sentry.showReportDialog()`.
- **Sentry (Desktop):** Separate `sentry.ts` modules. Desktop `AppError` class hierarchy in error handler.
- **PostHog Error Tracking:** `PosthogErrorInterceptor` also captures exceptions as secondary channel.
- **Bootstrap Integration:** If Sentry DSN is configured, `SentryService` replaces default NestJS logger. Otherwise, `process.on('uncaughtException')` and `process.on('unhandledRejection')` handlers are registered.

**Location:** `packages/plugins/sentry-tracing/src/lib/` (backend), `packages/ui-core/core/src/lib/sentry-error.handler.ts` (frontend), `packages/desktop-lib/src/lib/error-handler/` (desktop)

---

### G12: Error Handling

**Purpose:** Manages application errors through service-level exceptions, interceptor-based capture, and process-level safety nets.

**Implementation:**

- **No global ExceptionFilter:** Zero `@Catch()` decorators or `AllExceptionsFilter` implementations. No centralized exception-to-response mapping.
- **Service-level NestJS exceptions:** Controllers and services throw `BadRequestException`, `NotFoundException`, `InternalServerErrorException`, `ConflictException`, `UnauthorizedException`, `ForbiddenException` directly.
- **Interceptor-based error capture:** `SentryCustomInterceptor` and `PosthogErrorInterceptor` use RxJS `catchError()` to capture then re-throw errors. Error *reporting*, not *handling*.
- **Process-level handlers:** Bootstrap registers `process.on('uncaughtException')` and `process.on('unhandledRejection')` when Sentry is not configured.
- **Frontend:** Angular `ErrorHandler` overridden by `SentryErrorHandler` when configured. Desktop apps have `ErrorEventManager` (EventEmitter pattern) for broadcasting errors.

**Location:** `packages/core/src/lib/bootstrap/index.ts:102-104`, `packages/plugins/sentry-tracing/src/lib/sentry-custom.interceptor.ts`, `packages/desktop-lib/src/lib/error-handler/`

---

### G13: Telemetry

**Purpose:** Distributed tracing and performance monitoring via OpenTelemetry with support for 6 backend providers.

**Implementation:**

- **OpenTelemetry SDK:** Full OTEL integration using `@opentelemetry/sdk-node`, `@opentelemetry/sdk-trace-node`, and auto-instrumentations. Controlled by `OTEL_ENABLED=true`.
- **Instrumentation modules:** HTTP, Express, NestJS, Redis, PostgreSQL (`pg`), MySQL2, TypeORM. Auto-instrumentation excludes `fs`, `net`, `dns` (noise reduction).
- **6 Export providers** (via `OTEL_PROVIDER`):
  - **Jaeger** (default): OTLP HTTP or gRPC
  - **Aspecto**: OTLP HTTP with `Authorization` header
  - **SigNoz**: OTLP HTTP with configurable ingestion headers
  - **Honeycomb**: `HoneycombSDK` with dedicated API key
  - **Zipkin**: `ZipkinExporter` to `http://localhost:9411`
  - **Console**: `ConsoleSpanExporter` for debugging
- **Span processing:** `SimpleSpanProcessor` in development, `BatchSpanProcessor` in production.
- **Bootstrap integration:** `tracer.ts` imported before any other modules. `startTracing()` called immediately.

**Location:** `packages/core/src/lib/bootstrap/tracer.ts` (sole file, 322 lines), `packages/core/src/lib/bootstrap/index.ts:13-28`

---

### G14: Logging

**Purpose:** Structured logging across all tiers using NestJS Logger, Sentry integration, and Electron file logging.

**Implementation:**

- **Backend (NestJS Logger):** Custom `Logger` class extends NestJS Logger with prefix support and static singleton. All services use `new Logger(ClassName.name)`. Bootstrap configures log levels: `['log', 'error', 'warn', 'debug', 'verbose']`.
- **Sentry as Logger:** When Sentry DSN configured, `SentryService` (extends `ConsoleLogger`) replaces default logger. Dual-dispatches to console and Sentry.
- **Bootstrap Performance:** `AppBootstrapLogger` records startup time.
- **Desktop (electron-log):** `Logger` class wraps `electron-log`. Replaces `console.*` methods. Writes to OS app data directory.
- **MCP Security Logger:** Dedicated `SecurityLogger` for security events.
- **Audit Logging:** `ActivityLogService` stores entity-level CRUD audit trail in database, queryable via API.
- **No winston/pino/bunyan.** Platform relies on NestJS built-in Logger and electron-log.

**Location:** `packages/core/src/lib/logger/`, `packages/desktop-core/src/lib/logger/logger.ts`, `packages/plugins/sentry-tracing/src/lib/ntegral/sentry.service.ts`, `packages/core/src/lib/activity-log/`, `packages/mcp-server/src/lib/common/security-logger.ts`

---

### G15: Security

**Purpose:** Comprehensive security layer covering authentication, authorization (RBAC), password hashing, CORS, CSRF, rate limiting, and Helmet.

**Implementation:**

- **Authentication:**
  - Global `AuthGuard` extending Passport `jwt` strategy via `app.useGlobalGuards()`. `@Public()` decorator bypasses.
  - `ApiKeyAuthGuard` for `X-API-Key` header.
  - 9 social OAuth strategies via Passport (Google, Facebook, Twitter, GitHub, LinkedIn, Microsoft, Auth0, Keycloak, Fiverr).
- **Authorization (RBAC):**
  - `TenantPermissionGuard` -- tenant membership + permission check with cache.
  - `PermissionGuard` -- checks `@Permissions()` decorator.
  - `RoleGuard` -- checks `@Roles()` decorator.
  - `OrganizationPermissionGuard` -- organization-level permissions.
  - `ManagerOrPermissionGuard` -- combined manager role or permission check.
  - `FeatureFlagGuard` -- database-stored per-organization feature enablement with cache.
  - `FeatureFlagEnabledGuard` -- environment variable-based feature flags.
- **Password Hashing:** Strategy pattern (`PasswordHashService`) with `BcryptHashStrategy` (legacy) and `ScryptHashStrategy` (modern, default using `crypto.scrypt`). Transparent migration via `needsRehash()`.
- **CORS:** `origin: '*'`, credentials, explicit allowed headers (Authorization, Tenant-Id, Organization-Id, etc.).
- **CSRF:** TODO in bootstrap (csurf deprecated). MCP Auth uses `csrf-csrf` double-submit cookie pattern.
- **Helmet:** Applied only in production.
- **Rate Limiting:** `ThrottlerBehindProxyGuard` extending `@nestjs/throttler` with Cloudflare proxy IP detection. Controlled by `THROTTLE_ENABLED`. Disabled by default.
- **Frontend Guards:** `AuthGuard`, `NoAuthGuard`, `PermissionsGuard`, `RoleGuard` for Angular route protection.

**Location:** `packages/core/src/lib/shared/guards/`, `packages/core/src/lib/password-hash/`, `packages/core/src/lib/bootstrap/index.ts:94-148`, `packages/core/src/lib/throttler/`, `packages/common/src/lib/guards/feature-flag-enabled.guard.ts`, `packages/auth/src/lib/mcp/server/`

---

### G16: Notifications

**Purpose:** Multi-channel notification system spanning email (SMTP), in-app notifications, desktop native OS notifications, and UI toast notifications.

**Implementation:**

- **Email (Backend SMTP):** `EmailService` sends 15+ email types using `email-templates` + `nodemailer`. `SMTPUtils` normalizes TLS/STARTTLS. Multi-tenant custom SMTP via `CustomSmtpService`. `EmailHistory` entity for audit trail.
- **In-App Employee Notifications (Backend):** `EmployeeNotification` entity with CRUD controller. `EmployeeNotificationSettingService` for per-employee preferences. Mark-as-read and mark-all-as-read endpoints.
- **Desktop Native Notifications:** `NotificationDesktop` wraps Electron `Notification` API with i18n title/body, configurable mute, auto-close.
- **Desktop UI Notifications:** Abstract `NotificationService` with `ToastrNotificationService` (Nebular `NbToastrService`) and `NativeNotificationService` (sends via IPC to Electron main process).

**Location:** `packages/core/src/lib/email-send/`, `packages/core/src/lib/employee-notification/`, `packages/desktop-lib/src/lib/desktop-notifier.ts`, `packages/desktop-ui-lib/src/lib/services/notification.service.ts`, `packages/desktop-ui-lib/src/lib/services/toastr-notification.service.ts`

---

### G17: Dependency Management

**Purpose:** DI containers, service registration, and injection patterns.

**Implementation:**

- **NestJS DI (Backend):** Standard `@Injectable()` + `@Module({ providers, exports, imports })`. No custom DI container.
  - `forRoot()` / `forRootAsync()` for configurable modules: `DatabaseModule`, `GraphqlModule`, `SentryModule`, `PosthogModule`, `CacheModule`, `ThrottlerModule`.
  - `forFeature()` for entity registration: `TypeOrmModule.forFeature([Entity])` + `MikroOrmModule.forFeature([Entity])`.
  - Custom tokens: `SENTRY_MODULE_OPTIONS`, `POSTHOG_MODULE_OPTIONS`, `CACHE_MANAGER`, `PASSWORD_HASH_STRATEGIES`.
  - Plugin system: `@GauzyCorePlugin()` wraps `@Module()` with lifecycle hooks.
  - Global modules: `ConfigModule` is `@Global()`.
- **Angular DI (Frontend):** Standard `@Injectable({ providedIn: 'root' })` for singletons. `APP_INITIALIZER` / `provideAppInitializer` for bootstrap-time initialization.
- **Strategy Pattern via DI:** `PasswordHashService` injects `PASSWORD_HASH_STRATEGIES` array. File storage uses `FileStorageFactory` with configurable provider selection.

**Location:** `packages/config/src/lib/config.module.ts`, `packages/core/src/lib/core/core.module.ts`, `packages/core/src/lib/password-hash/password-hash.module.ts`, `packages/plugin/`, `packages/core/src/lib/database/database.module.ts`

---

### G18: Configuration

**Purpose:** Centralized environment-based configuration with typed environment interface, NestJS ConfigModule, per-tenant runtime settings, and feature flags.

**Implementation:**

- **Environment Layer:** `IEnvironment` interface (170 lines) defining all configuration properties. Two implementations: `environment.ts` (development) and `environment.prod.ts` (production). All values read from `process.env` with defaults.
- **NestJS ConfigModule:** `@gauzy/config` `ConfigModule` wraps `@nestjs/config` with `isGlobal: true`, `cache: true`. Loads 11 config namespaces via `registerAs()`.
- **ConfigService:** Typed access via `getConfig()`, `getConfigValue(key)`, `get<K>(envKey)`, `isProd()`, plus specific getters for `dbConnectionOptions`, `dbMikroOrmConnectionOptions`, `dbKnexConnectionOptions`, `graphqlConfigOptions`, `assetOptions`, `plugins`.
- **Dotenv Loading:** `.env.local` (committed defaults), `.env` (user overrides, gitignored, loaded with `override: true`).
- **Feature Flags (Two Layers):**
  - Environment-based: `FeatureFlagEnabledGuard` checks `process.env[FEATURE_*]` (50+ toggles).
  - Database-based: `FeatureFlagGuard` checks per-organization enablement via `FeatureService.isFeatureEnabled()` with cache.
- **Per-Tenant Runtime Settings:** `TenantSettingService` with CQRS commands. Analytics services (PostHog, Jitsu, Sentry) read `resolvedSettings` for per-tenant overrides.
- **Frontend Configuration:** `@gauzy/ui-config` with `GAUZY_ENV` injection token.

**Location:** `packages/config/src/lib/` (ConfigModule, ConfigService, environments, configs), `packages/config/src/lib/environments/ienvironment.ts`, `packages/common/src/lib/guards/feature-flag-enabled.guard.ts`, `packages/core/src/lib/shared/guards/feature-flag.guard.ts`, `packages/core/src/lib/tenant/tenant-setting/`, `packages/ui-config/src/lib/`

---

### G19: Event Management

**Purpose:** Multiple event dispatch and handling mechanisms for intra-process communication, side effects, and domain event processing.

**Implementation:**

The platform uses **six coexisting event dispatch mechanisms**, none involving external message queues:

1. **Custom RxJS EventBus** (`@gauzy/core`): Singleton `Subject<BaseEvent>` broadcasting events in-process. 5 event types: `AccountRegistrationEvent`, `AccountVerifiedEvent`, `TaskEvent`, `IntegrationEvent`, `ScreenshotEvent`. 32+ publish sites across 20+ services.
2. **NestJS CQRS Event Handlers** (`@nestjs/cqrs`): 14 asynchronous fire-and-forget handlers via `@EventsHandler()`. Used for activity logging, mention creation, webhook notifications.
3. **NestJS CQRS Command Handlers**: ~208 handlers via `@CommandHandler()`, invoked via `CommandBus.execute()`. Request-response (awaited).
4. **TypeORM Entity Subscribers**: ~62 classes extending `BaseEntityEventSubscriber<T>`. Hook into entity lifecycle (beforeCreate, afterLoad, afterUpdate, afterDelete, afterSoftRemove).
5. **Node.js EventEmitter subclasses** (Desktop): 8 singleton EventEmitter classes for cross-component communication in Electron main process.
6. **Electron IPC** (Desktop): 209 registrations across 16 files using `ipcMain.on()` / `ipcMain.handle()` for renderer-to-main and `webContents.send()` for main-to-renderer.

**Location:** `packages/core/src/lib/event-bus/event-bus.ts`, `packages/core/src/lib/event-bus/events/`, `packages/core/src/lib/core/entities/subscribers/base-entity-event.subscriber.ts`, `packages/core/src/lib/activity-log/events/handlers/activity-log.handler.ts`, `packages/desktop-lib/src/lib/plugin-system/events/plugin-event.manager.ts`, `packages/desktop-lib/src/lib/desktop-ipc.ts`

---

### G20: Concurrency

**Purpose:** Manage concurrent access to shared resources to prevent data corruption.

**Implementation:**

The platform has **minimal explicit concurrency control**:

1. **SQLite WAL + row-level locking in QueueStore**: Desktop task queue uses `better-sqlite3` with WAL journal mode and custom row-level locking. `lockRows()` atomically updates unlocked rows with `randomUUID()` lock ID.
2. **Knex transactions (Desktop)**: Explicit transactions with `trx.commit()` / `trx.rollback()` for multi-step operations (e.g., `IntervalTransaction`, `TimerTransaction`, `ScreenshotTransaction`).
3. **TypeORM QueryRunner transactions**: Used for migration operations and complex multi-table writes, but `CrudService` does not use explicit transactions by default.
4. **Single-instance enforcement**: Electron apps use `app.requestSingleInstanceLock()`.
5. **No advisory locks, mutexes, or distributed locks** at the application level.

**Location:** `packages/desktop-activity/src/lib/queue-store.ts`, `packages/desktop-lib/src/lib/offline/transactions/`, `apps/desktop/src/index.ts`

---

### G21: Parallelism

**Purpose:** Leverage multiple threads/processes for CPU-bound work and background processing.

**Implementation:**

1. **child_process.fork() for embedded NestJS API**: Electron apps spawn NestJS API as separate child process via `ChildProcessFactory.createProcess()`. Isolates API server from Electron main process.
2. **Web Worker (Frontend)**: Single Web Worker running `setInterval` at 1-second intervals for time tracker counter, preventing UI thread blocking.
3. **Agent Worker Queue**: Agent app uses `WorkerQueue` singleton for background activity sync (push/pull).
4. **No `worker_threads`**: Platform does not use Node.js worker threads for CPU parallelism. Backend is single-threaded per process.
5. **Build-time parallelism**: Nx handles parallel builds (infrastructure, not runtime).

**Location:** `packages/desktop-lib/src/lib/server/utils/child-process-factory.ts`, `packages/ui-core/core/src/lib/services/time-tracker/time-tracker.service.ts`, `apps/agent/src/main/queue/worker-queue.ts`, `apps/desktop/src/index.ts`

---

### G22: Documentation

**Purpose:** API documentation generation and code documentation.

**Implementation:**

1. **Swagger/OpenAPI (Primary):** `@nestjs/swagger` with three auth schemes (Bearer JWT, API Key, OAuth2), three server environments (dev/demo/prod). Endpoints: `/swg` (Swagger UI), `/docs` (Scalar API Reference), `/swg-json` (OpenAPI JSON). Pervasive decorator usage: `@ApiTags()` (188+), `@ApiOperation()`, `@ApiResponse()`, `@ApiProperty()` on DTOs.
2. **Compodoc**: API documentation generator via `doc:build` and `doc:build-serve` scripts.
3. **DTO-level documentation**: `@ApiProperty()` decorators providing type, description, and example values.

**Location:** `packages/core/src/lib/bootstrap/swagger.ts`, all `*.controller.ts` (~219 files), all `*.dto.ts` files

---

### G23: Datetime Management

**Purpose:** Date/time manipulation, timezone handling, and formatting.

**Implementation:**

Three date libraries with different roles:

1. **Moment.js + moment-timezone (Primary)**: Dominant library (~60+ files). Backend: `moment.utc(date).tz(timeZone).format()` for UTC-to-timezone conversion. `moment-range` for date range operations. Frontend: `UtcToTimezone`, `DateFormatPipe`, `DatetimeFormatPipe`, `TimeFormatPipe`, `UtcToLocalPipe` -- Angular pipes wrapping moment.
2. **Day.js (Desktop UI)**: Lightweight alternative in desktop UI library. `dayjs.pipe.ts`. Also used in E2E test page objects (25+ files).
3. **Native Date**: Standard `Date` objects for entity timestamps.

**Timezone handling pattern**: Backend stores in UTC, converts to user timezone via `moment.utc(date).tz(timeZone)`. Frontend has `TimezoneFilter` and `TimezoneSelector` for user preference.

**Location:** `packages/core/src/lib/core/moment-extend.ts`, `packages/ui-core/core/src/lib/moment-extend.ts`, `packages/ui-core/shared/src/lib/pipes/utc-to-timezone.pipe.ts`, `packages/desktop-ui-lib/src/lib/time-tracker/pipes/dayjs.pipe.ts`, `packages/ui-core/shared/src/lib/timesheet/gauzy-filters/timezone-filter/`

---

### G24: File Upload

**Purpose:** Handle file uploads from clients with multi-provider storage backend.

**Implementation:**

1. **Multer integration (NestJS):** Standard `@UseInterceptors(FileInterceptor('file'))` with `@UploadedFile()`. Custom `LazyFileInterceptor(fieldName, { storage })` resolves storage engine at request time for per-request dynamic provider selection.
2. **Storage providers (6):** `LocalProvider` (multer.diskStorage), `S3Provider` (AWS SDK v3), `WasabiS3Provider`, `DigitalOceanS3Provider`, `CloudinaryProvider` (CloudinaryStorage multer adapter), `DebugProvider`.
3. **Upload controllers (21 files):** Screenshots, image assets, data imports (ZIP), videos/camshots/soundshots (plugins), plugin management, Upwork imports.

**Location:** `packages/core/src/lib/core/interceptors/lazy-file-interceptor.ts`, `packages/core/src/lib/core/file-storage/helpers/file-storage-factory.ts`, `packages/core/src/lib/core/file-storage/providers/`, `packages/core/src/lib/time-tracking/screenshot/screenshot.controller.ts`

---

### G25: File Download

**Purpose:** Serve files and generated documents to clients.

**Implementation:**

1. **PDF generation and streaming (Invoices):** `pdfmake` via `PdfmakerService.generatePdf()`. Buffer piped to response as Readable stream with `Content-Type: application/pdf`.
2. **Export ZIP download:** `ExportController` creates CSV files, archives to ZIP using `archiver`, streams to client.
3. **Frontend file downloads:** `videos-ui` plugin implements download state machine (`PendingState`, `DownloadingState`, `CompletedState`, `FailedState`). Gallery component downloads via `GalleryService` using `file-saver`.

**Location:** `packages/core/src/lib/invoice/invoice.controller.ts`, `packages/core/src/lib/invoice/pdfmaker.service.ts`, `packages/core/src/lib/export-import/export/export.controller.ts`, `packages/plugins/videos-ui/src/lib/shared/services/download/`, `packages/ui-core/shared/src/lib/gallery/gallery.service.ts`

---

### G26: Feature Flags

**Purpose:** Enable/disable platform features at the environment, organization, and runtime levels.

**Implementation:**

Three-layer feature flag system:

1. **Environment-level flags** (`FeatureFlagEnabledGuard`): Route guard checking `FEATURE_*` environment variables. `@FeatureFlag(FeatureEnum.FEATURE_X)` decorator. If disabled, throws `NotFoundException` (endpoint disappears).
2. **External Unleash toggle server**: `FeatureToggleController` fetches definitions from Unleash server. Only enabled when `unleashConfig.url` configured.
3. **Database-level per-organization toggles**: `FeatureService.isFeatureEnabled(flag)` checks Feature entity. `FeatureOrganizationService` manages per-organization enablement. `POST /feature/toggle` endpoint for CQRS enable/disable.
4. **Frontend feature store**: `FeatureStoreService` and `FeatureService` load and cache feature states. `FeatureToggleComponent` provides admin toggle matrix.
5. **50+ FEATURE_* env vars**: All `true` by default. Exceptions: `FEATURE_EMAIL_VERIFICATION=false`, `FEATURE_OPEN_STATS=false`.

**Location:** `packages/common/src/lib/decorators/feature-flag.decorator.ts`, `packages/common/src/lib/guards/feature-flag-enabled.guard.ts`, `packages/core/src/lib/feature/feature-toggle.controller.ts`, `packages/core/src/lib/feature/feature.service.ts`, `packages/core/src/lib/shared/guards/feature-flag.guard.ts`, `packages/ui-core/core/src/lib/services/feature/`, `packages/ui-core/shared/src/lib/feature-toggle/`

---

### G27: Other Technical Concerns

#### G27.1 Testing Infrastructure

**Purpose:** Unit and end-to-end testing across the monorepo.

**Implementation:** **Jest** (v29.7.0) for unit tests with 63+ per-project configs. ~95 spec files, mostly scaffolded. **Cypress** (v9.4.1) for E2E with BDD/Cucumber `.feature` files. 1920x1080 viewport, code coverage support, retry on failure.

**Location:** `jest.config.ts` (root), `apps/gauzy-e2e/cypress.json`, `apps/gauzy-e2e/src/`

#### G27.2 Build and Bundling

**Purpose:** Compile, bundle, and package applications.

**Implementation:** **Webpack** (5.101.3) with custom configs per app (9 files). **esbuild** (0.24.0) / **SWC** as fast alternative compilers. **Electron Builder** (26.0.3) for desktop packaging. **Angular CLI** (~20.2.0) for Angular builds. **Nx** (21.5.1) for build orchestration with caching.

**Location:** `apps/api/config/custom-webpack.config.js`, `apps/gauzy/config/custom-webpack.config.js`, `tools/build/`

#### G27.3 Network Resilience

**Purpose:** Handle network failures, retries, and recovery.

**Implementation:** MCP API client has Axios response interceptor for 401 retry with token refresh. Desktop queue uses `better-queue` with `maxRetries: 20`, `retryDelay: 15s`. Frontend `ServerErrorInterceptor` and `RefreshTokenInterceptor` handle HTTP errors. No circuit breaker library.

**Location:** `packages/mcp-server/src/lib/common/api-client.ts`, `packages/desktop-activity/src/lib/desktop-queue.ts`, `packages/desktop-ui-lib/src/lib/interceptors/`

#### G27.4 Pagination

**Purpose:** Paginated data retrieval.

**Implementation:** **Offset-based pagination.** `IPaginationParam` (`take`/`skip`), `IPagination<T>` (`{ items, total }`). `CrudService.paginate()` with `FindManyOptions`. `CrudController.pagination()` standard endpoint. Frontend `PaginationComponent` and `PaginationV2Component`. No cursor-based pagination.

**Location:** `packages/contracts/src/lib/core.model.ts`, `packages/core/src/lib/core/crud/crud.service.ts`, `packages/core/src/lib/core/crud/crud.controller.ts`, `packages/ui-core/shared/src/lib/smart-data-layout/pagination/`

#### G27.5 ID Generation

**Purpose:** Generate unique identifiers.

**Implementation:** **UUID v4** throughout via `crypto.randomUUID()` and TypeORM/MikroORM auto-generated UUIDs for entity PKs. `UUIDValidationPipe` validates format. No nanoid/cuid.

**Location:** `packages/desktop-activity/src/lib/queue-store.ts`, `packages/core/src/lib/shared/pipes/`

#### G27.6 Code Quality Tools

**Purpose:** Enforce code standards and formatting.

**Implementation:** **ESLint** (transitioning to flat config), **Prettier** (v2.8.4, printWidth=120, singleQuote, tabs), **Commitlint** (v19.6.1, conventional commits), **Husky** (v6.0.0, pre-commit), **cspell** (v6.18.1, 830+ custom words), **MegaLinter** (CI meta-linter), **Snyk** / **TruffleHog** (security/secret scanning), **SonarCloud** (code quality via CircleCI).

**Location:** `eslint.config.js`, `.prettierrc`, `commitlint.config.js`, `.husky/`, `.cspell.json`, `.mega-linter.yml`, `sonar-project.properties`

---

## Section 2: Frontend Concerns

### F1: Client-Side Routing

**Purpose:** Manages navigation, URL-driven view rendering, access control, and code splitting via lazy loading.

**Implementation:**

- **Core library:** `@angular/router` with `RouterModule.forRoot()` at app level and `RouterModule.forChild()` in 88+ feature modules.
- **Lazy loading:** Pervasive `loadChildren: () => import(...)` dynamic imports. Every major page module is lazy-loaded. Plugins lazy-loaded by npm scope path.
- **Route guards (8):** `AuthGuard` (JWT validation, Electron IPC), `NoAuthGuard`, `PermissionsGuard` (`ngx-permissions`), `RoleGuard`, `InviteGuard`, `ExternalRedirectGuard`, `AppModuleGuard` (server connectivity check), project-specific guards.
- **Resolvers (9):** `UserResolver`, `DateRangePickerResolver`, `OnboardingResolver`, `EmployeeCountResolver`, `BookmarkQueryParamsResolver`, integration resolvers. Both functional `ResolveFn<T>` and class-based.
- **Dynamic route registration:** `PageRouteRegistryService` allows plugins to register routes at runtime. `PageTabRegistryService` for dynamic page tabs.
- **Route data convention:** Routes carry `data.selectors` (visibility flags for header controls) and `data.datePicker` (date range config).

**Location:** `apps/gauzy/src/app/app.routes.ts`, `apps/gauzy/src/app/pages/pages-routing.module.ts`, `packages/ui-core/core/src/lib/auth/auth.guard.ts`, `packages/ui-core/core/src/lib/guards/`, `packages/ui-core/core/src/lib/resolvers/`, `packages/ui-core/core/src/lib/services/page/page-route-registry.service.ts`

---

### F2: Styling Architecture

**Purpose:** Visual layer through multi-framework CSS architecture with theme switching and design tokens.

**Implementation:**

- **CSS preprocessor:** SCSS exclusively via `stylePreprocessorOptions.includePaths`.
- **CSS frameworks (stacked):**
  - **Nebular 16** -- primary UI framework with theme-variable-driven styling via `@include nb-install()` mixin.
  - **Bootstrap 4** -- grid system and utilities imported via SCSS.
  - **Angular Material 20** -- selective use with custom SCSS overrides.
- **Global stylesheet chain:** `packages/ui-core/static/styles/styles.scss` composes 20+ partials: Google Fonts, Nebular, Angular Material, Bootstrap, Swiper, FullCalendar, ng-select, layout, and 6 Gauzy custom partials.
- **Theme system (8 themes):** `GAUZY_LIGHT` (default), `GAUZY_DARK`, `DEFAULT_THEME`, `COSMIC_THEME`, `CORPORATE_THEME`, `DARK_THEME`, `MATERIAL_LIGHT_THEME`, `MATERIAL_DARK_THEME`. Each extends Nebular variables with echarts chart variables.
- **Runtime theme switching:** `ThemeSelectorModule` for live switching. Persisted in Akita store -> localStorage.
- **Skeleton loading screen:** CSS-only skeleton reading theme from localStorage before Angular boots.
- **Component styles:** Standard Angular `styleUrls` with SCSS. Default ViewEncapsulation (Emulated).

**Location:** `packages/ui-core/static/styles/styles.scss`, `packages/ui-core/static/styles/` (30+ partials), `packages/ui-core/theme/src/lib/theme.module.ts`, `packages/ui-core/theme/src/lib/themes/` (9 theme files), `apps/gauzy/project.json`

---

### F3: State Management

**Purpose:** Centralized, persistent application state for user session, organization context, and UI preferences.

**Implementation:**

- **Primary library:** `@datorama/akita` with `persistState({ key: '_gauzyStore' })` and `akitaConfig({ resettable: true })`.
- **Central Store service:** Custom injectable class using Akita's `@StoreConfig` with two-part state:
  - `AppState` (runtime): `user`, `userRolePermissions`, `selectedOrganization`, `selectedEmployee`, `selectedProject`, `selectedTeam`, `workspaces`, `featureToggles`, `systemLanguages`.
  - `PersistState` (serialized to localStorage): `token`, `refresh_token`, `userId`, `organizationId`, `tenantId`, `preferredLanguage`, `componentLayout`, `themeName`, `windows`, `widgets`.
- **Domain-specific stores (5):** `EmployeeStore`, `OrganizationEditStore`, `OrganizationProjectsStore`, `OrganizationTeamStore`, `CandidateStore`.
- **localStorage usage:** Direct `localStorage.getItem/setItem` for bootstrapping initial state.
- **Production mode:** `enableAkitaProdMode()` disables dev tools.

**Location:** `apps/gauzy/src/main.ts`, `packages/ui-core/core/src/lib/services/store/store.service.ts`, `packages/ui-core/core/src/lib/services/employee/employee-store.service.ts`, `packages/ui-core/core/src/lib/services/organization/`

---

### F4: Form Management

**Purpose:** Data entry, validation, and form state across CRUD interfaces.

**Implementation:**

- **Approach:** Angular Reactive Forms (`ReactiveFormsModule`) dominant across 40+ modules. `FormsModule` (template-driven) also imported for simpler bindings.
- **Key classes:** `FormGroup`, `FormBuilder`, `FormControl`, `Validators`.
- **Validation:** Built-in Angular validators with custom validators as needed.
- **Specialized form components:** Reusable field modules (`password`, `phone`, `role`). `BasicInfoFormComponent`, `EditProfileFormComponent`.
- **Rich text editor:** CKEditor 4 loaded from CDN. Custom configuration for task descriptions, knowledge base articles.
- **Select components:** `@ng-select/ng-select` for searchable dropdowns. Domain-specific selectors: task, contact, vendor, timer, date range.
- **Color picker:** `ngx-color-picker` for tags and projects.

**Location:** `packages/ui-core/shared/src/lib/user/forms/`, `packages/ui-core/shared/src/lib/tasks/add-task-dialog/`, `packages/ui-core/shared/src/lib/ckeditor.config.ts`, `packages/ui-core/shared/src/lib/selectors/`

---

### F5: Fonts

**Purpose:** Consistent typography through web font loading.

**Implementation:**

- **Google Fonts (runtime CDN):** `@import url(...)` in SCSS with `display=swap`:
  - **Open Sans** 400,600,700 -- general UI
  - **Crimson Text** 600i -- decorative
  - **Roboto** 200-800 -- Material Design
  - **Inter** 100-900 -- modern UI
- **Bundled fonts (npm):** **Exo** via `typeface-exo` (Nebular heading font), **Roboto** via `roboto-fontface`.
- **Icon fonts as font-families:** Ionicons, Font Awesome, Socicon.
- **No `<link rel="preload">` for fonts.** Google Fonts use `display=swap`. Bundled fonts loaded synchronously.

**Location:** `packages/ui-core/static/styles/fonts/_google-fonts.scss`, `apps/gauzy/project.json` (lines 40-51)

---

### F6: Icon Libraries

**Purpose:** Iconography across all UI components through multiple icon systems.

**Implementation:**

- **Primary: Tabler Icons (SVG pack)** -- Registered via Nebular's `NbIconLibraries.registerSvgPack('eva', evaToTablerIcons)` under the name `'eva'` for backward compatibility. `eva-to-tabler-icons.map.ts` maps ~100+ Eva icon names to Tabler SVGs.
- **Font Awesome 5** -- Loaded globally. Registered as Nebular font pack.
- **Ionicons** -- Loaded via SCSS.
- **Socicon** -- Social media icons loaded globally.
- **Angular Material Icons** -- Available via `MatIconModule` but not broadly used.
- **Template pattern:** `<nb-icon icon="..." pack="...">` (Nebular) and CSS class names (Font Awesome).

**Location:** `packages/ui-core/theme/src/lib/icons/tabler-icons.module.ts`, `packages/ui-core/theme/src/lib/icons/eva-to-tabler-icons.map.ts`, `apps/gauzy/project.json`

---

### F7: Animations/Transitions

**Purpose:** Visual feedback and smooth transitions for UI state changes.

**Implementation:**

- **Angular Animations** (`@angular/animations`): Limited, targeted usage. `fadeInOutAnimation` trigger in `GalleryComponent` (enter/leave with opacity transition, 300ms).
- **BrowserAnimationsModule:** Imported at app module level (required by Nebular and Angular Material).
- **Nebular built-in animations:** Dialogs, toasts, sidebars, accordions have internal CSS/JS transitions.
- **CSS transitions:** Handled by Nebular theme system and Bootstrap utilities. No dedicated animation library (no GSAP, Framer Motion).
- **Swiper.js:** CSS transitions for carousels.
- **Pace.js:** Loading progress bar animation via custom `pace.theme.scss`.

**Location:** `packages/ui-core/shared/src/lib/gallery/gallery.component.ts`, `packages/ui-core/static/styles/pace.theme.scss`

---

### F8: Graphics (2D/3D)

**Purpose:** Data visualization, charting, and mapping for dashboards and reports.

**Implementation:**

- **Chart.js + ng2-charts:** Primary charting. Line charts (time reports, annotation plugin), doughnut/pie charts (employee stats), bar charts (HR dashboards), budget reports.
- **Apache ECharts (ngx-echarts):** Loaded globally. Theme definitions embedded in each Nebular theme file.
- **Leaflet:** Map library for location forms. `LeafletComponent` in shared library.
- **FullCalendar:** Calendar visualization for appointments and scheduling. Custom SCSS overrides.
- **Angular Tree Component:** `@ali-hm/angular-tree-component` for hierarchical data (knowledge base).
- **No 3D graphics** (no Three.js, WebGL).

**Location:** `packages/ui-core/shared/src/lib/report/charts/line-chart/`, `apps/gauzy/src/app/pages/dashboard/employee-charts/`, `packages/ui-core/shared/src/lib/forms/maps/leaflet/`, `apps/gauzy/project.json` (ECharts/Chart.js scripts)

---

### F9: Image Management

**Purpose:** Image display, gallery navigation, and file download.

**Implementation:**

- **No dedicated image optimization library.** No `NgOptimizedImage`, `srcset`/`<picture>` patterns.
- **Gallery component:** Lightbox-style viewer for screenshots using `file-saver` (`saveAs`) for download.
- **Screenshot display:** `ScreenshotsItemModule` and `ViewScreenshotsModalModule` for time-tracking screenshots.
- **No lazy loading images.** Standard `<img>` tags without `loading="lazy"`.
- **Thumbnail generation:** Server-side only (Jimp on backend).

**Location:** `packages/ui-core/shared/src/lib/gallery/gallery.component.ts`, `packages/ui-core/shared/src/lib/timesheet/screenshots/`

---

### F10: SEO

**Purpose:** Basic HTML metadata for search engine and social sharing context.

**Implementation:**

- **Minimal implementation.** SPA primarily used behind authentication.
- **Static meta tags in `index.html`:** `meta name="description"`, `meta name="author"`, viewport.
- **No Angular `Title` or `Meta` service usage.** No dynamic page titles per route.
- **No SSR/SSG.** Pure client-side SPA.
- **No sitemap, robots.txt, canonical tags, or structured data.**
- **Web app manifest:** `manifest.json` with basic PWA metadata but icons commented out (TODO).

**Location:** `apps/gauzy/src/index.html`, `apps/gauzy/src/manifest.json`

---

### F11: Printing

**Purpose:** Print-friendly rendering of specific views.

**Implementation:**

- **Limited print support.** `@media print` rules found only in desktop-ui-lib plugin marketplace components (3 files).
- **No `window.print()` calls** in frontend codebase.
- **No client-side PDF generation.** PDFs generated server-side and streamed for download.

**Location:** `packages/desktop-ui-lib/src/lib/settings/plugins/component/plugin-marketplace/`

---

### F12: Accessibility (a11y)

**Purpose:** Usability for assistive technologies and keyboard navigation.

**Implementation:**

- **Basic ARIA attributes present but limited.** 33 total ARIA occurrences across 12 files -- sparse for platform size.
- **Identified usage:** `aria-label` on buttons/pagination, `aria-hidden="true"` on decorative elements, `role="status"` + `aria-live="polite"` + `aria-busy="true"` on skeleton screen, `tabindex` on selectable elements.
- **Nebular built-in a11y:** `NbA11yModule`. Components include baseline keyboard nav and ARIA.
- **No dedicated a11y testing tools** (no axe-core, pa11y).
- **No focus management utilities** or skip-to-content links.

**Location:** `apps/gauzy/src/index.html` (skeleton ARIA), `packages/ui-core/shared/src/lib/smart-data-layout/pagination/`, `packages/ui-core/shared/src/lib/dialogs/prompt/prompt.component.html`

---

### F13: Other Technical Concerns (Frontend)

**Browser Storage:** localStorage is primary. Akita `persistState({ key: '_gauzyStore' })` serializes app state. `BroadcastChannel` API for cross-tab workspace sync.

**PWA/Service Workers:** Angular `ngsw` configured for production. `ngsw-config.prod.json` with prefetch group and API data group (freshness strategy, 2s timeout, 12h maxAge). `manifest.json` incomplete.

**Drag-and-Drop:** Angular CDK `DragDropModule` used in dashboard widget/window layouts, sprint task reordering, pipeline stage management, plugin marketplace. Abstract `LayoutWithDraggableObject` interface.

**Keyboard Shortcuts:** `hotkeys-js` in `HeaderComponent` for global shortcuts: quick actions dialog, navigation shortcuts (create invoice/income/expense/estimate). `shortcutsMap` registry with scope management.

**Rich Text Editing:** CKEditor 4 from CDN for task descriptions, knowledge base articles, candidate emails.

**Data Tables:** `angular2-smart-table` (Nebular's `Ng2SmartTableModule`) across entity list views with custom filter components.

**File Download:** `file-saver` library (`saveAs()`) for gallery image downloads and CSV export.

**Carousel:** Swiper.js CSS loaded globally.

**Color Picker:** `ngx-color-picker` for tags and project configuration.

**Not identified:** Virtual scrolling, audio/video players, clipboard API, device detection, frontend error boundaries.

**Location:** `packages/ui-core/core/src/lib/services/workspace/workspace-sync.service.ts`, `apps/gauzy/ngsw-config.prod.json`, `packages/ui-core/theme/src/lib/components/header/header.component.ts`, `packages/ui-core/shared/src/lib/dashboard/widget-layout/`, `packages/ui-core/shared/src/lib/gallery/gallery.component.ts`

---

## Section 3: Backend Concerns

### B1: Entrypoints

**Purpose:** All paths through which requests enter the NestJS backend.

**Implementation:**

- **REST Controllers:** 219 files. Two base patterns: `CrudController<T>` (~110, providing 8 CRUD endpoints) and `CrudFactory<T>` (7, with DTO-based validation pipes).
- **GraphQL Resolver:** 1 resolver (`@Resolver('Role')`) -- vestigial. Apollo Driver with schema-first `.gql` files.
- **CQRS Command Handlers:** ~208 `@CommandHandler()` classes via `CommandBus.execute()`.
- **CQRS Event Handlers:** 14 `@EventsHandler()` for fire-and-forget side effects.
- **TypeORM Entity Subscribers:** 62 `@EventSubscriber()` classes for entity lifecycle hooks.
- **Webhook Controllers:** GitHub Probot (`@Hook()`), Jira Atlassian Connect (dynamic factory), Zapier/Make.com subscriptions, OAuth callbacks (7 social + 6 integration).
- **CLI:** Bootstrap via `bootstrap(pluginConfig)`. Seed scripts via `NestFactory.createApplicationContext()`. Migration CLI via `yargs`.

**Location:** `packages/core/src/lib/core/crud/crud.controller.ts`, `packages/core/src/lib/core/crud/crud.factory.ts`, `packages/core/src/lib/role/role-entity.resolver.ts`, `apps/api/src/main.ts`, `packages/core/src/lib/bootstrap/index.ts`

---

### B2: Middleware

**Purpose:** Cross-cutting request/response processing layers.

**Implementation:**

- **NestMiddleware (10):** `RequestContextMiddleware` (CLS context), `TenantSettingsMiddleware`, `ApiCallLogMiddleware`, `IntegrationAiMiddleware`, `GithubMiddleware`, `MakeComMiddleware`, Sentry/PostHog request/trace middlewares.
- **NestInterceptor (10):** `TransformInterceptor` (global, `instanceToPlain`), `SensitiveRelationsInterceptor`, `SerializerInterceptor`, `CloudMigrateInterceptor`, `LazyFileInterceptor`, Sentry/PostHog interceptors.
- **Guards (13):** `AuthGuard` (global, `@Public()` bypass), `TenantPermissionGuard` (cached), `TenantBaseGuard`, `PermissionGuard`, `RoleGuard`, `ApiKeyAuthGuard`, `FeatureFlagGuard`, `OrganizationPermissionGuard`, `StatsGuard`, `FeatureFlagEnabledGuard`, plugin registry guards.
- **Pipes (4 custom):** `UUIDValidationPipe`, `ParseJsonPipe`, `BulkBodyLoadTransformPipe`, `TimeLogBodyTransformPipe`, plus `AbstractValidationPipe`.

**Location:** `packages/core/src/lib/core/context/request-context.middleware.ts`, `packages/core/src/lib/core/interceptors/transform.interceptor.ts`, `packages/core/src/lib/core/interceptors/sensitive-relations.interceptor.ts`, `packages/core/src/lib/shared/guards/`, `packages/core/src/lib/shared/pipes/`

---

### B3: Request Management

**Purpose:** Parsing, scoping, and contextualizing incoming requests.

**Implementation:**

- **Request Context (CLS-based):** `RequestContext` using `nestjs-cls` (AsyncLocalStorage). `RequestContextMiddleware` creates context per request via `this.clsService.run()`. Static methods: `currentTenantId()`, `currentRoleId()`, `currentUser()`, `currentUserId()`, `currentEmployeeId()`, `hasPermission()`, `getContextId()`.
- **Body Parsing:** Express `json({ limit: '50mb' })` and `urlencoded({ extended: true, limit: '50mb' })`.
- **Standard NestJS decorators:** `@Body()`, `@Query()`, `@Param()`, `@Headers()`. Custom header extraction: `Tenant-Id`, `Organization-Id`, `Language`, `X-Correlation-Id`.
- **class-validator + class-transformer:** Enabled via `useContainer()` for DI-aware custom validators.

**Location:** `packages/core/src/lib/core/context/request-context.ts`, `packages/core/src/lib/core/context/request-context.middleware.ts`, `packages/core/src/lib/app/app.module.ts` (ClsModule), `packages/core/src/lib/bootstrap/index.ts`

---

### B4: Request Routing

**Purpose:** Mapping incoming URLs to controller handlers.

**Implementation:**

- **Global Prefix:** `app.setGlobalPrefix('api')` -- all endpoints under `/api`.
- **No API Versioning:** No `@Version()`, `VersioningType`, or version-based routing. Single version API.
- **Controller-level paths:** `@Controller('/entity-name')` with `@Get`, `@Post`, `@Put`, `@Delete`, `@Patch`.
- **CrudController standard paths:** `/count`, `/pagination`, `/`, `/:id`, `/:id/soft` (soft delete), `/:id/recover`.
- **Trust proxy:** `app.set('trust proxy', true)` for reverse proxies.
- **CORS:** `origin: '*'`, credentials, explicit allowed headers.

**Location:** `packages/core/src/lib/bootstrap/index.ts`, `packages/core/src/lib/core/crud/crud.controller.ts`

---

### B5: Response Management

**Purpose:** Transforming and serializing outgoing responses.

**Implementation:**

- **Global TransformInterceptor:** `APP_INTERCEPTOR` using `instanceToPlain()` from class-transformer. Catches errors and re-throws as `HttpException`.
- **SensitiveRelationsInterceptor:** Permission-based stripping of sensitive relation data via `@SensitiveRelations()` decorator and `RequestContext` permission checks.
- **CloudMigrateInterceptor:** Unwraps Axios response objects for Gauzy Cloud endpoints.
- **@HttpCode():** Used selectively (~100+ occurrences). Most endpoints rely on NestJS defaults.
- **@ApiResponse():** Extensive Swagger documentation. `CrudController` declares 401/403 globally.

**Location:** `packages/core/src/lib/core/interceptors/transform.interceptor.ts`, `packages/core/src/lib/core/interceptors/sensitive-relations.interceptor.ts`, `packages/core/src/lib/app/app.module.ts`

---

### B6: Public API Management

**Purpose:** API documentation, authentication schemes, and public endpoint marking.

**Implementation:**

- **Swagger/OpenAPI:** `@nestjs/swagger` with `DocumentBuilder`. Three auth schemes: Bearer JWT, API Key (`X-API-Key`), OAuth2. Three server environments (dev/demo/prod).
- **Endpoints:** `/swg` (Swagger UI), `/docs` (Scalar UI with CDN fallback), `/swg-json` (OpenAPI JSON).
- **@ApiTags():** ~188 controller-level tags.
- **@Public() decorator:** Custom decorator using `SetMetadata(PUBLIC_METHOD_METADATA, true)`. 66 occurrences across 40 files for unauthenticated access.
- **Global AuthGuard:** Applied via `app.useGlobalGuards()`. Respects `@Public()` via Reflector.
- **No API versioning.**

**Location:** `packages/core/src/lib/bootstrap/swagger.ts`, `packages/common/src/lib/decorators/public.decorator.ts`, `packages/core/src/lib/bootstrap/index.ts`

---

### B7: Caching

**Purpose:** Reducing database load through multi-layer caching.

**Implementation:**

- **Two-layer architecture:** L1 in-memory (CacheableMemory, LRU 10,000 entries, 1h TTL) + L2 Redis (7-day TTL) when `REDIS_ENABLED=true`. Falls back to single in-memory layer.
- **Libraries:** `@nestjs/cache-manager`, `cacheable`, `keyv`, `@keyv/redis` (`createKeyvNonBlocking` for non-blocking Redis writes).
- **Registration:** `NestCacheModule.registerAsync()` with `isGlobal: true`. Conditional on `REDIS_ENABLED`.
- **Cache usage:** `@Inject(CACHE_MANAGER)` in guards (e.g., `TenantPermissionGuard` caches permission checks).
- **Non-blocking Redis:** `disableOfflineQueue: true`, `throwOnConnectError: false` -- Redis failures do not block requests.

**Location:** `packages/core/src/lib/app/app.module.ts` (cache configuration), `packages/core/src/lib/shared/guards/tenant-permission.guard.ts`

---

### B8: Application Lifecycle

**Purpose:** Startup initialization, graceful shutdown, and module lifecycle management.

**Implementation:**

- **Bootstrap sequence:** `apps/api/src/main.ts` -> `bootstrap(pluginConfig)` -> `NestFactory.create(BootstrapModule)` -> configure middleware/guards/CORS/sessions/Swagger -> auto-seed if empty -> `app.listen()`.
- **Shutdown hooks:** `app.enableShutdownHooks()`.
- **OnModuleInit (11):** `AppModule` sets `ClsService` in `RequestContext`; `EventBus` subscribes handlers; `EmailTemplateReaderService` loads templates; services discover entity metadata.
- **OnApplicationBootstrap (1):** `AppBootstrapLogger` logs startup info.
- **Plugin lifecycle:** `IOnPluginBootstrap` / `IOnPluginDestroy` on 20 plugins via `PluginModule` reflection.
- **Process handlers:** `uncaughtException`/`unhandledRejection` when Sentry not configured.
- **Unleash:** Feature flag client initialized at module load time.

**Location:** `packages/core/src/lib/bootstrap/index.ts`, `packages/core/src/lib/app/app.module.ts`, `packages/core/src/lib/app/app-bootstrap-logger.ts`, `packages/core/src/lib/event-bus/event-bus.ts`

---

### B9: DX Tools

**Purpose:** Developer experience tooling for debugging and exploration.

**Implementation:**

- **Swagger UI** (`/swg`): Interactive API explorer.
- **Scalar UI** (`/docs`): Modern API reference.
- **GraphQL Playground**: Apollo Playground at `/graphql`.
- **Compodoc**: API documentation via `yarn doc:build-serve`.
- **Nx Dependency Graph**: `yarn dep-graph`.
- **Bundle Report**: `yarn bundle-report`.
- **No dedicated REPL/sandbox/admin panel.**

**Location:** `packages/core/src/lib/bootstrap/swagger.ts`, `packages/core/src/lib/graphql/graphql.module.ts`

---

### B10: Persistence

**Purpose:** Database access, ORM configuration, migrations, and query building.

**Implementation:**

- **Triple-ORM setup:** `DatabaseModule` (global) registers `TypeOrmModule.forRootAsync()`, `MikroOrmModule.forRootAsync()`, `KnexModule.forRootAsync()` simultaneously.
- **Dual-ORM entity definitions:** Custom `@MultiORMEntity()`, `@MultiORMColumn()`, `@MultiORMManyToOne()` decorators apply both TypeORM and MikroORM decorators.
- **Paired repositories:** Every entity has `TypeOrm*Repository` and `MikroOrm*Repository`.
- **Multi-ORM services:** `CrudService<T>` (12) and `TenantAwareCrudService<T>` (133+) branch at runtime via `switch(this.ormType)`.
- **Multi-ORM Query Builder:** `multiORMCreateQueryBuilder()` factory with unified `IQueryBuilder<T>`.
- **Direct QueryBuilder/Raw SQL:** `prepareSQLQuery()` adapts SQL dialects (quotes to backticks for MySQL).
- **Migrations:** 100+ files with multi-DB support (`switch(queryRunner.connection.options.type)` for SQLite/PostgreSQL/MySQL).
- **Supported DBs:** PostgreSQL (production), MySQL, SQLite/better-sqlite3 (default dev).
- **Connection pooling:** Configurable via `DB_POOL_SIZE` (default 40).

**Location:** `packages/core/src/lib/database/database.module.ts`, `packages/core/src/lib/core/crud/crud.service.ts`, `packages/core/src/lib/core/crud/tenant-aware-crud.service.ts`, `packages/core/src/lib/core/decorators/entity/`, `packages/core/src/lib/core/orm/query-builder/`, `packages/core/src/lib/database/migrations/`

---

### B11: Search

**Not identified.** OpenSearch listed as infrastructure component (Docker Compose) but no `SearchModule`, OpenSearch client integration, or full-text search service found in backend code. Platform relies on database-level search (LIKE queries, TypeORM query builders).

---

### B12: Scheduling

**Not identified.** No `@Cron()` decorators, `ScheduleModule`, or `@nestjs/schedule` usage in backend. No periodic background jobs. Periodic timers (`setInterval`) exist only in MCP and desktop tiers.

---

### B13: Queues/Jobs

**Not identified.** No Bull, BullMQ, `@nestjs/bull`, or queue library in backend. The only `better-queue` usage is in `packages/desktop-activity/` (Electron desktop tier). Backend uses in-process alternatives: CQRS `CommandBus.execute()` (awaited), CQRS `EventBus.publish()` (14 fire-and-forget handlers), custom RxJS `EventBus` (5 event types, 32 publish sites).

---

### B14: Multi-tenancy

**Purpose:** Data isolation between tenants sharing the platform.

**Implementation:**

- **Entity hierarchy:** `BaseEntity` -> `TenantBaseEntity` (adds `tenantId` + `tenant` relation) -> `TenantOrganizationBaseEntity` (adds `organizationId` + `organization` relation). Nearly all entities extend these.
- **TenantAwareCrudService (133+):** Automatically injects `tenantId` from `RequestContext.currentTenantId()` into all query filters. Uses `nestjs-cls` (AsyncLocalStorage).
- **Employee filtering:** `skipEmployeeFilter` flag in CLS context for automatic employee filtering.
- **Guards:** `TenantBaseGuard` / `TenantPermissionGuard` verify tenant membership.
- **Subscriber enforcement:** `TenantOrganizationBaseEntitySubscriber` auto-sets tenant/organization IDs on creation.
- **Per-tenant overrides:** Custom SMTP, file storage provider, feature flags, analytics settings.

**Location:** `packages/core/src/lib/core/entities/tenant-base.entity.ts`, `packages/core/src/lib/core/entities/tenant-organization-base.entity.ts`, `packages/core/src/lib/core/crud/tenant-aware-crud.service.ts`, `packages/core/src/lib/core/context/request-context.ts`, `packages/core/src/lib/tenant/`

---

### B15: Health Checks

**Purpose:** Application health endpoints for monitoring and probes.

**Implementation:**

- **Endpoint:** `GET /api/health` (public via `@Public()`).
- **Libraries:** `@nestjs/terminus` (`HealthCheckService`, `TypeOrmHealthIndicator`, `MikroOrmHealthIndicator`, `DiskHealthIndicator`).
- **4 checks:** Database (dual-ORM aware), storage/disk (99.999999% threshold), cache, Redis (when `REDIS_ENABLED=true`).
- **Each check returns `{ status: 'up'|'down', message }`.**

**Location:** `packages/core/src/lib/health/health.controller.ts`, `packages/core/src/lib/health/health.service.ts`, `packages/core/src/lib/health/indicators/`

---

### B16: Data Streaming

**Not identified** in the NestJS backend API. No `@Sse()`, Server-Sent Events, or WebSocket server in main API. SSE and WebSocket exist only in the MCP tier for AI agent communication. `@nestjs/websockets` and `@nestjs/platform-socket.io` are dependencies but unused.

---

### B17: Other Technical Concerns (Backend)

**Database Seeding:** 5 seed variants via `NestFactory.createApplicationContext(SeederModule.forPlugins())`: default, all (~10 min), ever, jobs, module. Auto-seeds on first start if no users found.
- Location: `packages/core/src/lib/core/seeds/`

**Soft Delete:** Built into `BaseEntity` via `SoftDeletableBaseEntity` using `@DeleteDateColumn()` (TypeORM) + `@SoftDeletable()` (MikroORM). `CrudController` provides `DELETE /:id/soft` and `PUT /:id/recover`. Tracks `deletedAt`, `deletedByUserId`.
- Location: `packages/core/src/lib/core/entities/base.entity.ts`

**Audit Trail (Activity Logging):** `ActivityLogModule` with CQRS event handler. `ActivityLogEntity` stores entity type, action (CREATE/UPDATE/DELETE), data, previous data, user, timestamp. `ApiCallLogModule` logs API requests.
- Location: `packages/core/src/lib/activity-log/`, `packages/core/src/lib/api-call-log/`

**Rate Limiting:** `ThrottlerModule` from `@nestjs/throttler`, conditional on `THROTTLE_ENABLED`. Custom `ThrottlerBehindProxyGuard` extracts real IP from Cloudflare `cf-connecting-ip`. Registered as `APP_GUARD` when enabled.
- Location: `packages/core/src/lib/throttler/`

**Outgoing Webhooks:** Zapier/Make.com CQRS event handlers push timer events to registered webhook URLs.
- Location: `packages/plugins/integration-zapier/src/lib/handlers/`, `packages/plugins/integration-make-com/src/lib/handlers/`

**Image Processing:** Jimp for server-side thumbnail generation. `image.resize(250, Jimp.AUTO)` in screenshot and image-asset subscribers.
- Location: `packages/core/src/lib/time-tracking/screenshot/screenshot.subscriber.ts`, `packages/core/src/lib/image-asset/image-asset.subscriber.ts`

**Template Engines:** Handlebars for email template rendering (`EmailTemplateRenderService`). MJML for responsive email markup (24 files). `accounting-template` module for invoice/estimate documents.
- Location: `packages/core/src/lib/email-send/email-template-render.service.ts`, `packages/core/src/lib/email-template/`

**Static File Serving:** `ServeStaticModule.forRootAsync()` for Angular SPA and static assets.
- Location: `packages/core/src/lib/app/app.module.ts`

**Session Management:** `express-session` with Redis store (production) or in-memory (development). `connect-redis` for Redis sessions. Prefix: `gauzyprodsess:` / `gauzydevsess:`.
- Location: `packages/core/src/lib/bootstrap/redis-store.ts`

**Backend i18n:** `nestjs-i18n` with `I18nModule.forRoot()`, `HeaderResolver(['language'])`.
- Location: `packages/core/src/lib/app/app.module.ts`

**2FA/MFA:** Not identified.

---

## Summary

| Section  | Identified | Not Identified | Not Applicable |
| -------- | ---------- | -------------- | -------------- |
| General  | 27         | 0              | 0              |
| Frontend | 13         | 0              | 0              |
| Backend  | 13         | 4              | 0              |
| **Total**| **53**     | **4**          | **0**          |

**Not Identified (Backend):**

| Phase | Area | Notes |
| ----- | ---- | ----- |
| B11 | Search | OpenSearch in infrastructure but no backend code integration |
| B12 | Scheduling | No `@Cron()` or `@nestjs/schedule`. Timers only in MCP/desktop tiers |
| B13 | Queues/Jobs | No Bull/BullMQ. Uses in-process CQRS and RxJS EventBus instead |
| B16 | Data Streaming | No SSE/WebSocket in main API. Only in MCP tier for AI agents |

### Key Architectural Observations

1. **No traditional message queue or scheduler infrastructure** in the backend. All async processing is in-process (RxJS EventBus, CQRS, TypeORM subscribers).
2. **Dual-ORM is the defining persistence pattern** -- every entity has paired TypeORM + MikroORM repositories with runtime ORM selection.
3. **Six coexisting event dispatch mechanisms** (Custom RxJS EventBus, NestJS CQRS Events, NestJS CQRS Commands, TypeORM Subscribers, Node.js EventEmitter, Electron IPC).
4. **Three-layer feature flag system** (environment variables, Unleash server, database per-organization toggles).
5. **Multi-tier analytics** (PostHog, Jitsu, Google Analytics) with multi-tenant client caching and global entity subscriber that pushes ALL CRUD events.
6. **REST-first API** (~219 controllers vs. 1 vestigial GraphQL resolver).
7. **No real-time push to browser clients** from the main API despite WebSocket/Socket.IO dependencies being listed.
8. **Desktop tier has independent data infrastructure** (Knex + better-sqlite3, separate from backend's TypeORM/MikroORM).
