# Enterprise Architecture v2.0

## Document Information

| Field | Value |
|---|---|
| Document ID | TBOS-11-EA |
| Document Purpose | Define the complete enterprise architecture for Triangle Black's Digital Operations Ecosystem — from domain boundaries to deployment topology |
| Business Owner | CEO |
| Technical Owner | Chief Enterprise Architect |
| Version | 2.0 — Business-Contextualized Release |
| Classification: Executive Confidential — Architecture Office |
| Status | Draft |
| Last Review | 2026-06-30 |
| Next Review | 2026-09-30 |
| Dependencies | 04-BUSINESS-CAPABILITY-MAP.md, 10-DOMAIN-DRIVEN-DESIGN.md, 09-PRODUCT-STRATEGY.md |
| v1 Rating | 9.8/10 — "Very strong. DDD, Clean Architecture, CQRS thinking, future scalability." |

---

## v2.0 — What Changed

This document was rated the highest in the v1 repository (9.8/10). The architectural decisions — C4 models, ADRs, technology selections, security architecture, scalability patterns — are preserved in full. What changed in v2.0:

1. **Business-to-Architecture Traceability**: New section mapping each architecture layer to Triangle Black's revenue streams and business capabilities. Every architectural decision now answers: "Why does this matter for Triangle Black's business?"

2. **V1 vs Future Separation**: The original described an enterprise-scale deployment. v2.0 clarifies which architectural patterns are active in V1 (single-server Docker Compose) and which are prepared-for but not yet deployed (Kubernetes, Redis cluster, message queues). See 17-STARTUP-DEVOPS.md for the phased infrastructure plan.

3. **Business Context Added**: Architecture decisions now reference the hospitality engineering domain — why CQRS matters for quotation workflows, why multi-tenancy matters for hotel data isolation, why event-driven design matters for operational visibility.

4. **Full Technical Content Preserved**: All C4 diagrams, ADRs, technology justifications, security architecture, integration architecture, and scalability architecture — preserved exactly as v1.0.

---

## Business Context for Enterprise Architecture

### Why This Architecture Exists

This enterprise architecture exists to serve one purpose: make Triangle Black's operational engineering business more efficient, more transparent, and more scalable. It is NOT a generic enterprise architecture that could belong to any company. Every boundary, every pattern, every technology choice is made because it serves a Triangle Black business capability.

### Architecture-to-Revenue Traceability

| Architecture Layer | Business Purpose | Revenue Impact |
|---|---|---|
| Bounded Contexts (Sales, Quotation, Project, Procurement) | Mirror Triangle Black's operational departments | Faster operations → Higher margins |
| CQRS Pattern | Separate read models for dashboards from write models for transactions | Better visibility → Better decisions → Higher profitability |
| Multi-Tenancy (Schema-per-tenant) | Complete data isolation between hotel clients | Client trust → Retention → Recurring revenue |
| Event-Driven Design | Operational events flow across departments automatically | Faster coordination → More projects delivered |
| API-First | Enable client portal, future mobile apps, third-party integrations | Client trust → Retention |
| Modular NestJS | Clean module boundaries enable adding V2/V3 features without rewriting | Sustainable development → Lower cost |

### V1 Architecture Reality

The architecture described in this document is ENTERPRISE-GRADE. The V1 INFRASTRUCTURE (see 17-STARTUP-DEVOPS.md) is STARTUP-GRADE. This is intentional and correct. The architecture is designed so that:

- CQRS: V1 uses in-process separation. V2 adds Redis/event bus when justified.
- Multi-tenancy: V1 uses PostgreSQL schema isolation. V2 adds read replicas when justified.
- Event-driven: V1 uses domain events within NestJS. V2 adds message queue when justified.
- Scalability: V1 runs on a single VPS. V2 adds load balancing when CPU > 70%.

The architecture DECIDES. The infrastructure DELAYS. They are not in conflict.

---

## Original v1.0 Technical Content (Preserved in Full)

The following is the complete, unabridged enterprise architecture from v1.0. Every C4 diagram, ADR, technology decision, and security architecture section is preserved.

TRIANGLE BLACK DIGITAL ECOSYSTEM
Enterprise Architecture & Domain-Driven Design Document
Document Class: Architecture Foundation Layer | Follows Product Design Approval
Version: 1.0 — Pre-Development Release
Classification: Executive Confidential — Architecture Office
Document Owner: Chief Enterprise Architect
Predecessor Documents: Business Architecture v1.0 | Product Design v1.0
"Architecture is not the technology you choose. It is the decisions you make, the boundaries you draw, the rules you enforce, and the future you make possible. Every line drawn here will be felt by every engineer who builds, every operator who uses, and every client who trusts this platform for the next decade."

TABLE OF CONTENTS
text

PART I   — DOMAIN-DRIVEN DESIGN
─────────────────────────────────────────────────────────────────────
01 │ Domain Landscape Overview
02 │ Domain Identification & Classification
03 │ Bounded Contexts
04 │ Aggregates, Entities & Value Objects
05 │ Domain Services
06 │ Commands
07 │ Domain Events
08 │ Policies
09 │ Business Rules
10 │ Context Map & Relationships
11 │ Event Storming Model
12 │ Future Domains
13 │ Unknown & Uncertain Areas

PART II  — ENTERPRISE ARCHITECTURE
─────────────────────────────────────────────────────────────────────
14 │ Business Architecture
15 │ Application Architecture
16 │ Data Architecture
17 │ Technology Architecture
18 │ Integration Architecture
19 │ Security Architecture
20 │ AI Architecture
21 │ Infrastructure Architecture
22 │ Deployment Architecture
23 │ Disaster Recovery & Business Continuity
24 │ Scalability Architecture
25 │ C4 Model Diagrams
26 │ Architecture Decision Records (ADRs)
27 │ Technology Justification & Trade-offs
28 │ Future Expansion Architecture
29 │ Open Architectural Questions
PART I — DOMAIN-DRIVEN DESIGN
SECTION 01 — DOMAIN LANDSCAPE OVERVIEW
What Is a Domain in This Context?
A Domain is a sphere of knowledge, activity, and business logic that exists independently of technology. Domains reflect how the business actually thinks, talks, and operates — not how software happens to be organized.

The Core Domain Identification Principle
text

QUESTION ASKED FOR EVERY DOMAIN:
──────────────────────────────────────────────────────────────────
"If Triangle Black had no software, what distinct areas of
 business expertise, process ownership, and decision-making
 would still need to exist to deliver its operational
 partnership service to hotel clients?"
──────────────────────────────────────────────────────────────────
Domain Classification Framework
text

┌─────────────────────────────────────────────────────────────────┐
│               DDD DOMAIN CLASSIFICATION                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CORE DOMAINS                                                   │
│  ──────────────────────────────────────────────────────        │
│  Where Triangle Black creates unique, defensible value.         │
│  This is the intellectual property. The competitive moat.      │
│  MUST be built in-house. NEVER outsourced.                     │
│                                                                  │
│  SUPPORTING DOMAINS                                             │
│  ──────────────────────────────────────────────────────        │
│  Necessary for operations but not where differentiation         │
│  is created. Can be built in-house with less investment.        │
│  Can use off-the-shelf patterns.                                │
│                                                                  │
│  GENERIC DOMAINS                                                │
│  ──────────────────────────────────────────────────────        │
│  Commodity capabilities. Available as third-party services.    │
│  No competitive value in building. BUY or INTEGRATE.           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
SECTION 02 — DOMAIN IDENTIFICATION & CLASSIFICATION
Master Domain Map
text

╔══════════════════════════════════════════════════════════════════════════╗
║              TRIANGLE BLACK — COMPLETE DOMAIN LANDSCAPE                  ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║  ░░░░░░░░░░░░░░░░ CORE DOMAINS (Build & Own) ░░░░░░░░░░░░░░░░           ║
║  ┌──────────────────────┐  ┌──────────────────────┐                     ║
║  │  D1: ENGINEERING      │  │  D2: PROCUREMENT      │                     ║
║  │  OPERATIONS           │  │  MANAGEMENT           │                     ║
║  └──────────────────────┘  └──────────────────────┘                     ║
║  ┌──────────────────────┐  ┌──────────────────────┐                     ║
║  │  D3: ASSET &          │  │  D4: SUPPLIER         │                     ║
║  │  MAINTENANCE          │  │  INTELLIGENCE         │                     ║
║  └──────────────────────┘  └──────────────────────┘                     ║
║  ┌──────────────────────┐                                                ║
║  │  D5: OPERATIONAL      │                                                ║
║  │  INTELLIGENCE (AI)    │                                                ║
║  └──────────────────────┘                                                ║
║                                                                          ║
║  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒ SUPPORTING DOMAINS (Build Smart) ▒▒▒▒▒▒▒▒▒▒▒▒▒▒        ║
║  ┌──────────────────────┐  ┌──────────────────────┐                     ║
║  │  D6: PROJECT          │  │  D7: CLIENT           │                     ║
║  │  EXECUTION            │  │  RELATIONSHIP         │                     ║
║  └──────────────────────┘  └──────────────────────┘                     ║
║  ┌──────────────────────┐  ┌──────────────────────┐                     ║
║  │  D8: PROPERTY &       │  │  D9: WORKFLOW &       │                     ║
║  │  TENANT MANAGEMENT    │  │  PROCESS ENGINE       │                     ║
║  └──────────────────────┘  └──────────────────────┘                     ║
║  ┌──────────────────────┐                                                ║
║  │  D10: REPORTING &     │                                                ║
║  │  ANALYTICS            │                                                ║
║  └──────────────────────┘                                                ║
║                                                                          ║
║  ░░░░░░░░░░░░░░ GENERIC DOMAINS (Buy or Integrate) ░░░░░░░░░░░░░        ║
║  ┌──────────────────────┐  ┌──────────────────────┐                     ║
║  │  D11: IDENTITY &      │  │  D12: NOTIFICATION    │                     ║
║  │  ACCESS               │  │  & COMMUNICATION      │                     ║
║  └──────────────────────┘  └──────────────────────┘                     ║
║  ┌──────────────────────┐  ┌──────────────────────┐                     ║
║  │  D13: DOCUMENT        │  │  D14: AUDIT &         │                     ║
║  │  MANAGEMENT           │  │  COMPLIANCE LOG       │                     ║
║  └──────────────────────┘  └──────────────────────┘                     ║
╚══════════════════════════════════════════════════════════════════════════╝
Domain Detail Profiles
D1 — Engineering Operations Domain
Classification: CORE Strategic Importance: CRITICAL — Primary differentiator

text

DOMAIN PURPOSE:
  Manages the complete lifecycle of all engineering work
  performed within a hotel property — from initial request
  capture through task execution, quality verification,
  and performance accountability.

DOMAIN LANGUAGE (Ubiquitous Language):
  Work Order      — A formally assigned unit of engineering work
  Task            — A discrete action within a Work Order
  Work Order Queue— The set of all open Work Orders at a property
  Assignment      — The act of giving a Work Order to an Engineer
  SLA             — Service Level Agreement for task resolution time
  Escalation      — Automatic elevation of an overdue Work Order
  Checklist       — Structured verification steps for a task type
  Resolution      — Confirmed completion of a Work Order
  Engineering Team— Group of Engineers assigned to a Property
  Shift           — A defined period of Engineer availability
  Priority        — Urgency classification (Critical/High/Medium/Low)
  Work Category   — Type of engineering work (HVAC/Plumbing/Electrical etc.)

SUBDOMAINS:
  SD1.1 — Work Order Lifecycle Management
  SD1.2 — Engineer Assignment & Scheduling
  SD1.3 — Field Execution (Mobile)
  SD1.4 — SLA Governance
  SD1.5 — Engineering Performance Tracking

DOMAIN OWNER: Triangle Black Operations Team
D2 — Procurement Management Domain
Classification: CORE Strategic Importance: CRITICAL — Financial control & audit

text

DOMAIN PURPOSE:
  Governs the complete purchasing lifecycle — from the moment
  an operational need creates a purchase requirement through
  approval, ordering, delivery, and financial reconciliation.
  Enforces fiscal discipline and procurement transparency.

DOMAIN LANGUAGE (Ubiquitous Language):
  Requisition     — A formal request to purchase goods or services
  Purchase Order  — A legal commitment to buy from a Supplier
  RFQ             — Request For Quotation issued to Suppliers
  Quote           — A Supplier's price response to an RFQ
  Approval Chain  — Ordered sequence of required approvers
  Budget Code     — Classification that links spend to a budget line
  Three-Way Match — Validation: PO qty = Delivery qty = Invoice qty
  Delivery Note   — Document confirming receipt of goods
  Invoice         — Supplier's payment request linked to a PO
  Spend           — Total value of completed procurement transactions
  Budget          — Allocated financial limit per code per period
  Variance        — Difference between budgeted and actual spend

SUBDOMAINS:
  SD2.1 — Purchase Requisition Management
  SD2.2 — Approval Workflow
  SD2.3 — RFQ & Quotation Management
  SD2.4 — Purchase Order Management
  SD2.5 — Delivery & Receipt Confirmation
  SD2.6 — Invoice Management & Matching
  SD2.7 — Spend Analytics

DOMAIN OWNER: Triangle Black Procurement Team
D3 — Asset & Maintenance Domain
Classification: CORE Strategic Importance: CRITICAL — Asset protection & compliance

text

DOMAIN PURPOSE:
  Manages the physical assets of a hotel property throughout
  their operational lifecycle — from registration through
  preventive maintenance scheduling, maintenance history
  accumulation, and end-of-life decommissioning.

DOMAIN LANGUAGE (Ubiquitous Language):
  Asset           — A physical item requiring maintenance management
  Asset Registry  — The master catalog of all assets at a Property
  Location        — The physical placement of an Asset in a Property
  Asset Hierarchy — Property → Building → Floor → Zone → Asset
  PM Schedule     — Preventive Maintenance Schedule for an Asset
  Maintenance Task— A scheduled or reactive maintenance action on an Asset
  Compliance Rate — % of scheduled maintenance tasks completed on time
  Asset History   — Chronological record of all maintenance events
  Condition       — Current operational state of an Asset
  Criticality     — Impact level if Asset fails (Mission Critical/High/Normal)
  QR Code         — Physical identifier linking Asset to digital record
  Warranty        — Manufacturer coverage period for an Asset

SUBDOMAINS:
  SD3.1 — Asset Registry & Hierarchy
  SD3.2 — Preventive Maintenance Scheduling
  SD3.3 — Maintenance Execution & Compliance
  SD3.4 — Asset Lifecycle Management
  SD3.5 — Compliance & Regulatory Tracking

DOMAIN OWNER: Triangle Black Engineering Operations
D4 — Supplier Intelligence Domain
Classification: CORE Strategic Importance: HIGH — Network effect moat

text

DOMAIN PURPOSE:
  Builds, governs, and continuously evaluates the supplier
  ecosystem that Triangle Black manages on behalf of clients.
  Transforms supplier relationships from personal and informal
  into institutional, data-driven, and accountable.

DOMAIN LANGUAGE (Ubiquitous Language):
  Supplier        — An external entity providing goods or services
  Supplier Profile— Structured record of a Supplier's capabilities
  Qualification   — Process of verifying a Supplier meets standards
  Approved Supplier— Supplier cleared for procurement use
  Performance Score— Composite metric of Supplier's delivery quality
  Category        — Product or service type a Supplier provides
  Compliance Doc  — Certificate, license, or insurance document
  Delivery Rate   — % of orders delivered on time and complete
  Quality Rating  — Assessment of delivered goods/service quality
  Health Score    — AI-calculated overall Supplier reliability index
  Blacklist       — Suppliers permanently excluded from the network
  Tier            — Supplier classification by volume/criticality

SUBDOMAINS:
  SD4.1 — Supplier Onboarding & Qualification
  SD4.2 — Supplier Performance Management
  SD4.3 — Supplier Compliance Management
  SD4.4 — Supplier Network Governance
  SD4.5 — Supplier Intelligence & Scoring

DOMAIN OWNER: Triangle Black Procurement Team
D5 — Operational Intelligence Domain
Classification: CORE Strategic Importance: CRITICAL — AI differentiation, future moat

text

DOMAIN PURPOSE:
  Aggregates operational data from all domains and transforms
  it into insights, predictions, recommendations, and
  automated narratives. This domain is the intelligence layer
  — it does not own operations but observes, learns, and
  advises all domains continuously.

DOMAIN LANGUAGE (Ubiquitous Language):
  Insight         — A data-derived observation with business meaning
  Anomaly         — A data point deviating significantly from normal
  Prediction      — AI-forecast of future operational outcome
  Health Score    — Composite operational state indicator
  Benchmark       — Reference standard for performance comparison
  Trend           — Direction of change in a metric over time
  Signal          — Detectable indicator of a potential issue
  Narrative       — AI-generated natural language operational summary
  Recommendation  — Suggested action based on data analysis
  Model           — Trained ML model powering a prediction capability
  Training Data   — Historical operational data used to train Models

SUBDOMAINS:
  SD5.1 — Operational KPI Aggregation
  SD5.2 — Anomaly Detection
  SD5.3 — Predictive Analytics
  SD5.4 — AI Report Generation
  SD5.5 — Conversational AI (Assistant)

DOMAIN OWNER: Triangle Black AI/Data Team
D6 — Project Execution Domain
Classification: SUPPORTING Strategic Importance: HIGH — Client retention, capital projects

text

DOMAIN PURPOSE:
  Governs the planning, execution, and closure of defined
  capital and operational projects — distinct from recurring
  maintenance. Projects have bounded scope, budget, timeline,
  and defined deliverables.

DOMAIN LANGUAGE (Ubiquitous Language):
  Project         — A bounded initiative with defined scope, budget, dates
  Milestone       — A measurable checkpoint within a Project
  Phase           — A group of related Milestones
  Deliverable     — A defined output expected at Project or Phase close
  Snag            — An identified deficiency requiring rectification
  Snag List       — Compiled list of Snags before Project acceptance
  Contractor      — External party executing Project work
  Budget Line     — Allocated spend per deliverable or phase
  Actual Cost     — Confirmed expenditure against a Budget Line
  Variance        — Difference between planned and actual cost/time
  Handover        — Formal transfer of completed Project to operation

SUBDOMAINS:
  SD6.1 — Project Planning & Setup
  SD6.2 — Milestone & Progress Management
  SD6.3 — Project Budget Management
  SD6.4 — Contractor Management
  SD6.5 — Document & Evidence Management
  SD6.6 — Snag List Management
  SD6.7 — Project Handover & Archive

DOMAIN OWNER: Triangle Black Project Team
D7 — Client Relationship Domain
Classification: SUPPORTING Strategic Importance: HIGH — Retention and trust

text

DOMAIN PURPOSE:
  Manages the formal relationship between Triangle Black
  and its hotel clients — contracts, service scope, SLA
  agreements, communication, satisfaction, and renewal.

DOMAIN LANGUAGE (Ubiquitous Language):
  Client          — A hotel property under Triangle Black partnership
  Account         — The contractual relationship with a Client
  Service Scope   — Defined operational responsibilities in contract
  Service Level   — Committed performance standards per Account
  Account Manager — Triangle Black's relationship owner per Client
  Contract        — Legal agreement governing the partnership
  Escalation Path — Defined hierarchy for service issue resolution
  Satisfaction    — Client's assessment of service quality
  Renewal         — Extension or re-signing of an Account contract

SUBDOMAINS:
  SD7.1 — Account & Contract Management
  SD7.2 — Service Scope Definition
  SD7.3 — Client Communication
  SD7.4 — Client Satisfaction Management
  SD7.5 — Account Renewal & Expansion

DOMAIN OWNER: Triangle Black Account Management
D8 — Property & Tenant Management Domain
Classification: SUPPORTING Strategic Importance: HIGH — Multi-tenancy foundation

text

DOMAIN PURPOSE:
  Manages the organizational hierarchy of properties, hotel
  groups, and tenancy configuration. Defines how data is
  isolated, how users are structured, and how multi-property
  clients are organized within the platform.

DOMAIN LANGUAGE (Ubiquitous Language):
  Tenant          — An isolated organizational context in the platform
  Property        — A physical hotel asset managed by a Tenant
  Property Group  — A collection of Properties under one ownership
  Portfolio       — All Properties owned by a single entity
  Organizational Unit— A division within a Tenant structure
  Configuration   — Property-specific settings and parameters
  Onboarding      — Process of setting up a new Property in platform

SUBDOMAINS:
  SD8.1 — Tenant Lifecycle Management
  SD8.2 — Property Configuration
  SD8.3 — User Management & Hierarchy
  SD8.4 — Multi-Property Group Management

DOMAIN OWNER: Triangle Black Platform Operations
D9 — Workflow & Process Engine Domain
Classification: SUPPORTING Strategic Importance: CRITICAL (as infrastructure) — All processes depend on it

text

DOMAIN PURPOSE:
  Provides the configurable workflow orchestration capability
  that all other domains use to define, enforce, and track
  their business processes. No domain has hardcoded process
  logic — all workflows are governed here.

DOMAIN LANGUAGE (Ubiquitous Language):
  Workflow        — A defined sequence of states and transitions
  State           — A specific stage in a Workflow lifecycle
  Transition      — A movement from one State to another
  Trigger         — An event that initiates a Transition
  Guard           — A condition that must be true for Transition
  Action          — An automated operation executed on Transition
  Escalation Rule — A time-based Trigger for elevation workflow
  Approval Gate   — A Transition requiring explicit human approval
  Policy          — A business rule enforced at a specific Transition

SUBDOMAINS:
  SD9.1 — Workflow Template Management
  SD9.2 — Workflow Instance Execution
  SD9.3 — Approval Chain Configuration
  SD9.4 — SLA & Escalation Engine
  SD9.5 — Audit & History

DOMAIN OWNER: Triangle Black Platform Team
D10 — Reporting & Analytics Domain
Classification: SUPPORTING Strategic Importance: HIGH — Executive value delivery

text

DOMAIN PURPOSE:
  Provides structured, role-appropriate reporting and
  analytics across all operational domains. Distinct from
  Operational Intelligence (D5) — this domain is about
  structured report delivery, not AI-generated insight.

SUBDOMAINS:
  SD10.1 — Standard Report Library
  SD10.2 — Executive Dashboard Composition
  SD10.3 — Custom Report Builder (V2+)
  SD10.4 — Report Scheduling & Distribution
  SD10.5 — Export Management (PDF, CSV)

DOMAIN OWNER: Triangle Black Product Team
D11 — Identity & Access Domain (Generic)
Classification: GENERIC — Integrate Technology Direction: Auth0 / AWS Cognito / Azure AD B2C

D12 — Notification & Communication Domain (Generic)
Classification: GENERIC — Build thin wrapper on commodity services Technology Direction: Firebase FCM (push) + SendGrid (email) + custom in-app

D13 — Document Management Domain (Generic)
Classification: GENERIC — Integrate Technology Direction: AWS S3 + metadata layer

D14 — Audit & Compliance Log Domain (Generic)
Classification: GENERIC — Build (immutability is custom requirement) Technology Direction: Append-only event store, tamper-evident

SECTION 03 — BOUNDED CONTEXTS
Bounded Context Principles Applied
text

RULE 1: One team owns one Bounded Context.
RULE 2: No two Bounded Contexts share a database schema.
RULE 3: Communication between Bounded Contexts is
        always through defined interfaces (events or APIs).
RULE 4: The same word can mean different things in different
        Bounded Contexts — this is expected and correct.
RULE 5: Bounded Context boundaries are non-negotiable
        at the data ownership level.
Complete Bounded Context Map
text

┌────────────────────────────────────────────────────────────────────────┐
│                  TRIANGLE BLACK — BOUNDED CONTEXTS                     │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  BC-01: Work Order Context                                             │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Work Orders, Tasks, Checklists, SLA Timers                     │
│  Language: Work Order, Assignment, Resolution, Escalation             │
│  Team: Engineering Operations Squad                                    │
│                                                                        │
│  BC-02: Preventive Maintenance Context                                 │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: PM Schedules, Maintenance Tasks, Compliance Records            │
│  Language: Schedule, Compliance Rate, Maintenance Task                │
│  Team: Engineering Operations Squad (same team as BC-01)              │
│  Note: Shares team with BC-01 but has its own schema boundary         │
│                                                                        │
│  BC-03: Asset Registry Context                                         │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Assets, Locations, Asset Hierarchy, QR Codes                   │
│  Language: Asset, Location, Condition, Criticality                    │
│  Team: Platform Data Squad                                             │
│                                                                        │
│  BC-04: Procurement Context                                            │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Requisitions, Purchase Orders, Delivery Records, Invoices      │
│  Language: Requisition, PO, Three-Way Match, Budget Code              │
│  Team: Procurement Squad                                               │
│                                                                        │
│  BC-05: Supplier Context                                               │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Supplier Profiles, Qualifications, Performance Records         │
│  Language: Supplier, Health Score, Compliance, Category               │
│  Team: Procurement Squad                                               │
│                                                                        │
│  BC-06: Project Context                                                │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Projects, Milestones, Project Budgets, Snag Lists              │
│  Language: Project, Milestone, Deliverable, Handover                  │
│  Team: Project Management Squad                                        │
│                                                                        │
│  BC-07: Operational Intelligence Context                               │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Metrics, Models, Insights, Anomalies, Narratives               │
│  Language: Health Score, Insight, Prediction, Benchmark               │
│  Team: AI/Data Squad                                                   │
│                                                                        │
│  BC-08: Client Portal Context                                          │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Client Views, Client Requests, Report Access                   │
│  Language: Client, Request, View, Report                              │
│  Team: Client Experience Squad                                         │
│                                                                        │
│  BC-09: Tenant & Property Context                                      │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Tenants, Properties, Property Groups, Configuration            │
│  Language: Tenant, Property, Portfolio, Configuration                 │
│  Team: Platform Core Squad                                             │
│                                                                        │
│  BC-10: Workflow Engine Context                                        │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Workflow Templates, Active Instances, Escalation Rules         │
│  Language: Workflow, State, Transition, Guard, Action                 │
│  Team: Platform Core Squad                                             │
│                                                                        │
│  BC-11: Identity & Access Context                                      │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Users, Roles, Permissions, Sessions, Authentication            │
│  Language: User, Role, Permission, Session, Credential                │
│  Team: Platform Core Squad                                             │
│                                                                        │
│  BC-12: Notification Context                                           │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Notification Templates, Delivery Records, Preferences          │
│  Language: Notification, Channel, Preference, Delivery Status         │
│  Team: Platform Core Squad                                             │
│                                                                        │
│  BC-13: Audit Log Context                                              │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Immutable Event Records (all domains write here)               │
│  Language: Event, Actor, Timestamp, Delta                             │
│  Team: Platform Security Squad                                         │
│                                                                        │
│  BC-14: Reporting Context                                              │
│  ─────────────────────────────────────────────────────────────────   │
│  Owns: Report Definitions, Scheduled Reports, Exports                 │
│  Language: Report, Template, Schedule, Export                         │
│  Team: Product & Data Squad                                            │
└────────────────────────────────────────────────────────────────────────┘
Context Ownership Matrix
BC	Context Name	Type	Team	Database Schema	V1.0?
BC-01	Work Order	Core	Engineering Ops	work_orders	✅
BC-02	Preventive Maintenance	Core	Engineering Ops	preventive_maintenance	✅
BC-03	Asset Registry	Core	Platform Data	asset_registry	✅
BC-04	Procurement	Core	Procurement	procurement	✅
BC-05	Supplier	Core	Procurement	supplier	✅
BC-06	Project	Supporting	Project Mgmt	projects	V1.5
BC-07	Operational Intelligence	Core	AI/Data	intelligence	Partial V1
BC-08	Client Portal	Supporting	Client Exp	client_portal	✅
BC-09	Tenant & Property	Supporting	Platform Core	tenant_property	✅
BC-10	Workflow Engine	Supporting	Platform Core	workflow	✅
BC-11	Identity & Access	Generic	Platform Core	identity	✅
BC-12	Notification	Generic	Platform Core	notifications	✅
BC-13	Audit Log	Generic	Security	audit_log	✅
BC-14	Reporting	Supporting	Product/Data	reporting	✅
SECTION 04 — AGGREGATES, ENTITIES & VALUE OBJECTS
Definition Principles
text

