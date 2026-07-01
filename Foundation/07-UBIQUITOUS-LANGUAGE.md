# Ubiquitous Language

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | Domain Expert / CTO |
| Status | Draft |
| Classification | Domain-Driven Design Artifact |
| Created | 2025 |
| Last Updated | 2025 |
| Distribution | Triangle Black Internal, Development Team, AI Training Corpus |

---

## 1. Purpose

This document defines the Ubiquitous Language for Triangle Black, an Operational Engineering Partner serving the hospitality industry in Egypt and the Middle East. In Domain-Driven Design, the Ubiquitous Language is the rigorously defined shared vocabulary used by all stakeholders -- business experts, domain experts, developers, product managers, QA engineers, and AI agents -- when discussing the domain. It is not a glossary appended as an afterthought. It is the foundational linguistic contract upon which every bounded context, aggregate, entity, and domain event is built.

The Ubiquitous Language exists because ambiguity is the enemy of correct software. When a hotel General Manager says "project" and a Triangle Black Project Manager says "project" and a developer writes a `Project` class, all three must mean exactly the same thing. When a Sales Manager says "margin" and a CEO reviews margin figures on the Executive Dashboard, the definition and calculation must be identical. When a client-side Chief Engineer says "handover" and a Triangle Black Site Engineer says "handover," the expectations, documentation requirements, and acceptance criteria must align perfectly. This document is the single source of truth that enforces that alignment.

Without a Ubiquitous Language, teams develop parallel vocabularies. Developers introduce technical jargon that business stakeholders do not understand. Business stakeholders use industry shorthand that developers misinterpret. AI agents trained on inconsistent terminology produce incorrect outputs. The result is misunderstood requirements, buggy software, and broken trust between the engineering team and the business. The Ubiquitous Language prevents this by establishing one canonical definition for every term, one bounded context where each term is primary, and clear distinctions between similar but different concepts.

Every developer working on the Triangle Black platform (TBOS) must read and internalize this document before writing any code, designing any API, or creating any database schema. Every product manager must use these terms consistently in user stories and acceptance criteria. Every AI agent integrated with the platform must be trained on this vocabulary. If a term is not in this document, it must be defined and added before it is used in any specification, user story, or system design. No alternative definitions are permitted within the Triangle Black ecosystem.

The terms defined here are specific to Triangle Black's business of engineering project delivery, procurement, and operational partnership for hospitality properties. They reflect the reality of managing HVAC systems in five-star resorts in Sharm El Sheikh, sourcing chiller units from suppliers in Cairo, coordinating fire safety upgrades for hotels in Hurghada, and delivering kitchen equipment installations before peak tourist season. The language is rooted in the Egyptian and Middle Eastern hospitality engineering market, including its commercial practices, regulatory environment, and operational constraints.

---

## 2. Core Business Terms

### Account

An Account represents a hotel company, hospitality group, or property-owning organization that has an existing or potential commercial relationship with Triangle Black. It is the top-level organizational entity in the commercial hierarchy and serves as the parent container for all business conducted with that organization. A single Account may encompass multiple Properties (individual hotel or resort locations), multiple Contacts (individuals employed by or representing the organization), and multiple Opportunities (potential engagements at different properties within the group). For example, Steigenberger Hotels Egypt is an Account, while the individual Steigenberger properties in El Gouna, Sharm El Sheikh, and Luxor are Properties nested under that Account. The Account entity captures organization-level data such as company registration details, corporate structure, group-level commercial agreements, and aggregate relationship history. Accounts are managed within the Sales Context (BC-01) and serve as the commercial anchor referenced by Projects, Contracts, and Invoices for revenue attribution and reporting.

**Bounded Context:** Sales Context (BC-01)
**Distinguished from:** A Property is a specific physical location under an Account. A Client is the human or organizational counterpart that Triangle Black serves, while an Account is the system record that models that relationship. A Lead is a potential Account that has not yet been qualified.
**Example:** "The Sales Manager updated the Account record for Accor Hotels Egypt to reflect the new regional procurement contact."

---

### Approval

An Approval is the formal act of authorization by a person with designated authority, confirming that a business artifact meets the required criteria to progress to the next stage of a workflow. In Triangle Black's operations, Approvals are required at multiple critical junctures: Quotations must be approved before being sent to clients (the approver verifies margin protection and pricing accuracy), Purchase Orders must be approved before being issued to suppliers (the approver verifies budget allocation and supplier selection), and Variation Orders must be approved before additional work begins (the approver verifies client authorization and cost impact). Every Approval creates an immutable audit record including the approver identity, timestamp, and any conditions or comments attached to the decision. Approval workflows are defined by business rules that specify who can approve based on the value, type, and context of the artifact. The CEO holds ultimate approval authority for high-value quotations and purchase orders. The Approval mechanism is not a simple boolean flag; it is a domain event (QuotationApproved, POApproved, VOApproved) that triggers downstream consequences in other bounded contexts.

**Bounded Context:** Cross-cutting (enforced within Sales, Quotation, Procurement, and Project Contexts)
**Distinguished from:** An Approval is distinct from a Status. A Status (e.g., "Approved") is the resulting state after an Approval action is completed. The Approval itself is the decision event and its associated metadata.
**Example:** "The CEO granted Approval for the 2.4 million EGP quotation for the Marriott Hurghada chiller replacement project."

---

### BOQ (Bill of Quantities)

A BOQ, or Bill of Quantities, is a detailed, itemized document that lists every material, piece of equipment, labor item, and service component required to complete a defined Scope of Work. Each line item in a BOQ includes a description, unit of measure (pieces, meters, kilograms, man-days), quantity, unit cost, and extended total (quantity multiplied by unit cost). The BOQ is the foundational cost document from which a Quotation is constructed. In Triangle Black's workflow, the BOQ is typically prepared by the Sales Manager or Project Manager after reviewing the client's RFQ, conducting a site survey, and receiving supplier pricing. The BOQ serves multiple purposes: it provides the cost basis for margin calculation, it enables granular negotiation with the client (the client may challenge individual line items rather than the total), and it feeds directly into the project plan once the Quotation is accepted. The BOQ is a critical commercial document -- errors in quantities or unit costs directly erode project margin. Within the Quotation Context (BC-02), the BOQ is protected by business rules that require manager review before it can be incorporated into a client-facing Quotation.

**Bounded Context:** Quotation Context (BC-02)
**Distinguished from:** A Quotation is the branded, formatted proposal sent to the client that is built upon the BOQ. An RFQ is the client's request that triggers BOQ preparation. A PO is the purchasing document created from the BOQ after contract award.
**Example:** "The Procurement Manager finalized the BOQ for the Hilton pool renovation, confirming unit costs for all tile, filtration, and piping items with three qualified suppliers."

---

### Capability

A Capability is a stable, enduring business ability that Triangle Black possesses or plans to develop, independent of how it is implemented, who performs it, or which software system enables it. Capabilities answer the question "what can this business do?" rather than "how does it do it?" or "who does it?" For example, "Engineering Project Delivery" is a Capability that Triangle Black has possessed since its founding and will continue to possess regardless of whether projects are managed through spreadsheets or TBOS. Capabilities are the primary organizing construct in Triangle Black's business architecture and are mapped to bounded contexts and platform modules. Each Capability has a maturity level (from Level 0: Ad Hoc to Level 5: Optimized) that indicates how well the capability is currently supported by people, processes, and technology. The full Capability Map is maintained in document 04-BUSINESS-CAPABILITY-MAP.md. Capabilities are referenced in this Ubiquitous Language because they form the conceptual bridge between business strategy and software design -- every bounded context in TBOS exists to support one or more Capabilities.

**Bounded Context:** Business Architecture (conceptual; not implemented in a single bounded context)
**Distinguished from:** A Capability is not a process (which defines HOW work is done step by step), not a role (which defines WHO does work), and not a module (which is the software expression of one or more capabilities).
**Example:** "The Engineering Assessment capability is currently at Maturity Level 2, supported by informal processes and documented in the Operations module of TBOS."

---

### Chief Engineer

The Chief Engineer is the senior-most technical authority at a hospitality property (hotel, resort, or mixed-use facility) responsible for the operation, maintenance, and condition of all building engineering systems. This is a client-side role -- the Chief Engineer is employed by the hotel or property management company, not by Triangle Black. The Chief Engineer is Triangle Black's primary day-to-day counterpart on the client side. They define the engineering requirements that generate RFQs, they participate in site surveys and technical assessments, they review and approve technical aspects of Quotations, they supervise Triangle Black's work on-site, and they sign off on Snag Lists and Handover documentation. In the Egyptian hospitality market, the Chief Engineer typically reports to the General Manager and oversees HVAC, electrical, plumbing, fire safety, kitchen equipment, swimming pools, elevators, and building management systems. The quality of the relationship between Triangle Black's Project Manager and the client's Chief Engineer is one of the strongest predictors of project success and client retention. In the Sales Context, the Chief Engineer is modeled as a Contact with a specific role classification.

**Bounded Context:** Sales Context (BC-01, as a Contact role); referenced in Project Context (BC-03) and Client Portal Context (BC-05)
**Distinguished from:** The Triangle Black Site Engineer is Triangle Black's technical representative on-site. The client-side Chief Engineer is the property owner's technical representative. The two roles interact constantly but serve different organizations with different objectives.
**Example:** "The Chief Engineer at the Four Seasons Alexandria flagged that the existing chiller capacity was undersized and requested Triangle Black include a full load calculation in the Quotation."

---

### Client

