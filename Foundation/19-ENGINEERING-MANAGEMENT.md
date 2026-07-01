# Engineering Management v2.0

## Document Information

| Field | Value |
|-------|-------|
| Version | 2.0 |
| Owner | CTO / Engineering Leadership |
| Status | Draft |
| Classification | Internal Engineering Confidential |
| Dependencies | 10-DOMAIN-DRIVEN-DESIGN, 11-ENTERPRISE-ARCHITECTURE, 12-BACKEND-ARCHITECTURE, 13-DATABASE-ARCHITECTURE, 14-API-ARCHITECTURE, 15-FRONTEND-ARCHITECTURE, 17-STARTUP-DEVOPS |
| Predecessor | Phase 11 -- Engineering Management v1.0 |

## Triangle Black Engineering Context

This document defines the engineering management practices for the Triangle Black Digital Ecosystem -- the operational platform that powers Triangle Black's work as an Operational Engineering Partner for the hospitality industry across Egypt and the Middle East.

Triangle Black's engineers do not build abstract software. They build systems that serve hotel operators in Sharm El Sheikh, procurement managers sourcing HVAC systems for a new resort in Hurghada, field engineers installing fire suppression systems in Cairo, and hotel owners making million-Egyptian-pound decisions about their next renovation. Every line of code in this platform has a name attached to it. Khalid, the hotel GM, reads reports that this code generates. Hassan, the field engineer, uses the mobile application that this code powers. Ibrahim, the hotel owner, trusts the financial data that this code protects.

The engineering practices defined in this document exist to ensure that every engineer on this team ships code that is worthy of that trust. These are not generic software engineering practices applied to a generic product. Every section below is written with the specific demands of hospitality engineering operations in mind: multi-tenant hotel management, complex procurement workflows, project lifecycle tracking across months-long installations, and the regulatory requirements of operating in the Egyptian and Middle Eastern hospitality market.

"Engineering excellence is not a quality gate at the end of the process. It is the culture, the discipline, and the shared contract that every engineer on this team signs the moment they write their first line of code for Triangle Black. The workflows defined here are not bureaucracy -- they are the scaffolding that lets a team build as one."

---

## Table of Contents

01. Engineering Philosophy and Culture
02. Git Strategy
03. Branching Model
04. Pull Request Standards
05. Code Review Framework
06. Architecture Review Process
07. Definition of Done
08. Release Strategy
09. Sprint Workflow
10. Documentation Standards
11. Testing Standards
12. Security Engineering Checklist
13. Engineering Onboarding
14. Technical Debt Management
15. Engineering Metrics and Health

---

## 01. Engineering Philosophy and Culture

### 01.1 The Engineering Contract

WHAT EVERY ENGINEER ON THIS TEAM COMMITS TO:

I write code that serves hotel operators, field engineers, procurement managers, and hotel owners. My work is not abstract. It has a name attached to it. Khalid reads reports my code generates. Hassan uses the mobile app my code powers. Ibrahim trusts the data my code protects.

When I commit code, I commit to:

- It works correctly (I tested it)
- It is safe (I reviewed it for security)
- It is understood (I documented it)
- It can be changed (I wrote it to be maintainable)
- It will not break what exists (I tested regression)
- It belongs here (I aligned it with the architecture)

Engineering quality is not a performance metric. It is the minimum standard of professionalism.

### 01.2 Core Engineering Principles

**PRINCIPLE 1: ARCHITECTURE BEFORE CODE**

Every non-trivial feature requires an architecture decision before the first line of code is written. A 30-minute architecture conversation prevents a 3-day refactor. Reference: the v2 documentation hierarchy (00-MASTER-CONTEXT through 20-REPOSITORY-STRUCTURE) defines the architecture. Engineering's job is to implement -- not reinvent. Before building a new procurement workflow, read 05-OPERATIONAL-WORKFLOWS. Before designing a new database table, read 13-DATABASE-ARCHITECTURE. Before creating a new API endpoint, read 14-API-ARCHITECTURE.

**PRINCIPLE 2: THE CODEBASE IS A SHARED ASSET**

No engineer owns code. The team owns the codebase. "This is my service and I know how it works" is a risk -- not a point of pride. Code must be readable by any senior engineer on the team without the author present to explain it. In the hospitality engineering domain, this means that a backend engineer must be able to understand the quotation approval workflow, and a frontend engineer must understand the project milestone structure, without needing the original author to explain the business logic.

**PRINCIPLE 3: BORING TECHNOLOGY OVER CLEVER SOLUTIONS**

Clever code is hard to debug at 3am during an incident. Simple, predictable, well-understood patterns are preferred. Use the framework as it was designed to be used. Innovate in the product -- not in the toolchain. When a hotel's HVAC system fails and the work order needs to be dispatched immediately, the last thing anyone needs is a clever but fragile piece of infrastructure code.

**PRINCIPLE 4: WORKING SOFTWARE OVER PERFECT SOFTWARE**

Shipped and usable beats perfect and delayed. The first version of a feature does not need to handle every edge case. It needs to handle the common case correctly. Edge cases are the second iteration. This is particularly important in the hospitality context where a field engineer needs a working mobile interface today, not a perfect one next month.

**PRINCIPLE 5: EXPLICIT OVER IMPLICIT**

Code should say what it does. Variable names should reveal intent. Function names should describe outcomes. Comments explain WHY -- not what (the code shows what). A function named `calculateThreeWayMatchVariance` is better than one named `check`. A variable named `hotelCurrency` is better than one named `curr`.

**PRINCIPLE 6: FAIL LOUDLY IN DEVELOPMENT, FAIL GRACEFULLY IN PRODUCTION**

In development: throw errors, assert assumptions, crash early. In production: log errors, return safe responses, stay available. The difference between environments is the error handling strategy. A quotation calculation error in development should crash and force a fix. The same error in production should log the incident, return a safe default, and alert the engineering team -- because Hassan is on a hotel site trying to finalize a client proposal.

**PRINCIPLE 7: SECURITY IS EVERYONE'S JOB**

Security is not the security team's job. Security is every engineer's job on every line of code. If you write an API endpoint without authentication, that is a bug -- not a missing feature. Triangle Black handles sensitive client data: hotel financial information, procurement pricing, project costs. A data breach does not just affect Triangle Black -- it affects the hotels that trust Triangle Black with their operational data.

**PRINCIPLE 8: DATA IS SACRED**

Hotel operational data represents real business decisions. Quotation histories, procurement records, supplier pricing, project budgets -- this data is trusted by hotel owners to be accurate and private. Data corruption or leakage is not a bug severity 2. It is a business-critical incident. When Ibrahim reviews his hotel's project cost report, every number must be correct. When Khalid checks his hotel's procurement history, every record must be complete.

### 01.3 Engineering Team Structure

TEAM STRUCTURE (at scale):

STREAM 1: PLATFORM CORE (Backend) -- Engineering domain, procurement domain, project domain, intelligence domain

STREAM 2: PRODUCT EXPERIENCE (Frontend) -- Operations platform (desktop + web), client portal, design system

STREAM 3: PLATFORM INFRASTRUCTURE -- API and integration, AI engineering, data engineering

STREAM 4: PLATFORM RELIABILITY -- DevOps and SRE, security engineering, QA engineering

STREAM 5: SHARED ENGINEERING -- Tech leads, principal engineers, engineering manager, CTO, staff engineers

DECISION-MAKING MODEL:

- Technical decisions: Tech Lead per stream
- Cross-stream decisions: Principal Engineers + CTO
- Architecture changes: Architecture Review Board (Section 06)
- Business direction: Product Director + CTO

---

## 02. Git Strategy

### 02.1 Repository Architecture

REPOSITORY MODEL: Monorepo (single repository)

RATIONALE:

- Atomic commits across frontend + backend + shared types
- Single source of truth for TypeScript types shared between layers
- Simplified dependency management (one package.json root)
- CI/CD runs against the full system -- catches cross-service breaks
- Code review sees the full change -- frontend + backend together
- One place to find everything -- no "which repo?" confusion

CONSIDERED ALTERNATIVE: Polyrepo (separate repos per service)

REJECTED BECAUSE:

- Cross-service changes require coordinated PRs across repos
- Type sharing becomes a published package -- adds release overhead
- Integration testing across repos is significantly more complex
- For the team size and project scope, monorepo coordination overhead is lower than polyrepo overhead

MONOREPO STRUCTURE:

```
triangleblack/                  -- Root repository
  /apps/
    /api/                      NestJS backend application
    /web/                      Next.js operations platform
    /portal/                   Next.js client portal
    /worker/                   Background job processing
  /packages/
    /types/                    Shared TypeScript types (API contracts)
    /ui/                       Shared component library (TBDS)
    /config/                   Shared configuration (eslint, tsconfig)
    /utils/                    Shared utility functions
    /ai-prompts/               AI prompt templates (versioned)
  /infrastructure/             Docker, Nginx, CI/CD
  /docs/                       v2 documentation hierarchy
  /.github/                    GitHub Actions workflows
  /prisma/                     Database schema and migrations
  package.json                 Root package.json (workspace config)
  turbo.json                   Turborepo build orchestration
  pnpm-workspace.yaml          pnpm workspace configuration
```

PACKAGE MANAGER: pnpm

Reason: Disk-efficient (symlinked node_modules), strict dependency isolation, native workspace support, faster than npm. Version: pinned in .nvmrc + engines field in package.json.

BUILD SYSTEM: Turborepo

Reason: Incremental builds -- only rebuild what changed. Build cache -- reuse builds across CI runs. Parallel builds -- all packages built simultaneously. Dependency graph awareness -- builds in correct order.

### 02.2 Repository Configuration

GITCONFIG STANDARDS (team-wide):

- Commit signing: GPG-signed commits required for main branch
- Line endings: LF enforced via .gitattributes (cross-OS)
- Default branch: main
- Pull behavior: pull.rebase = true (rebase on pull, not merge)
- Push behavior: push.default = current

GITATTRIBUTES (enforced):

```
* text=auto eol=lf
*.ts text eol=lf
*.tsx text eol=lf
*.json text eol=lf
*.yaml text eol=lf
*.md text eol=lf
*.png binary
*.jpg binary
*.pdf binary
```

GITIGNORE STANDARDS:

```
node_modules/
dist/
.next/
.env*.local
.env.production
coverage/
*.log
.DS_Store
*.pem
*.key
*.p12
.idea/
.vscode/settings.json
terraform.tfstate
terraform.tfstate.backup
.terraform/
```

LARGE FILE HANDLING:

- Git LFS for: design files, large PDFs, database dumps
- Never commit: compiled artifacts, generated code, vendor bundles
- Size limit: hard reject commits with files > 5MB without LFS

REPOSITORY SETTINGS (GitHub):

- Default branch: main (protected)
- Delete branch on merge: enabled
- Suggest updating PRs: enabled
- Allow merge commits: DISABLED
- Allow squash merging: ENABLED (preferred)
- Allow rebase merging: ENABLED (alternative)
- Automatically dismiss reviews: enabled on new commits
- Require review from code owners: enabled
- Restrict who can dismiss reviews: Tech Leads only

### 02.3 Commit Standards

COMMIT FORMAT (enforced by commitlint in CI):

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

TYPE VALUES:

- feat: New feature (triggers minor version bump)
- fix: Bug fix (triggers patch version bump)
- chore: Maintenance, tooling, dependencies (no version bump)
- docs: Documentation changes only
- style: Formatting, missing semicolons (no logic change)
- refactor: Code restructuring without behavior change
- perf: Performance improvement
- test: Adding or fixing tests
- security: Security fix or hardening (treated as fix for versioning)
- ci: CI/CD pipeline changes
- revert: Revert a previous commit
- build: Build system or external dependency changes
- wip: Work in progress (NEVER merged to main -- only feature branches)

SCOPE VALUES (must match a domain or package):

- api, web, portal, worker, mobile
- sales, quotation, project, procurement, intelligence
- auth, notifications, webhooks, admin
- infra, ci, docs, types, ui, utils, config

DESCRIPTION RULES:

- Lowercase, no period at end
- Imperative mood: "add endpoint" not "added endpoint"
- Maximum 72 characters
- Must complete: "This commit will {description}"
- Specific: "add quotation approval workflow service" not "fix stuff"

VALID EXAMPLES:

```
feat(quotation): add BOQ line item quantity calculation service
fix(procurement): resolve three-way match quantity tolerance bug
security(auth): enforce MFA for high-value PO approval routes
docs(api): update project milestone endpoint specification
chore(deps): upgrade prisma to 5.8.0
```

INVALID EXAMPLES:

- "fixed the bug" (no type, no scope, too vague)
- "WIP" (not informative)
- "feat: Added new stuff" (uppercase description, past tense)
- "HOTFIX: urgent change" (not following conventional format)

ENFORCEMENT:

- commitlint runs in pre-commit hook (local -- husky)
- commitlint runs in CI pipeline on PR (blocks merge if violations found)
- Custom scopes: validated against scope catalog above

COMMIT SIZE STANDARDS:

One commit = one logical change. Not one commit = one day's work. Not one commit = one file.

- Single responsibility: one commit addresses one concern
- Atomic: the commit compiles and passes tests on its own
- Small: reviewers can understand a commit in under 5 minutes (guideline: under 200 lines changed per commit, exceptions allowed)
- Complete: the commit does not leave the system in a broken state

COMMIT SEQUENCING IN FEATURE BRANCHES:

Good feature branch commit history:

```
feat(quotation): add BOQ entity + repository
feat(quotation): implement line item quantity domain service
test(quotation): add unit tests for quantity calculation
feat(quotation): add unit price derivation on BOQ creation
feat(api): expose BOQ summary in quotation response DTO
test(api): add integration test for BOQ summary calculation
```

Bad feature branch commit history:

```
"initial work on quotation"
"more quotation stuff"
"fixing things"
"tests"
"FINAL"
"actually final"
"FINAL FINAL"
```

Note: Feature branch commits can be messy during development. They are squash-merged into main, producing one clean commit per PR. The PR title becomes the squashed commit message.

---

## 03. Branching Model

### 03.1 Branch Strategy: Trunk-Based Development

STRATEGY: Trunk-Based Development (short-lived feature branches)

- TRUNK: main branch -- always deployable
- BRANCHES: Short-lived (target: merged within 3 days)
- RELEASES: Tagged from main

RATIONALE:

- Continuous integration is genuine integration
- Reduces merge conflicts (short branches = small diffs)
- Forces feature flags for incomplete features
- Faster feedback loops (code in main = code in CI)
- Aligns with the CI/CD pipeline design in 17-STARTUP-DEVOPS

CONSIDERED ALTERNATIVE: GitFlow

REJECTED BECAUSE:

- Long-lived develop/release branches create merge debt
- Release branch maintenance slows delivery
- Overkill for a team shipping to SaaS on a weekly cadence
- Complexity of hotfix/release/develop creates confusion

BRANCH TYPES AND NAMING:

```
main                              The trunk -- always deployable
feature/{ticket-id}-{short-desc}  New feature work
fix/{ticket-id}-{short-desc}      Bug fixes
hotfix/{ticket-id}-{short-desc}   Critical production fixes
chore/{ticket-id}-{short-desc}    Tooling, dependencies, cleanup
docs/{ticket-id}-{short-desc}     Documentation only
security/{ticket-id}-{short-desc} Security fixes (private when needed)
experiment/{name}                 Spikes + technical experiments
release/v{major}.{minor}.{patch}  Release preparation (short-lived)
```

NAMING EXAMPLES:

```
feature/TB-142-quotation-approval-workflow
fix/TB-287-procurement-match-tolerance
hotfix/TB-301-jwt-refresh-token-rotation
chore/TB-156-upgrade-prisma-5.8
security/TB-299-prompt-injection-protection
docs/TB-180-api-project-milestones
```

BRANCH RULES:

- Feature branches: max 3 days before PR is required (if longer: split the feature or open a WIP PR with [WIP] prefix)
- Hotfix branches: max 4 hours (production is degraded -- move fast)
- Experiment branches: max 1 week; requires expiry annotation in PR
- All branches: created from latest main (not from other features)

### 03.2 Branch Protection Rules

MAIN BRANCH PROTECTION (enforced in GitHub):

REQUIRE STATUS CHECKS TO PASS:

- lint-and-type-check
- unit-tests
- integration-tests
- security-scan
- build-check
- architecture-check (custom -- validates no forbidden imports)

REQUIRE PULL REQUEST REVIEWS:

- Minimum 1 approving review (standard changes)
- Minimum 2 approving reviews (breaking changes, security)
- Review from CODEOWNERS required (for domain changes)
- Dismiss stale reviews on new pushes: ENABLED
- Require review from code owners: ENABLED

ADDITIONAL PROTECTIONS:

- Require linear history (no merge commits)
- Require signed commits (GPG)
- Do not allow bypassing above settings
- Restrict who can push to main: only GitHub Actions (deployment only); all individual developers blocked (including CTO)
- Require branches to be up to date before merging

CODEOWNERS FILE (.github/CODEOWNERS):

```
/apps/api/src/modules/sales/          @tb-engineering-leads
/apps/api/src/modules/quotation/       @tb-engineering-leads
/apps/api/src/modules/project/         @tb-engineering-leads
/apps/api/src/modules/procurement/     @tb-engineering-leads
/apps/api/src/modules/intelligence/    @tb-engineering-leads
/apps/api/src/modules/auth/            @tb-security-leads
/infrastructure/                       @tb-devops-leads
/packages/types/                       @tb-principal-engineers
/packages/ui/                          @tb-frontend-leads
/.github/workflows/                    @tb-devops-leads
/prisma/schema.prisma                  @tb-principal-engineers
/docs/                                 @tb-principal-engineers
```

FEATURE FLAG REQUIREMENT FOR LONG-LIVED FEATURES:

Features expected to take more than 1 sprint to build:

- Must use feature flags from day 1
- Incomplete code CAN be merged to main
- Feature flag is OFF in staging and production
- Feature flag is ON in local development
- No "feature branch infrastructure" required

---

## 04. Pull Request Standards

### 04.1 Pull Request Philosophy

THE PULL REQUEST IS A COMMUNICATION ARTIFACT. It is not just a diff waiting for approval. It is a structured conversation between the author and the team about a proposed change to the shared codebase.

A GOOD PR ANSWERS THESE QUESTIONS BEFORE BEING ASKED:

1. What does this change do?
2. Why is this change being made?
3. How was it tested?
4. Are there any known limitations or follow-ups?
5. What should reviewers focus on?
6. Are there any security or performance considerations?

### 04.2 Pull Request Template

```markdown
## Summary
<!-- One paragraph: what does this PR do and why? -->

## Related Issue
Closes #[issue-number]

## Type of Change
- [ ] feat: New feature
- [ ] fix: Bug fix
- [ ] security: Security fix or hardening
- [ ] refactor: Code restructuring (no behavior change)
- [ ] perf: Performance improvement
- [ ] test: Test additions or fixes only
- [ ] docs: Documentation only
- [ ] chore: Dependencies, tooling, configuration
- [ ] breaking: Breaking change (requires major version bump)

## What Changed
<!-- Bullet points describing the specific changes made.
     For large PRs: group by area (domain, API, UI, tests) -->

## How Was This Tested
- [ ] Unit tests added/updated (coverage maintained >= 85%)
- [ ] Integration tests added/updated
- [ ] E2E tests added/updated
- [ ] Manual testing performed (describe scenarios below)
- [ ] Tested on mobile (field engineer scenario)
- [ ] Tested in Arabic locale

**Manual test scenarios:**

## Security Checklist
- [ ] No secrets committed
- [ ] Input validation added for all new user inputs
- [ ] Authorization checked for all new endpoints
- [ ] Tenant isolation maintained (new queries include tenant_id)
- [ ] No sensitive data in logs
- [ ] No new dependencies with known vulnerabilities (npm audit)
- [ ] Rate limiting considered for new endpoints
- [ ] N/A -- no security-relevant changes in this PR

## Performance Checklist
- [ ] No N+1 queries introduced
- [ ] Database indexes considered for new query patterns
- [ ] Caching considered where appropriate
- [ ] Bundle size impact assessed (for frontend changes)
- [ ] N/A -- no performance-relevant changes in this PR

## Architecture Alignment
- [ ] Change aligns with domain boundaries (no unauthorized cross-domain imports)
- [ ] API changes match the OpenAPI specification
- [ ] New DTOs follow naming conventions
- [ ] N/A -- no architectural decisions in this PR

## Breaking Changes
<!-- If breaking, document: what breaks, migration path, affected API version -->

## Database Changes
- [ ] Migration is reversible (down migration written + tested)
- [ ] Migration tested on a copy of production data volume
- [ ] Index creation uses CONCURRENTLY (no table lock)
- [ ] N/A -- no database changes in this PR

## Follow-up Tasks
<!-- Known limitations or deferred work, with ticket references -->

## Reviewer Focus
<!-- Tell reviewers what to pay attention to -->
```

### 04.3 PR Size Standards

IDEAL PR SIZE:

- Lines changed: 50-400 lines
- Files changed: 5-20 files
- Review time: 30-45 minutes for a thorough review
- Purpose: one clear, self-contained change

SMALL PR (under 50 lines): Usually fine. Common for bug fixes, config changes, doc updates. Risk: micro-PRs slow down the team with overhead. Batch if appropriate.

LARGE PR (400-800 lines): Require a PR description explaining WHY it is large. Common causes: new domain module, schema migration, refactor. Must include a summary of key areas for reviewer to focus on. Target: split into smaller PRs where possible.

EXTRA-LARGE PR (over 800 lines): Requires Tech Lead approval before opening. Must have a detailed review guide (which files, in which order). Must have a pre-review walkthrough (15-minute call). Every effort must be made to split these.

PR RESPONSE TIME EXPECTATIONS:

- Author: respond to reviewer comments within 1 business day
- Reviewer: provide first review within 1 business day
- Blocked: if PR is blocked more than 2 business days, escalate to Tech Lead

---

## 05. Code Review Framework

### 05.1 Code Review Philosophy

