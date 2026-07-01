# Product Strategy

## Document Information

| Field | Value |
|---|---|
| **Document ID** | TB-ARCH-09 |
| **Version** | 2.0 |
| **Document Owner** | Product Director |
| **Status** | Draft |
| **Classification** | Internal - Strategic |
| **Dependency** | 01-EXECUTIVE-SUMMARY, 04-BUSINESS-CAPABILITY-MAP, 05-OPERATIONAL-WORKFLOWS |
| **Predecessor** | Product Design Document v1.0 |

---

## 1. Product Philosophy

### 1.1 What This Platform IS

The Triangle Black Digital Ecosystem is NOT a software product. It is the digital operational backbone of an engineering services company that operates in the hospitality industry across Egypt and the Middle East. The software exists to serve the business, not the other way around. Every line of code, every feature, every pixel of the user interface must be justified against a tangible business outcome. If a feature does not advance one of the six business objectives, it does not belong in the product. The platform is the operational infrastructure upon which Triangle Black delivers its core value proposition: engineering excellence for hospitality properties. It is the system of record for how Triangle Black wins clients, executes projects, manages procurement, and retains relationships. The platform is not built for developers, designers, or product managers. It is built for the engineers on hotel rooftops in Sharm El Sheikh, the procurement managers tracking supplier deliveries across three properties, the hotel general managers who need to sleep at night knowing their building systems are functioning, and the Triangle Black CEO who needs to know whether the company can hire, invest, or expand this quarter.

The software exists for exactly five reasons. First, it makes engineering services faster by reducing the time from problem identification to resolution, from RFQ to quotation, from quotation to contract. Second, it makes operations more transparent by replacing WhatsApp groups, Excel spreadsheets, and verbal handoffs with a single, auditable, real-time source of truth. Third, it makes client relationships stronger by giving hotel owners and general managers visibility into the work being done on their behalf, transforming Triangle Black from a vendor into a trusted operational partner. Fourth, it makes business decisions data-driven by providing the CEO and leadership team with pipeline visibility, project profitability, client health metrics, and supplier performance data that previously existed only in people's heads. Fifth, it makes the company more scalable by creating systems and processes that allow Triangle Black to add new clients, new properties, and new team members without proportionally increasing overhead.

### 1.2 The Six Business Objectives

Every feature in this product strategy must answer at least one of these six questions affirmatively. If a feature cannot be traced to one of these objectives, it is removed from V1 scope without exception. The six objectives are not aspirational slogans. They are measurable business outcomes that the CEO, the board, and the clients will evaluate the platform against.

**Objective 1: Generate Revenue.** Does this feature create new revenue directly or indirectly? Revenue generation includes lead capture, pipeline conversion, faster quotation delivery, cross-selling, and upselling. A lead form generates revenue. A pipeline dashboard generates revenue by improving win rates. An AI feature that requires six months of data maturity before producing value does not generate V1 revenue.

**Objective 2: Reduce Cost.** Does this feature reduce the cost of delivering engineering services? Cost reduction includes reducing communication overhead, eliminating duplicate data entry, reducing procurement cycle time, and preventing scope creep on projects. Every WhatsApp message that is replaced by a platform notification is a cost reduction. Every hour saved on manual quotation preparation is a cost reduction.

**Objective 3: Increase Trust.** Does this feature increase client trust in Triangle Black? Trust is the foundation of the operational partnership model. Trust is built through transparency, reliability, and professionalism. A client portal that shows real-time project progress increases trust. Professional, branded quotations increase trust. On-time milestone completion tracking increases trust. AI features that hallucinate facts destroy trust.

**Objective 4: Increase Retention.** Does this feature make it harder for a client to leave? Retention is the lifeblood of an operational partnership business. Retention is driven by switching costs, relationship depth, and demonstrated value. A client portal with historical data creates switching costs. Document libraries create switching costs. Executive dashboards that clients rely on for their own reporting create switching costs.

**Objective 5: Reduce Risk.** Does this feature reduce operational, financial, or legal risk? Risk reduction includes proper approval workflows, audit trails, compliance checking, margin controls on quotations, and data access governance. Every quotation that goes through an approval workflow reduces the risk of underpriced contracts. Every audit log entry reduces the risk of disputes.

**Objective 6: Improve Engineering Quality.** Does this feature improve the quality of engineering work delivered to clients? Quality improvement includes better task management, evidence capture, milestone verification, snag list management, and post-project documentation. Higher quality work leads to client satisfaction, fewer warranty claims, and stronger references for new business.

### 1.3 The CTO Filter

Before any feature is approved for V1, it must pass the CTO Filter. The CTO Filter asks three questions in sequence. First, does this feature serve at least one of the six business objectives listed above? If no, remove it from V1. Second, is this the simplest version of this feature that still achieves the business objective? If no, simplify it. Third, can we build, test, and deploy this feature within the V1 timeline without risking the delivery of higher-priority features? If no, defer it to V2. This filter is not negotiable. It is the mechanism by which we protect the development team from scope creep and ensure that every engineering hour invested in V1 produces maximum business impact.

---

## 2. V1 MVP Scope -- RATIONALE (DETAILED)

### 2.1 Module 1: Public Website

#### Why It Exists

The public website is the top of the funnel. Without leads, there is no pipeline. Without a pipeline, there is no revenue. The public website exists for one reason and one reason only: to generate qualified leads for Triangle Black's engineering services. It is not a branding exercise. It is not a content marketing platform. It is a lead capture mechanism disguised as a professional corporate website. Every page, every section, every word on this website is designed to move a visitor from awareness to interest to action. The website must communicate Triangle Black's expertise in hospitality engineering, its track record with specific hotels, and its range of services. It must make it easy for a hotel general manager, owner, or chief engineer to submit a request for quotation with minimal friction.

#### Business Objective

Generate Revenue. The website is the primary inbound lead generation channel. It converts anonymous visitors into identified leads who enter the sales pipeline. In the hospitality engineering market in Egypt and the Middle East, trust is established through demonstrated expertise and proven results. The website must communicate both.

#### Features

- **Company profile and services overview:** Builds credibility and establishes Triangle Black as a specialized engineering services company. Visitors need to understand within 10 seconds what Triangle Black does and for whom. The services listed are Engineering Supply, Contracting, Project Execution, and Engineering Consultancy. Each service page must explain what Triangle Black delivers, for which hospitality segments, and with what expertise. This builds trust, which converts to leads.
- **Industries served with hospitality focus:** Triangle Black serves the hospitality industry exclusively. The website must communicate this focus prominently. A hotel owner visiting the site needs to see that Triangle Black understands their world -- guest room HVAC systems, commercial kitchen ventilation, swimming pool filtration, elevator maintenance, fire safety systems, and backup power generation. This focus qualifies leads. A visitor from a manufacturing company is not the target audience and should self-select out.
- **Case studies with measurable outcomes:** Social proof is the most powerful conversion tool in B2B services. Each case study must include the hotel name and location (with permission), the scope of work delivered, the timeline, and measurable outcomes. For example, "Reduced HVAC energy consumption by 23% at a 400-room resort in Hurghada" is more powerful than "Provided HVAC services." Case studies demonstrate competence and generate trust, which directly increases the probability of a quotation request.
- **Contact form and request quotation mechanism:** This is the conversion mechanism. The form must capture the visitor's name, company, property name, role, contact information, and a brief description of their engineering need. The form must be short enough to complete in under two minutes but detailed enough to qualify the lead. Every submission must create a lead in the CRM automatically. This is the bridge between marketing and sales.
- **Service descriptions for all four service lines:** Engineering Supply (sourcing and delivering materials and equipment for hospitality projects), Contracting (executing construction and installation work), Project Execution (managing capital projects from scope to handover), and Consultancy (providing engineering advisory services). Each service must have its own dedicated page with relevant detail.
- **Team credentials and certifications:** In the Middle East hospitality market, company credentials matter. Trade licenses, ISO certifications, manufacturer partnerships, and team qualifications must be prominently displayed. This builds the credibility required for hotel chains and international operators to engage.
- **Multi-language support (English primary, Arabic secondary):** The Egyptian and Middle East market is bilingual. The website must be professional in both English and Arabic. Arabic is not a nice-to-have. It is a trust signal that Triangle Black is a local company, not a foreign importer of software.

#### Explicitly NOT in V1

- Blog or content marketing section. Content marketing requires ongoing editorial investment that does not generate leads in V1. It can be added in V2 when the platform has operational data to share.
- Careers page. Recruiting is important but does not generate revenue in V1. Job listings can be managed through LinkedIn or other channels.
- Client login portal on the same domain. The client portal is a separate application with its own authentication, access control, and data model. It must not be conflated with the marketing website.
- E-commerce or online ordering. Triangle Black does not sell products online. The website generates leads for services, not product transactions.

#### Revenue Impact

Direct lead generation through the contact form feeds the CRM pipeline. If the website converts 50 visitors per month into 10 qualified leads, and the sales team converts 30% of qualified leads into contracts with an average value of 500,000 EGP, the website directly contributes 1,500,000 EGP per month in pipeline value. The website is the cheapest and most scalable lead generation mechanism available to Triangle Black.

---

### 2.2 Module 2: CRM

