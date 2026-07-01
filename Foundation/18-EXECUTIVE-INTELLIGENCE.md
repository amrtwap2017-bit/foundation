# Executive Intelligence System v2.0

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | CEO |
| Status | Draft |
| Classification | Internal -- CEO and Executive Team Only |
| Dependencies | 02-REVENUE-ARCHITECTURE, 04-BUSINESS-CAPABILITY-MAP, 05-OPERATIONAL-WORKFLOWS, 13-DATABASE-ARCHITECTURE |

## Document Purpose

The Executive Intelligence System is not a reporting tool. It is a decision support system. It exists to help the CEO of Triangle Black make better operational decisions, faster. Every metric, every chart, every alert on this dashboard must directly support a decision the CEO makes regularly.

A reporting tool tells you what happened. A decision support system tells you what to do about it. The difference is not cosmetic -- it is architectural. A reporting tool organizes data by source (revenue report, expense report, HR report). A decision support system organizes data by decision (Can I hire? Should I buy inventory? Which client is at risk?). This distinction drives every design choice in this document.

Triangle Black operates in the hospitality engineering sector across Egypt and the Middle East. The CEO manages a business that supplies, installs, and maintains critical hotel infrastructure -- HVAC systems, commercial kitchens, fire safety systems, swimming pools, laundry equipment, and electrical systems. Decisions are not theoretical. A delayed procurement decision means a hotel opening is pushed back. A missed payment from a client means cash flow pressure that affects payroll. A risky client engagement can consume team capacity for months with no revenue to show for it.

This document defines the intelligence system that turns operational data into actionable decisions for the person who bears the consequences of those decisions.

---

## Decision Framework

Before designing any dashboard, we must first understand what decisions the CEO makes. Each decision below has been identified through analysis of Triangle Black's operational rhythm. The data requirements, dashboard layout, and alert thresholds are all derived from these decisions.

---

### Decision 1: Can I Hire?

**Context:** Triangle Black's revenue is project-driven. Hiring a new engineer or project manager is a commitment that extends beyond the current pipeline. A hire made today must be supported by revenue for the next 6-12 months. The CEO needs to know whether current and projected workload justifies adding headcount, and if so, when that person would be needed and what skills they require.

**Data needed:**

- Team workload: current allocation percentage per person, total allocated hours vs available hours per week
- Pipeline revenue forecast: weighted probability revenue for the next 30, 60, and 90 days
- Project commitments: all active and committed projects with their scheduled start dates and required staffing
- Utilization rate trend: team utilization over the past 8 weeks, with projection for the next 4 weeks
- Skills gap analysis: upcoming project requirements compared to current team capabilities
- Cost per hire: estimated recruitment cost and onboarding time for the role being considered

**Dashboard: Team Workload View**

- Each person listed with: name, role, current allocation %, allocated hours this week, available hours this week, projects assigned
- Color coding: green (under 70%), yellow (70-85%), red (over 85%)
- 30-day forward view: projected allocation based on confirmed project start dates
- Hiring trigger: visual alert when team-wide utilization exceeds 80% for two consecutive weeks
- Skill demand chart: upcoming projects grouped by required skills, compared to available skills
- Recommendation engine: "Based on pipeline forecast, you will need 1 additional HVAC engineer by [date]"

**Calculation logic:**

```
Utilization = (Allocated Hours / Available Hours) * 100
Hiring Trigger = Team Utilization > 80% for 2+ consecutive weeks
Pipeline Coverage = Weighted Pipeline Revenue / Payroll Cost (next 3 months)
```

**Alert rules:**

- Weekly utilization exceeds 85%: warning notification
- Team utilization exceeds 90% for 1 week: critical notification
- Pipeline coverage drops below 2.0x payroll: caution on any new hiring

---

### Decision 2: Should I Buy Inventory?

**Context:** Triangle Black procures materials for hotel projects -- HVAC units, kitchen equipment, fire suppression systems, electrical panels, plumbing fixtures, and pool equipment. These materials have lead times ranging from 2 days (local suppliers) to 8 weeks (imported equipment). Buying too early ties up cash. Buying too late delays projects and damages client relationships. The CEO needs to see upcoming material requirements across all projects and make bulk purchasing decisions when multiple projects need the same materials.

**Data needed:**

