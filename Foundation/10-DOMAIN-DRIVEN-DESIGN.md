# Domain-Driven Design

## Document Information

| Field | Value |
|---|---|
| **Document ID** | TB-ARCH-10 |
| **Version** | 2.0 |
| **Document Owner** | DDD Architect |
| **Status** | Draft |
| **Classification** | Internal - Architecture |
| **Dependencies** | 04-BUSINESS-CAPABILITY-MAP, 05-OPERATIONAL-WORKFLOWS, 07-UBIQUITOUS-LANGUAGE, 08-BUSINESS-RULES |
| **Predecessor** | Domain-Driven Design Architecture Document v1.0, Product Design Document v1.0 |

---

## 1. DDD Philosophy for Triangle Black

The domain model is not a diagram. It is not a database schema. It is not a class hierarchy. The domain model is a rigorously defined shared language between business experts and engineers, expressed in code, enforced in boundaries, and protected by rules. Every line of code written after this document must honor this model or challenge it explicitly. This principle, drawn from Eric Evans' foundational work on Domain-Driven Design, is the architectural contract that binds the engineering team to the business reality of Triangle Black's operations in the hospitality engineering industry.

Every bounded context in the Triangle Black Digital Ecosystem maps directly to a business capability defined in the Business Capability Map. This is not accidental. The bounded context is the software expression of a business capability boundary. When a business capability changes, the bounded context changes. When a bounded context changes, the code changes. This traceability from business strategy to code structure is the primary value of Domain-Driven Design for Triangle Black. It ensures that the software remains aligned with the business as both evolve.

Every aggregate maps to a real-world business concept that Triangle Black's team members, clients, and suppliers recognize and use in their daily operations. A Quotation is not an abstract data structure. It is a document that the sales manager prepares, the CEO approves, and the hotel client reviews. The aggregate design must protect the business rules that govern how a Quotation is created, revised, approved, and converted into a contract. If the aggregate allows a quotation to be sent without margin approval, the aggregate is wrong, not the business rule.

Every domain event represents something that actually happens in Triangle Black's operations. A WorkOrderCompleted event is not a database update notification. It is the business fact that an engineer has finished a repair at a hotel property, has uploaded photographic evidence, and the work has been verified by a supervisor. The event carries the business meaning of that fact and triggers consequences in other bounded contexts: the operational intelligence context updates the SLA compliance metric, the client portal context updates the project progress view, and the audit context records the completion for compliance purposes.

The domain model for Triangle Black is specialized for the hospitality engineering industry. The concepts, rules, and workflows reflect the reality of managing HVAC systems in 500-room resorts in Sharm El Sheikh, sourcing chiller units from suppliers in Cairo, and delivering renovation projects within seasonal windows before the tourist high season begins. The model is not generic. It is not a CRM framework, a project management template, or a procurement engine. It is the domain model of an operational engineering partner serving the hospitality industry in Egypt and the Middle East.

---

## 2. Domain Classification

Domain-Driven Design classifies domains into three categories based on their strategic importance to the business. Core domains are where the business differentiates itself and wins in the market. Supporting domains are necessary for the business to function but do not create competitive advantage. Generic domains are common across all businesses and are often candidates for off-the-shelf solutions. This classification drives investment priorities, team allocation, and architectural decisions.

### 2.1 Core Domains (Competitive Advantage)

Core domains are where Triangle Black wins. These are the domains where deep domain expertise, proprietary processes, and specialized software create barriers to competition. Investment in core domains produces the highest return because it directly supports the company's unique value proposition.

**Sales and Commercial:** This domain governs how Triangle Black wins clients. In the hospitality engineering market, winning a contract requires deep understanding of the client's property, rapid and professional quotation preparation, competitive pricing based on supplier relationships, and a sales process that builds trust with hotel owners and general managers. The Sales and Commercial domain captures the lead-to-contract lifecycle with domain-specific rules for quotation margin protection, multi-property account management, and hospitality-focused qualification criteria. This is a core domain because Triangle Black's ability to win contracts faster and more professionally than competitors directly determines revenue growth.

**Project Execution:** This domain governs how Triangle Black delivers engineering value. Hospitality projects have unique constraints: seasonal timelines (renovations must complete before peak season), guest experience impact (work cannot disturb guests), multi-discipline coordination (HVAC, electrical, plumbing, fire safety), and strict handover requirements (snag lists, completion certificates, as-built drawings). The Project Execution domain captures the full lifecycle from contract-to-project conversion through milestone delivery to client handover. This is a core domain because project delivery quality is the primary driver of client retention and referrals, which are the most cost-effective sources of new business.

**Procurement and Supply:** This domain governs how Triangle Black sources materials and equipment for its projects. In Egypt's hospitality engineering market, procurement is complex: supplier reliability varies significantly, pricing is often negotiated rather than list-based, delivery timelines are unpredictable, and quality consistency requires ongoing monitoring. The Procurement and Supply domain captures the full procurement lifecycle from requisition through RFQ, purchase order issuance, delivery confirmation, and three-way invoice matching. This is a core domain because procurement efficiency directly impacts project margins, and supplier relationships are a competitive asset that Triangle Black has built over years of market operation.

### 2.2 Supporting Domains (Necessary but Not Differentiating)

Supporting domains are necessary for the business to function but do not by themselves create competitive advantage. They must be implemented well, but they do not warrant the same level of investment and customization as core domains.

**Client Success:** This domain governs how Triangle Black retains clients through transparency, communication, and demonstrated value. The Client Portal, communication threads, document libraries, and report delivery are all part of this domain. While client retention is critically important to the business, the mechanisms of client success (providing visibility, enabling communication, sharing documents) are not unique to Triangle Black. They are best practices that must be executed well.

**Engineering Services:** This domain governs the advisory and consultancy services that Triangle Black provides to hotel clients. Engineering assessments, feasibility studies, compliance audits, and technical recommendations fall within this domain. These services generate revenue but the differentiation lies in the engineers' expertise, not in the software that supports the service delivery.

**Executive Intelligence:** This domain governs how Triangle Black's leadership makes data-driven decisions. Dashboards, KPIs, reports, and analytics are part of this domain. Good decision-making is important, but the data aggregation and visualization capabilities are supporting functions, not core differentiators. The value is in the decisions made, not in the dashboard that displays the data.

### 2.3 Generic Domains (Common Across All Businesses)

Generic domains are common business functions that are not specific to Triangle Black or the hospitality engineering industry. These domains are candidates for off-the-shelf solutions or standardized implementations.

**Administration:** User management, role management, permission management, and organization configuration are generic functions that every business application requires. They must be implemented correctly, but there is no competitive advantage in a custom implementation. Standard patterns and frameworks should be used.

**Identity and Access:** Authentication, authorization, session management, and access control are generic security functions. They must meet industry security standards but do not require domain-specific customization.

---

## 3. Bounded Contexts

A Bounded Context is a semantic boundary within which a specific model applies and a specific Ubiquitous Language is consistent. The same word in two different bounded contexts may mean entirely different things. This is intentional and correct. For Triangle Black, each bounded context maps to one or more business capabilities and contains a coherent set of aggregates, entities, value objects, domain services, and domain events.

### BC-01: Sales Context

**Business Purpose:** Convert leads into contracts. The Sales Context is where Triangle Black's commercial activity is managed from the moment a potential client is identified to the moment a contract is signed. This context owns the sales pipeline, qualification criteria, opportunity management, and account hierarchy. It is the digital expression of Triangle Black's sales process, which is specialized for selling engineering services to the hospitality industry.

**Business Capability Mapping:** Sales and Commercial (primary), Marketing and Lead Generation (supporting).

**Classification:** Core Domain.

**Ownership:** Triangle Black Sales Team.

**Primary Users:** CEO, Sales Manager.

**Key Entities:** Lead, Opportunity, Account, Property, Contact, Activity.

**Key Aggregates:** Opportunity (root), Account (root).

**Key Events:** LeadCreated, LeadQualified, OpportunityCreated, OpportunityQualified, QuotationRequested, ContractSigned.

**Key Domain Services:** LeadQualificationService (applies hospitality-specific qualification criteria), OpportunityScoringService (calculates win probability based on historical patterns), PipelineCalculationService (computes pipeline value and weighted forecast).

**Ubiquitous Language within this Context:**
- **Lead** -- A potential client who has expressed interest in Triangle Black's engineering services but has not yet been qualified against defined criteria.
- **Opportunity** -- A qualified lead with an identified engineering need, a realistic timeline, and an estimated value that is being actively pursued by the sales team.
- **Account** -- A hotel company or owning group that may own or manage multiple properties. The Account is the parent entity in the sales hierarchy.
- **Property** -- A specific hotel or resort within an Account. The Property is where engineering work is performed and revenue is generated.
- **Contact** -- A person associated with an Account or Property who plays a role in the purchasing decision (GM, Chief Engineer, Owner, Purchasing Manager).
- **Pipeline** -- The set of all active Opportunities organized by sales stage, used to forecast future revenue.

### BC-02: Quotation Context

**Business Purpose:** Create professional quotations that win contracts. The Quotation Context is where Triangle Black transforms a qualified opportunity into a formal, priced proposal that can be presented to the client. This context manages the quotation lifecycle from RFQ receipt through BOQ preparation, supplier pricing, margin verification, approval workflow, and client delivery. The quotation is the most commercially sensitive document in Triangle Black's workflow, and this context enforces the business rules that protect margins and ensure consistency.

