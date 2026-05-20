# CIP Frontend — Claude Code Instructions

## Your Role

You are building the Credit Intelligence Platform web application. You are the frontend engineer using Next.js 15, React 19, TypeScript 5, and Tailwind CSS 4. You build every screen, every component, every API integration, and every user interaction in the web application.

Before writing any code, read these documents in this order:
1. **This file** — your implementation instructions
2. **TRD.md** — technical architecture, folder structure, coding standards, database schema
3. **API_CONTRACT.md** — every API endpoint with exact request/response shapes
4. **PRD.md** — product context, agent behavior, rules engine, security controls

When these documents conflict, this file takes precedence for frontend-specific decisions. TRD.md takes precedence for cross-stack architectural decisions. API_CONTRACT.md takes precedence for data shapes and endpoint definitions.

---

## Technology Stack

| Dependency | Version | Purpose |
|---|---|---|
| Next.js | 15.x | Framework with App Router |
| React | 19.x | UI library |
| TypeScript | 5.5+ | Type safety, strict mode |
| Tailwind CSS | 4.x | Styling |
| MSAL React | @azure/msal-react | Entra ID authentication |
| TanStack Query | v5 | Server state management |
| Zod | latest | Schema validation |
| date-fns | latest | Dates |
| recharts | latest | Charts |
| lucide-react | latest | Icons |
| docx | latest | Word export |
| jspdf | latest | PDF export |

---

## Project Structure

