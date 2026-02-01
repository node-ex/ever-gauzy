# Ever Gauzy Platform -- Types of Entrypoints and Exit Points

This document catalogues the distinct **types** of entrypoints and exit points used across the Ever Gauzy platform. It does not list individual endpoints -- only the architectural patterns and conventions through which data enters and leaves the system.

---

## Part 1: Entrypoint Types

### 1.1 API Entrypoints

#### 1.1.1 REST API Controllers (NestJS)

The primary API surface. ~219 controller files serving HTTP REST endpoints under the global `/api` prefix.

**Code patterns:**

- **CrudController inheritance** (~110 controllers): Extends `CrudController<T>` providing 8 standard CRUD endpoints (count, pagination, findAll, findById, create, update, delete, softDelete+recover). Decorators: `@Controller()`, `@ApiTags()`, `@Get/@Post/@Put/@Delete()`, `@ApiBearerAuth()`, `@ApiOperation()`, `@ApiResponse()`
- **CrudFactory inheritance** (7 controllers): Factory function `CrudFactory<>()` generating a base class with DTO-based validation via `@UsePipes(AbstractValidationPipe)`
- **Standalone controllers**: Custom controllers without CRUD base classes for specialized endpoints (auth, statistics, import/export, timer)
- **Dynamic/factory controllers**: `getControllerClass()` factory functions generating controllers at runtime (used by Jira and GitHub Probot integrations)
- **Public endpoints** (~40 files): `@Public()` decorator bypasses global `AuthGuard` for unauthenticated access (health checks, public pages, OAuth callbacks)

**Example files:**

- `packages/core/src/lib/core/crud/crud.controller.ts`
- `packages/core/src/lib/employee/employee.controller.ts`
- `packages/core/src/lib/auth/auth.controller.ts`
- `packages/core/src/lib/core/crud/crud.factory.ts`
- `packages/core/src/lib/public-share/employee/public-employee.controller.ts`

#### 1.1.2 GraphQL API (Apollo/NestJS GraphQL)

Minimal GraphQL surface -- schema-first approach with `.gql` files. Only 1 resolver for the `Role` entity. Appears vestigial; REST is the primary API.

**Code patterns:**

- Schema files: `role.type.gql` (type definitions), `role.api.gql` (Query/Mutation definitions)
- Resolver class: `@Resolver('Role')` decorator
- Apollo Driver configured in `GraphQLModule` with plugin schema extension support

**Example files:**

- `packages/core/src/lib/graphql/graphql.module.ts`
- `packages/core/src/lib/role/role-entity.resolver.ts`
- `packages/core/src/lib/role/schema/role.api.gql`

#### 1.1.3 OpenAPI/Swagger Documentation Layer

Documents the REST API. Three authentication schemes: Bearer JWT, API Key (`X-API-Key` header), OAuth2 authorization code flow.

**Code patterns:**

- `DocumentBuilder` configuration in bootstrap
- Controllers tagged with `@ApiTags()` (188 occurrences)
- Endpoints at `/swg` (Swagger UI), `/docs` (Scalar UI), `/swg-json` (OpenAPI JSON)

**Example files:**

- `packages/core/src/lib/bootstrap/swagger.ts`

#### 1.1.4 MCP Server (JSON-RPC 2.0 over HTTP/SSE and WebSocket)

Model Context Protocol service exposing 27+ tool modules for AI agent integration. Separate from the main NestJS API.

**Code patterns:**

- `registerTool(server, name, description, zodSchema, callback)` helper for tool registration
- HTTP Transport: Express.js with `POST /sse` (JSON-RPC), `GET /sse/events` (SSE stream)
- WebSocket Transport: `ws` library with JSON-RPC 2.0 messages
- Stdio Transport: for direct CLI usage (Claude Desktop)

**Example files:**

- `packages/mcp-server/src/lib/mcp-server.ts`
- `packages/mcp-server/src/lib/transports/http-transport.ts`
- `packages/mcp-server/src/lib/transports/websocket-transport.ts`
- `packages/mcp-server/src/lib/tools/tool-helper.ts`
- `packages/mcp-server/src/lib/tools/tasks.ts`

#### 1.1.5 OAuth2 Authorization Server (MCP Auth)

Dedicated Express-based OAuth2 server (port 3003) implementing RFCs 6749, 7517, 7591, 7662, 8414 for MCP client authentication.

**Code patterns:**

- Raw Express app (not NestJS controllers) mounted via `expressApp.use('/', oauthService.getOAuthApp())`
- Endpoints: `/oauth2/authorize`, `/oauth2/token`, `/oauth2/register`, `/oauth2/introspect`, `/oauth2/userinfo`, `/.well-known/oauth-authorization-server`
- CSRF protection via `csrf-csrf` double-submit cookie pattern

**Example files:**

- `packages/auth/src/lib/mcp/server/oauth-authorization-server.ts`
- `apps/mcp-auth/src/mcp-oauth/mcp-oauth.service.ts`
- `packages/auth/src/lib/mcp/server/oauth-token-manager.ts`

#### 1.1.6 WakaTime-Compatible API (Protocol Emulation)

Implements a subset of the WakaTime API protocol at `/v1/users/current/wakatime`, allowing IDE plugins to send heartbeat data to Gauzy instead of WakaTime.

**Code patterns:**

- Standard NestJS controller emulating WakaTime endpoints
- `POST /heartbeats.bulk` (HTTP 202), `POST /heartbeats`, `GET /summaries`
- Extracts metadata from `User-Agent` and `X-Machine-Name` headers

**Example files:**

- `packages/plugins/integration-wakatime/src/lib/wakatime.controller.ts`
- `packages/plugins/integration-wakatime/src/lib/wakatime.service.ts`

---

### 1.2 Webhook/Callback Entrypoints

#### 1.2.1 Social OAuth Login Callbacks (Passport-Based)

7 controllers handling OAuth redirect callbacks for user authentication. Each delegates to `SocialAuthService.validateOAuthLoginEmail()` then redirects to Angular frontend with JWT tokens.

**Code patterns:**

- `@UseGuards(FeatureFlagEnabledGuard, AuthGuard('<strategy>'))` on `@Get('/<provider>/callback')` routes
- All marked `@Public()`, feature-flagged per provider
- Providers: Google, Facebook, Twitter, GitHub, LinkedIn, Microsoft, Auth0

**Example files:**

- `packages/auth/src/lib/google/google.controller.ts`
- `packages/auth/src/lib/microsoft/microsoft.controller.ts`
- `packages/auth/src/lib/social-auth.service.ts`

#### 1.2.2 Integration OAuth Authorization Callbacks

6 controllers receiving OAuth authorization codes from external services (not for user login -- for connecting integrations to a tenant).

**Code patterns:**

- `@Get('/callback')` routes marked `@Public()`, receiving `code` + `state` query parameters
- Redirect to `postInstallUrl` from ConfigService
- Variations: OAuth2 (HubStaff, Zapier, Make.com, ActivePieces, GitHub App), OAuth 1.0a (Upwork)

**Example files:**

- `packages/plugins/integration-github/src/lib/github/github-authorization.controller.ts`
- `packages/plugins/integration-hubstaff/src/lib/hubstaff-authorization.controller.ts`
- `packages/plugins/integration-upwork/src/lib/upwork-authorization.controller.ts`
- `packages/plugins/integration-activepieces/src/lib/activepieces-authorization.controller.ts`
- `packages/plugins/integration-zapier/src/lib/zapier-authorization.controller.ts`

#### 1.2.3 Probot GitHub Webhook Receivers

