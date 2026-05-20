# Credit Intelligence Platform

## API Contract Document

**Publisher:** Otic Technologies  
**Product:** Credit Intelligence Platform  
**Version:** 1.0  
**Date:** May 2026  
**Classification:** Internal Engineering Reference  
**Audience:** Frontend developers, backend developers, AI agent developers, AI-assisted coding sessions

---

## 1. Purpose

This document defines every API endpoint in the Credit Intelligence Platform. It is the contract between the frontend (Next.js web app), the Credit API (ASP.NET Core), the Agent API (Python FastAPI), and the Teams bot.

The frontend builds against this contract using mock data until the backend endpoints are live. The backend implements these endpoints exactly as specified. When either side discovers a needed change, both sides update this document immediately. No code change deviates from this document without updating it first.

This document is consumed by both human engineers and AI-assisted coding sessions. Every Claude Code session producing API code, frontend API client code, or test code must reference this document.

---

## 2. General Conventions

### 2.1 Base URLs

```
Credit API: https://api.{env}.cip.azure
Agent API:  https://agent.{env}.cip.azure
Teams Bot:  https://agent.{env}.cip.azure/teams (Bot Framework endpoint)
```

Where `{env}` is `dev`, `pilot`, or production institution-specific URL.

### 2.2 Versioning

All endpoints are prefixed with `/api/v1` (Credit API) or `/agent/v1` (Agent API). Breaking changes require a new version prefix.

### 2.3 Authentication

Every request must include a bearer token:

```
Authorization: Bearer {jwt_token}
```

Tokens are JWTs issued by Microsoft Entra ID. The backend validates the token and extracts `oid` (user ID), `tid` (tenant ID), and `roles` claims.

### 2.4 Request Format

- Content-Type: `application/json; charset=utf-8`
- JSON field names use `camelCase`
- Timestamps are ISO 8601 UTC: `2026-05-17T09:30:00.000Z`
- All money fields include both amount and currency: `{"amount": 50000.00, "currency": "KES"}`
- Enums use lowercase snake_case string values: `"in_analysis"`, `"high_risk"`
- IDs are UUIDs as strings: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`

### 2.5 Response Envelope

**Success:**
```json
{
  "data": { /* response payload */ },
  "meta": {
    "requestId": "req_abc123",
    "timestamp": "2026-05-17T09:30:00.000Z"
  }
}
```

**Error:**
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Loan amount must be greater than zero",
    "details": [
      { "field": "requestedAmount", "issue": "must be positive" }
    ]
  },
  "meta": {
    "requestId": "req_abc123",
    "timestamp": "2026-05-17T09:30:00.000Z"
  }
}
```

**Paginated:**
```json
{
  "data": [ /* array of items */ ],
  "meta": {
    "requestId": "req_abc123",
    "timestamp": "2026-05-17T09:30:00.000Z",
    "pagination": {
      "nextCursor": "cursor_xyz789",
      "hasMore": true,
      "limit": 50
    }
  }
}
```

### 2.6 HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK — successful GET, PUT, PATCH |
| 201 | Created — successful POST creating a resource |
| 202 | Accepted — async operation started |
| 204 | No Content — successful DELETE |
| 400 | Bad Request — validation failed |
| 401 | Unauthorized — missing/invalid token |
| 403 | Forbidden — authenticated but lacking permission |
| 404 | Not Found — resource does not exist or belongs to different tenant |
| 409 | Conflict — duplicate or concurrency conflict |
| 422 | Unprocessable Entity — semantic validation failure |
| 429 | Too Many Requests — rate limit exceeded |
| 500 | Internal Server Error |
| 503 | Service Unavailable — downstream service down |

### 2.7 Error Codes

| Code | When Used |
|---|---|
| `VALIDATION_FAILED` | Request body or parameter validation failed |
| `NOT_FOUND` | Resource not found |
| `UNAUTHORIZED` | Authentication required |
| `FORBIDDEN` | Insufficient permissions |
| `CONFLICT` | Duplicate resource or concurrency conflict |
| `MISSING_DATA` | Operation blocked by missing required data |
| `STALE_DATA` | Operation blocked by data older than threshold |
| `POLICY_EXCEPTION` | Policy rule violation requiring exception approval |
| `TENANT_MISMATCH` | Cross-tenant access attempt |
| `AGENT_TIMEOUT` | Agent execution exceeded timeout |
| `AGENT_FAILED` | Agent execution failed |
| `EXTERNAL_SERVICE_ERROR` | Azure OpenAI / Search / Graph error |
| `RATE_LIMIT_EXCEEDED` | Per-user rate limit hit |
| `INTERNAL_ERROR` | Unexpected server error |

---

## 3. Authentication and Identity

### 3.1 Get Current User

```
GET /api/v1/auth/me
```

Returns the authenticated user's profile and institution context.

**Response 200:**
```json
{
  "data": {
    "id": "u_abc123",
    "email": "[email protected]",
    "fullName": "Jane Analyst",
    "role": "analyst",
    "permissions": ["case.create", "case.analyze", "memo.generate", "memo.edit"],
    "branchId": "b_xyz789",
    "institution": {
      "id": "i_abcbank",
      "name": "ABC Bank Limited",
      "country": "UG",
      "baseCurrency": "UGX",
      "planTier": "professional",
      "logoUrl": null
    },
    "lastSignInAt": "2026-05-17T08:15:00Z"
  }
}
```

---

## 4. Institution and Admin

### 4.1 Get Institution

```
GET /api/v1/institution
```

**Role required:** any authenticated user

**Response 200:**
```json
{
  "data": {
    "id": "i_abcbank",
    "name": "ABC Bank Limited",
    "country": "UG",
    "baseCurrency": "UGX",
    "planTier": "professional",
    "subscriptionStatus": "active",
    "entraTenantId": "e1f2g3h4-...",
    "createdAt": "2026-04-01T00:00:00Z"
  }
}
```

### 4.2 Update Institution

```
PUT /api/v1/institution
```

**Role required:** admin

**Request:**
```json
{
  "name": "ABC Bank Limited",
  "country": "UG",
  "baseCurrency": "UGX"
}
```

**Response 200:** updated institution object

### 4.3 List Users

```
GET /api/v1/users?role={role}&branchId={branchId}&isActive={true|false}&cursor={cursor}&limit={limit}
```

**Role required:** admin, manager

**Response 200:**
```json
{
  "data": [
    {
      "id": "u_abc123",
      "email": "[email protected]",
      "fullName": "Jane Analyst",
      "role": "analyst",
      "branchId": "b_xyz789",
      "branchName": "Kampala Road",
      "isActive": true,
      "lastSignInAt": "2026-05-17T08:15:00Z",
      "createdAt": "2026-04-15T00:00:00Z"
    }
  ],
  "meta": { "pagination": { "nextCursor": "...", "hasMore": false, "limit": 50 } }
}
```

### 4.4 Add User

```
POST /api/v1/users
```

**Role required:** admin

**Request:**
```json
{
  "email": "[email protected]",
  "fullName": "John Manager",
  "role": "manager",
  "branchId": "b_xyz789"
}
```

The system maps the email to the bank's Entra ID directory to obtain the `entra_object_id`.

**Response 201:** user object

### 4.5 Update User

```
PUT /api/v1/users/{userId}
```

**Role required:** admin

**Request:**
```json
{
  "role": "manager",
  "branchId": "b_xyz789",
  "isActive": true
}
```

**Response 200:** updated user object

### 4.6 Deactivate User

```
DELETE /api/v1/users/{userId}
```

**Role required:** admin

Soft-deletes the user (sets `isActive = false`). User can no longer sign in.

**Response 204**

### 4.7 List Branches

```
GET /api/v1/branches
```

