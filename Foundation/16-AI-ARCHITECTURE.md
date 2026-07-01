# AI Architecture v2.0

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | AI Architecture Office |
| Status | Draft |
| Classification | Strategic Confidential — AI Systems Sensitive |
| Dependencies | 06-HOSPITALITY-KNOWLEDGE.md, 07-UBIQUITOUS-LANGUAGE.md, 08-BUSINESS-RULES.md, 04-BUSINESS-CAPABILITY-MAP.md |
| Predecessor | AI Architecture Design v1.0 (rated 8.5/10) |

---

## 1. Document Purpose

AI in Triangle Black is NOT a chatbot bolted onto an operational platform. It is the intelligence layer that transforms Triangle Black's accumulated hospitality engineering knowledge into actionable operational intelligence. This document defines how Triangle Black will build AI capabilities that understand hotels, engineering systems, procurement, and project execution — not generic business AI.

The v1.0 of this document was rated 8.5/10. The primary feedback was: **"Currently architecture heavy, business light. This becomes the future AI brain."** This v2.0 addresses that feedback directly. Where v1.0 described seven AI agents, RAG pipelines, and memory architectures in production-ready detail for a system that did not yet exist, v2.0 starts with the honest reality: **Triangle Black has zero AI in production today.** Every capability in this document is anchored to a business objective from 09-PRODUCT-STRATEGY.md, grounded in the domain knowledge from 06-HOSPITALITY-KNOWLEDGE.md, and phased with the discipline that a company spending its own capital requires.

---

## 2. AI Philosophy

### 2.1 The Fundamental Question

Every AI feature Triangle Black builds must answer this question:

> **"Does this make a hotel operator more capable, more informed, or more in control than without it?"**

If yes → build it.
If it only makes the platform look more sophisticated → do not build it.

### 2.2 The Six Business Objectives as AI Filters

From 09-PRODUCT-STRATEGY.md, every feature must serve at least one of six business objectives. AI features are not exempt — they are more strictly held to this standard because AI features are expensive to build and maintain. The six objectives, translated into AI terms:

| Business Objective | What It Means for AI |
|---|---|
| **Generate Revenue** | AI must help win more contracts, convert more leads, or identify more cross-sell opportunities. An AI feature that requires 18 months of data maturity before producing value does not generate V1 revenue. |
| **Reduce Cost** | AI must reduce the cost of delivering engineering services. Every hour saved on manual quotation preparation, every procurement cycle shortened, every duplicate data entry eliminated — these are cost reductions AI can enable. |
| **Increase Trust** | AI features that hallucinate facts destroy trust. AI that consistently provides accurate, sourced, useful information builds trust. Trust is the foundation of the partnership model. |
| **Increase Retention** | AI that makes the platform indispensable to the client's daily operations creates switching costs. If a GM relies on AI-generated operational briefings to run their morning meeting, they will not leave. |
| **Reduce Risk** | AI that catches margin errors before quotation, flags compliance gaps, or identifies supplier performance degradation before it causes a project failure — these reduce risk. |
| **Improve Engineering Quality** | AI that ensures the right maintenance is performed at the right time, that equipment specifications meet the actual operating conditions, or that project snags are tracked to resolution — these improve quality. |

### 2.3 The Honesty Principle

This document is explicit about what Triangle Black does NOT have today:

- **No training data.** Triangle Black has not been collecting structured operational data from hotel properties. The data that will make AI intelligent does not exist yet.
- **No AI infrastructure.** There is no vector database, no RAG pipeline, no model deployment, no AI API integration.
- **No AI team.** There is no dedicated AI engineer, no ML ops capability, no prompt engineering process.
- **No client data to learn from.** The platform is being built. Until hotels use it daily, there is no operational data.

This is not a problem. It is the starting point. The v1.0 mistake was designing production AI for a platform that did not have users. v2.0 recognizes that AI capabilities must be earned through data maturity, not designed in a vacuum.

---

## 3. The Hospitality AI Brain

### 3.1 Why Triangle Black's AI Is Different

Triangle Black's AI advantage is NOT the algorithm. Any company can call the OpenAI API. The advantage is the **domain knowledge** — the accumulated understanding of how hotel engineering systems work in the Egyptian and Middle Eastern climate, which equipment brands perform reliably, what maintenance schedules prevent failure during peak summer, and how the supply chain for hospitality equipment actually functions.

When a hotel Chief Engineer asks a generic AI: "Why is my HVAC consuming 30% more energy this month?", the generic AI will provide general advice about HVAC efficiency — clean coils, check filters, review setpoints. Useful, but not actionable.

When a Triangle Black AI (at V3 maturity) answers the same question, it knows:

- This is a 400-room resort in Sharm El Sheikh, where ambient temperatures exceeded 42°C last month (from 06-HOSPITALITY-KNOWLEDGE.md §5.1, Summer Season patterns).
- The property uses a Carrier 30XA water-cooled chiller plant installed in 2015, which is approaching mid-lifecycle efficiency degradation (from §2.1, HVAC system knowledge).
- Salt air corrosion at this coastal location accelerates condenser fouling, which directly increases energy consumption (from §5.5, Environmental and Climate Factors).
- Cooling tower performance in Red Sea properties degrades 15-20% faster than in Cairo due to high TDS water (from §3.7, pool/water systems knowledge — same water source issues affect cooling towers).
- The maintenance compliance rate for HVAC preventive tasks has dropped from 96% to 84% this quarter, and two scheduled condenser cleaning tasks were deferred (from operational data, V3+).
- Recommendation: Schedule immediate condenser inspection and cleaning, check cooling tower water treatment chemical levels, and review chiller performance data against the Carrier 30XA commissioning baseline.

**This is the difference.** The AI is not smarter. It knows more about hospitality engineering in Egypt.

### 3.2 The Knowledge Foundation

The Hospitality AI Brain is built on five knowledge layers:

**Layer 1: Structured Engineering Knowledge (available today)**

This is the content of 06-HOSPITALITY-KNOWLEDGE.md and 08-BUSINESS-RULES.md — the documented understanding of:

- Hotel engineering systems: HVAC, electrical, plumbing, fire safety, kitchen, laundry, pools, BMS
- Equipment brands common in Egypt and the Middle East: Carrier, York, Trane, Daikin, LG, Samsung, Central Aire, SKM
- Maintenance requirements by system and equipment type
- Common failure modes and their operational consequences
- Equipment lifecycle expectations (chillers: 15-25 years, FCUs: 10-15 years, kitchen equipment: 7-15 years)
- Seasonal operational patterns (summer peak, winter maintenance window, Ramadan/Eid/Christmas occupancy constraints)
- Regional supply chain knowledge (import lead times, local distributor networks, currency risk)
- Compliance frameworks: NFPA, ASHRAE, Egyptian Electrical Code, Civil Defense requirements, ISO standards

**Layer 2: Ubiquitous Language (available today)**

From 07-UBIQUITOUS-LANGUAGE.md — the shared vocabulary that ensures precision:

- Domain terms: "Quotation", "RFQ", "BOQ", "VO", "SNAG", "GRN", "Work Order", "Asset"
- Precise definitions: "Margin" means exactly the same thing to the CEO, the sales manager, and the AI
- This shared language is what allows AI to reason about the business correctly

**Layer 3: Business Rules (available today)**

From 08-BUSINESS-RULES.md — the inviolable constraints that govern operations:

- Margin floor rules (BR-COM-001: minimum margin by service category)
- Quotation approval thresholds (BR-COM-003: CEO approval required above EGP 500K)
- Procurement rules (BR-PROC-003: three quotes required above EGP 50K)
- Budget validation rules (BR-PROC-004: no PO exceeds approved budget)
- Credit verification rules (BR-FIN-001: verify client creditworthiness before activation)

These rules are NOT suggestions the AI should consider. They are hard constraints the AI must enforce.

**Layer 4: Operational Data (accumulated over V1-V2, available for AI at V3)**

This is the data that does not exist yet but will be created as hotels use the platform:

- Work order history: what broke, when, how it was fixed, how long it took
- Maintenance compliance: what was scheduled vs. what was completed
- Supplier performance: delivery times, quality ratings, price trends
- Procurement patterns: what was ordered, from whom, at what price, with what lead time
- Equipment failure patterns: which assets fail repeatedly, under what conditions
- Project execution data: budget vs. actual, milestone timelines, snag resolution rates
- Energy consumption patterns: seasonal variation, system-by-system consumption, anomaly events

This is the data that transforms AI from "knowledgeable" to "intelligent about this specific hotel."

**Layer 5: Market Intelligence (accumulated over V2-V3, available for AI at V4)**

- Pricing trends for hospitality equipment in Egypt (EGP, USD, EUR fluctuations)
- Supplier market dynamics (new entrants, market exits, capacity constraints)
- Regulatory changes (updated Civil Defense requirements, new brand standards)
- Industry benchmarks (energy cost per occupied room, maintenance cost as % of revenue)
- Material availability and lead time trends

### 3.3 The Knowledge Maturity Curve

```
Knowledge Layer    V1 (Now)    V2 (7-18mo)    V3 (18-36mo)    V4 (36+mo)
─────────────────  ──────────  ─────────────  ──────────────  ────────────
Layer 1: Engineering    ✓            ✓              ✓               ✓
         Knowledge    (Documented) (Digitized)   (AI-Consumed)  (AI-Extended)

Layer 2: Ubiquitous    ✓            ✓              ✓               ✓
         Language    (Documented) (Enforced)     (AI-Native)     (AI-Native)

Layer 3: Business      ✓            ✓              ✓               ✓
         Rules        (Documented) (Automated)    (AI-Enforced)   (AI-Adaptive)

Layer 4: Operational   ✗            Accumulating   Usable          Rich
         Data         (None)       (Basic WOs,    (12+ months     (Multi-year,
                                   POs, projects)  per property)   multi-property)

Layer 5: Market        ✗            ✗              Accumulating    Usable
         Intelligence  (None)       (None)         (Price trends,  (Cross-tenant
                                                supplier data)    benchmarks)
```

**The critical insight:** Layers 1-3 exist today as documents. They must be digitized and structured for AI consumption in V1-V2. Layer 4 requires the platform to be in daily use — that is the V2 prerequisite for V3 AI. Layer 5 requires multi-tenant data maturity — that is the V3 prerequisite for V4 AI.

---

## 4. AI Capability Roadmap

### 4.1 Version Philosophy

Each version of the AI roadmap is defined by what data exists and what business value it enables. There is no AI without data. There is no data without a platform people use daily. The platform must come first. AI follows.

### 4.2 V1: Foundation — NO AI in Software (Months 1-6)

**What exists:** Nothing. The platform is being built.

**What AI work happens in V1:**

- **AI-Ready Data Architecture:** Every database table, every API response, every event published is designed with future AI consumption in mind. Equipment records include structured fields for manufacturer, model, installation date, capacity — not just a text description. Work order records include category, priority, resolution code, and affected asset — not just a title and status. This is not extra work; it is the correct data model for the business regardless of AI.

- **Structured Knowledge Digitization:** The content of 06-HOSPITALITY-KNOWLEDGE.md is encoded into structured, machine-parseable formats. Equipment specifications become structured records, not paragraphs. Maintenance schedules become data tables, not narrative text. Brand knowledge becomes relational data. This structured knowledge becomes the seed of the AI knowledge base.

- **Business Rules as Code:** The rules from 08-BUSINESS-RULES.md are implemented as enforced constraints in the platform, not as documents that humans must remember. When a quotation's margin falls below the floor, the system blocks it — not because an AI detected it, but because a business rule was coded correctly. This is the foundation that AI will later enforce more intelligently.

- **API Design for Future AI Agents:** All APIs are designed as the tools that future AI agents will call. They accept structured parameters, return structured responses, enforce authorization, and log access. When the Conversational Assistant is built in V2, it does not need new APIs — it calls the same APIs the UI calls today.

- **Event Architecture:** Domain events (WorkOrderClosed, POCreated, QuotationApproved) are published for every significant state change. These events are the triggers for future AI agents. The Maintenance Intelligence Agent in V3 does not poll a database — it subscribes to WorkOrderClosedEvent and analyzes patterns. The event architecture must be correct from V1.

**What AI does NOT happen in V1:**

- No LLM API calls in production
- No RAG pipeline
- No AI agents
- No natural language interface
- No AI-generated reports
- No predictive analytics

**Why:** Building AI before the platform has users and data is designing for a phantom. The work in V1 is to build the platform so well that it generates the data AI needs. This is not a compromise — it is the correct sequence.

**Business Objectives Served:**

| V1 AI-Ready Work | Business Objective | How |
|---|---|---|
| AI-ready data architecture | Reduce Cost, Improve Quality | Structured data reduces manual processing and enables future automation |
| Knowledge digitization | Increase Trust, Reduce Risk | Structured knowledge enforces consistency and compliance |
| Business rules as code | Reduce Risk | Automated rule enforcement prevents margin, budget, and compliance violations |
| Event architecture | All six | Events enable real-time responsiveness and future AI triggers |

### 4.3 V2: Assisted Intelligence (Months 7-18)

**What exists:** Platform in daily use with initial clients. Basic operational data accumulating (work orders, POs, quotations, supplier records). Structured knowledge base digitized and indexed.

**AI Capabilities:**

**Capability 1: Smart Search — Natural Language Access to Knowledge**

| Attribute | Detail |
|---|---|
| **What it does** | A Triangle Black engineer types "What are the maintenance requirements for a Carrier 30XA chiller?" and gets the specific, structured answer from the hospitality knowledge base — not a generic web search result. |
| **Business Objective** | Reduce Cost (engineers find answers in seconds instead of calling manufacturers or searching manuals), Improve Engineering Quality (correct maintenance procedures applied) |
| **Hospitality Knowledge Used** | Layer 1 (Structured Engineering Knowledge): HVAC maintenance requirements, brand-specific procedures, seasonal considerations |
| **How it works** | RAG pipeline retrieves relevant knowledge base sections. LLM synthesizes answer in natural language (English or Arabic). Source cited. No action taken — information only. |
| **Example query (Arabic)** | "ما هي متطلبات الصيانة الدورية لمكيف كاريير 30XA في منتجع شرم الشيخ؟" → Returns structured maintenance schedule with coastal environment adjustments |
| **Honest assessment** | Basic RAG. Works well for knowledge base questions. Cannot answer questions about data not in the knowledge base (no operational data intelligence yet). |
| **Data requirement** | Structured knowledge base (digitized in V1). No operational data required. |

**Capability 2: Document Intelligence — Extract Structure from Unstructured Documents**