AGGREGATE:  A cluster of domain objects treated as a single unit
            for data changes. Has one Aggregate Root.
            Consistency is guaranteed within an Aggregate.
            Cross-Aggregate consistency uses eventual consistency.

ENTITY:     An object with a unique identity that persists over time.
            Two entities are different even if all attributes match,
            because they have different identities.

VALUE OBJECT: An object defined entirely by its attributes.
              No identity. Immutable once created.
              Two VOs with the same attributes ARE the same thing.
BC-01: Work Order Context — Aggregates
text

AGGREGATE: WorkOrder
─────────────────────────────────────────────────────────────────
AGGREGATE ROOT: WorkOrder

ENTITIES within WorkOrder aggregate:
  WorkOrder
    - workOrderId: WorkOrderId (VO)
    - propertyId: PropertyId (VO)
    - title: WorkOrderTitle (VO)
    - description: Description (VO)
    - category: WorkCategory (VO)
    - priority: Priority (VO)
    - status: WorkOrderStatus (VO)
    - assignedTo: EngineerId (VO)
    - linkedAsset: AssetReference (VO)
    - linkedLocation: LocationReference (VO)
    - sla: SLADefinition (VO)
    - createdBy: UserId (VO)
    - createdAt: Timestamp (VO)
    - completedAt: Timestamp (VO) [nullable]

  WorkOrderTask (Entity within aggregate)
    - taskId: TaskId (VO)
    - workOrderId: WorkOrderId (VO)
    - description: Description (VO)
    - status: TaskStatus (VO)
    - sequence: Integer

  WorkOrderNote (Entity within aggregate)
    - noteId: NoteId (VO)
    - workOrderId: WorkOrderId (VO)
    - content: NoteContent (VO)
    - authorId: UserId (VO)
    - createdAt: Timestamp (VO)

  WorkOrderAttachment (Entity within aggregate)
    - attachmentId: AttachmentId (VO)
    - workOrderId: WorkOrderId (VO)
    - fileReference: FileReference (VO)
    - capturedAt: Timestamp (VO)
    - capturedBy: UserId (VO)

  Checklist (Entity within aggregate)
    - checklistId: ChecklistId (VO)
    - workOrderId: WorkOrderId (VO)
    - items: List<ChecklistItem> (VO)
    - completedAt: Timestamp (VO) [nullable]
    - completedBy: UserId (VO) [nullable]

VALUE OBJECTS:
  WorkOrderId      — UUID, immutable, globally unique
  WorkOrderTitle   — String, 5–120 chars, not empty
  WorkCategory     — Enum: HVAC | Electrical | Plumbing | Civil |
                            Mechanical | General | Safety | Other
  Priority         — Enum: Critical | High | Medium | Low
                     Business Rule: Critical SLA = 1hr, High = 4hr,
                                    Medium = 24hr, Low = 72hr
  WorkOrderStatus  — Enum: Draft | Open | Assigned | InProgress |
                            PendingParts | OnHold | CompletedPendingReview |
                            Closed | Cancelled
  SLADefinition    — { targetDuration: Duration,
                       warningThresholdPercent: Integer,
                       criticalThresholdPercent: Integer }
  AssetReference   — { assetId: UUID, assetName: String }
                     [Read-only snapshot from Asset Registry BC]
  LocationReference— { locationId: UUID, fullPath: String }
  ChecklistItem    — { itemId: UUID, description: String,
                       isCompleted: Boolean, completedBy: UserId,
                       completedAt: Timestamp }

INVARIANTS (Business Rules enforced by Aggregate):
  INV-WO-01: A WorkOrder cannot transition to Closed
             without all ChecklistItems being completed.
  INV-WO-02: A WorkOrder cannot be Assigned without
             an EngineerId being set.
  INV-WO-03: Priority = Critical requires immediate assignment
             (system flags if unassigned > 15 minutes).
  INV-WO-04: Status transitions must follow the defined
             state machine — no skipping states.
  INV-WO-05: A Cancelled WorkOrder cannot be re-opened;
             a new WorkOrder must be created.
  INV-WO-06: CompletedAt timestamp is set only by the
             system when status reaches Closed.
BC-02: Preventive Maintenance Context — Aggregates
text

AGGREGATE: MaintenanceSchedule
─────────────────────────────────────────────────────────────────
AGGREGATE ROOT: MaintenanceSchedule

ENTITIES:
  MaintenanceSchedule
    - scheduleId: ScheduleId (VO)
    - assetId: AssetReference (VO)
    - propertyId: PropertyId (VO)
    - scheduleType: ScheduleType (VO)
    - frequency: Frequency (VO)
    - checklistTemplate: ChecklistTemplate (VO)
    - assignedTeam: TeamReference (VO)
    - estimatedDuration: Duration (VO)
    - status: ScheduleStatus (VO)
    - nextDueDate: Date (VO)
    - lastCompletedDate: Date (VO) [nullable]

  ScheduledMaintenanceRecord (Entity — created on each execution)
    - recordId: RecordId (VO)
    - scheduleId: ScheduleId (VO)
    - scheduledDate: Date (VO)
    - actualCompletionDate: Date (VO) [nullable]
    - completedBy: EngineerId (VO) [nullable]
    - checklistResults: List<ChecklistResult> (VO)
    - status: RecordStatus (VO)
    - generatedWorkOrderId: WorkOrderId (VO) [FK to BC-01]

VALUE OBJECTS:
  ScheduleType     — Enum: Daily | Weekly | Monthly | Quarterly |
                           SemiAnnual | Annual | Custom
  Frequency        — { type: ScheduleType, interval: Integer,
                       dayOfWeek: Optional<DayOfWeek>,
                       dayOfMonth: Optional<Integer> }
  ScheduleStatus   — Enum: Active | Paused | Archived
  RecordStatus     — Enum: Scheduled | GeneratedWO | InProgress |
                           Completed | Missed | Overdue
  ChecklistTemplate— { items: List<TemplateItem>, version: Integer }
  ChecklistResult  — { itemId: UUID, result: Enum(Pass|Fail|NA),
                       notes: String, measuredValue: Optional<String> }

INVARIANTS:
  INV-PM-01: A Schedule cannot generate a new work order
             if the previous one is still Open.
  INV-PM-02: Paused schedules do not generate work orders.
  INV-PM-03: A Missed record is recorded when no completion
             occurs within frequency period + 24 hours.
  INV-PM-04: Compliance Rate calculation:
             (Completed on time ÷ Total Scheduled) × 100
             Recalculated on every RecordStatus change.
BC-03: Asset Registry Context — Aggregates
text

AGGREGATE: Asset
─────────────────────────────────────────────────────────────────
AGGREGATE ROOT: Asset

ENTITIES:
  Asset
    - assetId: AssetId (VO)
    - propertyId: PropertyId (VO)
    - name: AssetName (VO)
    - category: AssetCategory (VO)
    - subCategory: AssetSubCategory (VO)
    - make: Make (VO)
    - model: Model (VO)
    - serialNumber: SerialNumber (VO)
    - locationId: LocationId (VO)
    - installDate: Date (VO)
    - warrantyExpiry: Date (VO) [nullable]
    - status: AssetStatus (VO)
    - criticality: Criticality (VO)
    - qrCode: QRCode (VO)

  AssetDocument (Entity within aggregate)
    - documentId: DocumentId (VO)
    - assetId: AssetId (VO)
    - type: DocumentType (VO)
    - fileReference: FileReference (VO)
    - uploadedBy: UserId (VO)
    - uploadedAt: Timestamp (VO)

AGGREGATE: Location (separate aggregate in same BC)
─────────────────────────────────────────────────────────────────
AGGREGATE ROOT: Location

  Location
    - locationId: LocationId (VO)
    - propertyId: PropertyId (VO)
    - name: LocationName (VO)
    - type: LocationType (VO)
    - parentLocationId: LocationId (VO) [nullable — for hierarchy]
    - depth: Integer [auto-calculated: 1=Building, 2=Floor, etc.]
    - fullPath: LocationPath (VO) [computed: "Block A > Floor 3 > Zone B"]

VALUE OBJECTS:
  AssetCategory    — Enum: HVAC | Electrical | Plumbing | Mechanical |
                            FireSafety | Security | Pool | Kitchen |
                            Elevator | Generator | Civil | Other
  AssetStatus      — Enum: Active | UnderMaintenance | Decommissioned |
                            Commissioned | Stored
  Criticality      — Enum: MissionCritical | High | Normal | Low
                     Rule: MissionCritical assets trigger executive
                           notification on any reactive WO creation
  QRCode           — { code: String (UUID-based), generatedAt: Timestamp,
                       printUrl: URL }
                     Rule: QR Code is generated once and never changes
  SerialNumber     — String — unique within Property
  LocationType     — Enum: Building | Floor | Zone | Room | ExteriorArea |
                           PlantRoom | Basement | Roof | Other
  LocationPath     — Computed, read-only, slash-separated hierarchy string

INVARIANTS:
  INV-AS-01: SerialNumber must be unique within a Property.
  INV-AS-02: An Asset cannot be Decommissioned if it has
             an Open Work Order.
  INV-AS-03: LocationId must exist in the Location aggregate
             before an Asset can reference it.
  INV-AS-04: QRCode is generated on Asset creation
             and is immutable thereafter.
BC-04: Procurement Context — Aggregates
text

AGGREGATE: PurchaseRequisition
─────────────────────────────────────────────────────────────────
  PurchaseRequisition
    - requisitionId: RequisitionId (VO)
    - propertyId: PropertyId (VO)
    - requestedBy: UserId (VO)
    - items: List<RequisitionItem> (VO)
    - totalEstimatedValue: Money (VO)
    - budgetCode: BudgetCode (VO)
    - linkedWorkOrderId: WorkOrderId (VO) [nullable]
    - requiredByDate: Date (VO)
    - justification: Justification (VO)
    - status: RequisitionStatus (VO)
    - approvalChainId: ApprovalChainId (VO)

AGGREGATE: PurchaseOrder
─────────────────────────────────────────────────────────────────
  PurchaseOrder
    - purchaseOrderId: PurchaseOrderId (VO)
    - poNumber: PONumber (VO) [human-readable, formatted]
    - propertyId: PropertyId (VO)
    - supplierId: SupplierId (VO)
    - requisitionId: RequisitionId (VO)
    - lineItems: List<POLineItem> (VO)
    - totalValue: Money (VO)
    - currency: Currency (VO)
    - deliveryAddress: Address (VO)
    - deliveryDueDate: Date (VO)
    - paymentTerms: PaymentTerms (VO)
    - status: POStatus (VO)
    - issuedAt: Timestamp (VO)
    - issuedBy: UserId (VO)

  DeliveryRecord (Entity within PO aggregate)
    - deliveryId: DeliveryId (VO)
    - purchaseOrderId: PurchaseOrderId (VO)
    - deliveredItems: List<DeliveredItem> (VO)
    - deliveredAt: Timestamp (VO)
    - receivedBy: UserId (VO)
    - photoEvidence: List<FileReference> (VO)
    - deliveryNoteReference: String (VO)
    - isFullDelivery: Boolean

  Invoice (Entity within PO aggregate)
    - invoiceId: InvoiceId (VO)
    - purchaseOrderId: PurchaseOrderId (VO)
    - invoiceNumber: String (VO)
    - supplierInvoiceDate: Date (VO)
    - invoiceAmount: Money (VO)
    - lineItems: List<InvoiceLineItem> (VO)
    - matchStatus: MatchStatus (VO)
    - varianceAmount: Money (VO)
    - variancePercent: Percentage (VO)

VALUE OBJECTS:
  RequisitionItem  — { description: String, quantity: Quantity,
                       unit: MeasurementUnit, estimatedUnitPrice: Money,
                       category: ItemCategory }
  POLineItem       — { itemDescription: String, quantity: Quantity,
                       agreedUnitPrice: Money, totalPrice: Money }
  Money            — { amount: Decimal, currency: Currency }
                     Rule: amount must be > 0
  PONumber         — Formatted string: "PO-{PROPERTY_CODE}-{YEAR}-{SEQUENCE}"
                     e.g., "PO-SSH01-2025-00142"
  POStatus         — Enum: Draft | Issued | Acknowledged | InTransit |
                           PartialDelivery | FullyDelivered |
                           Invoiced | Matched | Closed | Disputed
  MatchStatus      — Enum: Pending | Matched | QuantityMismatch |
                           PriceMismatch | BothMismatch
  RequisitionStatus— Enum: Draft | PendingApproval | Approved |
                           Rejected | PurchaseOrderRaised | Cancelled
  BudgetCode       — Structured: { department: String, category: String,
                                   year: Integer, period: String }
  PaymentTerms     — { netDays: Integer, description: String }

INVARIANTS:
  INV-PC-01: A PurchaseOrder cannot be issued to a Supplier
             whose compliance documents are expired.
  INV-PC-02: A PurchaseOrder cannot be created without
             an Approved Requisition.
  INV-PC-03: Three-way match: if Invoice amount differs from
             PO amount by more than configured tolerance (default 2%),
             MatchStatus = PriceMismatch and payment is blocked.
  INV-PC-04: Total Requisition value determines which
             ApprovalChain is activated — automatically.
  INV-PC-05: A PO cannot be Closed if a DeliveryRecord
             shows PartialDelivery without explicit
             authorized override.
BC-05: Supplier Context — Aggregates
text

AGGREGATE: Supplier
─────────────────────────────────────────────────────────────────
AGGREGATE ROOT: Supplier

  Supplier
    - supplierId: SupplierId (VO)
    - legalName: LegalName (VO)
    - tradingName: TradingName (VO)
    - taxId: TaxIdentifier (VO)
    - status: SupplierStatus (VO)
    - tier: SupplierTier (VO)
    - categories: List<SupplyCategory> (VO)
    - geographicCoverage: List<Region> (VO)
    - contacts: List<SupplierContact> (Entity)
    - performanceScore: PerformanceScore (VO) [computed]
    - healthScore: HealthScore (VO) [AI-computed]
    - onboardedAt: Timestamp (VO)
    - onboardedBy: UserId (VO)

  SupplierContact (Entity within Supplier)
    - contactId: ContactId (VO)
    - name: PersonName (VO)
    - role: String (VO)
    - email: EmailAddress (VO)
    - phone: PhoneNumber (VO)
    - isPrimary: Boolean

  ComplianceDocument (Entity within Supplier)
    - documentId: DocumentId (VO)
    - type: ComplianceDocType (VO)
    - documentNumber: String (VO)
    - issuedBy: String (VO)
    - issuedDate: Date (VO)
    - expiryDate: Date (VO)
    - fileReference: FileReference (VO)
    - verifiedBy: UserId (VO) [nullable]
    - status: DocumentStatus (VO)

  PerformanceRecord (Entity within Supplier)
    - recordId: RecordId (VO)
    - purchaseOrderId: PurchaseOrderId (VO)
    - deliveryOnTime: Boolean
    - quantityAccurate: Boolean
    - qualityRating: Rating (VO) [1–5]
    - notes: String [nullable]
    - ratedBy: UserId (VO)
    - ratedAt: Timestamp (VO)

VALUE OBJECTS:
  SupplierStatus   — Enum: PendingReview | UnderQualification |
                           Approved | Active | Suspended | Deactivated
  SupplierTier     — Enum: Preferred | Standard | Provisional | Restricted
  SupplyCategory   — Enum: EngineeringParts | PlumbingSupplies |
                           ElectricalComponents | HVACParts |
                           FFE | FoodBeverage | CleaningSupplies |
                           GeneralMaintenance | SafetyEquipment |
                           Chemicals | IT | Other
  PerformanceScore — { onTimeDeliveryRate: Percentage,
                       quantityAccuracyRate: Percentage,
                       averageQualityRating: Decimal,
                       ordersCompleted: Integer,
                       lastUpdated: Timestamp }
  HealthScore      — { score: Integer (0-100), grade: Enum(A|B|C|D|F),
                       calculatedAt: Timestamp, factors: List<ScoreFactor> }
  ComplianceDocType— Enum: TradeLicense | TaxRegistration |
                           LiabilityInsurance | QualityCertification |
                           HealthSafetyCert | Other
  DocumentStatus   — Enum: Valid | ExpiringIn60Days | ExpiringIn30Days |
                           ExpiringIn7Days | Expired | PendingRenewal

INVARIANTS:
  INV-SP-01: A Supplier with any Expired ComplianceDocument
             cannot have status = Active.
  INV-SP-02: PerformanceScore is recalculated on every
             new PerformanceRecord addition.
  INV-SP-03: A Supplier with fewer than 3 PerformanceRecords
             shows "Insufficient Data" instead of a score.
  INV-SP-04: HealthScore is AI-calculated. It can be viewed
             but cannot be manually overridden by any user.
  INV-SP-05: A Suspended Supplier cannot receive new POs
             (same enforcement as expired compliance).
BC-06: Project Context — Aggregates
text

AGGREGATE: Project
─────────────────────────────────────────────────────────────────
AGGREGATE ROOT: Project

  Project
    - projectId: ProjectId (VO)
    - propertyId: PropertyId (VO)
    - name: ProjectName (VO)
    - type: ProjectType (VO)
    - status: ProjectStatus (VO)
    - scope: ProjectScope (VO)
    - totalBudget: Money (VO)
    - actualSpend: Money (VO) [computed from budget lines]
    - plannedStartDate: Date (VO)
    - plannedEndDate: Date (VO)
    - actualStartDate: Date (VO) [nullable]
    - actualEndDate: Date (VO) [nullable]
    - projectManager: UserId (VO)
    - milestones: List<Milestone> (Entity)
    - snagList: List<Snag> (Entity) [nullable until near-completion]

  Milestone (Entity within Project)
    - milestoneId: MilestoneId (VO)
    - projectId: ProjectId (VO)
    - name: String (VO)
    - plannedDate: Date (VO)
    - actualDate: Date (VO) [nullable]
    - status: MilestoneStatus (VO)
    - budgetLine: Money (VO)
    - actualCost: Money (VO) [computed]
    - ownerId: UserId (VO)
    - evidenceDocuments: List<FileReference> (VO)

  Snag (Entity within Project)
    - snagId: SnagId (VO)
    - description: String (VO)
    - severity: SnagSeverity (VO)
    - status: SnagStatus (VO)
    - raisedBy: UserId (VO)
    - assignedTo: UserId (VO)
    - dueDate: Date (VO)
    - resolvedAt: Timestamp (VO) [nullable]

VALUE OBJECTS:
  ProjectType      — Enum: CapitalRenovation | FFEProcurement |
                           PreOpening | InfrastructureUpgrade |
                           RefurbishmentRoom | RefurbishmentFB |
                           SystemInstallation | Other
  ProjectStatus    — Enum: Initiated | Planning | Active | OnHold |
                           SnagResolution | Handover | Completed | Cancelled
  MilestoneStatus  — Enum: NotStarted | InProgress | Completed |
                           Delayed | Blocked
  SnagSeverity     — Enum: Critical | Major | Minor | Cosmetic
  SnagStatus       — Enum: Open | InProgress | Resolved | Accepted | Rejected

INVARIANTS:
  INV-PJ-01: A Project cannot transition to Completed
             while any Critical or Major Snag is Open.
  INV-PJ-02: Actual spend can never exceed total budget
             without an explicit budget amendment approval.
  INV-PJ-03: A Milestone cannot be marked Completed
             without at least one evidence document attached.
BC-07: Operational Intelligence Context — Aggregates
text

AGGREGATE: OperationalSnapshot
─────────────────────────────────────────────────────────────────
  OperationalSnapshot
    - snapshotId: SnapshotId (VO)
    - propertyId: PropertyId (VO)
    - period: ReportingPeriod (VO)
    - healthScore: OperationalHealthScore (VO)
    - kpiSet: KPISet (VO)
    - generatedAt: Timestamp (VO)

AGGREGATE: AIInsight
─────────────────────────────────────────────────────────────────
  AIInsight
    - insightId: InsightId (VO)
    - propertyId: PropertyId (VO)
    - type: InsightType (VO)
    - severity: InsightSeverity (VO)
    - summary: InsightSummary (VO)
    - supportingData: DataReference (VO)
    - recommendation: Recommendation (VO)
    - status: InsightStatus (VO)
    - generatedAt: Timestamp (VO)
    - acknowledgedBy: UserId (VO) [nullable]

AGGREGATE: GeneratedReport
─────────────────────────────────────────────────────────────────
  GeneratedReport
    - reportId: ReportId (VO)
    - propertyId: PropertyId (VO)
    - reportType: ReportType (VO)
    - period: ReportingPeriod (VO)
    - narrative: ReportNarrative (VO) [AI-generated text]
    - sections: List<ReportSection> (VO)
    - fileReference: FileReference (VO) [PDF]
    - generatedAt: Timestamp (VO)
    - generatedBy: GenerationSource (VO) [AI | Manual | Scheduled]

VALUE OBJECTS:
  OperationalHealthScore — { score: Integer (0-100),
                             grade: Enum(Excellent|Good|Fair|Poor|Critical),
                             components: List<ScoreComponent>,
                             trendDirection: Enum(Improving|Stable|Declining) }
  KPISet               — { workOrderComplianceRate: Percentage,
                            pmComplianceRate: Percentage,
                            avgResolutionTime: Duration,
                            procurementCycleTime: Duration,
                            supplierOnTimeRate: Percentage,
                            budgetUtilization: Percentage,
                            openCriticalWorkOrders: Integer }
  InsightType          — Enum: AnomalyDetected | MaintenanceRisk |
                               SpendAnomaly | SupplierRisk | ProjectAlert |
                               ComplianceRisk | PerformanceTrend
  InsightSeverity      — Enum: Critical | Warning | Informational
  InsightStatus        — Enum: New | Acknowledged | Actioned | Dismissed
SECTION 05 — DOMAIN SERVICES
Domain Services encapsulate domain logic that doesn't naturally belong to a single aggregate.

text

SERVICE: WorkOrderSLAService [BC-01]
─────────────────────────────────────────────────────────────────
RESPONSIBILITY:
  Calculates SLA status, triggers escalation events,
  and determines breach status for Work Orders.

OPERATIONS:
  calculateSLAStatus(workOrderId) → SLAStatus
  checkEscalationRequired(workOrderId) → Boolean
  getBreachedWorkOrders(propertyId, period) → List<WorkOrder>
  getSLAComplianceRate(propertyId, period) → Percentage

WHY A SERVICE (not in Aggregate):
  SLA calculation requires external time-based triggers
  and cross-aggregate queries that violate aggregate purity.

──────────────────────────────────────────────────────────────────
SERVICE: MaintenanceComplianceService [BC-02]
─────────────────────────────────────────────────────────────────
RESPONSIBILITY:
  Calculates maintenance compliance rates, identifies
  overdue schedules, and triggers PM work order generation.

OPERATIONS:
  calculateComplianceRate(propertyId, period) → ComplianceRate
  getOverdueSchedules(propertyId) → List<MaintenanceSchedule>
  triggerScheduledWorkOrderGeneration() → List<WorkOrderId>
  projectFutureCompliance(propertyId, weeks) → ComplianceForecast

──────────────────────────────────────────────────────────────────
SERVICE: ProcurementBudgetService [BC-04]
─────────────────────────────────────────────────────────────────
RESPONSIBILITY:
  Tracks budget utilization, validates spend against
  budgets, and enforces budget controls.

OPERATIONS:
  validateAgainstBudget(requisitionId) → BudgetValidationResult
  getBudgetUtilization(propertyId, budgetCode, period) → Utilization
  getBudgetForecast(propertyId, period) → SpendForecast
  applyBudgetReservation(requisitionId) → Boolean
  releaseBudgetReservation(requisitionId) → Void

──────────────────────────────────────────────────────────────────
SERVICE: ThreeWayMatchService [BC-04]
─────────────────────────────────────────────────────────────────
RESPONSIBILITY:
  Executes three-way match logic when an invoice arrives.
  Determines match status and calculates variances.

OPERATIONS:
  executeMatch(invoiceId) → MatchResult
  calculateVariance(poId, invoiceId) → VarianceReport
  flagForReview(invoiceId, variance) → MatchStatus

──────────────────────────────────────────────────────────────────
SERVICE: SupplierQualificationService [BC-05]
─────────────────────────────────────────────────────────────────
RESPONSIBILITY:
  Orchestrates the supplier qualification process,
  validating all required documents and approvals.

