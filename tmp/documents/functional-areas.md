# Ever Gauzy Platform -- Functional Areas

This document catalogs all functional areas across the Ever Gauzy platform, organized by application tier. Each area lists its granular features, purpose, and key source locations.

---

## Table of Contents

- [Application: API (NestJS Backend)](#application-api-nestjs-backend)
  - [1. Authentication and Session Management](#1-authentication-and-session-management)
  - [2. Authorization (Roles and Permissions)](#2-authorization-roles-and-permissions)
  - [3. User Management](#3-user-management)
  - [4. Invitation System](#4-invitation-system)
  - [5. Tenant Management](#5-tenant-management)
  - [6. Organization Management](#6-organization-management)
  - [7. Employee Management](#7-employee-management)
  - [8. Applicant Tracking System (ATS)](#8-applicant-tracking-system-ats)
  - [9. Organizational Structure](#9-organizational-structure)
  - [10. Time Tracking](#10-time-tracking)
  - [11. Time Off / Leave Management](#11-time-off--leave-management)
  - [12. Approval Workflows](#12-approval-workflows)
  - [13. Scheduling and Appointments](#13-scheduling-and-appointments)
  - [14. Project Management](#14-project-management)
  - [15. Task Management](#15-task-management)
  - [16. Goals and OKR](#16-goals-and-okr)
  - [17. Income Management](#17-income-management)
  - [18. Expense Management](#18-expense-management)
  - [19. Invoice and Estimate Management](#19-invoice-and-estimate-management)
  - [20. Payment Management](#20-payment-management)
  - [21. Sales Pipeline and Deals (CRM)](#21-sales-pipeline-and-deals-crm)
  - [22. Contact Management (CRM)](#22-contact-management-crm)
  - [23. Vendor Management](#23-vendor-management)
  - [24. Product Management](#24-product-management)
  - [25. Inventory and Warehouse Management](#25-inventory-and-warehouse-management)
  - [26. Equipment Management](#26-equipment-management)
  - [27. Knowledge Base / Help Center](#27-knowledge-base--help-center)
  - [28. Collaboration (Comments, Mentions, Reactions)](#28-collaboration-comments-mentions-reactions)
  - [29. Email System](#29-email-system)
  - [30. Tags and Classification](#30-tags-and-classification)
  - [31. Data Import / Export](#31-data-import--export)
  - [32. Reports and Analytics](#32-reports-and-analytics)
  - [33. Dashboard](#33-dashboard)
  - [34. Feature Flags](#34-feature-flags)
  - [35. Public Pages](#35-public-pages)
  - [36. Activity Logging / Audit](#36-activity-logging--audit)
  - [37. Integration Framework](#37-integration-framework)
  - [38. File Storage](#38-file-storage)
  - [39. Reference Data](#39-reference-data)
  - [40. Health and Monitoring](#40-health-and-monitoring)
  - [41. Gauzy Cloud Migration](#41-gauzy-cloud-migration)
- [Application: Gauzy Web UI (Angular Frontend)](#application-gauzy-web-ui-angular-frontend)
  - [1. Authentication](#1-authentication)
  - [2. Onboarding](#2-onboarding)
  - [3. Dashboard](#3-dashboard)
  - [4. Employees](#4-employees)
  - [5. Candidates (ATS)](#5-candidates-ats)
  - [6. Time Tracking](#6-time-tracking)
  - [7. Tasks](#7-tasks)
  - [8. Projects and Sprints](#8-projects-and-sprints)
  - [9. Goals and OKR](#9-goals-and-okr)
  - [10. Accounting](#10-accounting)
  - [11. Sales](#11-sales)
  - [12. Contacts (CRM)](#12-contacts-crm)
  - [13. Jobs](#13-jobs)
  - [14. Organization Management](#14-organization-management)
  - [15. Reports](#15-reports)
  - [16. Integrations](#16-integrations)
  - [17. User Administration](#17-user-administration)
  - [18. Organization Administration](#18-organization-administration)
  - [19. Settings](#19-settings)
  - [20. Public Pages](#20-public-pages)
  - [21. Legal Pages](#21-legal-pages)
  - [22. Navigation and Layout](#22-navigation-and-layout)
  - [23. Internationalization (i18n)](#23-internationalization-i18n)
  - [24. Theming](#24-theming)
- [Application: Desktop (Electron Full App)](#application-desktop-electron-full-app)
  - [1. Time Tracking and Timer](#1-time-tracking-and-timer)
  - [2. Activity Monitoring](#2-activity-monitoring)
  - [3. Screenshot Capture](#3-screenshot-capture)
  - [4. Offline Data Storage and Synchronization](#4-offline-data-storage-and-synchronization)
  - [5. Task Queue System](#5-task-queue-system)
  - [6. Connectivity Monitoring](#6-connectivity-monitoring)
  - [7. ActivityWatch Integration](#7-activitywatch-integration)
  - [8. Application Setup and Configuration](#8-application-setup-and-configuration)
  - [9. Authentication](#9-authentication)
  - [10. Window Management](#10-window-management)
  - [11. System Tray and Menu](#11-system-tray-and-menu)
  - [12. Auto-Update System](#12-auto-update-system)
  - [13. Plugin System and Marketplace](#13-plugin-system-and-marketplace)
  - [14. Recap / Activity Summary](#14-recap--activity-summary)
  - [15. Embedded Server Management](#15-embedded-server-management)
  - [16. Error Handling and Logging](#16-error-handling-and-logging)
  - [17. Power and Lifecycle Management](#17-power-and-lifecycle-management)
  - [18. Internationalization and Theming](#18-internationalization-and-theming)
  - [19. Notifications](#19-notifications)
- [Application: Desktop Timer (Electron Timer App)](#application-desktop-timer-electron-timer-app)
- [Application: Agent (Electron Agent App)](#application-agent-electron-agent-app)
- [Application: MCP Server](#application-mcp-server)
  - [1. AI Tool Modules](#1-ai-tool-modules)
  - [2. Transport Layer](#2-transport-layer)
  - [3. Session Management](#3-session-management)
  - [4. Authentication](#4-authentication)
- [Application: MCP Auth](#application-mcp-auth)
- [Backend Plugins (21)](#backend-plugins-21)
  - [1. Work Management Integrations](#1-work-management-integrations)
  - [2. AI Integration](#2-ai-integration)
  - [3. Automation Platform Integrations](#3-automation-platform-integrations)
  - [4. Job Management](#4-job-management)
  - [5. Analytics and Monitoring](#5-analytics-and-monitoring)
  - [6. Content Management](#6-content-management)
  - [7. Media Capture](#7-media-capture)
  - [8. Plugin Marketplace / Registry](#8-plugin-marketplace--registry)
- [Frontend Plugins (17)](#frontend-plugins-17)

---

## Application: API (NestJS Backend)

The core NestJS backend serving REST + minimal GraphQL APIs. Contains ~145 domain modules with ~219 controllers.

### 1. Authentication and Session Management

**Description:** Handles user identity verification through multiple authentication flows: email/password, magic codes (passwordless), social OAuth, and workspace-aware multi-step sign-in. Manages JWT token lifecycle including refresh and revocation.

**Features:**

- **Classic login** -- email/password authentication returning JWT access and refresh tokens
- **Workspace-aware sign-in (email/password)** -- returns list of workspaces (tenants) the user belongs to, followed by workspace token exchange
- **Magic code sign-in** -- passwordless email-based authentication: sends 6-digit code, confirms code, returns workspace list
- **Social OAuth sign-in** -- check if social user exists, sign in to workspaces via social provider, link existing account to social provider
- **Registration** -- email/password registration with language/origin support for verification emails
- **Password reset** -- request reset email with token, execute reset using token
- **Logout** -- revoke refresh token from database
- **Token refresh** -- exchange valid refresh token for new access token
- **Auth status checks** -- verify if token is valid, if user has specific role, if user has specific permissions
- **Workspace switching** -- list workspaces, switch to different workspace (tenant) with new JWT tokens
- **Organization switching** -- switch to different organization within current workspace
- **Email verification** -- verify by JWT token (from email link), verify by 6-digit code, resend verification link (feature-flagged)
- **Social OAuth callbacks** -- 7 Passport strategy callbacks (Google, Facebook, Twitter, GitHub, LinkedIn, Microsoft, Auth0) plus Keycloak and Fiverr strategies

**Location:** `packages/core/src/lib/auth/`, `packages/auth/src/lib/`

---

### 2. Authorization (Roles and Permissions)

**Description:** Manages the role-based access control (RBAC) system with roles, permissions, and role-permission mappings.

**Features:**

- **Role CRUD** -- create, list, update, delete roles within a tenant
- **Role option lookup** -- find a specific role by criteria (e.g., find EMPLOYEE role for current user)
- **Permission CRUD** -- create, list, update, delete role-permission mappings
- **My permissions** -- retrieve current user's own permissions (any authenticated user)
- **Cloud migration import** -- bulk import roles and permissions from self-hosted to Gauzy Cloud

**Location:** `packages/core/src/lib/role/`, `packages/core/src/lib/role-permission/`

---

### 3. User Management

**Description:** Manages user accounts, profiles, and preferences within the multi-tenant system.

**Features:**

- **Current user profile** -- retrieve current user's profile with optional relation loading
- **Preferred language** -- update user's preferred UI language
- **Preferred layout** -- update user's preferred component layout (grid/list/etc.)
- **User lookup** -- find user by email address or by UUID
- **User administration** -- count, paginate, list, create, update, delete users (permission-gated)
- **Factory reset** -- delete ALL user data from all tables (requires ACCESS_DELETE_ALL_DATA)

**Location:** `packages/core/src/lib/user/`

---

### 4. Invitation System

**Description:** Manages email-based invitations for onboarding employees, candidates, users, and organization contacts (clients/vendors).

**Features:**

- **Bulk invite creation** -- send multiple email invitations at once
- **Invite resend** -- resend an existing invitation
- **Invite validation** -- validate invite by email + token (from email link) or by email + numeric code
- **Accept as employee/user/candidate** -- accept invitation, create account, assign to organization
- **Accept as organization contact** -- accept invitation as client/vendor
- **Reject invitation** -- decline an invitation
- **Organization contact invite** -- send/resend invite to an organization contact by contact ID
- **My invitations** -- list invitations sent by the current user
- **Invite administration** -- list all invitations, delete invitation, admin accept/reject

**Location:** `packages/core/src/lib/invite/`

---

### 5. Tenant Management

**Description:** Manages the top-level multi-tenant isolation. All operations act on the authenticated user's own tenant.

**Features:**

- **Get tenant** -- retrieve current user's tenant
- **Onboard tenant** -- create a new tenant (only if user has no existing tenant); assigns SUPER_ADMIN role
- **Update tenant** -- update tenant settings (SUPER_ADMIN only)
- **Delete tenant** -- delete tenant and cascade (SUPER_ADMIN only)
- **Tenant API keys** -- manage API keys per tenant

**Location:** `packages/core/src/lib/tenant/`, `packages/core/src/lib/tenant-api-key/`

---

### 6. Organization Management

**Description:** Manages organizations (companies/business units) within a tenant. Uses sensitive relation stripping to protect private data.

**Features:**

- **Organization CRUD** -- create, list, paginate, get by ID, update organizations
- **Organization count** -- total organization count for tenant
- **Sensitive data filtering** -- automatic stripping of sensitive related data from responses
- **Organization languages** -- manage languages configured per organization
- **Organization awards** -- awards/recognition records per organization
- **Organization documents** -- document management per organization
- **Organization recurring expenses** -- manage recurring expense records at org level

**Location:** `packages/core/src/lib/organization/`, `packages/core/src/lib/organization-language/`, `packages/core/src/lib/organization-award/`, `packages/core/src/lib/organization-document/`, `packages/core/src/lib/organization-recurring-expense/`

---

### 7. Employee Management

**Description:** Manages the employee lifecycle from creation through active employment to termination, including self-service profile editing.

**Features:**

- **Working employees** -- retrieve active employees within a date range, with count
- **Bulk employee creation** -- create multiple employees in one request with invitation emails
- **Employee CRUD** -- count, paginate, list, get by ID, create, update, delete
- **Self-service profile edit** -- employees edit their own profile (separate from admin edit, requires PROFILE_EDIT only)
- **Organization members** -- list members filtered by team ID or project ID
- **Soft delete / recovery** -- soft delete employee (mark as deleted), restore soft-deleted employee
- **Employee statistics** -- employee performance metrics
- **Employee settings** -- per-employee settings/preferences
- **Employee notifications** -- in-app notifications and notification settings
- **Employee phone** -- phone number management
- **Employee awards** -- per-employee awards and recognitions
- **Employee levels** -- seniority level management (Junior, Mid, Senior, Lead)
- **Employee recurring expenses** -- per-employee recurring expense tracking
- **Recent visits** -- tracking of employee's recent page visits

**Location:** `packages/core/src/lib/employee/`, `packages/core/src/lib/employee-*/`

---

### 8. Applicant Tracking System (ATS)

**Description:** Manages the candidate hiring pipeline from application through interviews to hiring or rejection decisions.

**Features:**

- **Candidate CRUD** -- create (single and bulk), list, paginate, get by ID, update
- **Hiring decision** -- mark candidate as hired (ATS status transition via CQRS)
- **Rejection decision** -- mark candidate as rejected (ATS status transition via CQRS)
- **Candidate education** -- education history records
- **Candidate experience** -- work experience records
- **Candidate skills** -- skill profiles
- **Candidate technologies** -- technology/tool proficiency tracking
- **Candidate personal qualities** -- personal quality assessments
- **Candidate documents** -- document uploads
- **Candidate source tracking** -- where candidates came from
- **Interview management** -- schedule and track interviews
- **Interviewer assignments** -- assign interviewers to interviews
- **Interview feedback** -- feedback and scoring on candidates
- **Criteria rating** -- rating criteria definitions for evaluation

**Location:** `packages/core/src/lib/candidate/`, `packages/core/src/lib/candidate-*/`

---

### 9. Organizational Structure

**Description:** Manages the internal organizational hierarchy: departments, teams, positions, and employment types.

**Features:**

- **Department management** -- CRUD for departments, find departments by employee, edit department membership
- **Team management** -- create, list, update, delete teams; "my teams" view; team statistics; bulk member removal for offboarding
- **Team join requests** -- employees request to join teams
- **Positions** -- job title/position catalog (CRUD)
- **Employment types** -- employment type categories (full-time, part-time, contract, etc.)
- **User-organization mapping** -- manage which users belong to which organizations

**Location:** `packages/core/src/lib/organization-department/`, `packages/core/src/lib/organization-team/`, `packages/core/src/lib/organization-team-employee/`, `packages/core/src/lib/organization-team-join-request/`, `packages/core/src/lib/organization-position/`, `packages/core/src/lib/organization-employment-type/`, `packages/core/src/lib/user-organization/`

---

### 10. Time Tracking

**Description:** Core time tracking subsystem with timer control, time log management, time slot aggregation, timesheet approval workflow, activity tracking, screenshot capture, and comprehensive statistics/reporting.

**Features:**

- **Timer control** -- start, stop, toggle timer; get current timer status; get last worked timer statuses
- **Time log CRUD** -- create manual time entries, update, delete (soft/hard), list, get by ID
- **Conflict detection** -- detect overlapping time log entries
- **Time slot management** -- create, update, delete, list time slots (10-minute intervals)
- **Timesheet approval workflow** -- list timesheets, count, submit for approval, approve/reject status changes
- **Activity tracking** -- list activities (paginated), daily activities, grouped activity reports (by date/employee/project), bulk save from desktop apps
- **Screenshot management** -- upload screenshot with automatic thumbnail generation (Jimp, 250px), delete screenshots; screenshot event publishing for AI analysis
- **Custom tracking** -- submit custom tracking data, bulk submit, list sessions, active sessions, per-slot and per-session lookup
- **Time log reporting** -- daily report, daily chart, weekly report
- **Budget monitoring** -- time limit report, project budget limit, client budget limit
- **Owed amount reporting** -- owed amount report, owed amount chart
- **Statistics** -- aggregate counts, member statistics, project statistics, task statistics, manual time statistics, time slot statistics, activity statistics

**Location:** `packages/core/src/lib/time-tracking/` (with sub-modules: `timer/`, `time-log/`, `time-slot/`, `timesheet/`, `activity/`, `screenshot/`, `statistic/`, `custom-tracking/`)

---

### 11. Time Off / Leave Management

**Description:** Manages leave policies and employee time-off requests with admin approval workflow.

**Features:**

- **Time-off policy CRUD** -- create, list, paginate, update leave policies
- **Time-off request CRUD** -- create requests/holidays, list, paginate, update
- **Approval workflow** -- approve time-off request (admin only), deny time-off request (admin only)

**Location:** `packages/core/src/lib/time-off-policy/`, `packages/core/src/lib/time-off-request/`

---

### 12. Approval Workflows

**Description:** General-purpose approval workflow engine with configurable policies and three-state request lifecycle (pending/approved/refused).

**Features:**

- **Approval policy CRUD** -- create, list, paginate, update policies; filter by context (request approval vs. time-off vs. equipment)
- **Request approval management** -- create, list, update approval requests; get approvals by employee
- **Approve request** -- approve a pending request
- **Refuse request** -- refuse a pending request
- **Employee-level assignments** -- approval assignments per employee
- **Team-level assignments** -- approval assignments per team

**Location:** `packages/core/src/lib/approval-policy/`, `packages/core/src/lib/request-approval/`, `packages/core/src/lib/request-approval-employee/`, `packages/core/src/lib/request-approval-team/`

---

### 13. Scheduling and Appointments

**Description:** Manages employee appointments, event types, and availability slots with token-based sharing for external access.

**Features:**

- **Appointment CRUD** -- create, list, paginate, get by ID, update appointments
- **Token-based sharing** -- generate signed JWT token for appointment, verify/decode token for external access
- **Event type management** -- create, list, paginate, count, get by ID, update event types (e.g., Interview, 1-on-1, Performance Review)
- **Availability slots** -- create, bulk create, list, update available time windows for scheduling

**Location:** `packages/core/src/lib/employee-appointment/`, `packages/core/src/lib/event-types/`, `packages/core/src/lib/availability-slots/`, `packages/core/src/lib/appointment-employees/`

---

### 14. Project Management

**Description:** Manages projects as the top-level container for tasks, sprints, and modules. Supports employee-project associations, project settings, and external integration sync.

**Features:**

- **Project CRUD** -- create, list, paginate, count, get by ID, update, delete projects
- **Projects by employee** -- find all projects assigned to a specific employee
- **Project manager check** -- verify if an employee is a manager of a specific project
- **Task view mode** -- update how tasks are displayed in a project (board, list, etc.)
- **Project settings** -- update project-level configuration
- **Synced projects** -- find projects synchronized with external integrations
- **Employee-project edit** -- update project via employee context
- **Sprint management** -- create, list, get by ID, update, delete agile sprints
- **Project modules** -- hierarchical groupings (epics/features) within a project; find by employee, by team
- **Strategic initiatives** -- high-level planning and strategy tracking
- **Task settings** -- per-organization task configuration

**Location:** `packages/core/src/lib/organization-project/`, `packages/core/src/lib/organization-sprint/`, `packages/core/src/lib/organization-project-module/`, `packages/core/src/lib/organization-strategic-initiative/`, `packages/core/src/lib/organization-task-setting/`

---

### 15. Task Management

**Description:** Comprehensive work item management with rich querying, customizable metadata taxonomies, inter-task relationships, daily planning, and saved views.

**Features:**

- **Task CRUD** -- create, list, paginate, count, get by ID, update, delete tasks
- **My tasks** -- tasks assigned to current user
- **Team tasks** -- tasks for current user's team
- **Employee tasks** -- tasks for a specific employee
- **Module tasks** -- tasks within a project module
- **Task auto-numbering** -- get max task number for a project (PROJ-42 pattern)
- **Date filtering** -- filter tasks by start/due date ranges
- **Saved view execution** -- retrieve tasks matching a saved view's query criteria
- **Daily planning** -- create daily plans, add/remove tasks to plans, view my/team/employee plans, find plans by task
- **Task statuses** -- customizable workflow states (Open, In Progress, Done) with reordering and default marking; per-project/organization scoping with global fallback
- **Task priorities** -- customizable priority levels (Urgent, High, Medium, Low) with scoping and fallback
- **Task sizes** -- customizable size labels (XL, L, M, S) with scoping and fallback
- **Issue types** -- configurable task types (Bug, Story, Task, Epic) with default marking
- **Task versions** -- release/version tracking for iteration planning
- **Linked issues** -- task-to-task relationships (blocks, blocked by, duplicates, relates to) with soft delete
- **Task estimation** -- time/effort estimation records
- **Task views** -- save, list, update, delete filter/sort/grouping configurations
- **Screening tasks** -- screening task management

**Location:** `packages/core/src/lib/tasks/` (with sub-modules: `daily-plan/`, `estimation/`, `issue-type/`, `linked-issue/`, `priorities/`, `related-issue-type/`, `screening-tasks/`, `sizes/`, `statuses/`, `versions/`, `views/`)

---

### 16. Goals and OKR

**Description:** Objectives and Key Results (OKR) system for organizational goal tracking with templates and progress updates.

**Features:**

- **Goal CRUD** -- create, list, update, delete goals
- **Key result CRUD** -- create (single and bulk), list, get by ID, update, delete key results
- **Key result updates** -- progress check-in records
- **Goal settings** -- general settings for goal tracking
- **Goal KPIs** -- Key Performance Indicator definitions
- **Goal/KPI/Key Result templates** -- reusable templates
- **Goal time frames** -- time period definitions for goal tracking

**Location:** `packages/core/src/lib/goal/`, `packages/core/src/lib/goal-*/`, `packages/core/src/lib/keyresult/`, `packages/core/src/lib/keyresult-*/`

---

### 17. Income Management

**Description:** Tracks income records per employee and organization with personal income views.

**Features:**

- **Income CRUD** -- create, list, paginate, count, update, delete income records
- **My income** -- current user's personal income filtered by date range

**Location:** `packages/core/src/lib/income/`

---

### 18. Expense Management

**Description:** Tracks expense records with split expense support, reporting, and chart data generation.

**Features:**

- **Expense CRUD** -- create, list, paginate, count, update, delete expense records
- **My expenses** -- current user's expenses including split expenses
- **Split expenses** -- organizational expenses divided across employees
- **Expense report** -- grouped report by date, employee, or project
- **Daily chart data** -- time-series chart visualization data
- **Expense categories** -- CRUD for expense category taxonomy (no delete, to preserve referential integrity)

**Location:** `packages/core/src/lib/expense/`, `packages/core/src/lib/expense-categories/`

---

### 19. Invoice and Estimate Management

**Description:** Comprehensive invoicing system supporting dual-purpose invoices/estimates with PDF generation, email delivery, and public link sharing.

**Features:**

- **Invoice CRUD** -- create, list, paginate, get by ID, update, delete invoices
- **Highest invoice number** -- auto-incrementing invoice number lookup
- **Estimate status update** -- separate status workflow for estimates
- **Invoice action update** -- status transitions (draft, sent, viewed, paid, etc.)
- **Email delivery** -- send invoice/estimate via email with i18n
- **Public link generation** -- create shareable link for invoice/estimate
- **PDF download** -- generate and stream invoice as PDF
- **Payment receipt PDF** -- generate and stream payment receipt as PDF
- **Invoice items** -- bulk creation of line items per invoice
- **Invoice-estimate history** -- audit trail for invoices and estimates
- **Estimate email** -- dedicated estimate email delivery
- **Accounting templates** -- configurable invoice/estimate document templates

**Location:** `packages/core/src/lib/invoice/`, `packages/core/src/lib/invoice-item/`, `packages/core/src/lib/invoice-estimate-history/`, `packages/core/src/lib/estimate-email/`, `packages/core/src/lib/accounting-template/`

---

### 20. Payment Management

**Description:** Tracks payment records with reporting, charts, and email receipt delivery.

**Features:**

- **Payment CRUD** -- create, list, paginate, update payments
- **Payment report** -- grouped report by date, client, or project
- **Payment chart data** -- daily chart visualization data
- **Payment receipt email** -- send payment receipt via email with i18n

**Location:** `packages/core/src/lib/payment/`

---

### 21. Sales Pipeline and Deals (CRM)

**Description:** Sales pipeline management with staged deal tracking.

**Features:**

- **Pipeline CRUD** -- create, list, paginate, get by ID, update, delete pipelines
- **Pipeline deals** -- retrieve all deals associated with a specific pipeline
- **Pipeline stages** -- manage stages within sales pipelines
- **Deal CRUD** -- create, list, get by ID deals (no update/delete exposed)

**Location:** `packages/core/src/lib/pipeline/`, `packages/core/src/lib/pipeline-stage/`, `packages/core/src/lib/deal/`

---

### 22. Contact Management (CRM)

**Description:** Manages organization contacts (customers, clients, leads, visitors) with employee-contact association management.

**Features:**

- **Contact CRUD** -- create, list, paginate, count, update contacts
- **Contacts by employee** -- find all contacts associated with a specific employee
- **Employee-contact reassignment** -- update which employees are linked to which contacts

**Location:** `packages/core/src/lib/organization-contact/`

---

### 23. Vendor Management

**Description:** Manages supplier/vendor records with referential integrity protection.

**Features:**

- **Vendor CRUD** -- create, list, paginate, update, delete vendors
- **Protected deletion** -- prevents deletion of vendors referenced by expense records

**Location:** `packages/core/src/lib/organization-vendor/`

---

### 24. Product Management

**Description:** Product catalog with multi-language support, image gallery management, and featured image designation.

**Features:**

- **Product CRUD** -- create, list, paginate, get by ID, update, delete products
- **Translated products** -- find products translated to a specific language
- **Gallery images** -- add/remove gallery images to/from a product
- **Featured image** -- set/remove featured product image
- **Product categories** -- taxonomy management
- **Product types** -- type definitions
- **Product options** -- variant options (color, size, etc.)
- **Product variants** -- variant management
- **Product variant pricing** -- per-variant pricing
- **Product settings** -- product-related configuration

**Location:** `packages/core/src/lib/product/`, `packages/core/src/lib/product-*/`

---

### 25. Inventory and Warehouse Management

**Description:** Warehouse and stock management with per-product and per-variant quantity tracking.

**Features:**

- **Warehouse CRUD** -- create, list, paginate, get by ID, update, delete warehouses
- **Warehouse inventory** -- view products in a warehouse, bulk-add products to warehouse
- **Stock quantity** -- update product quantity and variant quantity within warehouses

**Location:** `packages/core/src/lib/warehouse/`

---

### 26. Equipment Management

**Description:** Asset/equipment registry with request-based sharing and approval workflow.

**Features:**

- **Equipment CRUD** -- create, list, paginate, update equipment records
- **Equipment sharing requests** -- create sharing requests per organization, list by organization or employee
- **Sharing approval** -- approve or refuse equipment sharing requests
- **Equipment sharing policies** -- manage sharing policy rules

**Location:** `packages/core/src/lib/equipment/`, `packages/core/src/lib/equipment-sharing/`, `packages/core/src/lib/equipment-sharing-policy/`

---

### 27. Knowledge Base / Help Center

**Description:** Hierarchical knowledge base with categories, articles, and author tracking. Provided by the `knowledge-base` plugin.

**Features:**

- **Category management** -- CRUD for tree-structured menu categories, bulk delete
- **Article management** -- CRUD for articles, find by category, bulk delete by category
- **Author management** -- CRUD for article authors, find/delete by article, bulk create

**Location:** `packages/plugins/knowledge-base/src/lib/`

---

### 28. Collaboration (Comments, Mentions, Reactions)

**Description:** Social/collaborative features for discussions, @mentions, and emoji reactions across entities.

**Features:**

- **Comments** -- CRUD for comments attachable to tasks and other entities
- **Mentions** -- @mention functionality, automatically created when comments reference users
- **Reactions** -- emoji reactions on comments/entities with ownership verification on delete
- **Favorites** -- bookmark/favorite functionality for entities
- **Entity subscriptions** -- subscribe to entity updates/notifications

**Location:** `packages/core/src/lib/comment/`, `packages/core/src/lib/mention/`, `packages/core/src/lib/reaction/`, `packages/core/src/lib/favorite/`, `packages/core/src/lib/entity-subscription/`

---

### 29. Email System

**Description:** Multi-tenant email delivery with custom SMTP support, template management, and send history.

**Features:**

- **Email sending** -- SMTP delivery via nodemailer with TLS/STARTTLS normalization; 15+ email types
- **Custom SMTP** -- per-tenant/organization custom SMTP server configuration
- **SMTP validation** -- test SMTP connection settings without saving
- **Email templates** -- CRUD for email templates, find by name/language, MJML/Handlebars preview generation
- **Email history** -- audit trail of all sent emails
- **Broadcast messaging** -- broadcast message delivery

**Location:** `packages/core/src/lib/email-send/`, `packages/core/src/lib/custom-smtp/`, `packages/core/src/lib/email-template/`, `packages/core/src/lib/email-history/`, `packages/core/src/lib/broadcast/`

---

### 30. Tags and Classification

**Description:** Tagging system with hierarchical levels for categorizing entities across the platform.

**Features:**

- **Tag CRUD** -- create, list, update tags
- **Tag levels** -- hierarchical level-based tag filtering
- **Tag types** -- tag type/category definitions

**Location:** `packages/core/src/lib/tags/`, `packages/core/src/lib/tag-type/`

---

### 31. Data Import / Export

**Description:** Organization-scoped data export (to CSV/ZIP) and import (from ZIP) with history tracking.

**Features:**

- **Export all tables** -- export all organization data to CSV, archive to ZIP, stream download
- **Export templates** -- download empty table schemas
- **Export filtered** -- export specific tables by name
- **Import data** -- upload ZIP file, parse CSV data, import with CLEAN or merge mode
- **Import history** -- audit trail of import operations with SUCCESS/FAILED status
- **Import records** -- individual record tracking per import

**Location:** `packages/core/src/lib/export-import/`

---

### 32. Reports and Analytics

**Description:** Report metadata management for configuring which reports are available to organizations.

**Features:**

- **List reports** -- find all available reports filtered by organization
- **Report menu items** -- get report menu configuration for UI navigation
- **Report menu configuration** -- enable/disable specific reports per organization

**Location:** `packages/core/src/lib/reports/`

---

### 33. Dashboard

**Description:** Configurable dashboard widget management with per-user customization.

**Features:**

- **Dashboard CRUD** -- create, list, get by ID, update, delete dashboard configurations

**Location:** `packages/core/src/lib/dashboard/`

---

### 34. Feature Flags

**Description:** Feature toggle system bridging between external Unleash server and internal per-organization enablement.

**Features:**

- **Feature definitions** -- public endpoint returning feature toggle definitions from Unleash
- **Parent features** -- list top-level feature categories
- **Organization features** -- find feature-organization enablement mappings
- **Toggle feature** -- enable/disable a feature for a specific organization

**Location:** `packages/core/src/lib/feature/`

---

### 35. Public Pages

**Description:** Unauthenticated public-facing pages for employees, teams, organizations, and invoices.

**Features:**

- **Public employees** -- list all public employees in an organization (no auth required)
- **Public employee profile** -- view employee by profile link (shareable URL)
- **Public organization pages** -- public organization information
- **Public team pages** -- public team information
- **Public invoice view** -- view invoice via public link

**Location:** `packages/core/src/lib/public-share/`

---

### 36. Activity Logging / Audit

**Description:** Automatic audit trail of entity CRUD operations across the platform. Read-only API (logs created automatically by CQRS event handlers).

**Features:**

- **Activity log query** -- retrieve activity logs with filtering, pagination, sorting
- **API call logging** -- API request/response logging

**Location:** `packages/core/src/lib/activity-log/`, `packages/core/src/lib/api-call-log/`

---

### 37. Integration Framework

**Description:** Core framework for managing third-party service integrations with entity mapping, settings, and tenant-level instances.

**Features:**

- **Integration registry** -- register and manage integration types
- **Integration tenant instances** -- per-tenant integration instances
- **Integration settings** -- per-integration configuration
- **Entity settings** -- per-integration entity synchronization settings
- **Entity mapping** -- mapping between external and internal entities

**Location:** `packages/core/src/lib/integration/`, `packages/core/src/lib/integration-*/`

---

### 38. File Storage

**Description:** Multi-provider file storage system with factory/strategy pattern.

**Features:**

- **Local filesystem** -- default provider using Node.js `fs`
- **AWS S3** -- cloud storage via AWS SDK v3
- **Wasabi S3** -- S3-compatible cloud storage
- **DigitalOcean Spaces** -- S3-compatible cloud storage
- **Cloudinary** -- media management and CDN
- **Per-tenant configuration** -- configurable storage provider per tenant

**Location:** `packages/core/src/lib/core/file-storage/`

---

### 39. Reference Data

**Description:** System-wide reference data and lookup tables.

**Features:**

- **Countries** -- country reference data
- **Currencies** -- currency reference data
- **Languages** -- language reference data
- **Skills** -- skill taxonomy/definitions

**Location:** `packages/core/src/lib/country/`, `packages/core/src/lib/currency/`, `packages/core/src/lib/language/`, `packages/core/src/lib/skills/`

---

### 40. Health and Monitoring

**Description:** Application health checks and system statistics.

**Features:**

- **Health endpoint** -- public `/api/health` endpoint for liveness/readiness checks
- **Global statistics** -- system-wide metrics
- **Rate limiting** -- configurable API rate limiting via throttler

**Location:** `packages/core/src/lib/health/`, `packages/core/src/lib/stats/`, `packages/core/src/lib/throttler/`

---

### 41. Gauzy Cloud Migration

**Description:** Push local tenant/organization/user data to Gauzy Cloud SaaS platform.

**Features:**

- **Tenant migration** -- migrate tenant data to cloud
- **Organization migration** -- migrate organization data
- **User migration** -- migrate user data
- **Role/permission migration** -- migrate roles and permissions

**Location:** `packages/core/src/lib/gauzy-cloud/`

---

## Application: Gauzy Web UI (Angular Frontend)

Angular SPA with 40+ lazy-loaded page modules, Nebular UI framework, Akita state management, and ngx-translate for i18n.

### 1. Authentication

**Description:** Multi-flow authentication UI supporting email/password, magic codes, social OAuth, and workspace selection.

**Features:**

- **Login form** -- email/password authentication
- **Magic login** -- passwordless login via emailed code
- **Workspace login** -- workspace selection after authentication
- **Registration** -- new user account creation with promotional side panel
- **Forgot password** -- password reset request form
- **Reset password** -- set new password from email link
- **Social login buttons** -- Google, Facebook, GitHub, LinkedIn, Microsoft, Twitter, Auth0
- **Email confirmation** -- email verification page
- **Accept invite** -- accept team/org invitation forms (employee and client variants)
- **Accept estimate** -- accept estimate via email link
- **Sign-in success** -- post-sign-in redirect page

**Location:** `packages/ui-auth/src/lib/`, `apps/gauzy/src/app/app.routes.ts`

---

### 2. Onboarding

**Description:** First-time user onboarding wizard guiding through initial setup.

**Features:**

- **Onboarding wizard** -- multi-step setup flow for new users

**Location:** `packages/plugins/onboarding-ui/`

---

### 3. Dashboard

**Description:** Main landing page with tabbed views providing an overview of different business metrics.

**Features:**

- **Time tracking dashboard** -- weekly time chart, member list, tasks, projects, apps usage (default tab)
- **Accounting dashboard** -- income/expenses summary by week
- **HR dashboard** -- employee statistics by month
- **Project management dashboard** -- project overview (requires specific permissions)
- **Teams dashboard** -- daily team view with single date picker

**Location:** `apps/gauzy/src/app/pages/dashboard/`

---

### 4. Employees

**Description:** Comprehensive employee management UI with profile editing, time tracking views, scheduling, and HR functions.

**Features:**

- **Employee list** -- paginated employee directory
- **Employee profile editing** -- tabbed editing: account, networks, rates, projects, contacts, location, hiring, employment, settings
- **Employee invitations** -- manage employee invitations
- **Timesheets** -- daily, weekly, calendar, and approval views
- **Activity tracking** -- screenshots and time-activities sub-views
- **Schedules** -- employee schedule management
- **Appointments** -- weekly appointment management
- **Event types** -- event type definitions
- **Time off** -- leave request management
- **Approvals** -- request approval management
- **Positions** -- job position management
- **Employee levels** -- seniority level management
- **Recurring expenses** -- employee recurring expense tracking

**Location:** `apps/gauzy/src/app/pages/employees/`

---

### 5. Candidates (ATS)

**Description:** Applicant tracking UI with candidate profiles, interview management, and evaluation criteria.

**Features:**

- **Candidate list** -- paginated candidate directory
- **Candidate profile editing** -- tabbed editing: account, rates, tasks, experience, documents, feedbacks, history, location, hiring, employment, interview
- **Candidate invitations** -- manage candidate invitations
- **Interview calendar** -- visual interview scheduling
- **Interview panel** -- interview management interface
- **Interview criteria** -- evaluation criteria configuration
- **Candidate statistics** -- candidate pipeline analytics

**Location:** `apps/gauzy/src/app/pages/candidates/`

---

### 6. Time Tracking

**Description:** Time tracking UI components embedded within the Employees section and Dashboard.

**Features:**

- **Timer** -- start/stop/toggle with project and task selection
- **Time log management** -- manual time entry, edit time log modals, view time log details
- **Timesheet views** -- daily, weekly, calendar, and approval workflows
- **Activity views** -- screenshots gallery, time-activities breakdown
- **Gauzy filters** -- date range picker, employee/project/team/client selectors
- **Web Worker timer** -- 1-second interval timer running in Web Worker for UI thread isolation

**Location:** `packages/ui-core/shared/src/lib/timesheet/`, `packages/ui-core/shared/src/lib/time-tracker/`, `packages/ui-core/core/src/lib/services/time-tracker/`

---

### 7. Tasks

**Description:** Task management UI with multiple views and team/personal filtering.

**Features:**

- **All tasks dashboard** -- all tasks view (default)
- **Team tasks** -- tasks filtered by team
- **My tasks** -- personal task view
- **Task settings** -- per-project task configuration
- **Task dialogs** -- add task dialog, task badge view, task number display
- **Task selectors** -- priority, status, size, type selectors

**Location:** `apps/gauzy/src/app/pages/tasks/`, `packages/ui-core/shared/src/lib/tasks/`

---

### 8. Projects and Sprints

**Description:** Project and sprint management UI within the organization section.

**Features:**

- **Project list** -- project directory
- **Project mutation** -- create/edit project forms
- **Project modules** -- module/epic management with table and mutation forms
- **Sprint settings** -- sprint dialog for agile iteration management

**Location:** `apps/gauzy/src/app/pages/organizations/edit-organization/organization-projects/`, `packages/ui-core/shared/src/lib/project/`, `packages/ui-core/shared/src/lib/project-module/`, `packages/ui-core/shared/src/lib/tasks-sprint-settings-view/`

---

### 9. Goals and OKR

**Description:** Goals and Key Results management UI.

**Features:**

- **Goals list** -- OKR goal management
- **Goal settings** -- goal configuration
- **Goal templates** -- template management
- **Custom units** -- custom measurement unit definitions
- **Level selection** -- goal level selection

**Location:** `apps/gauzy/src/app/pages/goals/`, `packages/ui-core/shared/src/lib/goal/`

---

### 10. Accounting

**Description:** Financial management section with income, expenses, invoicing, and payments.

**Features:**

- **Income management** -- income records with monthly view and mutation dialog
- **Expense management** -- expense records with monthly view, mutation dialog, category selector
- **Recurring expenses** -- recurring expense templates with delete confirmation, history, mutation
- **Invoicing** -- invoice list, create, edit, view detail, received invoices, invoice payments, estimate management (list, create, edit, view), recurring invoices
- **Payments** -- payment records management

**Location:** `apps/gauzy/src/app/pages/accounting/`, `packages/ui-core/shared/src/lib/income/`, `packages/ui-core/shared/src/lib/expenses/`, `packages/ui-core/shared/src/lib/invoice/`

---

### 11. Sales

**Description:** Sales management section with proposals, pipelines, and linked financial modules.

**Features:**

- **Proposals** -- proposal management (via job-proposal-ui plugin)
- **Sales invoices** -- reused invoice module in sales context
- **Sales payments** -- reused payment module in sales context
- **Sales pipelines** -- pipeline management with stage configuration

**Location:** `apps/gauzy/src/app/pages/sales/`

---

### 12. Contacts (CRM)

**Description:** CRM contact management with categorized views and detailed contact profiles.

**Features:**

- **Customers view** -- customer contacts list
- **Clients view** -- client contacts list
- **Leads view** -- lead contacts list
- **Contact detail** -- detailed contact profile view
- **Contact selectors** -- contact and vendor selectors for forms

**Location:** `apps/gauzy/src/app/pages/contacts/`, `packages/ui-core/shared/src/lib/contact-select/`, `packages/ui-core/shared/src/lib/contact-selector/`

---

### 13. Jobs

**Description:** Job management section with plugin-driven dynamic route registration.

**Features:**

- **Employee jobs** -- employee job management (job-employee-ui plugin)
- **Job matching** -- AI-powered job matching (job-matching-ui plugin)
- **Job search** -- job board search (job-search-ui plugin)
- **Proposal templates** -- proposal template management (job-proposal-ui plugin)

**Location:** `apps/gauzy/src/app/pages/jobs/`

---

### 14. Organization Management

**Description:** Internal organization structure and resource management.

**Features:**

- **Equipment registry** -- equipment management
- **Equipment sharing** -- sharing request management
- **Equipment sharing policy** -- policy configuration
- **Product inventory** -- product management with create/edit/view, product types, categories, warehouses, merchants, variant management
- **Tags** -- tag management
- **Organization recurring expenses** -- recurring expense management
- **Help center** -- knowledge base/help center content management
- **Approval policy** -- approval workflow policy configuration
- **Organization documents** -- document management
- **Employment types** -- employment type definitions
- **Vendors** -- vendor management
- **Departments** -- department management
- **Projects** -- project management
- **Teams** -- team management

**Location:** `apps/gauzy/src/app/pages/organizations/edit-organization/`

---

### 15. Reports

**Description:** Comprehensive reporting section with 12+ report types.

**Features:**

- **All reports overview** -- report index/navigation
- **Time and activity report** -- time tracked with activity levels
- **Weekly time report** -- weekly time summary
- **Apps and URLs report** -- application and website usage
- **Manual time edits report** -- manual time entry audit
- **Expenses report** -- expense breakdown
- **Payment report** -- payment tracking
- **Amounts owed report** -- outstanding amounts
- **Weekly time limits** -- time limit compliance (weekly)
- **Daily time limits** -- time limit compliance (daily)
- **Project budgets** -- project budget consumption
- **Client budgets** -- client budget consumption

**Location:** `apps/gauzy/src/app/pages/reports/`, `packages/ui-core/shared/src/lib/report/`

---

### 16. Integrations

**Description:** Integration management section with plugin-driven views for each external service.

**Features:**

- **Integration list** -- browse connected integrations
- **Add new integration** -- integration marketplace/browser
- **Upwork integration** -- Upwork configuration (plugin)
- **HubStaff integration** -- HubStaff configuration (plugin)
- **Make.com integration** -- Make.com configuration (plugin)
- **Zapier integration** -- Zapier configuration (plugin)
- **Gauzy AI integration** -- AI configuration (plugin)
- **GitHub integration** -- GitHub configuration (plugin)
- **ActivePieces integration** -- ActivePieces configuration (plugin)
- **Plugin manager** -- desktop plugin management (from desktop-ui-lib)

**Location:** `apps/gauzy/src/app/pages/integrations/`

---

### 17. User Administration

**Description:** User account administration.

**Features:**

- **User list** -- user directory with permission gating
- **User profile editing** -- edit user details
- **User organization assignments** -- manage which organizations a user belongs to
- **User invitations** -- manage user invitations

**Location:** `apps/gauzy/src/app/pages/users/`

---

### 18. Organization Administration

**Description:** Organization-level administration.

**Features:**

- **Organization list** -- organization directory
- **Organization editing** -- tabbed editing: main info, location, settings (accounting templates)

**Location:** `apps/gauzy/src/app/pages/organizations/`

---

### 19. Settings

**Description:** Platform settings and configuration section.

**Features:**

- **General settings** -- general platform configuration
- **Feature toggles** -- enable/disable features per organization
- **Email history** -- view sent email audit log
- **Email templates** -- email template editor with MJML/Handlebars preview
- **Accounting templates** -- invoice/estimate document template configuration
- **Roles and permissions** -- role-permission matrix management
- **Data import/export** -- export organization data, import from ZIP
- **SMS gateway** -- SMS gateway configuration
- **Custom SMTP** -- per-org SMTP server configuration with connection testing
- **File storage** -- file storage provider configuration
- **Monitoring** -- system monitoring dashboard
- **Danger zone** -- account/data deletion controls

**Location:** `apps/gauzy/src/app/pages/settings/`

---

### 20. Public Pages

**Description:** Unauthenticated public-facing pages for external audiences.

**Features:**

- **Public employee profiles** -- shareable employee pages
- **Public organization pages** -- shareable organization pages
- **Public invoice view** -- view invoices via shared links
- **Workspace actions** -- workspace creation, finding, sign-in for public visitors

**Location:** `packages/plugins/public-layout-ui/`

---

### 21. Legal Pages

**Description:** Legal document pages accessible without authentication.

**Features:**

- **Terms of service** -- legal terms display
- **Privacy policy** -- privacy policy display

**Location:** `packages/plugins/legal-ui/`

---

### 22. Navigation and Layout

**Description:** Application shell, navigation, and layout components.

**Features:**

- **Main navigation menu** -- sidebar menu with section/item registration
- **Settings navigation** -- settings section navigation
- **Dynamic plugin menus** -- plugins can register nav items at runtime
- **Layout variants** -- one-column, two-column, three-column, public layouts
- **Header** -- application header with user menu
- **Footer** -- application footer
- **Sidebar** -- collapsible sidebar navigation
- **User menu** -- profile/logout dropdown

**Location:** `packages/ui-core/core/src/lib/components/`, `packages/ui-core/theme/src/lib/`

---

### 23. Internationalization (i18n)

**Description:** Multi-language support across the frontend application.

**Features:**

- **Translation loading** -- HTTP-based JSON translation file loading
- **Language switching** -- runtime language change
- **Custom translation compiler** -- custom Handlebars-style compilation
- **Missing translation handling** -- graceful fallback for missing translations
- **Language selector** -- UI component for language selection

**Location:** `packages/ui-core/i18n/src/lib/`, `packages/ui-core/shared/src/lib/language/`

---

### 24. Theming

**Description:** Visual theme management with dark/light mode support.

**Features:**

- **Gauzy theme** -- default theme
- **Material theme** -- Material Design theme
- **Theme switching** -- runtime theme change
- **Custom icon sets** -- custom icon registration

**Location:** `packages/ui-core/theme/src/lib/`

---

## Application: Desktop (Electron Full App)

Full Electron desktop application bundling Angular UI + embedded NestJS API + local SQLite DB. Provides the complete Gauzy platform experience locally.

### 1. Time Tracking and Timer

**Description:** Core time tracking with 1-second tick loops, timer state management, and always-on floating widget.

**Features:**

- **Timer start/stop/toggle** -- control time tracking sessions with project/task association
- **1-second tick loop** -- `setInterval` for live duration counting
- **Timer status** -- real-time state queries via IPC and API
- **Always-on timer widget** -- persistent overlay window showing current session duration
- **Timer change dialog** -- switch project/task mid-session
- **Organization selector** -- switch organizations within timer context
- **Task selection** -- browse and select tasks for tracking with paginated lists
- **Stop-on-exit confirmation** -- prevents accidental quit while timer runs

**Location:** `packages/desktop-lib/src/lib/desktop-timer.ts`, `packages/desktop-ui-lib/src/lib/time-tracker/`, `packages/desktop-ui-lib/src/lib/always-on/`

---

### 2. Activity Monitoring

**Description:** Global OS-level keyboard/mouse tracking, active window detection, and idle/AFK detection.

**Features:**

- **Keyboard/mouse hook** -- global input event capture via `uiohook-napi` native addon
- **Activity event counting** -- per-second keyboard/mouse event aggregation
- **Activity pool** -- rolling window of activity data for percentage calculations
- **Active window detection** -- track foreground application
- **OS inactivity / AFK detection** -- detect idle states
- **Tracking sleep strategies** -- configurable behavior when system sleeps (always track, controlled, never track, remote control)

**Location:** `packages/desktop-activity/src/lib/`, `packages/desktop-lib/src/lib/desktop-active-window.ts`, `packages/desktop-lib/src/lib/desktop-os-inactivity-handler.ts`

---

### 3. Screenshot Capture

**Description:** Multi-monitor screenshot capture with notification overlay.

**Features:**

- **Multi-monitor screenshot** -- cross-platform screen capture via `screenshot-desktop`
- **Capture notification** -- overlay notification when screenshot is taken
- **Screenshot scheduling** -- configurable automatic capture intervals
- **Sound notification** -- audio feedback on capture

**Location:** `packages/desktop-lib/src/lib/desktop-screenshot.ts`, `packages/desktop-ui-lib/src/lib/screen-capture/`, `packages/desktop-window/src/lib/screen-capture-notification.ts`

---

### 4. Offline Data Storage and Synchronization

**Description:** Multi-database local storage with Knex migrations, DAO/service/transaction layers, and online/offline mode management.

**Features:**

- **Multi-database provider** -- factory pattern supporting better-sqlite3, SQLite, PostgreSQL, MySQL
- **Knex migration system** -- 40+ migration files for local schema evolution
- **DAO layer** -- data access objects for 11 entity types (client, interval, keyboard/mouse activity, project, queue, screenshot, tag, task, timer, user)
- **Offline mode handler** -- manage online/offline state transitions
- **Offline sync UI** -- synchronization status display

**Location:** `packages/desktop-lib/src/lib/offline/`, `packages/desktop-ui-lib/src/lib/offline-sync/`

---

### 5. Task Queue System

**Description:** Persistent task queues with SQLite-backed storage, retry policies, and online/offline awareness.

**Features:**

- **Persistent queues** -- `better-queue` + SQLite for reliable task delivery (6 queue types: timer, timeslot, screenshot -- each with primary + retry)
- **Retry policy** -- configurable max retries (20) and retry delay (15s)
- **Online/offline awareness** -- queue pause/resume based on network connectivity

**Location:** `packages/desktop-activity/src/lib/desktop-queue.ts`, `packages/desktop-activity/src/lib/queue-store.ts`

---

### 6. Connectivity Monitoring

**Description:** Periodic connectivity probes for internet, API server, and ActivityWatch availability.

**Features:**

- **Internet connectivity** -- periodic probes using `undici` with configurable timeouts
- **API server connectivity** -- check if Gauzy API server is reachable
- **ActivityWatch connectivity** -- verify ActivityWatch instance availability

**Location:** `packages/desktop-lib/src/lib/states/concretes/`

---

### 7. ActivityWatch Integration

**Description:** Integration with the ActivityWatch time-tracking tool for browser and window tracking.

**Features:**

- **ActivityWatch service** -- core integration with ActivityWatch API
- **AFK service** -- idle/away detection via ActivityWatch
- **Browser watchers** -- Chrome, Edge, Firefox activity tracking
- **Window watcher** -- active window tracking
- **Event adapter** -- converts ActivityWatch events to Gauzy format

**Location:** `packages/desktop-lib/src/lib/integrations/activity-watch/`, `packages/desktop-ui-lib/src/lib/integrations/activity-watch/`

---

### 8. Application Setup and Configuration

**Description:** First-run setup wizard, settings panel, and persistent configuration management.

**Features:**

- **Setup wizard** -- initial configuration for server connection, database type, port selection
- **Settings panel** -- comprehensive application settings
- **SSL configuration** -- SSL/TLS settings for secure connections
- **Database connection check** -- validate connectivity from settings
- **Local store** -- persistent configuration via `electron-store`

**Location:** `packages/desktop-ui-lib/src/lib/setup/`, `packages/desktop-ui-lib/src/lib/settings/`, `packages/desktop-lib/src/lib/desktop-store.ts`

---

### 9. Authentication

**Description:** Desktop-specific authentication flows including magic login, workspace login, and social OAuth.

**Features:**

- **Email/password login** -- standard authentication
- **Magic login** -- passwordless via magic link/code
- **Workspace login** -- workspace-specific login flow
- **Social OAuth** -- Google and LinkedIn OAuth popup windows
- **Auth guards** -- route protection for authenticated/unauthenticated states
- **Token refresh** -- automatic JWT token refresh

**Location:** `packages/desktop-ui-lib/src/lib/login/`, `packages/desktop-ui-lib/src/lib/auth/`

---

### 10. Window Management

**Description:** Electron window lifecycle management with 12+ specialized window types.

**Features:**

- **Main Gauzy window** -- primary application window
- **Time tracker window** -- dedicated time tracking interface
- **Settings window** -- configuration window
- **Setup window** -- initial setup wizard window
- **Updater window** -- auto-update progress display
- **Image viewer window** -- screenshot viewing
- **About dialog** -- version/attribution info
- **Auth window** -- authentication window
- **Server window** -- server management
- **Splash screen** -- loading/startup screen
- **Always-on overlay** -- persistent mini timer widget
- **Screen capture notification** -- screenshot notification overlay
- **Plugin marketplace window** -- plugin browsing
- **Single-instance enforcement** -- prevents multiple app instances

**Location:** `packages/desktop-window/src/lib/`

---

### 11. System Tray and Menu

**Description:** System tray icon and native application menu with i18n support.

**Features:**

- **System tray icon** -- persistent tray icon with context menu
- **Tray icon state** -- active/gray icon based on timer state
- **Application menu** -- native macOS/Windows/Linux menu bar
- **Menu i18n** -- dynamically translated menu items

**Location:** `packages/desktop-lib/src/lib/desktop-tray.ts`, `packages/desktop-lib/src/lib/desktop-menu.ts`

---

### 12. Auto-Update System

**Description:** Application update checking, downloading, and installation from multiple CDN sources.

**Features:**

- **Auto-updater** -- `electron-updater` integration
- **CDN update sources** -- DigitalOcean CDN and GitHub releases
- **Local update** -- file-based update for local deployments
- **Update server** -- local update distribution server
- **Updater UI** -- update progress display and restart prompt

**Location:** `packages/desktop-lib/src/lib/desktop-updater.ts`, `packages/desktop-lib/src/lib/strategies/`, `packages/desktop-ui-lib/src/lib/updater/`

---

### 13. Plugin System and Marketplace

**Description:** Desktop plugin ecosystem with download, installation, marketplace, subscriptions, and billing.

**Features:**

- **Plugin manager** -- download, install, update, remove plugins
- **Plugin metadata** -- SQLite-backed metadata persistence
- **Plugin event system** -- EventEmitter-based lifecycle events
- **Download strategies** -- CDN, npm, Gauzy source download options
- **Lazy loader** -- dynamic plugin loading
- **Marketplace UI** -- browsing, filtering, detail views, upload
- **Plugin subscriptions** -- subscription plans, billing, plan comparison
- **Plugin user management** -- user assignment/revocation
- **Plugin settings** -- per-plugin configuration

**Location:** `packages/desktop-lib/src/lib/plugin-system/`, `packages/desktop-ui-lib/src/lib/settings/plugins/`

---

### 14. Recap / Activity Summary

**Description:** Weekly and monthly activity summary views with charts and auto-refresh.

**Features:**

- **Weekly recap** -- weekly activity summary with state management
- **Monthly recap** -- monthly activity summary
- **Activity breakdown** -- per-activity/project/task views
- **Time tracking charts** -- visual activity charts
- **Filtering** -- date/project/task filtering
- **Auto-refresh** -- periodic data refresh

**Location:** `packages/desktop-ui-lib/src/lib/recap/`

---

### 15. Embedded Server Management

**Description:** Embedded NestJS API server lifecycle management within Electron.

**Features:**

- **Server lifecycle** -- start/stop embedded API via `child_process.fork()`
- **Server factory** -- create appropriate server configurations
- **Child process management** -- spawn and manage with timeout guards
- **Reverse proxy** -- local proxy for API routing
- **SSL factory** -- SSL certificate management
- **Static server** -- serve static files locally

**Location:** `packages/desktop-lib/src/lib/desktop-server.ts`, `packages/desktop-lib/src/lib/server/`

---

### 16. Error Handling and Logging

**Description:** Error type hierarchy, event-based error broadcasting, and structured file logging.

**Features:**

- **Error type hierarchy** -- base, app, and UI error classes
- **Error event manager** -- EventEmitter-based error broadcasting
- **Error report submission** -- automatic GitHub issue creation
- **Sentry integration** -- error tracking and performance monitoring
- **File logging** -- structured file-based logging via `electron-log`

**Location:** `packages/desktop-lib/src/lib/error-handler/`, `packages/desktop-core/src/lib/logger/`

---

### 17. Power and Lifecycle Management

**Description:** System power state monitoring and application lifecycle management.

**Features:**

- **Power monitor** -- handles suspend/resume/lock/unlock events
- **Launch at startup** -- auto-launch on OS login
- **Minimize on startup** -- launch in minimized/hidden state
- **Before-quit handler** -- stop timer, kill child processes, cleanup
- **App restart** -- relaunch after configuration changes

**Location:** `packages/desktop-lib/src/lib/desktop-power-manager.ts`

---

### 18. Internationalization and Theming

**Description:** Language and visual theme management for desktop apps.

**Features:**

- **Translation loading** -- JSON-based translation files
- **Language preference** -- per-user language setting
- **Language interceptor** -- HTTP interceptor injecting Accept-Language headers
- **Theme management** -- dark/light/system theme detection and switching
- **Native theme listener** -- responds to OS theme changes
- **Theme selector UI** -- theme switching component

**Location:** `packages/desktop-lib/src/lib/translation/`, `packages/desktop-lib/src/lib/desktop-theme-listener.ts`, `packages/desktop-ui-lib/src/lib/theme-selector/`

---

### 19. Notifications

**Description:** Multi-channel notification system for desktop.

**Features:**

- **Native OS notifications** -- Electron `Notification` API
- **In-app toast notifications** -- toastr-based notifications
- **Notification service** -- abstraction layer over notification types

**Location:** `packages/desktop-lib/src/lib/desktop-notifier.ts`, `packages/desktop-ui-lib/src/lib/services/notification.service.ts`

---

## Application: Desktop Timer (Electron Timer App)

Focused Electron app for time and activity tracking with screenshots. Shares most functional areas with the Desktop app but without the full Gauzy web UI or embedded server. Notable differences:

- **No embedded full Gauzy UI** -- only the timer/tracking interface
- **10 HTTP interceptors** (vs. 6 in web app) -- adds server error, unauthorized, timeout, organization, activity-watch interceptors
- **Same core tracking areas** -- time tracking, activity monitoring, screenshot capture, offline sync, task queues, connectivity monitoring, ActivityWatch integration, plugin system

**Location:** `apps/desktop-timer/src/`

---

## Application: Agent (Electron Agent App)

Next-generation tracking agent with a cleaner modular architecture (`InitApplication()` pattern vs. monolithic `index.ts`). Notable unique features:

- **Agent dashboard** -- dedicated dashboard UI showing activity sync status with detail modals
- **Log viewer** -- application log viewing with filtering
- **Sync audit** -- audit trail of API synchronization operations
- **Pull/push activity workers** -- background workers for bidirectional activity data sync
- **Modular initialization** -- `InitApplication()` factory pattern for cleaner startup

**Location:** `apps/agent/src/`, `packages/desktop-ui-lib/src/lib/agent-dashboard/`

---

## Application: MCP Server

Model Context Protocol service enabling AI assistant (Claude, etc.) integration with the Gauzy platform via JSON-RPC 2.0.

### 1. AI Tool Modules

**Description:** 27 tool modules exposing ~324 individual MCP tools for AI agent use across all major platform domains.

**Features:**

- **Authentication tools** (7) -- login, logout, auth status, token refresh, session info, session cleanup
- **Task management tools** (16) -- CRUD, my/team/employee tasks, bulk operations, statistics, assign/unassign
- **Employee management tools** (15) -- CRUD, working/current employee, organization members, statistics, bulk operations
- **Project management tools** (15) -- CRUD, by employee/my projects, statistics, bulk operations, assign/unassign
- **Timer tools** (3) -- status, start, stop
- **Daily plan tools** (17) -- CRUD, my/team/employee/task plans, add/remove tasks, statistics, bulk operations
- **Organization contact tools** (17) -- CRUD, by employee, statistics, assign/unassign, invite contact
- **Invoice tools** (14) -- CRUD, action updates, estimate status, send email, download PDF, generate link
- **Expense tools** (9) -- CRUD, my expenses, by employee, expense categories
- **Income tools** (8) -- CRUD, my income, pagination
- **Payment tools** (14) -- CRUD, status updates, by invoice/client, process, refund, overdue, search
- **Goal tools** (12) -- CRUD, progress, my/team goals, statistics, alignment, templates
- **Key result tools** (12) -- CRUD, progress, by goal, my key results, updates, statistics
- **Deal tools** (15) -- CRUD, stage updates, by client, statistics, properties, pipeline, search
- **Pipeline tools** (8) -- CRUD, stage management
- **Candidate tools** (15) -- CRUD, status, rating, by position, skills, experience, education
- **Product tools** (13) -- CRUD, translated products, gallery/featured images
- **Product category tools** (5) -- CRUD, products by category
- **Merchant tools** (14) -- CRUD, archive/restore, search, statistics, bulk operations
- **Warehouse tools** (5) -- CRUD
- **Equipment tools** (16) -- CRUD, status, assign/unassign, sharing requests, search
- **Time off tools** (20) -- request CRUD, approve/deny/cancel, policy CRUD, balance, statistics
- **Comment tools** (15) -- CRUD, by entity, replies, by task/project/goal, search, recent
- **Activity log tools** (12) -- list, by entity/user, my logs, recent, statistics, search, timeline
- **Employee award tools** (12) -- CRUD, by employee/year, statistics, bulk operations
- **Skills tools** (10) -- CRUD, assign/remove to employee, by employee, search, bulk create
- **Report tools** (4) -- list, categories, menu items, update menu
- **Diagnostics tools** (3) -- test connection, server info, test capabilities

**Location:** `packages/mcp-server/src/lib/tools/`

---

### 2. Transport Layer

**Description:** Three transport implementations for MCP communication with automatic detection.

**Features:**

- **Stdio transport** -- stdin/stdout for Claude Desktop / direct CLI usage
- **HTTP transport** -- REST + SSE (port 3001) for web-based clients
- **WebSocket transport** -- bidirectional JSON-RPC 2.0 (port 3002) with compression and heartbeat
- **Transport factory** -- auto-detects best transport based on environment

**Location:** `packages/mcp-server/src/lib/transports/`

---

### 3. Session Management

**Description:** In-memory session store with security features and metrics.

**Features:**

- **Session lifecycle** -- create, destroy, invalidate per-user, cleanup expired
- **Connection tracking** -- multiple connections per session
- **Security** -- IP binding, user-agent binding, concurrent session limits, session rotation
- **Metrics** -- session/connection counts, memory usage, cleanup statistics
- **Periodic cleanup** -- configurable interval for expired session removal

**Location:** `packages/mcp-server/src/lib/session/`

---

### 4. Authentication

**Description:** MCP-side authentication with JWT token lifecycle management and API client.

**Features:**

- **Login flow** -- email/password login via Gauzy API with user context resolution
- **Token lifecycle** -- JWT storage, expiry calculation, automatic refresh
- **Auto-login** -- optional auto-authentication from environment credentials
- **API client** -- Axios singleton with automatic Bearer token injection and 401 retry

**Location:** `packages/mcp-server/src/lib/common/auth-manager.ts`, `packages/mcp-server/src/lib/common/api-client.ts`

---

## Application: MCP Auth

Dedicated OAuth2 authorization server (port 3003) for MCP client authentication, implementing RFCs 6749, 7517, 7591, 7662, 8414.

**Features:**

- **Authorization Code Flow with PKCE** -- consent and token exchange
- **Client Credentials Grant** -- machine-to-machine token issuance
- **Refresh Token Grant** -- token renewal
- **Dynamic Client Registration** (RFC 7591) -- runtime client registration
- **Token Introspection** (RFC 7662) -- token validation
- **UserInfo Endpoint** -- user profile retrieval
- **JWKS Endpoint** -- JSON Web Key Set for token verification
- **Server Metadata** (RFC 8414) -- discovery endpoint
- **Interactive Login Form** -- web-based authentication
- **CSRF Protection** -- double-submit cookie pattern
- **User authentication** -- validates against Gauzy database
- **User info mapping** -- transforms Gauzy user entities into OAuth2 claims

**Location:** `apps/mcp-auth/src/`, `packages/auth/src/lib/mcp/`

---

## Backend Plugins (21)

### 1. Work Management Integrations

**integration-github** -- Bidirectional GitHub integration for issue/task synchronization. 7 controllers: app installation/OAuth, sync, Octokit API, Probot webhooks (installation.deleted, issues.opened/edited/labeled/unlabeled), authorization, repository mapping.

**integration-hubstaff** -- Pulls organizations, projects, time slots, screenshots from HubStaff REST API v2. 2 controllers: data sync + OAuth2 callback.

**integration-upwork** -- Imports Upwork contracts, work diaries, reports, financial transactions via OAuth 1.0a. 2 controllers: data sync + OAuth callback. 5 services for reports, jobs, offers, transactions.

**integration-jira** -- Atlassian Connect app receiving Jira webhooks (issue CRUD, installation lifecycle). Dynamic controller factory. Serves `/atlassian-connect.json` descriptor.

**integration-wakatime** -- WakaTime-compatible API endpoint (`/v1/users/current/wakatime`) receiving IDE heartbeats. 1 controller: summaries, bulk heartbeats, single heartbeat.

**Location:** `packages/plugins/integration-github/`, `packages/plugins/integration-hubstaff/`, `packages/plugins/integration-upwork/`, `packages/plugins/integration-jira/`, `packages/plugins/integration-wakatime/`

---

### 2. AI Integration

**integration-ai** -- Integrates with external Gauzy AI microservice via Apollo GraphQL for job matching, employee search, screenshot analysis (work-relatedness classification). 1 controller + 3 services.

**Location:** `packages/plugins/integration-ai/`

---

### 3. Automation Platform Integrations

**integration-zapier** -- Gauzy as OAuth2 provider for Zapier. Webhook subscription management, event push (timer start/stop). 3 controllers + 2 services.

**integration-make-com** -- Gauzy as OAuth2 provider for Make.com. Timer event push to Make.com webhooks. 2 controllers + 3 services.

**integration-activepieces** -- ActivePieces automation platform connection management with MCP server management. 3 controllers + 2 services.

**Location:** `packages/plugins/integration-zapier/`, `packages/plugins/integration-make-com/`, `packages/plugins/integration-activepieces/`

---

### 4. Job Management

**job-proposal** -- Manages job proposals and reusable proposal templates. 2 controllers + 3 services.

**job-search** -- Employee job searches, job presets, categories, occupations. 5 controllers + 5 services.

**Location:** `packages/plugins/job-proposal/`, `packages/plugins/job-search/`

---

### 5. Analytics and Monitoring

**jitsu-analytics** -- Global TypeORM entity subscriber pushing ALL entity CRUD events to Jitsu for analytics. No controllers (subscriber-based). Multi-tenant support.

**posthog** -- Product analytics middleware capturing every API request event. No controllers (middleware-based). Multi-tenant client caching.

**sentry-tracing** -- Error tracking and performance monitoring via Sentry. No controllers (interceptor/middleware-based). Global request and GraphQL error capture.

**Location:** `packages/plugins/jitsu-analytics/`, `packages/plugins/posthog/`, `packages/plugins/sentry-tracing/`

---

### 6. Content Management

**changelog** -- Platform release notes/changelog entries. Public read, authenticated create/update. 1 controller + 2 services.

**product-reviews** -- Product review entity (scaffold/early-stage plugin). No controllers or services yet. Demonstrates GraphQL schema extension.

**Location:** `packages/plugins/changelog/`, `packages/plugins/product-reviews/`

---

### 7. Media Capture

**videos** -- Video recordings associated with time tracking sessions. Full CQRS with file upload. 1 controller. `TIME_TRACKER` permission.

**camshot** -- Webcam snapshots during time tracking. CQRS with file upload and Jimp thumbnail generation. 1 controller. `TIME_TRACKER` permission.

**soundshot** -- Audio recordings during time tracking. CQRS with file upload. 1 controller. `TIME_TRACKER` permission.

**Location:** `packages/plugins/videos/`, `packages/plugins/camshot/`, `packages/plugins/soundshot/`

---

### 8. Plugin Marketplace / Registry

**registry** -- Full plugin marketplace system. 20 controllers covering: plugin browsing/search, management, versioning, categorization, tagging, activation, installation, settings, source code, security scanning, tenant configuration, user assignment, subscriptions, subscription plans, access control, subscription analytics, usage analytics, billing. 14 services.

**Location:** `packages/plugins/registry/`

---

## Frontend Plugins (17)

| Plugin | Purpose |
|--------|---------|
| `integration-github-ui` | GitHub integration configuration UI |
| `integration-hubstaff-ui` | HubStaff integration configuration UI |
| `integration-upwork-ui` | Upwork integration setup and transaction management UI |
| `integration-ai-ui` | Gauzy AI integration configuration and analysis results UI |
| `integration-zapier-ui` | Zapier integration setup UI |
| `integration-make-com-ui` | Make.com integration configuration UI |
| `integration-activepieces-ui` | ActivePieces integration UI |
| `job-employee-ui` | Employee job management UI |
| `job-matching-ui` | AI-powered job matching views UI |
| `job-search-ui` | Job board search UI |
| `job-proposal-ui` | Proposal and proposal template management UI |
| `legal-ui` | Legal documents (terms of service, privacy policy) |
| `maintenance-ui` | Maintenance mode / server-down page |
| `onboarding-ui` | First-time user onboarding wizard |
| `public-layout-ui` | Public pages (workspace actions, sign-in, workspace create/find) |
| `posthog-ui` | PostHog analytics dashboards and tracking directive |
| `videos-ui` | Video recording management UI |

**Location:** `packages/plugins/*-ui/`