- Upcoming project material requirements: consolidated BOQ items across all active and upcoming projects, sorted by required date
- Current supplier lead times: average and actual lead time per supplier per material category
- Price trends: historical pricing for key materials over the past 6-12 months
- Storage capacity: current warehouse utilization and available space
- Bulk purchase opportunity detection: same material needed by multiple projects within overlapping timeframes
- Currency risk: impact of EGP/USD fluctuation on imported materials

**Dashboard: Procurement Pipeline View**

- Timeline view: materials needed by week, grouped by project
- Supplier comparison table: for each material category, show supplier options with price, lead time, quality rating
- Bulk purchase recommendations: "3 projects need 50kW chillers within 30 days -- negotiate bulk pricing now"
- Price trend charts: key material categories with 6-month price history
- Warehouse utilization gauge: current stock value, space used, items approaching expiry or obsolescence
- Currency exposure summary: total committed purchases in USD vs EGP, hedging recommendation

**Calculation logic:**

```
Bulk Opportunity = Same Material Category + Delivery Window Overlap (30 days) + 2+ Projects
Price Trend Alert = Current Price > Rolling Average (90 days) * 1.10
Lead Time Risk = Required Date - (Today + Average Lead Time) < 14 days
```

**Alert rules:**

- Material required in less than 2x supplier lead time: urgent procurement alert
- Price increase > 10% in 30 days: pricing alert with supplier alternatives
- Warehouse utilization > 80%: storage capacity warning
- Currency movement > 3% in 7 days: foreign exchange exposure alert

---

### Decision 3: Which Hotel/Client is Risky?

**Context:** Triangle Black works with hotel owners, general managers, and hotel management companies across Egypt. Some clients pay on time, some do not. Some have recurring work, some are one-time engagements. A single bad client can consume enormous resources -- delayed payments strain cash flow, scope disputes consume management attention, and complaint escalation damages reputation. The CEO needs an early warning system that identifies at-risk clients before the situation becomes critical.

**Data needed:**

- Payment history: average days to pay, overdue invoices, partial payments, disputes
- Project profitability: actual margin vs budgeted margin per project for this client
- Complaint frequency: number and severity of complaints, response time, resolution time
- Contract renewal timing: upcoming contract expirations, renewal probability
- Engagement trend: is the client increasing or decreasing their engagement with Triangle Black over time
- Credit exposure: total outstanding receivables from this client as a percentage of total receivables

**Dashboard: Client Health View**

- Client list table: client name, total revenue (lifetime and trailing 12 months), active projects, overall satisfaction score, risk score (0-100), renewal date, outstanding balance
- Risk score calculation: composite score based on payment behavior (30%), profitability (20%), complaint frequency (20%), engagement trend (15%), contract status (15%)
- At-risk client alerts: highlighted rows for any client with risk score above 60
- Revenue by client bar chart: trailing 12-month revenue per client, sorted by value
- Engagement trend line chart: monthly revenue per top-10 clients over the past 12 months
- Payment aging summary: clients grouped by aging bucket (current, 30, 60, 90, 120+ days)

**Risk score methodology:**

```
Risk Score = (Payment Score * 0.30) + (Profitability Score * 0.20)
           + (Complaint Score * 0.20) + (Engagement Score * 0.15)
           + (Contract Score * 0.15)

Payment Score:      Average days to pay > 60 days = 100, 30-60 = 50, < 30 = 0
Profitability Score: Average margin < 10% = 100, 10-20% = 50, > 20% = 0
Complaint Score:     > 3 complaints/quarter = 100, 1-3 = 50, 0 = 0
Engagement Score:    Revenue declining > 20% YoY = 100, stable = 25, growing = 0
Contract Score:      No renewal in sight = 100, renewal pending = 50, renewed = 0
```

**Alert rules:**

- Client risk score exceeds 60: at-risk notification with recommended actions
- Client payment exceeds 90 days overdue: escalate to CFO
- Client complaint not resolved within 7 days: operations escalation
- Client engagement drops > 30% quarter over quarter: account review trigger

---

### Decision 4: What is Our Cash Flow?

**Context:** Cash flow is the oxygen of Triangle Black's operations. The business funds materials before clients pay. Hotel projects often have milestone-based billing, meaning revenue recognition does not align with cash receipt. A project can be profitable on paper while simultaneously straining cash flow if the client is slow to pay. The CEO needs a forward-looking cash position that accounts for committed outflows (payroll, supplier payments, rent) and expected inflows (client payments, milestone billings).

**Data needed:**