OPERATIONS:
  initiateQualification(supplierId) → QualificationProcess
  validateDocumentSet(supplierId) → DocumentValidationResult
  approveSupplier(supplierId, approvedBy) → Supplier
  checkComplianceExpiry(supplierId) → List<ExpiringDocument>

──────────────────────────────────────────────────────────────────
SERVICE: SupplierHealthScoringService [BC-05]
─────────────────────────────────────────────────────────────────
RESPONSIBILITY:
  Calculates AI-driven supplier health scores using
  performance records, compliance status, and market factors.

OPERATIONS:
  calculateHealthScore(supplierId) → HealthScore
  getHealthScoreTrend(supplierId, periods) → TrendData
  identifyAtRiskSuppliers(propertyId) → List<SupplierId>

──────────────────────────────────────────────────────────────────
SERVICE: OperationalHealthScoreService [BC-07]
─────────────────────────────────────────────────────────────────
RESPONSIBILITY:
  Aggregates KPIs from all domains into a single composite
  operational health score per property.

OPERATIONS:
  calculatePropertyHealthScore(propertyId) → HealthScore
  calculatePortfolioScore(ownerId) → PortfolioHealthScore
  getScoreHistory(propertyId, periods) → List<HealthScore>
  decomposeScore(propertyId) → ScorecardBreakdown

──────────────────────────────────────────────────────────────────
SERVICE: ReportGenerationService [BC-07 + BC-14]
─────────────────────────────────────────────────────────────────
RESPONSIBILITY:
  Orchestrates the generation of AI-powered and structured
  operational reports.

OPERATIONS:
  generateWeeklySummary(propertyId) → GeneratedReport
  generateMonthlyExecutiveReport(propertyId) → GeneratedReport
  generateOnDemandReport(propertyId, reportType) → GeneratedReport
  scheduleReport(propertyId, reportType, schedule) → Void

──────────────────────────────────────────────────────────────────
SERVICE: TenantProvisioningService [BC-09]
─────────────────────────────────────────────────────────────────
RESPONSIBILITY:
  Orchestrates the complete setup of a new property tenant
  in the platform — from configuration to first user access.

OPERATIONS:
  provisionTenant(tenantConfig) → Tenant
  addPropertyToTenant(tenantId, propertyConfig) → Property
  configureWorkflowDefaults(propertyId) → Void
  activateProperty(propertyId) → Void
  deactivateProperty(propertyId, reason) → Void
SECTION 06 — COMMANDS
Commands represent the intent to change system state. They are imperative. They can succeed or fail. They are the "inputs" to the domain.

text

COMMAND NAMING CONVENTION: [Verb][Noun] — present tense imperative
COMMAND FORMAT: { commandId, tenantId, propertyId, issuedBy,
                  issuedAt, payload }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ENGINEERING OPERATIONS COMMANDS [BC-01]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CMD-WO-01  CreateWorkOrder
CMD-WO-02  AssignWorkOrder
CMD-WO-03  ReassignWorkOrder
CMD-WO-04  AcceptWorkOrder          (Engineer acknowledges)
CMD-WO-05  BeginWorkOrder           (Engineer starts work)
CMD-WO-06  PauseWorkOrder           (Requires reason)
CMD-WO-07  FlagPendingParts         (Work blocked on materials)
CMD-WO-08  CompleteWorkOrder        (Engineer marks complete)
CMD-WO-09  ApproveWorkOrderCompletion (Supervisor verifies)
CMD-WO-10  ReopenWorkOrder          (Quality check failed)
CMD-WO-11  CloseWorkOrder           (Final closure)
CMD-WO-12  CancelWorkOrder          (Requires reason + authorization)
CMD-WO-13  EscalateWorkOrder        (Manual or auto-triggered)
CMD-WO-14  AddWorkOrderNote
CMD-WO-15  AttachWorkOrderPhoto
CMD-WO-16  CompleteChecklistItem
CMD-WO-17  SetWorkOrderPriority     (Priority change with reason)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PREVENTIVE MAINTENANCE COMMANDS [BC-02]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CMD-PM-01  CreateMaintenanceSchedule
CMD-PM-02  UpdateMaintenanceSchedule
CMD-PM-03  PauseMaintenanceSchedule
CMD-PM-04  ResumeMaintenanceSchedule
CMD-PM-05  ArchiveMaintenanceSchedule
CMD-PM-06  ExecuteScheduledGeneration (System-triggered, batch)
CMD-PM-07  RecordMaintenanceCompletion
CMD-PM-08  MarkMaintenanceMissed
CMD-PM-09  OverrideNextScheduledDate (Emergency rescheduling)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ASSET COMMANDS [BC-03]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CMD-AS-01  RegisterAsset
CMD-AS-02  UpdateAssetDetails
CMD-AS-03  MoveAssetLocation
CMD-AS-04  DecommissionAsset
CMD-AS-05  GenerateAssetQRCode
CMD-AS-06  AttachAssetDocument
CMD-AS-07  UpdateAssetStatus
CMD-AS-08  BulkImportAssets
CMD-AS-09  CreateLocation
CMD-AS-10  UpdateLocation

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PROCUREMENT COMMANDS [BC-04]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CMD-PC-01  SubmitPurchaseRequisition
CMD-PC-02  ApprovePurchaseRequisition
CMD-PC-03  RejectPurchaseRequisition  (Requires reason)
CMD-PC-04  IssueRFQ
CMD-PC-05  SubmitSupplierQuote
CMD-PC-06  SelectQuoteAndCreatePO
CMD-PC-07  IssuePurchaseOrder
CMD-PC-08  AcknowledgePurchaseOrder  (Supplier acknowledgment)
CMD-PC-09  ConfirmDelivery
CMD-PC-10  FlagPartialDelivery
CMD-PC-11  SubmitInvoice
CMD-PC-12  ExecuteThreeWayMatch
CMD-PC-13  ApproveInvoiceForPayment
CMD-PC-14  DisputeInvoice            (With reason and evidence)
CMD-PC-15  ClosePurchaseOrder

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SUPPLIER COMMANDS [BC-05]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CMD-SM-01  OnboardSupplier
CMD-SM-02  SubmitQualificationDocuments
CMD-SM-03  ApproveSupplier
CMD-SM-04  SuspendSupplier           (Requires reason)
CMD-SM-05  ReactivateSupplier
CMD-SM-06  DeactivateSupplier        (Permanent, requires reason)
CMD-SM-07  RecordSupplierPerformance
CMD-SM-08  UploadComplianceDocument
CMD-SM-09  RenewComplianceDocument
CMD-SM-10  RecalculateHealthScore    (System-triggered or manual)
SECTION 07 — DOMAIN EVENTS
Domain Events represent something that happened in the domain. They are immutable facts. They drive integration between Bounded Contexts.

text

EVENT NAMING CONVENTION: [Noun][PastVerb]
EVENT FORMAT: { eventId, eventType, aggregateId, aggregateType,
                tenantId, propertyId, occurredAt, payload, version }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ENGINEERING EVENTS [BC-01]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EVT-WO-01  WorkOrderCreated
           Payload: { workOrderId, priority, category, assetId,
                      assignedTo, slaDeadline }
           Consumers: BC-12 (Notify), BC-13 (Audit), BC-07 (Intel)

EVT-WO-02  WorkOrderAssigned
           Payload: { workOrderId, assignedTo, assignedBy, slaDeadline }
           Consumers: BC-12 (Notify engineer), BC-13 (Audit)

EVT-WO-03  WorkOrderAccepted
           Payload: { workOrderId, acceptedBy, acceptedAt }
           Consumers: BC-13 (Audit), BC-07 (Intel)

EVT-WO-04  WorkOrderStarted
           Payload: { workOrderId, startedBy, startedAt }
           Consumers: BC-13 (Audit)

EVT-WO-05  WorkOrderCompleted
           Payload: { workOrderId, completedBy, completedAt,
                      resolutionSummary, photosAttached, checklistComplete }
           Consumers: BC-13 (Audit), BC-07 (Intel), BC-12 (Notify supervisor)

EVT-WO-06  WorkOrderClosed
           Payload: { workOrderId, closedBy, closedAt,
                      slaBreached, resolutionTime }
           Consumers: BC-07 (Intel), BC-13 (Audit)

EVT-WO-07  WorkOrderSLAWarning
           Payload: { workOrderId, warningLevel, timeRemaining,
                      assignedTo, supervisorId }
           Consumers: BC-12 (Escalation notification)

EVT-WO-08  WorkOrderSLABreached
           Payload: { workOrderId, breachedAt, assignedTo,
                      supervisorId, priority }
           Consumers: BC-12 (Alert), BC-07 (Intel), BC-08 (Client Portal)

EVT-WO-09  WorkOrderEscalated
           Payload: { workOrderId, escalatedTo, reason, escalatedAt }
           Consumers: BC-12 (Notify), BC-13 (Audit), BC-08 (Portal alert)

EVT-WO-10  WorkOrderReopened
           Payload: { workOrderId, reopenedBy, reason }
           Consumers: BC-12 (Notify), BC-13 (Audit)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PREVENTIVE MAINTENANCE EVENTS [BC-02]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EVT-PM-01  MaintenanceScheduleCreated
EVT-PM-02  ScheduledWorkOrderGenerated
           Payload: { scheduleId, generatedWorkOrderId, assetId, dueDate }
           Consumers: BC-01 (Create WO), BC-12 (Notify)
EVT-PM-03  MaintenanceTaskCompleted
           Payload: { scheduleId, recordId, completedBy, checklistResults }
           Consumers: BC-07 (Intel — update compliance rate)
EVT-PM-04  MaintenanceTaskOverdue
           Payload: { scheduleId, daysOverdue, assetId, assetCriticality }
           Consumers: BC-12 (Alert), BC-07 (Intel), BC-08 (Portal)
EVT-PM-05  MaintenanceComplianceThresholdBreached
           Payload: { propertyId, currentRate, thresholdRate, period }
           Consumers: BC-07 (Intel), BC-08 (Client Portal Alert)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PROCUREMENT EVENTS [BC-04]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EVT-PC-01  PurchaseRequisitionSubmitted
EVT-PC-02  PurchaseRequisitionApproved
           Payload: { requisitionId, approvedBy, totalValue, budgetCode }
           Consumers: BC-12 (Notify requester), BC-04 Budget Service
EVT-PC-03  PurchaseRequisitionRejected
           Payload: { requisitionId, rejectedBy, reason }
           Consumers: BC-12 (Notify requester)
EVT-PC-04  RFQIssued
           Payload: { rfqId, supplierIds, requisitionId, expiryDate }
           Consumers: BC-12 (Notify suppliers — future), BC-13 (Audit)
EVT-PC-05  PurchaseOrderIssued
           Payload: { poId, poNumber, supplierId, totalValue, deliveryDue }
           Consumers: BC-05 (Update supplier record), BC-12 (Notify),
                      BC-07 (Intel spend tracking)
EVT-PC-06  DeliveryConfirmed
           Payload: { poId, deliveryId, receivedBy, isFullDelivery }
           Consumers: BC-04 (Three-way match trigger), BC-12 (Notify)
EVT-PC-07  InvoiceMatchCompleted
           Payload: { invoiceId, matchStatus, varianceAmount, variancePercent }
           Consumers: BC-12 (Alert if mismatch), BC-07 (Intel)
EVT-PC-08  InvoiceDisputeRaised
           Payload: { invoiceId, disputeReason, raisedBy }
           Consumers: BC-12 (Alert), BC-13 (Audit)
EVT-PC-09  BudgetThresholdBreached
           Payload: { propertyId, budgetCode, utilization, period }
           Consumers: BC-12 (Alert GM + Procurement), BC-07 (Intel)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SUPPLIER EVENTS [BC-05]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EVT-SM-01  SupplierOnboarded
EVT-SM-02  SupplierApproved
           Payload: { supplierId, approvedBy, approvedAt, categories }
           Consumers: BC-04 (Supplier now available in PO creation)
EVT-SM-03  SupplierSuspended
           Payload: { supplierId, reason, suspendedBy }
           Consumers: BC-04 (Block all new POs), BC-12 (Alert)
EVT-SM-04  SupplierComplianceDocumentExpired
           Payload: { supplierId, documentType, expiredAt }
           Consumers: BC-04 (Block POs), BC-05 (Status update), BC-12 (Alert)
EVT-SM-05  SupplierComplianceExpiryWarning
           Payload: { supplierId, documentType, expiryDate, daysRemaining }
           Consumers: BC-12 (Alert procurement team)
EVT-SM-06  SupplierPerformanceRecorded
           Payload: { supplierId, poId, onTime, qualityRating }
           Consumers: BC-05 (Recalculate score), BC-07 (Intel)
EVT-SM-07  SupplierHealthScoreUpdated
           Payload: { supplierId, oldScore, newScore, grade }
           Consumers: BC-07 (Intel), BC-12 (Alert if grade degraded to D or F)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTELLIGENCE EVENTS [BC-07]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EVT-IN-01  OperationalHealthScoreCalculated
           Payload: { propertyId, score, grade, trend, period }
           Consumers: BC-08 (Client Portal update), BC-12 (Digest)
EVT-IN-02  AIInsightGenerated
           Payload: { insightId, type, severity, summary, propertyId }
           Consumers: BC-08 (Portal alert), BC-12 (Critical alerts)
EVT-IN-03  AnomalyDetected
           Payload: { anomalyType, propertyId, affectedDomain,
                      severity, detectedAt }
           Consumers: BC-08 (Portal), BC-12 (Alert)
EVT-IN-04  WeeklyReportGenerated
           Payload: { reportId, propertyId, period, fileReference }
           Consumers: BC-12 (Distribute to stakeholders)
EVT-IN-05  MonthlyReportGenerated
           Payload: { reportId, propertyId, period, fileReference }
           Consumers: BC-08 (Client Portal), BC-12 (Distribute)
SECTION 08 — POLICIES
Policies are domain reactions to events. "When [Event] then [Command/Action]."

text

POLICY: CriticalAssetWorkOrderCreatedPolicy
─────────────────────────────────────────────────────────────────
WHEN:  WorkOrderCreated
       AND linkedAsset.criticality = MissionCritical
       AND priority ≠ Critical
THEN:  EscalateWorkOrder (auto-elevate to Critical)
       AND NotifyDirectorOfEngineering
       AND NotifyOperationsManager

──────────────────────────────────────────────────────────────────
POLICY: SLABreachEscalationPolicy
─────────────────────────────────────────────────────────────────
WHEN:  WorkOrderSLAWarning AND warningLevel = 75%
THEN:  NotifyAssignedEngineer + Supervisor

WHEN:  WorkOrderSLABreached
THEN:  EscalateWorkOrder
       NotifyDirectorOfEngineering
       CreateAIInsight (type: SLABreach)
       UpdateHealthScore

──────────────────────────────────────────────────────────────────
POLICY: PreventiveMaintenanceGenerationPolicy
─────────────────────────────────────────────────────────────────
WHEN:  Daily schedule trigger (midnight)
THEN:  FOR EACH active MaintenanceSchedule:
         IF nextDueDate = tomorrow
         AND no open WO for this schedule exists
         THEN: CreateWorkOrder (scheduled type)
               AND UpdateNextDueDate

──────────────────────────────────────────────────────────────────
POLICY: MaintenanceOverduePolicy
─────────────────────────────────────────────────────────────────
WHEN:  MaintenanceTask not completed within 24 hours of due date
THEN:  MarkMaintenanceMissed
       NotifyDirectorOfEngineering
       UpdateComplianceRate
       IF assetCriticality = MissionCritical:
         NotifyGeneralManager
         CreateAIInsight (type: ComplianceRisk)

──────────────────────────────────────────────────────────────────
POLICY: SupplierComplianceBlockingPolicy
─────────────────────────────────────────────────────────────────
WHEN:  SupplierComplianceDocumentExpired
THEN:  UpdateSupplierStatus → ComplianceReview
       BlockNewPurchaseOrdersForSupplier
       NotifyProcurementManager
       NotifyTBOperationsManager

WHEN:  SupplierComplianceExpiryWarning (60 days)
THEN:  NotifyProcurementManager (informational)

WHEN:  SupplierComplianceExpiryWarning (30 days)
THEN:  NotifyProcurementManager + TBOperationsManager (urgent)
       CreateAIInsight (type: SupplierRisk)

WHEN:  SupplierComplianceExpiryWarning (7 days)
THEN:  NotifyGM + ProcurementManager + TBOperationsManager (critical)

──────────────────────────────────────────────────────────────────
POLICY: ProcurementApprovalRoutingPolicy
─────────────────────────────────────────────────────────────────
WHEN:  PurchaseRequisitionSubmitted
THEN:
  IF totalEstimatedValue < threshold_1
  THEN: AutoApprove → PurchaseRequisitionApproved
  IF totalEstimatedValue ≥ threshold_1 AND < threshold_2
  THEN: RouteToOperationsManager
  IF totalEstimatedValue ≥ threshold_2
  THEN: RouteToGeneralManager (or Owner if configured)
  [thresholds are property-specific configuration values]

──────────────────────────────────────────────────────────────────
POLICY: InvoiceMismatchPolicy
─────────────────────────────────────────────────────────────────
WHEN:  InvoiceMatchCompleted AND matchStatus = PriceMismatch
THEN:  BlockInvoiceForPayment
       NotifyProcurementManager + GeneralManager
       CreateAIInsight (type: SpendAnomaly)

WHEN:  InvoiceMatchCompleted AND matchStatus = QuantityMismatch
THEN:  BlockInvoiceForPayment
       NotifyProcurementManager
       InitiateSupplierCommunicationThread

──────────────────────────────────────────────────────────────────
POLICY: SupplierPerformanceDegradationPolicy
─────────────────────────────────────────────────────────────────
WHEN:  SupplierHealthScoreUpdated AND grade IN [D, F]
THEN:  NotifyProcurementManager
       CreateAIInsight (type: SupplierRisk)
       FlagForQuarterlyReview
       IF grade = F:
         RecommendSuspension (creates review task)

──────────────────────────────────────────────────────────────────
POLICY: RecurringAssetFailurePolicy
─────────────────────────────────────────────────────────────────
WHEN:  WorkOrderCreated
       AND linkedAsset has > 2 reactive WorkOrders
       in the last 60 days