A Client is the organization, entity, or individual that engages Triangle Black to perform engineering services. The term "Client" is the business-facing designation for the commercial counterparty in Triangle Black's operational partnership model. A Client is typically a hotel, resort, or hospitality group, but may also include commercial properties, restaurants, or mixed-use developments that require engineering services. The term "Client" is relationship-oriented and is used in business communication, contracts, and reporting. In the domain model, the Client relationship is represented by the combination of an Account (the organizational entity) and its associated Properties (physical locations) and Contacts (people). The distinction matters because Triangle Black's partnership model treats each Client as a long-term operational partner, not a one-time transaction counterparty. The Client lifetime value (CLV) is a key metric that reflects the total revenue expected from the commercial relationship over its entire duration. All client-facing communications, documents, and portal views use the term "Client" rather than "Customer" or "Account" to reinforce the partnership framing.

**Bounded Context:** Cross-cutting (primary in Sales Context BC-01, referenced in all contexts that interact with external parties)
**Distinguished from:** A Client is the real-world business partner. An Account is the system record that models the Client organization. A Property is the physical location where Client work is performed. A Contact is a person who represents the Client.
**Example:** "Triangle Black onboarded a new Client -- a luxury resort chain with three properties on the Red Sea coast requiring comprehensive HVAC assessments."

---

### Contact

A Contact is a specific individual person associated with an Account or Property who plays a role in Triangle Black's commercial or operational relationship with that organization. Contacts include decision-makers (hotel owners, General Managers, Financial Controllers), technical counterparts (Chief Engineers, maintenance managers), and operational liaisons (purchasing managers, procurement officers). Each Contact has a defined role classification that determines their influence on purchasing decisions and their relevance at different stages of the sales and delivery lifecycle. For example, the Chief Engineer is the primary Contact during technical assessment and site survey stages, while the Financial Controller becomes the primary Contact during contract negotiation and invoice processing. Contacts are not users of TBOS (unless they are invited as Client Portal users), but they are tracked entities within the Sales Context. Contact records capture communication preferences, role history, and relationship notes. The accuracy and completeness of Contact data directly impacts Triangle Black's ability to navigate complex hospitality organizations where purchasing decisions often involve multiple stakeholders with different priorities.

**Bounded Context:** Sales Context (BC-01)
**Distinguished from:** A Contact is a person. An Account is an organization. A Property is a location. A Client User is a Contact who has been granted access to the Client Portal and therefore has system authentication credentials.
**Example:** "The Sales Manager added a new Contact for the Steigenberger El Gouna property -- the newly appointed Director of Engineering who will oversee the upcoming renovation."

---

### Contract

A Contract is the legally binding agreement between Triangle Black and a Client that formalizes the terms under which engineering services will be delivered. The Contract is the commercial culmination of the sales process: it is created upon Quotation acceptance by the Client and defines the Scope of Work, project timeline, payment terms, warranty obligations, variation order procedures, and dispute resolution mechanisms. In Triangle Black's operational model, the Contract is the trigger for project creation -- once a signed Contract exists, the Project Manager converts the contract terms into a Project with milestones, tasks, and resource allocations. The Contract entity lives conceptually at the boundary between the Sales Context and the Project Context: it closes the sales cycle (Quotation accepted becomes Contract signed) and opens the delivery cycle (Contract signed becomes Project created). Contract data includes the original Quotation reference, any negotiated amendments, the total contract value, the payment schedule (typically milestone-based in the hospitality engineering market), and the warranty period. All Variations Orders are amendments to or supplements of the original Contract.

**Bounded Context:** Sales Context (BC-01, creation); Project Context (BC-03, execution reference)
**Distinguished from:** A Quotation is a proposal that may become a Contract upon acceptance. A PO is a purchasing document for procuring materials from suppliers. A Contract is between Triangle Black and the Client; a PO is between Triangle Black and a Supplier.
**Example:** "The signed Contract for the Sofitel Cairo kitchen equipment installation was uploaded to TBOS, and the system automatically created a Project record with the defined milestones."

---

### Deliverable

A Deliverable is a tangible or intangible output that Triangle Black produces for the Client as part of a Project, Quotation, or engineering engagement. Deliverables can be physical (installed HVAC equipment, commissioned fire safety systems, renovated swimming pools), documentary (as-built drawings, completion certificates, operation and maintenance manuals, commissioning reports), or advisory (engineering assessments, feasibility studies, compliance audit reports). Every Milestone within a Project has associated Deliverables that must be completed and verified before the Milestone can be marked as complete. Deliverables are the basis for milestone-based payment claims -- Triangle Black submits a Deliverable completion claim, the client-side Chief Engineer verifies the Deliverable, and payment is released according to the Contract payment schedule. The concept of a Deliverable is critical in hospitality engineering because project handover requires documentary evidence: the client receives not only the physical work but also a complete documentation package that enables their ongoing operations and maintenance. In the Project Context (BC-03), Deliverables are tracked as part of Milestone verification.

**Bounded Context:** Project Context (BC-03); Quotation Context (BC-02, when defining scope)
**Distinguished from:** A Deliverable is a specific, verifiable output. A Task is a work activity that may produce a Deliverable. A Milestone is a checkpoint that requires one or more Deliverables to be completed. A SOW defines the overall set of Deliverables for an engagement.
**Example:** "The Project Manager confirmed that all Deliverables for Milestone 2 -- including as-built electrical drawings and commissioning test reports -- had been submitted to the Chief Engineer for review."

---

### Equipment

Equipment refers to the mechanical, electrical, and plumbing machinery, apparatus, and systems that Triangle Black procures, installs, maintains, or replaces as part of its engineering services for hospitality clients. In the Triangle Black domain, Equipment encompasses all major building systems and their components: HVAC equipment (chillers, air handling units, fan coil units, VRF systems, cooling towers), kitchen equipment (commercial ovens, refrigeration units, ventilation hoods, dishwashers), fire safety equipment (pumps, alarms, sprinkler systems, fire suppression panels), pool equipment (filters, pumps, heat exchangers, chemical dosing systems), electrical equipment (transformers, switchgear, generators, UPS systems, distribution panels), and plumbing equipment (water heaters, booster pumps, water treatment systems, sewage ejector pumps). Equipment is a core concept in the Procurement Context (BC-04) because sourcing equipment at the right price, quality, and delivery time is a primary procurement activity. Equipment is also central to the Project Context (BC-03) because equipment installation, commissioning, and handover constitute the bulk of project execution work. In the Quotation Context (BC-02), Equipment items appear as line items on the BOQ with specifications, quantities, and costs. Triangle Black maintains an Equipment catalog and specifications library to ensure consistency across quotations and projects.

**Bounded Context:** Procurement Context (BC-04, sourcing); Project Context (BC-03, installation); Quotation Context (BC-02, costing)
**Distinguished from:** Equipment refers to machinery and systems. Materials refers to consumable construction inputs (cables, pipes, fittings, insulation). A Supplier provides Equipment and Materials. Equipment is not the same as a Deliverable, although installed Equipment may be a Deliverable upon commissioning.
**Example:** "The Procurement Manager issued a PO to Carrier Egypt for two 200-ton water-cooled chillers and associated VFDs required for the JW Marriott project."

---

### Handover

A Handover is the formal, documented process by which Triangle Black transfers a completed Project (or a completed Milestone phase) to the Client, confirming that all work has been executed according to the Contract, the Scope of Work, and the agreed quality standards. The Handover process requires completion of all Snag Items, submission of all documentation (as-built drawings, commissioning reports, operation and maintenance manuals, warranty certificates, material test certificates), and formal sign-off by the client-side Chief Engineer and General Manager. In the hospitality engineering industry in Egypt, Handover is a legally significant event because it typically triggers the start of the Defects Liability Period (DLP), during which Triangle Black is obligated to rectify any defects that arise from the work performed. The Handover is not a single moment but a process: it begins with a pre-handover inspection during which Snag Items are identified, continues with snag rectification, and concludes with the Handover Certificate signing. In the Project Context (BC-03), Handover is modeled as an entity with its own checklist, required documents, and approval workflow. A Project cannot be marked as "Completed" until the Handover process is finished and the Handover Certificate is signed.

**Bounded Context:** Project Context (BC-03)
**Distinguished from:** A Handover is the formal transfer of a completed project. A Snag List is the list of defects found during the pre-handover inspection. A Deliverable is a specific output, while the Handover encompasses the transfer of all Deliverables plus documentation and legal sign-off.
**Example:** "The Site Engineer completed all 14 Snag Items from the pre-handover inspection, and the Chief Engineer scheduled the final Handover meeting for the following Tuesday."

---

### Invoice

An Invoice is a formal financial document issued by Triangle Black to a Client requesting payment for services rendered, equipment supplied, or milestone Deliverables completed under a Contract. Invoices in Triangle Black's operations are typically milestone-based rather than time-based: the Contract defines a payment schedule tied to Project Milestones, and an Invoice is generated when a Milestone is verified as complete and the corresponding Deliverables are accepted by the Client. Each Invoice references the originating Contract, the specific Milestone or Deliverable being billed, the invoice amount, applicable taxes (VAT at 14% in Egypt), and payment terms (typically 30 to 60 days from invoice date, depending on the Client's credit terms). Invoices are created within the financial workflow that spans the Project Context (Milestone completion triggers invoicing eligibility) and the Procurement Context (where supplier invoice matching occurs for cost reconciliation). The Invoice entity is distinct from a Supplier Invoice (which is received from suppliers) -- a Client Invoice is issued by Triangle Black to the Client, while a Supplier Invoice is received by Triangle Black from its suppliers. Both participate in the financial reconciliation process that protects Triangle Black's margins.

