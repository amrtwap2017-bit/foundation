# Repository Structure v2.0

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | CTO |
| Status | Draft |
| Classification | Internal Engineering Confidential |
| Dependencies | 10-DOMAIN-DRIVEN-DESIGN, 11-ENTERPRISE-ARCHITECTURE, 12-BACKEND-ARCHITECTURE, 15-FRONTEND-ARCHITECTURE, 17-STARTUP-DEVOPS |
| Predecessor | Phase 11 -- Engineering Management v1.0 (Section 02.1) |

## Document Purpose

The repository structure mirrors the Triangle Black Pyramid: business documents at the top, architecture in the middle, code at the bottom. Every folder traces to a document. Every document traces to a business capability.

This document serves three purposes. First, it defines the complete file and folder structure of the Triangle Black monorepo, ensuring that every engineer knows where every file belongs and why it is there. Second, it establishes the traceability chain from documentation to code, so that any line of code can be traced back to a business requirement through a bounded context and a documentation file. Third, it defines the naming conventions that govern every file, directory, variable, and endpoint in the system, ensuring consistency across the entire codebase.

A repository without a defined structure becomes a landfill of files. Every engineer puts things where they feel like putting them, and over time the structure reflects the history of who worked on what rather than the logical organization of the system. This document prevents that outcome by establishing the structure before the first feature is built.

---

## Documentation Repository

The /docs directory contains the complete v2 documentation hierarchy. These documents are the single source of truth for every architectural, business, and operational decision in the Triangle Black Digital Ecosystem. The numbering system (00 through 20) enforces a reading order and a dependency chain.

```
/docs
  00-MASTER-CONTEXT.md          -- The Brain: single source of truth, index, traceability matrix
  01-EXECUTIVE-SUMMARY.md       -- Company overview, purpose, vision, market positioning
  02-REVENUE-ARCHITECTURE.md    -- How Triangle Black makes money: revenue streams, pricing, margins
  03-CLIENT-JOURNEY.md          -- Full client lifecycle from discovery to referral
  04-BUSINESS-CAPABILITY-MAP.md -- Enterprise capability model: what the business must be able to do
  05-OPERATIONAL-WORKFLOWS.md   -- How Triangle Black operates: step-by-step workflow definitions
  06-HOSPITALITY-KNOWLEDGE.md   -- Domain expertise: industry knowledge for future AI capabilities
  07-UBIQUITOUS-LANGUAGE.md     -- Shared vocabulary: every term defined once, used consistently
  08-BUSINESS-RULES.md          -- Domain rules with traceability to code-level enforcement
  09-PRODUCT-STRATEGY.md        -- V1 features justified by business objectives and client needs
  10-DOMAIN-DRIVEN-DESIGN.md    -- Bounded contexts, aggregates, entities, value objects
  11-ENTERPRISE-ARCHITECTURE.md -- System architecture, C4 diagrams, ADRs, technology decisions
  12-BACKEND-ARCHITECTURE.md    -- NestJS, modules, services, CQRS, event-driven patterns
  13-DATABASE-ARCHITECTURE.md   -- PostgreSQL, tables, indexes, RLS, migrations
  14-API-ARCHITECTURE.md        -- REST endpoints, standards, authentication, error handling
  15-FRONTEND-ARCHITECTURE.md   -- Next.js, components, layouts, state management, i18n
  16-AI-ARCHITECTURE.md         -- AI strategy, knowledge base, agent design, roadmap
  17-STARTUP-DEVOPS.md          -- Phased infrastructure: Docker, CI/CD, monitoring, scaling
  18-EXECUTIVE-INTELLIGENCE.md  -- CEO dashboard, decision support system, alert framework
  19-ENGINEERING-MANAGEMENT.md  -- Git, PR, testing, onboarding, security, release strategy
  20-REPOSITORY-STRUCTURE.md    -- This document: file structure, traceability, naming conventions
```

DOCUMENTATION HIERARCHY LOGIC:

Documents 00 through 09 form the Business Layer. They define what Triangle Black is, what it does, and what it must achieve. No code is written without a requirement that traces back to one of these documents.