THEN:  CreateAIInsight (type: MaintenanceRisk,
                         recommendation: "Review PM schedule frequency
                         or assess asset condition")

──────────────────────────────────────────────────────────────────
POLICY: WeeklyReportGenerationPolicy
─────────────────────────────────────────────────────────────────
WHEN:  Sunday 06:00 local time (scheduled trigger)
THEN:  FOR EACH active property:
         GenerateWeeklySummaryReport
         DistributeToStakeholders (GM, Owner if configured)

──────────────────────────────────────────────────────────────────
POLICY: ProjectBudgetOverrunPolicy
─────────────────────────────────────────────────────────────────
WHEN:  ProjectActualSpend > 90% of totalBudget
THEN:  NotifyProjectManager + GeneralManager
       CreateAIInsight (type: ProjectAlert)
       RequireBudgetAmendmentApprovalForFurtherSpend
SECTION 09 — BUSINESS RULES
Business Rules are invariants that the system must enforce without exception. They are non-negotiable constraints derived from domain knowledge.

text

CATEGORY: Data Integrity Rules
─────────────────────────────────────────────────────────────────
BR-DI-01  Every WorkOrder must be linked to either a Location
          or an Asset. Not both mandatory, but at least one.

BR-DI-02  An Asset must have a valid Location before it can
          be referenced in a WorkOrder.

BR-DI-03  A PurchaseOrder must have exactly one Supplier.
          Split orders require separate POs.

BR-DI-04  A RequisitionId can only be linked to one PurchaseOrder.
          Re-ordering requires a new Requisition.

BR-DI-05  The SerialNumber of an Asset must be unique
          within its Property. The same serial may exist
          across different properties.

BR-DI-06  Audit log entries are append-only. No entity in
          any domain may update or delete an audit entry.

CATEGORY: Financial Control Rules
─────────────────────────────────────────────────────────────────
BR-FC-01  A PurchaseOrder may never be issued to a Supplier
          with an expired compliance document.
          This rule has no exceptions and no override capability.

BR-FC-02  The total value of a PurchaseOrder may not exceed
          the ApprovalChain tier limit of the approver who
          approved the underlying Requisition.
          (Prevents approval laundering — approving small
          and then inflating the PO)

BR-FC-03  A three-way match variance exceeding the configured
          tolerance (default 2%) must block payment approval.
          The block can only be lifted by an authorized override
          with a mandatory recorded justification.

BR-FC-04  Budget reservations are applied at Requisition approval.
          If available budget is insufficient, the requisition
          is flagged for GM override before approval can proceed.

BR-FC-05  A PO cannot be retroactively created for a delivery
          that has already been confirmed (no retrospective POs).

CATEGORY: Operational Integrity Rules
─────────────────────────────────────────────────────────────────
BR-OI-01  A WorkOrder may not be Closed without all
          ChecklistItems having a recorded result.

BR-OI-02  A WorkOrder may not be Closed without at least
          one photo attached (for work orders of category
          other than Administrative).

BR-OI-03  A MaintenanceSchedule cannot generate a new
          WorkOrder if one for the same schedule and period
          is already Open or In Progress.

BR-OI-04  A Project cannot transition to Completed while
          any Critical or Major Snag remains Open.

BR-OI-05  A Supplier cannot receive new Purchase Orders
          while in status: Suspended, Deactivated,
          ComplianceReview (expired documents), or PendingReview.

BR-OI-06  A Decommissioned Asset cannot be assigned a new
          Work Order or added to a Maintenance Schedule.

CATEGORY: Security & Access Rules
─────────────────────────────────────────────────────────────────
BR-SA-01  Users may only access data within their assigned
          Tenant. Cross-tenant data access is architecturally
          prevented — not just permission-controlled.

BR-SA-02  A user's Role within a Property determines their
          permissions. Role inheritance does not cross
          Property boundaries.

BR-SA-03  The HealthScore of a Supplier is calculated by
          the AI system only. No user role — including
          System Administrator — may manually set a HealthScore.

BR-SA-04  The Audit Log is write-once. No role, including
          System Administrator, may modify or delete audit entries.

BR-SA-05  All API calls must be authenticated and authorized.
          Unauthenticated API access is rejected at the
          gateway layer — not at the application layer.

CATEGORY: AI & Intelligence Rules
─────────────────────────────────────────────────────────────────
BR-AI-01  All AI-generated content (reports, insights,
          recommendations) must be clearly labeled with:
          "AI Generated — [timestamp] — For Review"

BR-AI-02  AI predictions and health scores may inform decisions
          but may not automatically execute actions that
          affect financial commitments, supplier status, or
          work order assignments without human approval.

BR-AI-03  AI model training must use only data belonging to
          the tenant in scope, unless the tenant has explicitly
          opted into cross-tenant anonymized training.
          Default: Opted OUT.
SECTION 10 — CONTEXT MAP & RELATIONSHIPS
Integration Patterns Between Bounded Contexts
text

PATTERN LEGEND:
  [P]   = Partnership (teams collaborate closely)
  [CF]  = Conformist (downstream conforms to upstream model)
  [ACL] = Anti-Corruption Layer (translation between models)
  [OHS] = Open Host Service (upstream exposes published API)
  [PL]  = Published Language (shared schema/contract)
  [SK]  = Shared Kernel (shared code — use sparingly)
  [CUS] = Customer/Supplier (upstream serves downstream needs)
text

FULL CONTEXT MAP — TRIANGLE BLACK DIGITAL ECOSYSTEM

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  BC-11 (Identity)  ──[OHS]──→  ALL Bounded Contexts
  BC-09 (Tenant)    ──[OHS]──→  ALL Bounded Contexts
  BC-10 (Workflow)  ──[OHS]──→  BC-01, BC-02, BC-04, BC-05, BC-06
  BC-12 (Notify)    ──[CF]───←  ALL event-producing Bounded Contexts
  BC-13 (Audit)     ──[CF]───←  ALL Bounded Contexts (write-only)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  BC-03 (Asset)    ──[CUS]──→  BC-01 (Work Order uses Asset data)
  RELATIONSHIP: Work Order reads asset context as a snapshot.
  INTEGRATION: BC-01 calls BC-03 Asset Query API at WO creation.
               Asset data is stored as a snapshot in the WO
               (denormalized). Asset changes do NOT retroactively
               update closed Work Orders. [ACL at BC-01 side]

  BC-03 (Asset)    ──[CUS]──→  BC-02 (PM Schedule linked to Asset)
  RELATIONSHIP: Maintenance Schedules reference Assets.
  INTEGRATION: Event-based: AssetDecommissioned →
               PauseAllSchedulesForAsset

  BC-02 (PM)       ──[P]────→  BC-01 (PM generates Work Orders)
  RELATIONSHIP: Partnership — both owned by same team.
  INTEGRATION: CMD-WO-01 (CreateWorkOrder) called by PM service.
               WO is the execution mechanism for PM tasks.

  BC-04 (Procurement) ──[CUS]──→  BC-05 (Supplier)
  RELATIONSHIP: Procurement depends on Supplier as a supplier
               of truth for approved suppliers.
  INTEGRATION: BC-04 queries BC-05 Supplier Query API for:
               - Approved supplier list (by category)
               - Compliance status check (at PO creation)
               Event-based: SupplierSuspended/Expired →
               BC-04 blocks PO generation for that supplier.

  BC-01 (Work Order) ──→  BC-04 (Procurement)
  RELATIONSHIP: Work Orders can trigger purchase requisitions
               for parts needed.
  INTEGRATION: FlagPendingParts command in BC-01 triggers
               RequisitionCreationSuggestion event to BC-04.
               [Loose coupling — BC-04 acts on suggestion,
               not mandatory dependency]

  BC-07 (Intelligence) ──[CF]←──  BC-01, BC-02, BC-03, BC-04, BC-05, BC-06
  RELATIONSHIP: Intelligence domain is downstream conformist.
               It reads events from all domains but never
               commands any domain.
  INTEGRATION: Intelligence subscribes to domain events via
               message bus. It maintains its own read-optimized
               data store (separate schema, denormalized).
               [ACL at BC-07 side — transforms operational
               events into intelligence metrics]

  BC-08 (Client Portal) ──[ACL]←──  BC-01, BC-02, BC-04, BC-07
  RELATIONSHIP: Client Portal is a read-only view aggregator.
               It never commands operational domains.
  INTEGRATION: Client Portal has dedicated read models (views)
               populated by event subscriptions. It presents
               a simplified, role-appropriate view of data
               from multiple source contexts.
               [Strong ACL — client-facing language differs
               from operational language]

  BC-14 (Reporting) ──[CF]←──  BC-07 (Intelligence) + All BCs
  RELATIONSHIP: Reporting consumes aggregated data from
               Intelligence domain primarily.
  INTEGRATION: Reports pull from Intelligence's read model
               and from direct data snapshots. No live
               operational queries for report generation.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EXTERNAL INTEGRATIONS (Future):
  BC-04 ──[ACL]──→  External Accounting Systems (Sun Systems / Dynamics)
  BC-03 ──[ACL]──→  PMS Systems (Oracle OPERA) [room-linked assets]
  BC-11 ──[ACL]──→  Identity Providers (Google, Microsoft SSO)
  BC-07 ──[OHS]──→  External BI Tools (Power BI, Tableau) via API
SECTION 11 — EVENT STORMING MODEL
Event Storming maps the complete business flow as a timeline of Domain Events, Commands, Actors, Aggregates, and Policies.

Event Storm: End-to-End Operational Day
text

COLOR KEY:
  [ORANGE]  = Domain Event (something that happened)
  [BLUE]    = Command (intent to do something)
  [YELLOW]  = Actor (who issued the command)
  [PURPLE]  = Policy / Automation (reaction to event)
  [GREEN]   = Read Model / View (what actor needs to see)
  [RED]     = Hotspot / Problem area (unresolved question)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STREAM 1: ENGINEERING WORK ORDER LIFECYCLE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[YELLOW: Director of Engineering / Operator]
  ↓ sees → [GREEN: Work Request Queue]
  ↓ issues → [BLUE: CreateWorkOrder]
  ↓ on → [AGGREGATE: WorkOrder]
  ↓ produces → [ORANGE: WorkOrderCreated]
  ↓ triggers → [PURPLE: SLA Timer Started]
                [PURPLE: NotifyEngineerPolicy]

[YELLOW: System (SLA Timer)]
  → at 75% SLA elapsed →
  [BLUE: TriggerSLAWarning]
  → [ORANGE: WorkOrderSLAWarning]
  → [PURPLE: EscalationNotificationPolicy]
  → [ORANGE: EscalationNotificationSent]

[YELLOW: Field Engineer]
  ↓ receives notification → [GREEN: My Task Queue (Mobile)]
  ↓ issues → [BLUE: AcceptWorkOrder]
  ↓ → [ORANGE: WorkOrderAccepted]
  ↓ scans QR → [GREEN: Asset History View]
  ↓ issues → [BLUE: BeginWorkOrder]
  ↓ → [ORANGE: WorkOrderStarted]
  ↓ executes work →
  ↓ issues → [BLUE: CompleteChecklistItem × N]
  ↓ issues → [BLUE: AttachWorkOrderPhoto]
  ↓ issues → [BLUE: CompleteWorkOrder]
  ↓ → [ORANGE: WorkOrderCompleted]

[YELLOW: Director of Engineering]
  ↓ reviews → [GREEN: Completed WO for Review]
  ↓ issues → [BLUE: ApproveWorkOrderCompletion]
  ↓ → [ORANGE: WorkOrderClosed]
  ↓ triggers → [PURPLE: UpdatePerformanceMetricsPolicy]
               [PURPLE: UpdateHealthScorePolicy]

[YELLOW: System — Intelligence]
  ↓ evaluates → [BLUE: CheckRecurringFailurePattern]
  ↓ IF pattern detected →
  ↓ → [ORANGE: AnomalyDetected]
  ↓ → [PURPLE: CreateInsightPolicy]
  ↓ → [ORANGE: AIInsightGenerated]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STREAM 2: PROCUREMENT LIFECYCLE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[YELLOW: Director of Engineering]
  ↓ sees → [GREEN: Parts Needed Flag on Work Order]
  ↓ issues → [BLUE: SubmitPurchaseRequisition]
  ↓ on → [AGGREGATE: PurchaseRequisition]
  ↓ → [ORANGE: PurchaseRequisitionSubmitted]
  ↓ triggers → [PURPLE: ApprovalRoutingPolicy]
  → routes to correct approver based on value →

[YELLOW: Procurement Manager or GM]
  ↓ sees → [GREEN: Approval Queue]
  ↓ issues → [BLUE: ApprovePurchaseRequisition]
  ↓ → [ORANGE: PurchaseRequisitionApproved]
  ↓ triggers → [PURPLE: BudgetReservationPolicy]

[YELLOW: Procurement Manager]
  ↓ sees → [GREEN: Approved Requisitions Queue]
  ↓ checks → [GREEN: Approved Supplier Directory (filtered by category)]
  ↓ issues → [BLUE: IssueRFQ]
  ↓ → [ORANGE: RFQIssued]
  ↓ [waits for responses] →
  ↓ sees → [GREEN: Quote Comparison Table]
  ↓ issues → [BLUE: SelectQuoteAndCreatePO]
  ↓ → [ORANGE: PurchaseOrderIssued]

  [RED HOTSPOT: What if no supplier responds to RFQ?
   Need: RFQ expiry + re-issue or manual supplier selection flow]

[YELLOW: Field Engineer / Warehouse]
  ↓ receives delivery →
  ↓ sees → [GREEN: Outstanding PO List (Mobile)]
  ↓ issues → [BLUE: ConfirmDelivery] + photo
  ↓ → [ORANGE: DeliveryConfirmed]
  ↓ triggers → [PURPLE: ThreeWayMatchPolicy]

[YELLOW: System]
  ↓ → [BLUE: ExecuteThreeWayMatch]
  ↓ IF matched → [ORANGE: InvoiceMatchCompleted (Matched)]
  ↓ IF mismatch → [ORANGE: InvoiceMatchCompleted (Mismatch)]
              → [PURPLE: BlockPaymentPolicy]
              → [ORANGE: InvoiceDisputeRaised]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STREAM 3: PREVENTIVE MAINTENANCE LIFECYCLE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[YELLOW: Director of Engineering]
  ↓ sees → [GREEN: Asset Registry]
  ↓ issues → [BLUE: CreateMaintenanceSchedule]
  ↓ on → [AGGREGATE: MaintenanceSchedule]
  ↓ → [ORANGE: MaintenanceScheduleCreated]

[YELLOW: System — Scheduler (midnight)]
  ↓ → [BLUE: ExecuteScheduledGeneration]
  ↓ → [ORANGE: ScheduledWorkOrderGenerated]
  → WO created in BC-01 →

[YELLOW: Field Engineer]
  → Same as Stream 1 work order execution →
  ↓ issues → [BLUE: RecordMaintenanceCompletion] (checklist + results)
  ↓ → [ORANGE: MaintenanceTaskCompleted]
  ↓ triggers → [PURPLE: UpdateComplianceRatePolicy]

[YELLOW: System — Compliance Check]
  ↓ IF task not completed within 24h of due date →
  ↓ → [ORANGE: MaintenanceTaskOverdue]
  ↓ → [PURPLE: OverdueAlertPolicy]
  ↓ IF compliance rate drops below threshold →
  ↓ → [ORANGE: MaintenanceComplianceThresholdBreached]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STREAM 4: WEEKLY INTELLIGENCE CYCLE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[YELLOW: System — Sunday 06:00]
  ↓ → [BLUE: CalculateOperationalHealthScore]
  ↓ → [ORANGE: OperationalHealthScoreCalculated]
  ↓ → [BLUE: GenerateWeeklySummaryReport]
  ↓ → [ORANGE: WeeklyReportGenerated]
  ↓ triggers → [PURPLE: DistributeReportPolicy]
  ↓ → Report delivered to GM + Owner via portal + email
Event Storming Hotspots Identified
#	Hotspot	Context	Risk	Resolution Required
H-01	RFQ with zero supplier responses	BC-04	Process gap	Define RFQ expiry + manual escalation flow
H-02	Emergency procurement (no time for approval)	BC-04	Control bypass risk	Emergency bypass with mandatory post-hoc audit
H-03	Asset moved between locations — WO history orphaned?	BC-03	Data integrity	Define: WO history stays at historical location, asset has new location
H-04	Two engineers update same WO offline simultaneously	BC-01	Data conflict	Conflict resolution protocol (Section 12 AC)
H-05	Supplier disputes our performance rating	BC-05	Relationship risk	Define dispute resolution process for performance records
H-06	PM schedule for seasonal asset (closed in summer)	BC-02	False overdue alerts	Introduce AssetSeasonalStatus and schedule suppression
H-07	Multi-currency procurement (foreign supplier)	BC-04	Financial accuracy	Currency conversion service integration — V1.5
SECTION 12 — FUTURE DOMAINS
text

FUTURE DOMAIN: Energy Management & Sustainability
─────────────────────────────────────────────────────────────────
WHEN:    V3.0+ / IOT integration phase
PURPOSE: Track energy consumption by asset and zone.
         Connect to ESG reporting requirements.
         Drive predictive energy optimization.
TRIGGER: IoT sensor integration, ESG regulatory mandates,
         sustainability reporting requirements from international
         hotel brands.
RISK OF DEFERRAL: Hotels will demand it as competitive pressure
                  grows on sustainability from guests and investors.

FUTURE DOMAIN: Inventory & Stock Management
─────────────────────────────────────────────────────────────────
WHEN:    V2.0+
PURPOSE: Track physical stock levels of engineering spare parts
         and consumables. Automate reorder triggers.
         Prevent "pending parts" work order delays.
TRIGGER: Client demand when procurement data reveals
         recurring parts ordering patterns.
RISK OF DEFERRAL: "Pending Parts" work order status exists
                  but no stock intelligence exists.

FUTURE DOMAIN: Human Resources & Workforce Management
─────────────────────────────────────────────────────────────────
WHEN:    V3.0+ (if Triangle Black grows internal engineering teams)
PURPOSE: Manage Triangle Black's own engineering workforce
         certifications, assignments, leave, and performance
         separate from hotel client HR.
TRIGGER: Headcount growth requiring structured HR tooling.
RISK OF DEFERRAL: Low. External HR tools sufficient until scale
                  demands integration.

FUTURE DOMAIN: Contractor Management & Marketplace
─────────────────────────────────────────────────────────────────
WHEN:    V2.5+
PURPOSE: Extend supplier domain specifically for contractors
         (not goods suppliers). Manage contracts, certifications,
         insurance, performance, and project assignments.
TRIGGER: Project module growth and client demand for contractor
         accountability.

FUTURE DOMAIN: Guest Experience Impact Tracking
─────────────────────────────────────────────────────────────────
WHEN:    V3.0+ (via PMS integration)
PURPOSE: Correlate maintenance failures with guest complaints
         and review scores. Quantify the revenue impact
         of engineering performance.
TRIGGER: PMS integration (Oracle OPERA) enables correlation
         between room maintenance history and guest satisfaction.
NOTE:    Never manage guest-facing experience — only correlate
         operational data with guest outcomes.

FUTURE DOMAIN: Regional Benchmarking & Market Intelligence
─────────────────────────────────────────────────────────────────
WHEN:    V3.0+ (requires sufficient property count)
PURPOSE: Provide anonymized cross-property benchmarking for
         maintenance costs, procurement pricing, supplier
         performance, and operational KPIs.
TRIGGER: When platform has 20+ properties providing sufficient
         anonymized data for statistically meaningful benchmarks.
MOAT:    This domain creates the highest-value data product
         and the strongest long-term competitive moat.
SECTION 13 — UNKNOWN & UNCERTAIN AREAS
text

UNKNOWN AREA 01: Supplier Marketplace Regulatory Status
────────────────────────────────────────────────────────
UNCERTAINTY: Under Egyptian commercial law, does operating
             a paid supplier marketplace require specific
             licensing? Is there a brokerage regulation
             that applies?
RISK: Medium-High
ACTION NEEDED: Egyptian legal counsel review before
               designing supplier marketplace (V3)

UNKNOWN AREA 02: AI-Generated Financial Recommendations
────────────────────────────────────────────────────────
UNCERTAINTY: If the platform's AI recommends a specific
             supplier or flags a price anomaly that a client
             acts on and incurs a loss — what is Triangle
             Black's liability?
RISK: Medium
ACTION NEEDED: Legal opinion on AI recommendation liability
               before AI procurement recommendations ship (V2)

UNKNOWN AREA 03: Data Ownership Under Egyptian Law
────────────────────────────────────────────────────
UNCERTAINTY: Egypt's Personal Data Protection Law (Law No. 151
             of 2020) applies to personal data. Does hotel
             operational data (which may include employee
             performance records) fall under this law's scope?
RISK: High
ACTION NEEDED: Privacy legal review before V1.0 launch

UNKNOWN AREA 04: Hotel Brand Compliance Requirements
────────────────────────────────────────────────────
UNCERTAINTY: Do international hotel brands (Marriott, Hilton,
             Accor) have specific requirements for how
             engineering and maintenance records are stored,
             formatted, and made available for brand audits?
RISK: Medium (could require specific report formats or
             data retention periods)
ACTION NEEDED: Direct inquiry to target brand clients
               before V1.0 design is finalized

UNKNOWN AREA 05: Multi-Currency Procurement Accounting
────────────────────────────────────────────────────
UNCERTAINTY: When a PO is issued in USD to a foreign supplier
             but the hotel's accounting is in EGP — which
             exchange rate is used? At what point is the
             rate locked? How are rate movements handled?
RISK: Medium (financial accuracy)
ACTION NEEDED: Accounting and legal review before
               multi-currency PO is implemented (V1.5)
PART II — ENTERPRISE ARCHITECTURE
SECTION 14 — BUSINESS ARCHITECTURE
14.1 — Business Capability Map
text

╔══════════════════════════════════════════════════════════════════════╗
║          TRIANGLE BLACK — BUSINESS CAPABILITY MAP                   ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  TIER 1: STRATEGIC CAPABILITIES (What makes TB unique)              ║
║  ┌────────────────────────────────────────────────────────────┐     ║
║  │ Operational     │ Procurement    │ Supplier       │ AI     │     ║
║  │ Engineering     │ Governance     │ Intelligence   │ Ops    │     ║
║  │ Partnership     │                │ Network        │ Intel  │     ║
║  └────────────────────────────────────────────────────────────┘     ║
║                                                                      ║
║  TIER 2: OPERATIONAL CAPABILITIES (How TB delivers)                 ║
║  ┌──────────────┬──────────────┬──────────────┬───────────────┐    ║
║  │ Work Order   │ Preventive   │ Project      │ Client        │    ║
║  │ Management   │ Maintenance  │ Execution    │ Relationship  │    ║
║  └──────────────┴──────────────┴──────────────┴───────────────┘    ║
║                                                                      ║
║  TIER 3: ENABLING CAPABILITIES (Foundations)                        ║
║  ┌────────────┬────────────┬────────────┬────────────┬──────────┐  ║
║  │ Tenant &   │ Workflow   │ Reporting  │ Document   │ Notif-   │  ║
║  │ Property   │ Engine     │ Analytics  │ Management │ ications │  ║
║  │ Management │            │            │            │          │  ║
║  └────────────┴────────────┴────────────┴────────────┴──────────┘  ║
║                                                                      ║
║  TIER 4: FOUNDATIONAL CAPABILITIES (Platform infrastructure)        ║
║  ┌────────────────┬─────────────────┬────────────────────────────┐ ║
║  │ Identity &     │ Security &      │ Audit & Compliance         │ ║
║  │ Access         │ Data Protection │ Logging                    │ ║
║  └────────────────┴─────────────────┴────────────────────────────┘ ║
╚══════════════════════════════════════════════════════════════════════╝
14.2 — Business Process Architecture
text

LEVEL 1 PROCESSES (Strategic):
  P1.0  Operational Partnership Delivery
  P2.0  Procurement Governance
  P3.0  Supplier Network Management
  P4.0  Client Intelligence Delivery
  P5.0  Platform Operations & Onboarding

LEVEL 2 PROCESSES (Operational — decomposition of Level 1):
  P1.1  Engineering Work Order Lifecycle
  P1.2  Preventive Maintenance Lifecycle
  P1.3  Project Execution Lifecycle
  P2.1  Purchase Requisition to PO
  P2.2  Delivery Confirmation to Invoice Match
  P2.3  Budget Management & Control
  P3.1  Supplier Onboarding & Qualification
  P3.2  Supplier Performance Management
  P3.3  Supplier Compliance Monitoring
  P4.1  Operational Health Score Generation
  P4.2  AI Insight Generation
  P4.3  Report Generation & Distribution
  P5.1  Tenant & Property Onboarding
  P5.2  User Provisioning & Access Management
  P5.3  Platform Configuration Management
SECTION 15 — APPLICATION ARCHITECTURE
15.1 — Application Architecture Style Decision
text

ARCHITECTURE STYLE: Modular Monolith → Microservices Migration Path

RATIONALE:
  V1.0: Modular Monolith
  ────────────────────────────────────────────────────────────
  - Faster to build and deploy
  - Simpler debugging and testing
  - Single deployment unit reduces operational complexity
  - Modules are independently developed with clean internal
    boundaries (matching Bounded Contexts)
  - Shared database with schema-per-bounded-context isolation
  - All inter-module communication via internal interfaces
    (not HTTP calls within the monolith)

  V2.0+: Selective Microservices Extraction
  ────────────────────────────────────────────────────────────
  - Extract BC-07 (AI Intelligence) first — different scaling
    and technology needs (ML runtime)
  - Extract BC-10 (Workflow Engine) — shared infrastructure
    serving many contexts
  - Extract BC-05 (Supplier) — may become its own product
  - Core operational contexts (BC-01, BC-02, BC-03, BC-04)
    may remain co-deployed if performance is adequate

  MIGRATION STRATEGY: Strangler Fig Pattern
  ────────────────────────────────────────────────────────────
  Never do a big-bang rewrite. Extract one bounded context
  at a time. Maintain behavioral compatibility throughout.
15.2 — Application Component Architecture
text

╔══════════════════════════════════════════════════════════════════════════╗
║              APPLICATION ARCHITECTURE — LAYER VIEW                      ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║  ┌──────────────────────────────────────────────────────────────────┐  ║
║  │                     CLIENT APPLICATIONS TIER                      │  ║
║  ├──────────────────┬───────────────────────┬────────────────────────┤  ║
║  │  WEB APPLICATION │   MOBILE APPLICATION   │   CLIENT PORTAL APP   │  ║
║  │  (Desktop/Tablet)│   (iOS + Android)      │   (Web — hotel access)│  ║
║  │  React / Next.js │   React Native         │   React / Next.js     │  ║
║  └──────────────────┴───────────────────────┴────────────────────────┘  ║
║                              ↕ HTTPS / WSS                              ║
║  ┌──────────────────────────────────────────────────────────────────┐  ║
║  │                      API GATEWAY TIER                             │  ║
║  ├──────────────────────────────────────────────────────────────────┤  ║
║  │  Authentication | Authorization | Rate Limiting | Routing        │  ║
║  │  Request Validation | API Versioning | SSL Termination           │  ║
║  └──────────────────────────────────────────────────────────────────┘  ║
║                              ↕ Internal                                 ║
║  ┌──────────────────────────────────────────────────────────────────┐  ║
║  │                   APPLICATION SERVICES TIER                       │  ║
║  │  (Modular Monolith — V1.0 | Selective Microservices — V2.0+)    │  ║
║  ├─────────────┬─────────────┬─────────────┬─────────────┬─────────┤  ║
║  │ Engineering │ Procurement │  Supplier   │   Project   │  Intel  │  ║
║  │ Operations  │ Service     │  Service    │  Service    │ Service │  ║
║  │ Service     │             │             │             │ (AI)    │  ║
║  │ [BC01+BC02] │ [BC04]      │  [BC05]     │  [BC06]     │ [BC07]  │  ║
║  ├─────────────┴─────────────┴─────────────┴─────────────┴─────────┤  ║
║  │   Asset Registry [BC03] │ Client Portal [BC08] │ Reporting [BC14]│  ║
║  ├─────────────────────────────────────────────────────────────────┤  ║
║  │ Tenant [BC09] │ Workflow [BC10] │ Identity [BC11] │ Notify [BC12]│  ║
║  └──────────────────────────────────────────────────────────────────┘  ║
║                              ↕ Internal Events                          ║
║  ┌──────────────────────────────────────────────────────────────────┐  ║
║  │                     DOMAIN EVENT BUS                              │  ║
║  │                  (Internal — V1.0: In-process)                   │  ║
║  │                  (V2.0+: Message Broker — Amazon SQS/SNS)        │  ║
║  └──────────────────────────────────────────────────────────────────┘  ║
║                              ↕                                          ║
║  ┌──────────────────────────────────────────────────────────────────┐  ║
║  │                     DATA TIER                                     │  ║
║  ├──────────────────────────────────────────────────────────────────┤  ║
║  │  Primary DB (PostgreSQL)  │  Read Replica  │  Audit DB (append)  │  ║
║  │  Schema per BC            │  (Reports/BI)  │                     │  ║
║  ├──────────────────────────────────────────────────────────────────┤  ║
║  │  AI/ML Data Store (S3)  │  Cache (Redis)  │  Search (OpenSearch) │  ║
║  └──────────────────────────────────────────────────────────────────┘  ║
╚══════════════════════════════════════════════════════════════════════════╝
15.3 — API Design Architecture
text

API DESIGN PRINCIPLES:
─────────────────────────────────────────────────────────────────
1. REST for CRUD operations and resource management
2. WebSocket for real-time updates (dashboard, notifications)
3. Versioned from day one: /api/v1/... /api/v2/...
4. JSON:API specification for consistent response format
5. OpenAPI 3.0 specification for all endpoints
6. Cursor-based pagination (not offset) for all list endpoints
7. HATEOAS for resource navigation (partial — key endpoints)
8. Idempotency keys required for all mutating operations

API VERSIONING STRATEGY:
─────────────────────────────────────────────────────────────────
  URL versioning: /api/v1/work-orders
  Version support policy: N-1 (current + 1 previous version)
  Deprecation notice: Minimum 6 months before removal
  Breaking changes: Only in new major version

REAL-TIME API (WebSocket):
─────────────────────────────────────────────────────────────────
  Events pushed to connected clients:
  - Work order status changes
  - New assignments
  - SLA alerts
  - Dashboard KPI updates
  - Notification delivery
  
  Technology: Socket.io over WSS
  Fallback: Long-polling for environments blocking WebSocket

INTERNAL SERVICE COMMUNICATION (V1.0):
─────────────────────────────────────────────────────────────────
  In-process method calls between modules
  All cross-module calls through defined interfaces (ports)
  No direct database access across module boundaries
  
INTERNAL SERVICE COMMUNICATION (V2.0+):
─────────────────────────────────────────────────────────────────
  Async: AWS SQS (queues) + SNS (fan-out)
  Sync (when required): gRPC between services
  Event schema: CloudEvents specification v1.0
SECTION 16 — DATA ARCHITECTURE
16.1 — Data Architecture Principles
text

PRINCIPLE 1: DATA SOVEREIGNTY
  Each Bounded Context owns its data completely.
  No other context may query another context's database directly.
  All cross-context data access is through defined APIs or events.

PRINCIPLE 2: SCHEMA PER BOUNDED CONTEXT
  In the shared PostgreSQL cluster (V1.0):
    work_orders schema
    preventive_maintenance schema
    asset_registry schema
    procurement schema
    supplier schema
    projects schema
    intelligence schema
    client_portal schema
    tenant_property schema
    workflow schema
    identity schema
    notifications schema
    audit_log schema
    reporting schema
  
  Schema boundaries enforce BC boundaries in the database.
  Separate service accounts per schema with minimum privilege.

PRINCIPLE 3: TENANT DATA ISOLATION
  Row-Level Security (RLS) in PostgreSQL enforces tenant isolation.
  Every table in every schema has a tenant_id column.
  RLS policy: users can only see rows where tenant_id matches
  their authenticated tenant context.
  This is enforced at the database level — not just application.

PRINCIPLE 4: IMMUTABILITY OF AUDIT DATA
  The audit_log schema uses append-only tables.
  DELETE and UPDATE are revoked from all service accounts
  for audit tables.
  Audit records are cryptographically hashed on write for
  tamper detection.

PRINCIPLE 5: READ MODEL SEPARATION
  Write operations go to the operational (primary) database.
  Read-heavy operations (dashboards, reports, analytics) use:
  - PostgreSQL Read Replica (async replication)
  - Dedicated read models in the intelligence schema
    (denormalized, optimized for query performance)
  
  CQRS pattern applied: Command → Primary DB.
                        Query  → Read Replica / Read Models.

PRINCIPLE 6: AI DATA ISOLATION
  Training data is stored in isolated S3 buckets,
  partitioned by tenant.
  No cross-tenant data sharing for AI training without
  explicit written consent.
  All AI training data is anonymized before use.
16.2 — Core Entity Relationship Overview
text

TENANT HIERARCHY:
─────────────────────────────────────────────────────────────────
  Tenant (1) ──────────── (N) PropertyGroup
  PropertyGroup (1) ────── (N) Property
  Property (1) ─────────── (N) All operational entities

OPERATIONAL ENTITY RELATIONSHIPS:
─────────────────────────────────────────────────────────────────
  Property (1) ─── (N) Asset
  Property (1) ─── (N) Location
  Location (1) ─── (N) Asset
  Asset (1) ─────── (N) MaintenanceSchedule
  Asset (1) ─────── (N) WorkOrder (via AssetReference)
  
  WorkOrder (1) ─── (N) WorkOrderTask
  WorkOrder (1) ─── (N) WorkOrderNote
  WorkOrder (1) ─── (N) WorkOrderAttachment
  WorkOrder (1) ─── (1) Checklist
  Checklist (1) ─── (N) ChecklistItem
  
  MaintenanceSchedule (1) ─── (N) ScheduledMaintenanceRecord
  ScheduledMaintenanceRecord (1) ─── (1) WorkOrder [BC-01]
  
  Supplier (1) ─── (N) ComplianceDocument
  Supplier (1) ─── (N) PerformanceRecord
  Supplier (1) ─── (N) SupplierContact
  
  PurchaseRequisition (1) ─── (1) PurchaseOrder
  PurchaseRequisition (N) ─── (1) ApprovalChain
  PurchaseOrder (1) ─── (1) Supplier
  PurchaseOrder (1) ─── (N) DeliveryRecord
  PurchaseOrder (1) ─── (N) Invoice
  Invoice (1) ─── (1) ThreeWayMatchResult
  
  Project (1) ─── (N) Milestone
  Project (1) ─── (N) Snag
  Project (1) ─── (N) ProjectDocument
  Milestone (1) ─── (N) MilestoneTask
