# Business Capability Map

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | CEO / Enterprise Architect |
| Status | Draft |
| Classification | Internal Strategic |
| Last Updated | 2025 |
| Dependencies | Business Architecture Document v1.0, Client Journey Document v2.0 |

---

## 1. What is a Business Capability Map

A business capability map defines WHAT Triangle Black can do -- independent of HOW it does it (processes), WHO does it (organization), or WHAT SYSTEM enables it (technology). This distinction is fundamental to enterprise architecture and is the reason capability maps serve as the most stable and enduring strategic artifact in any business architecture. Processes change when teams reorganize. Systems change when technology evolves. People change when they join or leave. But what a business must be capable of doing -- its capabilities -- changes slowly, only when the business model itself shifts.

For Triangle Black, the capability map is the anchor for every architecture decision. When the product team debates which feature to build next, they reference the capability map to understand which capability they are strengthening. When the sales team identifies a new market opportunity, they check the capability map to determine whether Triangle Black currently has the capability to serve it. When the CEO evaluates an acquisition or partnership, the capability map reveals the gaps that the relationship would fill. When the engineering team designs the domain model, they organize bounded contexts around capabilities, not departments or screens.

The capability map presented below is structured in three levels. Level 1 represents the major business domains -- the broadest categorization of what Triangle Black does. Level 2 represents the capabilities within each domain. Level 3 (described within each capability) provides the specific activities and outcomes that define the capability. Every capability is specific to hospitality engineering in the Egypt and Middle East market. Generic capabilities such as "communication" or "reporting" have been replaced with hospitality-engineering-specific equivalents such as "engineering performance reporting" and "hospitality-specific SLA management."

---

## 2. Capability Map Hierarchy

### 2.1 Level 1: Business Development

This domain encompasses all activities related to generating market awareness, identifying potential hotel clients, and building the relationships and reputation that drive pipeline growth. Business development in the hospitality engineering context is fundamentally different from B2C or generic B2B business development because the sales cycle is long (30-90 days), the decision-making unit is complex (GM, Director of Engineering, ownership group, brand standards team), and the value proposition is operational partnership rather than product purchase.

#### Level 2 Capabilities

**Lead Generation & Capture**
Generate and capture inquiries from hotels and ownership groups across Egypt and the Middle East. This includes managing the public website with hospitality-engineering-specific content and SEO, operating social media channels (LinkedIn, Instagram) with engineering thought leadership content, managing paid advertising campaigns targeting hospitality decision-makers, collecting leads from industry events and conferences, and receiving and logging inbound inquiries from all channels (phone, email, WhatsApp, web forms). The capability must support multi-language lead capture (English and Arabic) and multi-geography targeting (Egypt primary, GCC secondary).

**Market Research & Intelligence**
Monitor and analyze the hospitality engineering market to identify opportunities, track competitive dynamics, and inform strategic decisions. This includes tracking hotel development pipelines (the 143 hotels and 33,926 rooms currently planned in Egypt), monitoring ownership group activity and portfolio changes, analyzing competitor positioning and service offerings, tracking regulatory changes (Egyptian Civil Defense requirements, energy efficiency mandates), and identifying geographic expansion opportunities (Greater Cairo, Hurghada, Alexandria, Saudi Arabia, UAE). Market intelligence feeds both the sales pipeline and the product roadmap.

**Brand Management**
Establish and maintain Triangle Black's brand as the definitive Operational Engineering Partner for hospitality in the Middle East. This includes managing the brand identity and visual standards across all touchpoints, producing engineering thought leadership content (case studies, white papers, technical articles), managing public relations and media relationships, maintaining consistent messaging across website, proposals, reports, and presentations, and ensuring that every client interaction reinforces the "partner, not vendor" positioning. Brand management in this market is particularly important because the hospitality industry's trust dynamics mean that brand reputation directly impacts win rates.

**Partnership Development**
Build strategic relationships with entities that can generate referral business or enhance Triangle Black's service delivery. This includes relationships with hotel brand engineering teams (Hilton Engineering, Marriott Global Design), hospitality consulting firms, ownership groups and asset management companies, equipment manufacturers seeking a regional service partner, and industry associations (Egyptian Hotel Association, AHIC, FIABCI). Partnership development is a long-term investment that compounds over time -- each partnership creates a persistent referral channel and strengthens Triangle Black's market position.

**Event & Networking Management**
Plan and execute Triangle Black's presence at industry events, conferences, and networking forums. This includes identifying relevant events (Arabian Hotel Investment Conference, Hotelier Middle East Awards, brand engineering summits, local hotel association meetings), planning booth presence or speaking engagements, coordinating attendance logistics, capturing leads and contacts from events, and following up with event-sourced leads through the CRM. Events are particularly valuable in the Middle East hospitality market, where personal relationships and face-to-face interactions carry significant weight in business decisions.

---

### 2.2 Level 1: Sales & Commercial

This domain encompasses all activities from initial opportunity identification through contract signing and ongoing commercial relationship management. In the Triangle Black context, "sales" is a misnomer -- this domain manages the process of establishing a new operational partnership, which requires engineering credibility, commercial discipline, and long-term relationship thinking.

#### Level 2 Capabilities

**Opportunity Management**
Track and manage every potential engagement from initial identification through decision. This includes creating and maintaining opportunity records in the CRM, assigning opportunities to the appropriate sales team member, tracking the opportunity through defined stages (lead, qualified, proposal, negotiation, closed), forecasting revenue by probability-weighted pipeline, and managing the opportunity pipeline to ensure sufficient coverage of quarterly and annual revenue targets. Opportunity management must distinguish between project opportunities (one-time capital engagement) and partnership opportunities (ongoing operational relationship), as each has different revenue characteristics, sales cycle dynamics, and success metrics.

**Needs Assessment & Scoping**
Understand and document the full scope of a hotel's engineering challenges and requirements through structured assessment conversations. This includes conducting discovery meetings with hotel decision-makers, documenting engineering pain points by discipline (HVAC, electrical, fire safety, kitchen, laundry, plumbing, pools), understanding the hotel's operational context (seasonality, occupancy patterns, brand standards, ownership structure), identifying budget parameters and decision timelines, and assessing the competitive landscape (who else is bidding, what has the hotel tried before). The needs assessment produces a structured document that feeds the site survey and quotation stages.

**Site Survey & Engineering Assessment**
Conduct comprehensive on-site engineering assessments of hotel properties to document equipment conditions, identify deficiencies, and gather the technical data required for accurate quotations. This includes deploying survey teams with the appropriate engineering disciplines, assessing all major building systems (HVAC, electrical, plumbing, fire safety, kitchen, laundry, pools, water treatment), documenting equipment inventories with brand, model, age, condition, and remaining useful life, photographing and cataloging all findings, producing structured assessment reports with prioritized recommendations, and delivering findings to the client in a professional format. The site survey is the most technically demanding pre-sales activity and is a primary differentiator from competitors who quote without thorough assessment.