Documents 10 through 17 form the Architecture Layer. They define how the system will be built to satisfy the business requirements. No code is written without a design that traces back to one of these documents.

Documents 18 through 20 form the Operations Layer. They define how the team works, how decisions are made, and how the codebase is organized. Every engineering practice traces back to the standards defined in these documents.

---

## Application Repository

The /apps directory contains all application code. Each subdirectory is a deployable application with its own package.json, build configuration, and test suite. Applications communicate through the shared types defined in /packages/types and through the API contracts defined in 14-API-ARCHITECTURE.

### /apps/web -- Next.js Frontend

```
/apps/web                          -- Next.js operations platform (App Router)
  /src
    /app                          -- App Router pages
      /(public)                   -- Public website pages
        /page.tsx                 -- Landing page
        /layout.tsx               -- Public layout (header, footer)
        /about/page.tsx           -- About Triangle Black
        /services/page.tsx        -- Service offerings
        /contact/page.tsx         -- Contact form
      /(dashboard)                -- Authenticated dashboard (requires login)
        /layout.tsx               -- Dashboard layout (sidebar, header, auth guard)
        /page.tsx                 -- Dashboard home (redirects to default view)
        /crm/                     -- CRM module
          /page.tsx               -- CRM dashboard
          /leads/page.tsx         -- Leads list
          /leads/[id]/page.tsx    -- Lead detail
          /accounts/page.tsx      -- Accounts (client companies)
          /accounts/[id]/page.tsx -- Account detail
          /opportunities/page.tsx -- Opportunities pipeline
          /opportunities/[id]/page.tsx -- Opportunity detail
        /projects/                -- Projects module
          /page.tsx               -- Projects list
          /projects/[id]/page.tsx -- Project detail
          /projects/[id]/timeline/page.tsx -- Project timeline/milestones
          /projects/[id]/tasks/page.tsx -- Project tasks
          /projects/[id]/files/page.tsx -- Project file management
        /quotations/              -- Quotations module
          /page.tsx               -- Quotations list
          /quotations/new/page.tsx -- Create quotation
          /quotations/[id]/page.tsx -- Quotation detail/editor
          /rfq/page.tsx           -- Requests for quotation
        /procurement/             -- Procurement module
          /page.tsx               -- Procurement dashboard
          /suppliers/page.tsx     -- Supplier management
          /purchase-orders/page.tsx -- Purchase orders
        /intelligence/            -- Executive dashboard
          /page.tsx               -- Executive overview (default)
          /pipeline/page.tsx      -- Pipeline analytics
          /projects-health/page.tsx -- Project portfolio
          /clients/page.tsx       -- Client health
          /financial/page.tsx     -- Financial overview
        /admin/                   -- Administration
          /page.tsx               -- Admin dashboard
          /users/page.tsx         -- User management
          /roles/page.tsx         -- Role and permission management
          /settings/page.tsx      -- System settings
          /audit-log/page.tsx     -- Audit trail
      /portal/                    -- Client portal (separate layout, separate auth)
        /layout.tsx               -- Portal layout (branded, limited nav)
        /page.tsx                 -- Portal home
        /projects/page.tsx        -- Client's projects
        /projects/[id]/page.tsx   -- Project progress view
        /quotations/page.tsx      -- Quotation review
        /invoices/page.tsx        -- Invoice history
        /documents/page.tsx       -- Shared documents
    /components                   -- Shared components
      /ui                        -- shadcn/ui base components (Button, Input, Dialog, etc.)
      /crm                       -- CRM-specific components (LeadCard, PipelineStage, etc.)
      /projects                  -- Project-specific components (MilestoneTimeline, TaskBoard, etc.)
      /quotations                -- Quotation-specific components (BOQEditor, LineItemRow, etc.)
      /portal                    -- Portal-specific components (ProgressCard, InvoiceViewer, etc.)
      /charts                    -- Chart components (RevenueChart, MarginBarChart, etc.)
      /layout                    -- Layout components (Sidebar, Header, Breadcrumb, etc.)
      /forms                     -- Reusable form components (SearchInput, DateRangePicker, etc.)
      /feedback                  -- Feedback components (EmptyState, ErrorState, LoadingSkeleton)
    /lib                         -- Utilities, helpers, constants
      /api.ts                    -- API client (axios/fetch wrapper with auth)
      /query-keys.ts             -- TanStack Query key factory
      /utils.ts                  -- General utility functions
      /formatters.ts             -- Date, currency, number formatters
      /constants.ts              -- Application-wide constants
      /validators.ts             -- Client-side validation schemas (zod)
    /hooks                       -- Custom React hooks
      /use-auth.ts               -- Authentication hook
      /use-pagination.ts         -- Pagination hook
      /use-debounce.ts           -- Debounce hook
      /use-confirm.ts            -- Confirmation dialog hook
    /types                       -- TypeScript type definitions
      /api.ts                    -- API response types (generated from OpenAPI)
      /domain.ts                 -- Domain-specific types
      /ui.ts                     -- UI-specific types
    /styles                      -- Global styles, Tailwind config
      /globals.css               -- Global CSS variables and base styles
      /tailwind.config.ts        -- Tailwind CSS configuration
    /i18n                        -- Internationalization
      /en.json                   -- English translations
      /ar.json                   -- Arabic translations
      /config.ts                 -- i18n configuration (next-intl)
  /public                        -- Static assets
    /images/                     -- Company logos, icons, placeholder images
    /fonts/                      -- Arabic and Latin fonts
  next.config.ts
  tailwind.config.ts
  tsconfig.json
  postcss.config.js
  package.json
```