- Accounts receivable: all outstanding invoices, aged by days, with expected payment dates
- Accounts payable: all outstanding obligations to suppliers, with due dates
- Payroll schedule: upcoming payroll dates and amounts
- Recurring expenses: rent, utilities, insurance, software subscriptions
- Revenue forecast: expected client payments based on contract terms and historical payment behavior
- Project billing milestones: upcoming milestone billings and their expected payment dates
- Credit facility status: available credit, drawn amount, interest costs

**Dashboard: Cash Flow View**

- Cash position summary: current bank balance, available credit, total liquidity
- 30/60/90 day cash projection: line chart showing projected cash inflows and outflows
- Overdue invoices table: client, invoice number, amount, days overdue, expected resolution date
- Upcoming expenses table: supplier, amount, due date, payment status
- Milestone billing calendar: upcoming billable milestones with expected amounts
- Cash flow waterfall: starting balance, plus inflows, minus outflows, ending balance per month

**Calculation logic:**

```
Projected Cash (Day N) = Current Balance
  + SUM(Amount * Payment_Probability for invoices due within N days)
  - SUM(Payroll + Recurring + Supplier_Payments due within N days)

Cash Runway = Current Liquidity / Average Monthly Burn Rate
```

**Alert rules:**

- Cash runway drops below 45 days: critical alert to CEO and CFO
- Overdue receivables exceed 20% of total receivables: collections escalation
- Single client receivable exceeds 15% of total receivables: concentration risk alert
- Upcoming payroll not covered by projected cash: emergency alert

---

### Decision 5: Is This Project Profitable?

**Context:** Not all revenue is good revenue. A project that was quoted at a healthy margin can become unprofitable through scope changes, material price increases, rework, or inefficient labor allocation. The CEO needs to see, at a glance, which projects are on track, which are at risk, and which are already losing money. This is not accounting -- this is operational decision-making. The question is not "what is the margin?" but "should we continue investing resources in this project?"

**Data needed:**

- Project budget vs actual: original quoted value, approved variation orders, actual costs incurred to date, projected cost to complete
- Material costs: budgeted material cost vs actual material cost, including waste and rework
- Labor costs: budgeted labor hours vs actual labor hours, cost per hour, overtime
- Variation orders: all approved and pending variation orders with their financial impact
- Scope change log: all changes to the original scope with their cost and schedule impact
- Client payment status: billed amount, received amount, outstanding amount for this project

**Dashboard: Project Profitability View**

- Active projects table: project name, client, original value, variation orders, total value, cost to date, projected total cost, projected margin %, status, at-risk flag
- Margin visualization: bar chart comparing budgeted margin vs projected actual margin per project
- Cost overrun alerts: projects where actual cost exceeds budget by more than 10%
- At-risk project identification: projects with projected margin below 15% or with significant unresolved variation orders
- Cost breakdown: per-project pie chart showing labor, materials, subcontractors, overhead
- Trend: margin trajectory over project lifetime -- is the margin improving or deteriorating?

**Calculation logic:**

```
Projected Margin % = ((Total Value + Approved VOs) - Projected Total Cost)
                   / (Total Value + Approved VOs) * 100

Cost Variance % = (Actual Cost to Date - Budgeted Cost to Date)
                / Budgeted Cost to Date * 100

At-Risk Threshold = Projected Margin < 15% OR Cost Variance > 15%
```

**Alert rules:**

- Project margin drops below 15%: at-risk project alert
- Project cost overrun exceeds 10%: cost escalation alert
- Unapproved variation order exceeds 5% of project value: scope control alert
- Project labor utilization exceeds 120% of budgeted hours: efficiency alert

---

### Decision 6: How is Our Pipeline Performing?

**Context:** Triangle Black's revenue is driven by its sales pipeline. Leads come from hotel industry events, referrals from existing clients, direct outreach to hotel owners, and responses to RFPs. The CEO needs to understand not just how much pipeline exists, but whether the pipeline is healthy -- are deals progressing through stages? Is the win rate improving? Are we competing effectively? Is the average deal size growing?

**Data needed:**

- Leads by source: event, referral, direct, RFP, website, with count and conversion rate per source
- Conversion rates by stage: lead to opportunity, opportunity to proposal, proposal to contract
- Average deal size: by service type (supply, contracting, turnkey, consultancy), by client segment
- Sales cycle length: average days from lead to contract, by service type and by client segment
- Win/loss analysis: won deals, lost deals, reason for loss, competitor involved
- Pipeline value by stage: total weighted value of all opportunities in each stage