CODE REVIEW IS NOT A GATEKEEPING EXERCISE. It is a collaborative learning and quality process. The reviewer's job is to help the author ship great code -- not to demonstrate their own knowledge or find fault. The author's job is to make the change easy to understand -- not to defend every decision.

THE REVIEW IS NOT PERSONAL. "This function is confusing" does not equal "You are a bad engineer." "I would approach this differently" is shared learning. Critique the code. Never the engineer.

WHAT CODE REVIEW IS FOR:

- Catching bugs and logic errors
- Identifying security vulnerabilities
- Ensuring alignment with architecture (the v2 documentation hierarchy)
- Maintaining consistency with team standards
- Knowledge sharing and collective ownership
- Improving code readability and maintainability

WHAT CODE REVIEW IS NOT FOR:

- Enforcing personal style preferences
- Rewriting working code to "how I would do it"
- Blocking progress over minor nits without value
- Demonstrating superior knowledge
- Comprehensive specification review (that happens in design)

### 05.2 Review Comment Classification System

REVIEW COMMENT TYPES (must be indicated at start of comment):

**MUST: blocking issue** -- PR cannot merge without addressing this

Usage: Bugs, security issues, architecture violations, broken tests, data integrity risks
Author obligation: Fix and mark as resolved before requesting re-review
Example: "MUST: This query is missing the tenant_id filter. Without it, cross-tenant data access is possible."

**SHOULD: strong recommendation** -- please fix unless you have a reason not to

Usage: Code quality, naming clarity, test coverage gaps, performance concerns, maintainability issues
Author obligation: Fix OR explain why not (in a reply)
Example: "SHOULD: This function has 4 responsibilities. Consider extracting the margin calculation to a separate method."

**CONSIDER: suggestion for discussion** -- take it or leave it

Usage: Alternative approaches, minor improvements, future-proofing suggestions
Author obligation: Acknowledge (agree or explain why not)
Example: "CONSIDER: caching the supplier rating lookup here since it is called on every procurement dashboard render."

**QUESTION: seeking understanding** -- not necessarily blocking

Usage: Clarifying intent, understanding an approach
Author obligation: Answer the question
Example: "QUESTION: Why is the quotation expiry configurable per client? Is there a product requirement driving this?"

**NIT: non-blocking style preference**

Usage: Tiny style issues, trivial naming preferences
Author obligation: Optional -- merge without addressing is acceptable
Note: Maximum 3 NITs per review. More = reconsider their value.

**PRAISE: positive signal** -- acknowledge good work

Usage: Clever solutions, especially clear code, good test coverage
Author obligation: None

### 05.3 Review Checklist by Layer

BACKEND CODE REVIEW CHECKLIST:

Domain Layer Review:

- Does the entity/aggregate enforce its own invariants?
- Do domain services have zero infrastructure dependencies?
- Are value objects truly immutable?
- Does the state machine enforce ALL transition rules?
- Are domain exceptions typed (not generic Error)?
- Is business logic in the domain -- not the controller?

Application Layer Review:

- Does the command/query handler orchestrate -- not implement logic?
- Is the transaction boundary correct (wraps all DB writes)?
- Are domain events published AFTER transaction commit?
- Is idempotency handled for all commands?
- Is the response mapped through a dedicated mapper?
- Are no domain objects returned directly to the controller?

Repository Layer Review:

- Does every query include tenant_id filter?
- Is soft-delete filtering applied (is_deleted = false)?
- Is optimistic locking applied for aggregate roots?
- Are select fields specified (no SELECT *)?
- Are N+1 query patterns present? (look for queries in loops)
- Are indexes present for all filter/sort columns?
- Is pagination applied? (no unlimited result sets)

API / Controller Layer Review:

- Is authentication required? (or @Public() justified?)
- Are authorization scopes applied?
- Is tenant context enforced?
- Is DTO validation applied? (ValidationPipe active)
- Is the response wrapped in standard envelope?
- Are all status codes correct per OpenAPI spec?
- Is idempotency key handled for POST endpoints?
- Are error responses matching the error standards?

Security Review:

- No secrets or credentials in code
- No user-controlled data interpolated into SQL (use Prisma params)
- No user-controlled data in file paths (directory traversal)
- Input length limits applied
- Enum validation on all enum fields
- File upload: type + size validated before storage
- Sensitive data fields not included in logs
- No direct object reference without ownership check

FRONTEND CODE REVIEW CHECKLIST:

Component Review:

- Is the component doing one thing?
- Are prop types fully typed (no 'any')?
- Are all user-facing strings using i18n keys (no hardcoded English)?
- Are Arabic RTL implications considered?
- Is the component accessible? (keyboard nav, ARIA labels)
- Is PermissionGate applied for conditional rendering?
- Is error state handled and displayed?
- Is loading state handled? (skeleton or spinner)
- Is empty state handled?

State Management Review:

- Is server state in TanStack Query (not useState)?
- Is global UI state in Zustand (not prop-drilling)?
- Are filter/pagination states in URL (nuqs)?
- Is optimistic update correctly rolled back on error?
- Are cache invalidation patterns correct on mutation?
- Is the query key factory used consistently?

Performance Review:

- Are heavy components dynamically imported?
- Are images using next/image (not raw img tags)?
- Are large lists using virtual scrolling?
- Is useCallback/useMemo applied where genuinely needed? (NOT applied everywhere -- premature optimization)
- Is the bundle size impact assessed?

### 05.4 Review Approval Rules

WHO CAN REVIEW AND APPROVE:

STANDARD CHANGES (feature, fix, chore): 1 approval from any senior engineer on the relevant team. CODEOWNERS auto-requested for domain changes. Self-review: NEVER sufficient.

SECURITY CHANGES: 1 approval from Security Engineering team member + 1 additional approval from Tech Lead. No exceptions: security changes always require 2 approvals.

BREAKING CHANGES (API contract, database schema): 1 approval from Principal Engineer + 1 approval from Tech Lead of affected domain. Architecture Review Board notified.

INFRASTRUCTURE CHANGES (Docker, CI/CD): 1 approval from DevOps/SRE team member + 1 approval from Engineering Manager or CTO.

DATABASE MIGRATION: 1 approval from Principal Engineer. Migration tested on staging data volume first.

REVIEWER ASSIGNMENT POLICY: CODEOWNERS file auto-assigns required reviewers. Author can add additional optional reviewers. If required reviewer is unavailable more than 2 days, Tech Lead nominates alternate reviewer. Reviewer should not be author's direct manager (avoids authority bias).

---

## 06. Architecture Review Process

### 06.1 Architecture Review Triggers

WHEN ARCHITECTURE REVIEW IS REQUIRED:

MANDATORY (must complete before implementation begins):

- New domain module creation
- New API resource (affects OpenAPI spec)
- Changes to existing API contracts (breaking or additive)
- Database schema changes affecting more than 3 tables
- New external service integration
- Changes to authentication or authorization model
- New background job or queue introduction
- Changes to caching strategy for a domain
- New AI agent or significant prompt architecture change
- Infrastructure topology changes
- Multi-tenant isolation mechanism changes

RECOMMENDED (discuss with Tech Lead first):

- New shared package in /packages
- Significant refactoring of core domain services
- Performance architecture changes (new indexing strategy)
- Adding a new third-party dependency to the core platform

NOT REQUIRED (just build it):

- Bug fixes within existing architecture
- New features within established patterns
- Test additions or improvements
- Documentation updates
- UI component additions following established patterns
- Dependency version updates (no API changes)

