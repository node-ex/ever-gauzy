# Ever Gauzy Platform -- Technical Project Report

## Overview

Ever Gauzy is an **Open Business Management Platform** (ERP/CRM/HRM/ATS/PM) built as a large-scale **Nx/Lerna monorepo** in TypeScript. It contains 12 deployable applications, 17 core libraries, and 38 plugins across backend (NestJS), frontend (Angular), desktop (Electron), and MCP (Model Context Protocol) tiers.

- **Repository root**: `/home/propolis/Workspaces/code/aa_codebase-exploration/ever-gauzy/`
- **Language**: TypeScript (exclusively)
- **Runtime**: Node.js >= 22 (`.nvmrc` = 24, Docker images use `node:24.12.0-alpine3.23`)
- **Package manager**: Yarn v1 (Classic) >= 1.22
- **Monorepo tools**: Nx 21.5.1 + Lerna 8.1.9 + Yarn workspaces

---

## 1. Applications

| # | Name | Nx Name | Type | Framework(s) | Has Dockerfile |
|---|------|---------|------|-------------|----------------|
| 1 | API | `api` | NestJS Backend | NestJS 11, TypeORM, MikroORM | Yes |
| 2 | Gauzy Web UI | `gauzy` | Angular SPA | Angular 20, Nebular 16 | Yes (nginx) |
| 3 | Desktop | `desktop` | Electron App | Angular 20, Electron 38 | Yes (Linux/Win) |
| 4 | Desktop Timer | `desktop-timer` | Electron App | Angular 20, Electron 38 | Yes (Linux/Win) |
| 5 | Desktop API | `desktop-api` | Embedded NestJS | NestJS 11 | No (embedded) |
| 6 | Server | `gauzy-server` | Electron Server | Angular 20, Electron 38 | No |
| 7 | Server API | `gauzy-api-server` | Electron Server | Angular 20, Electron 38 | No |
| 8 | Agent | `agent` | Electron Agent | Angular 20, Electron 38 | No |
| 9 | MCP Server | `mcp` | MCP Service | MCP SDK 1.13 | Yes |
| 10 | MCP Auth | `mcp-auth` | NestJS Auth | NestJS 11 | Yes |
| 11 | Server MCP | `server-mcp` | Electron MCP | Electron 38, MCP SDK | No |
| 12 | E2E Tests | `gauzy-e2e` | Test Suite | Cypress 9 | No |

**API** (`apps/api`): Core NestJS backend serving REST + GraphQL APIs. Loads 18+ plugins. Supports PostgreSQL, MySQL, and SQLite.

**Gauzy Web UI** (`apps/gauzy`): Angular SPA with 40+ lazy-loaded page modules (dashboard, employees, projects, accounting, reports, settings, etc.). Uses Nebular UI framework, Akita state management, and ngx-translate for i18n.

**Desktop / Desktop Timer / Agent**: Electron apps bundling Angular UI + embedded NestJS API + local SQLite DB. Desktop is the full platform; Desktop Timer focuses on time/activity tracking with screenshots; Agent is the next-generation tracking agent.

**Server / Server API**: Electron-based server variants packaging the API for local network deployment without a browser requirement.

**MCP Server / MCP Auth / Server MCP**: Model Context Protocol services enabling AI assistant integration with the Gauzy platform via HTTP/WebSocket with OAuth2 authentication.

---

## 2. First-party Libraries

### Core/Foundation (17 packages)

