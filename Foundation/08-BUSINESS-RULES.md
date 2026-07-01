# Business Rules

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | Domain Expert / CTO |
| Status | Active |
| Classification | Domain Rules and Constraints |
| Created | 2025 |
| Last Updated | 2025 |
| Distribution | Triangle Black Internal, Development Team, QA Team, AI Training Corpus |

---

## 1. Purpose

### 1.1 What Business Rules Are

Business rules are the inviolable constraints that govern how Triangle Black operates as an Operational Engineering Partner for the hospitality industry in Egypt and the Middle East. A business rule is a statement that defines or constrains some aspect of the business. It is intended to assert business structure, or to control or influence the behavior of the business. Business rules are not process descriptions -- they do not tell someone how to perform a task. Instead, they define what must be true at all times, regardless of the process followed.

### 1.2 Business Rules vs. Business Processes

The distinction between business rules and business processes is fundamental to the design of Triangle Black's operating system. A business process describes a sequence of steps, decisions, and handoffs that produce a specific outcome. For example, the quotation approval process describes who reviews a quotation, in what order, and what criteria they apply. A business rule, by contrast, is a constraint that must be satisfied at all times. For example, the margin floor rule states that no quotation may have a margin below 15% without CEO approval. This rule applies regardless of whether the quotation is created through the standard process, an expedited process, or a repeat-client shortcut. Rules survive process changes; processes change frequently as the organization matures and automates. Embedding rules in the system ensures that organizational learning is preserved even when processes are redesigned.

### 1.3 Enforcement Mechanisms

Every rule in this document is enforced through one or more of the following mechanisms. Code-level enforcement includes database constraints (CHECK constraints, NOT NULL constraints, unique constraints), application-level validation logic in the backend services, and frontend form validation that prevents invalid data entry. Workflow enforcement includes approval gates that block status transitions until conditions are met, automated notifications that escalate violations, and status machine constraints that prevent invalid state changes. Database-level enforcement includes row-level security policies, tenant isolation constraints, and trigger-based audit logging. The enforcement mechanism for each rule is explicitly documented, ensuring that the development team knows exactly how to implement each constraint. When a rule cannot be fully automated, the system must at minimum warn the user and create an audit record of the exception.

### 1.4 Rule Traceability

Every rule in this document satisfies three criteria. First, it is traceable to at least one business objective from the approved set: Generate Revenue, Reduce Operational Cost, Increase Client Trust, Improve Engineering Quality, Reduce Operational Risk, and Increase Execution Speed. Second, it is enforceable through system design, meaning it can be implemented as a database constraint, a workflow gate, a validation rule, or an approval requirement. Third, it is testable, meaning there exists a clear pass/fail condition that can be verified through automated or manual testing. The Rule Traceability Matrix in Section 8 of this document provides a consolidated view of every rule mapped to its business objective, bounded context, enforcement mechanism, and test coverage status.

### 1.5 Living Document

This document is a living artifact. As Triangle Black's business evolves and expands into new geographies, new service lines, and new client segments, new rules will be discovered and existing rules may be refined. Every rule change must go through the same review and approval process as any other domain model change, because business rules are part of the domain model itself. Rule changes must be communicated to the development team, reflected in automated tests, and documented in release notes.

---

## 2. Sales and Commercial Rules

### BR-SALES-001: Lead Response Time (4 Hours)

**Rule Statement:** Every new lead must receive initial contact from a Triangle Black representative within 4 business hours of creation in the CRM system. The clock starts at the moment the lead record is created, and the rule is satisfied when a contact activity (call, email, WhatsApp message, or in-person visit) is logged against the lead with a timestamp.

**Business Objective:** Generate Revenue, Increase Client Trust

**Rationale:** In the hospitality engineering market, the hotel's problem is urgent when they reach out. A chiller failure in peak summer season, a kitchen renovation deadline tied to a reopening date, or a fire safety compliance audit with a regulatory deadline creates immediate time pressure. A delayed response from Triangle Black signals unreliability and gives the client a reason to contact a competitor who may respond faster. Industry research consistently demonstrates that response time is the single strongest predictor of conversion for B2B service businesses, with response within the first hour dramatically outperforming response within the first day. In the Egypt and Middle East hospitality market, where Triangle Black is building its reputation as an Operational Engineering Partner, fast response is a competitive advantage that compensates for lower brand recognition compared to established multinational contractors. Every hour of delay reduces the probability of conversion because the client's urgency drives them toward the first responsive partner. The 4-hour window balances the practical reality of a lean sales team with the commercial imperative to demonstrate responsiveness.

**Enforcement Mechanism:** The CRM system records the lead creation timestamp and the timestamp of the first logged contact activity. A background scheduled job runs every 30 minutes and evaluates all new leads that have not yet received initial contact. At 2 hours elapsed, a warning notification is sent to the assigned salesperson via the in-app notification system and email. At 4 hours elapsed, an escalation notification is sent to the Sales Manager with the lead details and the name of the assigned salesperson. At 8 hours elapsed, the lead is flagged as "At Risk" in the sales dashboard with a red indicator, and the CEO receives a summary notification. The lead response time metric is included in the Sales Manager's weekly KPI dashboard. Leads received outside business hours (before 8:00 AM or after 6:00 PM Egypt time, or on weekends and Egyptian public holidays) have a response deadline of the next business day at 12:00 PM noon.

---

### BR-SALES-002: Quotation Validity Period (30 Days)

**Rule Statement:** All quotations issued by Triangle Black are valid for 30 calendar days from the date of issue. After 30 days, the quotation automatically transitions to "Expired" status and cannot be accepted by the client or used as the basis for a contract without a revised quotation being issued with updated pricing and terms.

**Business Objective:** Reduce Operational Risk, Generate Revenue

**Rationale:** Material and equipment prices in the Egyptian hospitality engineering market are subject to significant and unpredictable fluctuation. The Egyptian pound's exchange rate against the US dollar and euro directly impacts the cost of imported equipment such as HVAC chillers, kitchen appliances from European manufacturers, and fire safety systems. Import duty changes by the Egyptian government can alter material costs overnight. Supplier pricing adjustments, particularly from international manufacturers with annual price revision cycles, add further unpredictability. A quotation that remains valid beyond 30 days may result in Triangle Black committing to deliver at a price that no longer covers its costs, directly eroding margin or creating a loss-making project. The 30-day period balances the need for client flexibility (hotels often require time to review quotations internally, obtain ownership or management company approval, and align with capital expenditure budgets) with the need for price protection. This rule protects Triangle Black from margin erosion caused by market price movements during extended client decision cycles, and it creates a natural urgency that encourages clients to make timely decisions.

**Enforcement Mechanism:** The quotation entity stores the issue date as an immutable field. The system calculates the expiry date as issue date plus 30 calendar days. At 7 days before expiry, the system sends an automated reminder notification to the assigned salesperson with a prompt to follow up with the client. At 3 days before expiry, a second reminder is sent. On the expiry date, a background scheduled job runs at midnight Egypt time and automatically transitions the quotation status from any active state to "Expired." The system prevents any status transition from "Expired" back to an active state. If the client wishes to proceed with an expired quotation, the salesperson must create a new quotation version with updated pricing, which restarts the 30-day validity period. The new version retains a reference to the expired version for continuity. There are no exceptions to this rule; extended validity always requires a new quotation version.

---

### BR-SALES-003: Margin Floor (15% Minimum Without CEO Approval)

**Rule Statement:** No quotation may be issued to a client with a gross margin below 15% without explicit, documented CEO approval. Gross margin is calculated as (total selling price minus total estimated cost) divided by total selling price, expressed as a percentage. The total estimated cost includes materials, labor, subcontractor costs, overhead allocation, and any other direct project costs.

**Business Objective:** Generate Revenue, Reduce Operational Risk

**Rationale:** Triangle Black operates in the Egypt and Middle East hospitality engineering market where price competition from unqualified contractors, informal suppliers, and cash-based operators is intense and constant. There is persistent pressure from clients and competitors to reduce prices to win business. However, margins below 15% do not adequately cover Triangle Black's full cost structure, which includes team salaries and benefits, platform development and maintenance costs, office and operational expenses, warranty reserves for post-handover claims, risk provision for unforeseen site conditions (particularly common in older hotel properties), and a reasonable profit margin that funds growth and reinvestment. Accepting low-margin work creates a false economy: the top-line revenue appears attractive, but the actual contribution to the business after all costs is negative or negligible, consuming working capital and operational capacity that could be deployed on profitable work. Low-margin projects consume the same project management attention, engineering effort, and procurement resources as high-margin projects, creating a direct opportunity cost. The 15% floor is a minimum viability threshold that ensures every project Triangle Black delivers contributes positively to the company's financial health and long-term sustainability.

**Enforcement Mechanism:** When a salesperson submits a quotation for internal approval, the system automatically calculates the gross margin for the entire quotation and displays it prominently on the approval screen. The system also calculates and displays margin for each major line item (materials, labor, subcontractors) to identify which cost category is driving margin pressure. If the overall quotation margin is at or above 15%, the quotation proceeds through the standard approval workflow. If the margin falls below 15%, the system blocks the submission and presents the user with two options: adjust the quotation (increase selling price, reduce cost through alternative sourcing, or reduce scope) to achieve the 15% floor, or submit a margin exception request directly to the CEO. The CEO's approval is recorded as a formal approval event with a mandatory comment field requiring documented justification. All margin exceptions are aggregated in a monthly report reviewed by the CEO and CFO to analyze patterns and determine whether the floor is set correctly or whether structural market changes require adjustment.

---

### BR-SALES-004: Client Credit Verification Required Before Project Commencement

