# API Architecture v2.0

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | API Architect |
| Status | Draft |
| Classification | Technical Confidential |
| Dependencies | 10-DOMAIN-DRIVEN-DESIGN, 12-BACKEND-ARCHITECTURE |
| Predecessor | Enterprise Architecture & Domain Design Document v1.0, Section 28-39 |

## Document Purpose

This API architecture serves Triangle Black's 7 V1 modules: Public Website, CRM, Projects, Quotations, Client Portal, Executive Dashboard, and Administration. Every endpoint maps to an operational workflow or business capability. The API is the contract between the Next.js frontend and the NestJS backend -- but more importantly, it is the digital expression of Triangle Black's business operations as an Operational Engineering Partner for the hospitality industry across Egypt and the Middle East.

Triangle Black's clients operate hotel properties where a single HVAC failure in a Sharm El Sheikh resort disrupts guest experience, where procurement delays for a Cairo renovation project cascade into contractor idle time, and where a missing compliance document can halt an entire project. Every endpoint in this document exists to prevent those failures, accelerate those processes, and provide the operational transparency that hotel owners, GMs, and engineering directors demand.

## API Design Philosophy

### The API as a First-Class Product

The Triangle Black API is not infrastructure plumbing built after the product is designed. It is the product's structural contract -- the definition of every capability the platform exposes, to every consumer that will ever interact with it.

### API Consumers

| Consumer | Description | Business Context |
|----------|-------------|-----------------|
| Triangle Black Web Application | Primary internal consumer. React/Next.js. Every UI interaction goes through the API. | TB operations team managing hotel properties |
| Triangle Black Mobile Application | Identical API contract. Mobile-optimized payloads. Offline sync via dedicated endpoints. | Field engineers working in plant rooms and basements |
| Triangle Black AI Engine | Internal AI services query and write operational data through the API. | Predictive maintenance, spend anomaly detection, SLA pattern analysis |
| Third-Party Integrations (V2+) | Hotel PMS systems (Oracle OPERA, Cloudbeds), accounting systems, IoT platforms. | Integration with hotel group IT ecosystems |
| Supplier Self-Service Portal (V2+) | External supplier users accessing PO status, RFQ responses, performance data. | Cairo-based HVAC suppliers, Alexandria plumbing contractors |
| Platform Licensees (V3+) | White-label partners consuming the API for their own branded platforms. | Future business model expansion |

### Core Principles

**Principle 1: API First**

The API contract is designed and approved BEFORE any implementation begins. Neither frontend nor backend development starts until the API contract is frozen. All API contracts are defined in OpenAPI 3.1 specification. The spec is the source of truth -- not the implementation. Frontend and backend teams work in parallel using mocked API responses, preventing the most common cause of integration failure: misaligned assumptions.

**Principle 2: Consumer-First Design**

Every API design decision is evaluated from the consumer's perspective. The question is never "what is easy to build?" It is always "what is easy to consume?" An API that is convenient for the backend team but awkward for the frontend team creates technical debt in every consumer, compounded across every version. Every new resource undergoes consumer review with frontend, mobile, and AI team leads before approval.

**Principle 3: Domain Alignment**

API resources map directly to Domain-Driven Design aggregates and bounded contexts. API boundaries respect domain boundaries. When API boundaries and domain boundaries differ, consumers are forced to make cross-domain calls to complete a single business operation, creating coupling, chatty APIs, and brittleness. Every resource must reference its owning aggregate and bounded context from the Domain Architecture document (10-DOMAIN-DRIVEN-DESIGN.md). No resource is approved without this reference.

**Principle 4: Idempotency by Design**

All state-changing operations (POST, PUT, PATCH, DELETE) must be designed for idempotency. Clients can safely retry any operation without risk of duplicate side effects. Mobile networks in Egyptian hotel properties are unreliable. Field engineers in plant rooms will lose connectivity mid-operation. Retried requests must not create duplicate work orders, duplicate purchase orders, or duplicate events. All POST endpoints accept an Idempotency-Key header. Duplicate key detection window: 24 hours.

**Principle 5: Predictable Contracts**

Response shapes must be consistent across all resources. Envelope structure, pagination format, error format, and timestamp format are identical across every endpoint. Inconsistent response shapes force consumers to write custom parsing logic per endpoint, which explodes maintenance cost as the API grows. Every response is validated against the standard envelope schema at CI/CD level before deployment.

**Principle 6: Security by Default**

Every endpoint is private by default. Access is granted explicitly through scopes. No endpoint is public unless explicitly designated and approved by the Security Architect. Security added after the fact is always incomplete. Treating every endpoint as requiring authorization makes the secure path the path of least resistance. CI/CD pipeline fails if an endpoint lacks an explicit security scheme definition in the OpenAPI spec.

**Principle 7: Evolution Without Breaking**

The API must be able to evolve -- adding capabilities, fixing mistakes, introducing new models -- without breaking existing consumers. In a multi-tenant platform serving hotels with different update cadences, it is operationally impossible to force all consumers to upgrade simultaneously. Strict versioning policy applies. Breaking changes require a new API version. Old versions are supported for minimum 18 months.

**Principle 8: Observable by Default**

Every API request must be traceable end-to-end. Correlation IDs, tenant context, user identity, and timing must be available for every request in logs. When a hotel GM reports "the dashboard was slow yesterday at 9am," the team must be able to reconstruct exactly what happened. Without observability, debugging production issues is guesswork. Every response includes an X-Request-ID header. All logs include: tenant_id, user_id, request_id, duration_ms, status_code, endpoint, method.

**Principle 9: Business Capability Traceability**

Every API endpoint must be traceable to a business capability defined in 04-BUSINESS-CAPABILITY-MAP.md. If an endpoint cannot be linked to a specific operational workflow, it does not belong in the API. This ensures the technical architecture never drifts from the business architecture.

### REST Architectural Constraints Applied

**Constraint 1: Uniform Interface** -- All resources exposed consistently. Standard HTTP methods used semantically correctly. Resources identified by URIs. Representations are self-descriptive.

**Constraint 2: Statelessness** -- No server-side session state. Every request contains all context needed to process it. Authentication state is in the token, not the server.

**Constraint 3: Cacheability** -- Responses must declare cacheability explicitly. Reference data (asset categories, supplier categories) is cacheable with defined TTLs. Operational data (work order status, project milestones) is not cached.

**Constraint 4: Layered System** -- Clients do not know if they are talking to an origin server, cache, or load balancer. API Gateway handles routing, rate limiting, and auth before requests reach domain services.

**Constraint 5: Code on Demand (Optional)** -- Not applied in V1. Reserved for future dynamic form schema delivery for configurable workflows.

### HTTP Method Semantics

| Method | Semantic | Safe | Idempotent | Use in TB Platform |
|--------|----------|------|------------|--------------------|
| GET | Read resource(s) | Yes | Yes | Retrieve any resource |
| POST | Create resource / Trigger action | No | No (with Idempotency-Key) | Create work orders, POs, projects, quotations |
| PUT | Full resource replacement | No | Yes | Replace complete resource (rare) |
| PATCH | Partial resource update | No | No | Update status, update fields |
| DELETE | Remove resource | No | Yes | Soft-delete only (no hard deletes) |

**Critical Rule**: The Triangle Black platform never hard-deletes operational records. All DELETE operations set a deleted_at timestamp and is_deleted: true. Records are excluded from default queries. The audit trail is permanent and immutable by design. This is essential for hospitality operations where regulatory compliance requires complete records of every maintenance action, every procurement decision, and every project change.

## API Standards

### URL Structure Standard

```
https://api.triangleblack.com/v{version}/{tenant}/{domain}/{resource}/{id}/{sub-resource}
```

| Component | Format | Example |
|-----------|--------|---------|
| Base URL | Fixed | https://api.triangleblack.com |
| Version | /v{integer} | /v1 |
| Tenant | /{tenant-slug} | /four-seasons-sharm |
| Domain | /{domain} | /crm, /projects, /quotations |
| Resource | /{plural-noun} | /leads, /work-orders |
| Resource ID | /{uuid} | /9f4e2b1a-... |
| Sub-Resource | /{plural-noun} | /comments, /line-items |

**Full Example**:
```
https://api.triangleblack.com/v1/four-seasons-sharm/projects/projects/9f4e2b1a-3c2d-4e5f-8a7b-1d2e3f4a5b6c/milestones
```

### URL Naming Rules

**Resource Names**

1. Always use plural nouns: /work-orders, /suppliers, /purchase-orders
2. Always lowercase: /work-orders, not /WorkOrders
3. Hyphens for multi-word resources (kebab-case): /work-orders, /purchase-requisitions
4. Resources are nouns -- never verbs: POST /work-orders, not POST /createWorkOrder
5. Exception -- actions that do not map to CRUD use a sub-resource path with a verb:
   - POST /work-orders/{id}/transitions (state machine)
   - POST /purchase-orders/{id}/approvals (approval action)
   - POST /projects/{id}/variation-orders (variation request)

**Path Parameter Names**

1. Use the full resource name + _id suffix in JSON: "work_order_id": "uuid"
2. Always use UUID v4 format for resource IDs. Sequential IDs expose record counts (enumeration attack) and create cross-tenant collision risk.
3. Human-readable reference numbers are separate fields:
   - System ID: 9f4e2b1a-3c2d-4e5f-8a7b-1d2e3f4a5b6c
   - Display reference: WO-2024-11-0042

**Query Parameter Names**

1. snake_case for all query parameters: ?assigned_to=user_id, ?created_after=2024-01-01
2. Reserved query parameter names (platform-wide):