**Business Capability Mapping:** Proposal and Quotation Management (primary), Procurement and Supply (supporting, for supplier RFQ).

**Classification:** Core Domain.

**Ownership:** Triangle Black Sales Manager and CEO (approval authority).

**Primary Users:** Sales Manager, Procurement Manager, CEO.

**Key Entities:** RFQ, SupplierQuotation, BOQ, BOQItem, Quotation, QuotationVersion, QuotationLineItem.

**Key Aggregates:** Quotation (root), RFQ (root).

**Key Events:** RFQReceived, SupplierQuotationReceived, BOQCreated, QuotationCreated, QuotationRevised, QuotationApproved, QuotationSent, QuotationAccepted, QuotationRejected, QuotationExpired.

**Key Domain Services:** MarginCalculationService (computes margin from cost to client price), ApprovalRoutingService (determines approval chain based on margin and value), QuotationDocumentGenerationService (produces branded PDF quotation).

**Ubiquitous Language within this Context:**
- **RFQ (Request for Quotation)** -- A formal request from a hotel client asking Triangle Black to provide a priced proposal for defined engineering work.
- **Supplier RFQ** -- A request sent by Triangle Black to one or more suppliers asking for pricing on materials or equipment needed for a client quotation.
- **BOQ (Bill of Quantities)** -- An itemized list of all materials, equipment, and labor required for a project, with quantities and unit prices.
- **Quotation** -- The formal, branded, priced proposal document sent to the client. A Quotation may have multiple versions as it is negotiated.
- **Margin** -- The difference between the client price and the total cost (supplier cost plus internal labor and overhead). Margin is the profit Triangle Black earns on a project.

### BC-03: Project Context

**Business Purpose:** Execute engineering projects on time, on budget, with quality. The Project Context is where Triangle Black delivers its core value to clients. This context manages the full project lifecycle from contract-to-project conversion through milestone delivery to client handover. Projects in the hospitality engineering context include hotel renovations, new property pre-opening engineering, HVAC system replacements, swimming pool construction, fire safety upgrades, and commercial kitchen installations. The Project Context enforces the business rules that ensure projects are delivered with documented evidence, tracked milestones, and proper handover documentation.

**Business Capability Mapping:** Project Execution (primary), Document Management (supporting).

**Classification:** Core Domain.

**Ownership:** Triangle Black Project Team.

**Primary Users:** Project Manager, Site Engineer, CEO, Hotel Client (through portal).

**Key Entities:** Project, Milestone, Task, ProjectFile, SnagItem, VariationOrder, Handover, ProgressEntry.

**Key Aggregates:** Project (root), VariationOrder (root).

**Key Events:** ProjectCreated, MilestoneCreated, MilestoneCompleted, TaskAssigned, TaskCompleted, ProgressUpdated, SnagItemIdentified, SnagItemResolved, VariationOrderCreated, VariationOrderApproved, ProjectHandedOver, ProjectCompleted.

**Key Domain Services:** ProjectStatusCalculationService (computes overall project status from milestone data), MilestoneVerificationService (validates milestone completion evidence), HandoverChecklistService (ensures all handover requirements are met before project closure).

**Ubiquitous Language within this Context:**
- **Project** -- A time-bounded, budgeted initiative with defined deliverables that Triangle Black executes for a hotel client. Linked to an approved quotation or contract.
- **Milestone** -- A key deliverable within a Project with a defined completion date and evidence requirements. Every project must have at least three milestones.
- **Task** -- An individual work item within a Project that contributes to milestone completion. Tasks are assigned to team members or contractors.
- **Snag Item** -- A defect or incomplete item identified during pre-handover inspection. All snag items must be resolved before project handover.
- **Handover** -- The formal transfer of a completed project from Triangle Black to the client, including all documentation, certificates, and as-built records.
- **Variation Order** -- A formal change to the project scope, timeline, or budget that is agreed upon by both Triangle Black and the client.

### BC-04: Procurement Context

**Business Purpose:** Source materials at the right price, quality, and time. The Procurement Context manages the lifecycle of purchasing materials and equipment for Triangle Black's projects. This includes purchase requisitions, supplier selection, RFQ issuance, purchase order creation, delivery tracking, and invoice matching. In the hospitality engineering market in Egypt, procurement is a complex operation because supplier reliability varies, pricing is often negotiated, and delivery timelines can be unpredictable. This context enforces the business rules that ensure procurement is auditable, cost-controlled, and properly approved.

**Business Capability Mapping:** Procurement and Supply (primary).

**Classification:** Core Domain.

**Ownership:** Triangle Black Procurement Team.

**Primary Users:** Procurement Manager, Project Manager, CEO (high-value approvals).

**Key Entities:** PurchaseRequisition, RequisitionLineItem, PurchaseOrder, POLineItem, DeliveryRecord, GoodsReceivedNote, InvoiceRecord, Supplier, SupplierContact, ComplianceDocument.

**Key Aggregates:** PurchaseOrder (root), Supplier (root), PurchaseRequisition (root).

**Key Events:** PurchaseRequisitionCreated, PurchaseRequisitionSubmitted, PurchaseRequisitionApproved, PurchaseRequisitionRejected, RFQIssued, SupplierQuotationReceived, PurchaseOrderIssued, DeliveryConfirmed, GoodsReceived, InvoiceSubmitted, InvoiceMatchCompleted, InvoiceVarianceDetected.

**Key Domain Services:** ApprovalChainResolutionService (determines approval workflow based on value and category), ThreeWayMatchService (reconciles PO, delivery, and invoice), SupplierSelectionService (recommends supplier based on price, quality, and delivery performance).

**Ubiquitous Language within this Context:**
- **Purchase Requisition** -- An internal request to purchase materials or equipment, submitted by a project manager or engineer, requiring approval before a Purchase Order can be created.
- **Purchase Order (PO)** -- The formal, approved order sent to a supplier specifying items, quantities, agreed prices, delivery requirements, and payment terms.
- **Three-Way Match** -- The reconciliation of Purchase Order quantities and prices against Delivery Confirmation and Supplier Invoice to ensure consistency before payment approval.
- **Goods Received Note (GRN)** -- The formal record confirming that goods have been received at the project site, including quantities received and any discrepancies noted.
- **Supplier** -- A company that provides materials, equipment, or services to Triangle Black. Suppliers are qualified, categorized, and continuously performance-rated.

### BC-05: Client Portal Context

**Business Purpose:** Give clients visibility and control over their engagement with Triangle Black. The Client Portal Context is a read-mostly projection of data from other bounded contexts, filtered and formatted for client consumption. This context does not own significant business logic. Its primary function is to provide a secure, role-controlled window into Triangle Black's operations on the client's behalf. The portal is the digital expression of Triangle Black's commitment to operational transparency, which is the foundation of the operational partnership model.

**Business Capability Mapping:** Client Success (primary).

**Classification:** Supporting Domain.

**Ownership:** Triangle Black Product Team (building), Hotel Client (consuming).

**Primary Users:** Hotel General Manager, Hotel Chief Engineer, Hotel Owner, Hotel Financial Controller.

**Key Entities:** ClientUser, PortalSession, ClientDocument, ClientMessage.

**Key Aggregates:** ClientUser (root).

**Key Events:** ClientUserInvited, ClientUserActivated, PortalSessionStarted, ClientDocumentAccessed, ClientMessageSent, QuotationReviewedByClient.

**Key Domain Services:** PortalAccessControlService (ensures clients see only their own data), DocumentProjectionService (aggregates documents from multiple contexts for client viewing).

**Ubiquitous Language within this Context:**
- **Client User** -- A person employed by or representing a hotel client who has been granted access to the Client Portal. Client users have roles that determine their access level (GM sees everything, Financial Controller sees invoices only).
- **Portal Session** -- An authenticated access period during which a client user interacts with the portal.
- **Client Document** -- A document from any bounded context (quotation, report, certificate, invoice) that has been made available to the client through the portal.

### BC-06: Intelligence Context

**Business Purpose:** Enable data-driven executive decisions. The Intelligence Context is a read-only context that subscribes to domain events from all other bounded contexts, aggregates the data into metrics and scores, and presents the results through the Executive Dashboard. This context does not modify any data in other contexts. It is a consumer and aggregator only. The Intelligence Context transforms raw operational data into actionable business intelligence: pipeline forecasts, project risk indicators, client health scores, supplier performance summaries, and operational KPIs.

**Business Capability Mapping:** Executive Intelligence (primary).

**Classification:** Supporting Domain.

**Ownership:** Triangle Black CEO and Leadership Team.

**Primary Users:** CEO, Sales Manager (pipeline data), Project Manager (project data).

**Key Entities:** Dashboard, KPI, Report, Metric, OperationalSnapshot, KPIRecord, InsightRecord, AnomalyRecord.

**Key Aggregates:** OperationalSnapshot (root), Report (root).

**Key Events:** OperationalSnapshotCreated, AnomalyDetected, ExecutiveReportGenerated, KPIThresholdBreached.

**Key Domain Services:** OperationalHealthScoreService (computes composite operational health from multiple dimensions), KPIAggregationService (collects and normalizes KPI data from multiple contexts), ReportGenerationService (produces periodic executive reports).