### /apps/api -- NestJS Backend

```
/apps/api                          -- NestJS backend application
  /src
    /modules
      /auth                       -- Authentication and authorization
        /auth.module.ts
        /auth.controller.ts
        /auth.service.ts
        /strategies/
          /jwt.strategy.ts
          /local.strategy.ts
          /api-key.strategy.ts
        /guards/
          /jwt-auth.guard.ts
          /api-key.guard.ts
          /roles.guard.ts
        /decorators/
          /current-user.decorator.ts
          /roles.decorator.ts
        /dto/
          /login.dto.ts
          /register.dto.ts
          /refresh-token.dto.ts
      /sales                      -- Sales context (CRM: leads, opportunities, accounts)
        /sales.module.ts
        /commands/
          /create-lead.command.ts
          /convert-to-opportunity.command.ts
          /close-opportunity.command.ts
        /queries/
          /get-pipeline.query.ts
          /get-opportunity-detail.query.ts
        /command-handlers/
          /create-lead.handler.ts
          /convert-to-opportunity.handler.ts
          /close-opportunity.handler.ts
        /query-handlers/
          /get-pipeline.handler.ts
          /get-opportunity-detail.handler.ts
        /controllers/
          /leads.controller.ts
          /opportunities.controller.ts
          /accounts.controller.ts
        /dto/
        /entities/
        /repositories/
        /domain-services/
      /quotation                  -- Quotation context (RFQ, BOQ, quotations, approvals)
        /quotation.module.ts
        /commands/
          /create-quotation.command.ts
          /add-boq-item.command.ts
          /submit-for-approval.command.ts
          /approve-quotation.command.ts
          /convert-to-project.command.ts
        /queries/
          /get-quotation.query.ts
          /get-boq-summary.query.ts
        /command-handlers/
        /query-handlers/
        /controllers/
          /quotations.controller.ts
          /rfq.controller.ts
        /dto/
        /entities/
          /quotation.entity.ts
          /quotation-item.entity.ts
          /boq.entity.ts
        /repositories/
        /domain-services/
          /quotation-pricing.service.ts
          /quotation-state-machine.service.ts
      /project                    -- Project context (projects, milestones, tasks, files)
        /project.module.ts
        /commands/
          /create-project.command.ts
          /update-milestone.command.ts
          /complete-task.command.ts
          /create-variation-order.command.ts
        /queries/
          /get-projects.query.ts
          /get-project-detail.query.ts
          /get-project-profitability.query.ts
        /command-handlers/
        /query-handlers/
        /controllers/
          /projects.controller.ts
          /milestones.controller.ts
          /tasks.controller.ts
          /files.controller.ts
        /dto/
        /entities/
          /project.entity.ts
          /milestone.entity.ts
          /project-task.entity.ts
          /project-file.entity.ts
          /variation-order.entity.ts
        /repositories/
        /domain-services/
          /project-state-machine.service.ts
          /margin-calculator.service.ts
      /procurement                -- Procurement context (suppliers, POs, deliveries)
        /procurement.module.ts
        /commands/
          /create-purchase-order.command.ts
          /record-delivery.command.ts
          /perform-three-way-match.command.ts
        /queries/
          /get-suppliers.query.ts
          /get-purchase-orders.query.ts
        /command-handlers/
        /query-handlers/
        /controllers/
          /suppliers.controller.ts
          /purchase-orders.controller.ts
          /deliveries.controller.ts
        /dto/
        /entities/
          /supplier.entity.ts
          /purchase-order.entity.ts
          /purchase-order-item.entity.ts
          /delivery.entity.ts
          /delivery-item.entity.ts
        /repositories/
        /domain-services/
          /three-way-match.service.ts
          /supplier-scorecard.service.ts
      /portal                     -- Client portal context
        /portal.module.ts
        /controllers/
          /portal-projects.controller.ts
          /portal-quotations.controller.ts
          /portal-invoices.controller.ts
        /guards/
          /portal-auth.guard.ts
      /intelligence               -- Executive intelligence context
        /intelligence.module.ts
        /queries/
          /get-executive-overview.query.ts
          /get-cash-flow-projection.query.ts
          /get-client-health-scores.query.ts
          /get-project-profitability.query.ts
          /get-pipeline-analytics.query.ts
          /get-supplier-performance.query.ts
        /query-handlers/
        /controllers/
          /executive.controller.ts
        /services/
          /risk-score-calculator.service.ts
          /cash-flow-projection.service.ts
        /dto/
      /admin                      -- Administration context
        /admin.module.ts
        /controllers/
          /users.controller.ts
          /roles.controller.ts
          /audit-log.controller.ts
        /services/
      /common                     -- Shared decorators, guards, interceptors, pipes
        /decorators/
          /tenant.decorator.ts
          /roles.decorator.ts
          /current-user.decorator.ts
        /guards/
          /jwt-auth.guard.ts
          /tenant.guard.ts
          /roles.guard.ts
        /interceptors/
          /logging.interceptor.ts
          /transform.interceptor.ts
          /error.interceptor.ts
        /pipes/
          /validation.pipe.ts
        /filters/
          /exception.filter.ts
        /middleware/
          /tenant.middleware.ts
        /dto/
          /pagination.dto.ts
          /api-response.dto.ts
          /error-response.dto.ts
    /config                       -- Configuration module
      /config.module.ts
      /database.config.ts
      /redis.config.ts
      /jwt.config.ts
      /app.config.ts
    /database                     -- Database connection, migrations
      /database.module.ts
      /prisma.service.ts
      /prisma.module.ts
    /shared                       -- Shared DTOs, interfaces, enums
      /enums/
        /quotation-status.enum.ts
        /project-status.enum.ts
        /opportunity-stage.enum.ts
        /user-role.enum.ts
      /interfaces/
        /pagination.interface.ts
        /api-response.interface.ts
      /events/
        /quotation-approved.event.ts
        /project-created.event.ts
        /milestone-completed.event.ts
        /purchase-order-created.event.ts
  nest-cli.json
  tsconfig.json
  tsconfig.build.json
  package.json
```