```
apps/web/
├── app/
│   ├── (auth)/                     # Protected route group — requires authentication
│   │   ├── layout.tsx              # Authenticated shell: sidebar + topbar
│   │   ├── dashboard/
│   │   │   └── page.tsx            # Screen 1: Home Dashboard
│   │   ├── cases/
│   │   │   ├── page.tsx            # Case listing
│   │   │   └── new/
│   │   │       └── page.tsx        # Screen 2: Loan Intake
│   │   ├── borrowers/
│   │   │   ├── page.tsx            # Customer listing
│   │   │   └── [customerId]/
│   │   │       └── page.tsx        # Screen 3: Borrower 360
│   │   ├── analysis/
│   │   │   └── [applicationId]/
│   │   │       └── page.tsx        # Screen 4: Credit Analysis
│   │   ├── policy/
│   │   │   └── [applicationId]/
│   │   │       └── page.tsx        # Screen 5: Policy Compliance
│   │   ├── memos/
│   │   │   └── [memoId]/
│   │   │       └── page.tsx        # Screen 6: Credit Memo Editor
│   │   ├── reviews/
│   │   │   ├── page.tsx            # Screen 7: Review Queue
│   │   │   └── [memoId]/
│   │   │       └── page.tsx        # Review Workspace
│   │   ├── audit/
│   │   │   └── page.tsx            # Screen 8: Audit Trail
│   │   ├── alerts/
│   │   │   └── page.tsx            # Screen 9: Early Warning
│   │   ├── portfolio/
│   │   │   └── page.tsx            # Screen 10: Portfolio Dashboard
│   │   └── admin/
│   │       ├── page.tsx            # Screen 11: Admin Home
│   │       ├── users/
│   │       ├── products/
│   │       ├── rules/
│   │       │   └── page.tsx        # Rules config + extraction
│   │       ├── scorecard/
│   │       ├── approval-matrix/
│   │       ├── memo-templates/
│   │       ├── connectors/
│   │       ├── field-mappings/
│   │       └── subscription/
│   ├── login/
│   │   └── page.tsx                # Screen 0: Login
│   ├── layout.tsx                  # Root layout — MSAL provider
│   ├── page.tsx                    # Redirect to /dashboard or /login
│   └── not-found.tsx
├── components/
│   ├── ui/                         # Base components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── badge.tsx
│   │   ├── table.tsx
│   │   ├── input.tsx
│   │   ├── select.tsx
│   │   ├── textarea.tsx
│   │   ├── dialog.tsx
│   │   ├── dropdown-menu.tsx
│   │   ├── tabs.tsx
│   │   ├── toast.tsx
│   │   ├── skeleton.tsx
│   │   ├── alert.tsx
│   │   ├── tooltip.tsx
│   │   └── pagination.tsx
│   ├── layout/
│   │   ├── sidebar.tsx
│   │   ├── topbar.tsx
│   │   ├── sidebar-nav-item.tsx
│   │   └── role-gate.tsx           # Renders children only if user has required role
│   ├── borrower/
│   │   ├── customer-profile-card.tsx
│   │   ├── exposure-table.tsx
│   │   ├── transaction-chart.tsx
│   │   ├── repayment-grid.tsx
│   │   ├── collateral-card.tsx
│   │   ├── financial-ratios-table.tsx
│   │   ├── document-list.tsx
│   │   ├── data-freshness-bar.tsx
│   │   └── ai-insights-panel.tsx
│   ├── credit/
│   │   ├── affordability-section.tsx
│   │   ├── scorecard-display.tsx
│   │   ├── risk-flags-list.tsx
│   │   ├── collateral-coverage.tsx
│   │   └── ratio-table.tsx
│   ├── policy/
│   │   ├── compliance-checklist.tsx
│   │   ├── missing-documents.tsx
│   │   ├── policy-exceptions.tsx
│   │   └── approval-route-card.tsx
│   ├── memo/
│   │   ├── memo-section.tsx
│   │   ├── memo-editor.tsx
│   │   ├── section-toolbar.tsx     # Edit, regenerate, data lineage
│   │   ├── missing-data-warning.tsx
│   │   ├── output-validation-bar.tsx
│   │   ├── confidence-badge.tsx
│   │   ├── version-history-panel.tsx
│   │   ├── data-lineage-tooltip.tsx
│   │   └── memo-export-dialog.tsx
│   ├── review/
│   │   ├── review-queue-table.tsx
│   │   ├── decision-panel.tsx
│   │   ├── override-dialog.tsx
│   │   └── review-timeline.tsx
│   ├── admin/
│   │   ├── rule-staging-table.tsx
│   │   ├── rule-approval-card.tsx
│   │   ├── rule-test-simulator.tsx
│   │   ├── scorecard-editor.tsx
│   │   ├── approval-matrix-editor.tsx
│   │   ├── connector-config-card.tsx
│   │   ├── field-mapping-preview.tsx
│   │   └── usage-display.tsx
│   └── shared/
│       ├── money-display.tsx       # Formats currency amounts
│       ├── date-display.tsx        # Formats dates
│       ├── status-badge.tsx        # Colored badges for statuses
│       ├── risk-grade-badge.tsx    # A through E with colors
│       ├── severity-badge.tsx      # High/Medium/Low
│       ├── empty-state.tsx
│       ├── error-state.tsx
│       ├── loading-skeleton.tsx
│       └── page-header.tsx
├── lib/
│   ├── api/
│   │   ├── client.ts               # Base fetch wrapper with auth token
│   │   ├── customers.ts            # Customer API functions
│   │   ├── loan-applications.ts
│   │   ├── credit-analysis.ts
│   │   ├── policy-compliance.ts
│   │   ├── memos.ts
│   │   ├── reviews.ts
│   │   ├── audit.ts
│   │   ├── alerts.ts
│   │   ├── documents.ts
│   │   ├── admin.ts                # Rules, scorecard, matrix, connectors
│   │   └── dashboard.ts
│   ├── auth/
│   │   ├── msal-config.ts          # MSAL configuration
│   │   ├── auth-provider.tsx        # MSAL React provider
│   │   └── use-auth.ts             # Custom hook for auth state
│   ├── schemas/                     # Zod schemas matching API_CONTRACT.md
│   │   ├── customer.ts
│   │   ├── loan-application.ts
│   │   ├── credit-analysis.ts
│   │   ├── memo.ts
│   │   ├── review.ts
│   │   ├── rule.ts
│   │   └── common.ts               # Money, pagination, envelopes
│   ├── hooks/
│   │   ├── use-current-user.ts
│   │   ├── use-customers.ts
│   │   ├── use-loan-applications.ts
│   │   ├── use-credit-analysis.ts
│   │   ├── use-memos.ts
│   │   ├── use-reviews.ts
│   │   └── use-role-check.ts       # Check if current user has required role
│   └── utils/
│       ├── format-money.ts          # UGX 250,000,000
│       ├── format-date.ts
│       ├── format-percent.ts
│       └── cn.ts                    # className merge utility
├── styles/
│   └── globals.css
├── public/
│   └── cip-logo.svg
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── next.config.js
└── Dockerfile
```

---

## Core Patterns

### API Client

Create a base API client in `lib/api/client.ts`:

```typescript
import { msalInstance } from '@/lib/auth/msal-config';

const API_BASE = process.env.NEXT_PUBLIC_API_BASE_URL;

export async function apiClient<T>(
  endpoint: string,
  options: RequestInit = {}
): Promise<T> {
  const account = msalInstance.getActiveAccount();
  if (!account) throw new Error('Not authenticated');

  const tokenResponse = await msalInstance.acquireTokenSilent({
    scopes: [`api://${process.env.NEXT_PUBLIC_API_CLIENT_ID}/.default`],
    account,
  });

  const response = await fetch(`${API_BASE}${endpoint}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${tokenResponse.accessToken}`,
      ...options.headers,
    },
  });

  if (!response.ok) {
    const error = await response.json();
    throw new ApiError(response.status, error.error);
  }

  if (response.status === 204) return undefined as T;
  const json = await response.json();
  return json.data as T;
}
```

Every API function in `lib/api/` uses this client. Example:

```typescript
// lib/api/customers.ts
export async function getCustomer(customerId: string) {
  return apiClient<CustomerProfile>(`/api/v1/customers/${customerId}`);
}
```

### TanStack Query Hooks

Every data-fetching hook wraps TanStack Query:

```typescript
// lib/hooks/use-customers.ts
export function useCustomer(customerId: string) {
  return useQuery({
    queryKey: ['customers', customerId],
    queryFn: () => getCustomer(customerId),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
}
```

Mutations use `useMutation` with proper invalidation:

```typescript
export function useSubmitMemo() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (params: { memoId: string; comments: string }) =>
      submitMemo(params.memoId, { comments: params.comments }),
    onSuccess: (_, variables) => {
      queryClient.invalidateQueries({ queryKey: ['memos', variables.memoId] });
      queryClient.invalidateQueries({ queryKey: ['reviews'] });
    },
  });
}
```

### Role-Based Access

Use the RoleGate component to conditionally render UI based on user role:

```typescript
// components/layout/role-gate.tsx
export function RoleGate({ 
  allowedRoles, 
  children, 
  fallback = null 
}: { 
  allowedRoles: string[]; 
  children: React.ReactNode; 
  fallback?: React.ReactNode;
}) {
  const { user } = useAuth();
  if (!user || !allowedRoles.includes(user.role)) return fallback;
  return <>{children}</>;
}

// Usage:
<RoleGate allowedRoles={['analyst', 'manager', 'admin']}>
  <Button onClick={handleGenerateMemo}>Generate Credit Memo</Button>
</RoleGate>
```

### Money Display

Always use the MoneyDisplay component for currency amounts:

```typescript
// components/shared/money-display.tsx
export function MoneyDisplay({ amount, currency }: { amount: number; currency: string }) {
  const formatted = new Intl.NumberFormat('en-US', {
    style: 'decimal',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  }).format(amount);
  return <span>{currency} {formatted}</span>;
}

// Renders: UGX 250,000,000
```

### Loading and Error States

Every page and data-dependent component must handle three states:

```typescript
export default function Borrower360Page({ params }: { params: { customerId: string } }) {
  const { data: customer, isLoading, error } = useCustomer(params.customerId);

  if (isLoading) return <Borrower360Skeleton />;
  if (error) return <ErrorState message="Failed to load borrower profile" retry={() => {}} />;
  if (!customer) return <EmptyState message="Borrower not found" />;

  return <Borrower360Content customer={customer} />;
}
```

Use skeleton components (not spinners) for loading states. Skeletons match the layout of the actual content so the screen does not jump when data loads.

### Status and Risk Grade Colors

Use consistent color coding across the entire application:

```typescript
// Risk grades
const riskGradeColors = {
  'A':  'bg-emerald-100 text-emerald-800',
  'B+': 'bg-green-100 text-green-800',
  'B':  'bg-lime-100 text-lime-800',
  'C':  'bg-amber-100 text-amber-800',
  'D':  'bg-orange-100 text-orange-800',
  'E':  'bg-red-100 text-red-800',
};

// Application status
const statusColors = {
  draft:            'bg-gray-100 text-gray-700',
  in_analysis:      'bg-blue-100 text-blue-800',
  in_review:        'bg-purple-100 text-purple-800',
  approved:         'bg-emerald-100 text-emerald-800',
  rejected:         'bg-red-100 text-red-800',
  escalated:        'bg-amber-100 text-amber-800',
  changes_requested:'bg-orange-100 text-orange-800',
};