### 06.2 Architecture Decision Record (ADR)

Every architecture review produces an ADR. ADRs live in /docs/architecture/decisions/. File naming: ADR-{number}-{short-title}.md.

ADR TEMPLATE:

```markdown
---
ADR-{number}: {Title}
Date: {YYYY-MM-DD}
Status: Proposed | Accepted | Deprecated | Superseded by ADR-{n}
Authors: {names}
Reviewers: {names}
---

## Context
What is the situation and the problem that requires a decision?
What constraints exist (business, technical, time)?
Reference relevant v2 documents.

## Decision
What was decided? State the decision clearly in one or two sentences.

## Rationale
Why was this decision made? What are the key reasons?

## Alternatives Considered
Option A: {name}
  Description, Pros, Cons, REJECTED BECAUSE
Option B: {name} [CHOSEN]
  Description, Pros, Cons, CHOSEN BECAUSE

## Consequences
What becomes easier? What becomes harder? What technical debt is introduced?

## Implementation Notes
How should this be implemented? What patterns to follow?

## Review Sign-offs
- [ ] {Principal Engineer}
- [ ] {Tech Lead -- affected domain}
- [ ] {CTO} (for major decisions)
```

### 06.3 Architecture Review Process

STEP 1: PROPOSAL (Engineer) -- Creates draft ADR, opens GitHub Discussion, tags affected Tech Leads and Principal Engineers. Minimum 48 hours for async review before synchronous meeting.

STEP 2: ASYNC REVIEW (All Stakeholders) -- Reviewers read the ADR and leave comments. Author responds to all comments. Timeline: 48-72 hours.

STEP 3: SYNCHRONOUS REVIEW (if needed) -- If significant disagreement exists, schedule a call. For major decisions, always synchronous. Duration: 30-60 minutes maximum.

STEP 4: DECISION + DOCUMENTATION -- ADR updated with final decision (status: Accepted). PR opened to add ADR to the repository.

STEP 5: IMPLEMENTATION -- Only after ADR is merged: implementation begins. Implementation PR references the ADR.

ARCHITECTURE REVIEW BOARD (ARB): CTO (chair), Principal Engineers, Tech Leads, DevOps Lead, Security Engineering Lead, AI Architect. Meeting: bi-weekly, 60 minutes.

---

## 07. Definition of Done

### 07.1 Definition of Done Framework

THE DEFINITION OF DONE IS A QUALITY CONTRACT. A feature is DONE when it meets ALL conditions below. Not when the code is written. Not when it passes code review. Not when it is merged to main. Done means: READY TO SHIP TO A HOTEL CLIENT.

THE DEFINITION OF DONE HAS FOUR LEVELS:

- LEVEL 1: TASK DONE -- The individual task in the sprint backlog is complete.
- LEVEL 2: STORY DONE -- The user story is implemented, tested, and reviewable.
- LEVEL 3: SPRINT DONE -- All stories in the sprint meet the story DoD.
- LEVEL 4: RELEASE DONE -- All features in the release meet the release DoD.

### 07.2 Task Definition of Done

CODE QUALITY:

- Code compiles without TypeScript errors
- ESLint passes with zero warnings
- Prettier formatting applied
- No TODO comments left without a ticket reference
- No commented-out code committed (delete it)
- Function complexity under 15 (cyclomatic complexity)
- File length under 400 lines (if longer: consider splitting)
- No magic numbers/strings (constants defined with names)

TESTS:

- Unit tests written for all new domain logic
- Unit tests pass locally
- No existing tests broken
- Code coverage maintained at or above baseline

DOCUMENTATION:

- Public functions have JSDoc comments (purpose + params)
- Complex algorithms have inline comments explaining WHY
- Any new environment variables documented in .env.example
- Any new npm scripts documented in README.md

SELF-REVIEW:

- Engineer reviewed their own diff before opening PR
- All TODO items either resolved or converted to tickets
- Commit messages follow conventional commits format

### 07.3 Story Definition of Done

IMPLEMENTATION:

- All acceptance criteria from the ticket are met
- Verified against the user persona
- Edge cases identified in ticket are handled
- Error states handled with appropriate user feedback
- Loading states implemented (skeleton/spinner)
- Empty states implemented

TESTING:

- Unit tests: coverage >= 85% on new code
- Integration tests: all API endpoints tested
- E2E test: critical user journey covered (if story creates one)
- Mobile testing: verified on mobile if story has mobile impact
- Arabic locale tested: if story has UI impact
- Accessibility tested: keyboard navigation + screen reader check

API ALIGNMENT:

- Response shape matches OpenAPI specification
- Error responses follow error standards
- New endpoints documented in OpenAPI spec
- If breaking change: version increment applied

CODE REVIEW:

- Pull request approved by required reviewers
- All MUST and SHOULD comments resolved
- CODEOWNERS review completed

ARCHITECTURE:

- Follows domain boundaries (no unauthorized cross-domain imports)
- No architecture violations detected by architecture-check CI job
- If architecture decision was made: ADR created and approved

SECURITY:

- Security checklist completed in PR template
- No new critical or high vulnerabilities in npm audit
- Trivy scan: no new critical vulnerabilities in container
- Sensitive data: not logged, not committed, not exposed in API

DATABASE:

- Migration is reversible (down migration written)
- Migration tested locally
- If large table change: migration tested on data volume replica

STAGING VERIFICATION:

- Deployed to staging (automatic via CI/CD)
- Smoke test passes on staging
- QA engineer or Tech Lead manually verified on staging

### 07.4 Release Definition of Done

PRE-RELEASE:

- All stories in the release meet the Story DoD
- Release notes written (CHANGELOG.md updated)
- Staging has been running this code for at least 24 hours
- No P1 or P2 bugs open against this release
- Database migrations reviewed by Principal Engineer
- Performance baseline on staging matches production baseline

SECURITY:

- Full Trivy scan: zero CRITICAL vulnerabilities
- npm audit: zero HIGH or CRITICAL vulnerabilities
- Secrets scan: zero new findings
- Container images signed

TESTING:

- All automated tests pass on staging
- E2E test suite passing on staging
- Manual smoke test by QA engineer
- Performance test: no regression from baseline

ROLLBACK READINESS:

- Previous image tagged and accessible in GHCR
- Database rollback migration tested
- Rollback procedure documented in runbook
- On-call engineer briefed on the release

DEPLOYMENT:

- Production deployment approved by 2 required reviewers
- Deployment window confirmed (avoid Friday afternoon)
- Client communication sent for any visible changes
- Monitoring dashboards watched for 30 minutes post-deploy
- On-call engineer available for 2 hours post-deploy

---

## 08. Release Strategy

### 08.1 Release Philosophy

CONTINUOUS DELIVERY TO STAGING. DELIBERATE DELIVERY TO PRODUCTION.

- Staging: automatic -- every merge to main.
- Production: intentional -- planned, approved, monitored.

WHY NOT CONTINUOUS DEPLOYMENT TO PRODUCTION (yet):

- Hotel operational platform: production issues have real business impact
- Client trust requires predictability -- not daily surprises
- Team is early-stage -- deliberate releases build process maturity

RELEASE CADENCE TARGET (V1.0):

- Weekly releases: every Tuesday (never Friday -- avoid weekend incidents)
- Hotfixes: on-demand (same day for P0/P1 incidents)
- Major releases: quarterly (align with product roadmap versions)

### 08.2 Semantic Versioning

VERSION FORMAT: {MAJOR}.{MINOR}.{PATCH}