Custom `@Hook()` decorator routing GitHub webhook events to handler methods. Events dispatched via `ProbotDiscovery` on application bootstrap.

**Code patterns:**

- `@Hook(['issues.opened'])` decorator sets metadata for Probot event routing
- Events: `installation.deleted`, `issues.opened/edited/labeled/unlabeled`

**Example files:**

- `packages/plugins/integration-github/src/lib/github/github.hooks.controller.ts`
- `packages/plugins/integration-github/src/lib/probot/hook.decorator.ts`
- `packages/plugins/integration-github/src/lib/probot/probot.discovery.ts`

#### 1.2.4 Jira Atlassian Connect Webhook Receivers

Dynamic controller factory receiving Jira webhook events and lifecycle callbacks.

**Code patterns:**

- `getControllerClass()` factory generating controller with configurable paths
- Events: `POST /issue-created`, `/issue-updated`, `/issue-deleted`, `/installed`, `/uninstalled`
- `GET /atlassian-connect.json` app descriptor

**Example files:**

- `packages/plugins/integration-jira/src/lib/jira.controller.ts`

#### 1.2.5 Automation Platform Webhook Receivers

Zapier and Make.com webhook subscription management and event reception endpoints.

**Code patterns:**

- Zapier: `POST /integration/zapier/webhooks` (subscribe), `DELETE .../:id` (unsubscribe)
- Make.com: `POST /integration/make-com/` (receive webhook events)

**Example files:**

- `packages/plugins/integration-zapier/src/lib/zapier-webhook.controller.ts`
- `packages/plugins/integration-make-com/src/lib/make-com.controller.ts`

#### 1.2.6 Integration OAuth2 Token Server Endpoints (Gauzy as Provider)

Gauzy acts as OAuth2 authorization server for external platforms (Zapier, Make.com, ActivePieces), issuing tokens that those platforms use to call back into Gauzy.

**Code patterns:**

- `POST /integration/zapier/token` and `/refresh-token` (code exchange)
- `POST /integration/make-com/token`
- `POST /integration/activepieces/oauth/token` (with HMAC-signed state)

**Example files:**

- `packages/plugins/integration-zapier/src/lib/zapier.controller.ts`
- `packages/plugins/integration-make-com/src/lib/make-com.controller.ts`
- `packages/plugins/integration-activepieces/src/lib/activepieces-authorization.controller.ts`

#### 1.2.7 Email Verification Token/Code Endpoints

Receives verification tokens from email links and confirmation codes.

**Code patterns:**

- `POST /api/auth/email/verify` (JWT token from email link)
- `POST /api/auth/email/verify/code` (6-digit code)
- Guarded by `FeatureFlagGuard(FEATURE_EMAIL_VERIFICATION)`, all `@Public()`

**Example files:**

- `packages/core/src/lib/auth/email-verification.controller.ts`
- `packages/core/src/lib/invite/invite.controller.ts`

---

### 1.3 Background Job Entrypoints

#### 1.3.1 TypeORM Entity Subscribers

~62 subscriber classes hooking into entity CRUD lifecycle events (beforeCreate, afterCreate, afterLoad, afterUpdate, afterDelete, afterSoftRemove).

**Code patterns:**

- `@EventSubscriber()` classes extending `BaseEntityEventSubscriber<T>`
- Override lifecycle methods: `beforeEntityCreate()`, `afterEntityLoad()`, etc.
- Base class hierarchy: `EntityEventSubscriber` -> `BaseEntityEventSubscriber` -> domain subscribers

**Example files:**

- `packages/core/src/lib/core/entities/subscribers/base-entity-event.subscriber.ts`
- `packages/core/src/lib/employee/employee.subscriber.ts`
- `packages/core/src/lib/user/user.subscriber.ts`
- `packages/core/src/lib/time-tracking/screenshot/screenshot.subscriber.ts`
- `packages/plugins/jitsu-analytics/src/lib/jitsu-events.subscriber.ts`

#### 1.3.2 NestJS CQRS Command Handlers

~208 command handlers implementing `ICommandHandler`, dispatched via `CommandBus.execute()`. Decouple execution but are typically awaited (not fire-and-forget).

**Code patterns:**

- `@CommandHandler(SomeCommand)` decorator implementing `ICommandHandler<SomeCommand>`
- Invoked via `this.commandBus.execute(new SomeCommand(...))`

**Example files:**

- `packages/core/src/lib/time-tracking/timer/commands/handlers/start-timer.handler.ts`
- `packages/core/src/lib/tasks/commands/handlers/task-create.handler.ts`
- `packages/plugins/integration-github/src/lib/github/commands/handlers/task.update-or-create.handler.ts`

#### 1.3.3 NestJS CQRS Event Handlers

14 truly asynchronous fire-and-forget event handlers for side effects (webhook notifications, activity logging, mention creation).

**Code patterns:**

- `@EventsHandler(SomeEvent)` implementing `IEventHandler<SomeEvent>`
- Publisher does not await the handler

**Example files:**

- `packages/core/src/lib/activity-log/events/handlers/activity-log.handler.ts`
- `packages/core/src/lib/mention/events/handlers/mention.handler.ts`
- `packages/plugins/integration-zapier/src/lib/handlers/zapier-timer-started.handler.ts`
- `packages/plugins/integration-make-com/src/lib/handlers/timer-started.handler.ts`

#### 1.3.4 Custom RxJS EventBus Handlers

Custom `EventBus` built on RxJS `Subject`. Handlers subscribe via `eventBus.ofType(EventType).pipe(tap(...)).subscribe()`.

**Code patterns:**

- Subscription setup in `onModuleInit()`, teardown in `onModuleDestroy()`
- 5 event types: `AccountRegistrationEvent`, `AccountVerifiedEvent`, `TaskEvent`, `IntegrationEvent`, `ScreenshotEvent`
- 32 `eventBus.publish()` call sites across 20+ service files

**Example files:**

- `packages/core/src/lib/event-bus/event-bus.ts`
- `packages/core/src/lib/event-bus/events/handlers/account-registration.handler.ts`
- `packages/plugins/integration-github/src/lib/github/github-event.subscriber.ts`
- `packages/plugins/integration-ai/src/lib/integration-ai-event.subscriber.ts`

#### 1.3.5 Periodic Cleanup Timers (setInterval)

`setInterval` with `.unref()` for periodic housekeeping of sessions, tokens, CSRF tokens, rate limiter entries, and dead connections.

**Code patterns:**

- MCP tier: session cleanup (5 min), metrics collection (60s), event tracking (5s), WebSocket heartbeat (30s), rate limiter cleanup (1h)
- Auth tier: expired token cleanup (1h), expired authorization code cleanup (5 min)

**Example files:**

- `packages/mcp-server/src/lib/session/session-store.ts`
- `packages/mcp-server/src/lib/transports/websocket-transport.ts`
- `packages/auth/src/lib/mcp/server/oauth-token-manager.ts`

#### 1.3.6 Desktop Timer/Activity Tracking Loops

1-second `setInterval` loops for time tracking, activity counting, keyboard/mouse monitoring, AFK detection, and screenshot scheduling in Electron apps.

**Code patterns:**

- `setInterval(() => this.tickHandler(), 1000)` for time tracking ticks
- Activity percentage counting per second (keyboard, mouse, system)
- Configurable screenshot intervals

**Example files:**

- `packages/desktop-activity/src/lib/kb-mouse-timer.ts`
- `packages/desktop-activity/src/lib/desktop-event-counter.ts`
- `packages/desktop-lib/src/lib/desktop-timer.ts`
- `packages/desktop-lib/src/lib/desktop-active-window.ts`