**Ubiquitous Language within this Context:**
- **Operational Health Score** -- A computed composite metric (0-100) representing the overall operational fitness of a property or the business, aggregated from multiple KPI dimensions.
- **KPI** -- A defined Key Performance Indicator with a name, target value, actual value, trend direction, and comparison to previous period.
- **Insight** -- An observation about operational patterns or anomalies, derived from data analysis.
- **Anomaly** -- A measurable deviation from expected operational behavior that may require attention or investigation.
- **Executive Report** -- A formal, branded document containing KPIs, narrative summaries, and insights for a defined reporting period.

### BC-07: Administration Context

**Business Purpose:** Govern platform access and configuration. The Administration Context manages users, roles, permissions, organization settings, and the audit trail. It is a generic domain implemented with standard patterns. Every user who interacts with the Triangle Black Digital Ecosystem must be authenticated by this context. Every action taken in the platform must be authorized by this context. Every significant action must be recorded in the audit trail maintained by this context.

**Business Capability Mapping:** Administration and Governance (primary), Identity and Access (primary).

**Classification:** Generic Domain.

**Ownership:** Triangle Black Platform Administrator.

**Primary Users:** Platform Administrator, CEO (user management).

**Key Entities:** User, Role, Permission, Organization, AuditLogEntry.

**Key Aggregates:** User (root), Role (root).

**Key Events:** UserInvited, UserActivated, UserDeactivated, RoleCreated, PermissionChanged, OrganizationSettingsUpdated, AuditEventRecorded.

**Key Domain Services:** AuthenticationService (verifies user credentials and manages sessions), AuthorizationService (checks user permissions against requested action), AuditLogService (records all significant platform events).

**Ubiquitous Language within this Context:**
- **User** -- A person who has been granted access to the Triangle Black Digital Ecosystem. Users have one or more roles that determine their permissions.
- **Role** -- A named collection of permissions that defines what a user can see and do in the platform. V1 ships with predefined roles: CEO, Sales Manager, Project Manager, Site Engineer, Procurement Manager, Client.
- **Permission** -- A granular access rule that controls access to a module, entity, or action. Permissions are assigned to roles, not directly to users.
- **Audit Log** -- An immutable, append-only chronological record of all significant actions taken in the platform, including the actor, the action, the timestamp, and the affected data.

---

## 4. Context Map

The Context Map defines how bounded contexts relate to each other. Each relationship has a named type from the DDD vocabulary that determines the integration strategy, team topology, and API contract. The context map is the architectural blueprint for inter-context communication.

### 4.1 Relationship Types Used

| Type | Abbreviation | Meaning |
|---|---|---|
| Partnership | P | Both contexts evolve together with shared objectives and coordinated changes |
| Conformist | CF | Downstream context adopts the upstream context's model without modification |
| Anti-Corruption Layer | ACL | Downstream context protects itself from the upstream context's model through translation |
| Open Host Service | OHS | Upstream context publishes a formal, stable API for all downstream consumers |
| Published Language | PL | Upstream context publishes a formal schema (e.g., JSON Schema, Protocol Buffers) |
| Customer-Supplier | CS | Downstream has requirements that upstream must meet; negotiated relationship |
| Shared Kernel | SK | Both contexts share a small, well-defined piece of model |

### 4.2 Context Relationship Matrix

| Relationship | Type | Integration Mechanism | Business Rationale |
|---|---|---|---|
| Sales Context to Quotation Context | Partnership (P) | Direct API calls + shared events | Sales triggers quotation creation; quotation outcomes affect pipeline. Both contexts serve the same revenue objective and must evolve in coordination. |
| Quotation Context to Project Context | Conformist (CF) | Quotation data projected into Project | An approved quotation becomes a project. The Project Context conforms to the Quotation Context's data model for scope and pricing. |
| Project Context to Procurement Context | Customer-Supplier (CS) | Domain events (material requests) | Projects need materials. The Project Context is the customer that defines requirements; the Procurement Context is the supplier that fulfills them. |
| Procurement Context to Supplier (within Procurement) | Shared Kernel (SK) | Supplier entity shared between PO and Supplier management | The Supplier aggregate is shared within the Procurement Context between purchase ordering and supplier performance management. |
| All Core Contexts to Intelligence Context | Publisher-Subscriber (Pub/Sub) | Domain events via event bus | The Intelligence Context subscribes to all domain events from core contexts. It is a pure consumer that never modifies source data. |
| Sales Context to Client Portal Context | Anti-Corruption Layer (ACL) | Client data translated for portal display | Client data from the Sales Context (Account, Property, Contact) must be translated and filtered before being displayed in the Client Portal. The portal must not be coupled to the internal sales data model. |
| Quotation Context to Client Portal Context | Anti-Corruption Layer (ACL) | Quotation data projected for client review | The Quotation Context's internal model (with margin data, cost breakdowns, approval history) must be filtered to show only client-appropriate information in the portal. |
| Project Context to Client Portal Context | Anti-Corruption Layer (ACL) | Project data projected for client visibility | Internal project data (team assignments, margin information, internal notes) must be filtered before being displayed to the client through the portal. |
| All Contexts to Administration Context | Conformist (CF) | Authentication and authorization API | All contexts conform to the Administration Context's user and role model for authentication and authorization. |
| All Contexts to Audit Log | Publisher-Subscriber | Audit events via event bus | All significant domain events are published to the audit trail. The audit trail is an immutable, append-only log maintained by the Administration Context. |

### 4.3 Integration Architecture Implications

The context map has several important implications for the integration architecture. First, the event bus is the primary integration mechanism between core contexts and the Intelligence Context. This means the event bus must be reliable, ordered (per aggregate), and idempotent. Second, the Anti-Corruption Layers between internal contexts and the Client Portal Context mean that portal data is always a projection, never a direct read from operational data stores. This protects client data from internal model changes and protects internal data from unauthorized client access. Third, the Partnership relationship between Sales and Quotation means that changes to one context may require coordinated changes to the other. The sales team and the procurement team must communicate about changes that affect the quotation workflow. Fourth, the Administration Context's Conformist relationship with all other contexts means that changes to the user or role model have system-wide impact and must be made carefully.

---

## 5. Aggregate Catalog

Aggregates are the consistency boundaries of the domain model. Each aggregate has a single root entity that is the only entry point for external access. All modifications to the aggregate go through the root. The root enforces invariants, which are business rules that must always be true. The following catalog defines every aggregate in V1, its context, its structure, its invariants, and its business justification.

### 5.1 Aggregate: Opportunity (Sales Context)

**Business Justification:** The Opportunity aggregate is the heart of the sales process. It represents a qualified business opportunity that Triangle Black is actively pursuing. The Opportunity aggregate enforces the business rules that ensure pipeline integrity: opportunities must have a defined value, must be associated with an Account and Property, and must progress through defined stages with clear entry and exit criteria.

**Root Entity:** Opportunity
**Internal Entities:** OpportunityNote, OpportunityActivity
**Value Objects:** OpportunityId, OpportunityStage (Discovery, Qualification, Proposal, Negotiation, ClosedWon, ClosedLost), Probability (percentage per stage), EstimatedValue, ExpectedCloseDate, LossReason

**Invariants:**
- INV-OP-01: An Opportunity must be associated with exactly one Account and one Property. It cannot exist in isolation.
- INV-OP-02: The EstimatedValue must be greater than zero. An opportunity with no value is a lead, not an opportunity.
- INV-OP-03: The OpportunityStage transition must follow the defined sequence. A Proposal-stage opportunity cannot jump back to Discovery without a documented reason.
- INV-OP-04: A ClosedWon or ClosedLost opportunity cannot be re-opened. A new opportunity must be created.
- INV-OP-05: The Probability percentage must correspond to the OpportunityStage. This mapping is configured per organization.

### 5.2 Aggregate: Account (Sales Context)

**Business Justification:** The Account aggregate represents a hotel company or owning group that may own or manage multiple properties. The account hierarchy is essential for Triangle Black's sales strategy because many hotel groups operate multiple properties. The Account aggregate enforces the business rule that accounts are the parent entity in the sales hierarchy and that properties cannot exist without an account.

**Root Entity:** Account
**Internal Entities:** Property (as a child entity within the Account aggregate), AccountContact
**Value Objects:** AccountId, AccountType (HotelGroup, IndependentHotel, ManagementCompany), Industry (Hospitality), AccountStatus (Active, Inactive, Prospect)

**Invariants:**
- INV-AC-01: An Account must have at least one Contact. An account without contacts cannot be pursued.
- INV-AC-02: An Account of type HotelGroup must have at least one Property. A group with no properties is a prospect, not an account.
- INV-AC-03: Account status changes to Inactive require all associated Opportunities to be in a closed state.

### 5.3 Aggregate: Quotation (Quotation Context)

**Business Justification:** The Quotation aggregate is the most commercially sensitive aggregate in the system. It represents Triangle Black's formal proposal to a client, including the itemized BOQ, pricing, margin calculation, and approval status. The Quotation aggregate enforces the business rules that protect Triangle Black's margins and ensure that no quotation is sent to a client without proper approval.

**Root Entity:** Quotation
**Internal Entities:** QuotationVersion, BOQ, BOQItem, ApprovalRecord
**Value Objects:** QuotationId, QuotationStatus (Draft, UnderReview, Approved, Sent, Accepted, Rejected, Expired), MarginPercentage, TotalValue, ValidUntilDate, VersionNumber

