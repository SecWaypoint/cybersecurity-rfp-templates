# Incident Response (DFIR) Retainer RFP & SLA Template

> Use this template when shortlisting Digital Forensics & Incident Response (DFIR) firms for an annual readiness retainer.
> Customize scope, hours, and SLAs interactively with the free [Cybersecurity RFP & SOW Builder](https://secwaypoint.com/tools/rfp-generator?engagement=dfir).

## 1. Organization & Environment Snapshot

- **Organization Name:** `[Company Name or "Confidential — Shared Under NDA"]`
- **Primary Locations / Timezones:** `[e.g., India (IST), US (EST/PST), EU (CET)]`
- **Total Endpoints / Identities:** `[e.g., ~450 laptops, 60 servers, 520 cloud IAM users]`
- **Core Stack:** `[EDR: CrowdStrike / Defender / SentinelOne | Cloud: AWS / Azure / GCP | Email: M365 / Google Workspace | SIEM: Splunk / Sentinel / None]`
- **Regulatory Drivers:** `[CERT-In 6-Hour Reporting / DPDP Act / GDPR 72-Hour / SEC 4-Day / HIPAA / Cyber Insurance Policy]`
- **Cyber Insurance Carrier (if applicable):** `[Carrier Name — confirm panel approval]`

## 2. Retainer Structure & Response SLAs

| Requirement | Expected Commitment | Vendor Response |
|---|---|---|
| Initial Phone / Bridge Response (P1 Critical) | `<= [15–30 minutes]`, 24x7x365 | `[Confirm + escalation path]` |
| Remote IR Analyst Engagement | `<= [1–2 hours]` of P1 activation | `[Confirm]` |
| Onsite Deployment (if required) | `<= [24–48 hours]` to `[City/Region]` | `[Confirm + travel pass-through]` |
| Named Lead Incident Commander | Yes — assigned before any incident | `[Role / location / certs]` |
| Annual Retainer Hours Included | `[e.g., 40 / 80 / 120 hours]` | `[Confirm hourly burn rates]` |
| Unused Hours Policy | Rollover or convertible to tabletop / readiness | `[Specify exact terms]` |

## 3. Core Capabilities Checklist (In Scope)

- [ ] **Ransomware & Extortion Response:** Containment playbooks, decryptor triage, threat-actor negotiation guidance *(confirm legal counsel approval requirements)*.
- [ ] **Business Email Compromise (BEC) & Identity Abuse:** M365 / Entra ID / Google Workspace mailbox forensics, OAuth token hunting, and session revocation.
- [ ] **Cloud Forensics:** AWS CloudTrail, Azure Activity Logs, GCP Audit Logs, Kubernetes pod capture, and compromised IAM key eradication.
- [ ] **Endpoint & Network Forensics:** Memory capture, disk imaging, malware reverse engineering, and timeline reconstruction.
- [ ] **Regulatory & Evidence Preservation:** Forensically sound chain-of-custody logs suitable for legal counsel, insurers, auditors, and regulators (e.g., CERT-In / GDPR).

## 4. Mandatory Vendor Questionnaire

1. Are you pre-approved on our **cyber insurance carrier's DFIR panel** (or willing to onboard prior to contract signature)?
2. During a real breach, who actually leads containment — **full-time senior W-2 / salaried responders** or overflow subcontractors?
3. What **pre-incident onboarding** is included in Year 1 (runbook review, emergency contact cards, log-source readiness check, out-of-band comms channel)?
4. How do you charge for **after-hours / weekend / P1 surge hours** once prepaid retainer hours are exhausted?
5. Will you contractually work under **outside legal counsel (attorney-client privilege / work-product structure)** when instructed?
6. Can unused retainer hours be spent on **tabletop exercises, IR playbook updates, or threat hunting** instead of expiring?
7. What **data retention & destruction** SLA applies to forensic images, memory dumps, and credentials after case closure?
8. What is your **minimum guaranteed notice** to terminate or renew the retainer, and are there multi-year lock-ins?

## 5. Annual Deliverables (Peace-Time & Incident)

- [ ] Kickoff **Onboarding & Readiness Memo** (contacts, escalation tree, log gaps, EDR/cloud access prerequisites).
- [ ] **`[1]` Annual Tabletop Exercise** (ransomware, BEC, or cloud breach scenario) with executive readout & prioritized action items.
- [ ] **Post-Incident Forensic Report (within `[10]` business days of containment):** Root-cause analysis, attacker timeline, IOCs, blast radius, and hardened remediation plan.
- [ ] **Executive / Board Summary** suitable for cyber insurers, customers, and regulators.

## 6. Commercial Comparison Matrix

| Cost Component | Vendor Quote |
|---|---|
| Annual Base Retainer Fee | `[Currency + Amount]` |
| Prepaid Response Hours Included | `[X hours]` |
| Overage Hourly Rate (Standard / Emergency) | `[Rate / Rate]` |
| Tabletop Exercise (Included or Add-On) | `[Included / Amount]` |
| Travel & Onsite Expenses | `[At cost / Cap]` |
| Minimum Term & Cancellation Notice | `[12 months / 30 days]` |
| Quote Validity | `[30 days]` |

---

*Template maintained by [SecWaypoint](https://secwaypoint.com) (MIT License). Shortlist vetted DFIR & incident response firms privately under Mutual NDA at [secwaypoint.com/post-project](https://secwaypoint.com/post-project).*
