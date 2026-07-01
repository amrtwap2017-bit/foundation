# Frontend Architecture v2.0

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | Frontend Architect |
| Status | Draft |
| Classification | Technical Confidential |
| Dependencies: Business Architecture, Product Strategy, Domain-Driven Design, API Architecture |
| Predecessor | Phase 7 -- Frontend Architecture Design v1.0 |

## Document Purpose

The frontend is the platform experience for Triangle Black's stakeholders: the CEO running the business from a Cairo office, the account manager nurturing a lead with the Grand Nile Tower, the project manager tracking milestones on a Sharm El Sheikh renovation, the procurement manager sourcing HVAC parts from Alexandria suppliers, and hotel clients like GM Khalid monitoring their property's operational health from their phone. Every screen serves an operational workflow from 05-OPERATIONAL-WORKFLOWS.md. The frontend is not a skin over an API -- it is the operational command center through which Triangle Black delivers its engineering partnership.

## Frontend Philosophy

### Principle 1: Role Is the Root

The information architecture begins with WHO the user is. A field engineer (Hassan) and a hotel owner (Ibrahim) have fundamentally different cognitive models. The IA serves both -- without compromise. Navigation, data density, interaction patterns, and information hierarchy all derive from the user's role.

### Principle 2: Domain Is the Spine

Modules map directly to DDD bounded contexts defined in 10-DOMAIN-DRIVEN-DESIGN.md. CRM. Projects. Quotations. Client Portal. Executive Dashboard. Administration. No cross-domain navigation confusion. Each module is self-contained with its own routing, state, and component scope.

### Principle 3: Task Is the Entry Point

Users arrive with a job to do -- not a page to visit. "I need to follow up on the Sofitel lead" is the mental model. Not "I need to go to /crm/leads/{id}/activities." The UI must align with the user's intent, not the system's structure.

### Principle 4: Context Travels with the User

Property context, date context, and filter context persist within a session. Users should never have to re-select their property every time they navigate. A procurement manager working on the Four Seasons Sharm El Sheikh account should see that context on every screen until they deliberately switch.

## Technology Stack

| Technology | Purpose | Business Rationale |
|------------|---------|-------------------|
| Next.js 14+ (App Router) | Framework | SSR for dashboards, SSG for auth, ISR for reference data. Performance-critical for hotel GMs reviewing operations. |
| React 18+ | UI Library | Component model, concurrent features, hooks. Industry standard with deep ecosystem. |
| TypeScript | Language | Type safety across 7 modules. Prevents data shape mismatches between frontend and API. |
| Tailwind CSS 4 | Styling | Utility-first, RTL support via logical properties, dark mode. Rapid iteration on hospitality-specific UIs. |
| shadcn/ui | Component Base | Radix UI primitives + Tailwind. Copy-paste ownership -- no external lock-in. Components live in /src/components/ui/. |
| TanStack Query v5 | Server State | Caching, background refresh, optimistic updates, stale-while-revalidate. Built for async API data. |
| Zustand | Global Client State | Minimal boilerplate. Auth context, property selection, theme, sidebar state. DevTools support. |
| React Hook Form + Zod | Forms & Validation | Performance-first forms with TypeScript-native validation. Zod schemas shared with backend. |
| nuqs | URL State | Shareable, deep-linkable filters. Browser back/forward works correctly. |
| next-intl | Internationalization | Static extraction, JSON files. English + Arabic. Critical for Egypt/MEA market. |
| Lucide React | Icons | Consistent icon system. Open source. Tree-shakeable. |

## Information Architecture

### Platform Entry Points

Three distinct frontend applications, all sharing the same Design System and Component Library:

| App | URL | Users | Purpose |
|-----|-----|-------|---------|
| Operations Platform | app.triangleblack.com | All TB internal staff | Full operational command center |
| Client Portal | portal.triangleblack.com | Hotel client stakeholders | Operational transparency |
| Supplier Portal (V2+) | suppliers.triangleblack.com | Supplier contacts | PO management, RFQ responses |

### Information Hierarchy -- Operations Platform

**Level 0: Global Context** (persists everywhere)
- Selected Property / All Properties
- Current User + Role
- Notification Bell
- AI Assistant Trigger

**Level 1: Primary Navigation** (always visible)
- Dashboard (Home)
- CRM
- Projects
- Quotations
- Client Portal (admin view)
- Executive Dashboard
- Administration

**Level 2: Domain Sections** (within each module)

CRM:
  - Leads
  - Opportunities
  - Accounts
  - Contacts
  - Activities

Projects:
  - Active Projects
  - Project Archive
  - Milestones
  - Contractors

Quotations:
  - RFQs
  - BOQs
  - Client Quotations
  - Approvals

Executive Dashboard:
  - Pipeline
  - Revenue
  - Projects Overview
  - Team
  - Clients
  - Suppliers

Administration:
  - Users & Roles
  - Properties
  - Webhooks
  - Audit Logs
  - Feature Flags
  - Settings

**Level 3: Record Detail** (contextual -- within domain)
- Individual record view
- Related sub-resources
- Action panel
- Activity history
- Contextual communication thread

### Role-Specific Navigation Structures

**TB_ACCOUNT_MANAGER (Sales Team)**
Primary focus: CRM pipeline. Full CRM module access. Read access to Projects and Quotations for context. Executive Dashboard for pipeline analytics.

```
Desktop Sidebar:
  Dashboard
  CRM > Leads, Opportunities, Accounts, Contacts
  Projects > Active Projects (read)
  Quotations > Client Quotations (read)
  Intelligence > Pipeline Analytics
  Admin > (limited)
```

**TB_OPERATIONS_MANAGER (Amira / Samira)**
Primary focus: Project delivery and operational oversight. Full Projects, Quotations, and Executive Dashboard. CRM read for context. Cross-property view.

```
Desktop Sidebar:
  Dashboard
  CRM > Opportunities (read)
  Projects > Active Projects, Milestones, Contractors
  Quotations > RFQs, BOQs, Client Quotations, Approvals
  Intelligence > All sections
  Admin > Properties, Users
```

**TB_PROCUREMENT_MANAGER (Nadia)**
Primary focus: Sourcing, BOQs, and quotation accuracy. Full Quotations module. Projects read (for linked items). Executive Dashboard for spend analytics.