MAJOR (x.0.0): Breaking API changes, significant platform architecture changes. Process: full Architecture Review Board sign-off. Communication: client notification 4 weeks in advance. Deprecation: prior major version supported 18 months.

MINOR (1.x.0): New features, new modules, non-breaking API additions. Process: Tech Lead sign-off. Communication: client notification 1 week in advance. Cadence: monthly.

PATCH (1.0.x): Bug fixes, security patches, performance improvements. Process: standard PR + review. Communication: release notes only. Cadence: weekly.

HOTFIX (1.0.x): P0/P1 production incidents. Process: expedited -- single Tech Lead approval. Communication: incident notification sent to clients. Cadence: on-demand.

### 08.3 Release Workflow

STANDARD RELEASE WORKFLOW (weekly -- Tuesday):

MONDAY (Preparation Day): Release review, release branch cut, QA full regression test, release notes finalized.

TUESDAY (Release Day): Final smoke test, production deploy request, approval, deployment, 30-minute monitoring, GitHub Release published, release notes email sent to clients.

FAILED DEPLOYMENT PROCEDURE: Automatic rollback triggered, incident ticket created, client communication sent, root cause analysis completed before next release attempt.

### 08.4 Hotfix Workflow

HOTFIX WORKFLOW (P0/P1 production incidents):

- Declaration: incident ticket created, incident Slack channel opened, Engineering Manager + CTO notified
- Development: hotfix branch from main, minimal targeted fix, tests written
- Expedited review: single Tech Lead approval, review SLA maximum 1 hour
- Expedited deployment: merged to main, CI passes, auto-deployed to staging, smoke test, single approver production deploy
- Post-hotfix: patch version tagged, client communication, post-mortem scheduled within 48 hours

---

## 09. Sprint Workflow

### 09.1 Sprint Structure

SPRINT FRAMEWORK: Scrum-inspired, adapted for the team

- Sprint length: 2 weeks
- Start: Monday morning
- End: Friday afternoon (demo + retrospective)
- Cadence: 26 sprints per year

SPRINT CEREMONIES:

SPRINT PLANNING (Monday, Week 1 -- 3 hours max): Product presents priority items, engineers estimate, commit to sprint scope based on capacity. Each engineer: 8 days productive work per 2-week sprint.

DAILY STANDUP (Every weekday -- 15 minutes): Async-first (written in Slack) + optional sync call. What was completed, what is in progress, any blockers.

BACKLOG REFINEMENT (Wednesday, Week 1 -- 1 hour): Refine upcoming work, resolve questions, estimate.

SPRINT REVIEW / DEMO (Friday, Week 2 -- 1 hour): Live demo of completed work on staging. Real scenarios, not presentations.

SPRINT RETROSPECTIVE (Friday, Week 2 -- 1 hour): Start / Stop / Continue format. Maximum 3 action items with owners + due dates.

### 09.2 Ticket Lifecycle

TICKET LIFECYCLE STAGES:

BACKLOG -- REFINED -- SPRINT PLANNED -- IN PROGRESS -- IN REVIEW -- STAGING -- DONE

BACKLOG: Created by Product Director or engineers. No criteria to enter.

REFINED: Acceptance criteria written, technical approach discussed, estimated, dependencies identified.

SPRINT PLANNED: Committed in sprint planning. Assigned engineer.

IN PROGRESS: Maximum 2 stories per engineer. If overrunning estimate by more than 50%, flag to Tech Lead.

IN REVIEW: PR opened, self-review complete. PR linked to ticket.

STAGING: Merged to main, auto-deployed to staging. QA or Tech Lead cross-verifies.

DONE: All Definition of Done criteria met + staging verified. Product Director confirms acceptance criteria met.

### 09.3 Story Points and Estimation

STORY POINT SCALE (Fibonacci):

- 1 point: Trivial -- small config change, minor fix
- 2 points: Simple -- clear, well-understood, few moving parts
- 3 points: Standard -- familiar pattern, moderate complexity
- 5 points: Complex -- multiple components, some unknowns
- 8 points: Large -- significant effort, consider splitting
- 13 points: Epic territory -- must be split before sprint planning

WHAT A POINT REPRESENTS: NOT hours. NOT days. A RELATIVE MEASURE of complexity + effort + uncertainty.

VELOCITY TRACKING: Team velocity tracked as story points completed per sprint (rolling 6-sprint average). Used for sprint capacity planning only. Never used for individual performance evaluation.

---

## 10. Documentation Standards

### 10.1 Documentation Philosophy

THE BEST DOCUMENTATION IS CODE THAT DOES NOT NEED EXPLAINING. The second best is documentation that is always true. The worst is documentation that is sometimes true -- because it creates false confidence.

DOCUMENTATION DEGRADES WITH TIME. Every document is a liability unless it is maintained. Outdated documentation is worse than no documentation.

DOCUMENTATION SERVES A PURPOSE. Before writing: ask "who reads this, when, and why?"

- Architecture docs: future engineers making system decisions
- API docs: integrators building against the platform
- Runbooks: on-call engineers at 3am with an incident
- Code comments: engineers reading this code in 6 months
- README: new engineers joining the team

### 10.2 Documentation Catalog

TIER 1: ARCHITECTURE DOCUMENTATION -- /docs/ (the v2 documentation hierarchy, 00-MASTER-CONTEXT through 20-REPOSITORY-STRUCTURE). Reviewed at every architecture change (ADR process).

TIER 2: API DOCUMENTATION -- OpenAPI 3.1 YAML (source) + Redocly (rendered). Reviewed with every API change. Every endpoint must have: summary, description, all parameters, all response schemas, all error codes.

TIER 3: CODEBASE DOCUMENTATION -- JSDoc comments, inline comments. Public API functions: JSDoc required. Domain service methods: JSDoc required (business rule explanation). Simple CRUD operations: no JSDoc needed (self-documenting).

TIER 4: OPERATIONAL DOCUMENTATION -- /infrastructure/runbooks/. Every runbook has: Purpose, Prerequisites, Steps, Verify, Rollback. Tested quarterly.

TIER 5: DEVELOPER ONBOARDING -- /README.md (root) + /docs/onboarding/. Environment setup, architecture overview, development workflow, team conventions, first contribution guide.

---

## 11. Testing Standards

### 11.1 Testing Philosophy

TESTS ARE EXECUTABLE SPECIFICATIONS. A test describes the expected behavior of the system. When you read the tests, you understand the system. When tests fail, the system's behavior has diverged from its specification.

TESTS ARE WRITTEN BY ENGINEERS -- NOT A SEPARATE QA TEAM. Engineers own the quality of their code. QA engineers provide: test strategy, E2E coverage, exploratory testing, and quality advocacy.

TEST-DRIVEN DEVELOPMENT IS ENCOURAGED -- NOT MANDATED. For domain logic: TDD is strongly recommended. For API endpoints: test alongside implementation. For UI: test after implementation (pragmatic tradeoff).

THE TEST PYRAMID IS THE GUIDE -- NOT THE RULE. 60% unit (fast, isolated, covers domain logic), 30% integration (database + service + API), 10% E2E (critical user journeys). Adjust ratios per domain.

### 11.2 Testing Standards by Layer

UNIT TEST STANDARDS:

WHAT TO UNIT TEST: Domain entities, domain services, value objects, state machine transitions, calculation logic (margins, three-way match), utility functions, validation schemas.

WHAT NOT TO UNIT TEST: NestJS controllers, Prisma repository implementations, simple DTOs, configuration objects, external library behavior.