**Rule Statement:** No project may commence execution (transition from "Planning" to "In Progress" status) and no contract may be activated without verified client creditworthiness documented in the system. The credit verification must confirm the client's ability and willingness to pay, and agreed payment terms must be documented in the contract before activation.

**Business Objective:** Reduce Operational Risk, Increase Client Trust

**Rationale:** Unpaid contracts and late payments represent the most significant financial risk in Triangle Black's business model. In the hospitality engineering market across Egypt and the Middle East, delayed or non-payment is a persistent problem, particularly with independent hotel properties, owner-operated resorts, and real estate developers who may experience cash flow difficulties due to seasonal occupancy fluctuations, tourism disruptions, or construction financing challenges. Performing engineering work without verified payment capability exposes Triangle Black to the risk of funding the client's project from its own working capital, which can create severe cash flow stress that threatens the company's ability to pay its own suppliers and team. Credit verification before contract activation ensures that Triangle Black only commits resources -- materials purchased from suppliers, engineering hours invested, subcontractor costs incurred -- to clients who have demonstrated the financial capacity and institutional willingness to pay. Agreed payment terms in the contract create a clear, enforceable framework that supports Triangle Black's cash flow planning, reduces payment disputes, and establishes professional expectations from the outset of the relationship.

**Enforcement Mechanism:** The contract activation workflow includes a mandatory credit verification step that cannot be bypassed. The system requires the salesperson or Financial Controller to confirm that credit verification has been performed by selecting from a predefined list of verification methods: trade references from at least two suppliers, bank reference, review of the client's audited financial statements, documented payment history with Triangle Black, or credit agency report. The selected method and the verification result (approved, conditional, or declined) are recorded against the client record with a timestamp and the name of the person who performed the verification. The system also requires that payment terms (milestone percentages, due dates, and accepted payment methods) are defined in the contract before the contract can transition from "Draft" or "Under Negotiation" to "Active" status. Contracts without completed credit verification and defined payment terms are blocked from activation. For projects commissioned by major international hotel brands with established creditworthiness (Marriott, Hilton, Accor, Four Seasons, IHG, Hyatt), a simplified "Brand Credit Waiver" process is available, where the brand's standard payment terms are accepted as sufficient evidence of creditworthiness.

---

### BR-SALES-005: Quotation Version Control (Immutable History)

**Rule Statement:** Every revision to a quotation creates a new, immutable version with an incremented version number. All previous versions are preserved in the system in their original, unmodified form and are marked as "Superseded." Only the latest non-superseded version may be transmitted to the client. No version, once superseded, may be edited, deleted, or restored to active status.

**Business Objective:** Increase Client Trust, Reduce Operational Risk

**Rationale:** Disputes about what was quoted, at what price, and with what scope of work are among the most common, most damaging, and most time-consuming commercial disagreements in the engineering services industry. When a quotation is revised multiple times during a negotiation period (which is typical in hospitality projects where specifications change, budgets are adjusted, and management companies provide feedback), and the parties do not have a clear, authoritative record of which version was agreed, the result is scope ambiguity, pricing disputes, and a breakdown of trust between Triangle Black and the client. These disputes consume management time, delay project commencement, and can result in lost revenue or margin erosion. Immutable version history eliminates this risk entirely by creating a complete, timestamped, tamper-proof record of every quotation iteration. If a dispute arises about what was quoted, the version history provides the definitive answer. This rule also supports internal audit requirements, external regulatory compliance, and the ability to analyze pricing evolution over time for strategic decision-making. The principle is simple: once a quotation version exists in the system, it becomes a permanent business record.

**Enforcement Mechanism:** The quotation entity implements an append-only versioning system where each revision creates a new database record with an incremented version number (V1, V2, V3, and so on) and a reference to the previous version. When a revision is saved, the previous version's status is automatically set to "Superseded" by a database trigger, and all content fields on the superseded version are marked as read-only at the application level. The system generates a version comparison view that highlights the differences (additions, deletions, price changes, scope changes) between consecutive versions. Only quotations in "Approved" or "Sent" status that are not marked as "Superseded" may be transmitted to the client through the system's send functionality. The system prevents any modification to a superseded version at both the application layer (validation logic) and the database layer (read-only flag check). Typographical corrections, clarifications, or any other changes to a superseded version must be made by creating a new version. There are no exceptions to this rule.

---

## 3. Project Execution Rules

### BR-PROJ-001: Project Must Have Approved Contract

**Rule Statement:** No project may be created in the project management system without a reference to an approved, signed contract. The project may be created in "Planning" status with a contract in "Under Negotiation" status for advance preparation, but the project cannot transition from "Planning" to "In Progress" until the referenced contract is in "Active" (signed and approved) status.

**Business Objective:** Reduce Operational Risk, Generate Revenue

**Rationale:** Working without a signed contract is the single largest commercial risk in Triangle Black's business model. Without a signed contract, there is no legal obligation for the client to pay for work performed, no defined scope of work to protect Triangle Black against scope disputes and scope creep, no agreed timeline to protect against unreasonable client demands for acceleration, no payment terms to protect cash flow and working capital, and no dispute resolution mechanism to govern disagreements. Projects created without contracts represent work performed on trust alone, and while trust is valuable in business relationships, trust does not protect against commercial disputes, ownership changes, management company transitions, or financial difficulties at the client organization. In the hospitality industry, management companies change frequently, hotel ownership structures are complex, and capital expenditure approvals involve multiple stakeholders. A signed contract ensures that Triangle Black's commercial rights survive any changes at the client organization. This rule ensures that the company never commits operational resources to a project without the legal and commercial protections of a signed, active contract.

**Enforcement Mechanism:** The project creation form requires a contract reference field that is validated against the contract registry. The system validates that the referenced contract exists and checks its current status. If the contract is in "Active" status, the project may be created in any status. If the contract is in "Draft," "Under Negotiation," or "Awaiting Signature" status, the project may only be created in "Planning" status, allowing the team to begin advance preparation (site surveys, procurement planning, resource scheduling) without committing to execution. The status transition from "Planning" to "In Progress" is gated by a workflow condition that checks the contract status; if the contract is not "Active," the transition is blocked with a clear error message directing the user to complete the contract approval process first. A background scheduled job monitors all projects in "Planning" status and sends an alert to the Project Manager and Sales Manager if the associated contract has not been activated within 14 days of project creation, preventing indefinite planning phases. Internal projects (platform development, office improvements, training) are tracked under a separate project category that does not require a client contract.

---

### BR-PROJ-002: Milestone-Based Progress (Minimum 3 Milestones)

**Rule Statement:** Every project must have at least three defined milestones with clear deliverables, acceptance criteria, and target dates before the project can transition from "Planning" to "In Progress" status. Each milestone must specify the deliverable, the acceptance criteria by which completion will be verified, and the target completion date.

**Business Objective:** Increase Execution Speed, Increase Client Trust

**Rationale:** Projects without defined milestones lack structure, visibility, and accountability. Without milestones, the project manager and the client have no intermediate checkpoints to assess whether the project is on track, to identify emerging issues early, or to make course corrections before problems compound. The absence of milestones leads to projects that remain in "in progress" status for extended periods without clear evidence of advancement, which causes client anxiety, team frustration, and late discovery of problems that could have been addressed much earlier and at much lower cost. Milestones serve three critical functions in Triangle Black's project delivery model. First, they provide a framework for progress-based billing, linking payment milestones to demonstrated, verified achievement rather than to time elapsed. Second, they enable early issue detection: if a milestone is missed or at risk, the cause can be investigated immediately rather than discovered at project completion. Third, they create natural reporting points for client communication, ensuring the client receives structured, meaningful updates rather than vague assurances. The minimum of three milestones ensures at least a beginning phase (kickoff, mobilization, procurement), a middle phase (major work completion, installation, snag identification), and an end phase (commissioning, testing, handover).

**Enforcement Mechanism:** The project creation and editing form requires at least three milestones to be defined before the status transition from "Planning" to "In Progress" is permitted. Each milestone record requires four mandatory fields: milestone name, description of the associated deliverable, acceptance criteria (the specific conditions by which the client or project manager will verify that the deliverable is complete), and target date. The system validates the count of milestones and the completeness of required fields at the point of status transition. If fewer than three milestones exist, or if any milestone is missing required fields, the transition is blocked with a specific error message. Milestone progress is tracked on the project dashboard with a visual timeline, and milestone status is included in all automated client progress reports. For very small projects (total value under EGP 50,000), the milestones may be simplified (for example, "Kickoff and Procurement," "Work Complete," "Handover") but the three-milestone minimum is absolute and cannot be reduced or waived.

---

### BR-PROJ-003: Variation Order Required for Scope Changes

**Rule Statement:** Any change to the original scope of work, project timeline, or project pricing that was not included in the approved contract and scope of work documentation requires a formal Variation Order (VO). The VO must be approved by both Triangle Black management (at the appropriate authority level based on the financial impact) and the client before any additional work related to the change commences.

**Business Objective:** Generate Revenue, Reduce Operational Risk

**Rationale:** Scope creep is the primary cause of project margin erosion and client disputes in the engineering services industry, and the hospitality engineering sector is no exception. Scope creep occurs when additional work is performed without formal documentation and commercial agreement, typically because the project team wants to be responsive to the client's requests, because the change seems too small to warrant formal documentation, or because the team does not want to appear bureaucratic. However, these small, undocumented additions accumulate rapidly: an additional outlet here, a modified duct route there, a specification upgrade on a specific item, and suddenly the project has consumed 15 to 25 percent more resources than budgeted, with no corresponding increase in revenue to compensate for the additional cost. Formal Variation Orders ensure that every change, regardless of size, is documented with a clear description, costed accurately, approved through the proper authority chain, and commercially recognized in the project's financial records. The VO process protects Triangle Black by ensuring it is paid for every hour of work and every unit of material consumed. It also protects the client by ensuring they understand and formally approve the cost and timeline impact of every change they request, preventing surprise charges at project completion.