| Purpose | Parameter | Example |
|---------|-----------|---------|
| Filtering | ?filter[field]=value | ?filter[status]=OPEN |
| Sorting | ?sort_by=field&sort_dir=asc\|desc | ?sort_by=created_at&sort_dir=desc |
| Pagination | ?page=1&page_size=25 | Standard page-based |
| Search | ?q=search+term | Full-text search |
| Fields | ?fields=id,name,status | Sparse fieldsets |
| Include | ?include=asset,assignee | Related resource inclusion |

### JSON Body Conventions

All JSON field names use snake_case. Enum values use SCREAMING_SNAKE_CASE. Timestamps use ISO 8601 in UTC with Z suffix.

**Request Body Example (Create Project)**:
```json
{
  "title": "Grand Nile Tower Lobby Renovation",
  "project_type": "FIT_OUT",
  "client_id": "uuid",
  "property_id": "uuid",
  "estimated_value": 2500000.00,
  "currency": "EGP",
  "start_date": "2024-12-01",
  "end_date": "2025-06-30",
  "description": "Complete lobby area renovation including flooring, lighting, and reception desk."
}
```

**Response Body Example**:
```json
{
  "data": {
    "id": "9f4e2b1a-3c2d-4e5f-8a7b-1d2e3f4a5b6c",
    "reference_number": "PRJ-2024-0012",
    "title": "Grand Nile Tower Lobby Renovation",
    "status": "PLANNING",
    "property": {
      "id": "uuid",
      "name": "Grand Nile Tower",
      "slug": "grand-nile-tower"
    },
    "created_at": "2024-11-15T12:33:00Z",
    "updated_at": "2024-11-15T12:33:00Z"
  },
  "meta": {
    "request_id": "req_8f2a1b3c4d5e6f7a",
    "timestamp": "2024-11-15T12:33:01Z",
    "api_version": "1.0"
  }
}
```

### DateTime Standards

- Standard: ISO 8601, UTC, full precision
- Format: YYYY-MM-DDTHH:mm:ss.sssZ
- All timestamps stored and transmitted in UTC with Z suffix
- Display layer (frontend) converts to local timezone
- Date-only fields use: YYYY-MM-DD
- Duration fields use ISO 8601 duration: PT2H30M
- Never use Unix timestamps in API responses

**Timestamp Field Naming Convention**:

| Event | Field Name |
|-------|-----------|
| Created | created_at |
| Updated | updated_at |
| Deleted | deleted_at |
| Completed | completed_at |
| Due | due_at (preserves time component) |
| Started | started_at |
| Expires | expires_at |
| Scheduled | scheduled_at |

### Enum Value Standards

All enum values use SCREAMING_SNAKE_CASE.

**Project Types**: FIT_OUT | RENOVATION | MAINTENANCE_PROJECT | NEW_BUILD | CONSULTING

**Project Statuses**: PLANNING | IN_PROGRESS | ON_HOLD | COMPLETED | CANCELLED | CLOSED

**Lead Statuses**: NEW | CONTACTED | QUALIFIED | PROPOSAL_SENT | WON | LOST | INACTIVE

**Opportunity Stages**: QUALIFICATION | NEEDS_ANALYSIS | PROPOSAL | NEGOTIATION | CLOSED_WON | CLOSED_LOST

**Quotation Statuses**: DRAFT | SENT | VIEWED | ACCEPTED | REJECTED | EXPIRED | CONVERTED

**User Roles (Platform-Wide)**:
- TB_SUPER_ADMIN | TB_OPERATIONS_MANAGER | TB_PROCUREMENT_MANAGER
- TB_ENGINEER_SUPERVISOR | TB_FIELD_ENGINEER | TB_ACCOUNT_MANAGER
- CLIENT_GM | CLIENT_ENGINEERING_DIRECTOR | CLIENT_PROCUREMENT | CLIENT_FINANCE | CLIENT_OWNER
- SUPPLIER_CONTACT | SYSTEM

### Domain Prefix Standards for Reference Numbers

Format: {PREFIX}-{YEAR}-{MONTH}-{SEQUENCE}

| Prefix | Entity | Example |
|--------|--------|---------|
| WO- | Work Order | WO-2024-11-0042 |
| PR- | Purchase Requisition | PR-2024-11-0091 |
| PO- | Purchase Order | PO-2024-11-0033 |
| RFQ- | Request for Quote | RFQ-2024-11-0007 |
| SM- | Supplier | SM-2024-0145 |
| PRJ- | Project | PRJ-2024-0012 |
| QTN- | Quotation | QTN-2024-11-0025 |
| LD- | Lead | LD-2024-11-0187 |

### Standard Resource Object Shape

Every resource response follows this standard envelope:

```json
{
  "data": {
    "id": "uuid-v4",
    "reference_number": "HUMAN-READABLE-REF",
    "type": "RESOURCE_TYPE_ENUM",
    "status": "STATUS_ENUM",
    "attributes": {},
    "relationships": {
      "related_resource": {
        "id": "uuid",
        "type": "related_resource_type",
        "reference_number": "REF",
        "_links": {
          "self": "https://api.triangleblack.com/v1/{tenant}/domain/resources/uuid"
        }
      }
    },
    "metadata": {
      "created_by": { "id": "uuid", "full_name": "string" },
      "updated_by": { "id": "uuid", "full_name": "string" },
      "created_at": "ISO-8601",
      "updated_at": "ISO-8601",
      "deleted_at": null,
      "is_deleted": false,
      "version": 1
    },
    "_links": {
      "self": "https://api.triangleblack.com/v1/{tenant}/domain/resources/uuid"
    }
  },
  "meta": {
    "request_id": "req_unique_id",
    "timestamp": "ISO-8601",
    "api_version": "1.0"
  }
}
```

## Authentication & Authorization

### Authentication Architecture

```
CLIENT APPLICATION
      |
      | 1. Authentication Request (credentials / SSO token)
      v
API GATEWAY (Entry Point)
      |
      | 2. Route auth requests to Auth Service
      v
AUTH SERVICE (Identity Domain)
      | Validates credentials
      | Issues JWT Access Token + Refresh Token
      | Enforces MFA when required
      |
      | 3. Returns tokens to client
      v
CLIENT STORES TOKENS
      |
      | 4. Subsequent API requests include:
      |    Authorization: Bearer {access_token}
      |    X-Tenant-ID: {tenant_slug}
      v
API GATEWAY (Token Validation)
      | Validates JWT signature
      | Extracts claims
      | Checks tenant context
      | Enforces rate limits
      |
      | 5. Enriched request context forwarded to domain service
      v
DOMAIN SERVICE
      | Applies RBAC / ABAC authorization
      | Enforces tenant data isolation
```

### Token Design