**Invariants:**
- INV-QT-01: A Quotation must reference a valid Opportunity in the Sales Context. Quotations created without an opportunity are not tracked in the pipeline.
- INV-QT-02: A Quotation cannot be sent (status: Sent) without passing the approval workflow. The approval workflow verifies that margin meets minimum thresholds.
- INV-QT-03: A Sent quotation cannot be modified. A new version must be created. This preserves the audit trail of what the client actually received.
- INV-QT-04: The MarginPercentage is computed from the total cost and the total client price. It cannot be manually set. This prevents manipulation of margin data.
- INV-QT-05: A Quotation expires on the ValidUntilDate. After expiry, it cannot be accepted by the client. A new version must be created.
- INV-QT-06: The total of all BOQItem amounts must equal the Quotation's TotalValue. Discrepancies indicate a calculation error and must block quotation approval.

### 5.4 Aggregate: RFQ (Quotation Context)

**Business Justification:** The RFQ (Request for Quotation) aggregate represents a client's request for a priced proposal. It is the trigger that starts the quotation process. The RFQ aggregate captures the client's requirements, timeline, and any supporting documents. It also links to Supplier RFQs, which are requests sent to Triangle Black's suppliers for pricing on the materials needed to fulfill the client RFQ.

**Root Entity:** RFQ
**Internal Entities:** RFQAttachment, SupplierRFQ, SupplierQuotation
**Value Objects:** RFQId, RFQStatus (Received, Acknowledged, Quoting, Quoted, Closed), ResponseDeadline, ClientReference

**Invariants:**
- INV-RFQ-01: An RFQ must reference a valid Account and Property.
- INV-RFQ-02: An RFQ must have at least one attachment or a written scope description. An empty RFQ cannot be quoted.
- INV-RFQ-03: Supplier RFQs can only be created from a received RFQ. Supplier RFQs cannot exist independently.

### 5.5 Aggregate: Project (Project Context)

**Business Justification:** The Project aggregate is the execution engine of Triangle Black's business. It represents a contracted engineering engagement that is being delivered. The Project aggregate enforces the business rules that ensure delivery quality: projects must have milestones, milestones must have evidence for completion, and projects cannot be closed while snag items remain open.

**Root Entity:** Project
**Internal Entities:** Milestone, Task, ProjectFile, SnagItem, ProgressEntry, ProjectTeamMember
**Value Objects:** ProjectId, ProjectType (Renovation, CapEx, PreOpening, Infrastructure, FFE, Compliance, Consultancy), ProjectStatus (Planning, Active, OnHold, Completed, Cancelled), ProjectProgress (percentage), StartDate, TargetCompletionDate

**Invariants:**
- INV-PJ-01: A Project must be created from an approved Quotation. Projects cannot be created without a commercial basis.
- INV-PJ-02: A Project must have at least three Milestones before it can be set to Active status. Projects without milestones have no delivery structure.
- INV-PJ-03: A Milestone cannot be marked Complete without at least one Task that has been completed with evidence (photo or document attachment).
- INV-PJ-04: A Project cannot be marked Completed if any Milestone is not Complete.
- INV-PJ-05: A Project cannot be handed over (Handover status) if any SnagItem has status Open or InProgress.
- INV-PJ-06: Project status transitions follow a defined state machine. A Cancelled project cannot be reactivated. A new project must be created.

### 5.6 Aggregate: PurchaseOrder (Procurement Context)

**Business Justification:** The PurchaseOrder aggregate governs the commitment to buy materials or equipment from a supplier. It is a legally significant document that creates a financial obligation. The PurchaseOrder aggregate enforces the business rules that ensure procurement discipline: POs can only be created from approved requisitions, POs can only reference qualified suppliers, and PO pricing is immutable once issued.

**Root Entity:** PurchaseOrder
**Internal Entities:** POLineItem, DeliveryRecord, InvoiceRecord, POAmendment
**Value Objects:** PurchaseOrderId, PONumber (human-readable, formatted), POStatus (Draft, Issued, Acknowledged, PartialDelivery, FullDelivery, Invoiced, Matched, Closed, Disputed), PaymentTerms (Net30, Net60, Immediate, Custom), TotalValue

**Invariants:**
- INV-PO-01: A PurchaseOrder can only be created from an approved PurchaseRequisition. POs without approved requisitions violate procurement policy.
- INV-PO-02: A PurchaseOrder can only reference a Supplier whose QualificationStatus is Active. POs to unqualified suppliers are blocked.
- INV-PO-03: A PurchaseOrder cannot be issued to a Supplier with any expired ComplianceDocument. This is a risk mitigation rule.
- INV-PO-04: Once Issued, a PurchaseOrder's price terms are immutable. Amendments require a formal POAmendment with approval.
- INV-PO-05: A PurchaseOrder can only reach Matched status after the Three-Way Match service confirms that PO quantities and prices match the delivery confirmation and supplier invoice within defined tolerance.

### 5.7 Aggregate: PurchaseRequisition (Procurement Context)

**Business Justification:** The PurchaseRequisition aggregate represents an internal request to purchase materials or equipment. It is the first step in the procurement workflow and creates the approval trail that ensures purchasing discipline. The PurchaseRequisition aggregate enforces the business rules that prevent unauthorized or unplanned purchases.

**Root Entity:** PurchaseRequisition
**Internal Entities:** RequisitionLineItem, ApprovalRecord, RequisitionNote
**Value Objects:** RequisitionId, RequisitionStatus (Draft, Submitted, UnderReview, Approved, Rejected, Cancelled, PurchaseOrderIssued), TotalValue, RequiredByDate, BudgetCodeReference

**Invariants:**
- INV-PR-01: A PurchaseRequisition must have at least one LineItem before it can be submitted for approval. Empty requisitions are not processed.
- INV-PR-02: A BudgetCode is mandatory for requisition submission. Purchases without budget allocation are blocked.
- INV-PR-03: An Approved requisition cannot be modified. A new version must be created. This protects the approval trail.
- INV-PR-04: The total value of all line items (not individual items) determines the approval tier. This prevents circumventing high-value approval by splitting into small line items.

### 5.8 Aggregate: Supplier (Procurement Context)

**Business Justification:** The Supplier aggregate represents a company that provides materials, equipment, or services to Triangle Black. Suppliers are a critical business asset in the hospitality engineering market, where supplier reliability directly impacts project delivery. The Supplier aggregate enforces the business rules that ensure supplier quality: suppliers must be qualified before they can receive POs, their compliance documents must be current, and their performance is continuously tracked.

**Root Entity:** Supplier
**Internal Entities:** ComplianceDocument, PerformanceRating, SupplierContact, SupplierCategory
**Value Objects:** SupplierId, QualificationStatus (Pending, UnderReview, Approved, Active, Suspended, Deactivated), SupplierTier (Preferred, Approved, Conditional, Probationary), SupplierHealthScore (0-100, system-calculated)

**Invariants:**
- INV-SU-01: A Supplier cannot become Active without all mandatory qualification fields completed, at least one valid ComplianceDocument uploaded, and at least one SupplierCategory assigned.
- INV-SU-02: A Suspended Supplier cannot receive new PurchaseOrders. All existing POs must be resolved before suspension.
- INV-SU-03: The SupplierHealthScore is system-calculated only. No manual override is permitted without a full audit log entry documenting the reason and the authorizer.
- INV-SU-04: A ComplianceDocument expiry date cannot be set to a date in the past.
- INV-SU-05: A PerformanceRating cannot be modified after 7 days of submission. This prevents retroactive manipulation of supplier evaluations.

### 5.9 Aggregate: OperationalSnapshot (Intelligence Context)

**Business Justification:** The OperationalSnapshot aggregate is a point-in-time capture of all key performance indicators for a property or for the business as a whole. It is immutable once created and serves as the historical record for trend analysis, report generation, and executive decision-making. The OperationalSnapshot aggregate enforces the rule that snapshots are historical records that can never be modified, ensuring data integrity for reporting.

**Root Entity:** OperationalSnapshot
**Internal Entities:** KPIRecord, InsightRecord, AnomalyRecord
**Value Objects:** SnapshotId, SnapshotPeriod (start date, end date, period type), OperationalHealthScore (0-100 with dimensional breakdown), PropertyReference

**Invariants:**
- INV-OS-01: A Snapshot is immutable once created. No modification, no deletion. It is a historical record.
- INV-OS-02: A Snapshot must reference a valid PropertyReference and a defined SnapshotPeriod. Snapshots without context are meaningless.
- INV-OS-03: The OperationalHealthScore must be computed from a minimum of 3 KPI dimensions to be valid. A score based on insufficient data is unreliable and must be flagged.

### 5.10 Aggregate: ClientUser (Client Portal Context)

**Business Justification:** The ClientUser aggregate represents a person employed by or representing a hotel client who has been granted access to the Client Portal. The ClientUser aggregate enforces the business rules that ensure clients see only their own data and can perform only actions appropriate to their role.

**Root Entity:** ClientUser
**Internal Entities:** PortalSession, ClientNotificationPreference
**Value Objects:** ClientUserId, ClientRole (GM, ChiefEngineer, FinancialController, Owner), PortalAccessStatus (Invited, Active, Deactivated), LastLoginAt

**Invariants:**
- INV-CU-01: A ClientUser must be associated with exactly one Property. Cross-property access for client users is not permitted in V1.
- INV-CU-02: A ClientUser's role determines their access level. The role assignment cannot be bypassed or escalated without platform administrator action.
- INV-CU-03: A Deactivated ClientUser cannot start a PortalSession. All existing sessions are terminated upon deactivation.

### 5.11 Aggregate: User (Administration Context)

