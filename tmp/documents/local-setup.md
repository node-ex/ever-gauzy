# Local Development Quick Start

This document describes how to set up the Ever Gauzy platform for local development as quickly as possible.

For an overview of the project's architecture, applications, libraries, and infrastructure, see [project-setup.md](project-setup.md).

---

## Prerequisites

### Software

| Software | Version | Source | Purpose | Required |
| -------- | ------- | ------ | ------- | -------- |
| Node.js | >= 22 (recommended: 24.x) | [.nvmrc](../../.nvmrc), [package.json engines](../../package.json) | JavaScript/TypeScript runtime | Yes |
| Yarn (Classic v1) | >= 1.22 (pinned: 1.22.22) | [package.json engines + packageManager](../../package.json) | Package manager for all dependency installation and scripts | Yes |
| Git | Latest | Implicit (monorepo is a Git repository; Husky hooks require Git) | Version control, Git hooks | Yes |
| Docker + Docker Compose | Docker Compose >= v2.20 | [README.md](../../README.md) | Required only for Docker-based or hybrid setup approaches | No (only for Docker/hybrid setups) |
| Python 3, GCC/G++/Make | System versions | [.deploy/api/Dockerfile](../../.deploy/api/Dockerfile) | Required only for building Desktop/Electron apps (node-gyp native modules) | No (only for Electron development) |

### Accesses

**No external accounts, API keys, or permissions are required for basic local development.** The platform is fully self-contained out of the box.