### /apps/infrastructure -- Docker, Nginx, CI/CD

```
/apps/infrastructure               -- Deployment and infrastructure configuration
  /docker
    docker-compose.yml             -- Development environment (all services)
    docker-compose.prod.yml        -- Production environment
    Dockerfile.web                 -- Next.js frontend container
    Dockerfile.api                 -- NestJS backend container
    Dockerfile.nginx               -- Nginx reverse proxy container
  /nginx
    nginx.conf                     -- Main Nginx configuration
    /conf.d
      default.conf                 -- Server block configuration (routing, caching, headers)
  /github
    /workflows
      ci.yml                       -- Continuous integration (lint, test, build, scan)
      deploy-staging.yml           -- Staging deployment
      deploy-production.yml        -- Production deployment (manual approval)
      release.yml                  -- Semantic release and changelog generation
  /scripts
    backup.sh                      -- Database backup script
    restore.sh                     -- Database restore script
    deploy.sh                      -- Deployment helper script
    seed.sh                        -- Database seeding script
  /monitoring
    /grafana
      /dashboards/                 -- Grafana dashboard JSON exports
      /provisioning/               -- Grafana provisioning configuration
    /prometheus
      prometheus.yml               -- Prometheus scrape configuration
    /alertmanager
      alertmanager.yml             -- Alert routing and notification configuration
```

