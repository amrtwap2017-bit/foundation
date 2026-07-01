# Backend Architecture Design

**Triangle Black Digital Ecosystem**
**Document Class:** Backend Architecture Layer
**Version:** 2.0 -- Business-Contextualized Release
**Classification:** Technical Confidential
**Document Owner:** Backend Architecture Office
**Dependencies:** All Prior Phases v1.0 (Business | Product | Domain | Enterprise | API | Frontend)

---

## Document Purpose

This document defines the implementation architecture for the Triangle Black backend -- the operational platform that executes engineering work orders, enforces procurement governance, manages supplier relationships, and delivers operational intelligence to hotel clients across Egypt and the Middle East.

Every backend module in this document maps directly to a business workflow that Triangle Black performs on behalf of hotel clients. The Engineering module executes the work order lifecycle that generates the service delivery evidence for client contracts. The Procurement module enforces the financial controls and three-way matching that protect client assets. The Supplier module maintains the supplier network that gives Triangle Black its procurement leverage. The Intelligence module produces the weekly reports and health scores that demonstrate Triangle Black's value.

The backend is built in NestJS because its modular architecture maps directly to the DDD bounded contexts defined in the Enterprise Architecture (11-ENTERPRISE-ARCHITECTURE.md). Every module boundary, every domain event, and every repository query exists to serve a specific hospitality engineering operation.

---

## Module-to-Business-Capability Mapping

| Backend Module | Bounded Context | Business Capability Served | Primary Revenue Impact |
|---|---|---|---|
| EngineeringModule | BC-01 (Work Order) | Work order lifecycle, SLA governance, field execution | Direct -- core service delivery |
| MaintenanceModule | BC-02 (Preventive Maint) | PM scheduling, compliance tracking, task generation | Retention -- reduced emergency spend |
| AssetModule | BC-03 (Asset Registry) | Asset registration, location hierarchy, QR scanning | Retention -- asset protection |
| ProcurementModule | BC-04 (Procurement) | Requisition-to-PO lifecycle, three-way match, budget control | Cost control -- audit compliance |
| SupplierModule | BC-05 (Supplier) | Supplier qualification, performance scoring, compliance monitoring | Margin -- better pricing |
| ProjectModule | BC-06 (Project) | Capital project management, milestones, snag lists | Growth -- client retention |
| IntelligenceModule | BC-07 (Intelligence) | Health scores, KPIs, AI insights, reports | Differentiation -- competitive moat |
| WebhookModule | Integration (Webhook) | Outbound event delivery to external systems | Integration readiness |
| AuditModule | BC-13 (Audit) | Immutable audit trail for all operations | Compliance -- legal protection |

## V1.0 Implementation Notes

- **Ship:** All modules listed above except ProjectModule (V1.5)
- **Defer:** GraphQL endpoints (V1.5+), OpenSearch integration (V1.5+), SAML/SSO (V2+)
- **Partial Intelligence:** Health scores, basic anomaly detection, weekly AI narrative reports. Full predictive capabilities (V2+).

---

## SECTION 01 -- Backend Philosophy & Principles

### 01.1 -- Foundational Principles

**PRINCIPLE 1: DOMAIN IS THE ORGANIZING STRUCTURE**
The backend is NOT organized by technical layer first. It is organized by domain first -- Engineering, Procurement, Suppliers, Maintenance, Projects, Intelligence. Technical layers (services, repositories, controllers) live INSIDE domain modules -- not beside them.

**Why for Triangle Black:** This principle ensures that the codebase structure mirrors how Triangle Black's operations team thinks about their work. An engineer looking for the work order logic knows to look in the Engineering module, not in a shared "services" folder.

**PRINCIPLE 2: THE DOMAIN LAYER IS PURE**
Domain entities, value objects, and domain services contain zero infrastructure dependencies. No database drivers. No HTTP clients. No NestJS decorators. Domain logic is testable in complete isolation.

**Why for Triangle Black:** Business rules like SLA calculation, three-way match variance tolerance, and supplier health scoring must work correctly without any infrastructure. This isolation ensures financial and operational rules are provably correct.

**PRINCIPLE 3: COMMANDS CHANGE STATE. QUERIES READ STATE.**
CQRS is enforced across all modules. Every state-changing operation is a Command. Every read operation is a Query. They have separate models, separate handlers, separate validation, and separate optimization paths.

**Why for Triangle Black:** Dashboard queries (aggregate KPIs across 4+ domains) and operational queries (single record lookup) have fundamentally different optimization needs. Forcing them through the same model adds unnecessary complexity.

**PRINCIPLE 4: EVENTS COMMUNICATE BETWEEN DOMAINS**
Bounded contexts never call each other directly. The Engineering domain does not import the Procurement domain. They communicate exclusively through domain events via the internal event bus.

**Why for Triangle Black:** This prevents tight coupling between engineering and procurement modules. When procurement needs to react to a work order event (e.g., parts needed), it subscribes to WorkOrderPendingPartsEvent -- it does not import engineering code.

**PRINCIPLE 5: EVERYTHING IS OBSERVABLE**
No operation executes without a structured log entry. No error occurs without tracing context. No performance regression appears without a metric. Observability is not added -- it is designed in.

**Why for Triangle Black:** When a hotel GM asks "why was this SLA breached?", Triangle Black must have the complete audit trail to answer. Observability is not optional for a client-facing operational platform.

**PRINCIPLE 6: FAIL EXPLICITLY**
The backend never swallows errors silently. Every exception has a type, a message, a context, a correlation ID, and a defined HTTP response shape. Silent failures are architectural defects.

**PRINCIPLE 7: SECURITY IS ENFORCED AT EVERY LAYER**
Authentication is checked at the gateway. Authorization is checked at the use-case layer. Tenant isolation is enforced at the repository layer. Three layers of security -- any one of which can catch a failure.

**PRINCIPLE 8: THE CONTRACT IS THE API SPECIFICATION**
The OpenAPI specification (Phase 6) is the source of truth. The backend implementation serves that contract. If implementation and spec diverge -- spec wins.

### 01.2 -- Technology Decisions

| Decision | Choice | Rationale for Triangle Black |
|---|---|---|
| Framework | NestJS | Opinionated, TypeScript-native, DI-first, modular architecture maps perfectly to DDD bounded contexts |
| Language | TypeScript (strict mode) | Type safety across all layers; aligns with frontend type sharing |
| ORM | Prisma | Type-safe queries, migration engine, schema-as-source-of-truth |
| Database | PostgreSQL | ACID compliance for financial/operational data; RLS for tenant isolation; JSONB for flexibility |
| Cache | Redis | Sessions, rate limits, reference data, dashboard KPI cache, distributed locks |
| Queue | BullMQ (Redis-backed) | Reliable job processing, retry strategies, rate limiting, job scheduling |
| Event Bus | NestJS EventEmitter (internal) + Redis Pub/Sub (cross-service V2+) | V1 in-process simplicity; V2 distributed event delivery |
| Validation | class-validator + class-transformer | Decorator-based, NestJS-native, consistent with DTO pattern |
| Authentication | Passport.js + JWT | Industry standard; multiple strategy support |
| API Documentation | @nestjs/swagger | Auto-generates OpenAPI spec from decorators |
| Testing | Jest + Supertest | NestJS default; comprehensive coverage support |
| Logging | Pino | High-performance structured JSON logging |
| Monitoring | OpenTelemetry + Prometheus | Vendor-neutral observability; aligns with Cloud Architecture |

### 01.3 -- Architectural Layers

```
HTTP Request
       |
       v
  TRANSPORT LAYER
  HTTP Controllers / WebSocket Gateways
  -> Parse request, validate against DTO, route to handler
       |
       v
  GUARD LAYER
  AuthGuard -> TenantGuard -> PermissionGuard
  -> Verify JWT -> Resolve tenant -> Check scope
       |
       v
  APPLICATION LAYER (CQRS)
  Command Handlers / Query Handlers
  -> Orchestrate domain operations
  -> No business logic here -- only orchestration
       |
       v
  DOMAIN LAYER
  Entities / Aggregates / Domain Services / Value Objects
  -> Pure business logic
  -> Zero infrastructure dependencies
       |
       v
  INFRASTRUCTURE LAYER
  Repositories / External Services / Queue / Cache
  -> Implements domain interfaces
  -> All I/O lives here
```

---

## SECTION 02 -- Module Architecture

### 02.1 -- Module Design Philosophy

Every module follows the same contract:

```
module.ts           NestJS module definition
  ├── controllers/    HTTP transport layer (REST endpoints)
  ├── commands/       CQRS command definitions + handlers
  ├── queries/        CQRS query definitions + handlers
  ├── events/         Domain events emitted by this module
  ├── domain/         Entities, value objects, domain services
  ├── repositories/   Data access interfaces + implementations
  ├── services/       Application orchestration services
  ├── dto/            Request/Response DTOs
  └── policies/       Authorization policies
```