**Bounded Context:** Project Context (BC-03, generation); Procurement Context (BC-04, supplier invoice matching)
**Distinguished from:** A Client Invoice is issued by Triangle Black to the Client for payment of services. A Supplier Invoice is received by Triangle Black from a Supplier for payment of materials or equipment. A PO is a purchase commitment, not a payment demand.
**Example:** "The Finance team issued Invoice INV-2025-0047 to the Hilton Sharks Bay for Milestone 3 completion of the HVAC replacement project, totaling 850,000 EGP including VAT."

---

### Lead

A Lead is a potential commercial prospect that has been identified by Triangle Black's sales or marketing efforts but has not yet been qualified against defined criteria to become an Opportunity. A Lead may originate from multiple sources: inbound inquiries from hotel owners or managers, outbound prospecting by the Sales Manager, referrals from existing Clients, industry event contacts (such as the Hotel & Hospitality Expo in Cairo), or market intelligence gathered from industry publications and networks. Leads are tracked in the Sales Context (BC-01) with a status lifecycle that begins at "New" and progresses through "Contacted" and "Qualified" (promoted to Opportunity) or "Disqualified" (removed from active pipeline). The qualification criteria for Leads in Triangle Black's context are hospitality-specific: the Lead must represent a hospitality property or group in Egypt or the Middle East, must have a genuine engineering need (HVAC, electrical, plumbing, fire safety, kitchen, or pool), must have a realistic budget or willingness to invest, and must be reachable and responsive to communication. Leads that do not meet these criteria are disqualified with a documented reason. The Lead-to-Opportunity conversion rate is a key sales performance metric for Triangle Black.

**Bounded Context:** Sales Context (BC-01)
**Distinguished from:** A Lead is an unqualified prospect. An Opportunity is a qualified Lead with a defined engineering need and estimated value. An Account is created when a Lead or Opportunity is confirmed to represent a real commercial entity.
**Example:** "The Sales Manager logged a new Lead from a referral by the Chief Engineer at the Sheraton Luxor, who mentioned that a sister property needed a fire safety system upgrade."

---

### Margin

Margin is the difference between the total price charged to the Client (the Contract or Quotation value) and the total cost incurred by Triangle Black to deliver the work (including supplier costs for materials and equipment, direct labor costs, subcontractor costs, and allocated overhead). Margin is expressed either as an absolute amount (in EGP) or as a percentage of the Client price. Margin is the profit that Triangle Black earns on a Project, and it is the single most important commercial metric in the business. In Triangle Black's domain, Margin is not a simple post-hoc calculation -- it is a design parameter. Quotations are built from the BOQ (cost side) plus a target margin (profit side) to arrive at the Client price. Business rules enforce minimum margin thresholds: Quotations below the minimum margin require CEO Approval before they can be sent to the Client. This mechanism protects Triangle Black from the common hospitality engineering pitfall of underpricing to win work and then losing money during execution due to unforeseen site conditions, supplier price increases, or scope creep. Margin is tracked at the Quotation level (planned margin), Project level (actual margin as costs are incurred), and Company level (aggregate margin across all active projects) to provide the CEO with real-time profitability visibility.

**Bounded Context:** Quotation Context (BC-02, planned margin); Project Context (BC-03, actual margin); Intelligence Context (BC-06, aggregated margin analytics)
**Distinguished from:** Margin is not the same as markup. Markup is the percentage added to cost to arrive at price (Cost x (1 + Markup) = Price). Margin is the percentage of the price that is profit ((Price - Cost) / Price = Margin). A 30% markup on a cost of 100 EGP yields a price of 130 EGP and a margin of 23%.
**Example:** "The Quotation showed a planned margin of 28% on the Four Seasons HVAC project, but actual margin tracking indicated a slippage to 24% due to unexpected cable routing costs."

---

### Material Request

A Material Request is an internal requisition submitted by a Project Manager or Site Engineer to the Procurement team requesting the purchase of specific materials, equipment, or services required for Project execution. The Material Request originates within the Project Context (BC-03) and is the trigger for the procurement workflow in the Procurement Context (BC-04). Each Material Request specifies the items needed (referencing the project BOQ or identifying additional items), the required delivery date (driven by the project schedule), the delivery location (the project site address), and any specification requirements. Material Requests that are within the approved Project BOQ proceed directly to PO creation. Material Requests for items not in the original BOQ (typically arising from Variation Orders or unforeseen site conditions) require additional approval and may trigger a supplementary RFQ process. The Material Request mechanism ensures that all procurement activity is linked to a specific Project and is traceable from requirement through purchase, delivery, and cost allocation. This traceability is essential for accurate margin tracking and for the three-way matching process (PO vs. delivery vs. supplier invoice) that governs payment to suppliers.

**Bounded Context:** Project Context (BC-03, creation); Procurement Context (BC-04, fulfillment)
**Distinguished from:** A Material Request is an internal requisition. A PO is the formal order sent to a Supplier. An RFQ is a request for pricing from suppliers. A Material Request may lead to an RFQ (for pricing) and then a PO (for ordering), but the three are distinct stages.
**Example:** "The Site Engineer submitted a Material Request for 200 meters of 25mm copper piping and 50 solder fittings needed for the chiller connection work scheduled for next week."

---

### Opportunity

An Opportunity is a qualified sales prospect that has been promoted from Lead status after meeting Triangle Black's qualification criteria and now represents a realistic potential engagement with a defined engineering need, estimated value, and actionable timeline. An Opportunity is the central entity in Triangle Black's sales pipeline. It is associated with an Account (the client organization), a Property (the specific location where work would be performed), and one or more Contacts (the people driving the purchasing decision). Each Opportunity has an estimated value based on preliminary scope assessment, a stage in the sales pipeline (Discovery, Assessment, Proposal, Negotiation, Won, Lost), and a win probability that is calculated based on historical patterns and the current state of the sales process. Opportunities are managed within the Sales Context (BC-01) and are the primary input to the pipeline forecasting function in the Intelligence Context (BC-06). The Opportunity lifecycle ends when it is either Won (resulting in a Quotation acceptance and Contract) or Lost (resulting in a documented loss reason for future analysis). Triangle Black tracks Opportunity-to-Win conversion rates, average sales cycle duration, and pipeline value as core sales performance indicators.

**Bounded Context:** Sales Context (BC-01)
**Distinguished from:** A Lead is an unqualified prospect. An Opportunity is a qualified prospect with a defined value and timeline. A Quotation is the formal proposal created for an Opportunity. A Contract is the outcome of a Won Opportunity.
**Example:** "The Opportunity for the Fairmont Heliopolis boiler replacement was moved to the Proposal stage after the Sales Manager completed the technical assessment and received supplier pricing for all major components."

---

### PO (Purchase Order)

A PO, or Purchase Order, is the formal, legally binding document issued by Triangle Black to a Supplier, authorizing the purchase of specific materials, equipment, or services at agreed-upon prices, quantities, delivery terms, and payment conditions. The PO is the procurement counterpart to the Quotation: just as a Quotation is Triangle Black's offer to a Client, a PO is Triangle Black's commitment to a Supplier. The PO is created within the Procurement Context (BC-04) after a Material Request has been approved and, where necessary, a supplier RFQ process has been completed to select the best supplier in terms of price, quality, and delivery reliability. POs in Triangle Black's operations carry a status lifecycle: Draft (being prepared), Approved (authorized by the appropriate manager), Sent (transmitted to the Supplier), Partially Received (some items delivered), Received (all items delivered and confirmed via Goods Received Note), and Closed (fully received and financially reconciled). The PO is a critical financial document because it establishes the committed cost that feeds into project margin tracking. Variance between the PO price and the actual supplier invoice is flagged by the three-way match process and requires resolution before payment is authorized. High-value POs (above the threshold defined in business rules) require CEO Approval before being sent to the Supplier.

**Bounded Context:** Procurement Context (BC-04)
**Distinguished from:** A PO is sent to a Supplier. A Quotation is sent to a Client. An RFQ is a request for pricing, while a PO is a firm order. A Material Request is an internal requisition that triggers PO creation.
**Example:** "The Procurement Manager approved PO-2025-0112 to El Sewedy Electric for 500 meters of 4-core XLPE cable at the negotiated rate of 85 EGP per meter, with delivery required within 10 working days."

---

### Property

A Property is a specific physical hotel, resort, or hospitality facility location that is associated with an Account and represents a site where Triangle Black performs or may perform engineering work. The Property is the operational unit of Triangle Black's commercial model: while the Account captures the organizational relationship, the Property is where the actual engineering happens. Each Property has its own engineering infrastructure profile (HVAC systems, electrical distribution, plumbing networks, fire safety systems, kitchen equipment, pool systems), its own physical address and geographic coordinates, its own Contacts (Chief Engineer, General Manager, maintenance staff), and its own project history (past Projects, active Projects, potential Opportunities). In the Egyptian hospitality market, a single Account may own or manage dozens of Properties across different cities (Cairo, Alexandria, Sharm El Sheikh, Hurghada, Luxor, El Gouna), each with different engineering conditions, client relationships, and commercial potential. The Property entity is used in the Sales Context (BC-01) for opportunity tracking, in the Project Context (BC-03) for project location assignment, and in the Client Portal Context (BC-05) for data access scoping (a client user sees only data related to their Property).

**Bounded Context:** Sales Context (BC-01, primary); Project Context (BC-03, reference); Client Portal Context (BC-05, access scoping)
**Distinguished from:** An Account is the parent organization. A Property is a specific location under that Account. A Contact is a person at a Property. A Client is the overall business partner that owns the Account and Properties.
**Example:** "The Sales Manager created a new Property record for the recently opened Rixos Premium Alkhalidiya in New Cairo and scheduled a site survey to assess the HVAC installation quality."