**Access Token (JWT)**

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT",
    "kid": "tb-signing-key-2024-v1"
  },
  "payload": {
    "iss": "https://auth.triangleblack.com",
    "sub": "9f4e2b1a-3c2d-4e5f-8a7b-1d2e3f4a5b6c",
    "aud": ["https://api.triangleblack.com"],
    "exp": 1700000900,
    "iat": 1699997300,
    "jti": "unique-token-id-for-revocation",
    "tenant_id": "four-seasons-sharm",
    "tenant_slug": "four-seasons-sharm",
    "user_id": "9f4e2b1a-3c2d-4e5f-8a7b-1d2e3f4a5b6c",
    "full_name": "Hassan Farouk",
    "role": "TB_FIELD_ENGINEER",
    "scopes": [
      "work_orders:read",
      "work_orders:write",
      "assets:read",
      "notifications:read"
    ],
    "property_ids": ["prop-uuid-1"],
    "mfa_verified": true,
    "session_id": "session-uuid"
  }
}
```

**Token Lifecycle**

| Token | Expiry | Storage | Purpose |
|-------|--------|---------|---------|
| Access Token | 15 minutes | Memory only (never localStorage -- XSS risk) | Authorize every API request |
| Refresh Token | 7 days (sliding, resets on use) | HttpOnly, Secure, SameSite=Strict cookie | Obtain new access tokens |
| Mobile Access Token | 30 minutes | Secure device keychain | Extended for field use |
| Mobile Refresh Token | 30 days | Secure device keychain | Field engineers do not re-auth daily |
| Offline Token | 48 hours | Signed JWT in keychain | NFR-A-03 compliance for offline operation |

**OAuth 2.0 Grant Types**

| Grant | Used By | Purpose |
|-------|---------|---------|
| Authorization Code + PKCE | Web, Mobile | Standard auth with code exchange protection |
| Client Credentials | AI service, integrations | Machine-to-machine, no human user |
| Device Authorization (RFC 8628) | Shared field devices | Limited-input device setup |
| SAML 2.0 (V2+) | Enterprise hotel groups | Corporate IdP (Microsoft Entra ID, Okta) |

### Role-Based Access Control (RBAC)

**Scope Naming Convention**: {resource}:{action}

| Domain | Scopes | Description |
|--------|--------|-------------|
| CRM | leads:read, leads:write, leads:admin, opportunities:read, opportunities:write, accounts:read, accounts:write | Sales pipeline management |
| Projects | projects:read, projects:write, projects:admin, milestones:read, milestones:write | Project delivery management |
| Quotations | quotations:read, quotations:write, quotations:approve, rfqs:read, rfqs:write, boqs:read, boqs:write | Quotation and BOQ lifecycle |
| Work Orders | work_orders:read, work_orders:write, work_orders:delete, work_orders:admin | Engineering operations |
| Procurement | purchase_requisitions:read, purchase_requisitions:write, purchase_orders:read, purchase_orders:write, purchase_orders:approve, invoices:read, invoices:match | Procurement lifecycle |
| Suppliers | suppliers:read, suppliers:write, suppliers:qualify, suppliers:admin | Supplier management |
| Intelligence | dashboards:read, reports:read, reports:generate, reports:export, ai_insights:read | Executive reporting |
| Administration | users:read, users:write, users:admin, properties:read, properties:write, properties:admin, roles:admin, audit_logs:read | Platform configuration |

**Role-to-Scope Mapping (Key Scopes)**

| Scope | SUPER | OPS | PROC | ACCT_MGR | C_GM | C_OWNER | FIELD | SUPP |
|-------|-------|-----|------|----------|------|---------|-------|------|
| leads:read | Yes | Yes | -- | Yes | -- | -- | -- | -- |
| leads:write | Yes | Yes | -- | Yes | -- | -- | -- | -- |
| projects:read | Yes | Yes | Yes | Yes | Yes | Yes | -- | -- |
| projects:write | Yes | Yes | -- | Yes | -- | -- | -- | -- |
| quotations:read | Yes | Yes | Yes | Yes | Yes | -- | -- | -- |
| quotations:write | Yes | Yes | Yes | Yes | -- | -- | -- | -- |
| work_orders:read | Yes | Yes | Yes | -- | Yes | Yes | Yes* | -- |
| work_orders:write | Yes | Yes | -- | -- | -- | -- | Yes* | -- |
| purchase_orders:approve | Yes | Yes | Yes | -- | Yes** | -- | -- | -- |
| suppliers:read | Yes | Yes | Yes | -- | -- | -- | -- | Own |
| dashboards:read | Yes | Yes | Yes | Yes | Yes | Yes | -- | -- |
| audit_logs:read | Yes | -- | -- | -- | -- | -- | -- | -- |

* Field engineers see only their own assigned work orders
** Client GMs have approval authority only within their configured value threshold

### Attribute-Based Access Control (ABAC)

Fine-grained rules applied on top of RBAC:

**Rule 1: Tenant Isolation (Always Enforced)**
- Condition: request.tenant_id == resource.tenant_id
- Effect: DENY if mismatch -- regardless of any other permission
- Override: TB_SUPER_ADMIN only, with audit log entry

**Rule 2: Property Scope**
- Condition: user.property_ids CONTAINS resource.property_id
- Effect: DENY if user not assigned to that property
- Override: TB_SUPER_ADMIN, TB_OPERATIONS_MANAGER (cross-property access)

**Rule 3: Field Engineer Own Records**
- Condition: user.role == TB_FIELD_ENGINEER AND resource.assigned_to != user.id
- Effect: DENY write access to other engineers' work orders
- Exception: Supervisor can override assignment

**Rule 4: Value-Threshold Approval**
- Condition: resource.total_value > user.approval_limit
- Effect: DENY approval action; escalate to higher authority
- Configuration: approval_limit is configurable per user per property

**Rule 5: Soft-Deleted Resource Access**
- Condition: resource.is_deleted == true
- Effect: DENY access for all roles except TB_SUPER_ADMIN
- Audit: All soft-deleted record access is logged

### Client Portal Authentication

The Client Portal serves hotel client stakeholders (CLIENT_GM, CLIENT_ENGINEERING_DIRECTOR, CLIENT_PROCUREMENT, CLIENT_FINANCE, CLIENT_OWNER) and requires dedicated authentication considerations:

- Client users are provisioned by Triangle Black's operations team
- Client portal users see only their own property's data
- Client portal users have read-only access to operational data by default
- Client GMs may have approval authority within configured thresholds
- MFA is mandatory for all client portal roles
- SSO via SAML 2.0 is available for enterprise hotel group clients (V2+)

### Multi-Factor Authentication (MFA)

| Role | MFA Required | Methods Supported |
|------|-------------|-------------------|
| TB_SUPER_ADMIN | MANDATORY | TOTP + Hardware Key |
| TB_OPERATIONS_MANAGER | MANDATORY | TOTP + SMS |
| TB_PROCUREMENT_MANAGER | MANDATORY | TOTP + SMS |
| TB_ENGINEER_SUPERVISOR | MANDATORY | TOTP + SMS |
| TB_FIELD_ENGINEER | OPTIONAL V1 | SMS |
| TB_ACCOUNT_MANAGER | MANDATORY | TOTP + SMS |
| CLIENT_GM | MANDATORY | TOTP + SMS |
| CLIENT_OWNER | MANDATORY | TOTP + Hardware Key |
| CLIENT_ENGINEERING_DIR | MANDATORY | TOTP + SMS |
| CLIENT_PROCUREMENT | MANDATORY | TOTP + SMS |
| CLIENT_FINANCE | MANDATORY | TOTP + SMS |
| SUPPLIER_CONTACT | OPTIONAL V1 | Email OTP |

**Step-up Authentication** is required for sensitive operations within an active session:
- Approving quotations above EGP 50,000
- Changing user roles or permissions
- Exporting bulk operational data
- Modifying supplier compliance status
- Any TB_SUPER_ADMIN configuration change

### API Key Authentication (Machine-to-Machine)

- Format: tb_{environment}_{32-character-random-hex}
- Example: tb_prod_a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6
- Created per integration, not per user
- Each API key has an explicit scope list
- Associated with a tenant
- Never has admin scopes
- Configurable expiry (max: 1 year), annual rotation enforced
- Transmitted via X-API-Key header, never in URL or body
- Hashed (SHA-256) in database, shown to user ONCE at creation

### Security Headers on All Responses

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Cache-Control: no-store
Pragma: no-cache
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
X-Request-ID: {correlation-id}
X-RateLimit-Limit: {limit}
X-RateLimit-Remaining: {remaining}
X-RateLimit-Reset: {unix-timestamp}
```

## API Endpoint Catalog -- V1

### Public Website API

The public website serves Triangle Black's marketing presence and lead generation. These endpoints are unauthenticated but aggressively rate-limited.

| Method | URL | Description | Auth | Business Capability |
|--------|-----|-------------|------|---------------------|
| GET | /v1/public/pages/{slug} | Retrieve a public page (services, about, case studies) | None | Brand Presence |
| GET | /v1/public/case-studies | List published case studies for portfolio display | None | Business Development |
| GET | /v1/public/case-studies/{slug} | Retrieve a specific case study with project details | None | Trust Building |
| GET | /v1/public/services | List Triangle Black service offerings | None | Service Discovery |
| GET | /v1/public/testimonials | List client testimonials | None | Social Proof |
| POST | /v1/public/contact-inquiries | Submit a contact form / inquiry | Rate-limited | Lead Generation |
| POST | /v1/public/newsletter-subscribe | Subscribe to marketing newsletter | Rate-limited | Audience Building |
| GET | /v1/health | Platform health check endpoint | None | Operational Monitoring |

**POST /v1/public/contact-inquiries** -- Request/Response

Request:
```json
{
  "full_name": "string",
  "email": "string",
  "phone": "string",
  "company_name": "string",
  "property_type": "HOTEL | RESORT | MIXED_USE",
  "property_name": "string",
  "message": "string",
  "interest_area": "ENGINEERING | MAINTENANCE | PROJECTS | PROCUREMENT | OTHER",
  "source": "WEBSITE | REFERRAL | LINKEDIN | EVENT"
}
```

Response 201:
```json
{
  "data": {
    "id": "uuid",
    "status": "RECEIVED",
    "created_at": "2024-11-15T12:33:00Z"
  },
  "meta": { "request_id": "req_...", "timestamp": "...", "api_version": "1.0" }
}
```

Permission: None (public endpoint, rate limited to 10 requests/minute/IP)
Business Capability: Lead Generation (04-BUSINESS-CAPABILITY-MAP: Business Development > Lead Capture)

---

### CRM API

The CRM module manages Triangle Black's sales pipeline: leads from hotel owners and GMs, opportunities for engineering projects, property accounts, and relationship management. This is the revenue engine -- every lead represents a potential hospitality client whose property operations Triangle Black could manage.

#### Leads

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/crm/leads | List leads with filtering, sorting, pagination | leads:read | Pipeline Management |
| POST | /v1/{tenant}/crm/leads | Create a new lead | leads:write | Lead Capture |
| GET | /v1/{tenant}/crm/leads/{id} | Retrieve lead with full detail | leads:read | Lead Review |
| PATCH | /v1/{tenant}/crm/leads/{id} | Update lead fields (partial) | leads:write | Lead Qualification |
| POST | /v1/{tenant}/crm/leads/{id}/transitions | Transition lead status (state machine) | leads:write | Pipeline Progression |
| DELETE | /v1/{tenant}/crm/leads/{id} | Soft-delete a lead | leads:admin | Data Management |
| GET | /v1/{tenant}/crm/leads/{id}/activities | List activities on a lead | leads:read | Interaction Tracking |
| POST | /v1/{tenant}/crm/leads/{id}/activities | Log an activity (call, meeting, email) | leads:write | Interaction Logging |
| POST | /v1/{tenant}/crm/leads/{id}/convert-to-opportunity | Convert a qualified lead to an opportunity | leads:write, opportunities:write | Pipeline Conversion |
| GET | /v1/{tenant}/crm/leads/{id}/notes | List notes on a lead | leads:read | Context Preservation |
| POST | /v1/{tenant}/crm/leads/{id}/notes | Add a note to a lead | leads:write | Context Preservation |