16.3 — Data Retention Policy
Data Category	Retention Period	Storage Tier	Legal Basis
Work Orders (operational)	7 years	Hot (0–1yr), Warm (1–3yr), Cold (3–7yr)	Hotel audit requirements
Procurement Records	7 years	Hot (0–2yr), Cold (2–7yr)	Financial audit requirements
Audit Logs	7 years minimum	Append-only, Cold after 1yr	Compliance
AI Training Data	3 years (rolling)	S3, lifecycle managed	Model freshness
Generated Reports	5 years	Document store	Client contracts
Session Logs	90 days	Hot	Security investigation
Notification Records	365 days	Hot	Delivery verification
Asset History	Asset lifetime + 3 years	Hot while active, Cold after decommission	Warranty, legal
16.4 — Data Classification
text

CLASSIFICATION LEVEL 1: RESTRICTED
  Tenant PII (user personal data)
  Authentication credentials
  Supplier financial details
  Contract values
  Encryption: AES-256 at rest, TLS 1.3 in transit
  Access: Minimum privilege, logged

CLASSIFICATION LEVEL 2: CONFIDENTIAL
  Operational KPIs and health scores
  Procurement spend data
  Supplier performance scores
  Client communication threads
  Encryption: AES-256 at rest, TLS 1.3 in transit
  Access: Role-based, tenant-isolated

CLASSIFICATION LEVEL 3: INTERNAL
  Work order operational data
  Asset maintenance records
  Project progress data
  Encryption: AES-256 at rest, TLS 1.3 in transit
  Access: Role-based, tenant-isolated

CLASSIFICATION LEVEL 4: OPERATIONAL
  System logs, performance metrics
  Notification delivery records
  Encryption: At rest
  Access: Operations team only
SECTION 17 — TECHNOLOGY ARCHITECTURE
17.1 — Technology Stack Decisions
text

LAYER: FRONTEND — Web Application
─────────────────────────────────────────────────────────────────
CHOSEN:    React 18 + Next.js 14 (App Router)
REASONING: 
  - SSR/SSG for performance-critical dashboards
  - Large ecosystem, strong talent pool in Egypt/Middle East
  - Built-in API routes reduce separate BFF service need
  - Excellent TypeScript support
  - Strong RTL/Arabic support ecosystem
ALT CONSIDERED: Vue.js (rejected: smaller ecosystem), 
                Angular (rejected: over-engineered for this case)
TRADE-OFF: Next.js adds complexity vs. plain React;
           justified by SEO and initial load performance needs.

STATE MANAGEMENT: Zustand (lightweight) + React Query (server state)
UI COMPONENT LIBRARY: Shadcn/ui + TailwindCSS
  REASONING: Maximum design flexibility; not locked to a component
             library's visual language.

LAYER: FRONTEND — Mobile Application
─────────────────────────────────────────────────────────────────
CHOSEN:    React Native (Expo managed workflow)
REASONING:
  - Single codebase for iOS and Android
  - Code sharing with web (business logic, types, validation)
  - Expo simplifies build/deploy pipeline
  - Strong offline support via WatermelonDB or MMKV
  - Field engineer UX requires native performance
ALT CONSIDERED: Flutter (rejected: team unfamiliar, separate codebase
                from web), Native (rejected: 2x cost)
TRADE-OFF: RN slightly below native performance; acceptable for
           the work order execution use case.

OFFLINE STORAGE (Mobile): WatermelonDB (SQLite-backed)
  REASONING: High-performance local database with sync capability.
             Handles conflict resolution for offline work orders.

LAYER: BACKEND — Application Services
─────────────────────────────────────────────────────────────────
CHOSEN:    Node.js (TypeScript) with NestJS framework
REASONING:
  - TypeScript end-to-end (shared types with frontend)
  - NestJS enforces modular architecture matching our BC design
  - NestJS Modules map directly to Bounded Contexts
  - Strong DDD and CQRS support (NestJS + CQRS module)
  - Large ecosystem for hospitality-relevant integrations
  - Event-driven architecture support built-in
ALT CONSIDERED: 
  Go (rejected: excellent performance but smaller team pool in Egypt)
  Python/Django (rejected: less suited to event-driven DDD patterns)
  Java/Spring (rejected: excessive overhead for startup phase;
               valid choice for V3 microservices extraction)
TRADE-OFF: Node.js single-threaded — CPU-intensive AI workloads
           must be isolated to separate service (Python).

AI/ML SERVICE: Python (FastAPI) — separate service
  REASONING: Python is the ecosystem standard for ML/AI.
             Isolated from main application service.
             Communicates via internal API + message queue.

LAYER: API GATEWAY
─────────────────────────────────────────────────────────────────
CHOSEN:    AWS API Gateway + custom middleware layer
V2.0+:     Kong Gateway (self-managed) or AWS API Gateway v2
REASONING:
  - Rate limiting, authentication, routing managed centrally
  - Not reinventing gateway logic in application code
  - Supports WebSocket APIs natively

LAYER: DATABASE — Primary
─────────────────────────────────────────────────────────────────
CHOSEN:    PostgreSQL 16 (AWS RDS or Aurora PostgreSQL)
REASONING:
  - ACID transactions for financial and operational data integrity
  - Row-Level Security (RLS) for tenant isolation at DB level
  - Schema separation per Bounded Context
  - Excellent JSON support for flexible fields without sacrifice
  - LISTEN/NOTIFY for lightweight event notification
  - Strong Egyptian/Middle East cloud provider support
  - Mature, battle-tested, no vendor lock-in
ALT CONSIDERED:
  MySQL (rejected: weaker RLS support, fewer advanced features)
  MongoDB (rejected: eventual consistency inappropriate for
           financial and operational integrity requirements)
TRADE-OFF: Horizontal scaling of PostgreSQL requires careful planning
           (read replicas + sharding strategy defined in NFRs).

LAYER: CACHE
─────────────────────────────────────────────────────────────────
CHOSEN:    Redis 7 (AWS ElastiCache)
USE CASES: 
  - Session storage
  - API rate limit counters
  - Frequently-read reference data (supplier list, asset list)
  - Real-time dashboard KPI cache (5-minute TTL)
  - Distributed lock for scheduled job coordination

LAYER: SEARCH
─────────────────────────────────────────────────────────────────
CHOSEN:    OpenSearch (AWS OpenSearch Service) — V1.5+
USE CASES:
  - Full-text search across work orders, assets, suppliers
  - Advanced procurement item search
  - AI document retrieval (RAG pattern)
V1.0: PostgreSQL full-text search (sufficient for initial scale)

LAYER: FILE STORAGE
─────────────────────────────────────────────────────────────────
CHOSEN:    AWS S3
USE CASES:
  - Work order photos
  - Asset documents
  - Supplier compliance documents
  - Generated PDF reports
  - AI training data
  - Project documents
POLICY: Pre-signed URLs for all file access (no public buckets)
        Lifecycle rules for hot/warm/cold tiering

LAYER: MESSAGE BROKER (V2.0+)
─────────────────────────────────────────────────────────────────
CHOSEN:    AWS SQS + SNS (V2.0) → Apache Kafka (V3.0 if volume justifies)
REASONING:
  - SQS/SNS: Managed, low operational overhead, right fit for V2
  - Kafka: When event volume and stream processing demand it (V3)
V1.0: In-process EventEmitter (NestJS event bus) — simpler,
      sufficient, easily replaceable

LAYER: AI/ML PLATFORM
─────────────────────────────────────────────────────────────────
CHOSEN:    AWS Bedrock (foundation models) + SageMaker (custom models)
LLM:       Claude 3 (via Bedrock) for report generation and assistant
ML MODELS: SageMaker for custom predictive maintenance models
VECTOR DB: OpenSearch with vector plugin (for RAG — V2.0+)
REASONING:
  - AWS-native reduces integration complexity
  - Bedrock provides access to multiple foundation models
  - SageMaker enables custom model training on operational data
  - Data never leaves the AWS account (no 3rd party AI data sharing)

LAYER: MONITORING & OBSERVABILITY
─────────────────────────────────────────────────────────────────
CHOSEN:    
  Application Performance: AWS CloudWatch + Datadog (V2+)
  Error Tracking: Sentry
  Log Aggregation: AWS CloudWatch Logs (V1) → OpenSearch (V2)
  Distributed Tracing: AWS X-Ray
  Uptime: AWS CloudWatch Synthetics

LAYER: AUTHENTICATION & IDENTITY
─────────────────────────────────────────────────────────────────
CHOSEN:    AWS Cognito (V1.0) → Auth0 (V2.0 if SSO requirements grow)
REASONING:
  - AWS Cognito: Tightly integrated, low cost, sufficient for V1
  - Auth0: Better enterprise SSO support for large hotel groups
MFA: TOTP (Google Authenticator) + SMS OTP
SECTION 18 — INTEGRATION ARCHITECTURE
18.1 — Integration Patterns
text

PATTERN 1: EVENT-DRIVEN INTEGRATION (Primary for async)
─────────────────────────────────────────────────────────────────
When to use: BC-to-BC communication where eventual consistency
             is acceptable (most operational flows)
Implementation: Domain events via internal bus (V1),
                SQS/SNS (V2+)
Guarantee: At-least-once delivery
Consumer responsibility: Idempotent event handlers

PATTERN 2: REQUEST-RESPONSE API (For sync cross-BC queries)
─────────────────────────────────────────────────────────────────
When to use: When real-time data is required and eventual
             consistency is not acceptable
             Example: Checking supplier compliance before PO issuance
Implementation: Internal service calls through defined interfaces
Design rule: Keep synchronous dependencies minimal.
             Each synchronous call is a potential failure point.

PATTERN 3: ANTI-CORRUPTION LAYER (For external integrations)
─────────────────────────────────────────────────────────────────
When to use: All integrations with external systems
             (PMS, accounting, ERP)
Purpose: Translate external models to internal domain models.
         Protect domain purity from external model changes.
Implementation: Dedicated adapter services per external system

PATTERN 4: PUBLISHED LANGUAGE (For partner API access)
─────────────────────────────────────────────────────────────────
When to use: When external systems need to read/write
             Triangle Black platform data (V3 partner API)
Implementation: OpenAPI 3.0 specification published and versioned
                API Gateway enforced rate limits per partner
18.2 — External Integration Roadmap
text

V1.0 INTEGRATIONS (Required at Launch):
─────────────────────────────────────────────────────────────────
INT-01: Email Service
  Provider: AWS SES (SendGrid as backup)
  Purpose: Transactional emails, reports distribution
  Pattern: Fire-and-forget with delivery confirmation

INT-02: Push Notification Service
  Provider: Firebase Cloud Messaging (FCM)
  Purpose: Mobile push notifications for engineers
  Pattern: Fire-and-forget with receipt tracking

INT-03: File Storage
  Provider: AWS S3
  Purpose: All document and photo storage
  Pattern: Direct upload with pre-signed URLs

INT-04: PDF Generation
  Provider: Puppeteer (server-side) / Gotenberg
  Purpose: Report and PO PDF generation
  Pattern: Synchronous generation on demand

INT-05: Authentication
  Provider: AWS Cognito
  Purpose: User identity and session management
  Pattern: OAuth 2.0 / JWT

V1.5 INTEGRATIONS:
─────────────────────────────────────────────────────────────────
INT-06: SMS Notification
  Provider: Twilio (or Vonage for Middle East coverage)
  Purpose: Critical SLA alerts, OTP for MFA
  Pattern: Fire-and-forget

INT-07: QR Code Generation
  Provider: In-house library (qrcode npm package)
  Purpose: Asset QR code generation
  Pattern: Synchronous, server-side

V2.0 INTEGRATIONS:
─────────────────────────────────────────────────────────────────
INT-08: Oracle OPERA PMS
  Purpose: Room-linked work orders; correlate room status
           with maintenance history
  Pattern: REST API with ACL translation layer
  Challenge: OPERA API varies by version and property;
             requires per-property adapter configuration

INT-09: Accounting System (Sun Systems / Microsoft Dynamics)
  Purpose: Sync approved invoices for payment processing;
           sync budget data from finance system
  Pattern: Scheduled batch sync + webhook on approval events
  NOTE: Platform does NOT replace accounting. It feeds it.

INT-10: WhatsApp Business API
  Purpose: Critical alert delivery for users who prefer WhatsApp
  Provider: Meta Business API (via Twilio or direct)
  Pattern: Outbound notification only (no inbound)
  Note: High demand in Egypt market — important for adoption

V3.0 INTEGRATIONS:
─────────────────────────────────────────────────────────────────
INT-11: BIM/CAD Systems
  Purpose: Link assets to building model for visual navigation
  Pattern: Read-only import

INT-12: IoT Sensor Platform
  Purpose: Real-time asset telemetry for predictive maintenance
  Provider: AWS IoT Core
  Pattern: MQTT → IoT Core → SQS → Maintenance Domain

INT-13: Energy Management Systems
  Purpose: Correlate maintenance with energy consumption patterns
  Pattern: REST API integration with ACL

INT-14: External BI Tools (Power BI / Tableau)
  Purpose: Allow clients to connect their own BI tools
  Pattern: Read-only API + ODBC connector via OpenSearch
SECTION 19 — SECURITY ARCHITECTURE
19.1 — Security Architecture Framework
text

SECURITY MODEL: Zero Trust Architecture
─────────────────────────────────────────────────────────────────
PRINCIPLE: "Never trust, always verify"
  - No implicit trust based on network location
  - Every request is authenticated and authorized
  - Every access is logged
  - Least privilege by default — never by exception
  - Assume breach — design for detection and containment
SECTION 19 — SECURITY ARCHITECTURE
19.1 — Security Philosophy
text

╔══════════════════════════════════════════════════════════════════════╗
║                  TRIANGLE BLACK SECURITY PHILOSOPHY                  ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  PRINCIPLE 1: ZERO TRUST BY DEFAULT                                 ║
║  ─────────────────────────────────────────────────────────────     ║
║  No user, device, service, or network is trusted by default.        ║
║  Every request is authenticated. Every action is authorized.        ║
║  Trust is earned per-request, not assumed per-session.              ║
║                                                                      ║
║  PRINCIPLE 2: DEFENSE IN DEPTH                                      ║
║  ─────────────────────────────────────────────────────────────     ║
║  Security is layered. Perimeter. Network. Application.              ║
║  Data. Identity. Audit. No single control is relied upon.           ║
║  Breach one layer — five more layers remain.                        ║
║                                                                      ║
║  PRINCIPLE 3: LEAST PRIVILEGE EVERYWHERE                            ║
║  ─────────────────────────────────────────────────────────────     ║
║  Every user, service, and process has the minimum access            ║
║  required to perform its function. Nothing more. Ever.              ║
║                                                                      ║
║  PRINCIPLE 4: SECURITY AS ARCHITECTURE                              ║
║  ─────────────────────────────────────────────────────────────     ║
║  Security is designed before development begins.                    ║
║  It cannot be retrofitted. It cannot be patched on top.             ║
║  It is structural — built into every layer.                         ║
║                                                                      ║
║  PRINCIPLE 5: AUDITABILITY IS NON-NEGOTIABLE                       ║
║  ─────────────────────────────────────────────────────────────     ║
║  Every access event, every data change, every authentication        ║
║  attempt is logged immutably. The platform's entire history         ║
║  is reconstructable from audit logs.                                ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
19.2 — Security Domain Model
text

┌─────────────────────────────────────────────────────────────────────────┐
│                    SECURITY DOMAIN LAYERS                               │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LAYER 0: PERIMETER SECURITY                                     │   │
│  │  DDoS Protection │ WAF │ CDN │ Rate Limiting │ Geo-Restriction  │   │
│  └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LAYER 1: NETWORK SECURITY                                       │   │
│  │  VPC │ Private Subnets │ Security Groups │ NACLs │ VPN          │   │
│  └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LAYER 2: IDENTITY & ACCESS                                      │   │
│  │  Identity Provider │ MFA │ RBAC │ OAuth 2.0 │ JWT │ SAML       │   │
│  └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LAYER 3: APPLICATION SECURITY                                   │   │
│  │  Input Validation │ CSRF │ XSS │ SQL Injection │ OWASP Top 10  │   │
│  └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LAYER 4: DATA SECURITY                                          │   │
│  │  Encryption at Rest │ Encryption in Transit │ Key Management    │   │
│  │  Data Masking │ Tenant Isolation │ PII Protection               │   │
│  └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LAYER 5: AUDIT & MONITORING                                     │   │
│  │  SIEM │ Immutable Audit Logs │ Anomaly Detection │ Alerting     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
19.3 — Identity & Access Management Architecture
Identity Provider Design
text

┌─────────────────────────────────────────────────────────────────────────┐
│                   IDENTITY ARCHITECTURE                                  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    IDENTITY PROVIDER (IDP)                        │  │
│  │                                                                   │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │  │
│  │  │   Internal   │  │    SSO /     │  │     Social / MFA     │  │  │
│  │  │  Username +  │  │  Enterprise  │  │   Authenticator App  │  │  │
│  │  │   Password   │  │ SAML 2.0 /  │  │   SMS OTP (Fallback) │  │  │
│  │  │    + MFA     │  │  OAuth 2.0   │  │   Email OTP          │  │  │
│  │  └──────────────┘  └──────────────┘  └──────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                 │                                        │
│                                 ▼                                        │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    TOKEN ISSUANCE                                 │  │
│  │                                                                   │  │
│  │  Access Token (JWT)          │  Refresh Token                   │  │
│  │  ─ Short-lived: 15 minutes   │  ─ Long-lived: 7 days            │  │
│  │  ─ Contains: user_id,        │  ─ Stored: Secure HttpOnly       │  │
│  │    tenant_id, roles,         │    Cookie (never localStorage)   │  │
│  │    permissions, exp          │  ─ Rotated on every use          │  │
│  │  ─ Signed: RS256             │  ─ Revocable: stored server-side │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
Role-Based Access Control (RBAC) Matrix
text

┌──────────────────┬────────┬────────┬────────┬────────┬────────┬────────┐
│ PERMISSION       │ Field  │ Ops    │ Dept   │ Prop   │ Client │ System │
│                  │ Tech   │ Staff  │ Mgr    │ Admin  │ Admin  │ Admin  │
├──────────────────┼────────┼────────┼────────┼────────┼────────┼────────┤
│ View Work Orders │  Own   │  All   │  All   │  All   │  Read  │  All   │
│ Create WO        │   ✗    │   ✓    │   ✓    │   ✓    │  Req   │   ✓    │
│ Assign WO        │   ✗    │   ✓    │   ✓    │   ✓    │   ✗    │   ✓    │
│ Close WO         │  Own   │   ✓    │   ✓    │   ✓    │   ✗    │   ✓    │
│ View Procurement │   ✗    │  Own   │  Dept  │  All   │  Read  │  All   │
│ Create PR        │   ✗    │   ✓    │   ✓    │   ✓    │  Req   │   ✓    │
│ Approve PR       │   ✗    │   ✗    │ Tier 1 │ Tier 2 │   ✗    │  All   │
│ Issue PO         │   ✗    │   ✗    │   ✗    │   ✓    │   ✗    │   ✓    │
│ View Suppliers   │   ✗    │  Read  │  Read  │  All   │  Read  │  All   │
│ Manage Suppliers │   ✗    │   ✗    │   ✗    │   ✓    │   ✗    │   ✓    │
│ View Dashboard   │   ✗    │ Team   │  Dept  │  All   │  All   │  All   │
│ AI Reports       │   ✗    │   ✗    │  Read  │  All   │  All   │  All   │
│ User Management  │   ✗    │   ✗    │   ✗    │  Prop  │  Prop  │  All   │
│ System Config    │   ✗    │   ✗    │   ✗    │   ✗    │   ✗    │   ✓    │
│ Audit Logs       │   ✗    │   ✗    │   ✗    │  Read  │  Read  │  All   │
│ Delete Records   │   ✗    │   ✗    │   ✗    │   ✗    │   ✗    │ Admin  │
└──────────────────┴────────┴────────┴────────┴────────┴────────┴────────┘

KEY:
  Own    = Only their own records
  All    = All records within their tenant
  Read   = Read-only access
  Req    = Submit request only (cannot approve)
  Dept   = Department-scoped records only
  Prop   = Property-scoped records only
  ✓      = Full permission
  ✗      = No access
Tenant Isolation Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                     MULTI-TENANT ISOLATION MODEL                         │
│                                                                          │
│  TENANT IDENTIFIER PROPAGATION:                                         │
│  ─────────────────────────────────────────────────────────────────     │
│  Every authenticated request carries:                                   │
│    JWT Payload: { user_id, tenant_id, property_id, roles }             │
│    API Gateway: Validates tenant_id on every request                   │
│    Service Layer: Injects tenant_id into every DB query                │
│    Database: Row-level security enforces tenant_id on every table      │
│                                                                          │
│  ISOLATION GUARANTEE:                                                   │
│  ─────────────────────────────────────────────────────────────────     │
│  Hotel A                        Hotel B                                 │
│  ┌────────────────┐             ┌────────────────┐                     │
│  │ tenant_id: A   │             │ tenant_id: B   │                     │
│  │ ─────────────  │             │ ─────────────  │                     │
│  │ All WOs        │    WALL     │ All WOs        │                     │
│  │ All POs        │ ╠═══════╣   │ All POs        │                     │
│  │ All Assets     │             │ All Assets     │                     │
│  │ All Suppliers* │             │ All Suppliers* │                     │
│  └────────────────┘             └────────────────┘                     │
│                                                                          │
│  * Supplier directory: Shared master list with per-tenant customization │
│    Hotel A cannot see Hotel B's private supplier notes or ratings.      │
│    Both can access the shared approved supplier catalog.                │
│                                                                          │
│  DATABASE-LEVEL ENFORCEMENT:                                            │
│  ─────────────────────────────────────────────────────────────────     │
│  PostgreSQL Row-Level Security (RLS):                                   │
│  CREATE POLICY tenant_isolation ON work_orders                          │
│    USING (tenant_id = current_setting('app.tenant_id')::uuid);         │
│                                                                          │
│  Even if application code has a bug — the database                     │
│  enforces isolation at the storage layer.                               │
└─────────────────────────────────────────────────────────────────────────┘
19.4 — Data Security Architecture
Encryption Strategy
text

