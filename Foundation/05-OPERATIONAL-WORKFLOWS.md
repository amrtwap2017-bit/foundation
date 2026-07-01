# Operational Workflows

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | COO / Engineering Director |
| Status | Draft |
| Classification | Internal Operational |
| Last Updated | 2025 |
| Dependencies | Business Capability Map v2.0, Client Journey Document v2.0, Product Design Document v1.0 |

---

## 1. Workflow Philosophy

Workflows define HOW Triangle Black operates. Before any API is designed, any database table is created, or any UI screen is built, the operational workflow must be documented and understood. The software serves the workflow -- not the other way around. This principle is the foundation of the entire Triangle Black Digital Ecosystem and distinguishes it from generic project management or CRM tools that impose their own workflows on users.

Every workflow documented below exists independently of the software. Triangle Black's teams perform these workflows today, using a combination of spreadsheets, WhatsApp groups, email threads, phone calls, and institutional knowledge. The software's role is to digitize, standardize, enforce, and measure these workflows -- not to invent them. This means that every workflow must be validated against actual operational practice before it is implemented in the platform. The workflow documentation below represents the target state -- the way Triangle Black intends to operate -- and each workflow will be refined through pilot testing with the first hotel clients.

Each workflow step is documented with six attributes: the Actor (who performs the step), the Actions (what is done), the Data Captured (what information is recorded), the Decision Points (where the workflow branches based on a condition), the Exit Criteria (what must be true to proceed to the next step), and the Software Module (which platform module supports the step). This structure ensures that every workflow is unambiguous, implementable, and measurable.

---

## 2. Primary Operational Workflows

### 2.1 Sales Pipeline Workflow

This workflow governs the complete process from initial lead capture to contract handoff to the project execution team. It is the revenue generation backbone of Triangle Black.

**Step 1: Lead Capture**
- Actor: Marketing Team / Sales Team / System (web form)
- Actions: A new inquiry is received through any channel (website form, phone call, email, WhatsApp, event contact, referral). The inquiry is immediately registered in the system with all available contact details, the nature of the inquiry, and the source channel. If the inquiry arrives via phone or WhatsApp, the receiving team member creates the lead record manually. If the inquiry arrives via web form, the lead record is created automatically.
- Data Captured: Lead source (referral, organic, paid, event, cold), contact name, phone, email, hotel name, hotel location, inquiry type (project, maintenance, partnership, general), initial inquiry description, timestamp of capture.
- Decision Points: None at this step.
- Exit Criteria: Lead record exists in the system with minimum required fields completed (contact name, hotel name, inquiry description, source).
- Software Module: CRM (Lead entity)

**Step 2: Lead Qualification**
- Actor: Sales Coordinator or Head of Sales
- Actions: The captured lead is reviewed against qualification criteria: Is this a hotel or hospitality property? Is the property in Triangle Black's target geography (Egypt, Middle East)? Is the inquiry related to engineering services? Does the contact appear to have decision-making authority or influence? Is there a reasonable probability of conversion based on the inquiry description? Leads that pass qualification are advanced. Leads that fail are marked as disqualified with a reason code and retained for future reference.
- Data Captured: Qualification status (qualified / disqualified), qualification reason, estimated opportunity type, estimated opportunity size (if qualified), assigned sales representative.
- Decision Points: Is the lead qualified? YES -- advance to Step 3. NO -- mark as disqualified, retain in database.
- Exit Criteria: Lead has a qualification status assigned. If qualified, a sales representative is assigned.
- Software Module: CRM (Lead qualification workflow)

**Step 3: Initial Contact / Response**
- Actor: Assigned Sales Representative
- Actions: The sales representative contacts the lead within the defined SLA (15 minutes for phone/WhatsApp, 2 hours for email/web form). The initial contact acknowledges the inquiry, asks clarifying questions about the engineering need, and proposes a meeting. The representative aims to understand the hotel's size, brand affiliation, and the urgency of the need. All communication is logged in the CRM, including call notes, email content, and WhatsApp message summaries.
- Data Captured: First response timestamp, contact method, meeting proposed (yes/no), preliminary needs summary, hotel details (room count, brand, location, current engineering setup).
- Decision Points: Does the lead agree to a meeting? YES -- advance to Step 4. NO -- schedule follow-up and return to this step after the follow-up period.
- Exit Criteria: Meeting is scheduled with a date, time, location (on-site or virtual), and confirmed attendees.
- Software Module: CRM (Lead communication, meeting scheduling, SLA tracking)

**Step 4: Meeting Scheduled and Conducted**
- Actor: Sales Representative (supported by Senior Engineer for on-site meetings)
- Actions: The meeting is conducted with the hotel's decision maker(s). The sales representative follows the structured needs assessment framework, covering engineering challenges by discipline, current supplier relationships, budget parameters, timeline expectations, and competitive landscape. For on-site meetings, the representative conducts a preliminary property walk to observe visible engineering conditions. Meeting notes are captured in the CRM immediately after the meeting.
- Data Captured: Meeting date, attendees and their roles, needs assessment by discipline (HVAC, electrical, fire safety, kitchen, laundry, plumbing, pools), current challenges, current suppliers, budget range, timeline, competitive intelligence, preliminary scope assessment.
- Decision Points: Does the opportunity warrant a site survey? YES -- advance to Step 5. NO -- either close the opportunity (not a fit) or provide a preliminary quotation without a survey.
- Exit Criteria: Needs assessment is documented in the CRM. A decision on site survey is made and recorded.
- Software Module: CRM (Opportunity entity, needs assessment form, meeting notes)

**Step 5: Site Survey Conducted**
- Actor: Engineering Survey Team (Senior Mechanical Engineer, Senior Electrical Engineer, Engineering Assessor)
- Actions: The survey team visits the hotel property and conducts a comprehensive engineering assessment covering all major building systems. Equipment is inventoried, conditions are assessed, compliance gaps are identified, and findings are documented with photographs. The assessment report is compiled and delivered to the sales team and the client within the defined turnaround time (typically 5 business days). Refer to Workflow 2.5 (Site Survey Workflow) for the detailed sub-process.
- Data Captured: Equipment inventory (brand, model, serial number, age, condition, location), findings by discipline with severity ratings, compliance gap identification, photographic evidence, recommended actions, estimated cost ranges.
- Decision Points: Is the opportunity technically feasible and commercially viable? YES -- advance to Step 6. NO -- close the opportunity with a documented explanation.
- Exit Criteria: Site survey report is completed and delivered. Opportunity is confirmed as viable.
- Software Module: CRM (Site survey form, photo upload, assessment report generation)

**Step 6: Proposal Preparation**
- Actor: Sales Representative (with Engineering and Procurement support)
- Actions: The sales representative initiates the quotation process. The technical team reviews the scope and confirms feasibility. The procurement team sources material pricing from suppliers. The sales representative builds the BOQ, applies margin according to the pricing framework, and generates the proposal document. The quotation goes through the approval workflow (refer to Workflow 2.7 for the detailed approval process). Refer to Workflow 2.2 (RFQ-to-Quotation Workflow) for the detailed sub-process.
- Data Captured: Scope of work, BOQ with line items, unit costs, quantities, totals, applied margin, supplier quotations, technical specifications, project timeline, payment terms, warranty terms, approval history.
- Decision Points: Is the quotation approved? YES -- advance to Step 7. NO -- revise per approval feedback and resubmit.
- Exit Criteria: Approved quotation is generated and ready for client presentation.
- Software Module: Quotations (RFQ, BOQ, cost calculation, margin, approval workflow, document generation)