**GET /v1/{tenant}/crm/leads** -- Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| status | string | -- | NEW, CONTACTED, QUALIFIED, PROPOSAL_SENT, WON, LOST, INACTIVE |
| source | string | -- | WEBSITE, REFERRAL, LINKEDIN, EVENT, COLD_OUTREACH |
| assigned_to | uuid | -- | Filter by account manager |
| property_type | string | -- | HOTEL, RESORT, MIXED_USE |
| region | string | -- | CAIRO, ALEXANDRIA, SHARM, HURGHADA, OTHER |
| estimated_value_min | number | -- | Minimum estimated project value (EGP) |
| estimated_value_max | number | -- | Maximum estimated project value (EGP) |
| created_after | string | -- | ISO 8601 datetime |
| created_before | string | -- | ISO 8601 datetime |
| q | string | -- | Full-text search on name, company, property |
| page | integer | 1 | Page number |
| page_size | integer | 25 | Items per page (max 100) |
| sort_by | string | created_at | Sort field |
| sort_dir | string | desc | asc or desc |
| include | string | -- | assigned_to, property, activities_count |

**POST /v1/{tenant}/crm/leads** -- Request Body

```json
{
  "contact_person": {
    "full_name": "Ibrahim Mansour",
    "title": "General Manager",
    "email": "ibrahim@grandnile.com",
    "phone": "+20-2-2735-0000"
  },
  "company_name": "Grand Nile Hotel Group",
  "property_name": "Grand Nile Tower",
  "property_type": "HOTEL",
  "region": "CAIRO",
  "estimated_value": 500000.00,
  "currency": "EGP",
  "source": "REFERRAL",
  "interest_areas": ["ENGINEERING", "MAINTENANCE", "PROJECTS"],
  "description": "Seeking comprehensive engineering operations management for 350-room property.",
  "assigned_to": "uuid",
  "tags": ["luxury", "cairo", "referral-ahmed"]
}
```

**POST /v1/{tenant}/crm/leads/{id}/transitions** -- State Machine

Allowed transitions:
- NEW -> CONTACTED (first outreach made)
- CONTACTED -> QUALIFIED (meets ICP criteria)
- CONTACTED -> INACTIVE (no response after follow-ups)
- QUALIFIED -> PROPOSAL_SENT (proposal delivered to client)
- QUALIFIED -> INACTIVE (decided not to pursue)
- PROPOSAL_SENT -> WON (client signed agreement)
- PROPOSAL_SENT -> LOST (client chose competitor or declined)
- WON -> (terminal -- creates Account + first Opportunity)
- LOST -> NEW (re-engagement, creates new lead)

Request body:
```json
{
  "transition": "QUALIFY",
  "notes": "Met with GM. 350-room luxury property in Cairo. Currently managing engineering in-house. Budget approved for Q1 2025.",
  "next_follow_up_at": "2024-11-20T10:00:00Z"
}
```

#### Opportunities

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/crm/opportunities | List opportunities with pipeline filtering | opportunities:read | Pipeline Visibility |
| POST | /v1/{tenant}/crm/opportunities | Create a new opportunity | opportunities:write | Deal Creation |
| GET | /v1/{tenant}/crm/opportunities/{id} | Retrieve opportunity with full detail | opportunities:read | Deal Review |
| PATCH | /v1/{tenant}/crm/opportunities/{id} | Update opportunity fields | opportunities:write | Deal Management |
| POST | /v1/{tenant}/crm/opportunities/{id}/transitions | Move opportunity through pipeline stages | opportunities:write | Pipeline Progression |
| GET | /v1/{tenant}/crm/opportunities/{id}/activities | List activities on an opportunity | opportunities:read | Interaction History |
| POST | /v1/{tenant}/crm/opportunities/{id}/activities | Log an activity | opportunities:write | Interaction Logging |
| GET | /v1/{tenant}/crm/opportunities/{id}/quotations | List linked quotations | quotations:read | Proposal Tracking |
| POST | /v1/{tenant}/crm/opportunities/{id}/quotations | Create a quotation from opportunity | quotations:write | Proposal Creation |
| GET | /v1/{tenant}/crm/opportunities/pipeline | Retrieve pipeline summary by stage | opportunities:read | Pipeline Analytics |

**GET /v1/{tenant}/crm/opportunities/pipeline** -- Response 200

This endpoint provides the CRM pipeline view that the CEO and Account Managers use to forecast revenue.

```json
{
  "data": {
    "stages": [
      {
        "stage": "QUALIFICATION",
        "count": 12,
        "total_value": 4800000.00,
        "weighted_value": 480000.00,
        "currency": "EGP",
        "opportunities": [
          {
            "id": "uuid",
            "title": "Sofitel Cairo Maadi Engineering Management",
            "account": { "id": "uuid", "name": "Sofitel Cairo Maadi" },
            "estimated_value": 800000.00,
            "probability": 20,
            "next_step": "Site visit scheduled Nov 20"
          }
        ]
      },
      {
        "stage": "PROPOSAL",
        "count": 5,
        "total_value": 6500000.00,
        "weighted_value": 3250000.00,
        "currency": "EGP"
      },
      {
        "stage": "NEGOTIATION",
        "count": 3,
        "total_value": 4200000.00,
        "weighted_value": 3360000.00,
        "currency": "EGP"
      }
    ],
    "total_pipeline_value": 15500000.00,
    "total_weighted_value": 11490000.00,
    "currency": "EGP"
  },
  "meta": { "request_id": "...", "timestamp": "...", "api_version": "1.0" }
}
```

Permission: opportunities:read
Business Capability: Pipeline Analytics (04-BUSINESS-CAPABILITY-MAP: Business Development > Revenue Forecasting)

#### Accounts (Properties as Clients)

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/crm/accounts | List client accounts | accounts:read | Client Portfolio |
| POST | /v1/{tenant}/crm/accounts | Create a new client account | accounts:write | Client Onboarding |
| GET | /v1/{tenant}/crm/accounts/{id} | Retrieve account with full profile | accounts:read | Client Review |
| PATCH | /v1/{tenant}/crm/accounts/{id} | Update account information | accounts:write | Account Management |
| GET | /v1/{tenant}/crm/accounts/{id}/contacts | List contacts at this account | accounts:read | Relationship Management |
| POST | /v1/{tenant}/crm/accounts/{id}/contacts | Add a contact to the account | accounts:write | Contact Management |
| GET | /v1/{tenant}/crm/accounts/{id}/properties | List properties under this account | accounts:read | Property Portfolio |
| GET | /v1/{tenant}/crm/accounts/{id}/opportunities | List opportunities for this account | opportunities:read | Revenue History |
| GET | /v1/{tenant}/crm/accounts/{id}/active-projects | List active projects for this account | projects:read | Engagement Tracking |
| GET | /v1/{tenant}/crm/accounts/{id}/revenue-summary | Revenue summary for this account | accounts:read | Revenue Analytics |

#### Contacts

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/crm/contacts | List all contacts across accounts | leads:read | Contact Directory |
| POST | /v1/{tenant}/crm/contacts | Create a new contact | leads:write | Contact Creation |
| GET | /v1/{tenant}/crm/contacts/{id} | Retrieve contact detail | leads:read | Contact Review |
| PATCH | /v1/{tenant}/crm/contacts/{id} | Update contact information | leads:write | Contact Management |
| GET | /v1/{tenant}/crm/contacts/{id}/activities | Contact interaction history | leads:read | Relationship History |
| POST | /v1/{tenant}/crm/contacts/{id}/activities | Log interaction with contact | leads:write | Activity Logging |

#### Activities

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/crm/activities | List activities with filtering | leads:read | Activity Feed |
| POST | /v1/{tenant}/crm/activities | Create a standalone activity | leads:write | Activity Logging |
| GET | /v1/{tenant}/crm/activities/{id} | Retrieve activity detail | leads:read | Activity Review |
| PATCH | /v1/{tenant}/crm/activities/{id} | Update activity (notes, follow-up) | leads:write | Activity Update |

---

### Projects API

The Projects module manages Triangle Black's capital projects -- from hotel lobby renovations in Cairo to full HVAC system installations in Sharm El Sheikh. Every project represents a significant investment by a hospitality client, and the API must provide end-to-end traceability from scope definition through handover.

#### Projects

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/projects/projects | List projects with status filtering | projects:read | Project Portfolio |
| POST | /v1/{tenant}/projects/projects | Create a new project | projects:write | Project Initiation |
| GET | /v1/{tenant}/projects/projects/{id} | Retrieve project with full detail | projects:read | Project Dashboard |
| PATCH | /v1/{tenant}/projects/projects/{id} | Update project fields | projects:write | Project Management |
| POST | /v1/{tenant}/projects/projects/{id}/transitions | Transition project status | projects:write | Project Lifecycle |
| GET | /v1/{tenant}/projects/projects/{id}/timeline | Retrieve project timeline data | projects:read | Schedule Management |
| GET | /v1/{tenant}/projects/projects/{id}/budget-summary | Budget tracking summary | projects:read | Financial Control |

**POST /v1/{tenant}/projects/projects** -- Request Body

```json
{
  "title": "Sofitel Cairo Maadi Pool Area Renovation",
  "project_type": "RENOVATION",
  "client_id": "uuid",
  "property_id": "uuid",
  "description": "Complete renovation of outdoor pool area including tile replacement, lighting upgrade, and landscaping.",
  "estimated_value": 1800000.00,
  "currency": "EGP",
  "start_date": "2024-12-01",
  "end_date": "2025-03-31",
  "project_manager_id": "uuid",
  "scope_of_work": "string",
  "terms": "NET_30",
  "tags": ["pool", "renovation", "cairo", "sofitel"]
}
```

Permission: projects:write
Idempotency: Idempotency-Key header required
Business Capability: Project Initiation (04-BUSINESS-CAPABILITY-MAP: Project Delivery > Project Setup)

**POST /v1/{tenant}/projects/projects/{id}/transitions** -- Allowed Transitions