---

### Project

A Project is a time-bounded, budgeted, and scoped engineering engagement that Triangle Black executes for a Client at a specific Property, under the terms of a signed Contract. A Project is the primary unit of delivery in Triangle Black's operational model and the central entity in the Project Context (BC-03). Every Project is created from an accepted Quotation (which itself originated from a Won Opportunity) and inherits the Scope of Work, financial parameters, and timeline from that Quotation and Contract. A Project is decomposed into Milestones (major deliverable checkpoints, typically three or more), each Milestone is decomposed into Tasks (individual work items assigned to team members or subcontractors), and each Task contributes to the completion of its parent Milestone. Projects have a status lifecycle (Planning, In Progress, On Hold, Completed, Cancelled) and are tracked against their original budget and timeline in the Executive Dashboard. In the hospitality engineering context, Projects range from small repair engagements (replacing a single AHU) to large-scale renovations (complete HVAC system replacement for a 500-room resort). Seasonal constraints are a defining characteristic: major hospitality Projects must often be scheduled around peak tourist seasons to avoid disrupting guest experience and revenue generation.

**Bounded Context:** Project Context (BC-03)
**Distinguished from:** An Opportunity is a potential Project (before contract). A Quotation is a proposal for a Project. A Contract is the agreement that authorizes a Project. A Work Order is a task-level execution instruction within a Project.
**Example:** "The Project for the Steigenberger El Gouna chiller plant replacement was moved to In Progress status after the kick-off meeting with the Chief Engineer and the site team."

---

### Qualification

Qualification is the structured assessment process by which Triangle Black evaluates a Lead or Opportunity to determine whether it meets the criteria to progress to the next stage of the sales pipeline. For Leads, Qualification determines whether the prospect warrants promotion to an Opportunity (Qualified) or should be removed from active pursuit (Disqualified). For Opportunities, Qualification is embedded in the stage progression: moving from Discovery to Assessment requires that the engineering need is confirmed, moving from Assessment to Proposal requires that the scope is quantifiable and the client has budget authority. Triangle Black's Qualification criteria are specific to the hospitality engineering market in Egypt and the Middle East: the prospect must be a hospitality property or group, must have a defined engineering need within Triangle Black's service scope (HVAC, electrical, plumbing, fire safety, kitchen, pools), must have the financial capacity or budget allocation to fund the work, must be accessible for site surveys and project execution, and must have a decision-maker who is responsive and engaged. The Qualification process is performed by the Sales Manager (with CEO input on strategic accounts) and is documented in the system with explicit qualification notes and disqualification reasons for pipeline analytics.

**Bounded Context:** Sales Context (BC-01)
**Distinguished from:** Qualification applies to Leads and Opportunities. Approval applies to Quotations, POs, and Variation Orders. Qualification determines whether to pursue; Approval determines whether to proceed with an already-pursued engagement.
**Example:** "After the initial phone call, the Sales Manager marked the Lead as Qualified based on the confirmed HVAC replacement need, the 5-million EGP budget range, and the General Manager's expressed urgency."

---

### Quotation

A Quotation is the formal, branded, and professionally formatted proposal document that Triangle Black presents to a Client, detailing the engineering services to be provided, the materials and equipment to be supplied, the associated costs, and the commercial terms under which Triangle Black will deliver the work. The Quotation is the most commercially sensitive document in Triangle Black's workflow because it directly determines both the likelihood of winning the engagement and the profitability of the delivered work. Quotations are constructed from the BOQ (which provides the cost basis) plus margin (which provides the profit), and are presented in a client-facing format that includes an executive summary, scope description, itemized pricing, payment terms, validity period, and terms and conditions. Each Quotation has a status lifecycle (Draft, Under Review, Approved, Sent, Accepted, Rejected, Expired) and may exist in multiple Versions as it is negotiated with the Client. The Quotation is managed within the Quotation Context (BC-02) and is protected by business rules that enforce margin thresholds, require managerial approval before client delivery, and track version history for audit purposes. A Quotation becomes a Contract upon Client acceptance and signature.

**Bounded Context:** Quotation Context (BC-02)
**Distinguished from:** A BOQ is the internal cost document underlying the Quotation. An RFQ is the Client's request that triggers Quotation preparation. A Contract is the legally binding agreement that results from Quotation acceptance. A Proposal is an informal synonym for Quotation but is not used as a formal system entity.
**Example:** "The Sales Manager prepared Quotation QT-2025-0034 for the Marriott Hurghada pool renovation at a total value of 1.8 million EGP with a 30% margin, and submitted it to the CEO for Approval."

---

### RFQ (Request for Quotation)

An RFQ, or Request for Quotation, is a formal request document that solicits priced proposals from vendors or service providers. In Triangle Black's domain, the term "RFQ" has two distinct usages that must be disambiguated by context. A **Client RFQ** is a request received from a hotel Client asking Triangle Black to provide a Quotation for defined engineering work. The Client RFQ typically includes a description of the required work, the property location, any technical specifications or reference drawings, and a deadline for Quotation submission. Client RFQs are received within the Sales Context (BC-01) and trigger the Quotation preparation workflow in the Quotation Context (BC-02). A **Supplier RFQ** is a request issued by Triangle Black to one or more Suppliers asking for pricing on materials or equipment needed to prepare a Client Quotation or to fulfill a Project Material Request. Supplier RFQs are managed within the Procurement Context (BC-04) and typically include item specifications, required quantities, delivery requirements, and a response deadline. The Supplier RFQ process enables competitive pricing by soliciting multiple supplier responses and selecting the best offer based on price, quality, delivery time, and historical supplier performance.

**Bounded Context:** Sales Context (BC-01, Client RFQ receipt); Quotation Context (BC-02, Client RFQ processing); Procurement Context (BC-04, Supplier RFQ issuance)
**Distinguished from:** A Client RFQ comes into Triangle Black; a Supplier RFQ goes out from Triangle Black. A Quotation is the response to a Client RFQ. A Supplier Quotation is the response to a Supplier RFQ.
**Example:** "The Chief Engineer at the Hilton sent a Client RFQ requesting Triangle Black to quote for the replacement of 12 AHUs in the west wing, with submissions due within 10 business days."

---

### Scope of Work (SOW)

A Scope of Work, commonly abbreviated as SOW, is a comprehensive written description of all engineering services, activities, materials, equipment, and Deliverables that Triangle Black is contractually obligated to provide to the Client under a specific Project. The SOW defines the boundaries of the engagement: what is included, what is excluded, and what conditions apply. In Triangle Black's operations, the SOW is derived from the accepted Quotation and forms the contractual basis for project execution. It typically includes a technical description of the work to be performed, a list of equipment and materials to be supplied (referencing the BOQ), a description of the expected Deliverables and acceptance criteria, a project timeline with milestone dates, site access and logistics requirements, and any assumptions or exclusions that the Client must acknowledge. The SOW is critical for managing scope creep: any work requested by the Client that falls outside the defined SOW must be handled through a Variation Order. The SOW is referenced throughout the Project lifecycle -- during execution to guide work activities, during Variation Order assessment to determine whether requested changes are in-scope or out-of-scope, and during Handover to verify that all contracted work has been completed.

**Bounded Context:** Project Context (BC-03, primary); Quotation Context (BC-02, definition)
**Distinguished from:** A BOQ is an itemized cost document. A SOW is a narrative description of the work. The BOQ supports the SOW with detailed quantities and prices, but the SOW provides the contractual description of what Triangle Black will deliver.
**Example:** "The Project Manager reviewed the SOW with the Chief Engineer to confirm that the temporary cooling provision during the chiller replacement was included in scope, avoiding a potential Variation Order."

---

### Snag List

A Snag List is a formal, itemized document that records all defects, deficiencies, incomplete work items, and quality issues identified during the pre-handover inspection of a Project. The Snag List is a standard and expected part of hospitality engineering project delivery in Egypt and the Middle East. Before a Project can proceed to Handover, Triangle Black and the Client (typically represented by the Chief Engineer) jointly inspect the completed work and document every item that does not meet the Contract specifications, the SOW requirements, or the accepted quality standards. Each Snag Item includes a description of the issue, its location within the Property, the responsible party (Triangle Black, subcontractor, or supplier), the severity (critical, major, minor), photographic evidence, and the rectification action required. All Snag Items must be resolved and verified by the Chief Engineer before the Handover Certificate can be signed. In the Project Context (BC-03), the Snag List is modeled as a collection of Snag Item entities, each with its own status (Open, In Progress, Resolved, Verified). The Snag List is not an adversarial document -- it is a collaborative quality assurance mechanism that ensures both Triangle Black and the Client agree that the work meets the required standards before formal transfer.

**Bounded Context:** Project Context (BC-03)
**Distinguished from:** The Snag List is created during the pre-handover phase. A Variation Order addresses scope changes during execution. A Deliverable is a completed output; a Snag Item is a deficiency in a Deliverable.
**Example:** "The pre-handover walk-through at the Sheraton Luxor identified 23 Snag Items, including 4 critical items related to fire alarm zone coverage that required immediate rectification before the Handover meeting."

---

### Supplier