### /prisma -- Database Schema and Migrations

```
/prisma                           -- Database schema definition and management
  schema.prisma                   -- Prisma schema (all tables, relations, indexes, RLS)
  /migrations
    /migration_lock.toml
    /{timestamp}_initial_schema/
      migration.sql               -- Auto-generated migration SQL
    /{timestamp}_add_quotation_tables/
      migration.sql
    /{timestamp}_add_project_tables/
      migration.sql
    /{timestamp}_add_procurement_tables/
      migration.sql
    /{timestamp}_add_intelligence_views/
      migration.sql
  /seed
    seed.ts                       -- Main seed script
    /fixtures/
      tenants.seed.ts             -- Tenant fixture data
      users.seed.ts               -- User fixture data
      suppliers.seed.ts           -- Supplier fixture data
      reference-data.seed.ts      -- Reference data (categories, statuses)
    /factory/
      tenant.factory.ts           -- Factory functions for test data generation
      project.factory.ts
      quotation.factory.ts
```

---

## Document-Code Traceability

Every document in the v2 hierarchy traces to bounded contexts in the codebase, which trace to module folders, which contain the key implementation files. This table establishes the complete traceability chain from business requirement to code.

| Document | Bounded Context | Module Folder | Key Files |
|----------|----------------|---------------|-----------|
| 01-EXECUTIVE-SUMMARY | N/A (business context) | N/A | N/A |
| 02-REVENUE-ARCHITECTURE | Sales, Quotation, Project | /sales, /quotation, /project | pricing services, margin calculators |
| 03-CLIENT-JOURNEY | Sales, Portal | /sales, /portal | lead flow, client portal views |
| 04-BUSINESS-CAPABILITY-MAP | All contexts | All modules | Capability-to-module mapping |
| 05-OPERATIONAL-WORKFLOWS | Sales, Quotation, Project, Procurement | /sales, /quotation, /project, /procurement | Command handlers, state machines |
| 06-HOSPITALITY-KNOWLEDGE | AI | /intelligence, /ai-prompts | Knowledge base, AI agents |
| 07-UBIQUITOUS-LANGUAGE | Shared types | /packages/types, /shared/enums | All type definitions, all enums |
| 08-BUSINESS-RULES | All contexts | All modules (domain services) | Domain services, entity invariants |
| 09-PRODUCT-STRATEGY | All contexts | All modules | Feature flags, roadmap tracking |
| 10-DOMAIN-DRIVEN-DESIGN | All contexts | All modules | Entities, aggregates, value objects |
| 11-ENTERPRISE-ARCHITECTURE | Cross-cutting | /common, /infrastructure | Guards, middleware, interceptors |
| 12-BACKEND-ARCHITECTURE | All contexts | All modules (NestJS structure) | Modules, services, controllers, CQRS |
| 13-DATABASE-ARCHITECTURE | All contexts | /prisma | schema.prisma, migrations |
| 14-API-ARCHITECTURE | All contexts | All controllers, /packages/types | Controllers, DTOs, OpenAPI spec |
| 15-FRONTEND-ARCHITECTURE | All contexts | /apps/web | Pages, components, hooks, state |
| 16-AI-ARCHITECTURE | Intelligence, AI | /intelligence, /ai-prompts | AI services, prompt templates |
| 17-STARTUP-DEVOPS | Cross-cutting | /infrastructure, /github | Dockerfiles, workflows, Nginx |
| 18-EXECUTIVE-INTELLIGENCE | Intelligence | /intelligence | Query handlers, risk calculators, dashboards |
| 19-ENGINEERING-MANAGEMENT | Cross-cutting | /github, /infrastructure | CI workflows, PR templates, CODEOWNERS |
| 20-REPOSITORY-STRUCTURE | Cross-cutting | Root structure | This document, repository root files |