```
Desktop Sidebar:
  Dashboard
  Projects > Active Projects (read, for scope context)
  Quotations > RFQs, BOQs, Client Quotations, Approvals, Suppliers
  Intelligence > Spend Analytics, Supplier Performance
  Admin > (limited)
```

**CLIENT_GM (Khalid)**
Simplified Client Portal navigation: Dashboard, Operations visibility, Project status, Reports, Documents.

```
Client Portal:
  Dashboard > Health score, alerts summary
  Projects > Active project status
  Quotations > Quotation review and approval
  Documents > Compliance docs, reports
  Messages > Communication with TB team
```

**CLIENT_OWNER (Ibrahim)**
Minimal Client Portal: Portfolio overview, financial reports, critical alerts.

```
Client Portal:
  Portfolio > All properties summary
  Reports > Download financial and operational reports
  Documents > Compliance and contract documents
  Alerts > Critical issues only
```

## Module Designs

### Public Website

**Key Pages/Screens:**
- Homepage with Triangle Black value proposition and case studies
- Services overview (Engineering, Maintenance, Projects, Procurement)
- Case studies showcasing hospitality projects in Egypt
- Contact form / inquiry submission
- About page with company background

**Components:**
- HeroSection with property photography
- ServiceCard for service offerings
- CaseStudyCard with project images and results
- TestimonialCarousel for client quotes
- ContactForm with validation (converts to lead via API)
- Footer with contact information and social links
- Navigation with Arabic/English language toggle

**State Management:**
- Server state only (SSG for all pages)
- Contact form uses React Hook Form + Zod validation
- No global client state needed
- Language preference stored in cookie

**Data Fetching:**
- Static site generation for all public pages
- Contact form submission via POST /v1/public/contact-inquiries
- Case study data fetched at build time
- ISR with 1-hour revalidation for case studies and testimonials

**Role Access:**
- None -- public pages. No authentication required.

**Business Context:**
The public website is Triangle Black's digital storefront. It targets hotel owners, GMs, and engineering directors in Egypt and the Middle East who are evaluating operational engineering partners. Every case study must demonstrate measurable outcomes: reduced maintenance costs, improved SLA compliance, faster project delivery. The contact form is the primary lead generation mechanism -- every submission creates a lead in the CRM module.

---

### CRM Module

**Key Pages/Screens:**

| Page | Route | Description |
|------|-------|-------------|
| Leads List | /crm/leads | Filterable, sortable list of all leads |
| Create Lead | /crm/leads/new | Full lead creation form |
| Lead Detail | /crm/leads/{id} | Full lead profile with activities, notes, timeline |
| Lead Edit | /crm/leads/{id}/edit | Edit lead fields |
| Opportunities List | /crm/opportunities | Pipeline view (list + kanban) |
| Create Opportunity | /crm/opportunities/new | Opportunity creation with account linking |
| Opportunity Detail | /crm/opportunities/{id} | Full opportunity with quotes, activities, timeline |
| Accounts List | /crm/accounts | Client account directory |
| Account Detail | /crm/accounts/{id} | Account profile with properties, opportunities, revenue |
| Contacts List | /crm/contacts | Contact directory across accounts |
| Activity Feed | /crm/activities | Cross-entity activity timeline |

**Components:**
- LeadCard -- compact card for list views showing company, contact, status, estimated value
- OpportunityCard -- shows title, stage, value, probability, next step
- PipelineKanban -- draggable kanban board for opportunity stages
- ActivityTimeline -- chronological feed of calls, meetings, emails, notes
- LeadConversionDialog -- convert qualified lead to opportunity with pre-population
- AccountRevenueChart -- revenue trend for an account over time
- PropertyCard -- shows property name, type, location, linked projects
- ContactAvatar -- avatar with name, title, company, and communication quick actions
- LeadSourceBadge -- visual indicator of lead origin (Website, Referral, LinkedIn, Event)

**State Management:**
- Server state (TanStack Query): All CRM data fetched from API
- Query key factory:
  ```
  crm.leads.all(tenant)
  crm.leads.list(tenant, filters)
  crm.leads.detail(tenant, id)
  crm.opportunities.pipeline(tenant)
  crm.accounts.detail(tenant, id)
  ```
- URL state (nuqs): Pipeline stage filter, lead status filter, date range, search query
- Global state (Zustand): None specific -- CRM uses only server and URL state
- Optimistic updates: Lead status transitions update immediately, roll back on failure

**Data Fetching:**
- Leads list: SSR with query params from URL state
- Lead detail: SSR + ISR (1 hour revalidation)
- Pipeline kanban: CSR (highly interactive, drag-and-drop)
- Activity feed: CSR with infinite scroll / cursor pagination
- Revenue charts: CSR with TanStack Query caching

**Role Access:**
- TB_ACCOUNT_MANAGER: Full read/write. Primary user of CRM module.
- TB_OPERATIONS_MANAGER: Full read/write. Needs CRM context for project handoff.
- TB_SUPER_ADMIN: Full read/write/admin.
- TB_PROCUREMENT_MANAGER: Read-only access to accounts and contacts for supplier context.
- Client portal roles: No access to CRM.

**Business Context:**
The CRM module is Triangle Black's revenue engine. Account Manager Nadia's primary screen is the leads list, where she sees new inquiries from hotel GMs and engineering directors. The pipeline kanban is the CEO's view into future revenue -- every card represents a potential hospitality engagement. The conversion from lead to opportunity to project is the core business flow that generates Triangle Black's revenue. Pipeline analytics in the Executive Dashboard pull directly from this data.

---

### Projects Module

**Key Pages/Screens:**

| Page | Route | Description |
|------|-------|-------------|
| Projects List | /projects | All projects with status filtering and search |
| Project Detail | /projects/{id} | Full project dashboard with milestones, budget, team |
| Create Project | /projects/new | Multi-step project creation wizard |
| Milestones | /projects/{id}/milestones | Milestone timeline and management |
| Project Tasks | /projects/{id}/tasks | Task list with assignment and status |
| Files | /projects/{id}/files | Document library with version control |
| Snag List | /projects/{id}/snags | Pre-handover punch list |
| Variation Orders | /projects/{id}/variation-orders | Scope change tracking |
| Budget | /projects/{id}/budget | Budget tracking with line items |
| Project Archive | /projects/archive | Completed and cancelled projects |