TEST FILE NAMING: Pattern {name}.spec.ts (same directory as source).

TEST STRUCTURE (Arrange-Act-Assert): describe blocks for class/function, nested describes for method groups, it blocks with "should {expected behavior} when {condition}" format.

COVERAGE REQUIREMENTS:

- Domain layer: >= 90% (business logic must be tested)
- Application layer: >= 80%
- Infrastructure layer: >= 70% (via integration tests)
- Utility packages: >= 90%
- Frontend components: >= 70%

INTEGRATION TEST STANDARDS:

WHAT TO INTEGRATION TEST: Command handlers, query handlers, API endpoints, repository implementations, guard behavior, tenant isolation, event handling, database migrations.

ENVIRONMENT: Real PostgreSQL via Docker (testcontainers), real Redis via Docker (testcontainers). External APIs mocked. Data: fresh seed per test suite.

TEST DATABASE LIFECYCLE: Begin transaction before each test, rollback after each test. This is 10x faster than truncating and reseeding.

E2E TEST STANDARDS:

E2E tests cover CRITICAL USER JOURNEYS only. Minimum set: quotation lifecycle (create, approve, convert to project), project milestone tracking, procurement cycle, authentication flow, tenant isolation.

Flaky E2E test = broken E2E test. No retry logic. Investigate and fix.

FRONTEND TESTING STANDARDS:

Component tests use Vitest + Testing Library. Test component behavior from the user's perspective, not implementation details. All components have Storybook stories with default, error, loading, empty, Arabic RTL, and dark mode variants. Accessibility tests (jest-axe) run on every component test.

---

## 12. Security Engineering Checklist

### 12.1 Security Engineering Process

SHIFT LEFT ON SECURITY. Security decisions made at architecture time cost 1x. At development time cost 10x. At production time cost 100x. After a breach cost 1000x.

SECURITY IS A PROPERTY OF THE SYSTEM -- NOT A PHASE. There is no "security sprint." Every sprint includes security considerations. Every PR includes security review. Every release includes security validation.

### 12.2 Pre-Development Security Review

FOR EVERY NEW FEATURE:

AUTHENTICATION QUESTIONS: Does this feature require authentication? Which methods? Is MFA step-up required? What happens if the token expires mid-operation?

AUTHORIZATION QUESTIONS: What scopes are required? What ABAC rules apply? What data should users in each role NOT see? Any elevation of privilege risks?

DATA SECURITY QUESTIONS: What personal or sensitive data is handled? Is it stored encrypted? Is it logged? Who can access it?

INPUT VALIDATION QUESTIONS: What inputs are accepted? Maximum length/size? Which characters are allowed/blocked? How is the input used (injection risks)?

TENANT ISOLATION QUESTIONS: Does the feature access data by ID? Is tenant_id filter applied? Can cross-tenant access occur?

### 12.3 Development Phase Security Checklist

DEPENDENCY SECURITY: New npm packages verified for active maintenance, reasonable downloads, no known CVEs. Never add a dependency for one small utility function.

API SECURITY: Every endpoint has authentication and authorization. DTOs use whitelist validation. Rate limiting considered. File uploads validated for type and size. Idempotency keys supported on POST endpoints.

QUERY SECURITY: All queries use Prisma parameterized queries. All queries include tenant_id filter. All queries filter is_deleted = false. Pagination applied to all list queries.

SECRETS SECURITY: No hardcoded credentials. No credentials in test files. Gitleaks pre-commit hook passes before every commit.

OUTPUT SECURITY: Error messages do not expose internal details. Stack traces never returned to client. API responses do not include unauthorized fields.

### 12.4 Pre-Merge and Pre-Release Security Checklists

PRE-MERGE: Authentication checked, authorization checked, tenant isolation checked, injection risks checked, no secrets, no sensitive data in logs, dependencies safe, rate limiting verified.

PRE-RELEASE: Trivy container scan clean, npm audit clean, new endpoints documented and verified, authentication flows tested, database queries reviewed for tenant isolation, penetration test results reviewed.

### 12.5 Security Incident Classification

P0 -- CRITICAL (immediate response): Active data breach, active exploitation, credentials compromised.

P1 -- HIGH (response within 1 hour): Confirmed vulnerability with exploit path, suspected data breach, authentication bypass.

P2 -- MEDIUM (response within 4 hours): High CVE in production dependency, anomalous API access pattern.

P3 -- LOW (response within 48 hours): Medium CVE, single failed attack attempt, non-critical misconfiguration.

NOTIFICATION OBLIGATIONS: Egyptian PDPL notification within 72 hours of confirmed breach. Client contracts typically require 48-hour notification.

---

## 13. Engineering Onboarding

### 13.1 Onboarding Program: 30-60-90 Days

DAY 1 -- ORIENTATION: Hardware and accounts setup, local development environment running, team structure introduction, meeting with Engineering Manager, meeting with buddy engineer, read Engineering Philosophy (this document Section 01).

WEEK 1 -- CODEBASE ORIENTATION: Architecture walkthrough with Principal Engineer, read v2 documentation hierarchy (00-MASTER-CONTEXT, 01-EXECUTIVE-SUMMARY, 10-DOMAIN-DRIVEN-DESIGN, plus role-specific architecture docs), run all test suites locally, complete "Hello World PR," shadow a code review, shadow sprint planning.

WEEK 2-4 -- FIRST CONTRIBUTION: Assigned first real ticket (small, well-defined, low-risk), buddy engineer available, first PR opened and reviewed, attend all sprint ceremonies, complete security training, setup Vault access for secrets, complete PagerDuty on-call training.

DAYS 30-60 -- INDEPENDENT CONTRIBUTOR: Working independently, reviewing PRs, raising architecture questions, 30-day feedback session, areas of specialization identified.

DAYS 60-90 -- DOMAIN OWNERSHIP: Taking ownership of a specific domain area, contributing as CODEOWNERS reviewer, participating in architecture discussions, 90-day performance review.

ONBOARDING QUALITY SIGNAL: Engineer makes independent code change by Day 14, understands domain architecture by Day 30, contributes meaningful code review by Day 45. If any of these are not met, the PROCESS failed -- not the engineer.

### 13.2 Engineering Standards Reference Card

COMMIT FORMAT: feat(scope): description (lowercase, imperative, under 72 chars)
BRANCH FORMAT: type/TB-{ticket}-{short-description}
PR TITLE: Same format as squash commit message
REVIEW COMMENT: MUST: / SHOULD: / CONSIDER: / QUESTION: / NIT: / PRAISE:

NAMING CONVENTIONS:

- TypeScript files: camelCase.ts / PascalCase.ts (classes)
- React components: PascalCase.tsx
- CSS/style files: kebab-case.module.css
- Test files: {filename}.spec.ts
- Environment vars: SCREAMING_SNAKE_CASE
- Database tables: snake_case, plural
- API resources: kebab-case, plural nouns
- JSON fields: snake_case
- TypeScript types: PascalCase
- TypeScript variables: camelCase
- Constants: SCREAMING_SNAKE_CASE
- Domain events: PascalCase + Event suffix
- Commands: PascalCase + Command suffix
- Queries: PascalCase + Query suffix

FORBIDDEN PATTERNS:

- any type annotation (use unknown or proper types)
- @ts-ignore (use @ts-expect-error with explanation if truly needed)
- SELECT * in database queries
- console.log in committed code (use Logger service)
- Hardcoded strings in UI (use i18n keys)
- Direct DB access from controllers (must go through service to repository)
- Cross-domain direct imports
- Secrets in code (including test files)
- Queries without tenant_id filter
- .env files with real secrets committed to git