**Enforcement Mechanism:** The project management module includes a dedicated Variation Order workflow. When a scope change is identified (whether initiated by the client, by the project team during execution, or by a site condition discovery), a VO record is created containing: description of the proposed change, reason for the change, impact assessment covering scope, timeline, and cost, and a proposed resolution. The VO follows an approval workflow: the Project Manager reviews and endorses, the appropriate management level approves based on the financial impact threshold, and the client reviews and signs. The system tracks VO status through its lifecycle (Draft, Submitted, Approved, Rejected, Implemented). The system prevents project cost or timeline updates from being applied to the project baseline until the associated VO is in "Approved" status. A project variance report is automatically generated that compares the original contract value and timeline with the current value and timeline including all approved VOs, providing real-time visibility into the cumulative impact of changes on project commercial performance.

---

### BR-PROJ-004: Snag List Resolution Before Handover

**Rule Statement:** No project may be marked as "Completed" and no handover process may be initiated until all snag list items associated with the project are resolved and verified. The handover workflow is blocked if any snag item remains in "Open" or "In Progress" status, unless the client has explicitly agreed in writing to defer specific low-severity items with a documented remediation schedule.

**Business Objective:** Increase Client Trust, Improve Engineering Quality

**Rationale:** Handing over a project with unresolved snag items fundamentally undermines Triangle Black's value proposition as a quality-focused Operational Engineering Partner. From the client's perspective, a project with open snags is not finished, regardless of what the contract milestones say or what percentage of the work has been completed. Open snags signal that Triangle Black's quality standards are insufficient, that the company is willing to walk away from incomplete work, and that the client must now spend their own operational resources to resolve issues that should have been addressed before handover. This creates resentment, reduces trust, and directly damages the long-term relationship that Triangle Black depends on for repeat business and referrals. From Triangle Black's perspective, open snags at handover create dangerous warranty ambiguity. If the client later reports a defect or failure, Triangle Black cannot reliably determine whether the defect existed at handover (making it Triangle Black's warranty responsibility) or was caused by post-handover factors such as client staff misuse, environmental conditions, or third-party modifications (making it the client's responsibility). This ambiguity leads to disputes, warranty costs, and relationship damage. Resolving all snags before handover eliminates this ambiguity completely and demonstrates a commitment to quality that differentiates Triangle Black from competitors who rush to close out projects.

**Enforcement Mechanism:** The handover workflow includes a mandatory snag list status validation gate. When the Project Manager initiates the handover process, the system queries all snag items associated with the project and checks their status. If all snag items are in "Resolved" and "Verified" status, the handover proceeds. If any snag items remain in "Open" or "In Progress" status, the system blocks the handover and displays a detailed list of open items including their severity level, description, date created, and the assigned responsible person. The Project Manager must resolve all open items and obtain client verification before the handover can proceed. The only exception is for low-severity items (cosmetic blemishes, non-critical finish items) that the client agrees to defer. In this case, the client must provide written acceptance of the deferral, the deferred items must be documented in a "Post-Handover Remediation Schedule" with specific deadlines, and the exception must be recorded in the system with client sign-off captured electronically.

---

### BR-PROJ-005: Project Manager Assignment Required

**Rule Statement:** Every project must have a designated Project Manager assigned before the project can transition from "Planning" to "In Progress" status. The assigned Project Manager must be a Triangle Black employee with the appropriate authority level and must acknowledge the assignment by accepting the project in the system.

**Business Objective:** Improve Engineering Quality, Increase Execution Speed

**Rationale:** Projects without a clearly designated, accountable Project Manager inevitably suffer from poor coordination, missed deadlines, cost overruns, and client communication failures. The Project Manager is the single point of accountability for project delivery: they coordinate between engineering teams, procurement, suppliers, the client, and Triangle Black management. Without a designated Project Manager, no one is responsible for tracking milestones, managing risks, resolving issues, or communicating with the client, and these critical activities either do not happen or happen inconsistently. In the hospitality engineering context, where projects involve multiple engineering disciplines (HVAC, electrical, plumbing, fire safety, kitchen equipment), multiple suppliers, and hotel operational constraints (guest experience protection, noise limitations, working hour restrictions), the Project Manager's coordination role is even more critical. Requiring explicit assignment and acknowledgment ensures that the designated Project Manager is aware of their responsibility, has reviewed the project scope, and has the capacity to manage the project. It also prevents situations where a project is assigned to someone who is already overcommitted or unaware of the assignment.

**Enforcement Mechanism:** The project creation form includes a Project Manager assignment field that is populated from the list of qualified Triangle Black employees. The system validates that the assigned person has the required role (Project Manager or Senior Project Manager) and checks their current workload (number of active projects) against a configurable capacity threshold. If the person is at or above capacity, the system warns the user but does not block the assignment (capacity management is a management decision, not a hard system rule). The status transition from "Planning" to "In Progress" checks that a Project Manager is assigned and has accepted the assignment. The Project Manager receives a notification when assigned to a project and must click "Accept Assignment" in the system within 24 hours. If the assignment is not accepted within 24 hours, an escalation notification is sent to the Operations Manager. The Project Manager's name and contact information are included on all project-related documents, client communications, and progress reports generated by the system.

---

## 4. Procurement Rules

### BR-PROC-001: Minimum 3 Supplier Quotes (Above EGP 50,000)

**Rule Statement:** For any procurement action with a total value exceeding EGP 50,000, quotations must be obtained from at least three qualified suppliers before a Purchase Order may be issued. All quotations received must be recorded in the system with supplier name, quoted price, delivery terms, warranty terms, and validity period. The system must record the rationale for the selected supplier.

**Business Objective:** Reduce Operational Cost, Generate Revenue

**Rationale:** Competitive sourcing is the foundation of margin protection in Triangle Black's procurement activities. When a Project Manager or Procurement Manager sources materials or subcontractor services from a single supplier without comparison, there is no market reference point to determine whether the price is fair. Single-source procurement creates multiple risks: overpayment (the supplier has no competitive pressure to offer their best price, and may inflate margins knowing there is no competition), quality issues (the supplier knows they are the only option and may reduce quality or service levels), delivery risk (if the sole supplier fails to deliver on time, there is no backup), and ethical risk (single-source relationships can become opaque over time, creating opportunities for favoritism or corruption). The three-quote minimum ensures that Triangle Black always has a market reference point for pricing, enabling the procurement team to select the best value proposition rather than accepting whatever price is offered. "Best value" does not necessarily mean lowest price; it means the optimal combination of price, quality, delivery reliability, warranty coverage, and supplier responsiveness. The EGP 50,000 threshold balances the cost of the quotation process (time spent contacting suppliers, reviewing quotes, making comparisons) against the financial risk of overpayment. Below this threshold, the administrative cost of obtaining multiple quotes may exceed the savings achieved.

**Enforcement Mechanism:** The Purchase Order creation workflow includes a quote comparison step that is triggered when the PO total exceeds EGP 50,000. The system requires the user to enter or upload at least three supplier quotations before the PO can proceed to approval. Each quotation record requires: supplier name (selected from the qualified supplier registry), quoted unit price and total price, delivery terms (lead time and delivery location), warranty terms, and quotation validity period. The system displays a side-by-side comparison view of all quotations. The user must select the winning supplier and document the selection rationale from a predefined list (lowest total price, best quality for price, shortest delivery time, best warranty terms, best overall value, or other reason with a mandatory free-text explanation). POs at or below EGP 50,000 are exempt from the three-quote requirement but still require at least one quotation to be recorded for audit trail purposes.

---

### BR-PROC-002: Supplier Qualification Required

**Rule Statement:** No Purchase Order may be issued to a supplier who is not on the approved (qualified) supplier list. New suppliers must complete the supplier qualification process, including submission of company registration documents, trade license, tax registration, product quality certifications, and at least two trade references, before they may be added to the approved supplier list and receive Purchase Orders.

**Business Objective:** Improve Engineering Quality, Reduce Operational Risk

**Rationale:** Unqualified suppliers represent a significant risk to Triangle Black's project delivery quality and commercial performance. In the Egypt and Middle East market, the supplier landscape for hospitality engineering equipment and materials includes a wide range of entities, from authorized distributors of international brands with robust quality systems to small, informal traders with inconsistent product quality and unreliable delivery performance. Using an unqualified supplier can result in substandard materials being installed in client projects (leading to equipment failures, warranty claims, and damage to Triangle Black's reputation), delivery delays that cascade into project timeline overruns, counterfeit or non-genuine products that void manufacturer warranties, and financial risk if the supplier proves unable to fulfill the order after accepting payment. The supplier qualification process creates a baseline standard that every supplier must meet before Triangle Black commits client project resources to their products or services. It also creates a documented record of each supplier's credentials that supports due diligence for client audits and regulatory compliance.

**Enforcement Mechanism:** The Purchase Order creation form includes a supplier selection field that is populated exclusively from the approved supplier list. Suppliers not on the approved list do not appear in the selection dropdown and cannot be manually entered. When a new supplier needs to be added, a separate "Supplier Qualification" workflow is initiated. This workflow requires the supplier to provide: valid commercial registration, valid tax registration card, trade license, product quality certifications (ISO, CE, manufacturer authorization letters as applicable), and at least two trade references from other businesses in the engineering or hospitality sector. The Procurement Manager reviews the submitted documents, may conduct a site visit or request additional information, and approves or rejects the qualification. Approved suppliers are added to the approved supplier list with a qualification date and a review date (qualification is valid for 12 months and must be renewed annually). The system alerts the Procurement Manager 30 days before a supplier's qualification expires, prompting the renewal process.