| Package | Purpose |
|---------|---------|
| `@gauzy/constants` | Shared constant values (zero-dependency foundation) |
| `@gauzy/contracts` | Platform-wide TypeScript interfaces, enums, and types (~150 model files) |
| `@gauzy/utils` | Cross-framework utility functions |
| `@gauzy/common` | Shared NestJS decorators, base entities, guards, pipes, ORM utilities |
| `@gauzy/config` | Environment setup, database connections, dotenv loading |
| `@gauzy/auth` | Authentication strategies (JWT + 9 social OAuth + enterprise SSO) |
| `@gauzy/plugin` | Plugin system framework and lifecycle hooks |
| `@gauzy/core` | Central ERP framework: ~145 domain modules, entities, services, migrations, seeds, email templates, file storage, CQRS, i18n |
| `@gauzy/mcp-server` | MCP server module for AI agent integration |
| `@gauzy/desktop-core` | Core types/utilities for Electron apps |
| `@gauzy/desktop-window` | Electron window management |
| `@gauzy/desktop-activity` | Activity tracking (keyboard/mouse via native hooks, SQLite storage) |
| `@gauzy/desktop-lib` | Main desktop library (screenshots, offline DB, data sync, notifications) |
| `@gauzy/desktop-ui-lib` | Angular UI components for desktop apps |
| `@gauzy/ui-config` | Angular environment configuration |
| `@gauzy/ui-auth` | Angular authentication components (login, registration, password reset) |
| `@gauzy/ui-core` | Main Angular UI library (components, services, themes, i18n) with 7 sub-libraries |

### Plugins (38 packages in `packages/plugins/`)

**Backend plugins** (21): camshot, changelog, integration-activepieces, integration-ai, integration-github, integration-hubstaff, integration-jira, integration-make-com, integration-upwork, integration-wakatime, integration-zapier, jitsu-analytics, job-proposal, job-search, knowledge-base, posthog, product-reviews, registry, sentry-tracing, soundshot, videos

**Frontend plugins** (17): integration-activepieces-ui, integration-ai-ui, integration-github-ui, integration-hubstaff-ui, integration-make-com-ui, integration-upwork-ui, integration-zapier-ui, job-employee-ui, job-matching-ui, job-proposal-ui, job-search-ui, legal-ui, maintenance-ui, onboarding-ui, posthog-ui, public-layout-ui, videos-ui

All libraries are `private: true` (not published to npm), versioned at `0.1.0`, under the `@gauzy/` npm scope.

---

## 3. Architecture Patterns

### Backend (NestJS 11)

- **Architecture**: Feature-based modular with ~145 domain modules in `packages/core/src/lib/`
- **Data access**: Three-layer (Controller -> Service -> Repository) with `CrudController<T>` -> `TenantAwareCrudService<T>` -> dual-ORM repositories
- **Dual-ORM**: Custom `MultiORM*` decorators (`@MultiORMEntity`, `@MultiORMColumn`, etc.) allow writing entity definitions once for both TypeORM and MikroORM. Services use `switch(this.ormType)` to branch between ORMs at runtime
- **CQRS**: NestJS `@nestjs/cqrs` for write operations (commands); reads go directly to services
- **Multi-tenancy**: `TenantBaseEntity` -> `TenantOrganizationBaseEntity` hierarchy with automatic tenant ID injection via `RequestContext` (CLS-based)
- **API design**: REST with full Swagger/OpenAPI documentation on all controllers; minimal GraphQL (Apollo, ~1 resolver)
- **Auth**: JWT + Passport strategies (Local, Google, GitHub, Facebook, LinkedIn, Twitter, Microsoft, Auth0, Keycloak, Fiverr) with role-permission guards and cached permission checks
- **Event system**: Custom RxJS Subject-based `EventBus` + TypeORM entity subscribers (15+)
- **Plugin system**: `@GauzyCorePlugin()` decorator extending NestJS `@Module()` with `IOnPluginBootstrap` / `IOnPluginDestroy` lifecycle hooks
- **Error handling**: Service-level exceptions (`BadRequestException`, `NotFoundException`); no global exception filter
- **Caching**: Two-layer (in-memory L1 + Redis L2) via `@nestjs/cache-manager` + Keyv

### Frontend (Angular 20)

- **Architecture**: Feature modules with comprehensive lazy loading (40+ route modules)
- **State management**: Akita stores (`@datorama/akita`) for global state; domain-specific stores for employees, teams, projects, timesheets
- **UI framework**: Nebular 16 + Angular Material 20 + Bootstrap 4
- **HTTP layer**: 6 interceptors (API base URL, JWT token, language, tenant/organization IDs, HubStaff token, auth refresh)
- **i18n**: `@ngx-translate/core` with `ngx-translate-http-loader`
- **Permissions**: `ngx-permissions` for route and template-level authorization
- **Testing**: Jest for unit tests (~95 spec files, mostly scaffolded); Cypress for E2E (BDD with Cucumber)