┌─────────────────────────────────────────────────────────────────────────┐
│                      ENCRYPTION ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  IN TRANSIT:                                                            │
│  ─────────────────────────────────────────────────────────────────     │
│  External Traffic:  TLS 1.3 (minimum) — TLS 1.2 deprecated             │
│  Internal Services: mTLS (mutual TLS) between microservices             │
│  Certificate Mgmt:  Automated via Let's Encrypt / AWS ACM               │
│  HSTS:             Enabled with minimum 1-year max-age                  │
│                                                                          │
│  AT REST:                                                               │
│  ─────────────────────────────────────────────────────────────────     │
│  Database:          AES-256-GCM (transparent data encryption)           │
│  File Storage:      AES-256 server-side encryption (SSE)                │
│  Backup Files:      AES-256 with separate encryption keys               │
│  Logs:              AES-256 at storage level                            │
│                                                                          │
│  KEY MANAGEMENT:                                                        │
│  ─────────────────────────────────────────────────────────────────     │
│  Master Key:        Cloud HSM (Hardware Security Module)                │
│  Key Hierarchy:                                                         │
│    HSM Master Key                                                       │
│      └── Key Encryption Key (KEK) — per tenant                         │
│              └── Data Encryption Key (DEK) — per data class            │
│                                                                          │
│  Key Rotation:      DEK: 90 days | KEK: 1 year | Master: 3 years       │
│  Key Access:        Only authorized services via IAM roles              │
│  Audit:             Every key access event logged                       │
│                                                                          │
│  SENSITIVE FIELD ENCRYPTION (Application Level):                       │
│  ─────────────────────────────────────────────────────────────────     │
│  PII Fields:        Supplier contact details, user personal data        │
│  Financial Data:    Invoice amounts, payment terms                      │
│  Encryption:        AES-256-GCM at application layer (before DB write) │
│  Search:            Blind index approach for encrypted searchable fields│
└─────────────────────────────────────────────────────────────────────────┘
19.5 — Application Security Architecture
OWASP Top 10 Controls
OWASP Risk	Triangle Black Control	Implementation Layer
A01: Broken Access Control	RBAC enforced at API Gateway + Service + Database	Three layers — not one
A02: Cryptographic Failures	AES-256 at rest, TLS 1.3 in transit, no weak algorithms	Enforced via policy
A03: Injection	Parameterized queries ONLY — no string concatenation	ORM-enforced
A04: Insecure Design	Threat modeling per module before development	Pre-development gate
A05: Security Misconfiguration	Infrastructure-as-Code with security policy as code	IaC-enforced
A06: Vulnerable Components	Automated dependency scanning in CI/CD pipeline	SCA tools — block on critical CVE
A07: Auth & Session Failures	JWT short-lived, secure refresh tokens, MFA enforced	Token architecture
A08: Integrity Failures	Signed container images, verified supply chain	CI/CD pipeline signing
A09: Logging Failures	Centralized SIEM, immutable logs, all events captured	Infrastructure layer
A10: SSRF	No server-side URL fetching from user input; allowlist only	Input validation
API Security Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                      API SECURITY LAYERS                                 │
│                                                                          │
│  CLIENT REQUEST                                                          │
│       │                                                                  │
│       ▼                                                                  │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  LAYER 1: WAF (Web Application Firewall)                          │  │
│  │  → SQL Injection patterns blocked                                 │  │
│  │  → XSS payloads blocked                                          │  │
│  │  → Malformed request bodies rejected                              │  │
│  │  → Rate limiting: 100 req/min (standard), 10 req/min (auth)      │  │
│  │  → Geo-blocking: Configurable per deployment region              │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  LAYER 2: API GATEWAY                                             │  │
│  │  → JWT validation (signature + expiry + claims)                  │  │
│  │  → tenant_id extraction and propagation                          │  │
│  │  → Request signing verification (for service-to-service)         │  │
│  │  → API versioning enforcement (/v1/, /v2/)                       │  │
│  │  → Request/response logging                                       │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  LAYER 3: SERVICE AUTHORIZATION                                   │  │
│  │  → Fine-grained permission check (can this role do this action?) │  │
│  │  → Resource ownership validation (is this their data?)           │  │
│  │  → Business rule validation (is this action valid in this state?)│  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  LAYER 4: DATA LAYER ISOLATION                                    │  │
│  │  → Row-Level Security (PostgreSQL RLS)                           │  │
│  │  → tenant_id injected into every query automatically              │  │
│  │  → No raw SQL — ORM only in application code                     │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
19.6 — Security Monitoring & SIEM Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                    SECURITY MONITORING PIPELINE                          │
│                                                                          │
│  EVENT SOURCES:                                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │   App    │ │  Infra   │ │  Auth    │ │  DB      │ │  Network │   │
│  │  Events  │ │  Logs    │ │  Events  │ │  Query   │ │  Flow    │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘   │
│       └─────────────┴─────────────┴─────────────┴─────────────┘        │
│                                  │                                       │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │              LOG AGGREGATION (Centralized SIEM)                   │  │
│  │  → All logs: Structured JSON format                               │  │
│  │  → Retention: 90 days hot, 7 years cold storage                  │  │
│  │  → Immutability: Write-once storage (no delete, no modify)        │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │              DETECTION RULES & ANOMALY MODELS                     │  │
│  │                                                                   │  │
│  │  RULE-BASED ALERTS:              ML-BASED ANOMALIES:             │  │
│  │  → 5 failed logins in 2 min      → Unusual access time           │  │
│  │  → Admin action outside hours    → Data exfiltration patterns    │  │
│  │  → API rate limit breach         → Geographic anomaly            │  │
│  │  → Privilege escalation attempt  → Abnormal query volume         │  │
│  │  → Tenant boundary probe         → Bulk export outside norm      │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │              RESPONSE AUTOMATION                                   │  │
│  │  → Auto-block IP on repeated auth failure                        │  │
│  │  → Auto-suspend user on privilege escalation detection           │  │
│  │  → Auto-alert security team (PagerDuty/Slack + Email)            │  │
│  │  → Auto-create incident ticket for investigation                  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
19.7 — Compliance & Certification Roadmap
Standard	Relevance	Target Date	Status
ISO 27001	Information Security Management System — required by enterprise hotel clients	Month 18 post-launch	Gap analysis at V1.0
GDPR	Required for international hotel brand clients (EU data subjects)	V1.0 launch	Privacy by design embedded
Egypt Personal Data Protection Law	Law No. 151/2020 — Egyptian data subjects	V1.0 launch	Legal review required
UAE PDPL	UAE Personal Data Protection Law — Phase 2 expansion	Phase 2	Architecture supports it
Saudi PDPL	Saudi Personal Data Protection Law — Phase 3	Phase 3	Architecture supports it
PCI DSS	If payment card data ever enters the platform	Not applicable V1	Avoid card data entirely
SOC 2 Type II	Required for enterprise SaaS trust	Month 24 post-launch	Begin controls at V1.0
OWASP ASVS Level 2	Application security verification standard	V1.0 launch	Pre-development requirement
SECTION 20 — AI ARCHITECTURE
20.1 — AI Vision & Philosophy
text

╔══════════════════════════════════════════════════════════════════════╗
║                    TRIANGLE BLACK AI PHILOSOPHY                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  AI AT TRIANGLE BLACK IS:                                           ║
║  ─────────────────────────────────────────────────────────────     ║
║  → Infrastructure — not a feature bolted on after the fact          ║
║  → Data-driven — every AI model feeds on real operational data       ║
║  → Domain-specific — general AI tuned for hotel operations           ║
║  → Transparent — every AI recommendation shows its reasoning        ║
║  → Improving — every client interaction makes models smarter        ║
║  → Conservative — AI suggests, humans decide (in V1)                ║
║                                                                      ║
║  AI AT TRIANGLE BLACK IS NOT:                                       ║
║  ─────────────────────────────────────────────────────────────     ║
║  → A chatbot layered on top of the platform                         ║
║  → A marketing claim without operational substance                  ║
║  → A black box that makes unexplainable decisions                   ║
║  → A replacement for operational expertise                          ║
║  → Autonomous without human oversight (in V1–V2)                   ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
20.2 — AI Capability Roadmap
Phase 1 AI (V1.0 — Descriptive & Generative)
text

┌─────────────────────────────────────────────────────────────────────────┐
│  PHASE 1 AI CAPABILITIES                                                 │
│  "Tell me what happened and write me a report about it"                  │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  CAPABILITY 1: AUTOMATED REPORT GENERATION                       │   │
│  │                                                                   │   │
│  │  Input:  Structured operational data (WOs, POs, PM rates)        │   │
│  │  Model:  LLM (GPT-4 / Claude fine-tuned on hospitality ops)      │   │
│  │  Output: Professional narrative weekly/monthly report            │   │
│  │                                                                   │   │
│  │  Example Output:                                                  │   │
│  │  "This week, engineering completed 47 work orders with a         │   │
│  │   93% on-time rate. The HVAC system on Floor 6 generated 3       │   │
│  │   reactive calls — above the 30-day average of 0.8/week.         │   │
│  │   Procurement spend is 12% under monthly budget, driven by       │   │
│  │   delayed delivery from Supplier C (2 orders outstanding)."      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  CAPABILITY 2: WORK ORDER SMART CATEGORIZATION                   │   │
│  │                                                                   │   │
│  │  Input:  Free-text work order description                        │   │
│  │  Model:  Fine-tuned text classification model                    │   │
│  │  Output: Suggested category, priority, asset link, assignee team │   │
│  │                                                                   │   │
│  │  Example: "AC not cooling in room 412" →                        │   │
│  │    Category: HVAC   Priority: HIGH   Team: Mechanical            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  CAPABILITY 3: SUPPLIER HEALTH SCORING                           │   │
│  │                                                                   │   │
│  │  Input:  Delivery rates, quality scores, response times,         │   │
│  │          price variance, compliance status                        │   │
│  │  Model:  Weighted composite scoring algorithm                    │   │
│  │  Output: 0–100 Supplier Health Score + band (Excellent/Good/     │   │
│  │          Watch/At Risk)                                           │   │
│  │                                                                   │   │
│  │  Score Formula:                                                   │   │
│  │    (Delivery Rate × 0.35) +                                      │   │
│  │    (Quality Score × 0.30) +                                      │   │
│  │    (Price Competitiveness × 0.20) +                              │   │
│  │    (Compliance Status × 0.15)                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
Phase 2 AI (V2.0 — Predictive & Diagnostic)
text

┌─────────────────────────────────────────────────────────────────────────┐
│  PHASE 2 AI CAPABILITIES                                                 │
│  "Tell me what will happen before it happens"                            │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  CAPABILITY 4: PREDICTIVE MAINTENANCE                            │   │
│  │                                                                   │   │
│  │  Input:  Asset maintenance history, reactive WO frequency,       │   │
│  │          age, environmental factors, usage patterns              │   │
│  │  Model:  Time-series anomaly detection + failure pattern model   │   │
│  │  Output: "Asset X has 73% probability of failure in next 30      │   │
│  │           days based on reactive call frequency increase"        │   │
│  │                                                                   │   │
│  │  Training Data Required: Minimum 6 months per asset class        │   │
│  │  Minimum Assets: 50+ assets per class for model confidence       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  CAPABILITY 5: PROCUREMENT ANOMALY DETECTION                     │   │
│  │                                                                   │   │
│  │  Input:  Historical PO prices, supplier price trends,            │   │
│  │          market price benchmarks, order frequency                │   │
│  │  Model:  Statistical process control + price anomaly model       │   │
│  │  Output: "Supplier B's unit price for PO #4521 is 34% above      │   │
│  │           their 90-day average. Review before approval."         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  CAPABILITY 6: NATURAL LANGUAGE QUERY (AI ASSISTANT V1)          │   │
│  │                                                                   │   │
│  │  Input:  Natural language question from authorized user          │   │
│  │  Model:  LLM with RAG (Retrieval Augmented Generation)           │   │
│  │          over the hotel's own operational data                   │   │
│  │  Output: Structured data response + narrative explanation        │   │
│  │                                                                   │   │
│  │  Example Queries:                                                 │   │
│  │    "What was our procurement spend on HVAC parts this quarter?"  │   │
│  │    "Which engineer resolved the most work orders last month?"    │   │
│  │    "Show me all overdue preventive maintenance for pool assets"  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
Phase 3 AI (V3.0 — Autonomous & Prescriptive)
text

┌─────────────────────────────────────────────────────────────────────────┐
│  PHASE 3 AI CAPABILITIES                                                 │
│  "Tell me what to do and do it with my permission"                       │
│                                                                          │
│  CAPABILITY 7: CROSS-HOTEL BENCHMARKING INTELLIGENCE                    │
│  Anonymized performance benchmarks across all Triangle Black             │
│  properties — "Your maintenance compliance is in the bottom 20%          │
│  of comparable Sharm El Sheikh resorts this quarter"                     │
│                                                                          │
│  CAPABILITY 8: AUTONOMOUS PROCUREMENT SUGGESTIONS                       │
│  "Based on your consumption pattern, you'll need 40 pool pump           │
│   seals by November. Three approved suppliers have availability.         │
│   Approve to issue RFQ automatically?"                                   │
│                                                                          │
│  CAPABILITY 9: CONVERSATIONAL OPERATIONS ASSISTANT                      │
│  Full conversational AI embedded in platform — the engineer              │
│  asks "What should I check next?" — AI answers based on                 │
│  maintenance schedules, overdue tasks, and asset criticality.           │
│                                                                          │
│  CAPABILITY 10: AI-DRIVEN AUDIT PREPARATION                            │
│  "Your brand audit is in 14 days. Based on current compliance           │
│   status, here are the 12 items most likely to be flagged.              │
│   Approve action plan to address them automatically?"                   │
└─────────────────────────────────────────────────────────────────────────┘
20.3 — AI Technical Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                        AI PLATFORM ARCHITECTURE                          │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     DATA FOUNDATION LAYER                        │   │
│  │                                                                   │   │
│  │  Operational DB    Event Stream      Document Store              │   │
│  │  (PostgreSQL)  →   (Kafka)       →   (S3/Blob)                  │   │
│  │        │                │                  │                     │   │
│  │        └────────────────┴──────────────────┘                    │   │
│  │                         │                                        │   │
│  │                         ▼                                        │   │
│  │              DATA WAREHOUSE / LAKE                               │   │
│  │         (Historical + aggregated operational data)              │   │
│  └──────────────────────────┬──────────────────────────────────────┘   │
│                              │                                           │
│                              ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                   FEATURE ENGINEERING LAYER                       │   │
│  │                                                                   │   │
│  │  Feature Store:                                                   │   │
│  │  → Asset features: failure_rate_30d, maintenance_age_days        │   │
│  │  → Supplier features: delivery_rate_90d, price_variance_pct      │   │
│  │  → Engineer features: wo_completion_rate, avg_resolution_time    │   │
│  │  → Property features: compliance_rate, spend_vs_budget           │   │
│  │                                                                   │   │
│  │  Feature computation: Batch (nightly) + Real-time (streaming)    │   │
│  └──────────────────────────┬──────────────────────────────────────┘   │
│                              │                                           │
│                              ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     MODEL LAYER                                   │   │
│  │                                                                   │   │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────────┐   │   │
│  │  │  PREDICTIVE   │  │  GENERATIVE   │  │   CLASSIFICATION  │   │   │
│  │  │  MODELS       │  │  MODELS       │  │   MODELS          │   │   │
│  │  │               │  │               │  │                   │   │   │
│  │  │ Time-series   │  │ LLM (GPT-4o / │  │ WO Categorizer   │   │   │
│  │  │ failure model │  │ Claude via    │  │ Priority Scorer   │   │   │
│  │  │ Anomaly det.  │  │ API +         │  │ Supplier Ranker   │   │   │
│  │  │ Price model   │  │ fine-tuning)  │  │                   │   │   │
│  │  └───────────────┘  └───────────────┘  └───────────────────┘   │   │
│  └──────────────────────────┬──────────────────────────────────────┘   │
│                              │                                           │
│                              ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                  MODEL SERVING LAYER                              │   │
│  │                                                                   │   │
│  │  Inference API: REST endpoints per model capability              │   │
│  │  Latency SLA:   Report generation < 30s | Classification < 200ms │   │
│  │  Versioning:    Models versioned and A/B testable                 │   │
│  │  Fallback:      If model unavailable, return rule-based result   │   │
│  │  Explainability: Every prediction includes confidence + factors  │   │
│  └──────────────────────────┬──────────────────────────────────────┘   │
│                              │                                           │
│                              ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                  MLOps / MODEL GOVERNANCE                         │   │
│  │                                                                   │   │
│  │  Experiment Tracking:  MLflow / Weights & Biases                 │   │
│  │  Model Registry:       Version control for all deployed models   │   │
│  │  Performance Monitor:  Drift detection, accuracy decay alerts    │   │
│  │  Retraining Triggers:  Automatic when accuracy drops below KPI   │   │
│  │  Data Privacy:         PII stripped from all training datasets   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
20.4 — RAG Architecture for AI Assistant
text

┌─────────────────────────────────────────────────────────────────────────┐
│              RAG ARCHITECTURE (Retrieval Augmented Generation)           │
│                                                                          │
│  USER QUERY: "Which assets have had the most failures this year?"        │
│       │                                                                  │
│       ▼                                                                  │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  QUERY PROCESSING                                                 │  │
│  │  → Classify query intent (data query vs. action request)         │  │
│  │  → Extract time range, entity types, metric type                 │  │
│  │  → Inject tenant_id and property_id as mandatory filters         │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  RETRIEVAL                                                        │  │
│  │  Path A: Structured Query → Direct DB query (SQL generation)     │  │
│  │  Path B: Semantic Search → Vector DB lookup (unstructured docs)  │  │
│  │  Path C: Hybrid → Both paths, merged result set                  │  │
│  │                                                                   │  │
│  │  TENANT ISOLATION IN RETRIEVAL:                                  │  │
│  │  Every vector store query and SQL query MUST include             │  │
│  │  WHERE tenant_id = '{current_tenant}' — enforced at model level  │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  GENERATION                                                       │  │
│  │  → Retrieved data + query + role context injected into prompt    │  │
│  │  → LLM generates natural language response                       │  │
│  │  → Response includes: answer + data source references            │  │
│  │  → Confidence level appended to response                         │  │
│  │  → "AI Generated — Based on data from [date range]" watermark   │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  GUARDRAILS:                                                            │
│  → Model cannot access data outside the requesting user's RBAC scope   │
│  → Model cannot suggest actions that violate business rules             │
│  → Model responses are logged for audit and quality review              │
│  → Hallucination mitigation: factual claims grounded in retrieved data  │
└─────────────────────────────────────────────────────────────────────────┘
20.5 — AI Data Governance
Concern	Policy	Enforcement
Training data PII	Strip all personally identifiable fields before model training	Data pipeline pre-processing mandatory
Cross-tenant data in models	Per-tenant models in V1–V2; global anonymized models only in V3	Architecture enforced
Model bias	Audit supplier scoring model quarterly for demographic/geographic bias	MLOps monitoring pipeline
AI decision auditability	Every AI recommendation logged with inputs, outputs, confidence, model version	Immutable AI audit log
Client data for model training	Explicit client consent required before data is used beyond their operational purpose	Legal contract clause
AI output labeling	Every AI-generated output must be labeled as such in the UI	UI design requirement
SECTION 21 — INFRASTRUCTURE ARCHITECTURE
21.1 — Infrastructure Philosophy
text

CLOUD-NATIVE FIRST: Every infrastructure component is designed
for cloud-native operation — elastic, managed, and infrastructure-as-code.

NO VENDOR LOCK-IN: Architectural choices minimize deep dependency
on any single cloud provider's proprietary services. Core workloads
must be portable within 6 months.

INFRASTRUCTURE AS CODE: Zero manual cloud console changes in production.
Every infrastructure state is defined in version-controlled IaC.

COST-CONSCIOUS DESIGN: Architecture scales to zero when idle and
scales up automatically under load — no idle capacity billing.
21.2 — Cloud Infrastructure Architecture
Primary Infrastructure — AWS (Primary Region)
text

┌─────────────────────────────────────────────────────────────────────────┐
│                    AWS CLOUD ARCHITECTURE                                 │
│                    Primary Region: Middle East (UAE — me-central-1)      │
│                    Secondary Region: Europe (Frankfurt — eu-central-1)   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    EDGE LAYER                                      │  │
│  │  CloudFront CDN     │  WAF v2      │  Route 53 (DNS + Health)    │  │
│  │  Shield Advanced    │  ACM (TLS)   │  Global Accelerator         │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                  VPC — Production (me-central-1)                   │  │
│  │                                                                   │  │
│  │  ┌─────────────────────────────────────────────────────────┐    │  │
│  │  │  PUBLIC SUBNETS (AZ-1a, AZ-1b, AZ-1c)                   │    │  │
│  │  │  Application Load Balancer (ALB)                         │    │  │
│  │  │  NAT Gateways                                            │    │  │
│  │  └─────────────────────────┬───────────────────────────────┘    │  │
│  │                             ▼                                     │  │
│  │  ┌─────────────────────────────────────────────────────────┐    │  │
│  │  │  PRIVATE SUBNETS — APPLICATION TIER                      │    │  │
│  │  │  EKS (Kubernetes) — Application Services Cluster        │    │  │
│  │  │  → API Gateway Service                                   │    │  │
│  │  │  → Work Order Service                                    │    │  │
│  │  │  → Procurement Service                                   │    │  │
│  │  │  → Supplier Service                                      │    │  │
│  │  │  → Maintenance Service                                   │    │  │
│  │  │  → Project Service                                       │    │  │
│  │  │  → Notification Service                                  │    │  │
│  │  │  → AI Inference Service                                  │    │  │
│  │  │  → Report Generation Service                             │    │  │
│  │  └─────────────────────────┬───────────────────────────────┘    │  │
│  │                             ▼                                     │  │
│  │  ┌─────────────────────────────────────────────────────────┐    │  │
│  │  │  PRIVATE SUBNETS — DATA TIER                             │    │  │
│  │  │  RDS Aurora PostgreSQL (Multi-AZ)  — Primary DB         │    │  │
│  │  │  ElastiCache Redis (Cluster Mode)  — Cache + Sessions   │    │  │
│  │  │  MSK (Kafka)                       — Event Streaming    │    │  │
│  │  │  S3 (Documents, Backups, Reports)  — Object Storage     │    │  │
│  │  │  OpenSearch                        — Search + SIEM logs │    │  │
│  │  └─────────────────────────────────────────────────────────┘    │  │
│  │                                                                   │  │
│  │  ┌─────────────────────────────────────────────────────────┐    │  │
│  │  │  PRIVATE SUBNETS — AI/ML TIER                            │    │  │
│  │  │  SageMaker (Model Training + Serving)                   │    │  │
│  │  │  S3 (Feature Store + Training Data)                     │    │  │
│  │  │  Pinecone / OpenSearch (Vector Store)                   │    │  │
│  │  └─────────────────────────────────────────────────────────┘    │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
Why UAE (me-central-1) as Primary Region
Reason	Detail
Data Sovereignty	UAE, Saudi, Egyptian hotel clients may require data residency in the region
Latency	<20ms latency to Egypt, UAE, Saudi Arabia target markets
Compliance	Middle East data protection laws increasingly require regional data storage
Expansion Alignment	Phase 2 target market is UAE and Saudi — infrastructure already local
AWS Availability	AWS me-central-1 (UAE) provides full production-grade services
21.3 — Kubernetes Cluster Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                    EKS CLUSTER DESIGN                                    │
│                                                                          │
│  CLUSTER TOPOLOGY:                                                       │
│  ─────────────────────────────────────────────────────────────────     │
│  Control Plane:   Managed by AWS EKS (Multi-AZ)                         │
│  Node Groups:                                                            │
│                                                                          │
│  ┌────────────────┬────────────────┬────────────────┬────────────────┐ │
│  │  API NODE GRP  │  WORKER NODE   │  AI NODE GRP   │  SYSTEM NODE   │ │
│  │                │  GROUP         │                │  GROUP         │ │
│  │  2–8 nodes     │  3–20 nodes    │  1–4 nodes     │  3 nodes       │ │
│  │  (CPU opt.)    │  (General)     │  (GPU/High     │  (Fixed —      │ │
│  │  Auto-scales   │  Auto-scales   │   Memory)      │  Monitoring,   │ │
│  │                │                │  On-demand     │  Ingress,      │ │
│  │  t3.xlarge     │  t3.large      │  g4dn.xlarge   │  etc.)         │ │
│  └────────────────┴────────────────┴────────────────┴────────────────┘ │
│                                                                          │
│  NAMESPACE DESIGN:                                                       │
│  ─────────────────────────────────────────────────────────────────     │
│  production/    → All production services                               │
│  staging/       → Pre-production validation                             │
│  monitoring/    → Prometheus, Grafana, alert manager                    │
│  security/      → Vault, cert-manager, external-secrets                 │
│  ai/            → AI inference services (isolated resource pool)        │
│                                                                          │
│  SERVICE MESH:                                                           │
│  Istio — mTLS between all services, traffic management, observability   │
│                                                                          │
│  INGRESS:                                                               │
│  NGINX Ingress Controller + AWS ALB for external traffic                │
└─────────────────────────────────────────────────────────────────────────┘
21.4 — Database Infrastructure Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                   DATABASE INFRASTRUCTURE DESIGN                         │
│                                                                          │
│  PRIMARY DATABASE: Amazon Aurora PostgreSQL                              │
│  ─────────────────────────────────────────────────────────────────     │
│  Configuration:                                                          │
│    Writer Instance:   db.r6g.2xlarge (8 vCPU, 64GB RAM)                │
│    Reader Instances:  2x db.r6g.xlarge (read replicas, different AZs)  │
│    Multi-AZ:          Enabled — automatic failover < 30 seconds         │
│    Storage:           Aurora auto-scaling (starts 100GB, auto-expands)  │
│    Encryption:        AES-256, KMS-managed keys                         │
│    Backup:            Continuous + daily snapshots, 35-day retention    │
│                                                                          │
│  MULTI-TENANT STRATEGY:                                                 │
│  Schema-per-tenant approach for V1–V2:                                  │
│    shared_schema.tenants         — Tenant registry                      │
│    tenant_[id].work_orders       — Per-tenant operational data          │
│    tenant_[id].procurements      — Per-tenant procurement data          │
│    [etc. per domain]                                                     │
│                                                                          │
│  MIGRATION PATH (V3+):                                                  │
│  Large tenants (hotel groups) migrate to dedicated clusters             │
│  Small tenants remain on shared cluster with RLS                        │
│                                                                          │
│  CACHING LAYER: Amazon ElastiCache Redis                                │
│  ─────────────────────────────────────────────────────────────────     │
│  Use Cases:                                                              │
│    → Session storage (user sessions, JWT revocation list)               │
│    → Dashboard cache (executive dashboard data, 5-min TTL)             │
│    → Feature flags cache                                                 │
│    → Rate limiting counters                                              │
│    → Frequently accessed reference data (supplier lists, asset catalog) │
│                                                                          │
│  Configuration: Redis Cluster Mode, 3 shards, Multi-AZ replication     │
│                                                                          │
│  SEARCH: Amazon OpenSearch                                              │
│  ─────────────────────────────────────────────────────────────────     │
│  Use Cases:                                                              │
│    → Full-text search (work orders, supplier notes, documents)          │
│    → Log aggregation and SIEM queries                                   │
│    → Analytics queries (avoid OLTP DB for reporting load)               │
│    → Vector search for AI RAG (via k-NN plugin)                        │
└─────────────────────────────────────────────────────────────────────────┘
21.5 — Mobile Infrastructure Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                   MOBILE BACKEND INFRASTRUCTURE                          │
│                                                                          │
│  PUSH NOTIFICATION INFRASTRUCTURE:                                      │
│  ─────────────────────────────────────────────────────────────────     │
│  AWS SNS → FCM (Android) / APNs (iOS)                                   │
│  Delivery guarantee: At-least-once delivery                             │
│  Fallback: SMS via Twilio (critical alerts only)                        │
│                                                                          │
│  OFFLINE SYNC INFRASTRUCTURE:                                           │
│  ─────────────────────────────────────────────────────────────────     │
│  Pattern: CRDT-based conflict resolution (CouchDB / PouchDB model)     │
│  Mobile stores: SQLite (local) with delta sync protocol                 │
│  Sync API: GraphQL subscriptions for real-time + REST for sync batch   │
│  Conflict Strategy: Last-write-wins with manual conflict flag (audit)  │
│                                                                          │
│  DOCUMENT UPLOAD:                                                       │
│  ─────────────────────────────────────────────────────────────────     │
│  Pre-signed S3 URLs (mobile uploads directly to S3 — bypasses API)     │
│  Image compression: Client-side before upload (max 2MB per image)      │
│  Max upload size: 25MB per file                                         │
│  CDN delivery: CloudFront for document/image serving                   │
│                                                                          │
│  MOBILE API OPTIMIZATION:                                               │
│  ─────────────────────────────────────────────────────────────────     │
│  GraphQL for flexible querying (mobile only queries what it needs)     │
│  Response compression: GZIP for all mobile API responses               │
│  Connection pooling: PgBouncer for DB connection management            │
└─────────────────────────────────────────────────────────────────────────┘
SECTION 22 — DEPLOYMENT ARCHITECTURE
22.1 — Deployment Philosophy
text

IMMUTABLE INFRASTRUCTURE: Servers are never modified in production.
  New version → New container image → Rolling deployment.
  No SSH access to production containers.

GITOPS: All deployments triggered by Git commits.
  Production deployments require PR review + automated test pass.
  No manual kubectl commands in production.