#### 1.3.7 Desktop Task Queue System (better-queue + SQLite)

6 persistent queues (timer, timeslot, screenshot -- each with a primary + retry queue) backed by SQLite. Retry queues: `maxRetries: 20`, `retryDelay: 15s`. Worker polls network connectivity every 15s.

**Code patterns:**

- `new Queue(callback, { concurrent, maxRetries, filter })` with `.use(sqliteStore)`
- Online/offline detection via `is-online` library
- Queue pause/resume based on connectivity

**Example files:**

- `packages/desktop-activity/src/lib/desktop-queue.ts`
- `packages/desktop-activity/src/lib/queue-store.ts`

#### 1.3.8 Desktop Child Process Management

`child_process.fork()` to spawn NestJS API server processes from within Electron apps, with a custom `@Timeout(5 min)` decorator for startup guard.

**Code patterns:**

- `ChildProcessFactory.createProcess(path, env, signal, options)` wrapping `fork()`
- `ServerTask` abstract base class with `runTask()` under timeout

**Example files:**

- `packages/desktop-lib/src/lib/server/service/server-task.ts`
- `packages/desktop-lib/src/lib/server/utils/child-process-factory.ts`

---

### 1.4 CLI Entrypoints

#### 1.4.1 NestJS Backend Bootstrap (Shared)

Single centralized `bootstrap()` function from `@gauzy/core` handling NestFactory.create, middleware, Swagger, CORS, sessions, auth guards, and DB seeding.

**Code patterns:**

- `import { bootstrap } from '@gauzy/core'; bootstrap(pluginConfig)`
- Configures: global prefix `/api`, 50MB body limit, Helmet (prod), auto-seeding

**Example files:**

- `apps/api/src/main.ts`
- `packages/core/src/lib/bootstrap/index.ts`

#### 1.4.2 NestJS Standalone Bootstrap

Applications creating NestJS apps directly with `NestFactory.create()` without the shared bootstrap.

**Code patterns:**

- `NestFactory.create(AppModule, ...)` with custom middleware setup

**Example files:**

- `apps/desktop-api/src/main.ts`
- `apps/mcp-auth/src/main.ts`

#### 1.4.3 Angular SPA Bootstrap

5 Angular applications using `platformBrowser().bootstrapModule(AppModule)` with Akita state management.

**Code patterns:**

- Akita config: `persistState({ key: '_gauzyStore' })`, `akitaConfig({ resettable: true })`
- Production mode: `enableProdMode()`, `enableAkitaProdMode()`

**Example files:**

- `apps/gauzy/src/main.ts`
- `apps/desktop/src/main.ts`
- `apps/desktop-timer/src/main.ts`
- `apps/agent/src/main.ts`

#### 1.4.4 Electron Main Process Entry Points

5 Electron applications using `app.on('ready')` or `app.whenReady()` to initialize windows, IPC handlers, menus/trays, child processes, and native OS integration. 600-900 lines each.

**Code patterns:**

- `app.requestSingleInstanceLock()` for single-instance enforcement
- `fork(path.join(__dirname, './desktop-api/main.js'))` for embedded API
- Extensive `ipcMain.on()`/`ipcMain.handle()` registrations
- Local SQLite DB setup via `ProviderFactory`

**Example files:**

- `apps/desktop/src/index.ts`
- `apps/desktop-timer/src/index.ts`
- `apps/server/src/index.ts`
- `apps/server-api/src/index.ts`
- `apps/agent/src/index.ts`

#### 1.4.5 Standalone MCP Server (Node.js)

Pure Node.js process starting MCP server with `@modelcontextprotocol/sdk`. Supports stdio and HTTP transport modes, `--test` flag.

**Code patterns:**

- `createAndStartMcpServer()` with transport factory
- `process.on('SIGINT', ...)` / `process.on('SIGTERM', ...)` handlers

**Example files:**

- `apps/mcp/src/index.ts`
- `packages/mcp-server/src/lib/mcp-server.ts`

#### 1.4.6 Yargs CLI Tools (Migration/Seed Module)

Uses `yargs` for database migration commands and module-specific seeding.

**Code patterns:**

- `yargs.command({ command: 'migration:run', handler() {...} })` for migrations
- `yargs(process.argv).argv` for `--name` parameter in seed module

**Example files:**

- `apps/api/src/migration.ts`
- `packages/core/src/lib/database/migration.ts`
- `packages/core/src/lib/core/seeds/seed-module.ts`

#### 1.4.7 Database Seed Script Entrypoints

Standalone scripts creating headless NestJS context via `NestFactory.createApplicationContext()`. Two-layer design: thin app-level wrappers delegating to core implementation.

**Code patterns:**

- `NestFactory.createApplicationContext(SeederModule.forPlugins())` -- no HTTP server
- 5 seed variants: default, all (~10 min), ever, jobs, module

**Example files:**

- `packages/core/src/lib/core/seeds/seed.ts`
- `packages/core/src/lib/core/seeds/seed-all.ts`
- `apps/api/src/seed.ts`

#### 1.4.8 Build/Configuration Scripts

TypeScript scripts using `yargs` + `ts-node` for build-time operations (environment file generation, icon generation, Electron packaging, translation management).

**Code patterns:**

- `import { argv } from 'yargs'` for CLI argument parsing
- IIFE patterns `(async () => { ... })()`

**Example files:**

- `.scripts/configure.ts`
- `.scripts/icon-utils/icon-factory.ts`
- `.scripts/electron-package-utils/package-util.ts`
- `.scripts/translation/translation-util.ts`

---

### 1.5 Event/Message Entrypoints

#### 1.5.1 Electron IPC Handlers

209 registrations across 16 files for renderer-to-main process communication.

**Code patterns:**

- `ipcMain.on('channel', (event, arg) => {...})` -- fire-and-forget
- `ipcMain.handle('CHANNEL', async (event, arg) => {...})` -- request-response
- `webContents.send('channel', data)` -- main-to-renderer push (97 occurrences)
- Specialized: `ActivityWatchEventManager` (9 channels), `ElectronPluginListener` (13 channels)

**Example files:**

- `packages/desktop-lib/src/lib/desktop-ipc.ts`
- `apps/agent/src/main/init/ipcMain.ts`
- `packages/desktop-lib/src/lib/desktop-tray.ts`
- `packages/desktop-lib/src/lib/plugin-system/events/plugin.event.ts`

#### 1.5.2 Node.js EventEmitter Subclasses

8 custom singleton EventEmitter classes for cross-component communication within Electron main process.

**Code patterns:**

- Classes extending `EventEmitter` with domain-specific `emit()`/`on()` wrappers
- Singleton pattern for global event channels

**Example files:**

- `packages/desktop-lib/src/lib/plugin-system/events/plugin-event.manager.ts`
- `packages/desktop-lib/src/lib/error-handler/error-event-manager.ts`
- `packages/desktop-lib/src/lib/offline/desktop-offline-mode-handler.ts`
- `packages/desktop-activity/src/lib/kb-mouse.ts`
- `packages/desktop-lib/src/lib/desktop-server.ts`

#### 1.5.3 Electron App Lifecycle Events

~30 `app.on()` registrations across 6 Electron entry points for application lifecycle events (ready, before-quit, window-all-closed, activate, second-instance).

**Code patterns:**

- `app.on('ready', async () => {...})` or `app.whenReady().then(...)`

**Example files:**

- `apps/desktop/src/index.ts`
- `apps/desktop-timer/src/index.ts`
- `apps/server/src/index.ts`

#### 1.5.4 Electron Platform Event Listeners

13 handlers for system-level events from Electron platform APIs.

**Code patterns:**