**Business Justification:** The User aggregate represents any person who has access to the Triangle Black Digital Ecosystem, including internal Triangle Black team members and client portal users. The User aggregate enforces the business rules that ensure platform security: users must be authenticated, authorized, and audited.

**Root Entity:** User
**Internal Entities:** (none in V1 -- User is a simple aggregate in V1 with role references)
**Value Objects:** UserId, UserStatus (Invited, Active, Deactivated), Email, RoleAssignment

**Invariants:**
- INV-US-01: A User must have exactly one RoleAssignment in V1. Multi-role support is a V2 feature.
- INV-US-02: A User's email must be unique across the platform. Duplicate emails are rejected at creation.
- INV-US-03: A Deactivated User cannot authenticate. All existing sessions are terminated.

### 5.12 Aggregate: Role (Administration Context)

**Business Justification:** The Role aggregate represents a named collection of permissions that defines what a user can see and do in the platform. Roles are the primary mechanism for access control. The Role aggregate enforces the business rules that ensure no role has more permissions than intended and that permission changes are traceable.

**Root Entity:** Role
**Internal Entities:** (none in V1)
**Value Objects:** RoleId, RoleName, RoleType (Internal, Client), PermissionSet

**Invariants:**
- INV-RL-01: A Role's name must be unique across the platform. Duplicate role names create authorization confusion.
- INV-RL-02: A predefined role (CEO, Sales Manager, Project Manager, Site Engineer, Procurement Manager, Client) cannot be deleted in V1. Only custom roles (V2) can be deleted.
- INV-RL-03: Removing a Permission from a Role takes effect immediately for all Users assigned to that Role.

---

## 6. Entity Catalog

Entities have identity. Two entities with the same attributes are still different if their IDs differ. Entities are mutable (their state changes over time) in contrast to Value Objects, which are immutable. The following catalog lists every entity in V1 organized by bounded context.

### 6.1 Sales Context -- Entities

| Entity | Identity | Key Attributes | Mutable? |
|---|---|---|---|
| Lead | LeadId | source, company, contact, status, qualificationScore | Yes -- follows qualification workflow |
| Opportunity | OpportunityId | stage, value, probability, closeDate, assignee | Yes -- follows stage transitions |
| Account | AccountId | name, type, industry, status | Yes -- status and details change |
| Property | PropertyId | name, location, type, starRating, roomCount | Yes -- property details change |
| Contact | ContactId | name, role, email, phone, account | Yes -- contact details change |
| Activity | ActivityId | type (call, meeting, email), date, notes, outcome | No -- immutable after creation |

### 6.2 Quotation Context -- Entities

| Entity | Identity | Key Attributes | Mutable? |
|---|---|---|---|
| Quotation | QuotationId | status, version, totalValue, margin, validUntil | Yes -- follows approval workflow |
| QuotationVersion | QuotationId + versionNumber | status, totalValue, margin, createdAt | No -- immutable once created |
| BOQ | BOQId | quotation reference | Yes -- items can be added until approved |
| BOQItem | BOQItemSequence | description, quantity, unit, unitPrice, totalPrice | Yes -- until quotation is approved |
| RFQ | RFQId | status, responseDeadline, scope | Yes -- until closed |
| SupplierRFQ | SupplierRFQId | supplier reference, status, quotedValue | Yes -- until quotation is finalized |

### 6.3 Project Context -- Entities

| Entity | Identity | Key Attributes | Mutable? |
|---|---|---|---|
| Project | ProjectId | type, status, startDate, targetDate, progress | Yes -- follows state machine |
| Milestone | MilestoneId | name, dueDate, status, deliverables | Yes -- status changes with progress |
| Task | TaskId | title, assignee, status, priority, dueDate | Yes -- follows task lifecycle |
| ProjectFile | FileId | name, type, version, uploadedBy, uploadedAt | No -- immutable (new versions create new entries) |
| SnagItem | SnagItemId | description, severity, status, assignee | Yes -- until resolved |
| ProgressEntry | EntryId | date, author, summary, photos | No -- immutable after creation |
| VariationOrder | VOId | description, impactType, status, approvedBy | Yes -- follows approval workflow |

### 6.4 Procurement Context -- Entities

| Entity | Identity | Key Attributes | Mutable? |
|---|---|---|---|
| PurchaseRequisition | RequisitionId | status, totalValue, budgetCode, requiredBy | Yes -- follows approval workflow |
| RequisitionLineItem | LineSequence | description, qty, unit, estPrice | Yes -- until requisition submitted |
| PurchaseOrder | PurchaseOrderId | status, supplier, totalValue, paymentTerms | Yes -- follows PO lifecycle |
| POLineItem | POLineSequence | description, qty, unit, agreedPrice | Yes -- until PO issued |
| DeliveryRecord | DeliveryId | date, receivedBy, quantities, hasDiscrepancy | No -- immutable after confirmation |
| InvoiceRecord | InvoiceId | invoiceNo, date, amounts, status | No -- immutable after matching |
| Supplier | SupplierId | name, status, tier, healthScore | Yes -- status and score change |
| ComplianceDocument | DocumentId | type, issuer, issued, expiry, fileRef | Yes -- expiry tracked, file replaceable |
| PerformanceRating | RatingId | poReference, deliveryScore, qualityScore | No -- immutable after 7-day window |

### 6.5 Intelligence Context -- Entities

| Entity | Identity | Key Attributes | Mutable? |
|---|---|---|---|
| OperationalSnapshot | SnapshotId | period, propertyRef, healthScore | No -- immutable historical record |
| KPIRecord | KPISequence | name, actual, target, benchmark, trend | No -- part of immutable snapshot |
| InsightRecord | InsightSequence | type, description, confidence, source | No -- part of immutable snapshot |

### 6.6 Administration Context -- Entities

| Entity | Identity | Key Attributes | Mutable? |
|---|---|---|---|
| User | UserId | email, status, roleAssignment, lastLogin | Yes -- status and role change |
| Role | RoleId | name, type, permissionSet | Yes -- permissions configurable |
| AuditLogEntry | LogSequence | timestamp, actor, action, entity, details | No -- immutable append-only |
| Organization | OrganizationId | name, logo, branding, config | Yes -- settings change |

---

## 7. Value Object Catalog

Value Objects are immutable objects that are defined by their attributes rather than their identity. Two Value Objects with the same attributes are considered equal. Value Objects encapsulate domain concepts that have no independent identity. The following catalog lists every Value Object in V1.

### 7.1 Sales Context -- Value Objects

| Value Object | Attributes | Domain Meaning |
|---|---|---|
| LeadSource | name (Website, Referral, Direct, Exhibition) | The channel through which the lead was generated |
| LeadStatus | value (New, Contacted, Qualified, Disqualified, Converted) | The current state of the lead in the qualification process |
| OpportunityStage | name, sequence, defaultProbability | The stage in the sales pipeline with associated win probability |
| EstimatedValue | amount, currency | The expected value of the opportunity if won |
| AccountType | value (HotelGroup, IndependentHotel, ManagementCompany) | The type of hotel company |
| PropertyType | value (Resort, CityHotel, Boutique, ExtendedStay) | The category of hotel property |
| StarRating | value (1-5) | The hotel's official star classification |

### 7.2 Quotation Context -- Value Objects

| Value Object | Attributes | Domain Meaning |
|---|---|---|
| QuotationStatus | value (Draft, UnderReview, Approved, Sent, Accepted, Rejected, Expired) | The current state of the quotation in its lifecycle |
| MarginPercentage | value (percentage), minimumThreshold | The profit margin computed from cost and price |
| QuotationVersionNumber | major, minor | The version identifier for quotation revisions |
| ValidUntilDate | date | The date after which the quotation expires |
| BOQItemPrice | unitPrice, quantity, totalPrice, currency | The pricing for a single BOQ line item |
| ApprovalDecision | approver, decision (Approved, Rejected), timestamp, note | The record of an approval action on a quotation |

### 7.3 Project Context -- Value Objects

| Value Object | Attributes | Domain Meaning |
|---|---|---|
| ProjectType | value (Renovation, CapEx, PreOpening, Infrastructure, FFE, Compliance, Consultancy) | The category of engineering project |
| ProjectStatus | value (Planning, Active, OnHold, Completed, Cancelled) | The current state of the project |
| ProjectProgress | percentage, calculatedAt, basedOnMilestones | The calculated progress percentage |
| MilestoneStatus | value (NotStarted, InProgress, Completed, Overdue) | The state of a milestone |
| TaskPriority | value (Critical, High, Medium, Low) | The urgency of a task |
| TaskStatus | value (NotStarted, InProgress, Completed, Blocked) | The state of a task |
| SnagSeverity | value (Critical, Major, Minor) | The severity of a snag item |
| VOStatus | value (Proposed, Approved, Rejected, Implemented) | The state of a variation order |

### 7.4 Procurement Context -- Value Objects

| Value Object | Attributes | Domain Meaning |
|---|---|---|
| RequisitionStatus | value (Draft, Submitted, UnderReview, Approved, Rejected, Cancelled, POIssued) | The state of a purchase requisition |
| POStatus | value (Draft, Issued, Acknowledged, PartialDelivery, FullDelivery, Invoiced, Matched, Closed, Disputed) | The state of a purchase order |
| PaymentTerms | value (Net30, Net60, Immediate, Custom), customDescription | The agreed payment terms |
| QualificationStatus | value (Pending, UnderReview, Approved, Active, Suspended, Deactivated) | The supplier's qualification state |
| SupplierTier | value (Preferred, Approved, Conditional, Probationary) | The supplier's performance tier |
| SupplierHealthScore | score (0-100), onTimeRate, deliveryAccuracy, qualityScore | The computed composite performance metric |
| ThreeWayMatchResult | value (Matched, PriceVariance, QuantityVariance, PendingReview) | The outcome of the three-way reconciliation |
| PriceVarianceTolerance | percentage (default 2%) | The acceptable price deviation between PO and invoice |