**Step 7: Client Presentation and Negotiation**
- Actor: Sales Representative (supported by Head of Sales or CEO for strategic opportunities)
- Actions: The quotation is presented to the client in a formal meeting. The presentation covers the proposed scope, technical approach, timeline, pricing, and value proposition. The client may request modifications to scope, pricing, or terms. Each revision is tracked as a new quotation version. Negotiations continue until the client accepts, declines, or the opportunity goes cold.
- Data Captured: Presentation date, client attendees, client feedback, revision requests, negotiation history, version numbers, pricing changes, scope changes.
- Decision Points: Does the client accept the quotation? YES -- advance to Step 8. Does the client request revisions? YES -- return to Step 6 for revision. Does the client decline? YES -- close opportunity with loss reason.
- Exit Criteria: Client has accepted the quotation in writing (email, signed document, or verbal acceptance confirmed in writing).
- Software Module: Quotations (version control, negotiation tracking), CRM (opportunity status update)

**Step 8: Contract Signing**
- Actor: Head of Sales, Legal (if applicable), Client's authorized signatory
- Actions: The accepted quotation is converted into a formal contract. The contract is reviewed by both parties, any final adjustments are made, and the contract is signed. The signed contract is uploaded to the CRM and the opportunity is marked as "Closed Won." A project record is created in the Projects module (or a client record is created in the Administration module for operational partnerships), and the handoff to the delivery team is initiated.
- Data Captured: Contract document, contract value, contract terms, payment schedule, SLA commitments, start date, handoff date, delivery team assignment.
- Decision Points: None at this step.
- Exit Criteria: Signed contract is uploaded, opportunity is closed won, and delivery team has been notified of the new engagement.
- Software Module: CRM (opportunity closure, contract storage), Projects (project creation for project engagements), Administration (client provisioning for operational partnerships), Quotations (contract generation)

---

### 2.2 RFQ-to-Quotation Workflow

This workflow governs the process of receiving a client requirement, sourcing pricing, building a quotation, and delivering it to the client. It is the commercial engine of Triangle Black.

**Step 1: Client RFQ Received**
- Actor: Sales Representative or Sales Coordinator
- Actions: The client's Request for Quotation is received via email, portal submission, or formal meeting. The RFQ is registered in the Quotations module with all supporting documentation (client specifications, drawings, scope descriptions, existing equipment details). The RFQ is reviewed for completeness -- if information is missing, the sales representative initiates clarification with the client.
- Data Captured: RFQ reference number, client name, date received, required response date, scope description, technical specifications, drawings and attachments, client budget indication (if provided).
- Decision Points: Is the RFQ complete enough to proceed? YES -- advance to Step 2. NO -- initiate scope clarification with client and await response.
- Exit Criteria: RFQ is registered in the system with all available documentation.
- Software Module: Quotations (RFQ registration)

**Step 2: Technical Review**
- Actor: Senior Engineer or Engineering Director
- Actions: The engineering team reviews the RFQ from a technical perspective. The review assesses: Is the scope technically feasible? Are the specifications clear and unambiguous? What engineering approach is recommended? What are the technical risks? What are the resource requirements (engineering disciplines, special equipment, subcontractors)? The technical review produces a brief that guides the subsequent commercial evaluation and supplier RFQ process.
- Data Captured: Technical feasibility assessment, recommended approach, technical risks, resource requirements, engineering hours estimate, special requirements (permits, brand approvals, third-party testing).
- Decision Points: Is the scope technically feasible within Triangle Black's capabilities? YES -- advance to Step 3. NO -- return to client with explanation and suggested alternatives.
- Exit Criteria: Technical review brief is completed and approved by the Engineering Director.
- Software Module: Quotations (technical review documentation)

**Step 3: Scope Clarification (if needed)**
- Actor: Sales Representative
- Actions: If the RFQ contains ambiguities, missing information, or specifications that require client input, the sales representative contacts the client to clarify. Common clarification items include: specific equipment brands or models preferred, existing infrastructure conditions that may affect the installation, brand standard requirements, timeline constraints related to hotel operations, and budget parameters. Clarification is documented and the RFQ record is updated.
- Data Captured: Clarification questions, client responses, updated scope description, timeline adjustments.
- Decision Points: Has clarification been received? YES -- advance to Step 4. Has the client withdrawn the RFQ? YES -- close RFQ record.
- Exit Criteria: All ambiguities are resolved and the scope is fully defined.
- Software Module: Quotations (RFQ update, communication log)

**Step 4: Supplier RFQ Issued**
- Actor: Procurement Coordinator or Sales Representative
- Actions: Based on the technical review, a supplier RFQ is prepared for materials and equipment required by the scope. The RFQ is sent to qualified suppliers from the supplier directory, typically three to five suppliers per major equipment category. The supplier RFQ includes detailed technical specifications, quantities required, delivery location, required delivery date, and quotation submission deadline. Refer to Workflow 2.3 (Supplier RFQ Workflow) for the detailed sub-process.
- Data Captured: Supplier RFQ document, list of suppliers contacted, RFQ issue date, response deadline, supplier acknowledgments.
- Decision Points: Are there qualified suppliers for all required items? YES -- proceed. NO -- identify new suppliers or discuss alternative specifications with the client.
- Exit Criteria: Supplier RFQs are issued to a minimum of three suppliers per major item.
- Software Module: Procurement Management (supplier RFQ issuance), Supplier Management (supplier selection)

**Step 5: Supplier Quotations Received**
- Actor: Procurement Coordinator
- Actions: Supplier quotations are received by the response deadline. Each quotation is checked for completeness (all items priced, terms specified, validity period stated) and registered in the system. Late or incomplete quotations are noted but may still be considered if the market offers limited alternatives.
- Data Captured: Supplier quotation documents, pricing by line item, delivery lead times, payment terms, warranty terms, quotation validity period.
- Decision Points: Have sufficient supplier quotations been received to enable competitive evaluation? YES -- advance to Step 6. NO -- extend deadline or contact additional suppliers.
- Exit Criteria: A minimum of two supplier quotations per major item are available for comparison.
- Software Module: Procurement Management (quotation receipt and registration)

**Step 6: Technical Evaluation**
- Actor: Senior Engineer
- Actions: Each supplier's technical proposal is evaluated against the specification requirements. The evaluation checks that the offered equipment meets or exceeds the specified performance criteria, is from a recognized manufacturer with regional support, has appropriate certifications for the Egyptian market, and is compatible with the existing infrastructure. The technical evaluation may disqualify a supplier's quotation even if the price is competitive, if the technical offering is inadequate.
- Data Captured: Technical evaluation score per supplier, disqualification reasons (if any), technical recommendations.
- Decision Points: Does at least one supplier meet all technical requirements? YES -- advance to Step 7. NO -- return to client with technical concerns and request specification revision.
- Exit Criteria: At least one supplier passes technical evaluation for each major item.
- Software Module: Quotations (technical evaluation scoring)

**Step 7: Commercial Evaluation**
- Actor: Sales Representative (with Procurement Coordinator support)
- Actions: The commercially qualified supplier quotations are compared on price, delivery time, payment terms, warranty, and overall value. A commercial comparison matrix is generated showing each supplier's position relative to the others. The lowest price is not automatically selected -- delivery reliability, warranty terms, and supplier track record are weighted alongside price. The recommended supplier is identified for each major item or for the entire package.
- Data Captured: Commercial comparison matrix, price ranking, delivery comparison, total cost of ownership analysis (price + delivery + warranty value), recommended supplier selection with justification.
- Decision Points: Is the best commercial offer within the target cost range? YES -- advance to Step 8. NO -- review scope for cost reduction opportunities or discuss with client.
- Exit Criteria: Recommended suppliers are identified for all items with documented justification.
- Software Module: Quotations (commercial comparison, supplier selection)

**Step 8: BOQ Preparation**
- Actor: Sales Representative
- Actions: The Bill of Quantities is built from the selected supplier pricing, combined with Triangle Black's labor estimates, subcontractor costs (if any), project management fees, and overhead allocation. Each BOQ line item includes a description, unit of measure, quantity, unit cost, and total cost. The BOQ is organized by engineering discipline and work category for clarity.
- Data Captured: BOQ line items (description, unit, quantity, unit cost, total), subtotals by discipline, total project cost.
- Decision Points: None at this step.
- Exit Criteria: Complete BOQ is prepared with all line items costed.
- Software Module: Quotations (BOQ builder, cost calculation)