---

## Naming Conventions

Naming conventions are not style preferences. They are a communication protocol. When every engineer follows the same naming conventions, any engineer can navigate any part of the codebase without asking "what does this file do?" or "where would I find this?" The conventions below are mandatory.

### File Naming

All files use kebab-case (lowercase with hyphens). This is consistent across the entire monorepo regardless of file type.

```
quotation-pricing.service.ts        -- Domain service
create-quotation.command.ts         -- CQRS command
get-quotation-detail.query.ts       -- CQRS query
create-quotation.handler.ts         -- Command handler
quotation.controller.ts             -- Controller
create-quotation.dto.ts             -- Data transfer object
quotation.entity.ts                 -- Entity (NestJS)
quotation-state-machine.service.ts  -- Domain service (multi-word)
```

Exception: React component files use PascalCase with .tsx extension, consistent with React community convention.

```
QuotationEditor.tsx                  -- React component
MilestoneTimeline.tsx               -- React component
SupplierScorecard.tsx               -- React component
```

Test files use the .spec.ts suffix and reside in the same directory as the file being tested.

```
quotation-pricing.service.spec.ts   -- Test for quotation pricing service
QuotationEditor.spec.tsx            -- Test for quotation editor component
```

### Directory Naming

All directories use kebab-case. Module directories use the singular domain name.

```
/apps/api/src/modules/quotation/    -- Quotation module directory
/apps/api/src/modules/sales/        -- Sales module directory
/apps/web/src/components/charts/    -- Charts component directory
/apps/web/src/hooks/                -- Custom hooks directory
```

### TypeScript Naming

```
// Types and interfaces: PascalCase
interface QuotationDto { ... }
type ProjectStatus = 'draft' | 'active' | 'completed';

// Classes: PascalCase
class QuotationPricingService { ... }
class ThreeWayMatchDomainService { ... }

// Functions and methods: camelCase
function calculateQuotationMargin(quotation: Quotation): number { ... }
function getSupplierScorecard(supplierId: string): Scorecard { ... }

// Variables: camelCase
const activeProjects = [];
const totalRevenue = 0;

// Constants: SCREAMING_SNAKE_CASE
const MAX_QUOTATION_ITEMS = 500;
const DEFAULT_CURRENCY = 'EGP';
const VAT_RATE = 0.14;

// Enums: PascalCase for type, SCREAMING_SNAKE_CASE for values
enum QuotationStatus {
  DRAFT = 'DRAFT',
  SUBMITTED = 'SUBMITTED',
  APPROVED = 'APPROVED',
  REJECTED = 'REJECTED',
  CONVERTED = 'CONVERTED',
}

// Domain events: PascalCase with Event suffix
class QuotationApprovedEvent { ... }
class ProjectCreatedEvent { ... }

// CQRS commands: PascalCase with Command suffix
class CreateQuotationCommand { ... }
class ApproveQuotationCommand { ... }

// CQRS queries: PascalCase with Query suffix
class GetQuotationDetailQuery { ... }
class GetPipelineAnalyticsQuery { ... }
```

### Database Naming

All database tables use snake_case with plural names. All columns use snake_case. All constraints and indexes use snake_case with descriptive names.