#### Why It Exists

The CRM converts leads into clients. Without a CRM, leads are lost, follow-ups are forgotten, pipeline is invisible, and the CEO has no visibility into future revenue. The current state at Triangle Black, as described in the product discovery phase, is that leads are tracked in spreadsheets, WhatsApp conversations, and email threads. There is no systematic qualification process, no pipeline stages, no win/loss analysis, and no revenue forecasting. The CRM module replaces this chaos with a structured, auditable, and visible sales process. The CRM is the internal-facing counterpart to the public website. The website captures the lead. The CRM converts the lead into a contract. Together, they form the complete lead-to-revenue lifecycle.

#### Business Objective

Generate Revenue. The CRM improves the conversion rate from lead to opportunity, from opportunity to quotation, and from quotation to signed contract. It provides visibility into pipeline value, which enables the CEO to make hiring and investment decisions. It also increases client trust by ensuring that no follow-up is missed and that every interaction with a prospect is professional and timely.

#### Features

- **Lead management with capture and qualification:** Leads enter the CRM from the website contact form, manual entry, or referral. Each lead must be qualified against criteria that indicate a genuine opportunity: the prospect operates a hospitality property, has an engineering need, has budget authority or influence, and has a realistic timeline. Leads that do not meet these criteria are nurtured or disqualified. The qualification process prevents the sales team from wasting time on unqualified prospects.
- **Opportunity management with pipeline stages:** Each qualified lead becomes an opportunity. Opportunities progress through defined stages: Discovery, Qualification, Proposal, Negotiation, and Closed (Won/Lost). Each stage has entry criteria, exit criteria, and a probability percentage. The pipeline view shows all opportunities across all stages, providing the sales team and CEO with a clear picture of upcoming revenue.
- **Account and property management:** Triangle Black sells to hotel companies (accounts) that may own or manage multiple properties. The CRM must model this hierarchy. An account like "Steigenberger Hotels" has multiple properties like "Steigenberger Al Dau Resort" and "Steigenberger Aqua Magic." The sales team needs to track engagement at both the account level and the property level. This hierarchy also enables the client portal and executive dashboard to show multi-property views in V2.
- **Contact management with role tracking:** Each account and property has multiple contacts: the General Manager, the Chief Engineer, the Purchasing Manager, the Financial Controller, and potentially the Owner or Asset Manager. The CRM must track each contact's role, preferred communication channel, and interaction history. This ensures that the sales team communicates with the right person about the right topic.
- **Activity tracking for calls, meetings, emails, and notes:** Every interaction with a prospect must be logged in the CRM. This creates an auditable record of the sales process, enables handoffs between team members, and provides data for win/loss analysis. Activity tracking also prevents the common failure mode where a salesperson leaves the company and takes all relationship knowledge with them.
- **Pipeline dashboard with visibility for CEO and sales team:** The pipeline dashboard shows total pipeline value, weighted pipeline value (probability-adjusted), average deal size, average sales cycle length, and win rate. The CEO needs this dashboard to answer the question "Will we hit our revenue target this quarter?" The sales team needs this dashboard to prioritize their efforts on the highest-value, highest-probability opportunities.
- **Mobile-responsive design for field sales:** The sales team at Triangle Black spends significant time on the road, visiting hotel properties across Sharm El Sheikh, Hurghada, Cairo, and potentially the wider Middle East. The CRM must be fully functional on mobile devices. A sales manager visiting a property must be able to log a meeting, update an opportunity stage, and view pipeline data from their phone.

#### Explicitly NOT in V1

- Email integration with Outlook or Gmail. While email integration is valuable, it requires third-party API integrations and adds complexity to V1. Activity logging can be manual in V1.
- Advanced analytics and forecasting. Forecasting requires historical data that does not exist in a new CRM. Basic pipeline visibility is sufficient for V1.
- Automation workflows such as automated follow-up sequences or lead scoring. These are powerful but require operational maturity and data before they provide value.
- Integration with marketing automation platforms. V1 is focused on direct sales, not marketing funnel optimization.

#### Revenue Impact

Pipeline visibility directly increases win rates by ensuring that no opportunity is neglected. If the current win rate is 20% and the CRM improves follow-up consistency to increase the win rate to 30%, and the average deal value is 500,000 EGP, then each additional win is worth 500,000 EGP in revenue. Over a year, a 10 percentage point improvement in win rate on 100 opportunities is worth 5,000,000 EGP in additional revenue. The CRM pays for itself in the first quarter.

---

### 2.3 Module 3: Projects

#### Why It Exists

Projects are the primary revenue execution mechanism for Triangle Black. When a contract is signed, a project is created. When a project is delivered successfully, revenue is recognized and the client relationship is strengthened. Project management is not a back-office function at Triangle Black. It is the core delivery capability. Without project management, execution is chaotic, timelines slip, margins erode, and clients lose trust. The Projects module exists to ensure that every engineering project Triangle Black undertakes is delivered on time, within scope, with documented quality, and with full traceability. In the hospitality context, projects include hotel renovations, new property pre-opening engineering, HVAC system replacements, swimming pool construction, fire safety upgrades, and commercial kitchen installations. These projects often involve multiple teams, external contractors, supplier deliveries, and client sign-offs at defined milestones.

#### Business Objective

Generate Revenue, Improve Engineering Quality, and Increase Client Trust. Projects are where revenue is earned. A project delivered on time and on budget generates full-margin revenue and a satisfied client who provides repeat business and referrals. A project delivered late or over budget erodes margins and damages the client relationship. The Projects module protects revenue by providing structure, visibility, and control over project execution.

#### Features

- **Project creation linked to approved contract or quotation:** A project cannot be created without a reference to the approved quotation or contract that authorized it. This traceability ensures that every project has a commercial basis and that project scope is defined before execution begins. The project inherits key information from the quotation: client details, property location, scope of work, and agreed value.
- **Milestone management with a minimum of three milestones per project:** Every project must have at least three milestones. Milestones are the measurable checkpoints that indicate progress. For a hotel renovation project, milestones might include "Demolition Complete," "MEP Rough-In Complete," and "Final Handover." Each milestone has a due date, an owner, and completion evidence requirements. Milestone management gives the project manager, the client, and the CEO a clear view of whether a project is on track.
- **Task management with assignment and tracking:** Tasks are the individual work items that must be completed to achieve a milestone. Tasks can be assigned to Triangle Black team members (project managers, site engineers, technicians) or to external contractors. Task management includes status tracking (Not Started, In Progress, Completed, Blocked), priority, and due dates. The task list is the daily operational view for the project team.
- **File management for drawings, photos, and documents:** Engineering projects generate a large volume of documents: architectural drawings, MEP schematics, material specifications, supplier quotations, progress photos, inspection certificates, and handover documentation. The file management system must organize these documents by project, by milestone, and by document type. Version control is essential to ensure that the team is always working from the latest revision of a drawing.
- **Progress tracking with status, percentage, and timeline:** The project dashboard shows overall project status, percentage complete, current milestone, and timeline adherence. The client can see this same view through the client portal. Progress tracking creates accountability and enables early intervention when a project starts to slip. In the hospitality context, project delays directly impact hotel opening dates or seasonal renovation windows, making timeline management critically important.
- **Team assignment for project manager, site engineers, and technicians:** Each project has a defined team with clear roles and responsibilities. The project manager is the single point of accountability. Site engineers execute the work. Technicians provide specialized skills. Team assignment enables workload visibility across projects, which prevents overallocation and ensures that the right people are on the right projects.
- **Client communication log:** All communication between the Triangle Black project team and the client is logged against the project. This creates an auditable record of decisions, change requests, approvals, and issue resolution. The communication log is invaluable when disputes arise about scope, timeline, or cost. It also enables seamless handoffs when a project manager goes on leave or leaves the company.
- **Project dashboard with portfolio view:** The project dashboard shows all active projects, their statuses, and key metrics. For the CEO, the dashboard answers the question "Which projects are at risk?" For the project manager, the dashboard answers "What do I need to focus on today?" For the client (through the portal), the dashboard answers "Is my project on track?"

#### Explicitly NOT in V1

- Resource planning and capacity management. Resource planning requires a critical mass of historical project data to be meaningful. In V1, project managers can manage their team assignments manually.
- Time tracking for labor cost calculation. Time tracking is valuable but adds complexity and adoption burden. It can be introduced in V2 when the team is comfortable with the basic project workflow.
- Budget tracking with planned versus actual comparison. While budget management is important, V1 focuses on delivery tracking. Budget tracking can be layered in V1.5 or V2 when financial processes are more mature.
- Gantt chart views with dependencies. Gantt charts are useful for complex projects but add UI and implementation complexity. A simple milestone timeline is sufficient for V1.
- Risk management registers. Risk management is a valuable discipline but is not critical for V1 project execution. It can be added in V2.

#### Revenue Impact

Better project execution directly protects profit margins. If a project with a 20% margin is delivered on time and on budget, the full margin is realized. If the same project runs over by 15% due to poor coordination, the margin is reduced to 5%. The Projects module reduces the probability of margin erosion by providing visibility, accountability, and structure. Over 10 projects per year with an average value of 1,000,000 EGP and a target margin of 20%, protecting just 5% of margin on half the projects saves 500,000 EGP annually. Additionally, successful project delivery is the strongest driver of client retention and referrals, which are the most cost-effective sources of new revenue.