**Step 9: Cost Calculation and Margin Application**
- Actor: Sales Representative
- Actions: The total cost is calculated from the BOQ. Triangle Black's margin is applied according to the pricing framework: standard margin rate for typical projects, premium margin for high-risk or high-complexity projects, competitive margin for strategic opportunities. The final selling price is the cost plus margin. The margin percentage is displayed for review by the approval workflow.
- Data Captured: Total cost, margin rate applied, margin amount, final selling price, margin category (standard, premium, competitive).
- Decision Points: Is the applied margin within the approved range for this opportunity type? YES -- advance to Step 10. NO -- the quotation will require CEO-level approval (handled in Step 10).
- Exit Criteria: Final pricing is calculated with margin applied.
- Software Module: Quotations (cost calculation, margin application, margin compliance check)

**Step 10: Internal Approval**
- Actor: Sales Manager, then CEO (if threshold exceeded)
- Actions: The completed quotation is submitted for approval through the workflow. If the margin is within the standard approved range (defined in the pricing framework), Sales Manager approval is sufficient. If the margin is below the minimum threshold or above the maximum threshold, or if the total value exceeds the manager's authority limit, CEO approval is required. The approver reviews the quotation for completeness, accuracy, margin compliance, and strategic alignment. The approver may approve, reject, or request modifications.
- Data Captured: Approval status, approver identity, approval timestamp, approval comments, rejection reason (if rejected), modification requests (if returned for revision).
- Decision Points: Is the quotation approved? YES -- advance to Step 11. NO (rejected) -- return to Step 9 for revision. NO (returned for modification) -- address specific issues and resubmit.
- Exit Criteria: Quotation has received all required approvals.
- Software Module: Quotations (approval workflow, threshold checking, notification)

**Step 11: Client Quotation Prepared and Sent**
- Actor: Sales Representative
- Actions: The approved quotation data is formatted into a professional proposal document using the Quotations module's template engine. The proposal includes the executive summary, scope of work, BOQ, technical specifications, timeline, payment terms, and warranty terms. The proposal is delivered to the client via email, portal, or in-person presentation.
- Data Captured: Quotation document (PDF), delivery method, delivery date, quotation validity period.
- Decision Points: None at this step.
- Exit Criteria: Quotation has been delivered to the client.
- Software Module: Quotations (document generation, delivery tracking)

**Step 12: Follow-up and Revision (if needed)**
- Actor: Sales Representative
- Actions: The sales representative follows up with the client after quotation delivery to address questions, provide clarifications, and gauge the client's response. If the client requests revisions (scope changes, pricing adjustments, term modifications), the sales representative revises the quotation, creating a new version that preserves the full revision history. Revisions may require re-running the approval workflow if the changes affect margin or total value significantly.
- Data Captured: Follow-up notes, client feedback, revision requests, new quotation versions.
- Decision Points: Does the client accept? YES -- advance to Step 13. Does the client request revisions? YES -- revise and return to follow-up. Has the quotation expired without response? YES -- mark as lost and archive.
- Exit Criteria: Client accepts the quotation.
- Software Module: Quotations (version control, revision tracking), CRM (communication log)

**Step 13: Acceptance and Contract Generation**
- Actor: Sales Representative, Legal
- Actions: The client's acceptance is confirmed in writing. The accepted quotation is converted into a contract document that formalizes the scope, pricing, timeline, payment terms, SLAs, and legal provisions. The contract is prepared for signature by both parties.
- Data Captured: Acceptance confirmation, contract document, contract number.
- Decision Points: None at this step.
- Exit Criteria: Contract is generated and ready for signature.
- Software Module: Quotations (acceptance recording, contract generation), CRM (opportunity update)

---

### 2.3 Supplier RFQ Workflow

This workflow governs the process of sourcing materials and equipment from Triangle Black's supplier network. It is triggered by the RFQ-to-Quotation workflow and the Procurement Management module.

**Step 1: Material Requirement Identified**
- Actor: Project Manager, Procurement Coordinator, or Maintenance Engineer
- Actions: A requirement for materials or equipment is identified through a project BOQ, a maintenance work order, a client procurement request, or a stock replenishment trigger. The requirement is documented with technical specifications, quantities, required delivery date, and delivery location. For project requirements, the requirement is linked to the project budget. For maintenance requirements, the requirement is linked to the work order.
- Data Captured: Requirement description, technical specifications, quantity, unit of measure, required delivery date, delivery location, linked project or work order, budget allocation.
- Decision Points: None at this step.
- Exit Criteria: Material requirement is fully documented and linked to the source trigger.
- Software Module: Procurement Management (purchase requisition), Projects (budget linkage)

**Step 2: Supplier Shortlist**
- Actor: Procurement Coordinator
- Actions: The procurement coordinator identifies qualified suppliers for the required material from the Supplier Management module. The shortlist considers the supplier's category specializations, geographic coverage (ability to deliver to the hotel location), current performance ratings, and past pricing history. A minimum of three suppliers is targeted for competitive evaluation.
- Data Captured: Shortlisted supplier list, selection rationale, supplier performance ratings at time of shortlisting.
- Decision Points: Are there sufficient qualified suppliers? YES -- proceed. NO -- identify new suppliers or consider direct procurement.
- Exit Criteria: Supplier shortlist of at least two suppliers is confirmed.
- Software Module: Supplier Management (supplier search, performance ratings), Procurement Management (supplier assignment)

**Step 3: RFQ Document Prepared**
- Actor: Procurement Coordinator (with Engineering input)
- Actions: A formal RFQ document is prepared specifying the required materials, technical standards, quantities, delivery requirements, quotation format requirements, submission deadline, and evaluation criteria. The RFQ includes enough technical detail for suppliers to provide accurate pricing without ambiguity. Engineering review ensures specifications are complete and unambiguous.
- Data Captured: RFQ document with full specifications, evaluation criteria, submission deadline.
- Decision Points: None at this step.
- Exit Criteria: RFQ document is complete and reviewed by engineering.
- Software Module: Procurement Management (RFQ template, document generation)

**Step 4: RFQ Sent to Suppliers**
- Actor: Procurement Coordinator
- Actions: The RFQ is transmitted to shortlisted suppliers via email or (in V2+) through the supplier portal. Transmission is confirmed, and the deadline is tracked. Suppliers are asked to confirm receipt and acknowledge the deadline.
- Data Captured: RFQ transmission date, supplier confirmations, deadline date.
- Decision Points: None at this step.
- Exit Criteria: RFQ has been sent to all shortlisted suppliers.
- Software Module: Procurement Management (RFQ transmission, deadline tracking)

**Step 5: Quotation Received**
- Actor: Procurement Coordinator
- Actions: Supplier quotations are received and registered in the system. Each quotation is checked for completeness: all items priced, delivery lead time stated, payment terms specified, quotation validity period included, and required certifications or compliance documents attached. Incomplete quotations may be returned for completion at the procurement coordinator's discretion.
- Data Captured: Supplier quotation, line-item pricing, delivery lead time, payment terms, warranty, validity period, compliance documents.
- Decision Points: Have at least two quotations been received? YES -- advance. NO -- extend deadline or contact additional suppliers.
- Exit Criteria: Minimum two complete supplier quotations are available.
- Software Module: Procurement Management (quotation registration)

**Step 6: Technical Evaluation**
- Actor: Senior Engineer or designated Technical Reviewer
- Actions: Each supplier's offering is evaluated for technical compliance. The evaluation verifies that the offered product meets the specified performance requirements, carries appropriate certifications (CE, ISO, manufacturer authorization for the Egyptian market), is compatible with the existing system or project specifications, and comes from a manufacturer with established regional support infrastructure. The technical evaluation produces a pass/fail assessment for each supplier and each line item.
- Data Captured: Technical evaluation result per supplier per item, pass/fail status, technical comments, disqualification reasons.
- Decision Points: Does at least one supplier pass technical evaluation? YES -- advance. NO -- revise specifications and reissue RFQ.
- Exit Criteria: At least one technically compliant supplier is identified.
- Software Module: Procurement Management (technical evaluation recording)