---

### BR-PROC-003: Delivery Verification Required (Goods Received Note)

**Rule Statement:** All materials and equipment received from suppliers must be verified against the Purchase Order at the point of delivery. A Goods Received Note (GRN) must be completed in the system before the received items may be used in project execution or transferred to project inventory. The GRN must record the delivered quantity, condition, and any discrepancies against the PO.

**Business Objective:** Reduce Operational Cost, Improve Engineering Quality

**Rationale:** Receiving materials without verification against the Purchase Order is a common source of cost leakage and quality failures in construction and engineering projects. Discrepancies between what was ordered and what was delivered are frequent: incorrect quantities (too few or too many of an item), wrong specifications (a different model, capacity, or rating than ordered), damaged goods (items damaged in transit that may not be visible until unpacked), and missing documentation (warranty certificates, test reports, installation manuals). If these discrepancies are not identified and documented at the point of delivery, Triangle Black absorbs the cost and risk. The project team may install incorrect materials, leading to rework costs and delays. The supplier may dispute a claim about short delivery if it was not documented at the time of receipt. The project budget may be inflated by paying for items that were never received. The GRN process creates a formal checkpoint at which delivered goods are inspected, counted, and compared to the PO, ensuring that Triangle Black only pays for what was actually received in the correct specification and condition. This is particularly important in the hospitality engineering context, where equipment specifications are precise (chiller capacity, pump flow rates, cable sizing) and substitutions can have serious performance or safety implications.

**Enforcement Mechanism:** The inventory management module includes a Goods Received Note workflow. When a delivery arrives at the project site or warehouse, the receiving person (Project Manager, site supervisor, or warehouse clerk) creates a GRN in the system by referencing the associated Purchase Order. The GRN form requires: PO reference number, date and time of receipt, received quantity for each line item, condition assessment for each line item (acceptable, damaged, or rejected), and a free-text field for any discrepancies or observations. The system automatically compares the received quantities against the PO quantities and flags any discrepancies (short delivery, over delivery, or mismatched items). If items are rejected due to damage or wrong specification, the system automatically generates a "Return to Supplier" notification and updates the PO status. Materials cannot be allocated to a project or issued from inventory until a GRN has been completed for the associated delivery. The system generates a three-way match report (PO, GRN, and supplier invoice) to support payment processing and discrepancy resolution.

---

### BR-PROC-004: PO Budget Validation

**Rule Statement:** No Purchase Order may be issued if the PO total would cause the project's actual committed costs to exceed the approved project budget. The system must validate available budget before allowing PO approval and must block PO issuance if insufficient budget is available.

**Business Objective:** Reduce Operational Risk, Reduce Operational Cost

**Rationale:** Purchase Orders issued without budget validation are a primary mechanism through which projects exceed their approved budgets. When a Project Manager issues a PO without checking the remaining budget, and multiple POs are issued in parallel (which is common on large hospitality projects with many material categories and suppliers), the cumulative committed cost can silently exceed the budget without anyone noticing until the financial reports are generated at month-end. At that point, the overspend may be substantial and irreversible, as materials may have been ordered, suppliers may have begun manufacturing or shipping, and cancellation costs may apply. Budget overruns directly erode project margin and, in severe cases, can transform a profitable project into a loss. The PO budget validation rule ensures that every procurement commitment is checked against the remaining available budget at the moment of commitment, providing real-time budget visibility and preventing overspending before it occurs. This is especially important in the hospitality engineering context, where projects often involve significant imported equipment with long lead times, and budget commitments made today may not be financially visible for weeks or months until the materials arrive and invoices are processed.

**Enforcement Mechanism:** The PO creation and approval workflow includes a budget validation step that executes before the PO is submitted for approval. The system calculates the project's total committed costs (sum of all approved POs that have not yet been fully received and invoiced) plus the proposed PO total, and compares this against the approved project budget. If the total committed cost would remain within the approved budget, the PO proceeds to approval. If the total committed cost would exceed the approved budget, the system blocks the PO submission and displays a budget summary showing: approved budget, current committed costs, proposed PO amount, projected overage amount, and remaining budget (which will be a negative number). The Project Manager must then either reduce the PO amount (by adjusting quantities or specifications), obtain a budget increase through a Variation Order (if the overage is due to client-requested scope changes), or request a budget reallocation from management (if the overage is due to estimating errors). Budget increases through VOs follow the BR-PROJ-003 process. Budget reallocations require CEO approval and are recorded as a "Budget Revision" event on the project.

---

## 5. Client Portal Rules

### BR-PORTAL-001: Client Data Isolation (Never See Other Client Data)

**Rule Statement:** A client organization accessing the Triangle Black Client Portal must never be able to view, access, or infer the existence of any data belonging to another client organization. This isolation must be enforced at every level of the system: database queries, API responses, UI rendering, file storage, and notification content. A client must not be able to discover the names, project details, or even the existence of other Triangle Black clients through the portal.

**Business Objective:** Increase Client Trust, Reduce Operational Risk

**Rationale:** Client data isolation is a non-negotiable requirement for Triangle Black's Client Portal because it directly affects client trust and competitive safety. In the hospitality industry, hotel operators, management companies, and owners are often direct competitors. A hotel in Sharm El Sheikh does not want a competing hotel to know what engineering projects they are undertaking, what equipment they are installing, what their project budgets are, or when their maintenance schedules occur. This information could be used competitively: knowing a competitor is upgrading their HVAC system might indicate plans to improve guest room comfort, and knowing a competitor's fire safety compliance status could be used in competitive positioning. If Triangle Black's portal were to leak information about one client to another, the consequences would be severe and potentially existential: immediate loss of the affected client's trust, potential contractual breach claims, reputational damage in a market where relationships are the foundation of business, and potential regulatory consequences under Egyptian data protection law. Data isolation is not merely a technical requirement; it is a fundamental business obligation that protects the trust Triangle Black has built with each client individually.

**Enforcement Mechanism:** Client data isolation is enforced at multiple layers of the technology stack. At the database level, every query executed on behalf of a client portal request includes a mandatory tenant identifier filter (WHERE clause on client_id or organization_id) that is injected by the data access layer and cannot be bypassed by application code. Row-level security policies are configured on all tables containing client-specific data. At the API level, every endpoint serving the client portal validates the authenticated user's client association and scopes all data queries to that client. API responses are validated by an automated test suite that confirms no cross-client data leakage is possible. At the application level, the client portal frontend only requests data for the authenticated client and does not include any endpoints or parameters that could retrieve data for other clients. At the file storage level, files are stored in a directory structure segmented by client identifier, and the file access API enforces the same tenant isolation as the database layer. Automated penetration testing is conducted quarterly to verify that isolation mechanisms remain effective.

---

### BR-PORTAL-002: Document Access Control (Only Own Documents)

**Rule Statement:** A client user accessing the Triangle Black Client Portal may only view, download, or interact with documents (quotations, contracts, invoices, project reports, drawings, certificates) that are associated with their own organization's projects and account. The system must enforce document-level access control in addition to client-level data isolation.

**Business Objective:** Increase Client Trust, Reduce Operational Risk

**Rationale:** Document access control extends the principle of data isolation to the granular level of individual documents. Even within a single client organization, there may be multiple projects, multiple contacts with different roles, and documents with different sensitivity levels. A client contact for one hotel property should not be able to access documents for another property owned by the same organization unless they have been explicitly granted access. Financial documents (invoices, payment schedules, cost breakdowns) may be restricted to specific client contacts (financial controllers, general managers) while project documents (progress reports, snag lists, commissioning records) may be accessible to the broader project team. Enforcing document-level access control ensures that sensitive commercial and financial information is only accessible to authorized individuals within the client organization, reducing the risk of internal information leakage within the client's own organization. This level of access control also supports Triangle Black's commitment to data protection and demonstrates to clients that their information is handled with the same care they would apply internally.

**Enforcement Mechanism:** The document management module implements a permission model where each document is associated with a specific project, and each project is associated with a specific client organization. When a client user requests a document, the system validates that: the user is authenticated and belongs to a client organization, the requested document belongs to a project associated with that client organization, and the user's role within the client organization has permission to access the document's category (financial documents, project documents, technical documents, or certificates). The document access API enforces these checks on every request and returns a 403 (Forbidden) response if any check fails. The client portal UI only displays documents that the authenticated user is authorized to access, and the document list endpoint returns only authorized documents. Document access events (view, download, print) are logged in the audit trail with the user identity, timestamp, and document identifier.

---

### BR-PORTAL-003: Portal Session Security

**Rule Statement:** All client portal sessions must be secured using industry-standard session management practices including secure session tokens with defined expiration, automatic session termination after a period of inactivity, prevention of concurrent sessions from different devices without explicit notification, and secure session termination on logout.

**Business Objective:** Reduce Operational Risk, Increase Client Trust

**Rationale:** The Client Portal provides access to sensitive commercial, financial, and project information. If a session is compromised -- through session hijacking, token theft, or unauthorized access to an unattended device -- the consequences include exposure of confidential project details, unauthorized access to financial documents, and potential manipulation of project communications. In the hospitality industry, where multiple staff members may access the portal from shared hotel computers, front desk terminals, or personal devices, the risk of session-related security incidents is elevated. A hotel engineer who logs into the portal from a shared computer in the engineering office and forgets to log out could leave their session accessible to the next person who uses that computer. Automatic session timeout, secure token management, and device tracking mitigate these risks by ensuring that sessions have a finite lifetime, that inactive sessions are terminated promptly, and that clients are informed when their account is accessed from a new or unrecognized device.