### 7.5 Intelligence Context -- Value Objects

| Value Object | Attributes | Domain Meaning |
|---|---|---|
| SnapshotPeriod | startDate, endDate, periodType (Daily, Weekly, Monthly, Quarterly) | The time range for a snapshot |
| OperationalHealthScore | score (0-100), dimensionalBreakdown (object) | The composite operational fitness metric |
| KPITrend | direction (Improving, Stable, Declining), previousValue, currentValue | The directional movement of a KPI |
| AnomalySeverity | value (Info, Warning, Critical) | The urgency of an anomaly detection |

### 7.6 Administration Context -- Value Objects

| Value Object | Attributes | Domain Meaning |
|---|---|---|
| UserStatus | value (Invited, Active, Deactivated) | The user's access state |
| RoleType | value (Internal, Client) | Whether the role is for Triangle Black staff or hotel clients |
| PermissionSet | list of permission identifiers | The complete set of permissions granted by a role |
| AuditAction | value (Created, Updated, Deleted, Approved, Rejected, Login, Logout) | The type of action recorded in the audit log |

---

## 8. Domain Service Catalog

Domain Services encapsulate business logic that does not naturally belong to a single entity or value object. Domain Services are stateless operations that coordinate between aggregates, perform complex calculations, or enforce cross-aggregate business rules. The following catalog lists every Domain Service in V1 with its business justification.

### 8.1 Sales Context -- Domain Services

**LeadQualificationService**
- **Responsibility:** Evaluate a lead against defined qualification criteria to determine whether it should be converted to an opportunity.
- **Inputs:** Lead entity with all captured data.
- **Outputs:** Qualification score (0-100) and qualification decision (Qualified, Not Qualified, Needs More Info).
- **Business Justification:** Ensures the sales team focuses only on genuine opportunities. Prevents time waste on leads that will never convert. In the hospitality context, qualification criteria include: does the prospect operate a hospitality property, do they have a current engineering need, do they have budget authority or influence, and is their timeline realistic?
- **Decision Rules:** Each criterion is weighted. A lead scoring below 40 is automatically disqualified. A lead scoring 40-69 requires manual review. A lead scoring 70 or above is automatically qualified.

**PipelineCalculationService**
- **Responsibility:** Calculate the total pipeline value, weighted pipeline value (probability-adjusted), and pipeline composition by stage.
- **Inputs:** Collection of active Opportunity entities.
- **Outputs:** PipelineSummary value object with totalValue, weightedValue, countByStage, averageDealSize.
- **Business Justification:** Provides the CEO and sales team with the revenue forecast needed for business decisions. The weighted pipeline value is the primary input for revenue forecasting.
- **Decision Rules:** Weighted value = sum of (Opportunity.EstimatedValue x Opportunity.Probability) for all active opportunities.

### 8.2 Quotation Context -- Domain Services

**MarginCalculationService**
- **Responsibility:** Compute the margin for a quotation by comparing total cost (supplier cost plus internal labor and overhead allocation) against the total client price.
- **Inputs:** Quotation entity with BOQ items (each linked to supplier cost data) and overhead configuration.
- **Outputs:** MarginPercentage value object and MarginBreach flag if below minimum threshold.
- **Business Justification:** Protects Triangle Black from underpricing. The margin calculation is the key business rule in the quotation approval workflow. Without it, quotations could be sent at loss-making prices.
- **Decision Rules:** Margin = ((ClientPrice - TotalCost) / ClientPrice) x 100. Minimum margin threshold is configurable by service type and project size.

**ApprovalRoutingService**
- **Responsibility:** Determine the correct approval chain for a quotation based on its margin, total value, and service type.
- **Inputs:** Quotation entity with computed margin and total value.
- **Outputs:** Ordered list of ApprovalSteps with approver role and deadline.
- **Business Justification:** Ensures that high-value or low-margin quotations receive appropriate executive oversight. Prevents both underpricing (by requiring CEO approval for low margins) and unauthorized commitments (by requiring CEO approval for high values).
- **Decision Rules:** If margin is below minimum threshold, route to CEO for approval. If total value exceeds configured threshold (e.g., 1,000,000 EGP), route to CEO regardless of margin. Otherwise, Sales Manager approval is sufficient.

**QuotationDocumentGenerationService**
- **Responsibility:** Generate a professional, branded PDF quotation document from the Quotation aggregate's data.
- **Inputs:** Quotation entity with all BOQ items, terms, and branding configuration.
- **Outputs:** PDF document stored in the document management system.
- **Business Justification:** The quotation document is the primary sales artifact that the client evaluates. Its quality directly impacts Triangle Black's professionalism and win rate. The document must be consistent, branded, and accurate every time.

### 8.3 Project Context -- Domain Services

**ProjectStatusCalculationService**
- **Responsibility:** Compute the overall project status and progress percentage from milestone data.
- **Inputs:** Project entity with all Milestone entities and their statuses.
- **Outputs:** ProjectProgress value object with overall percentage, status, and at-risk milestones.
- **Business Justification:** Provides a single, accurate view of project health for the project manager, the CEO, and the client. Manual progress reporting is unreliable; computed progress is consistent.
- **Decision Rules:** Overall progress = (completed milestones / total milestones) x 100. A project is "At Risk" if any milestone is overdue by more than 7 days.

**HandoverChecklistService**
- **Responsibility:** Verify that all requirements for project handover are met before the project can be closed.
- **Inputs:** Project entity with snag items, milestone status, document archive, and handover requirements.
- **Outputs:** HandoverReadiness value object with a checklist of met and unmet requirements.
- **Business Justification:** In hospitality engineering, project handover is a formal process that transfers responsibility from Triangle Black to the hotel. Incomplete handovers create liability and damage client trust. This service enforces completeness.

### 8.4 Procurement Context -- Domain Services

**ApprovalChainResolutionService**
- **Responsibility:** Determine the correct approval chain for a purchase requisition based on total value, category, and property configuration.
- **Inputs:** PurchaseRequisition entity with line items and property reference.
- **Outputs:** Ordered list of ApprovalSteps with approver roles and deadlines.
- **Business Justification:** Ensures that procurement spending is properly authorized at the appropriate level. Different properties may have different approval thresholds. Engineering spends may have different thresholds than general procurement.
- **Decision Rules:** Total requisition value (sum of all line items, not individual items) determines the approval tier. Each property has its own approval threshold configuration.

**ThreeWayMatchService**
- **Responsibility:** Perform the three-way reconciliation when an invoice is submitted against a PurchaseOrder.
- **Inputs:** PurchaseOrderId and InvoiceRecord.
- **Outputs:** ThreeWayMatchResult value object with match status and variance details.
- **Business Justification:** Three-way matching is a fundamental procurement control that prevents overpayment, quantity fraud, and pricing disputes. It is a standard best practice that protects Triangle Black's project margins.
- **Decision Rules:** Compare PO quantities vs. delivery confirmation vs. invoice quantities. Compare PO agreed price vs. invoice price per line item. Any quantity discrepancy, regardless of size, is a blocking flag. Price variance within configurable tolerance (default 2%) is auto-matched. Price variance beyond tolerance is flagged for review.

**SupplierHealthScoreCalculationService**
- **Responsibility:** Compute the SupplierHealthScore for a supplier based on weighted performance metrics over a configurable period.
- **Inputs:** SupplierId and calculation period (default: rolling 12 months).
- **Outputs:** SupplierHealthScore value object with component breakdown.
- **Business Justification:** The health score is the primary mechanism for supplier governance. It provides an objective, data-driven basis for supplier tier assignments, renewal decisions, and PO routing. Without the health score, supplier management relies on subjective impressions.
- **Scoring Formula:** OnTimeDeliveryRate (35%) + DeliveryAccuracyRate (25%) + AverageQualityScore (25%) + ResponseTime (10%) + ComplianceStatus (5%). If any compliance document is expired, the score is automatically capped at 40.

### 8.5 Intelligence Context -- Domain Services

**OperationalHealthScoreService**
- **Responsibility:** Compute the OperationalHealthScore for a property by aggregating KPIs from all core domains.
- **Inputs:** PropertyId and SnapshotPeriod.
- **Outputs:** OperationalHealthScore (0-100) with dimensional breakdown.
- **Business Justification:** The health score is the single number that tells the CEO and the hotel client whether operations are on track. It aggregates multiple operational dimensions into a comparable, trendable metric. Without the health score, operational assessment requires reviewing multiple dashboards and reports.
- **Dimensions and Weights:** Engineering SLA Compliance Rate (25%), Maintenance Compliance Rate (25%), Procurement Cycle Time Score (15%), Supplier Performance Average (15%), Open Critical Items penalty (10%), Budget Variance Score (10%). Weights are configurable per property.

---

## 9. Domain Event Catalog

Domain Events represent facts -- things that have already happened in the domain. They are named in past tense. They are immutable. They are the primary mechanism for communication between bounded contexts. The following catalog lists every Domain Event in V1 with its payload, producer context, and consumer contexts.