- PLANNING -> IN_PROGRESS (project kickoff)
- IN_PROGRESS -> ON_HOLD (client-requested pause)
- ON_HOLD -> IN_PROGRESS (resumed)
- IN_PROGRESS -> COMPLETED (all milestones done, snag list clear)
- COMPLETED -> CLOSED (client sign-off received)
- PLANNING -> CANCELLED (before work begins)
- IN_PROGRESS -> CANCELLED (with approval and documentation)

#### Milestones

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/projects/projects/{id}/milestones | List project milestones | milestones:read | Schedule Tracking |
| POST | /v1/{tenant}/projects/projects/{id}/milestones | Create a milestone | milestones:write | Schedule Planning |
| GET | /v1/{tenant}/projects/projects/{id}/milestones/{mid} | Retrieve milestone detail | milestones:read | Milestone Review |
| PATCH | /v1/{tenant}/projects/projects/{id}/milestones/{mid} | Update milestone | milestones:write | Milestone Management |
| POST | /v1/{tenant}/projects/projects/{id}/milestones/{mid}/transitions | Transition milestone status | milestones:write | Progress Tracking |
| DELETE | /v1/{tenant}/projects/projects/{id}/milestones/{mid} | Soft-delete milestone | projects:admin | Schedule Adjustment |

#### Tasks

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/projects/projects/{id}/tasks | List project tasks | projects:read | Task Management |
| POST | /v1/{tenant}/projects/projects/{id}/tasks | Create a project task | projects:write | Task Assignment |
| GET | /v1/{tenant}/projects/projects/{id}/tasks/{tid} | Retrieve task detail | projects:read | Task Review |
| PATCH | /v1/{tenant}/projects/projects/{id}/tasks/{tid} | Update task fields | projects:write | Task Update |
| POST | /v1/{tenant}/projects/projects/{id}/tasks/{tid}/transitions | Transition task status | projects:write | Task Progression |
| POST | /v1/{tenant}/projects/projects/{id}/tasks/bulk-update | Bulk update multiple tasks | projects:write | Batch Operations |

#### Files

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/projects/projects/{id}/files | List project files | projects:read | Document Access |
| POST | /v1/{tenant}/projects/projects/{id}/files | Upload project file | projects:write | Document Upload |
| GET | /v1/{tenant}/projects/projects/{id}/files/{fid} | Download / view file | projects:read | Document Retrieval |
| PATCH | /v1/{tenant}/projects/projects/{id}/files/{fid} | Update file metadata (name, category) | projects:write | Document Management |
| DELETE | /v1/{tenant}/projects/projects/{id}/files/{fid} | Soft-delete file | projects:admin | Document Control |
| GET | /v1/{tenant}/projects/projects/{id}/files/{fid}/versions | List file versions | projects:read | Version History |

#### Snag Items

Snag lists are critical in hospitality project delivery. A hotel cannot open a renovated area until every snag item is resolved. This endpoint group manages the pre-handover punch list.

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/projects/projects/{id}/snags | List snag items | projects:read | Quality Control |
| POST | /v1/{tenant}/projects/projects/{id}/snags | Create a snag item | projects:write | Defect Recording |
| GET | /v1/{tenant}/projects/projects/{id}/snags/{sid} | Retrieve snag detail | projects:read | Defect Review |
| PATCH | /v1/{tenant}/projects/projects/{id}/snags/{sid} | Update snag (assign, update description) | projects:write | Defect Management |
| POST | /v1/{tenant}/projects/projects/{id}/snags/{sid}/transitions | Resolve or reopen snag | projects:write | Resolution Tracking |
| GET | /v1/{tenant}/projects/projects/{id}/snags/summary | Snag list summary (open, resolved, by category) | projects:read | Handover Readiness |

#### Variation Orders

Variation orders track scope changes and their financial impact -- essential for projects where clients frequently request changes mid-execution.

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/projects/projects/{id}/variation-orders | List variation orders | projects:read | Change Management |
| POST | /v1/{tenant}/projects/projects/{id}/variation-orders | Submit a variation order | projects:write | Change Request |
| GET | /v1/{tenant}/projects/projects/{id}/variation-orders/{vid} | Retrieve variation detail | projects:read | Change Review |
| PATCH | /v1/{tenant}/projects/projects/{id}/variation-orders/{vid} | Update variation (add details, revise cost) | projects:write | Change Management |
| POST | /v1/{tenant}/projects/projects/{id}/variation-orders/{vid}/transitions | Approve or reject variation | projects:write, purchase_orders:approve | Change Approval |
| GET | /v1/{tenant}/projects/projects/{id}/variation-orders/summary | Financial impact summary | projects:read | Budget Impact Analysis |

---

### Quotations API

The Quotations module manages Triangle Black's pricing workflow: from receiving RFQs for hospitality projects, through Bill of Quantities (BOQ) preparation, to delivering client quotations and securing approvals. This is where Triangle Black converts its engineering expertise into revenue.

#### RFQs (Requests for Quote -- Inbound)

These are requests received from clients or generated internally for procurement purposes.

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/quotations/rfqs | List RFQs | rfqs:read | RFQ Tracking |
| POST | /v1/{tenant}/quotations/rfqs | Create an RFQ | rfqs:write | RFQ Creation |
| GET | /v1/{tenant}/quotations/rfqs/{id} | Retrieve RFQ with full detail | rfqs:read | RFQ Review |
| PATCH | /v1/{tenant}/quotations/rfqs/{id} | Update RFQ fields | rfqs:write | RFQ Management |
| POST | /v1/{tenant}/quotations/rfqs/{id}/transitions | Transition RFQ status | rfqs:write | RFQ Lifecycle |
| GET | /v1/{tenant}/quotations/rfqs/{id}/supplier-quotes | List received supplier quotes | rfqs:read | Quote Comparison |
| POST | /v1/{tenant}/quotations/rfqs/{id}/supplier-quotes | Record a supplier quote response | rfqs:write | Quote Capture |
| POST | /v1/{tenant}/quotations/rfqs/{id}/convert-to-quotation | Convert RFQ to client quotation | quotations:write | Quotation Generation |

#### Supplier Quotations

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/quotations/supplier-quotes | List supplier quotes (cross-RFQ) | rfqs:read | Sourcing Analytics |
| GET | /v1/{tenant}/quotations/supplier-quotes/{id} | Retrieve supplier quote detail | rfqs:read | Quote Analysis |
| PATCH | /v1/{tenant}/quotations/supplier-quotes/{id} | Update quote (terms, delivery) | rfqs:write | Quote Management |
| POST | /v1/{tenant}/quotations/supplier-quotes/{id}/transitions | Accept, reject, or negotiate quote | rfqs:write | Procurement Decision |
| GET | /v1/{tenant}/quotations/supplier-quotes/{id}/comparison | Compare this quote against others for same RFQ | rfqs:read | Competitive Analysis |

#### BOQs (Bills of Quantities)

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/quotations/boqs | List BOQs | boqs:read | Cost Estimation |
| POST | /v1/{tenant}/quotations/boqs | Create a new BOQ | boqs:write | BOQ Creation |
| GET | /v1/{tenant}/quotations/boqs/{id} | Retrieve BOQ with line items | boqs:read | BOQ Review |
| PATCH | /v1/{tenant}/quotations/boqs/{id} | Update BOQ metadata | boqs:write | BOQ Management |
| GET | /v1/{tenant}/quotations/boqs/{id}/line-items | List BOQ line items | boqs:read | Line Item Detail |
| POST | /v1/{tenant}/quotations/boqs/{id}/line-items | Add a line item | boqs:write | BOQ Building |
| PATCH | /v1/{tenant}/quotations/boqs/{id}/line-items/{lid} | Update a line item | boqs:write | Cost Adjustment |
| DELETE | /v1/{tenant}/quotations/boqs/{id}/line-items/{lid} | Remove a line item | boqs:write | BOQ Editing |
| POST | /v1/{tenant}/quotations/boqs/{id}/calculate-margins | Calculate profit margins | boqs:read | Pricing Analysis |
| GET | /v1/{tenant}/quotations/boqs/{id}/export-pdf | Generate BOQ PDF | boqs:read | Document Generation |

#### Quotations (Client-Facing)

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/quotations/quotations | List client quotations | quotations:read | Quotation Portfolio |
| POST | /v1/{tenant}/quotations/quotations | Create a client quotation | quotations:write | Quotation Creation |
| GET | /v1/{tenant}/quotations/quotations/{id} | Retrieve quotation with full detail | quotations:read | Quotation Review |
| PATCH | /v1/{tenant}/quotations/quotations/{id} | Update quotation | quotations:write | Quotation Editing |
| POST | /v1/{tenant}/quotations/quotations/{id}/transitions | Send, accept, reject, expire quotation | quotations:write | Quotation Lifecycle |
| GET | /v1/{tenant}/quotations/quotations/{id}/pdf | Generate quotation PDF | quotations:read | Document Delivery |
| POST | /v1/{tenant}/quotations/quotations/{id}/send | Send quotation to client | quotations:write | Client Communication |
| GET | /v1/{tenant}/quotations/quotations/{id}/version-history | List quotation versions | quotations:read | Revision Tracking |
| POST | /v1/{tenant}/quotations/quotations/{id}/create-revision | Create a new revision | quotations:write | Quotation Revision |
| POST | /v1/{tenant}/quotations/quotations/{id}/convert-to-project | Convert accepted quotation to project | projects:write | Project Creation |

**POST /v1/{tenant}/quotations/quotations/{id}/transitions** -- Allowed Transitions