---

### 2.4 Module 4: Quotations

#### Why It Exists

The quotation is the bridge between a sales opportunity and a signed contract. Without professional, fast, and accurate quotations, deals are lost to competitors who respond more quickly or more professionally. In the hospitality engineering market in Egypt, quotations are often prepared manually in Word or Excel, lack consistency, take days to produce, and do not include proper margin controls. The Quotations module exists to transform quotation preparation from an ad-hoc, error-prone manual process into a structured, fast, and margin-protected workflow. The quotation is also where Triangle Black's engineering expertise is communicated to the client. A well-structured quotation that shows detailed BOQs, clear scope definitions, and professional formatting is a trust signal that differentiates Triangle Black from competitors who submit rough estimates on company letterhead.

#### Business Objective

Generate Revenue by increasing win rates through faster, more professional quotation delivery. Reduce Operational Cost by eliminating manual quotation preparation time. Increase Execution Speed by reducing the quotation-to-contract cycle time. The quotation module directly impacts the top line by enabling the sales team to respond to more RFQs in less time, and it protects revenue by ensuring that margins are verified before a quotation is sent to the client.

#### Features

- **RFQ management for receiving and tracking client RFQs:** When a hotel client sends a Request for Quotation, the RFQ is logged in the system with the client details, scope description, required response date, and any supporting documents. RFQ tracking ensures that no request is missed and that response deadlines are visible to the entire team. In the hospitality market, clients often send RFQs to multiple engineering firms simultaneously. The first professional response has a significant advantage.
- **Supplier RFQ for sending RFQs to suppliers and receiving quotes:** Many of Triangle Black's quotations require pricing from material and equipment suppliers. The system must support sending RFQs to multiple suppliers, receiving their quotes, and comparing prices side by side. This ensures that Triangle Black's quotations to clients are based on competitive supplier pricing, which protects margins and ensures competitiveness.
- **BOQ management with itemized materials and labor:** The Bill of Quantities is the heart of the quotation. It itemizes every material, piece of equipment, and labor component required for the project. The BOQ must support unit pricing, quantity calculations, subtotal per category, and a grand total. Each line item should link to a supplier quote where applicable, creating full traceability from client price to supplier cost. This traceability enables margin analysis and protects against underpricing.
- **Quotation generation with professional, branded formatting:** The output of the quotation module is a professional, branded PDF document that can be sent to the client. The quotation must include Triangle Black's logo, the client's details, the scope of work, the BOQ, terms and conditions, validity period, and a clear call to action. The quotation is a sales document and must look like one. First impressions matter in competitive bidding situations.
- **Version control for tracking quotation revisions:** Clients frequently request changes to quotations -- adding scope, removing items, negotiating prices. Each revision must be tracked as a new version with a clear record of what changed and why. Version control prevents confusion about which version the client is reviewing and provides an audit trail for contract negotiations.
- **Approval workflow with margin verification and management sign-off:** Before a quotation is sent to the client, it must go through an approval workflow. The approval workflow checks that the margin meets minimum thresholds (configured per service type and project size). If the margin is below threshold, the quotation requires CEO or senior management approval. This workflow protects Triangle Black from inadvertently committing to low-margin or loss-making work. It also ensures accountability for pricing decisions.
- **Quotation-to-contract conversion:** When a quotation is accepted by the client, it must be converted to a contract or project with a single action. The contract inherits all the terms, scope, and pricing from the approved quotation. This eliminates re-keying and reduces the risk of errors during the transition from sales to delivery.
- **Quotation analytics with win/loss tracking and conversion rates:** The quotation module must track the outcome of every quotation: won, lost, or expired. Win/loss analysis reveals which types of projects Triangle Black wins most often, what the average discount rate is, and how long the average sales cycle is. This data is essential for improving the sales process and forecasting revenue.

#### Explicitly NOT in V1

- Automated pricing or cost estimation. Automated pricing requires a database of historical project costs that does not exist in V1. Pricing will be manual but structured.
- Template library for common project types. While templates would accelerate quotation preparation, building a template library requires a corpus of completed quotations to draw from. V1 builds the quotation structure; V2 adds templates.
- Electronic signature integration. E-signature platforms like DocuSign add third-party dependencies and cost. V1 uses manual signature and return.
- Advanced analytics with predictive win probability. Predictive models require historical data that accumulates over time. V1 provides basic win/loss tracking.

#### Revenue Impact

Faster quotation delivery directly increases win rates. If the average quotation preparation time drops from 5 days to 2 days, and Triangle Black can now respond to 20% more RFQs per month, and the win rate on those additional responses is 25%, the revenue impact is significant. Additionally, margin controls on the approval workflow prevent underpricing. If the average quotation margin increases by 3 percentage points due to better visibility and approval checks, and Triangle Black delivers 50,000,000 EGP in project revenue annually, the margin improvement alone is worth 1,500,000 EGP in additional profit.

---

### 2.5 Module 5: Client Portal

#### Why It Exists

The Client Portal builds trust and reduces communication overhead. When clients can see their project progress, access their documents, review quotations, and communicate with the Triangle Black team through a self-service portal, trust increases and phone calls decrease. The portal transforms the client relationship from a vendor-client dynamic, where the client must call or email to get information, into a partnership dynamic, where the client has continuous visibility and control. In the hospitality industry, hotel general managers and owners are accustomed to real-time dashboards from their PMS (Property Management System) and revenue management systems. They expect the same level of transparency from their engineering partner. The Client Portal delivers that transparency.

The portal also serves a retention function. When a hotel client has 18 months of project history, procurement records, maintenance reports, and compliance certificates stored in the Triangle Black portal, the switching cost of moving to a competitor increases significantly. The portal becomes the client's operational record, and they are reluctant to lose access to that historical data. This is a deliberate and ethical retention strategy: the portal creates value for the client while simultaneously creating switching costs for Triangle Black.

#### Business Objective

Increase Client Trust and Increase Retention. The portal provides transparency, which builds trust. Trust leads to longer contracts, larger scope, and referrals. The portal also reduces operational cost by eliminating status-update phone calls and email requests. Each phone call that is replaced by a portal visit saves 15 minutes of time for both the client and the Triangle Black team.

#### Features

- **Client dashboard with overview of all projects and pending items:** The dashboard is the first thing a client sees when they log in. It shows a summary of all active projects, their statuses, any pending quotations requiring review, upcoming milestones, and recent activity. The dashboard must answer the client's primary question in under 10 seconds: "Is everything on track?" If the answer is yes, the client feels confident. If the answer is no, the dashboard must clearly indicate what requires attention.
- **Project progress view with milestones, status, and timeline:** The client can drill into any project to see detailed milestone progress, current status, timeline adherence, and recent progress entries with photos. This view is a read-only projection of the internal project data, filtered to show only what is relevant to the client. Internal task assignments, team performance data, and margin information are not visible in the portal.
- **Document library for quotations, invoices, reports, and certificates:** The document library is the client's archive of all documents related to their engagement with Triangle Black. This includes approved quotations, signed contracts, project reports, completion certificates, compliance documents, and maintenance records. The document library must support search, filter by date or type, and download. Over time, this library becomes a valuable asset for the client's own compliance and audit requirements.
- **Quotation review with view, comment, and accept/reject functionality:** When Triangle Black sends a quotation to a client, the client can review it in the portal instead of receiving a PDF via email. The portal allows the client to add comments on specific line items, request changes, or accept the quotation. All interactions are logged, creating a clear audit trail of the negotiation process. This replaces the back-and-forth email threads that currently characterize quotation discussions.
- **Invoice view with amounts, payment status, and due dates:** The client can see all invoices issued by Triangle Black, their amounts, payment status (Paid, Pending, Overdue), and due dates. This transparency reduces disputes about payment and makes it easy for the client's finance team to manage cash flow. Note that invoice management in V1 is view-only. Full financial management, including payment processing, is deferred to V2.
- **Communication thread per project:** Each project has a dedicated communication thread where the client and the Triangle Black team can exchange messages, share files, and discuss issues. This replaces the WhatsApp groups and email threads that currently fragment project communication. The thread is searchable, attributable, and persistent. When a new team member joins a project, they can read the full communication history.
- **Report view for monthly and quarterly operational reports:** Triangle Black provides periodic operational reports to clients as part of the operational partnership. These reports are uploaded to the portal and accessible to the client at any time. The client no longer needs to request a copy or search their email for the latest report. The report library becomes the single source of truth for operational performance data.

#### Explicitly NOT in V1

- Work order submission or maintenance request creation. In V1, the client portal is primarily read-only with quotation interaction. Allowing clients to create work orders requires a workflow and approval process that is better introduced after the internal team is comfortable with the platform.
- Maintenance request submission. Same rationale as work orders. Client-side request creation is a V2 feature that requires V1 operational maturity.
- Equipment dashboard or asset register visibility. The internal asset register is a V1 feature for Triangle Black's team. Exposing it to clients requires access control decisions and data quality standards that are better addressed in V2.
- Dedicated mobile application for clients. The client portal must be mobile-responsive but does not require a native mobile app in V1. A responsive web application accessed through the device browser is sufficient.