**Step 7: Commercial Comparison**
- Actor: Procurement Coordinator
- Actions: The technically qualified quotations are compared on total price, unit price for each item, delivery lead time, payment terms, warranty duration and scope, and historical supplier performance. A commercial comparison matrix is generated. The recommended supplier is selected based on the best combination of price, delivery reliability, warranty, and track record. The procurement coordinator documents the selection rationale.
- Data Captured: Commercial comparison matrix, supplier ranking, recommended supplier, selection rationale.
- Decision Points: None at this step.
- Exit Criteria: Recommended supplier is identified with documented rationale.
- Software Module: Procurement Management (comparison matrix, supplier selection)

**Step 8: PO Prepared and Approved**
- Actor: Procurement Coordinator, Approving Manager
- Actions: A purchase order is generated from the selected supplier's quotation and the original material requirement. The PO includes item descriptions, quantities, unit prices, total value, delivery requirements, payment terms, and any special conditions. The PO is routed through the approval workflow: standard POs within the procurement coordinator's authority limit are auto-approved; POs above the limit require manager approval; POs above the manager's limit require Head of Operations or CEO approval.
- Data Captured: PO document, approval chain, approval status, approved PO.
- Decision Points: Is the PO approved? YES -- advance. NO -- revise and resubmit or cancel.
- Exit Criteria: Approved purchase order is ready for transmission.
- Software Module: Procurement Management (PO generation, approval workflow)

**Step 9: PO Sent to Supplier**
- Actor: Procurement Coordinator
- Actions: The approved PO is transmitted to the selected supplier via email or (in V2+) through the supplier portal. The supplier is asked to confirm acceptance and provide an expected delivery date. The PO status is updated to "Sent" and the system begins tracking the expected delivery timeline.
- Data Captured: PO transmission date, supplier acknowledgment, confirmed delivery date.
- Decision Points: Did the supplier accept the PO? YES -- advance. NO -- negotiate or select alternative supplier.
- Exit Criteria: PO is accepted by the supplier with confirmed delivery date.
- Software Module: Procurement Management (PO transmission, delivery tracking)

**Step 10: Delivery Tracked and Received**
- Actor: Procurement Coordinator, Receiving Engineer (on-site)
- Actions: The delivery is tracked from supplier dispatch through arrival at the hotel property. For international shipments, tracking covers manufacturing progress, shipping, customs clearance, and inland transport. Upon arrival, the receiving engineer verifies the delivery against the PO: correct items, correct quantities, no visible damage, correct documentation (certificates, manuals, warranty cards). Delivery is confirmed in the system with photographs.
- Data Captured: Delivery status updates, delivery confirmation, received quantity vs. ordered quantity, damage report (if any), delivery photographs.
- Decision Points: Is the delivery complete and undamaged? YES -- advance to Step 11. NO -- document discrepancies and initiate claim or replacement.
- Exit Criteria: Delivery is confirmed as received and complete (or discrepancy is documented).
- Software Module: Procurement Management (delivery tracking, goods receipt)

**Step 11: Quality Inspection**
- Actor: Quality Inspector or Senior Engineer
- Actions: Received materials undergo quality inspection. The inspection verifies that items match the PO specifications (model numbers, ratings, certifications), are free from manufacturing defects, include all required accessories and documentation, and are in appropriate packaging condition. Inspection results are documented with photographs.
- Data Captured: Inspection result (accepted / rejected / accepted with reservations), inspection notes, defect photographs, certificate verification.
- Decision Points: Does the material pass quality inspection? YES -- advance to Step 12. NO -- reject and initiate return process.
- Exit Criteria: Material is accepted for use.
- Software Module: Procurement Management (quality inspection recording)

**Step 12: Payment Processed**
- Actor: Finance Team
- Actions: The three-way match (PO, delivery confirmation, supplier invoice) is verified. If all three documents align, payment is scheduled according to the agreed payment terms. Payment is processed and recorded in the system. The PO is closed.
- Data Captured: Invoice number and amount, three-way match result, payment date, payment reference, PO closure.
- Decision Points: Does the three-way match pass? YES -- process payment. NO -- resolve discrepancy before payment.
- Exit Criteria: Payment is processed and PO is closed.
- Software Module: Procurement Management (invoice matching, PO closure), Financial Management (V2) (payment processing)

---

### 2.4 Project Execution Workflow

This workflow governs the complete lifecycle of a capital engineering project from contract signing to final handover and closure. It is the most complex workflow in the Triangle Black operational ecosystem.

**Step 1: Contract Signed / Project Initiated**
- Actor: Project Manager
- Actions: The signed contract is received from the sales team. The Project Manager reviews the contract scope, timeline, budget, and terms. A project record is created in the Projects module with all contract details. The project is assigned a project number, a project type (HVAC, electrical, fire safety, kitchen, renovation, pre-opening), and a priority level. The project team is notified of the new engagement.
- Data Captured: Project number, project name, client, contract value, contract scope summary, start date, end date, project type, priority, assigned project manager.
- Decision Points: None at this step.
- Exit Criteria: Project record is created with all contract details and a project manager is assigned.
- Software Module: Projects (project creation), CRM (opportunity-to-project handoff)

**Step 2: Project Kickoff**
- Actor: Project Manager, Delivery Team, Client Stakeholders
- Actions: A formal kickoff meeting is conducted with the Triangle Black delivery team and the client's operational stakeholders (Director of Engineering, GM for strategic projects). The meeting covers: scope confirmation, milestone schedule review, communication protocol (frequency, channels, escalation), site access and logistics, safety requirements, and any client-specific constraints. Meeting minutes are distributed and stored in the project file.
- Data Captured: Kickoff meeting minutes, confirmed milestone schedule, communication protocol, site logistics plan, safety plan, key contact list.
- Decision Points: None at this step.
- Exit Criteria: Kickoff meeting is conducted and minutes are distributed.
- Software Module: Projects (milestone creation, document storage, communication log)

**Step 3: Team Assigned and Detailed Planning**
- Actor: Project Manager
- Actions: The project manager assigns team members based on the project's engineering requirements. A detailed project plan is developed, breaking the scope into tasks and sub-tasks with dependencies, resource assignments, and deadlines. The plan identifies critical path activities and schedule risks. Procurement requirements are identified and linked to the procurement workflow. The project budget is broken down by milestone and cost category (materials, labor, subcontractors, overhead).
- Data Captured: Task list with assignments and deadlines, dependency relationships, procurement requirements list, milestone budget breakdown, resource allocation plan, risk register initial entries.
- Decision Points: None at this step.
- Exit Criteria: Detailed project plan is complete and team is assigned.
- Software Module: Projects (task management, resource allocation, milestone planning), Procurement Management (linked procurement requirements)

**Step 4: Procurement Initiated**
- Actor: Project Manager, Procurement Coordinator
- Actions: Material and equipment requirements identified in the planning phase are submitted as procurement requests. Each request specifies the item, quantity, required delivery date (aligned with the project schedule), and project budget allocation. The procurement workflow (Workflow 2.3) is initiated for each requirement. The project manager monitors procurement status to identify any delays that may impact the project schedule.
- Data Captured: Procurement requests linked to project, expected delivery dates, procurement status updates.
- Decision Points: Are all procurement items ordered? YES -- monitor delivery. Are there procurement delays? YES -- assess schedule impact and develop mitigation plan.
- Exit Criteria: All required materials and equipment are on order with confirmed delivery dates.
- Software Module: Projects (procurement status tracking), Procurement Management (PO creation and tracking)

**Step 5: Materials Delivered and Verified**
- Actor: Receiving Engineer, Project Manager
- Actions: Materials and equipment are received at the hotel site, inspected for quality and completeness, and verified against the project BOQ. Any discrepancies or damage are documented and resolved through the procurement workflow. Materials are stored on-site in designated staging areas, protected from damage and environmental exposure. The project manager confirms that all materials required for the upcoming installation phase are available on-site.
- Data Captured: Delivery confirmations, quality inspection results, material staging locations, material availability status.
- Decision Points: Are all materials for the current phase available and accepted? YES -- advance to Step 6. NO -- expedite missing items or adjust schedule.
- Exit Criteria: All materials for the current installation phase are on-site, accepted, and ready for use.
- Software Module: Procurement Management (delivery confirmation, quality inspection), Projects (material readiness tracking)