```
-- Tables (plural, snake_case)
quotations
quotation_items
projects
project_milestones
suppliers
purchase_orders
purchase_order_items

-- Columns (snake_case)
created_at
updated_at
tenant_id
quotation_id
unit_price_egp
is_deleted

-- Indexes (descriptive, snake_case)
idx_quotations_tenant_id_status
idx_purchase_orders_supplier_id_status
idx_projects_tenant_id_created_at
```

### API Endpoint Naming

All API endpoints use kebab-case with plural nouns. Nested resources use the parent resource in the path.

```
GET    /v1/:tenant/leads                    -- List leads
POST   /v1/:tenant/leads                    -- Create lead
GET    /v1/:tenant/leads/:id               -- Get lead detail
PATCH  /v1/:tenant/leads/:id               -- Update lead
GET    /v1/:tenant/quotations               -- List quotations
POST   /v1/:tenant/quotations               -- Create quotation
GET    /v1/:tenant/quotations/:id           -- Get quotation detail
POST   /v1/:tenant/quotations/:id/submit    -- Submit quotation for approval
POST   /v1/:tenant/quotations/:id/approve   -- Approve quotation
GET    /v1/:tenant/projects                 -- List projects
GET    /v1/:tenant/projects/:id/milestones  -- List project milestones
GET    /v1/:tenant/intelligence/executive   -- Executive overview
GET    /v1/:tenant/intelligence/cash-flow   -- Cash flow projection
```

### Environment Variable Naming

All environment variables use UPPER_SNAKE_CASE with a prefix indicating the application or service they belong to.

```
# Application
NODE_ENV=development
APP_PORT=3000
APP_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/triangleblack
DATABASE_POOL_SIZE=10

# Redis
REDIS_URL=redis://localhost:6379
REDIS_SENTINEL_HOSTS=localhost:26379

# Authentication
JWT_SECRET=...
JWT_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# External Services
OPENAI_API_KEY=...
STRIPE_SECRET_KEY=...

# Feature Flags
FF_INTELLIGENCE_DASHBOARD=true
FF_CLIENT_PORTAL=false
```

### Branch and Commit Naming

Branches: type/TB-{ticket-id}-{short-description} in kebab-case.

```
feature/TB-142-quotation-approval-workflow
fix/TB-287-procurement-match-tolerance
hotfix/TB-301-jwt-refresh-token-rotation
docs/TB-180-api-project-milestones
```

Commits: conventional-commits format.

```
feat(quotation): add BOQ line item quantity calculation service
fix(procurement): resolve three-way match quantity tolerance bug
security(auth): enforce MFA for high-value PO approval routes
```

---

## Root Repository Structure

The root of the monorepo contains configuration files that govern the entire project. These files are the entry points for every tool that interacts with the repository.

```
triangleblack/                      -- Root of the monorepo
  /apps/                            -- Application code (web, api, portal, worker)
  /packages/                        -- Shared packages (types, ui, config, utils, ai-prompts)
  /infrastructure/                  -- Docker, Nginx, CI/CD, monitoring
  /docs/                            -- v2 documentation hierarchy (00-20)
  /prisma/                          -- Database schema and migrations
  /.github/                         -- GitHub configuration
    /CODEOWNERS                     -- Code ownership for review routing
    /workflows/                     -- CI/CD workflows
    /ISSUE_TEMPLATE/                -- Issue templates (bug, feature, tech-debt)
    /PULL_REQUEST_TEMPLATE.md       -- PR template
  .gitattributes                    -- Line ending and binary file configuration
  .gitignore                        -- Files and directories to ignore
  .nvmrc                            -- Node.js version pinning
  .prettierrc                       -- Prettier configuration
  .eslintrc.js                      -- ESLint configuration (root)
  commitlint.config.js              -- Commit message linting configuration
  husky/                            -- Git hooks
    /pre-commit                     -- Runs lint, format, secret scan
    /commit-msg                     -- Runs commitlint
  package.json                      -- Root workspace configuration
  pnpm-workspace.yaml               -- pnpm workspace definition
  turbo.json                        -- Turborepo build orchestration
  tsconfig.json                     -- Root TypeScript configuration
  README.md                         -- Repository overview and quick start
  CHANGELOG.md                      -- Auto-generated changelog
  LICENSE                           -- License file
  .env.example                      -- Environment variable template (no real values)
```