A Supplier is a company or individual that provides materials, equipment, or services to Triangle Black for use in Project execution or operational activities. Suppliers are a critical business asset in Triangle Black's hospitality engineering operations because procurement efficiency, cost competitiveness, and delivery reliability depend directly on supplier quality. Triangle Black maintains a qualified Supplier database within the Procurement Context (BC-04) that includes supplier company details, product categories and brands supplied, historical pricing data, delivery performance records, quality ratings, and compliance documentation. Suppliers are categorized by their primary product or service offering (HVAC equipment suppliers, electrical materials suppliers, plumbing suppliers, fire safety equipment suppliers, kitchen equipment suppliers, general construction materials suppliers, and subcontractors). Each Supplier is rated on performance metrics including on-time delivery rate, quality rejection rate, pricing competitiveness, and responsiveness. The Supplier Selection process for a given procurement need considers these ratings alongside the specific requirements of the Material Request. In the Egyptian market, supplier relationships are often long-term and relationship-based, with negotiated pricing that differs from published list prices. Triangle Black's competitive advantage in procurement is partly built on its established supplier network and the trust it has earned through consistent ordering and timely payment.

**Bounded Context:** Procurement Context (BC-04)
**Distinguished from:** A Supplier provides goods to Triangle Black. A Client receives services from Triangle Black. A Vendor is an informal synonym for Supplier but is not used as a formal system entity in the Triangle Black domain model.
**Example:** "The Procurement Manager selected ElectroStar as the Supplier for the electrical switchgear after their quotation came in 12% below the next competitor and their on-time delivery rate exceeded 95% over the past 12 months."

---

### Variation Order (VO)

A Variation Order, commonly abbreviated as VO, is a formal, documented change to the Scope of Work, timeline, budget, or specifications of an active Project that is agreed upon by both Triangle Black and the Client. Variation Orders are an inherent and expected part of hospitality engineering projects in Egypt, where site conditions often differ from initial assessments, client requirements evolve during execution, and unforeseen technical challenges arise during construction or installation work. A VO is initiated when either party identifies work that is needed but was not included in the original SOW and BOQ. The VO process requires: a written description of the proposed change, an assessment of the impact on cost and timeline, a revised BOQ or cost estimate for the additional work, approval by the Project Manager (internal) and the Client (external, typically the General Manager or Chief Engineer), and a signed VO document that amends the original Contract. In the Project Context (BC-03), each VO is modeled as an entity with its own approval workflow, cost impact tracking, and link to the parent Project. VOs that increase the Project value above a defined threshold require CEO Approval on the Triangle Black side. Unapproved work -- work performed without a signed VO -- represents a commercial risk and is tracked as an exceptional event requiring resolution.

**Bounded Context:** Project Context (BC-03)
**Distinguished from:** A VO changes the project scope during execution. The SOW defines the original scope. A Snag Item is a defect in work that was in scope. A Material Request for in-scope items does not require a VO; a Material Request for out-of-scope items requires a VO.
**Example:** "The Site Engineer discovered that the existing structural slab could not support the new chiller weight, triggering a Variation Order for 180,000 EGP to install a steel support frame and reinforce the mounting pad."

---

### Work Order

A Work Order is a formal, task-level execution instruction that directs a Field Technician, Site Engineer, or subcontractor to perform a specific piece of work at a Property. Work Orders are the operational backbone of day-to-day engineering execution, translating Project Plans and Task assignments into actionable, trackable, and verifiable work instructions. Each Work Order specifies the work to be performed, the location within the Property, the assigned personnel, the required materials and equipment (referencing the Material Request and PO for traceability), the scheduled date and time, the estimated duration, any safety requirements or permits needed, and the completion criteria. Upon completion, the assigned personnel update the Work Order with actual time spent, work performed, materials consumed, photographic evidence of the completed work, and any observations or issues encountered. Work Orders are used both within Projects (for planned execution tasks) and for standalone maintenance or repair activities (ad-hoc service requests from Clients). In the Project Context (BC-03), Work Orders are linked to Project Tasks and their completion feeds into Milestone progress tracking. Work Order completion data is also consumed by the Intelligence Context (BC-06) for resource utilization analytics and SLA compliance reporting.

**Bounded Context:** Project Context (BC-03)
**Distinguished from:** A Project is a large-scale engagement. A Milestone is a major checkpoint. A Task is a planned work item. A Work Order is the executable instruction for performing the Task. A Material Request is a procurement trigger, not an execution instruction.
**Example:** "The Project Manager issued a Work Order to the electrical team to install the new distribution board in the main electrical room, referencing PO-2025-0098 for the switchgear and cable materials."

---

## 3. Role Definitions

### CEO

The CEO is the highest authority within Triangle Black and holds ultimate responsibility for the company's commercial performance, operational quality, and strategic direction. In the context of TBOS, the CEO has full system access across all bounded contexts and serves as the final approval authority for high-value and high-risk business decisions. The CEO approves Quotations that fall below the minimum margin threshold, approves Purchase Orders that exceed the standard approval limit, approves Variation Orders that significantly increase project scope or cost, and reviews executive-level dashboards and KPI reports for strategic decision-making. The CEO participates in the sales process for strategic accounts and major opportunities, often engaging directly with hotel owners and General Managers during the Negotiation stage. The CEO also oversees supplier relationship management for key strategic suppliers and has visibility into all financial data including margin analytics, revenue forecasts, and client profitability. The CEO's system access level is unrestricted -- they can view and act on any entity across all bounded contexts, though day-to-day operational work is delegated to managers.

**System Access Level:** Full access across all modules, contexts, and data. Final approval authority for high-value transactions.
**Key Workflows:** Quotation Approval (high-value or below-threshold margin), PO Approval (above limit), VO Approval (above limit), Strategic Account Sales, Executive Dashboard Review, Pipeline Forecast Review, Supplier Relationship Management.

---

### Sales Manager

The Sales Manager is responsible for the entire sales pipeline from Lead generation through Opportunity management to Quotation preparation and client negotiation. The Sales Manager is the primary commercial operator within Triangle Black and is the most active user of the Sales Context (BC-01) and Quotation Context (BC-02). The Sales Manager's responsibilities include: identifying and logging new Leads, conducting initial qualification assessments, promoting qualified Leads to Opportunities, coordinating site surveys and technical assessments with engineering staff, preparing BOQs by collecting supplier pricing, building Quotations from BOQs with appropriate margin, submitting Quotations for Approval, presenting Quotations to Clients, managing negotiation processes, tracking Opportunity stages and pipeline health, and maintaining Account and Contact data. The Sales Manager has read and write access to the Sales, Quotation, and CRM modules, and read-only access to Project and Procurement data relevant to their accounts. The Sales Manager does not have approval authority for Quotations below minimum margin or high-value POs -- those escalate to the CEO.

**System Access Level:** Read/write access to Sales Context, Quotation Context, and CRM. Read-only access to Project Context and Procurement Context. No approval authority for threshold-exceeding transactions.
**Key Workflows:** Lead Management, Opportunity Pipeline Management, Site Survey Coordination, BOQ Preparation, Quotation Creation, Quotation Submission for Approval, Client Negotiation, Account and Contact Management, Pipeline Reporting.

---

### Project Manager

The Project Manager is responsible for the end-to-end execution of Projects, from contract-to-project conversion through milestone delivery to client Handover. The Project Manager is the primary user of the Project Context (BC-03) and the operational bridge between Triangle Black's commercial commitments (defined in the Quotation and Contract) and the physical engineering work performed on-site. The Project Manager's responsibilities include: creating Projects from accepted Quotations, defining Milestones and Tasks based on the SOW, assigning work to Site Engineers and Field Technicians, issuing Work Orders, submitting Material Requests to Procurement, tracking progress against the project plan, managing Variation Orders, coordinating with the client-side Chief Engineer, conducting progress reviews, managing Snag Lists during pre-handover, preparing Handover documentation, and reporting project status to the CEO. The Project Manager has read and write access to the Project Context and read access to the Quotation Context (for reference data). The Project Manager can approve Material Requests within the approved project budget but cannot approve Quotations or high-value POs.

**System Access Level:** Read/write access to Project Context (Projects, Milestones, Tasks, Work Orders, VOs, Snag Lists, Handover). Read access to Quotation Context and Procurement Context. Approval authority for in-budget Material Requests.
**Key Workflows:** Project Creation, Milestone and Task Planning, Work Order Issuance, Material Request Submission, Progress Tracking, Variation Order Management, Snag List Management, Handover Process, Client Communication, Project Status Reporting.

---

### Procurement Manager

The Procurement Manager is responsible for sourcing all materials, equipment, and subcontracted services required for Triangle Black's Projects at optimal cost, quality, and delivery performance. The Procurement Manager is the primary user of the Procurement Context (BC-04) and plays a supporting role in the Quotation Context (BC-02) by providing supplier pricing data for BOQ preparation. The Procurement Manager's responsibilities include: maintaining the qualified Supplier database, issuing Supplier RFQs to solicit competitive pricing, evaluating supplier quotations and selecting suppliers based on price, quality, and delivery performance, creating and issuing Purchase Orders, tracking PO delivery status, processing Goods Received Notes to confirm deliveries, performing three-way matching (PO vs. delivery vs. supplier invoice) before authorizing payment, managing supplier relationships and performance ratings, and reporting procurement metrics (cost savings, on-time delivery rates, supplier quality scores). The Procurement Manager has read and write access to the Procurement Context and read access to the Project Context (to understand material requirements and project schedules). The Procurement Manager can approve POs up to a defined value threshold; higher-value POs escalate to the CEO.

**System Access Level:** Read/write access to Procurement Context (Suppliers, Supplier RFQs, POs, Deliveries, GRNs, Supplier Invoices). Read access to Project Context and Quotation Context. Approval authority for POs within value threshold.
**Key Workflows:** Supplier Management, Supplier RFQ Issuance, Supplier Evaluation and Selection, PO Creation and Approval, Delivery Tracking, Goods Received Note Processing, Three-Way Invoice Matching, Supplier Performance Rating, Procurement Reporting.