- DRAFT -> SENT (sent to client)
- SENT -> VIEWED (client opened the quotation)
- VIEWED -> ACCEPTED (client approved the quotation)
- VIEWED -> REJECTED (client declined)
- SENT -> EXPIRED (expiry date passed without action)
- ACCEPTED -> CONVERTED (project created from quotation)
- REJECTED -> DRAFT (revise and resend)
- EXPIRED -> DRAFT (revise and resend)

#### Approvals

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/quotations/approvals | List pending approvals | quotations:approve | Approval Queue |
| POST | /v1/{tenant}/quotations/approvals/{id}/approve | Approve a quotation | quotations:approve | Pricing Approval |
| POST | /v1/{tenant}/quotations/approvals/{id}/reject | Reject a quotation | quotations:approve | Price Rejection |
| POST | /v1/{tenant}/quotations/approvals/{id}/request-revision | Request changes | quotations:approve | Revision Request |
| GET | /v1/{tenant}/quotations/approvals/{id}/history | Approval history chain | quotations:read | Audit Trail |

**POST /v1/{tenant}/quotations/approvals/{id}/approve** -- Request Body

```json
{
  "decision": "APPROVED",
  "notes": "Approved at current pricing. Margin meets minimum threshold.",
  "conditions": "Client must confirm scope within 14 days."
}
```

Response 403 (Approval Limit Exceeded):
```json
{
  "error": {
    "code": "APPROVAL_LIMIT_EXCEEDED",
    "message": "Your approval authority is EGP 500,000. This quotation totals EGP 1,800,000. Escalation required.",
    "user_approval_limit": 500000.00,
    "quotation_total": 1800000.00,
    "currency": "EGP",
    "required_approver_role": "TB_OPERATIONS_MANAGER"
  }
}
```

---

### Client Portal API

The Client Portal provides hotel clients with operational transparency. A GM at the Four Seasons Sharm El Sheikh logs in to see their project status, review quotations, check invoices, and communicate with the Triangle Black team -- all through a read-first, carefully scoped API.

#### Dashboard

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/portal/dashboard | Client portal dashboard data | dashboards:read (client) | Operational Visibility |
| GET | /v1/{tenant}/portal/dashboard/health-score | Property health score | dashboards:read (client) | Performance Monitoring |
| GET | /v1/{tenant}/portal/dashboard/alerts | Active alerts for client's property | dashboards:read (client) | Issue Awareness |
| GET | /v1/{tenant}/portal/dashboard/summary | KPI summary cards | dashboards:read (client) | Executive Overview |

**GET /v1/{tenant}/portal/dashboard** -- Response 200

```json
{
  "data": {
    "property": {
      "id": "uuid",
      "name": "Four Seasons Sharm El Sheikh",
      "slug": "four-seasons-sharm"
    },
    "health_score": {
      "overall": 82,
      "grade": "B+",
      "trend": "IMPROVING",
      "trend_change": +4
    },
    "work_orders": {
      "total_open": 14,
      "in_progress": 9,
      "overdue": 2,
      "completed_today": 23
    },
    "projects": {
      "active_count": 3,
      "next_milestone": {
        "project_name": "Pool Area Renovation",
        "milestone": "Tile Installation Complete",
        "due_date": "2024-12-15"
      }
    },
    "procurement": {
      "spend_mtd": 142500.00,
      "budget_mtd": 180000.00,
      "budget_utilization_pct": 79.2,
      "currency": "EGP"
    },
    "alerts": [
      {
        "id": "uuid",
        "severity": "HIGH",
        "message": "WO-0039 SLA breached: HVAC Floor 4",
        "created_at": "2024-11-15T10:15:00Z"
      }
    ]
  },
  "meta": { "request_id": "...", "timestamp": "...", "api_version": "1.0" }
}
```

ABAC: Client users see only their own property's data. Cross-property access denied.
Business Capability: Operational Transparency (04-BUSINESS-CAPABILITY-MAP: Client Relationship > Portal Visibility)

#### Projects (Client View)

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/portal/projects | List client's active projects | dashboards:read (client) | Project Visibility |
| GET | /v1/{tenant}/portal/projects/{id} | Project detail (client-scoped) | dashboards:read (client) | Project Monitoring |
| GET | /v1/{tenant}/portal/projects/{id}/milestones | Milestone timeline | dashboards:read (client) | Schedule Visibility |
| GET | /v1/{tenant}/portal/projects/{id}/documents | Project documents | dashboards:read (client) | Document Access |
| GET | /v1/{tenant}/portal/projects/{id}/snags | Snag list (client view) | dashboards:read (client) | Quality Visibility |
| GET | /v1/{tenant}/portal/projects/{id}/variation-orders | Variation orders (client view) | dashboards:read (client) | Change Visibility |

#### Documents

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/portal/documents | List available documents | dashboards:read (client) | Document Library |
| GET | /v1/{tenant}/portal/documents/{id} | Download / view document | dashboards:read (client) | Document Retrieval |
| GET | /v1/{tenant}/portal/documents/{id}/versions | Document version history | dashboards:read (client) | Version Tracking |

#### Quotations (Client View)

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/portal/quotations | List quotations for client | dashboards:read (client) | Quotation Access |
| GET | /v1/{tenant}/portal/quotations/{id} | View quotation detail | dashboards:read (client) | Quotation Review |
| GET | /v1/{tenant}/portal/quotations/{id}/pdf | Download quotation PDF | dashboards:read (client) | Quotation Download |
| POST | /v1/{tenant}/portal/quotations/{id}/accept | Client accepts quotation | dashboards:read (client) | Quotation Acceptance |
| POST | /v1/{tenant}/portal/quotations/{id}/reject | Client rejects quotation | dashboards:read (client) | Quotation Rejection |
| POST | /v1/{tenant}/portal/quotations/{id}/request-changes | Client requests changes | dashboards:read (client) | Change Request |

#### Invoices (Client View)

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/portal/invoices | List invoices | dashboards:read (client) | Invoice Access |
| GET | /v1/{tenant}/portal/invoices/{id} | Invoice detail | dashboards:read (client) | Invoice Review |
| GET | /v1/{tenant}/portal/invoices/{id}/pdf | Download invoice PDF | dashboards:read (client) | Invoice Download |

#### Messages

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/portal/messages | List communication threads | dashboards:read (client) | Communication History |
| GET | /v1/{tenant}/portal/messages/{thread_id} | Thread messages | dashboards:read (client) | Thread Review |
| POST | /v1/{tenant}/portal/messages/{thread_id}/messages | Send a message | dashboards:read (client) | Client Communication |
| POST | /v1/{tenant}/portal/messages | Start a new thread | dashboards:read (client) | New Conversation |

---

### Executive Dashboard API

The Executive Dashboard API serves Triangle Black's leadership -- the CEO reviewing revenue, the Operations Manager tracking SLA compliance, the Procurement Manager monitoring spend. Every data point enables a decision about the business.

#### Pipeline

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/executive/pipeline | Sales pipeline summary | dashboards:read | Revenue Forecasting |
| GET | /v1/{tenant}/executive/pipeline/by-region | Pipeline broken down by region | dashboards:read | Regional Analysis |
| GET | /v1/{tenant}/executive/pipeline/by-property-type | Pipeline by hotel type | dashboards:read | Segment Analysis |
| GET | /v1/{tenant}/executive/pipeline/conversion-rates | Lead-to-opportunity-to-project conversion | dashboards:read | Conversion Analytics |

#### Revenue

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/executive/revenue/summary | Revenue summary (MTD, QTD, YTD) | dashboards:read | Revenue Monitoring |
| GET | /v1/{tenant}/executive/revenue/by-client | Revenue per client account | dashboards:read | Client Revenue |
| GET | /v1/{tenant}/executive/revenue/by-project | Revenue per project | dashboards:read | Project Profitability |
| GET | /v1/{tenant}/executive/revenue/forecast | Revenue forecast based on pipeline | dashboards:read | Financial Planning |
| GET | /v1/{tenant}/executive/revenue/margins | Profit margin analysis | dashboards:read | Margin Management |

#### Projects

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/executive/projects/overview | All projects summary with status | projects:read | Project Portfolio |
| GET | /v1/{tenant}/executive/projects/health | Project health scores | projects:read | Project Risk |
| GET | /v1/{tenant}/executive/projects/budget-utilization | Budget vs. actual across projects | projects:read | Budget Control |
| GET | /v1/{tenant}/executive/projects/overdue-milestones | Overdue milestones across all projects | projects:read | Schedule Risk |
| GET | /v1/{tenant}/executive/projects/snag-summary | Snag items across all projects | projects:read | Quality Overview |

#### Team

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/executive/team/utilization | Team member utilization rates | dashboards:read | Resource Planning |
| GET | /v1/{tenant}/executive/team/workload | Workload distribution | dashboards:read | Capacity Management |
| GET | /v1/{tenant}/executive/team/performance | Team performance metrics | dashboards:read | Performance Review |

#### Clients

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/executive/clients/overview | Client portfolio summary | dashboards:read | Client Portfolio |
| GET | /v1/{tenant}/executive/clients/satisfaction | Client satisfaction metrics | dashboards:read | Relationship Health |
| GET | /v1/{tenant}/executive/clients/revenue-trends | Revenue trends per client | dashboards:read | Revenue Trends |
| GET | /v1/{tenant}/executive/clients/at-risk | Clients with declining engagement | dashboards:read | Churn Prevention |

#### Suppliers

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/executive/suppliers/overview | Supplier portfolio summary | suppliers:read | Supply Chain Overview |
| GET | /v1/{tenant}/executive/suppliers/performance | Supplier performance rankings | suppliers:read | Supplier Evaluation |
| GET | /v1/{tenant}/executive/suppliers/compliance | Compliance status across suppliers | suppliers:read | Compliance Monitoring |
| GET | /v1/{tenant}/executive/suppliers/spend | Spend analysis by supplier | suppliers:read | Spend Analysis |