#### Revenue Impact

The portal's revenue impact is primarily indirect but powerful. Higher client trust leads to higher retention rates. If the portal increases annual client retention from 80% to 90%, and the average annual client value is 2,000,000 EGP, then over a client base of 10 properties, the retention improvement alone is worth 2,000,000 EGP in preserved annual revenue. Additionally, the portal reduces communication overhead. If the average client makes 10 status-update calls per week, and each call takes 15 minutes of Triangle Black team time, the portal saves 25 hours per week across 10 clients. At a fully loaded labor cost of 200 EGP per hour, this is 5,000 EGP per week or 260,000 EGP per year in cost savings.

---

### 2.6 Module 6: Executive Dashboard

#### Why It Exists

The Executive Dashboard is how the CEO and leadership team run the business. The CEO of Triangle Black needs to answer specific questions every day: Is the pipeline healthy? Can I hire more engineers? Which project is at risk? Which client is unhappy? Which supplier is underperforming? What is this month's revenue compared to target? The Executive Dashboard answers these questions in real time, replacing the weekly meeting where each department head gives a verbal update. The dashboard is the command center for the business.

In a services company, the gap between the CEO's perception and operational reality is the single biggest risk to the business. The CEO who discovers that a project is over budget only when the monthly financial report arrives has already lost the opportunity to intervene. The CEO who learns that a client is unhappy only when the non-renewal notice arrives has already lost the client. The Executive Dashboard eliminates this information gap by providing a single, real-time view of the entire business.

#### Business Objective

All six objectives. The Executive Dashboard serves Revenue (pipeline visibility, revenue tracking), Cost (operational efficiency metrics), Trust (client satisfaction indicators), Quality (project delivery metrics), Risk (at-risk project identification, supplier performance), and Speed (time-to-quotation, time-to-delivery metrics). It is the only module that directly serves all six objectives simultaneously.

#### Features

- **Pipeline overview with leads, opportunities, win rate, and revenue forecast:** The pipeline section shows total leads this month, leads qualified, active opportunities by stage, pipeline value by stage, weighted pipeline value, average deal size, and win rate trend. The revenue forecast shows expected revenue for the current month and next month based on pipeline data. This section answers the CEO's most critical question: "Will we hit our revenue target?"
- **Revenue dashboard with monthly revenue, by service type, by client, and versus target:** The revenue section shows actual revenue for the current month, broken down by service type (Engineering Supply, Contracting, Project Execution, Consultancy), by client, and compared to the monthly target. Year-to-date revenue and year-over-year comparison are included. This section enables the CEO to identify trends, celebrate wins, and address shortfalls.
- **Project portfolio view with active projects, status, profitability, and at-risk indicators:** The project portfolio shows all active projects with their current status, milestone progress, timeline adherence, and a calculated risk indicator. At-risk projects are highlighted. The CEO can drill into any project for more detail. This section ensures that no project slips through the cracks and that interventions happen early.
- **Team workload view showing who is busy, who is available, and capacity planning:** The team workload section shows each team member's current project assignments, their utilization rate, and their availability. This enables the CEO and project managers to make informed decisions about resource allocation. If the sales team is about to close a large project, the CEO needs to know whether there is capacity to deliver it before signing the contract.
- **Client health metrics with satisfaction indicators, revenue trend, and risk signals:** The client health section shows each client's engagement level, revenue trend (growing, stable, declining), project delivery performance, and any risk signals such as delayed payments, reduced scope requests, or declining communication frequency. This section is an early warning system for client churn.
- **Supplier performance summary with delivery reliability, pricing, and quality metrics:** The supplier section shows key suppliers' performance across delivery reliability (on-time rate), pricing competitiveness, and quality scores. This enables the procurement team and CEO to identify supplier risks and take corrective action before a delivery failure impacts a project.
- **Customizable KPI cards for key metrics:** The dashboard must support a set of configurable KPI cards that the CEO can arrange according to their priorities. Common KPIs include: total active projects, total open work orders, average quotation response time, average project margin, client retention rate, and team utilization rate. Each KPI card shows the current value, the trend (improving or declining), and a comparison to the target or previous period.

#### Explicitly NOT in V1

- Forecasting with predictive models. Predictive forecasting requires historical data that accumulates over time. V1 provides current-state visibility; V2 adds forward-looking predictions.
- AI-powered recommendations. AI recommendations such as "Hire 2 more HVAC engineers" or "This client is at risk of churn" require data maturity that V1 does not provide.
- Cash flow management and financial reports. Cash flow is a financial function that is better handled by accounting software integration in V2.
- Mobile access for the executive dashboard. The CEO's primary device for the dashboard is a desktop or laptop. Mobile access for executives can be added in V2.

#### Revenue Impact

The Executive Dashboard's revenue impact is realized through better decision-making. A CEO who can see that the pipeline is thin in Q2 can redirect the sales team's focus in Q1 to fill the gap. A CEO who can see that a project is margin-negative can intervene before the loss grows. A CEO who can see that a supplier is consistently late can switch suppliers before a project is impacted. Better decisions lead to higher profitability, sustainable growth, and reduced risk. While the revenue impact of a single decision is difficult to quantify, the cumulative effect of dozens of better decisions per quarter is transformative for a growing services company.

---

### 2.7 Module 7: Administration

#### Why It Exists

The Administration module governs the platform. Without proper user management and permissions, the platform is neither secure nor scalable. The Administration module is not a revenue-generating module in the traditional sense. It is a risk reduction module that enables all other modules to function correctly. When the right people have the right access to the right data, the platform is trustworthy. When the wrong people have access to sensitive data, the platform is a liability. In the hospitality engineering context, data sensitivity is high. Client financial data, project pricing, margin information, and supplier contracts are all commercially sensitive. The Administration module ensures that this data is protected.

#### Business Objective

Reduce Operational Risk. The Administration module reduces the risk of data breaches, unauthorized access, audit failures, and compliance violations. It also enables scaling by providing the governance structure required to add new users, new clients, and new properties without creating chaos.

#### Features

- **User management with invite, activate, and deactivate capabilities:** The platform administrator can invite new users by email, assign them a role, and activate their account. Users can be deactivated when they leave the company or no longer need access. Deactivated users retain their historical data but cannot log in or perform actions. User management must support both Triangle Black internal users and client users (for the portal).
- **Role management with predefined roles for all user types:** Roles define what a user can see and do in the platform. V1 ships with predefined roles that cover all expected user types: CEO, Sales Manager, Project Manager, Site Engineer, Procurement Manager, and Client. Each role has a defined set of permissions that determines which modules they can access, which data they can view, and which actions they can perform.
- **Permission management with role-based access control:** Permissions are the granular access rules that implement the role definitions. Permissions control access at the module level (can the user access the CRM?), the entity level (can the user view all projects or only their assigned projects?), and the action level (can the user approve a quotation or only view it?). Role-based access control ensures that users see only what they need to see and can do only what they are authorized to do.
- **Organization settings for company information, logo, and branding:** The organization settings allow Triangle Black to configure their company name, logo, primary colors, and contact information. This configuration is used in generated documents (quotations, reports) and in the client portal header. Organization settings ensure that the platform reflects Triangle Black's brand identity.
- **System configuration for basic platform settings:** System configuration includes settings that affect the entire platform: default language, date format, currency, notification preferences, and session timeout. These settings provide the basic customization required for the Egyptian and Middle East market without requiring code changes.
- **Audit log viewing for compliance and accountability:** Every significant action in the platform is logged in the audit trail: user logins, data modifications, approval decisions, status changes, and document uploads. The audit log is viewable by administrators and provides a complete, chronological record of platform activity. The audit log is essential for dispute resolution, compliance verification, and security investigation.

#### Explicitly NOT in V1

- Advanced RBAC with custom roles and field-level permissions. V1 ships with predefined roles and module-level permissions. Custom role creation and field-level access control are V2 features.
- Single Sign-On (SSO) with corporate identity providers. SSO requires integration with enterprise identity systems (Azure AD, Google Workspace) and adds complexity. V1 uses email/password authentication.
- Two-factor authentication (2FA). While 2FA is an important security measure, it adds friction to the user experience. V1 prioritizes adoption; V2 adds security hardening.
- Multi-tenancy configuration for white-label deployments. V1 is a single-tenant deployment for Triangle Black. Multi-tenancy is required only if Triangle Black plans to offer the platform as a SaaS product to other companies, which is a V4 consideration.

#### Revenue Impact

The Administration module's revenue impact is indirect but essential. Without proper access control, a data breach could destroy client trust and result in contract termination. Without audit logs, commercial disputes cannot be resolved fairly. Without user management, onboarding new team members is slow and error-prone, which limits scalability. The Administration module is the foundation upon which platform trust is built, and platform trust is a prerequisite for client adoption and retention.

---

## 3. Feature Traceability Matrix

The following matrix traces every V1 feature to its module, the business capability it serves, the primary business objective it fulfills, and the expected revenue impact. This matrix is the definitive reference for V1 scope. Any feature not listed here is not in V1.