---

### Site Engineer

The Site Engineer is Triangle Black's technical representative on the Project site, responsible for supervising the physical execution of engineering work and ensuring that installation, construction, and commissioning activities meet the specifications defined in the SOW, BOQ, and Contract. The Site Engineer reports to the Project Manager and is the primary point of contact for the client-side Chief Engineer during day-to-day project execution. The Site Engineer's responsibilities include: reviewing technical drawings and specifications before work begins, supervising subcontractor and Field Technician work on-site, verifying that materials and Equipment delivered to the site match PO specifications and are in acceptable condition, conducting quality checks during installation, documenting progress with photographs and written reports, identifying and resolving technical issues that arise during execution, recommending Variation Orders when site conditions differ from the original assessment, participating in pre-handover inspections and Snag List creation, and overseeing snag rectification work. The Site Engineer has read and write access to Work Orders, progress entries, and snag items within the Project Context. The Site Engineer can create Work Orders for assigned tasks and update their status but cannot approve Material Requests or Variation Orders.

**System Access Level:** Read/write access to Work Orders, Progress Entries, and Snag Items within assigned Projects. Read access to Project details, Milestones, and Tasks. No approval authority.
**Key Workflows:** Work Order Execution, On-Site Quality Verification, Material Delivery Inspection, Progress Documentation (photos and reports), Technical Issue Resolution, Snag Identification and Rectification, Pre-Handover Inspection Participation.

---

### Field Technician

The Field Technician is the hands-on execution resource who performs the physical engineering work -- installation, repair, maintenance, commissioning, and testing -- at client Properties under the direction of the Site Engineer or Project Manager. Field Technicians are the operational workforce of Triangle Black and are typically specialized by discipline (HVAC technicians, electricians, plumbers, fire safety technicians). The Field Technician's responsibilities include: executing assigned Work Orders according to specifications, following safety protocols and permit requirements, using materials and Equipment as specified in the PO and Work Order, reporting work completion with actual time spent and materials consumed, documenting completed work with photographs, flagging any issues or deviations encountered during work, and maintaining tools and equipment in good working condition. Field Technicians have limited system access -- primarily the ability to view assigned Work Orders, update Work Order status (start, pause, complete), upload photographic evidence, and log time and material consumption. Field Technicians interact with TBOS primarily through mobile interfaces optimized for field use.

**System Access Level:** Mobile access to assigned Work Orders (view and status update). Ability to upload photos and log time and materials. No access to commercial, financial, or strategic data.
**Key Workflows:** Work Order Execution (assigned tasks only), Time and Material Logging, Photographic Evidence Upload, Issue Flagging.

---

### Chief Engineer (Client-Side)

The client-side Chief Engineer is the senior technical authority employed by the hotel or property management company, responsible for the operation and maintenance of all building engineering systems at the Property. Although not a Triangle Black employee, the Chief Engineer is a critical external stakeholder who interacts with TBOS primarily through the Client Portal Context (BC-05). The Chief Engineer's role in Triangle Black's workflows includes: defining engineering requirements that initiate RFQs, participating in site surveys and providing access to existing infrastructure documentation, reviewing Quotations for technical accuracy and completeness, supervising Triangle Black's work on-site during Project execution, verifying Milestone completion and Deliverable quality, participating in pre-handover inspections and Snag List review, signing Handover Certificates and acceptance documents, and providing ongoing feedback on Triangle Black's performance. The Chief Engineer has access to the Client Portal with permissions to view Project progress, review and comment on Deliverables, approve Milestone completions, download documentation, and communicate with the Triangle Black Project Manager. The Chief Engineer's portal access is scoped to their assigned Property only.

**System Access Level:** Client Portal access scoped to their assigned Property. View Project progress, review Deliverables, approve Milestone completions, download documents, and communicate via portal messaging.
**Key Workflows:** RFQ Initiation (external), Technical Review of Quotations, On-Site Supervision during Projects, Milestone Verification, Pre-Handover Inspection, Snag List Review, Handover Sign-Off, Post-Project Feedback.

---

### General Manager (Client-Side)

The client-side General Manager is the most senior operational executive at the hotel Property, with overall responsibility for the property's financial performance, guest experience, and operational excellence. The General Manager is the ultimate decision-maker on the client side for approving contracts, Variation Orders, and major expenditure related to engineering work. While the Chief Engineer manages the technical aspects of the relationship, the General Manager manages the commercial and strategic aspects. The General Manager's role in Triangle Black's workflows includes: authorizing the budget for engineering projects, reviewing and approving Quotations above a certain value (the exact threshold varies by client), approving Variation Orders that increase project cost, participating in Contract negotiations for major engagements, reviewing periodic performance reports from Triangle Black, and providing strategic direction on long-term engineering partnership decisions. The General Manager has access to the Client Portal with the broadest permissions of any client user: they can view all data for their Property (including financial summaries, project status, invoice history, and performance reports), approve high-value Quotations and Variation Orders, and communicate directly with Triangle Black's CEO or Project Manager.

**System Access Level:** Client Portal access with full visibility for their assigned Property, including financial summaries, project status, invoices, and performance reports. Approval authority for high-value Quotations and Variation Orders on the client side.
**Key Workflows:** Budget Authorization, Quotation Approval (high-value), Variation Order Approval (client-side), Contract Negotiation, Performance Report Review, Strategic Partnership Decisions.

---

## 4. Status Definitions

### 4.1 Lead Status

| Status | Definition | Entry Condition | Exit Condition |
|--------|-----------|----------------|----------------|
| **New** | A Lead that has been identified and logged into the system but has not yet been contacted by the sales team. The Lead exists as a data record with whatever initial information was captured (company name, contact name, source, and any notes from the referral or inquiry). No qualification assessment has been performed. | Lead is created in the system from any source (referral, inbound inquiry, outbound prospecting, event contact). | Sales Manager makes the first outreach attempt (phone call, email, or visit). |
| **Contacted** | A Lead that the Sales Manager has attempted to reach through at least one communication channel. The outreach may or may not have been successful -- the Lead may have responded with interest, responded with a deferral, or not responded at all. The key distinction from "New" is that active engagement has been initiated. | At least one outreach action is logged against the Lead (call made, email sent, meeting requested). | The Lead is either qualified and promoted to an Opportunity, or disqualified and removed from the active pipeline. |
| **Qualified** | A Lead that has met all of Triangle Black's qualification criteria and is ready to be promoted to an Opportunity. The qualification assessment has confirmed that the prospect represents a hospitality property or group, has a genuine engineering need within Triangle Black's service scope, has the financial capacity to fund the work, and is responsive and engaged in the sales process. | Sales Manager completes the qualification assessment and all criteria are satisfied. | The Lead entity is converted to an Opportunity entity, and the Lead status is no longer applicable. |
| **Disqualified** | A Lead that has been assessed against qualification criteria and found to be unsuitable for pursuit, or a Lead that has been unresponsive after multiple outreach attempts. Disqualified Leads are retained in the system with a documented disqualification reason for pipeline analytics and potential future re-engagement. | The Sales Manager determines that the Lead does not meet qualification criteria, or the Lead is unresponsive after the defined number of follow-up attempts. | No further exit. Disqualified Leads may be reactivated to "New" if circumstances change, but this is an exceptional action. |

---

### 4.2 Opportunity Stage

| Stage | Definition | Entry Condition | Exit Condition |
|-------|-----------|----------------|----------------|
| **Discovery** | The earliest stage of active Opportunity pursuit. Triangle Black is gathering initial information about the prospect's engineering needs, property conditions, and organizational decision-making structure. The Sales Manager may conduct preliminary research, review publicly available information about the property, and schedule an initial meeting or site visit. No formal technical assessment has been performed yet, and the estimated value is preliminary. | A qualified Lead is promoted to an Opportunity. | The Sales Manager confirms a genuine engineering need and schedules a formal assessment or site survey. |
| **Assessment** | Triangle Black is actively evaluating the engineering requirements through site surveys, technical inspections, and preliminary scope definition. The Sales Manager, often accompanied by a Site Engineer or the CEO, visits the property to assess existing conditions, identify the scope of required work, and gather the information needed to prepare a BOQ. Supplier RFQs may be initiated during this stage to obtain preliminary pricing for major equipment items. | Discovery confirms a genuine need and the client agrees to a site survey or technical meeting. | The assessment is complete, the scope is defined, supplier pricing is available, and the Sales Manager has sufficient information to prepare a Quotation. |
| **Proposal** | Triangle Black is preparing and delivering a formal Quotation to the Client. The Sales Manager builds the BOQ from assessment data and supplier pricing, applies the target margin, creates the Quotation document, submits it for internal Approval, and delivers the approved Quotation to the Client. This stage may include multiple Quotation revisions as the Client requests clarifications or modifications. | The Sales Manager has all information needed to prepare a priced proposal. | The Client responds to the Quotation with a decision (acceptance, rejection, or request for negotiation). |
| **Negotiation** | Active back-and-forth discussion between Triangle Black and the Client regarding the Quotation terms, pricing, scope, or timeline. Negotiation is a normal and expected stage in the hospitality engineering market in Egypt, where clients typically expect to discuss pricing, request value engineering options, or propose alternative approaches. The Sales Manager manages the negotiation within the margin protection rules defined in the business rules document. | The Client responds to the Quotation with counter-terms, requests for changes, or a request to discuss. | The negotiation concludes with either Client acceptance (Won) or Client rejection or withdrawal (Lost). |
| **Won** | The Client has accepted the Quotation and the engagement has been converted into a signed Contract. The Opportunity lifecycle ends with the creation of a Project record in the Project Context. This is a terminal status -- Won Opportunities are archived for historical analysis and pipeline metrics. | The Client formally accepts the Quotation (signed acceptance, purchase order, or contract execution). | Terminal. The Opportunity is closed-won and a Project is created from the Contract. |
| **Lost** | The Client has declined the Quotation, selected a competitor, or otherwise decided not to proceed with the engagement. Lost Opportunities require a documented loss reason (price, competitor, timeline, budget, no decision, or other) for pipeline analytics and sales process improvement. | The Client formally rejects the Quotation, selects a competitor, or becomes unresponsive for an extended period. | Terminal. The Opportunity is closed-lost and retained for analytics. |