- `powerMonitor.on('suspend'|'resume'|'lock-screen'|'unlock-screen')`
- `autoUpdater.on('update-downloaded'|'update-available'|'download-progress'|'error')`
- `nativeTheme.on('updated')`

**Example files:**

- `packages/desktop-lib/src/lib/desktop-power-manager.ts`
- `packages/desktop-lib/src/lib/desktop-updater.ts`

#### 1.5.5 Process-Level Signal/Exception Handlers

14 registrations across 8 files for process signals and unhandled errors.

**Code patterns:**

- `process.on('uncaughtException', ...)`, `process.on('unhandledRejection', ...)`
- `process.on('SIGINT', ...)`, `process.on('SIGTERM', ...)`

**Example files:**

- `packages/core/src/lib/bootstrap/index.ts`
- `packages/mcp-server/src/lib/mcp-server.ts`
- `apps/mcp/src/index.ts`

#### 1.5.6 NestJS Lifecycle Hooks as Event Entry Points

NestJS lifecycle interfaces used for initialization and teardown.

**Code patterns:**

- `OnModuleInit` (14 implementations): set up subscriptions, initialize integrations
- `OnApplicationBootstrap` (2): startup logging, Probot hook mounting
- `OnApplicationShutdown` (3): cleanup

**Example files:**

- `packages/core/src/lib/app/app.module.ts`
- `packages/plugins/integration-github/src/lib/probot/probot.discovery.ts`

#### 1.5.7 Custom Plugin Lifecycle Hooks

20 plugins implementing `IOnPluginBootstrap`/`IOnPluginDestroy` interfaces, invoked by `PluginModule` via reflection.

**Code patterns:**

- `@GauzyCorePlugin({...})` decorator on module class
- `implements IOnPluginBootstrap, IOnPluginDestroy`
- `onPluginBootstrap(): void {...}`

**Example files:**

- `packages/plugins/integration-ai/src/lib/integration-ai.plugin.ts`
- `packages/plugins/jitsu-analytics/src/lib/jitsu-analytics.plugin.ts`
- `packages/plugins/integration-zapier/src/lib/integration-zapier.plugin.ts`

#### 1.5.8 BroadcastChannel Reception (Cross-Tab)

`BroadcastChannel.onmessage` handler for synchronizing workspace operations across browser tabs.

**Code patterns:**

- `this.broadcastChannel.onmessage = (event) => {...}`
- Operations: CREATED, SWITCHED, SIGNIN, UPDATED, DELETED

**Example files:**

- `packages/ui-core/core/src/lib/services/workspace/workspace-sync.service.ts`

---

### 1.6 Frontend Entrypoints

#### 1.6.1 Angular Route Definitions

6 `RouterModule.forRoot()` registrations and 104 `RouterModule.forChild()` registrations with extensive lazy loading via `loadChildren: () => import(...)`.

**Code patterns:**

- Static route arrays with `loadChildren` dynamic imports
- `PageRouteRegistryService.registerPageRoute()` for dynamic plugin-driven route registration at runtime

**Example files:**

- `apps/gauzy/src/app/app.routes.ts`
- `apps/gauzy/src/app/pages/pages-routing.module.ts`
- `packages/ui-core/core/src/lib/services/page/page-route-registry.service.ts`

#### 1.6.2 Angular Route Resolvers

26 resolver files that pre-fetch data before route activation.

**Code patterns:**

- Modern: `export const SomeResolver: ResolveFn<T> = (route) => {...}`
- Class-based: injectable classes with `resolve()` method
- Used in routes via `resolve: { key: ResolverClass }`

**Example files:**

- `packages/ui-core/shared/src/lib/selectors/date-range-picker/date-range-picker.resolver.ts`
- `packages/ui-core/core/src/lib/resolvers/user.resolver.ts`
- `apps/gauzy/src/app/pages/employees/employee.resolver.ts`

#### 1.6.3 Angular Route Guards

15 guard classes controlling route access.

**Code patterns:**

- Class-based with `canActivate()` method
- Applied via `canActivate: [GuardClass]` in route definitions
- Types: authentication (AuthGuard, NoAuthGuard), authorization (PermissionsGuard, RoleGuard), connectivity (AppModuleGuard, AuthConnectionGuard), specialized (InviteGuard, ExternalRedirectGuard, PluginAccessGuard)

**Example files:**

- `packages/ui-core/core/src/lib/auth/auth.guard.ts`
- `packages/ui-core/core/src/lib/guards/permission.guard.ts`
- `packages/ui-core/core/src/lib/guards/role.guard.ts`
- `apps/gauzy/src/app/app.module.guard.ts`

#### 1.6.4 Browser Timers (Native + RxJS)

~30 files using periodic browser timers for UI updates and polling.

**Code patterns:**

- `setTimeout()` for delayed UI operations
- `setInterval()` in Web Worker for 1-second timer ticks
- RxJS `timer(delay, period)` for periodic auto-refresh
- RxJS `interval(period)` for continuous counter updates

**Example files:**

- `packages/desktop-ui-lib/src/lib/recap/+state/auto-refresh/auto-refresh.service.ts`
- `packages/desktop-ui-lib/src/lib/always-on/always-on.service.ts`
- `apps/gauzy/src/app/pages/dashboard/time-tracking/time-tracking.component.ts`

#### 1.6.5 Web Worker (Time Tracker)

1 Web Worker running a `setInterval` at 1-second intervals to increment session/duration counters without blocking the UI thread.

**Code patterns:**

- `new Worker(new URL(environment.CLIENT_BASE_URL + '/assets/workers/time-tracker.js'), { type: 'module' })`
- Worker uses `addEventListener('message', ...)` and `postMessage()`

**Example files:**

- `packages/ui-core/core/src/lib/services/time-tracker/time-tracker.service.ts`
- `apps/gauzy/src/assets/workers/time-tracker.js`

#### 1.6.6 Service Worker (Angular ngsw)

Production-only Angular Service Worker for offline caching and API response caching.

**Code patterns:**

- `"serviceWorker": true` in production build config
- `ngsw-config.prod.json` configures prefetch groups and API data groups (2s timeout, 12h maxAge)
- Disabled in development

**Example files:**

- `apps/gauzy/project.json`
- `apps/gauzy/ngsw-config.prod.json`

#### 1.6.7 APP_INITIALIZER / provideAppInitializer

~15 registrations across apps and libraries for pre-bootstrap initialization.

**Code patterns:**

- Modern: `provideAppInitializer(() => {...})` (Angular 19+)
- Legacy: `{ provide: APP_INITIALIZER, useFactory: ..., multi: true }`
- Extension initializers: `addNavMenuSection()`, `addNavMenuItem()`, `registerSidebarWidget()`
- Gauzy web app: 5 initializers (server connection, Google Maps, feature toggles, app init, workspace sync)

**Example files:**

- `apps/gauzy/src/app/app.module.ts`
- `packages/ui-core/core/src/lib/extension/add-nav-menu-item.ts`
- `packages/plugins/posthog-ui/src/lib/posthog.module.ts`

#### 1.6.8 HTTP Interceptors

17 interceptor classes across web and desktop Angular apps.

**Code patterns:**

- `class XxxInterceptor implements HttpInterceptor` with `intercept(request, next)`
- Registered via `{ provide: HTTP_INTERCEPTORS, useClass: ..., multi: true }`
- Web app (6): API base URL, HubStaff token, JWT token, language, tenant/org IDs, auth refresh
- Desktop timer (10): adds server error, unauthorized, timeout, organization, activity-watch interceptors

**Example files:**

