# Credit Intelligence Platform

## 12-Day Sprint Delivery Plan

**Publisher:** Otic Technologies
**Product:** Credit Intelligence Platform
**Goal:** Working MVP packaged as an Azure Managed Application, submitted to Microsoft Partner Center
**Team:** 5 people — 2 builders directing Claude Code, 3 operators
**Date:** May 2026

---

## Team Roles

**Person 1 — Backend and AI Engineering Lead (Builder, Claude Code Seat 1)**
Directs Claude Code across three terminal windows: ASP.NET Core Credit API, Python FastAPI Agent API, and Bicep infrastructure templates. Builds every API endpoint, every database migration, every agent, every tool, every connector, and every piece of infrastructure code. Does not write code from scratch — directs, reviews, integrates, and debugs AI-generated output.

**Person 2 — Frontend Engineering Lead (Builder, Claude Code Seat 2)**
Directs Claude Code for the entire Next.js/React/TypeScript web application — all 12 screens, component library, routing, state management, MSAL authentication, and memo export. Builds against mock data matching the API contract until backend endpoints go live, then switches progressively.

**Person 3 — QA and Integration Lead (Operator)**
Tests every feature the two builders produce. Runs the end-to-end demo storyline daily from Day 5. Writes detailed bug reports. Manages the demo dataset. Verifies agent output quality. Checks audit trail completeness. Runs messy-data tests on connectors.

**Person 4 — Product and Documentation Lead (Operator)**
Owns product specification and scope decisions. Writes the AI Governance Pack, Bank Security Pack, Data Quality Report, pilot onboarding guide, and demo script. Prepares Partner Center listing content. Communicates with pilot banks.

**Person 5 — DevOps and Deployment Lead (Operator)**
Owns Azure environment, Managed Application package (Bicep with Person 1), CI/CD pipeline, container registry, Teams app package, and Partner Center account and submission. Tests deployment in clean subscriptions. Ensures the product reaches the Marketplace.

---

## Daily Operating Rhythm

**8:00 AM — Morning standup (15 min).** Each person: completed yesterday, building today, blocked by what. Person 4 facilitates.

**12:00 PM — Midday API handoff.** Person 1 messages Person 2 with endpoints that went live. Person 2 switches from mock to real. Quick test. Log mismatches. 15–30 minutes.

**5:00 PM — Evening integration (30 min).** All five join. Person 2 screen-shares and demos. Person 3 shows bugs. Person 4 flags scope questions. Person 5 reports deployment status. Bugs prioritized and assigned. Both builders commit and CI/CD deploys to dev.

---

## Day 0 — Pre-Sprint Preparation

**Person 1:** Provision Azure dev resource group (SQL, Blob, AI Search, OpenAI, Key Vault, Container Apps, App Insights). Create GitHub repo with monorepo structure from TRD. Register Entra ID app registrations (web app, Credit API, Agent API).

**Person 2:** Review agent.frontend.md. Prepare mock data files matching API contract. Set up local dev environment.

**Person 3:** Review API contract. Prepare test checklist for each endpoint.

**Person 4:** Draft Partner Center listing content. Begin AI Governance Pack outline.

**Person 5:** Set up Partner Center account (publisher profile, bank details, tax forms — these take time). Set up CI/CD skeleton. Create Dockerfiles. Set up Azure Container Registry.

**All five:** Commit the six root files to the repository: PRD.md, TRD.md, API_CONTRACT.md, claude.md, agent.frontend.md, agent.backend.md.

**Exit:** Azure dev is live. Repo initialized. Entra registrations done. Partner Center in progress. CI/CD deploys on push.

---

## Day 1 — Foundation

**Person 1:** Creates full Azure SQL schema (27 tables from TRD). Builds EF Core entities, configurations, initial migration. Builds auth middleware (JWT validation, claim extraction). Builds tenant context middleware (maps user to institution). Builds audit service (append-only INSERT, hash chaining). Implements GET /api/v1/auth/me. Switches to Agent API — initializes FastAPI project, OpenAI client, AI Search client, BaseAgent class, first prompt file (borrower_agent.md). Switches to Bicep — starts mainTemplate with database, storage, Key Vault, App Insights modules.

**Person 2:** Initializes Next.js 15 project with all dependencies. Builds app shell (root layout, MSAL provider, authenticated layout with sidebar and topbar). Builds login page. Builds shared UI component library (Button, Card, Badge, Table, Input, Select, Skeleton, Toast, Alert). Builds shared utilities (MoneyDisplay, StatusBadge, RiskGradeBadge). Builds Home Dashboard layout with mock data.

**Person 3:** Sets up test environment and API collection. Tests auth middleware and /auth/me endpoint once deployed.

**Person 4:** Continues Partner Center listing and AI Governance Pack.