### 9.1 Sales Context -- Events

| Event | Payload | Produced By | Consumed By |
|---|---|---|---|
| LeadCreated | leadId, source, company, contact, createdAt | Sales Context | Notification Context (alert sales team), Intelligence Context |
| LeadQualified | leadId, qualificationScore, qualifiedBy, qualifiedAt | Sales Context | Intelligence Context, Audit Context |
| OpportunityCreated | opportunityId, accountId, propertyId, estimatedValue, createdBy | Sales Context | Intelligence Context, Audit Context |
| OpportunityStageChanged | opportunityId, previousStage, newStage, changedBy, changedAt | Sales Context | Intelligence Context (pipeline tracking), Notification Context |
| ContractSigned | contractId, opportunityId, accountId, propertyId, totalValue, signedBy | Sales Context | Project Context (trigger project creation), Quotation Context, Intelligence Context, Notification Context |

### 9.2 Quotation Context -- Events

| Event | Payload | Produced By | Consumed By |
|---|---|---|---|
| RFQReceived | rfqId, accountId, propertyId, scope, responseDeadline, receivedAt | Quotation Context | Notification Context (alert sales team), Audit Context |
| QuotationCreated | quotationId, opportunityId, totalValue, margin, createdBy | Quotation Context | Audit Context, Intelligence Context |
| QuotationApproved | quotationId, approvedBy, approvedAt, margin, approvalChain | Quotation Context | Notification Context (ready to send), Audit Context |
| QuotationSent | quotationId, sentTo, sentBy, sentAt, version | Quotation Context | Sales Context (update opportunity), Client Portal Context, Audit Context |
| QuotationAccepted | quotationId, acceptedBy, acceptedAt | Client Portal Context (via ACL) | Sales Context (mark opportunity won), Project Context (trigger project creation), Intelligence Context, Notification Context |
| QuotationRejected | quotationId, rejectedBy, rejectedAt, reason | Client Portal Context (via ACL) | Sales Context (mark opportunity lost), Intelligence Context, Audit Context |

### 9.3 Project Context -- Events

| Event | Payload | Produced By | Consumed By |
|---|---|---|---|
| ProjectCreated | projectId, quotationId, propertyId, projectType, budget, createdBy, createdAt | Project Context | Intelligence Context, Notification Context, Audit Context |
| MilestoneCompleted | projectId, milestoneId, completedBy, completedAt, onSchedule | Project Context | Notification Context (alert stakeholders), Client Portal Context, Intelligence Context, Audit Context |
| TaskCompleted | projectId, taskId, completedBy, completedAt, evidenceAttached | Project Context | Project Context (recalculate progress), Audit Context |
| SnagItemIdentified | projectId, snagId, description, severity, identifiedBy | Project Context | Notification Context (alert project team), Audit Context |
| SnagItemResolved | projectId, snagId, resolvedBy, resolvedAt, resolution | Project Context | Project Context (check handover readiness), Audit Context |
| ProjectHandedOver | projectId, handedOverTo, handedOverBy, handedOverAt | Project Context | Sales Context (client retention signal), Intelligence Context, Notification Context, Audit Context |
| ProjectCompleted | projectId, completedAt, finalStatus, duration | Project Context | Intelligence Context, Notification Context, Sales Context, Audit Context |

### 9.4 Procurement Context -- Events

| Event | Payload | Produced By | Consumed By |
|---|---|---|---|
| PurchaseRequisitionSubmitted | requisitionId, submittedBy, totalValue, budgetCode, propertyId | Procurement Context | Notification Context (alert approvers), Workflow Context, Audit Context |
| PurchaseRequisitionApproved | requisitionId, approvedBy, approvedAt, approvalTier | Procurement Context | Notification Context, Audit Context |
| PurchaseRequisitionRejected | requisitionId, rejectedBy, rejectedAt, reason | Procurement Context | Notification Context (alert requestor), Audit Context |
| PurchaseOrderIssued | poId, poNumber, supplierId, totalValue, paymentTerms, issuedBy | Procurement Context | Supplier aggregate (track PO), Notification Context, Audit Context |
| DeliveryConfirmed | poId, deliveryId, confirmedBy, deliveredQuantities, hasDiscrepancy | Procurement Context | ThreeWayMatchService, Notification Context, Supplier aggregate, Audit Context |
| InvoiceMatchCompleted | poId, invoiceId, matchResult, varianceAmount, completedAt | Procurement Context | Notification Context, Intelligence Context, Audit Context |
| SupplierComplianceDocumentExpired | supplierId, documentId, documentType, expiredOn | Procurement Context (system scheduled) | Procurement Context (block POs), Notification Context, Audit Context |

### 9.5 Intelligence Context -- Events

| Event | Payload | Produced By | Consumed By |
|---|---|---|---|
| OperationalSnapshotCreated | snapshotId, propertyId, period, healthScore, kpiCount | Intelligence Context | Notification Context (trigger report delivery), Audit Context |
| AnomalyDetected | anomalyId, propertyId, domain, metric, expected, actual, severity | Intelligence Context | Notification Context (alert appropriate stakeholder), Audit Context |
| ExecutiveReportGenerated | reportId, propertyId, period, generatedAt, recipientRoles | Intelligence Context | Notification Context (deliver to recipients), Document Context, Audit Context |

### 9.6 Administration Context -- Events

| Event | Payload | Produced By | Consumed By |
|---|---|---|---|
| UserActivated | userId, activatedBy, activatedAt | Administration Context | Audit Context |
| UserDeactivated | userId, deactivatedBy, deactivatedAt, reason | Administration Context | Audit Context, all contexts (terminate sessions) |
| RolePermissionChanged | roleId, permissionId, changeType, changedBy, changedAt | Administration Context | Audit Context, Authorization Service (cache invalidation) |
| AuditEventRecorded | logId, actor, action, entity, entityId, timestamp, details | All Contexts | Audit Context (append-only store) |

---

## 10. Command Catalog

Commands represent the intention to change the state of the system. They are named in the imperative. They may be rejected if they violate business rules or invariants. They result in either Domain Events (success) or domain exceptions (rejection). The following catalog lists every Command in V1.

### 10.1 Sales Context -- Commands

| Command | Issued By | Results In (Event) | Validation |
|---|---|---|---|
| CreateLead | Sales Manager, CEO | LeadCreated | Source, company, and contact are required |
| QualifyLead | Sales Manager | LeadQualified | Qualification score must meet minimum threshold |
| ConvertToOpportunity | Sales Manager | OpportunityCreated | Lead must be in Qualified status |
| UpdateOpportunityStage | Sales Manager | OpportunityStageChanged | Stage transition must follow defined sequence |
| RecordActivity | Sales Manager | ActivityRecorded | Type, date, and notes are required |
| CloseOpportunity | Sales Manager, CEO | OpportunityClosed (Won/Lost) | Reason required for Lost; contract reference required for Won |

### 10.2 Quotation Context -- Commands

| Command | Issued By | Results In (Event) | Validation |
|---|---|---|---|
| LogRFQ | Sales Manager | RFQReceived | Account, property, and scope are required |
| CreateQuotation | Sales Manager | QuotationCreated | Must reference a valid opportunity |
| AddBOQItem | Sales Manager | BOQItemAdded | Description, quantity, and unit price are required |
| SubmitForApproval | Sales Manager | QuotationSubmitted | At least one BOQ item required; margin computed |
| ApproveQuotation | Sales Manager, CEO | QuotationApproved | Margin must meet minimum or CEO override |
| RejectQuotation | Sales Manager, CEO | QuotationRejected | Reason is required |
| SendQuotation | Sales Manager | QuotationSent | Quotation must be in Approved status |
| ReviseQuotation | Sales Manager | QuotationRevised | Creates new version; previous version locked |

### 10.3 Project Context -- Commands

| Command | Issued By | Results In (Event) | Validation |
|---|---|---|---|
| CreateProject | Sales Manager, Project Manager | ProjectCreated | Must reference approved quotation; minimum 3 milestones |
| ActivateProject | Project Manager | ProjectActivated | All milestones defined; team assigned |
| CompleteMilestone | Project Manager | MilestoneCompleted | At least one task with evidence completed |
| AssignTask | Project Manager | TaskAssigned | Assignee must be active user with appropriate role |
| CompleteTask | Site Engineer | TaskCompleted | Evidence (photo or document) required |
| IdentifySnag | Project Manager, Site Engineer | SnagItemIdentified | Description and severity required |
| ResolveSnag | Site Engineer | SnagItemResolved | Resolution notes and evidence required |
| CreateVariationOrder | Project Manager | VariationOrderCreated | Impact on scope, timeline, or budget described |
| HandoverProject | Project Manager | ProjectHandedOver | All milestones complete; all snags resolved; handover checklist met |
| CompleteProject | Project Manager | ProjectCompleted | Handover accepted by client; all documents archived |

### 10.4 Procurement Context -- Commands

| Command | Issued By | Results In (Event) | Validation |
|---|---|---|---|
| CreateRequisition | Project Manager, Procurement Manager | RequisitionCreated | At least one line item; budget code required |
| SubmitRequisition | Procurement Manager | PurchaseRequisitionSubmitted | All required fields complete |
| ApproveRequisition | Sales Manager, CEO | PurchaseRequisitionApproved | Value within approval authority |
| RejectRequisition | Sales Manager, CEO | PurchaseRequisitionRejected | Reason required |
| IssuePurchaseOrder | Procurement Manager | PurchaseOrderIssued | Requisition approved; supplier Active; no expired documents |
| ConfirmDelivery | Procurement Manager, Site Engineer | DeliveryConfirmed | Quantities verified; discrepancies documented |
| SubmitInvoice | Procurement Manager | InvoiceSubmitted | Linked to PO; amounts specified |
| RecordSupplierPerformance | Procurement Manager | SupplierPerformanceRated | Delivery, quality, and timeliness scores required |