**Step 6: Installation / Execution Phase**
- Actor: Installation Team (Engineers and Technicians), Project Manager
- Actions: The on-site installation or execution work begins according to the project plan. Work is performed in coordination with the hotel's operations team to minimize guest impact. Daily progress logs are maintained, documenting work completed, issues encountered, and work planned for the next day. Photographs are taken of all significant work stages. The project manager conducts regular site visits to monitor progress, quality, and safety.
- Data Captured: Daily progress logs, progress photographs, work completion records, issue and risk register updates, labor hours logged, materials consumed.
- Decision Points: Is the work progressing according to plan? YES -- continue. Are there schedule delays? YES -- assess impact and implement recovery actions. Are there quality issues? YES -- document and resolve immediately. Are there safety incidents? YES -- follow incident protocol and report.
- Exit Criteria: All planned installation/execution work for the current phase is complete.
- Software Module: Projects (progress tracking, daily logs, photo upload, issue/risk register)

**Step 7: Quality Checks**
- Actor: Quality Inspector or Senior Engineer, Project Manager
- Actions: At defined hold points in the project plan, quality inspections are conducted to verify that completed work meets specifications, brand standards, and applicable codes. Inspections cover workmanship quality, material compliance, safety compliance, and aesthetic standards. Inspection results are documented with pass/fail status and photographs. Any deficiencies are recorded and assigned for correction.
- Data Captured: Quality inspection checklists, pass/fail results, deficiency descriptions, corrective action assignments, inspection photographs.
- Decision Points: Does the work pass quality inspection? YES -- advance to next phase. NO -- corrective actions are assigned and must be completed before re-inspection.
- Exit Criteria: All quality inspections for the current phase pass.
- Software Module: Projects (quality inspection checklists, deficiency tracking)

**Step 8: Snag List Prepared**
- Actor: Project Manager, Quality Inspector
- Actions: As the project approaches completion, a comprehensive snag list is prepared. The snag list is developed through a systematic walkthrough of all work areas, identifying any incomplete items, defects, finish issues, or deviations from specifications. Each snag item is categorized by priority (A: must resolve before handover, B: resolve within warranty period, C: optional improvement) and assigned a responsible party and deadline.
- Data Captured: Snag list with item descriptions, locations, photographs, priority categories, responsible parties, deadlines.
- Decision Points: None at this step.
- Exit Criteria: Complete snag list is prepared and reviewed.
- Software Module: Projects (snag list management)

**Step 9: Snag Resolution**
- Actor: Installation Team, Project Manager
- Actions: Snag items are resolved in priority order. Category A items (must resolve before handover) are addressed immediately. Each resolved item is documented with before and after photographs. The project manager verifies resolution and updates the snag list status. Resolution progress is communicated to the client.
- Data Captured: Resolution evidence (photographs), resolution dates, verification status.
- Decision Points: Are all Category A items resolved? YES -- advance to Step 10. NO -- continue resolution and communicate revised handover date to client.
- Exit Criteria: All Category A snag items are resolved and verified.
- Software Module: Projects (snag item resolution, status tracking, client communication)

**Step 10: Client Walkthrough and Handover**
- Actor: Project Manager, Client's Director of Engineering, Client's GM
- Actions: A formal walkthrough is conducted with the client's team to review the completed project, present the snag list status, and deliver the handover documentation package. The handover package includes: as-built drawings, equipment warranties and certificates, operation and maintenance manuals, commissioning reports, equipment inventory, recommended maintenance schedule, and training records. The client reviews and signs the handover acceptance form.
- Data Captured: Client walkthrough notes, handover document delivery acknowledgment, client sign-off on handover acceptance form, any outstanding items agreed with client.
- Decision Points: Does the client accept the handover? YES -- advance to Step 11. NO -- document client concerns and resolve.
- Exit Criteria: Client has signed the handover acceptance form.
- Software Module: Projects (handover checklist, client sign-off, document delivery)

**Step 11: Training Delivered**
- Actor: Senior Engineer or designated Trainer
- Actions: Operator training is delivered to the hotel's engineering team on all new equipment and systems. Training covers safe operation, routine maintenance procedures, basic troubleshooting, and emergency response. Training materials are provided to the hotel. Attendance is recorded and acknowledged by the hotel's Director of Engineering.
- Data Captured: Training topics, attendance records, training materials delivered, attendee acknowledgment signatures.
- Decision Points: None at this step.
- Exit Criteria: All planned training sessions are delivered and acknowledged.
- Software Module: Projects (training records)

**Step 12: Project Closed**
- Actor: Project Manager, Finance Team
- Actions: The project is formally closed. All snag items are resolved or transferred to the warranty management process. The final project budget is reconciled (planned vs. actual). The project archive is completed with all documentation. A final project summary report is generated. Client satisfaction feedback is collected. Revenue recognition is confirmed with the finance team. The project status is set to "Closed."
- Data Captured: Final budget reconciliation, project closure report, client satisfaction rating, revenue recognition confirmation, project archive.
- Decision Points: None at this step.
- Exit Criteria: Project is closed, archived, and all financial and administrative activities are complete.
- Software Module: Projects (project closure, archive), Quotations/CRM (revenue confirmation), Executive Dashboard (project profitability data)

---

### 2.5 Site Survey Workflow

This workflow governs the process of conducting a comprehensive engineering assessment of a hotel property. It is a sub-process of the Sales Pipeline Workflow (triggered at Step 5) but is documented separately due to its technical complexity and operational significance.

**Step 1: Survey Request Received**
- Actor: Sales Representative
- Actions: Following a successful needs assessment meeting, the sales representative requests a site survey for the qualified opportunity. The request includes the hotel details, the engineering disciplines to be assessed, any specific concerns raised by the client, and the desired survey date. The request is submitted to the Engineering Director for team assignment.
- Data Captured: Survey request details, opportunity reference, required disciplines, client concerns, desired date.
- Decision Points: None at this step.
- Exit Criteria: Survey request is submitted and acknowledged by the Engineering Director.
- Software Module: CRM (survey request linked to opportunity)

**Step 2: Survey Team Assigned**
- Actor: Engineering Director
- Actions: The Engineering Director reviews the survey request and assigns the appropriate survey team based on the required disciplines and the hotel's location. For a full survey, the team typically includes a senior mechanical engineer (HVAC, chillers, boilers), a senior electrical engineer (power distribution, generators, lighting), and a general engineering assessor (fire safety, plumbing, kitchen, laundry, pools). For a focused survey, only the relevant discipline engineers are assigned. Travel and logistics are coordinated.
- Data Captured: Assigned team members, roles, travel arrangements, survey schedule.
- Decision Points: Is the required expertise available? YES -- proceed. NO -- reschedule or engage external consultant.
- Exit Criteria: Survey team is assigned with confirmed availability and travel arrangements.
- Software Module: CRM (survey assignment), Administration (resource availability)

**Step 3: Pre-Survey Preparation**
- Actor: Survey Team Leader
- Actions: The survey team leader reviews all available information about the hotel: the needs assessment notes, any existing documentation provided by the client (as-built drawings, equipment lists, previous engineering reports), the hotel's brand standards (if known), and the survey templates for each discipline to be assessed. Equipment-specific checklists are prepared for the known major systems. The team leader confirms the survey schedule with the client's Director of Engineering.
- Data Captured: Pre-survey research notes, customized checklists, confirmed survey agenda.
- Decision Points: None at this step.
- Exit Criteria: Survey team is prepared with all available information and customized checklists.
- Software Module: CRM (opportunity data access, survey template access)