| Attribute | Detail |
|---|---|
| **What it does** | Automatically extracts key data from supplier quotations, equipment certificates, and project drawings. When a supplier sends a PDF quotation for HVAC equipment, the AI extracts: equipment description, brand, model, quantity, unit price, total price, lead time, and warranty terms — and maps these to the structured data model. |
| **Business Objective** | Reduce Cost (eliminates manual data entry from supplier quotes — a significant time sink for procurement teams), Reduce Risk (catches missing terms or ambiguous specifications before they become disputes), Increase Trust (faster quotation turnaround to clients) |
| **Hospitality Knowledge Used** | Layer 1 (equipment terminology, brand names, specification formats) + Layer 2 (Ubiquitous Language — the AI knows that "chiller" means a specific thing in Triangle Black's context, not a generic cooling device) |
| **How it works** | Supplier uploads PDF. AI extracts structured fields using LLM with structured output schema. Extracted data mapped to the platform's data model (LineItem, SupplierQuotation entities from 10-DOMAIN-DRIVEN-DESIGN.md). Human reviews and confirms before data is committed. |
| **Honest assessment** | High-value, high-ROI capability. Even 80% accuracy on extraction saves enormous time — the human reviewer corrects 20% rather than typing 100%. Works from day one because it relies on document structure, not operational data. |
| **Data requirement** | Document upload pipeline (built in V1). No historical data required. |

**Capability 3: Supplier Suggestion — Informed Recommendations for RFQs**

| Attribute | Detail |
|---|---|
| **What it does** | When a Triangle Black engineer creates an RFQ for "3-ton split unit air conditioner for hotel guest rooms, coastal environment," the AI suggests which suppliers from the qualified supplier list have relevant capabilities and recent performance data. It does not make the final selection — it narrows the list from 50 suppliers to 5-8 relevant ones. |
| **Business Objective** | Reduce Cost (targeted RFQs get better pricing than broadcast RFQs), Improve Engineering Quality (suppliers with proven hospitality experience preferred), Reduce Risk (suppliers with compliance gaps flagged) |
| **Hospitality Knowledge Used** | Layer 1 (equipment brand knowledge — which brands serve hotel HVAC), Layer 3 (Business Rules — BR-PROC-003 requires 3+ quotes above EGP 50K) |
| **How it works** | AI analyzes RFQ requirements, matches against supplier qualification records (categories served, brands carried, geographic coverage), ranks by relevance and recent performance score, presents shortlist. Human selects and sends. |
| **Honest assessment** | Useful but limited by data maturity. In early V2, supplier qualification data is thin. As more POs are placed and rated, the suggestion quality improves. This is a capability that gets better with use. |
| **Data requirement** | Supplier qualification records (from V1 CRM/procurement modules). Performance data improves over time. |

**Capability 4: Report Drafting Assistance — Faster Client-Facing Deliverables**

| Attribute | Detail |
|---|---|
| **What it does** | Generates draft operational reports for Triangle Black Operations Managers to review before sending to clients. The AI takes structured data (work order counts, completion rates, PM compliance, energy metrics) and drafts a professional narrative in English or Arabic. The human reviews, edits, and approves. |
| **Business Objective** | Reduce Cost (Operations Managers spend less time writing reports), Increase Trust (professional, consistent, data-grounded reports), Increase Retention (clients receive regular, valuable operational insights) |
| **Hospitality Knowledge Used** | Layer 1 (KPI definitions from §6 of hospitality knowledge: energy cost per occupied room, maintenance cost as % of revenue, PM compliance rate), Layer 2 (Ubiquitous Language ensures correct terminology in reports) |
| **How it works** | Scheduled job triggers weekly/monthly. AI queries operational data from APIs. Generates narrative following Triangle Black's report template. Human reviews in platform, edits if needed, approves for delivery. |
| **Honest assessment** | High value for retention. Reports are a key client touchpoint. Even a basic draft that the Operations Manager polishes saves 30-60 minutes per report. Quality improves as data richness increases. |
| **Data requirement** | 3+ months of operational data per property. Sufficient for basic KPI reporting. |

### 4.4 V3: Predictive Intelligence (Months 18-36)

**What exists:** 12+ months of operational data per property. Sufficient work order history for pattern detection. Multiple properties with established baselines. Rich supplier performance data.

**AI Capabilities:**

**Capability 5: Maintenance Pattern Detection — Learn From What Breaks**

| Attribute | Detail |
|---|---|
| **What it does** | Analyzes work order history to detect recurring failure patterns before they become operational crises. "Floor 4 guest room FCUs have had 5 drain blockage work orders in 90 days. This pattern suggests the condensate drain piping on this floor may have a systemic issue — recommend plumbing inspection." |
| **Business Objective** | Improve Engineering Quality (preventive intervention before guest-impacting failures), Reduce Cost (planned maintenance is 3-5x cheaper than emergency repair), Increase Trust (proactive maintenance demonstrates engineering competence) |
| **Hospitality Knowledge Used** | Layer 1 (common failure modes by equipment type — e.g., "bearing failure in commercial washers is a common and costly failure, typically caused by overloading or inadequate maintenance"), Layer 4 (operational data — work order history, PM compliance records) |
| **How it works** | Subscribes to WorkOrderClosedEvent. Accumulates patterns per asset. When threshold reached (e.g., ≥3 reactive WOs on same asset in 90 days), generates AI Insight with evidence, severity, and recommended action. Human approves action. |
| **Pattern specificity** | The AI knows that HVAC failures in July in Sharm El Sheikh are expected (summer peak, §5.1) — it does not alarm about seasonal patterns. It alarms about patterns that deviate from the expected seasonal baseline for that property type and location. |
| **Honest assessment** | This is where the AI starts delivering real, measurable value. But it requires 12+ months of data. Before that, the patterns are statistically meaningless. The temptation to build this in V2 must be resisted. |
| **Data requirement** | 12+ months of work order history per property. 5+ reactive incidents per asset category for meaningful pattern detection. |

**Capability 6: Procurement Anomaly Detection — Catch What Humans Miss**

| Attribute | Detail |
|---|---|
| **What it does** | Monitors procurement patterns to detect spending anomalies, price increases, supplier concentration risk, and budget pace issues. "Supplier X's price for HVAC filters has increased 23% above their 6-month average. This may reflect market conditions or an unfavorable renegotiation. Recommend obtaining competing quotes." |
| **Business Objective** | Reduce Cost (catches price increases and spending anomalies early), Reduce Risk (supplier concentration and budget overruns flagged before they become crises) |
| **Hospitality Knowledge Used** | Layer 1 (seasonal procurement patterns — "expect 40% higher HVAC parts spend in June-August" from §5.1), Layer 3 (business rules — BR-PROC-004 budget validation, BR-PROC-003 three-quote requirement), Layer 4 (12+ months of procurement data for baseline establishment) |
| **How it works** | Subscribes to InvoiceMatchedEvent and POCreatedEvent. Compares current prices against historical baselines per supplier and category. Flags anomalies above configurable thresholds (e.g., >15% price increase). Checks budget utilization rate. Generates alerts. |
| **Honest assessment** | Procurement anomaly detection is high-value and relatively low-risk (informational, no autonomous action). The main failure mode is false positives — flagging normal seasonal price increases as anomalies. The hospitality knowledge layer (seasonal patterns, import lead times) reduces false positives significantly. |
| **Data requirement** | 12+ months of invoice and PO data per property. Sufficient for establishing per-supplier, per-category baselines. |

**Capability 7: Equipment Lifecycle Intelligence — Know When to Replace, Not Just Repair**

| Attribute | Detail |
|---|---|
| **What it does** | Tracks equipment age, maintenance cost trends, and failure frequency to recommend replacement timing. "Chiller Plant CP-01 (Carrier 30XA, installed 2012) has had 4 unplanned repairs totaling EGP 280,000 in the last 18 months, and maintenance cost trend is increasing 35% year-over-year. At 13 years old, this unit is approaching end-of-economic-life. Recommend: obtain replacement quotes and budget for Q2 next year (winter maintenance window)." |
| **Business Objective** | Improve Engineering Quality (data-driven replacement decisions), Reduce Cost (avoiding the "repair trap" where aging equipment consumes disproportionate maintenance budget), Increase Trust (proactive capital planning advice positions Triangle Black as a strategic partner, not a reactive contractor) |
| **Hospitality Knowledge Used** | Layer 1 (equipment lifecycle data — chillers: 15-25 years, FCUs: 10-15 years, kitchen equipment: 7-15 years from §7.1; replacement decision criteria from §7.2; seasonal maintenance windows from §5.2), Layer 4 (actual maintenance cost data, failure frequency data) |
| **How it works** | Combines knowledge base lifecycle data with actual property maintenance history. Calculates maintenance cost trend. Compares against replacement cost estimates. Factors in seasonal constraints (don't replace a chiller in July — wait for winter window per §5.2). Generates replacement recommendation with financial justification. |
| **Honest assessment** | This is one of the highest-value AI capabilities for Triangle Black's business model. A chiller replacement for a 400-room resort is a multi-million EGP project — the kind of capital project Triangle Black wants to be involved in. AI that identifies the right time to replace positions Triangle Black as the trusted advisor. But it requires 3+ years of maintenance cost data to be credible. |
| **Data requirement** | 36+ months of maintenance cost history per major asset. Asset installation date records. Current replacement cost estimates. |

**Capability 8: Energy Consumption Analysis — Where Is the Money Going?**

| Attribute | Detail |
|---|---|
| **What it does** | Analyzes energy consumption patterns to identify efficiency opportunities and anomalies. "Total energy consumption increased 18% month-over-month, but occupancy only increased 5%. The increase is concentrated in the HVAC system. Investigation: cooling tower approach temperature has degraded from 5°C to 9°C, suggesting condenser fouling or water treatment issues — both consistent with Red Sea coastal operating conditions (salt air, high TDS water)." |
| **Business Objective** | Reduce Cost (energy is 8-15% of hotel operating costs — even small efficiency improvements are significant), Increase Retention (energy savings are a tangible, measurable value Triangle Black delivers), Improve Engineering Quality (identifies specific technical issues, not just "use less energy") |
| **Hospitality Knowledge Used** | Layer 1 (energy KPIs — "energy cost per occupied room" from §6.2, HVAC system knowledge from §2, coastal environment factors from §5.5), Layer 4 (actual energy consumption data, BMS integration data if available) |
| **How it works** | Ingests energy data (utility bills or BMS integration). Normalizes against occupancy. Compares month-over-month and year-over-year. Identifies system-level anomalies. Cross-references with maintenance history and environmental conditions. Generates specific, actionable recommendations. |
| **Honest assessment** | High value but requires energy data that many hotels do not have structured. The minimum viable version works with monthly utility bills. The advanced version requires BMS integration (per §3.8 of hospitality knowledge, BMS data is the primary tool for energy management). |
| **Data requirement** | Monthly energy bills (minimum). BMS data (preferred). 12+ months for seasonal baseline. |

### 4.5 V4: Autonomous Agents (36+ months)

**What exists:** Multi-year operational data across multiple properties. Established AI accuracy baselines (acceptance rates, precision, recall). Cross-tenant anonymized benchmarks available. Proven human trust in AI recommendations from V3.

**AI Capabilities:**

**Capability 9: Quotation Intelligence — Draft Quotations from RFQs**

| Attribute | Detail |
|---|---|
| **What it does** | Receives a client RFQ, identifies the engineering scope, matches against the knowledge base for equipment specifications, pulls historical pricing for similar projects, and drafts a quotation with line items, costs, and margin calculation. The Sales Engineer reviews, adjusts, and approves. |
| **Business Objective** | Generate Revenue (faster quotation turnaround improves win rates — BR-COM-002 requires RFQ response within 48 hours), Reduce Cost (quotation preparation is a significant labor cost for the sales/engineering team) |
| **Hospitality Knowledge Used** | All five layers: equipment specifications, supplier pricing data, project history, business rules (margin floors, approval thresholds), market pricing trends |
| **How it works** | RFQ document ingested via Document Intelligence (V2 capability). Scope extracted and mapped to Bill of Quantities. Equipment specifications matched against knowledge base. Historical pricing retrieved for similar items. Supplier quotes requested automatically (V3 procurement capability). Quotation drafted with margin applied per business rules. Routed through approval workflow per BR-COM-003. |
| **Honest assessment** | This is the "holy grail" capability for Triangle Black's commercial efficiency. But it requires all prior capabilities to be mature. The quotation must be accurate (requires knowledge base + supplier data), priced correctly (requires market intelligence), compliant (requires business rules), and approved (requires workflow). Premature deployment = inaccurate quotations = lost trust = destroyed credibility. Not before 36 months. |
| **Data requirement** | 3+ years of quotation history. 100+ completed projects with actual costs. Established supplier pricing database. |

**Capability 10: Supplier Negotiation Intelligence — Know the Market Before Negotiating**

| Attribute | Detail |
|---|---|
| **What it does** | Before a procurement negotiation, the AI prepares a brief: historical prices paid for this item, current market conditions, supplier's recent performance trend, alternative suppliers, and estimated fair price range. "You paid EGP 45,000 for this compressor in March. The supplier's prices have increased 12% across all categories since then due to EGP/USD depreciation. However, a competing supplier quoted EGP 42,000 last month for the same spec. Estimated fair range: EGP 42,000-47,000." |
| **Business Objective** | Reduce Cost (informed negotiation captures better pricing), Reduce Risk (prevents overpayment, identifies supplier margin inflation) |
| **Hospitality Knowledge Used** | Layer 4 (historical procurement data), Layer 5 (market pricing trends, currency impact on equipment pricing from §8.3), Layer 1 (equipment specification knowledge ensures like-for-like comparison) |
| **Honest assessment** | Requires cross-tenant market data (Layer 5), which means multiple properties contributing procurement data. Also requires understanding of currency dynamics, which are specific to the Egyptian market. High value but late-stage capability. |
| **Data requirement** | 3+ years of procurement data across 10+ properties. Market pricing trend data. Currency history. |

**Capability 11: Compliance Monitoring — Never Miss a Certificate Expiry**

| Attribute | Detail |
|---|---|
| **What it does** | Continuously monitors certificate expiry dates, regulatory deadlines, and brand standard compliance requirements. "Fire alarm system annual inspection certificate expires in 22 days. Contact: El-Salam Fire Protection. Last inspection: 12 months ago. Egyptian Civil Defense requires annual recertification. Recommended: schedule inspection immediately — Civil Defense inspections have 30-day lead time in current period." |
| **Business Objective** | Reduce Risk (expired certificates are a legal and operational liability), Increase Trust (proactive compliance monitoring demonstrates professionalism) |
| **Hospitality Knowledge Used** | Layer 1 (compliance requirements — NFPA 72 annual inspection, Civil Defense requirements from §4.2 and §4.4, brand standard schedules), Layer 4 (actual certificate data and inspection history) |
| **How it works** | Subscribes to SupplierDocumentExpiredEvent and CertificateExpiryEvent. Cross-references compliance calendar (from knowledge base) with actual dates. Factors in lead times (inspection scheduling, supplier availability). Generates reminders at appropriate intervals (30 days, 14 days, 7 days, 1 day). |
| **Honest assessment** | Lower AI complexity, higher operational value. Could be partially implemented in V2 as rule-based (not AI-based) compliance monitoring, with AI enhancement in V4 for intelligent scheduling and lead time awareness. |
| **Data requirement** | Certificate and document records from V1/V2. Compliance calendar from knowledge base. |

**Capability 12: Property Benchmarking — How Does This Hotel Compare?**

| Attribute | Detail |
|---|---|
| **What it does** | Compares a property's engineering performance against anonymized benchmarks from similar properties. "Your energy cost per occupied room is EGP 127 — 18% above the benchmark for 400-room Red Sea resorts (EGP 108 average). Top performers in this segment achieve EGP 85-95 through chiller optimization and BMS scheduling. Your PM compliance rate of 91% is above the 88% segment average but below the 95% brand standard target." |
| **Business Objective** | Increase Retention (benchmarking creates dependency — clients rely on Triangle Black for performance visibility), Increase Trust (objective, data-driven performance assessment), Reduce Cost (identifies specific areas where the property is above benchmark, enabling targeted improvement) |
| **Hospitality Knowledge Used** | Layer 1 (KPI definitions and industry benchmarks from §6), Layer 4 (actual performance data), Layer 5 (cross-tenant anonymized data for benchmark calculation) |
| **Honest assessment** | Requires opt-in from multiple properties for cross-tenant benchmarking. Requires careful anonymization. Requires sufficient sample size for meaningful benchmarks (10+ properties per segment). This is a V4 capability because the data prerequisites are substantial and the privacy considerations are significant. |
| **Data requirement** | 10+ properties with 12+ months of data each. Opt-in consent for benchmarking. Statistical sample size sufficient for segment comparison. |

---

## 5. Knowledge Base Architecture

### 5.1 How Knowledge Is Structured for AI Consumption

The knowledge base is not a document repository. It is a structured, queryable, machine-readable representation of Triangle Black's hospitality engineering expertise. The structure must serve AI retrieval — not human browsing.

**Category 1: Engineering System Knowledge**

Structured per the template in 06-HOSPITALITY-KNOWLEDGE.md. For each engineering system (HVAC, electrical, plumbing, fire safety, kitchen, laundry, pools, BMS):

```
EngineeringSystem:
  name: "HVAC"
  subsystems: ["Chiller Plants", "AHUs", "FCUs", "Cooling Towers", "Boilers", "BMS Integration"]
  
  for each subsystem:
    types: [structured list of system types]
    components: [structured list with descriptions]
    brands_common_in_egypt: [
      { name: "Carrier", market_position: "strong in large commercial", notes: "..." },
      { name: "Daikin", market_position: "dominates VRF/VRV segment", notes: "..." },
      ...
    ]
    maintenance_requirements:
      daily: [list]
      weekly: [list]
      monthly: [list]
      quarterly: [list]
      annual: [list]
    common_failures: [
      { failure: "compressor bearing failure", cause: "...", impact: "...", prevention: "..." },
      ...
    ]
    energy_considerations: [list]
    compliance_standards: ["ASHRAE 15", "ASHRAE 62.1", ...]
    tb_services: [list of services Triangle Black offers for this system]
```

**Category 2: Regional and Environmental Knowledge**

Structured per §5 of 06-HOSPITALITY-KNOWLEDGE.md:

```
RegionalKnowledge:
  egypt:
    summer_peak:
      months: [6, 7, 8, 9]
      conditions: "ambient > 40°C, high humidity in Red Sea corridor"
      risk: "HVAC systems at maximum capacity, failure risk highest"
      procurement_warning: "HVAC spare parts lead times extend"
    winter_maintenance_window:
      months: [12, 1, 2]
      opportunity: "major maintenance activities requiring equipment shutdown"
    peak_occupancy_periods:
      - name: "Ramadan"
        impact: "100% occupancy possible, zero tolerance for equipment failure"
      - name: "Eid al-Fitr"
        impact: "domestic tourism peak"
      - name: "Christmas/New Year"
        impact: "international tourism peak"
    environmental_factors:
      coastal_red_sea:
        salt_air_corrosion: "accelerates degradation of outdoor equipment"
        dust_accumulation: "more frequent filter changes required"
        hard_water: "rapid scale buildup, especially desalinated water in Sharm"
        humidity: "promotes biological growth in cooling towers and AHUs"
```

**Category 3: Equipment Lifecycle Knowledge**

Structured per §7 of 06-HOSPITALITY-KNOWLEDGE.md:

```
EquipmentLifecycle:
  chiller:
    typical_lifespan_years: [15, 25]
    notes: "centrifugal chillers in well-maintained installations can reach 25 years"
    replacement_criteria:
      - criterion: "age > expected lifespan"
        weight: high
      - criterion: "maintenance cost trend increasing"
        weight: high
      - criterion: "energy efficiency vs current technology"
        weight: medium
      - criterion: "refrigerant regulatory compliance"
        weight: medium
      - criterion: "spare parts availability"
        weight: high
      - criterion: "alignment with renovation plans"
        weight: low
  fcu:
    typical_lifespan_years: [10, 15]
    notes: "guest room FCUs may need more frequent replacement due to harsh environment"
  ...
```

**Category 4: Standards and Compliance Knowledge**

Structured per §4 of 06-HOSPITALITY-KNOWLEDGE.md, mapped to the engineering systems and services they govern:

```
ComplianceStandard:
  nfpa_101:
    name: "Life Safety Code"
    applies_to: ["hotel building design", "fire egress", "occupancy limits"]
    enforcement: "referenced by international hotel brands and Egyptian authorities"
    ai_usage: "when recommending fire safety upgrades or assessing compliance gaps"
  egyptian_electrical_code:
    name: "Egyptian Electrical Code"
    applies_to: ["all electrical installation and equipment"]
    enforcement: "governs all electrical work in Egypt"
    ai_usage: "when specifying electrical equipment or reviewing electrical work"
  ...
```

**Category 5: Supply Chain Knowledge**

Structured per §8 of 06-HOSPITALITY-KNOWLEDGE.md:

```
SupplyChainKnowledge:
  egypt:
    import_lead_times:
      commonly_stocked_local: "2 weeks"
      specialized_or_direct: "16+ weeks"
      custom_specifications: "may extend significantly"
    distribution:
      major_distributors: ["Cairo", "Alexandria"]
      red_sea_limitation: "limited local inventory in Sharm/Hurghada, many parts ship from Cairo"
    currency_risk:
      currencies: ["USD", "EUR", "CNY"]
      impact: "fluctuations significantly impact project costs and quotation pricing"
```

### 5.2 Knowledge Base Governance

**Document Lifecycle:**

| Status | Meaning | AI Retrieval |
|---|---|---|
| DRAFT | Uploaded, not yet verified | No |
| REVIEW | Pending human review | No |
| ACTIVE | Verified, current | Yes |
| SUPERSEDED | Replaced by newer version | No |
| ARCHIVED | Retained for audit | No |

**Review Authority:**

| Knowledge Category | Review Required By |
|---|---|
| Engineering system knowledge | Engineering Director |
| Compliance and standards | Engineering Director + Legal |
| Regional/environmental knowledge | Engineering Director |
| Supply chain knowledge | Procurement Manager |
| Business rules | Domain Expert / CTO |

**Refresh Policy:**

- Regulatory documents: reviewed annually and when regulatory changes are announced
- Equipment lifecycle data: reviewed annually with field experience
- Supply chain data: reviewed quarterly (market conditions change rapidly in Egypt)
- Brand knowledge: updated when new brands enter the market or existing brands change distribution

---

## 6. RAG (Retrieval-Augmented Generation) Architecture

### 6.1 Why RAG Is Essential for Hospitality AI

Without RAG, when a hotel Chief Engineer asks about HVAC maintenance, the AI responds with general knowledge from its training data. This general knowledge does not know:

- That a Carrier 30XA chiller in a Sharm El Sheikh resort needs more frequent condenser cleaning due to salt air
- That the winter months (December-February) are the correct time for major HVAC maintenance in Egypt
- That Central Aire is a locally available brand that may have better spare parts availability than imported alternatives
- That the Egyptian Civil Defense Authority requires specific fire safety documentation

With RAG, the AI retrieves the relevant sections from the structured knowledge base and grounds its response in Triangle Black's specific, verified, hospitality-engineering expertise.

### 6.2 RAG Pipeline

```
User Query or Agent Trigger
         │
         ▼
┌─────────────────────────┐
│  1. QUERY PROCESSING     │
│  - Intent classification │
│  - Entity extraction     │
│    (which system? which  │
│     equipment? which     │
│     location?)           │
│  - Language detection    │
│    (en/ar routing)       │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  2. EMBEDDING GENERATION │
│  - English queries:      │
│    text-embedding-3-large│
│  - Arabic queries:       │
│    multilingual-e5-large │
│  - Hybrid: embed in both │
│    languages, merge      │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  3. VECTOR SEARCH        │
│  - pgvector (PostgreSQL) │
│  - Tenant-scoped filter  │
│  - Top-K=10 candidates   │
│  - HNSW index            │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  4. RE-RANKING           │
│  - Cross-encoder re-rank │
│  - 10 → top 3-5 results  │
│  - Relevance threshold:  │
│    0.65 minimum          │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  5. CONTEXT ASSEMBLY     │
│  - Format with source    │
│    attribution           │
│  - Inject into prompt    │
│  - Record retrieved docs │
│    for audit trail       │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  6. LLM GENERATION       │
│  - Grounded response     │
│  - Structured output     │
│    (JSON for agents,     │
│     narrative for reports│
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  7. POST-PROCESSING      │
│  - Hallucination guard   │
│  - Safety check          │
│  - Citation injection    │
│  - Scope enforcement     │
│  - Language consistency  │
└─────────────────────────┘
```

### 6.3 Embedding Strategy

**English Content (primary):**

| Attribute | Value |
|---|---|
| Model | text-embedding-3-large (OpenAI) |
| Dimensions | 1536 |
| Usage | All English knowledge base content, operational documents |

**Arabic Content:**

| Attribute | Value |
|---|---|
| Model | multilingual-e5-large (self-hosted) |
| Dimensions | 1024 |
| Usage | Arabic documents, bilingual content, Arabic queries |

**Why Hybrid for Arabic:**

Arabic queries need to retrieve from both Arabic and English knowledge base content. The hybrid approach:

1. Embed Arabic query with multilingual model
2. Retrieve from multilingual index (Arabic docs)
3. Also translate query to English, embed, retrieve from English index
4. Merge and re-rank results from both retrievals

This ensures an Arabic-speaking Chief Engineer in Sharm El Sheikh gets answers grounded in the full knowledge base, not just the Arabic subset.

### 6.4 Chunking Strategy

| Parameter | Value | Rationale |
|---|---|---|
| Chunk size | 512 tokens | Sweet spot for precision — small enough to be specific, large enough for context |
| Overlap | 50 tokens | Preserves cross-chunk context |
| Method | Semantic chunking | Split at paragraph/section boundaries, not at fixed character counts |
| Tables | Chunked as complete units | Never split a table mid-row |
| Metadata | Document type, system, brand, location, language | Enables filtered retrieval |

### 6.5 Context Window Management

```
GPT-4o context window: 128,000 tokens
Cost-efficient usage cap: 80,000 tokens per call

Allocation:
  System Prompt:          2,000 tokens   (2.5%)
  RAG Retrieved Docs:    15,000 tokens  (18.75%)
  Tool Results:          20,000 tokens  (25%)
  Conversation History:   8,000 tokens  (10%)
  User Request:           1,000 tokens  (1.25%)
  Reserved for Output:   10,000 tokens  (12.5%)
  Safety Buffer:         24,000 tokens  (30%)

Overflow Strategy:
  Tool results exceed allocation → prioritize most recent + most relevant
  Conversation history exceeds allocation → summarize oldest turns, keep last 5 verbatim
  Never silently truncate — every truncation is logged
```

---

## 7. AI Agent Architecture (V3+)

### 7.1 Agent Design Principles

Every agent follows a strict design contract that ensures traceability, accountability, and business alignment:

```
Agent Design Contract:
  Name:            Human-readable identity
  Domain:          Which bounded context it serves
  Primary Role:    What it does (one sentence)
  Business Objective: Which of the six objectives it serves
  Inputs:          What data it receives
  Outputs:         What it produces
  Hospitality Knowledge Layer: Which layers it uses (1-5)
  Tools:           What APIs it calls
  Triggers:        What activates it (user, event, schedule)
  Constraints:     What it CANNOT do
  Confidence Threshold: Minimum confidence to surface output
  Fallback:        What happens when it fails
  Human Gate:      Does output require human approval?
  Autonomy Level:  Per the framework below
```

### 7.2 Agent Types and Timeline

| Agent | Version | Autonomy Level | Business Objective |
|---|---|---|---|
| Knowledge Search Assistant | V2 | Inform (Level 1) | Reduce Cost, Improve Quality |
| Document Extraction Agent | V2 | Inform (Level 1) | Reduce Cost, Reduce Risk |
| Supplier Suggestion Agent | V2 | Advisor (Level 2) | Reduce Cost, Improve Quality |
| Report Drafting Agent | V2 | Inform (Level 1) | Reduce Cost, Increase Trust |
| Maintenance Pattern Agent | V3 | Advisor (Level 2) | Improve Quality, Reduce Cost |
| Procurement Anomaly Agent | V3 | Inform (Level 1) | Reduce Cost, Reduce Risk |
| Equipment Lifecycle Agent | V3 | Advisor (Level 2) | Improve Quality, Increase Trust |
| Energy Analysis Agent | V3 | Inform (Level 1) | Reduce Cost, Increase Retention |
| Quotation Intelligence Agent | V4 | Advisor (Level 2) | Generate Revenue, Reduce Cost |
| Negotiation Intelligence Agent | V4 | Inform (Level 1) | Reduce Cost |
| Compliance Monitor Agent | V4 | Inform (Level 1) | Reduce Risk |
| Benchmarking Agent | V4 | Inform (Level 1) | Increase Retention, Increase Trust |

### 7.3 Autonomy Level Framework

```
LEVEL 0: SILENT OBSERVER
  AI collects data, learns patterns, produces no user-facing output.
  Duration: first 3 months of platform usage per property.

LEVEL 1: INFORMER
  AI surfaces information. Humans make all decisions.
  AI cannot modify any data.
  All V2 agents start here.

LEVEL 2: ADVISOR
  AI recommends specific, bounded actions.
  Humans explicitly approve or reject.
  AI records human decisions for learning.
  V3 agents graduate to this level after demonstrating reliability.

LEVEL 3: EXECUTOR (not planned before V4+)
  AI executes specific, reversible, low-risk actions autonomously.
  Requires: 6+ months at Level 2 with >90% acceptance rate.
  Requires: explicit client opt-in.
  Always reversible within 24 hours.

LEVEL 4+: NOT PLANNED
  Autonomous negotiation, strategic capital planning, unsupervised
  operational decisions — these are not in the roadmap.
  The stakes in hospitality engineering are too high, the liability
  too unclear, and the regulatory framework too immature.
```

### 7.4 Human-in-the-Loop Design

Human-in-the-loop is not an afterthought — it is the default. Every AI capability in V2 and V3 requires human action to create operational impact. The AI recommends; the human decides.

**Three Approval Paths:**

**Path 1: Information Only** — AI surfaces insights that humans use to inform their own decisions. No action attached. Example: morning operational briefing, anomaly alert.

**Path 2: One-Click Approval** — AI recommends a specific, bounded, reversible action. Human sees evidence and approves or dismisses. Example: "Create this preventive maintenance task" or "Send RFQ to these 5 suppliers."

**Path 3: Structured Workflow Approval** — AI recommendation triggers a formal multi-stakeholder approval workflow. Example: AI recommends chiller replacement — requires Engineering Director review, GM approval, and CEO financial sign-off.

**There is no path where AI acts autonomously without human opt-in and demonstrated reliability.**

### 7.5 Agent Collaboration Patterns

In V3+, agents do not operate in isolation. They collaborate through shared data and event-driven triggers:

```
Work Order Closed Event
    │
    ├──→ Maintenance Pattern Agent (analyzes for recurring failures)
    │         │
    │         └──→ If pattern detected → generates Insight
    │                                      │
    │                                      └──→ Report Drafting Agent (includes in weekly report)
    │
    ├──→ Procurement Anomaly Agent (checks if parts cost was unusual)
    │
    └──→ Operational Data Store (feeds Equipment Lifecycle Agent's analysis)

Purchase Order Created Event
    │
    ├──→ Procurement Anomaly Agent (checks price against baseline)
    │
    └──→ Supplier Suggestion Agent (updates supplier performance model)

Quotation Approved Event
    │
    └──→ Equipment Lifecycle Agent (associates new equipment with property)
```

---

## 8. AI Security and Governance

### 8.1 Data Isolation — The Non-Negotiable Rule

**AI never crosses tenant boundaries.** This is enforced at every layer:

- **RAG retrieval:** Every vector search includes a `tenant_id` filter. The embedding model cannot bypass PostgreSQL Row-Level Security.
- **Tool calls:** Every API call made by an AI agent includes the requesting user's tenant and property scope. The API layer enforces authorization before returning data.
- **Prompt injection protection:** User input is sanitized before inclusion in prompts. Structured output formats constrain AI responses. Tenant context is injected by the server, never by the user.
- **Model API terms:** AI providers must have signed Data Processing Agreements with zero data retention for API calls. Annual re-verification required.
- **Cross-tenant learning:** Disabled by default. Anonymized cross-tenant benchmarking (V4) requires explicit opt-in from all participating tenants.

### 8.2 Human Approval for AI-Generated Quotations

AI-generated or AI-assisted quotations follow the same approval workflow as human-prepared quotations (per BR-COM-003):

- Quotations below EGP 200,000: Operations Manager approval
- Quotations EGP 200,000-500,000: Director approval
- Quotations above EGP 500,000: CEO approval

The AI does not bypass, shortcut, or weaken the approval chain. If anything, AI-generated quotations receive *more* scrutiny because the source is less trusted than an experienced engineer's work.

### 8.3 AI Confidence Scoring

Every AI output includes a confidence score:

| Score Range | Display | User Guidance |
|---|---|---|
| > 85% | Green indicator, "High confidence" | Act on this information |
| 65-85% | Amber indicator, "Medium confidence" | Verify before acting |
| < 65% | Grey indicator, "Low confidence" | Do not act without independent verification |

Below the configured threshold for the specific agent type, the AI output is not surfaced to the user — it is logged internally for quality improvement.

### 8.4 Audit Trail

Every AI action produces an immutable audit record:

```
AI Audit Record:
  - What agent was involved
  - What triggered it (user, event, schedule)
  - What data it accessed (tool calls, retrieved documents)
  - What it output (summary, not full content)
  - What confidence score it reported
  - Whether the human acted on it, dismissed it, or modified it
  - How long it took
  - What model and prompt version were used
  - What it cost (tokens, estimated USD)
```

Retention: Permanent. Access: TB_SUPER_ADMIN only. Export: Available for compliance reporting.

### 8.5 AI Output Safety Layer

Every AI response passes through a seven-step safety pipeline before reaching any user:

1. **Content Policy Check** — Flag offensive, discriminatory, or off-topic content
2. **Hallucination Guard** — Cross-check numeric claims against source data
3. **Scope Enforcement** — Verify no cross-tenant data in response
4. **Sensitive Data Detection** — Scan for PII patterns (emails, phones, IDs)
5. **Language Consistency** — Arabic queries must get Arabic responses
6. **Format Validation** — Structured outputs validated against JSON schema
7. **Output Logging** — Every response logged for audit and quality monitoring

---

## 9. AI Infrastructure (V2+)

### 9.1 Model Hosting Strategy

Triangle Black will NOT self-host foundation models in V2-V3. The cost, complexity, and operational burden of self-hosting LLMs is not justified at the expected scale. The strategy:

| Phase | Strategy | Rationale |
|---|---|---|
| V2 | API-only (OpenAI GPT-4o, Anthropic Claude) | Lowest operational burden. Pay per token. Scale with usage. |
| V3 | API-only + self-hosted embedding model | Embedding model (multilingual-e5-large) self-hosted for Arabic quality and cost. LLMs still API. |
| V4 | Evaluate fine-tuning if data volume justifies | Only if domain-specific accuracy gains justify the cost and complexity. |

### 9.2 Model Tiering

Not all AI tasks require the most expensive model. The tiered approach:

| Tier | Model | Usage | Cost Profile |
|---|---|---|---|
| Tier 1 (Complex) | GPT-4o or Claude 3.5 Sonnet | Report generation, complex reasoning, RAG with large context | Higher cost per token |
| Tier 2 (Structured) | GPT-4o-mini | Document extraction, classification, simple queries | Lower cost |
| Tier 3 (Embedding) | text-embedding-3-large | English document indexing and retrieval | Low cost |
| Tier 4 (Arabic Embedding) | multilingual-e5-large (self-hosted) | Arabic document indexing and retrieval | Fixed infra cost |

### 9.3 Model Abstraction

The application never hard-codes model names. All model references go through an `AIClientService` that maps task types to model configurations:

```
getModelForTask(task: AITask): ModelConfig
```

Changing models requires a configuration change and quality evaluation — never a code change. Model versions are pinned to exact release dates (e.g., `gpt-4o-2024-08-06`, not `gpt-4o`).

### 9.4 Inference Cost Management

| Control | Mechanism |
|---|---|
| Per-tenant monthly budget | Hard cap with 20% warning buffer |
| Rate limiting | Per user + per tenant AI endpoint limits |
| Caching | Identical queries within 5 minutes return cached response |
| Context pruning | Long conversations summarized to reduce token usage |
| Model routing | Simple tasks routed to cheaper models automatically |
| Cost monitoring | Daily cost tracking, alert on abnormal spend |
| Monthly cost report | Per-tenant, per-agent, per-model cost analysis |

### 9.5 Vector Database Operations

**Technology:** pgvector (PostgreSQL extension)

**Why pgvector over dedicated vector DB:**

- Reduces infrastructure complexity (one less system to operate)
- Transactional consistency with the main database
- Tenant isolation inherits PostgreSQL Row-Level Security
- Sufficient for V2-V3 scale (estimated <10M vectors)
- Migration path to dedicated vector DB (Weaviate, Qdrant) when scale requires

**Scale Planning:**

| Phase | Estimated Vectors | Approach |
|---|---|---|
| V2 (10 properties) | ~1M vectors | pgvector, single PostgreSQL instance |
| V3 (50 properties) | ~10M vectors | pgvector, optimized HNSW parameters |
| V4 (200+ properties) | ~50M+ vectors | Evaluate migration to dedicated vector DB |

---

## 10. Evaluation Framework

### 10.1 Why Evaluation Matters

"An AI system without measurement is a hypothesis. An AI system with measurement is a product."

AI quality degrades silently. A prompt change, a model update, or a shift in data patterns can cause AI outputs to become less accurate, less relevant, or less trusted — without any obvious failure. Continuous evaluation is the only defense.

### 10.2 Evaluation Metrics by Capability

**Smart Search (V2):**

| Metric | Target | Measurement |
|---|---|---|
| Answer accuracy | > 95% factually correct | Weekly human spot-check of 50 queries |
| Source relevance | > 90% of retrieved docs are relevant | Automated retrieval quality scoring |
| User satisfaction (CSAT) | > 75% positive (thumbs up/down) | Every query tracked |
| Query coverage | > 80% of queries answered (vs. "I don't know") | Automated logging |
| Response latency | < 5 seconds P95 | Every query timed |

**Document Extraction (V2):**

| Metric | Target | Measurement |
|---|---|---|
| Field extraction accuracy | > 90% of fields correctly extracted | Human review of 20% of extractions |
| Time saved per document | > 70% reduction in manual entry time | Time tracking: manual vs. AI-assisted |
| Human correction rate | < 20% of fields need correction | Tracking corrections in review step |

**Maintenance Pattern Detection (V3):**

| Metric | Target | Measurement |
|---|---|---|
| Precision | > 60% of insights acted upon by humans | Track insight created → user decision |
| Recall | > 40% of recurring failures predicted in advance | Post-hoc: check if failure was predicted |
| False positive rate | < 20% of acted-upon recommendations were wrong | Track outcomes of acted-upon insights |
| Lead time | > 14 days average (advance warning before failure) | Time from insight to actual failure |

**Procurement Anomaly Detection (V3):**

| Metric | Target | Measurement |
|---|---|---|
| Alert relevance | > 70% of alerts are actionable (not noise) | Human rating of alerts |
| False positive rate | < 30% of alerts are false positives | Track confirmed anomalies |
| Time to detection | < 24 hours from anomaly occurrence | Event timestamp vs. alert timestamp |

### 10.3 Evaluation Cadence

| Cadence | Activities |
|---|---|
| **Continuous (per AI call)** | Faithfulness check, safety filter, schema validation, latency measurement, cost tracking |
| **Weekly** | Compute precision, recall, CSAT per agent per tenant. Generate AI Quality Report. Alert on threshold breaches. |
| **Monthly** | Human evaluation panel rates 20 random outputs per agent. Compare human ratings vs. automated scores. Prompt iteration if quality degrading. |
| **Quarterly** | Full agent performance review. A/B test results evaluation. Model comparison (is current model still best?). Cost optimization review. Roadmap update — which agents advance? |

### 10.4 Golden Dataset

For each AI agent, a golden dataset of 50+ expert-evaluated input/output pairs is maintained. This dataset serves as the regression test for any prompt or model change. No prompt change is deployed without validation against the golden dataset. If quality scores drop on the golden dataset, the change is rejected.

---

## 11. Dependency Map — What Must Exist Before AI

### 11.1 Prerequisite Chain

```
V1 Prerequisites (for V2 AI):
  ├── Platform in production with initial clients
  ├── Structured knowledge base digitized and indexed
  ├── Business rules implemented as enforced platform constraints
  ├── Event architecture publishing domain events
  ├── APIs designed for future AI agent consumption
  └── Document upload pipeline operational

V2 Prerequisites (for V3 AI):
  ├── 12+ months of work order data per property
  ├── 12+ months of procurement data per property
  ├── 6+ months of supplier performance ratings
  ├── RAG pipeline operational with measured quality
  ├── At least 2 AI agents at Level 1 with proven reliability
  └── User trust established (CSAT > 75% on AI outputs)

V3 Prerequisites (for V4 AI):
  ├── 36+ months of operational data across multiple properties
  ├── 10+ properties with 12+ months of data each
  ├── Cross-tenant benchmarking opt-in from participating clients
  ├── Proven AI accuracy: >90% acceptance rate on V3 recommendations
  └── Established AI operations capability (dedicated AI engineer or team)
```

### 11.2 Organizational Prerequisites

| Prerequisite | When Needed | Current Status |
|---|---|---|
| AI-ready data architecture | V1 | Being designed |
| Structured knowledge base | V1 | Content exists, digitization in progress |
| AI API provider account and DPA | V2 | Not yet established |
| AI engineer or ML-capable developer | V2 | Not yet hired |
| Dedicated AI evaluation process | V2 | Not yet established |
| Vector database infrastructure | V2 | Not yet deployed |
| AI operations budget (monthly API costs) | V2 | Not yet budgeted |
| Cross-tenant data governance framework | V4 | Not yet designed |

---

## 12. What This Document Does NOT Define

This document intentionally does NOT define:

- **Specific prompt templates.** Prompts are code and should be version-controlled in the repository, not in architecture documents. They will be defined during implementation.
- **Database schemas for AI tables.** Schemas belong in 13-DATABASE-ARCHITECTURE.md and will be defined during implementation.
- **API specifications for AI endpoints.** APIs belong in the API documentation and will be defined during implementation.
- **Specific model versions.** Models change frequently. The selection criteria and tiering strategy are defined here; specific model versions are configuration, not architecture.
- **Deployment infrastructure details.** Infrastructure belongs in the DevOps architecture and will be defined based on the hosting environment chosen.
- **Pricing for AI features.** Commercial strategy belongs in 02-REVENUE-ARCHITECTURE.md.

This document defines WHAT AI capabilities Triangle Black will build, WHY each capability serves a business objective, WHEN each capability will be built (phased by data maturity), and HOW the AI will be grounded in hospitality engineering knowledge. The implementation details will follow.

---

## 13. Summary — The Honest Roadmap

```
V1 (Months 1-6):    Build the platform. NO AI in software.
                     Digitize knowledge. Encode business rules.
                     Design for AI. Generate the data AI needs.

V2 (Months 7-18):   Assisted Intelligence. Four capabilities.
                     Smart Search. Document Extraction.
                     Supplier Suggestion. Report Drafting.
                     All human-in-the-loop. All grounded in
                     hospitality knowledge. All serving a
                     measurable business objective.

V3 (Months 18-36):  Predictive Intelligence. Four capabilities.
                     Maintenance Pattern Detection.
                     Procurement Anomaly Detection.
                     Equipment Lifecycle Intelligence.
                     Energy Consumption Analysis.
                     Requires 12+ months of operational data.
                     The AI starts earning its cost.

V4 (36+ months):    Autonomous Agents. Four capabilities.
                     Quotation Intelligence. Negotiation Support.
                     Compliance Monitoring. Property Benchmarking.
                     Requires multi-year, multi-property data.
                     The AI becomes the hospitality brain.
```

The difference between this document and v1.0 is not the technical architecture. The RAG pipeline, the embedding strategy, the model tiering — these are sound engineering decisions that remain largely the same. The difference is **honesty about timing** and **grounding in hospitality domain knowledge**. v1.0 described seven production AI agents for a platform that had zero users. v2.0 says: build the platform first, earn the data, then — and only then — build the intelligence layer that transforms Triangle Black's hospitality engineering knowledge into the competitive advantage no algorithm can replicate.