---

## 4. Third-party Systems and Remote Services

### Authentication Providers
Google OAuth, Facebook OAuth, Twitter OAuth, GitHub OAuth, LinkedIn OAuth, Microsoft OAuth (+ Graph API), Auth0, Keycloak, Fiverr OAuth

### Work Management Integrations
| Service | Direction | Details |
|---------|-----------|---------|
| **GitHub** | Bidirectional | Octokit/Probot SDK; receives webhooks for issues/installations |
| **HubStaff** | Inbound (pull) | REST API v2 for organizations, projects, time slots, screenshots |
| **Upwork** | Inbound (pull) | upwork-api SDK for contracts, work diaries, proposals, payments |
| **Jira** | Inbound (webhooks) | Atlassian Connect app; receives issue CRUD webhooks |
| **WakaTime** | Inbound (receiver) | Implements WakaTime-compatible API to receive IDE heartbeats |

### Automation Platforms
| Service | Direction | Details |
|---------|-----------|---------|
| **Make.com** | Outbound + OAuth | Sends timer events to Make.com webhooks |
| **Zapier** | Outbound + OAuth | Pushes events to Zapier-registered webhook URLs |
| **ActivePieces** | Outbound + OAuth | Manages connections via ActivePieces Cloud API |

### AI Services
| Service | Details |
|---------|---------|
| **Gauzy AI (Ever AI)** | External microservice for job matching, employee search, screenshot analysis. GraphQL + REST. References OpenAI configuration. |

### Cloud Storage
AWS S3, Wasabi S3, DigitalOcean Spaces, Cloudinary, Local filesystem (default)

### Analytics / Monitoring
Sentry (error tracking + performance), PostHog (product analytics), Jitsu (data ingestion), OpenTelemetry (distributed tracing to Jaeger/Zipkin/Honeycomb/Aspecto/SigNoz)

### Other Services
SMTP (nodemailer, default Gmail), Unleash (feature flags), Google Maps/Places (geocoding), Chatwoot (customer chat), Gauzy Cloud (tenant migration to SaaS)

---

## 5. Major Development Tooling

| Tool | Purpose |
|------|---------|
| **Nx** (21.5.1) | Monorepo build orchestration, task caching, affected builds |
| **Lerna** (8.1.9) | Multi-package management with Nx integration |
| **Angular CLI** (~20.2.0) | Angular app/library scaffolding and build |
| **Webpack** (5.101.3) | Module bundling for NestJS and custom Angular builds |
| **esbuild** (0.24.0) / **SWC** | Fast alternative compilers for TypeScript |
| **Electron Builder** (26.0.3) | Desktop app packaging for Windows/macOS/Linux |
| **TypeScript** (^5.9.3) | Language compiler (target: ES2022) |
| **ESLint** | Linting (transitioning from `.eslintrc.json` to flat config) |
| **Prettier** (^2.8.4) | Code formatting (printWidth=120, singleQuote, tabs) |
| **Jest** (29.7.0) | Unit testing framework |
| **Cypress** (^9.4.1) | E2E testing with Cucumber BDD |
| **Husky** (^6.0.0) | Git hooks (pre-commit) |
| **Commitlint** (^19.6.1) | Conventional commit message enforcement |
| **Commitizen** (^4.2.1) | Interactive commit message generator |
| **cspell** (^6.18.1) | Spell checking (830+ custom dictionary words) |
| **Semantic Release** (^22.0.12) | Automated versioning and changelog |
| **MegaLinter** | Comprehensive meta-linter (CI) |
| **Snyk** | Security vulnerability scanning |
| **TruffleHog** | Secret scanning |
| **SonarCloud** | Code quality analysis (via CircleCI) |
| **Compodoc** (1.1.19) | API documentation generation |
| **Verdaccio** (6.0.5) | Local npm registry for development |
| **GitHub Actions** | Primary CI/CD (57 workflows) |
| **CircleCI** | Secondary CI (SonarCloud analysis) |

---

## 6. Infrastructure