---

### Administration API

The Administration API manages platform configuration: users, roles, permissions, properties, and system settings. Access is restricted to TB_SUPER_ADMIN and TB_OPERATIONS_MANAGER.

#### Users

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/admin/users | List platform users | users:read | User Management |
| POST | /v1/{tenant}/admin/users | Create a new user | users:write | User Provisioning |
| GET | /v1/{tenant}/admin/users/{id} | Retrieve user profile | users:read | User Review |
| PATCH | /v1/{tenant}/admin/users/{id} | Update user profile | users:write | User Management |
| DELETE | /v1/{tenant}/admin/users/{id} | Deactivate user (soft-delete) | users:admin | User Deactivation |
| POST | /v1/{tenant}/admin/users/invite | Invite a new user via email | users:write | User Invitation |
| POST | /v1/{tenant}/admin/users/{id}/reset-password | Initiate password reset | users:admin | Access Recovery |
| GET | /v1/{tenant}/admin/users/{id}/sessions | List active sessions | users:admin | Session Management |
| DELETE | /v1/{tenant}/admin/users/{id}/sessions/{sid} | Revoke a session | users:admin | Session Revocation |
| GET | /v1/{tenant}/admin/users/{id}/audit-trail | User action audit trail | audit_logs:read | Audit Review |

#### Roles & Permissions

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/admin/roles | List available roles | roles:admin | Role Management |
| POST | /v1/{tenant}/admin/roles | Create a custom role | roles:admin | Role Creation |
| GET | /v1/{tenant}/admin/roles/{id} | Retrieve role with scopes | roles:admin | Role Review |
| PATCH | /v1/{tenant}/admin/roles/{id} | Update role scopes | roles:admin | Role Modification |
| DELETE | /v1/{tenant}/admin/roles/{id} | Delete custom role | roles:admin | Role Deletion |
| GET | /v1/{tenant}/admin/permissions | List all available permissions | roles:admin | Permission Catalog |
| GET | /v1/{tenant}/admin/roles/{id}/permissions | Permissions for a role | roles:admin | Permission Review |
| PATCH | /v1/{tenant}/admin/roles/{id}/permissions | Update role permissions | roles:admin | Permission Assignment |

#### Properties

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/admin/properties | List managed properties | properties:read | Property Portfolio |
| POST | /v1/{tenant}/admin/properties | Register a new property | properties:write | Property Onboarding |
| GET | /v1/{tenant}/admin/properties/{id} | Property full configuration | properties:read | Property Review |
| PATCH | /v1/{tenant}/admin/properties/{id} | Update property settings | properties:write | Property Configuration |
| GET | /v1/{tenant}/admin/properties/{id}/settings | Property-level settings | properties:read | Settings Review |
| PATCH | /v1/{tenant}/admin/properties/{id}/settings | Update property settings | properties:write | Settings Management |
| GET | /v1/{tenant}/admin/properties/{id}/location-tree | Property location hierarchy | properties:read | Location Structure |

#### Settings

| Method | URL | Description | Permission | Business Capability |
|--------|-----|-------------|------------|---------------------|
| GET | /v1/{tenant}/admin/settings | Platform-level settings | users:admin | Platform Config |
| PATCH | /v1/{tenant}/admin/settings | Update platform settings | users:admin | Platform Management |
| GET | /v1/{tenant}/admin/audit-logs | Immutable audit log | audit_logs:read | Compliance Audit |
| GET | /v1/{tenant}/admin/webhooks | List webhook subscriptions | users:admin | Integration Management |
| POST | /v1/{tenant}/admin/webhooks | Create webhook subscription | users:admin | Webhook Setup |
| PATCH | /v1/{tenant}/admin/webhooks/{id} | Update webhook | users:admin | Webhook Management |
| DELETE | /v1/{tenant}/admin/webhooks/{id} | Delete webhook | users:admin | Webhook Removal |
| POST | /v1/{tenant}/admin/webhooks/{id}/test | Test webhook delivery | users:admin | Webhook Testing |
| GET | /v1/{tenant}/admin/feature-flags | List feature flags | users:admin | Feature Management |
| PATCH | /v1/{tenant}/admin/feature-flags/{flag} | Toggle feature flag | users:admin | Feature Control |

## API Versioning Strategy

### Versioning Scheme

- Scheme: URL Path Versioning -- Major version only
- Format: /v{integer}/
- Current: /v1/
- Next: /v2/ (when breaking changes are required)

URL path versioning is chosen because it is visible and unambiguous in every request, supported by all HTTP clients without special configuration, works correctly with API gateways and caches, and is easily tested in browser or curl. Minor and patch versions are additive (non-breaking) and do not require client changes.

### What Constitutes a Breaking Change

- Removing an endpoint
- Removing a required request field
- Removing a response field
- Changing a field name
- Changing a field type (string to integer)
- Changing an enum value name
- Changing HTTP status codes for existing scenarios
- Changing error code names
- Changing authentication requirements

### What Is Not a Breaking Change

- Adding a new optional request field
- Adding a new response field
- Adding a new endpoint
- Adding a new enum value
- Adding a new error code
- Deprecating (but not removing) a field
- Improving error messages (text changes)
- Adding new include or filter parameters

### Version Lifecycle Policy

| Phase | Duration | Endpoint | Contract | SLA |
|-------|----------|----------|----------|-----|
| Beta | 3-6 months | /v2-beta/ | MAY change | No uptime SLA |
| Generally Available | Min 24 months | /v2/ | FROZEN | Full production SLA |
| Deprecated | Min 18 months | /v1/ | Maintained | Maintained, no new features |
| Sunset | 1 month warning | /v1/ | 410 Gone | N/A |

Minimum support guarantee: A GA API version is supported for minimum 24 months from its GA release date regardless of when v{n+1} ships.

### Deprecation Communication

Deprecated endpoints include response headers:
```
Deprecation: true
Sunset: Mon, 15 Nov 2026 00:00:00 GMT
Link: <https://docs.triangleblack.com/api/migration/v1-to-v2>; rel="deprecation"
```

Field-level deprecations are annotated in the meta object:
```json
{
  "meta": {
    "deprecation_warnings": [
      {
        "field": "assigned_engineer_name",
        "message": "This field is deprecated. Use assigned_to.full_name instead.",
        "removal_version": "v2",
        "removal_date": "2026-11-15"
      }
    ]
  }
}
```

## Error Handling

### Error Philosophy

Errors are as important as successful responses. Every error response tells the client: (1) WHAT went wrong (error code -- machine-readable), (2) WHY it went wrong (message -- human-readable), (3) WHERE it went wrong (field-level if applicable), (4) HOW to fix it (resolution hint if applicable), and (5) WHO to ask (support reference if applicable).