**Enforcement Mechanism:** The client portal implements the following session security controls. Session tokens are generated using a cryptographically secure random number generator, are transmitted only over HTTPS, and are stored in HTTP-only, secure, SameSite cookies to prevent cross-site scripting and cross-site request forgery attacks. Session tokens expire after 8 hours of continuous use, requiring re-authentication. Inactivity timeout is set at 30 minutes; if no portal interaction occurs within 30 minutes, the session is terminated and the user is redirected to the login page with a notification that their session expired. When a client user logs in from a new device or a new IP address that has not been previously associated with their account, the system sends an email notification to the user's registered email address informing them of the new login. Concurrent sessions from multiple devices are permitted but are tracked, and the user can view all active sessions in their account settings and terminate any session remotely. The logout action invalidates the session token on the server side immediately, preventing token reuse. All session creation, termination, and timeout events are logged in the security audit trail.

---

## 6. Approval Rules

### BR-APPR-001: Approval Hierarchy by Amount

**Rule Statement:** All quotations and Purchase Orders must be approved through a defined approval hierarchy based on their total value. Quotations: up to EGP 200,000 require Sales Manager approval; EGP 200,001 to EGP 1,000,000 require CTO approval; above EGP 1,000,000 require CEO approval. Purchase Orders: up to EGP 50,000 require Project Manager approval; EGP 50,001 to EGP 200,000 require Operations Manager approval; above EGP 200,000 require CEO approval. The system enforces these thresholds and routes approval requests to the appropriate authority level automatically.

**Business Objective:** Reduce Operational Risk, Reduce Operational Cost

**Rationale:** A tiered approval hierarchy balances two competing needs: the need for management oversight and control (to prevent errors, ensure commercial discipline, and maintain accountability) and the need for operational speed (to avoid creating bottlenecks that slow down sales and project execution). If every quotation and PO, regardless of size, required CEO approval, the CEO would become a bottleneck, slowing response times and reducing the team's ability to act quickly. Conversely, if junior team members could approve large-value transactions without oversight, the company would be exposed to significant commercial and financial risk from pricing errors, unfavorable terms, or poor procurement decisions. The tiered structure ensures that the level of review is proportional to the financial impact of the decision. Small transactions can be approved quickly by the immediate manager, while large transactions receive the scrutiny of senior leadership who have the experience and authority to evaluate the broader commercial implications. The specific EGP thresholds are calibrated to Triangle Black's current revenue scale and project profile and should be reviewed annually as the business grows.

**Enforcement Mechanism:** The quotation approval workflow and the PO approval workflow both implement automatic routing based on the total value of the transaction. When a quotation or PO is submitted for approval, the system calculates the total value and determines the required approval authority level based on the configured thresholds. The approval request is routed to the person holding the required role (Sales Manager, CTO, CEO, Operations Manager, or Project Manager as appropriate). If the designated approver is unavailable (on leave, out of office), the system routes to the designated backup approver configured for that role. The system tracks the approval chain and displays the current status (pending, approved, rejected) and the current approver to the submitter. Each approver can approve, reject (with mandatory reason), or request changes (returning the document to the submitter for revision). All approval thresholds are stored in a configuration table (not hard-coded) and can be adjusted by the CEO through an administrative interface, with all changes logged in the audit trail.

---

### BR-APPR-002: Approval Audit Trail

**Rule Statement:** Every approval action (approve, reject, request changes, delegate) must be recorded in an immutable audit trail that captures: the approver's identity, the timestamp of the action, the decision made, the reason (if rejected or changes requested), and the state of the document at the time of approval. The audit trail must be viewable by authorized users but cannot be edited, deleted, or modified by any user, including system administrators.

**Business Objective:** Reduce Operational Risk, Increase Client Trust

**Rationale:** An immutable approval audit trail serves multiple critical business functions. First, it provides accountability: every approval decision is traceable to a specific person at a specific time, ensuring that no one can approve a transaction and later deny knowledge of it. Second, it supports dispute resolution: if a client disputes the terms of an approved quotation or the scope of an approved PO, the audit trail provides the authoritative record of what was approved, by whom, and when. Third, it enables management oversight: the CEO and other leaders can review approval patterns to identify bottlenecks, assess individual decision-making quality, and ensure that approval authority is being exercised appropriately. Fourth, it supports regulatory and compliance requirements: in the event of an external audit (by a client, a regulator, or an investor), the approval audit trail demonstrates that Triangle Black maintains proper financial controls and governance. Fifth, it supports continuous improvement: analysis of rejected approvals and approval reasons reveals patterns in common errors or issues that can be addressed through training, process improvement, or system design changes. Without an immutable audit trail, approval decisions exist only in email threads, verbal conversations, and individual memory, all of which are unreliable, incomplete, and non-authoritative.

**Enforcement Mechanism:** The approval system writes an audit record to a dedicated audit log table every time an approval action occurs. The audit record includes: the unique identifier of the document being approved (quotation ID or PO ID), the action taken (submitted, approved, rejected, changes requested, delegated), the identity of the person who performed the action (user ID and full name), the timestamp (server time, Egypt timezone), the reason (mandatory for rejections and change requests, optional for approvals), and a snapshot of the document's key fields (total value, margin for quotations, supplier and amount for POs) at the time of the action. The audit log table is insert-only: no UPDATE or DELETE permissions are granted to any application user or database role, including administrators. Audit records are only purged through a controlled, logged archival process that moves records older than 7 years to a read-only archive. The audit trail is accessible through a dedicated "Approval History" view on each quotation and PO, and through a centralized audit reporting interface available to the CEO and CFO.

---

### BR-APPR-003: Approval Timeout and Escalation

**Rule Statement:** Every approval request has a defined maximum response time. If the designated approver does not take action within the defined timeout period, the system automatically escalates the approval request to the next level in the approval hierarchy. Timeout periods are: 24 hours for Project Manager and Sales Manager approvals, 48 hours for Operations Manager and CTO approvals, and 72 hours for CEO approvals. Escalation notifications are sent to the escallee and to the original submitter.

**Business Objective:** Increase Execution Speed, Reduce Operational Risk

**Rationale:** Approval bottlenecks are one of the most common causes of delay in the sales and project execution cycles. When a quotation sits in a manager's approval queue for days without action, the sales cycle extends, the client may lose interest or accept a competitor's offer, and the revenue opportunity may be lost entirely. When a Purchase Order sits in an approval queue, materials are not ordered, delivery timelines slip, and project execution is delayed. These delays have a direct, measurable impact on Triangle Black's revenue generation and client satisfaction. The timeout and escalation mechanism ensures that approval requests are never silently ignored. If the designated approver is unavailable, overloaded, or simply has not seen the request, the escalation mechanism ensures that someone at the next level is alerted and can take action. This does not mean the original approver is bypassed (they are still in the approval chain and can act when available), but it ensures that the process continues to move forward. The different timeout periods reflect the different volumes and complexities of decisions at each level: Project Manager and Sales Manager approvals are more frequent and typically more straightforward, warranting a shorter timeout; CEO approvals are less frequent and often involve more complex commercial considerations, warranting a longer timeout.

**Enforcement Mechanism:** A background scheduled job runs every 15 minutes and evaluates all pending approval requests. For each pending request, the job calculates the elapsed time since the request was submitted or since it was last acted upon (returned for changes, for example). If the elapsed time exceeds the configured timeout for the current approval level, the job performs the following actions: sends an escalation notification to the next-level approver (the person at the next tier in the approval hierarchy) with the details of the pending request and the name of the overdue approver, sends a notification to the original submitter informing them that the approval has been escalated, updates the approval request status to "Escalated" and records the escalation event in the approval audit trail, and assigns the approval request to the escalation approver while keeping the original approver in the loop (both can now approve). The escalation approver can approve the request, return it to the original approver with a comment, or continue the escalation. All escalation events are included in the weekly management report so that patterns of chronic delays can be identified and addressed through workload management, process improvement, or personnel decisions.

---

## 7. Data and Security Rules

### BR-DATA-001: Multi-Tenant Data Isolation (Schema Level)

**Rule Statement:** Triangle Black's operating system must enforce multi-tenant data isolation at the database schema level. Each client organization's data must be stored in a logically isolated schema or partition such that a database query issued on behalf of one tenant cannot return data belonging to another tenant, even if the query is constructed incorrectly or maliciously. Schema-level isolation is the minimum acceptable isolation boundary; row-level isolation within a shared schema is permitted only for internal operational data categories where the risk profile is lower and approved by the CTO.

**Business Objective:** Reduce Operational Risk, Increase Client Trust

**Rationale:** Multi-tenant data isolation is the foundational security requirement for Triangle Black's operating system because the system stores highly sensitive commercial, financial, and operational data for multiple hospitality clients. Schema-level isolation provides the strongest guarantee against data leakage because the isolation is enforced by the database engine itself, not by application code that could contain bugs, be bypassed through SQL injection, or be accidentally omitted by a developer. If application code contains a bug that fails to include the tenant filter in a query, schema-level isolation ensures that the query still cannot access data from another tenant's schema because the database permission model prevents cross-schema access. This defense-in-depth approach is essential for Triangle Black because the consequences of a data breach between clients would be catastrophic: loss of multiple clients, legal liability, regulatory penalties under Egyptian data protection law, and irreparable reputational damage in a market where discretion and trust are the foundation of every business relationship. The hospitality industry's competitive dynamics in Egypt and the Middle East make client data particularly sensitive, as discussed in BR-PORTAL-001. Schema-level isolation is a higher standard than many SaaS applications implement, but it is the appropriate standard for Triangle Black's market position and risk profile.