All 33+ identified external service integrations (OAuth providers, cloud storage, analytics, work management, automation platforms) are optional and only needed when developing or testing specific features. See the [Environment Variables](#environment-variables) section for details.

---

## Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ever-co/ever-gauzy.git
cd ever-gauzy
```

### 2. Select the Correct Node.js Version

```bash
nvm use
# Reads .nvmrc (value: 24) and switches to Node 24
# If not installed: nvm install 24
```

### 3. Install Dependencies (Bootstrap)

```bash
yarn bootstrap
```

This runs `yarn install --ignore-scripts` followed by a custom `postinstall.manual` script that executes deferred postinstall scripts and rebuilds native packages (`@sentry/profiling-node`, `bcrypt`, `better-sqlite3`, `active-win`).

### 4. Set Up Git Hooks (Optional, Recommended for Contributors)

```bash
yarn prepare:husky
```

Installs pre-commit hooks that enforce conventional commit messages (commitlint) and code quality.

### 5. Configure Environment

**No manual configuration is needed for a basic setup.** The committed [.env.local](../../.env.local) file contains working defaults:

| Setting | Default Value | Notes |
| ------- | ------------- | ----- |
| `DB_TYPE` | `better-sqlite3` | Zero-config local DB, no server needed |
| `DEMO` | `true` | Seeds demo data, shows login credentials on login page |
| `API_BASE_URL` | `http://localhost:3000` | NestJS API server address |
| `CLIENT_BASE_URL` | `http://localhost:4200` | Angular frontend address |
| `FILE_PROVIDER` | `LOCAL` | Local filesystem storage |
| `REDIS_ENABLED` | `false` | In-memory caching (no Redis needed) |
| `THROTTLE_ENABLED` | `false` | Rate limiting disabled for dev comfort |

**Environment file loading order:**

| File | Purpose | Priority |
| ---- | ------- | -------- |
| `.env` | Custom overrides (not committed, in `.gitignore`) | Highest (loaded with `override: true`) |
| `.env.local` | Default local dev config (committed) | Fallback (loaded without override) |
| `.env.sample` | Reference template showing all available variables | Not loaded; copy to `.env` for customization |

**To customize** (e.g., switch to PostgreSQL):
```bash
cp .env.sample .env
# Edit .env as needed (e.g., DB_TYPE=postgres, DB_PASS=gauzy_password)
```

### 6. Start the Platform

```bash
yarn start
```

This is a three-phase process:
1. **Builds all shared packages** (`yarn build:package:all`) -- 17+ library packages in dependency order
2. **Starts NestJS API** (`yarn start:api`) on `http://localhost:3000`
3. **Starts Angular Web UI** (`yarn start:gauzy`) on `http://localhost:4200` (auto-opens browser)

Both run concurrently via `concurrently --kill-others`.

### 7. Database Auto-Seeding (Automatic)

**No manual seed command is needed for the first run.** The API automatically:
1. Checks for existing users on startup
2. If none found, runs default seed (schema, roles, permissions, super-admin user)
3. If `DEMO=true` (default), also seeds demo data (sample employees, organizations, projects, time entries)

---

## Running the Stack

### Approach Overview

| Approach | Command | DB | Docker Containers | Best For |
| -------- | ------- | -- | ----------------- | -------- |
| **Minimal Manual** | `yarn start` | SQLite (default) | 0 | Quick local dev, no Docker needed |
| **Hybrid (Full Infra)** | `docker-compose -f docker-compose.infra.yml up -d` + `yarn start` | PostgreSQL | 12 | Real development with all infra services |
| **Hybrid (DB + Cache only)** | `docker-compose -f docker-compose.infra.yml up -d db redis pgweb` + `yarn start` | PostgreSQL + Redis | 3 | Dev with just database and cache |
| **Demo Docker** | `docker-compose -f docker-compose.demo.yml up` | PostgreSQL | 3 | Quick exploration with pre-built images |
| **Production Docker** | `docker-compose up -d` | PostgreSQL | 14 | Full production-like environment |
| **Build Docker** | `docker-compose -f docker-compose.build.yml up -d` | PostgreSQL | 14 | Build + run everything locally (slow) |

### Manual Start (Recommended for Development)

```bash
# Start both API + Web UI
yarn start

# Or start separately for better control:
yarn start:api      # Terminal 1 -- API on http://localhost:3000
yarn start:gauzy    # Terminal 2 -- UI on http://localhost:4200
```

### Hybrid Setup (Docker Infra + Local Code)

This is the recommended approach for active development -- run infrastructure in Docker and application code locally with hot-reload.

```bash
# Step 1: Start infrastructure
docker-compose -f docker-compose.infra.yml up -d

# Step 2: Create .env with PostgreSQL settings
cp .env.sample .env
# Set: DB_TYPE=postgres, DB_PASS=gauzy_password

# Step 3: Start API and UI locally
yarn start
```

For minimal infrastructure (just DB + cache):
```bash
docker-compose -f docker-compose.infra.yml up -d db redis pgweb
```

### Docker Compose Configurations

| File | Services | Env File | Notes |
| ---- | -------- | -------- | ----- |
| `docker-compose.demo.yml` | API, Web UI, PostgreSQL (3) | `.env.demo.compose` | Pre-built images, minimal services |
| `docker-compose.yml` | API, Web UI + all infra (14) | `.env.compose` | Pre-built images, full infrastructure |
| `docker-compose.build.yml` | Same as above, builds locally (14) | `.env.compose` | Extremely long build process |
| `docker-compose.infra.yml` | Infrastructure only (12) | `.env.compose` | No app containers -- for hybrid setup |

### Additional Services

| Service | Command | Notes |
| ------- | ------- | ----- |
| Desktop App (Electron) | `yarn start:desktop` | Full Electron app with embedded API |
| Desktop UI only | `yarn start:desktop:ui` | Angular UI without Electron shell |
| Agent (Electron) | `yarn serve:agent` | Next-gen tracking agent |
| MCP Server | `yarn start:mcp` | AI assistant integration |
| MCP Auth | `yarn start:mcp-auth` | OAuth2 for MCP |

---

## URLs and Ports

### Application Endpoints

| URL | Purpose |
| --- | ------- |
| `http://localhost:4200` | Angular Web UI (SPA) |
| `http://localhost:3000/api` | NestJS REST API (global prefix `/api`) |
| `http://localhost:3000/swg` | Swagger UI (classic) |
| `http://localhost:3000/docs` | Scalar API Reference (modern) |
| `http://localhost:3000/swg-json` | OpenAPI JSON document |
| `http://localhost:3000/graphql` | GraphQL Playground (Apollo) |
| `http://localhost:3000/api/health` | Health check endpoint (public) |

### MCP Endpoints (when running MCP services)

| URL | Purpose |
| --- | ------- |
| `http://localhost:3001` | MCP HTTP Transport |
| `ws://localhost:3002/` | MCP WebSocket Transport |
| `http://localhost:3003` | MCP OAuth2 Auth Server |

### Infrastructure Services (Docker Compose)

| URL | Service | Credentials |
| --- | ------- | ----------- |
| `http://localhost:8081` | Pgweb (PostgreSQL web UI) | Uses DB credentials |
| `http://localhost:4000` | Cube.js Playground (BI/Analytics) | -- |
| `http://localhost:5601` | OpenSearch Dashboards | `admin` / `Gauzy_password_123` |
| `http://localhost:1358` | Dejavu (OpenSearch browser) | -- |
| `http://localhost:9000` | MinIO API (S3-compatible) | See credentials below |
| `http://localhost:9001` | MinIO Console | See credentials below |
| `http://localhost:8000` | Jitsu (Data ingestion) | -- |
| `http://localhost:9411` | Zipkin (Distributed tracing) | -- |

### Complete Port Map

| Port | Service |
| ---- | ------- |
| 3000 | NestJS API (REST + GraphQL + Swagger) |
| 3001 | MCP HTTP Transport |
| 3002 | MCP WebSocket Transport |
| 3003 | MCP OAuth2 Auth Server |
| 4000 | Cube.js Playground |
| 4200 | Angular Web UI |
| 5430 | Cube.js SQL |
| 5432 | PostgreSQL |
| 5601 | OpenSearch Dashboards |
| 6379 | Redis (internal in Docker) |
| 8000 | Jitsu |
| 8081 | Pgweb |
| 9000 | MinIO API |
| 9001 | MinIO Console |
| 9200 | OpenSearch HTTP |
| 9411 | Zipkin |
| 1358 | Dejavu |

### Example Requests

```bash
# Health check
curl -s http://localhost:3000/api/health | jq .

# Login (get JWT token)
curl -s -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@ever.co","password":"admin"}' | jq .

# Authenticated request (replace TOKEN, TENANT_ID, ORG_ID with values from login response)
curl -s http://localhost:3000/api/employee \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Tenant-Id: <TENANT_ID>" \
  -H "Organization-Id: <ORG_ID>" | jq .

# GraphQL introspection
curl -s -X POST http://localhost:3000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ __schema { types { name } } }"}' | jq .

# Swagger JSON
curl -s http://localhost:3000/swg-json | jq '.info'
```

---

## Infrastructure Credentials

> **Note:** All credentials below are for local development only.

### Database (PostgreSQL -- Docker Compose)

| Field | Value | Source |
| ----- | ----- | ------ |
| Host | `localhost` (or `db` from within Docker) | [docker-compose.infra.yml](../../docker-compose.infra.yml) |
| Port | `5432` | [docker-compose.infra.yml](../../docker-compose.infra.yml) |
| Database | `gauzy` | [.env.compose](../../.env.compose) |
| Username | `postgres` | [.env.compose](../../.env.compose) |
| Password | `gauzy_password` | [.env.compose](../../.env.compose) |

Note: [.env.local](../../.env.local) uses `DB_PASS=root` for its (unused by default) PostgreSQL config. The Docker Compose services use `gauzy_password`. When using the hybrid approach, set `DB_PASS=gauzy_password` in your `.env`.

### Database (SQLite -- Default Local)

| Field | Value |
| ----- | ----- |
| Type | `better-sqlite3` (embedded) |
| File path | `apps/api/data/gauzy.sqlite3` (auto-created) |
| Configuration | None needed |

### JWT / Session Secrets

| Secret | Value | Source |
| ------ | ----- | ------ |
| `JWT_SECRET` | `secretKey` | [.env.local](../../.env.local) |
| `JWT_REFRESH_TOKEN_SECRET` | `refreshSecretKey` | [.env.local](../../.env.local) |
| `JWT_VERIFICATION_TOKEN_SECRET` | `verificationSecretKey` | [.env.local](../../.env.local) |
| `EXPRESS_SESSION_SECRET` | `gauzy` | [.env.local](../../.env.local) |

### MinIO (S3-Compatible Object Storage)

| Field | Value | Source |
| ----- | ----- | ------ |
| Access Key | `ever-gauzy-access-key` | [docker-compose.infra.yml](../../docker-compose.infra.yml) |
| Secret Key | `ever-gauzy-secret-key` | [docker-compose.infra.yml](../../docker-compose.infra.yml) |
| Default Bucket | `ever-gauzy` | Auto-created by init container |
| API Port | 9000 | [docker-compose.infra.yml](../../docker-compose.infra.yml) |
| Console Port | 9001 | [docker-compose.infra.yml](../../docker-compose.infra.yml) |

### OpenSearch

| Field | Value | Source |
| ----- | ----- | ------ |
| Admin Password | `Gauzy_password_123` | [docker-compose.infra.yml](../../docker-compose.infra.yml) |
| HTTP Port | 9200 | [docker-compose.infra.yml](../../docker-compose.infra.yml) |

### Cube.js

| Field | Value | Source |
| ----- | ----- | ------ |
| SQL API User | `cube_user` | [docker-compose.infra.yml](../../docker-compose.infra.yml) |
| SQL API Password | `cube_pass` | [docker-compose.infra.yml](../../docker-compose.infra.yml) |

### Redis

No authentication configured. Connect via `redis://localhost:6379`.

---

## Test Accounts

### Primary Accounts (Always Seeded)

These three users are created by all seed types (default, ever, all) and on auto-seed at first API start.

| Email | Password | Role | Is Employee | Notes |
| ----- | -------- | ---- | ----------- | ----- |
| `admin@ever.co` | `admin` | SUPER_ADMIN | Yes | Primary admin account |
| `local.admin@ever.co` | `admin` | ADMIN | Yes | Secondary admin account |
| `employee@ever.co` | `123456` | EMPLOYEE | Yes | Primary employee for time tracking |

Credentials are configurable via `DEMO_SUPER_ADMIN_EMAIL`, `DEMO_SUPER_ADMIN_PASSWORD`, etc. in the environment, but the defaults above are always in effect unless overridden. Source: [packages/core/src/lib/user/default-users.ts](../../packages/core/src/lib/user/default-users.ts).

In demo mode (`DEMO=true`), all three primary users are protected from deletion.

### Ever Employees (Seeded by `yarn seed:ever` and `yarn seed:all`)

17 additional employee accounts, all with password `123456`, all belonging to the "Ever" tenant:

`ruslan@example-ever.co`, `alish@example-ever.co`, `booster@example-ever.co`, `yoster@example-ever.co`, `hoster@example-ever.co`, `aster@example-ever.co`, `roster@example-ever.co`, `dister@example-ever.co`, `postern@example-ever.co`, `kyoster@example-ever.co`, `taster@example-ever.co`, `mustero@smooper.xyz`, `desterrro@hotmail.com`, `ckhandla94@gmail.com`, `rahulrathore576@gmail.com`, `julia@example-ever.co`, `yostorono@example-ever.co`

Source: [packages/core/src/lib/employee/default-employees.ts](../../packages/core/src/lib/employee/default-employees.ts).

### Candidates (Seeded by `yarn seed:ever` and `yarn seed:all`)

6 candidate accounts, all with password `123456`, role CANDIDATE (not employees, cannot track time):

`john@example-ever.co`, `jaye@example-ever.co`, `kasey@example-ever.co`, `norris@example-ever.co`, `estella@example-ever.co`, `greg@example-ever.co`

Source: [packages/core/src/lib/candidate/default-candidates.ts](../../packages/core/src/lib/candidate/default-candidates.ts).

### Available Roles

| Role | System Default | Seeded Users |
| ---- | -------------- | ------------ |
| SUPER_ADMIN | Yes | `admin@ever.co` |
| ADMIN | Yes | `local.admin@ever.co` |
| EMPLOYEE | Yes | `employee@ever.co` + 17 Ever employees |
| CANDIDATE | Yes | 6 default candidates |
| VIEWER | Yes | Only in random seed (`yarn seed:all`) |
| MANAGER | No | Only in random seed |
| DATA_ENTRY | No | Only in random seed |
| INTERVIEWER | No | Only in random seed |

---

## Development Commands

See [package.json](../../package.json) for the complete list of 448 scripts.

### Essential Daily Commands

| Command | Purpose |
| ------- | ------- |
| `yarn start` | Start API + Web UI together (primary dev command) |
| `yarn start:api` | Start only NestJS API on `:3000` |
| `yarn start:gauzy` | Start only Angular Web UI on `:4200` |
| `yarn lint` | Run ESLint |
| `yarn format` | Run Prettier auto-fix |
| `yarn test` | Run Jest unit tests |
| `yarn commit` | Interactive conventional commit (Commitizen) |

### Build Commands

| Command | Purpose |
| ------- | ------- |
| `yarn build` | Build all packages + API + Web UI (dev) |
| `yarn build:api` | Build API only (dev config) |
| `yarn build:api:prod` | Build API (production config) |
| `yarn build:gauzy` | Build Web UI only |
| `yarn build:gauzy:prod` | Build Web UI (production config) |
| `yarn build:package:all` | Build all shared library packages in dependency order |
| `yarn prebuild` | Clean `dist/` and `coverage/` directories |

### Database and Seed Commands

| Command | Purpose |
| ------- | ------- |
| `yarn seed` | Seed DB with minimum initial data |
| `yarn seed:all` | Seed with large amounts of fake data (~10 min) |
| `yarn seed:ever` | Seed with Ever-specific demo data |
| `yarn seed:module --name <Module>` | Seed a specific module only |
| `yarn migration:run` | Run all pending TypeORM migrations |
| `yarn migration:revert` | Revert the last executed migration |
| `yarn migration:generate` | Auto-generate migration from entity schema changes |

### Nx Affected Commands (Incremental CI)

| Command | Purpose |
| ------- | ------- |
| `yarn affected:build` | Build only projects affected by recent changes |
| `yarn affected:test` | Test only affected projects |
| `yarn affected:lint` | Lint only affected projects |

All affected commands compare against the `develop` base branch (configured in [nx.json](../../nx.json)).

### Clean / Troubleshooting

| Command | Purpose |
| ------- | ------- |
| `yarn clean:cache` | Remove `.cache/` and `.angular/` directories |
| `yarn clean:nx` | Remove `dist/`, `tmp/`, and reset Nx cache |
| `yarn clean:all` | Both `clean:cache` + `clean:nx` (nuclear option) |

### Other Useful Commands

| Command | Purpose |
| ------- | ------- |
| `yarn dep-graph` | Open Nx dependency graph visualizer |
| `yarn doc:build-serve` | Build + serve API documentation (Compodoc) |
| `yarn bundle-report` | Analyze Web UI bundle sizes |
| `yarn config:dev` | Regenerate Angular environment files |
| `yarn e2e` | Run Cypress E2E tests |

---

## Environment Variables

The primary environment file is [.env.local](../../.env.local) (578 lines). For the full list of available variables with placeholder values, see [.env.sample](../../.env.sample).

### Core Application

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `NODE_ENV` | `development` | Affects DB connection timeouts, logging |
| `DEMO` | `true` | Enables demo mode (credential display, demo seeding) |
| `API_HOST` | `localhost` | API server bind host |
| `API_PORT` | `3000` | API server bind port |
| `API_BASE_URL` | `http://localhost:3000` | Full API URL (used in callbacks, emails) |
| `CLIENT_BASE_URL` | `http://localhost:4200` | Full UI URL (used in redirects, emails) |
| `IS_DOCKER` | `false` | Docker mode (changes env file generation) |
| `ALLOW_SUPER_ADMIN_ROLE` | `true` | Whether super-admin role is available |

### Database

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `DB_ORM` | `typeorm` | ORM selection: `typeorm` or `mikro-orm` |
| `DB_TYPE` | `better-sqlite3` | DB engine: `better-sqlite3`, `postgres`, `mysql` |
| `DB_HOST` | `localhost` | Database host (only for postgres/mysql) |
| `DB_PORT` | `5432` | Database port (only for postgres/mysql) |
| `DB_NAME` | `gauzy` | Database name |
| `DB_USER` | `postgres` | Database username |
| `DB_PASS` | `root` (local) / `gauzy_password` (Docker) | Database password |
| `DB_POOL_SIZE` | `40` | Connection pool max |
| `DB_SYNCHRONIZE` | `false` | TypeORM schema sync (dangerous in production) |

### Cache / Redis (Optional)

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `REDIS_ENABLED` | `false` | Enable Redis L2 cache |
| `REDIS_URL` | `redis://localhost:6379` | Full Redis connection URL |

When disabled, the platform uses an in-memory LRU cache (10,000 entries, 1h TTL).

### Authentication

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `JWT_SECRET` | `secretKey` | JWT signing secret |
| `JWT_TOKEN_EXPIRATION_TIME` | `86400` (24h) | Token lifetime in seconds |
| `JWT_REFRESH_TOKEN_SECRET` | `refreshSecretKey` | Refresh token signing secret |

All 9 OAuth providers (Google, Facebook, GitHub, Twitter, LinkedIn, Microsoft, Auth0, Keycloak, Fiverr) are configured via `*_CLIENT_ID` / `*_CLIENT_SECRET` pairs, all empty by default. Email/password login works without any OAuth configuration.

### File Storage

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `FILE_PROVIDER` | `LOCAL` | Storage backend: `LOCAL`, `S3`, `WASABI`, `CLOUDINARY` |

Cloud storage variables (AWS, Wasabi, DigitalOcean, Cloudinary) are all empty by default. Local filesystem is used.

### Feature Flags

50+ `FEATURE_*` toggles, all set to `true` by default. Key exceptions:

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `FEATURE_EMAIL_VERIFICATION` | `false` | Require email verification on signup |
| `FEATURE_OPEN_STATS` | `false` | Expose global stats endpoint |

To disable any feature, explicitly set it to `false`.

### Rate Limiting

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `THROTTLE_ENABLED` | `false` | Enable API rate limiting |
| `THROTTLE_TTL` | `60000` | Rate limit window in ms |
| `THROTTLE_LIMIT` | `60000` | Max requests per window |

### Analytics / Monitoring (All Optional, Disabled by Default)

| Variable Group | Key Toggle | Default |
| -------------- | ---------- | ------- |
| Sentry | `SENTRY_DSN` (empty) | Disabled |
| PostHog | `POSTHOG_ENABLED` | `false` |
| OpenTelemetry | `OTEL_ENABLED` | `false` |
| Jitsu | `JITSU_SERVER_URL` (empty) | Disabled |

### SMTP / Email (Optional)

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `MAIL_HOST` | `smtp.gmail.com` | SMTP server |
| `MAIL_PORT` | `465` | SMTP port |
| `MAIL_USERNAME` | (empty) | SMTP auth username |
| `MAIL_PASSWORD` | (empty) | SMTP auth password |
| `MAIL_FROM_ADDRESS` | `Gauzy@Ever.co` | Sender address |

Email sending silently fails without credentials. For local testing, use Mailhog or Mailtrap.

### Integration Services (All Optional, Credentials Empty by Default)

| Integration | Env Prefix | Notes |
| ----------- | ---------- | ----- |
| GitHub App | `GAUZY_GITHUB_*` | Separate from GitHub OAuth login |
| Upwork | `UPWORK_*` | API key required |
| HubStaff | `HUBSTAFF_*` | Client ID/Secret required |
| Jira | `GAUZY_JIRA_*` | Not present in .env files (only in code) |
| Zapier | `GAUZY_ZAPIER_*` | Client ID/Secret + domains |
| Make.com | `GAUZY_MAKE_*` | Client ID/Secret + webhook URL |
| ActivePieces | `GAUZY_ACTIVEPIECES_*` | Client ID/Secret |
| Gauzy AI | `GAUZY_AI_*` | Subscription-based service from Ever Co. |

### Effective Defaults Summary

For a developer running `yarn start` with the default [.env.local](../../.env.local):

- **Database**: SQLite (embedded, auto-created)
- **Cache**: In-memory only
- **File storage**: Local filesystem
- **Auth**: Email/password with default JWT secrets
- **Demo mode**: Enabled
- **All features**: Enabled
- **All integrations**: Disabled
- **Analytics/monitoring**: Disabled
- **Rate limiting**: Disabled
- **Email**: Will not send