**Components:**
- ProjectCard -- compact card showing project name, client, status, progress, budget utilization
- ProjectDashboard -- aggregate view with health score, milestone timeline, budget bars, team
- MilestoneTimeline -- horizontal timeline with milestone nodes, progress indicators
- TaskBoard -- kanban or list view for project tasks
- FileExplorer -- folder-structure file browser with upload, version history, preview
- SnagListTable -- table with status badges, photos, assignee, resolution tracking
- VariationOrderCard -- shows variation description, cost impact, approval status
- BudgetProgressBar -- label + spent + budget + percentage bar with color coding
- ProjectHealthWidget -- overall health score with component breakdowns
- ProjectTeamList -- team members with roles and utilization
- GanttChartPlaceholder -- V2+ gantt chart for project scheduling

**State Management:**
- Server state (TanStack Query): All project data
- Query keys:
  ```
  projects.all(tenant)
  projects.list(tenant, filters)
  projects.detail(tenant, id)
  projects.milestones(tenant, projectId)
  projects.snags(tenant, projectId)
  projects.variationOrders(tenant, projectId)
  projects.budget(tenant, projectId)
  ```
- URL state: Status filter, search, date range
- Local state: File upload progress, drag-and-drop milestone reordering
- Optimistic updates: Milestone status transitions, snag resolution

**Data Fetching:**
- Projects list: SSR with filters
- Project detail: SSR + streaming (React Suspense per widget)
- Milestones: CSR (interactive timeline)
- Snag list: CSR with virtual scrolling for large lists
- Files: CSR with lazy loading for thumbnails

**Role Access:**
- TB_OPERATIONS_MANAGER: Full read/write/admin. Primary project oversight.
- TB_ACCOUNT_MANAGER: Read own accounts' projects, write for project creation.
- TB_PROCUREMENT_MANAGER: Read project scope for quotation context.
- TB_SUPER_ADMIN: Full access.
- Client portal (CLIENT_GM, CLIENT_OWNER): Read-only view of their projects via portal.

**Business Context:**
The Projects module is where Triangle Black delivers value to hospitality clients. A renovation at the Sofitel Cairo, a new HVAC installation at a Hurghada resort, a lobby fit-out at the Grand Nile Tower -- each is a project with milestones that the client's GM monitors through the portal. The snag list is critical: a hotel cannot open a renovated area until every snag item is resolved, and the client sees this directly. Variation orders track scope changes and their financial impact, essential for projects where hospitality clients frequently request mid-execution changes.

---

### Quotations Module

**Key Pages/Screens:**

| Page | Route | Description |
|------|-------|-------------|
| RFQs List | /quotations/rfqs | All RFQs with status filtering |
| RFQ Detail | /quotations/rfqs/{id} | RFQ with supplier quotes comparison |
| Create RFQ | /quotations/rfqs/new | RFQ builder with line items |
| BOQs List | /quotations/boqs | All Bills of Quantities |
| BOQ Builder | /quotations/boqs/{id} | Line-by-line BOQ editing |
| Quotations List | /quotations | Client-facing quotation list |
| Quotation Detail | /quotations/{id} | Full quotation with pricing, terms, history |
| Create Quotation | /quotations/new | Quotation from BOQ or opportunity |
| Approvals Queue | /quotations/approvals | Pending approval items |
| Quote Comparison | /quotations/rfqs/{id}/compare | Side-by-side supplier quote comparison |

**Components:**
- RFQCard -- RFQ summary with status, deadline, supplier response count
- BOQBuilder -- spreadsheet-like line item editor with auto-totaling
- BOQLineItem -- editable row with description, quantity, unit, unit price, margin, total
- QuoteComparisonTable -- side-by-side supplier quote comparison with lowest price highlight
- QuotationPreview -- client-ready quotation preview with TB branding
- MarginCalculator -- real-time profit margin display per line item and total
- ApprovalCard -- shows quotation summary with approve/reject/revise actions
- ApprovalThresholdWarning -- warns when value exceeds user's approval limit
- QuotationVersionHistory -- list of revisions with diff comparison
- CurrencyDisplay -- formats amounts with currency (EGP, USD, AED), RTL-aware

**State Management:**
- Server state (TanStack Query): All quotation data
- Query keys:
  ```
  quotations.rfqs.all(tenant)
  quotations.rfqs.detail(tenant, id)
  quotations.boqs.detail(tenant, id)
  quotations.quotations.all(tenant)
  quotations.approvals.pending(tenant)
  ```
- Local state: BOQ line item editing (critical -- frequent updates, should not hit API on every keystroke)
- Optimistic updates: Quotation status transitions, approval decisions
- Debounced API saves: BOQ line items auto-save after 2 seconds of inactivity

**Data Fetching:**
- RFQs list: SSR with status filters
- BOQ Builder: CSR (highly interactive, frequent updates)
- Quotation detail: SSR + ISR
- Quote Comparison: CSR (interactive table with sorting, filtering)
- Approvals queue: CSR (real-time updates when items are approved/rejected)

**Role Access:**
- TB_PROCUREMENT_MANAGER: Full read/write. Primary BOQ and RFQ owner.
- TB_ACCOUNT_MANAGER: Read/write quotations linked to own opportunities.
- TB_OPERATIONS_MANAGER: Full read, approve/reject authority.
- TB_SUPER_ADMIN: Full access.
- CLIENT_GM: Read own quotations, accept/reject actions via portal.

**Business Context:**
The Quotations module converts Triangle Black's engineering expertise into revenue. A procurement manager builds a BOQ by sourcing materials from Egyptian suppliers, applies margin, and generates a client quotation. The CEO or Operations Manager reviews high-value quotations before they go to the client. The quote comparison table enables Triangle Black to select the best-value supplier for each line item -- essential in the Egyptian market where supplier pricing varies significantly. Margin calculations must be accurate because hospitality project margins are the business's livelihood.

---

### Client Portal

**Key Pages/Screens:**

| Page | Route | Description |
|------|-------|-------------|
| Portal Login | /login | Client-specific authentication |
| Portal Dashboard | / | Health score, KPIs, alerts |
| Projects | /projects | Active project status and milestones |
| Project Detail | /projects/{id} | Project progress, timeline, snag list |
| Quotations | /quotations | Quotation list with status |
| Quotation Detail | /quotations/{id} | Full quotation review |
| Invoices | /invoices | Invoice list |
| Invoice Detail | /invoices/{id} | Invoice review and PDF download |
| Documents | /documents | Compliance and project documents |
| Messages | /messages | Communication threads with TB team |