**Response 200:**
```json
{
  "data": [
    {
      "id": "b_xyz789",
      "name": "Kampala Road",
      "code": "KLA-01",
      "location": "Kampala, Uganda"
    }
  ]
}
```

### 4.8 Create Branch

```
POST /api/v1/branches
```

**Role required:** admin

**Request:**
```json
{
  "name": "Entebbe Road",
  "code": "EBB-01",
  "location": "Entebbe, Uganda"
}
```

**Response 201:** branch object

---

## 5. Customers (Borrowers)

### 5.1 List/Search Customers

```
GET /api/v1/customers?search={query}&segment={segment}&branchId={branchId}&cursor={cursor}&limit={limit}
```

**Response 200:**
```json
{
  "data": [
    {
      "id": "c_xyz123",
      "customerCode": "CUS-10023",
      "fullName": "ABC Traders Ltd",
      "segment": "sme",
      "sector": "Wholesale Trade",
      "branchId": "b_xyz789",
      "branchName": "Kampala Road",
      "relationshipManagerId": "u_rm456",
      "relationshipManagerName": "Sarah Kato",
      "location": "Kampala",
      "lastRefreshAt": "2026-05-17T06:15:00Z"
    }
  ],
  "meta": { "pagination": { ... } }
}
```

### 5.2 Get Customer Profile

```
GET /api/v1/customers/{customerId}
```

**Response 200:**
```json
{
  "data": {
    "id": "c_xyz123",
    "customerCode": "CUS-10023",
    "fullName": "ABC Traders Ltd",
    "segment": "sme",
    "sector": "Wholesale Trade",
    "branchId": "b_xyz789",
    "branchName": "Kampala Road",
    "relationshipManagerId": "u_rm456",
    "relationshipManagerName": "Sarah Kato",
    "location": "Kampala, Uganda",
    "dateOfRelationship": "2021-03-15",
    "dataFreshness": {
      "customerProfile": "2026-05-17T06:15:00Z",
      "transactions": "2026-05-17T06:15:00Z",
      "repaymentHistory": "2026-05-17T06:15:00Z",
      "exposure": "2026-05-17T06:15:00Z",
      "collateral": "2026-05-03T00:00:00Z",
      "financialStatements": "2025-12-31T00:00:00Z"
    },
    "dataSource": "sharepoint"
  }
}
```

### 5.3 Get Customer Exposure

```
GET /api/v1/customers/{customerId}/exposure
```

**Response 200:**
```json
{
  "data": {
    "summary": {
      "totalApproved": { "amount": 80000000, "currency": "UGX" },
      "totalOutstanding": { "amount": 65000000, "currency": "UGX" },
      "totalArrears": { "amount": 0, "currency": "UGX" },
      "overallStatus": "performing"
    },
    "facilities": [
      {
        "id": "f_abc789",
        "facilityType": "Term Loan",
        "approvedAmount": { "amount": 80000000, "currency": "UGX" },
        "outstandingBalance": { "amount": 65000000, "currency": "UGX" },
        "utilizationPercent": 81.25,
        "maturityDate": "2027-08-15",
        "status": "performing",
        "arrearsAmount": { "amount": 0, "currency": "UGX" },
        "arrearsDays": 0,
        "lastRefreshAt": "2026-05-17T06:15:00Z"
      }
    ]
  }
}
```

### 5.4 Get Customer Transactions

```
GET /api/v1/customers/{customerId}/transactions?startDate={date}&endDate={date}&direction={inflow|outflow}&cursor={cursor}&limit={limit}
```

**Response 200:**
```json
{
  "data": {
    "summary": {
      "periodStart": "2025-11-17",
      "periodEnd": "2026-05-17",
      "totalInflows": { "amount": 2520000000, "currency": "UGX" },
      "totalOutflows": { "amount": 2380000000, "currency": "UGX" },
      "averageMonthlyTurnover": { "amount": 420000000, "currency": "UGX" },
      "turnoverTrend": "declining",
      "turnoverChangePercent": -18.5,
      "monthlyBreakdown": [
        {
          "month": "2025-11",
          "inflows": { "amount": 500000000, "currency": "UGX" },
          "outflows": { "amount": 475000000, "currency": "UGX" }
        }
      ]
    },
    "transactions": [
      {
        "id": "t_abc123",
        "transactionDate": "2026-05-15",
        "amount": { "amount": 15000000, "currency": "UGX" },
        "direction": "inflow",
        "description": "Customer deposit",
        "accountReference": "ACCT-001"
      }
    ]
  },
  "meta": { "pagination": { ... } }
}
```

### 5.5 Get Repayment History

```
GET /api/v1/customers/{customerId}/repayments?cursor={cursor}&limit={limit}
```

**Response 200:**
```json
{
  "data": {
    "summary": {
      "totalScheduled": 36,
      "paid": 32,
      "late": 3,
      "missed": 1,
      "longestArrearsDays": 25,
      "currentArrearsDays": 0,
      "overallBehavior": "good"
    },
    "records": [
      {
        "id": "r_xyz789",
        "loanReference": "LN-2024-456",
        "scheduledDate": "2026-05-01",
        "scheduledAmount": { "amount": 2500000, "currency": "UGX" },
        "actualDate": "2026-05-01",
        "actualAmount": { "amount": 2500000, "currency": "UGX" },
        "daysPastDue": 0,
        "status": "paid"
      }
    ]
  },
  "meta": { "pagination": { ... } }
}
```

### 5.6 Get Financial Statements

```
GET /api/v1/customers/{customerId}/financial-statements
```

**Response 200:**
```json
{
  "data": [
    {
      "id": "fs_abc123",
      "periodEndDate": "2025-12-31",
      "currency": "UGX",
      "revenue": 5000000000,
      "netProfit": 450000000,
      "totalAssets": 3200000000,
      "totalLiabilities": 1800000000,
      "currentAssets": 1500000000,
      "currentLiabilities": 900000000,
      "equity": 1400000000,
      "ratios": {
        "currentRatio": 1.67,
        "debtToEquity": 1.29,
        "profitMargin": 9.0,
        "returnOnAssets": 14.06
      },
      "sourceDocumentId": "d_doc456"
    }
  ]
}
```

### 5.7 Trigger Data Refresh

```
POST /api/v1/customers/{customerId}/refresh
```

Triggers re-ingestion from the connected data source (SharePoint or Blob Storage) for this customer.

**Response 202:**
```json
{
  "data": {
    "refreshRunId": "rr_abc123",
    "status": "queued",
    "estimatedCompletionAt": "2026-05-17T09:32:00Z"
  }
}
```

---

## 6. Loan Applications

### 6.1 List Loan Applications

```
GET /api/v1/loan-applications?status={status}&assignedAnalystId={userId}&customerId={customerId}&cursor={cursor}&limit={limit}
```

**Response 200:**
```json
{
  "data": [
    {
      "id": "app_abc123",
      "applicationNumber": "APP-2026-1023",
      "customerId": "c_xyz123",
      "customerName": "ABC Traders Ltd",
      "requestedAmount": { "amount": 250000000, "currency": "UGX" },
      "productType": "SME Term Loan",
      "tenorMonths": 36,
      "status": "in_analysis",
      "assignedAnalystId": "u_abc123",
      "assignedAnalystName": "Jane Analyst",
      "riskGrade": "B+",
      "createdAt": "2026-05-16T14:30:00Z",
      "updatedAt": "2026-05-17T09:00:00Z"
    }
  ],
  "meta": { "pagination": { ... } }
}
```

### 6.2 Get Loan Application

```
GET /api/v1/loan-applications/{applicationId}
```