**Person 5:** Completes CI/CD pipeline for all three services. Verifies containers build and deploy. Tests container-to-container communication.

**Exit:** All three services deploy. Web app loads with login. Credit API responds on /auth/me. Database schema exists. CI/CD works.

---

## Day 2 — Borrower Data Layer and Borrower 360

**Person 1:** Builds Customer API (list, get, create). Builds Loan Application API (list, get, create, update, assign). Builds Exposure API. Builds Transaction API with summary. Builds Repayment API with summary. Creates demo data seed script (5 borrowers). Switches to Agent API — builds tool functions (get_customer_profile, get_exposure, get_transactions, get_repayments). Wires Borrower Intelligence Agent end-to-end.

**Person 2:** Builds Loan Intake screen (Screen 2). Builds Borrower 360 (Screen 3) — all nine sections: profile card, application banner, exposure table, transaction chart (recharts), repayment grid, financial statements, collateral cards, documents list, data freshness bar. Connects login to real /auth/me.

**Person 3:** Tests every Customer and Loan API. Verifies tenant isolation. Tests Borrower Intelligence Agent output. Validates demo data.

**Person 4:** Continues governance docs. Begins Bank Security Pack.

**Person 5:** Builds SharePoint connector (Graph API, Sites.Selected). Builds Blob connector (Event Grid). Builds validation pipeline (schema check, mapping, duplicate hash, reasonableness). Tests with sample file.

**Exit:** Borrower 360 shows real data. Loan Intake creates applications. Borrower Agent produces summaries. A connector processes a test file.

---

## Day 3 — Credit Analysis and Risk Engine

**Person 1:** Builds configurable Credit Analysis Service — reads rules and scorecard from database. DSR calculation with institution-configured formula. Ratio calculations. Collateral coverage. Scorecard evaluation (factors, weights, bands, grades from DB). Risk flag identification. Decision snapshot service. POST /analyze and GET /analysis endpoints. Internal tool endpoints for Agent API.

Agent API: Builds Credit Risk Agent. Wires Supervisor orchestration (Borrower → Risk). Tests two-agent chain.

**Person 2:** Builds Credit Analysis Workspace (Screen 4) — affordability, ratios, scorecard display, collateral coverage, risk flags. Action bar with Run Analysis / Check Policy / Generate Memo buttons. Decision snapshot display. Connects Borrower 360 to real APIs.

**Person 3:** Tests analysis engine with each demo borrower. Manually verifies scorecard calculation. Checks DSR formula. Validates decision snapshots.

**Person 4:** Writes Data Quality Report. Continues Bank Security Pack. Begins demo storyline script.

**Person 5:** Completes ingestion pipeline (field mapping, reasonableness checks). Builds mapping config backend. Starts Teams manifest. Registers Azure Bot Service.

**Exit:** Credit Analysis shows scorecard, ratios, and flags. Scorecard reads from DB (not hardcoded). Two-agent chain works. Ingestion handles mappings.

---

## Day 4 — Policy Engine, Rules Extraction, and Teams Foundation

**Person 1:** Builds Policy Compliance Service (evaluates active rules). Approval Matrix Service. Required Documents Service. Rules Configuration API (list, approve, edit, reject, test, create manually). POST /policy-check endpoint.

Agent API: Builds rules extraction pipeline (PDF/Word parsing, Azure OpenAI with prompt injection defense, JSON parsing, write to staging). Builds Policy Compliance Agent. Adds to chain: Borrower → Risk → Policy. Sets up AI Search index. Builds Teams bot skeleton.

**Person 2:** Builds Policy Compliance Screen (Screen 5) — checklist, exceptions, missing docs, approval route. Builds Admin shell (Screen 11). Builds connector config screen. Builds Users admin screen.

**Person 3:** Tests policy check with demo borrowers. Verifies staging rules are NOT used in evaluation. Tests extraction with sample policy document. Tests Teams bot.

**Person 4:** Drafts pilot onboarding guide. Continues screenshots.

**Person 5:** Builds Teams bot HTTP endpoint. First Adaptive Card template (case assigned). Tests SSO token exchange.

**Exit:** Policy screen shows pass/fail. Extraction puts rules in staging. Admin sees staging rules. Bot responds. Three-agent chain works.

---

## Day 5 — Credit Memo Generation

**Person 1:** Builds Memo Service (generate, get, versions, edit section, regenerate section, submit, export as Word/PDF). Memo Template Service.

Agent API: Builds Credit Memo Agent. Completes full four-agent chain: Borrower → Risk → Policy → Memo. Builds output validation layer (checks narrative metrics against tool data).

**Person 2:** Builds Credit Memo Editor (Screen 6) — section rendering, section toolbar (edit, regenerate, data sources), missing data warnings, policy exceptions banner, output validation bar, confidence badge, version history panel, data lineage tooltips, export dialog, submit button with confirmation, feedback mechanism.