**Dashboard: Pipeline Analytics View**

- Sales funnel visualization: lead count, opportunity count, proposal count, contract count with conversion percentages between each stage
- Pipeline by stage horizontal bar: value of opportunities in each stage
- Revenue by service type pie chart: supply, contracting, turnkey, consultancy
- Win/loss analysis: bar chart of loss reasons (price, competitor, timing, scope mismatch, no decision)
- Average sales cycle trend: line chart showing average days to close over the past 12 months
- Top opportunities table: client, project description, value, stage, probability, expected close date, days in current stage

**Calculation logic:**

```
Weighted Pipeline Value = SUM(Opportunity Value * Win Probability)
Conversion Rate (Stage A to B) = Count in Stage B / Count in Stage A * 100
Average Sales Cycle = AVG(Contract Date - Lead Creation Date)
Win Rate = Won Deals / (Won Deals + Lost Deals) * 100
```

**Alert rules:**

- Pipeline coverage drops below 3x monthly revenue target: pipeline generation alert
- Opportunity stalled in one stage > 30 days: deal review trigger
- Win rate drops below 30% (trailing 90 days): sales effectiveness alert
- Average sales cycle increases > 20% quarter over quarter: process review alert

---

### Decision 7: Which Supplier is Performing?

**Context:** Triangle Black depends on a network of suppliers for materials, equipment, and subcontracted services. A supplier who delivers late, provides poor quality, or becomes unresponsive can derail a project timeline and damage the client relationship. The CEO needs an objective, data-driven view of supplier performance to make renewal, negotiation, and replacement decisions.

**Data needed:**

- Delivery on-time rate: percentage of purchase orders delivered on or before the committed date
- Quality acceptance rate: percentage of delivered items accepted without rework or return
- Pricing competitiveness: current pricing compared to market average and alternative suppliers
- Responsiveness: average time to respond to RFQs, average time to resolve quality issues
- Volume and relationship: total purchase value, number of orders, relationship duration

**Dashboard: Supplier Performance View**

- Supplier scorecard table: supplier name, category, on-time delivery %, quality acceptance %, avg response time (days), total orders, total value, composite score
- Composite score calculation: on-time delivery (30%), quality (30%), responsiveness (20%), pricing (20%)
- Comparison chart: radar chart comparing top 5 suppliers across all dimensions
- Performance trend: line chart showing each key supplier's composite score over the past 6 months
- Recommendation: "Consider replacing [supplier] -- on-time rate has dropped below 70% for 3 consecutive months"
- Category view: for each material category, ranking of suppliers by composite score

**Calculation logic:**

```
Composite Score = (On-Time Rate * 0.30) + (Quality Rate * 0.30)
                + (Responsiveness Score * 0.20) + (Pricing Score * 0.20)

On-Time Rate = Orders Delivered On Time / Total Orders * 100
Quality Rate = Items Accepted First Time / Total Items Delivered * 100
Responsiveness Score = 100 - (Avg Response Days / Max Acceptable Days * 100)
Pricing Score = 100 - ((Our Price - Market Average) / Market Average * 100)
```

**Alert rules:**

- Supplier on-time rate drops below 70%: supplier performance warning
- Supplier quality rate drops below 80%: quality escalation alert
- Supplier unresponsive for > 5 business days: communication alert
- Single supplier provides > 40% of materials in a category: concentration risk alert

---

### Decision 8: Should I Take This Project?

**Context:** New opportunities arrive regularly. Some are straightforward -- a returning client with a clearly scoped project. Others are complex -- a new client with an ambiguous scope, tight timeline, and aggressive pricing expectations. The CEO needs a rapid assessment framework that answers: do we have the capacity? Do we have the skills? Is the margin worth the risk? What is the client's track record?

**Data needed:**

- Current team capacity: available hours by role, by skill, over the project timeline
- Required skills: specific technical skills needed for the project (HVAC, kitchen, fire safety, etc.)
- Project complexity assessment: number of disciplines involved, site conditions, client sophistication
- Client history: past projects, payment behavior, satisfaction scores, relationship quality
- Margin simulation: projected costs based on similar past projects, with best-case and worst-case scenarios
- Risk factors: political risk (location), currency risk (imported materials), timeline risk

**Dashboard: Project Assessment View**