**Proposal & Quotation Management**
Prepare, manage, and deliver technical and commercial proposals that win contracts. This includes managing client RFQs, performing technical evaluations of engineering feasibility, conducting commercial evaluations of cost and margin, issuing supplier RFQs for material pricing, building Bills of Quantities (BOQ) with line-item detail, calculating costs with structured margin application, generating proposal documents from templates, managing quotation version control, routing quotations through approval workflows, and tracking quotation status through to acceptance or rejection. The proposal capability must support multiple proposal types: operational partnership proposals, project-specific proposals, and combined proposals that address both ongoing services and capital projects.

**Contract Management**
Manage the contract lifecycle from generation through execution and renewal. This includes generating contract documents from approved quotations, managing contract negotiations and redline processes, securing contract signatures and execution, storing executed contracts with full version history, tracking contract milestones and payment schedules, managing contract amendments and change orders, monitoring contract expiration dates and initiating renewal processes, and maintaining a complete contract repository for legal and operational reference. Contract management must support the complexity of hospitality engineering contracts, which often include performance SLAs, brand compliance requirements, and multi-currency payment terms.

**Pricing & Margin Management**
Establish, govern, and optimize Triangle Black's pricing strategy and margin performance. This includes maintaining pricing models for different service types (operational services, project execution, procurement management, advisory), defining margin target ranges by service category and risk level, approving pricing exceptions for strategic opportunities, analyzing margin performance across the project and service portfolio, benchmarking pricing against market rates and competitive intelligence, and providing pricing guidance to the sales and engineering teams. Margin management is critical because hospitality engineering margins are compressed by intense competition from unstructured local contractors, and disciplined margin control is a key determinant of profitability.

**Client Relationship Management**
Maintain and deepen the relationship with every active hotel client throughout the partnership lifecycle. This includes maintaining complete client profiles with all contacts, roles, and relationship history, tracking client satisfaction through regular surveys and NPS measurement, managing client communication channels (meetings, calls, emails, portal interactions), identifying and acting on expansion opportunities, managing renewal processes, and ensuring that every client touchpoint reinforces the partnership value proposition. Client relationship management in the Triangle Black context extends beyond traditional CRM because the partnership is operational, not transactional -- the client relationship is managed continuously, not just during sales cycles.

---

### 2.3 Level 1: Engineering Services

This domain encompasses all technical engineering capabilities that Triangle Black provides to hotel clients. These capabilities represent the core intellectual property and operational expertise that distinguish Triangle Black from generic contractors and software vendors. Every capability in this domain is specific to the hospitality engineering disciplines required in the Egypt and Middle East operating environment.

#### Level 2 Capabilities

**Engineering Design**
Design engineering solutions for hotel building systems, including HVAC system design for desert climate conditions, electrical distribution system design for hotel loads, plumbing and water supply system design, fire protection system design compliant with NFPA and Egyptian codes, kitchen ventilation and gas system design, and pool and water treatment system design. Engineering design capability is required both for new installations and for retrofit and upgrade projects where existing systems must be modified to meet current standards or improved performance requirements. Design work must account for the extreme operating conditions in the Red Sea corridor -- ambient temperatures above 45 degrees Celsius, high humidity, saline air corrosion, and the continuous 24/7 operational requirements of resort hotels.

**Technical Evaluation**
Evaluate the technical feasibility, risks, and requirements of proposed engineering work. This includes reviewing client specifications and requirements, assessing existing infrastructure capacity and compatibility, identifying technical risks and mitigation strategies, evaluating equipment options against performance and reliability criteria, and providing technical recommendations that balance engineering best practices with the client's budget and timeline constraints. Technical evaluation is a gate function that ensures Triangle Black only commits to work it can deliver to a high standard, protecting both the company's reputation and the client's interests.

**Equipment Specification**
Define detailed technical specifications for hospitality engineering equipment across all major categories. This includes specifying chiller plants (air-cooled and water-cooled, centrifugal and screw compressors), air handling units and fan coil units, cooling towers, boiler systems, commercial kitchen equipment (combi ovens, dishwashers, walk-in coolers, fryers), laundry equipment (washer-extractors, tumble dryers, ironers), fire alarm and detection systems, fire suppression systems (sprinkler, kitchen hood, clean agent), emergency generators, switchgear and transformers, water treatment systems (RO, softening, filtration), and pool equipment (pumps, filters, chemical dosing). Equipment specification must consider the availability of spare parts and service support in the Egyptian market, as equipment from manufacturers without regional representation creates long-term operational risk.

**System Integration Design**
Design the integration between multiple building systems to ensure coordinated operation and optimal performance. This includes BMS (Building Management System) integration across HVAC, electrical, and fire safety systems, fire alarm integration with HVAC shutdown, elevator recall, and door release, emergency power system integration with generator startup and load transfer sequences, and kitchen equipment integration with ventilation and fire suppression systems. System integration is increasingly important as hotel brands require sophisticated building automation and as Triangle Black's own platform (V2+) requires integration with on-site building systems for data collection and performance monitoring.