**Response 200:**
```json
{
  "data": {
    "id": "app_abc123",
    "applicationNumber": "APP-2026-1023",
    "customer": {
      "id": "c_xyz123",
      "fullName": "ABC Traders Ltd",
      "customerCode": "CUS-10023"
    },
    "requestedAmount": { "amount": 250000000, "currency": "UGX" },
    "productType": "SME Term Loan",
    "tenorMonths": 36,
    "purpose": "Working capital for inventory expansion",
    "repaymentSource": "Business cashflow from wholesale trade operations",
    "proposedRate": 0.18,
    "status": "in_analysis",
    "assignedAnalystId": "u_abc123",
    "assignedAnalystName": "Jane Analyst",
    "createdByUserId": "u_rm456",
    "createdByUserName": "Sarah Kato",
    "collateral": [
      {
        "id": "col_xyz789",
        "collateralType": "Commercial Property",
        "description": "3-story commercial building, plot 45, Kampala Road",
        "valuationAmount": { "amount": 350000000, "currency": "UGX" },
        "valuationDate": "2026-05-03",
        "valuerName": "Knight Frank Uganda",
        "ownershipStatus": "verified",
        "insuranceStatus": "current",
        "perfectionStatus": "completed"
      }
    ],
    "createdAt": "2026-05-16T14:30:00Z",
    "updatedAt": "2026-05-17T09:00:00Z"
  }
}
```

### 6.3 Create Loan Application

```
POST /api/v1/loan-applications
```

**Role required:** rm, analyst, admin

**Request:**
```json
{
  "customerId": "c_xyz123",
  "requestedAmount": { "amount": 250000000, "currency": "UGX" },
  "productType": "SME Term Loan",
  "tenorMonths": 36,
  "purpose": "Working capital for inventory expansion",
  "repaymentSource": "Business cashflow from wholesale trade operations",
  "proposedRate": 0.18,
  "collateral": [
    {
      "collateralType": "Commercial Property",
      "description": "3-story commercial building",
      "valuationAmount": { "amount": 350000000, "currency": "UGX" },
      "valuationDate": "2026-05-03",
      "valuerName": "Knight Frank Uganda"
    }
  ]
}
```

**Response 201:** loan application object with auto-assigned `applicationNumber`

### 6.4 Update Loan Application

```
PUT /api/v1/loan-applications/{applicationId}
```

Only allowed when status is `draft` or `in_analysis`.

**Request:** partial update of fields. Same shape as Create minus `customerId`.

**Response 200:** updated application

### 6.5 Assign Application to Analyst

```
POST /api/v1/loan-applications/{applicationId}/assign
```

**Role required:** manager, admin

**Request:**
```json
{
  "analystId": "u_abc123"
}
```

**Response 200:** updated application

---

## 7. Credit Analysis

### 7.1 Run Credit Analysis

```
POST /api/v1/loan-applications/{applicationId}/analyze
```

Triggers the Credit Risk Agent and deterministic calculations. This is a synchronous call that returns the analysis results.

**Role required:** analyst, manager, admin

**Request:** empty body

**Response 200:**
```json
{
  "data": {
    "id": "ca_abc123",
    "applicationId": "app_abc123",
    "analyzedAt": "2026-05-17T09:30:00Z",
    "dataFreshness": {
      "customerProfile": "2026-05-17T06:15:00Z",
      "transactions": "2026-05-17T06:15:00Z",
      "repaymentHistory": "2026-05-17T06:15:00Z"
    },
    "affordability": {
      "monthlyIncome": { "amount": 35000000, "currency": "UGX" },
      "monthlyExistingObligations": { "amount": 8500000, "currency": "UGX" },
      "proposedMonthlyRepayment": { "amount": 9200000, "currency": "UGX" },
      "dsrValue": 50.57,
      "dsrThreshold": 50.00,
      "dsrResult": "fail",
      "formulaUsed": "DSR = (Existing + Proposed Obligations) / Monthly Income × 100"
    },
    "ratios": {
      "currentRatio": { "value": 1.67, "benchmark": ">= 1.0", "result": "pass" },
      "debtToEquity": { "value": 1.29, "benchmark": "<= 2.0", "result": "pass" },
      "profitMargin": { "value": 9.0, "benchmark": ">= 5.0", "result": "pass" },
      "returnOnAssets": { "value": 14.06, "benchmark": ">= 8.0", "result": "pass" }
    },
    "collateralCoverage": {
      "totalCollateralValue": { "amount": 350000000, "currency": "UGX" },
      "totalExposure": { "amount": 250000000, "currency": "UGX" },
      "coveragePercent": 140.00,
      "minimumRequired": 120.00,
      "result": "pass"
    },
    "scorecard": {
      "totalScore": 72.5,
      "riskGrade": "B+",
      "factors": [
        {
          "name": "Repayment History",
          "weight": 30,
          "rawScore": 85,
          "weightedScore": 25.5,
          "rationale": "32 of 36 payments made on time over the last 36 months"
        },
        {
          "name": "Account Turnover",
          "weight": 20,
          "rawScore": 70,
          "weightedScore": 14.0,
          "rationale": "Average monthly turnover UGX 420M; declining trend of 18.5% over last quarter"
        }
      ]
    },
    "riskFlags": [
      {
        "type": "declining_turnover",
        "severity": "medium",
        "description": "Monthly turnover declined 18.5% over last 90 days",
        "dataSource": "transaction_summary"
      },
      {
        "type": "high_dsr",
        "severity": "high",
        "description": "DSR of 50.57% exceeds 50% threshold",
        "dataSource": "affordability_calculation"
      }
    ],
    "confidenceLevel": "high"
  }
}
```

### 7.2 Get Credit Analysis

```
GET /api/v1/loan-applications/{applicationId}/analysis
```

Returns the most recent analysis. Same response shape as Run Credit Analysis.

**Response 200:** as above, or **404 NOT_FOUND** if analysis has not been run yet.

---

## 8. Policy Compliance

### 8.1 Run Policy Check

```
POST /api/v1/loan-applications/{applicationId}/policy-check
```

**Role required:** analyst, manager, admin

**Request:** empty body

**Response 200:**
```json
{
  "data": {
    "id": "pc_abc123",
    "applicationId": "app_abc123",
    "checkedAt": "2026-05-17T09:35:00Z",
    "overallResult": "fail_with_exceptions",
    "checks": [
      {
        "ruleId": "rule_dsr_threshold",
        "ruleName": "DSR threshold for SME loans",
        "category": "affordability",
        "result": "fail",
        "actualValue": "50.57%",
        "thresholdValue": "50%",
        "severity": "high",
        "sourceReference": "Credit Policy Manual v3.2, Section 4.2.1"
      },
      {
        "ruleId": "rule_collateral_coverage",
        "ruleName": "Minimum collateral coverage",
        "category": "collateral",
        "result": "pass",
        "actualValue": "140%",
        "thresholdValue": "120%",
        "severity": null,
        "sourceReference": "Credit Policy Manual v3.2, Section 5.1"
      }
    ],
    "missingDocuments": [
      {
        "documentType": "Updated Tax Clearance Certificate",
        "requiredBy": "Section 6.3 of Credit Policy Manual",
        "severity": "medium"
      }
    ],
    "policyExceptions": [
      {
        "ruleId": "rule_dsr_threshold",
        "description": "DSR exceeds maximum threshold by 0.57%",
        "requiresApprovalLevel": "committee",
        "canBeOverridden": true
      }
    ],
    "approvalRoute": {
      "requiredAuthority": "committee",
      "rationale": "DSR exception requires committee approval per matrix tier 3",
      "currentLevel": "analyst",
      "nextLevel": "manager"
    }
  }
}
```

### 8.2 Get Policy Check Results

```
GET /api/v1/loan-applications/{applicationId}/policy-check
```

Returns the most recent check. Same response shape.

---

## 9. Credit Memo

### 9.1 Generate Credit Memo

```
POST /api/v1/loan-applications/{applicationId}/generate-memo
```