- Capacity check: for the proposed project timeline, show team availability by role, highlighting any capacity gaps
- Skills gap analysis: required skills vs available skills, with recommendations (hire, subcontract, train)
- Margin simulator: input fields for project value and estimated costs, showing projected margin with sensitivity analysis
- Client risk overlay: if the client has history, show their risk score and payment behavior
- Similar project reference: find the 3 most similar past projects and show their actual margins and timeline performance
- Go/No-Go recommendation: composite score based on capacity, skills, margin, client risk, and strategic fit

**Calculation logic:**

```
Go/No-Go Score = (Capacity Score * 0.25) + (Skills Score * 0.20)
              + (Margin Score * 0.25) + (Client Score * 0.15)
              + (Strategic Fit Score * 0.15)

Capacity Score:   100 if fully available, 50 if partially available, 0 if gap
Skills Score:     100 if all skills in-house, 50 if subcontracting needed, 0 if missing
Margin Score:     100 if > 25%, 75 if 20-25%, 50 if 15-20%, 25 if 10-15%, 0 if < 10%
Client Score:     Based on client risk score (inverted -- low risk = high score)
Strategic Score:  Based on market segment, geographic expansion, service type diversification
```

**Alert rules:**

- Go/No-Go score below 50: recommendation to decline or renegotiate
- Capacity gap identified: staffing plan required before acceptance
- Client risk score above 60: require advance payment terms
- Margin below 15%: require CEO explicit approval to proceed

---

## V1 Dashboard Design

### Dashboard 1: Executive Overview (Default)

This is the first screen the CEO sees when opening the intelligence system. It provides a rapid health check of the entire business. The goal is to answer "Is the business healthy?" within 30 seconds of looking at this screen.

**Layout -- Top Row (Key Metrics):**

- Revenue this month vs last month vs target: bar chart with three bars per month, color-coded (green if above target, yellow if within 10%, red if below 10%)
- Active projects count and total value: number + currency value, with trend arrow vs last month
- Pipeline value and weighted forecast: total pipeline value in parentheses, weighted forecast as the primary number
- Team utilization: single percentage with trend, color-coded by threshold
- Client count: active clients, at-risk clients (highlighted in red), new clients this month
- Overdue invoices: count and total value, with aging breakdown
- Upcoming milestones: next 7 days, showing project name, milestone description, billing amount

**Layout -- Middle Row (Trends):**

- Revenue trend: line chart showing monthly revenue for the past 12 months, with a target line overlay
- Cash position: current balance with 30-day projection as a sparkline

**Layout -- Bottom Row (Alerts):**

- Critical alerts: maximum 5, most urgent first, with one-click navigation to detail

---

### Dashboard 2: Pipeline and Sales

This dashboard supports the "How is our pipeline performing?" decision. It provides full visibility into the sales funnel and deal progression.

**Layout -- Top Section (Funnel):**

- Sales funnel: vertical funnel visualization showing Lead, Opportunity, Proposal, Contract stages with count and conversion rate between each stage
- Pipeline by stage: horizontal bar chart showing total value in each stage

**Layout -- Middle Section (Analysis):**

- Revenue by service type: pie chart breaking down closed revenue into Supply, Contracting, Turnkey, and Consultancy
- Win/loss analysis: grouped bar chart showing win count vs loss count, segmented by loss reason (price, competitor, timing, scope, no decision)
- Average sales cycle: line chart showing the trend of average days from lead to close over the past 12 months

**Layout -- Bottom Section (Deals):**

- Top opportunities: table with columns for client name, project description, value, stage, win probability, expected close date, days in current stage, assigned salesperson
- Stale deals: filtered view showing opportunities that have not moved stages in over 30 days

---

### Dashboard 3: Project Portfolio

This dashboard supports the "Is this project profitable?" decision. It provides a portfolio-level view of all active projects with profitability and risk indicators.

**Layout -- Top Section (Summary):**

- Active projects: total count and total value
- At-risk projects: count, highlighted, with reasons
- Average project margin: weighted average margin across all active projects, with trend

**Layout -- Middle Section (Projects):**

- Active projects table: project name, client, status, percent complete, original value, variation orders, total value, cost to date, projected margin, at-risk flag
- Project timeline: Gantt-like milestone tracker showing key milestones for the next 30 days across all projects
- At-risk projects: highlighted section showing only projects flagged as at-risk, with the specific risk reason