**Step 4: On-Site Survey Execution**
- Actor: Survey Team (all assigned engineers)
- Actions: The survey team conducts the on-site assessment over one or more days, depending on the property size and scope. Each engineer inspects their assigned systems: the mechanical engineer assesses chiller plants, AHUs, FCUs, cooling towers, boilers, and BMS controls; the electrical engineer assesss main switchgear, transformers, generators, distribution panels, and lighting; the general assessor evaluates fire alarm and suppression systems, kitchen equipment, laundry equipment, plumbing systems, pool equipment, and water treatment. Each finding is documented with location, description, severity rating, and photographic evidence. The team meets with the hotel's Chief Engineer to discuss operational history, recurring issues, and maintenance practices.
- Data Captured: Equipment inventory per discipline, condition assessments, findings with severity ratings, photographs per finding, Chief Engineer interview notes, maintenance history observations.
- Decision Points: None at this step (data collection phase).
- Exit Criteria: All planned areas and systems have been inspected and documented.
- Software Module: CRM (survey data entry, photo upload, equipment inventory capture)

**Step 5: Equipment Inventory Compiled**
- Actor: Survey Team Leader
- Actions: All equipment data collected during the on-site survey is compiled into a structured equipment inventory. Each item is recorded with: equipment name, category, brand, model, serial number, installation date (if available), rated capacity, location within the property, condition assessment (excellent, good, fair, poor, critical), estimated remaining useful life, and recommended action (maintain, repair, replace, upgrade). The inventory is reviewed for completeness and accuracy.
- Data Captured: Structured equipment inventory with all fields completed per item.
- Decision Points: None at this step.
- Exit Criteria: Complete equipment inventory is compiled and reviewed.
- Software Module: CRM (equipment inventory form, data export)

**Step 6: Condition Assessment and Findings Documentation**
- Actor: Survey Team Leader (with input from all team members)
- Actions: The survey findings are consolidated and organized by engineering discipline and severity. Critical findings (immediate safety or compliance risk) are highlighted for urgent client communication. High-severity findings (approaching failure or non-compliance within 6 months) are documented with recommended actions and estimated cost ranges. Medium and low findings are documented for the complete report. Each finding includes a clear description, the affected location and equipment, the severity justification, and the recommended course of action.
- Data Captured: Consolidated findings report organized by discipline and severity, recommended actions, estimated cost ranges for each finding category.
- Decision Points: None at this step.
- Exit Criteria: All findings are documented with severity, recommendations, and cost estimates.
- Software Module: CRM (findings documentation, report assembly)

**Step 7: Survey Report Prepared and Delivered**
- Actor: Survey Team Leader, Sales Representative
- Actions: A professional survey report is prepared from the structured data, including an executive summary for GM and ownership-level review, detailed findings by discipline, the complete equipment inventory, photographic evidence of key findings, and prioritized recommendations with cost estimates. The report is reviewed by the Engineering Director for accuracy and completeness, then delivered to the client by the sales representative in a presentation meeting. The report delivery triggers the quotation preparation process.
- Data Captured: Survey report document (PDF), delivery date, client meeting notes, client feedback on the report.
- Decision Points: None at this step.
- Exit Criteria: Survey report is delivered to the client and the quotation process is initiated.
- Software Module: CRM (report generation from survey data, delivery tracking), Quotations (triggered for quotation preparation)

---

### 2.6 Client Onboarding Workflow

This workflow governs the structured process of bringing a new client into the Triangle Black operational partnership. It applies primarily to operational partnership engagements and project engagements that transition to ongoing relationships.

**Step 1: Contract Signed / Onboarding Triggered**
- Actor: Operations Manager or Account Manager
- Actions: The signed contract is received from the sales team. The Operations Manager reviews the contract terms to understand the scope of services, SLA commitments, and any client-specific requirements. A client onboarding record is created and the onboarding process is initiated with a target completion date.
- Data Captured: Onboarding record, contract reference, onboarding target date, assigned onboarding manager.
- Decision Points: None at this step.
- Exit Criteria: Onboarding record is created and onboarding manager is assigned.
- Software Module: CRM (client creation from opportunity), Administration (client provisioning)

**Step 2: Client Record Created**
- Actor: Operations Manager
- Actions: A comprehensive client record is created in the platform, including the client organization details (hotel name, brand, ownership group), property details (location, room count, facility types), key contacts (GM, Director of Engineering, Procurement Manager, Finance contact, ownership representative), and contract details (scope, SLAs, payment terms). The property hierarchy is configured (property, buildings, floors, zones) to support the asset registry.
- Data Captured: Full client profile, property details, contact directory, contract summary, property hierarchy.
- Decision Points: None at this step.
- Exit Criteria: Client record is complete with all required fields populated.
- Software Module: Administration (client and property creation), CRM (contact management)

**Step 3: Portal Access Provisioned**
- Actor: Operations Manager
- Actions: User accounts are created for each designated client stakeholder. Each account is assigned the appropriate role (GM View, Engineering Director View, Finance View, Ownership View) which determines their portal access and data visibility. Initial login credentials are generated and communicated to each user through a secure channel. Users are guided through their first login and a brief orientation on portal navigation.
- Data Captured: User accounts, role assignments, initial login status, orientation completion.
- Decision Points: None at this step.
- Exit Criteria: All designated client users have active portal accounts and have completed initial login.
- Software Module: Administration (user creation, role assignment), Client Portal (access provisioning)

**Step 4: Introduction Meeting Conducted**
- Actor: Operations Manager, Account Manager, Client's Director of Engineering, Client's GM
- Actions: A formal introduction meeting is conducted between the Triangle Black operational team and the client's key stakeholders. The meeting covers: introduction of the Triangle Black team members who will serve the account, review of the partnership scope and SLA commitments, agreement on communication protocols (meeting frequency, escalation paths, emergency contacts), overview of the client portal and its capabilities, and discussion of immediate priorities and any urgent engineering needs.
- Data Captured: Meeting minutes, communication protocol agreement, escalation matrix, immediate priorities list.
- Decision Points: None at this step.
- Exit Criteria: Introduction meeting is conducted and minutes are distributed.
- Software Module: CRM (meeting documentation), Client Portal (demonstration)

**Step 5: Existing Documentation Collected**
- Actor: Account Manager, Client's Director of Engineering
- Actions: Triangle Black requests and collects existing engineering documentation from the client. This includes as-built drawings (mechanical, electrical, plumbing, fire protection), equipment manuals and warranty certificates, existing maintenance logs and schedules, previous engineering assessment reports, compliance certificates and inspection reports, and supplier and contractor contact lists. All documentation is digitized and stored in the client's document library in the platform.
- Data Captured: Document inventory, digitized documents linked to the client record.
- Decision Points: None at this step.
- Exit Criteria: All available engineering documentation is collected and stored in the platform.
- Software Module: Projects/Document Management (document upload and organization), Asset Registry (document linkage)

**Step 6: Equipment Inventory Imported**
- Actor: Operations Manager, Engineering Team
- Actions: The client's existing equipment inventory (if available from documentation or the site survey) is imported into the Asset Registry. Each equipment item is created as an asset record with all available details (name, category, brand, model, serial number, location, installation date, warranty information). Equipment that was not documented is identified for future capture during maintenance activities. The asset hierarchy is configured to match the property's physical structure.
- Data Captured: Asset records in the Asset Registry, asset hierarchy, asset categorization, warranty tracking data.
- Decision Points: None at this step.
- Exit Criteria: All documented equipment is imported into the Asset Registry.
- Software Module: Asset Registry (asset creation, hierarchy configuration, data import)

**Step 7: SLAs Confirmed and Configured**
- Actor: Operations Manager
- Actions: The SLA commitments from the contract are configured in the platform. This includes defining response time targets by priority level (emergency, urgent, standard), resolution time targets, maintenance compliance targets, reporting schedules, and escalation thresholds. SLA parameters are configured per the specific contract terms, as different clients may have different SLA commitments.
- Data Captured: SLA definitions (response times, resolution times, compliance targets), escalation rules, reporting schedules.
- Decision Points: None at this step.
- Exit Criteria: All SLAs are configured in the platform and aligned with the contract.
- Software Module: Work Orders (SLA configuration), Preventive Maintenance (compliance targets), Notification Engine (escalation rules)