Triggers the full agent chain: Borrower Intelligence → Credit Risk → Policy Compliance → Credit Memo. Returns when the memo is ready or when the workflow pauses for human input.

**Role required:** analyst, manager, admin

**Request:**
```json
{
  "templateId": "tpl_sme_term"
}
```

**Response 200:**
```json
{
  "data": {
    "memoId": "memo_abc123",
    "currentVersionId": "v_xyz789",
    "applicationId": "app_abc123",
    "status": "draft",
    "generatedAt": "2026-05-17T09:40:00Z",
    "generationTimeMs": 18500,
    "aiModelVersion": "gpt-4o-2024-11-20",
    "confidenceLevel": "high",
    "sections": [
      {
        "sectionId": "exec_summary",
        "title": "Executive Summary",
        "content": "ABC Traders Ltd, an SME wholesale trading business, requests a UGX 250M term loan over 36 months for working capital. The borrower maintains a 5-year relationship with the bank with one performing facility (UGX 80M outstanding). Risk grade B+ with key concerns around recent turnover decline (-18.5%) and DSR slightly exceeding policy threshold (50.57% vs 50%). Collateral coverage is strong at 140%. Recommend approval subject to committee review of DSR exception and submission of updated Tax Clearance Certificate.",
        "dataSources": ["customer_profile", "loan_application", "transaction_summary", "credit_analysis", "policy_compliance"],
        "confidence": "high"
      },
      {
        "sectionId": "borrower_background",
        "title": "Borrower Background",
        "content": "...",
        "dataSources": ["customer_profile", "existing_exposure", "repayment_history"],
        "confidence": "high"
      }
    ],
    "missingData": [
      {
        "field": "Updated Tax Clearance Certificate",
        "impact": "Required for final approval",
        "severity": "medium"
      }
    ],
    "policyExceptions": [
      {
        "ruleId": "rule_dsr_threshold",
        "description": "DSR 50.57% exceeds 50% threshold",
        "severity": "high"
      }
    ],
    "recommendation": "Approve with conditions: committee review of DSR exception, submission of updated Tax Clearance, quarterly cashflow monitoring",
    "dataLineage": {
      "monthly_turnover_420M": {
        "sourceTool": "get_transaction_summary",
        "retrievedAt": "2026-05-17T09:30:00Z",
        "period": "2025-11-17 to 2026-05-17"
      }
    },
    "outputValidation": {
      "passed": true,
      "checks": [
        { "field": "dsr_value", "narrative": "50.57%", "toolValue": "50.57%", "match": true },
        { "field": "collateral_coverage", "narrative": "140%", "toolValue": "140%", "match": true },
        { "field": "risk_grade", "narrative": "B+", "toolValue": "B+", "match": true }
      ]
    }
  }
}
```

### 9.2 Get Current Memo

```
GET /api/v1/loan-applications/{applicationId}/memo
```

Returns the current memo for the application. Same response shape as Generate.

**Response 200 or 404 NOT_FOUND** if no memo has been generated.

### 9.3 List Memo Versions

```
GET /api/v1/memos/{memoId}/versions
```

**Response 200:**
```json
{
  "data": [
    {
      "versionId": "v_xyz789",
      "versionNumber": 3,
      "generatedByAgent": false,
      "editedByUserId": "u_abc123",
      "editedByUserName": "Jane Analyst",
      "editedAt": "2026-05-17T10:15:00Z",
      "confidenceLevel": "high",
      "changeSummary": "Edited risk mitigants section"
    },
    {
      "versionId": "v_prev1",
      "versionNumber": 2,
      "generatedByAgent": true,
      "editedByUserId": null,
      "generatedAt": "2026-05-17T09:55:00Z",
      "confidenceLevel": "high",
      "changeSummary": "Regenerated risk assessment section"
    }
  ]
}
```

### 9.4 Get Specific Memo Version

```
GET /api/v1/memos/{memoId}/versions/{versionId}
```

**Response 200:** full memo version object (same shape as Generate response).

### 9.5 Edit Memo Section

```
PUT /api/v1/memos/{memoId}/sections/{sectionId}
```

**Role required:** analyst, manager, admin (only the assigned analyst or higher roles)

**Request:**
```json
{
  "content": "Updated section content...",
  "editReason": "Refined risk language for clarity"
}
```

**Response 200:** new memo version with updated section.

### 9.6 Regenerate Memo Section

```
POST /api/v1/memos/{memoId}/sections/{sectionId}/regenerate
```

**Role required:** analyst, manager, admin

**Request:**
```json
{
  "guidance": "Emphasize the borrower's strong repayment history more prominently"
}
```

The `guidance` field is optional and gives additional context to the agent.

**Response 200:** new memo version with regenerated section. Other sections preserved.

### 9.7 Submit Memo for Review

```
POST /api/v1/memos/{memoId}/submit
```

**Role required:** analyst, admin

**Request:**
```json
{
  "comments": "Submitting for manager review. DSR exception noted."
}
```

**Response 200:**
```json
{
  "data": {
    "memoId": "memo_abc123",
    "status": "submitted",
    "submittedAt": "2026-05-17T10:30:00Z",
    "submittedToUserId": "u_mgr456",
    "submittedToUserName": "John Manager",
    "teamsNotificationSent": true
  }
}
```

### 9.8 Export Memo

```
POST /api/v1/memos/{memoId}/export
```

**Request:**
```json
{
  "format": "docx",
  "versionId": "v_xyz789"
}
```

`format` is `"docx"` or `"pdf"`. `versionId` is optional, defaults to current version.

**Response 200:**
```json
{
  "data": {
    "downloadUrl": "https://storage.../memo_abc123.docx?sas=...",
    "expiresAt": "2026-05-17T11:30:00Z",
    "format": "docx",
    "fileSizeBytes": 156789
  }
}
```

The download URL is a time-limited SAS URL valid for 1 hour.

### 9.9 Submit Memo Feedback

```
POST /api/v1/memos/{memoId}/feedback
```

**Request:**
```json
{
  "rating": "thumbs_up",
  "sectionId": "exec_summary",
  "comment": "Excellent summary of key risks"
}
```

`rating` is `"thumbs_up"` or `"thumbs_down"`. `sectionId` is optional.

**Response 201:** feedback recorded.

---

## 10. Review Workflow

### 10.1 Get Pending Reviews

```
GET /api/v1/reviews?cursor={cursor}&limit={limit}
```

**Role required:** manager, committee, admin

Returns memos submitted to the current user for review.

**Response 200:**
```json
{
  "data": [
    {
      "memoId": "memo_abc123",
      "applicationId": "app_abc123",
      "applicationNumber": "APP-2026-1023",
      "customerName": "ABC Traders Ltd",
      "requestedAmount": { "amount": 250000000, "currency": "UGX" },
      "productType": "SME Term Loan",
      "riskGrade": "B+",
      "policyExceptionsCount": 1,
      "submittedByAnalystId": "u_abc123",
      "submittedByAnalystName": "Jane Analyst",
      "submittedAt": "2026-05-17T10:30:00Z",
      "priority": "high"
    }
  ],
  "meta": { "pagination": { ... } }
}
```

### 10.2 Approve Memo

```
POST /api/v1/memos/{memoId}/approve
```

**Role required:** manager, committee, admin

**Request:**
```json
{
  "comments": "Approved subject to DSR exception conditions and Tax Clearance submission",
  "conditions": [
    "Submit updated Tax Clearance Certificate within 30 days",
    "Quarterly cashflow monitoring required",
    "Maximum facility tenor 36 months"
  ],
  "overrideAiRecommendation": false,
  "overrideReason": null
}
```

If `overrideAiRecommendation` is `true`, `overrideReason` is REQUIRED.

