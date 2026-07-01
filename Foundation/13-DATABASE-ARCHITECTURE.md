# Enterprise PostgreSQL Database Architecture v2.0

## Document Information

| Field | Value |
|---|---|
| Document ID | TBOS-13-DB |
| Document Purpose | Define the complete PostgreSQL database architecture for Triangle Black's operational platform — every table, every constraint, every index, every rule |
| Business Owner | CEO |
| Technical Owner | Database Architect |
| Version | 2.0 — Business-Contextualized Release |
| Classification: Technical Confidential |
| Status | Draft |
| Last Review | 2026-06-30 |
| Next Review | 2026-09-30 |
| Dependencies | 10-DOMAIN-DRIVEN-DESIGN.md, 08-BUSINESS-RULES.md |
| v1 Rating | 9.5/10 — "Probably the strongest document. Very enterprise." |

---

## v2.0 — What Changed

This document was rated the strongest in the v1 repository (9.5/10). The technical content — table definitions, constraint architecture, indexing strategy, partitioning, audit trails, RLS — is preserved in full. What changed in v2.0:

1. **Business Context Header Added**: This new section explains WHY the database is designed this way from a Triangle Black business perspective, not just a technical one.

2. **Business Traceability**: Every schema now carries an explicit mapping to the business capabilities it serves and the revenue streams it supports.

3. **V1 vs V2+ Table Separation**: Tables are now clearly marked as V1 (build now) or V2+ (deferred until operationally justified).

4. **Business Rule Enforcement**: Cross-references to 08-BUSINESS-RULES.md showing which database constraints enforce which business rules.

5. **Full Technical Content Preserved**: All 73+ CREATE TABLE statements, all constraint definitions, all index strategies, all DDL — preserved exactly as v1.0.

---

## Business Context for Database Design

### Why This Database Exists

This database is the institutional memory of Triangle Black and every hotel it serves. It is not a generic SaaS database. It is specifically designed to support an Operational Engineering Partner that:

- **Sells engineering services** to hotels (the database tracks leads, opportunities, quotations, contracts, projects)
- **Manages procurement** of engineering materials (the database tracks suppliers, RFQs, purchase orders, deliveries)
- **Executes projects** at hotel properties (the database tracks milestones, tasks, snag lists, handovers)
- **Serves clients** through a portal (the database enforces tenant isolation so no hotel sees another hotel's data)
- **Supports decisions** through intelligence (the database stores the operational data that feeds executive dashboards)

### Schema-to-Business-Capability Mapping

| Schema | Business Capability | Revenue Stream Supported |
|---|---|---|
| sales | Sales & Commercial | All (pipeline feeds all revenue) |
| quotation | Proposal & Quotation Management | All (quotations win contracts) |
| project | Project Execution | Contracting, Turnkey Projects |
| procurement | Procurement & Supply | Engineering Supply |
| portal | Client Success | Retention (enables recurring revenue) |
| intelligence | Executive Intelligence | All (better decisions = higher margins) |
| admin | Administration & Governance | All (risk reduction) |
| audit | Compliance | All (regulatory and contractual) |

### V1 Table Priority

**V1 (Build Now)**: Tables directly supporting the 7 V1 modules (Website, CRM, Projects, Quotations, Client Portal, Executive Dashboard, Administration). These are the tables that generate, track, or protect revenue from day one.

**V2+ (Defer)**: Tables supporting Work Orders, Maintenance, Warehouse, Inventory, Full Financial Management, AI. These will be added when Triangle Black has operational partnership clients that generate recurring maintenance revenue.

### Business Rules Enforced in Database

The following business rules from 08-BUSINESS-RULES.md are enforced at the database level (not just application level):

- **BR-DATA-001**: Multi-tenant isolation via schema-per-bounded-context + Row-Level Security
- **BR-DATA-002**: Audit trail via immutable audit tables with database triggers
- **BR-DATA-003**: Soft delete via deleted_at timestamp on every business table
- **BR-PROJ-001**: Project requires approved contract (FK constraint)
- **BR-PROC-003**: Delivery verification via GRN workflow tables

---

## Original v1.0 Technical Content (Preserved in Full)

The following is the complete, unabridged database architecture from v1.0. Every table definition, every constraint, every index strategy, and every design decision is preserved.

TRIANGLE BLACK DIGITAL ECOSYSTEM
Enterprise PostgreSQL Database Architecture
Document Class: Data Architecture Layer | Follows Product Design Approval
Version: 1.0 — Pre-Development Release
Classification: Executive Confidential
Document Owner: Database Architect
Predecessor Documents: Business Architecture v1.0 | Product Design v1.0
"The database is not a storage layer. It is the institutional memory of Triangle Black and every hotel it serves. Every design decision here protects data integrity, enables intelligence, and ensures that a system running 500 hotels performs as reliably as a system running one."

TABLE OF CONTENTS
text

01 │ Database Design Philosophy
02 │ Naming Conventions
03 │ Schema Architecture
04 │ Entity Reference Master
05 │ Complete Table Definitions (DDL)
06 │ Entity Relationship Diagram (ERD)
07 │ Normalization Analysis
08 │ Index Strategy
09 │ Partitioning Strategy
10 │ Constraint Architecture
11 │ Audit Architecture
12 │ Soft Delete Architecture
13 │ History Tables
14 │ Row-Level Security & Permissions
15 │ Performance Strategy
16 │ Migration Strategy
17 │ Future Scaling Architecture
18 │ Open Database Questions
SECTION 01 — DATABASE DESIGN PHILOSOPHY
Core Principles
text

PRINCIPLE 1: INTEGRITY BEFORE PERFORMANCE
─────────────────────────────────────────────────────────────
Data integrity is never sacrificed for performance.
Performance is achieved through intelligent design,
not by relaxing constraints.
Every foreign key, check constraint, and not-null
constraint exists for a reason that maps to a
business rule.

PRINCIPLE 2: MULTI-TENANCY BY DESIGN
─────────────────────────────────────────────────────────────
Every data-bearing table carries a property_id.
No query executes without tenant context.
Row-Level Security (RLS) enforces this at the
database layer — not just the application layer.
A bug in the application cannot leak tenant data
if the database enforces isolation.

PRINCIPLE 3: IMMUTABILITY OF THE AUDIT TRAIL
─────────────────────────────────────────────────────────────
Audit records are never deleted.
Audit records are never updated.
Every change to operational data produces
an immutable audit record.
This is enforced by database trigger,
not application code.

PRINCIPLE 4: SOFT DELETES EVERYWHERE
─────────────────────────────────────────────────────────────
No operational record is ever hard-deleted.
deleted_at timestamp = soft delete.
NULL deleted_at = active record.
Physical deletion is reserved for:
  → Test data cleanup only
  → GDPR-mandated personal data erasure
    (with documented exception)

PRINCIPLE 5: TEMPORAL COMPLETENESS
─────────────────────────────────────────────────────────────
Every significant state change to a business entity
is preserved in a history table.
The current state is always queryable from the
main table.
Historical state at any past point in time
is always queryable from the history table.

PRINCIPLE 6: UUID OVER SEQUENTIAL ID
─────────────────────────────────────────────────────────────
All primary keys are UUID v4.
Reasons:
  → No enumeration attacks (sequential IDs expose
    record counts and ordering)
  → Safe for distributed systems and future sharding
  → Safe for API exposure
  → Pre-generation possible before insert
Exception: Internal junction tables may use
  composite primary keys for performance.

PRINCIPLE 7: TIMESTAMPS ON EVERYTHING
─────────────────────────────────────────────────────────────
Every table carries:
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
  created_by  UUID NOT NULL (references users)
  updated_by  UUID NOT NULL (references users)
These four columns are never optional.
SECTION 02 — NAMING CONVENTIONS
02.1 — Universal Rules
text

┌─────────────────────────────────────────────────────────────────────┐
│                    NAMING CONVENTION STANDARD                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  CASE:          snake_case for ALL identifiers                      │
│  LANGUAGE:      English only — no abbreviations except approved     │
│  MAX LENGTH:    63 characters (PostgreSQL limit)                    │
│                                                                      │
├───────────────────┬─────────────────────────────────────────────────┤
│  Object Type      │  Convention                                     │
├───────────────────┼─────────────────────────────────────────────────┤
│  Schema           │  domain name: eng, proc, maint, proj,           │
│                   │  supplier, intel, client, ai, platform          │
├───────────────────┼─────────────────────────────────────────────────┤
│  Table            │  plural noun: work_orders, purchase_orders      │
├───────────────────┼─────────────────────────────────────────────────┤
│  Column           │  singular descriptive: work_order_id,           │
│                   │  assigned_to_user_id, completed_at              │
├───────────────────┼─────────────────────────────────────────────────┤
│  Primary Key      │  Always: id UUID                                │
├───────────────────┼─────────────────────────────────────────────────┤
│  Foreign Key col  │  referenced_table_singular_id                  │
│                   │  e.g.: property_id, supplier_id, user_id       │
├───────────────────┼─────────────────────────────────────────────────┤
│  Foreign Key cst  │  fk_{table}_{referenced_table}                 │
│                   │  e.g.: fk_work_orders_properties               │
├───────────────────┼─────────────────────────────────────────────────┤
│  Primary Key cst  │  pk_{table}                                    │
│                   │  e.g.: pk_work_orders                          │
├───────────────────┼─────────────────────────────────────────────────┤
│  Unique cst       │  uq_{table}_{column(s)}                        │
│                   │  e.g.: uq_assets_serial_number_property        │
├───────────────────┼─────────────────────────────────────────────────┤
│  Check cst        │  chk_{table}_{rule_name}                       │
│                   │  e.g.: chk_work_orders_valid_status            │
├───────────────────┼─────────────────────────────────────────────────┤
│  Index            │  idx_{table}_{column(s)}                       │
│                   │  e.g.: idx_work_orders_property_status         │
├───────────────────┼─────────────────────────────────────────────────┤
│  Partial Index    │  idx_{table}_{column}_{condition}              │
│                   │  e.g.: idx_work_orders_open_by_property        │
├───────────────────┼─────────────────────────────────────────────────┤
│  Trigger          │  trg_{table}_{event}_{action}                  │
│                   │  e.g.: trg_work_orders_update_audit            │
├───────────────────┼─────────────────────────────────────────────────┤
│  Audit Table      │  {schema}.{table}_audit                        │
│                   │  e.g.: eng.work_orders_audit                   │
├───────────────────┼─────────────────────────────────────────────────┤
│  History Table    │  {schema}.{table}_history                      │
│                   │  e.g.: eng.work_orders_history                 │
├───────────────────┼─────────────────────────────────────────────────┤
│  View             │  v_{descriptive_name}                          │
│                   │  e.g.: v_active_work_orders                    │
├───────────────────┼─────────────────────────────────────────────────┤
│  Materialized View│  mv_{descriptive_name}                         │
│                   │  e.g.: mv_property_operational_health          │
├───────────────────┼─────────────────────────────────────────────────┤
│  Function         │  fn_{verb}_{noun}                              │
│                   │  e.g.: fn_calculate_sla_status                 │
├───────────────────┼─────────────────────────────────────────────────┤
│  Stored Procedure │  sp_{verb}_{noun}                              │
├───────────────────┼─────────────────────────────────────────────────┤
│  Enum Type        │  {domain}_{noun}_status / {domain}_{noun}_type │
│                   │  e.g.: work_order_status, supplier_tier        │
└───────────────────┴─────────────────────────────────────────────────┘
02.2 — Approved Abbreviations
text

┌───────────────┬─────────────────────────────────────────────────────┐
│  Abbreviation │  Meaning                                            │
├───────────────┼─────────────────────────────────────────────────────┤
│  id           │  identifier (UUID)                                  │
│  ref          │  reference number (human-readable)                  │
│  at           │  timestamp suffix (created_at, completed_at)       │
│  by           │  user reference suffix (created_by, assigned_by)   │
│  is_          │  boolean prefix (is_active, is_deleted)             │
│  has_         │  boolean prefix (has_attachments)                   │
│  tb_          │  Triangle Black internal prefix (tb_user_id)       │
│  ext_         │  external system reference (ext_pms_id)            │
└───────────────┴─────────────────────────────────────────────────────┘
SECTION 03 — SCHEMA ARCHITECTURE
03.1 — Schema Domains
SQL

-- ─────────────────────────────────────────────────────────────────
-- SCHEMA DEFINITIONS
-- Each schema maps to a bounded domain context
-- Isolates tables, views, functions per domain
-- ─────────────────────────────────────────────────────────────────

CREATE SCHEMA IF NOT EXISTS platform;   -- Foundation: Tenants, Users, Roles, Config
CREATE SCHEMA IF NOT EXISTS assets;     -- Asset Registry, Locations, Hierarchy
CREATE SCHEMA IF NOT EXISTS eng;        -- Engineering Operations, Work Orders
CREATE SCHEMA IF NOT EXISTS maint;      -- Preventive Maintenance, Schedules
CREATE SCHEMA IF NOT EXISTS proc;       -- Procurement, POs, RFQs, Invoices
CREATE SCHEMA IF NOT EXISTS supplier;   -- Supplier Management, Qualification
CREATE SCHEMA IF NOT EXISTS proj;       -- Project Management, Milestones
CREATE SCHEMA IF NOT EXISTS intel;      -- Executive Intelligence, KPIs, Reports
CREATE SCHEMA IF NOT EXISTS workflow;   -- Workflow Engine, Approvals, States
CREATE SCHEMA IF NOT EXISTS notify;     -- Notifications, Communication Threads
CREATE SCHEMA IF NOT EXISTS audit;      -- Central Audit Log (Cross-Schema)
CREATE SCHEMA IF NOT EXISTS ai;         -- AI Models, Scores, Predictions
03.2 — Schema Dependency Map
text

platform (foundation — no dependencies)
    │
    ├── assets (depends on: platform)
    │       │
    │       ├── eng (depends on: platform, assets)
    │       │
    │       ├── maint (depends on: platform, assets, eng)
    │       │
    │       ├── proc (depends on: platform, assets, supplier)
    │       │
    │       ├── supplier (depends on: platform)
    │       │
    │       └── proj (depends on: platform, assets, proc)
    │
    ├── workflow (depends on: platform)
    │
    ├── notify (depends on: platform, workflow)
    │
    ├── intel (depends on: ALL schemas — read only)
    │
    ├── ai (depends on: ALL schemas — read only + writes scores)
    │
    └── audit (depends on: platform — receives from ALL schemas)
SECTION 04 — ENTITY REFERENCE MASTER
text

┌──────────────────────────────────────────────────────────────────────────────┐
│                        ENTITY REFERENCE MASTER TABLE                         │
├────────┬──────────────────────────────────┬──────────┬───────────────────────┤
│ ID     │ Table Name                       │ Schema   │ Description           │
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-001  │ tenants                          │ platform │ Hotel client accounts │
│ E-002  │ properties                       │ platform │ Individual hotel props│
│ E-003  │ users                            │ platform │ All system users      │
│ E-004  │ roles                            │ platform │ Permission role defs  │
│ E-005  │ user_roles                       │ platform │ User↔Role assignment  │
│ E-006  │ permissions                      │ platform │ Granular permissions  │
│ E-007  │ role_permissions                 │ platform │ Role↔Permission map   │
│ E-008  │ user_sessions                    │ platform │ Auth session tracking │
│ E-009  │ system_config                    │ platform │ Global config values  │
│ E-010  │ property_config                  │platform  │ Per-property config   │
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-011  │ locations                        │ assets   │ Property location tree│
│ E-012  │ asset_categories                 │ assets   │ Asset type taxonomy   │
│ E-013  │ assets                           │ assets   │ Physical asset records│
│ E-014  │ asset_documents                  │ assets   │ Asset-linked documents│
│ E-015  │ asset_qr_codes                   │ assets   │ QR code registry      │
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-016  │ work_order_categories            │ eng      │ WO type taxonomy      │
│ E-017  │ work_orders                      │ eng      │ Engineering work orders│
│ E-018  │ work_order_assignments           │ eng      │ WO assignment history │
│ E-019  │ work_order_checklist_templates   │ eng      │ Reusable checklists   │
│ E-020  │ work_order_checklist_items       │ eng      │ Checklist line items  │
│ E-021  │ work_order_checklist_responses   │ eng      │ Completed responses   │
│ E-022  │ work_order_attachments           │ eng      │ Photos, documents     │
│ E-023  │ work_order_parts_used            │ eng      │ Materials consumed    │
│ E-024  │ work_order_comments              │ eng      │ Communication thread  │
│ E-025  │ work_order_sla_config            │ eng      │ SLA rules per priority│
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-026  │ maintenance_schedules            │ maint    │ PM schedule definitions│
│ E-027  │ maintenance_schedule_assets      │ maint    │ Schedule↔Asset links  │
│ E-028  │ maintenance_tasks                │ maint    │ Generated PM tasks    │
│ E-029  │ maintenance_compliance_logs      │ maint    │ Compliance audit trail│
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-030  │ budget_codes                     │ proc     │ Budget classification │
│ E-031  │ purchase_requisitions            │ proc     │ PR requests           │
│ E-032  │ purchase_requisition_items       │ proc     │ PR line items         │
│ E-033  │ rfq_requests                     │ proc     │ RFQ header            │
│ E-034  │ rfq_supplier_quotes              │ proc     │ Supplier quote resp.  │
│ E-035  │ rfq_quote_items                  │ proc     │ Quote line items      │
│ E-036  │ purchase_orders                  │ proc     │ PO header             │
│ E-037  │ purchase_order_items             │ proc     │ PO line items         │
│ E-038  │ delivery_confirmations           │ proc     │ Delivery receipts     │
│ E-039  │ delivery_confirmation_items      │ proc     │ Delivery line items   │
│ E-040  │ supplier_invoices                │ proc     │ Invoice records       │
│ E-041  │ invoice_line_items               │ proc     │ Invoice line items    │
│ E-042  │ three_way_match_results          │ proc     │ PO/Del/Inv match log  │
│ E-043  │ spend_budgets                    │ proc     │ Budget allocations    │
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-044  │ suppliers                        │supplier  │ Supplier master data  │
│ E-045  │ supplier_categories              │supplier  │ Category taxonomy     │
│ E-046  │ supplier_category_assignments    │supplier  │ Supplier↔Category     │
│ E-047  │ supplier_contacts                │supplier  │ Contact persons       │
│ E-048  │ supplier_documents               │supplier  │ Compliance docs vault │
│ E-049  │ supplier_performance_ratings     │supplier  │ Per-PO ratings        │
│ E-050  │ supplier_qualification_checks    │supplier  │ Qualification results │
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-051  │ projects                         │ proj     │ Project header        │
│ E-052  │ project_milestones               │ proj     │ Milestone definitions │
│ E-053  │ project_tasks                    │ proj     │ Task assignments      │
│ E-054  │ project_budget_lines             │ proj     │ Budget line items     │
│ E-055  │ project_documents                │ proj     │ Project document vault│
│ E-056  │ project_issues                   │ proj     │ Issues & risks log    │
│ E-057  │ project_snag_items               │ proj     │ Snag list items       │
│ E-058  │ project_progress_logs            │ proj     │ Daily progress entries│
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-059  │ workflow_definitions             │workflow  │ Workflow templates    │
│ E-060  │ workflow_steps                   │workflow  │ Step definitions      │
│ E-061  │ workflow_instances               │workflow  │ Active workflow runs  │
│ E-062  │ workflow_step_instances          │workflow  │ Per-step execution    │
│ E-063  │ approval_requests                │workflow  │ Approval tasks        │
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-064  │ notification_templates           │ notify   │ Message templates     │
│ E-065  │ notifications                    │ notify   │ Notification records  │
│ E-066  │ notification_deliveries          │ notify   │ Delivery tracking     │
│ E-067  │ communication_threads            │ notify   │ Thread containers     │
│ E-068  │ communication_messages           │ notify   │ Thread messages       │
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-069  │ kpi_snapshots                    │ intel    │ Daily KPI captures    │
│ E-070  │ operational_health_scores        │ intel    │ Composite OHS records │
│ E-071  │ report_definitions               │ intel    │ Report templates      │
│ E-072  │ generated_reports                │ intel    │ Generated report log  │
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-073  │ ai_model_configs                 │ ai       │ Model configurations  │
│ E-074  │ ai_supplier_scores               │ ai       │ AI supplier scoring   │
│ E-075  │ ai_maintenance_predictions       │ ai       │ Predictive maint.     │
│ E-076  │ ai_procurement_anomalies         │ ai       │ Spend anomalies       │
│ E-077  │ ai_report_narratives             │ ai       │ AI-generated text     │
├────────┼──────────────────────────────────┼──────────┼───────────────────────┤
│ E-078  │ audit_log                        │ audit    │ Universal audit trail │
└────────┴──────────────────────────────────┴──────────┴───────────────────────┘

TOTAL ENTITIES: 78 Tables
SECTION 05 — COMPLETE TABLE DEFINITIONS (DDL)
05.1 — Foundation Types (Enums)
SQL

-- ═════════════════════════════════════════════════════════════════
-- ENUM TYPE DEFINITIONS
-- All status and type enumerations defined centrally
-- ═════════════════════════════════════════════════════════════════

-- Platform Enums
CREATE TYPE platform.user_status        AS ENUM ('active','inactive','suspended','pending_verification');
CREATE TYPE platform.tenant_status      AS ENUM ('active','suspended','trial','terminated');
CREATE TYPE platform.property_status    AS ENUM ('active','onboarding','suspended','decommissioned');

-- Engineering Enums
CREATE TYPE eng.work_order_status AS ENUM (
    'draft',
    'open',
    'assigned',
    'in_progress',
    'pending_parts',
    'on_hold',
    'completed_pending_review',
    'closed',
    'cancelled'
);

CREATE TYPE eng.work_order_priority AS ENUM (
    'critical',     -- Immediate response — guest impact / safety
    'high',         -- Response within SLA (<4hrs)
    'medium',       -- Response within SLA (<24hrs)
    'low'           -- Scheduled response
);

CREATE TYPE eng.work_order_type AS ENUM (
    'reactive',         -- Unplanned repair
    'preventive',       -- Planned maintenance
    'inspection',       -- Scheduled inspection
    'project_task',     -- Linked to a project
    'compliance'        -- Regulatory / brand standard
);

-- Maintenance Enums
CREATE TYPE maint.schedule_frequency AS ENUM (
    'daily','weekly','fortnightly','monthly',
    'quarterly','semi_annual','annual','custom'
);

CREATE TYPE maint.task_status AS ENUM (
    'scheduled','open','in_progress',
    'completed','overdue','skipped','cancelled'
);

-- Procurement Enums
CREATE TYPE proc.requisition_status AS ENUM (
    'draft','submitted','under_review',
    'approved','rejected','cancelled','converted_to_po'
);

CREATE TYPE proc.purchase_order_status AS ENUM (
    'draft','issued','acknowledged','partially_delivered',
    'delivered','invoiced','matched','closed','cancelled','disputed'
);

CREATE TYPE proc.invoice_status AS ENUM (
    'received','under_review','matched',
    'discrepancy','approved','rejected','paid'
);

CREATE TYPE proc.rfq_status AS ENUM (
    'draft','issued','responses_received',
    'evaluated','awarded','cancelled','expired'
);

CREATE TYPE proc.three_way_match_result AS ENUM (
    'matched','quantity_mismatch','price_variance',
    'partial_match','manual_override_approved'
);

-- Supplier Enums
CREATE TYPE supplier.supplier_status AS ENUM (
    'pending_application','under_review','approved',
    'active','suspended','deactivated','blacklisted'
);

CREATE TYPE supplier.supplier_tier AS ENUM (
    'preferred',    -- Top-rated, first-call supplier
    'approved',     -- Qualified and usable
    'provisional',  -- New — under evaluation
    'restricted'    -- Can use with approval only
);

CREATE TYPE supplier.document_type AS ENUM (
    'trade_license','tax_certificate','insurance_certificate',
    'quality_certification','bank_details','company_profile',
    'reference_letter','other'
);

-- Project Enums
CREATE TYPE proj.project_status AS ENUM (
    'planning','approved','active','on_hold',
    'completed','cancelled','archived'
);

CREATE TYPE proj.milestone_status AS ENUM (
    'not_started','in_progress','completed',
    'overdue','cancelled'
);

CREATE TYPE proj.issue_severity AS ENUM (
    'critical','high','medium','low','informational'
);

-- Workflow Enums
CREATE TYPE workflow.approval_status AS ENUM (
    'pending','approved','rejected','delegated',
    'auto_approved','escalated','expired'
);

-- Notification Enums
CREATE TYPE notify.notification_channel AS ENUM (
    'push','email','in_app','sms'
);

CREATE TYPE notify.notification_priority AS ENUM (
    'critical','high','medium','low'
);

CREATE TYPE notify.delivery_status AS ENUM (
    'pending','sent','delivered','failed','read'
);
05.2 — Platform Schema (Foundation)
SQL

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: platform
-- Foundation layer — Tenants, Users, Roles, Configuration
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: platform.tenants
-- Represents a Triangle Black client company (hotel group or individual hotel owner)
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE platform.tenants (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    name                    VARCHAR(255)    NOT NULL,
    legal_name              VARCHAR(255)    NOT NULL,
    tax_registration_number VARCHAR(100),
    country_code            CHAR(2)         NOT NULL DEFAULT 'EG',
    status                  platform.tenant_status NOT NULL DEFAULT 'trial',
    contract_start_date     DATE,
    contract_end_date       DATE,
    primary_contact_name    VARCHAR(255),
    primary_contact_email   VARCHAR(320),
    primary_contact_phone   VARCHAR(50),
    billing_email           VARCHAR(320),
    logo_url                TEXT,
    timezone                VARCHAR(64)     NOT NULL DEFAULT 'Africa/Cairo',
    locale                  VARCHAR(10)     NOT NULL DEFAULT 'en-EG',
    currency_code           CHAR(3)         NOT NULL DEFAULT 'EGP',
    max_properties          SMALLINT        NOT NULL DEFAULT 1,
    max_users               SMALLINT        NOT NULL DEFAULT 50,
    notes                   TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT pk_tenants               PRIMARY KEY (id),
    CONSTRAINT chk_tenants_dates        CHECK (
        contract_end_date IS NULL OR contract_end_date > contract_start_date
    ),
    CONSTRAINT chk_tenants_max_props    CHECK (max_properties > 0),
    CONSTRAINT chk_tenants_max_users    CHECK (max_users > 0),
    CONSTRAINT chk_tenants_email        CHECK (
        primary_contact_email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'
    )
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: platform.properties
-- An individual hotel property belonging to a tenant
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE platform.properties (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID            NOT NULL,
    name                    VARCHAR(255)    NOT NULL,
    legal_name              VARCHAR(255),
    property_code           VARCHAR(20)     NOT NULL, -- Internal reference code
    brand_name              VARCHAR(255),             -- e.g. "Marriott", "Hilton"
    brand_code              VARCHAR(50),              -- For brand standard tracking
    property_type           VARCHAR(50)     NOT NULL DEFAULT 'resort',
    star_rating             SMALLINT,
    total_rooms             SMALLINT,
    total_floors            SMALLINT,
    address_line1           VARCHAR(255),
    address_line2           VARCHAR(255),
    city                    VARCHAR(100),
    region                  VARCHAR(100),
    country_code            CHAR(2)         NOT NULL DEFAULT 'EG',
    latitude                DECIMAL(9,6),
    longitude               DECIMAL(9,6),
    timezone                VARCHAR(64)     NOT NULL DEFAULT 'Africa/Cairo',
    currency_code           CHAR(3)         NOT NULL DEFAULT 'EGP',
    status                  platform.property_status NOT NULL DEFAULT 'onboarding',
    onboarding_date         DATE,
    go_live_date            DATE,
    primary_phone           VARCHAR(50),
    primary_email           VARCHAR(320),
    website_url             TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_properties_tenants    FOREIGN KEY (tenant_id)
                                        REFERENCES platform.tenants(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_properties_code_tenant
                                        UNIQUE (property_code, tenant_id),
    CONSTRAINT chk_properties_star      CHECK (star_rating BETWEEN 1 AND 7),
    CONSTRAINT chk_properties_rooms     CHECK (total_rooms > 0),
    CONSTRAINT chk_properties_type      CHECK (property_type IN (
                                            'resort','city_hotel','boutique',
                                            'extended_stay','serviced_apartment',
                                            'mixed_use'
                                        ))
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: platform.users
-- Every human with system access
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE platform.users (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID            NOT NULL,
    email                   VARCHAR(320)    NOT NULL,
    email_verified_at       TIMESTAMPTZ,
    phone                   VARCHAR(50),
    first_name              VARCHAR(100)    NOT NULL,
    last_name               VARCHAR(100)    NOT NULL,
    display_name            VARCHAR(200)
        GENERATED ALWAYS AS (first_name || ' ' || last_name) STORED,
    job_title               VARCHAR(150),
    department              VARCHAR(100),
    employee_id             VARCHAR(50),
    user_type               VARCHAR(30)     NOT NULL DEFAULT 'client',
    -- user_type: 'tb_internal' (Triangle Black staff)
    --            'client_manager' (Hotel GM, Director level)
    --            'client_operator' (Hotel team, day-to-day)
    --            'client_executive' (Hotel owner, asset manager)
    --            'field_technician' (On-site engineers)
    --            'supplier' (Supplier portal user — future)
    avatar_url              TEXT,
    preferred_language      VARCHAR(10)     NOT NULL DEFAULT 'en',
    timezone                VARCHAR(64)     NOT NULL DEFAULT 'Africa/Cairo',
    status                  platform.user_status NOT NULL DEFAULT 'pending_verification',
    password_hash           TEXT,           -- NULL if SSO only
    mfa_enabled             BOOLEAN         NOT NULL DEFAULT FALSE,
    mfa_secret_encrypted    TEXT,           -- Encrypted TOTP secret
    last_login_at           TIMESTAMPTZ,
    last_active_at          TIMESTAMPTZ,
    failed_login_attempts   SMALLINT        NOT NULL DEFAULT 0,
    locked_until            TIMESTAMPTZ,
    password_changed_at     TIMESTAMPTZ,
    force_password_change   BOOLEAN         NOT NULL DEFAULT FALSE,
    sso_provider            VARCHAR(50),    -- 'saml','google','microsoft'
    sso_subject_id          TEXT,           -- External SSO identifier
    notification_prefs      JSONB           NOT NULL DEFAULT '{}',
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID,           -- NULL for first superadmin
    updated_by              UUID,

    CONSTRAINT fk_users_tenants         FOREIGN KEY (tenant_id)
                                        REFERENCES platform.tenants(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_users_email           UNIQUE (email),
    CONSTRAINT chk_users_type           CHECK (user_type IN (
                                            'tb_internal','tb_admin','tb_superadmin',
                                            'client_manager','client_operator',
                                            'client_executive','field_technician','supplier'
                                        )),
    CONSTRAINT chk_users_email          CHECK (
                                            email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'
                                        ),
    CONSTRAINT chk_users_failed_attempts CHECK (failed_login_attempts >= 0)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: platform.user_property_assignments
-- Which users have access to which properties
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE platform.user_property_assignments (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id                 UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    is_primary_property     BOOLEAN         NOT NULL DEFAULT FALSE,
    assigned_at             TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    assigned_by             UUID            NOT NULL,
    revoked_at              TIMESTAMPTZ,
    revoked_by              UUID,

    CONSTRAINT fk_upa_users             FOREIGN KEY (user_id)
                                        REFERENCES platform.users(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_upa_properties        FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_upa_user_property     UNIQUE (user_id, property_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: platform.roles
-- Role definitions (system roles + custom roles per tenant)
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE platform.roles (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID,           -- NULL = system role (applies globally)
    name                    VARCHAR(100)    NOT NULL,
    code                    VARCHAR(50)     NOT NULL,
    description             TEXT,
    is_system_role          BOOLEAN         NOT NULL DEFAULT FALSE,
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID,
    updated_by              UUID,

    CONSTRAINT fk_roles_tenants         FOREIGN KEY (tenant_id)
                                        REFERENCES platform.tenants(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_roles_code_tenant     UNIQUE (code, tenant_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: platform.permissions
-- Granular permission definitions
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE platform.permissions (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    module                  VARCHAR(50)     NOT NULL,  -- e.g. 'engineering','procurement'
    action                  VARCHAR(50)     NOT NULL,  -- e.g. 'create','read','update','delete','approve'
    resource                VARCHAR(100)    NOT NULL,  -- e.g. 'work_order','purchase_order'
    code                    VARCHAR(150)    NOT NULL,  -- e.g. 'engineering:create:work_order'
    description             TEXT,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_permissions_code      UNIQUE (code)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: platform.role_permissions
-- Junction: Roles ↔ Permissions
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE platform.role_permissions (
    role_id                 UUID            NOT NULL,
    permission_id           UUID            NOT NULL,
    granted_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    granted_by              UUID            NOT NULL,

    CONSTRAINT pk_role_permissions      PRIMARY KEY (role_id, permission_id),
    CONSTRAINT fk_rp_roles              FOREIGN KEY (role_id)
                                        REFERENCES platform.roles(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_rp_permissions        FOREIGN KEY (permission_id)
                                        REFERENCES platform.permissions(id)
                                        ON DELETE CASCADE
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: platform.user_roles
-- Junction: Users ↔ Roles (scoped to property)
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE platform.user_roles (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id                 UUID            NOT NULL,
    role_id                 UUID            NOT NULL,
    property_id             UUID,           -- NULL = applies to all tenant properties
    granted_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    granted_by              UUID            NOT NULL,
    expires_at              TIMESTAMPTZ,
    revoked_at              TIMESTAMPTZ,
    revoked_by              UUID,

    CONSTRAINT fk_ur_users              FOREIGN KEY (user_id)
                                        REFERENCES platform.users(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_ur_roles              FOREIGN KEY (role_id)
                                        REFERENCES platform.roles(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_ur_properties         FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_ur_user_role_property UNIQUE (user_id, role_id, property_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: platform.user_sessions
-- Active authentication sessions
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE platform.user_sessions (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id                 UUID            NOT NULL,
    session_token_hash      TEXT            NOT NULL UNIQUE,  -- Store hash never raw token
    refresh_token_hash      TEXT            UNIQUE,
    ip_address              INET,
    user_agent              TEXT,
    device_type             VARCHAR(20),    -- 'desktop','mobile','tablet'
    device_os               VARCHAR(50),
    app_version             VARCHAR(20),
    property_context_id     UUID,           -- Active property context
    expires_at              TIMESTAMPTZ     NOT NULL,
    last_active_at          TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    revoked_at              TIMESTAMPTZ,
    revoked_reason          VARCHAR(50),    -- 'logout','expired','force_revoke','security'
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_sessions_users        FOREIGN KEY (user_id)
                                        REFERENCES platform.users(id)
                                        ON DELETE CASCADE
) PARTITION BY RANGE (created_at);

-- Monthly partitions for sessions (auto-expire old sessions)
CREATE TABLE platform.user_sessions_2025_01
    PARTITION OF platform.user_sessions
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

-- (Additional monthly partitions created by migration scripts)
05.3 — Asset Schema
SQL

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: assets
-- Physical asset registry and location hierarchy
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: assets.locations
-- Self-referencing tree: Property → Building → Floor → Zone → Space
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE assets.locations (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    parent_location_id      UUID,           -- NULL = top-level (property root)
    name                    VARCHAR(255)    NOT NULL,
    code                    VARCHAR(50)     NOT NULL,  -- e.g. "BLK-A", "FL-04", "RM-412"
    location_type           VARCHAR(30)     NOT NULL,  -- 'building','floor','zone','space','room','plant_room'
    level_depth             SMALLINT        NOT NULL DEFAULT 0, -- Depth in hierarchy (0=property, 1=building, etc.)
    path                    TEXT,           -- Materialized path: 'property/building/floor/room' for fast tree queries
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    area_sqm                DECIMAL(10,2),
    capacity                INTEGER,
    description             TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_locations_properties  FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_locations_parent      FOREIGN KEY (parent_location_id)
                                        REFERENCES assets.locations(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_locations_code_prop   UNIQUE (code, property_id),
    CONSTRAINT chk_locations_type       CHECK (location_type IN (
                                            'property_root','building','wing','floor',
                                            'zone','room','space','plant_room',
                                            'outdoor_area','rooftop','basement'
                                        )),
    CONSTRAINT chk_locations_depth      CHECK (level_depth BETWEEN 0 AND 6),
    CONSTRAINT chk_locations_no_self_ref CHECK (id != parent_location_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: assets.asset_categories
-- Hierarchical asset type taxonomy
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE assets.asset_categories (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_category_id      UUID,
    name                    VARCHAR(150)    NOT NULL,
    code                    VARCHAR(30)     NOT NULL UNIQUE,
    description             TEXT,
    default_maintenance_interval_days INTEGER,
    icon_name               VARCHAR(50),    -- UI icon identifier
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_asset_cat_parent      FOREIGN KEY (parent_category_id)
                                        REFERENCES assets.asset_categories(id)
                                        ON DELETE RESTRICT
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: assets.assets
-- Core physical asset record
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE assets.assets (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    location_id             UUID            NOT NULL,
    category_id             UUID            NOT NULL,
    asset_ref               VARCHAR(50)     NOT NULL, -- Human-readable: AST-2024-00142
    name                    VARCHAR(255)    NOT NULL,
    description             TEXT,
    make                    VARCHAR(100),   -- Manufacturer
    model                   VARCHAR(100),
    model_number            VARCHAR(100),
    serial_number           VARCHAR(150),
    asset_tag               VARCHAR(50),    -- Physical tag/barcode on asset
    installation_date       DATE,
    commission_date         DATE,
    warranty_expiry_date    DATE,
    warranty_provider       VARCHAR(150),
    warranty_reference      VARCHAR(100),
    purchase_date           DATE,
    purchase_price          DECIMAL(12,2),
    purchase_currency       CHAR(3)         DEFAULT 'EGP',
    current_value           DECIMAL(12,2),
    expected_lifespan_years SMALLINT,
    asset_condition         VARCHAR(20)     NOT NULL DEFAULT 'good',
    -- condition: 'new','excellent','good','fair','poor','critical','decommissioned'
    is_critical_asset       BOOLEAN         NOT NULL DEFAULT FALSE,
    -- Critical assets: failure causes immediate operational impact
    assigned_team           VARCHAR(100),
    notes                   TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    last_maintenance_at     TIMESTAMPTZ,    -- Denormalized for performance
    next_maintenance_at     TIMESTAMPTZ,    -- Denormalized for performance
    total_work_orders       INTEGER         NOT NULL DEFAULT 0, -- Denormalized counter
    total_reactive_orders   INTEGER         NOT NULL DEFAULT 0, -- Denormalized counter
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_assets_properties     FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_assets_locations      FOREIGN KEY (location_id)
                                        REFERENCES assets.locations(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_assets_categories     FOREIGN KEY (category_id)
                                        REFERENCES assets.asset_categories(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_assets_ref_property   UNIQUE (asset_ref, property_id),
    CONSTRAINT uq_assets_serial_property UNIQUE (serial_number, property_id),
    CONSTRAINT chk_assets_condition     CHECK (asset_condition IN (
                                            'new','excellent','good','fair',
                                            'poor','critical','decommissioned'
                                        )),
    CONSTRAINT chk_assets_lifespan      CHECK (
                                            expected_lifespan_years IS NULL
                                            OR expected_lifespan_years > 0
                                        )
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: assets.asset_documents
-- Documents attached to asset records (manuals, warranties, certificates)
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE assets.asset_documents (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id                UUID            NOT NULL,
    property_id             UUID            NOT NULL,  -- Denormalized for RLS
    document_type           VARCHAR(50)     NOT NULL,
    -- 'manual','warranty','certificate','photo','inspection_report','other'
    name                    VARCHAR(255)    NOT NULL,
    description             TEXT,
    file_key                TEXT            NOT NULL,  -- Cloud storage key (never store file)
    file_name               TEXT            NOT NULL,
    file_size_bytes         INTEGER,
    mime_type               VARCHAR(100),
    version                 SMALLINT        NOT NULL DEFAULT 1,
    is_current_version      BOOLEAN         NOT NULL DEFAULT TRUE,
    expiry_date             DATE,           -- For certificates, warranties
    uploaded_at             TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    uploaded_by             UUID            NOT NULL,
    deleted_at              TIMESTAMPTZ,

    CONSTRAINT fk_asset_docs_assets     FOREIGN KEY (asset_id)
                                        REFERENCES assets.assets(id)
                                        ON DELETE CASCADE,
    CONSTRAINT chk_asset_docs_type      CHECK (document_type IN (
                                            'manual','warranty','certificate',
                                            'photo','inspection_report',
                                            'compliance_doc','other'
                                        ))
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: assets.asset_qr_codes
-- QR code registry — one active QR per asset
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE assets.asset_qr_codes (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id                UUID            NOT NULL UNIQUE,
    property_id             UUID            NOT NULL,  -- Denormalized for RLS
    qr_code_data            TEXT            NOT NULL UNIQUE, -- Encoded URL payload
    qr_image_key            TEXT,           -- Cloud storage key for QR image PNG
    generated_at            TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    generated_by            UUID            NOT NULL,
    last_scanned_at         TIMESTAMPTZ,
    scan_count              INTEGER         NOT NULL DEFAULT 0,
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,

    CONSTRAINT fk_qr_assets             FOREIGN KEY (asset_id)
                                        REFERENCES assets.assets(id)
                                        ON DELETE CASCADE
);
05.4 — Engineering Schema
SQL

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: eng
-- Engineering operations, work order lifecycle
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_order_sla_config
-- SLA definitions per property per priority
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_order_sla_config (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    priority                eng.work_order_priority NOT NULL,
    response_time_minutes   INTEGER         NOT NULL, -- Time to first assignment
    resolution_time_minutes INTEGER         NOT NULL, -- Time to close
    escalation_at_pct       SMALLINT        NOT NULL DEFAULT 75, -- Escalate at 75% SLA elapsed
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_sla_config_properties FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_sla_config_prop_prio  UNIQUE (property_id, priority),
    CONSTRAINT chk_sla_response         CHECK (response_time_minutes > 0),
    CONSTRAINT chk_sla_resolution       CHECK (
                                            resolution_time_minutes > response_time_minutes
                                        ),
    CONSTRAINT chk_sla_escalation_pct   CHECK (escalation_at_pct BETWEEN 50 AND 95)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_order_categories
-- Taxonomy of work order types (configurable per tenant)
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_order_categories (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID            NOT NULL,
    parent_category_id      UUID,
    name                    VARCHAR(150)    NOT NULL,
    code                    VARCHAR(30)     NOT NULL,
    description             TEXT,
    default_type            eng.work_order_type,
    default_priority        eng.work_order_priority,
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    sort_order              SMALLINT        NOT NULL DEFAULT 0,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_woc_tenants           FOREIGN KEY (tenant_id)
                                        REFERENCES platform.tenants(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_woc_parent            FOREIGN KEY (parent_category_id)
                                        REFERENCES eng.work_order_categories(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_woc_code_tenant       UNIQUE (code, tenant_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_orders
-- Core work order entity — central to engineering operations
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_orders (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    tenant_id               UUID            NOT NULL,  -- Denormalized for RLS performance

    -- Reference & Classification
    work_order_ref          VARCHAR(30)     NOT NULL,  -- WO-2024-00892 (human-readable)
    title                   VARCHAR(500)    NOT NULL,
    description             TEXT,
    type                    eng.work_order_type NOT NULL DEFAULT 'reactive',
    priority                eng.work_order_priority NOT NULL DEFAULT 'medium',
    status                  eng.work_order_status NOT NULL DEFAULT 'open',
    category_id             UUID,

    -- Location & Asset
    location_id             UUID            NOT NULL,
    asset_id                UUID,           -- NULL if location-level only
    room_number             VARCHAR(20),    -- Quick reference for guest rooms

    -- Assignment
    assigned_to_user_id     UUID,
    assigned_team           VARCHAR(100),
    assigned_at             TIMESTAMPTZ,
    assigned_by_user_id     UUID,

    -- SLA Tracking
    sla_response_deadline   TIMESTAMPTZ,    -- Calculated at creation
    sla_resolution_deadline TIMESTAMPTZ,   -- Calculated at creation
    sla_escalated_at        TIMESTAMPTZ,
    sla_breached_at         TIMESTAMPTZ,
    first_response_at       TIMESTAMPTZ,   -- When engineer accepted

    -- Lifecycle Timestamps
    started_at              TIMESTAMPTZ,
    paused_at               TIMESTAMPTZ,
    completed_at            TIMESTAMPTZ,
    reviewed_at             TIMESTAMPTZ,
    closed_at               TIMESTAMPTZ,
    cancelled_at            TIMESTAMPTZ,
    cancelled_reason        TEXT,

    -- Duration Tracking (stored in minutes)
    estimated_duration_mins INTEGER,
    actual_duration_mins    INTEGER,

    -- Linked Records
    parent_work_order_id    UUID,          -- For split or follow-up WOs
    project_id              UUID,          -- If part of a project
    maintenance_task_id     UUID,          -- If generated from PM schedule
    purchase_requisition_id UUID,          -- If parts are needed

    -- Quality Review
    reviewed_by_user_id     UUID,
    review_notes            TEXT,
    quality_score           SMALLINT,      -- 1-5 supervisor quality rating

    -- Requestor (may be hotel staff, not system user)
    requestor_user_id       UUID,
    requestor_name          VARCHAR(200),
    requestor_department    VARCHAR(100),
    requestor_phone         VARCHAR(50),

    -- Counters (denormalized for performance)
    attachment_count        INTEGER         NOT NULL DEFAULT 0,
    comment_count           INTEGER         NOT NULL DEFAULT 0,
    parts_count             INTEGER         NOT NULL DEFAULT 0,

    -- Flags
    is_guest_impacting      BOOLEAN         NOT NULL DEFAULT FALSE,
    requires_specialist     BOOLEAN         NOT NULL DEFAULT FALSE,
    has_safety_risk         BOOLEAN         NOT NULL DEFAULT FALSE,

    notes                   TEXT,
    internal_notes          TEXT,          -- Visible to TB team only, not client portal
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_wo_properties         FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_wo_locations          FOREIGN KEY (location_id)
                                        REFERENCES assets.locations(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_wo_assets             FOREIGN KEY (asset_id)
                                        REFERENCES assets.assets(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_wo_assigned_user      FOREIGN KEY (assigned_to_user_id)
                                        REFERENCES platform.users(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_wo_category           FOREIGN KEY (category_id)
                                        REFERENCES eng.work_order_categories(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_wo_parent             FOREIGN KEY (parent_work_order_id)
                                        REFERENCES eng.work_orders(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_wo_ref_property       UNIQUE (work_order_ref, property_id),
    CONSTRAINT chk_wo_quality_score     CHECK (quality_score BETWEEN 1 AND 5),
    CONSTRAINT chk_wo_duration          CHECK (
                                            estimated_duration_mins IS NULL
                                            OR estimated_duration_mins > 0
                                        )
) PARTITION BY RANGE (created_at);

-- ─── Work Order Partitions (Quarterly) ───────────────────────────
CREATE TABLE eng.work_orders_2025_q1
    PARTITION OF eng.work_orders
    FOR VALUES FROM ('2025-01-01') TO ('2025-04-01');

CREATE TABLE eng.work_orders_2025_q2
    PARTITION OF eng.work_orders
    FOR VALUES FROM ('2025-04-01') TO ('2025-07-01');

CREATE TABLE eng.work_orders_2025_q3
    PARTITION OF eng.work_orders
    FOR VALUES FROM ('2025-07-01') TO ('2025-10-01');

CREATE TABLE eng.work_orders_2025_q4
    PARTITION OF eng.work_orders
    FOR VALUES FROM ('2025-10-01') TO ('2026-01-01');

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_order_status_history
-- Complete status lifecycle record per work order
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_order_status_history (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id           UUID            NOT NULL,
    property_id             UUID            NOT NULL,  -- For RLS + partition
    from_status             eng.work_order_status,
    to_status               eng.work_order_status NOT NULL,
    changed_by_user_id      UUID            NOT NULL,
    changed_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    reason                  TEXT,
    duration_in_previous_status_mins INTEGER,  -- Calculated on insert

    CONSTRAINT fk_wosh_work_orders      FOREIGN KEY (work_order_id)
                                        REFERENCES eng.work_orders(id)
                                        ON DELETE CASCADE
) PARTITION BY RANGE (changed_at);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_order_checklist_templates
-- Reusable checklist templates linked to asset categories
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_order_checklist_templates (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID            NOT NULL,
    name                    VARCHAR(255)    NOT NULL,
    description             TEXT,
    asset_category_id       UUID,           -- NULL = universal template
    work_order_type         eng.work_order_type,
    version                 SMALLINT        NOT NULL DEFAULT 1,
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_wct_tenants           FOREIGN KEY (tenant_id)
                                        REFERENCES platform.tenants(id)
                                        ON DELETE CASCADE
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_order_checklist_items
-- Line items within a checklist template
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_order_checklist_items (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id             UUID            NOT NULL,
    parent_item_id          UUID,           -- For nested checklist groups
    item_text               TEXT            NOT NULL,
    item_type               VARCHAR(20)     NOT NULL DEFAULT 'checkbox',
    -- item_type: 'checkbox','text_input','number_input','photo_required','signature'
    is_mandatory            BOOLEAN         NOT NULL DEFAULT TRUE,
    sort_order              SMALLINT        NOT NULL DEFAULT 0,
    help_text               TEXT,
    expected_value          TEXT,           -- For automated pass/fail checks
    unit_of_measure         VARCHAR(30),

    CONSTRAINT fk_wcli_templates        FOREIGN KEY (template_id)
                                        REFERENCES eng.work_order_checklist_templates(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_wcli_parent           FOREIGN KEY (parent_item_id)
                                        REFERENCES eng.work_order_checklist_items(id)
                                        ON DELETE CASCADE,
    CONSTRAINT chk_wcli_type            CHECK (item_type IN (
                                            'checkbox','text_input','number_input',
                                            'photo_required','signature','rating'
                                        ))
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_order_checklist_responses
-- Engineer's completed checklist responses for a specific work order
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_order_checklist_responses (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id           UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    template_id             UUID            NOT NULL,
    checklist_item_id       UUID            NOT NULL,
    responded_by_user_id    UUID            NOT NULL,
    is_checked              BOOLEAN,                   -- For checkbox type
    text_response           TEXT,                      -- For text_input type
    number_response         DECIMAL(10,4),             -- For number_input type
    attachment_key          TEXT,                      -- For photo_required type
    is_pass                 BOOLEAN,                   -- Computed pass/fail
    responded_at            TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    notes                   TEXT,

    CONSTRAINT fk_wclr_work_orders      FOREIGN KEY (work_order_id)
                                        REFERENCES eng.work_orders(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_wclr_wo_item          UNIQUE (work_order_id, checklist_item_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_order_attachments
-- Photos and documents attached to work orders
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_order_attachments (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id           UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    attachment_type         VARCHAR(20)     NOT NULL DEFAULT 'photo',
    -- 'photo_before','photo_after','photo_progress','document','video'
    name                    VARCHAR(255),
    file_key                TEXT            NOT NULL,  -- Cloud storage key
    file_name               TEXT            NOT NULL,
    file_size_bytes         INTEGER,
    mime_type               VARCHAR(100),
    thumbnail_key           TEXT,                      -- Compressed preview key
    caption                 TEXT,
    uploaded_at             TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    uploaded_by_user_id     UUID            NOT NULL,
    deleted_at              TIMESTAMPTZ,

    CONSTRAINT fk_woa_work_orders       FOREIGN KEY (work_order_id)
                                        REFERENCES eng.work_orders(id)
                                        ON DELETE CASCADE,
    CONSTRAINT chk_woa_type             CHECK (attachment_type IN (
                                            'photo_before','photo_after',
                                            'photo_progress','document','video','other'
                                        ))
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_order_parts_used
-- Materials and parts consumed during work order execution
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_order_parts_used (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id           UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    part_name               VARCHAR(255)    NOT NULL,
    part_number             VARCHAR(100),
    part_description        TEXT,
    quantity_used           DECIMAL(10,3)   NOT NULL,
    unit_of_measure         VARCHAR(30)     NOT NULL,
    unit_cost               DECIMAL(10,2),
    total_cost              DECIMAL(12,2)
        GENERATED ALWAYS AS (quantity_used * COALESCE(unit_cost, 0)) STORED,
    supplier_id             UUID,           -- If sourced from known supplier
    purchase_order_id       UUID,           -- If linked to a PO
    recorded_at             TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    recorded_by_user_id     UUID            NOT NULL,

    CONSTRAINT fk_wopu_work_orders      FOREIGN KEY (work_order_id)
                                        REFERENCES eng.work_orders(id)
                                        ON DELETE CASCADE,
    CONSTRAINT chk_wopu_quantity        CHECK (quantity_used > 0)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: eng.work_order_comments
-- Communication thread within a work order
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE eng.work_order_comments (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id           UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    parent_comment_id       UUID,           -- For threaded replies
    author_user_id          UUID            NOT NULL,
    body                    TEXT            NOT NULL,
    is_internal             BOOLEAN         NOT NULL DEFAULT FALSE,
    -- is_internal: TRUE = visible to TB team only, not client portal
    attachment_key          TEXT,
    edited_at               TIMESTAMPTZ,
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_woc_work_orders       FOREIGN KEY (work_order_id)
                                        REFERENCES eng.work_orders(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_woc_parent_comment    FOREIGN KEY (parent_comment_id)
                                        REFERENCES eng.work_order_comments(id)
                                        ON DELETE CASCADE,
    CONSTRAINT chk_woc_body_not_empty   CHECK (length(trim(body)) > 0)
);
05.5 — Preventive Maintenance Schema
SQL

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: maint
-- Preventive maintenance schedules and compliance
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: maint.maintenance_schedules
-- Master schedule definition per asset category or specific asset
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE maint.maintenance_schedules (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    tenant_id               UUID            NOT NULL,
    name                    VARCHAR(255)    NOT NULL,
    description             TEXT,
    schedule_type           VARCHAR(30)     NOT NULL DEFAULT 'preventive',
    -- 'preventive','inspection','compliance','calibration'

    -- Scope: schedule applies to specific asset OR all assets of a category
    asset_id                UUID,           -- NULL = applies to category
    asset_category_id       UUID,           -- NULL if asset_id specified

    -- Schedule Frequency
    frequency               maint.schedule_frequency NOT NULL,
    custom_interval_days    INTEGER,        -- Used when frequency = 'custom'
    start_date              DATE            NOT NULL,
    end_date                DATE,           -- NULL = indefinite

    -- Execution Details
    estimated_duration_mins INTEGER,
    assigned_team           VARCHAR(100),
    assigned_user_id        UUID,
    checklist_template_id   UUID,           -- Links to eng.work_order_checklist_templates

    -- Regulatory / Compliance
    regulation_reference    VARCHAR(255),   -- External regulation or brand standard
    is_compliance_required  BOOLEAN         NOT NULL DEFAULT FALSE,
    compliance_authority    VARCHAR(150),

    -- Status
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    paused_at               TIMESTAMPTZ,
    paused_reason           TEXT,

    -- Counters (denormalized)
    total_tasks_generated   INTEGER         NOT NULL DEFAULT 0,
    total_tasks_completed   INTEGER         NOT NULL DEFAULT 0,
    last_completed_at       TIMESTAMPTZ,
    next_due_at             TIMESTAMPTZ,

    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_ms_properties         FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_ms_assets             FOREIGN KEY (asset_id)
                                        REFERENCES assets.assets(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_ms_categories         FOREIGN KEY (asset_category_id)
                                        REFERENCES assets.asset_categories(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT chk_ms_scope             CHECK (
                                            (asset_id IS NOT NULL AND asset_category_id IS NULL)
                                            OR
                                            (asset_id IS NULL AND asset_category_id IS NOT NULL)
                                        ),
    CONSTRAINT chk_ms_custom_interval   CHECK (
                                            frequency != 'custom'
                                            OR custom_interval_days > 0
                                        ),
    CONSTRAINT chk_ms_dates             CHECK (
                                            end_date IS NULL OR end_date > start_date
                                        )
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: maint.maintenance_tasks
-- Individual maintenance task instances (auto-generated from schedules)
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE maint.maintenance_tasks (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    schedule_id             UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    asset_id                UUID,
    task_ref                VARCHAR(30)     NOT NULL,  -- MT-2024-00341
    title                   VARCHAR(500)    NOT NULL,
    status                  maint.task_status NOT NULL DEFAULT 'scheduled',
    scheduled_date          DATE            NOT NULL,
    due_date                DATE            NOT NULL,
    due_datetime            TIMESTAMPTZ,   -- More precise due time
    started_at              TIMESTAMPTZ,
    completed_at            TIMESTAMPTZ,
    overdue_at              TIMESTAMPTZ,   -- When it became overdue

    -- Execution
    assigned_to_user_id     UUID,
    completed_by_user_id    UUID,
    work_order_id           UUID,          -- Created work order for this task
    actual_duration_mins    INTEGER,

    -- Results
    result                  VARCHAR(20),   -- 'pass','fail','partial','deferred'
    result_notes            TEXT,
    compliance_confirmed    BOOLEAN,

    -- Escalation
    overdue_alert_sent_at   TIMESTAMPTZ,
    escalated_at            TIMESTAMPTZ,

    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL DEFAULT '00000000-0000-0000-0000-000000000000',
    -- system user UUID for auto-generated tasks
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_mt_schedules          FOREIGN KEY (schedule_id)
                                        REFERENCES maint.maintenance_schedules(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_mt_assets             FOREIGN KEY (asset_id)
                                        REFERENCES assets.assets(id)
                                        ON DELETE SET NULL,
    CONSTRAINT fk_mt_work_orders        FOREIGN KEY (work_order_id)
                                        REFERENCES eng.work_orders(id)
                                        ON DELETE SET NULL,
    CONSTRAINT uq_mt_ref_property       UNIQUE (task_ref, property_id),
    CONSTRAINT chk_mt_result            CHECK (result IN (
                                            'pass','fail','partial','deferred',NULL
                                        ))
) PARTITION BY RANGE (scheduled_date);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: maint.maintenance_compliance_logs
-- Daily/monthly compliance rate snapshots per property
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE maint.maintenance_compliance_logs (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    snapshot_date           DATE            NOT NULL,
    snapshot_period         VARCHAR(10)     NOT NULL DEFAULT 'monthly', -- 'daily','weekly','monthly'
    tasks_scheduled         INTEGER         NOT NULL DEFAULT 0,
    tasks_completed_on_time INTEGER         NOT NULL DEFAULT 0,
    tasks_completed_late    INTEGER         NOT NULL DEFAULT 0,
    tasks_overdue           INTEGER         NOT NULL DEFAULT 0,
    tasks_skipped           INTEGER         NOT NULL DEFAULT 0,
    compliance_rate_pct     DECIMAL(5,2)
        GENERATED ALWAYS AS (
            CASE WHEN tasks_scheduled = 0 THEN NULL
            ELSE ROUND((tasks_completed_on_time::DECIMAL / tasks_scheduled) * 100, 2)
            END
        ) STORED,
    calculated_at           TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_mcl_properties        FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_mcl_property_period   UNIQUE (property_id, snapshot_date, snapshot_period)
);
05.6 — Supplier Schema
SQL

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: supplier
-- Supplier master data, qualification, and performance
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: supplier.suppliers
-- Master supplier record
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE supplier.suppliers (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID            NOT NULL,
    supplier_ref            VARCHAR(30)     NOT NULL,  -- SUP-2024-0089
    legal_name              VARCHAR(255)    NOT NULL,
    trading_name            VARCHAR(255),
    tax_registration_number VARCHAR(100),
    country_code            CHAR(2)         NOT NULL DEFAULT 'EG',
    city                    VARCHAR(100),
    address                 TEXT,
    website_url             TEXT,
    status                  supplier.supplier_status NOT NULL DEFAULT 'pending_application',
    tier                    supplier.supplier_tier NOT NULL DEFAULT 'provisional',

    -- Financial
    payment_terms_days      SMALLINT        NOT NULL DEFAULT 30,
    currency_code           CHAR(3)         NOT NULL DEFAULT 'EGP',
    credit_limit            DECIMAL(12,2),
    bank_account_verified   BOOLEAN         NOT NULL DEFAULT FALSE,

    -- Qualification
    qualified_at            TIMESTAMPTZ,
    qualified_by_user_id    UUID,
    last_qualification_review DATE,
    next_qualification_review DATE,

    -- Performance (denormalized for fast querying)
    total_orders            INTEGER         NOT NULL DEFAULT 0,
    total_orders_on_time    INTEGER         NOT NULL DEFAULT 0,
    average_quality_rating  DECIMAL(3,2),   -- 1.00 - 5.00
    overall_health_score    DECIMAL(5,2),   -- 0 - 100, AI-calculated
    health_score_updated_at TIMESTAMPTZ,

    -- Blocking
    suspended_at            TIMESTAMPTZ,
    suspended_reason        TEXT,
    suspended_by_user_id    UUID,

    notes                   TEXT,
    internal_notes          TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_suppliers_tenants     FOREIGN KEY (tenant_id)
                                        REFERENCES platform.tenants(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_suppliers_ref_tenant  UNIQUE (supplier_ref, tenant_id),
    CONSTRAINT chk_suppliers_rating     CHECK (
                                            average_quality_rating IS NULL
                                            OR average_quality_rating BETWEEN 1.0 AND 5.0
                                        ),
    CONSTRAINT chk_suppliers_health     CHECK (
                                            overall_health_score IS NULL
                                            OR overall_health_score BETWEEN 0 AND 100
                                        ),
    CONSTRAINT chk_suppliers_payment    CHECK (payment_terms_days BETWEEN 0 AND 180)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: supplier.supplier_contacts
-- Contact persons at supplier companies
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE supplier.supplier_contacts (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    supplier_id             UUID            NOT NULL,
    first_name              VARCHAR(100)    NOT NULL,
    last_name               VARCHAR(100)    NOT NULL,
    job_title               VARCHAR(150),
    email                   VARCHAR(320),
    phone                   VARCHAR(50),
    mobile                  VARCHAR(50),
    department              VARCHAR(100),
    is_primary_contact      BOOLEAN         NOT NULL DEFAULT FALSE,
    is_accounts_contact     BOOLEAN         NOT NULL DEFAULT FALSE,
    preferred_language      VARCHAR(10)     NOT NULL DEFAULT 'en',
    notes                   TEXT,
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_sc_suppliers          FOREIGN KEY (supplier_id)
                                        REFERENCES supplier.suppliers(id)
                                        ON DELETE CASCADE
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: supplier.supplier_documents
-- Compliance document vault per supplier
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE supplier.supplier_documents (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    supplier_id             UUID            NOT NULL,
    document_type           supplier.document_type NOT NULL,
    document_name           VARCHAR(255)    NOT NULL,
    document_number         VARCHAR(100),
    issuing_authority       VARCHAR(255),
    issue_date              DATE,
    expiry_date             DATE,
    file_key                TEXT            NOT NULL,
    file_name               TEXT            NOT NULL,
    file_size_bytes         INTEGER,
    mime_type               VARCHAR(100),
    is_verified             BOOLEAN         NOT NULL DEFAULT FALSE,
    verified_at             TIMESTAMPTZ,
    verified_by_user_id     UUID,
    expiry_alert_sent_60d   BOOLEAN         NOT NULL DEFAULT FALSE,
    expiry_alert_sent_30d   BOOLEAN         NOT NULL DEFAULT FALSE,
    expiry_alert_sent_7d    BOOLEAN         NOT NULL DEFAULT FALSE,
    notes                   TEXT,
    deleted_at              TIMESTAMPTZ,
    uploaded_at             TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    uploaded_by_user_id     UUID            NOT NULL,

    CONSTRAINT fk_sd_suppliers          FOREIGN KEY (supplier_id)
                                        REFERENCES supplier.suppliers(id)
                                        ON DELETE CASCADE,
    CONSTRAINT chk_sd_dates             CHECK (
                                            expiry_date IS NULL
                                            OR issue_date IS NULL
                                            OR expiry_date > issue_date
                                        )
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: supplier.supplier_categories
-- Category taxonomy (HVAC, Electrical, F&B, FF&E, etc.)
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE supplier.supplier_categories (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_category_id      UUID,
    name                    VARCHAR(150)    NOT NULL,
    code                    VARCHAR(30)     NOT NULL UNIQUE,
    description             TEXT,
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    sort_order              SMALLINT        NOT NULL DEFAULT 0,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_scat_parent           FOREIGN KEY (parent_category_id)
                                        REFERENCES supplier.supplier_categories(id)
                                        ON DELETE RESTRICT
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: supplier.supplier_category_assignments
-- Many-to-many: Supplier ↔ Category
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE supplier.supplier_category_assignments (
    supplier_id             UUID            NOT NULL,
    category_id             UUID            NOT NULL,
    is_primary_category     BOOLEAN         NOT NULL DEFAULT FALSE,
    assigned_at             TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    assigned_by             UUID            NOT NULL,

    CONSTRAINT pk_sca                   PRIMARY KEY (supplier_id, category_id),
    CONSTRAINT fk_sca_suppliers         FOREIGN KEY (supplier_id)
                                        REFERENCES supplier.suppliers(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_sca_categories        FOREIGN KEY (category_id)
                                        REFERENCES supplier.supplier_categories(id)
                                        ON DELETE CASCADE
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: supplier.supplier_performance_ratings
-- Per-purchase-order performance rating
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE supplier.supplier_performance_ratings (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    supplier_id             UUID            NOT NULL,
    purchase_order_id       UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    rated_by_user_id        UUID            NOT NULL,
    rated_at                TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    -- Rating Dimensions (1=Very Poor, 5=Excellent)
    delivery_on_time        BOOLEAN         NOT NULL,
    delivery_complete       BOOLEAN         NOT NULL,  -- All items delivered
    quantity_accuracy_pct   DECIMAL(5,2)    NOT NULL DEFAULT 100, -- % correct
    quality_rating          SMALLINT        NOT NULL,  -- 1-5
    communication_rating    SMALLINT,                  -- 1-5
    documentation_rating    SMALLINT,                  -- 1-5 (invoice accuracy, paperwork)

    -- Computed composite
    composite_score         DECIMAL(4,2)
        GENERATED ALWAYS AS (
            ROUND(
                (quality_rating * 0.40 +
                 CASE WHEN delivery_on_time THEN 5.0 ELSE 1.0 END * 0.30 +
                 CASE WHEN delivery_complete THEN 5.0 ELSE 2.0 END * 0.20 +
                 COALESCE(communication_rating, 3) * 0.10),
                2
            )
        ) STORED,

    notes                   TEXT,
    deleted_at              TIMESTAMPTZ,

    CONSTRAINT fk_spr_suppliers         FOREIGN KEY (supplier_id)
                                        REFERENCES supplier.suppliers(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_spr_po_supplier       UNIQUE (purchase_order_id, supplier_id),
    CONSTRAINT chk_spr_quality          CHECK (quality_rating BETWEEN 1 AND 5),
    CONSTRAINT chk_spr_communication    CHECK (
                                            communication_rating IS NULL
                                            OR communication_rating BETWEEN 1 AND 5
                                        ),
    CONSTRAINT chk_spr_documentation    CHECK (
                                            documentation_rating IS NULL
                                            OR documentation_rating BETWEEN 1 AND 5
                                        ),
    CONSTRAINT chk_spr_quantity_pct     CHECK (quantity_accuracy_pct BETWEEN 0 AND 100)
);
05.7 — Procurement Schema
SQL

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: proc
-- Full procurement lifecycle: Requisition → PO → Delivery → Invoice
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.budget_codes
-- Budget classification taxonomy
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.budget_codes (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    code                    VARCHAR(30)     NOT NULL,  -- e.g. "ENG-MAINT", "FB-CHEM"
    name                    VARCHAR(150)    NOT NULL,
    description             TEXT,
    department              VARCHAR(100),
    parent_budget_code_id   UUID,
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_bc_properties         FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_bc_code_property      UNIQUE (code, property_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.spend_budgets
-- Budget allocations per period per budget code
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.spend_budgets (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    budget_code_id          UUID            NOT NULL,
    fiscal_year             SMALLINT        NOT NULL,
    fiscal_month            SMALLINT,       -- NULL = annual budget
    budgeted_amount         DECIMAL(14,2)   NOT NULL,
    currency_code           CHAR(3)         NOT NULL DEFAULT 'EGP',
    committed_amount        DECIMAL(14,2)   NOT NULL DEFAULT 0, -- Open POs
    actual_spent_amount     DECIMAL(14,2)   NOT NULL DEFAULT 0, -- Invoiced
    notes                   TEXT,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_sb_properties         FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_sb_budget_codes       FOREIGN KEY (budget_code_id)
                                        REFERENCES proc.budget_codes(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_sb_budget_period      UNIQUE (property_id, budget_code_id, fiscal_year, fiscal_month),
    CONSTRAINT chk_sb_month             CHECK (fiscal_month BETWEEN 1 AND 12),
    CONSTRAINT chk_sb_amounts           CHECK (
                                            budgeted_amount >= 0
                                            AND committed_amount >= 0
                                            AND actual_spent_amount >= 0
                                        )
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.purchase_requisitions
-- Purchase request header
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.purchase_requisitions (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    tenant_id               UUID            NOT NULL,
    requisition_ref         VARCHAR(30)     NOT NULL,  -- PR-2024-01234
    title                   VARCHAR(500)    NOT NULL,
    description             TEXT,
    status                  proc.requisition_status NOT NULL DEFAULT 'draft',
    requested_by_user_id    UUID            NOT NULL,
    requested_for_date      DATE            NOT NULL,
    required_delivery_date  DATE,
    budget_code_id          UUID,
    estimated_total         DECIMAL(14,2),
    currency_code           CHAR(3)         NOT NULL DEFAULT 'EGP',

    -- Linkages
    work_order_id           UUID,          -- Engineering requisition
    project_id              UUID,          -- Project requisition
    maintenance_task_id     UUID,          -- Maintenance requisition
    justification           TEXT           NOT NULL,

    -- Approval
    workflow_instance_id    UUID,          -- Links to workflow engine
    approval_deadline       TIMESTAMPTZ,
    approved_at             TIMESTAMPTZ,
    approved_by_user_id     UUID,
    rejected_at             TIMESTAMPTZ,
    rejected_by_user_id     UUID,
    rejection_reason        TEXT,

    -- Conversion
    converted_to_rfq_id     UUID,
    converted_to_po_id      UUID,
    converted_at            TIMESTAMPTZ,

    urgency_level           VARCHAR(15)     NOT NULL DEFAULT 'normal',
    -- 'critical','urgent','normal','low_priority'

    notes                   TEXT,
    internal_notes          TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_pr_properties         FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_pr_budget_codes       FOREIGN KEY (budget_code_id)
                                        REFERENCES proc.budget_codes(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_pr_ref_property       UNIQUE (requisition_ref, property_id),
    CONSTRAINT chk_pr_urgency           CHECK (urgency_level IN (
                                            'critical','urgent','normal','low_priority'
                                        ))
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.purchase_requisition_items
-- Line items within a purchase requisition
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.purchase_requisition_items (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    requisition_id          UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    line_number             SMALLINT        NOT NULL,
    item_description        TEXT            NOT NULL,
    item_code               VARCHAR(100),
    category_id             UUID,           -- supplier.supplier_categories
    quantity                DECIMAL(10,3)   NOT NULL,
    unit_of_measure         VARCHAR(30)     NOT NULL,
    estimated_unit_price    DECIMAL(12,2),
    estimated_total
        DECIMAL(14,2) GENERATED ALWAYS AS
            (quantity * COALESCE(estimated_unit_price, 0)) STORED,
    specifications          TEXT,
    preferred_supplier_id   UUID,           -- Optional preference
    attachment_key          TEXT,           -- Spec sheet or image

    CONSTRAINT fk_pri_requisitions      FOREIGN KEY (requisition_id)
                                        REFERENCES proc.purchase_requisitions(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_pri_line_req          UNIQUE (requisition_id, line_number),
    CONSTRAINT chk_pri_quantity         CHECK (quantity > 0)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.purchase_orders
-- Purchase order header — the binding commitment to a supplier
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.purchase_orders (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    tenant_id               UUID            NOT NULL,
    supplier_id             UUID            NOT NULL,
    po_ref                  VARCHAR(30)     NOT NULL,  -- PO-2024-00891
    title                   VARCHAR(500)    NOT NULL,
    status                  proc.purchase_order_status NOT NULL DEFAULT 'draft',

    -- Source
    requisition_id          UUID,
    rfq_id                  UUID,
    quote_id                UUID,

    -- Financials
    subtotal_amount         DECIMAL(14,2)   NOT NULL DEFAULT 0,
    tax_amount              DECIMAL(14,2)   NOT NULL DEFAULT 0,
    discount_amount         DECIMAL(14,2)   NOT NULL DEFAULT 0,
    total_amount            DECIMAL(14,2)
        GENERATED ALWAYS AS
            (subtotal_amount + tax_amount - discount_amount) STORED,
    currency_code           CHAR(3)         NOT NULL DEFAULT 'EGP',
    budget_code_id          UUID,

    -- Delivery
    delivery_address        TEXT,
    requested_delivery_date DATE            NOT NULL,
    expected_delivery_date  DATE,
    actual_delivery_date    DATE,

    -- Terms
    payment_terms_days      SMALLINT        NOT NULL DEFAULT 30,
    payment_terms_note      TEXT,
    incoterms               VARCHAR(10),

    -- Supplier Acknowledgment
    acknowledged_at         TIMESTAMPTZ,
    acknowledged_by_contact VARCHAR(255),   -- Supplier contact name

    -- Tracking
    issued_at               TIMESTAMPTZ,
    issued_by_user_id       UUID,
    approved_at             TIMESTAMPTZ,
    approved_by_user_id     UUID,

    -- Invoice Matching
    invoiced_amount         DECIMAL(14,2)   NOT NULL DEFAULT 0,
    matched_at              TIMESTAMPTZ,

    notes                   TEXT,
    supplier_notes          TEXT,           -- Notes visible to supplier
    internal_notes          TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_po_properties         FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_po_suppliers          FOREIGN KEY (supplier_id)
                                        REFERENCES supplier.suppliers(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_po_budget_codes       FOREIGN KEY (budget_code_id)
                                        REFERENCES proc.budget_codes(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_po_ref_property       UNIQUE (po_ref, property_id),
    CONSTRAINT chk_po_amounts           CHECK (
                                            subtotal_amount >= 0
                                            AND tax_amount >= 0
                                            AND discount_amount >= 0
                                        )
) PARTITION BY RANGE (created_at);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.purchase_order_items
-- Line items within a purchase order
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.purchase_order_items (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    purchase_order_id       UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    line_number             SMALLINT        NOT NULL,
    item_description        TEXT            NOT NULL,
    item_code               VARCHAR(100),
    quantity_ordered        DECIMAL(10,3)   NOT NULL,
    quantity_delivered      DECIMAL(10,3)   NOT NULL DEFAULT 0,
    quantity_invoiced       DECIMAL(10,3)   NOT NULL DEFAULT 0,
    unit_of_measure         VARCHAR(30)     NOT NULL,
    unit_price              DECIMAL(12,4)   NOT NULL,
    tax_rate_pct            DECIMAL(5,2)    NOT NULL DEFAULT 0,
    discount_pct            DECIMAL(5,2)    NOT NULL DEFAULT 0,
    line_total
        DECIMAL(14,2) GENERATED ALWAYS AS
            (quantity_ordered * unit_price *
             (1 - discount_pct/100) *
             (1 + tax_rate_pct/100)) STORED,
    specifications          TEXT,
    is_fully_delivered      BOOLEAN
        GENERATED ALWAYS AS
            (quantity_delivered >= quantity_ordered) STORED,

    CONSTRAINT fk_poi_purchase_orders   FOREIGN KEY (purchase_order_id)
                                        REFERENCES proc.purchase_orders(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_poi_line_po           UNIQUE (purchase_order_id, line_number),
    CONSTRAINT chk_poi_quantities       CHECK (
                                            quantity_ordered > 0
                                            AND quantity_delivered >= 0
                                            AND quantity_invoiced >= 0
                                        ),
    CONSTRAINT chk_poi_rates            CHECK (
                                            tax_rate_pct BETWEEN 0 AND 100
                                            AND discount_pct BETWEEN 0 AND 100
                                        )
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.delivery_confirmations
-- Physical delivery receipt record
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.delivery_confirmations (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    purchase_order_id       UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    delivery_ref            VARCHAR(30)     NOT NULL,  -- DEL-2024-00445
    delivery_date           DATE            NOT NULL,
    received_by_user_id     UUID            NOT NULL,
    supplier_delivery_note  VARCHAR(100),
    is_complete_delivery    BOOLEAN         NOT NULL DEFAULT FALSE,
    delivery_condition      VARCHAR(20)     NOT NULL DEFAULT 'good',
    -- 'good','damaged','partial','incorrect'
    notes                   TEXT,
    signature_key           TEXT,           -- Digital signature image key
    delivery_photo_key      TEXT,           -- Photo of delivery
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_dc_purchase_orders    FOREIGN KEY (purchase_order_id)
                                        REFERENCES proc.purchase_orders(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_dc_ref_property       UNIQUE (delivery_ref, property_id),
    CONSTRAINT chk_dc_condition         CHECK (delivery_condition IN (
                                            'good','damaged','partial','incorrect','refused'
                                        ))
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.delivery_confirmation_items
-- Line-level delivery confirmation
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.delivery_confirmation_items (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    delivery_confirmation_id UUID           NOT NULL,
    po_item_id              UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    quantity_received       DECIMAL(10,3)   NOT NULL,
    is_accepted             BOOLEAN         NOT NULL DEFAULT TRUE,
    rejection_reason        TEXT,

    CONSTRAINT fk_dci_delivery_conf     FOREIGN KEY (delivery_confirmation_id)
                                        REFERENCES proc.delivery_confirmations(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_dci_po_items          FOREIGN KEY (po_item_id)
                                        REFERENCES proc.purchase_order_items(id)
                                        ON DELETE CASCADE,
    CONSTRAINT chk_dci_quantity         CHECK (quantity_received >= 0)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.supplier_invoices
-- Invoice received from supplier
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.supplier_invoices (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    supplier_id             UUID            NOT NULL,
    purchase_order_id       UUID,           -- May cover multiple POs
    invoice_ref             VARCHAR(30)     NOT NULL,  -- INV-2024-00892
    supplier_invoice_number VARCHAR(100)    NOT NULL,  -- As printed on supplier's invoice
    invoice_date            DATE            NOT NULL,
    due_date                DATE,
    status                  proc.invoice_status NOT NULL DEFAULT 'received',
    subtotal_amount         DECIMAL(14,2)   NOT NULL,
    tax_amount              DECIMAL(14,2)   NOT NULL DEFAULT 0,
    total_amount            DECIMAL(14,2)   NOT NULL,
    currency_code           CHAR(3)         NOT NULL DEFAULT 'EGP',

    -- Three-Way Match
    match_result            proc.three_way_match_result,
    match_performed_at      TIMESTAMPTZ,
    match_performed_by      UUID,
    variance_amount         DECIMAL(12,2),  -- Difference from PO total
    variance_pct            DECIMAL(5,2),

    -- Approval
    approved_at             TIMESTAMPTZ,
    approved_by_user_id     UUID,
    rejected_at             TIMESTAMPTZ,
    rejection_reason        TEXT,

    -- Payment
    payment_reference       VARCHAR(100),
    paid_at                 TIMESTAMPTZ,
    paid_by_user_id         UUID,

    file_key                TEXT,           -- Scanned invoice PDF
    notes                   TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_si_properties         FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_si_suppliers          FOREIGN KEY (supplier_id)
                                        REFERENCES supplier.suppliers(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT fk_si_purchase_orders    FOREIGN KEY (purchase_order_id)
                                        REFERENCES proc.purchase_orders(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_si_ref_property       UNIQUE (invoice_ref, property_id),
    CONSTRAINT chk_si_amounts           CHECK (
                                            subtotal_amount >= 0
                                            AND tax_amount >= 0
                                            AND total_amount >= 0
                                        )
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.three_way_match_results
-- Detailed record of every three-way match event
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.three_way_match_results (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id              UUID            NOT NULL,
    purchase_order_id       UUID            NOT NULL,
    delivery_confirmation_id UUID,
    property_id             UUID            NOT NULL,
    matched_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    matched_by              VARCHAR(20)     NOT NULL DEFAULT 'system',
    -- 'system' = automated, 'manual' = human override

    po_quantity             DECIMAL(10,3)   NOT NULL,
    delivered_quantity      DECIMAL(10,3)   NOT NULL,
    invoiced_quantity       DECIMAL(10,3)   NOT NULL,
    po_unit_price           DECIMAL(12,4)   NOT NULL,
    invoiced_unit_price     DECIMAL(12,4)   NOT NULL,
    po_total                DECIMAL(14,2)   NOT NULL,
    invoice_total           DECIMAL(14,2)   NOT NULL,

    quantity_variance       DECIMAL(10,3)
        GENERATED ALWAYS AS (invoiced_quantity - delivered_quantity) STORED,
    price_variance          DECIMAL(12,4)
        GENERATED ALWAYS AS (invoiced_unit_price - po_unit_price) STORED,
    price_variance_pct      DECIMAL(7,4)
        GENERATED ALWAYS AS (
            CASE WHEN po_unit_price = 0 THEN NULL
            ELSE ((invoiced_unit_price - po_unit_price) / po_unit_price) * 100
            END
        ) STORED,

    result                  proc.three_way_match_result NOT NULL,
    override_approved_by    UUID,
    override_reason         TEXT,
    notes                   TEXT,

    CONSTRAINT fk_twm_invoices          FOREIGN KEY (invoice_id)
                                        REFERENCES proc.supplier_invoices(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_twm_purchase_orders   FOREIGN KEY (purchase_order_id)
                                        REFERENCES proc.purchase_orders(id)
                                        ON DELETE CASCADE
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.rfq_requests
-- Request for Quotation header
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.rfq_requests (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    rfq_ref                 VARCHAR(30)     NOT NULL,  -- RFQ-2024-00231
    title                   VARCHAR(500)    NOT NULL,
    description             TEXT,
    status                  proc.rfq_status NOT NULL DEFAULT 'draft',
    requisition_id          UUID,
    issued_at               TIMESTAMPTZ,
    response_deadline       TIMESTAMPTZ     NOT NULL,
    awarded_to_supplier_id  UUID,
    awarded_at              TIMESTAMPTZ,
    awarded_by_user_id      UUID,
    notes                   TEXT,
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_rfq_properties        FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_rfq_ref_property      UNIQUE (rfq_ref, property_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proc.rfq_supplier_quotes
-- Individual supplier response to an RFQ
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.rfq_supplier_quotes (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    rfq_id                  UUID            NOT NULL,
    supplier_id             UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    quote_ref               VARCHAR(30)     NOT NULL,
    status                  VARCHAR(20)     NOT NULL DEFAULT 'received',
    -- 'pending','received','under_review','selected','rejected','expired'
    submitted_at            TIMESTAMPTZ,
    valid_until             DATE,
    subtotal_amount         DECIMAL(14,2),
    tax_amount              DECIMAL(14,2)   DEFAULT 0,
    total_amount            DECIMAL(14,2),
    currency_code           CHAR(3)         NOT NULL DEFAULT 'EGP',
    delivery_lead_days      SMALLINT,
    payment_terms_days      SMALLINT,
    notes                   TEXT,
    attachment_key          TEXT,           -- Quote document PDF
    is_selected             BOOLEAN         NOT NULL DEFAULT FALSE,
    selected_at             TIMESTAMPTZ,
    selected_by_user_id     UUID,
    selection_notes         TEXT,
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_rsq_rfq               FOREIGN KEY (rfq_id)
                                        REFERENCES proc.rfq_requests(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_rsq_suppliers         FOREIGN KEY (supplier_id)
                                        REFERENCES supplier.suppliers(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_rsq_quote_ref         UNIQUE (quote_ref, property_id)
);
05.8 — Project Management Schema
SQL

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: proj
-- Project management, milestones, budgets, snag lists
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proj.projects
-- Project header record
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proj.projects (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    tenant_id               UUID            NOT NULL,
    project_ref             VARCHAR(30)     NOT NULL,  -- PRJ-2024-0012
    name                    VARCHAR(500)    NOT NULL,
    description             TEXT,
    project_type            VARCHAR(50)     NOT NULL,
    -- 'renovation','capex','pre_opening','infrastructure','compliance',
    -- 'ff_and_e','landscape','technology'
    status                  proj.project_status NOT NULL DEFAULT 'planning',

    -- Team
    project_manager_user_id UUID            NOT NULL,
    client_contact_user_id  UUID,           -- Hotel GM or designated contact

    -- Timeline
    planned_start_date      DATE            NOT NULL,
    planned_end_date        DATE            NOT NULL,
    actual_start_date       DATE,
    actual_end_date         DATE,
    forecast_end_date       DATE,

    -- Budget
    budget_amount           DECIMAL(14,2)   NOT NULL,
    budget_currency         CHAR(3)         NOT NULL DEFAULT 'EGP',
    committed_amount        DECIMAL(14,2)   NOT NULL DEFAULT 0,
    actual_spent_amount     DECIMAL(14,2)   NOT NULL DEFAULT 0,
    forecast_total_cost     DECIMAL(14,2),

    -- Progress
    progress_pct            SMALLINT        NOT NULL DEFAULT 0,
    -- 0-100, manually updated or calculated

    -- Priority & Risk
    priority                VARCHAR(15)     NOT NULL DEFAULT 'medium',
    overall_risk_rating     VARCHAR(10)     DEFAULT 'low',

    notes                   TEXT,
    internal_notes          TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_proj_properties       FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT uq_proj_ref_property     UNIQUE (project_ref, property_id),
    CONSTRAINT chk_proj_dates           CHECK (planned_end_date >= planned_start_date),
    CONSTRAINT chk_proj_progress        CHECK (progress_pct BETWEEN 0 AND 100),
    CONSTRAINT chk_proj_budget          CHECK (budget_amount >= 0),
    CONSTRAINT chk_proj_type            CHECK (project_type IN (
                                            'renovation','capex','pre_opening',
                                            'infrastructure','compliance',
                                            'ff_and_e','landscape','technology','other'
                                        ))
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proj.project_milestones
-- Milestone definitions within a project
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proj.project_milestones (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id              UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    parent_milestone_id     UUID,
    name                    VARCHAR(255)    NOT NULL,
    description             TEXT,
    status                  proj.milestone_status NOT NULL DEFAULT 'not_started',
    planned_start_date      DATE,
    planned_end_date        DATE            NOT NULL,
    actual_start_date       DATE,
    actual_end_date         DATE,
    owner_user_id           UUID,
    progress_pct            SMALLINT        NOT NULL DEFAULT 0,
    budget_allocation       DECIMAL(14,2),
    actual_cost             DECIMAL(14,2)   NOT NULL DEFAULT 0,
    sort_order              SMALLINT        NOT NULL DEFAULT 0,
    is_critical_path        BOOLEAN         NOT NULL DEFAULT FALSE,
    completion_evidence_key TEXT,           -- Document or photo proving completion
    notes                   TEXT,
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_pm_projects           FOREIGN KEY (project_id)
                                        REFERENCES proj.projects(id)
                                        ON DELETE CASCADE,
    CONSTRAINT fk_pm_parent             FOREIGN KEY (parent_milestone_id)
                                        REFERENCES proj.project_milestones(id)
                                        ON DELETE RESTRICT,
    CONSTRAINT chk_pm_progress          CHECK (progress_pct BETWEEN 0 AND 100),
    CONSTRAINT chk_pm_dates             CHECK (
                                            planned_start_date IS NULL
                                            OR planned_end_date >= planned_start_date
                                        )
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proj.project_issues
-- Issues and risks register per project
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proj.project_issues (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id              UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    issue_ref               VARCHAR(20)     NOT NULL,  -- ISS-042
    issue_type              VARCHAR(15)     NOT NULL DEFAULT 'issue',
    -- 'issue','risk','change_request','blocker'
    title                   VARCHAR(500)    NOT NULL,
    description             TEXT,
    severity                proj.issue_severity NOT NULL DEFAULT 'medium',
    status                  VARCHAR(20)     NOT NULL DEFAULT 'open',
    -- 'open','in_progress','resolved','closed','deferred'
    raised_by_user_id       UUID            NOT NULL,
    assigned_to_user_id     UUID,
    raised_at               TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    due_by                  DATE,
    resolved_at             TIMESTAMPTZ,
    resolution_notes        TEXT,
    impact_on_budget        DECIMAL(12,2),
    impact_on_timeline_days SMALLINT,
    milestone_id            UUID,
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_pi_projects           FOREIGN KEY (project_id)
                                        REFERENCES proj.projects(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_pi_ref_project        UNIQUE (issue_ref, project_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proj.project_snag_items
-- Pre-handover punch list / snag list
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proj.project_snag_items (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id              UUID            NOT NULL,
    milestone_id            UUID,
    property_id             UUID            NOT NULL,
    snag_ref                VARCHAR(20)     NOT NULL,
    location_id             UUID,
    description             TEXT            NOT NULL,
    status                  VARCHAR(20)     NOT NULL DEFAULT 'open',
    -- 'open','in_progress','rectified','accepted','rejected'
    priority                VARCHAR(10)     NOT NULL DEFAULT 'medium',
    responsible_contractor  VARCHAR(255),
    raised_at               TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    raised_by_user_id       UUID            NOT NULL,
    due_by                  DATE,
    rectified_at            TIMESTAMPTZ,
    accepted_at             TIMESTAMPTZ,
    accepted_by_user_id     UUID,
    before_photo_key        TEXT,
    after_photo_key         TEXT,
    notes                   TEXT,
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_psi_projects          FOREIGN KEY (project_id)
                                        REFERENCES proj.projects(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_psi_ref_project       UNIQUE (snag_ref, project_id)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: proj.project_progress_logs
-- Daily progress journal entries
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proj.project_progress_logs (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id              UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    milestone_id            UUID,
    log_date                DATE            NOT NULL,
    narrative               TEXT            NOT NULL,
    weather_conditions      VARCHAR(50),
    workers_on_site         SMALLINT,
    work_completed_today    TEXT,
    blockers                TEXT,
    planned_tomorrow        TEXT,
    overall_sentiment       VARCHAR(10)     DEFAULT 'on_track',
    -- 'on_track','at_risk','delayed','ahead'
    photo_keys              TEXT[],         -- Array of cloud storage keys
    logged_by_user_id       UUID            NOT NULL,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_ppl_projects          FOREIGN KEY (project_id)
                                        REFERENCES proj.projects(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_ppl_project_date      UNIQUE (project_id, log_date, milestone_id)
);
05.9 — Workflow, Notification & Intelligence Schemas
SQL

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: workflow
-- Workflow engine — approval chains and process orchestration
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: workflow.workflow_definitions
-- Reusable workflow template definitions
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE workflow.workflow_definitions (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID            NOT NULL,
    name                    VARCHAR(255)    NOT NULL,
    code                    VARCHAR(50)     NOT NULL,
    -- e.g. 'procurement_approval','work_order_escalation','supplier_qualification'
    entity_type             VARCHAR(100)    NOT NULL,
    -- The entity type this workflow applies to: 'purchase_requisition', etc.
    description             TEXT,
    version                 SMALLINT        NOT NULL DEFAULT 1,
    is_active               BOOLEAN         NOT NULL DEFAULT TRUE,
    config                  JSONB           NOT NULL DEFAULT '{}',
    -- Stores step configuration, value thresholds, escalation rules
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    created_by              UUID            NOT NULL,
    updated_by              UUID            NOT NULL,

    CONSTRAINT fk_wd_tenants            FOREIGN KEY (tenant_id)
                                        REFERENCES platform.tenants(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_wd_code_tenant        UNIQUE (code, tenant_id, version)
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: workflow.workflow_instances
-- Active workflow execution per entity
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE workflow.workflow_instances (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    definition_id           UUID            NOT NULL,
    entity_type             VARCHAR(100)    NOT NULL,
    entity_id               UUID            NOT NULL,  -- ID of the entity being processed
    property_id             UUID,
    tenant_id               UUID            NOT NULL,
    status                  VARCHAR(20)     NOT NULL DEFAULT 'active',
    -- 'active','completed','cancelled','failed','expired'
    current_step_number     SMALLINT        NOT NULL DEFAULT 1,
    started_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    completed_at            TIMESTAMPTZ,
    cancelled_at            TIMESTAMPTZ,
    expired_at              TIMESTAMPTZ,
    outcome                 VARCHAR(20),    -- 'approved','rejected','auto_approved'
    outcome_reason          TEXT,
    metadata                JSONB           NOT NULL DEFAULT '{}',

    CONSTRAINT fk_wi_definitions        FOREIGN KEY (definition_id)
                                        REFERENCES workflow.workflow_definitions(id)
                                        ON DELETE RESTRICT
);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: workflow.approval_requests
-- Individual approval task within a workflow instance
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE workflow.approval_requests (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_instance_id    UUID            NOT NULL,
    step_number             SMALLINT        NOT NULL,
    step_name               VARCHAR(150)    NOT NULL,
    assigned_to_user_id     UUID            NOT NULL,
    assigned_at             TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    due_at                  TIMESTAMPTZ,
    status                  workflow.approval_status NOT NULL DEFAULT 'pending',
    decided_at              TIMESTAMPTZ,
    decided_by_user_id      UUID,
    decision_reason         TEXT,
    delegated_to_user_id    UUID,
    escalated_to_user_id    UUID,
    reminder_sent_at        TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_ar_workflow_instances FOREIGN KEY (workflow_instance_id)
                                        REFERENCES workflow.workflow_instances(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_ar_instance_step      UNIQUE (workflow_instance_id, step_number)
);

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: notify
-- Notification management and communication threads
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: notify.notifications
-- Notification records
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE notify.notifications (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID            NOT NULL,
    property_id             UUID,
    recipient_user_id       UUID            NOT NULL,
    notification_type       VARCHAR(100)    NOT NULL,
    -- e.g. 'work_order.assigned','sla.breached','po.approved','maint.overdue'
    priority                notify.notification_priority NOT NULL DEFAULT 'medium',
    title                   VARCHAR(255)    NOT NULL,
    body                    TEXT            NOT NULL,
    entity_type             VARCHAR(100),   -- Linked entity type
    entity_id               UUID,           -- Linked entity ID (for deep-link)
    deep_link_url           TEXT,           -- App/web URL to open
    is_read                 BOOLEAN         NOT NULL DEFAULT FALSE,
    read_at                 TIMESTAMPTZ,
    is_actioned             BOOLEAN         NOT NULL DEFAULT FALSE,
    actioned_at             TIMESTAMPTZ,
    expires_at              TIMESTAMPTZ,
    data                    JSONB           NOT NULL DEFAULT '{}',
    -- Additional context data for rich notifications
    deleted_at              TIMESTAMPTZ,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_notif_users           FOREIGN KEY (recipient_user_id)
                                        REFERENCES platform.users(id)
                                        ON DELETE CASCADE
) PARTITION BY RANGE (created_at);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: notify.notification_deliveries
-- Per-channel delivery tracking
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE notify.notification_deliveries (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_id         UUID            NOT NULL,
    channel                 notify.notification_channel NOT NULL,
    status                  notify.delivery_status NOT NULL DEFAULT 'pending',
    sent_at                 TIMESTAMPTZ,
    delivered_at            TIMESTAMPTZ,
    failed_at               TIMESTAMPTZ,
    failure_reason          TEXT,
    retry_count             SMALLINT        NOT NULL DEFAULT 0,
    external_message_id     TEXT,           -- ID from FCM, SES, etc.
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_nd_notifications      FOREIGN KEY (notification_id)
                                        REFERENCES notify.notifications(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_nd_notif_channel      UNIQUE (notification_id, channel)
);

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: intel
-- Operational intelligence and reporting
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: intel.kpi_snapshots
-- Daily KPI captures per property
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE intel.kpi_snapshots (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    snapshot_date           DATE            NOT NULL,
    snapshot_hour           SMALLINT,       -- NULL = daily; 0-23 for hourly snapshots

    -- Engineering KPIs
    work_orders_created     INTEGER         NOT NULL DEFAULT 0,
    work_orders_closed      INTEGER         NOT NULL DEFAULT 0,
    work_orders_overdue     INTEGER         NOT NULL DEFAULT 0,
    avg_resolution_time_mins DECIMAL(10,2),
    sla_compliance_rate_pct  DECIMAL(5,2),

    -- Maintenance KPIs
    pm_tasks_scheduled      INTEGER         NOT NULL DEFAULT 0,
    pm_tasks_completed      INTEGER         NOT NULL DEFAULT 0,
    pm_compliance_rate_pct  DECIMAL(5,2),
    assets_critical_status  INTEGER         NOT NULL DEFAULT 0,

    -- Procurement KPIs
    requisitions_submitted  INTEGER         NOT NULL DEFAULT 0,
    requisitions_approved   INTEGER         NOT NULL DEFAULT 0,
    pos_issued              INTEGER         NOT NULL DEFAULT 0,
    pos_delivered           INTEGER         NOT NULL DEFAULT 0,
    spend_amount            DECIMAL(14,2)   NOT NULL DEFAULT 0,
    avg_po_processing_days  DECIMAL(5,2),

    -- Supplier KPIs
    supplier_on_time_rate_pct DECIMAL(5,2),
    avg_supplier_quality_score DECIMAL(4,2),

    calculated_at           TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_kpi_properties        FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_kpi_property_date     UNIQUE (property_id, snapshot_date, snapshot_hour)
) PARTITION BY RANGE (snapshot_date);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: intel.operational_health_scores
-- Composite operational health score per property
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE intel.operational_health_scores (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    score_date              DATE            NOT NULL,
    overall_score           DECIMAL(5,2)    NOT NULL,  -- 0-100
    engineering_score       DECIMAL(5,2),
    maintenance_score       DECIMAL(5,2),
    procurement_score       DECIMAL(5,2),
    supplier_score          DECIMAL(5,2),
    score_breakdown         JSONB           NOT NULL DEFAULT '{}',
    -- Detailed component weights and values
    trend                   VARCHAR(10)     DEFAULT 'stable',
    -- 'improving','declining','stable'
    calculated_at           TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_ohs_properties        FOREIGN KEY (property_id)
                                        REFERENCES platform.properties(id)
                                        ON DELETE CASCADE,
    CONSTRAINT uq_ohs_property_date     UNIQUE (property_id, score_date),
    CONSTRAINT chk_ohs_scores           CHECK (
                                            overall_score BETWEEN 0 AND 100
                                        )
) PARTITION BY RANGE (score_date);

-- ─────────────────────────────────────────────────────────────────
-- TABLE: intel.generated_reports
-- Log of all generated reports
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE intel.generated_reports (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID,           -- NULL = portfolio-level report
    tenant_id               UUID            NOT NULL,
    report_type             VARCHAR(50)     NOT NULL,
    -- 'weekly_summary','monthly_operational','project_status',
    -- 'procurement_spend','maintenance_compliance','supplier_performance'
    report_name             VARCHAR(255)    NOT NULL,
    period_start            DATE,
    period_end              DATE,
    generated_by            VARCHAR(20)     NOT NULL DEFAULT 'system',
    -- 'system','ai','user'
    generated_by_user_id    UUID,
    file_key                TEXT,           -- Generated PDF key
    is_sent_to_client       BOOLEAN         NOT NULL DEFAULT FALSE,
    sent_at                 TIMESTAMPTZ,
    is_ai_generated         BOOLEAN         NOT NULL DEFAULT FALSE,
    ai_narrative_id         UUID,           -- Links to ai.ai_report_narratives
    metadata                JSONB           NOT NULL DEFAULT '{}',
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: ai
-- AI model configurations, scores, and predictions
-- ═════════════════════════════════════════════════════════════════

CREATE TABLE ai.ai_supplier_scores (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    supplier_id             UUID            NOT NULL,
    tenant_id               UUID            NOT NULL,
    model_version           VARCHAR(20)     NOT NULL,
    score_date              DATE            NOT NULL,
    overall_score           DECIMAL(5,2)    NOT NULL,  -- 0-100
    delivery_score          DECIMAL(5,2),
    quality_score           DECIMAL(5,2),
    reliability_score       DECIMAL(5,2),
    pricing_score           DECIMAL(5,2),
    trend_direction         VARCHAR(10),    -- 'improving','declining','stable'
    confidence_pct          DECIMAL(5,2),
    contributing_factors    JSONB           NOT NULL DEFAULT '{}',
    risk_flags              TEXT[],
    calculated_at           TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_ai_ss_supplier_date   UNIQUE (supplier_id, score_date)
);

CREATE TABLE ai.ai_maintenance_predictions (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id                UUID            NOT NULL,
    property_id             UUID            NOT NULL,
    model_version           VARCHAR(20)     NOT NULL,
    prediction_date         DATE            NOT NULL,
    predicted_failure_probability DECIMAL(5,4), -- 0.0000 - 1.0000
    predicted_failure_type  VARCHAR(100),
    recommended_action      TEXT,
    recommended_action_before DATE,
    confidence_pct          DECIMAL(5,2),
    contributing_factors    JSONB           NOT NULL DEFAULT '{}',
    is_actioned             BOOLEAN         NOT NULL DEFAULT FALSE,
    actioned_at             TIMESTAMPTZ,
    outcome                 VARCHAR(50),    -- 'prevented','occurred_anyway','false_positive'
    calculated_at           TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE TABLE ai.ai_report_narratives (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID,
    tenant_id               UUID            NOT NULL,
    narrative_type          VARCHAR(50)     NOT NULL,
    report_period_start     DATE,
    report_period_end       DATE,
    model_version           VARCHAR(20)     NOT NULL,
    language                VARCHAR(10)     NOT NULL DEFAULT 'en',
    narrative_text          TEXT            NOT NULL,
    key_findings            JSONB           NOT NULL DEFAULT '[]',
    alerts_included         JSONB           NOT NULL DEFAULT '[]',
    tokens_used             INTEGER,
    generation_time_ms      INTEGER,
    is_reviewed             BOOLEAN         NOT NULL DEFAULT FALSE,
    reviewed_by_user_id     UUID,
    review_rating           SMALLINT,       -- 1-5 quality rating by reviewer
    generated_at            TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE TABLE ai.ai_procurement_anomalies (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id             UUID            NOT NULL,
    tenant_id               UUID            NOT NULL,
    anomaly_type            VARCHAR(50)     NOT NULL,
    -- 'price_spike','unusual_vendor','duplicate_order','budget_exceed',
    -- 'frequency_anomaly','quantity_anomaly'
    entity_type             VARCHAR(50),    -- 'purchase_order','requisition','supplier'
    entity_id               UUID,
    description             TEXT            NOT NULL,
    severity                VARCHAR(10)     NOT NULL DEFAULT 'medium',
    confidence_pct          DECIMAL(5,2),
    is_reviewed             BOOLEAN         NOT NULL DEFAULT FALSE,
    reviewed_by_user_id     UUID,
    review_outcome          VARCHAR(20),    -- 'false_positive','legitimate_concern','actioned'
    review_notes            TEXT,
    detected_at             TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);
05.10 — Universal Audit Schema
SQL

-- ═════════════════════════════════════════════════════════════════
-- SCHEMA: audit
-- Central immutable audit log — receives from ALL schemas
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- TABLE: audit.audit_log
-- The immutable system-of-record for every data change
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE audit.audit_log (
    id                      UUID            NOT NULL DEFAULT gen_random_uuid(),
    tenant_id               UUID,
    property_id             UUID,
    schema_name             VARCHAR(50)     NOT NULL,
    table_name              VARCHAR(100)    NOT NULL,
    record_id               UUID            NOT NULL,
    operation               VARCHAR(10)     NOT NULL,
    -- 'INSERT','UPDATE','DELETE','SOFT_DELETE','RESTORE'
    performed_by_user_id    UUID,
    performed_by_session_id UUID,
    performed_at            TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    ip_address              INET,
    user_agent              TEXT,
    old_values              JSONB,          -- Before state (NULL for INSERT)
    new_values              JSONB,          -- After state (NULL for DELETE)
    changed_fields          TEXT[],         -- Array of column names changed
    change_reason           TEXT,           -- Optional reason provided by user
    request_id              UUID,           -- Correlation ID from API request
    metadata                JSONB           NOT NULL DEFAULT '{}',

    CONSTRAINT pk_audit_log             PRIMARY KEY (id, performed_at)
) PARTITION BY RANGE (performed_at);

-- Monthly partitions — retain 7 years minimum
CREATE TABLE audit.audit_log_2025_01
    PARTITION OF audit.audit_log
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

CREATE TABLE audit.audit_log_2025_02
    PARTITION OF audit.audit_log
    FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');

-- (Partition creation automated via migration scripts for future months)

-- ─────────────────────────────────────────────────────────────────
-- NOTE: audit_log is APPEND ONLY
-- No UPDATE or DELETE is permitted on audit.audit_log by any role
-- Enforced by REVOKE below in Section 14
-- ─────────────────────────────────────────────────────────────────
SECTION 06 — ENTITY RELATIONSHIP DIAGRAM (ERD)
text

╔══════════════════════════════════════════════════════════════════════╗
║        TRIANGLE BLACK — ENTITY RELATIONSHIP OVERVIEW (LOGICAL)      ║
║                    Platform & Foundation Layer                       ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  ┌─────────────┐    1       N ┌─────────────────┐                   ║
║  │  tenants    │──────────────│   properties    │                   ║
║  └─────────────┘              └─────────────────┘                   ║
║         │1                           │1                              ║
║         │                            │                               ║
║         │N                           │N                              ║
║  ┌─────────────┐              ┌──────┴──────────┐                   ║
║  │    users    │──N:M─────────│  user_property  │                   ║
║  └─────────────┘  assignment  │  _assignments   │                   ║
║         │                     └─────────────────┘                   ║
║         │N:M                                                         ║
║  ┌─────────────┐                                                     ║
║  │   roles     │──N:M──────── permissions                           ║
║  └─────────────┘                                                     ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                        Asset Layer                                   ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  properties ──1:N──→ locations (self-ref tree: prop/bldg/flr/room)  ║
║                                │1                                    ║
║                                │N                                    ║
║  asset_categories ──1:N──→  assets ──1:1──→ asset_qr_codes         ║
║  (self-ref tree)               │                                     ║
║                                ├──1:N──→ asset_documents            ║
║                                └──1:N──→ [work_orders] (eng)        ║
║                                └──1:N──→ [maintenance_schedules]    ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                    Engineering Operations Layer                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  properties ──1:N──→ work_orders                                    ║
║                          │ (partitioned by created_at)              ║
║  assets ──1:N──→ ────────┤                                          ║
║  locations ──1:N──→ ─────┤                                          ║
║  users ──1:N──→ ─────────┤                                          ║
║                           │                                          ║
║                           ├──1:N──→ work_order_status_history       ║
║                           ├──1:N──→ work_order_attachments          ║
║                           ├──1:N──→ work_order_parts_used           ║
║                           ├──1:N──→ work_order_comments             ║
║                           └──1:N──→ work_order_checklist_responses  ║
║                                         │                            ║
║  wo_checklist_templates ──1:N──────────→│                           ║
║       │                                                              ║
║       └──1:N──→ work_order_checklist_items                          ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                   Preventive Maintenance Layer                       ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  properties ──1:N──→ maintenance_schedules                          ║
║  assets ──1:N──→ ────────────────────────┤                          ║
║  asset_categories ──1:N──→ ──────────────┤                          ║
║                                          │                           ║
║                                          └──1:N──→ maintenance_tasks║
║                                                       │              ║
║                                                       └──1:1──→ work_orders
║                                                                      ║
║  properties ──1:N──→ maintenance_compliance_logs                    ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                      Supplier Layer                                  ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  tenants ──1:N──→ suppliers                                         ║
║                       │                                              ║
║                       ├──1:N──→ supplier_contacts                   ║
║                       ├──1:N──→ supplier_documents                  ║
║                       ├──N:M──→ supplier_categories (via assignments)║
║                       └──1:N──→ supplier_performance_ratings        ║
║                                      │                               ║
║                               purchase_orders (proc) ──────────────→║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                    Procurement Layer                                  ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  purchase_requisitions ──1:N──→ purchase_requisition_items          ║
║           │                                                          ║
║           │──1:1──→ rfq_requests ──1:N──→ rfq_supplier_quotes       ║
║                                                                      ║
║  purchase_orders ──1:N──→ purchase_order_items                      ║
║         │                                                            ║
║         ├──1:N──→ delivery_confirmations                            ║
║         │              └──1:N──→ delivery_confirmation_items        ║
║         │                                                            ║
║         └──1:N──→ supplier_invoices                                 ║
║                        └──1:N──→ three_way_match_results            ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                     Project Layer                                    ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  properties ──1:N──→ projects                                       ║
║                          │                                           ║
║                          ├──1:N──→ project_milestones (self-ref)    ║
║                          ├──1:N──→ project_issues                   ║
║                          ├──1:N──→ project_snag_items               ║
║                          └──1:N──→ project_progress_logs            ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║              Cross-Cutting: Workflow + Notify + Audit                ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  workflow_definitions ──1:N──→ workflow_instances                   ║
║                                      └──1:N──→ approval_requests    ║
║                                                                      ║
║  notifications ──1:N──→ notification_deliveries                     ║
║                                                                      ║
║  audit_log ←─── (receives from ALL schemas via triggers)           ║
║             (partitioned by performed_at)                           ║
╚══════════════════════════════════════════════════════════════════════╝
SECTION 07 — NORMALIZATION ANALYSIS
Normal Form Compliance
text

╔══════════════════════════════════════════════════════════════════════╗
║                   NORMALIZATION COMPLIANCE MATRIX                   ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  FIRST NORMAL FORM (1NF):   ✅ FULLY COMPLIANT                      ║
║  ───────────────────────────────────────────────────────────────    ║
║  All tables have a primary key.                                      ║
║  All column values are atomic.                                       ║
║  No repeating groups.                                                ║
║  Exception: JSONB columns (metadata, config, data)                  ║
║  → Justified: Semi-structured extension data varies per tenant      ║
║  → Controlled: JSONB columns never used for queryable business data  ║
║  → Queryable JSONB fields have GIN indexes                           ║
║  → Array types (TEXT[], UUID[]) used only for non-relational lists  ║
║                                                                      ║
║  SECOND NORMAL FORM (2NF):  ✅ FULLY COMPLIANT                      ║
║  ───────────────────────────────────────────────────────────────    ║
║  All non-key attributes are fully dependent on the primary key.     ║
║  No partial dependencies exist.                                      ║
║  Junction tables have composite PKs where appropriate.               ║
║                                                                      ║
║  THIRD NORMAL FORM (3NF):   ✅ SUBSTANTIALLY COMPLIANT              ║
║  ───────────────────────────────────────────────────────────────    ║
║  All non-key attributes depend directly on the primary key.         ║
║  Transitive dependencies eliminated.                                 ║
║  Deliberate 3NF violations (documented denormalization):            ║
║                                                                      ║
║  DOCUMENTED DENORMALIZATION DECISIONS:                              ║
║  ─────────────────────────────────────────────────────────────────  ║
║                                                                      ║
║  D-01: property_id on ALL tables                                    ║
║  RULE VIOLATED: Could be derived via tenant_id → property_id join  ║
║  REASON: Row-Level Security requires property_id on every row.      ║
║          Performance critical — avoids join on every query.         ║
║  IMPACT: Property moves between tenants (business-impossible)       ║
║          are the only scenario this creates an issue.               ║
║                                                                      ║
║  D-02: assets.total_work_orders counter                             ║
║  RULE VIOLATED: Could be COUNT(work_orders) WHERE asset_id = X     ║
║  REASON: Dashboard queries cannot afford real-time COUNT on         ║
║          partitioned work_orders table for 500 assets.             ║
║  MAINTAINED BY: Trigger on work_orders INSERT/DELETE               ║
║                                                                      ║
║  D-03: suppliers.average_quality_rating, overall_health_score       ║
║  RULE VIOLATED: Derivable from supplier_performance_ratings         ║
║  REASON: Supplier selection queries need score without aggregation  ║
║  MAINTAINED BY: Recalculated on every new rating event via trigger ║
║                                                                      ║
║  D-04: proc.purchase_order_items.line_total (GENERATED COLUMN)      ║
║  RULE VIOLATED: Technically derivable from other columns            ║
║  REASON: PostgreSQL GENERATED ALWAYS AS — computed and stored,      ║
║          never manually set, always consistent. Not truly a         ║
║          normalization violation in PostgreSQL.                     ║
║                                                                      ║
║  D-05: users.display_name (GENERATED COLUMN)                        ║
║  Same reasoning as D-04 — PostgreSQL generated, always consistent. ║
║                                                                      ║
║  BOYCE-CODD NORMAL FORM (BCNF): ✅ SUBSTANTIALLY COMPLIANT          ║
║  ───────────────────────────────────────────────────────────────    ║
║  Achieved for all tables with single-column primary keys.           ║
║  Composite-key tables reviewed case by case.                        ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
SECTION 08 — INDEX STRATEGY
SQL

-- ═════════════════════════════════════════════════════════════════
-- INDEX STRATEGY
-- Indexes are designed for actual query patterns, not speculative
-- Every index has a documented reason
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- PLATFORM SCHEMA INDEXES
-- ─────────────────────────────────────────────────────────────────

-- User lookup by email (authentication, most frequent query)
CREATE UNIQUE INDEX idx_users_email
    ON platform.users(email)
    WHERE deleted_at IS NULL;

-- User lookup by tenant (tenant admin queries)
CREATE INDEX idx_users_tenant_status
    ON platform.users(tenant_id, status)
    WHERE deleted_at IS NULL;

-- Active sessions by user (session validation)
CREATE INDEX idx_sessions_user_active
    ON platform.user_sessions(user_id, expires_at)
    WHERE revoked_at IS NULL;

-- Property lookup by tenant (multi-property dashboard)
CREATE INDEX idx_properties_tenant_status
    ON platform.properties(tenant_id, status)
    WHERE deleted_at IS NULL;

-- ─────────────────────────────────────────────────────────────────
-- ASSET SCHEMA INDEXES
-- ─────────────────────────────────────────────────────────────────

-- Location tree traversal (property hierarchy navigation)
CREATE INDEX idx_locations_property_parent
    ON assets.locations(property_id, parent_location_id)
    WHERE deleted_at IS NULL;

-- Location path lookup (fast subtree queries)
CREATE INDEX idx_locations_path
    ON assets.locations USING GIN (path gin_trgm_ops);

-- Asset lookup by property (primary asset list query)
CREATE INDEX idx_assets_property_category
    ON assets.assets(property_id, category_id, asset_condition)
    WHERE deleted_at IS NULL;

-- Asset by location (location detail view)
CREATE INDEX idx_assets_location
    ON assets.assets(location_id, property_id)
    WHERE deleted_at IS NULL;

-- Critical assets filter (dashboard alerts)
CREATE INDEX idx_assets_critical
    ON assets.assets(property_id, is_critical_asset)
    WHERE is_critical_asset = TRUE AND deleted_at IS NULL;

-- Asset next maintenance (maintenance scheduling queries)
CREATE INDEX idx_assets_next_maintenance
    ON assets.assets(property_id, next_maintenance_at)
    WHERE deleted_at IS NULL AND next_maintenance_at IS NOT NULL;

-- QR code lookup (mobile scanning — extremely frequent)
CREATE UNIQUE INDEX idx_asset_qr_data
    ON assets.asset_qr_codes(qr_code_data)
    WHERE is_active = TRUE;

-- ─────────────────────────────────────────────────────────────────
-- ENGINEERING SCHEMA INDEXES
-- ─────────────────────────────────────────────────────────────────

-- Work order queue by property + status (engineering dashboard — PRIMARY query)
CREATE INDEX idx_work_orders_property_status
    ON eng.work_orders(property_id, status, priority, created_at DESC)
    WHERE deleted_at IS NULL;

-- Work orders assigned to user (field engineer queue)
CREATE INDEX idx_work_orders_assigned_user_status
    ON eng.work_orders(assigned_to_user_id, status, priority)
    WHERE deleted_at IS NULL
    AND status NOT IN ('closed', 'cancelled');

-- Open work orders approaching SLA (SLA monitoring — runs every minute)
CREATE INDEX idx_work_orders_sla_deadline
    ON eng.work_orders(property_id, sla_resolution_deadline, status)
    WHERE status NOT IN ('closed', 'cancelled', 'completed_pending_review')
    AND deleted_at IS NULL;

-- Work orders by asset (asset history view)
CREATE INDEX idx_work_orders_asset
    ON eng.work_orders(asset_id, created_at DESC)
    WHERE asset_id IS NOT NULL AND deleted_at IS NULL;

-- Work order full-text search
CREATE INDEX idx_work_orders_title_fts
    ON eng.work_orders USING GIN (to_tsvector('english', title));

-- Work order reference lookup
CREATE INDEX idx_work_orders_ref
    ON eng.work_orders(work_order_ref, property_id);

-- SLA breach tracking
CREATE INDEX idx_work_orders_sla_breach
    ON eng.work_orders(property_id, sla_breached_at)
    WHERE sla_breached_at IS NOT NULL AND deleted_at IS NULL;

-- Status history per work order (timeline view)
CREATE INDEX idx_wosh_work_order_changed
    ON eng.work_order_status_history(work_order_id, changed_at DESC);

-- Attachments by work order (photo gallery)
CREATE INDEX idx_woa_work_order
    ON eng.work_order_attachments(work_order_id, uploaded_at DESC)
    WHERE deleted_at IS NULL;

-- ─────────────────────────────────────────────────────────────────
-- MAINTENANCE SCHEMA INDEXES
-- ─────────────────────────────────────────────────────────────────

-- Active schedules by property (PM calendar generation)
CREATE INDEX idx_maint_schedules_property_active
    ON maint.maintenance_schedules(property_id, next_due_at)
    WHERE is_active = TRUE AND deleted_at IS NULL;

-- Tasks due today/overdue (scheduling engine)
CREATE INDEX idx_maint_tasks_due
    ON maint.maintenance_tasks(property_id, due_date, status)
    WHERE status IN ('scheduled', 'open', 'overdue')
    AND deleted_at IS NULL;

-- Tasks by asset (asset maintenance history)
CREATE INDEX idx_maint_tasks_asset
    ON maint.maintenance_tasks(asset_id, scheduled_date DESC)
    WHERE asset_id IS NOT NULL;

-- Compliance rate lookup
CREATE INDEX idx_maint_compliance_property_period
    ON maint.maintenance_compliance_logs(property_id, snapshot_date DESC);

-- ─────────────────────────────────────────────────────────────────
-- SUPPLIER SCHEMA INDEXES
-- ─────────────────────────────────────────────────────────────────

-- Supplier search by tenant + status + tier (procurement selection)
CREATE INDEX idx_suppliers_tenant_status_tier
    ON supplier.suppliers(tenant_id, status, tier)
    WHERE deleted_at IS NULL;

-- Supplier full-text search (procurement search bar)
CREATE INDEX idx_suppliers_name_fts
    ON supplier.suppliers
    USING GIN (to_tsvector('english', legal_name || ' ' || COALESCE(trading_name, '')));

-- Supplier health score ranking (supplier performance dashboard)
CREATE INDEX idx_suppliers_health_score
    ON supplier.suppliers(tenant_id, overall_health_score DESC)
    WHERE status = 'active' AND deleted_at IS NULL;

-- Document expiry monitoring
CREATE INDEX idx_supplier_docs_expiry
    ON supplier.supplier_documents(expiry_date, supplier_id)
    WHERE deleted_at IS NULL AND expiry_date IS NOT NULL;

-- ─────────────────────────────────────────────────────────────────
-- PROCUREMENT SCHEMA INDEXES
-- ─────────────────────────────────────────────────────────────────

-- Requisition queue by property + status (procurement dashboard)
CREATE INDEX idx_pr_property_status
    ON proc.purchase_requisitions(property_id, status, created_at DESC)
    WHERE deleted_at IS NULL;

-- Purchase orders by supplier (supplier relationship view)
CREATE INDEX idx_po_supplier_status
    ON proc.purchase_orders(supplier_id, status, created_at DESC)
    WHERE deleted_at IS NULL;

-- Purchase orders by property + status (property procurement view)
CREATE INDEX idx_po_property_status
    ON proc.purchase_orders(property_id, status, created_at DESC)
    WHERE deleted_at IS NULL;

-- Open POs by expected delivery (delivery tracking)
CREATE INDEX idx_po_delivery_tracking
    ON proc.purchase_orders(property_id, expected_delivery_date, status)
    WHERE status IN ('issued','acknowledged','partially_delivered')
    AND deleted_at IS NULL;

-- Invoices pending match (AP workflow)
CREATE INDEX idx_si_property_status
    ON proc.supplier_invoices(property_id, status, invoice_date DESC)
    WHERE deleted_at IS NULL;

-- Spend analysis by budget code + period
CREATE INDEX idx_po_spend_analysis
    ON proc.purchase_orders(property_id, budget_code_id, created_at)
    WHERE status NOT IN ('draft','cancelled') AND deleted_at IS NULL;

-- ─────────────────────────────────────────────────────────────────
-- PROJECT SCHEMA INDEXES
-- ─────────────────────────────────────────────────────────────────

-- Projects by property + status
CREATE INDEX idx_projects_property_status
    ON proj.projects(property_id, status, created_at DESC)
    WHERE deleted_at IS NULL;

-- Active milestones approaching deadline
CREATE INDEX idx_milestones_project_deadline
    ON proj.project_milestones(project_id, planned_end_date, status)
    WHERE status NOT IN ('completed','cancelled')
    AND deleted_at IS NULL;

-- Open project issues by severity
CREATE INDEX idx_issues_project_severity
    ON proj.project_issues(project_id, severity, status)
    WHERE status NOT IN ('closed','resolved') AND deleted_at IS NULL;

-- ─────────────────────────────────────────────────────────────────
-- INTELLIGENCE SCHEMA INDEXES
-- ─────────────────────────────────────────────────────────────────

-- KPI snapshot history (trend charts)
CREATE INDEX idx_kpi_property_date
    ON intel.kpi_snapshots(property_id, snapshot_date DESC);

-- Operational health score trend
CREATE INDEX idx_ohs_property_date
    ON intel.operational_health_scores(property_id, score_date DESC);

-- ─────────────────────────────────────────────────────────────────
-- AUDIT SCHEMA INDEXES
-- ─────────────────────────────────────────────────────────────────

-- Audit lookup by entity (record history view)
CREATE INDEX idx_audit_entity
    ON audit.audit_log(schema_name, table_name, record_id, performed_at DESC);

-- Audit lookup by user (user activity tracking)
CREATE INDEX idx_audit_user
    ON audit.audit_log(performed_by_user_id, performed_at DESC)
    WHERE performed_by_user_id IS NOT NULL;

-- Audit lookup by tenant + time (tenant audit export)
CREATE INDEX idx_audit_tenant_time
    ON audit.audit_log(tenant_id, performed_at DESC)
    WHERE tenant_id IS NOT NULL;

-- ─────────────────────────────────────────────────────────────────
-- NOTIFICATION INDEXES
-- ─────────────────────────────────────────────────────────────────

-- Unread notifications per user (notification bell count)
CREATE INDEX idx_notifications_user_unread
    ON notify.notifications(recipient_user_id, created_at DESC)
    WHERE is_read = FALSE AND deleted_at IS NULL;

-- Pending delivery retries (notification worker queue)
CREATE INDEX idx_nd_pending_retry
    ON notify.notification_deliveries(status, retry_count, created_at)
    WHERE status IN ('pending','failed') AND retry_count < 3;
SECTION 09 — PARTITIONING STRATEGY
Partitioning Decisions
text

╔══════════════════════════════════════════════════════════════════════╗
║                    PARTITIONING STRATEGY                            ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  TABLES PARTITIONED:                                                 ║
║                                                                      ║
║  ┌─────────────────────────────────┬────────────┬──────────────────┐║
║  │ Table                           │ Strategy   │ Interval         │║
║  ├─────────────────────────────────┼────────────┼──────────────────┤║
║  │ eng.work_orders                 │ RANGE(time)│ Quarterly        │║
║  │ eng.work_order_status_history   │ RANGE(time)│ Quarterly        │║
║  │ maint.maintenance_tasks         │ RANGE(date)│ Quarterly        │║
║  │ proc.purchase_orders            │ RANGE(time)│ Quarterly        │║
║  │ notify.notifications            │ RANGE(time)│ Monthly          │║
║  │ intel.kpi_snapshots             │ RANGE(date)│ Quarterly        │║
║  │ intel.operational_health_scores │ RANGE(date)│ Annual           │║
║  │ audit.audit_log                 │ RANGE(time)│ Monthly          │║
║  │ platform.user_sessions          │ RANGE(time)│ Monthly          │║
║  └─────────────────────────────────┴────────────┴──────────────────┘║
║                                                                      ║
║  PARTITIONING RATIONALE:                                             ║
║  ─────────────────────────────────────────────────────────────────  ║
║                                                                      ║
║  WHY RANGE(time) ON work_orders:                                    ║
║  → Hotels generate 50-500 work orders/day at scale                  ║
║  → Most queries are "recent" (last 30-90 days)                     ║
║  → Old partitions become cold storage (archiveable)                 ║
║  → CONSTRAINT EXCLUSION eliminates old partitions from scans        ║
║                                                                      ║
║  WHY MONTHLY ON audit_log:                                          ║
║  → Audit log grows fastest of all tables                            ║
║  → Legal retention = 7 years = 84 monthly partitions                ║
║  → Old partitions can be moved to cheaper tablespace                ║
║  → Monthly granularity enables precise legal export requests        ║
║                                                                      ║
║  WHY QUARTERLY ON kpi_snapshots:                                    ║
║  → Intelligence queries compare same period across years            ║
║  → Quarterly partitions align with business reporting cycles        ║
║  → Less partition overhead than monthly for this table              ║
║                                                                      ║
║  PARTITION AUTOMATION:                                              ║
║  → pg_partman extension manages partition creation                  ║
║  → Partitions created 3 months ahead automatically                  ║
║  → Retention policy defined per table (max partitions)              ║
║  → Old partitions detached then archived, not dropped               ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
SECTION 10 — CONSTRAINT ARCHITECTURE
SQL

-- ═════════════════════════════════════════════════════════════════
-- CRITICAL BUSINESS RULE CONSTRAINTS
-- Documented here separately for architectural visibility
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- CONSTRAINT GROUP 1: FINANCIAL INTEGRITY
-- ─────────────────────────────────────────────────────────────────

-- Purchase order: total must be positive
ALTER TABLE proc.purchase_orders
    ADD CONSTRAINT chk_po_positive_total
        CHECK (subtotal_amount >= 0 AND tax_amount >= 0);

-- Invoice: total must equal subtotal + tax
ALTER TABLE proc.supplier_invoices
    ADD CONSTRAINT chk_invoice_total_matches
        CHECK (ABS(total_amount - (subtotal_amount + tax_amount)) < 0.01);

-- Budget codes: no negative budgets
ALTER TABLE proc.spend_budgets
    ADD CONSTRAINT chk_budget_non_negative
        CHECK (budgeted_amount >= 0 AND committed_amount >= 0
               AND actual_spent_amount >= 0);

-- ─────────────────────────────────────────────────────────────────
-- CONSTRAINT GROUP 2: WORKFLOW INTEGRITY
-- ─────────────────────────────────────────────────────────────────

-- Work order: closed_at requires completed_at
ALTER TABLE eng.work_orders
    ADD CONSTRAINT chk_wo_closed_requires_completed
        CHECK (
            closed_at IS NULL
            OR completed_at IS NOT NULL
        );

-- Work order: actual_duration requires started_at
ALTER TABLE eng.work_orders
    ADD CONSTRAINT chk_wo_duration_requires_start
        CHECK (
            actual_duration_mins IS NULL
            OR started_at IS NOT NULL
        );

-- Maintenance task: completed_at requires started_at
ALTER TABLE maint.maintenance_tasks
    ADD CONSTRAINT chk_mt_completed_requires_started
        CHECK (
            completed_at IS NULL
            OR started_at IS NOT NULL
        );

-- Purchase order: acknowledged_at requires issued_at
ALTER TABLE proc.purchase_orders
    ADD CONSTRAINT chk_po_acknowledged_after_issued
        CHECK (
            acknowledged_at IS NULL
            OR issued_at IS NOT NULL
        );

-- ─────────────────────────────────────────────────────────────────
-- CONSTRAINT GROUP 3: DATA QUALITY CONSTRAINTS
-- ─────────────────────────────────────────────────────────────────

-- Suppliers: trading name different from legal name if provided
-- (Business rule: prevents copy-paste errors)
ALTER TABLE supplier.suppliers
    ADD CONSTRAINT chk_supplier_names_distinct
        CHECK (
            trading_name IS NULL
            OR trading_name != legal_name
        );

-- Assets: warranty expiry cannot be before installation
ALTER TABLE assets.assets
    ADD CONSTRAINT chk_asset_warranty_after_install
        CHECK (
            warranty_expiry_date IS NULL
            OR installation_date IS NULL
            OR warranty_expiry_date > installation_date
        );

-- Projects: forecast end cannot be before planned end without reason
ALTER TABLE proj.projects
    ADD CONSTRAINT chk_project_progress_range
        CHECK (progress_pct BETWEEN 0 AND 100);

-- ─────────────────────────────────────────────────────────────────
-- CONSTRAINT GROUP 4: TENANT DATA ISOLATION CONSTRAINTS
-- These complement RLS as a defense-in-depth mechanism
-- ─────────────────────────────────────────────────────────────────

-- Function to validate that a property belongs to the expected tenant
CREATE OR REPLACE FUNCTION platform.fn_validate_property_tenant(
    p_property_id UUID,
    p_tenant_id UUID
) RETURNS BOOLEAN AS $$
BEGIN
    RETURN EXISTS (
        SELECT 1 FROM platform.properties
        WHERE id = p_property_id
        AND tenant_id = p_tenant_id
        AND deleted_at IS NULL
    );
END;
$$ LANGUAGE plpgsql STABLE SECURITY DEFINER;

-- Suppliers must belong to the same tenant as the user creating the PO
-- (Enforced via application layer and FK; cross-tenant supplier use
--  handled explicitly through a supplier_tenant_access table in V2)
SECTION 11 — AUDIT ARCHITECTURE
SQL

-- ═════════════════════════════════════════════════════════════════
-- UNIVERSAL AUDIT TRIGGER SYSTEM
-- Automatically captures all changes to audited tables
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- AUDIT TRIGGER FUNCTION
-- Called by triggers on every audited table
-- ─────────────────────────────────────────────────────────────────
CREATE OR REPLACE FUNCTION audit.fn_audit_trigger()
RETURNS TRIGGER AS $$
DECLARE
    v_old_values    JSONB := NULL;
    v_new_values    JSONB := NULL;
    v_changed_fields TEXT[] := ARRAY[]::TEXT[];
    v_operation     VARCHAR(10);
    v_record_id     UUID;
    v_tenant_id     UUID;
    v_property_id   UUID;
BEGIN
    -- Determine operation type
    IF (TG_OP = 'DELETE') THEN
        v_operation := 'DELETE';
        v_old_values := to_jsonb(OLD);
        v_record_id := OLD.id;
        v_tenant_id := (OLD.metadata->>'tenant_id')::UUID;
        -- Attempt to extract tenant context
    ELSIF (TG_OP = 'INSERT') THEN
        v_operation := 'INSERT';
        v_new_values := to_jsonb(NEW);
        v_record_id := NEW.id;
    ELSIF (TG_OP = 'UPDATE') THEN
        -- Detect if this is a soft delete
        IF (OLD.deleted_at IS NULL AND NEW.deleted_at IS NOT NULL) THEN
            v_operation := 'SOFT_DELETE';
        ELSE
            v_operation := 'UPDATE';
        END IF;
        v_old_values := to_jsonb(OLD);
        v_new_values := to_jsonb(NEW);
        v_record_id := NEW.id;

        -- Calculate changed fields
        SELECT array_agg(key)
        INTO v_changed_fields
        FROM (
            SELECT key
            FROM jsonb_each(to_jsonb(NEW))
            WHERE to_jsonb(NEW)->key IS DISTINCT FROM to_jsonb(OLD)->key
        ) changed;
    END IF;

    -- Extract common tenant/property context if columns exist
    BEGIN
        v_tenant_id  := (v_new_values->>'tenant_id')::UUID;
        v_property_id := (v_new_values->>'property_id')::UUID;
    EXCEPTION WHEN OTHERS THEN
        -- Columns may not exist in all tables
        v_tenant_id := NULL;
        v_property_id := NULL;
    END;

    -- Insert immutable audit record
    INSERT INTO audit.audit_log (
        id, tenant_id, property_id,
        schema_name, table_name, record_id,
        operation, performed_by_user_id,
        performed_at, old_values, new_values,
        changed_fields, request_id
    ) VALUES (
        gen_random_uuid(),
        v_tenant_id,
        v_property_id,
        TG_TABLE_SCHEMA,
        TG_TABLE_NAME,
        v_record_id,
        v_operation,
        NULLIF(current_setting('app.current_user_id', TRUE), '')::UUID,
        NOW(),
        v_old_values,
        v_new_values,
        v_changed_fields,
        NULLIF(current_setting('app.request_id', TRUE), '')::UUID
    );

    IF (TG_OP = 'DELETE') THEN
        RETURN OLD;
    ELSE
        RETURN NEW;
    END IF;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- ─────────────────────────────────────────────────────────────────
-- MACRO: Apply audit trigger to a table
-- ─────────────────────────────────────────────────────────────────
-- Usage: SELECT audit.fn_apply_audit_trigger('eng', 'work_orders');

CREATE OR REPLACE FUNCTION audit.fn_apply_audit_trigger(
    p_schema TEXT,
    p_table TEXT
) RETURNS VOID AS $$
BEGIN
    EXECUTE format(
        'CREATE TRIGGER trg_%I_audit
         AFTER INSERT OR UPDATE OR DELETE ON %I.%I
         FOR EACH ROW EXECUTE FUNCTION audit.fn_audit_trigger()',
        p_table, p_schema, p_table
    );
END;
$$ LANGUAGE plpgsql;

-- ─────────────────────────────────────────────────────────────────
-- APPLY AUDIT TRIGGERS TO ALL KEY TABLES
-- ─────────────────────────────────────────────────────────────────
SELECT audit.fn_apply_audit_trigger('platform', 'tenants');
SELECT audit.fn_apply_audit_trigger('platform', 'properties');
SELECT audit.fn_apply_audit_trigger('platform', 'users');
SELECT audit.fn_apply_audit_trigger('platform', 'user_roles');
SELECT audit.fn_apply_audit_trigger('assets',   'assets');
SELECT audit.fn_apply_audit_trigger('assets',   'locations');
SELECT audit.fn_apply_audit_trigger('eng',      'work_orders');
SELECT audit.fn_apply_audit_trigger('maint',    'maintenance_schedules');
SELECT audit.fn_apply_audit_trigger('maint',    'maintenance_tasks');
SELECT audit.fn_apply_audit_trigger('proc',     'purchase_requisitions');
SELECT audit.fn_apply_audit_trigger('proc',     'purchase_orders');
SELECT audit.fn_apply_audit_trigger('proc',     'supplier_invoices');
SELECT audit.fn_apply_audit_trigger('proc',     'three_way_match_results');
SELECT audit.fn_apply_audit_trigger('supplier', 'suppliers');
SELECT audit.fn_apply_audit_trigger('supplier', 'supplier_documents');
SELECT audit.fn_apply_audit_trigger('supplier', 'supplier_performance_ratings');
SELECT audit.fn_apply_audit_trigger('proj',     'projects');
SELECT audit.fn_apply_audit_trigger('workflow', 'approval_requests');

-- ─────────────────────────────────────────────────────────────────
-- APPLICATION CONTEXT SETTING (called by API on each request)
-- ─────────────────────────────────────────────────────────────────
-- The application layer MUST execute before each transaction:
--
-- SET LOCAL app.current_user_id = '<uuid>';
-- SET LOCAL app.request_id = '<uuid>';
-- SET LOCAL app.current_tenant_id = '<uuid>';
-- SET LOCAL app.current_property_id = '<uuid>';
--
-- These session variables are read by:
--   1. Audit trigger (records who made the change)
--   2. RLS policies (enforces tenant isolation)
SECTION 12 — SOFT DELETE ARCHITECTURE
SQL

-- ═════════════════════════════════════════════════════════════════
-- SOFT DELETE ARCHITECTURE
-- Every table uses deleted_at TIMESTAMPTZ for logical deletion
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- STANDARD: All active record views use deleted_at IS NULL
-- All partial indexes exclude deleted records
-- Application layer NEVER hard-deletes operational records
-- ─────────────────────────────────────────────────────────────────

-- AUTOMATIC updated_at TRIGGER
-- Applied to every table with an updated_at column
CREATE OR REPLACE FUNCTION platform.fn_update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    NEW.updated_by = COALESCE(
        NULLIF(current_setting('app.current_user_id', TRUE), '')::UUID,
        NEW.updated_by
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all tables (example — applied to all tables in migration)
CREATE TRIGGER trg_work_orders_updated_at
    BEFORE UPDATE ON eng.work_orders
    FOR EACH ROW EXECUTE FUNCTION platform.fn_update_updated_at();

-- ─────────────────────────────────────────────────────────────────
-- SOFT DELETE HELPER VIEW GENERATOR
-- Creates a v_active_ view for every major table automatically
-- ─────────────────────────────────────────────────────────────────

-- Example: Active work orders view
CREATE OR REPLACE VIEW eng.v_active_work_orders AS
    SELECT * FROM eng.work_orders
    WHERE deleted_at IS NULL;

-- Active assets view
CREATE OR REPLACE VIEW assets.v_active_assets AS
    SELECT * FROM assets.assets
    WHERE deleted_at IS NULL;

-- Active suppliers view
CREATE OR REPLACE VIEW supplier.v_active_suppliers AS
    SELECT * FROM supplier.suppliers
    WHERE deleted_at IS NULL;

-- Active purchase orders view
CREATE OR REPLACE VIEW proc.v_active_purchase_orders AS
    SELECT * FROM proc.purchase_orders
    WHERE deleted_at IS NULL;

-- ─────────────────────────────────────────────────────────────────
-- HARD DELETE POLICY
-- Only permitted in the following scenarios:
-- 1. Test data cleanup (development/staging only)
-- 2. GDPR/privacy right-to-erasure requests (personal data columns)
--    → Columns zeroed/nulled, not row deleted
-- 3. Platform migration decommission (with export guarantee)
--
-- Mechanism: pg_stat_user_tables monitoring catches unexpected
-- table-level DELETEs and alerts infrastructure team.
-- ─────────────────────────────────────────────────────────────────

-- GDPR erasure function: anonymizes personal data without deleting record
CREATE OR REPLACE FUNCTION platform.fn_gdpr_erase_user(p_user_id UUID)
RETURNS VOID AS $$
BEGIN
    -- Record the erasure in audit FIRST
    UPDATE platform.users SET
        email           = 'erased-' || id || '@gdpr-erased.invalid',
        phone           = NULL,
        first_name      = 'ERASED',
        last_name       = 'ERASED',
        avatar_url      = NULL,
        sso_subject_id  = NULL,
        password_hash   = NULL,
        mfa_secret_encrypted = NULL,
        deleted_at      = NOW(),
        updated_at      = NOW()
    WHERE id = p_user_id;

    -- Audit record captured automatically by trigger
    -- Record ID preserved for relational integrity
    -- All work orders, POs etc. retain created_by reference
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
SECTION 13 — HISTORY TABLES
SQL

-- ═════════════════════════════════════════════════════════════════
-- HISTORY TABLE ARCHITECTURE
-- For entities where point-in-time state reconstruction is required
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- HISTORY TABLE: assets.assets_history
-- Complete state snapshot on every asset update
-- Enables: "What was this asset's status on Jan 15th 2025?"
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE assets.assets_history (
    history_id              UUID            NOT NULL DEFAULT gen_random_uuid(),
    history_recorded_at     TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    history_operation       VARCHAR(10)     NOT NULL, -- 'INSERT','UPDATE','SOFT_DELETE'
    history_changed_by      UUID,

    -- Full snapshot of the assets row at this point in time
    LIKE assets.assets INCLUDING ALL,

    CONSTRAINT pk_assets_history        PRIMARY KEY (history_id)
) PARTITION BY RANGE (history_recorded_at);

-- History trigger for assets
CREATE OR REPLACE FUNCTION assets.fn_assets_history_trigger()
RETURNS TRIGGER AS $$
BEGIN
    IF (TG_OP = 'INSERT') THEN
        INSERT INTO assets.assets_history
        SELECT gen_random_uuid(), NOW(), 'INSERT',
               NULLIF(current_setting('app.current_user_id', TRUE),'')::UUID,
               (NEW).*;
        RETURN NEW;
    ELSIF (TG_OP = 'UPDATE') THEN
        INSERT INTO assets.assets_history
        SELECT gen_random_uuid(), NOW(), 'UPDATE',
               NULLIF(current_setting('app.current_user_id', TRUE),'')::UUID,
               (NEW).*;
        RETURN NEW;
    ELSIF (TG_OP = 'DELETE') THEN
        INSERT INTO assets.assets_history
        SELECT gen_random_uuid(), NOW(), 'DELETE',
               NULLIF(current_setting('app.current_user_id', TRUE),'')::UUID,
               (OLD).*;
        RETURN OLD;
    END IF;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_assets_history
    AFTER INSERT OR UPDATE OR DELETE ON assets.assets
    FOR EACH ROW EXECUTE FUNCTION assets.fn_assets_history_trigger();

-- ─────────────────────────────────────────────────────────────────
-- HISTORY TABLE: supplier.suppliers_history
-- Critical for supplier qualification audits
-- Enables: "What was Supplier X's status when PO #892 was issued?"
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE supplier.suppliers_history (
    history_id              UUID            NOT NULL DEFAULT gen_random_uuid(),
    history_recorded_at     TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    history_operation       VARCHAR(10)     NOT NULL,
    history_changed_by      UUID,
    LIKE supplier.suppliers INCLUDING ALL,
    CONSTRAINT pk_suppliers_history     PRIMARY KEY (history_id)
);

-- ─────────────────────────────────────────────────────────────────
-- HISTORY TABLE: proc.purchase_orders_history
-- Financial audit trail — every PO state preserved
-- ─────────────────────────────────────────────────────────────────
CREATE TABLE proc.purchase_orders_history (
    history_id              UUID            NOT NULL DEFAULT gen_random_uuid(),
    history_recorded_at     TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    history_operation       VARCHAR(10)     NOT NULL,
    history_changed_by      UUID,
    LIKE proc.purchase_orders INCLUDING ALL,
    CONSTRAINT pk_po_history            PRIMARY KEY (history_id)
) PARTITION BY RANGE (history_recorded_at);

-- ─────────────────────────────────────────────────────────────────
-- NOTE: Work order history is covered by:
--   1. eng.work_order_status_history (lightweight, status-only)
--   2. audit.audit_log (full JSON diff)
-- A full LIKE-based history table for work_orders is not created
-- as the combination of status_history + audit_log provides
-- complete temporal reconstruction without storage overhead.
-- ─────────────────────────────────────────────────────────────────
SECTION 14 — ROW-LEVEL SECURITY & PERMISSIONS
SQL

-- ═════════════════════════════════════════════════════════════════
-- ROW-LEVEL SECURITY (RLS) ARCHITECTURE
-- Enforces multi-tenancy at the database layer
-- Even a compromised application cannot leak cross-tenant data
-- ═════════════════════════════════════════════════════════════════

-- ─────────────────────────────────────────────────────────────────
-- DATABASE ROLES
-- ─────────────────────────────────────────────────────────────────

-- Application service role (API server connects as this)
CREATE ROLE tb_app_user LOGIN;

-- Read-only analytics role (for BI tools, reporting)
CREATE ROLE tb_analytics_reader LOGIN;

-- Migration/admin role (schema changes only)