CONTINUOUS DELIVERY: Every commit to main is deployable.
  Automated tests gate every merge.
  Production deployment is a single button press — or automatic.

BLUE-GREEN FOR ZERO DOWNTIME: Critical updates use blue-green
  deployment — full production mirror runs parallel before traffic cutover.
22.2 — CI/CD Pipeline Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                      CI/CD PIPELINE DESIGN                               │
│                                                                          │
│  DEVELOPER PUSHES CODE                                                   │
│       │                                                                  │
│       ▼                                                                  │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  STAGE 1: CONTINUOUS INTEGRATION (GitHub Actions)                 │  │
│  │                                                                   │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │  │
│  │  │   Linting   │  │   Unit      │  │   Security Scanning     │ │  │
│  │  │   + Format  │  │   Tests     │  │   SAST (Snyk/Semgrep)   │ │  │
│  │  │   Check     │  │   (>80%     │  │   SCA (Dependency scan) │ │  │
│  │  │             │  │   coverage) │  │   Secret detection      │ │  │
│  │  └─────────────┘  └─────────────┘  └─────────────────────────┘ │  │
│  │                                                                   │  │
│  │  ┌─────────────┐  ┌─────────────┐                               │  │
│  │  │Integration  │  │   Build     │                               │  │
│  │  │   Tests     │  │  Docker     │                               │  │
│  │  │             │  │   Image     │                               │  │
│  │  └─────────────┘  └─────────────┘                               │  │
│  │                                                                   │  │
│  │  GATE: ALL STAGES MUST PASS — ANY FAILURE BLOCKS MERGE          │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  STAGE 2: IMAGE PUBLISHING                                        │  │
│  │  → Sign container image (cosign)                                  │  │
│  │  → Push to Amazon ECR (private registry)                         │  │
│  │  → Image vulnerability scan (ECR + Trivy)                        │  │
│  │  → Tag: {service}-{git-sha}-{timestamp}                          │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  STAGE 3: STAGING DEPLOYMENT (ArgoCD — GitOps)                   │  │
│  │  → Deploy to staging namespace                                    │  │
│  │  → Run E2E test suite (Playwright)                                │  │
│  │  → Run performance regression tests                               │  │
│  │  → Run security integration tests                                 │  │
│  │  → Smoke test critical user journeys                              │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                  ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  STAGE 4: PRODUCTION DEPLOYMENT                                   │  │
│  │                                                                   │  │
│  │  METHOD A: Rolling Update (standard releases)                    │  │
│  │  → Replace pods gradually — no downtime                          │  │
│  │  → Rollback trigger: error rate > 1% within 5 min               │  │
│  │                                                                   │  │
│  │  METHOD B: Blue-Green (major releases)                           │  │
│  │  → Full parallel environment deployed                            │  │
│  │  → Traffic gradually shifted (10% → 25% → 50% → 100%)           │  │
│  │  → Full rollback in < 2 minutes (flip DNS/ALB weights)           │  │
│  │                                                                   │  │
│  │  METHOD C: Feature Flags (high-risk features)                    │  │
│  │  → Code deployed to all — enabled for 1% of users first          │  │
│  │  → Gradual rollout based on metrics                              │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
22.3 — Environment Architecture
text

┌────────────────────────────────────────────────────────────────────────┐
│                     ENVIRONMENT STRATEGY                                │
├──────────────────┬─────────────────────────────────────────────────────┤
│ ENVIRONMENT      │ PURPOSE & SPECIFICATIONS                            │
├──────────────────┼─────────────────────────────────────────────────────┤
│ LOCAL DEV        │ Developer machines. Docker Compose.                 │
│                  │ Mock services. No real cloud dependencies.          │
├──────────────────┼─────────────────────────────────────────────────────┤
│ DEVELOPMENT      │ Shared cloud environment. Auto-deploys from         │
│                  │ feature branches. Ephemeral — resets daily.         │
│                  │ Synthetic data only. Minimal infrastructure size.   │
├──────────────────┼─────────────────────────────────────────────────────┤
│ STAGING          │ Production mirror. Same infra sizing.               │
│                  │ Anonymized production data copy.                    │
│                  │ Full E2E + performance test suite runs here.        │
│                  │ Client UAT acceptance happens here.                 │
├──────────────────┼─────────────────────────────────────────────────────┤
│ PRODUCTION       │ Live client traffic. Full scale.                    │
│                  │ Multi-AZ. Auto-scaling. Fully monitored.            │
│                  │ Change approval required for deployments.           │
├──────────────────┼─────────────────────────────────────────────────────┤
│ DR (Standby)     │ Secondary region (eu-central-1).                    │
│                  │ Warm standby — can receive traffic in < 4 hours.    │
│                  │ DB replica in real-time sync.                       │
└──────────────────┴─────────────────────────────────────────────────────┘
22.4 — Infrastructure as Code Architecture
text

TOOL SELECTION:
─────────────────────────────────────────────────────────────────────────
Terraform:     All cloud infrastructure (VPC, EKS, RDS, S3, etc.)
Helm Charts:   All Kubernetes application deployments
ArgoCD:        GitOps deployment orchestration
AWS CDK:       Complex AWS-native constructs where Terraform is verbose
Vault:         Secrets management — no secrets in code or env vars

REPOSITORY STRUCTURE:
─────────────────────────────────────────────────────────────────────────
infrastructure/
  ├── terraform/
  │   ├── modules/          (reusable infra modules)
  │   ├── environments/
  │   │   ├── production/   (production state)
  │   │   ├── staging/      (staging state)
  │   │   └── development/  (dev state)
  │   └── shared/           (shared resources: DNS, certificates)
  ├── kubernetes/
  │   ├── base/             (base Kubernetes manifests)
  │   └── overlays/         (env-specific patches via Kustomize)
  └── helm/
      └── triangle-black/   (Helm chart for all TB services)

POLICY AS CODE:
─────────────────────────────────────────────────────────────────────────
OPA (Open Policy Agent):   Enforces infrastructure security policies
AWS Config Rules:          Compliance checks on all AWS resources
Checkov:                   IaC security scanning in CI pipeline
SECTION 23 — DISASTER RECOVERY & BUSINESS CONTINUITY
23.1 — Recovery Objectives
text

┌─────────────────────────────────────────────────────────────────────────┐
│                    RECOVERY OBJECTIVES MATRIX                            │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  TIER 1 — CRITICAL SYSTEMS (Field Operations)                    │   │
│  │                                                                   │   │
│  │  Systems:     Mobile App API, Work Order Service,                │   │
│  │               Notification Service, Authentication               │   │
│  │  RTO:         < 15 minutes                                       │   │
│  │  RPO:         < 5 minutes data loss                              │   │
│  │  Rationale:   Field engineers cannot operate without these       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  TIER 2 — IMPORTANT SYSTEMS (Management Operations)              │   │
│  │                                                                   │   │
│  │  Systems:     Procurement Service, Dashboard, Client Portal,     │   │
│  │               Preventive Maintenance                             │   │
│  │  RTO:         < 1 hour                                           │   │
│  │  RPO:         < 15 minutes data loss                             │   │
│  │  Rationale:   Operational management cannot function beyond 1hr  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  TIER 3 — STANDARD SYSTEMS (Intelligence & Reporting)            │   │
│  │                                                                   │   │
│  │  Systems:     AI Report Generation, Analytics,                   │   │
│  │               Project Management, Supplier Portal                │   │
│  │  RTO:         < 4 hours                                          │   │
│  │  RPO:         < 1 hour data loss                                 │   │
│  │  Rationale:   Reports can wait hours; core ops cannot            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
23.2 — Multi-Region DR Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                    MULTI-REGION DISASTER RECOVERY                         │
│                                                                          │
│  PRIMARY REGION                    DR REGION                            │
│  UAE (me-central-1)                Frankfurt (eu-central-1)             │
│  ─────────────────                 ──────────────────────               │
│                                                                          │
│  ┌──────────────────┐   Sync    ┌──────────────────┐                   │
│  │  Aurora Writer   │ ─────────▶│  Aurora Replica  │                   │
│  │  (Primary)       │  < 1 sec  │  (Read-only      │                   │
│  │                  │  lag      │   standby)        │                   │
│  └──────────────────┘           └──────────────────┘                   │
│                                                                          │
│  ┌──────────────────┐   Sync    ┌──────────────────┐                   │
│  │  Redis Primary   │ ─────────▶│  Redis Replica   │                   │
│  │  Cluster         │           │  (Warm standby)  │                   │
│  └──────────────────┘           └──────────────────┘                   │
│                                                                          │
│  ┌──────────────────┐  Async    ┌──────────────────┐                   │
│  │  S3 Documents    │ ─────────▶│  S3 Cross-region │                   │
│  │  Primary         │  Repl.    │  Replication     │                   │
│  └──────────────────┘           └──────────────────┘                   │
│                                                                          │
│  ┌──────────────────┐  Async    ┌──────────────────┐                   │
│  │  Kafka Primary   │ ─────────▶│  Kafka MirrorMaker│                  │
│  │  (Event Stream)  │           │  (Event Mirror)  │                   │
│  └──────────────────┘           └──────────────────┘                   │
│                                                                          │
│  ┌──────────────────┐  GitOps   ┌──────────────────┐                   │
│  │  EKS Cluster     │ ─────────▶│  EKS Cluster     │                   │
│  │  (Active)        │  (Same    │  (Warm Standby   │                   │
│  │                  │   IaC)    │   — scaled down) │                   │
│  └──────────────────┘           └──────────────────┘                   │
│                                                                          │
│  FAILOVER TRIGGER:                                                       │
│  ─────────────────────────────────────────────────────────────────     │
│  Automatic: Route 53 health check fails 3 consecutive probes            │
│  Manual:    Operations team initiates via runbook command               │
│                                                                          │
│  FAILOVER SEQUENCE (Tier 1 — 15 min target):                           │
│  T+0:  Health check failure detected                                    │
│  T+2:  DR EKS cluster scaled up to production size                     │
│  T+5:  Aurora replica promoted to writer (< 30 sec process)            │
│  T+8:  Redis warm standby promoted                                      │
│  T+10: Route 53 DNS cutover to DR region                               │
│  T+15: Tier 1 services fully operational in DR region                  │
└─────────────────────────────────────────────────────────────────────────┘
23.3 — Backup Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                        BACKUP STRATEGY                                   │
├─────────────────┬───────────────┬───────────────┬────────────────────── │
│ DATA TYPE       │ FREQUENCY     │ RETENTION     │ STORAGE               │
├─────────────────┼───────────────┼───────────────┼────────────────────── │
│ Database        │ Continuous    │ 35 days       │ Aurora automated      │
│ (Operational)   │ (point-in-    │               │ S3 cross-region       │
│                 │ time)         │               │                       │
├─────────────────┼───────────────┼───────────────┼────────────────────── │
│ Database        │ Daily full    │ 7 years       │ S3 Glacier (cold)     │
│ (Compliance)    │ snapshot      │ (legal hold)  │ Encrypted AES-256     │
├─────────────────┼───────────────┼───────────────┼────────────────────── │
│ Documents       │ Real-time     │ Contract term │ S3 + Cross-region     │
│ (S3 Objects)    │ sync          │ + 7 years     │ replication           │
├─────────────────┼───────────────┼───────────────┼────────────────────── │
│ Application     │ Every 4 hrs  │ 90 days       │ S3 Standard           │
│ State/Config    │               │               │                       │
├─────────────────┼───────────────┼───────────────┼────────────────────── │
│ Audit Logs      │ Streaming     │ 7 years       │ S3 Glacier +          │
│ (WORM)          │               │               │ Write-Once lock       │
├─────────────────┼───────────────┼───────────────┼────────────────────── │
│ AI Model        │ After every   │ 5 versions    │ S3 + Model Registry   │
│ Artifacts       │ training run  │               │                       │
└─────────────────┴───────────────┴───────────────┴────────────────────── │

BACKUP TESTING SCHEDULE:
─────────────────────────────────────────────────────────────────────────
Monthly:    Automated restoration test of DB backup to isolated environment
Quarterly:  Full DR failover test (with engineering team)
Annually:   Complete disaster simulation with client communication protocol
23.4 — Business Continuity Plan
text

INCIDENT SEVERITY LEVELS:
─────────────────────────────────────────────────────────────────────────
SEV-1: Complete platform unavailability
  → Response: < 5 min | Full team mobilized | Client notification T+15 min
  → War room: Slack #incident-p1 channel + Bridge call
  → Client SLA: Status page updated every 15 minutes

SEV-2: Partial platform degradation (critical modules affected)
  → Response: < 15 min | On-call engineer + team lead
  → Client SLA: Status page updated every 30 minutes

SEV-3: Non-critical feature unavailability
  → Response: < 1 hour | On-call engineer
  → Client SLA: Status page updated every hour

SEV-4: Performance degradation (not outage)
  → Response: < 4 hours | Standard engineering process
  → Client SLA: Next business day update

CLIENT COMMUNICATION PROTOCOL:
─────────────────────────────────────────────────────────────────────────
Channel 1: Status page (public — auto-updated by monitoring)
Channel 2: Email to designated client contacts (SEV-1 and SEV-2)
Channel 3: In-platform notification (when platform partially available)
Channel 4: Account manager direct call (SEV-1 only, key clients)

POST-INCIDENT:
─────────────────────────────────────────────────────────────────────────
Blameless post-mortem: Within 48 hours of resolution
5 Whys analysis: Root cause documented
Preventive actions: Tracked in engineering backlog with P0 priority
Client report: Sent within 5 business days for SEV-1 and SEV-2
SECTION 24 — SCALABILITY ARCHITECTURE
24.1 — Scalability Dimensions
text

┌─────────────────────────────────────────────────────────────────────────┐
│                    SCALABILITY DIMENSIONS                                 │
│                                                                          │
│  DIMENSION 1: TENANT SCALE                                              │
│  ─────────────────────────────────────────────────────────────────     │
│  V1.0:  5 hotel properties (single cluster, shared schema)              │
│  V2.0:  50 properties (scaling within shared cluster + read replicas)  │
│  V3.0:  500 properties (sharded by geography, dedicated large tenants)  │
│  V5.0:  5,000 properties (full platform product — multi-region)         │
│                                                                          │
│  DIMENSION 2: DATA SCALE                                                │
│  ─────────────────────────────────────────────────────────────────     │
│  V1.0:  ~50GB operational data / year across all clients                │
│  V2.0:  ~500GB (10x growth from client expansion)                      │
│  V3.0:  ~5TB (AI training data, documents, logs included)               │
│  V5.0:  ~50TB+ (full ecosystem, IoT data ingestion added)              │
│                                                                          │
│  DIMENSION 3: USER SCALE                                                │
│  ─────────────────────────────────────────────────────────────────     │
│  V1.0:  500 concurrent users                                            │
│  V2.0:  5,000 concurrent users                                          │
│  V3.0:  50,000 concurrent users                                         │
│  V5.0:  500,000+ (platform licensing, global scale)                    │
│                                                                          │
│  DIMENSION 4: EVENT THROUGHPUT                                          │
│  ─────────────────────────────────────────────────────────────────     │
│  V1.0:  1,000 events/hour                                               │
│  V2.0:  100,000 events/hour                                             │
│  V3.0:  1,000,000 events/hour (IoT sensors + global scale)             │
└─────────────────────────────────────────────────────────────────────────┘
24.2 — Application Scalability Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                  APPLICATION SCALING STRATEGY                            │
│                                                                          │
│  HORIZONTAL POD AUTOSCALER (HPA):                                       │
│  ─────────────────────────────────────────────────────────────────     │
│  All stateless services scale horizontally on CPU + RPS metrics         │
│                                                                          │
│  Service              │  Min Pods  │  Max Pods  │  Scale Trigger        │
│  ─────────────────────┼────────────┼────────────┼───────────────────    │
│  API Gateway          │     2      │     20     │  CPU > 70% OR         │
│                       │            │            │  RPS > 500/pod        │
│  Work Order Service   │     2      │     15     │  CPU > 70%            │
│  Procurement Service  │     2      │     10     │  CPU > 70%            │
│  Notification Service │     3      │     20     │  Queue depth > 1000   │
│  AI Inference Service │     1      │      5     │  CPU > 80%            │
│  Report Service       │     1      │      5     │  Queue depth > 10     │
│                                                                          │
│  CLUSTER AUTOSCALER:                                                    │
│  ─────────────────────────────────────────────────────────────────     │
│  AWS Karpenter — provisions new EC2 nodes in < 2 minutes when          │
│  pods cannot be scheduled due to resource constraints                   │
│                                                                          │
│  VERTICAL POD AUTOSCALER (VPA):                                        │
│  ─────────────────────────────────────────────────────────────────     │
│  AI/ML workloads use VPA — need more memory, not more instances         │
│  Recommendation mode only (no disruptive auto-resize in production)    │
└─────────────────────────────────────────────────────────────────────────┘
24.3 — Database Scalability Strategy
text

┌─────────────────────────────────────────────────────────────────────────┐
│                  DATABASE SCALING ROADMAP                                │
│                                                                          │
│  PHASE 1 (V1.0 — 5 properties):                                         │
│  ─────────────────────────────────────────────────────────────────     │
│  Single Aurora cluster (writer + 2 readers)                             │
│  All tenants on shared schema with RLS                                  │
│  Redis for caching (reduces DB load 60–80%)                            │
│                                                                          │
│  PHASE 2 (V2.0 — 50 properties):                                        │
│  ─────────────────────────────────────────────────────────────────     │
│  Aurora cluster scaling (writer + 4 readers)                            │
│  Read-heavy reports routed to reader instances exclusively              │
│  Reporting queries moved to OpenSearch (pre-aggregated)                 │
│  CQRS pattern introduced: separate read/write models                   │
│                                                                          │
│  PHASE 3 (V3.0 — 500 properties):                                       │
│  ─────────────────────────────────────────────────────────────────     │
│  Sharding strategy: Tenants sharded by geographic region                │
│  SHARD 1: Egypt tenants                                                 │
│  SHARD 2: UAE + Gulf tenants                                            │
│  SHARD 3: Saudi + Levant tenants                                        │
│  Cross-shard queries handled by aggregation service layer              │
│  Large tenants (hotel groups 20+ properties) → dedicated cluster        │
│                                                                          │
│  PHASE 4 (V5.0 — 5,000 properties):                                     │
│  ─────────────────────────────────────────────────────────────────     │
│  Full multi-region active-active architecture                           │
│  CockroachDB or Aurora Global considered for true global distribution  │
│  Event sourcing as primary data model for operational data              │
└─────────────────────────────────────────────────────────────────────────┘
24.4 — Event-Driven Scalability Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                  KAFKA EVENT STREAMING ARCHITECTURE                       │
│                                                                          │
│  TOPIC DESIGN:                                                           │
│  ─────────────────────────────────────────────────────────────────     │
│  tb.work-orders.events        (WO lifecycle events)                     │
│  tb.procurement.events        (PO lifecycle events)                     │
│  tb.maintenance.events        (PM schedule events)                      │
│  tb.supplier.events           (Supplier status events)                  │
│  tb.notifications.commands    (Notification dispatch commands)          │
│  tb.ai.inference.requests     (AI inference job queue)                  │
│  tb.audit.events              (All audit log events — immutable)        │
│                                                                          │
│  PARTITIONING STRATEGY:                                                 │
│  ─────────────────────────────────────────────────────────────────     │
│  Key: tenant_id — ensures all events for one tenant land on same shard  │
│  This provides ordering guarantees per tenant without global ordering   │
│                                                                          │
│  CONSUMER GROUPS:                                                       │
│  ─────────────────────────────────────────────────────────────────     │
│  notification-consumer:    Reads all event topics → sends notifications │
│  audit-consumer:           Reads all topics → writes to audit store    │
│  ai-consumer:              Reads events → triggers AI processing        │
│  analytics-consumer:       Reads events → updates data warehouse        │
│                                                                          │
│  SCALING KAFKA:                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│  V1.0: 3 broker MSK cluster (3 partitions per topic)                   │
│  V2.0: 6 broker cluster (12 partitions per topic)                      │
│  V3.0: 9+ broker cluster (auto-scaling Kafka via Confluent Cloud)      │
└─────────────────────────────────────────────────────────────────────────┘
24.5 — Caching Architecture
text

┌─────────────────────────────────────────────────────────────────────────┐
│                     CACHING STRATEGY LAYERS                              │
│                                                                          │
│  LAYER 1: CDN CACHE (CloudFront)                                        │
│  ─────────────────────────────────────────────────────────────────     │
│  Cached:  Static assets (JS, CSS, images), API responses (public)      │
│  TTL:     Static: 1 year (versioned URLs) | API: 0–5 minutes           │
│  Benefit: 95%+ static asset requests never reach origin                │
│                                                                          │
│  LAYER 2: APPLICATION CACHE (Redis)                                     │
│  ─────────────────────────────────────────────────────────────────     │
│  Cache Key Strategy: {tenant_id}:{entity}:{id}:{version_hash}          │
│                                                                          │
│  Cached Object         │  TTL      │  Invalidation Strategy            │
│  ──────────────────────┼───────────┼───────────────────────────────    │
│  Dashboard data        │  5 min    │  Event-based (on data change)     │
│  Supplier directory    │  30 min   │  On supplier update event         │
│  User sessions         │  15 min   │  On logout / timeout              │
│  Feature flags         │  1 min    │  On flag update event             │
│  Asset catalog         │  60 min   │  On asset update event            │
│  Report data           │  5 min    │  On underlying data change        │
│                                                                          │
│  LAYER 3: DATABASE QUERY CACHE                                          │
│  ─────────────────────────────────────────────────────────────────     │
│  PostgreSQL query plan cache for frequently executed queries            │
│  Materialized views for expensive aggregation queries                   │
│  Pre-computed stats updated by background jobs every 15 minutes        │
└─────────────────────────────────────────────────────────────────────────┘
SECTION 25 — C4 MODEL DIAGRAMS
The C4 model documents the architecture at four levels of zoom: System Context → Container → Component → Code. Code-level diagrams are deferred to the development team per module.

25.1 — Level 1: System Context Diagram
text

╔══════════════════════════════════════════════════════════════════════════════╗
║                          SYSTEM CONTEXT DIAGRAM                              ║
║                    Triangle Black Digital Ecosystem                           ║
╚══════════════════════════════════════════════════════════════════════════════╝

                        ┌─────────────────┐
                        │   HOTEL OWNER   │
                        │   / INVESTOR    │
                        │  (Ibrahim)      │
                        └────────┬────────┘
                                 │ Views portfolio
                                 │ intelligence via
                                 │ Owner Portal
                                 ▼
  ┌──────────────┐      ┌────────────────────────────────┐      ┌──────────────┐
  │   GENERAL    │      │                                │      │  TRIANGLE    │
  │   MANAGER    │─────▶│   TRIANGLE BLACK DIGITAL       │◀─────│  BLACK OPS   │
  │   (Khalid)   │      │       ECOSYSTEM                │      │  MANAGER     │
  └──────────────┘      │                                │      │  (Samira)    │
                        │  The platform that connects    │      └──────────────┘
  ┌──────────────┐      │  all hotel operational         │
  │  DIRECTOR OF │      │  stakeholders through          │      ┌──────────────┐
  │  ENGINEERING │─────▶│  unified workflows, AI         │◀─────│ PROCUREMENT  │
  │  (Amira)     │      │  intelligence, and real-time   │      │   MANAGER    │
  └──────────────┘      │  visibility                    │      │   (Nadia)    │
                        │                                │      └──────────────┘
  ┌──────────────┐      └──────────────┬─────────────────┘
  │   FIELD      │                     │
  │   ENGINEER   │─────────────────────┘
  │   (Hassan)   │        ▲         ▲          ▲           ▲
  └──────────────┘        │         │          │           │
                          │         │          │           │
             ┌────────────┘  ┌──────┘   ┌─────┘   ┌───────┘
             │               │          │         │
    ┌────────────────┐ ┌───────────┐ ┌──────────┐ ┌────────────────┐
    │   SUPPLIER     │ │  EMAIL    │ │  HOTEL   │ │ EXTERNAL AI    │
    │   SYSTEMS      │ │  SERVICE  │ │   PMS    │ │ SERVICES       │
    │ (Future V2+)   │ │ (SendGrid)│ │ (OPERA)  │ │ (OpenAI/Claude)│
    └────────────────┘ └───────────┘ └──────────┘ └────────────────┘

BOUNDARY LEGEND:
  ─────────────  External actor (uses the system)
  ─ ─ ─ ─ ─ ─  External system (integrated with)
  ═════════════  System boundary
25.2 — Level 2: Container Diagram
text