**Response 200:**
```json
{
  "data": {
    "decision": "approved",
    "memoId": "memo_abc123",
    "decidedAt": "2026-05-17T11:15:00Z",
    "decidedByUserId": "u_mgr456",
    "auditEventId": "ae_abc789"
  }
}
```

### 10.3 Request Changes

```
POST /api/v1/memos/{memoId}/request-changes
```

**Role required:** manager, committee, admin

**Request:**
```json
{
  "comments": "Please update the risk mitigants section to address the turnover decline more directly. Also clarify the proposed monitoring conditions.",
  "sectionIds": ["risk_assessment", "conditions"]
}
```

The memo returns to the analyst's queue. Status changes to `changes_requested`.

**Response 200:** decision object as above with `"decision": "changes_requested"`.

### 10.4 Escalate to Committee

```
POST /api/v1/memos/{memoId}/escalate
```

**Role required:** manager, admin

**Request:**
```json
{
  "comments": "DSR exception requires committee review per approval matrix",
  "rationale": "Loan amount and exception status fall within committee authority"
}
```

**Response 200:** decision object with `"decision": "escalated"`.

### 10.5 Reject Memo

```
POST /api/v1/memos/{memoId}/reject
```

**Role required:** manager, committee, admin

**Request:**
```json
{
  "comments": "DSR exceeds acceptable limits and turnover decline indicates deteriorating business performance",
  "rejectionReason": "credit_risk",
  "overrideAiRecommendation": true,
  "overrideReason": "AI recommended conditional approval; manager assesses risk as too high given turnover trend"
}
```

`rejectionReason` is one of: `credit_risk`, `policy_violation`, `incomplete_documentation`, `regulatory`, `other`.

If the AI recommendation differs from rejection, `overrideAiRecommendation` must be `true` and `overrideReason` is required.

**Response 200:** decision object with `"decision": "rejected"`.

---

## 11. Audit Trail

### 11.1 Get Case Audit Trail

```
GET /api/v1/audit/cases/{applicationId}
```

**Role required:** auditor, admin, or assigned analyst/manager of the case

**Response 200:**
```json
{
  "data": {
    "applicationId": "app_abc123",
    "events": [
      {
        "id": "ae_001",
        "eventType": "loan_application.created",
        "actorUserId": "u_rm456",
        "actorUserName": "Sarah Kato",
        "actorRole": "rm",
        "eventAt": "2026-05-16T14:30:00Z",
        "eventData": {
          "applicationNumber": "APP-2026-1023",
          "requestedAmount": { "amount": 250000000, "currency": "UGX" }
        }
      },
      {
        "id": "ae_002",
        "eventType": "loan_application.assigned",
        "actorUserId": "u_mgr456",
        "actorUserName": "John Manager",
        "eventAt": "2026-05-16T14:45:00Z",
        "eventData": { "assignedTo": "Jane Analyst" }
      },
      {
        "id": "ae_010",
        "eventType": "agent.run.completed",
        "actorUserId": "u_abc123",
        "eventAt": "2026-05-17T09:30:00Z",
        "eventData": {
          "agentName": "CreditRiskAgent",
          "runId": "ar_xyz789",
          "executionTimeMs": 4200,
          "confidenceLevel": "high"
        }
      },
      {
        "id": "ae_015",
        "eventType": "memo.submitted",
        "actorUserId": "u_abc123",
        "eventAt": "2026-05-17T10:30:00Z",
        "eventData": {
          "memoVersionId": "v_xyz789",
          "submittedToUserId": "u_mgr456"
        }
      },
      {
        "id": "ae_020",
        "eventType": "memo.approved",
        "actorUserId": "u_mgr456",
        "eventAt": "2026-05-17T11:15:00Z",
        "eventData": {
          "conditions": ["..."],
          "overrideAiRecommendation": false
        }
      }
    ],
    "decisionSnapshots": [
      {
        "memoVersionId": "v_xyz789",
        "snapshotAt": "2026-05-17T09:40:00Z",
        "dataState": {
          "customerProfileRefreshAt": "2026-05-17T06:15:00Z",
          "transactionsPeriod": "2025-11-17 to 2026-05-17",
          "riskScore": 72.5,
          "riskGrade": "B+",
          "policyRulesVersion": "v3.2"
        }
      }
    ]
  }
}
```

### 11.2 Get Agent Run Details

```
GET /api/v1/audit/agent-runs/{runId}
```

**Role required:** auditor, admin

**Response 200:**
```json
{
  "data": {
    "id": "ar_xyz789",
    "agentName": "CreditRiskAgent",
    "runId": "ar_xyz789",
    "applicationId": "app_abc123",
    "userId": "u_abc123",
    "aiModelVersion": "gpt-4o-2024-11-20",
    "promptTemplateVersion": "risk_agent_v1.2",
    "toolsCalled": [
      {
        "toolName": "score_credit_risk",
        "parameters": { "applicationId": "app_abc123" },
        "retrievedAt": "2026-05-17T09:30:01Z",
        "executionTimeMs": 850
      }
    ],
    "outputSummary": "Risk grade B+ with key concerns around turnover decline and DSR threshold",
    "missingData": [],
    "confidenceLevel": "high",
    "executionTimeMs": 4200,
    "status": "success",
    "startedAt": "2026-05-17T09:30:00Z",
    "completedAt": "2026-05-17T09:30:04Z"
  }
}
```

### 11.3 Search Audit Events

```
GET /api/v1/audit/search?eventType={type}&actorUserId={userId}&entityType={type}&entityId={id}&startDate={date}&endDate={date}&cursor={cursor}&limit={limit}
```

**Role required:** auditor, admin

**Response 200:** paginated list of audit events.

### 11.4 Export Audit Log

```
POST /api/v1/audit/export
```

**Role required:** auditor, admin

**Request:**
```json
{
  "format": "csv",
  "startDate": "2026-04-01",
  "endDate": "2026-05-17",
  "filters": {
    "eventTypes": ["memo.approved", "memo.rejected", "rule.approved"]
  }
}
```

**Response 200:**
```json
{
  "data": {
    "downloadUrl": "https://storage.../audit_export.csv?sas=...",
    "expiresAt": "2026-05-17T12:30:00Z"
  }
}
```

---

## 12. Documents

### 12.1 Upload Document

```
POST /api/v1/documents/upload
```

**Multipart form-data:**
- `file` (binary) — the file
- `documentType` (string) — type from enum
- `customerId` (UUID, optional)
- `applicationId` (UUID, optional)

Document types: `bank_statement`, `financial_statement`, `tax_clearance`, `collateral_valuation`, `kyc_document`, `board_resolution`, `policy_manual`, `product_policy`, `memo_template`, `approval_matrix`, `other`.

The file passes through the validation pipeline: malware scan → file type validation → schema validation (if structured data) → duplicate hash check.

**Response 201:**
```json
{
  "data": {
    "id": "d_abc123",
    "fileName": "abc_traders_bank_statement_apr_2026.pdf",
    "documentType": "bank_statement",
    "blobPath": "documents/abc_traders_bank_statement_apr_2026.pdf",
    "fileSizeBytes": 1245678,
    "contentHash": "sha256:abc...",
    "source": "manual",
    "uploadedByUserId": "u_abc123",
    "validationResult": {
      "passed": true,
      "warnings": []
    },
    "createdAt": "2026-05-17T09:15:00Z"
  }
}
```

### 12.2 List Documents

```
GET /api/v1/documents?customerId={customerId}&applicationId={applicationId}&documentType={type}&cursor={cursor}&limit={limit}
```

**Response 200:** paginated list of document objects.

### 12.3 Download Document

```
GET /api/v1/documents/{documentId}/download
```