**Step 8: Communication Channels Established**
- Actor: Operations Manager, Account Manager
- Actions: Ongoing communication channels are established between Triangle Black and the client's team. This includes configuring the client portal communication thread, setting up email distribution lists for regular reports, establishing WhatsApp groups for urgent operational communication (if agreed in the communication protocol), and scheduling the first business review meeting. All channels are documented in the client record.
- Data Captured: Communication channel configurations, distribution lists, scheduled meeting cadence.
- Decision Points: None at this step.
- Exit Criteria: All planned communication channels are active and documented.
- Software Module: Client Portal (communication thread), Notification Engine (email distribution), CRM (meeting scheduling)

**Step 9: First Report Scheduled**
- Actor: Operations Manager
- Actions: The schedule for the first operational report is set. The report template is configured based on the contract requirements and the client's preferences. The report generation workflow is tested to ensure it produces accurate output from the available data. The first report delivery date is confirmed with the client.
- Data Captured: Report schedule, report template configuration, first report delivery date.
- Decision Points: None at this step.
- Exit Criteria: First report is scheduled and report generation is tested.
- Software Module: Executive Dashboard (report configuration), Client Portal (report delivery)

**Step 10: Onboarding Complete**
- Actor: Operations Manager
- Actions: The onboarding checklist is reviewed to confirm all steps are complete. The onboarding record is marked as complete. The client's status is updated from "Onboarding" to "Active." The account is transitioned from the onboarding manager to the assigned Account Manager for ongoing management. A summary of the onboarding is shared with the Triangle Black leadership team.
- Data Captured: Onboarding completion date, checklist confirmation, transition to Account Manager, onboarding summary.
- Decision Points: None at this step.
- Exit Criteria: All onboarding steps are complete and the client is active.
- Software Module: CRM (client status update), Administration (account assignment)

---

### 2.7 Quotation Approval Workflow

This workflow governs the internal approval process for quotations before they are delivered to clients. It is a sub-process of the RFQ-to-Quotation Workflow (triggered at Step 10) but is documented separately due to its decision-tree structure and financial control importance.

**Step 1: Quotation Drafted**
- Actor: Sales Representative
- Actions: The sales representative completes the quotation with full BOQ, technical specifications, pricing, and margin calculations. The quotation is reviewed for completeness and accuracy before submission for approval.
- Data Captured: Complete quotation with BOQ, pricing, margin calculations.
- Decision Points: None at this step.
- Exit Criteria: Quotation is complete and ready for approval.
- Software Module: Quotations (quotation drafting, cost calculation, margin application)

**Step 2: Margin Check**
- Actor: System (automated)
- Actions: The system automatically checks the quotation's margin percentage against the approved margin range for the quotation's service category and risk level. The approved margin ranges are defined in the pricing framework configuration.
- Data Captured: Calculated margin percentage, approved margin range, margin compliance status.
- Decision Points: Is the margin within the approved range? YES -- proceed to Step 3. NO -- proceed to Step 5 (CEO review required or revision needed).
- Exit Criteria: Margin compliance status is determined.
- Software Module: Quotations (automated margin check, pricing framework configuration)

**Step 3: Manager Review (margin within range)**
- Actor: Sales Manager
- Actions: The Sales Manager reviews the quotation for completeness, accuracy, strategic alignment, and margin appropriateness. The manager verifies that the scope is consistent with the client's needs, the pricing is competitive, and the margin meets Triangle Black's profitability requirements. The manager may approve, reject, or request modifications.
- Data Captured: Manager review decision, review comments, review timestamp.
- Decision Points: Does the manager approve? YES -- proceed to Step 4. NO (rejected or returned for modification) -- return to Step 1 with feedback.
- Exit Criteria: Manager approval is obtained.
- Software Module: Quotations (approval workflow, manager approval step)

**Step 4: Quotation Sent to Client**
- Actor: Sales Representative
- Actions: The approved quotation is formatted into a professional proposal document and delivered to the client. The quotation status is updated to "Sent."
- Data Captured: Delivery date, delivery method, quotation validity period.
- Decision Points: None at this step.
- Exit Criteria: Quotation is delivered to the client.
- Software Module: Quotations (document generation, delivery tracking)

**Step 5: CEO Review (margin outside range or above threshold)**
- Actor: CEO
- Actions: When the quotation's margin is below the minimum threshold (indicating a strategic or competitive situation requiring executive approval), above the maximum threshold (indicating an unusual pricing situation), or the total value exceeds the Sales Manager's authority limit, the CEO reviews the quotation. The CEO evaluates the strategic context: Is this a key client acquisition opportunity? Is the margin below target justified by long-term partnership value? Is the pricing competitive against known competitors? The CEO may approve at the quoted margin, approve with conditions, or reject.
- Data Captured: CEO review decision, strategic rationale, conditions (if any), review timestamp.
- Decision Points: Does the CEO approve? YES -- proceed to Step 4. NO (rejected) -- return to Step 1. CEO approves with conditions -- conditions must be addressed before proceeding.
- Exit Criteria: CEO approval is obtained.
- Software Module: Quotations (approval workflow, CEO approval step, authority threshold configuration)

---

### 2.8 Variation Order Workflow

This workflow governs the process of managing changes to an active project's scope, budget, or timeline that were not included in the original contract. Variation orders are a critical control mechanism for margin protection and client relationship management.

**Step 1: Change Request Received**
- Actor: Project Manager (on behalf of client) or Client (direct request)
- Actions: The client requests a change to the project scope. The change may be an addition (new work items not in the original scope), a deletion (removal of scope items), or a modification (change to specifications, materials, or approach). The request is documented with the client's rationale and any supporting information.
- Data Captured: Change request description, client rationale, supporting documents, request date.
- Decision Points: None at this step.
- Exit Criteria: Change request is formally documented.
- Software Module: Projects (variation order request creation)

**Step 2: Change Assessment**
- Actor: Project Manager (with Engineering and Procurement input)
- Actions: The project manager assesses the impact of the requested change on three dimensions: scope (what work is added, removed, or modified), cost (additional material costs, labor costs, subcontractor costs, and the resulting margin impact), and timeline (schedule impact, milestone adjustments, resource reallocation). For significant changes, the engineering team provides a technical feasibility assessment and the procurement team provides cost estimates for additional materials. The assessment produces a clear picture of the change's total impact.
- Data Captured: Scope impact assessment, cost impact assessment (additional cost, margin impact), timeline impact assessment, resource impact assessment, technical feasibility assessment.
- Decision Points: Is the change technically feasible? YES -- proceed. NO -- inform client and discuss alternatives.
- Exit Criteria: Complete impact assessment is documented.
- Software Module: Projects (variation order assessment), Procurement Management (cost estimation)

**Step 3: Internal Review**
- Actor: Project Manager, Head of Operations
- Actions: The impact assessment is reviewed internally. The Head of Operations evaluates whether the change is in Triangle Black's interest (strategic value, margin impact, resource availability, risk implications). For changes that significantly affect margin or involve strategic considerations, the CEO is consulted. The internal review produces a decision on whether to propose the change to the client and at what terms.
- Data Captured: Internal review decision, approval status, terms to propose to client.
- Decision Points: Does Triangle Black accept the change request? YES -- proceed to Step 4. NO -- communicate to client with explanation.
- Exit Criteria: Internal decision is made and terms are defined.
- Software Module: Projects (internal review workflow, approval routing)

**Step 4: VO Quotation Prepared**
- Actor: Project Manager
- Actions: A variation order quotation is prepared, documenting the specific scope change, the additional cost (or credit for scope reductions), the timeline impact, and any changes to warranty or other terms. The VO quotation follows the same professional format as the original project quotation and is linked to the original project record.
- Data Captured: VO quotation with scope change description, cost impact, timeline impact, terms.
- Decision Points: None at this step.
- Exit Criteria: VO quotation is prepared and approved internally.
- Software Module: Quotations (VO quotation generation linked to project), Projects (VO tracking)