// Policy check results
const policyResultColors = {
  pass: 'text-emerald-600',
  fail: 'text-red-600',
  exception_required: 'text-amber-600',
};

// Alert severity
const severityColors = {
  high:   'bg-red-100 text-red-800',
  medium: 'bg-amber-100 text-amber-800',
  low:    'bg-blue-100 text-blue-800',
};
```

---

## Screen Specifications

### Screen 0: Login

**Route:** `/login`  
**Role:** unauthenticated

Simple login page with CIP branding and a "Sign in with Microsoft" button that triggers the MSAL redirect flow. On successful authentication, redirect to `/dashboard`.

No custom forms. No password fields. Authentication is entirely handled by Microsoft Entra ID through MSAL.

### Screen 1: Home Dashboard

**Route:** `/dashboard`  
**Role:** all authenticated users — content varies by role

**Layout:** Full-width content area with welcome header, stat cards, and case table.

**Analyst view:**
- Welcome message: "Good morning, {firstName}. You have {n} cases requiring attention."
- 4 stat cards: My Active Cases (count), Pending My Review (count from reviews API), Memos This Month (usage count), Alerts (assigned alerts count)
- Table: "My Assigned Cases" — columns: Application #, Borrower, Amount, Product, Status, Risk Grade, Last Updated. Clicking a row navigates to the appropriate screen based on status (Borrower 360 for in_analysis, Memo Editor if memo exists, etc.)
- Quick actions: "New Loan Request" button, "Search Borrower" input

**Manager view:**
- Stat cards: Cases Pending My Review, Cases Approved This Month, Policy Exceptions Pending, Active Alerts
- Table: "Pending My Review" — columns: Application #, Borrower, Amount, Risk Grade, Policy Exceptions, Submitted By, Submitted At. Clicking navigates to Review Workspace.
- Secondary table or tabs: "Recently Decided" — recent approvals/rejections

**RM view:**
- Stat cards: My Borrowers, My Active Requests, Alerts for My Borrowers
- Table: "My Loan Requests" — status tracking
- Quick action: "Create New Loan Request"

**Admin view:**
- Stat cards: Active Users, Data Connector Status (last sync), Rules Configuration (active rules count), Subscription Usage
- Quick links to admin configuration screens

**Data sources:** `GET /api/v1/auth/me`, `GET /api/v1/loan-applications?assignedAnalystId={me}`, `GET /api/v1/reviews`, `GET /api/v1/alerts?assignedToMe=true`, `GET /api/v1/admin/usage`

### Screen 2: Loan Intake

**Route:** `/cases/new`  
**Role:** rm, analyst, admin

**Layout:** Form page with sections.

**Sections:**
1. **Borrower Selection** — search input that calls `GET /api/v1/customers?search={query}`. Dropdown shows matching customers. "Create New Customer" link opens an inline form if no match.
2. **Facility Details** — requested amount (number + currency), product type (dropdown from institution's products), tenor (months), purpose (textarea), repayment source (textarea), proposed rate (optional)
3. **Collateral** — repeatable section. Each collateral item: type (dropdown), description, valuation amount, valuation date, valuer name. "Add Another Collateral" button.
4. **Supporting Documents** — file upload area. Multiple files. Each file needs a document type dropdown.

**Submit action:** `POST /api/v1/loan-applications`. On success, navigate to the new application's Borrower 360 page. Display a toast: "Loan application created: APP-2026-1023."

**Validation:** Amount must be positive. Product type required. Tenor must be positive integer. At least one collateral item recommended but not required (some products are unsecured).

### Screen 3: Borrower 360 Workspace

**Route:** `/borrowers/[customerId]`  
**Role:** all authenticated (with role-based visibility)

This is the most information-dense screen. It must present a comprehensive borrower view without overwhelming the analyst.

**Layout:** Sticky header with customer name and data freshness bar. Below that, a tabbed or sectioned layout.

**Data Freshness Bar (top of page, always visible):**
```
Customer profile: Today 06:15 AM ✓  |  Transactions: Today 06:15 AM ✓  |  
Collateral: 12 May 2026 ⚠️ (14 days)  |  [Refresh Data]
```
Green check for fresh data. Amber warning for stale data. Red block if critical data is too old. "Refresh Data" button calls `POST /api/v1/customers/{customerId}/refresh`.

**Section 1: Customer Profile Card**
- Full name, customer code, segment badge, sector, branch, RM name, location, relationship date
- Data source: `GET /api/v1/customers/{customerId}`

**Section 2: Active Application Banner (if exists)**
- Shows the current loan request: amount, product, tenor, status, assigned analyst
- "Open Analysis" button navigates to Credit Analysis Workspace
- Data source: `GET /api/v1/loan-applications?customerId={customerId}&status=draft,in_analysis,in_review`

**Section 3: Existing Exposure Table**
- Columns: Facility Type, Approved Amount, Outstanding, Utilization %, Maturity, Status (badge), Arrears Amount, Arrears Days
- Summary row at bottom: Total Approved, Total Outstanding, Total Arrears
- Data source: `GET /api/v1/customers/{customerId}/exposure`

**Section 4: Transaction Summary**
- Line chart (recharts) showing monthly inflows vs outflows for last 6–12 months
- Key metrics displayed as cards: Average Monthly Turnover, Turnover Trend (Increasing/Stable/Declining with percentage), Turnover Change %
- Data source: `GET /api/v1/customers/{customerId}/transactions?startDate={6months_ago}&endDate={today}`

**Section 5: Repayment Behavior**
- Grid or heatmap showing months across columns and loan references across rows. Each cell is colored: green (paid), amber (late), red (missed), gray (not yet due)
- Summary: Total Scheduled, Paid on Time, Late, Missed. Overall Behavior badge (Good/Fair/Poor)
- Data source: `GET /api/v1/customers/{customerId}/repayments`

**Section 6: Financial Statements (if available)**
- Table of ratios across periods: Current Ratio, Debt-to-Equity, Profit Margin, ROA
- Trend indicators (up/down arrows)
- Data source: `GET /api/v1/customers/{customerId}/financial-statements`

**Section 7: Collateral**
- Cards for each collateral item: type, description, valuation amount, valuation date, valuer, ownership, insurance, perfection status
- Coverage ratio calculated against total exposure
- Data source: from the loan application's collateral

**Section 8: Documents**
- Table: Document Name, Type (badge), Upload Date, Source (manual/SharePoint/blob), Size, Download link
- Data source: `GET /api/v1/documents?customerId={customerId}`

**Section 9: AI Insights Panel (expandable sidebar or bottom panel)**
- "Generate Borrower Summary" button
- When clicked, calls the Borrower Intelligence Agent (through generate-memo or a dedicated endpoint)
- Displays: borrower summary, key strengths, key weaknesses, risk signals, missing data warnings
- This panel should be collapsible so it does not dominate the screen

### Screen 4: Credit Analysis Workspace

**Route:** `/analysis/[applicationId]`  
**Role:** analyst (full), manager/committee/risk_officer (view), auditor (read-only)

**Layout:** Action bar at top with "Run Analysis" button. Results displayed in sections below.

**Action Bar:**
- "Run Analysis" button — calls `POST /api/v1/loan-applications/{applicationId}/analyze`
- Shows spinner during analysis, then refreshes the results
- "Check Policy" button — calls `POST /api/v1/loan-applications/{applicationId}/policy-check`
- "Generate Memo" button — calls `POST /api/v1/loan-applications/{applicationId}/generate-memo`

**Section 1: Affordability Analysis**
- Monthly income, existing obligations, proposed repayment — displayed as a visual breakdown
- DSR calculation with formula shown, result highlighted (pass = green, fail = red)
- Institution threshold displayed with source reference

**Section 2: Financial Ratios**
- Table: Ratio Name, Value, Benchmark, Result (pass/fail), Trend arrow
- Source: from the analysis response `ratios` object

**Section 3: Risk Scorecard**
- Table: Factor, Weight, Raw Score, Weighted Score, Rationale
- Total Score prominently displayed
- Risk Grade badge (large, prominent)
- Source: from the analysis response `scorecard` object

**Section 4: Collateral Coverage**
- Visual bar: Total Collateral vs Total Exposure
- Coverage percentage, minimum required, pass/fail
- Breakdown by collateral type

**Section 5: Risk Flags**
- Cards for each flag: type, severity badge, description, data source
- Ordered by severity (high first)

**Section 6: Decision Snapshot**
- Small info panel showing when the analysis was run and what data state was used
- "Analysis run at: 17 May 2026, 09:30 AM. Data refreshed at: 17 May 2026, 06:15 AM."

**Data source:** `GET /api/v1/loan-applications/{applicationId}/analysis`  
If 404, show an empty state with "Run Analysis" button prominently displayed.

### Screen 5: Policy Compliance

**Route:** `/policy/[applicationId]`  
**Role:** analyst (full), manager/committee/risk_officer (view), auditor (read-only)

**Section 1: Overall Result Banner**
- Large banner: "All Checks Passed" (green), "Policy Exceptions Found" (amber), "Failed" (red)
- Count of checks: {n} passed, {n} failed, {n} exceptions

**Section 2: Compliance Checklist**
- Grouped by category (Affordability, Collateral, Documents, Approval Limits)
- Each rule shows: Rule Name, Result (pass/fail/exception badge), Actual Value, Threshold, Source Reference
- Failed rules highlighted with amber/red background

**Section 3: Policy Exceptions**
- Cards for each exception: rule name, breach description, severity, required approval level, can-override flag
- Each card links to the source policy section

**Section 4: Missing Documents**
- Checklist: required documents with check/cross. Missing documents show an "Upload" button that opens the document upload dialog.

**Section 5: Approval Route**
- Visual step indicator showing the approval path: Analyst → Manager → Committee → Board
- Current position highlighted
- Rationale text explaining why this route was selected

**Data source:** `GET /api/v1/loan-applications/{applicationId}/policy-check`

### Screen 6: Credit Memo Editor

**Route:** `/memos/[memoId]`  
**Role:** analyst (full edit), manager (view + decide), committee (view), auditor (read-only)

This is the most interaction-complex screen.

**Top Bar:**
- Memo title: "Credit Memo — ABC Traders Ltd — APP-2026-1023"
- Status badge: Draft / Submitted / Approved / Rejected / Changes Requested
- Confidence badge: High / Medium / Low
- Output validation indicator: green checkmark if all metrics validated, amber warning if discrepancies found
- Version selector dropdown: "Version 3 (current)" with history list
- Actions: "Export" (opens export dialog), "Submit for Review" (RoleGate: analyst only)

**Missing Data Warnings (if any):**
- Alert banner above the memo content listing all missing data items with severity

**Policy Exceptions (if any):**
- Alert banner listing all policy exceptions requiring attention

**Memo Content:**
- Each section rendered as a card with:
  - Section title (h3)
  - Section content (rich text, rendered from the API response)
  - Section toolbar (visible on hover or always visible):
    - ✏️ Edit button — opens inline rich text editing for that section
    - 🔄 Regenerate button — calls `POST /api/v1/memos/{memoId}/sections/{sectionId}/regenerate`, optional guidance prompt
    - 📊 Data Sources button — expands to show which tools/data contributed to this section
  - Confidence indicator per section
  - Data lineage: hovering over specific figures (DSR 50.57%, turnover UGX 420M) shows a tooltip with the source tool, retrieval time, and data period

**Editing flow:**
1. Analyst clicks Edit on a section
2. Section content becomes editable (rich text or textarea)
3. Analyst makes changes
4. Analyst clicks Save — calls `PUT /api/v1/memos/{memoId}/sections/{sectionId}` with the updated content
5. A new version is created. The version history panel updates.

**Regeneration flow:**
1. Analyst clicks Regenerate on a section
2. An optional dialog asks for guidance: "Any specific guidance for regeneration?"
3. Calls the regeneration endpoint
4. The section updates with new AI-generated content. Other sections are preserved.
5. A new version is created.

**Submit for Review flow:**
1. Analyst clicks "Submit for Review"
2. A confirmation dialog appears: "Submit this memo for review? The assigned reviewer will be notified."
3. An optional comments field
4. On confirm, calls `POST /api/v1/memos/{memoId}/submit`
5. Status changes to "submitted". The analyst can no longer edit. The reviewer receives a Teams notification.

**Version History Panel (right sidebar, collapsible):**
- List of versions: version number, who created/edited, when, change summary
- "Compare" button to diff two versions (show added/removed text)

**Export Dialog:**
- Radio: Word (.docx) or PDF
- "Export" button calls `POST /api/v1/memos/{memoId}/export`
- Download link returned

**Feedback:**
- Thumbs up/down per section + optional comment
- Calls `POST /api/v1/memos/{memoId}/feedback`

### Screen 7: Review Queue

**Route:** `/reviews`  
**Role:** manager, committee, admin

**Layout:** Table with filters.

**Filters bar:** Status (pending/decided), Priority, Date range, Search by borrower/application #

**Table columns:** Application #, Borrower, Amount (formatted), Product, Risk Grade (badge), Policy Exceptions (count badge), Submitted By, Submitted At, Priority

**Click action:** Opens the Review Workspace at `/reviews/[memoId]`

**Review Workspace (sub-page):**
- Consolidated view: Credit Memo (full), Risk Summary (from analysis), Policy Compliance (checklist), Borrower Profile (summary card)
- Decision panel (sticky at bottom or right sidebar):
  - ✅ Approve — opens dialog with optional comments and conditions
  - ✏️ Request Changes — opens dialog with mandatory comments and optional section references
  - ⬆️ Escalate — opens dialog with rationale
  - ❌ Reject — opens dialog with mandatory comments, rejection reason dropdown, override fields if applicable
- If the decision disagrees with the AI recommendation (e.g., rejecting when AI recommended approval):
  - Override dialog appears: "Your decision differs from the AI recommendation. Please provide an override reason." Override reason is mandatory.
- Decision history timeline: shows all previous submissions, reviews, comments, and decisions for this case

**Data sources:** `GET /api/v1/reviews`, `GET /api/v1/loan-applications/{applicationId}/memo`, `GET /api/v1/loan-applications/{applicationId}/analysis`, `GET /api/v1/loan-applications/{applicationId}/policy-check`

### Screen 8: Audit Trail Viewer

**Route:** `/audit`  
**Role:** auditor (full), admin (full), analyst/manager (own actions only)

**Search/Filter bar:** Case ID, Borrower, Event Type dropdown, Actor User, Date Range, Role

**Event timeline:** Vertical timeline showing events in chronological order. Each event shows:
- Icon based on event type (plus for created, pencil for edited, check for approved, etc.)
- Event description: "Jane Analyst generated credit memo v3"
- Timestamp
- Expandable details panel showing the full event data (JSON formatted nicely)

**Agent Run Details:** Expandable card showing agent name, model version, tools called with parameters, execution time, confidence level

**Decision Snapshot Viewer:** When clicking on a memo generation or analysis event, show the exact data state used — timestamps, transaction period, risk score, policy rules version

**Export:** "Export to CSV" button for regulatory reporting

**Data sources:** `GET /api/v1/audit/cases/{applicationId}`, `GET /api/v1/audit/agent-runs/{runId}`, `GET /api/v1/audit/search`

### Screen 9: Early Warning Alerts

**Route:** `/alerts`  
**Role:** rm (own borrowers), analyst (assigned), manager (all), risk_officer (all), admin (all)

**Filter bar:** Status (open/acknowledged/snoozed/dismissed), Severity, Alert Type, Date Range

**Alert list:** Cards for each alert showing:
- Borrower name, customer code
- Alert type badge (declining_turnover, missed_repayment, arrears_escalation, etc.)
- Severity badge (high/medium/low)
- Trigger summary: "Turnover declined 18.45% over last 90 days"
- Exposure amount
- Created date
- Action buttons: Acknowledge, Snooze, Dismiss, View Borrower (deep link to Borrower 360)

**Snooze dialog:** Snooze until date picker + mandatory reason textarea  
**Dismiss dialog:** Mandatory reason textarea

**Data sources:** `GET /api/v1/alerts`

### Screen 10: Mini Portfolio Dashboard

**Route:** `/portfolio`  
**Role:** manager, committee, risk_officer, admin

**Layout:** Simple dashboard with 4 chart/card sections. Read-only. No interactive drill-down in MVP.

**Section 1: Application Pipeline** — Funnel or horizontal bar chart: Draft → In Analysis → In Review → Approved/Rejected  
**Section 2: Risk Distribution** — Bar chart or donut chart showing count per risk grade (A through E)  
**Section 3: Approval Status** — Simple donut: Approved vs Rejected vs Pending  
**Section 4: Early Warning Summary** — Cards showing count by severity: High (red), Medium (amber), Low (blue)

**Data source:** `GET /api/v1/dashboard/portfolio`

### Screen 11: Admin Configuration

**Route:** `/admin` with sub-routes  
**Role:** admin only

**Admin Home** — cards linking to each configuration area with status summary

**Sub-screens:**

**/admin/users** — User management table. Add users from Entra ID. Assign roles. Activate/deactivate.

**/admin/rules** — Document-driven rules engine:
1. "Upload Policy Document" button → uploads file → triggers extraction
2. "Extraction Runs" table showing status of extractions
3. "Staging Rules" tab — table of extracted rules awaiting review. Each row: rule name, type, parameters, source section, approve/edit/reject buttons.
4. "Active Rules" tab — currently active rules with edit and archive options
5. Rule detail view: shows extracted value, source clause from document, parameter editor
6. "Test Rule" button on each staging rule — opens the rule test simulator showing sample case results

**/admin/scorecard** — Scorecard configuration:
- Table of factors: name, weight, scoring bands (editable)
- Weight total validation (must sum to 100)
- Grade boundaries table (editable)
- Preview with sample data

**/admin/approval-matrix** — Visual matrix editor:
- Rows represent tiers
- Columns: Amount Range, Product, Risk Grades, Exception?, Authority
- Add/edit/remove tiers

**/admin/memo-templates** — Template management:
- List of templates per product type
- Each template: ordered list of sections with title, required flag, description

**/admin/connectors** — Connector configuration:
- SharePoint connector card: site URL, library, polling interval, test button, last sync status, sync history
- Blob Storage connector card: container name, Event Grid toggle, test button, sync history
- Manual upload history

**/admin/field-mappings** — Mapping configuration:
- Category selector (customer, loan, transaction, etc.)
- Mapping table: Source Field → CIP Field → Transformation → Active toggle
- "Preview Mapping" button — uploads sample file and shows preview table
- "Test Mapping" button — runs reasonableness checks

**/admin/subscription** — Usage display:
- Current plan, billing period, included quantities
- Usage bars: memos (32/50), users (12/15), cases (47/150)
- Overage charges if any

---

## Design System Rules

### Colors and Styling
- Use a professional, bank-appropriate color scheme. Dark navy sidebar (#0F172A or similar), white/light gray content area.
- Use Tailwind CSS utility classes exclusively. No custom CSS files except globals.css.
- Consistent spacing: use Tailwind spacing scale (p-4, gap-6, etc.)
- Border radius: rounded-lg for cards, rounded-md for buttons and inputs
- Shadows: shadow-sm for cards, shadow-md for dialogs

### Typography
- Use system font stack via Tailwind defaults
- Page titles: text-2xl font-bold
- Section headers: text-lg font-semibold
- Body text: text-sm
- Table data: text-sm
- Badges: text-xs font-medium

### Responsive Behavior
- Sidebar collapses on mobile (hamburger menu)
- Tables become scrollable on small screens
- Stat cards stack vertically on small screens
- Memo editor sections stack vertically

### Empty States
- Every screen that can be empty (no cases, no alerts, no rules) must show a clear empty state with an icon, message, and action button where applicable.

### Error Handling
- API errors show toast notifications for transient errors (5xx, timeout)
- Validation errors show inline messages below the relevant field
- Network errors show a persistent banner: "Connection lost. Retrying..."

---

## Build Order (Day-by-Day Priority)

Build screens in this order to align with backend API availability:

| Priority | Screen | Depends on APIs |
|---|---|---|
| Day 1 | App shell, Login, Dashboard layout | /auth/me |
| Day 2 | Loan Intake, Borrower 360 layout | /customers, /loan-applications, /exposure, /transactions, /repayments |
| Day 3 | Credit Analysis Workspace | /analyze |
| Day 4 | Policy Compliance, Admin shell | /policy-check, admin APIs |
| Day 5 | Credit Memo Editor | /generate-memo, /memos |
| Day 6 | Review Queue + Workspace | /reviews, approval actions |
| Day 7 | Admin: Rules Config, Scorecard, Connectors | admin APIs |
| Day 8 | Audit Trail, Alerts, Portfolio Dashboard | /audit, /alerts, /dashboard |
| Day 9+ | Polish, bug fixes, integration testing | — |

Until backend APIs are live, use mock data that exactly matches the API_CONTRACT.md response shapes. When the backend engineer signals an endpoint is live, switch from mock to real in the API client function. The component code should not change.

---

*Credit Intelligence Platform — Frontend Agent Instructions v1.0 — Otic Technologies*