**Response 200:**
```json
{
  "data": {
    "downloadUrl": "https://storage.../doc.pdf?sas=...",
    "expiresAt": "2026-05-17T10:15:00Z",
    "fileName": "abc_traders_bank_statement_apr_2026.pdf",
    "contentType": "application/pdf"
  }
}
```

### 12.4 Delete Document

```
DELETE /api/v1/documents/{documentId}
```

Soft-deletes the document. Audit event logged.

**Response 204**

---

## 13. Rules and Policy Configuration

### 13.1 Extract Rules from Document

```
POST /api/v1/admin/policy-documents/{documentId}/extract-rules
```

**Role required:** admin

Triggers the document-driven AI extraction pipeline. Extracted rules are written to staging with `status='staging'`. **They are NOT activated automatically.**

**Request:**
```json
{
  "documentType": "credit_policy_manual"
}
```

**Response 202:**
```json
{
  "data": {
    "extractionRunId": "er_abc123",
    "status": "queued",
    "estimatedCompletionAt": "2026-05-17T09:33:00Z"
  }
}
```

### 13.2 Get Extraction Status

```
GET /api/v1/admin/policy-documents/extractions/{extractionRunId}
```

**Response 200:**
```json
{
  "data": {
    "id": "er_abc123",
    "documentId": "d_abc123",
    "status": "completed",
    "rulesExtracted": 27,
    "rulesInStaging": 27,
    "startedAt": "2026-05-17T09:30:00Z",
    "completedAt": "2026-05-17T09:32:45Z",
    "aiModelVersion": "gpt-4o-2024-11-20"
  }
}
```

### 13.3 List Rules

```
GET /api/v1/admin/rules?status={status}&ruleType={type}&cursor={cursor}&limit={limit}
```

`status` is `staging`, `active`, or `archived`.

**Response 200:**
```json
{
  "data": [
    {
      "id": "rule_dsr_threshold",
      "ruleType": "dsr_threshold",
      "ruleName": "DSR threshold for SME loans",
      "parameters": {
        "thresholdPercent": 50.0,
        "incomeBasis": "net_monthly_income",
        "obligationsIncluded": ["existing_debt_service", "proposed_facility"]
      },
      "conditions": {
        "productTypes": ["SME Term Loan", "SME Working Capital"],
        "customerSegments": ["sme"]
      },
      "status": "staging",
      "sourceDocumentId": "d_abc123",
      "sourceDocumentName": "Credit Policy Manual v3.2",
      "sourceSection": "Section 4.2.1, page 12",
      "extractionMethod": "ai_extracted",
      "approvedByUserId": null,
      "approvedAt": null,
      "version": 1
    }
  ],
  "meta": { "pagination": { ... } }
}
```

### 13.4 Approve Rule

```
POST /api/v1/admin/rules/{ruleId}/approve
```

**Role required:** admin

Moves a rule from `staging` to `active`. Records the approving admin and timestamp. Logged as `rule.approved` audit event.

**Request:** empty body

**Response 200:**
```json
{
  "data": {
    "ruleId": "rule_dsr_threshold",
    "status": "active",
    "approvedByUserId": "u_admin1",
    "approvedAt": "2026-05-17T14:30:00Z"
  }
}
```

### 13.5 Edit Rule

```
PUT /api/v1/admin/rules/{ruleId}
```

**Role required:** admin

**Request:**
```json
{
  "ruleName": "DSR threshold for SME loans",
  "parameters": {
    "thresholdPercent": 45.0,
    "incomeBasis": "net_monthly_income"
  },
  "conditions": {
    "productTypes": ["SME Term Loan"]
  },
  "editReason": "Adjusted threshold per board directive"
}
```

Creates a new version of the rule with `version + 1`.

**Response 200:** updated rule object.

### 13.6 Reject Rule

```
POST /api/v1/admin/rules/{ruleId}/reject
```

**Role required:** admin

Sets `status` to `archived`. Rule never becomes active.

**Request:**
```json
{
  "reason": "Rule does not apply to our institution"
}
```

**Response 200:** rule object with status `archived`.

### 13.7 Test Rule Against Samples

```
POST /api/v1/admin/rules/{ruleId}/test
```

**Role required:** admin

Tests an extracted rule against sample loan cases to preview behavior before activation.

**Request:**
```json
{
  "sampleApplicationIds": ["app_001", "app_002", "app_003", "app_004", "app_005"]
}
```

**Response 200:**
```json
{
  "data": {
    "totalTested": 5,
    "wouldPass": 3,
    "wouldFail": 2,
    "results": [
      {
        "applicationId": "app_001",
        "applicationNumber": "APP-2024-0101",
        "customerName": "Customer A",
        "wouldResult": "pass",
        "actualValue": "32%",
        "thresholdValue": "50%"
      },
      {
        "applicationId": "app_002",
        "applicationNumber": "APP-2024-0102",
        "customerName": "Customer B",
        "wouldResult": "fail",
        "actualValue": "52%",
        "thresholdValue": "50%"
      }
    ]
  }
}
```

### 13.8 Create Rule Manually

```
POST /api/v1/admin/rules
```

**Role required:** admin

**Request:**
```json
{
  "ruleType": "dsr_threshold",
  "ruleName": "DSR threshold for personal loans",
  "parameters": {
    "thresholdPercent": 40.0,
    "incomeBasis": "net_monthly_income"
  },
  "conditions": {
    "productTypes": ["Personal Loan"],
    "customerSegments": ["retail"]
  },
  "activate": false
}
```

If `activate` is `true`, the rule is created with `status='active'`. Otherwise it goes to `staging` like AI-extracted rules.

**Response 201:** rule object.

### 13.9 Get Scorecard Configuration

```
GET /api/v1/admin/scorecard
```

**Response 200:**
```json
{
  "data": {
    "factors": [
      {
        "id": "sf_repayment",
        "factorName": "Repayment History",
        "weightPercent": 30,
        "scoringBands": [
          { "min": 0, "max": 50, "score": 30 },
          { "min": 51, "max": 75, "score": 60 },
          { "min": 76, "max": 90, "score": 80 },
          { "min": 91, "max": 100, "score": 100 }
        ],
        "appliesToProducts": null,
        "appliesToSegments": null
      }
    ],
    "gradeBoundaries": [
      { "grade": "A", "minScore": 85, "maxScore": 100 },
      { "grade": "B+", "minScore": 70, "maxScore": 84.99 },
      { "grade": "B", "minScore": 55, "maxScore": 69.99 },
      { "grade": "C", "minScore": 40, "maxScore": 54.99 },
      { "grade": "D", "minScore": 25, "maxScore": 39.99 },
      { "grade": "E", "minScore": 0, "maxScore": 24.99 }
    ]
  }
}
```

### 13.10 Update Scorecard

```
PUT /api/v1/admin/scorecard
```

**Role required:** admin

**Request:** same shape as Get. Replaces the entire scorecard configuration.

**Response 200:** updated scorecard.

### 13.11 Get Approval Matrix

```
GET /api/v1/admin/approval-matrix
```

**Response 200:**
```json
{
  "data": {
    "tiers": [
      {
        "id": "am_001",
        "productType": null,
        "minAmount": 0,
        "maxAmount": 10000000,
        "riskGrades": ["A", "B+", "B"],
        "requiresException": false,
        "approvalAuthority": "analyst",
        "orderPriority": 1
      },
      {
        "id": "am_002",
        "productType": null,
        "minAmount": 10000001,
        "maxAmount": 100000000,
        "riskGrades": ["A", "B+", "B"],
        "requiresException": false,
        "approvalAuthority": "manager",
        "orderPriority": 2
      },
      {
        "id": "am_003",
        "productType": null,
        "minAmount": 100000001,
        "maxAmount": null,
        "riskGrades": null,
        "requiresException": false,
        "approvalAuthority": "committee",
        "orderPriority": 3
      },
      {
        "id": "am_004",
        "productType": null,
        "minAmount": 0,
        "maxAmount": null,
        "riskGrades": null,
        "requiresException": true,
        "approvalAuthority": "committee",
        "orderPriority": 4
      }
    ]
  }
}
```