### Databases
| Resource | Technology | Purpose |
|----------|-----------|---------|
| PostgreSQL | PostgreSQL 17 (Alpine) | Primary production database (pool: 40 connections) |
| MySQL | MySQL (mysql2) | Alternative production database |
| SQLite | better-sqlite3 | Default dev/demo database (WAL mode) |

### Caching
| Resource | Technology | Purpose |
|----------|-----------|---------|
| In-Memory Cache (L1) | CacheableMemory (Keyv) | Local LRU cache (10,000 entries, 1h TTL) |
| Redis (L2) | Redis (Alpine) | Distributed cache (7-day TTL), session store |

### Search
| Resource | Technology | Purpose |
|----------|-----------|---------|
| OpenSearch | OpenSearch (latest) | Full-text search (optional; falls back to DB search) |
| OpenSearch Dashboards | OpenSearch Dashboards | Search visualization UI |
| Dejavu | Dejavu (appbaseio) | OpenSearch web browser |

### Object Storage
| Resource | Technology | Purpose |
|----------|-----------|---------|
| MinIO | MinIO (S3-compatible) | Self-hosted object storage (dev/local) |
| AWS S3 / Wasabi / DO Spaces | AWS SDK v3 | Cloud object storage (production) |
| Cloudinary | Cloudinary SDK | Media management and CDN |
| Local Filesystem | Node.js fs | Default fallback storage |

### Analytics / BI
| Resource | Technology | Purpose |
|----------|-----------|---------|
| Jitsu | Jitsu (self-hosted) | Event tracking and data ingestion |
| Cube.js | Cube.js | Semantic layer for BI/reporting/dashboards |

### Observability
| Resource | Technology | Purpose |
|----------|-----------|---------|
| Zipkin | Zipkin | Distributed tracing (local dev) |
| OpenTelemetry | OTEL SDK | Tracing framework (supports 5+ backends) |
| Sentry | Sentry SaaS | Error monitoring + performance |
| PostHog | PostHog SaaS | Product analytics |

### Hosting / Deployment
| Resource | Technology | Purpose |
|----------|-----------|---------|
| Kubernetes | DigitalOcean K8s | Primary production container orchestration |
| DigitalOcean App Platform | DO PaaS | Alternative simpler deployment |
| Nginx | Nginx (Alpine) | Web app reverse proxy / SPA serving |
| Cloudflare | CDN / Proxy | CDN, DDoS protection, TLS |

### Other
| Resource | Technology | Purpose |
|----------|-----------|---------|
| SMTP | nodemailer | Transactional email (multi-tenant custom SMTP support) |
| Unleash | unleash-client | Feature flags / toggles |
| Pgweb | Pgweb | PostgreSQL web UI (dev) |

---

## 7. Folder Structure