**Enforcement Mechanism:** The database architecture implements tenant isolation using separate database schemas per client organization. Each client organization is assigned a unique schema identifier at the time of onboarding. Database objects (tables, views, functions) are created within the tenant's schema. Database roles are configured so that the application database user for a given tenant has SELECT, INSERT, UPDATE, and DELETE permissions only on the objects within that tenant's schema, and has no permissions on any other tenant's schema. The application's data access layer constructs queries that target the correct schema based on the authenticated user's tenant context. Connection pooling is configured with tenant-aware routing that ensures each database connection is associated with the correct tenant schema. Automated tests verify isolation by attempting cross-tenant data access and confirming that all attempts are denied by the database. A quarterly security review includes a manual verification of schema isolation configuration and permissions.

---

### BR-DATA-002: Audit Log Required

**Rule Statement:** All create, read, update, and delete operations on business-critical entities (quotations, contracts, projects, purchase orders, invoices, client records, user accounts, approval actions, and configuration changes) must be recorded in a comprehensive audit log. The audit log must capture the actor, action, timestamp, affected entity, before-state, after-state, and source IP address. The audit log must be append-only and tamper-evident.

**Business Objective:** Reduce Operational Risk, Increase Client Trust

**Rationale:** A comprehensive audit log is the foundation of accountability, transparency, and forensic capability in Triangle Black's operating system. Without an audit log, there is no way to answer fundamental questions about what happened, when it happened, and who did it. Questions like "Who changed this quotation's price and when?" or "Who approved this PO for a supplier that was not the lowest bidder?" or "Who accessed this client's financial data?" cannot be answered reliably without an audit trail. The audit log serves multiple business functions. It supports operational accountability by making every action traceable to a specific person. It supports dispute resolution by providing an authoritative record of what happened. It supports security incident investigation by providing a forensic trail that can identify the scope and impact of a security breach. It supports compliance by demonstrating to clients, auditors, and regulators that Triangle Black maintains proper data governance. It supports error detection and correction by enabling the team to identify what went wrong and trace the chain of events that led to an error. The before-state and after-state recording is particularly important because it enables point-in-time reconstruction of any entity's history, which is essential for understanding the evolution of a quotation's pricing, a project's scope, or a client's information over time.

**Enforcement Mechanism:** The audit logging system is implemented as a cross-cutting concern using database triggers and application-level event publishing. For every table designated as audit-critical, a database trigger captures INSERT, UPDATE, and DELETE operations and writes an audit record containing: the table name and record ID, the operation type (INSERT, UPDATE, DELETE), the timestamp (server time, Egypt timezone), the database user and application user who performed the operation, the source IP address, the before-state (for UPDATE and DELETE operations, serialized as JSON), and the after-state (for INSERT and UPDATE operations, serialized as JSON). For read operations on highly sensitive entities (client financial data, user credentials), application-level audit logging captures read events through middleware. The audit log table is stored in a separate database schema with restrictive permissions: only the audit service has INSERT permission, and no user or application has UPDATE or DELETE permission. Audit records are retained for a minimum of 7 years. A separate read-only reporting interface provides authorized users (CEO, CFO, CTO) with query access to the audit log for investigation and reporting purposes. The audit log storage includes a checksum mechanism that detects any unauthorized modification attempt.

---

### BR-DATA-003: Soft Delete (Never Hard Delete Business Entities)

**Rule Statement:** Business entities (clients, projects, quotations, contracts, purchase orders, suppliers, snag items, and all other domain entities) must never be physically deleted from the database. Deletion must be implemented as a soft delete by setting a "deleted_at" timestamp field and an "is_deleted" boolean flag. Soft-deleted entities are excluded from normal query results by default but remain in the database and are accessible through explicit administrative interfaces for audit and recovery purposes.

**Business Objective:** Reduce Operational Risk, Increase Client Trust

**Rationale:** Hard deletion of business entities is dangerous because it permanently destroys information that may be needed for audit, legal, operational, or analytical purposes. In Triangle Black's business, the need for historical data is particularly acute. A deleted client record may be needed years later to respond to a warranty claim, a legal dispute, or a regulatory inquiry. A deleted quotation may be needed to demonstrate pricing history to a client who is questioning a current quotation. A deleted project record may be needed to verify scope and delivery for a client who is considering re-engaging Triangle Black for additional work. Hard deletion also creates risk from accidental or malicious deletion: a user who intended to archive a record may inadvertently delete it permanently, with no recovery possible. Soft delete eliminates these risks by ensuring that all data is preserved indefinitely while maintaining the appearance of deletion for normal system operations. The "deleted_at" timestamp also provides valuable information about when and potentially why a record was deactivated, which supports analysis of data quality issues and user behavior patterns. In the hospitality engineering context, where projects may have warranty periods extending 5 to 10 years, and where client relationships may extend across decades, the ability to access historical records is a business necessity, not a nice-to-have.

**Enforcement Mechanism:** All database tables for business entities include two mandatory columns: "is_deleted" (BOOLEAN, default FALSE) and "deleted_at" (TIMESTAMP WITH TIME ZONE, nullable). Application code never issues DELETE statements against these tables. Instead, the application's repository layer implements a "soft delete" method that sets "is_deleted" to TRUE and "deleted_at" to the current timestamp. All standard query methods include a WHERE clause that filters out records where "is_deleted" is TRUE. Database-level CHECK constraints and application-level validation prevent the "is_deleted" flag from being set back to FALSE through normal application operations; restoration of soft-deleted records is only possible through a dedicated administrative interface that requires CTO or CEO approval and is logged in the audit trail. The database layer includes a safety mechanism: a BEFORE DELETE trigger on all business entity tables that rejects any DELETE operation and logs an error, providing a last line of defense against hard deletion even if application code contains a bug. A quarterly data integrity review verifies that no hard deletions have occurred.

---

### BR-DATA-004: Password Policy

**Rule Statement:** All user accounts in the Triangle Black operating system (internal staff and client portal users) must comply with the following password policy. Passwords must be a minimum of 12 characters in length. Passwords must contain characters from at least three of the following four categories: uppercase letters, lowercase letters, numbers, and special characters. Passwords must not match any of the user's previous 5 passwords. Passwords must not contain the user's name, username, or email address. Passwords must be changed every 90 days. Accounts are locked after 5 consecutive failed login attempts and require administrative unlocking.

**Business Objective:** Reduce Operational Risk

**Rationale:** Password security is the first line of defense against unauthorized access to Triangle Black's operating system and the sensitive client data it contains. Weak, default, or compromised passwords are the most common attack vector for unauthorized access to business systems, and the consequences of a successful attack against Triangle Black's system are severe: exposure of multiple clients' commercial and financial data, manipulation of quotations or purchase orders, disruption of project operations, and reputational destruction. The 12-character minimum length ensures that passwords are resistant to brute-force and dictionary attacks even as computing power increases. The complexity requirement (three of four character categories) ensures that passwords are not trivially guessable. The password history requirement prevents users from cycling through a small set of familiar passwords, which would negate the purpose of periodic changes. The prohibition on personal information in passwords prevents the use of easily discoverable information (names, email addresses) that attackers would try first. The 90-day change interval balances security with usability: it is frequent enough to limit the window of exposure if a password is compromised without being so frequent that users resort to writing passwords on sticky notes or using trivially simple variations. The account lockout after 5 failed attempts prevents automated credential stuffing attacks from brute-forcing their way into accounts. Together, these controls create a defense-in-depth approach to password security.

**Enforcement Mechanism:** Password policy is enforced at the application level during password creation and password change operations. The password validation service checks all policy requirements and returns specific error messages for each failed requirement, guiding the user to create a compliant password. The password history is maintained by storing a salted hash of the user's previous 5 passwords (not the plaintext password) in a dedicated password history table. When a user changes their password, the system compares the new password's hash against the stored history hashes; if a match is found, the change is rejected. The system tracks the password last-changed date and prompts users to change their password at 14 days, 7 days, and 1 day before the 90-day expiration. After 90 days, the user is required to change their password before accessing any system functionality (a forced password change flow). Failed login attempts are tracked per account with a counter that resets on successful login. After 5 consecutive failed attempts, the account is locked, and an email notification is sent to the account holder and to the system administrator. Account unlocking requires the administrator to verify the user's identity (through a separate communication channel such as a phone call) before resetting the unlock flag.

---

## 8. Rule Traceability Matrix

The following table maps every business rule to its primary and secondary business objectives, the bounded context in which it is enforced, the enforcement mechanism, and the expected test coverage.