### 13.12 Update Approval Matrix

```
PUT /api/v1/admin/approval-matrix
```

**Role required:** admin

**Request:** same shape as Get.

---

## 14. Memo Templates

### 14.1 List Memo Templates

```
GET /api/v1/admin/memo-templates
```

**Response 200:**
```json
{
  "data": [
    {
      "id": "tpl_sme_term",
      "templateName": "SME Term Loan Memo",
      "productType": "SME Term Loan",
      "sections": [
        {
          "sectionId": "exec_summary",
          "title": "Executive Summary",
          "orderIndex": 1,
          "required": true,
          "description": "Brief summary of the borrower, facility, and recommendation"
        },
        {
          "sectionId": "borrower_background",
          "title": "Borrower Background",
          "orderIndex": 2,
          "required": true,
          "description": "Business profile, history, ownership, relationship with bank"
        }
      ]
    }
  ]
}
```

### 14.2 Create Memo Template

```
POST /api/v1/admin/memo-templates
```

**Role required:** admin

**Request:** template object with sections.

**Response 201:** template object.

### 14.3 Update Memo Template

```
PUT /api/v1/admin/memo-templates/{templateId}
```

### 14.4 Delete Memo Template

```
DELETE /api/v1/admin/memo-templates/{templateId}
```

---

## 15. Data Connectors

### 15.1 List Connectors

```
GET /api/v1/admin/connectors
```

**Response 200:**
```json
{
  "data": [
    {
      "id": "conn_sharepoint",
      "type": "sharepoint",
      "name": "SharePoint Data Drop",
      "status": "active",
      "configuration": {
        "siteUrl": "https://abcbank.sharepoint.com/sites/credit",
        "libraryName": "CIP Data Drop",
        "pollingIntervalMinutes": 30
      },
      "lastSyncAt": "2026-05-17T09:00:00Z",
      "lastSyncStatus": "success",
      "filesProcessed24h": 12
    },
    {
      "id": "conn_blob",
      "type": "blob_storage",
      "name": "Azure Blob Drop Zone",
      "status": "active",
      "configuration": {
        "containerName": "data-drop",
        "useEventGrid": true
      },
      "lastSyncAt": "2026-05-17T09:15:00Z",
      "lastSyncStatus": "success",
      "filesProcessed24h": 5
    }
  ]
}
```

### 15.2 Configure SharePoint Connector

```
PUT /api/v1/admin/connectors/sharepoint
```

**Role required:** admin

**Request:**
```json
{
  "siteUrl": "https://abcbank.sharepoint.com/sites/credit",
  "libraryName": "CIP Data Drop",
  "pollingIntervalMinutes": 30,
  "enabled": true
}
```

**Response 200:** connector object.

### 15.3 Configure Blob Storage Connector

```
PUT /api/v1/admin/connectors/blob
```

**Role required:** admin

**Request:**
```json
{
  "containerName": "data-drop",
  "useEventGrid": true,
  "enabled": true
}
```

### 15.4 Test Connector

```
POST /api/v1/admin/connectors/{connectorId}/test
```

**Response 200:**
```json
{
  "data": {
    "testResult": "success",
    "message": "Successfully connected to SharePoint library. Found 12 files.",
    "details": {
      "filesFound": 12,
      "permissionsValid": true,
      "siteAccessible": true
    }
  }
}
```

### 15.5 Trigger Manual Sync

```
POST /api/v1/admin/connectors/{connectorId}/sync
```

**Response 202:**
```json
{
  "data": {
    "syncRunId": "sync_abc123",
    "status": "queued"
  }
}
```

### 15.6 Get Ingestion History

```
GET /api/v1/admin/connectors/{connectorId}/runs?cursor={cursor}&limit={limit}
```

**Response 200:**
```json
{
  "data": [
    {
      "id": "ir_abc123",
      "source": "sharepoint",
      "fileName": "customers_2026_05_17.csv",
      "status": "completed",
      "recordsReceived": 245,
      "recordsValid": 243,
      "recordsInvalid": 2,
      "errors": [
        { "row": 47, "field": "customerCode", "issue": "duplicate" }
      ],
      "startedAt": "2026-05-17T09:00:00Z",
      "completedAt": "2026-05-17T09:00:45Z"
    }
  ],
  "meta": { "pagination": { ... } }
}
```

---

## 16. Field Mappings

### 16.1 Get Field Mappings

```
GET /api/v1/admin/field-mappings?dataCategory={category}
```

`dataCategory` is one of: `customer`, `loan_application`, `transaction`, `repayment`, `collateral`, `financial_statement`.

**Response 200:**
```json
{
  "data": [
    {
      "id": "fm_001",
      "dataCategory": "customer",
      "sourceField": "CUST_NAME",
      "cipField": "fullName",
      "transformation": null,
      "isActive": true
    },
    {
      "id": "fm_002",
      "dataCategory": "customer",
      "sourceField": "BR_CODE",
      "cipField": "branchCode",
      "transformation": "trim",
      "isActive": true
    }
  ]
}
```

### 16.2 Update Field Mappings

```
PUT /api/v1/admin/field-mappings
```

**Request:** array of mapping objects.

### 16.3 Preview Mapping

```
POST /api/v1/admin/field-mappings/preview
```

**Multipart form-data:**
- `file` — sample file to preview mapping against
- `dataCategory` — category being mapped

**Response 200:**
```json
{
  "data": {
    "rowsAnalyzed": 100,
    "preview": [
      {
        "rowIndex": 1,
        "sourceData": {
          "CUST_NAME": "ABC Traders Ltd",
          "BR_CODE": "KLA-01",
          "SEGMENT": "SME"
        },
        "mappedData": {
          "fullName": "ABC Traders Ltd",
          "branchCode": "KLA-01",
          "segment": "sme"
        },
        "validation": "pass"
      }
    ],
    "validationSummary": {
      "totalRows": 100,
      "validRows": 98,
      "invalidRows": 2,
      "issues": [
        { "rowIndex": 45, "field": "fullName", "issue": "missing required field" }
      ]
    }
  }
}
```

---

## 17. Early Warning Alerts

### 17.1 List Alerts

```
GET /api/v1/alerts?status={status}&severity={severity}&assignedToMe={true|false}&cursor={cursor}&limit={limit}
```

**Response 200:**
```json
{
  "data": [
    {
      "id": "alert_abc123",
      "customerId": "c_xyz123",
      "customerName": "ABC Traders Ltd",
      "alertType": "declining_turnover",
      "severity": "medium",
      "triggerData": {
        "previousTurnover": { "amount": 515000000, "currency": "UGX" },
        "currentTurnover": { "amount": 420000000, "currency": "UGX" },
        "declinePercent": 18.45,
        "period": "last 90 days"
      },
      "exposureAmount": { "amount": 65000000, "currency": "UGX" },
      "assignedUserId": "u_rm456",
      "assignedUserName": "Sarah Kato",
      "status": "open",
      "createdAt": "2026-05-17T06:30:00Z"
    }
  ],
  "meta": { "pagination": { ... } }
}
```

### 17.2 Get Alert Detail

```
GET /api/v1/alerts/{alertId}
```

**Response 200:** alert object with full trigger data and history.

### 17.3 Acknowledge Alert

```
POST /api/v1/alerts/{alertId}/acknowledge
```

**Request:** empty body

**Response 200:** alert with status `acknowledged`.

### 17.4 Snooze Alert

```
POST /api/v1/alerts/{alertId}/snooze
```