```
ever-gauzy/
  apps/                          # 12 deployable applications
    api/                         #   NestJS backend API
    gauzy/                       #   Angular web frontend (43 page modules)
    gauzy-e2e/                   #   Cypress E2E tests
    desktop/                     #   Electron full desktop app
    desktop-api/                 #   Embedded NestJS for desktop
    desktop-timer/               #   Electron timer app
    server/                      #   Electron server
    server-api/                  #   Electron API server
    agent/                       #   Electron agent app
    mcp/                         #   MCP server service
    mcp-auth/                    #   MCP OAuth auth service
    server-mcp/                  #   Electron MCP server
  packages/                      # Shared libraries and plugins
    constants/                   #   Shared constants
    contracts/                   #   TypeScript interfaces/types (~150 models)
    utils/                       #   Cross-framework utilities
    common/                      #   Shared NestJS decorators, base entities
    config/                      #   Configuration management
    auth/                        #   Authentication (JWT + 9 OAuth strategies)
    plugin/                      #   Plugin system framework
    core/                        #   Central ERP library (~145 domain modules)
    mcp-server/                  #   MCP server library
    desktop-core/                #   Desktop core types
    desktop-window/              #   Electron window management
    desktop-activity/            #   Activity tracking (native hooks)
    desktop-lib/                 #   Desktop functionality library
    desktop-ui-lib/              #   Desktop Angular UI components
    ui-config/                   #   Angular environment config
    ui-auth/                     #   Angular auth components
    ui-core/                     #   Main Angular UI library (7 sub-libs)
    plugins/                     #   38 plugins (21 backend + 17 frontend)
      integration-*/             #     Third-party integrations
      integration-*-ui/          #     Integration UI counterparts
      job-*/                     #     Job management
      job-*-ui/                  #     Job UI counterparts
      jitsu-analytics/           #     Jitsu analytics
      posthog/ posthog-ui/       #     PostHog analytics
      sentry-tracing/            #     Sentry error tracking
      knowledge-base/            #     Help center/KB
      changelog/                 #     Release notes
      videos/ videos-ui/         #     Video management
      camshot/ soundshot/        #     Media capture
      product-reviews/           #     Product reviews
      registry/                  #     Plugin registry
      legal-ui/                  #     Legal documents UI
      maintenance-ui/            #     Maintenance mode UI
      onboarding-ui/             #     Onboarding wizard UI
      public-layout-ui/          #     Public pages UI
  tools/                         # Build and development tooling
    build/                       #   Webpack config, macOS entitlements
    electron/                    #   Electron postinstall
    web/                         #   Web postinstall
    scripts/                     #   Publishing automation
    schematics/                  #   Nx code generation templates
  .deploy/                       # Deployment configurations
    api/                         #   API Dockerfile
    webapp/                      #   Web app Dockerfile + nginx config
    mcp/ mcp-auth/               #   MCP Dockerfiles
    desktop/ desktop-timer/      #   Desktop Dockerfiles (Linux/Win)
    k8s/                         #   Kubernetes manifests (16 files)
    ssh/                         #   SSH deployment (Cloudflare/LetsEncrypt)
    db/ redis/ jitsu/            #   Infrastructure configs
  .github/                       # GitHub configuration
    workflows/                   #   57 CI/CD workflow files
    instructions/                #   AI assistant instructions
  .scripts/                      # Build helper scripts
    configure.*                  #   Environment configuration generators
    electron/                    #   Electron packaging (factory pattern)
    icon-utils/                  #   Icon generation utilities
    translation/                 #   Translation management
  .circleci/                     # CircleCI config (SonarCloud)
  .do/                           # DigitalOcean App Platform config
  .fly/                          # Fly.io deployment config
  .render/                       # Render deployment config
  .husky/                        # Git hooks
  .verdaccio/                    # Local npm registry config
  .vscode/                       # VS Code settings
  .claude/                       # Claude Code AI config
  .cursor/                       # Cursor AI config
  export/                        # Export templates
  docker-compose*.yml            # 4 Docker Compose files (prod/build/demo/infra)
  .env.*                         # Environment files (local/sample/compose/demo/docker)
  nx.json                        # Nx workspace config
  angular.json                   # Angular workspace config
  lerna.json                     # Lerna config
  package.json                   # Root package (400+ scripts, engines, workspaces)
  tsconfig.base.json             # Base TypeScript config (ES2022)
  tsconfig.json                  # Root TS config with path aliases
  jest.config.ts                 # Root Jest config
  eslint.config.js               # Root ESLint config
  commitlint.config.js           # Commit message linting
  .prettierrc                    # Prettier formatting config
  .cspell.json                   # Spell checking dictionary
  .mega-linter.yml               # MegaLinter config
  sonar-project.properties       # SonarCloud config
```

### Key Structural Patterns

- **Nx convention**: Clear `apps/` vs `packages/` separation with `project.json` per project
- **Backend/UI plugin pairs**: Most integrations have matching `plugin-name` + `plugin-name-ui` packages
- **Dependency layering**: `constants` -> `contracts` -> `utils/common` -> `config` -> `auth/plugin` -> `core` -> plugins; UI: `ui-config` -> `ui-auth/ui-core` -> UI plugins
- **Multi-deployment**: 57 GitHub Actions workflows targeting 5+ cloud providers, plus Docker Compose, Kubernetes, and SSH deployments
- **AI tooling**: `.claude/`, `.cursor/`, `.github/instructions/` directories for AI-assisted development