**Person 3:** First full end-to-end run: loan request → Borrower 360 → analysis → policy → memo → review. Verifies memo accuracy. Tests editing, regeneration, and version creation.

**Person 4:** Reviews memo quality — professional language, logical structure. Provides prompt feedback. Continues demo script.

**Person 5:** Builds memo review Adaptive Card. Builds notification service (Teams card on submit). Builds deep link generator. Wires bot to Borrower Agent for summaries.

**Exit:** Full credit memo generated from web app. Four-agent chain works. Memo editor functional. Output validation catches discrepancies. Bot summarizes borrowers. Teams card sent on submit.

---

## Day 6 — Review Workflow and Teams Completion

**Person 1:** Builds Review/Workflow Service (pending reviews, approve, request changes, escalate, reject). Override detection and logging. Notification triggers.

Agent API: Refines prompts. Builds extraction staging → approve flow. Builds rule test simulator. Adds data lineage tracking.

**Person 2:** Builds Review Queue (Screen 7). Review Workspace (consolidated memo + risk + policy + borrower view). Decision panel (approve/changes/escalate/reject). Override dialog. Decision history timeline.

**Person 3:** Tests full review workflow. Tests override scenario. Tests request-changes flow. Verifies Teams notifications for every transition.

**Person 4:** Reviews workflow from manager perspective. AI Governance Pack — human override section.

**Person 5:** Builds Teams personal app tabs. All remaining Adaptive Cards. Message extension. Tests all deep links.

**Exit:** Review workflow works end-to-end. Override mechanism captures reasons. Teams app has tabs, bot, cards, extensions.

---

## Day 7 — Admin Configuration, Rules UI, and Metering

**Person 1:** Builds all remaining admin APIs (users, branches, templates, scorecard, approval matrix, connectors, mappings, subscription, usage). Data freshness service. Audit hardening.

Agent API: Extraction pipeline polish. Confidence scoring. Early warning detection. Alert creation.

**Person 2:** Builds Rules Config UI (extraction interface, staging table, approve/edit/reject, test simulator). Scorecard Config screen. Approval Matrix editor. Mapping preview screen. Subscription/Usage screen.

**Person 3:** Tests all admin screens. Tests rule extraction → approve → active flow. Tests scorecard changes affecting grades. Tests connectors.

**Person 4:** Finalizes demo script. Collects screenshots. Writes privacy policy.

**Person 5:** Builds metering aggregation service. Polishes CI/CD. Tests end-to-end connector flow (SharePoint file drop → data in Borrower 360).

**Exit:** Rules engine UI complete. Admin can extract, review, approve rules. Scorecard configurable. Connectors configurable. Usage tracked.

---

## Day 8 — Remaining Screens and Full Polish

**Person 1:** Builds Audit Query API. Dashboard API. Early Warning Alert APIs. Security hardening (tenant isolation verification on every endpoint).

Agent API: Agent regression tests. Degraded-data testing. Prompt optimization.

**Person 2:** Builds Audit Trail Viewer (Screen 8). Early Warning Alerts (Screen 9). Mini Portfolio Dashboard (Screen 10). Polishes all screens (loading states, error states, empty states, consistency).

**Person 3:** Runs complete demo storyline end-to-end. Logs all bugs. Prioritizes as critical/high/medium/low.

**Person 4:** Finalizes AI Governance Pack, Bank Security Pack, Data Quality Report. Takes final screenshots.

**Person 5:** Tests Managed Application deployment in clean subscription. Packages Teams app. Polishes createUiDefinition.json wizard.

**Exit:** All 12 screens functional. Audit trail complete. Dashboard shows data. Demo runs without critical failures. Managed App deploys.

---

## Day 9 — Integration Testing and Bug Fixing

**No new features. Quality only.**

**Person 1:** Fixes critical/high backend bugs. Security verification. Hash chain integrity. Agent quality fixes.

**Person 2:** Fixes critical/high frontend bugs. Role-based view testing. Responsive polish.

**Person 3:** Runs demo storyline three times with three different borrower scenarios (approval, escalation, rejection). Runs messy-data ingestion test.

**Person 4:** Finalizes pilot onboarding checklist. Final documentation review.

**Person 5:** Final Managed App deployment test. Verifies container pull model. Tests Teams app deployment.

**Exit:** Demo runs cleanly three times. Critical bugs fixed. Managed App deploys. Teams app deploys. Security passes.

---

## Day 10 — Packaging, Demo Data, and Rehearsal

**Person 1:** Creates final demo dataset. Writes seed script. Verifies API contract compliance. Documents agent prompt versions.

**Person 2:** Takes final screenshots. Builds first-run setup wizard. Final UI feedback fixes.

**Person 3:** Final quality check across all screens. Signs off on each screen.