Module boundaries: Modules NEVER import from another module's internals. Cross-module communication ONLY through shared interfaces or events.

### 02.2 -- Module Catalog

#### Core Application Module (AppModule)

**Purpose:** Application bootstrap and global configuration.

**Global Pipes:** ValidationPipe (class-validator), TransformPipe (class-transformer).

**Global Filters:** GlobalExceptionFilter -> standardized error responses.

**Global Interceptors:**
- RequestContextInterceptor -> inject correlation ID
- TenantContextInterceptor -> resolve + inject tenant
- LoggingInterceptor -> structured request/response logs
- PerformanceInterceptor -> request duration tracking

#### Infrastructure Modules

**DatabaseModule** (Global)

- PrismaService: Database connection + query client
- PrismaHealthIndicator: Health check for /health endpoint
- Configuration: Pool size configurable; slow query logging (500ms threshold); connection timeout 30s; idle timeout 10min

**CacheModule** (Global)

- CacheService: High-level caching interface
- RedisService: Raw Redis client for pub/sub + queues
- CacheInvalidationService: Cache key management and busting
- Configuration: Keyspace: {environment}:{tenant}:{domain}:{key}; Default TTL 300s; Max memory policy: allkeys-lru

**QueueModule** (Global)

Registered queues:

| Queue | Purpose | Concurrency | Priority |
|---|---|---|---|
| email-notifications | Transactional email delivery | 5 workers | Normal |
| push-notifications | Mobile push delivery (FCM) | 10 workers | HIGH |
| webhook-delivery | Outbound webhook delivery | 20 workers | Normal |
| report-generation | Async report generation (PDF + data) | 3 workers (CPU-intensive) | Normal |
| ai-processing | AI insight generation | 2 workers (API rate limit) | Low |
| document-processing | PDF generation, image processing | TBD | Normal |
| sync-operations | Data sync jobs | TBD | Normal |
| scheduled-tasks | Cron-triggered operational tasks | 5 workers | Normal |
| audit-log-write | Async audit log persistence | TBD | Normal |

**EventBusModule** (Global)

- Internal: NestJS EventEmitter2 (in-process, synchronous)
- External: Redis Pub/Sub (cross-service, V2+)
- Providers: EventBusService (publish + subscribe), EventStoreService (persist for replay, V2+)

**ConfigModule** (Global)

- Library: @nestjs/config + joi validation
- Validation: All required env vars validated at startup. Application WILL NOT start with missing config.
- Config groups: DatabaseConfig, RedisConfig, JwtConfig, StorageConfig, EmailConfig, PushNotificationConfig, AIConfig, FeatureFlagConfig, RateLimitConfig

**StorageModule** (Global)

- StorageService: Upload, download, delete, sign URLs
- ImageProcessingService: Resize, compress, generate LQIP
- Backends: S3-compatible (AWS S3, DigitalOcean Spaces, MinIO)

**NotificationModule** (Global)

- NotificationService: Orchestrates all channels
- EmailService: Transactional email (SES/SendGrid)
- PushNotificationService: Mobile push (Firebase FCM)
- InAppNotificationService: Persistent in-app notifications
- NotificationPreferencesService: User preferences enforcement
- Templates: Per-event template library, localized English + Arabic, Handlebars engine

#### Domain Modules

**IdentityModule**