---

### 4.3 Project Status

| Status | Definition | Entry Condition | Exit Condition |
|--------|-----------|----------------|----------------|
| **Planning** | The Project has been created from an accepted Quotation and signed Contract, but physical execution has not yet begun. During the Planning status, the Project Manager defines the Milestone structure, creates Tasks and Work Orders, submits initial Material Requests, secures required permits or approvals, and coordinates with the client-side Chief Engineer on site access, logistics, and scheduling. Procurement activities are initiated during this phase to ensure materials and Equipment are available when execution begins. | A Project record is created from a signed Contract and accepted Quotation. | All initial planning activities are complete, materials are procured or in transit, site access is confirmed, and the Project Manager authorizes the start of physical work. |
| **In Progress** | Physical engineering work is actively being performed at the Property. This is the primary execution status during which Site Engineers, Field Technicians, and subcontractors are on-site performing the work defined in the SOW. Work Orders are being executed, progress is being tracked, Materials are being consumed, and Milestones are being completed. The Project remains In Progress for the majority of its duration. | The Project Manager transitions the Project from Planning after confirming readiness (materials, access, permits, team allocation). | All Milestones are completed, all Snag Items are resolved, and the Handover process is initiated. |
| **On Hold** | Project execution has been temporarily suspended due to factors outside Triangle Black's direct control. Common reasons for On Hold status in the hospitality engineering market include: client-requested delays (often due to seasonal occupancy constraints or internal client budget cycles), pending client decisions on Variation Orders, material supply delays (waiting for supplier deliveries, customs clearance, or imported equipment), force majeure events, or regulatory delays (awaiting permits or inspections). While On Hold, no physical work is performed, but the Project remains active in the system with a documented reason for the hold and an expected resumption date. | The Project Manager or CEO determines that execution cannot continue and documents the reason. | The hold reason is resolved (materials arrive, client decides, permit is granted, season changes) and the Project Manager authorizes resumption to In Progress. |
| **Completed** | All Project work has been executed, all Snag Items have been resolved and verified, all Deliverables have been submitted and accepted, and the formal Handover process has been completed with the client-side Chief Engineer and General Manager signing the Handover Certificate. The Completed status indicates that Triangle Black has fulfilled all contractual obligations and the Project transitions to the warranty (Defects Liability Period) phase. | The Handover Certificate is signed by both Triangle Black and the Client. | Terminal for active project management. The Project enters a passive warranty monitoring phase. |
| **Cancelled** | The Project has been terminated before completion by either Triangle Black or the Client. Cancellation may occur due to client insolvency, fundamental contract disputes, force majeure, or mutual agreement to abandon the work. Cancelled Projects require a documented cancellation reason, a financial settlement assessment (what costs have been incurred, what payments are owed), and an archival of all project documentation. | Either party issues a formal cancellation notice, or both parties agree to terminate the Project. | Terminal. The Project is closed-cancelled and all financial and contractual matters are resolved. |

---

### 4.4 Quotation Status

| Status | Definition | Entry Condition | Exit Condition |
|--------|-----------|----------------|----------------|
| **Draft** | The Quotation is being prepared by the Sales Manager. The BOQ may be partially complete, supplier pricing may still be pending, and the margin has not been finalized. The Draft status means the Quotation is not ready for review or client delivery. Only the creating Sales Manager and users with higher access can view Draft Quotations. | The Sales Manager creates a new Quotation record linked to an Opportunity and begins building the BOQ. | The Sales Manager finalizes the BOQ, sets the margin, and submits the Quotation for internal review. |
| **Under Review** | The Quotation has been submitted by the Sales Manager for internal review and Approval. The reviewer (typically the CEO or a designated manager) checks the BOQ for accuracy, verifies that margin meets or exceeds the minimum threshold, confirms that supplier pricing is current, and ensures that the scope description aligns with the Client's RFQ and the Opportunity assessment. | The Sales Manager submits the completed Draft Quotation for Approval. | The reviewer either Approves the Quotation (moves to Approved) or returns it to the Sales Manager with requested changes (moves back to Draft). |
| **Approved** | The Quotation has been reviewed and formally approved by the authorized approver. The margin meets the minimum threshold (or a below-threshold exception has been explicitly approved), the BOQ is accurate, and the document is ready to be delivered to the Client. An approval event is recorded with the approver's identity, timestamp, and any conditions. | The authorized approver confirms that the Quotation meets all requirements and grants Approval. | The Sales Manager generates the client-facing Quotation document (typically a PDF) and sends it to the Client, moving the status to Sent. |
| **Sent** | The approved Quotation has been delivered to the Client through the appropriate channel (email, Client Portal, or in-person presentation). The Quotation has a defined validity period (typically 30 to 90 days in the hospitality engineering market) during which the pricing and terms are binding for Triangle Black. The Sent status initiates the countdown to expiration. | The Sales Manager transmits the approved Quotation document to the Client. | The Client responds with Acceptance, Rejection, or Negotiation request, or the validity period expires without response. |
| **Accepted** | The Client has formally accepted the Quotation, agreeing to the scope, pricing, and terms as presented (or as modified through a negotiated revision). Acceptance typically requires a signed document, a purchase order from the Client, or a formal email confirmation. The Accepted status is the trigger for Contract creation and Project initiation. | The Client provides formal acceptance of the Quotation within the validity period. | Terminal. A Contract is created, and a Project is initiated from the Contract. |
| **Rejected** | The Client has formally declined the Quotation. Rejected Quotations are retained with a documented rejection reason for sales analytics and future reference. The rejection reason may inform revised Quotations for the same Opportunity (if the Client is open to renegotiation) or close the Opportunity as Lost. | The Client formally declines the Quotation. | Terminal for this Quotation version. The Sales Manager may create a new Quotation version for the same Opportunity or close the Opportunity. |
| **Expired** | The validity period of the Sent Quotation has lapsed without a Client response. Expired Quotations are no longer binding for Triangle Black and cannot be accepted by the Client without re-activation. If the Client expresses interest after expiration, the Sales Manager must create a new Quotation version with updated pricing (since supplier costs may have changed) and a new validity period. | The validity period of the Sent Quotation passes without Client Acceptance or Rejection. | Terminal for this Quotation version. The Sales Manager may create a new version or close the Opportunity. |

---

### 4.5 PO Status

| Status | Definition | Entry Condition | Exit Condition |
|--------|-----------|----------------|----------------|
| **Draft** | The Purchase Order is being prepared by the Procurement Manager. Line items, quantities, prices, delivery terms, and payment conditions are being entered based on the approved Material Request and supplier quotation. The Draft PO has not been submitted for Approval and is not yet committed. | The Procurement Manager creates a new PO record linked to a Material Request and Supplier. | The Procurement Manager finalizes all line items and submits the PO for Approval. |
| **Approved** | The Purchase Order has been reviewed and formally approved by the authorized approver (Procurement Manager for standard-value POs, CEO for high-value POs). The Approved PO represents a committed purchase: the quantities, prices, and terms are locked, and Triangle Black is contractually obligated to pay upon delivery as specified. | The authorized approver confirms the PO meets all requirements and grants Approval. | The Procurement Manager transmits the PO to the Supplier via the appropriate channel (email, portal, or in-person). |
| **Sent** | The approved Purchase Order has been transmitted to the Supplier. The Supplier has acknowledged receipt (or a reasonable time has passed since transmission). The Sent status initiates the delivery tracking process. Triangle Black now awaits the Supplier's confirmation of the delivery schedule and the actual delivery of goods. | The Procurement Manager sends the approved PO to the Supplier and records the transmission. | The Supplier delivers goods to the specified location, triggering the creation of a Goods Received Note. |
| **Partially Received** | Some but not all line items on the PO have been delivered and confirmed through a Goods Received Note. This status is common in hospitality engineering procurement where large orders may be fulfilled in multiple deliveries (for example, equipment delivered in stages as the project progresses). The PO remains active and the Procurement Manager continues to track outstanding deliveries. | A Goods Received Note is created confirming delivery of some but not all PO line items (or partial quantities of line items). | All remaining items are delivered and confirmed, moving the PO to Received. |
| **Received** | All line items on the PO have been delivered to the specified location and confirmed through Goods Received Notes. The physical procurement is complete. The PO now proceeds to financial reconciliation (three-way matching of PO, delivery records, and supplier invoice) before it can be Closed. | All PO line items are fully delivered and confirmed via Goods Received Notes. | The three-way match is completed (PO quantities and prices match delivery records and supplier invoice), all variances are resolved, and payment is authorized. |
| **Closed** | The Purchase Order is fully complete: all items have been delivered, the supplier invoice has been received, the three-way match has been verified, payment has been authorized or processed, and no further action is required. Closed POs are archived for audit and financial reporting purposes. | Three-way match is complete, payment is authorized, and no outstanding issues remain. | Terminal. The PO is archived and available for historical reporting and audit. |