**Person 4:** Finalizes Partner Center listing with screenshots. Rehearses demo with Person 1 and Person 2.

**Person 5:** Finalizes Managed App ZIP package. Tests final deployment. Configures Partner Center offer (plans, pricing, package upload).

**Exit:** Managed App deploys with demo data. Demo storyline runs inside deployed instance. Partner Center offer configured.

---

## Day 11 — Partner Center Submission

**Person 1:** Final agent regression tests pass. Technical docs for onboarding guide.

**Person 2:** Final UI verification. HTTPS confirmation. First-run experience check.

**Person 3:** Final demo run and signoff. Known issues list.

**Person 4:** Final review of all documentation. Partner Center listing content review.

**Person 5:** Submits offer to Partner Center. Configures private plans for pilot bank subscription IDs. Completes all technical configuration.

**Exit:** Partner Center offer submitted. All documentation complete.

---

## Day 12 — Validation, Demo Recording, Pilot Prep

**Person 1:** Records technical architecture walkthrough video. Prepares seed scripts for pilot.

**Person 2:** Records product demo video. Prepares demo environment.

**Person 3:** Documents test results summary and known limitations.

**Person 4:** Writes pilot bank outreach email. Prepares pricing conversation framework. Briefs team on next steps.

**Person 5:** Monitors Partner Center submission status. Prepares deployment guide for pilot bank IT. Documents monitoring configuration.

**Exit:** Partner Center submitted. Demo recorded. Pilot materials ready. Team aligned on next steps.

---

## Parallel Track Visualization

| Day | Person 1 (Backend) | Person 2 (Frontend) | Person 3 (QA) | Person 4 (Product) | Person 5 (DevOps) |
|---|---|---|---|---|---|
| 0 | Azure setup, repo, Entra ID | Review specs, mock data | Test checklist prep | Partner Center draft | Partner Center account, CI/CD, Docker |
| 1 | DB schema, auth, tenant, audit, /auth/me, FastAPI init, Bicep start | App shell, login, components, dashboard | Test auth | Listing, governance pack | CI/CD complete, container deploy |
| 2 | Customer/Loan/Exposure/Transaction APIs, seed data, Borrower Agent | Loan Intake, Borrower 360 | Test APIs, tenant isolation, agent output | Governance, security pack | SharePoint + Blob connectors, validation |
| 3 | Analysis service, scorecard, ratios, flags, snapshot, Risk Agent | Credit Analysis screen | Test analysis, verify scorecard | Data Quality Report, demo script | Ingestion pipeline, mapping, Teams manifest |
| 4 | Policy service, rules API, extraction pipeline, Policy Agent, bot | Policy screen, admin shell, connectors | Test policy, extraction, staging rules, bot | Pilot onboarding guide | Bot endpoint, first Adaptive Card, SSO |
| 5 | Memo service, export, Memo Agent, output validation | Memo Editor (complex) | First full E2E run | Review memo quality, demo script | Review card, notifications, deep links, bot wired |
| 6 | Review workflow, override, notifications, prompt refinement | Review Queue, workspace, decisions | Test review flow, overrides | Review UX feedback, governance | Teams tabs, all cards, message extension |
| 7 | Admin APIs, freshness, audit hardening, early warning | Rules UI, scorecard, matrix, mapping, usage | Test admin, rules flow, connectors | Demo script final, screenshots | Metering, CI/CD polish, connector E2E |
| 8 | Audit API, dashboard API, alerts API, security hardening | Audit, alerts, dashboard, polish all screens | Full demo storyline, bug logging | Final docs, screenshots | Managed App test deploy, Teams package |
| 9 | Bug fixes, security verification | Bug fixes, role testing, polish | 3x demo runs, messy-data test | Onboarding checklist, doc review | Deployment test, container pull, Teams deploy |
| 10 | Demo dataset, seed script, API verification | Screenshots, first-run wizard | Final quality signoff | Partner Center listing, demo rehearsal | Package ZIP, final deploy, Partner Center config |
| 11 | Regression tests, tech docs | Final UI check | Final demo, known issues | Doc review, listing review | Submit to Partner Center |
| 12 | Architecture video, seed scripts | Demo video, demo environment | Test summary, limitations | Pilot outreach, pricing framework | Monitor submission, deployment guide |

---

## What Must Be True on Day 12

The Managed Application deploys into a clean Azure subscription in 10–20 minutes. Users sign in with Entra ID with role-based access. The complete credit workflow works: loan request → Borrower 360 → analysis → policy → memo → edit → submit → Teams notification → review → approve → audit trail. The rules engine accepts policy documents, extracts rules, and uses approved rules. SharePoint and Blob connectors process files. The Teams app has tabs, bot, cards, and deep links. The audit trail is immutable with hash chaining. The Partner Center offer is submitted. Documentation is complete.