| Feature | Module | Business Capability | Primary Objective | Revenue Impact |
|---|---|---|---|---|
| Company profile and services | Public Website | Marketing and Lead Generation | Generate Revenue | Lead generation pipeline |
| Industries served (hospitality) | Public Website | Marketing and Lead Generation | Generate Revenue | Qualified lead filtering |
| Case studies | Public Website | Marketing and Lead Generation | Increase Trust | Higher conversion rate |
| Contact form and quotation request | Public Website | Lead Capture | Generate Revenue | Direct lead creation |
| Service descriptions (4 service lines) | Public Website | Marketing and Lead Generation | Generate Revenue | Lead qualification |
| Team credentials and certifications | Public Website | Marketing and Lead Generation | Increase Trust | Higher conversion rate |
| Lead management | CRM | Sales & Commercial | Generate Revenue | Pipeline creation |
| Opportunity management | CRM | Sales & Commercial | Generate Revenue | Pipeline visibility and win rate |
| Account and property management | CRM | Sales & Commercial | Generate Revenue | Multi-property relationship depth |
| Contact management | CRM | Sales & Commercial | Generate Revenue | Targeted communication |
| Activity tracking | CRM | Sales & Commercial | Increase Trust | Better follow-up consistency |
| Pipeline dashboard | CRM | Sales & Commercial | Generate Revenue | Forecasting and prioritization |
| Mobile-responsive CRM | CRM | Sales & Commercial | Generate Revenue | Field sales productivity |
| Project creation (linked to contract) | Projects | Project Execution | Generate Revenue | Revenue execution |
| Milestone management | Projects | Project Execution | Improve Quality | On-time delivery |
| Task management | Projects | Project Execution | Improve Quality | Work accountability |
| File management | Projects | Project Execution | Reduce Risk | Document control |
| Progress tracking | Projects | Project Execution | Increase Trust | Client visibility |
| Team assignment | Projects | Project Execution | Reduce Cost | Resource utilization |
| Client communication log | Projects | Project Execution | Reduce Risk | Dispute prevention |
| Project dashboard | Projects | Project Execution | Generate Revenue | Portfolio management |
| RFQ management | Quotations | Proposal & Quotation | Generate Revenue | Response speed |
| Supplier RFQ | Quotations | Procurement & Supply | Reduce Cost | Competitive pricing |
| BOQ management | Quotations | Proposal & Quotation | Reduce Risk | Margin traceability |
| Quotation generation (PDF) | Quotations | Proposal & Quotation | Increase Trust | Professionalism |
| Version control | Quotations | Proposal & Quotation | Reduce Risk | Negotiation tracking |
| Approval workflow | Quotations | Proposal & Quotation | Reduce Risk | Margin protection |
| Quotation-to-contract conversion | Quotations | Proposal & Quotation | Generate Revenue | Sales cycle speed |
| Quotation analytics | Quotations | Sales & Commercial | Generate Revenue | Win/loss improvement |
| Client dashboard | Client Portal | Client Success | Increase Trust | Transparency |
| Project progress view | Client Portal | Client Success | Increase Trust | Visibility |
| Document library | Client Portal | Client Success | Increase Retention | Switching costs |
| Quotation review | Client Portal | Client Success | Increase Trust | Collaboration |
| Invoice view | Client Portal | Client Success | Increase Trust | Financial transparency |
| Communication thread | Client Portal | Client Success | Reduce Cost | Overhead reduction |
| Report view | Client Portal | Client Success | Increase Retention | Value delivery |
| Pipeline overview | Executive Dashboard | Executive Intelligence | Generate Revenue | Decision quality |
| Revenue dashboard | Executive Dashboard | Executive Intelligence | Generate Revenue | Revenue tracking |
| Project portfolio | Executive Dashboard | Executive Intelligence | Reduce Risk | Risk identification |
| Team workload | Executive Dashboard | Executive Intelligence | Reduce Cost | Capacity planning |
| Client health | Executive Dashboard | Executive Intelligence | Increase Retention | Churn prevention |
| Supplier performance | Executive Dashboard | Executive Intelligence | Reduce Cost | Supplier management |
| KPI cards | Executive Dashboard | Executive Intelligence | All Objectives | Business visibility |
| User management | Administration | Administration & Governance | Reduce Risk | Access control |
| Role management | Administration | Administration & Governance | Reduce Risk | Authorization |
| Permission management | Administration | Administration & Governance | Reduce Risk | Data protection |
| Organization settings | Administration | Administration & Governance | Increase Trust | Brand consistency |
| System configuration | Administration | Administration & Governance | Reduce Cost | Market adaptation |
| Audit log viewing | Administration | Administration & Governance | Reduce Risk | Compliance |

---

## 4. What Is NOT in V1 (And Why)

The following features, modules, and capabilities are explicitly excluded from V1. Each exclusion is justified with a business reason. These items are not forgotten. They are tracked for V2 and beyond, and will be prioritized based on V1 operational feedback and data maturity.

### 4.1 Work Orders and Maintenance Management (V2)

Work order management and preventive maintenance scheduling are the operational heart of the Triangle Black platform as described in the original product discovery document. However, in V1, Triangle Black's primary business focus is on winning new projects and delivering existing projects. Work orders and maintenance management become critical when Triangle Black has operational partnership contracts where it manages day-to-day hotel engineering operations. These contracts require a mature platform with proven project delivery and client portal functionality first. Building work order management before the sales, project, and client portal foundations are in place would be building the roof before the walls. V2 will introduce work orders, SLA tracking, escalation workflows, preventive maintenance scheduling, and compliance checklists.

### 4.2 Warehouse and Inventory Management (V2)

Inventory management requires a mature procurement workflow and a physical warehouse infrastructure. In V1, Triangle Black's procurement is primarily project-based (materials are ordered for specific projects) rather than stock-based (materials are held in a warehouse for general use). Inventory management adds significant complexity: stock levels, reorder points, material reservations, issue and return tracking, and warehouse location management. This complexity is justified only when Triangle Black operates a central warehouse or manages stock on behalf of hotel clients, which is a V2 business model evolution.

### 4.3 Full Financial Management (V2)

Full financial management -- including client invoicing, payment tracking, supplier payment processing, cost accounting, and profit-and-loss reporting -- requires integration with accounting systems. In Egypt, this includes potential integration with local accounting standards and tax compliance requirements. V1 takes a pragmatic approach: the platform tracks revenue at the quotation and project level, but detailed financial management (invoicing, payments, aging reports) is handled by existing accounting tools. V2 will introduce financial modules with accounting system integration.

### 4.4 AI Features (V3)

Artificial intelligence features -- predictive maintenance, anomaly detection, natural language querying, automated report generation, and supplier recommendation engines -- require a significant volume of operational data to train and validate. V1 generates data. V2 accumulates data. V3 leverages data with AI. Deploying AI features before the data foundation is in place results in unreliable predictions that damage trust rather than building it. The original product discovery document explicitly called out AI hallucination risk (PR-08), noting that "AI reports clearly labeled AI-Generated -- For Review" and "human review gate in V1" are essential safeguards. V3 will introduce AI features with proper data maturity and human oversight.

### 4.5 Native Mobile Application (V2)

V1 uses mobile-responsive web applications that function on smartphones and tablets through the device browser. A native mobile application (iOS and Android) provides a better user experience but requires significantly more development effort: native UI development for two platforms, app store distribution, device management, and offline data synchronization. The mobile-responsive approach in V1 provides 80% of the value with 20% of the effort. V2 will introduce a native mobile application for field engineers (Hassan persona) based on V1 feedback about mobile usage patterns and offline requirements.

### 4.6 Advanced Reporting and Custom Report Builder (V2)

V1 ships with a set of predefined reports: pipeline report, revenue report, project status report, quotation analytics report, and client health report. A custom report builder that allows users to define their own queries, select dimensions and metrics, and export to various formats requires significant development effort and a mature data model. V1's predefined reports cover the most critical business questions. V2 will introduce a self-service report builder based on V1 user feedback about report gaps.

### 4.7 Supplier Portal (V2)

A supplier portal where suppliers can log in directly to view RFQs, submit quotes, confirm delivery schedules, and upload compliance documents would reduce the procurement team's manual workload. However, it requires a critical mass of active suppliers who are willing and able to use a digital platform. In the Egyptian market, many suppliers are small businesses that communicate primarily by phone and WhatsApp. Introducing a supplier portal before suppliers are ready to use it would result in low adoption and wasted development effort. V2 will introduce a supplier portal after the supplier base has been qualified and categorized through the V1 supplier management features.

### 4.8 Multi-Property Group Management (V2)

Multi-property group management -- where a hotel owning company can see operational data across all their properties in a single view -- is a powerful feature for large hotel groups. However, it requires multiple properties to be live on the platform simultaneously, which is a V2 scenario. V1 is designed for single-property engagement with the ability to scale to multi-property through the account/property hierarchy in the CRM.

### 4.9 Integration with External Systems (V2+)

Integrations with hotel PMS systems (Oracle OPERA, Cloudbeds), accounting systems (Sun Systems, Microsoft Dynamics), and building management systems (BMS) require stable APIs, data mapping, and ongoing maintenance. These integrations are commercially valuable but technically complex. V1 establishes the platform's internal data model and workflows. V2 introduces integration frameworks and the first set of external system connections based on what V1 clients actually use.