- `packages/ui-core/core/src/lib/interceptors/api.interceptor.ts`
- `packages/ui-core/core/src/lib/interceptors/token.interceptor.ts`
- `packages/ui-core/core/src/lib/interceptors/tenant.interceptor.ts`
- `packages/ui-core/core/src/lib/interceptors/auth-refresh.interceptor.ts`

#### 1.6.9 DOM Event Entrypoints (@HostListener / Renderer2)

20 files using `@HostListener` and 11 files using `Renderer2` for programmatic DOM event handling.

**Code patterns:**

- `@HostListener('event', ['$args'])` on component/directive methods
- Use cases: debounced clicks, outside click detection, keyboard events, form tracking, window resize

**Example files:**

- `packages/ui-core/shared/src/lib/directives/debounce-click.directive.ts`
- `packages/ui-core/shared/src/lib/directives/outside.directive.ts`
- `packages/plugins/posthog-ui/src/lib/directives/posthog-track.directive.ts`

---

## Part 2: Exit Point Types

### 2.1 HTTP Client Exit Points

#### 2.1.1 NestJS HttpService (@nestjs/axios)

The primary backend HTTP client pattern. 24 files. Wraps axios with RxJS Observables, converted via `firstValueFrom()`/`lastValueFrom()`.

**Code patterns:**

- `HttpModule` registered in module imports, `HttpService` injected
- `this._httpService.get(url, { headers }).pipe(map(resp => resp.data))`
- Used for: HubStaff API, Gauzy Cloud, Zapier/Make.com webhooks, ActivePieces, OAuth token verification

**Example files:**

- `packages/plugins/integration-hubstaff/src/lib/hubstaff.service.ts`
- `packages/core/src/lib/gauzy-cloud/gauzy-cloud.service.ts`
- `packages/plugins/integration-zapier/src/lib/zapier-webhook.service.ts`
- `packages/plugins/integration-make-com/src/lib/webhook.service.ts`
- `packages/core/src/lib/auth/social-account/token-verification/verify-oauth-tokens.ts`

#### 2.1.2 Apollo Client (GraphQL)

Full Apollo Client for outgoing GraphQL queries/mutations to the external Gauzy AI microservice with `cross-fetch`.

**Code patterns:**

- `new ApolloClient({ link: authLink.concat(httpLink), cache: new InMemoryCache() })`
- Custom `ApolloLink` injecting `X-APP-ID`, `X-API-KEY` headers
- `this._client.query<T>({ query, variables })` / `this._client.mutate({ mutation, variables })`

**Example files:**

- `packages/plugins/integration-ai/src/lib/gauzy-ai.service.ts`

#### 2.1.3 Direct Axios Singleton (MCP API Client)

`axios.create()` wrapped in `GauzyApiClient` singleton for MCP server -> Gauzy API calls. 36+ tool files use it.

**Code patterns:**

- Request interceptor for Bearer token injection
- Response interceptor for 401 handling with token refresh
- Typed wrapper methods: `get<T>(path)`, `post<T>(path, data)`, `put<T>(path, data)`, `delete<T>(path)`

**Example files:**

- `packages/mcp-server/src/lib/common/api-client.ts`
- `packages/mcp-server/src/lib/tools/tasks.ts`
- `packages/mcp-server/src/lib/common/auth-manager.ts`

#### 2.1.4 node-fetch (Desktop/Electron)

Direct `node-fetch` usage in Electron Agent main process and Jitsu SDK.

**Code patterns:**

- Custom `ApiService` singleton with `request(path, options)` method
- JWT Bearer auth headers, automatic 401 refresh

**Example files:**

- `apps/agent/src/main/api.ts`
- `packages/desktop-lib/src/lib/strategies/concretes/cdn-update.ts`
- `packages/plugins/jitsu-analytics/src/lib/jitsu-helper.ts`

#### 2.1.5 undici (Desktop Connectivity Checks)

`undici` library for connectivity probes with configurable timeouts.

**Code patterns:**

- `fetch(url, { dispatcher: new Agent({ connect: { timeout } }) })`

**Example files:**

- `packages/desktop-lib/src/lib/states/concretes/api-server-connectivity.ts`
- `packages/desktop-lib/src/lib/states/concretes/internet-connectivity.ts`

#### 2.1.6 Octokit / GitHub App SDK

GitHub API calls via `octokit` package with per-installation authentication.

**Code patterns:**

- `new App({ appId, privateKey, clientId, clientSecret })`
- `app.getInstallationOctokit(installationId)` -> `octokit.request('GET /repos/{owner}/{repo}/issues', ...)`

**Example files:**

- `packages/plugins/integration-github/src/lib/probot/octokit.service.ts`

#### 2.1.7 Upwork API SDK

Third-party `upwork-api` package with OAuth 1.0a and callback-based router classes.

**Code patterns:**

- SDK router classes: `Engagements`, `Workdiary`, `Snapshot`, `Auth`, `Users`
- OAuth1 access token/secret pairs

**Example files:**

- `packages/plugins/integration-upwork/src/lib/upwork.service.ts`
- `packages/plugins/integration-upwork/src/lib/upwork-report.service.ts`

#### 2.1.8 AWS SDK v3 (@aws-sdk/client-s3)

S3 client for cloud object storage operations. Used by 3 providers: AWS S3, Wasabi, DigitalOcean Spaces.

**Code patterns:**

- `new S3Client({ region, credentials, endpoint })`
- Commands: `PutObjectCommand`, `GetObjectCommand`, `DeleteObjectCommand`
- `getSignedUrl()` from `@aws-sdk/s3-request-presigner`

**Example files:**

- `packages/core/src/lib/core/file-storage/providers/s3.provider.ts`
- `packages/core/src/lib/core/file-storage/providers/wasabi-s3.provider.ts`
- `packages/core/src/lib/core/file-storage/providers/digitalocean-s3.provider.ts`

#### 2.1.9 Cloudinary SDK

Media management via `cloudinary` v2 package.

**Code patterns:**

- `cloudinaryV2.config({ cloud_name, api_key, api_secret })`
- `CloudinaryStorage` multer adapter for uploads

**Example files:**

- `packages/core/src/lib/core/file-storage/providers/cloudinary.provider.ts`

---

### 2.2 Analytics/Monitoring Exit Points

#### 2.2.1 Sentry SDK

Error tracking and performance monitoring via `@sentry/node` / `@sentry/nestjs`.

**Code patterns:**

- `Sentry.captureException(error)`, `Sentry.captureMessage(message, level)`
- SentryService wraps NestJS logger, forwarding all log calls to Sentry
- Custom interceptors capture request-level errors

**Example files:**

- `packages/plugins/sentry-tracing/src/lib/sentry.plugin.ts`
- `packages/plugins/sentry-tracing/src/lib/ntegral/sentry.service.ts`
- `packages/plugins/sentry-tracing/src/lib/sentry-custom.interceptor.ts`

#### 2.2.2 PostHog SDK

Product analytics with multi-tenant client caching.

**Code patterns:**

- `new PostHog(apiKey, { host, flushAt: 20, flushInterval: 10000 })`
- `client.capture({ event, distinctId, properties })`
- Per-tenant API key resolution via `resolvedSettings`

**Example files:**

- `packages/plugins/posthog/src/lib/posthog.service.ts`
- `packages/plugins/posthog/src/lib/posthog-request.middleware.ts`

#### 2.2.3 OpenTelemetry Trace Exporters

Configurable trace export to 6 backends via `BatchSpanProcessor`/`SimpleSpanProcessor`.

**Code patterns:**