---

## Shared Packages

The /packages directory contains code that is shared across applications. Each package has its own package.json and is published to the internal workspace (not to npm).

```
/packages
  /types                            -- Shared TypeScript types
    /src
      /api/                         -- API contract types (DTOs, responses, enums)
        /quotation.types.ts
        /project.types.ts
        /sales.types.ts
        /procurement.types.ts
        /intelligence.types.ts
        /common.types.ts
      /domain/                      -- Domain types (entities, value objects)
        /quotation.domain.ts
        /project.domain.ts
      /index.ts                     -- Barrel export
    package.json
    tsconfig.json
  /ui                               -- Shared component library (TBDS)
    /src
      /components/                  -- Shared UI components
        /Button/
        /Input/
        /Dialog/
        /Table/
        /Badge/
        /Card/
        /EmptyState/
        /ErrorState/
        /LoadingSkeleton/
      /layouts/                     -- Layout components
        /PageLayout/
        /SectionHeader/
      /hooks/                       -- Shared UI hooks
    package.json
    tsconfig.json
  /config                           -- Shared configuration
    /eslint/                        -- Shared ESLint configuration
      base.js
      typescript.js
      react.js
    /tsconfig/                      -- Shared TypeScript configuration
      base.json
      react.json
      node.json
    /prettier/                      -- Shared Prettier configuration
      index.js
    /jest/                          -- Shared Jest configuration
      config.js
    package.json
  /utils                            -- Shared utility functions
    /src
      /date.utils.ts                -- Date formatting and calculation
      /currency.utils.ts            -- Currency formatting and conversion
      /string.utils.ts              -- String manipulation
      /validation.utils.ts          -- Shared validation helpers
      /pagination.utils.ts          -- Pagination utilities
      /index.ts
    package.json
    tsconfig.json
  /ai-prompts                       -- AI prompt templates (versioned)
    /src
      /quotation-assistant/
        system-prompt.md
        few-shot-examples.json
      /procurement-advisor/
        system-prompt.md
        few-shot-examples.json
      /project-risk-analyzer/
        system-prompt.md
    package.json
```

---

## File Size and Complexity Limits

To maintain code quality and readability, the following limits apply. These are not rigid rules but guidelines that signal when a file or function should be refactored.

| Limit | Threshold | Action |
|-------|-----------|--------|
| File length | 400 lines | Consider splitting into smaller modules |
| Function length | 50 lines | Consider extracting helper functions |
| Cyclomatic complexity | 15 | Refactor to reduce branching |
| Function parameters | 5 | Consider using a parameter object |
| Nesting depth | 4 levels | Consider early returns or extracting methods |
| PR size (ideal) | 50-400 lines | Standard review scope |
| PR size (large) | 400-800 lines | Requires justification and review guide |
| PR size (extra-large) | 800+ lines | Requires Tech Lead approval and pre-review |
| Test file | 500 lines | Consider splitting into multiple test files |
| Component props | 10 | Consider composition or context |

---

## Summary

This document defines the structure of the Triangle Black monorepo. The structure is designed to be navigable, traceable, and maintainable. Every folder has a purpose. Every file has a home. Every naming convention serves clarity.

The traceability chain is the foundation: document to bounded context to module to file. When an engineer needs to understand why a file exists, they trace it back to the document that defined the requirement. When a business requirement changes, the document is updated, and the change propagates through the bounded context to the module to the file.

The naming conventions are the communication protocol. When every engineer follows them, the codebase becomes self-documenting. A file named `quotation-pricing.service.ts` needs no explanation. A variable named `totalMarginEgp` needs no comment. An endpoint named `POST /v1/:tenant/quotations/:id/submit` needs no documentation beyond its OpenAPI spec.

This structure exists to serve Triangle Black's mission: building the operational platform that powers hospitality engineering across Egypt and the Middle East. Every organizational decision in this document is made in service of that mission.