**Step 5: Client Approval**
- Actor: Client's authorized representative, Project Manager
- Actions: The VO quotation is presented to the client. The client reviews the scope change, cost impact, and timeline impact. The client may negotiate the terms. Once agreed, the client provides written approval of the variation order. The approval is documented and stored in the project file.
- Data Captured: Client approval document, approved VO terms, approval date.
- Decision Points: Does the client approve the VO? YES -- proceed to Step 6. NO -- VO is cancelled, original scope remains.
- Exit Criteria: Client has approved the variation order in writing.
- Software Module: Projects (VO approval documentation)

**Step 6: Original Scope and Budget Updated**
- Actor: Project Manager
- Actions: The approved variation order is incorporated into the project. The project scope is updated to reflect the change. The project budget is adjusted by the VO amount. The project timeline is revised to reflect any schedule changes. The milestone plan is updated if milestones are affected. All changes are communicated to the project team and the client.
- Data Captured: Updated project scope, revised budget, revised timeline, updated milestone plan, change communication log.
- Decision Points: None at this step.
- Exit Criteria: Project records are fully updated to reflect the approved variation.
- Software Module: Projects (scope update, budget revision, timeline revision, milestone update)

**Step 7: Additional Work Executed**
- Actor: Installation Team, Project Manager
- Actions: The additional (or modified) work defined in the variation order is executed following the same quality and progress tracking processes as the original project scope. Work is documented in daily logs, quality inspections are conducted at hold points, and progress is tracked against the revised plan.
- Data Captured: Work execution records (same as original project workflow).
- Decision Points: None at this step.
- Exit Criteria: All variation order work is completed.
- Software Module: Projects (task management, progress tracking, quality inspection)

**Step 8: Documentation and Invoice Adjustment**
- Actor: Project Manager, Finance Team
- Actions: The project documentation is updated to reflect the variation order: as-built drawings are revised, the equipment inventory is updated, and the final project report includes the VO scope. The client is invoiced for the additional work according to the VO terms and the project payment schedule. The project budget is reconciled to reflect the final actual cost including the variation.
- Data Captured: Updated documentation, VO invoice, final budget reconciliation including VO.
- Decision Points: None at this step.
- Exit Criteria: VO is fully executed, documented, and invoiced.
- Software Module: Projects (documentation update), Financial Management (V2) (invoicing), Quotations (VO financial tracking)

---

## 3. Workflow Cross-References

The following table maps each operational workflow to the bounded context (Domain-Driven Design), the primary software module, the key entities involved, the key APIs required, and the revenue impact of the workflow.

| Workflow | Bounded Context | Primary Software Module | Key Entities | Key APIs | Revenue Impact |
|----------|----------------|------------------------|-------------|----------|----------------|
| Sales Pipeline | Sales | CRM | Lead, Opportunity, Contact, Account | Leads API, Opportunities API, Activities API | Direct: pipeline generation and conversion |
| RFQ-to-Quotation | Sales / Procurement | Quotations | Quotation, RFQ, BOQ, SupplierQuote, Approval | Quotations API, BOQ API, Approval Workflow API | Direct: quotation value and margin |
| Supplier RFQ | Procurement | Procurement Management | SupplierRFQ, SupplierQuote, PurchaseOrder | Supplier RFQ API, PO API | Indirect: cost optimization and margin protection |
| Project Execution | Projects | Projects | Project, Milestone, Task, SnagItem, ProjectDocument | Projects API, Milestones API, Tasks API | Direct: project revenue delivery |
| Site Survey | Sales / Engineering | CRM | Survey, SurveyFinding, EquipmentInventory | Surveys API, Findings API, Equipment API | Enablement: quotation accuracy and credibility |
| Client Onboarding | Client Success | Administration / Client Portal | Client, Property, User, Asset, SLA | Client API, User API, Asset Import API | Enablement: retention foundation |
| Quotation Approval | Sales | Quotations | Quotation, Approval, ApprovalChain | Approval Workflow API, Margin Check API | Protection: margin discipline |
| Variation Order | Projects | Projects / Quotations | VariationOrder, Project, Quotation | VO API, Project Update API | Protection: margin protection and scope control |

### 3.1 Workflow SLA Definitions

Each workflow operates within defined service level agreements that ensure operational discipline. These SLAs are enforced by the platform's Workflow Engine and Notification Hub, with automated escalation when thresholds are breached. The following SLAs apply across all workflows.

| Workflow Step | SLA | Escalation | Measurement |
|--------------|-----|------------|-------------|
| Lead Response (phone/WhatsApp) | 15 minutes | Alert Head of Sales at 10 min, CEO at 20 min | Time from receipt to first response |
| Lead Response (email/web) | 2 hours | Alert Head of Sales at 1.5 hours | Time from receipt to first response |
| Meeting Scheduling | 48 hours from qualification | Alert Head of Sales at 36 hours | Time from qualification to scheduled meeting |
| Site Survey Report Delivery | 5 business days from survey completion | Alert Engineering Director at 4 days | Time from survey end to report delivery |
| Quotation Preparation (standard) | 7 business days from assessment | Alert Head of Sales at 5 days | Time from data availability to quotation submission |
| Quotation Preparation (complex) | 14 business days from assessment | Alert Head of Sales at 10 days | Time from data availability to quotation submission |
| Quotation Approval (manager) | 1 business day | Auto-escalate to CEO at end of day | Time from submission to manager decision |
| Quotation Approval (CEO) | 1 business day | CEO calendar notification | Time from escalation to CEO decision |
| Snag Resolution (Category A) | 5 business days | Alert Project Manager daily | Time from snag identification to verified resolution |
| Client Onboarding Completion | 14 calendar days from contract signing | Alert COO at 10 days | Time from contract signing to onboarding complete |
| Monthly Report Delivery | 5th business day of month | Alert Account Manager on 3rd day | Date of delivery vs. scheduled date |
| Business Review Meeting | Within 10 days of report delivery | Alert Account Manager if unscheduled | Time from report delivery to meeting held |

These SLAs are configured in the platform's System Configuration module and can be adjusted per client contract. The SLA framework ensures that Triangle Black's operational discipline is measurable, enforceable, and continuously improving.

### 3.2 Workflow Interconnections

Workflows do not operate in isolation. The following interconnections define how workflows trigger, feed, and depend on each other. Understanding these interconnections is critical for system design, as data must flow seamlessly across workflow boundaries.

- The **Sales Pipeline Workflow** triggers the **Site Survey Workflow** (Step 5) and the **RFQ-to-Quotation Workflow** (Step 6).
- The **RFQ-to-Quotation Workflow** triggers the **Supplier RFQ Workflow** (Step 4) for each material requirement.
- The **RFQ-to-Quotation Workflow** incorporates the **Quotation Approval Workflow** (Step 10) as a sub-process.
- The **Sales Pipeline Workflow** triggers the **Project Execution Workflow** (Step 8, upon contract signing) for project engagements.
- The **Sales Pipeline Workflow** triggers the **Client Onboarding Workflow** (Step 8, upon contract signing) for operational partnership engagements.
- The **Project Execution Workflow** triggers the **Supplier RFQ Workflow** (Step 4) for procurement requirements.
- The **Project Execution Workflow** incorporates the **Variation Order Workflow** (Step 6) when scope changes arise during execution.
- The **Client Onboarding Workflow** feeds data into the **Client Portal**, which then supports ongoing interactions that may trigger new instances of the **Sales Pipeline Workflow** (expansion opportunities) and the **Supplier RFQ Workflow** (ongoing procurement).

These interconnections create the operational fabric of Triangle Black. The platform's Workflow Engine must orchestrate these handoffs without data loss, context switching, or manual intervention.

---

*These workflows are the operational backbone of Triangle Black. They will be refined through pilot testing with the first hotel clients and updated as the platform evolves from V1 through V3. Every software feature, every API endpoint, and every UI screen should be traceable to one or more steps in these workflows.*