---

## 5. Abbreviations and Acronyms

| Abbreviation | Full Form | Definition in Triangle Black Context |
|-------------|-----------|--------------------------------------|
| **AHU** | Air Handling Unit | A centralized unit in an HVAC system that conditions (heats, cools, humidifies, dehumidifies, filters) and circulates air throughout a building or zone. AHUs are a common procurement item and Quotation line item in Triangle Black's HVAC projects for hospitality properties. |
| **BMS** | Building Management System | A centralized computer-based control system that monitors and manages the mechanical, electrical, and plumbing systems in a building. In hospitality properties, the BMS integrates HVAC, lighting, fire safety, and energy management. Triangle Black may install, commission, or integrate with BMS as part of engineering projects. |
| **BOQ** | Bill of Quantities | A detailed, itemized document listing all materials, equipment, labor, and services required for a project, with quantities, unit costs, and extended totals. The BOQ is the cost foundation for Quotation preparation. |
| **CAGR** | Compound Annual Growth Rate | A financial metric used to measure the mean annual growth rate of Triangle Black's revenue, client base, or market size over a specified time period, accounting for the effect of compounding. Used in strategic planning and investor communications. |
| **CLV** | Client Lifetime Value | The total estimated revenue that Triangle Black expects to earn from a Client over the entire duration of the commercial relationship. CLV accounts for initial project revenue, recurring maintenance revenue, and the probability of additional projects through referrals and expansions. |
| **CRM** | Customer Relationship Management | The business practice and software capability for managing all interactions with current and prospective Clients. In Triangle Black's context, CRM encompasses Lead tracking, Opportunity management, Account and Contact management, and pipeline analytics within the Sales Context. |
| **FCU** | Fan Coil Unit | A type of HVAC terminal unit consisting of a heating or cooling heat exchanger and a fan, typically installed in individual hotel rooms or zones to provide localized temperature control. FCUs are connected to a central chiller or boiler plant and are among the most frequently replaced components in hotel HVAC systems. |
| **HVAC** | Heating, Ventilation, and Air Conditioning | The collective term for the systems that provide thermal comfort and indoor air quality in buildings. HVAC is the single largest engineering discipline in Triangle Black's service portfolio, encompassing chillers, AHUs, FCUs, VRF systems, cooling towers, ductwork, piping, and control systems. |
| **MEA** | Middle East and Africa | The geographic region that defines Triangle Black's current and target market beyond Egypt. The MEA hospitality market represents significant growth potential for Triangle Black's operational engineering partnership model. |
| **MRR** | Monthly Recurring Revenue | The predictable, recurring portion of Triangle Black's revenue generated from ongoing maintenance contracts, service agreements, and retainers with hospitality Clients. MRR is a key metric for assessing business stability and the effectiveness of the partnership model. |
| **PM** | Project Manager | The Triangle Black team member responsible for end-to-end Project execution, from contract conversion through milestone delivery to client Handover. The PM is the primary user of the Project Context in TBOS. |
| **PO** | Purchase Order | The formal, approved document issued by Triangle Black to a Supplier authorizing the purchase of specific materials, equipment, or services at agreed prices, quantities, and terms. The PO is the procurement commitment document. |
| **RFQ** | Request for Quotation | A formal request soliciting priced proposals. A Client RFQ is received from a hotel Client asking Triangle Black to quote for engineering work. A Supplier RFQ is issued by Triangle Black to suppliers asking for pricing on materials or equipment. |
| **SOW** | Scope of Work | The comprehensive written description of all engineering services, activities, materials, equipment, and Deliverables that Triangle Black is contractually obligated to provide under a Project. The SOW defines the boundaries of the engagement. |
| **SLA** | Service Level Agreement | A defined set of performance standards and response time commitments that Triangle Black guarantees to its Clients, typically as part of maintenance or service contracts. SLAs may cover response times for emergency repairs, completion times for planned maintenance, and uptime targets for critical systems. |
| **TBOS** | Triangle Black Operating System | The proprietary digital platform being built by Triangle Black to digitize, standardize, and optimize all core business operations including sales, quotation, project execution, procurement, client communication, and executive intelligence. TBOS is the software expression of Triangle Black's domain model. |
| **VRF** | Variable Refrigerant Flow | A type of HVAC system that uses refrigerant as the cooling and heating medium and can vary the flow of refrigerant to multiple indoor units independently. VRF systems are increasingly specified in hospitality projects in Egypt due to their energy efficiency and zoning flexibility. |
| **VO** | Variation Order | A formal, documented change to the Scope of Work, timeline, budget, or specifications of an active Project, agreed upon by both Triangle Black and the Client. VOs are an expected part of hospitality engineering projects where site conditions often differ from initial assessments. |

---

## 6. Term Distinction Matrix

This matrix provides a quick reference for distinguishing between commonly confused terms in the Triangle Black domain. Each row identifies a pair or group of terms that are related but have distinct meanings.

| Term A | Term B | Key Distinction |
|--------|--------|----------------|
| Account | Property | An Account is the parent organization (e.g., Hilton Worldwide). A Property is a specific hotel location (e.g., Hilton Sharm El Sheikh) under that Account. |
| Account | Client | An Account is the system record modeling the commercial relationship. Client is the business-facing term for the partnership counterpart. |
| Lead | Opportunity | A Lead is an unqualified prospect. An Opportunity is a qualified prospect with a defined engineering need and estimated value. |
| Quotation | Contract | A Quotation is a proposal that may become a Contract. A Contract is the legally binding agreement resulting from Quotation acceptance. |
| Quotation | BOQ | A BOQ is the internal cost document (items, quantities, costs). A Quotation is the client-facing proposal built from the BOQ with margin applied. |
| Client RFQ | Supplier RFQ | A Client RFQ comes into Triangle Black from a hotel. A Supplier RFQ goes out from Triangle Black to suppliers. |
| PO | Material Request | A Material Request is an internal requisition for materials. A PO is the formal order sent to a Supplier to fulfill that request. |
| PO | Client Invoice | A PO is sent by Triangle Black to a Supplier (to buy). A Client Invoice is sent by Triangle Black to a Client (to get paid). |
| VO | Snag Item | A VO is a change to project scope (adds or modifies work). A Snag Item is a defect in work that was already in scope. |
| Milestone | Deliverable | A Milestone is a checkpoint with a date and acceptance criteria. A Deliverable is a specific output that must be completed to satisfy the Milestone. |
| Work Order | Task | A Task is a planned work item in the project plan. A Work Order is the executable instruction directed to a specific person to perform that Task. |
| Equipment | Material | Equipment refers to machinery and systems (chillers, AHUs, pumps). Materials refers to consumable construction inputs (cables, pipes, fittings, insulation). |
| Margin | Markup | Margin is profit as a percentage of price. Markup is profit as a percentage of cost. A 30% markup yields approximately 23% margin. |
| Handover | Completion | Handover is the formal transfer process including documentation and sign-off. Completion is the resulting project status after successful Handover. |
| Chief Engineer (TB) | Chief Engineer (Client) | The Triangle Black Chief Engineer would be a senior technical role within Triangle Black. The client-side Chief Engineer is the hotel's own engineering head. In daily usage, "Chief Engineer" without qualification refers to the client-side role. |
| Supplier | Vendor | In the Triangle Black domain model, Supplier is the formal entity name. Vendor is an informal synonym that should not appear in system artifacts, API contracts, or formal documentation. |

---

## 7. Language Governance

### 7.1 Authority

This document is the authoritative source for all terminology used within the Triangle Black domain. The Domain Expert (CTO) owns this document and is responsible for resolving terminology disputes, approving new term additions, and ensuring consistency across all other documentation and system artifacts.

### 7.2 Extension Process

When a new term is needed that is not defined in this document, the following process applies:

1. The requester proposes the new term with a clear definition, bounded context assignment, and usage example.
2. The Domain Expert reviews the proposal for consistency with existing terms and the domain model.
3. If the term is approved, it is added to this document and all relevant bounded context specifications are updated.
4. If the term is rejected, an existing term is identified that covers the concept, or the concept is deemed outside the domain.

### 7.3 Consistency Rules

1. Every term used in user stories, acceptance criteria, API specifications, database schemas, and UI labels must match a term defined in this document.
2. When a term has multiple common usages in the industry, only the definition in this document applies within the Triangle Black ecosystem.
3. Abbreviations and acronyms must be used consistently as defined in Section 5. Full forms must be used on first occurrence in any document; abbreviations may be used thereafter.
4. Status values must be used exactly as defined in Section 4. No custom or ad-hoc status values are permitted in the system without a formal amendment to this document.

### 7.4 Cross-Reference to Other Documents

This Ubiquitous Language is a foundational DDD artifact that supports and is supported by the following documents in the Triangle Black documentation set:

- **04-BUSINESS-CAPABILITY-MAP** -- Defines the capabilities that bounded contexts serve.
- **05-OPERATIONAL-WORKFLOWS** -- Uses Ubiquitous Language terms in workflow step definitions.
- **08-BUSINESS-RULES** -- References Ubiquitous Language terms in rule definitions and constraints.
- **10-DOMAIN-DRIVEN-DESIGN** -- Maps bounded contexts, aggregates, and entities using Ubiquitous Language terms.
- **12-BACKEND-ARCHITECTURE** -- Names modules, APIs, and database tables using Ubiquitous Language terms.
- **13-DATABASE-ARCHITECTURE** -- Names tables, columns, and relationships using Ubiquitous Language terms.