- Providers: Jaeger (OTLP HTTP/gRPC, default), Aspecto, SigNoz, Honeycomb, Zipkin, console
- `new OTLPTraceExporter({ url, serviceName })`, `new ZipkinExporter(...)`, `HoneycombSDK`

**Example files:**

- `packages/core/src/lib/bootstrap/tracer.ts`

#### 2.2.4 Jitsu Analytics SDK

Data ingestion to Jitsu server with multi-tenant support. Global entity subscriber pushes ALL entity CRUD events.

**Code patterns:**

- `jitsuAnalytics({ host, writeKey, fetch })` with `node-fetch`
- `jitsu.track(event, properties)`, `jitsu.identify(id, traits)`, `jitsu.group(id, traits)`

**Example files:**

- `packages/plugins/jitsu-analytics/src/lib/jitsu-analytics.service.ts`
- `packages/plugins/jitsu-analytics/src/lib/jitsu-events.subscriber.ts`

#### 2.2.5 Unleash Feature Flags

Feature toggle client polling definitions from Unleash server.

**Code patterns:**

- `unleash-client` connecting to configured Unleash URL

**Example files:**

- `packages/core/src/lib/feature/feature-toggle.controller.ts`

---

### 2.3 Database Exit Points

#### 2.3.1 Dual-ORM Repository Pattern (TypeORM + MikroORM)

Every domain entity has paired TypeORM and MikroORM repository implementations. 100+ paired files.

**Code patterns:**

- `TypeOrmXxxRepository extends Repository<T>` with `@InjectRepository(T)` injection
- `MikroOrmXxxRepository extends MikroOrmBaseEntityRepository<T>` with `EntityManager` injection

**Example files:**

- `packages/core/src/lib/user/repository/type-orm-user.repository.ts`
- `packages/core/src/lib/user/repository/mikro-orm-user.repository.ts`

#### 2.3.2 Multi-ORM CRUD Service Abstraction

`CrudService<T>` (12 services) and `TenantAwareCrudService<T>` (133 services) accept both ORM repositories and branch at runtime via `switch(this.ormType)`.

**Code patterns:**

- Constructor accepts `Repository<T>` + `MikroOrmBaseEntityRepository<T>`
- Every CRUD method has `case MultiORMEnum.TypeORM:` and `case MultiORMEnum.MikroORM:` branches
- `TenantAwareCrudService` adds automatic tenant/employee filtering

**Example files:**

- `packages/core/src/lib/core/crud/crud.service.ts`
- `packages/core/src/lib/core/crud/tenant-aware-crud.service.ts`
- `packages/core/src/lib/user/user.service.ts`

#### 2.3.3 Multi-ORM Entity Decorators

Custom composite decorators applying both TypeORM and MikroORM decorators to single entity class definitions.

**Code patterns:**

- `@MultiORMEntity()`, `@MultiORMColumn()`, `@MultiORMManyToOne()`, `@MultiORMOneToMany()`, `@MultiORMManyToMany()`, `@MultiORMOneToOne()`

**Example files:**

- `packages/core/src/lib/core/decorators/entity/entity.decorator.ts`
- `packages/core/src/lib/core/decorators/entity/column.decorator.ts`
- `packages/core/src/lib/core/decorators/entity/relations/many-to-one.decorator.ts`

#### 2.3.4 Multi-ORM Query Builder Abstraction

Unified `IQueryBuilder<T>` interface with TypeORM and MikroORM implementations via factory.

**Code patterns:**

- `multiORMCreateQueryBuilder(repository, ormType, alias)` factory function

**Example files:**

- `packages/core/src/lib/core/orm/query-builder/query-builder.factory.ts`
- `packages/core/src/lib/core/orm/query-builder/typeorm-query-builder.ts`

#### 2.3.5 Direct TypeORM Query Builder / Raw SQL

Complex analytical queries bypassing CrudService abstraction with `prepareSQLQuery()` for DB-dialect adaptation.

**Code patterns:**

- `this.typeOrmRepository.createQueryBuilder('alias')` with joins, selects, raw SQL
- `prepareSQLQuery()` converts double quotes to backticks for MySQL

**Example files:**

- `packages/core/src/lib/time-tracking/statistic/statistic.service.ts`
- `packages/core/src/lib/database/database.helper.ts`

#### 2.3.6 Triple-ORM Database Module Configuration

Global `DatabaseModule` initializing TypeORM, MikroORM, and Knex simultaneously via async factory patterns.

**Code patterns:**

- `TypeOrmModule.forRootAsync()`, `MikroOrmModule.forRootAsync()`, `KnexModule.forRootAsync()`
- Feature modules: `TypeOrmModule.forFeature([Entity])` + `MikroOrmModule.forFeature([Entity])`
- Supports PostgreSQL, MySQL, SQLite/better-sqlite3

**Example files:**

- `packages/core/src/lib/database/database.module.ts`
- `packages/config/src/lib/database.ts`

#### 2.3.7 Desktop Knex Query Builder (Offline Database)

Desktop Electron apps use Knex exclusively with SQLite for local offline data. Strategy pattern with 4 database providers.

**Code patterns:**

- `ProviderFactory` singleton selecting `BetterSqliteProvider`/`SqliteProvider`/`PostgresProvider`/`MysqlProvider`
- Transaction-based CRUD: `knex.transaction(async (trx) => { trx.insert(...).into(TABLE); trx.commit(); })`
- 40 Knex migration files

**Example files:**

- `packages/desktop-lib/src/lib/offline/databases/provider-factory.ts`
- `packages/desktop-lib/src/lib/offline/databases/better-sqlite-provider.ts`
- `packages/desktop-lib/src/lib/offline/transactions/interval-transaction.ts`

#### 2.3.8 Direct better-sqlite3 (Queue Store)

Lightweight synchronous SQLite usage for desktop task queue persistence.

**Code patterns:**

- `new Database(path)` with `pragma('journal_mode = WAL')`, `pragma('synchronous = NORMAL')`
- `db.prepare(sql).run(...)`, `db.prepare(sql).get(...)`, `db.exec(ddl)`

**Example files:**

- `packages/desktop-activity/src/lib/queue-store.ts`

#### 2.3.9 TypeORM Migrations (Multi-DB Aware)

100+ migration files implementing `MigrationInterface` with `QueryRunner`, each switching on DB type for dialect-specific SQL.

**Code patterns:**

- `switch(queryRunner.connection.options.type)` with separate `sqliteUpQueryRunner`, `postgresUpQueryRunner`, `mysqlUpQueryRunner` methods

**Example files:**

- `packages/core/src/lib/database/migrations/1638541848595-SwitchToMigration.ts`

#### 2.3.10 Redis (Session Store + Cache)

Redis used for session storage and L2 cache only (not as primary data store).

**Code patterns:**

- `createClient()` from `redis` package
- `connect-redis` + `express-session` for session store
- Keyv/CacheableMemory for L2 distributed cache

**Example files:**

- `packages/core/src/lib/bootstrap/redis-store.ts`
- `packages/core/src/lib/health/indicators/redis-health.indicator.ts`

---

### 2.4 Message/Event Push Exit Points

#### 2.4.1 Outgoing Webhook HTTP Push

Pushes events to registered webhook URLs for Zapier and Make.com.

**Code patterns:**

- Zapier: `HttpService.post(subscription.targetUrl, { event, data })` for all matching subscriptions
- Make.com: `HttpService.post(webhookUrl, { event, data, timestamp, tenantId })`
- Triggered by timer status change events

**Example files:**

- `packages/plugins/integration-zapier/src/lib/zapier-webhook.service.ts`
- `packages/plugins/integration-make-com/src/lib/webhook.service.ts`