**Layout -- Bottom Section (Analysis):**

- Project profitability bar chart: budgeted margin vs actual/projected margin per project, side by side
- Team workload per person: table showing allocated hours, available hours, and utilization percentage for each team member

---

### Dashboard 4: Client Health

This dashboard supports the "Which hotel/client is risky?" decision. It provides a comprehensive view of client relationships, risk indicators, and engagement trends.

**Layout -- Top Section (Summary):**

- Total active clients with revenue distribution
- At-risk client count with alert indicator
- Top 5 clients by revenue (trailing 12 months)

**Layout -- Middle Section (Client List):**

- Client list table: client name, total lifetime revenue, trailing 12-month revenue, active projects, satisfaction score (if available), risk score, renewal date, outstanding balance
- Risk score color coding: green (0-30), yellow (31-60), red (61-100)

**Layout -- Bottom Section (Analysis):**

- Revenue by client bar chart: trailing 12-month revenue per client, sorted descending
- Client risk alerts: dedicated section listing all clients above the risk threshold with specific risk factors
- Engagement trend line chart: monthly revenue per top-10 clients over the past 12 months, showing growth or decline patterns

---

### Dashboard 5: Financial Overview

This dashboard supports the "What is our cash flow?" decision. It provides a forward-looking view of the company's financial position.

**Layout -- Top Section (Position):**

- Current cash balance with trend arrow vs last month
- Available credit facility
- Total liquidity (cash + available credit)
- Cash runway in days

**Layout -- Middle Section (Receivables and Payables):**

- Accounts receivable table: client name, invoice number, amount, issue date, due date, days overdue, expected payment date
- Accounts payable table: supplier name, invoice number, amount, due date, payment status
- Aging summary: receivables grouped by aging bucket (current, 30, 60, 90, 120+ days)

**Layout -- Bottom Section (Projections):**

- Cash flow projection: line chart showing 30, 60, and 90-day projected cash position with inflow and outflow breakdowns
- Project billing milestones: calendar view of upcoming billable milestones with expected amounts and dates
- Expense forecast: upcoming major expenses in the next 30 days

---

## Data Sources

Every dashboard element traces to a specific data source. This table provides the mapping from visual element to underlying data, ensuring that the intelligence system can be built, maintained, and audited.

### Dashboard 1: Executive Overview

| Element | Data Source | Database Table(s) | Calculation |
|---------|------------|-------------------|-------------|
| Revenue this month vs last month vs target | Invoicing module | invoices, invoice_line_items, revenue_targets | SUM(line_item.amount) WHERE invoice.status = 'paid' AND invoice_date IN month |
| Active projects count and value | Project module | projects | COUNT WHERE status IN ('active', 'in_progress'); SUM(contract_value) |
| Pipeline value and weighted forecast | Sales module | opportunities, opportunity_stages | SUM(value) for all; SUM(value * probability) for weighted |
| Team utilization | HR/Project module | project_assignments, team_members | Allocated hours / Available hours * 100 |
| Client count (active, at-risk) | CRM module | accounts, account_health_scores | COUNT WHERE is_active; COUNT WHERE risk_score > 60 |
| Overdue invoices | Invoicing module | invoices | COUNT + SUM WHERE due_date < TODAY AND status != 'paid' |
| Upcoming milestones | Project module | project_milestones, projects | WHERE milestone.due_date BETWEEN TODAY AND TODAY+7 |

### Dashboard 2: Pipeline and Sales

| Element | Data Source | Database Table(s) | Calculation |
|---------|------------|-------------------|-------------|
| Sales funnel | Sales module | leads, opportunities, proposals, contracts | COUNT per stage |
| Pipeline by stage | Sales module | opportunities | SUM(value) GROUP BY stage |
| Revenue by service type | Invoicing module | invoices, projects, service_types | SUM(amount) GROUP BY service_type |
| Win/loss analysis | Sales module | opportunities, opportunity_outcomes | COUNT wins/losses GROUP BY loss_reason |
| Sales cycle length | Sales module | leads, contracts | AVG(contract_date - lead_created_date) |
| Top opportunities | Sales module | opportunities, accounts | TOP 10 BY value, sorted by expected_close_date |

### Dashboard 3: Project Portfolio