**Components:**
- ClientDashboard -- KPI cards (health score, open work orders, maintenance compliance, spend), alerts list, recent activity
- HealthScoreMeter -- circular gauge 0-100 with grade letter and trend arrow. Color: 80-100 green, 60-79 amber, <60 red.
- ProjectProgressCard -- project name, status, milestone progress bar, next milestone, project manager
- QuotationReviewCard -- quotation summary with accept/reject/request-changes buttons
- InvoiceTable -- sortable table with status, amount, due date, PDF download
- DocumentLibrary -- folder-based document browser with search
- MessageThread -- chat-style communication with TB team
- AlertBadge -- severity-coded alert indicators (HIGH, MEDIUM, LOW)
- PortfolioDashboard (OWNER role only) -- multi-property summary with comparison

**State Management:**
- Server state (TanStack Query): All portal data (scoped to client's property)
- Query keys:
  ```
  portal.dashboard(tenant, propertyId)
  portal.projects(tenant, propertyId)
  portal.quotations(tenant, propertyId)
  portal.invoices(tenant, propertyId)
  ```
- Global state (Zustand): Property selector (for owners with multiple properties)
- URL state: Tab selection on dashboard

**Data Fetching:**
- Portal Dashboard: SSR -- always fresh data for client confidence
- Projects list: SSR
- Quotation detail: SSR
- Messages: CSR with polling (every 30 seconds) or WebSocket (V2+)

**Role Access:**
- CLIENT_GM: Full portal access. Read-only operational data. Can accept/reject quotations within threshold. Can submit service requests.
- CLIENT_OWNER: Portfolio view across all properties. Financial reports. No operational details.
- CLIENT_ENGINEERING_DIRECTOR: Enhanced project and operational visibility.
- CLIENT_PROCUREMENT: Enhanced procurement and quotation visibility.
- CLIENT_FINANCE: Enhanced invoice and financial visibility.
- All client roles: Never see internal_notes. Never see TB team performance metrics. Never see cross-property data.

**Business Context:**
The Client Portal is Triangle Black's transparency mechanism. A hotel GM like Khalid at the Four Seasons Sharm El Sheikh logs in to see whether his property is being well-managed. The health score is the headline metric -- if it drops, Khalid calls his TB account manager. Project visibility reduces the "what is happening with my renovation?" calls. Quotation acceptance through the portal formalizes the approval workflow and creates an audit trail. For the hotel owner (Ibrahim), the portfolio dashboard shows all properties at a glance -- the level of abstraction a multi-property owner needs.

---

### Executive Dashboard

**Key Pages/Screens:**

| Page | Route | Description |
|------|-------|-------------|
| Executive Home | /intelligence | Role-appropriate landing with key metrics |
| Pipeline Analytics | /intelligence/pipeline | Sales pipeline by stage, region, property type |
| Revenue Dashboard | /intelligence/revenue | MTD, QTD, YTD revenue with trends |
| Projects Overview | /intelligence/projects | All projects with health, budget, schedule risk |
| Team Utilization | /intelligence/team | Workload distribution and capacity |
| Client Portfolio | /intelligence/clients | Client revenue, satisfaction, risk indicators |
| Supplier Analytics | /intelligence/suppliers | Performance rankings, compliance, spend |
| AI Insights | /intelligence/insights | AI-generated operational insights |
| Reports | /intelligence/reports | Report library with generation and download |
| Alerts Center | /intelligence/alerts | All active alerts with severity filtering |

**Components:**
- OperationalHealthWidget -- health score meter + component scores + trend sparklines
- KPIWidget -- configurable metric card with value, trend, target, and sparkline
- PipelineFunnel -- visual funnel from leads to closed-won projects
- RevenueChart -- bar/line chart showing revenue over time with budget overlay
- ProjectHealthMatrix -- grid of projects with color-coded health indicators
- TeamUtilizationBar -- stacked bar showing each team member's allocation
- ClientRevenueTable -- sortable table with revenue, margin, trend per client
- SupplierScorecard -- performance score gauge with delivery, quality, compliance metrics
- AIInsightCard -- icon + severity + title + description + confidence + recommended action
- AlertList -- filterable alert list grouped by severity
- ReportGenerator -- form for specifying report parameters, then async generation
- DateRangePicker -- preset ranges (MTD, QTD, YTD) plus custom range

**State Management:**
- Server state (TanStack Query): All dashboard data
- Query keys:
  ```
  intelligence.pipeline(tenant)
  intelligence.revenue(tenant, period)
  intelligence.projects.overview(tenant)
  intelligence.team.utilization(tenant)
  intelligence.clients.overview(tenant)
  intelligence.suppliers.performance(tenant)
  intelligence.insights(tenant, filters)
  intelligence.alerts(tenant, severity)
  ```
- URL state: Date range, region filter, property filter, chart type preferences
- Real-time data: Polling every 60 seconds for dashboard KPIs, every 30 seconds for alerts

**Data Fetching:**
- Executive Home: SSR + React Suspense streaming (each widget streams independently)
- Charts: CSR (interactive, responsive)
- AI Insights: CSR with polling
- Reports: CSR (async generation with progress tracking)

**Role Access:**
- TB_SUPER_ADMIN: Full access to all analytics.
- TB_OPERATIONS_MANAGER: Full access to operational and project analytics.
- TB_ACCOUNT_MANAGER: Pipeline and revenue analytics. Limited team/supplier access.
- TB_PROCUREMENT_MANAGER: Supplier analytics, spend analytics.
- Client portal roles: No access to executive dashboard.

**Business Context:**
The Executive Dashboard is how Triangle Black's leadership steers the business. The CEO reviews the pipeline to understand upcoming revenue. The Operations Manager monitors project health to catch budget overruns and schedule slippage before they become client issues. The procurement manager watches supplier performance to make sourcing decisions. AI insights surface patterns that humans would miss -- recurring HVAC failures at a property, a supplier whose quality is declining, or a project trending over budget. Every insight has a recommended action, turning analytics into operational decisions.

---

### Administration

**Key Pages/Screens:**

| Page | Route | Description |
|------|-------|-------------|
| Users List | /admin/users | User management table |
| Invite User | /admin/users/invite | User invitation form |
| User Detail | /admin/users/{id} | User profile, roles, permissions, audit trail |
| Roles & Permissions | /admin/roles | Role definitions and scope assignments |
| Properties | /admin/properties | Property management and configuration |
| Property Setup | /admin/properties/{id}/setup | Property configuration wizard |
| Webhooks | /admin/webhooks | Webhook subscription management |
| Audit Logs | /admin/audit-logs | Immutable event log |
| Feature Flags | /admin/features | Feature activation management |
| Settings | /admin/settings | Platform-level configuration |

**Components:**
- UserTable -- DataTable with role badges, status indicators, last active
- InviteUserForm -- email, role, property assignment, permission scoping
- RolePermissionMatrix -- grid of roles x permissions with toggle checkboxes
- PropertyCard -- property name, type, location, active project count
- PropertySetupWizard -- multi-step wizard: basic info, location hierarchy, SLA policies, notification settings
- WebhookCard -- webhook name, URL, event types, delivery stats, last delivery status
- AuditLogTable -- virtual scrolling table with user, action, resource, timestamp, IP
- FeatureFlagToggle -- switch with description, rollout percentage, affected roles
- SettingsForm -- structured form for platform settings grouped by category

**State Management:**
- Server state: All admin data via TanStack Query
- Local state: Form editing states, toggle states
- No optimistic updates for admin operations (safety-critical)

**Data Fetching:**
- Users list: SSR with role/property filtering
- Audit logs: CSR with virtual scrolling (can be 10,000+ rows)
- Settings: SSR + mutation with cache invalidation on save

**Role Access:**
- TB_SUPER_ADMIN: Full access to everything.
- TB_OPERATIONS_MANAGER: Users (read/write), Properties (full), Audit Logs (read).
- Other roles: No access to administration.

## Layout System

### Layout Hierarchy

```
RootLayout (app/layout.tsx)
  -> Providers (Theme, Auth, Store, Query, i18n)
  -> Font loading (Inter for LTR, IBM Plex Arabic for RTL)
  -> Global CSS variables
  -> Toast notifications container

  |-- AuthLayout (app/(auth)/layout.tsx)
  |     -> Centered card design
  |     -> No navigation
  |     -> Brand logo + gradient background
  |
  |-- AppLayout (app/(app)/layout.tsx)
  |     -> Authenticated guard
  |     -> Topbar (h-16, sticky, z-40)
  |     -> Sidebar (w-60, desktop) / BottomNav (mobile)
  |     -> Main content area with scroll
  |     -> Notification panel (drawer, slides from right)
  |     -> AI Assistant panel (drawer)
  |
  |-- PortalLayout (app/(portal)/layout.tsx)
  |     -> Client portal shell
  |     -> Simplified navigation
  |     -> Client branding support
  |     -> No internal TB operations UI
```

### AppLayout Structure

```
+-------------------------------------------------------------+
| TOPBAR (h-16, sticky, z-40)                                 |
| Logo | PropertySelector | [spacer] | Search | AITrigger |   |
|       NotificationBell | UserMenu                          |
+-------+-----------------------------------------------------+
|       |  BREADCRUMB (sticky top-16, z-30)                   |
|       +-----------------------------------------------------+
|       |  PAGE CONTENT                                       |
|       |  p-6 (desktop) p-4 (tablet)                         |
|       |  max-w-[1440px] mx-auto                              |
|       |                                                     |
| SIDE  |                                                     |
| BAR   |                                                     |
| w-60  |                                                     |
|       |                                                     |
|       |                                                     |
+-------+-----------------------------------------------------+
```

Sidebar collapse: Stored in localStorage. Expands to w-60, collapses to w-16 (icons only). Transition: 200ms ease-in-out. Auto-collapses on tablet. Hidden on mobile (replaced by bottom tab bar).

### Grid System

| Breakpoint | Columns | Gap | Margins |
|------------|---------|-----|---------|
| Desktop (>=1280px) | 12 | 24px | 24px |
| Tablet (768-1279px) | 8 | 16px | 16px |
| Mobile (<768px) | 4 | 12px | 16px |

CSS Custom Properties: --grid-columns, --grid-gap, --grid-margin, --content-max-w: 1440px

### Responsive Breakpoints

```typescript
const breakpoints = {
  sm:   '640px',    // Mobile landscape
  md:   '768px',    // Tablet -- sidebar icon mode
  lg:   '1024px',   // Small desktop -- full sidebar
  xl:   '1280px',   // Standard desktop
  '2xl': '1536px',  // Large desktop
} as const
```

Custom TB breakpoints: 'mobile-field': '390px' (iPhone 14 Pro baseline for field engineers), 'tablet-port': '768px', 'tablet-land': '1024px'

### Navigation State Rules

1. **Active State**: URL-driven via usePathname(). Visually indicated at all times.
2. **Property Context Persistence**: URL parameter for shareable views (?property={slug}), localStorage for session persistence, Zustand for reactive consumption.
3. **Breadcrumb System**: Every page beyond Level 1 shows: Module > Section > Record Title. Max 4 levels deep.
4. **Back Navigation**: Explicit "Back to {list}" link on every detail page. Critical for mobile PWA context.
5. **Deep Linking**: Every view including filters and pagination state must be deep-linkable via URL.

## Component Library

### Design System Foundation

**Design System**: Triangle Black Design System (TBDS)
**Base**: shadcn/ui (Radix UI primitives + Tailwind CSS)
**Approach**: Copy-paste component ownership. Components live in /src/components/ui/. Teams own and modify -- no external lock-in.

### Design Tokens

```css
:root {
  /* Brand Colors */
  --color-brand-primary:    #0A1628;   /* Triangle Black Navy */
  --color-brand-accent:     #D4AF37;   /* Gold accent */
  --color-brand-surface:    #F8F9FC;   /* Light surface */

  /* Semantic Colors -- Priority */
  --color-critical:         #DC2626;   /* Red */
  --color-high:             #EA580C;   /* Orange */
  --color-medium:           #CA8A04;   /* Amber */
  --color-low:              #16A34A;   /* Green */

  /* Status Colors */
  --color-status-open:        #3B82F6;
  --color-status-in-progress: #8B5CF6;
  --color-status-completed:   #10B981;
  --color-status-overdue:     #EF4444;

  /* Typography */
  --font-sans:   'Inter', sans-serif;
  --font-arabic: 'IBM Plex Arabic', sans-serif;
  --font-mono:   'JetBrains Mono', monospace;

  /* Spacing (8px grid) */
  --space-1: 4px;  --space-2: 8px;  --space-3: 12px;
  --space-4: 16px; --space-5: 20px; --space-6: 24px;
  --space-8: 32px; --space-10: 40px; --space-12: 48px;
  --space-16: 64px;
}
```

### Component Catalog

**Atoms (Primitives -- no internal business logic):**
Button (primary, secondary, ghost, danger, link; sm, md, lg), Input, Textarea, Select (single + multi, searchable, async), Checkbox, RadioGroup, Switch, DatePicker (single, range, RTL calendar), FilePicker (drag-and-drop, multi-file, photo capture on mobile), Badge (solid, outline, soft; semantic colors), Avatar (image + fallback initials; online indicator), Spinner, Skeleton, Tooltip, Icon (Lucide wrapper).

**Molecules (Business-aware -- minimal logic):**
StatusBadge (auto-mapped from enum value), PriorityBadge (CRITICAL through LOW with color), SLAIndicator (progress bar + time remaining, pulsing on breach), UserAvatar (avatar + name + role badge), PropertySelector (dropdown with search, persists selection), CurrencyDisplay (EGP/USD/AED, RTL-aware), DateDisplay (relative time + absolute tooltip, Arabic Hijri option), FileCard (preview with type icon, download/delete), CommentThread (chronological messages + system events), EmptyState (illustration + title + description + action), HealthScoreMeter (circular gauge 0-100 with grade and trend).

**Organisms (Domain-specific):**
DataTable (column config with sortable, filterable, virtual scrolling, export, role-gated columns), KanbanBoard (drag-to-change-status, permission-gated), CalendarView (day/week/month, Arabic RTL week layout), WorkOrderCard (compact card with reference, priority, SLA), SupplierCard (name, status, categories, performance score), QuoteComparisonTable (side-by-side with lowest price highlight), ThreeWayMatchPanel (PO vs Delivery vs Invoice, color-coded), BudgetProgressBar (label + spend + budget + % bar, color thresholds), AIInsightCard (severity, confidence, recommended action), NotificationPanel (drawer, grouped by Today/Yesterday/Earlier), AIAssistantPanel (drawer, chat interface, suggested queries).

### Component File Structure

```
src/
  components/
    ui/                      # TBDS primitives (shadcn/ui base)
    common/                  # Cross-domain composites
      status-badge.tsx
      priority-badge.tsx
      sla-indicator.tsx
      currency-display.tsx
      permission-gate.tsx
      empty-state.tsx
      page-header.tsx
      breadcrumb.tsx
    crm/                     # CRM domain components
      lead-card.tsx
      pipeline-kanban.tsx
      opportunity-card.tsx
      activity-timeline.tsx
    projects/                # Projects domain components
      project-card.tsx
      milestone-timeline.tsx
      snag-list-table.tsx
      variation-order-card.tsx
      file-explorer.tsx
    quotations/              # Quotations domain components
      boq-builder.tsx
      quote-comparison.tsx
      margin-calculator.tsx
      approval-card.tsx
    intelligence/            # Dashboard domain components
      health-score-meter.tsx
      ai-insight-card.tsx
      kpi-widget.tsx
      pipeline-funnel.tsx
    layout/                  # Layout components
      app-layout.tsx
      sidebar.tsx
      topbar.tsx
      mobile-bottom-nav.tsx
      notification-panel.tsx
      ai-assistant-panel.tsx
    mobile/                  # Mobile-specific components
      work-order-execute.tsx
      qr-scanner.tsx
      offline-banner.tsx
```

## State Management

### Architecture Principle

"Put state as close to where it's used as possible. Only lift to global when genuinely global."

### Four State Categories

**Category 1: Server State** -- API data (leads, projects, quotations, etc.)
- Tool: TanStack Query (React Query)
- Why: Caching, background refresh, pagination, optimistic updates, stale-while-revalidate.

**Category 2: Global Client State** -- Auth context, property selection, theme, sidebar, notifications, language
- Tool: Zustand
- Why: Minimal boilerplate. No provider hell. DevTools support. Works outside React.

**Category 3: Local UI State** -- Modal open/closed, form dirty state, dropdown open, accordion expanded
- Tool: React.useState / React.useReducer
- Why: Component-local. No need to globalize.

**Category 4: URL State** -- Filters, pagination, sort, search query
- Tool: nuqs (Next.js-aware URL search params)
- Why: Shareable, deep-linkable, survives page refresh. Browser back/forward works.

### Zustand Store Design

```typescript
interface AppState {
  // Auth
  user: User | null
  isAuthenticated: boolean

  // Property Context
  selectedPropertyId: string | null
  selectedProperty: Property | null
  accessibleProperties: Property[]

  // UI State
  sidebarCollapsed: boolean
  theme: 'light' | 'dark' | 'system'
  language: 'en' | 'ar'
  notificationPanelOpen: boolean
  aiPanelOpen: boolean

  // Notification State
  unreadNotificationCount: number

  // Offline State
  isOnline: boolean
  offlineQueueCount: number

  // Actions
  setUser: (user: User | null) => void
  selectProperty: (propertyId: string) => void
  toggleSidebar: () => void
  setTheme: (theme: Theme) => void
  setLanguage: (lang: Language) => void
}
```

Persisted to localStorage via zustand/middleware persist for theme, language, sidebar state.

### TanStack Query Configuration

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 2,      // 2 minutes
      gcTime: 1000 * 60 * 10,        // 10 minutes
      retry: 3,
      retryDelay: (attempt) => Math.min(1000 * 2 ** attempt, 30000),
      refetchOnWindowFocus: true,
      refetchOnReconnect: true,
    },
    mutations: {
      retry: 1,
      onError: (error) => {
        toast.error(getErrorMessage(error))
      },
    },
  },
})
```

### Query Key Factory

```typescript
export const queryKeys = {
  crm: {
    leads: {
      all: (tenant: string) => ['crm', 'leads', tenant] as const,
      list: (tenant: string, filters: LeadFilters) =>
        ['crm', 'leads', tenant, 'list', filters] as const,
      detail: (tenant: string, id: string) =>
        ['crm', 'leads', tenant, id] as const,
    },
    opportunities: {
      pipeline: (tenant: string) => ['crm', 'opportunities', tenant, 'pipeline'] as const,
      detail: (tenant: string, id: string) =>
        ['crm', 'opportunities', tenant, id] as const,
    },
  },
  projects: {
    list: (tenant: string, filters: ProjectFilters) =>
      ['projects', tenant, 'list', filters] as const,
    detail: (tenant: string, id: string) =>
      ['projects', tenant, id] as const,
    milestones: (tenant: string, projectId: string) =>
      ['projects', tenant, projectId, 'milestones'] as const,
    snags: (tenant: string, projectId: string) =>
      ['projects', tenant, projectId, 'snags'] as const,
  },
  quotations: {
    list: (tenant: string, filters: QuotationFilters) =>
      ['quotations', tenant, 'list', filters] as const,
    boq: (tenant: string, id: string) =>
      ['quotations', tenant, 'boq', id] as const,
  },
  portal: {
    dashboard: (tenant: string, propertyId: string) =>
      ['portal', tenant, propertyId, 'dashboard'] as const,
  },
  intelligence: {
    pipeline: (tenant: string) => ['intelligence', tenant, 'pipeline'] as const,
    revenue: (tenant: string, period: string) =>
      ['intelligence', tenant, 'revenue', period] as const,
    insights: (tenant: string, filters: InsightFilters) =>
      ['intelligence', tenant, 'insights', filters] as const,
  },
}
```

### Optimistic Updates Strategy

Pattern for work order status transitions (and similarly for lead status, milestone status, quotation status):

1. Cancel outgoing refetches for the affected query
2. Snapshot current value from cache
3. Optimistically update cache with new status
4. Return snapshot for rollback
5. On error: roll back to previous value and show toast
6. On settle: always refetch to ensure sync with server

## Forms & Validation

### Stack

- Form state: React Hook Form (performance-first, minimal re-renders)
- Validation: Zod (schema-based, TypeScript-native)
- Integration: @hookform/resolvers/zod
- UI Components: TBDS form components with RHF Controller wrapper

### Form Principles

- Validation on submit FIRST. Then on-blur after first attempt.
- Never show errors before user has interacted with a field.
- Every error message tells the user HOW to fix it.
- Multi-step forms maintain progress -- no data loss on back navigation.
- Autosave drafts for long forms (more than 5 fields) with 2-second debounce.
- Confirmation dialogs for all destructive actions.

### Zod Schema Examples

```typescript
// schemas/lead.schema.ts
export const createLeadSchema = z.object({
  contact_person: z.object({
    full_name: z.string().min(3, 'Name must be at least 3 characters'),
    title: z.string().min(2),
    email: z.string().email('Invalid email address'),
    phone: z.string().min(8, 'Phone number too short'),
  }),
  company_name: z.string().min(2, 'Company name is required'),
  property_name: z.string().optional(),
  property_type: z.enum(['HOTEL', 'RESORT', 'MIXED_USE'], {
    required_error: 'Property type is required',
  }),
  region: z.enum(['CAIRO', 'ALEXANDRIA', 'SHARM', 'HURGHADA', 'OTHER'], {
    required_error: 'Region is required',
  }),
  estimated_value: z.number().positive().optional(),
  source: z.enum(['WEBSITE', 'REFERRAL', 'LINKEDIN', 'EVENT', 'COLD_OUTREACH']),
  interest_areas: z.array(z.string()).max(5, 'Maximum 5 interest areas'),
  description: z.string().max(2000).optional(),
  assigned_to: z.string().uuid().optional(),
})
```

### Multi-Step Form Pattern

Used for: Lead conversion to opportunity, Project creation, Supplier onboarding, Property setup.

Each step has its own Zod schema for validation. Only the current step's fields are validated. Draft state is autosaved to localStorage with debounce. On page reload, user is prompted to restore draft. Progress indicator shows current step out of total steps.

## Arabic RTL & Internationalization

### i18n Architecture

- Library: next-intl
- Strategy: Static extraction -- translations are JSON files, no runtime translation service
- Locales: en (English -- default), ar (Arabic)
- Routing: Per-user preference stored in profile. URL stays clean. Locale resolved server-side.

### File Structure

```
messages/
  en/
    common.json          # Shared terms
    crm.json             # CRM domain terms
    projects.json        # Projects domain terms
    quotations.json      # Quotations domain terms
    portal.json          # Client portal terms
    intelligence.json    # Dashboard terms
    auth.json
    errors.json
    admin.json
  ar/
    common.json          # Arabic translations
    crm.json
    projects.json
    ... (same structure)