### Standard Error Envelope

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid data. Please review the field errors below.",
    "http_status": 422,
    "request_id": "req_8f2a1b3c4d5e6f7a",
    "timestamp": "2024-11-15T12:33:01Z",
    "documentation_url": "https://docs.triangleblack.com/api/errors/VALIDATION_ERROR",
    "field_errors": [
      {
        "field": "priority",
        "code": "INVALID_ENUM_VALUE",
        "message": "Priority must be one of: CRITICAL, HIGH, MEDIUM, LOW",
        "received_value": "URGENT",
        "allowed_values": ["CRITICAL", "HIGH", "MEDIUM", "LOW"]
      }
    ],
    "context": {
      "tenant_id": "four-seasons-sharm",
      "resource_type": "WORK_ORDER"
    }
  }
}
```

### HTTP Status Code Usage

**2xx Success:**

| Code | Meaning | Use |
|------|---------|-----|
| 200 OK | Successful read or update | GET, PATCH, PUT |
| 201 Created | Resource created | POST |
| 202 Accepted | Async operation accepted | Report generation |
| 204 No Content | Success with no body | DELETE, logout |

**4xx Client Errors:**

| Code | Meaning | Use |
|------|---------|-----|
| 400 Bad Request | Malformed request syntax | Invalid JSON |
| 401 Unauthorized | Missing or invalid authentication | No token, bad token |
| 403 Forbidden | Authenticated but not authorized | Insufficient scope, ABAC denial |
| 404 Not Found | Resource does not exist | Also used to prevent information leakage |
| 405 Method Not Allowed | HTTP method not supported | DELETE on read-only resource |
| 409 Conflict | Duplicate, version conflict, state violation | Idempotency reuse, optimistic lock |
| 413 Payload Too Large | Upload exceeds limit | File too large |
| 415 Unsupported Media Type | Wrong Content-Type | Not application/json |
| 422 Unprocessable Entity | Validation errors | Invalid request body |
| 429 Too Many Requests | Rate limit exceeded | Throttled |

**5xx Server Errors:**

| Code | Meaning | Use |
|------|---------|-----|
| 500 Internal Server Error | Unexpected failure | Unhandled exception |
| 502 Bad Gateway | Upstream unavailable | Dependency down |
| 503 Service Unavailable | Maintenance or overload | Planned downtime |
| 504 Gateway Timeout | Upstream timeout | Slow dependency |

Note on 404 vs 403: When a resource exists but the user cannot access it, return 404 (not 403) to prevent information leakage about resources in other tenants. This is critical for multi-tenant security.

### Error Code Registry

**Authentication (AUTH_xxx)**: AUTH_TOKEN_MISSING, AUTH_TOKEN_INVALID, AUTH_TOKEN_EXPIRED, AUTH_TOKEN_REVOKED, AUTH_REFRESH_TOKEN_INVALID, AUTH_INSUFFICIENT_SCOPE, AUTH_MFA_REQUIRED, AUTH_MFA_INVALID, AUTH_ACCOUNT_LOCKED

**Authorization (AUTHZ_xxx)**: AUTHZ_FORBIDDEN, AUTHZ_TENANT_MISMATCH, AUTHZ_PROPERTY_ACCESS, AUTHZ_APPROVAL_LIMIT

**Validation (VALIDATION_xxx)**: VALIDATION_ERROR, VALIDATION_REQUIRED_FIELD, VALIDATION_INVALID_FORMAT, VALIDATION_INVALID_ENUM, VALIDATION_DATE_IN_PAST, VALIDATION_VALUE_TOO_LONG, VALIDATION_VALUE_TOO_SHORT, VALIDATION_OUT_OF_RANGE

**Resource (RESOURCE_xxx)**: RESOURCE_NOT_FOUND, RESOURCE_DELETED, RESOURCE_CONFLICT, RESOURCE_LOCKED, VERSION_CONFLICT

**State Machine (STATE_xxx)**: STATE_INVALID_TRANSITION, STATE_MISSING_REQUIRED_DATA

**Business Rule (BIZ_xxx)**: BIZ_SUPPLIER_NON_COMPLIANT, BIZ_BUDGET_EXCEEDED, BIZ_APPROVAL_REQUIRED, BIZ_ASSET_NOT_IN_PROPERTY, BIZ_SLA_POLICY_MISSING, BIZ_DUPLICATE_ACTIVE_SCHEDULE, BIZ_QUOTATION_EXPIRED, BIZ_PROJECT_BUDGET_EXCEEDED

**Other**: IDEMPOTENCY_KEY_ALREADY_USED, RATE_LIMIT_EXCEEDED, INTERNAL_SERVER_ERROR, SERVICE_UNAVAILABLE, TIMEOUT

## Rate Limiting

### Strategy

Multi-dimensional rate limiting protects platform stability, ensures fair resource distribution across tenants, and provides predictable performance:

| Dimension | Description |
|-----------|-------------|
| Per IP address | Unauthenticated endpoints (public website, auth) |
| Per API consumer | Authenticated requests per token/key |
| Per tenant | Aggregate across all tenant users |
| Per endpoint category | Resource-specific limits |

### Rate Limit Tiers

| Tier | Limit | Burst | Applies To | Purpose |
|------|-------|-------|------------|---------|
| Unauthenticated | 20 req/min/IP | -- | Auth endpoints, public pages | Prevent credential stuffing |
| Field Engineer (Mobile) | 120 req/min/user | 30/10s | TB_FIELD_ENGINEER | Field operations |
| Standard User | 300 req/min/user | 60/10s | Management roles | Normal operations |
| Operations Manager | 600 req/min/user | 100/10s | TB_OPS_MGR, TB_SUPER_ADMIN | Multi-property management |
| Tenant Aggregate | 5,000 req/min/tenant | -- | All tenant users | Cross-tenant fairness |
| Machine-to-Machine | 1,000 req/min/key | 200/10s | API keys, AI service | Automated processing |
| Write Operations | 60 writes/min/user | -- | All POST/PATCH/DELETE | Prevent runaway writes |
| Export/Report | 10 req/hour/user | -- | Report generation | CPU/DB intensive queries |

### Rate Limit Response

Every response includes rate limit headers:
```
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 247
X-RateLimit-Reset: 1700001600
X-RateLimit-Window: 60
X-RateLimit-Policy: STANDARD_USER
```

When exceeded (429):
```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "You have exceeded the rate limit of 300 requests per minute.",
    "limit": 300,
    "window_seconds": 60,
    "retry_after_seconds": 23,
    "reset_at": "2024-11-15T12:34:00Z",
    "documentation_url": "https://docs.triangleblack.com/api/rate-limits"
  }
}
```

Algorithm: Token Bucket (Redis-based, per user + per tenant). Allows burst traffic while smoothing sustained overload. First 5 violations in 24 hours get a warning. Sustained abuse triggers temporary suspension and security alert.

## Pagination, Filtering & Sorting

### Page-Based Pagination (V1 Default)

Request: ?page=1&page_size=25 (page_size max 100)

Response envelope:
```json
{
  "pagination": {
    "current_page": 2,
    "page_size": 25,
    "total_pages": 8,
    "total_count": 187,
    "has_next_page": true,
    "has_prev_page": true,
    "next_page": 3,
    "prev_page": 1
  }
}
```

Response headers also include: X-Total-Count, X-Total-Pages, X-Current-Page, X-Page-Size. Link header follows RFC 5988.

### Cursor-Based Pagination (V2 -- High-Volume Streams)

Used for audit logs, notification feeds, event streams where consistent results during writes are required. Uses opaque base64-encoded cursor containing last_id, last_value, and direction.

### Filtering

- Simple: ?status=OPEN, ?priority=HIGH
- Multi-value (OR within field): ?status=OPEN,IN_PROGRESS
- Range: ?created_after=2024-11-01T00:00:00Z
- Boolean: ?is_overdue=true
- Full-text: ?q=hvac+cooling+issue
- Bracket notation (V2): ?filter[status][in]=OPEN,IN_PROGRESS

### Sparse Fieldsets

Allows clients to request only needed fields, reducing payload for mobile:
?fields=id,reference_number,status,priority

Rules: id always included. Dot notation for nested: ?fields=id,assigned_to.full_name. Invalid fields return 400.

### Related Resource Inclusion

Eliminates N+1 queries: ?include=asset,assignee,location. Max 5 includes per request. No circular includes. Deep includes via dot notation: ?include=assignee.profile.

## API Documentation (OpenAPI/Swagger)

### Specification Standard

OpenAPI 3.1.0 -- chosen for full JSON Schema alignment, native webhook support, better nullable handling, and richer discriminator support.

### Toolchain

| Purpose | Tool |
|---------|------|
| Authoring | OpenAPI YAML files (human-readable) |
| Validation | Spectral (custom ruleset, CI/CD enforced) |
| Rendering | Redocly (developer portal documentation) |
| Mocking | Prism (mock server from spec for parallel dev) |
| Testing | Schemathesis (property-based API testing from spec) |
| SDK Generation | OpenAPI Generator (TypeScript, Python, Swift, Kotlin) |

### File Structure

```
/api-spec/
  openapi.yaml                     # Root specification
  info/                            # Descriptions and changelog
  paths/                           # Endpoint definitions by domain
    auth/
    crm/
    projects/
    quotations/
    portal/
    executive/
    admin/
  components/
    schemas/                       # Reusable schema definitions
    parameters/                    # Reusable query/path parameters
    responses/                     # Reusable response definitions
    securitySchemes/               # Auth scheme definitions
    webhooks/                      # Webhook event definitions
```

### CI/CD Enforcement

- ALL endpoints must have security defined
- ALL endpoints must have at least one 4xx error response
- ALL response schemas must match the standard envelope
- ALL request bodies must reference reusable schemas
- Spectral ruleset runs on every pull request

## V1 vs V2+ Endpoints

### V1 Scope

V1 delivers the 7 core modules: Public Website, CRM, Projects, Quotations, Client Portal, Executive Dashboard, and Administration. Authentication, authorization, and core platform APIs (notifications, files, audit logs) are also included. V1 uses page-based pagination exclusively.

### V2+ Planned Additions

| Capability | V2 Target | Description |
|------------|-----------|-------------|
| Supplier Portal | V2 | Self-service RFQ responses, PO tracking, performance visibility |
| PMS Integration | V2 | Oracle OPERA, Cloudbeds webhook-driven sync |
| Accounting Integration | V2 | Sun Systems, SAP invoice and budget sync |
| Engineering Module | V2+ | Full work order lifecycle, maintenance scheduling, asset management |
| Maintenance Module | V2+ | Preventive maintenance, compliance tracking, checklists |
| Procurement Module | V2+ | Purchase requisitions, PO lifecycle, three-way match, deliveries |
| Supplier Module | V2+ | Supplier qualification, performance scoring, compliance management |
| GraphQL Layer | V2+ | Added on top of REST for dashboard data fetching. REST never removed. |
| Cursor Pagination | V2 | For audit logs, event streams, and high-volume feeds |
| Bracket Filtering | V2 | Advanced filter syntax: ?filter[status][in]=OPEN,CLOSED |
| IoT Integration | V3+ | Real-time sensor data from building management systems |
| Predictive Maintenance | V3+ | AI-driven maintenance scheduling from equipment telemetry |

### REST-to-GraphQL Migration Path

Every REST API decision has been made with future GraphQL compatibility in mind:
- REST resources use UUID path IDs (GraphQL-friendly)
- Sparse fieldsets (?fields=) map to GraphQL field selection
- Resource inclusion (?include=) maps to GraphQL relationship resolution
- Enum values are SCREAMING_SNAKE_CASE (GraphQL convention)
- REST domains map to GraphQL schema modules

GraphQL will be added as an additional query layer on top of the REST foundation -- not as a replacement. REST is never removed. Every GraphQL capability maps to an existing REST resource.

---

*Document Prepared By: API Architecture Office*
*Document Class: API Architecture Layer -- V2 Module Structure*
*Standard References: OpenAPI 3.1.0 (OAI), RFC 7231 (HTTP Semantics), RFC 6750 (Bearer Token), RFC 7519 (JWT), RFC 6749 (OAuth 2.0), RFC 8628 (Device Flow), RFC 5988 (Web Linking)*
*Dependencies: 10-DOMAIN-DRIVEN-DESIGN.md, 12-BACKEND-ARCHITECTURE.md, 04-BUSINESS-CAPABILITY-MAP.md*
*Version: 2.0 | Status: Draft*