| Rule ID | Rule Name | Business Objective (Primary) | Business Objective (Secondary) | Bounded Context | Enforcement Mechanism | Test Coverage |
|---------|-----------|------------------------------|--------------------------------|-----------------|----------------------|---------------|
| BR-SALES-001 | Lead Response Time (4 Hours) | Increase Client Trust | Generate Revenue | Sales | Background scheduled job, CRM notifications, escalation workflow, dashboard KPI | Unit test (lead age calculation), Integration test (notification dispatch), E2E test (escalation chain) |
| BR-SALES-002 | Quotation Validity Period (30 Days) | Reduce Operational Risk | Generate Revenue | Sales | Database issue date constraint, background expiry job, status machine transition guard | Unit test (expiry date calculation), Integration test (auto-expiry job), E2E test (client reminder flow) |
| BR-SALES-003 | Margin Floor (15% Min) | Generate Revenue | Reduce Operational Risk | Sales | Application validation on quotation submission, CEO approval workflow, monthly exception report | Unit test (margin calculation), Integration test (approval routing), E2E test (exception request flow) |
| BR-SALES-004 | Client Credit Verification | Reduce Operational Risk | Increase Client Trust | Sales | Workflow gate on contract activation, mandatory credit verification fields, status transition guard | Unit test (credit status validation), Integration test (contract activation flow), E2E test (brand waiver path) |
| BR-SALES-005 | Quotation Version Control | Increase Client Trust | Reduce Operational Risk | Sales | Append-only versioning, read-only flag on superseded versions, version comparison view | Unit test (version increment), Integration test (supersede logic), E2E test (send-only-latest validation) |
| BR-PROJ-001 | Approved Contract Required | Reduce Operational Risk | Generate Revenue | Project Execution | Contract reference validation, status transition guard (Planning to In Progress), 14-day alert | Unit test (contract status check), Integration test (transition blocking), E2E test (planning-to-in-progress gate) |
| BR-PROJ-002 | Minimum 3 Milestones | Increase Execution Speed | Increase Client Trust | Project Execution | Milestone count validation on status transition, mandatory field checks, dashboard tracking | Unit test (milestone count validation), Integration test (transition guard), E2E test (small project simplified milestones) |
| BR-PROJ-003 | Variation Order Required | Generate Revenue | Reduce Operational Risk | Project Execution | VO workflow, cost/timeline update guard, project variance report generation | Unit test (VO status machine), Integration test (cost update blocking), E2E test (full VO lifecycle) |
| BR-PROJ-004 | Snag Resolution Before Handover | Increase Client Trust | Improve Engineering Quality | Project Execution | Handover workflow gate, snag status validation, post-handover remediation exception flow | Unit test (snag status check), Integration test (handover blocking), E2E test (deferral exception with client sign-off) |
| BR-PROJ-005 | PM Assignment Required | Improve Engineering Quality | Increase Execution Speed | Project Execution | Assignment field validation, capacity check warning, 24-hour acceptance timeout, escalation | Unit test (assignment validation), Integration test (acceptance flow), E2E test (escalation after timeout) |
| BR-PROC-001 | Minimum 3 Supplier Quotes | Reduce Operational Cost | Generate Revenue | Procurement | Quote count validation on PO creation, comparison view, selection rationale requirement | Unit test (threshold check), Integration test (PO creation flow), E2E test (exemption for under-50k) |
| BR-PROC-002 | Supplier Qualification Required | Improve Engineering Quality | Reduce Operational Risk | Procurement | Approved supplier list filter on PO form, qualification workflow, annual renewal alert | Unit test (supplier list filtering), Integration test (qualification workflow), E2E test (new supplier onboarding) |
| BR-PROC-003 | Delivery Verification (GRN) | Reduce Operational Cost | Improve Engineering Quality | Procurement | GRN creation workflow, PO-receipt comparison, inventory allocation guard | Unit test (discrepancy detection), Integration test (GRN-to-inventory flow), E2E test (three-way match) |
| BR-PROC-004 | PO Budget Validation | Reduce Operational Risk | Reduce Operational Cost | Procurement | Budget check on PO submission, overage blocking, budget revision workflow | Unit test (budget calculation), Integration test (PO blocking on overage), E2E test (budget reallocation via VO) |
| BR-PORTAL-001 | Client Data Isolation | Increase Client Trust | Reduce Operational Risk | Client Portal | Database tenant filter injection, row-level security, API tenant scoping, penetration testing | Unit test (tenant filter), Integration test (API scoping), Security test (cross-tenant access attempt) |
| BR-PORTAL-002 | Document Access Control | Increase Client Trust | Reduce Operational Risk | Client Portal | Permission model on documents, API access validation, UI filtering, access audit logging | Unit test (permission check), Integration test (document list filtering), Security test (unauthorized access attempt) |
| BR-PORTAL-003 | Portal Session Security | Reduce Operational Risk | Increase Client Trust | Client Portal | Secure session tokens, inactivity timeout, new device notification, session management UI | Unit test (timeout calculation), Integration test (session expiry), Security test (session hijack prevention) |
| BR-APPR-001 | Approval Hierarchy by Amount | Reduce Operational Risk | Reduce Operational Cost | Approval | Threshold-based routing, configurable approval tiers, backup approver assignment | Unit test (threshold routing), Integration test (multi-level approval chain), E2E test (backup approver fallback) |
| BR-APPR-002 | Approval Audit Trail | Reduce Operational Risk | Increase Client Trust | Approval | Insert-only audit log table, approval event capture, before/after state snapshots, 7-year retention | Unit test (audit record creation), Integration test (read-only enforcement), Security test (audit log tampering attempt) |
| BR-APPR-003 | Approval Timeout and Escalation | Increase Execution Speed | Reduce Operational Risk | Approval | Background escalation job, timeout calculation, escalation notification, management reporting | Unit test (timeout calculation), Integration test (escalation dispatch), E2E test (full escalation chain) |
| BR-DATA-001 | Multi-Tenant Data Isolation | Reduce Operational Risk | Increase Client Trust | Infrastructure | Schema-per-tenant database design, role-based schema permissions, tenant-aware connection routing | Unit test (schema permission check), Integration test (tenant routing), Security test (cross-schema access attempt) |
| BR-DATA-002 | Audit Log Required | Reduce Operational Risk | Increase Client Trust | Infrastructure | Database triggers, application middleware, append-only audit table, checksum validation, 7-year retention | Unit test (trigger firing), Integration test (before/after state capture), Security test (tamper detection) |
| BR-DATA-003 | Soft Delete | Reduce Operational Risk | Increase Client Trust | Infrastructure | is_deleted and deleted_at columns, soft delete repository method, DELETE trigger guard, admin restore | Unit test (soft delete logic), Integration test (query filtering), Security test (hard delete prevention) |
| BR-DATA-004 | Password Policy | Reduce Operational Risk | N/A | Infrastructure | Application validation, password history storage, 90-day expiry, account lockout, admin unlock | Unit test (policy validation), Integration test (expiry enforcement), Security test (lockout after 5 failures) |

---

## 9. Rule Governance and Exception Management

### 9.1 Rule Amendment Process

Business rules are part of the domain model and therefore follow the same governance process as any other domain model change. A rule amendment may be proposed by any Triangle Black team member through a formal change request. The change request must include: the rule identifier, the proposed change (new rule, modified rule, or retired rule), the business justification for the change, the impact assessment (which systems, workflows, and tests are affected), and the proposed effective date. Rule amendments are reviewed by the Domain Expert and the CTO, and must be approved by the CEO before implementation. Once approved, the rule change is documented in this file, the affected system components are updated, automated tests are modified to reflect the new rule, and the change is communicated to all affected teams through the standard release notes process.

### 9.2 Exception Management

Some business rules include documented exceptions (for example, the brand credit waiver in BR-SALES-004 or the low-severity snag deferral in BR-PROJ-004). Exceptions are not loopholes; they are controlled deviations that are documented, justified, and auditable. When an exception is invoked, the system records the exception event in the audit trail with: the rule being excepted, the person who invoked the exception, the justification, and any required approvals. Exceptions are reviewed monthly by the CTO to identify patterns that may indicate the rule needs to be adjusted or the exception process needs to be tightened. If exceptions to a rule become frequent (more than 20% of transactions invoke the exception), the rule is flagged for review to determine whether the rule itself needs to be recalibrated.

### 9.3 Rule Violation Handling

When a business rule violation is detected (either by the system or by a team member), the handling depends on the severity of the violation. Critical violations (violations that could result in financial loss, data breach, or client harm, such as a hard delete of business data or approval of a transaction without the required authority) are immediately escalated to the CTO and CEO, the affected transaction is suspended, and an investigation is initiated within 24 hours. Major violations (violations that represent a significant deviation from the rule but do not pose immediate risk, such as a PO issued without three quotes above the threshold) are escalated to the relevant manager, the transaction is flagged for review, and a corrective action plan is developed within 48 hours. Minor violations (violations that are procedural in nature and do not affect data integrity or financial exposure, such as a late lead response) are logged, included in the relevant manager's performance review data, and addressed through coaching or process improvement. All violations, regardless of severity, are recorded in the violation log and included in the monthly compliance report.

### 9.4 Rule Testing and Verification

Every business rule must have corresponding test coverage at multiple levels. Unit tests verify the core logic of the rule (for example, the margin calculation in BR-SALES-003, the timeout calculation in BR-APPR-003). Integration tests verify that the rule is correctly enforced in the context of the broader system (for example, that a quotation with margin below 15% is actually blocked from submission, not just flagged). End-to-end tests verify that the complete user journey respects the rule (for example, the full flow from quotation creation through CEO exception approval). Security tests verify that rules cannot be bypassed through technical means (for example, direct API calls, SQL injection, or session manipulation). Test coverage for all business rules is tracked in the Rule Traceability Matrix in Section 8 and is reviewed during every sprint planning cycle. New rules must have test coverage defined before the rule is deployed to production.

---

## Appendix A: Business Objectives Reference

| Objective | Definition |
|-----------|------------|
| Generate Revenue | Increase top-line revenue through higher win rates, larger deal sizes, repeat business, and expanded service offerings |
| Reduce Operational Cost | Decrease the cost of delivering projects and managing operations through efficiency, competitive procurement, and waste reduction |
| Increase Client Trust | Strengthen client confidence in Triangle Black through transparency, reliability, quality, and professional conduct |
| Improve Engineering Quality | Raise the standard of engineering execution, documentation, and commissioning to differentiate Triangle Black from competitors |
| Reduce Operational Risk | Minimize the probability and impact of adverse events including financial loss, legal liability, data breaches, and reputational damage |
| Increase Execution Speed | Reduce the time from client inquiry to project completion by eliminating bottlenecks, automating workflows, and improving coordination |