**Compliance Assessment (ISO, NFPA, ASHRAE)**
Assess hotel engineering systems against applicable codes, standards, and brand requirements. This includes NFPA 101 (Life Safety Code), NFPA 72 (Fire Alarm and Signaling), NFPA 13 (Sprinkler Systems), NFPA 96 (Ventilation Control and Fire Protection of Commercial Cooking Operations), ASHRAE standards for HVAC design and indoor air quality, ISO 9001 (Quality Management, if applicable), ISO 14001 (Environmental Management, for sustainability-focused properties), Egyptian Civil Defense requirements, and brand-specific engineering standards (Hilton Engineering Standards, Marriott Fire Life Safety Standards, Accor Technical Standards). Compliance assessment is both a service offered to clients (identifying and remediating compliance gaps) and an internal quality control function (ensuring Triangle Black's own work meets all applicable standards).

**Engineering Advisory & Consultancy**
Provide strategic engineering advisory services to hotel ownership groups, asset managers, and operators. This includes pre-acquisition engineering due diligence for hotel portfolio investments, capital expenditure planning and prioritization, energy efficiency auditing and improvement recommendations, engineering budget benchmarking against industry standards, and technical support for insurance claims and dispute resolution. Advisory services are a high-margin, relationship-deepening capability that positions Triangle Black as a trusted engineering authority, not merely a service provider.

---

### 2.4 Level 1: Procurement & Supply

This domain encompasses all activities related to sourcing, purchasing, and managing the supply of materials, equipment, and services required to deliver engineering work. Procurement in the hospitality engineering context is uniquely complex because supply chains span multiple countries and continents, lead times vary dramatically by equipment category, and quality consistency is critical in an industry where equipment failure directly impacts guest experience.

#### Level 2 Capabilities

**Supplier Identification & Qualification**
Identify, evaluate, and qualify suppliers for hospitality engineering materials and equipment. This includes maintaining a qualified supplier directory organized by equipment category (HVAC, electrical, fire safety, kitchen, plumbing, pools), evaluating new suppliers against qualification criteria (financial stability, technical capability, quality certifications, delivery reliability, after-sales support), conducting supplier audits for critical categories, and managing supplier performance data from historical orders. Supplier qualification must account for the realities of the Egyptian market, where many suppliers are regional distributors for international manufacturers, and where the quality of local fabrication and installation varies significantly.

**Supplier Relationship Management**
Maintain and develop strategic supplier relationships that ensure reliable supply, competitive pricing, and priority service. This includes managing regular communication with key suppliers, negotiating volume discounts and preferred pricing agreements, resolving supply disputes and quality issues, managing supplier performance reviews, and developing backup supplier options for critical categories to mitigate supply chain risk. In the post-pandemic environment, where global supply chains remain volatile and lead times for hospitality equipment can extend to 16-20 weeks, strong supplier relationships are a significant competitive advantage.

**RFQ & Sourcing**
Issue, manage, and evaluate requests for quotation to secure competitive pricing and appropriate supply terms. This includes preparing RFQ documents with detailed technical specifications, issuing RFQs to qualified suppliers, managing quotation receipt and completeness checking, evaluating supplier quotations on technical merit, commercial terms, and delivery capability, conducting commercial comparison analyses across suppliers, and selecting the optimal supplier based on a balanced scorecard of price, quality, delivery, and relationship factors. The RFQ process must be auditable and transparent, as hospitality procurement is subject to ownership group oversight and, in some cases, international brand procurement policies.

**Purchase Order Management**
Create, issue, and manage purchase orders throughout the procurement lifecycle. This includes generating POs from approved requisitions or project budgets, routing POs through approval workflows based on value thresholds, issuing POs to suppliers in a timely manner, tracking PO status through delivery and invoice matching, managing PO amendments for quantity or specification changes, and closing POs upon completion of the three-way match (PO, delivery confirmation, invoice). Purchase order management must support the complexity of project-based procurement, where a single project may generate dozens of POs to multiple suppliers, all tracked against the project budget.

**Inventory Management (V2)**
Manage inventory of spare parts, consumables, and materials held at hotel properties or Triangle Black warehouses. This includes maintaining stock levels for critical spare parts, managing minimum/maximum stock thresholds, tracking material consumption and replenishment cycles, conducting periodic physical inventory counts, managing material issuance for work orders and projects, and integrating with the procurement workflow for automatic reordering. Inventory management is a V2 capability because V1 focuses on establishing the operational core, and inventory adds significant complexity that is best addressed after the foundational modules are stable.

**Quality Inspection**
Inspect materials and equipment upon delivery to ensure they meet specifications, are undamaged, and are complete. This includes receiving goods at the hotel site or warehouse, verifying quantity against the PO and delivery note, inspecting for physical damage or manufacturing defects, verifying specifications against the PO (model numbers, ratings, certifications), documenting inspection results with photographs, accepting or rejecting deliveries with documented rationale, and managing returns or claims for rejected items. Quality inspection is particularly critical for imported equipment, where returning a defective item to a European or Chinese supplier involves significant time and cost.

**Delivery Tracking**
Track the status of material and equipment deliveries from PO issuance through site delivery. This includes monitoring supplier production progress for made-to-order items, tracking international shipping status (vessel, container, customs clearance), coordinating inland transport from port to hotel site, managing delivery scheduling to align with project timelines, and resolving delivery delays or disruptions. In the Egyptian market, delivery tracking must account for customs clearance timelines (typically 7-14 days for standard shipments), port congestion at Alexandria or Damietta, and the logistics of transporting oversized equipment (chillers, transformers, generators) from port to hotel properties in Sharm El Sheikh or Hurghada.

**Import & Customs (V2)**
Manage the import and customs clearance process for equipment and materials sourced from international suppliers. This includes managing import documentation (commercial invoices, packing lists, certificates of origin, conformity certificates), coordinating with customs brokers, tracking customs clearance status, managing duties and taxes, resolving customs holds or inspection requirements, and maintaining compliance with Egyptian import regulations. Import management is a V2 capability because it requires specialized expertise and integration with external government systems, and it can be managed manually or through third-party brokers during V1.

---

### 2.5 Level 1: Project Execution

This domain encompasses all activities related to planning, managing, and delivering capital engineering projects for hotel clients. Projects range from equipment replacements and system upgrades to full renovations and pre-opening engineering support. The project execution capability must support the unique constraint of hotel projects: work must be executed while the hotel continues to operate, often at high occupancy, and guest experience must never be compromised.

#### Level 2 Capabilities

**Project Planning & Scheduling**
Develop detailed project plans with defined milestones, task sequences, resource requirements, and timelines. This includes breaking down the project scope into work packages and tasks, defining task dependencies and critical path, assigning resources (internal team, subcontractors, equipment), developing milestone plans aligned to client expectations and payment schedules, creating Gantt charts and timeline visualizations, and identifying schedule risks and mitigation strategies. Project planning for hotel projects must account for operational constraints such as low-occupancy windows for noisy work, kitchen shutdown periods for equipment replacement, and guest room block schedules for room-level work.

**Resource Allocation**
Assign and manage human resources, equipment, and subcontractors for project execution. This includes maintaining a resource pool of engineers, technicians, and project managers with skills and availability data, matching resources to project requirements based on discipline, experience, and location, managing resource conflicts when team members are needed on multiple projects, tracking resource utilization and identifying capacity constraints, and coordinating subcontractor engagement for specialized work. Resource allocation must account for the geographic distribution of Triangle Black's operations -- a project in Sharm El Sheikh requires locally available resources to avoid the cost and delay of mobilizing Cairo-based teams.

**Milestone Management**
Define, track, and report on project milestones that measure progress and trigger contractual obligations. This includes establishing milestones at project kickoff, tracking milestone completion with evidence (photos, test results, client sign-off), managing milestone-based payment claims, identifying milestone delays and implementing recovery plans, and communicating milestone status to clients through regular progress reports. Milestone management is the primary mechanism by which Triangle Black demonstrates project progress to hotel ownership groups and investment committees.

**BOQ Management**
Manage the Bill of Quantities throughout the project lifecycle, tracking planned versus actual quantities and costs. This includes importing BOQ data from the approved quotation, tracking actual material quantities installed versus planned quantities, identifying quantity variances and their cost impact, managing BOQ changes resulting from variation orders, and producing final BOQ reconciliation at project completion. BOQ management is critical for margin control, as quantity overruns are one of the primary causes of project margin erosion in hospitality engineering.

**Variation Order Management**
Manage changes to the project scope that were not included in the original contract. This includes receiving and documenting client change requests, assessing the cost, timeline, and resource impact of each change, preparing variation order quotations for client approval, obtaining client authorization before executing additional work, updating the project scope, budget, and schedule to reflect approved variations, and tracking cumulative variation values against the original contract value. Variation order management is essential for protecting Triangle Black's margins and maintaining transparent client relationships.

**Quality Control**
Implement systematic quality assurance processes throughout project execution. This includes defining quality standards and inspection checklists for each work type, conducting in-progress quality inspections at defined hold points, documenting quality issues and corrective actions, managing rework and defect resolution, conducting final quality inspections before client walkthrough, and maintaining quality records for the project file. Quality control in hotel engineering must account for the brand standards that apply to the property -- a Marriott property has different finish and installation standards than an independent resort.

**Snag List & Handover**
Manage the project completion process including snag identification, resolution, documentation handover, and formal project closure. This includes conducting systematic pre-completion walkthroughs, documenting all snag items with photographs and priority classifications, assigning snag items for resolution with deadlines, conducting client walkthrough and snag agreement, preparing and delivering the handover documentation package, conducting operator training for new equipment and systems, obtaining formal client sign-off and project acceptance, and archiving all project documentation. The snag and handover process is the final quality gate and directly impacts client satisfaction and referral potential.

**Document Management**
Manage all project-related documents throughout the project lifecycle. This includes maintaining a structured document repository organized by category (drawings, specifications, contracts, permits, correspondence, reports, photographs), version-controlling documents to ensure only the latest revision is in use, managing document access permissions for internal team, client, and subcontractor stakeholders, linking documents to specific project milestones, tasks, or equipment items, and archiving documents upon project completion for long-term reference. Document management in hotel engineering projects is particularly complex because projects may involve dozens of drawing revisions, multiple equipment submittals, and extensive correspondence with suppliers and subcontractors.

**Site Safety Management**
Ensure that all on-site work is performed safely and in compliance with applicable safety regulations. This includes conducting site-specific risk assessments before work begins, ensuring all workers have appropriate safety training and PPE, managing permit-to-work systems for high-risk activities, conducting regular site safety inspections, documenting and reporting safety incidents, and maintaining safety records for compliance and liability purposes. Site safety is non-negotiable in hotel properties where construction or installation work occurs in proximity to guests and staff.

---

### 2.6 Level 1: Contracting Services

This domain encompasses the physical execution capabilities required to install, commission, and operate engineering systems in hotel properties. While Engineering Services defines what Triangle Black designs and specifies, Contracting Services defines what Triangle Black builds, installs, and commissions.

#### Level 2 Capabilities

**Labor Management**
Manage the workforce that executes engineering work on hotel properties. This includes maintaining a roster of qualified engineers and technicians across disciplines (mechanical, electrical, plumbing, fire safety), tracking worker skills, certifications, and training records, managing work assignments and daily deployment, tracking labor hours against project budgets, managing overtime and shift scheduling, and ensuring compliance with Egyptian labor regulations. Labor management must account for the seasonal nature of hospitality engineering work in resort destinations -- summer in Sharm El Sheikh generates peak HVAC workload, while winter sees lower demand.

**Installation Management**
Manage the on-site installation of engineering equipment and systems. This includes preparing site conditions for installation (access, utilities, protection of existing finishes), coordinating equipment delivery and staging on site, supervising installation work by internal teams and subcontractors, managing installation quality through inspection and testing, coordinating installation sequencing to minimize disruption to hotel operations, and documenting installation progress with photographs and inspection records. Installation management for hotel projects requires meticulous coordination because work often occurs in occupied buildings where noise, dust, utility interruptions, and access restrictions must be managed to avoid impacting guest experience.

**Commissioning & Testing**
Commission and test newly installed or renovated engineering systems to verify they perform to design specifications. This includes developing commissioning plans and test procedures, performing functional testing of individual components and systems, conducting integrated system testing (for example, testing fire alarm system integration with HVAC shutdown and elevator recall), balancing and adjusting systems for optimal performance, documenting test results and commissioning reports, obtaining manufacturer sign-off on warranty activation, and training hotel engineering staff on system operation. Commissioning is the quality gate between installation and handover, and it is where Triangle Black demonstrates that its engineering work meets the standards promised in the proposal.

**Training & Knowledge Transfer**
Train hotel engineering staff on the operation and maintenance of newly installed or renovated systems. This includes developing training materials specific to the installed equipment, conducting hands-on training sessions for hotel engineers and technicians, documenting training content and attendance, providing reference materials and quick-start guides, and establishing ongoing support channels for post-training questions. Training is both a contractual obligation (specified in the handover requirements) and a strategic investment -- well-trained hotel staff maintain systems properly, reducing emergency calls and protecting Triangle Black's reputation for quality work.

---

### 2.7 Level 1: Client Success

This domain encompasses all activities focused on ensuring that active clients derive maximum value from the Triangle Black partnership, remain satisfied, and continue to expand the relationship. Client success is distinct from sales (which focuses on winning new clients) and from project execution (which focuses on delivering specific work). Client success focuses on the ongoing health and growth of the partnership.

#### Level 2 Capabilities

**Client Onboarding**
Manage the structured process of bringing a new client into the Triangle Black operational partnership. This includes creating client records in the platform with all relevant data, provisioning client portal access for designated stakeholders, conducting an introduction meeting to align expectations and communication protocols, establishing key contact relationships on both sides, collecting existing engineering documentation and equipment inventories, importing equipment data into the Asset Registry, confirming SLA commitments and escalation paths, and scheduling the first business review meeting. Effective onboarding sets the tone for the entire partnership and directly correlates with long-term retention.

**Client Portal Management**
Manage the client-facing digital portal that provides transparency into Triangle Black's operations. This includes managing user accounts and role-based access for client stakeholders, monitoring portal usage and adoption, gathering feedback on portal functionality, managing portal content (reports, documents, announcements), and ensuring portal availability and performance. The client portal is a primary retention mechanism because it creates digital switching costs -- the more the client relies on the portal for operational visibility, the more disruptive it would be to leave the partnership.

**Reporting & Analytics**
Produce and deliver operational reports that demonstrate the value of the Triangle Black partnership. This includes generating scheduled monthly and quarterly reports, producing ad-hoc reports for specific client requests, incorporating AI-generated narrative summaries that highlight key findings and recommendations, analyzing performance trends and benchmarking against targets, and delivering reports through the client portal in multiple formats (PDF, dashboard, exportable data). Reporting is the primary mechanism through which Triangle Black communicates its value to clients who may not interact with the daily operational details.

**Performance Monitoring**
Continuously monitor the performance of Triangle Black's operations against contractual commitments and client expectations. This includes tracking SLA compliance (response times, resolution times, maintenance completion rates), monitoring equipment health and failure patterns, analyzing cost performance against budgets, identifying performance trends that may indicate emerging issues, and triggering proactive interventions when performance metrics trend negatively. Performance monitoring is the foundation of proactive partnership management -- identifying and addressing issues before the client raises them.

**SLA Management**
Define, track, and report on service level agreements that govern the Triangle Black partnership. This includes establishing SLA parameters for different service types (emergency response, preventive maintenance, project delivery, reporting), tracking actual performance against SLA targets, calculating SLA compliance percentages, generating SLA performance reports for client review, and managing SLA-related escalation processes. SLA management is critical because hospitality engineering SLAs have direct operational impact -- a missed SLA on an HVAC emergency response in August can mean guest room temperatures exceeding 30 degrees Celsius.

**Complaint & Issue Resolution**
Receive, investigate, and resolve client complaints and operational issues. This includes providing a structured channel for complaint submission (portal, phone, email), acknowledging complaints within defined response times, investigating root causes with relevant team members, implementing corrective and preventive actions, communicating resolution to the client, and tracking complaint trends to identify systemic issues. Complaint resolution is a retention-critical capability -- how Triangle Black handles problems is often more important to the client relationship than the absence of problems.

**Client Retention**
Proactively manage the health of each client partnership to maximize renewal rates and minimize churn. This includes monitoring client health indicators (satisfaction scores, engagement levels, complaint frequency, portal usage, payment timeliness), conducting retention risk assessments for clients showing warning signs, implementing retention interventions for at-risk clients, managing the renewal process with sufficient lead time, and analyzing churn causes to improve overall retention performance. Client retention is the most revenue-efficient growth mechanism -- retaining an existing client costs a fraction of acquiring a new one, and retained clients generate expansion revenue.

---

### 2.8 Level 1: Warehouse & Logistics (V2)

This domain encompasses the physical management of materials, spare parts, and equipment that Triangle Black holds or manages on behalf of clients. Warehouse and logistics capabilities are planned for V2 of the platform, when the operational core is stable and the value of inventory optimization becomes measurable.

#### Level 2 Capabilities

**Warehouse Management**
Manage Triangle Black's warehouse facilities where materials and spare parts are stored before deployment to hotel properties. This includes managing warehouse locations and storage zones, organizing inventory by category, supplier, and project, maintaining warehouse security and environmental controls, and managing warehouse staff and operations. Warehouse management supports Triangle Black's ability to respond rapidly to client needs by maintaining critical stock that eliminates supplier lead times for emergency requirements.

**Stock Control**
Maintain accurate, real-time visibility into inventory levels, movements, and values. This includes tracking stock receipts from suppliers, tracking stock issues to projects and work orders, maintaining real-time stock quantities by item and location, conducting periodic stock counts and reconciliation, identifying slow-moving and obsolete stock, and calculating inventory carrying costs. Stock control is essential for financial accuracy (inventory value appears on the balance sheet) and operational efficiency (stockouts cause project delays and emergency procurement premiums).

**Material Request Processing**
Receive, approve, and fulfill material requests from project teams, maintenance engineers, and client representatives. This includes receiving material requests through the platform, checking stock availability, approving requests against budget or project allocation, reserving stock for specific projects or work orders, picking and staging materials for dispatch, and tracking material usage against the original request. Material request processing connects warehouse operations to project execution and maintenance activities.

**Asset Tracking**
Track the location, condition, and status of Triangle Black's own assets (tools, test equipment, vehicles, temporary installation equipment) and client-owned assets stored or managed by Triangle Black. This includes maintaining an asset register with location, condition, and assignment data, tracking asset movements between warehouse, site, and client locations, managing asset maintenance and calibration schedules, and identifying assets due for replacement or disposal. Asset tracking ensures that Triangle Black's operational resources are available where and when they are needed.

**Returns Management**
Manage the return of materials and equipment to suppliers for warranty claims, incorrect deliveries, or quality rejections. This includes initiating return requests with suppliers, coordinating pickup or shipping of returned items, tracking return shipment status, managing credit notes and refund processing, and updating inventory records to reflect returned items. Returns management is particularly important for imported equipment where the return process is complex, time-consuming, and costly.

---

### 2.9 Level 1: Executive Intelligence

This domain encompasses all capabilities related to gathering, analyzing, and presenting data that supports strategic decision-making by Triangle Black's leadership. Executive intelligence transforms operational data into actionable insights that drive revenue growth, cost optimization, and strategic planning.

#### Level 2 Capabilities

**Pipeline Visibility**
Provide real-time visibility into the sales and opportunity pipeline across all stages and channels. This includes displaying pipeline value by stage, source, and expected close date, highlighting at-risk opportunities (stalled, overdue, or declining probability), forecasting revenue based on probability-weighted pipeline, and alerting leadership to pipeline gaps that may jeopardize revenue targets. Pipeline visibility enables the CEO and Head of Sales to make informed decisions about resource allocation, pricing strategy, and business development priorities.

**Revenue Analytics**
Analyze revenue performance across clients, services, geographies, and time periods. This includes tracking revenue by service type (operational, project, procurement), analyzing revenue trends and seasonality, comparing actual revenue to targets and forecasts, calculating revenue per client, per property, and per room, and identifying revenue concentration risks (over-reliance on a small number of clients). Revenue analytics must account for the unique revenue mix of Triangle Black's business model: recurring operational revenue, variable project revenue, and procurement margin revenue.

**Project Profitability**
Analyze the profitability of individual projects and the overall project portfolio. This includes tracking project costs (labor, materials, subcontractors, overhead) against project revenue, calculating gross margin and net margin per project, identifying projects that exceeded or fell below margin targets, analyzing the causes of margin variance (scope creep, pricing errors, productivity issues), and benchmarking project profitability by project type, client, and team. Project profitability analysis is essential for pricing strategy refinement and for identifying which types of work Triangle Black should pursue or avoid.

**Cash Flow Management**
Monitor and forecast cash flow to ensure operational sustainability. This includes tracking accounts receivable aging by client, forecasting cash inflows from contracted revenue and expected new contracts, forecasting cash outflows from supplier payments, payroll, and operating expenses, identifying cash flow risks and timing gaps, and providing leadership with cash flow projections for planning purposes. Cash flow management is particularly important in the Egyptian hospitality market, where payment terms from hotel clients can extend to 60-90 days while supplier payments may be required in advance or on shorter terms.

**Client Health Monitoring**
Provide a holistic view of each client's partnership health based on multiple indicators. This includes aggregating client satisfaction scores, SLA compliance rates, complaint frequency, portal adoption, payment timeliness, and engagement levels into a composite client health score, highlighting clients whose health is declining and recommending interventions, tracking client health trends over time, and correlating client health with retention and expansion outcomes. Client health monitoring enables proactive retention management rather than reactive churn response.

**Supplier Performance**
Monitor and analyze supplier performance across all procurement activity. This includes tracking delivery performance (on-time rate, accuracy rate, lead time reliability), tracking quality performance (inspection pass rate, defect rate, return rate), calculating composite supplier health scores, identifying suppliers whose performance is declining, and providing data to support supplier negotiation, renewal, or replacement decisions. Supplier performance analytics are a V2 capability that leverages accumulated procurement data to drive supply chain optimization.

**Team Workload & Capacity**
Monitor and manage the workload and capacity of Triangle Black's engineering and project management teams. This includes tracking current task assignments and utilization rates by team member, identifying over-capacity and under-capacity situations, forecasting future capacity requirements based on the project pipeline, and providing data to support hiring, subcontracting, or scheduling decisions. Team workload visibility is essential for ensuring that Triangle Black can meet its delivery commitments without burning out its team or declining opportunities due to capacity constraints.

**Forecasting & Projections**
Produce forward-looking projections for revenue, costs, and resource requirements. This includes quarterly and annual revenue forecasts based on pipeline and retention assumptions, cost projections based on current operations and planned growth, resource requirement forecasts aligned to projected workload, and scenario analysis for different growth trajectories. Forecasting supports the CEO's strategic planning process and is critical for investor communication and financial planning.

**Strategic Decision Support**
Provide analytical support for strategic decisions including market expansion, service line development, pricing strategy, partnership opportunities, and competitive positioning. This includes analyzing market data, client feedback, competitive intelligence, and financial performance to inform strategic choices, modeling the financial impact of proposed strategic initiatives, and presenting strategic options with supporting data to the leadership team. Strategic decision support is the highest-level executive intelligence capability and draws on all other capabilities in this domain.

---

### 2.10 Level 1: Administration & Governance

This domain encompasses the foundational capabilities that enable all other domains to operate effectively. Administration and governance capabilities are the "plumbing" of the business -- invisible when working correctly, disruptive when failing, and essential regardless of the business's size or growth stage.

#### Level 2 Capabilities

**User Management**
Manage user accounts for all Triangle Black team members, client users, and (in future versions) supplier users. This includes creating and deactivating user accounts, managing user profiles with contact information and role assignments, supporting multi-property access for users who work across multiple hotel clients, and managing user lifecycle events (onboarding, role changes, departure). User management must scale to support dozens of internal users, hundreds of client users, and (in V3) thousands of supplier users.

**Role & Permission Management**
Define and enforce role-based access control across the entire platform. This includes defining roles with specific permission sets (what data can be viewed, what actions can be taken, what modules can be accessed), assigning roles to users, managing permission hierarchies (a Director of Engineering sees more than a field technician), supporting client-side roles (GM view, Engineering Director view, Finance view), and auditing permission assignments for security compliance. Role-based access control is a non-negotiable security requirement because the platform contains sensitive client data, proprietary pricing information, and commercially sensitive supplier relationships.

**Organization Management**
Manage the organizational structure within the platform, including company-level settings, property/client hierarchies, department structures, and team assignments. This includes configuring company-level preferences (currency, language, date format), managing the client portfolio and property hierarchy, defining departmental structures for internal operations, and managing team assignments and reporting relationships. Organization management must support Triangle Black's growth from a single-office startup to a multi-location, multi-country operation.

**Financial Management (V2)**
Manage Triangle Black's financial operations including invoicing, payment tracking, accounts receivable, and basic financial reporting. This includes generating client invoices from project milestones, service periods, and procurement activities, tracking invoice status (sent, viewed, paid, overdue), managing accounts receivable aging, matching payments to invoices, producing basic financial reports (revenue, receivables, cash position), and integrating with external accounting systems for full financial management. Financial management is a V2 capability because V1 focuses on operational workflows, and comprehensive financial management requires integration with the company's accounting system.

**HR Management (V2)**
Manage Triangle Black's human resources including employee records, skills and certifications, training, and performance. This includes maintaining employee profiles with contact information, skills, certifications, and employment history, tracking certification expiry dates (engineer licenses, safety certifications, equipment-specific authorizations), managing training records and continuing professional development, tracking employee performance metrics from platform data (work order completion rates, quality scores, client feedback), and supporting payroll data extraction. HR management is a V2 capability that adds significant value by connecting operational performance data with HR processes.

**Compliance & Audit**
Ensure that Triangle Black's operations comply with applicable regulations, standards, and internal policies. This includes maintaining audit trails for all platform activities, managing document retention policies, supporting regulatory inspections and audits, tracking compliance with data protection requirements, and producing compliance reports as required. Compliance and audit capabilities protect Triangle Black from legal and reputational risk, and are particularly important as the platform handles increasingly sensitive operational and financial data.

**System Configuration**
Manage the configuration settings that control platform behavior without requiring code changes. This includes configuring workflow templates and approval chains, defining SLA parameters and escalation rules, setting notification preferences and routing rules, managing dropdown values and reference data (equipment categories, supplier categories, work order types), and configuring report templates and dashboards. System configuration is the mechanism by which the platform is adapted to different clients, properties, and operational contexts without custom development.

**Data Management**
Govern the quality, integrity, and lifecycle of all data within the platform. This includes defining data standards and validation rules, managing data import and export processes, implementing data deduplication and cleansing, managing data archiving and retention policies, and ensuring data backup and disaster recovery. Data management is a foundational capability because the value of the platform is directly proportional to the quality, completeness, and reliability of the data it contains. As the product vision states: "Intelligence is only as good as the data that feeds it."

---

## 3. Capability-to-Module Mapping

The following table maps each V1 software module to the Level 1 and Level 2 capabilities it enables. This mapping is the primary input to the software architecture, defining the scope and boundaries of each module.

| Software Module | Level 1 Domain | Level 2 Capabilities Enabled |
|----------------|----------------|------------------------------|
| Public Website | Business Development | Lead Generation & Capture, Brand Management |
| CRM | Sales & Commercial, Business Development | All Sales & Commercial capabilities; Lead Generation & Capture, Market Research & Intelligence, Partnership Development, Event & Networking Management |
| Quotations | Sales & Commercial | Proposal & Quotation Management, Pricing & Margin Management, Contract Management |
| Projects | Project Execution, Contracting Services | All Project Execution capabilities; All Contracting Services capabilities |
| Engineering Operations (Work Orders) | Contracting Services, Client Success | Labor Management (partially), Installation Management (partially), Performance Monitoring, SLA Management, Complaint & Issue Resolution |
| Preventive Maintenance | Engineering Services, Client Success | Compliance Assessment, Performance Monitoring, SLA Management |
| Procurement Management | Procurement & Supply | RFQ & Sourcing, Purchase Order Management, Quality Inspection, Delivery Tracking |
| Supplier Management | Procurement & Supply | Supplier Identification & Qualification, Supplier Relationship Management |
| Executive Dashboard | Executive Intelligence | Pipeline Visibility, Revenue Analytics, Project Profitability, Client Health Monitoring, Team Workload & Capacity |
| Client Portal | Client Success | Client Portal Management, Reporting & Analytics |
| AI Assistant | Executive Intelligence, Client Success | Strategic Decision Support, Reporting & Analytics (AI-enhanced) |
| Administration | Administration & Governance | User Management, Role & Permission Management, Organization Management, System Configuration, Data Management, Compliance & Audit |

---

## 4. Capability Maturity Model

Each Level 1 capability is assessed against a six-level maturity model. The current state reflects Triangle Black's operations before platform deployment (V0). The target states define the maturity expected at each platform version.

**Maturity Levels:**

- Level 0: Non-existent -- The capability does not exist. Work is not performed or is performed entirely outside Triangle Black's control.
- Level 1: Ad-hoc / Manual -- The capability exists but is performed through informal, manual processes with no standardization or system support.
- Level 2: Basic Process -- The capability has defined processes that are followed consistently, but data capture is incomplete and analysis is limited.
- Level 3: Standardized & Measured -- The capability is fully standardized, all data is captured in the platform, performance is measured against defined KPIs, and reports are generated automatically.
- Level 4: Optimized & Automated -- The capability operates with automated workflows, predictive analytics, and continuous improvement driven by data.
- Level 5: AI-Enhanced -- The capability leverages artificial intelligence for decision support, anomaly detection, prediction, and autonomous optimization.

| Level 1 Domain | Current State (V0) | V1 Target | V2 Target | V3 Target |
|---------------|-------------------|-----------|-----------|-----------|
| Business Development | Level 1 | Level 2 | Level 2 | Level 3 |
| Sales & Commercial | Level 1 | Level 3 | Level 3 | Level 4 |
| Engineering Services | Level 2 | Level 2 | Level 3 | Level 4 |
| Procurement & Supply | Level 1 | Level 2 | Level 3 | Level 4 |
| Project Execution | Level 1 | Level 2 | Level 3 | Level 4 |
| Contracting Services | Level 2 | Level 2 | Level 3 | Level 3 |
| Client Success | Level 0 | Level 2 | Level 3 | Level 4 |
| Warehouse & Logistics | Level 0 | Level 0 | Level 2 | Level 3 |
| Executive Intelligence | Level 0 | Level 2 | Level 4 | Level 5 |
| Administration & Governance | Level 1 | Level 3 | Level 3 | Level 4 |

**Maturity Progression Notes:**

- Business Development moves from Level 2 to Level 3 across all versions as content marketing, SEO, and event management become standardized and measured through the platform's analytics capabilities. Full Level 4 (automated) is not targeted as business development relies heavily on human relationships in the Middle East hospitality market.

- Sales & Commercial accelerates rapidly to Level 3 in V1 because the CRM digitizes and standardizes the entire sales process. V2 achieves Level 3 maturity across all sub-capabilities, and V3 targets Level 4 with AI-powered lead scoring and predictive pipeline analytics.

- Engineering Services starts at Level 2 because Triangle Black already has strong engineering processes. The platform primarily adds data capture and measurement. V2 achieves Level 3 through standardized assessment templates and compliance tracking, while V3 targets Level 4 with predictive equipment analysis.

- Client Success jumps from Level 0 to Level 2 in V1 because the client portal and reporting capabilities are entirely new capabilities enabled by the platform. V2 achieves Level 3 with automated performance monitoring and proactive retention management.

- Executive Intelligence shows the most dramatic progression, from Level 0 to Level 4 in V2, because the entire capability is platform-created. Without the platform, executive intelligence consists of manual spreadsheet reports. With the platform, it becomes automated, real-time, and AI-enhanced.

---

## 5. Capability Gaps (V1 vs Future)

The V1 platform addresses the most critical capabilities for establishing Triangle Black's operational core and delivering immediate value to the first hotel clients. However, several significant capability areas remain uncovered in V1 and are planned for future versions.

**Capabilities Not Covered in V1:**

- Inventory/Warehouse Management: V1 has no inventory tracking. Materials are procured and delivered directly to projects without stock management. This limits Triangle Black's ability to maintain emergency spare parts, optimize purchasing through bulk buying, and provide full material cost visibility.
- Full Financial Management: V1 supports invoice generation but does not include accounts receivable management, payment tracking, financial reporting, or accounting system integration. Financial data must be managed in external systems.
- HR Management: V1 has user accounts but does not manage employee lifecycle, skills tracking, certification management, training records, or performance management. HR data is managed externally.
- AI Capabilities (Advanced): V1 includes basic AI report generation but does not include predictive maintenance, supplier health scoring, procurement anomaly detection, or conversational AI. These are V2+ capabilities.
- Mobile App (Advanced): V1 includes basic mobile functionality for work order execution but does not include full offline capability, advanced photo documentation, or augmented reality features planned for V3.
- Advanced Reporting: V1 includes standard report templates but does not include custom report builder, cross-property benchmarking, or self-service analytics.
- Supplier Self-Service: V1's supplier management is internal-only. Suppliers cannot log in to view RFQs, submit quotations, or track delivery status.
- Integration Ecosystem: V1 has no external integrations. PMS integration, accounting system integration, and IoT data ingestion are V2+ capabilities.

---

## 6. Capability-to-Revenue Mapping

Every capability in the map contributes to Triangle Black's revenue in one of four ways. Understanding this mapping ensures that platform development prioritization is aligned with revenue impact.

**Revenue Impact Categories:**

- **Direct Revenue Generation**: The capability directly produces billable revenue. Sales and commercial capabilities, project execution capabilities, and procurement margin capabilities fall into this category.
- **Revenue Protection (Margin Improvement)**: The capability protects existing revenue by ensuring margins are maintained. Pricing and margin management, BOQ management, variation order management, and quality inspection fall into this category.
- **Revenue Enablement (Lead to Conversion)**: The capability supports the process of converting potential revenue into actual revenue. Business development, needs assessment, site survey, and proposal management fall into this category.
- **Cost Reduction (Indirect Revenue Impact)**: The capability reduces operating costs, which improves profitability. Inventory management, supplier performance analytics, resource optimization, and automated reporting fall into this category.

| Level 1 Domain | Primary Revenue Impact | Secondary Revenue Impact |
|---------------|----------------------|------------------------|
| Business Development | Revenue Enablement | Cost Reduction (efficient lead gen) |
| Sales & Commercial | Direct Revenue Generation | Revenue Protection (margin discipline) |
| Engineering Services | Direct Revenue Generation (advisory) | Revenue Enablement (credibility in sales) |
| Procurement & Supply | Direct Revenue Generation (margin) | Cost Reduction (competitive sourcing) |
| Project Execution | Direct Revenue Generation | Revenue Protection (margin control) |
| Contracting Services | Direct Revenue Generation | Cost Reduction (labor efficiency) |
| Client Success | Cost Reduction (retention efficiency) | Revenue Enablement (expansion identification) |
| Warehouse & Logistics | Cost Reduction (inventory optimization) | Revenue Protection (emergency response) |
| Executive Intelligence | Cost Reduction (informed decisions) | Revenue Enablement (pipeline optimization) |
| Administration & Governance | Cost Reduction (operational efficiency) | None (foundational) |

### 6.1 Capability Dependency Map

Capabilities do not operate in isolation. The following dependencies define which capabilities must be established before others can function effectively. Understanding these dependencies is critical for platform development sequencing and organizational design.

**Critical Dependencies:**

- Lead Generation & Capture depends on Brand Management (content must exist before leads can be generated) and Market Research & Intelligence (targeting requires market understanding).
- Site Survey & Engineering Assessment depends on Needs Assessment & Scoping (survey scope must be defined before deployment).
- Proposal & Quotation Management depends on Site Survey data (accurate quotations require survey-validated equipment and condition data) and Supplier RFQ & Sourcing (material pricing must be sourced before quotations can be built).
- Project Execution depends on Contract Management (work cannot begin without a signed contract defining scope and terms) and Procurement & Supply (materials must be sourced before installation can begin).
- Preventive Maintenance (as a capability delivered to clients) depends on Asset Registration (maintenance schedules require an asset registry to schedule against).
- Executive Intelligence depends on data generated by all operational capabilities (dashboards, analytics, and AI require operational data volume and quality).
- Client Portal Management depends on data from CRM, Projects, Work Orders, and Executive Dashboard (the portal aggregates and presents data from operational modules).

These dependencies confirm that the V1 development sequence (CRM, Quotations, Projects, Work Orders, PM, Procurement, Suppliers, Executive Dashboard, Client Portal) follows a logical capability dependency order. The CRM must be built first because it captures the client and opportunity data that every subsequent module references.

### 6.2 Capability Heatmap by Client Segment

Different hotel client segments place different demands on Triangle Black's capabilities. The following heatmap indicates which capabilities are most critical for each segment, enabling the product and business development teams to prioritize investments based on target client profiles.

| Level 1 Domain | 500+ Room Resorts | 200-500 Room Hotels | Boutique / Independent | Pre-Opening Properties |
|---------------|-------------------|---------------------|----------------------|---------------------|
| Business Development | Medium | High | High | Medium |
| Sales & Commercial | High | High | Medium | High |
| Engineering Services | High | High | Medium | Very High |
| Procurement & Supply | Very High | High | Medium | Very High |
| Project Execution | High | High | Medium | Very High |
| Contracting Services | Very High | High | Medium | Very High |
| Client Success | Very High | High | Medium | Low (not yet operational) |
| Warehouse & Logistics | Medium | Medium | Low | High |
| Executive Intelligence | Very High | Medium | Low | Medium |
| Administration & Governance | High | High | High | High |

This analysis reveals that large resort properties (500+ rooms) require the deepest capability coverage, particularly in procurement, contracting, and executive intelligence. Pre-opening properties, while not yet operational, demand exceptional engineering services and project execution capabilities. Boutique and independent properties place less demand on technology-intensive capabilities but still require strong engineering services and sales capabilities.

### 6.3 Capability Investment Prioritization

The capability map, maturity model, and revenue mapping collectively inform investment prioritization. The following framework ranks capability investments by their combined score across three dimensions: revenue impact weight (how directly the capability drives revenue), maturity gap (the difference between current state and V1 target), and dependency criticality (how many other capabilities depend on this one being mature).

**Tier 1 -- Must Invest in V1 (Highest Priority):**
Opportunity Management, Needs Assessment & Scoping, Proposal & Quotation Management, Contract Management, Project Planning & Scheduling, Milestone Management, User Management, Role & Permission Management. These capabilities have high revenue impact, significant maturity gaps from current manual operations, and form the foundation for all other capabilities. Without them, the platform cannot deliver its core value proposition.

**Tier 2 -- Should Invest in V1 (High Priority):**
Site Survey & Engineering Assessment, Procurement RFQ & Sourcing, Purchase Order Management, Supplier Identification & Qualification, Delivery Tracking, Quality Inspection, Snag List & Handover, Client Onboarding, Client Portal Management, Reporting & Analytics, Pipeline Visibility. These capabilities directly support V1's operational core and client value delivery.

**Tier 3 -- V1 Basic / V2 Full Investment:**
Pricing & Margin Management, BOQ Management, Variation Order Management, Performance Monitoring, SLA Management, Document Management, Revenue Analytics, Project Profitability, Client Health Monitoring. These capabilities deliver value in V1 but achieve their full potential in V2 when sufficient operational data has been accumulated.

**Tier 4 -- V2+ Investment:**
Inventory Management, Import & Customs, Warehouse Management, Stock Control, Supplier Performance Analytics, AI-Enhanced capabilities, HR Management, Financial Management. These capabilities are deferred to V2 or V3 because they add complexity without being required for the V1 operational core.

### 6.4 Capability Stabilization Principle

A defining characteristic of a well-constructed capability map is that it remains stable even as the organization undergoes significant change. To validate this principle, consider the following scenarios and how the capability map responds.

**Scenario: Triangle Black expands from Egypt to Saudi Arabia.** The capability map does not change. The same capabilities are required -- Sales & Commercial, Engineering Services, Procurement & Supply, Project Execution, Client Success. What changes are the processes (different regulatory requirements, different supplier networks), the people (new team members in KSA), and potentially the systems (multi-currency, Arabic-language regulatory compliance). The capabilities themselves -- what Triangle Black must be able to do -- remain constant.

**Scenario: Triangle Black launches the V2 platform with AI features.** The capability map does not change. AI is an enabler of capabilities, not a capability itself. The AI Assistant enhances Executive Intelligence and Reporting & Analytics, but the capability (provide decision support through data analysis) existed before AI and will exist regardless of the technology used to deliver it.

**Scenario: A major competitor enters the market.** The capability map does not change. Competitive pressure may change the priority of certain capabilities or the maturity targets, but the capabilities required to serve hospitality engineering clients remain the same.

This stability is precisely why the capability map is the correct anchor for architecture decisions. It provides a fixed reference point in a constantly changing business environment. Every module, every feature, and every API should be traceable to one or more capabilities, and when the inevitable debate arises about whether to build or defer a feature, the capability map provides the objective framework for that decision.

### 6.5 Future Capability Evolution

As Triangle Black grows from an Egyptian operational engineering partner to a regional platform business, new capabilities will emerge that are not captured in the current map. The following capabilities are anticipated for V3 and beyond, documented here to provide forward visibility for long-term architecture planning.

**Anticipated V3 Capabilities:**

- **Platform Licensing Management**: The ability to license the Triangle Black platform to third-party engineering firms and hotel operators as a white-label product. This requires capabilities around tenant management, license provisioning, usage metering, and multi-tenant data isolation.

- **Supplier Marketplace Operations**: The ability to operate a two-sided marketplace where suppliers actively bid on RFQs, manage their own profiles, and receive performance feedback through the platform. This requires supplier onboarding automation, bidding engine management, marketplace governance, and dispute resolution.

- **ESG and Sustainability Tracking**: The ability to measure, report, and benchmark environmental sustainability metrics for hotel engineering operations, including energy consumption per guest night, water consumption efficiency, carbon footprint of engineering operations, and waste management compliance.

- **Cross-Market Benchmarking**: The ability to aggregate anonymized operational data across multiple hotel clients, properties, and markets to produce industry benchmarks. This requires data anonymization, statistical modeling, benchmark publication, and benchmark-based recommendation engines.

- **IoT Data Ingestion and Management**: The ability to receive, store, and analyze data from building sensors and equipment telemetry. This requires device management, data pipeline management, real-time data processing, and sensor-driven alert generation.

These future capabilities will be formally added to the capability map when they move from anticipation to active planning, which is expected to begin during the V2 development cycle. Until then, they serve as directional signals for the product and engineering teams.

### 6.6 Governance and Review Cadence

The Business Capability Map is governed by the CEO and Enterprise Architect and reviewed on a quarterly basis. Each quarterly review addresses three questions. First, have any capabilities been added, removed, or redefined due to business model changes? Second, have maturity targets been met, exceeded, or missed, and what adjustments are needed? Third, have new capability gaps been identified that require planning? The review produces an updated version of this document with a incremented minor version number (e.g., 2.0 to 2.1). Major version increments (2.0 to 3.0) occur only when the capability structure itself undergoes significant change, such as the addition of a new Level 1 domain.

---

*This capability map is the definitive reference for what Triangle Black does as a business. Every software module, every process, every organizational role, and every strategic decision should be traceable to one or more capabilities defined in this document. The map will be reviewed and updated quarterly as the business evolves and the platform matures.*