╔══════════════════════════════════════════════════════════════════════════════╗
║                         CONTAINER DIAGRAM                                    ║
║                    Triangle Black Digital Ecosystem                           ║
╚══════════════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRIANGLE BLACK DIGITAL ECOSYSTEM                          │
│                         [AWS Cloud — UAE Region]                             │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  FRONTEND LAYER                                                        │  │
│  │                                                                        │  │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │  │
│  │  │   WEB APP        │  │   MOBILE APP     │  │   ADMIN          │   │  │
│  │  │                  │  │                  │  │   CONSOLE        │   │  │
│  │  │  React / Next.js │  │  React Native    │  │  React / Next.js │   │  │
│  │  │  Desktop + Tablet│  │  iOS + Android   │  │  Internal only   │   │  │
│  │  │                  │  │  Offline-capable │  │                  │   │  │
│  │  │  Port: HTTPS/443 │  │  Port: HTTPS/443 │  │  Port: HTTPS/443 │   │  │
│  │  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘   │  │
│  └───────────┼────────────────────┼───────────────────────┼─────────────┘  │
│              │                    │                        │                 │
│              └────────────────────┼────────────────────────┘                │
│                                   ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  API LAYER                                                             │  │
│  │                                                                        │  │
│  │  ┌──────────────────────────────────────────────────────────────┐    │  │
│  │  │  API GATEWAY (Kong / AWS API Gateway)                         │    │  │
│  │  │  → Authentication │ Rate Limiting │ Routing │ Versioning      │    │  │
│  │  └──────────────────────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                   ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  APPLICATION SERVICES LAYER [Kubernetes — EKS]                         │  │
│  │                                                                        │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │  │
│  │  │  Work    │ │Preventive│ │Procure-  │ │ Supplier │ │ Project  │ │  │
│  │  │  Order   │ │Mainten-  │ │ment      │ │ Mgmt     │ │ Mgmt     │ │  │
│  │  │  Service │ │ance Svc  │ │ Service  │ │ Service  │ │ Service  │ │  │
│  │  │  [Node]  │ │  [Node]  │ │  [Node]  │ │  [Node]  │ │  [Node]  │ │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ │  │
│  │                                                                        │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │  │
│  │  │  Asset   │ │  Notif-  │ │  Report  │ │   Auth   │ │  AI      │ │  │
│  │  │ Registry │ │ ication  │ │  Service │ │ Service  │ │ Inference│ │  │
│  │  │  Service │ │ Service  │ │  [Node]  │ │  [Node]  │ │  Service │ │  │
│  │  │  [Node]  │ │  [Node]  │ │          │ │          │ │  [Python]│ │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                   ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  MESSAGING LAYER                                                       │  │
│  │  ┌──────────────────────────────────────────────────────────────┐    │  │
│  │  │  Apache Kafka (MSK) — Event Streaming Bus                    │    │  │
│  │  └──────────────────────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                   ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  DATA LAYER                                                            │  │
│  │                                                                        │  │
│  │  ┌────────────────────┐  ┌──────────────┐  ┌────────────────────┐   │  │
│  │  │  Aurora PostgreSQL │  │ ElastiCache  │  │  Amazon S3         │   │  │
│  │  │  (Multi-AZ)        │  │ Redis        │  │  (Documents/Media) │   │  │
│  │  │  Primary DB         │  │ (Cache +     │  │                    │   │  │
│  │  │                    │  │  Sessions)   │  │                    │   │  │
│  │  └────────────────────┘  └──────────────┘  └────────────────────┘   │  │
│  │                                                                        │  │
│  │  ┌────────────────────┐  ┌──────────────┐                           │  │
│  │  │  OpenSearch        │  │  Data        │                           │  │
│  │  │  (Search + SIEM)   │  │  Warehouse   │                           │  │
│  │  │                    │  │  (Redshift)  │                           │  │
│  │  └────────────────────┘  └──────────────┘                           │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
25.3 — Level 3: Component Diagram (Work Order Service)
text

╔══════════════════════════════════════════════════════════════════════════════╗
║                         COMPONENT DIAGRAM                                    ║
║                        Work Order Service                                     ║
╚══════════════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────────────────────┐
│                          WORK ORDER SERVICE                                   │
│                          [Node.js / TypeScript]                               │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  INBOUND INTERFACE LAYER                                               │  │
│  │                                                                        │  │
│  │  REST API Controller           GraphQL Resolver                       │  │
│  │  ─ POST /work-orders           ─ Query: workOrders(filter)            │  │
│  │  ─ PUT /work-orders/{id}       ─ Mutation: createWorkOrder            │  │
│  │  ─ GET /work-orders/{id}       ─ Subscription: workOrderUpdated       │  │
│  │  ─ GET /work-orders?filters    (for real-time mobile updates)         │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                   ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  APPLICATION / USE CASE LAYER                                          │  │
│  │                                                                        │  │
│  │  ┌───────────────────┐  ┌───────────────────┐  ┌─────────────────┐  │  │
│  │  │ CreateWorkOrder   │  │ AssignWorkOrder    │  │ CloseWorkOrder  │  │  │
│  │  │ UseCase           │  │ UseCase            │  │ UseCase         │  │  │
│  │  └───────────────────┘  └───────────────────┘  └─────────────────┘  │  │
│  │                                                                        │  │
│  │  ┌───────────────────┐  ┌───────────────────┐  ┌─────────────────┐  │  │
│  │  │ EscalateOverdue   │  │ GeneratePM        │  │ GetWorkOrder    │  │  │
│  │  │ WorkOrders        │  │ WorkOrders        │  │ Dashboard       │  │  │
│  │  │ UseCase           │  │ UseCase           │  │ UseCase         │  │  │
│  │  └───────────────────┘  └───────────────────┘  └─────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                   ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  DOMAIN LAYER                                                          │  │
│  │                                                                        │  │
│  │  ┌─────────────────────────────────────────────────────────────┐    │  │
│  │  │  WORK ORDER AGGREGATE (Root: WorkOrder Entity)               │    │  │
│  │  │                                                               │    │  │
│  │  │  Entities:     WorkOrder, WorkOrderItem, WorkOrderPhoto      │    │  │
│  │  │  Value Objects: WorkOrderId, Priority, SLADefinition,       │    │  │
│  │  │                 WorkOrderStatus, AssetReference,             │    │  │
│  │  │                 LocationReference, Resolution                │    │  │
│  │  │                                                               │    │  │
│  │  │  Domain Events: WorkOrderCreated, WorkOrderAssigned,        │    │  │
│  │  │                 WorkOrderStarted, WorkOrderCompleted,       │    │  │
│  │  │                 WorkOrderSLABreached, WorkOrderEscalated    │    │  │
│  │  │                                                               │    │  │
│  │  │  Business Rules (enforced in Aggregate):                    │    │  │
│  │  │    → Cannot assign to user without engineering role         │    │  │
│  │  │    → Cannot close without completion checklist filled       │    │  │
│  │  │    → Status transitions must follow defined state machine   │    │  │
│  │  │    → SLA is calculated from assignment time, not creation   │    │  │
│  │  └─────────────────────────────────────────────────────────────┘    │  │
│  │                                                                        │  │
│  │  Domain Services:                                                      │  │
│  │    WorkOrderSLACalculator      SLAEscalationPolicy                   │  │
│  │    WorkOrderAssignmentPolicy   PMWorkOrderGenerator                   │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                   ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  INFRASTRUCTURE LAYER                                                  │  │
│  │                                                                        │  │
│  │  WorkOrderRepository      → PostgreSQL (primary read/write)           │  │
│  │  WorkOrderReadModel       → OpenSearch (dashboard queries)            │  │
│  │  WorkOrderCache           → Redis (dashboard cache)                   │  │
│  │  EventPublisher           → Kafka (publishes domain events)           │  │
│  │  NotificationGateway      → Internal notification service call        │  │
│  │  AssetServiceClient       → Asset Registry service (HTTP)             │  │
│  │  AIServiceClient          → AI service (work order classification)    │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
25.4 — Level 3: Component Diagram (AI Inference Service)
text

╔══════════════════════════════════════════════════════════════════════════════╗
║                  COMPONENT DIAGRAM — AI INFERENCE SERVICE                     ║
╚══════════════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────────────────────┐
│                           AI INFERENCE SERVICE [Python / FastAPI]             │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  INFERENCE API ENDPOINTS                                               │  │
│  │  POST /ai/classify/work-order          → WO Smart Categorization      │  │
│  │  POST /ai/score/supplier               → Supplier Health Score        │  │
│  │  POST /ai/generate/report              → Narrative Report Generation  │  │
│  │  POST /ai/predict/maintenance          → Failure Prediction (V2)      │  │
│  │  POST /ai/query/assistant              → RAG Query (V2)               │  │
│  └────────────────────────────┬─────────────────────────────────────────┘  │
│                                ▼                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  REQUEST ORCHESTRATOR                                                   │  │
│  │  → Validates request + tenant context                                  │  │
│  │  → Routes to correct model handler                                     │  │
│  │  → Injects tenant isolation into all data retrieval calls              │  │
│  │  → Manages model fallback (if primary model unavailable)               │  │
│  └────────────────────────────┬─────────────────────────────────────────┘  │
│                                ▼                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  MODEL HANDLERS                                                         │  │
│  │                                                                        │  │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────────┐ │  │
│  │  │  Classification  │  │   LLM Handler    │  │  Scoring Handler   │ │  │
│  │  │  Handler         │  │                  │  │                    │ │  │
│  │  │  Model: Fine-    │  │  Model: GPT-4o   │  │  Model: Weighted   │ │  │
│  │  │  tuned BERT      │  │  via OpenAI API  │  │  composite algo    │ │  │
│  │  │  (local serving) │  │  + local Llama   │  │  (deterministic)   │ │  │
│  │  │                  │  │  fallback        │  │                    │ │  │
│  │  └──────────────────┘  └──────────────────┘  └────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                ▼                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  GUARDRAIL LAYER                                                        │  │
│  │  → Tenant boundary enforcement (no cross-tenant data in prompt)        │  │
│  │  → PII detection and stripping before LLM calls                        │  │
│  │  → Output validation (business rule compliance check)                  │  │
│  │  → Confidence threshold enforcement (low confidence → flag for review) │  │
│  │  → AI output audit logging (input + output + model version + timestamp)│  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
SECTION 26 — ARCHITECTURE DECISION RECORDS (ADRs)
ADRs document every significant architectural decision: context, decision, consequences, and alternatives considered. These are permanent records that explain WHY the architecture is the way it is.

ADR-001: Microservices vs. Monolith for V1.0
text

STATUS: Accepted
DATE:   Pre-Development
DECIDERS: Chief Architect, CTO

CONTEXT:
Triangle Black is a new product. Team is small. The domain
is well-understood but unproven at scale. We must choose
the initial architectural style.

DECISION:
MODULAR MONOLITH for V1.0 and V1.5, with explicit service
boundaries that can be extracted to microservices in V2.0.

Not a classic monolith — a structured monolith with:
  → Clear module boundaries (matching the 8 product modules)
  → Interfaces-only communication between modules (no direct DB access)
  → Separate deployable front-end and back-end
  → Event bus (Kafka) deployed from day one
  → Each module has its own DB schema

NOT microservices from day one.

RATIONALE:
  → Team size: A 5–10 person engineering team cannot effectively
    operate 10+ microservices with full DevOps maturity
  → Development velocity: Microservices add operational overhead
    that slows down feature development at early stage
  → Domain uncertainty: While we have strong domain knowledge,
    service boundaries become clearer after real usage
  → DDD alignment: Bounded contexts (our modules) map perfectly
    to future microservice boundaries — the migration is natural
  → Cost: 10 microservices at low scale wastes infrastructure spend

MIGRATION PATH TO MICROSERVICES:
  → V2.0: Extract highest-traffic services first
    (Work Order Service, Notification Service)
  → V2.5: Extract AI Inference Service (different runtime)
  → V3.0: Full service extraction aligned to domain boundaries

ALTERNATIVES CONSIDERED:
  A) Full Microservices from V1.0
     REJECTED: Too much operational overhead for team size at this stage

  B) Classic Monolith (no boundaries)
     REJECTED: Technical debt that is very expensive to undo

  C) Serverless (Lambda-based)
     REJECTED: Cold starts, complex state management, vendor lock-in

CONSEQUENCES:
  ✓ Higher development velocity in V1.0
  ✓ Simpler deployment and operations
  ✓ Clearer domain boundaries from the start
  ✗ Must discipline team to not violate module boundaries
  ✗ Shared deployment means one module can affect others
  ✗ Requires refactoring (not rewrite) at V2.0 — planned cost
ADR-002: PostgreSQL as Primary Database
text

STATUS: Accepted
DATE:   Pre-Development

CONTEXT:
The platform requires a reliable, strongly consistent database
that supports complex relational queries, row-level security
for multi-tenancy, ACID transactions across multiple entities,
and a proven operational record.

DECISION: Amazon Aurora PostgreSQL as primary operational database.

RATIONALE:
  → ACID compliance: Financial and audit data requires strong
    consistency — eventual consistency is not acceptable
  → Row-Level Security: PostgreSQL RLS provides database-level
    tenant isolation — a unique and critical security feature
  → Complex queries: Procurement analytics, maintenance compliance
    rates, supplier performance — all benefit from SQL's power
  → JSON support: PostgreSQL JSONB handles flexible structured data
    without sacrificing relational integrity
  → Aurora advantage: Auto-scaling storage, multi-AZ, read replicas,
    automated backups — all managed by AWS

ALTERNATIVES CONSIDERED:
  A) MongoDB (Document Store)
     REJECTED: Eventual consistency unacceptable for financial data;
     no native RLS; complex joins are expensive

  B) MySQL / MariaDB
     REJECTED: PostgreSQL RLS is a security requirement;
     MySQL lacks this feature natively

  C) Multi-model (PostgreSQL + MongoDB)
     REJECTED: Operational complexity; two databases to manage;
     no benefit over PostgreSQL JSONB for our use case

  D) CockroachDB (Distributed SQL)
     DEFERRED: Excellent for V3+ multi-region active-active;
     overhead not justified at current scale

CONSEQUENCES:
  ✓ Strongest consistency guarantees
  ✓ Database-level tenant isolation (RLS)
  ✓ Familiar to most engineers
  ✓ Excellent tooling ecosystem
  ✗ Vertical scaling limits (mitigated by Aurora + read replicas)
  ✗ Sharding requires more complexity than NoSQL (planned for V3)
ADR-003: API-First Design (REST + GraphQL)
text

STATUS: Accepted
DATE:   Pre-Development

CONTEXT:
The platform serves multiple client types: web application
(desktop-heavy), mobile application (field engineers), and
future third-party integrations. Each has different data
consumption patterns.

DECISION:
  → REST API for all standard CRUD operations and external integrations
  → GraphQL for mobile app and dashboard queries where flexible
    data fetching reduces payload size significantly
  → Both run through the same API Gateway
  → All APIs are versioned (/v1/, /v2/)

RATIONALE FOR DUAL APPROACH:
  REST:
  → Standard for external integrations (suppliers, PMS, ERP)
  → Well-understood by all engineers
  → Better caching characteristics
  → Simpler authorization model

  GraphQL:
  → Mobile app queries ONLY what it needs — reduces payload 40–60%
  → Dashboard aggregations can be expressed as single queries
  → Real-time subscriptions for work order status updates (WebSocket)

ALTERNATIVES CONSIDERED:
  A) REST only
     REJECTED: Mobile payload size and real-time requirements
     are poorly served by REST alone

  B) GraphQL only
     REJECTED: External integrations prefer REST;
     GraphQL has authorization complexity for external use

  C) gRPC
     DEFERRED: Excellent for internal microservices (V2+);
     not suitable for browser clients in current form

CONSEQUENCES:
  ✓ Right tool for each context
  ✓ Mobile performance optimized from day one
  ✓ External integration-ready from day one
  ✗ Two API paradigms to maintain and document
  ✗ Team must be skilled in both
ADR-004: Event-Driven Architecture via Kafka
text

STATUS: Accepted
DATE:   Pre-Development

CONTEXT:
Multiple modules need to react to events in other modules:
notifications, audit logging, AI processing, analytics updates.
We need a reliable, scalable, ordered event communication mechanism.

DECISION:
Apache Kafka (via AWS MSK) as the central event streaming platform
from V1.0, even before full microservices are implemented.

RATIONALE:
  → Decoupling: Module A doesn't need to know who needs its events
  → Reliability: Kafka's durable log means no event is lost
  → Ordering: Per-tenant ordering guarantees (partition by tenant_id)
  → AI pipeline: AI processing consumes events asynchronously
    without impacting operational workflow latency
  → Audit log: Kafka as immutable audit event source
  → Future-proof: When we extract microservices, event contracts
    are already defined and proven

ALTERNATIVES CONSIDERED:
  A) Direct HTTP calls between modules
     REJECTED: Tight coupling; cascade failures; hard to scale

  B) AWS SQS/SNS
     REJECTED: SQS is queue (not stream); no consumer replay;
     weaker ordering guarantees; harder to migrate to self-hosted

  C) RabbitMQ
     REJECTED: Not a log; no consumer replay; harder to scale to
     high-throughput IoT data (V3 requirement)

  D) Redis Pub/Sub
     REJECTED: At-most-once delivery; not durable; not appropriate
     for audit events

CONSEQUENCES:
  ✓ Full event history replayable
  ✓ AI pipeline naturally decoupled
  ✓ Audit events in Kafka serve as immutable record
  ✗ Operational complexity of Kafka (mitigated by MSK managed service)
  ✗ Eventual consistency in event-driven flows must be managed
ADR-005: React Native for Mobile Application
text

STATUS: Accepted
DATE:   Pre-Development

CONTEXT:
Field engineers (Hassan persona) use Android devices primarily.
Management users use both iOS and Android. The mobile app must
support offline operation, camera access, push notifications,
and QR code scanning.

DECISION: React Native (cross-platform) for mobile application.

RATIONALE:
  → Single codebase: iOS + Android from one team
  → Code sharing with web: Business logic can be shared with
    React web application (hooks, utilities, validation)
  → Offline support: Mature libraries (WatermelonDB, MMKV)
    for local SQLite offline storage
  → Community: Largest cross-platform mobile community
  → Performance: Sufficient for field operations use case
    (not a gaming or media-intensive app)
  → Team: Web developers can contribute to mobile

ALTERNATIVES CONSIDERED:
  A) Native iOS + Native Android (separate codebases)
     REJECTED: Double the mobile team required; double the code to maintain;
     not justified for current team size and feature set

  B) Flutter (Dart)
     REJECTED: Smaller team familiarity; less React code sharing;
     Dart adds language overhead; smaller library ecosystem for
     our specific needs

  C) PWA (Progressive Web App)
     REJECTED: Push notification reliability on Android/iOS is poor;
     camera and QR scanning UX is inferior to native;
     offline storage is limited by browser policies

CONSEQUENCES:
  ✓ Single team builds iOS + Android
  ✓ Shared business logic with web
  ✓ Faster time to market
  ✗ Performance ceiling below native for complex animations
    (not relevant for our use case)
  ✗ Native modules needed for some advanced camera features
ADR-006: UAE (me-central-1) as Primary Cloud Region
text

STATUS: Accepted
DATE:   Pre-Development

CONTEXT:
Triangle Black targets Egypt and Middle East initially.
Data residency and latency requirements must be considered.
AWS Egypt region does not exist as of 2024; AWS UAE is the
nearest available full-capability region.

DECISION: AWS me-central-1 (UAE — Dubai) as primary production region,
with EU (Frankfurt — eu-central-1) as DR secondary region.

RATIONALE:
  → Latency: < 20ms to Cairo, < 10ms to Dubai/Abu Dhabi — acceptable
  → Data sovereignty: UAE data residency satisfies MENA regulatory
    trends; Egyptian clients accepted in UAE region (legal review required)
  → Phase 2 alignment: UAE is the primary Phase 2 expansion market —
    infrastructure already local
  → Full service availability: AWS me-central-1 provides all required
    services (EKS, RDS Aurora, MSK, SageMaker, etc.)
  → Business continuity: AWS ME + EU provides geographic separation
    sufficient for regulatory and technical DR requirements

ALTERNATIVES CONSIDERED:
  A) EU (Frankfurt) as primary
     REJECTED: Higher latency to Egypt/Middle East;
     data sovereignty concerns for Middle East clients

  B) Egypt (if AWS announces Cairo region)
     REVISIT: If AWS launches an Egyptian region before V2.0,
     migrate primary to Egypt — maintain UAE as DR

  C) Multi-cloud (AWS + Azure)
     REJECTED: Operational complexity; no single benefit justifies
     managing two cloud providers at this scale

CONSEQUENCES:
  ✓ Optimal latency for primary market
  ✓ Data residency in MENA region
  ✓ Full AWS service availability
  ✗ Egypt-specific data residency may require local data
    processing when/if Egyptian data law requires it
ADR-007: Modular Monolith Domain Separation Strategy
text

STATUS: Accepted
DATE:   Pre-Development

CONTEXT:
Within the modular monolith decision (ADR-001), we need to define
how module boundaries are enforced to prevent the architecture
from degrading into a "big ball of mud."

DECISION:
Enforce module boundaries via:
  1. Separate Node.js package per module (monorepo with Nx/Turborepo)
  2. Public API contracts between modules (no direct function imports)
  3. Separate database schema per module (no cross-schema joins)
  4. Events only for cross-module side effects (via Kafka)
  5. Shared kernel for truly shared domain concepts

ENFORCEMENT MECHANISM:
  → Nx dependency graph rules: Module A cannot import from Module B's
    internal packages — only public API surface
  → Automated CI check: Dependency boundary violations block merge
  → Architecture fitness functions: Automated tests that verify
    no cross-schema database access

MODULE PACKAGE STRUCTURE:
  packages/
  ├── @tb/work-orders/          (Work Order module)
  ├── @tb/procurement/          (Procurement module)
  ├── @tb/maintenance/          (Preventive Maintenance module)
  ├── @tb/suppliers/            (Supplier Management module)
  ├── @tb/projects/             (Project Management module)
  ├── @tb/intelligence/         (Executive Intelligence module)
  ├── @tb/assets/               (Asset Registry — shared)
  ├── @tb/notifications/        (Notification Hub — shared)
  ├── @tb/shared-kernel/        (Shared domain types, events)
  └── @tb/api-gateway/          (API Gateway — entry point)

CONSEQUENCES:
  ✓ Module boundaries enforced by tooling, not discipline
  ✓ Clear migration path to microservices
  ✓ Parallel team development possible
  ✗ Initial setup complexity
  ✗ Cross-module queries require explicit public API
SECTION 27 — TECHNOLOGY JUSTIFICATION & TRADE-OFFS
27.1 — Technology Stack Summary
text

┌───────────────────────┬──────────────────────────┬──────────────────────────┐
│ LAYER                 │ TECHNOLOGY SELECTED       │ VERSION TARGET            │
├───────────────────────┼──────────────────────────┼──────────────────────────┤
│ Web Frontend          │ React + Next.js 14        │ App Router, Server Comp  │
│ Mobile                │ React Native (Expo)       │ Expo SDK 51+              │
│ Backend Runtime       │ Node.js (TypeScript)      │ Node 20 LTS               │
│ AI Service            │ Python + FastAPI          │ Python 3.11+              │
│ API Framework         │ Express + Apollo GraphQL  │ Express 5 + Apollo 4     │
│ API Gateway           │ Kong Gateway              │ Kong 3.x (OSS)            │
│ Primary Database      │ Aurora PostgreSQL          │ PostgreSQL 16 compatible │
│ Cache                 │ Redis (ElastiCache)       │ Redis 7.x                 │
│ Search                │ OpenSearch                │ OpenSearch 2.x            │
│ Message Queue         │ Apache Kafka (MSK)        │ Kafka 3.x                 │
│ Container Platform    │ Kubernetes (EKS)          │ K8s 1.29+                 │
│ Service Mesh          │ Istio                     │ Istio 1.20+               │
│ IaC                   │ Terraform + Helm          │ Terraform 1.7+            │
│ GitOps                │ ArgoCD                    │ ArgoCD 2.10+              │
│ Secrets               │ HashiCorp Vault           │ Vault 1.16+               │
│ Monitoring            │ Prometheus + Grafana      │ Grafana 10+               │
│ Logging               │ OpenSearch + Fluent Bit   │ Current stable            │
│ Tracing               │ OpenTelemetry + Jaeger    │ OTel 1.x                  │
│ CI/CD                 │ GitHub Actions            │ Current                   │
│ AI/LLM                │ OpenAI GPT-4o + Llama 3   │ Latest stable             │
│ AI Orchestration      │ LangChain                 │ LangChain 0.2+            │
│ Vector Store          │ OpenSearch k-NN           │ Built-in                  │
│ ML Platform           │ AWS SageMaker             │ Managed                   │
│ Feature Store         │ AWS Feature Store         │ Managed                   │
│ PDF Generation        │ Puppeteer + React         │ Headless Chrome           │
│ Email                 │ AWS SES                   │ Managed                   │
│ Push Notifications    │ AWS SNS → FCM/APNs        │ Managed                   │
│ CDN                   │ AWS CloudFront            │ Managed                   │
│ DNS                   │ AWS Route 53              │ Managed                   │
│ SSL/TLS               │ AWS ACM                   │ Managed (auto-renewal)    │
│ WAF                   │ AWS WAF v2                │ Managed                   │
│ DDoS Protection       │ AWS Shield Advanced       │ Managed                   │
│ Data Warehouse        │ Amazon Redshift           │ Managed                   │
└───────────────────────┴──────────────────────────┴──────────────────────────┘
27.2 — Detailed Technology Trade-off Analysis
Node.js (TypeScript) vs. Alternatives
text

DECISION: Node.js + TypeScript for application services

✓ ADVANTAGES:
  → Large talent pool in Egypt and Middle East
  → JavaScript/TypeScript shared with React frontend
    (shared validation schemas, types, utilities)
  → Excellent async I/O performance for API workloads
  → npm ecosystem: mature libraries for all requirements
  → TypeScript: catches errors at compile time; crucial for
    large team development

✗ TRADE-OFFS:
  → Single-threaded event loop: CPU-intensive operations
    (handled by Python AI service + worker threads)
  → Memory consumption higher than Go for same throughput
  → Not ideal for heavy computation (mitigated by architecture)

ALTERNATIVES EVALUATED:
  → Go: Better performance, lower memory — rejected because
    limited talent pool in target region and no frontend sharing
  → Java/Spring: Enterprise proven — rejected because
    developer experience slower; overkill overhead for our scale
  → Python (FastAPI): Used ONLY for AI service where ML
    libraries (PyTorch, scikit-learn) are Python-native
Next.js vs. SPA vs. SSR Alternatives
text

DECISION: Next.js 14 (App Router) for Web Application

✓ ADVANTAGES:
  → Server Components: Sensitive operational data rendered
    server-side — never exposes data in client bundle
  → Built-in performance optimization (Image, Font, Script)
  → API routes for lightweight BFF (Backend for Frontend)
  → App Router: Superior for complex nested layouts
    (dashboard structures)
  → SSR for SEO (relevant for future marketing pages)
  → Vercel ecosystem: deployment and preview environments

✗ TRADE-OFFS:
  → Framework complexity: App Router learning curve
  → Server component vs. client component mental model
    adds initial complexity for team

ALTERNATIVES EVALUATED:
  → Vite + React SPA: Simpler — rejected because SSR benefits
    for data-heavy dashboards (faster initial load)
  → Angular: Type-safe enterprise — rejected because
    React skills more prevalent in target engineering talent pool
  → Vue/Nuxt: Lighter — rejected because React ecosystem
    alignment with React Native mobile app
Kong Gateway vs. Alternatives
text

DECISION: Kong Gateway OSS for API Gateway

✓ ADVANTAGES:
  → Plugin ecosystem: Auth, rate limiting, logging, tracing
    all as configurable plugins
  → Declarative config: Kong managed as IaC 