```

### RTL Implementation

Global RTL handling via CSS logical properties -- NOT physical properties.

```css
/* CORRECT -- works in both LTR and RTL: */
.correct {
  margin-inline-start: 16px;   /* LTR: margin-left | RTL: margin-right */
  padding-inline-end: 24px;    /* LTR: padding-right | RTL: padding-left */
  border-inline-start: 2px;    /* LTR: border-left | RTL: border-right */
  inset-inline-start: 0;       /* LTR: left: 0 | RTL: right: 0 */
}

/* WRONG -- breaks in RTL: */
.wrong {
  margin-left: 16px;
  padding-right: 24px;
}
```

Tailwind RTL utilities: ms-4 (margin-inline-start), pe-6 (padding-inline-end), start-0 (inset-inline-start).

### Typography in RTL

```css
:root {
  --font-sans: 'Inter', system-ui, sans-serif;
  --font-arabic: 'IBM Plex Arabic', 'Noto Sans Arabic', sans-serif;
}

[dir="rtl"] body {
  font-family: var(--font-arabic), var(--font-sans);
}

/* Arabic text needs more line height, no letter spacing */
.arabic-text {
  font-family: var(--font-arabic);
  line-height: 1.75;
  letter-spacing: 0;
}

/* Numbers remain LTR within RTL context */
[dir="rtl"] .numeric-value {
  direction: ltr;
  unicode-bidi: embed;
}
```

### Icon Mirroring

Directional icons (ChevronRight, ArrowRight, ExternalLink) must be mirrored in RTL using scale-x-[-1]. Implemented via a DirectionalIcon wrapper component that checks the current direction.

### Number and Date Formatting

All formatting uses Intl APIs with locale awareness:
- Currency: Intl.NumberFormat with ar-EG or en-US locale
- Numbers: Configurable Arabic numeral option (ar-u-nu-arab)
- Dates: Gregorian or Hijri calendar option (ar-u-ca-islamic)
- Relative time: Intl.RelativeTimeFormat

### RTL Testing Checklist

Every component must be verified for RTL before shipping:
- Sidebar appears on right in RTL
- Content area fills correctly, no horizontal overflow
- Active navigation indicator on correct side
- Icons that indicate direction are mirrored
- Breadcrumb separators reversed
- Form labels and input text right-aligned
- Select dropdown opens on correct side
- Table columns in logical order, sort indicators on correct side
- Calendar week starts on Saturday for Arabic
- Numbers display LTR within RTL text
- Currency symbol position correct

## Performance Architecture

### Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| LCP (Largest Content Paint) | <1.2s | Core Web Vitals |
| FID / INP | <100ms | Core Web Vitals |
| CLS | <0.1 | Core Web Vitals |
| TTFB (Time to First Byte) | <200ms | Server rendering |
| Dashboard Full Render | <2s | App-level metric |
| List Page Load (25 items) | <800ms | App-level metric |
| Navigation Transition | <300ms | App-level metric |

### Bundle Budget

- Initial JS bundle: <150KB gzipped
- Per-route chunk: <50KB gzipped
- Total first load: <200KB gzipped
- Images: WebP + AVIF, lazy loaded, sized

### Rendering Strategy

| Page | Strategy | Reason |
|------|----------|--------|
| Login / Auth pages | SSG | Static -- no data |
| Dashboard (Health Score) | SSR | Always fresh -- real-time |
| CRM Leads List | SSR | Filtered -- dynamic |
| Project Detail | SSR + ISR | Rich detail, stable |
| BOQ Builder | CSR | Highly interactive |
| Executive Charts | CSR | Real-time data |
| AI Insights Feed | CSR | Polling / live |
| Audit Logs | SSR | Paginated server query |
| Reference Data | SSG + ISR | Rarely changes |

### Streaming

React Suspense streaming on dashboard pages: Shell loads instantly (<200ms), individual widgets stream in as data resolves. Skeleton shown per widget until data arrives. Never blocks the entire page on the slowest widget.

### Code Splitting

Route-level splitting is automatic in Next.js App Router. Additional splitting for heavy components: DataTable, CalendarView, QRScanner, AIAssistantPanel, PDFViewer are dynamically imported.

### Caching Layers

1. **Browser Cache** (Static Assets): JS/CSS/fonts -- immutable, 1 year. Images -- 1 day.
2. **CDN Cache** (Next.js ISR Pages): Asset detail -- 1 hour. Reference data -- 1 day.
3. **React Query Cache** (API Responses): Operational data -- 2 min. Reference data -- 1 hour. Real-time -- 0.
4. **Service Worker Cache** (PWA Offline): Pre-cached for field engineer offline use.

### Image Optimization

All images use next/image -- never raw img tags. Work order attachments use blur placeholder. Avatars fallback to initials. Supplier logos lazy loaded.

## Accessibility

### Standard

WCAG 2.1 Level AA. Full compliance before V1.0 launch. Automated testing (axe-core) + manual testing (keyboard + screen reader). Accessibility is a launch gate -- not a post-launch item.

### Keyboard Navigation

Every interactive element reachable via keyboard. No mouse required for any primary workflow. Visible focus indicator (2px solid brand accent, 2px offset). Focus trapped in modals. Focus restored on modal close. Skip-to-content link on every page. Keyboard shortcuts discoverable via ? key.

### Screen Reader Support

All images have meaningful alt text. All form inputs have associated labels. Dynamic content announced via aria-live. Tables have proper headers. Icons with meaning have aria-label. Status badges communicate meaning via text, not color alone.

### Color Contrast

Minimum ratios: Normal text 4.5:1, Large text 3:1, UI components 3:1. Never use color alone to communicate status -- always pair with icon, label, or pattern.

## V1 vs V2+ Frontend Features

### V1 Scope (Current)

All 7 modules fully functional: Public Website, CRM, Projects, Quotations, Client Portal, Executive Dashboard, Administration. Arabic RTL support. Dark mode. WCAG 2.1 AA accessibility. Desktop + tablet + mobile responsive. PWA with field engineer offline capability (8-hour offline window). Next.js App Router with SSR/SSG/ISR/CSR per page requirements.

### V2+ Planned Additions

| Feature | Version | Description |
|---------|---------|-------------|
| Supplier Portal | V2 | Self-service portal for supplier RFQ responses and PO tracking |
| Engineering Module | V2+ | Work order lifecycle, maintenance scheduling, asset management |
| Maintenance Module | V2+ | Preventive maintenance calendar, compliance tracking, checklists |
| Procurement Module | V2+ | Purchase requisitions, PO lifecycle, three-way match, deliveries |
| Supplier Module | V2+ | Supplier qualification, performance scoring, compliance vault |
| Mobile Native Apps | V2+ | iOS + Android native for field engineers (camera, Bluetooth, sensors) |
| AI Assistant Enhancement | V2+ | Voice input on mobile, proactive insights, natural language queries |
| Offline Expansion | V2+ | Maintenance checklist execution, asset inspection offline |
| Real-time Updates | V2+ | WebSocket for live dashboard data, instant notifications |
| Advanced Reporting | V2+ | Custom report builder, scheduled report delivery, export to Excel |
| Gantt Charts | V2+ | Interactive project scheduling with drag-and-drop milestones |
| Calendar Integration | V3+ | Sync maintenance schedules with Google Calendar, Outlook |

---

*Document Prepared By: Frontend Architecture Team*
*Document Class: Frontend Architecture Layer -- V2 Module Structure*
*Standard References: Next.js App Router Docs, WCAG 2.1, W3C i18n, Core Web Vitals, React Hook Form, TanStack Query v5, Zustand, nuqs*
*Dependencies: 04-BUSINESS-CAPABILITY-MAP.md, 05-OPERATIONAL-WORKFLOWS.md, 10-DOMAIN-DRIVEN-DESIGN.md, 14-API-ARCHITECTURE.md*
*Version: 2.0 | Status: Draft*