---

## Appendix B: Enforcement Mechanism Categories

| Category | Description | Examples |
|----------|-------------|---------|
| Database Constraint | Enforced by the database engine through CHECK, NOT NULL, UNIQUE, or FOREIGN KEY constraints | Margin floor, milestone count minimum, soft delete prevention |
| Application Validation | Enforced by backend service logic that rejects invalid operations and returns error responses | Lead response tracking, quotation version increment, password policy |
| Workflow Gate | Enforced by the workflow engine that blocks status transitions until conditions are met | Contract-required-before-in-progress, snag-resolution-before-handover, credit-verification-before-activation |
| Background Job | Enforced by scheduled processes that monitor conditions and take automated actions | Quotation expiry, approval escalation, lead response timeout |
| Notification and Alert | Enforced by the notification system that informs responsible parties of conditions requiring attention | Budget threshold alerts, supplier qualification expiry, session activity notifications |
| Permission and Access Control | Enforced by the authorization system that restricts data and function access based on user identity and role | Client data isolation, document access control, audit log read-only access |
| Audit and Logging | Enforced by the audit system that records all relevant actions for accountability and forensic analysis | Approval audit trail, data change audit, session event logging |

---

## Appendix C: Rule Prioritization for Implementation

The following prioritization guidance is provided for the development team to sequence rule implementation across development sprints. Priority is determined by the combination of business impact (how severe the consequences are if the rule is not enforced) and implementation complexity (how much development effort is required).

### Tier 1 -- Implement First (Foundation)

These rules are foundational and must be implemented before any production data is processed. They protect the most critical aspects of the business and are relatively straightforward to implement.

| Rule ID | Rule Name | Justification for Tier 1 |
|---------|-----------|--------------------------|
| BR-DATA-003 | Soft Delete | Prevents irreversible data loss; must be in place before any data entry |
| BR-DATA-001 | Multi-Tenant Data Isolation | Structural database decision; must be in place before any client data exists |
| BR-DATA-004 | Password Policy | Basic security hygiene; must be in place before any user accounts are created |
| BR-SALES-005 | Quotation Version Control | Append-only data model; must be in place before any quotations are created |

### Tier 2 -- Implement Early (Core Operations)

These rules govern the core commercial and operational workflows and should be implemented as the sales, project, and procurement modules are built.

| Rule ID | Rule Name | Justification for Tier 2 |
|---------|-----------|--------------------------|
| BR-SALES-003 | Margin Floor | Core commercial protection; implement with the quotation module |
| BR-PROJ-001 | Approved Contract Required | Core risk mitigation; implement with the project module |
| BR-PROJ-003 | Variation Order Required | Core scope management; implement with the project module |
| BR-APPR-001 | Approval Hierarchy | Core governance; implement with quotation and PO modules |
| BR-APPR-002 | Approval Audit Trail | Core accountability; implement with the approval workflow |
| BR-DATA-002 | Audit Log Required | Core compliance; implement as a cross-cutting concern |

### Tier 3 -- Implement in Parallel (Operational Excellence)

These rules add important but non-blocking operational discipline and can be implemented in parallel with Tier 2 rules.

| Rule ID | Rule Name | Justification for Tier 3 |
|---------|-----------|--------------------------|
| BR-SALES-001 | Lead Response Time | Operational speed; can be added after CRM is functional |
| BR-SALES-002 | Quotation Validity Period | Commercial protection; can be added after quotation module is live |
| BR-SALES-004 | Client Credit Verification | Risk mitigation; can be added after contract module is live |
| BR-PROJ-002 | Minimum 3 Milestones | Project structure; can be added after project module is live |
| BR-PROJ-004 | Snag Resolution Before Handover | Quality gate; can be added when snag management is built |
| BR-PROJ-005 | PM Assignment Required | Accountability; can be added with project module |
| BR-PROC-001 | Minimum 3 Supplier Quotes | Procurement discipline; implement with procurement module |
| BR-PROC-002 | Supplier Qualification Required | Supplier management; implement with procurement module |
| BR-PROC-003 | Delivery Verification (GRN) | Inventory control; implement with inventory module |
| BR-PROC-004 | PO Budget Validation | Budget control; implement with project budgeting |

### Tier 4 -- Implement for Launch (Client-Facing)

These rules are specifically for the client portal and should be implemented when the portal is being built for client launch.

| Rule ID | Rule Name | Justification for Tier 4 |
|---------|-----------|--------------------------|
| BR-PORTAL-001 | Client Data Isolation | Portal security; must be in place before any client access |
| BR-PORTAL-002 | Document Access Control | Portal security; must be in place before any document access |
| BR-PORTAL-003 | Portal Session Security | Portal security; must be in place before any client login |
| BR-APPR-003 | Approval Timeout and Escalation | Workflow optimization; can be added after approval flow is stable |

---

## Appendix D: Rule Interaction and Conflict Resolution

Business rules do not operate in isolation. In real-world scenarios, multiple rules may apply to a single business action simultaneously, and in rare cases, rules may appear to conflict. This appendix documents the known rule interactions and the resolution principles that apply when rules overlap.

### D.1 Known Rule Interactions

**BR-SALES-003 (Margin Floor) and BR-SALES-004 (Credit Verification):** A low-margin quotation that requires CEO exception approval (BR-SALES-003) still requires credit verification (BR-SALES-004) before the contract can be activated. The CEO's margin approval does not waive the credit verification requirement. These rules address different risks (margin erosion vs. payment risk) and both must be satisfied independently.

**BR-PROJ-003 (Variation Order) and BR-PROC-004 (PO Budget Validation):** When a Variation Order increases the project budget, the additional budget becomes available for PO issuance. The PO budget validation (BR-PROC-004) checks against the current approved budget (original plus approved VOs), not just the original budget. This ensures that VOs that add budget are properly reflected in the procurement process.

**BR-PROJ-004 (Snag Resolution Before Handover) and BR-PROJ-005 (PM Assignment):** If the Project Manager assigned to a project leaves the company before handover, the replacement PM inherits the snag resolution responsibility. The system requires a PM to be assigned at all times (BR-PROJ-005), and all snags must be resolved regardless of which PM was assigned when the snags were created.

**BR-PROC-001 (3 Quotes) and BR-PROC-002 (Supplier Qualification):** All three quoted suppliers must be on the approved (qualified) supplier list. The system enforces BR-PROC-002 first: only qualified suppliers appear in the supplier selection for PO creation and quotation comparison. If the required category has fewer than three qualified suppliers, the procurement team must qualify additional suppliers before proceeding, or request a single-source exception from the CEO.

**BR-APPR-001 (Approval Hierarchy) and BR-APPR-003 (Approval Timeout):** When an approval is escalated due to timeout (BR-APPR-003), the escalation approver (the next level up) has full approval authority. However, the original approver retains the ability to act on the request if they become available before the escalation approver acts. The first approval action received by the system is applied.

### D.2 Conflict Resolution Principles

When two or more rules appear to conflict, the following resolution principles apply, in order of priority. First, rules that protect against data loss or security breach (BR-DATA-001 through BR-DATA-004) always take precedence over operational or commercial rules. Second, rules that protect client data and privacy (BR-PORTAL-001 through BR-PORTAL-003) take precedence over internal operational rules. Third, among operational and commercial rules, the rule that addresses the higher-severity risk takes precedence, as determined by the CEO in consultation with the CTO. Fourth, if rules cannot be reconciled through these principles, the CEO makes a final determination and the resolution is documented as a precedent in the rule governance log.

---

## Appendix E: Rule Metrics and KPIs

The effectiveness of business rules should be measured through quantitative metrics. The following key performance indicators are tracked monthly and reported to the CEO and CTO.

| Metric | Description | Target | Data Source |
|--------|-------------|--------|-------------|
| Lead Response Compliance Rate | Percentage of new leads contacted within 4 hours | Greater than 90% | CRM activity timestamps |
| Quotation Expiry Rate | Percentage of quotations that expire without client action | Less than 30% | Quotation status history |
| Margin Exception Rate | Percentage of approved quotations that required CEO margin exception | Less than 15% | Approval audit trail |
| Credit Verification Completion Rate | Percentage of activated contracts with completed credit verification | 100% | Contract status records |
| Project Contract Compliance | Percentage of in-progress projects with active contracts | 100% | Project-contract join query |
| Milestone On-Time Rate | Percentage of milestones completed on or before target date | Greater than 80% | Milestone status history |
| VO Rate by Project Value | Average number of VOs per project, segmented by project value | Decreasing trend | VO count per project |
| Snag Resolution Rate at Handover | Percentage of projects with zero open snags at handover | Greater than 95% | Snag status at handover |
| PO 3-Quote Compliance Rate | Percentage of POs above EGP 50,000 with 3+ quotes | Greater than 95% | PO quote count records |
| Supplier Qualification Coverage | Percentage of active PO value with qualified suppliers | 100% | PO-supplier join with qualification status |
| GRN Completion Rate | Percentage of delivered POs with completed GRN | Greater than 98% | PO-GRN join query |
| Budget Compliance Rate | Percentage of projects completing within approved budget (plus approved VOs) | Greater than 85% | Project budget vs. actual cost |
| Approval Escalation Rate | Percentage of approvals escalated due to timeout | Less than 10% | Approval audit trail |
| Security Incident Rate | Number of confirmed security incidents per quarter | Zero | Security incident log |
| Rule Violation Rate | Total rule violations detected per month, by severity | Decreasing trend | Violation log |