#### 2.4.2 MCP WebSocket Server Push

Server pushing JSON-RPC 2.0 messages to connected MCP clients.

**Code patterns:**

- `connection.socket.send(payload)` via `sendToConnection()`
- `broadcast(message)` to all clients, `sendToSession(sessionId, message)` to specific sessions
- Welcome messages, pong responses, tool results

**Example files:**

- `packages/mcp-server/src/lib/transports/websocket-transport.ts`

#### 2.4.3 MCP SSE Event Push

Server-Sent Events streaming to MCP HTTP clients.

**Code patterns:**

- `res.write(\`data: ${JSON.stringify(...)}\n\n\`)` with `Content-Type: text/event-stream`
- Keep-alive pings every 15 seconds

**Example files:**

- `packages/mcp-server/src/lib/transports/http-transport.ts`

#### 2.4.4 Cross-Process IPC (process.send)

NestJS API child process sending startup success message to Electron parent process.

**Code patterns:**

- `if (process.send) { process.send(message); }` in bootstrap

**Example files:**

- `packages/core/src/lib/bootstrap/index.ts`

#### 2.4.5 BroadcastChannel (Cross-Tab)

Workspace operation synchronization across browser tabs.

**Code patterns:**

- `this.broadcastChannel.postMessage({ type: operation, payload, timestamp, tabId })`
- Operations: CREATED, SWITCHED, SIGNIN, UPDATED, DELETED

**Example files:**

- `packages/ui-core/core/src/lib/services/workspace/workspace-sync.service.ts`

---

### 2.5 External Service Exit Points

#### 2.5.1 Email/SMTP (nodemailer)

SMTP email delivery with multi-tenant custom SMTP configurations and template rendering.

**Code patterns:**

- `nodemailer.createTransport({ host, port, secure, auth })` with TLS/STARTTLS normalization
- `email-templates` library for template rendering
- 15+ email types: invitations, password resets, payment receipts, invoices, timesheet notifications, magic login codes
- Per-tenant SMTP override via `CustomSmtpService`
- `EmailHistory` entity for audit trail

**Example files:**

- `packages/core/src/lib/email-send/utils.ts`
- `packages/core/src/lib/email-send/email-send.service.ts`
- `packages/core/src/lib/email-send/email.service.ts`
- `packages/core/src/lib/custom-smtp/custom-smtp.service.ts`

#### 2.5.2 Google Maps/Places API (Frontend)

Client-side Google Maps JavaScript API for address autocomplete in location forms.

**Code patterns:**

- `GoogleMapsLoaderService` dynamically injects script tag: `maps.googleapis.com/maps/api/js?key=...&libraries=places,drawing`
- `LocationFormComponent` initializes Places autocomplete
- Conditionally loaded based on `GOOGLE_MAPS_API_KEY` and `GOOGLE_PLACE_AUTOCOMPLETE` env vars

**Example files:**

- `packages/ui-core/core/src/lib/services/app/google-maps-loader.service.ts`
- `packages/ui-core/shared/src/lib/forms/location/location-form.component.ts`

#### 2.5.3 Chatwoot (Customer Chat Widget)

Client-side Chatwoot SDK injection for customer chat.

**Code patterns:**

- Dynamic script injection: `https://app.chatwoot.com/packs/js/sdk.js`
- `chatwootSDK.run({ websiteToken, baseUrl })` on load
- Conditionally loaded based on `CHATWOOT_SDK_TOKEN`

**Example files:**

- `apps/gauzy/src/app/app.component.ts`

#### 2.5.4 Local Filesystem Storage

Default file storage provider using Node.js `fs` module.

**Code patterns:**

- `FileStorage` factory/strategy pattern with 6 providers (Local, S3, Wasabi, DigitalOcean, Cloudinary, Debug)
- `LocalProvider`: `fs.promises.writeFile()`, `fs.promises.readFile()`, `fs.unlinkSync()`
- Per-tenant configurable via `TenantSettings.fileStorageProvider`
- `multer.diskStorage()` for upload handling

**Example files:**

- `packages/core/src/lib/core/file-storage/providers/local.provider.ts`
- `packages/core/src/lib/core/file-storage/file-storage.ts`

#### 2.5.5 Image Processing (Jimp)

Server-side image manipulation for thumbnail generation.

**Code patterns:**

- `Jimp.read(buffer)` -> `image.resize(250, Jimp.AUTO)` -> `image.getBufferAsync(Jimp.MIME_PNG)`

**Example files:**

- `packages/plugins/camshot/src/lib/services/camshot.service.ts`
- `packages/core/src/lib/time-tracking/screenshot/screenshot.subscriber.ts`

#### 2.5.6 Desktop Native Modules

Native OS interactions via Electron APIs and Node.js addons.

**Code patterns:**

- **Screen capture**: `screenshot-desktop` package for cross-platform multi-monitor screenshots
- **Keyboard/mouse monitoring**: `uiohook-napi` native addon for global input hooks
- **Active window detection**: `get-windows` ESM module (dynamic import)
- **Power management**: `powerMonitor.on()` for suspend/resume/lock/unlock
- **Notifications**: `new Notification({...}).show()` via Electron API

**Example files:**

- `packages/desktop-lib/src/lib/desktop-screenshot.ts`
- `packages/desktop-activity/src/lib/kb-mouse.ts`
- `packages/desktop-activity/src/lib/activity-window.ts`
- `packages/desktop-lib/src/lib/desktop-power-manager.ts`
- `packages/desktop-lib/src/lib/desktop-notifier.ts`

#### 2.5.7 Electron Auto-Updater

Update checking and downloading via `electron-updater` with Strategy + Decorator patterns for multiple CDN sources.

**Code patterns:**

- `UpdateStrategy` (abstract) wrapping `autoUpdater.setFeedURL()`, `checkForUpdates()`
- `DigitalOceanCdn` decorator: `https://ever.sfo3.cdn.digitaloceanspaces.com/{repo}`
- `GithubCdn` decorator: `https://github.com/{owner}/{repo}/releases/download/{tag}`
- `LocalUpdate` strategy for file-based updates

**Example files:**

- `packages/desktop-lib/src/lib/desktop-updater.ts`
- `packages/desktop-lib/src/lib/strategies/abstracts/update-strategy.ts`
- `packages/desktop-lib/src/lib/decorators/concretes/digital-ocean-cdn.ts`

#### 2.5.8 Smee.io (GitHub Webhook Proxy)

Development-time webhook forwarding via SmeeClient.

**Code patterns:**

- `SmeeClient` created in `ProbotDiscovery.onApplicationBootstrap()` if `webhookProxy` URL is configured
- Connects to `smee.io` to forward GitHub events to local development server

**Example files:**

- `packages/plugins/integration-github/src/lib/probot/probot.discovery.ts`
- `packages/plugins/integration-github/src/lib/probot/probot.helpers.ts`

#### 2.5.9 Gauzy Cloud Migration

HTTP API calls pushing local tenant/organization/user data to Gauzy Cloud SaaS platform.

**Code patterns:**

- CQRS command handlers: `GauzyCloudTenantMigrateHandler`, `GauzyCloudOrganizationMigrateHandler`, `GauzyCloudUserMigrateHandler`
- `GauzyCloudService` methods: `migrateTenant()`, `migrateRoles()`, `migrateRolePermissions()`

**Example files:**

- `packages/core/src/lib/gauzy-cloud/gauzy-cloud.service.ts`
- `packages/core/src/lib/gauzy-cloud/commands/handlers/gauzy-cloud-tenant.migrate.handler.ts`

#### 2.5.10 Electron File Logging