| Element | Data Source | Database Table(s) | Calculation |
|---------|------------|-------------------|-------------|
| Active projects table | Project module | projects, project_costs, variation_orders | JOIN projects with costs and VOs |
| Project timeline | Project module | project_milestones | WHERE due_date BETWEEN TODAY AND TODAY+30 |
| Project profitability | Project module | projects, project_budgets, project_actuals | (budget + VOs - actuals) / (budget + VOs) * 100 |
| Team workload | HR/Project module | project_assignments, team_members, work_logs | Allocated hours from assignments |

### Dashboard 4: Client Health

| Element | Data Source | Database Table(s) | Calculation |
|---------|------------|-------------------|-------------|
| Client list with risk score | CRM module | accounts, invoices, projects, complaints | Composite calculation per risk methodology |
| Revenue by client | Invoicing module | invoices, accounts | SUM(amount) GROUP BY account_id |
| Engagement trend | Invoicing module | invoices, accounts | SUM(amount) GROUP BY account_id, month |
| Client risk alerts | CRM module | accounts, account_health_scores | WHERE risk_score > 60 |

### Dashboard 5: Financial Overview

| Element | Data Source | Database Table(s) | Calculation |
|---------|------------|-------------------|-------------|
| Revenue trend | Invoicing module | invoices | SUM(amount) GROUP BY month |
| Accounts receivable | Invoicing module | invoices, accounts | WHERE status != 'paid', aged by due_date |
| Accounts payable | Procurement module | purchase_orders, supplier_invoices | WHERE payment_status != 'paid', due date |
| Cash flow projection | Finance module | invoices, expenses, payroll_schedule | Projected inflows - projected outflows by date |
| Billing milestones | Project module | project_milestones | WHERE type = 'billing' AND due_date IN future |

---

## Alert System (V2)

### Alert Categories

Alerts are organized into three categories based on urgency and response requirements. Every alert must specify: what happened, why it matters, and what action is recommended.

**Category 1: Immediate Action Required (Critical)**

These alerts require the CEO to make a decision or take action within 24 hours. They represent situations that will materially worsen if ignored.

- Cash runway below 45 days
- Client payment overdue by 90+ days with no response
- Project margin dropped below 10%
- Supplier delivered defective materials for an active project
- Team utilization exceeds 95% (burnout risk)

**Category 2: Attention Required This Week (Warning)**

These alerts require attention within the current week. They represent emerging risks or opportunities that benefit from timely action.

- Pipeline coverage drops below 2.5x monthly target
- Client risk score crosses 50 threshold
- Supplier on-time delivery drops below 75%
- Project cost variance exceeds 10%
- Stale deal in pipeline for 45+ days

**Category 3: Informational (Monitor)**

These alerts provide visibility into trends that may require future action. No immediate response is required, but patterns should be monitored.

- Monthly revenue tracking above or below target by 10%
- Client engagement trend declining for 2 consecutive months
- New competitor activity detected in market segment
- Seasonal demand pattern deviation
- Engineering velocity change (positive or negative)

### Delivery Mechanisms

**Daily Digest Email (07:00 Cairo Time):**

Sent every business day to the CEO's email. Contains:

- Yesterday's completed milestones and billings
- Today's upcoming deadlines and commitments
- Any critical or warning-level alerts that fired in the past 24 hours
- Cash position summary
- Team utilization snapshot

Format: structured text, maximum 300 words, designed to be read in under 2 minutes.

**Threshold-Based Alerts (Real-Time):**

Pushed to the CEO's mobile device and Slack channel when a threshold is crossed:

- Client risk score crosses a threshold
- Project budget exceeds a variance threshold
- Payment becomes overdue beyond a threshold
- Cash position drops below a threshold

Format: single sentence description with a link to the relevant dashboard view.

**Weekly Executive Summary (Sunday 18:00 Cairo Time):**

Sent every Sunday evening. Contains:

- Week-over-week revenue comparison
- Pipeline health summary (total, weighted, conversion rates)
- Project portfolio health (margins, at-risk count)
- Client health summary (new risks, improved clients)
- Cash flow 30-day outlook
- Key decisions made this week
- Decisions pending for next week

Format: structured report, maximum 500 words, designed to prepare the CEO for Monday decision-making.

---

## Implementation Phases

### Phase 1: Data Foundation (Weeks 1-4)

- Implement data extraction queries for all dashboard elements
- Build the data warehouse views that aggregate operational data
- Establish the calculation logic for derived metrics (risk scores, utilization, margins)
- Create the alert threshold configuration system
- Validate data accuracy against manual records