---

## 14. Technical Debt Management

### 14.1 Technical Debt Philosophy

TECHNICAL DEBT IS NOT ALWAYS BAD. Taking on debt consciously to ship faster is a valid trade. Like financial debt: it must be tracked, understood, have a repayment plan, and not be allowed to compound. Unconscious technical debt (not knowing it exists) is the problem. Untracked technical debt (knowing but not recording) is negligence.

FOUR TYPES OF TECHNICAL DEBT:

TYPE 1: DELIBERATE STRATEGIC DEBT -- Taken consciously. Documented. Has a planned repayment date. Example: "We used a simple in-memory implementation for now. Ticket TB-156 tracks the Redis-backed implementation for V2." Action: create ticket at time of incurring the debt.

TYPE 2: DELIBERATE TACTICAL DEBT -- Taken to meet a deadline. Documented in code. Should be repaid. Example: "TODO(TB-178): This hardcodes the approval threshold. Make it configurable in V1.5." Action: comment in code + ticket created.

TYPE 3: INADVERTENT DISCOVERED DEBT -- Not known at time of writing. Discovered during code review or change. Action: create ticket if more than 30 minutes to fix. Fix immediately if under 30 minutes.

TYPE 4: ROTTEN DEBT (BIT ROT) -- Previously good code that has become debt due to context change. Example: a pattern that made sense for 1 client now causes N+1 at 50 clients. Action: tracked in tech debt registry, prioritized by impact.

TECHNICAL DEBT RULE OF THUMB: If you take on debt, create a ticket immediately. If you find debt, create a ticket and label it tech-debt. Never let tech debt live only in someone's memory.

### 14.2 Technical Debt Tracking

ALL TECH DEBT TRACKED IN: dedicated label in issue tracker: tech-debt. Optional: /docs/tech-debt/registry.md (quarterly summary).

TECH DEBT SPRINT ALLOCATION: 10% of every sprint capacity reserved for tech debt repayment. Managed by Tech Lead. Reviewed in sprint retrospective.

TECH DEBT HEALTH METRIC:

- Acceptable: under 2 new tech debt tickets per sprint
- Warning: over 5 new tech debt tickets per sprint
- Unacceptable: tech debt tickets never getting closed
- Action: if debt register exceeds 20 unresolved, schedule tech debt sprint

---

## 15. Engineering Metrics and Health

### 15.1 Engineering Health Metrics

FOUR DORA METRICS (DevOps Research and Assessment):

1. DEPLOYMENT FREQUENCY -- Target: weekly (V1.0). Measure: count production deployments per week.
2. LEAD TIME FOR CHANGES -- Target: under 1 week (V1.0). Measure: first commit timestamp to production deployment timestamp.
3. CHANGE FAILURE RATE -- Target: under 5%. Measure: hotfix + rollback deployments / total deployments.
4. MEAN TIME TO RECOVERY (MTTR) -- Target: under 2 hours. Measure: incident open to resolved timestamp.

TEAM HEALTH METRICS:

5. PR CYCLE TIME -- Target: under 24 hours (business hours). Alert: PR open more than 48 hours without review.
6. CODE REVIEW COVERAGE -- Target: 100% (no self-merged PRs ever).
7. TEST COVERAGE -- Target: >= 85% for domain + application layers. Trend: should never decrease sprint over sprint.
8. INCIDENT COUNT PER SPRINT -- Target: under 2 P0+P1 per sprint. Alert: over 4 per sprint triggers engineering health investigation.
9. TECH DEBT RATIO -- Target: under 10% (we close more than we open). Alert: over 20% triggers retrospective focus.
10. ONBOARDING TIME TO FIRST PR -- Target: under 14 days. Purpose: measures onboarding effectiveness, not engineer speed.

### 15.2 Engineering Health Review

WEEKLY (Tech Lead sync): DORA metrics, open incidents, PR review queue, blocked tickets. Duration: 30 minutes.

BIWEEKLY (Sprint retrospective): Sprint velocity, Definition of Done compliance rate, tech debt delta, security scan findings. Maximum 3 action items. Duration: 60 minutes.

MONTHLY (Engineering health deep dive): All DORA metrics and trends, tech debt register, test coverage trend, dependency health, on-call load distribution, documentation freshness. Duration: 90 minutes.

QUARTERLY (Engineering strategy): Technology radar update, ADR backlog, security posture review, major tech debt repayment plan, team growth plan. Output: quarterly engineering health report to CTO. Duration: half day.

### 15.3 On-Call Engineering

ON-CALL ROTATION: Weekly rotation (Friday to Friday). 1 primary + 1 secondary per week. Eligibility: engineers with more than 60 days on team.

ON-CALL RESPONSIBILITIES: Respond to P0/P1 alerts within 15 minutes. Diagnose using runbooks first. Escalate if needed. Communicate in incident channel every 30 minutes. Document every incident with a post-mortem ticket.

ON-CALL HEALTH RULES: No engineer on-call for more than 2 consecutive weeks. Overnight incidents compensated with time off. More than 3 wake-ups in one week triggers incident review -- the system is unhealthy.

---

## Document Status

| Section | Status |
|---------|--------|
| 01. Engineering Philosophy and Culture | COMPLETE |
| 02. Git Strategy | COMPLETE |
| 03. Branching Model | COMPLETE |
| 04. Pull Request Standards | COMPLETE |
| 05. Code Review Framework | COMPLETE |
| 06. Architecture Review Process | COMPLETE |
| 07. Definition of Done | COMPLETE |
| 08. Release Strategy | COMPLETE |
| 09. Sprint Workflow | COMPLETE |
| 10. Documentation Standards | COMPLETE |
| 11. Testing Standards | COMPLETE |
| 12. Security Engineering Checklist | COMPLETE |
| 13. Engineering Onboarding | COMPLETE |
| 14. Technical Debt Management | COMPLETE |
| 15. Engineering Metrics and Health | COMPLETE |

## Cross-Document Alignment

This document aligns with the v2 documentation hierarchy as follows:

- Git branching aligned with CI/CD workflows (17-STARTUP-DEVOPS)
- Branch protection enforces CI pipeline status checks
- PR checklist enforces API spec compliance (14-API-ARCHITECTURE)
- Definition of Done enforces all non-functional requirements (11-ENTERPRISE-ARCHITECTURE)
- Security checklist enforces security architecture (11-ENTERPRISE-ARCHITECTURE)
- Test standards enforce testing requirements (12-BACKEND-ARCHITECTURE)
- Release strategy aligned with semantic versioning (17-STARTUP-DEVOPS)
- Architecture review produces ADRs for all v2 documents
- DORA metrics tracked via monitoring (17-STARTUP-DEVOPS)
- Onboarding references all v2 documents as study material
- Sprint workflow aligned with product roadmap (09-PRODUCT-STRATEGY)
- Documentation standards ensure all v2 docs stay current

## References

Conventional Commits Specification, Trunk-Based Development (trunkbaseddevelopment.com), Semantic Versioning (semver.org), DORA Metrics (Google DevOps Research), OWASP Secure Coding Practices, Google Engineering Practices (code review guide), The Pragmatic Programmer, Clean Code (Robert Martin), Software Engineering at Google (Winters, Manshreck, Wright), NIST Secure Software Development Framework (SSDF), ISO/IEC 25010 (Software Quality)