---

## 5. Version Roadmap

### 5.1 Roadmap Philosophy

The version roadmap follows five rules that are non-negotiable. First, each version must be deployable and valuable independently. A version that requires the next version to be useful has failed its design. Second, no version ships without the previous version being stable. Stability is verified through production usage, bug resolution, and user feedback. Third, every version has a single, clear theme that guides feature prioritization. Features that do not serve the theme are deferred. Fourth, features that do not serve the version theme move to the next version without debate. Fifth, client feedback after each version shapes the next version's priorities.

### 5.2 V1 -- Foundation (Months 1-6)

**Theme:** "The Revenue and Delivery Engine"

V1 establishes the core business workflow: generate leads, convert to contracts, deliver projects, and retain clients through transparency. The seven modules (Public Website, CRM, Projects, Quotations, Client Portal, Executive Dashboard, Administration) form the complete revenue lifecycle from first contact to project delivery and client retention. V1 is focused on Triangle Black's internal operations and client-facing transparency. It does not include operational partnership features (work orders, maintenance) because those require operational partnership contracts that are signed after V1 proves Triangle Black's digital capability.

### 5.3 V2 -- Operations (Months 7-12)

**Theme:** "The Operational Partnership Platform"

V2 introduces the features that transform Triangle Black from a project-based engineering company into an operational partnership platform. This includes work order management, preventive maintenance scheduling, supplier portal, native mobile application for field engineers, inventory management, and multi-property group management. V2 is triggered when Triangle Black has its first operational partnership contract where it manages day-to-day engineering operations for a hotel property.

### 5.4 V3 -- Intelligence (Months 13-24)

**Theme:** "The Platform That Thinks"

V3 introduces AI and advanced analytics features that require the data accumulated during V1 and V2. This includes predictive maintenance (failure pattern detection based on historical work order data), AI-powered supplier health scoring (machine learning models that predict supplier performance), procurement anomaly detection (identifying unusual price increases or spending patterns), natural language querying of operational data, and automated report generation with AI narratives. V3 transforms the platform from a system of record into a decision-support system.

### 5.5 V4 -- Platform (Months 24+)

**Theme:** "The Ecosystem"

V4 explores platform business models: multi-company support (white-label deployment for other engineering services companies), international expansion (localization for GCC markets), a supplier marketplace (open bidding on RFQs across multiple hotel clients), IoT integration (sensor data ingestion for real-time equipment monitoring), and an API marketplace for third-party developer integrations. V4 is the long-term vision that is shaped by market conditions and V1-V3 data.

### 5.6 Version Roadmap Summary

| Version | Theme | Timeline | Key Modules | Audience |
|---|---|---|---|---|
| V1 | Foundation | Months 1-6 | Website, CRM, Projects, Quotations, Portal, Dashboard, Admin | Internal + First Clients |
| V2 | Operations | Months 7-12 | Work Orders, Maintenance, Inventory, Mobile, Supplier Portal | Operational Partnership Clients |
| V3 | Intelligence | Months 13-24 | AI Predictions, Advanced Analytics, NLP, Automation | All Clients |
| V4 | Platform | Months 24+ | Multi-company, International, Marketplace, IoT | Regional Scale |

---

## 6. User Personas

User personas represent the real people who will use the Triangle Black Digital Ecosystem every day. Each persona is based on observed behaviors, reported frustrations, and stated goals from the product discovery phase. Personas guide design decisions, feature prioritization, and acceptance criteria. A feature that serves no persona serves no one.

### 6.1 Ibrahim Al-Mansouri -- The Hotel Owner / Asset Manager

Ibrahim owns three resort properties in Egypt and visits them quarterly from his base in Cairo. He is 55 years old with 20 years of hospitality investment experience. His primary frustration is that he receives manually compiled PDF reports once a month with no real-time visibility into operational health. He has paid for emergency repairs multiple times that should have been prevented by routine maintenance, but he had no way to know that maintenance was being skipped. Ibrahim's goals are to know his assets are being protected at all times, to see operational health across all properties in one view, to receive professional investment-grade monthly reports, and to be confident that procurement spend is controlled without needing to call the general manager. His platform behavior is limited: he reads executive reports on his mobile device on Sunday evenings and reviews portfolio-level dashboards monthly. He uses an iPad and iPhone, prefers English, and has low to medium technical comfort. For V1, Ibrahim is reached through the Client Portal's executive report view and the portfolio dashboard (V2). The V1 Executive Dashboard's client health metrics serve Ibrahim's needs indirectly through the Triangle Black CEO's client reviews.

### 6.2 Khalid -- The CEO of Triangle Black

Khalid is the founder and CEO of Triangle Black. He is the primary internal decision-maker who needs the Executive Dashboard to run the business. His daily reality is that he manages a growing engineering services company with multiple concurrent projects, a sales pipeline that is difficult to forecast, and a team that is stretched thin across client commitments. He currently relies on verbal updates from his team, spreadsheet trackers, and his own intuition to make business decisions. His goals are to see the complete sales pipeline at any time, to know which projects are profitable and which are at risk, to understand team capacity before committing to new work, and to identify client relationship risks before they become contract terminations. Khalid is the primary user of the Executive Dashboard and a secondary user of the CRM pipeline view. He needs desktop access primarily, with mobile access for urgent reviews. His technical comfort is high. Every module in V1 must justify its existence to Khalid by answering: "Does this help me grow the company, protect margins, or retain clients?"

### 6.3 Ahmed -- The Sales Manager

Ahmed is Triangle Black's Sales Manager. He is 37 years old with 10 years of experience selling engineering services to the hospitality industry. His daily reality is managing a pipeline of 15 to 25 active opportunities at various stages, coordinating with the technical team to prepare quotations, following up with hotel clients who are slow to respond, and reporting pipeline status to the CEO. He currently tracks his pipeline in a personal spreadsheet and manages client communications through WhatsApp and email. His goals are to respond to RFQs faster than competitors, to never lose a lead due to forgotten follow-up, to present professional quotations that reflect Triangle Black's quality, and to provide accurate pipeline forecasts to the CEO. Ahmed is the primary user of the CRM module and the Quotations module. He needs both desktop and mobile access because he spends significant time visiting hotel properties. His technical comfort is medium-high, and he is bilingual in Arabic and English. The CRM and Quotation modules are built primarily for Ahmed's workflow.

### 6.4 Hassan -- The Site Engineer

Hassan is a 29-year-old maintenance technician specializing in HVAC systems, employed by Triangle Black or by a hotel client. He is the person who physically executes engineering work on hotel properties. His daily reality is receiving tasks via WhatsApp, walking to the work location, completing the repair with whatever information he has, and reporting completion verbally to his supervisor. Nothing is formally recorded, and his expertise is invisible to anyone outside his immediate team. His goals are to know clearly what he needs to do and in what order, to complete tasks quickly with the right information available, to build a professional track record of his work, and to not get blamed for things that were not his responsibility. Hassan is mobile-only and will never use a desktop. He uses an Android phone, prefers Arabic, and has low to medium technical comfort. The mobile experience for Hassan must be designed for one-handed use in field conditions: bright sunlight, wet environments, unreliable WiFi, and time pressure. Maximum three taps for primary actions. Sixty seconds or less per task update. In V1, Hassan interacts with the Projects module (task list, progress updates, photo uploads) through the mobile-responsive web application. In V2, Hassan gets a native mobile application with offline capability.

### 6.5 Marwan -- The Procurement Manager

Marwan is 35 years old with 10 years of experience in hospitality procurement. He manages procurement for multiple hotel clients from Triangle Black's headquarters in Sharm El Sheikh. His daily reality is receiving purchase requests through WhatsApp, phone calls, and email. He maintains supplier contacts in his personal phone. Purchase orders are Word documents that she manually types and sends by email. Invoice tracking is done in Excel. She has no visibility into delivery status until the hotel calls to complain about a missing delivery. Her goals are to process purchase requests faster without missing any, to compare supplier prices systematically, to track every order from request to delivery automatically, and to report actual spend to clients with confidence. Marwan is the primary user of the Quotations module (supplier RFQ, BOQ management) and will be a primary user of the Procurement module in V2. He uses desktop primarily and mobile for delivery confirmations. He is bilingual in Arabic and English with medium-high technical comfort.

### 6.6 Fatima -- The Chief Engineer (Hotel Client)

Fatima is the Director of Engineering at a 500-room luxury resort in Sharm El Sheikh. She is 38 years old with 12 years of engineering experience and 4 years as Director. Her daily reality is managing a team of 18 engineers and technicians across electrical, mechanical, plumbing, and HVAC disciplines. She receives a constant flow of requests from housekeeping, food and beverage, and front office, all demanding immediate attention. She manages task assignment via a whiteboard and WhatsApp groups and has no reliable way to show her general manager what her team accomplished last week. Her goals are to assign the right task to the right engineer efficiently, to never miss a scheduled maintenance deadline, to build a defensible record of her team's performance, and to identify her strongest and weakest performers fairly. Fatima is a heavy daily user of the Client Portal through which she views project progress, accesses documents, and communicates with the Triangle Black team. In V2, when Triangle Black manages day-to-day operations at her property, Fatima will become a primary user of the work order and maintenance modules. She uses desktop heavily and Android mobile for field checks, prefers Arabic, and has high technical comfort. Fatima's adoption of the Client Portal is a V1 success metric: if Fatima logs in daily and stops calling Triangle Black for status updates, the portal is working.