- **Bounded Context:** Identity Context (DDD)
- **Purpose:** User identity, authentication, sessions
- **Aggregate Roots:** User, Session, ApiKey, Invitation
- **Controllers:** AuthController (/auth/*), UsersController (/users/*), SessionsController (/sessions/*), ApiKeysController (/api-keys/*)
- **Domain Services:** PasswordService, TokenService, MfaService, InvitationService
- **V1 Note:** MFA via SMS/email. SSO deferred to V2.

**TenantModule**

- **Bounded Context:** Tenant Context (DDD)
- **Purpose:** Multi-tenant management and property configuration
- **Aggregate Roots:** Tenant, Property, TenantSettings
- **Controllers:** TenantsController (/tenants/*, TB_SUPER_ADMIN only), PropertiesController (/properties/*)
- **Domain Services:** TenantProvisioningService, PropertyConfigService, TenantContextService
- **Business Context:** This module runs the onboarding workflow when a new hotel property joins the platform.

**AssetModule**

- **Bounded Context:** Asset Context (DDD)
- **Purpose:** Asset and location registry (cross-cutting foundation)
- **Aggregate Roots:** Asset, Location, AssetCategory
- **Controllers:** AssetsController (/assets/*), LocationsController (/locations/*), AssetCategoriesController (/asset-categories/*)
- **Domain Services:** AssetRegistrationService, QRCodeService, AssetHistoryService, LocationHierarchyService
- **Business Context:** Every physical asset in a hotel (HVAC unit, kitchen equipment, generator, elevator) is registered here. Field engineers scan QR codes to access asset history.

**EngineeringModule**

- **Bounded Context:** Engineering Operations Context (DDD)
- **Purpose:** Work order lifecycle management
- **Aggregate Roots:** WorkOrder, WorkOrderTemplate, SLAPolicy
- **Controllers:** WorkOrdersController (/work-orders/*), TemplatesController (/work-order-templates/*), SLAPoliciesController (/sla-policies/*)
- **Domain Services:**
  - WorkOrderCreationService: Create and validate work orders
  - WorkOrderStateMachineService: State transition enforcement
  - SLACalculationService: SLA deadline + status computation
  - WorkOrderAssignmentService: Assignment and reassignment logic
  - WorkOrderAnalyticsService: Performance metrics computation
- **Events Emitted:** WorkOrderCreatedEvent, WorkOrderAssignedEvent, WorkOrderStatusChangedEvent, WorkOrderSLABreachedEvent, WorkOrderCompletedEvent, WorkOrderClosedEvent
- **Business Context:** This is the primary service delivery module. Every work order from creation through field execution to closure flows through this module. SLA breaches, escalation, and performance metrics are all computed here.

**MaintenanceModule**

- **Bounded Context:** Preventive Maintenance Context (DDD)
- **Purpose:** Preventive maintenance schedule management
- **Aggregate Roots:** MaintenanceSchedule, MaintenanceTask, ChecklistTemplate
- **Controllers:** MaintenanceSchedulesController, MaintenanceTasksController, ChecklistsController, ComplianceController
- **Domain Services:** ScheduleBuilderService, TaskGenerationService, ComplianceCalculationService, MaintenanceCalendarService
- **Events Emitted:** MaintenanceScheduleCreatedEvent, MaintenanceTaskGeneratedEvent, MaintenanceTaskCompletedEvent, MaintenanceTaskOverdueEvent, MaintenanceComplianceUpdatedEvent
- **Business Context:** Preventive maintenance compliance rate is a key client retention metric. This module generates scheduled work orders automatically and tracks whether maintenance was performed on time.

**ProcurementModule**

- **Bounded Context:** Procurement Context (DDD)
- **Purpose:** Purchase lifecycle -- requisition through invoice match
- **Aggregate Roots:** PurchaseRequisition, RFQ, PurchaseOrder, Delivery, Invoice, BudgetCode
- **Controllers:** RequisitionsController, RFQsController, PurchaseOrdersController, DeliveriesController, InvoicesController, SpendAnalyticsController, BudgetCodesController
- **Domain Services:**
  - RequisitionWorkflowService: PR lifecycle + approval routing
  - ApprovalThresholdService: User limit verification
  - RFQOrchestrationService: Multi-supplier RFQ management
  - PurchaseOrderService: PO generation + lifecycle
  - DeliveryConfirmationService: Receipt recording
  - ThreeWayMatchService: PO + delivery + invoice matching
  - SpendAnalyticsService: Aggregation + reporting queries
  - BudgetTrackingService: Real-time budget utilization
- **Events Emitted:** RequisitionCreatedEvent, RequisitionApprovedEvent, RequisitionRejectedEvent, PurchaseOrderCreatedEvent, PurchaseOrderSentEvent, DeliveryConfirmedEvent, InvoiceMatchedEvent, InvoiceDisputedEvent, BudgetThresholdReachedEvent
- **Business Context:** Procurement is the second-largest cost center. The three-way match, approval routing, and budget enforcement logic directly protects client financial assets. This module must be audit-ready at all times.

**SupplierModule**

- **Bounded Context:** Supplier Management Context (DDD)
- **Purpose:** Supplier registry, qualification, and performance
- **Aggregate Roots:** Supplier, SupplierApplication, SupplierDocument, SupplierRating, SupplierContact
- **Controllers:** SuppliersController, SupplierApplicationsController, SupplierDocumentsController, SupplierRatingsController, SupplierPerformanceController
- **Domain Services:** SupplierQualificationService, SupplierStatusMachineService, PerformanceScoreService, DocumentExpiryService, SupplierSearchService
- **Events Emitted:** SupplierApplicationSubmittedEvent, SupplierApprovedEvent, SupplierSuspendedEvent, SupplierDocumentExpiringEvent, SupplierDocumentExpiredEvent, SupplierPerformanceUpdatedEvent, SupplierHealthScoreUpdatedEvent
- **Business Context:** Supplier management is a competitive moat. The supplier health score and qualification pipeline are Triangle Black's institutional knowledge about who supplies each property reliably.

**ProjectModule**

- **Bounded Context:** Project Management Context (DDD)
- **Purpose:** Capital project execution and oversight
- **Aggregate Roots:** Project, Milestone, ProjectTask, ProjectBudget, ProjectIssue, SnagItem, ProgressLog, Contractor
- **Controllers:** ProjectsController, MilestonesController, ProjectBudgetController, ProjectIssuesController, SnagListController, ProgressLogsController, ContractorsController
- **Domain Services:** ProjectLifecycleService, MilestoneTrackingService, BudgetVarianceService, ProjectReportService
- **Events Emitted:** ProjectCreatedEvent, MilestoneCompletedEvent, MilestoneOverdueEvent, ProjectBudgetThresholdEvent, ProjectIssueRaisedEvent, ProjectCompletedEvent
- **V1 Note:** Deferred to V1.5.

**IntelligenceModule**

- **Bounded Context:** Intelligence Context (DDD)
- **Purpose:** Operational dashboards, KPIs, reports, AI insights
- **Aggregate Roots:** Dashboard, Report, KPIDefinition, Alert, AIInsight
- **Controllers:** DashboardsController, OperationalHealthController, ReportsController, KPIsController, AlertsController, AIInsightsController
- **Domain Services:**
  - HealthScoreComputationService: Composite KPI score engine
  - ReportGenerationService: Async report builder
  - AlertOrchestrationService: Alert rule evaluation + delivery
  - AIInsightAggregatorService: AI result collection + storage
  - KPIDashboardService: Real-time KPI aggregation
- **Events Consumed:** ALL events from all other domains to update operational intelligence in near-real-time
- **Business Context:** This module produces the weekly report and health score that are Triangle Black's most visible deliverable to hotel GMs.

---

## SECTION 03 -- Service Layer Design

### 03.1 -- Service Responsibilities

**SERVICE LAYER RULE: Services orchestrate -- they do not contain domain logic.**

Three types of services:

**TYPE 1: DOMAIN SERVICES**
Pure business logic that doesn't belong to a single entity. No infrastructure dependencies. Fully unit-testable.
- Example: SLACalculationService computes SLA deadline from priority and SLA policy.

**TYPE 2: APPLICATION SERVICES**
Orchestrate domain operations. Have infrastructure dependencies (repository, event bus, external services). Handle transactions. Publish domain events AFTER successful persistence. Return application-layer DTOs.
- Example: WorkOrderCreationService coordinates validate -> resolve SLA -> create entity -> save via repository -> publish event -> return response.

**TYPE 3: INFRASTRUCTURE SERVICES**
Wrap external dependencies. Implement interfaces defined by the domain layer.
- Example: EmailService, PushNotificationService, PDFService.

### 03.2 -- Key Service Design Patterns

**Command Handler Pattern:**

```
CreateWorkOrderCommand
  -> CreateWorkOrderHandler (CQRS command handler)
      -> WorkOrderCreationService (application service)
          -> SLACalculationService (domain service -- no infra)
          -> AssetValidationService (domain service -- no infra)
          -> WorkOrderRepository (infrastructure -- saves to DB)
          -> EventBusService (infrastructure -- publishes event)
          -> WorkOrderMapper (utility -- entity -> response DTO)
```

**Domain Service Design Contract:**
- Injectable NestJS class
- Constructor injects ONLY other domain services
- NO repository injection
- NO queue injection
- NO external HTTP clients
- Returns domain types (entities, value objects)
- Throws domain exceptions (not HTTP exceptions)
- 100% unit testable with pure mocks

**Application Service Design Contract:**
- Injectable NestJS class
- Constructor injects: domain services, repositories, event bus, external services
- Orchestrates -- does not implement domain rules
- Handles transactions (wraps in Prisma transaction)
- Publishes domain events AFTER successful persistence
- Returns application-layer DTOs (not domain entities)
- Integration-testable (with real DB or test containers)

**TRANSACTION DISCIPLINE:**
The application service is responsible for transaction boundaries. A transaction wraps ALL persistence operations for a single command. Events are published AFTER the transaction commits -- never inside it.

### 03.3 -- Service Interface Contracts

**WorkOrderStateMachineService**

- **Purpose:** Enforces all state transition rules for work orders. No other code may change a work order status.
- **canTransition(currentStatus, requestedTransition, actorRole):** boolean
- **executeTransition(workOrder, transition, actor, context):** WorkOrderAggregate
- **getAllowedTransitions(currentStatus, actorRole):** WorkOrderTransition[]
- **Ownership:** The full transition matrix is the single authoritative source of allowed transitions.
- **Transition Matrix:**

| From | To | Authority |
|---|---|---|
| DRAFT | OPEN | write permission |
| OPEN | ASSIGNED | admin permission |
| OPEN | CANCELLED | admin permission |
| ASSIGNED | IN_PROGRESS | assigned engineer or admin |
| IN_PROGRESS | PENDING_PARTS | assigned engineer or admin |
| IN_PROGRESS | ON_HOLD | admin permission |
| IN_PROGRESS | COMPLETED_REVIEW | assigned engineer or admin |
| PENDING_PARTS | IN_PROGRESS | assigned engineer or admin |
| ON_HOLD | IN_PROGRESS | admin permission |
| COMPLETED_REVIEW | CLOSED | supervisor or admin |
| COMPLETED_REVIEW | IN_PROGRESS | supervisor or admin |
| CLOSED | (immutable) | -- |
| CANCELLED | (immutable) | -- |

**ThreeWayMatchService**

- **Purpose:** Performs automated three-way matching between PurchaseOrder, Delivery, and Invoice.
- **performMatch(po, delivery, invoice, tolerancePercent):** MatchResult
  - status: MATCHED, QUANTITY_MISMATCH, PRICE_VARIANCE, BOTH_MISMATCH
  - requiresReview: boolean
  - autoApprovalEligible: boolean
- **Rules:** Quantity match: 0% tolerance. Price match: configurable tolerance. Quantity mismatch always requires manual review.

**HealthScoreComputationService**

- **Purpose:** Computes the operational health score (0-100) for a property -- Triangle Black's North Star metric.
- **Component Weights:** Maintenance Compliance 25%, Work Order SLA Compliance 25%, Procurement Efficiency 25%, Supplier Performance 25%
- **Caching:** Computed asynchronously, cached in Redis with 5-minute TTL, invalidated on contributing events.

---

## SECTION 04 -- Repository Layer Design

### 04.1 -- Repository Pattern

**REPOSITORY PHILOSOPHY:**
The domain layer defines interfaces for data access. The infrastructure layer implements those interfaces. The domain never knows whether data comes from PostgreSQL, a test fixture, or an in-memory store.

**TWO LAYERS:**

**Layer 1: DOMAIN REPOSITORY INTERFACE** (in domain/)
Pure TypeScript interface. Speaks in domain types. No Prisma types. No SQL.

```
interface IWorkOrderRepository {
  findById(id: WorkOrderId, tenantId: TenantId): Promise<WorkOrder | null>
  findByProperty(propertyId: PropertyId, filters: WOFilters): Promise<Page<WorkOrder>>
  save(workOrder: WorkOrder): Promise<void>
  delete(id: WorkOrderId): Promise<void>
}
```

**Layer 2: PRISMA REPOSITORY IMPLEMENTATION** (in infrastructure/)
Implements the domain interface. Uses Prisma client. Handles:
- Mapping Prisma models to domain aggregates
- Mapping domain aggregates to Prisma inputs
- Applying tenant isolation filter on every query
- Soft-delete filtering (is_deleted = false by default)
- Pagination logic
- Optimistic locking (version field)

### 04.2 -- Base Repository Contract

Every repository provides:

- `findById(id, tenantId)`: Single record or null
- `findMany(filters, pagination, sort, tenant)`: Page<T>
- `save(aggregate)`: Create or update (upsert)
- `softDelete(id, tenant, deletedBy)`: Set deleted_at + is_deleted
- `exists(id, tenant)`: Boolean existence check
- `count(filters, tenant)`: Count for analytics

**TENANT ISOLATION RULE (NON-NEGOTIABLE):**
EVERY query -- read or write -- MUST include a tenant_id filter. Enforced in BaseRepository abstract class. CI/CD runs static analysis to verify no repository method lacks tenant_id filtering.

**SOFT DELETE RULE:**
findById and findMany ALWAYS filter is_deleted = false unless explicitly called with { includeDeleted: true }. The { includeDeleted: true } flag requires TB_SUPER_ADMIN role. Enforced at repository level, not the controller.

**OPTIMISTIC LOCKING:**
All aggregate root tables have a version integer field. On UPDATE: WHERE id = $id AND version = $expected_version. If no rows affected: throw OptimisticLockException. Controller returns 409 Conflict.

### 04.3 -- Specialized Repository Patterns

**Aggregate Hydration:**
The repository owns hydration. When findById is called with { include: ['checklists', 'asset'] }, the repository performs necessary joins and assembles the complete aggregate. The application layer never calls multiple repositories to assemble a single aggregate.

**PERFORMANCE RULE:**
Hydration options are opt-in. Default findById returns the minimal aggregate. Full hydration is requested explicitly per use case. This prevents N+1 query patterns.

**Read Model Repositories (CQRS Query Side):**
Query handlers do NOT use the same repositories as command handlers. Command side: domain aggregate. Query side: optimized view model (plain JavaScript objects, can join across boundaries, can use raw SQL, can use database views).

---

## SECTION 05 -- Data Transfer Objects (DTOs)

### 05.1 -- DTO Philosophy

**RULE 1:** Every controller method has typed DTOs. No method accepts 'any' or untyped body.
**RULE 2:** Request DTOs are NEVER domain types. Always DTO first -> application service -> domain aggregate.
**RULE 3:** Response DTOs are NEVER domain types. Always aggregate -> mapper -> response DTO.
**RULE 4:** DTO field names MUST match the API specification exactly. Transformation via class-transformer.
**RULE 5:** Separate Create/Update/Response DTOs.

### 05.2 -- DTO Categories

**Request DTOs:**

CreateWorkOrderDto, CreateMaintenanceScheduleDto, CreatePurchaseRequisitionDto, CreateRFQDto, CreatePurchaseOrderDto, CreateSupplierApplicationDto, CreateProjectDto, CreateMilestoneDto, InviteUserDto, RegisterApiKeyDto

**Update DTOs (partial -- all fields optional):**

UpdateWorkOrderDto, UpdateMaintenanceScheduleDto, UpdatePurchaseOrderDto, UpdateSupplierDto, UpdateProjectDto, UpdateUserDto

**Transition/Action DTOs:**

TransitionWorkOrderDto {transition, notes, completion_summary}
ApproveRequisitionDto {decision, notes, conditions}
ConfirmDeliveryDto {line_items[], notes, attachments[]}
SubmitInvoiceDto {invoice_number, line_items[], invoice_date}
RateSupplierDeliveryDto {on_time, quantity_accuracy, quality_rating, notes}
QualifySupplierDto {decision, notes, approved_categories[]}

**Query/Filter DTOs:**

WorkOrderFiltersDto, SupplierFiltersDto, ProcurementFiltersDto, ProjectFiltersDto, AuditLogFiltersDto, SpendAnalyticsQueryDto

**Response DTOs:**

WorkOrderSummaryDto, SupplierSummaryDto, PurchaseOrderSummaryDto, ProjectSummaryDto, WorkOrderDetailDto, SupplierDetailDto, PurchaseOrderDetailDto, ProjectDetailDto

**Relationship Projections (embedded in parent DTOs):**

UserSummaryDto {id, full_name, role, avatar_url}
AssetSummaryDto {id, name, category, reference_number}
LocationSummaryDto {id, name, full_path}
PropertySummaryDto {id, name, slug}
SupplierSummaryDto {id, name, performance_score, status}

**Paginated List Wrapper:**

```typescript
PaginatedResponseDto<T> {
  data: T[]
  pagination: PaginationMetaDto
  meta: ResponseMetaDto
}

SingleResponseDto<T> {
  data: T
  meta: ResponseMetaDto
}
```

**Meta DTO:**

```typescript
ResponseMetaDto {
  request_id: string
  timestamp: string
  api_version: string
  deprecation_warnings?: DeprecationWarningDto[]
}
```

---

## SECTION 06 -- Validation Architecture

### 06.1 -- Four Layers of Validation

**LAYER 1: TRANSPORT VALIDATION (DTOs -- class-validator)**
Validates: format, type, range, required, enum. When: Before reaching any handler. Action: 400 Bad Request.

**LAYER 2: BUSINESS RULE VALIDATION (Domain Services)**
Validates: business rules that require domain knowledge. Example: "Asset must belong to the property in the request." When: Inside domain service. Throws: Domain exceptions. Action: 422 Unprocessable Entity.

**LAYER 3: STATE VALIDATION (State Machine Services)**
Validates: allowed state transitions. Example: "Cannot transition from CLOSED to IN_PROGRESS." When: Inside state machine service. Throws: InvalidTransitionException. Action: 422.

**LAYER 4: DATABASE CONSTRAINTS (Prisma / PostgreSQL)**
Validates: uniqueness, foreign keys, not-null at DB level. Last line of defense -- should rarely be triggered if layers 1-3 are correct. Action: 500 Internal (signals logic gap -- logged + alerted).

### 06.2 -- Validation Pipe Configuration

Global ValidationPipe with:
- whitelist: true (strip unknown properties)
- forbidNonWhitelisted: true (400 on unknown properties)
- transform: true (type coercion for query params)
- transformOptions: enableImplicitConversion: false (explicit types required)
- exceptionFactory: Custom exception factory producing API error contract

### 06.3 -- Custom Validators (Platform-Specific)

| Validator | Purpose | Used On |
|---|---|---|
| @IsUUIDExists({entity, tenantAware: true}) | Validates UUID exists AND belongs to current tenant | asset_id in work order creation |
| @IsDateInFuture() | Validates datetime is in the future | due_at, required_by, expiry |
| @IsApprovedSupplier() | Validates supplier_id is in ACTIVE status | Purchase order supplier selection |
| @IsWithinBudget({codeField: 'budget_code'}) | Validates requested amount doesn't exceed remaining budget | Purchase requisition creation |
| @IsValidTransition({fromField: 'current_status'}) | Validates requested transition is allowed | Transition DTOs |
| @IsPropertyAsset() | Validates asset belongs to the request property | Any asset_id field |
| @IsStrongPassword() | Min 12 chars, upper/lower/number/special | Password fields |
| @IsPhoneNumber({region: 'EG'}) | Egyptian + international phone validation | Contact phone fields |
| @MaxFileSizeBytes(25 * 1024 * 1024) | File upload size validation | Document upload DTOs |
| @IsAllowedMimeType(['image/jpeg','image/png','application/pdf']) | File type validation | Attachment DTOs |

---

## SECTION 07 -- Authentication Implementation

### 07.1 -- Passport.js Strategy Catalog

**STRATEGY 1: JWT_ACCESS (Primary -- every API request)**
- Trigger: Authorization: Bearer {token}
- Validates: Signature, expiry, issuer, audience
- Extracts: user_id, tenant_id, role, scopes, property_ids, session_id, mfa_verified
- Failure: 401 Unauthorized

**STRATEGY 2: JWT_REFRESH (Token renewal)**
- Trigger: /auth/refresh endpoint only
- Source: HttpOnly cookie (not Authorization header)
- Validates: Refresh token + session_id in Redis
- Failure: 401 Unauthorized

**STRATEGY 3: LOCAL (Credential login)**
- Trigger: /auth/login endpoint only
- Validates: email + password
- Executes: PasswordService.verify()
- Failure: 401 AUTH_INVALID_CREDENTIALS

**STRATEGY 4: API_KEY (Machine-to-machine)**
- Trigger: X-API-Key header
- Validates: Key hash in DB, not expired, tenant match
- Extracts: tenant_id, scopes (key-specific)
- Failure: 401

**STRATEGY 5: SAML (Enterprise SSO -- V2+)**
- Trigger: /auth/saml/callback
- Maps SAML attributes to TB user claims

### 07.2 -- Authentication Guards

**Guard Hierarchy (applied in order):**

1. **JwtAuthGuard** (global default) -- Validates JWT, populates request.user. Skips @Public() routes.
2. **TenantGuard** -- Extracts tenant from URL path. Validates user belongs to that tenant. 403 AUTHZ_TENANT_MISMATCH on mismatch.
3. **OptionalJwtAuthGuard** -- Populates request.user IF valid token present. No failure.
4. **MfaGuard** -- @RequiresMfa() routes. Checks mfa_verified in JWT. 403 AUTH_MFA_REQUIRED.
5. **PropertyAccessGuard** -- Verifies user has access to the specific property referenced in the request. TB_SUPER_ADMIN and TB_OPERATIONS_MANAGER bypass.

### 07.3 -- Token Service Contract

```typescript
TokenService:
  generateAccessToken(user): AccessToken  // token, expires_at, scopes
  generateRefreshToken(user, sessionId): RefreshToken  // opaque, stored in Redis
  verifyAccessToken(token): JWTClaims | null
  rotateRefreshToken(refreshToken): { newRefreshToken, accessToken }
  revokeSession(sessionId): void
  isRevoked(sessionId): boolean
```

**Session Revocation List:** Redis SET 'revoked_sessions' with 30-minute TTL. Checked by JWT strategy on every request.

---

## SECTION 08 -- Authorization Implementation

### 08.1 -- Permission Guard Architecture

RBAC + ABAC hybrid. @RequireScope decorator on controller methods.

**ABAC Rules (enforced at application service layer):**

- `isSameTenant(user, resource)`: user.tenant_id === resource.tenant_id
- `isPropertyAccessible(user, propertyId)`: TB_SUPER_ADMIN and TB_OPERATIONS_MANAGER bypass; others must have property in user.property_ids
- `isOwnRecord(user, resource)`: resource.created_by_id === user.id || resource.assigned_to_id === user.id
- `canApproveAmount(user, amount, currency)`: user limit >= converted amount
- `isResourceDeleted(resource)`: resource.is_deleted === true

### 08.2 -- Tenant Isolation Enforcement

Three enforcement points:

1. **Guard Layer:** TenantGuard validates URL tenant_slug matches JWT tenant. Cross-tenant requests rejected at HTTP layer (404, not 403 -- prevents enumeration).
2. **Repository Layer:** BaseRepository always applies WHERE tenant_id = :tenantId. Not optional. Not overridable.
3. **Database Layer (V2+):** PostgreSQL RLS as last resort. Even if application code is bypassed, RLS prevents cross-tenant data access.

**Testing Tenant Isolation (required E2E test):**
1. Create resources for Tenant A
2. Authenticate as Tenant B user
3. Attempt to access Tenant A resources
4. Assert: 404 Not Found

---

## SECTION 09 -- CQRS Architecture

### 09.1 -- CQRS Philosophy for Triangle Black

**Why CQRS:**

Read patterns (dashboard aggregation, work order list with JOINs, report complex SQL) and write patterns (domain validation + events, state transition enforcement, multi-step approval) have fundamentally different optimization needs. Forcing them through the same model adds complexity to both.

CQRS SCOPE:
- All domain write operations: COMMAND pattern
- All read/reporting operations: QUERY pattern
- Internal communication: EVENTS
- NOT: full event sourcing (V1.0). Considered for V3+.

### 09.2 -- Command Design

**Command Anatomy:** Plain TypeScript class. Named {Verb}{Resource}Command. Carries ALL data needed to execute.

```typescript
class CreateWorkOrderCommand {
  constructor(
    readonly tenantId: string,
    readonly propertyId: string,
    readonly requestedBy: string,
    readonly title: string,
    readonly type: WorkOrderType,
    readonly priority: WorkOrderPriority,
    readonly locationId: string,
    readonly assetId: string | null,
    readonly assignedTo: string | null,
    readonly description: string | null,
    readonly dueAt: Date | null,
    readonly idempotencyKey: string,
  ) {}
```

**Command Bus:** NestJS CQRS CommandBus dispatches commands to handlers. Each command has exactly ONE handler decorated with @CommandHandler.

**Command Handler Responsibilities:**
1. Idempotency check (Redis -- has this key been processed?)
2. Fetch required aggregates from repositories
3. Execute domain service operations
4. Persist changes (within Prisma transaction)
5. Publish domain events (AFTER transaction commit)
6. Store idempotency key (with result -- 24hr TTL)
7. Return response DTO

### 09.3 -- Command Catalog

**Engineering:**
CreateWorkOrderCommand, UpdateWorkOrderCommand, TransitionWorkOrderCommand, AssignWorkOrderCommand, DeleteWorkOrderCommand, CreateWorkOrderTemplateCommand

**Maintenance:**
CreateMaintenanceScheduleCommand, UpdateMaintenanceScheduleCommand, CompleteMaintenanceTaskCommand, GenerateScheduledTasksCommand, PauseMaintenanceScheduleCommand

**Procurement:**
CreatePurchaseRequisitionCommand, ApproveRequisitionCommand, RejectRequisitionCommand, CreateRFQCommand, SubmitRFQResponseCommand, CreatePurchaseOrderCommand, ApprovePurchaseOrderCommand, RejectPurchaseOrderCommand, ConfirmDeliveryCommand, SubmitInvoiceCommand, PerformThreeWayMatchCommand

**Suppliers:**
SubmitSupplierApplicationCommand, ApproveSupplierCommand, SuspendSupplierCommand, DeactivateSupplierCommand, UpdateSupplierDocumentCommand, RateSupplierDeliveryCommand

**Projects:**
CreateProjectCommand, UpdateProjectCommand, CompleteMilestoneCommand, LogProjectProgressCommand, RaiseProjectIssueCommand, CloseProjectCommand

**Identity:**
RegisterUserCommand, InviteUserCommand, ChangeUserRoleCommand, RevokeUserAccessCommand, UpdateUserProfileCommand, GenerateApiKeyCommand, RevokeApiKeyCommand

### 09.4 -- Query Design

**Query Anatomy:** Named {Resource}{Variation}Query. Returns strongly typed read models (not domain aggregates).

```typescript
class GetWorkOrderDetailQuery {
  constructor(
    readonly workOrderId: string,
    readonly tenantId: string,
    readonly requestedBy: string,
    readonly includes: WorkOrderIncludes[],
  ) {}
```

**Query Handler Responsibilities:**
1. Authorize access (can this user see this record?)
2. Execute optimized read query (can use raw SQL/Prisma)
3. Apply role-based field filtering (exclude internal_notes for clients)
4. Map to response DTO

### 09.5 -- Idempotency Implementation

**Storage:** Redis Hash: 'idempotency:{tenantId}:{idempotencyKey}'. TTL: 86400 seconds (24 hours).

**Flow in Command Handler:**
1. Check Redis for key
2. If not exists: SET status=PROCESSING, proceed
3. If status=PROCESSING: wait + return cached result
4. If status=COMPLETED: return cached result immediately
5. If status=FAILED: allow retry

**Concurrent Request Handling:** Redis SETNX ensures only one sets PROCESSING. Second request gets 409 with first request's result.

### Query Catalog:

**Engineering:**
ListWorkOrdersQuery (filterable, paginated), GetWorkOrderDetailQuery, GetWorkOrderHistoryQuery, GetWorkOrderKPIsQuery, GetEngineerPerformanceQuery

**Maintenance:**
GetMaintenanceCalendarQuery, ListMaintenanceSchedulesQuery, GetMaintenanceTaskDetailQuery, GetComplianceReportDataQuery, GetMaintenanceSummaryQuery

**Procurement:**
ListPurchaseRequisitionsQuery, GetRequisitionDetailQuery, ListRFQsQuery, GetRFQWithResponsesQuery, ListPurchaseOrdersQuery, GetPurchaseOrderDetailQuery, GetSpendAnalyticsQuery, GetBudgetUtilizationQuery

**Suppliers:**
SearchSuppliersQuery (ranked + filtered), GetSupplierDetailQuery, GetSupplierPerformanceQuery, GetSupplierDocumentsQuery, ListSupplierApplicationsQuery

**Intelligence:**
GetOperationalHealthQuery (dashboard data), GetPortfolioHealthQuery (multi-property), ListAIInsightsQuery, ListAlertsQuery, GetReportDataQuery

**Assets:**
ListAssetsQuery, GetAssetDetailQuery (360-degree history view), GetAssetHistoryQuery, SearchAssetByQRQuery (QR scan -> asset + linked WOs)

---

## SECTION 10 -- Domain Events

### 10.1 -- Event Architecture

**EVENT FLOW:**
- Application service -> EventBus.publish(event) -- ALWAYS after successful database transaction commit. NEVER inside.
- Internal delivery: EventEmitter2 -> all registered handlers (synchronous-ish). Used for cache invalidation, health score recalc, alert evaluation, audit log write.
- External delivery (V2+): Redis Pub/Sub channel per event type. Webhook delivery, AI processing, cross-microservice.

**EVENT ANATOMY:**
Every event is a plain TypeScript class. Named {Resource}{PastTenseVerb}.

```typescript
abstract class DomainEvent {
  readonly eventId: string           // UUID v4
  readonly eventType: string         // Class name
  readonly tenantId: string
  readonly propertyId: string
  readonly occurredAt: Date
  readonly triggeredBy: string       // User ID
  readonly correlationId: string     // Request trace ID
}
```

### 10.3 -- Event Handler Catalog

**Cross-Cutting Event Handlers:**

- **AuditLogHandler** (ALL events): Serializes event to AuditLog record via async queue. Retention: permanent.
- **WebhookDeliveryHandler** (ALL events): Matches event type against webhook subscriptions. Enqueues delivery job for each matching subscription.
- **NotificationRouter** (alert-generating events): SLA breach -> notification; overdue maintenance -> alert; supplier document expiry -> alert; budget threshold -> alert.
- **HealthScoreInvalidator** (KPI-affecting events): WorkOrderClosed -> invalidate SLA cache; MaintenanceTaskCompleted -> invalidate compliance; PurchaseOrderCreated -> invalidate procurement efficiency; SupplierPerformanceUpdated -> invalidate supplier score; All -> mark for recomputation.
- **AIInsightTrigger** (pattern-analysis events): WorkOrderClosed -> check recurring failure patterns; InvoiceMatched -> check spend anomalies; SupplierPerformanceUpdated -> update health model.

**Domain-Internal Event Handlers:**

- **Engineering:** OnWorkOrderAssigned -> send push notification + start SLA timer. OnWorkOrderSLABreached -> send escalation notification.
- **Procurement:** OnRequisitionApproved -> route to procurement queue. OnDeliveryConfirmed -> trigger invoice matching. OnPurchaseOrderSent -> start delivery tracking.
- **Suppliers:** OnSupplierDocumentExpiring -> send renewal reminder. OnSupplierDocumentExpired -> block POs + update status. OnSupplierPerformanceUpdated -> recalculate score.
- **Maintenance:** OnMaintenanceTaskOverdue -> escalate + flag compliance dashboard.

---

## SECTION 11 -- Queue Architecture

### 11.1 -- Queue Design Philosophy

**RULE 1:** NEVER BLOCK THE REQUEST THREAD. Any operation taking >200ms or having external dependency is queued.

**RULE 2:** EVERY JOB IS IDEMPOTENT. Jobs can be retried multiple times without side effects. Jobs check "was this already processed?" before executing.

**RULE 3:** JOBS HAVE EXPLICIT FAILURE HANDLING. Every job type has a defined retry strategy. Every job type has a defined dead-letter policy. Failed jobs logged with full context.

**RULE 4:** QUEUES ARE MONITORED. Queue depth, processing rate, failure rate, and job latency all monitored via BullMQ metrics.

### 11.2 -- Queue Catalog

**Queue: scheduled-tasks (Cron-triggered operational automation)**

| Job | Cron | Purpose |
|---|---|---|
| GeneratePreventiveWorkOrders | 00:00 daily | PM task generation |
| CheckSLABreaches | */5 * * * * | 5-min SLA monitor |
| CheckMaintenanceOverdue | 00:00 daily | Overdue detection |
| CheckSupplierDocumentExpiry | 06:00 daily | Compliance check |
| ComputeHealthScores | */15 * * * * | 15-min refresh |
| SendWeeklyReports | 18:00 Sunday | Weekly narrative |
| CleanExpiredIdempotencyKeys | 02:00 daily | Redis cleanup |
| CleanExpiredSessions | 02:30 daily | Session cleanup |
| ArchiveOldNotifications | 03:00 daily | >90 days archival |
| ProcessOfflineSync | On reconnect | Queued offline ops |

---

## SECTION 12 -- Caching Architecture

### 12.1 -- Caching Strategy by Data Type

**CACHE KEY CONVENTION:** {env}:{tenant}:{domain}:{resource}:{identifier}:{variant}

**TIER 1: HOT CACHE (Redis) -- 30 seconds to 5 minutes**
Dashboard health scores, KPI aggregates, active work order counts, notification counts. Served on every page load.

**TIER 2: WARM CACHE (Redis) -- 5 minutes to 1 hour**
Supplier directory, asset registry, user profiles, property configuration, SLA policies, reference data. Changes infrequently but accessed often.

**TIER 3: COLD CACHE (Redis) -- 1 hour to 24 hours**
Completed report data, historical analytics, archived work order summaries. Never changes after creation.

**NEVER CACHE:** Active work order status, payment/financial transaction details, user sessions, approval queue items, AI-generated narratives while being generated.

### 12.2 -- Cache Invalidation Strategy

| Event | Cache Keys Invalidated |
|---|---|
| WorkOrder status change | work-order:{id}:*, engineering:work-orders:list:* |
| Procurement event (PO created, delivery confirmed) | procurement:spend-analytics:{propertyId}:*, procurement:budget:{code}:*, intelligence:health-score:{propertyId}:* |
| Supplier performance update | suppliers:{supplierId}:*, suppliers:directory:{tenantId}:* |
| Maintenance task completion | maintenance:calendar:{propertyId}:*, maintenance:compliance:{propertyId}:* |
| Asset update | assets:{assetId}:* |

**CACHE STAMPEDE PREVENTION:** getOrSet with distributed lock. Redis SET NX with 5-second lock TTL. Only one worker computes -- others wait.

---

## SECTION 13 -- Background Jobs

### 13.1 -- Operational Automation Jobs

**GeneratePreventiveWorkOrders (Nightly)**
- Trigger: Cron 00:00 daily
- Purpose: Create work orders for maintenance tasks scheduled for the following day
- Process: Fetch all schedules where next_due_date = tomorrow. For each, check no WO already exists, create WO linked to schedule + asset, assign to default team, set SLA, emit event.
- Failure: Retry. Alert on 3 consecutive failures.
- Expected Duration: <5 minutes for 1,000 schedules.

**CheckSLABreaches (Every 5 Minutes)**
- Trigger: Cron */5 * * * *
- Purpose: Detect work orders that have breached SLA
- Process: Fetch open/assigned/in_progress WOs where sla_deadline < NOW() and sla_status != 'BREACHED'. Update to BREACHED. Emit WorkOrderSLABreachedEvent.
- Concurrency: Distributed lock (one node at a time).

**CheckSupplierDocumentExpiry (Daily)**
- Trigger: Cron 06:00 daily
- Purpose: Alert on supplier documents expiring in 60/30/7 days
- Deduplication: Redis key 'doc-expiry-alerted:{documentId}:{date}' TTL: 25hr.

**ComputeHealthScores (Every 15 Minutes)**
- Trigger: Cron */15 * * * + event-driven invalidation
- Purpose: Recompute operational health scores
- Optimization: Only recomputes properties marked dirty in Redis set. Event handlers add property to dirty set on relevant events.

**GenerateWeeklyAINarrative**
- Trigger: Cron 18:00 every Sunday
- Purpose: AI-generated weekly operational summary per property
- Process: Aggregate 7-day data. Build structured prompt. Call AI API. Store AI response. Trigger PDF wrapping. Notify GM.

**AnalyzeWorkOrderPatterns**
- Trigger: Nightly + after WorkOrderClosedEvent (debounced)
- Purpose: Detect recurring failure patterns per asset
- Process: For each asset with >=3 reactive work orders in 60 days, check same-category pattern. If no PM schedule exists, generate AIInsight recommendation.

---

## SECTION 14 -- Logging Architecture

### 14.1 -- Logging Philosophy

Structured JSON logging with Pino. Every log entry has a correlation ID, tenant context, and context. No PII in logs. No secrets. Log level is runtime-configurable.

### 14.2 -- Log Levels

| Level | Usage |
|---|---|
| ERROR | System failures requiring immediate investigation. Full stack trace + context. |
| WARN | Unexpected but recoverable: domain exception, cache miss on critical data, slow query (>500ms), retry attempt, deprecated API. |
| INFO | Normal operational events: request received, command executed, event published, user authenticated. Business-significant only. |
| DEBUG | Detailed execution trace. Development/staging only. NEVER production. |
| VERBOSE | Deep trace for specific investigation. Per-session via feature flag. Request payload, response body, headers. |

### 14.3 -- Log Entry Schema

```json
{
  "level": "info",
  "timestamp": "2024-11-15T12:33:01.847Z",
  "request_id": "req_8f2a1b3c4d5e6f7a",
  "correlation_id": "corr_a1b2c3d4",
  "trace_id": "otel-trace-id",
  "tenant_id": "four-seasons-sharm",
  "user_id": "uuid",
  "user_role": "TB_FIELD_ENGINEER",
  "property_id": "uuid",
  "http": {
    "method": "PATCH",
    "path": "/v1/four-seasons-sharm/engineering/work-orders/uuid/transitions",
    "status": 200,
    "duration_ms": 145,
    "user_agent": "TB-Mobile/1.0 (Android 14)",
    "ip": "HASHED"
  },
  "domain": "engineering",
  "resource_type": "work_order",
  "resource_id": "uuid",
  "event_type": "work_order.status_changed",
  "message": "Work order status transitioned",
  "payload": {
    "from_status": "ASSIGNED",
    "to_status": "IN_PROGRESS",
    "transition": "START_WORK"
  },
  "service": "tb-api",
  "environment": "production",
  "version": "1.4.2",
  "node": "pod-tb-api-xyz-abc"
}
```

### 14.4 -- Log Categories

| Category | What is logged | Level |
|---|---|---|
| Request Logs | Every inbound HTTP request + response. Method, path, status, duration, user context. | INFO |
| Command Logs | Every command execution start + outcome. Command type, resource, outcome, duration. | INFO |
| Query Logs | Slow queries only (>500ms at WARN). | DEBUG/WARN |
| Event Logs | Every domain event published + handler execution + outcome. | INFO |
| Job Logs | Background job start/completion/failure. Job ID, type, tenant, duration, retry count. | INFO |
| Security Logs | Login, logout, failure, MFA. Forbidden access attempts. API key usage. Sensitive operations. | INFO+SIEM |
| Performance Logs | Slow request alerts, cache hit rate, queue depth, connection pool. | WARN/ERROR |

### 14.5 -- Log Routing and Retention

| Type | Retention | Rationale |
|---|---|---|
| ERROR | 24 months | Regulatory + forensic |
| WARN | 6 months | Operational investigation |
| INFO | 3 months | Business-significant |
| DEBUG | 7 days (dev only) | N/A |
| SECURITY | 36 months | Compliance + audit |

---

## SECTION 15 -- Monitoring & Observability

### 15.1 -- Observability Pillars

**PILLAR 1: METRICS (Prometheus + Grafana)**
Quantitative measurements: request rate, error rate, latency, queue depth, cache hit rate, health scores, business metrics per tenant/property.

**PILLAR 2: LOGS (Structured JSON + Aggregator)**
Detailed event records on every platform event.

**PILLAR 3: TRACES (OpenTelemetry + Jaeger/X-Ray)**
Distributed request paths. 100% errors sampled. 5% success sampled in production.

### 15.2 -- Business Metrics (per tenant + property)

- tb_work_orders_created_total{tenant, property, priority, type}
- tb_work_orders_sla_breached_total{tenant, property, priority}
- tb_work_orders_sla_compliance_rate{tenant, property}
- tb_maintenance_compliance_rate{tenant, property}
- tb_procurement_cycle_time_hours{tenant, property}
- tb_supplier_health_score_avg{tenant, property}
- tb_operational_health_score{tenant, property}

### 15.3 -- Alert Rules (Production)

**CRITICAL (Page on-call):** API error rate > 5% for 5 min. P99 > 5s for 5 min. Database connection pool exhausted. Redis unavailable.

**HIGH (Alert within 15 min):** Error rate > 2% for 10 min. P95 > 2s for 10 min. Queue depth > 1000 for 15 min. Cache hit rate < 50% for 30 min.

**MEDIUM (Alert within 1 hour):** Slow query rate > 5% for 30 min. Webhook failure rate > 20% for 1 hour. AI API error > 10% for 30 min.

**BUSINESS ALERTS:** Property health score drops > 15 points. SLA breach count increases > 3 in 1 hour. Maintenance compliance drops below 80%. Spend anomaly > 30% over category benchmark.

### 15.4 -- Health Check Endpoints

- **GET /health** -- Liveness probe (load balancer). Response: { status: 'ok', uptime: seconds }
- **GET /health/ready** -- Readiness probe (Kubernetes). Checks: database, Redis, required config. Response: { status, checks: { database, redis, storage } }
- **GET /health/deep** -- Extended health with business metrics. Auth required: TB_SUPER_ADMIN. Includes: queue depths, job status, cache stats, memory/CPU, version info.

---

## SECTION 16 -- Testing Architecture

### 16.1 -- Testing Philosophy

**TEST PYRAMID:**
```
    ┌──────────────────────────┐
    │    E2E TESTS (10%)       │   Few, slow, high confidence
    │  Full platform scenarios │
    ├──────────────────────────┤
    │  INTEGRATION TESTS (30%) │   Database + services wired
    │  Module-level workflows  │
    ├──────────────────────────┤
    │    UNIT TESTS (60%)      │   Many, fast, isolated
    │  Domain logic + services │
    └──────────────────────────┘
```

**QUALITY GATES (CI/CD must pass all):**
- Unit test coverage: >= 85% on domain + application layers
- Integration test coverage: >= 70% on all modules
- E2E test coverage: All critical user journeys
- Zero known critical bugs
- Zero test flakiness tolerance

### 16.2 -- Unit Testing

**Scope:** Domain entities, aggregates, domain services, value objects, state machines, validation rules.

**Business Rule Examples to Unit Test:**

SLACalculationService:
- CRITICAL priority -> 1 hour deadline
- HIGH priority -> 2 hour deadline
- MEDIUM priority -> 8 hour deadline
- LOW priority -> 24 hour deadline
- Missing SLA policy -> SLAPolicyNotFoundException
- 50% warning threshold calculated correctly
- 75% warning threshold calculated correctly

ThreeWayMatchService:
- Exact match -> MATCHED status
- Quantity mismatch -> QUANTITY_MISMATCH
- Price within tolerance -> MATCHED
- Price exceeds tolerance -> PRICE_VARIANCE
- Auto-approval eligible when within tolerance
- Manual review required when quantity mismatch

WorkOrderStateMachine:
- All 14 valid transitions succeed
- All invalid transitions throw InvalidTransitionException
- CLOSED state has zero allowed transitions
- Field engineer cannot approve completion
- Role-specific transition restrictions enforced

### 16.3 -- Integration Testing

**Scope:** Application services with real database, repository implementations, command handlers end-to-end, guard behavior with real JWT tokens.

**Database Strategy:** PostgreSQL via testcontainers. Each test suite gets a clean database. Seeded with fixture data. Transactions rolled back after each test.

### 16.4 -- End-to-End Testing

**Critical User Journey Tests:**

**Journey 1: Work Order Full Lifecycle**
1. Authenticate as TB_ENGINEER_SUPERVISOR
2. POST /work-orders -> create, status=OPEN
3. PATCH /work-orders/:id/transitions -> ASSIGN (to field engineer Hassan)
4. Re-authenticate as Hassan (field engineer)
5. PATCH .../transitions -> START_WORK
6. PATCH .../transitions -> COMPLETE (with photo + checklist)
7. Re-authenticate as supervisor
8. PATCH .../transitions -> APPROVE_COMPLETION -> CLOSED, audit log entry, health score invalidated

**Journey 2: Procurement Cycle**
1. POST /purchase-requisitions -> approval workflow triggered
2. PATCH /purchase-requisitions/:id/approvals -> APPROVED
3. POST /rfqs -> 3 quote submissions
4. POST /purchase-orders -> PO created, supplier notified
5. PATCH /deliveries/:id/confirm -> invoice matching eligible
6. POST /invoices + POST /invoices/:id/matches -> three-way match computed

**Journey 3: Tenant Isolation Verification**
1. Tenant A data seeded
2. Authenticate as Tenant B user
3. GET /work-orders/:id (Tenant A) -> 404 Not Found (not 403 -- prevents enumeration)
4. POST /work-orders with Tenant A's asset ID -> 422 Validation Error

**Journey 4: SLA Breach Detection**
1. Work order created with 1-minute SLA
2. Wait 90 seconds (or time manipulation)
3. SLA breach job executes -> sla_status = BREACHED, notification queued, alert created

**Journey 5: Offline Sync**
1. POST /work-orders/:id/transitions with Idempotency-Key -> 201 Created
2. POST same request again (same key) -> 200 + cached result (not duplicate)

### 16.5 -- Security Testing (Automated CI)

**AUTHENTICATION:** No JWT -> 401. Expired JWT -> 401. Tampered JWT -> 401. Revoked session -> 401. Brute force (6th attempt) -> 429.

**AUTHORIZATION:** Field engineer cannot view other engineers' WOs. Client portal user cannot see internal_notes. CLIENT_GM cannot approve purchase orders. TB_FIELD_ENGINEER cannot access procurement module. Approval amount exceeding limit -> 403.

**TENANT ISOLATION:** Cross-tenant resource access -> 404. Cross-tenant resource creation (wrong asset) -> 422.

**INPUT VALIDATION:** SQL injection -> 400. XSS payload -> stripped. Extremely large payloads -> 413. Unknown fields (whitelist:true) -> stripped.

**IDEMPOTENCY:** Duplicate key -> 409. Concurrent requests (same key) -> single result.

---

## SECTION 17 -- Folder Structure

```
src/
├── main.ts                          NestJS bootstrap + global config
├── app.module.ts                    Root module
├── app.controller.ts                Health check endpoint only
│
├── config/                          Environment configuration
│   ├── configuration.ts
│   ├── database.config.ts
│   ├── redis.config.ts
│   ├── jwt.config.ts
│   ├── storage.config.ts
│   └── ai.config.ts
│
├── common/                          Shared cross-cutting concerns
│   ├── decorators/
│   │   ├── public.decorator.ts
│   │   ├── require-scope.decorator.ts
│   │   ├── require-mfa.decorator.ts
│   │   ├── current-user.decorator.ts
│   │   ├── tenant-context.decorator.ts
│   │   └── cacheable.decorator.ts
│   ├── guards/
│   │   ├── jwt-auth.guard.ts
│   │   ├── optional-jwt.guard.ts
│   │   ├── api-key.guard.ts
│   │   ├── permissions.guard.ts
│   │   ├── tenant.guard.ts
│   │   ├── property-access.guard.ts
│   │   └── mfa.guard.ts
│   ├── interceptors/
│   │   ├── request-context.interceptor.ts
│   │   ├── tenant-context.interceptor.ts
│   │   ├── logging.interceptor.ts
│   │   ├── performance.interceptor.ts
│   │   └── cache-invalidation.interceptor.ts
│   ├── filters/
│   │   ├── is-uuid-exists.validator.ts
│   │   ├── is-date-in-future.validator.ts
│   │   ├── is-approved-supplier.validator.ts
│   │   ├── is-within-budget.validator.ts
│   │   ├── is-valid-transition.validator.ts
│   │   ├── is-property-asset.validator.ts
│   │   ├── is-strong-password.validator.ts
│   │   ├── is-allowed-mime-type.validator.ts
│   │   └── max-file-size.validator.ts
│   ├── exceptions/
│   │   ├── domain.exception.ts
│   │   ├── validation.exception.ts
│   │   ├── not-found.exception.ts
│   │   ├── conflict.exception.ts
│   │   ├── forbidden.exception.ts
│   │   ├── invalid-transition.exception.ts
│   │   ├── optimistic-lock.exception.ts
│   │   ├── tenant-mismatch.exception.ts
│   │   ├── sla-policy-not-found.exception.ts
│   │   └── budget-exceeded.exception.ts
│   ├── dto/
│   │   ├── pagination.dto.ts
│   │   ├── cursor-pagination.dto.ts
│   │   ├── paginated-response.dto.ts
│   │   ├── single-response.dto.ts
│   │   └── response-meta.dto.ts
│   ├── types/
│   │   ├── authenticated-user.type.ts
│   │   ├── tenant-context.type.ts
│   │   ├── request-context.type.ts
│   │   ├── page.type.ts
│   │   └── money.type.ts
│   └── utils/
│       ├── date.utils.ts
│       ├── currency.utils.ts
│       ├── reference-number.utils.ts
│       ├── hash.utils.ts
│       └── pagination.utils.ts
│
├── infrastructure/                          Infrastructure modules
│   ├── database/ (database.module.ts, prisma.service.ts, prisma-health.indicator.ts)
│   ├── cache/ (cache.module.ts, cache.service.ts, redis.service.ts, cache-invalidation.service.ts)
│   ├── queue/ (queue.module.ts, queue.service.ts, queue-metrics.service.ts)
│   ├── event-bus/ (event-bus.module.ts, event-bus.service.ts, event-store.service.ts)
│   ├── storage/ (storage.module.ts, storage.service.ts, image-processing.service.ts)
│   └── notification/ (notification.module.ts, notification.service.ts, email.service.ts, push-notification.service.ts,
│   │                  in-app-notification.service.ts, notification-preferences.service.ts, templates/)
│
├── modules/                         Domain modules
│   ├── identity/
│   │   ├── identity.module.ts
│   │   ├── controllers/
│   │   ├── commands/ (register-user/, invite-user/, change-user-role/)
│   │   ├── queries/    (get-user-detail/, list-users/)
│   │   ├── events/     (user-registered.event.ts, user-role-changed.event.ts)
│   │   ├── domain/      (entities/, value-objects/, services/ -- password, token, mfa)
│   │   ├── repositories/ (interfaces/, prisma/)
│   │   ├── services/     (auth-orchestration.service.ts)
│   │   ├── dto/
│   │   └── strategies/  (jwt.strategy.ts, jwt-refresh.strategy.ts, local.strategy.ts, api-key.strategy.ts)
│   ├── tenant/
│   │   ├── tenant.module.ts
│   │   ├── controllers/
│   │   ├── commands/
│   │   ├── queries/
│   │   ├── domain/
│   │   ├── repositories/
│   │   ├── services/     (tenant-provisioning.service.ts, property-config.service.ts, tenant-context.service.ts)
│   │   └── dto/
│   ├── asset/
│   │   ├── asset.module.ts
│   │   ├── controllers/
│   │   ├── commands/
│   │   ├── queries/
│   │   ├── domain/      (entities/, value-objects/, services/ -- qr-code, location-hierarchy)
│   │   ├── repositories/
│   │   └── services/
│   └── engineering/
│   │   ├── engineering.module.ts
│   │   ├── controllers/   (work-orders.controller.ts, work-order-templates.controller.ts, sla-policies.controller.ts)
│   │   ├── commands/   (create-work-order/, update-work-order/, transition-work-order/, assign-work-order/, delete-work-order/)
│   │   ├── queries/    (list-work-orders/, get-work-order-detail/, get-work-order-history/, get-engineer-performance/)
│   │   ├── events/     (work-order-created.event.ts, work-order-assigned.event.ts, work-order-status-changed.event.ts, work-order-sla-breached.event.ts, work-order-closed.event.ts)
│   │   ├── event-handlers/
│   │   ├── domain/      (entities/, value-objects/ -- priority, status, sla-deadline, resolution)
│   │   ├── repositories/ (interfaces/ prisma/)
│   │   ├── services/     (work-order-creation.service.ts, work-order-analytics.service.ts)
│   │   ├── dto/
│   │   └── policies/     (work-order.policy.ts)
│   ├── maintenance/
│   │   (mirrors engineering structure)
│   ├── procurement/
│   │   (mirrors engineering structure)
│   ├── supplier/
│   │   (mirrors engineering structure)
│   ├── project/
│   │   (mirrors engineering structure)
│   ├── intelligence/
│   │   (mirrors engineering structure)
│   ├── webhook/
│   │   (mirrors engineering structure)
│   └── audit/
│       (mirrors engineering structure)

├── jobs/
│   ├── processors/    (email, push-notification, webhook-delivery, report-generation,
│   │                   ai-processing, document-processing, audit-log-write)
│   └── scheduled/     (generate-preventive-work-orders.job.ts, check-sla-breaches.job.ts,
│   │                   check-maintenance-overdue.job.ts, check-supplier-document-expiry.job.ts,
│   │                   compute-health-scores.job.ts, generate-weekly-reports.job.ts,
│   │                   clean-expired-idempotency-keys.job.ts, analyze-work-order-patterns.job.ts)

├── ai/
│   ├── ai.module.ts
│   ├── ai-client.service.ts      LLM API abstraction
│   ├── prompt-builder.service.ts Template-based prompt construction
│   ├── insight-generators/ (maintenance-prediction, procurement-anomaly, supplier-health, weekly-narrative, work-order-pattern)
│   └── models/
│
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seeds/
│       ├── seed.ts
│       ├── test.seed.ts
│       └── fixtures/
│           ├── tenants.ts
│           ├── properties.ts
│           ├── users.ts
│           ├── asset-categories.ts
│           └── sla-policies.ts
│
test/
├── unit/
│   ├── engineering/   (work-order-state-machine.spec.ts, sla-calculation.spec.ts,
│   │                  work-order.aggregate.spec.ts)
│   ├── procurement/ (three-way-match.spec.ts, approval-threshold.spec.ts, budget-tracking.spec.ts)
│   ├── suppliers/    (performance-score.spec.ts)
│   └── intelligence/
│       └── (health-score-computation.spec.ts)
│   ├── integration/
│       ├── setup/       (test-app.factory.ts, database.setup.ts, test-containers.setup.ts)
│       ├── engineering/   (create-work-order.integration.spec.ts, transition-work-order.integration.spec.ts,
│       │                  work-order-repository.integration.spec.ts)
│       └── security/
│       └── (tenant-isolation.integration.spec.ts, auth-guards.integration.spec.ts, rate-limiting.integration.spec.ts)
│   └── e2e/
│       ├── setup/
│       ├── work-order-lifecycle.e2e.spec.ts
│       ├── procurement-cycle.e2e.spec.ts
│       ├── tenant-isolation.e2e.spec.ts
│       ├── sla-breach-detection.e2e.spec.ts
│       └── offline-idempotency.e2e.spec.ts
```

---

## CROSS-DOCUMENT ALIGNMENT

| Area | Alignment |
|---|---|
| Modules aligned with DDD bounded contexts (Domain Architecture) | Done |
| CQRS commands aligned with API POST/PATCH endpoints (API Design) | Done |
| Events aligned with Webhook event catalog (API) | Done |
| Queue jobs aligned with background job NFRs (Enterprise Architecture) | Done |
| Auth strategies aligned with OAuth grant types (API) | Done |
| RBAC scopes aligned with permission matrix (API) | Done |
| DTOs aligned with OpenAPI request/response schemas (API) | Done |
| Validation aligned with Acceptance Criteria (Product) | Done |
| Error handling aligned with Error Standards (API) | Done |
| Tenant isolation aligned with Security Architecture | Done |
| Test journeys aligned with User Stories (Product) | Done |

---

*This document implements the architecture defined in 11-ENTERPRISE-ARCHITECTURE.md. If implementation and spec diverge, the API specification wins.*