**Request:**
```json
{
  "snoozeUntil": "2026-05-24T00:00:00Z",
  "reason": "Seasonal turnover dip; will reassess next week"
}
```

**Response 200:** alert with status `snoozed`.

### 17.5 Dismiss Alert

```
POST /api/v1/alerts/{alertId}/dismiss
```

**Request:**
```json
{
  "reason": "False positive — discussed with customer, expected seasonal pattern"
}
```

**Response 200:** alert with status `dismissed`.

---

## 18. Dashboard

### 18.1 Get Portfolio Summary

```
GET /api/v1/dashboard/portfolio
```

**Role required:** manager, risk_officer, admin

**Response 200:**
```json
{
  "data": {
    "pipeline": {
      "total": 47,
      "byStatus": {
        "draft": 5,
        "in_analysis": 12,
        "in_review": 8,
        "approved": 18,
        "rejected": 2,
        "escalated": 2
      }
    },
    "riskDistribution": {
      "A": 8,
      "B+": 15,
      "B": 12,
      "C": 7,
      "D": 3,
      "E": 2
    },
    "approvalStatus": {
      "approved": 18,
      "rejected": 2,
      "pending": 27
    },
    "earlyWarnings": {
      "high": 3,
      "medium": 8,
      "low": 14,
      "total": 25
    },
    "totalExposure": { "amount": 12500000000, "currency": "UGX" },
    "asOfTimestamp": "2026-05-17T09:30:00Z"
  }
}
```

---

## 19. Subscription and Usage

### 19.1 Get Subscription Info

```
GET /api/v1/admin/subscription
```

**Role required:** admin

**Response 200:**
```json
{
  "data": {
    "planTier": "professional",
    "subscriptionStatus": "active",
    "currentPeriodStart": "2026-05-01",
    "currentPeriodEnd": "2026-05-31",
    "includedQuantities": {
      "memosPerMonth": 50,
      "activeUsers": 15,
      "casesPerMonth": 150
    }
  }
}
```

### 19.2 Get Current Usage

```
GET /api/v1/admin/usage
```

**Response 200:**
```json
{
  "data": {
    "currentPeriod": {
      "start": "2026-05-01",
      "end": "2026-05-31"
    },
    "usage": {
      "memosGenerated": {
        "current": 32,
        "included": 50,
        "overage": 0
      },
      "activeUsers": {
        "current": 12,
        "included": 15,
        "overage": 0
      },
      "casesProcessed": {
        "current": 47,
        "included": 150,
        "overage": 0
      }
    },
    "estimatedOverageCharges": { "amount": 0, "currency": "USD" }
  }
}
```

---

## 20. Agent API Endpoints

These endpoints are exposed by the Python FastAPI Agent API and called by the Credit API or directly by the Teams bot. They are internal endpoints — the frontend never calls them directly.

### 20.1 Run Borrower Intelligence Agent

```
POST /agent/v1/borrower-intelligence/run
```

**Internal authentication:** service-to-service token

**Request:**
```json
{
  "applicationId": "app_abc123",
  "customerId": "c_xyz123",
  "tenantId": "i_abcbank"
}
```

**Response 200:** AgentOutput JSON (see TRD section 9.2 for schema).

### 20.2 Run Credit Risk Agent

```
POST /agent/v1/credit-risk/run
```

**Request:** same as above

**Response 200:** AgentOutput JSON.

### 20.3 Run Policy Compliance Agent

```
POST /agent/v1/policy-compliance/run
```

### 20.4 Generate Credit Memo

```
POST /agent/v1/credit-memo/generate
```

**Request:**
```json
{
  "applicationId": "app_abc123",
  "templateId": "tpl_sme_term",
  "borrowerOutput": { ... },
  "riskOutput": { ... },
  "policyOutput": { ... },
  "tenantId": "i_abcbank"
}
```

**Response 200:** memo object with sections, data lineage, and validation results.

### 20.5 Regenerate Memo Section

```
POST /agent/v1/credit-memo/regenerate-section
```

**Request:**
```json
{
  "memoVersionId": "v_xyz789",
  "sectionId": "risk_assessment",
  "guidance": "Optional additional guidance",
  "tenantId": "i_abcbank"
}
```

**Response 200:** new section content.

### 20.6 Extract Rules from Document

```
POST /agent/v1/rules/extract
```

**Request:**
```json
{
  "documentId": "d_abc123",
  "documentType": "credit_policy_manual",
  "tenantId": "i_abcbank"
}
```

**Response 200:**
```json
{
  "rules": [
    {
      "ruleType": "dsr_threshold",
      "ruleName": "DSR threshold for personal loans",
      "parameters": { ... },
      "conditions": { ... },
      "sourceSection": "Section 4.2.1, page 12",
      "confidence": "high"
    }
  ],
  "extractionMetadata": {
    "aiModelVersion": "gpt-4o-2024-11-20",
    "documentPages": 87,
    "rulesFound": 27,
    "executionTimeMs": 12500
  }
}
```

### 20.7 Teams Bot Message

```
POST /agent/v1/teams/bot/message
```

Receives a message from the Teams bot framework.

**Request:** Bot Framework Activity object (standard format).

**Response 200:** Bot Framework response.

### 20.8 Send Teams Notification

```
POST /agent/v1/teams/notify
```

Triggers an Adaptive Card notification to a specific user.

**Request:**
```json
{
  "recipientUserId": "u_mgr456",
  "cardType": "memo_review_request",
  "payload": {
    "memoId": "memo_abc123",
    "applicationNumber": "APP-2026-1023",
    "customerName": "ABC Traders Ltd",
    "amount": { "amount": 250000000, "currency": "UGX" },
    "riskGrade": "B+",
    "policyExceptionsCount": 1
  },
  "tenantId": "i_abcbank"
}
```

**Response 200:**
```json
{
  "data": {
    "notificationId": "tn_abc123",
    "deliveryStatus": "sent",
    "sentAt": "2026-05-17T10:30:01Z"
  }
}
```

---

## 21. Webhooks

### 21.1 Managed Application Lifecycle Webhook

Sent by Azure to Otic Technologies' central monitoring system when a bank deploys, updates, or deletes their CIP instance.

```
POST https://otic.cip/webhooks/managed-app-lifecycle
```

**Request from Azure:**
```json
{
  "eventType": "Microsoft.Solutions.ManagedApplication.Created",
  "subscriptionId": "...",
  "resourceGroupName": "cip-abcbank-prod",
  "managedAppId": "/subscriptions/.../managedApplications/cip-abcbank",
  "publisherTenantId": "...",
  "customerTenantId": "..."
}
```

### 21.2 Marketplace Metering Service

```
POST https://marketplaceapi.microsoft.com/api/usageEvent
```

Called hourly by the CIP aggregation service to report overage usage to the Microsoft Marketplace.

**Request:**
```json
{
  "resourceId": "managed-app-resource-id",
  "quantity": 17,
  "dimension": "credit_memos",
  "effectiveStartTime": "2026-05-17T08:00:00Z",
  "planId": "professional"
}
```

---

## 22. Rate Limits

| Endpoint Category | Limit |
|---|---|
| Memo generation | 5 per user per hour |
| Memo regeneration | 10 per memo per day |
| Bot queries | 60 per user per hour |
| Rules extraction | 3 per hour per institution |
| General API calls | 1000 per user per hour |
| Document uploads | 100 per user per hour |

Rate limit exceeded returns `429 Too Many Requests` with `Retry-After` header.

---

## 23. Versioning Strategy

Breaking changes require a new version prefix (`/api/v2`). Non-breaking changes (adding optional fields, adding new endpoints, adding new enum values) can be made within the same version. Deprecated endpoints are marked with `Deprecation` header and `Sunset` header indicating removal date.

---

*Credit Intelligence Platform — API Contract Document v1.0 — Otic Technologies*
