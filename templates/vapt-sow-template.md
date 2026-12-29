# VAPT / Penetration Testing Statement of Work (SOW) Template

> Replace `[bracketed]` fields and remove rows that do not apply before sharing with vendors under NDA.
> Need realistic tester-days & fee bands first? Use the free [VAPT Scope & Budget Estimator](https://secwaypoint.com/tools/vapt-cost-calculator).

## 1. Engagement Overview

- **Client Name:** `[Company Name or "Confidential — Shared Under NDA"]`
- **Engagement Type:** `[Manual Penetration Test / VAPT / Red Team / API Test]`
- **Testing Methodology:** `[Black-Box / Grey-Box (Recommended) / White-Box]`
- **Compliance Driver:** `[SOC 2 Type II / ISO 27001 / PCI DSS v4.0.1 / CERT-In / SEBI CSCRF / Customer RFP]`
- **Preferred Start Date:** `[YYYY-MM-DD]`
- **Target Final Report Date:** `[YYYY-MM-DD]`
- **Primary Contact:** `[Name, Title, Email]`

## 2. In-Scope Assets

| Asset Name | Type | Environment | Auth / Roles | Approx. Size | Notes |
|---|---|---|---|---|---|
| `[Core Web App]` | Web App | `[Staging / Prod]` | `[Admin, Manager, User, Unauth]` | `[~45 routes]` | `[SPA + REST backend]` |
| `[Public / Partner API]` | REST / GraphQL | `[Staging]` | `[OAuth2 / API Key]` | `[~60 endpoints]` | `[OpenAPI spec provided]` |
| `[Mobile App]` | iOS / Android | `[Staging]` | `[Standard User]` | `[~25 screens]` | `[TestFlight / APK build]` |
| `[Cloud Account]` | AWS / Azure / GCP | `[Prod Read-Only]` | `[IAM SecurityAudit]` | `[3 accounts]` | `[Config review only]` |

### Out of Scope
- Denial of Service (DoS / DDoS) and load/stress testing
- Physical security testing and employee phishing/social engineering *(unless explicitly added)*
- Third-party SaaS vendors not owned by Client (e.g., Stripe, Auth0, Zendesk)
- `[Add any excluded legacy hosts or production data tables]`

## 3. Minimum Testing Standards & Expectations

Vendors must confirm:
1. **Manual-led testing** (not automated scanner output alone) mapped to **OWASP Top 10 / ASVS**, **OWASP API Security Top 10**, and **PTES / NIST SP 800-115** as applicable.
2. Business-logic testing: horizontal/vertical privilege escalation (IDOR/BOLA), tenant isolation, workflow bypass, authentication/session flaws, and rate-limit abuse.
3. Tester credentials provided upfront (e.g., OSCP, CREST CRT/CCT, BSCP, GWAPT, or named senior lead CVs).
4. **No unapproved subcontracting** — confirm whether testing is performed strictly by full-time in-house testers.
5. Immediate notification within **`[2 hours]`** for any Critical (`CVSS >= 9.0`) exploitable vulnerability.

## 4. Required Deliverables

- [ ] **Executive Summary Report (PDF):** Risk overview, business impact, scope summary, and non-technical remediation priority (safe for board/customer/auditor sharing).
- [ ] **Technical Findings Report (PDF + editable CSV/Jira export):** Vulnerability title, affected endpoint, severity/CVSS v3.1+, OWASP/CWE mapping, step-by-step PoC reproduction, evidence screenshots, and concrete remediation steps.
- [ ] **Attestation / Letter of Assessment:** Signed statement confirming dates, scope, methodology, and completion *(required by SOC 2 / enterprise buyer questionnaires)*.
- [ ] **Readout Call:** `[60-minute]` walkthrough with Client engineering team to validate findings and clarify fixes.
- [ ] **Free Retest & Updated Report:** `[1]` full retest cycle within `[30–60]` days of initial report delivery confirming closure of fixed issues.

## 5. Rules of Engagement & Data Handling

- **Testing Window:** `[Days/Hours + Timezone, e.g., Mon–Fri, 09:00–20:00 IST / EST]`
- **Emergency Stop Contact:** `[Name, Phone, Slack/Signal]`
- **Source IP Allowlist:** Vendor supplies static egress IPs `[3]` business days prior to kickoff.
- **Data Retention:** Vendor securely deletes all Client artifacts, tokens, screenshots, and raw traffic logs within `[30]` days after final retest sign-off, with written deletion confirmation.
- **Confidentiality:** Governed by executed Mutual NDA (`[Date]`).

## 6. Commercial Terms Requested

| Item | Quote Details |
|---|---|
| Fixed Fee (All-Inclusive) | `[Currency + Amount]` |
| Estimated Manual Tester-Days | `[X person-days]` |
| Retest Included? | `[Yes — 1 cycle within 60 days / Cost if extra]` |
| Payment Milestones | `[e.g., 50% kickoff / 50% final report]` |
| Quote Validity | `[30 days]` |
| Optional Add-Ons | `[Source code review / Retest #2 / Threat modeling]` |

---

*Template maintained by [SecWaypoint](https://secwaypoint.com) (MIT License). Compare vetted VAPT firms or request private quotes under NDA at [secwaypoint.com/post-project](https://secwaypoint.com/post-project).*