Structured file-based logging to user's app data directory.

**Code patterns:**

- `electron-log` for file-based logging

**Example files:**

- `packages/desktop-core/src/lib/logger/logger.ts`

---

## Part 3: Summary

### Entrypoint Types Summary

| # | Category | Type | Tier |
|---|----------|------|------|
| 1 | API | REST API Controllers (NestJS) | Backend |
| 2 | API | GraphQL API (Apollo) | Backend |
| 3 | API | OpenAPI/Swagger Documentation | Backend |
| 4 | API | MCP Server (JSON-RPC 2.0) | MCP |
| 5 | API | OAuth2 Authorization Server | MCP Auth |
| 6 | API | WakaTime-Compatible API | Backend Plugin |
| 7 | Webhook | Social OAuth Login Callbacks | Backend Auth |
| 8 | Webhook | Integration OAuth Authorization Callbacks | Backend Plugins |
| 9 | Webhook | Probot GitHub Webhooks | Backend Plugin |
| 10 | Webhook | Jira Atlassian Connect Webhooks | Backend Plugin |
| 11 | Webhook | Automation Platform Webhooks | Backend Plugins |
| 12 | Webhook | Integration OAuth2 Token Server | Backend Plugins |
| 13 | Webhook | Email Verification Token Endpoints | Backend |
| 14 | Background | TypeORM Entity Subscribers | Backend |
| 15 | Background | CQRS Command Handlers | Backend |
| 16 | Background | CQRS Event Handlers | Backend |
| 17 | Background | Custom RxJS EventBus Handlers | Backend |
| 18 | Background | Periodic Cleanup Timers | MCP / Auth |
| 19 | Background | Desktop Timer/Activity Loops | Desktop |
| 20 | Background | Desktop Task Queue System | Desktop |
| 21 | Background | Desktop Child Process Management | Desktop |
| 22 | CLI | NestJS Backend Bootstrap (Shared) | Backend |
| 23 | CLI | NestJS Standalone Bootstrap | Backend / MCP Auth |
| 24 | CLI | Angular SPA Bootstrap | Frontend |
| 25 | CLI | Electron Main Process Entry Points | Desktop |
| 26 | CLI | Standalone MCP Server | MCP |
| 27 | CLI | Yargs CLI Tools | Backend |
| 28 | CLI | Database Seed Scripts | Backend |
| 29 | CLI | Build/Configuration Scripts | Build |
| 30 | Event | Electron IPC Handlers | Desktop |
| 31 | Event | Node.js EventEmitter Subclasses | Desktop |
| 32 | Event | Electron App Lifecycle Events | Desktop |
| 33 | Event | Electron Platform Event Listeners | Desktop |
| 34 | Event | Process-Level Signal/Exception Handlers | All |
| 35 | Event | NestJS Lifecycle Hooks | Backend |
| 36 | Event | Custom Plugin Lifecycle Hooks | Backend |
| 37 | Event | BroadcastChannel Reception | Frontend |
| 38 | Frontend | Angular Route Definitions | Frontend |
| 39 | Frontend | Angular Route Resolvers | Frontend |
| 40 | Frontend | Angular Route Guards | Frontend |
| 41 | Frontend | Browser Timers | Frontend |
| 42 | Frontend | Web Worker | Frontend |
| 43 | Frontend | Service Worker | Frontend |
| 44 | Frontend | APP_INITIALIZER | Frontend |
| 45 | Frontend | HTTP Interceptors | Frontend |
| 46 | Frontend | DOM Event Entrypoints | Frontend |

### Exit Point Types Summary

| # | Category | Type | Tier |
|---|----------|------|------|
| 1 | HTTP | NestJS HttpService (@nestjs/axios) | Backend |
| 2 | HTTP | Apollo Client (GraphQL) | Backend Plugin |
| 3 | HTTP | Direct Axios Singleton | MCP |
| 4 | HTTP | node-fetch | Desktop |
| 5 | HTTP | undici | Desktop |
| 6 | HTTP | Octokit / GitHub App SDK | Backend Plugin |
| 7 | HTTP | Upwork API SDK | Backend Plugin |
| 8 | HTTP | AWS SDK v3 (S3) | Backend |
| 9 | HTTP | Cloudinary SDK | Backend |
| 10 | Analytics | Sentry SDK | All |
| 11 | Analytics | PostHog SDK | Backend Plugin |
| 12 | Analytics | OpenTelemetry Exporters | Backend |
| 13 | Analytics | Jitsu SDK | Backend Plugin |
| 14 | Analytics | Unleash Feature Flags | Backend |
| 15 | Database | Dual-ORM Repositories (TypeORM + MikroORM) | Backend |
| 16 | Database | Multi-ORM CRUD Services | Backend |
| 17 | Database | Multi-ORM Entity Decorators | Backend |
| 18 | Database | Multi-ORM Query Builder | Backend |
| 19 | Database | Direct TypeORM Query Builder / Raw SQL | Backend |
| 20 | Database | Triple-ORM Database Module | Backend |
| 21 | Database | Desktop Knex Query Builder | Desktop |
| 22 | Database | Direct better-sqlite3 | Desktop |
| 23 | Database | TypeORM Migrations | Backend |
| 24 | Database | Redis (Session Store + Cache) | Backend |
| 25 | Message | Outgoing Webhook HTTP Push | Backend Plugins |
| 26 | Message | MCP WebSocket Server Push | MCP |
| 27 | Message | MCP SSE Event Push | MCP |
| 28 | Message | Cross-Process IPC (process.send) | Backend/Desktop |
| 29 | Message | BroadcastChannel (Cross-Tab) | Frontend |
| 30 | External | Email/SMTP (nodemailer) | Backend |
| 31 | External | Google Maps/Places API | Frontend |
| 32 | External | Chatwoot Chat Widget | Frontend |
| 33 | External | Local Filesystem Storage | Backend |
| 34 | External | Image Processing (Jimp) | Backend |
| 35 | External | Desktop Native Modules | Desktop |
| 36 | External | Electron Auto-Updater | Desktop |
| 37 | External | Smee.io Webhook Proxy | Backend Plugin |
| 38 | External | Gauzy Cloud Migration | Backend |
| 39 | External | Electron File Logging | Desktop |

### Key Architectural Observations

1. **No traditional message queue infrastructure**: Zero Bull/BullMQ, RabbitMQ, Kafka, or Redis pub/sub usage. All async messaging is in-process (RxJS EventBus, CQRS, EventEmitter) or direct HTTP webhook pushes.

2. **No server-side WebSockets to browser clients**: The main API has no real-time push to browsers. WebSocket/SSE exists only in the MCP tier for AI agent communication. `@nestjs/websockets` and `@nestjs/platform-socket.io` are listed as dependencies but not used.

3. **Dual-ORM is the defining data access pattern**: Every entity has paired TypeORM + MikroORM repositories with runtime ORM selection via `switch(this.ormType)`.

4. **Desktop tier has independent data infrastructure**: Electron apps use Knex + better-sqlite3 exclusively, completely decoupled from the backend's TypeORM/MikroORM system.

5. **REST dominates over GraphQL**: ~219 REST controllers vs. 1 vestigial GraphQL resolver. The platform is REST-first.

6. **Three coexisting event dispatch mechanisms**: NestJS CQRS EventBus, custom RxJS EventBus, and TypeORM entity subscribers operate independently on the backend.

7. **Heavy Electron IPC usage**: 209 IPC handler registrations across 16 files represent the primary communication backbone for desktop apps.

8. **Analytics push is pervasive**: Jitsu's global entity subscriber automatically pushes every entity CRUD event to analytics when configured.