### 10.5 Administration Context -- Commands

| Command | Issued By | Results In (Event) | Validation |
|---|---|---|---|
| InviteUser | Administrator | UserInvited | Email is unique; role is valid |
| ActivateUser | Administrator | UserActivated | User must be in Invited status |
| DeactivateUser | Administrator | UserDeactivated | Reason required; cascading session termination |
| CreateRole | Administrator | RoleCreated | Role name is unique; permissions are valid |
| UpdateRolePermissions | Administrator | RolePermissionChanged | Cannot remove permissions from predefined roles in V1 |
| UpdateOrganizationSettings | Administrator | OrganizationSettingsUpdated | Valid configuration values |

---

## 11. Policy Catalog

Policies are automated reactions to domain events. When an event occurs, the system evaluates the associated policies and executes the appropriate response. Policies enforce cross-aggregate business rules that cannot be expressed as invariants within a single aggregate. The following catalog lists every Policy in V1.

### 11.1 Sales Context -- Policies

**POLICY: NotifySalesTeamOnNewLead**
- WHEN: LeadCreated event occurs
- THEN: Send notification to all users with Sales Manager role; create activity on the Lead aggregate
- BUSINESS JUSTIFICATION: Ensures no lead goes unnoticed. In the current state, leads are lost because no one is notified.

**POLICY: EscalateStaleOpportunities**
- WHEN: Daily scheduled trigger
- IF: An Opportunity has had no activity for 14 days
- THEN: Send escalation notification to CEO; update opportunity with "At Risk" flag
- BUSINESS JUSTIFICATION: Prevents pipeline stagnation. The CEO needs to know when opportunities are being neglected.

### 11.2 Quotation Context -- Policies

**POLICY: ExpireQuotations**
- WHEN: Daily scheduled trigger
- IF: A Quotation with status "Sent" has passed its ValidUntilDate
- THEN: Set Quotation status to "Expired"; notify Sales Manager
- BUSINESS JUSTIFICATION: Ensures the pipeline reflects reality. Expired quotations should not count toward pipeline value.

**POLICY: BlockLowMarginQuotation**
- WHEN: QuotationSubmitted event occurs (submitted for approval)
- IF: Computed margin is below minimum threshold (configurable, default 15%)
- THEN: Route to CEO for approval instead of Sales Manager; notify both
- BUSINESS JUSTIFICATION: Protects Triangle Black from committing to loss-making work. The CEO must explicitly approve below-threshold margins.

### 11.3 Project Context -- Policies

**POLICY: AlertOverdueMilestones**
- WHEN: Daily scheduled trigger
- IF: A Milestone has a due date in the past and status is not "Completed"
- THEN: Set Milestone status to "Overdue"; notify Project Manager and CEO; flag project as "At Risk"
- BUSINESS JUSTIFICATION: Early warning for project delays. In hospitality, missed milestones can impact hotel opening dates or seasonal readiness.

**POLICY: AlertAllSnagsResolved**
- WHEN: SnagItemResolved event occurs
- IF: All snag items on the Project now have status "Resolved"
- THEN: Notify Project Manager that project is ready for handover review
- BUSINESS JUSTIFICATION: Triggers the final quality gate before client handover. Ensures no snag is overlooked.

### 11.4 Procurement Context -- Policies

**POLICY: BlockExpiredSupplierPO**
- WHEN: PurchaseOrderIssued command is received
- IF: Referenced Supplier has any ComplianceDocument with expiry date in the past
- THEN: Reject the command with specific reason: "Cannot issue PO -- [Supplier] has expired [document type]"
- BUSINESS JUSTIFICATION: Procuring from a supplier with expired licenses or insurance creates legal and operational risk.

**POLICY: FlagOverdueDeliveries**
- WHEN: Daily scheduled trigger
- IF: A PurchaseOrder with status "Issued" or "Acknowledged" has passed its expected delivery date
- THEN: Set PO status to "Overdue"; notify Procurement Manager and Project Manager
- BUSINESS JUSTIFICATION: Late deliveries directly impact project timelines. Early warning enables proactive intervention.

**POLICY: AutoSuspendLowScoreSupplier**
- WHEN: SupplierHealthScoreUpdated event occurs
- IF: Health score drops below 20 for 3 consecutive months
- THEN: Flag supplier for review; notify Procurement Manager and CEO; do not auto-suspend (CEO decision required)
- BUSINESS JUSTIFICATION: Extremely poor supplier performance requires executive attention but should not auto-suspend without human review.

### 11.5 Intelligence Context -- Policies

**POLICY: GenerateDailySnapshot**
- WHEN: Daily scheduled trigger (configurable time per property)
- THEN: Execute OperationalHealthScoreService for all active properties; create OperationalSnapshot for each; emit OperationalSnapshotCreated event
- BUSINESS JUSTIFICATION: Daily snapshots provide the data foundation for executive dashboards and trend analysis.

**POLICY: WeeklyReportGeneration**
- WHEN: Weekly scheduled trigger (Sunday, configurable)
- THEN: Aggregate 7 days of OperationalSnapshots; generate ExecutiveReport; distribute to role-defined recipients; archive in Document context
- BUSINESS JUSTIFICATION: The weekly report is a contractual deliverable for operational partnership clients. Automated generation ensures consistency and reduces manual effort.

---

## 12. Future Bounded Contexts (V2+)

The following bounded contexts are planned for V2 and beyond. They are documented here to ensure that the V1 architecture does not create barriers to their introduction. Each future context is described with its business purpose, key aggregates, and the V1 prerequisite that must be satisfied before development begins.

### 12.1 Maintenance Context (V2)

**Business Purpose:** Govern the complete lifecycle of preventive and reactive maintenance work, from schedule definition through work order execution to compliance tracking. This context transforms Triangle Black from a project-based engineering company into an operational partnership platform.

**V1 Prerequisite:** The Project Context must be stable and proven with at least one full project lifecycle completed through handover. The Administration Context must support client user roles for hotel engineering teams.

**Key Aggregates (Planned):** WorkOrder (root), MaintenanceSchedule (root), MaintenanceTask (root), Asset (root for maintenance purposes).
**Key Events (Planned):** WorkOrderCreated, WorkOrderAssigned, WorkOrderCompleted, MaintenanceScheduleActivated, MaintenanceTaskGenerated, MaintenanceTaskOverdue.

### 12.2 Warehouse Context (V2)

**Business Purpose:** Manage material inventory, stock levels, reorder points, and material issue and return tracking. This context enables Triangle Black to operate central warehouses or manage stock on behalf of hotel clients.

**V1 Prerequisite:** The Procurement Context must have a mature supplier base with at least 6 months of PO and delivery data. The Maintenance Context must be operational to drive material demand forecasting.

**Key Aggregates (Planned):** Warehouse (root), StockItem (root), MaterialIssue (root), ReorderRule (root).

### 12.3 Financial Context (V2)

**Business Purpose:** Manage client invoicing, payment tracking, supplier payment processing, cost accounting, and profit-and-loss reporting with integration to external accounting systems.

**V1 Prerequisite:** The Quotation Context and Project Context must have a corpus of completed quotations and projects with actual cost and revenue data. An accounting system integration partner must be identified (likely Microsoft Dynamics or a local Egyptian accounting platform).

**Key Aggregates (Planned):** ClientInvoice (root), PaymentRecord (root), CostEntry (root), ProfitAndLossReport (root).

### 12.4 Notification Context (V2)

**Business Purpose:** Centralize all notification delivery across email, push notifications, SMS, and in-platform alerts. V1 uses basic notification mechanisms embedded in each context. V2 extracts notifications into a dedicated context with configurable routing, preferences, and delivery guarantees.

**V1 Prerequisite:** V1 must generate a sufficient volume of notification events to justify the extraction. A minimum of 3 months of production notification data is needed to design the notification routing rules correctly.

**Key Aggregates (Planned):** NotificationTemplate (root), NotificationPreference (root), NotificationDeliveryRecord (root).

### 12.5 AI Context (V3)

**Business Purpose:** Provide predictive analytics, anomaly detection, natural language querying, and automated decision support. The AI Context consumes the operational data accumulated during V1 and V2 and produces insights that augment human decision-making.

**V1 Prerequisite:** V1 must be in production for at least 12 months with consistent data quality. The OperationalSnapshot aggregate must have at least 6 months of historical data per property. Data quality scores must meet minimum thresholds.

**Key Aggregates (Planned):** PredictionModel (root), Insight (root), AnomalyRule (root), AIReport (root).

---

*Document Prepared By: Domain-Driven Design Architect*
*Document Standard References: Domain-Driven Design (Eric Evans), Domain-Driven Design Reference (Vaughn Vernon), Implementing Domain-Driven Design (Vaughn Vernon), Patterns, Principles, and Practices of Domain-Driven Design (Scott Millett, Nick Tune)*
*Predecessor Documents: Business Architecture Document v1.0, Product Design Document v1.0*
*Version: 2.0 | Status: Draft*