---

## 7. V1 Success Metrics

The following metrics define what success looks like for V1. These metrics are measurable, time-bound, and tied to the six business objectives.

### 7.1 Revenue Metrics

- **Website lead generation:** 10 or more qualified leads per month through the contact form within 3 months of launch.
- **CRM pipeline value:** 5,000,000 EGP or more in active pipeline within 6 months of CRM deployment.
- **Quotation response time:** Average quotation delivery time reduced from 5 days to 2 days or less within 3 months.
- **Win rate:** Quotation win rate of 25% or higher within 6 months (measured against V1 baseline).

### 7.2 Cost Metrics

- **Quotation preparation time:** Average time per quotation reduced by 40% or more within 3 months.
- **Client communication overhead:** Status update calls reduced by 50% or more within 3 months of client portal launch.
- **Document retrieval time:** Average time to find a project document reduced from 15 minutes to 2 minutes or less.

### 7.3 Trust and Retention Metrics

- **Client portal adoption:** Client users log in at least 3 times per week within 2 months of portal launch.
- **Quotation review through portal:** 80% or more of quotation interactions happen through the portal rather than email within 3 months.
- **Client retention rate:** 90% or higher contract renewal rate for V1 clients (measured at contract anniversary).

### 7.4 Quality Metrics

- **Project milestone on-time completion:** 80% or more of milestones completed on or before the due date.
- **Documentation completeness:** 100% of closed projects have a complete document archive (quotation, contract, progress reports, handover documents).

### 7.5 Risk Metrics

- **Quotation margin compliance:** 100% of sent quotations have passed the margin approval workflow.
- **Audit trail completeness:** 100% of data modifications in the platform are recorded in the audit log.
- **Zero unauthorized data access:** No incidents of users accessing data outside their permission scope.

---

## 8. Product Governance

### 8.1 Scope Control Process

Any request to add, modify, or remove a V1 feature must go through the following process. First, the request is submitted to the Product Director with a written justification. Second, the Product Director evaluates the request against the six business objectives using the CTO Filter. Third, if the request passes the CTO Filter, the Product Director assesses the impact on the V1 timeline and budget. Fourth, if the impact is acceptable, the request is approved and added to the product backlog. If the impact is not acceptable, the request is deferred to V2 with a documented rationale. Fifth, the Product Director communicates the decision to the requestor within 5 business days.

### 8.2 Change Control

Changes to approved V1 scope are managed through a change control board consisting of the Product Director, the CTO, and the Triangle Black CEO. Changes that affect more than 10% of the V1 budget or timeline require CEO approval. Changes that affect less than 10% can be approved by the Product Director and CTO jointly. All scope changes are documented in a change log with the date, requestor, description, impact assessment, and decision.

### 8.3 Stakeholder Approval

This Product Strategy document requires approval from the following stakeholders before development begins: Triangle Black CEO (business alignment), Product Director (product ownership), and CTO (technical feasibility). Approval is documented by signature and date on the approval page of this document. Once approved, this document becomes the binding scope definition for V1 development.

---

## 9. Product Risks and Mitigations

Every strategic decision carries risk. The following risks have been identified through the product discovery phase and are documented here with their probability, impact, and mitigation strategy. Each risk is evaluated against the six business objectives to determine which objectives it threatens. Risks that threaten revenue or client trust are prioritized for mitigation.

### 9.1 PR-01: Field Engineer Adoption Failure

**Description:** Hassan and his peers refuse to use the mobile platform, preferring WhatsApp and verbal communication. This is the single highest-risk item in V1 because it undermines the data foundation that every other module depends on. If engineers do not record their work in the platform, project progress data is incomplete, maintenance records are unreliable, and the executive dashboard shows an inaccurate picture of operations.

**Probability:** High. Field engineers in the Egyptian hospitality market are often resistant to digital tools, particularly when those tools require data entry that slows them down. The combination of low technical comfort, Arabic-language preference, and difficult field conditions (bright sunlight, wet environments, unreliable WiFi) creates significant adoption barriers.

**Impact:** Critical. Without field engineer adoption, the platform becomes a management reporting tool rather than an operational platform. The data quality degradation cascades through every module: project progress is inaccurate, maintenance compliance is unmeasurable, and executive dashboards cannot be trusted.

**Mitigation:** Three-pronged approach. First, UX testing with actual Triangle Black field engineers before development begins. The 3-tap maximum rule for primary actions is a non-negotiable design constraint. Second, Arabic UI from day one, not as a V1.5 afterthought. Arabic is not a localization exercise; it is a trust signal. Third, in-person onboarding champions -- identify one or two senior engineers who embrace the tool and use them to drive peer adoption. Fourth, ensure the mobile experience is functional offline, as WiFi in hotel plant rooms and rooftop mechanical areas is unreliable.

**Objectives Threatened:** Revenue (data drives decisions), Quality (evidence capture), Trust (client-facing data accuracy).

### 9.2 PR-02: Feature Scope Creep from Client Requests

**Description:** Early clients request customizations that fragment the product and divert engineering resources from V1 priorities. In the hospitality engineering market, clients (particularly large hotel groups) often have strong opinions about how systems should work and may request features that serve their specific needs but do not align with the broader product strategy.

**Probability:** High. Triangle Black's business model is based on close client relationships, making it difficult to say no to client requests. The sales team may commit to features during the sales process without product team involvement.

**Impact:** High. Scope creep delays V1 delivery, reduces code quality, and creates a fragmented codebase that is difficult to maintain. Each client-specific customization increases the cost of serving that client and reduces the platform's scalability.

**Mitigation:** Strict configuration-over-customization policy. The platform must be configurable (approval thresholds, field labels, notification rules) but not customizable (no client-specific code branches). All feature requests from clients are evaluated against the CTO Filter and the six business objectives. A product board reviews all requests weekly. The sales team is trained on V1 scope boundaries and is not authorized to commit to features outside that scope.

**Objectives Threatened:** Cost (development efficiency), Quality (code maintainability), Revenue (time to market).

### 9.3 PR-03: Data Quality Degradation

**Description:** Engineers and project managers input incomplete, inconsistent, or inaccurate data, destroying the intelligence value of the platform. The executive dashboard is only as good as the data that feeds it. If project progress is updated sporadically, if task completion is recorded without evidence, or if quotation margins are estimated rather than calculated, the data becomes unreliable and the platform's value proposition collapses.

**Probability:** High. Data quality is a persistent challenge in operational platforms, particularly when the people creating the data (field engineers) do not directly benefit from the analytics (executive dashboards). There is a natural tendency to cut corners on data entry when the workday is busy.

**Impact:** High. Poor data quality makes the executive dashboard misleading, the client portal unreliable, and the quotation analytics inaccurate. Once users lose trust in the platform's data, they stop using the platform and revert to manual processes.

**Mitigation:** Mandatory structured fields with no free-text categories. Data quality is enforced at the point of entry through validation rules, required fields, and structured dropdowns. A data quality score is computed per property and per user, and is visible to managers. Tasks cannot be marked complete without evidence attachment. Quotations cannot be approved without a calculated margin. The platform makes it harder to do it wrong than to do it right.

**Objectives Threatened:** All six objectives depend on data quality.

### 9.4 PR-04: Client Portal Low Adoption

**Description:** Hotel general managers and chief engineers do not check the client portal, instead continuing to call and email Triangle Black for status updates. If the client portal is not used, the transparency value proposition fails, and the switching cost benefit of accumulated portal data does not materialize.

**Probability:** Medium. The portal must compete with existing communication channels (phone, WhatsApp, email) that clients are already comfortable with. The portal adds a new habit to the client's routine, which requires motivation and ease of use.

**Impact:** High. Low portal adoption means Triangle Black continues to bear the communication overhead cost that the portal was designed to eliminate. It also means the client does not accumulate historical data in the portal, reducing switching costs and weakening retention.

**Mitigation:** The portal must provide immediate value on first login. The dashboard must answer the client's primary question ("Is everything on track?") within 10 seconds. Push notifications and email digests bring clients back to the portal proactively. Triangle Black's sales and operations teams are trained to redirect client questions to the portal ("You can see the latest progress on the portal -- I'll send you the link"). Quotation review is only available through the portal, creating a reason for clients to log in during active sales engagements.

**Objectives Threatened:** Trust (transparency not realized), Retention (switching costs not established), Cost (communication overhead not reduced).

### 9.5 PR-05: Quotation Margin Leakage

**Description:** Quotations are sent to clients with margins below the minimum threshold, either because the approval workflow is bypassed or because the margin calculation is inaccurate. This results in Triangle Black committing to projects at unsustainable margins, eroding profitability and potentially causing losses.

**Probability:** Medium. The current manual quotation process has limited margin controls. The sales team may feel pressure to offer aggressive pricing to win competitive deals, particularly in the price-sensitive Egyptian market.