### Phase 2: Core Dashboards (Weeks 5-8)

- Build Dashboard 1: Executive Overview (highest priority -- CEO's daily screen)
- Build Dashboard 4: Client Health (second priority -- risk identification)
- Build Dashboard 5: Financial Overview (third priority -- cash flow visibility)
- Implement the daily digest email generation
- User testing with CEO: iterate on layout, metrics, and thresholds

### Phase 3: Advanced Dashboards (Weeks 9-12)

- Build Dashboard 2: Pipeline and Sales
- Build Dashboard 3: Project Portfolio
- Implement real-time threshold alerts with mobile push
- Build the weekly executive summary report
- Implement the Go/No-Go project assessment tool

### Phase 4: Alert System (Weeks 13-14)

- Implement all threshold-based alert rules
- Configure delivery channels (email, Slack, mobile push)
- Tune alert thresholds based on 4 weeks of data
- Implement alert fatigue prevention (deduplication, suppression windows)
- Alert audit log for compliance and review

---

## Access Control

The Executive Intelligence System contains sensitive business data. Access is restricted as follows:

| Role | Access Level | Description |
|------|-------------|-------------|
| CEO | Full access | All dashboards, all client data, all financial data, alert configuration |
| CFO | Financial dashboards | Dashboard 5 (full), Dashboard 4 (financial columns only) |
| COO | Operations dashboards | Dashboard 3 (full), Dashboard 4 (operational columns) |
| Sales Director | Pipeline dashboard | Dashboard 2 (full), Dashboard 4 (own team's clients only) |
| Engineering Manager | Project dashboard | Dashboard 3 (full), team workload section |

All access is logged. All data exports are logged. The system must comply with Triangle Black's data classification policy and Egyptian PDPL requirements.

---

## Future Intelligence (V3)

V3 of the Executive Intelligence System introduces AI-powered capabilities that move beyond structured reporting toward predictive and prescriptive intelligence. These capabilities are not speculative -- they are the natural evolution of the data foundation established in V1 and V2.

### AI-Powered Forecasting

- Revenue forecast: machine learning model trained on historical revenue data, pipeline conversion rates, seasonal patterns, and market indicators. Replaces the current weighted pipeline forecast with a probabilistic forecast that accounts for deal-specific risk factors.
- Cash flow forecast: incorporates client payment behavior models, seasonal expense patterns, and project milestone timing to produce a more accurate 90-day cash projection.
- Demand forecast: predicts material requirements based on pipeline probability, seasonality, and historical project patterns.

### Predictive Client Churn

- Model trained on client engagement patterns, payment behavior, complaint history, and market conditions to predict which clients are at risk of reducing or ending their relationship with Triangle Black.
- Early warning: alerts generated 60-90 days before predicted churn, giving the CEO time to intervene.
- Intervention recommendations: the system suggests specific actions (executive meeting, pricing review, service improvement) based on the predicted churn reason.

### Automated Risk Scoring

- Real-time risk scoring for clients, projects, and suppliers using machine learning models that detect patterns not visible to rule-based scoring.
- Anomaly detection: identifies unusual patterns in payment behavior, project costs, or supplier performance that may indicate emerging risk.
- Natural language explanation: the system explains why a risk score changed, in plain language ("Client X's risk score increased because their average payment time increased from 35 to 52 days over the past two months").

### Natural Language Queries

- The CEO can ask questions in plain language and receive answers with supporting data:
  - "Show me all projects at risk of delay"
  - "Which clients have not paid in the last 60 days?"
  - "What is our pipeline coverage for Q3?"
  - "Compare supplier performance for HVAC equipment"
  - "How does this month's revenue compare to the same month last year?"
- Powered by a text-to-SQL layer with guardrails that prevent unauthorized data access.
- All queries are logged and auditable.

---

## Success Metrics

The Executive Intelligence System is successful when:

1. The CEO opens the dashboard daily and spends less than 10 minutes getting a complete business health assessment
2. The CEO makes decisions faster -- measured by reduction in time from data request to decision
3. No critical business situation (cash crisis, client loss, project failure) occurs without a prior alert having been generated
4. The weekly executive summary eliminates the need for a separate internal status meeting
5. The Go/No-Go assessment is used for every new project opportunity above a minimum value threshold
6. Alert fatigue is avoided: the CEO acts on > 80% of critical alerts and > 50% of warning alerts