**Impact:** High. A single underpriced project can wipe out the profit from several well-priced projects. If margin leakage becomes systematic, it threatens the company's financial sustainability.

**Mitigation:** The margin calculation is automated and cannot be overridden without a full audit trail. The approval workflow blocks quotations below the minimum margin threshold unless the CEO explicitly approves with a documented reason. The quotation analytics track average margin by service type, by salesperson, and by client, enabling the CEO to identify patterns of margin erosion early.

**Objectives Threatened:** Revenue (profitability), Risk (financial sustainability).

### 9.6 PR-06: Platform Performance and Reliability

**Description:** V1 platform performance is poor -- slow page loads, delayed notifications, and unreliable file uploads. Performance issues kill adoption before the platform has a chance to prove its value. Users form their opinion of the platform within the first 30 seconds of their first interaction.

**Probability:** Medium. The platform is a new build with multiple modules, real-time event processing, file management, and mobile-responsive design. Performance issues are common in V1 products, particularly when the development team is focused on feature delivery rather than performance optimization.

**Impact:** Critical. If Hassan waits 15 seconds for his task list to load, he will not use the mobile app. If Khalid waits 20 seconds for the executive dashboard, he will not check it daily. If the client portal takes too long to load, Fatima will call Triangle Black instead of logging in. Performance is a binary adoption gate: either the platform is fast enough, or it is not.

**Mitigation:** Performance NFRs are defined and tested under load before any client onboarding. Page load time must be under 2 seconds for all primary views. Mobile task list must load under 1 second. The development team includes performance testing in the definition of done for every feature. A staging environment that mirrors production scale is used for pre-deployment performance validation.

**Objectives Threatened:** All six objectives depend on platform adoption, which depends on performance.

---

## 10. Inter-Module Dependency Map

The seven V1 modules do not exist in isolation. They have data dependencies, workflow dependencies, and user journey dependencies that must be respected during design and development. The following dependency map defines the build order and integration points.

### 10.1 Build Order Dependencies

The build order is determined by which modules other modules depend on. A module cannot be built before its dependencies are at least partially functional.

1. **Administration (no dependencies)** -- Must be built first because every other module depends on user authentication and authorization. Users, roles, and permissions must exist before any module can be accessed.
2. **Public Website (no internal dependencies)** -- Can be built in parallel with Administration. The website is externally facing and does not depend on internal modules.
3. **CRM (depends on Administration)** -- Requires users with sales roles and permissions. Lead and opportunity data is created here and consumed by the Quotation module.
4. **Quotations (depends on CRM, Administration)** -- Requires opportunities from the CRM and users with quotation creation and approval permissions. Quotation data is consumed by the Project module.
5. **Projects (depends on Quotations, Administration)** -- Requires approved quotations as the basis for project creation. Requires users with project management permissions.
6. **Client Portal (depends on Projects, Quotations, Administration)** -- Requires project and quotation data to display to clients. Requires client user roles in Administration.
7. **Executive Dashboard (depends on all above)** -- Aggregates data from CRM (pipeline), Quotations (analytics), Projects (portfolio), and the platform (user activity).

### 10.2 Data Flow Dependencies

The data flow between modules must be unidirectional where possible to avoid circular dependencies. The primary data flow is: Website captures leads, CRM manages the pipeline, Quotations convert opportunities to proposals, Projects deliver the work, Client Portal provides visibility, and Executive Dashboard provides intelligence. Data flows downstream from lead capture to delivery to intelligence. Reverse flows (such as client feedback from the portal affecting project scope) are handled through defined interfaces, not through direct data coupling.

### 10.3 User Journey Dependencies

The user journey from lead to project delivery must be seamless. When a lead from the website becomes an opportunity in the CRM, the transition must be one-click. When an opportunity produces an approved quotation, the quotation-to-project conversion must preserve all scope and pricing data. When a project delivers a milestone, the client must see the update in the portal without any manual data transfer. These journey dependencies require careful API design and integration testing between modules.

---

## 11. Competitive Positioning

Triangle Black operates in the hospitality engineering market in Egypt and the Middle East. The competitive landscape includes both local engineering companies and international facilities management firms. The Triangle Black Digital Ecosystem is a differentiator that positions Triangle Black uniquely in this market.

### 11.1 Local Engineering Companies

Local engineering companies in Egypt typically operate with manual processes: WhatsApp communication, Excel tracking, Word document quotations, and verbal project updates. They compete on price and personal relationships. They do not have digital platforms. The Triangle Black Digital Ecosystem creates a significant competitive advantage over these companies by offering transparency, professionalism, and data-driven operations that local competitors cannot match. When a hotel owner compares a Triangle Black quotation (branded, detailed, with a portal to track progress) against a local competitor's quotation (a Word document on plain letterhead), the professional gap is visible and meaningful.

### 11.2 International Facilities Management Firms

International firms such as Engie, Siemens, and Johnson Controls offer sophisticated digital platforms for building management. However, these platforms are designed for global markets, are expensive to deploy, and require significant IT infrastructure. They are typically targeted at large hotel chains with hundreds of properties. Triangle Black's platform is designed for the Egyptian and Middle East market, is affordable for mid-market properties (200-600 rooms), and is delivered as part of the operational partnership rather than as a separate software purchase. The platform is a competitive tool, not a product to be sold separately.

### 11.3 SaaS Project Management Tools

Generic project management tools (Asana, Monday.com, Jira) and CRM tools (Salesforce, HubSpot) could theoretically be used by Triangle Black. However, these tools are not designed for the hospitality engineering domain. They do not understand BOQs, supplier RFQs, three-way invoice matching, snag lists, or project handover requirements. Using generic tools would require extensive customization, would not enforce hospitality-specific business rules, and would not create the domain-specific intelligence that the Executive Dashboard provides. The Triangle Black platform is purpose-built for the company's domain, which is its primary architectural advantage.

---

## 12. Non-Functional Requirements for V1

Non-functional requirements define the quality attributes that the platform must exhibit. They are not features that users see, but they are the foundation of user trust and platform reliability. The following NFRs are mandatory for V1.

### 12.1 Performance

- Primary page load time must be under 2 seconds on a standard business internet connection (10 Mbps).
- Mobile task list must load under 1 second.
- Executive dashboard must load under 3 seconds (aggregated data from multiple modules).
- API response time must be under 500 milliseconds for 95th percentile of requests.

### 12.2 Availability

- Platform availability must be 99.5% or higher during business hours (6:00 AM to 10:00 PM EET).
- Planned maintenance windows must be communicated 48 hours in advance and must occur outside business hours.
- The platform must gracefully degrade (show cached data with a "last updated" timestamp) if a downstream service is unavailable.

### 12.3 Security

- All data in transit must be encrypted using TLS 1.2 or higher.
- All data at rest must be encrypted using AES-256.
- Passwords must be hashed using bcrypt with a minimum work factor of 12.
- Client data must be isolated: no query may return data from a different client's property under any condition.
- All significant actions must be recorded in the immutable audit trail.

### 12.4 Usability

- The mobile interface must be usable with one hand on a 6-inch screen.
- Primary actions must be completable in 3 taps or fewer.
- The platform must support English (primary for V1) with Arabic labels for the most common field names.
- All forms must provide inline validation feedback within 1 second of field blur.

### 12.5 Scalability

- The platform must support 10 concurrent properties with 100 concurrent users without performance degradation.
- The architecture must support horizontal scaling to 50 properties and 500 concurrent users through infrastructure configuration (no code changes required).
- File storage must support at least 500 GB of documents, drawings, and photos without performance degradation.

### 12.6 Data Retention

- All audit trail entries must be retained indefinitely.
- Project documents must be retained for the duration of the client contract plus 5 years.
- Closed project data must be archived and accessible within 10 seconds of request.

---

## 13. Open Questions for V1

The following questions must be answered before V1 detailed design begins. They are ordered by urgency. Each question has an owner and a deadline.

| ID | Question | Urgency | Owner | Deadline |
|---|---|---|---|---|
| Q-PS-01 | What is the minimum margin threshold by service type and project size? | Must answer before quotation module design | CEO + Product Director | Week 2 |
| Q-PS-02 | Who has approval authority for quotations below the margin threshold? | Must answer before quotation module design | CEO | Week 1 |
| Q-PS-03 | What client roles are required for the portal (GM, Chief Engineer, Owner, Financial Controller)? | Must answer before portal design | Product Director + First Client | Week 3 |
| Q-PS-04 | What reports are contractually committed to clients as part of operational partnership? | Must answer before dashboard design | Product Director + Sales Manager | Week 3 |
| Q-PS-05 | Does the client portal show Triangle Black branding, hotel branding, or co-branding? | Must answer before portal design | CEO + Marketing | Week 4 |
| Q-PS-06 | What is the target lead conversion rate (leads to qualified opportunities)? | Must answer before website design | Sales Manager | Week 2 |

---

*Document Prepared By: Product Architecture Office*
*Document Standard References: Product Vision (Cagan), JTBD (Christensen/Ulwick), RICE Prioritization, INVEST Criteria, ISO 25010 (Quality in Use), WCAG 2.1*
*Predecessor Document: Product Design Document v1.0*
*Version: 2.0 | Status: Draft*