# SEBI CSCRF & India DPDP Act Readiness Checklist (2026–2027)

> Practical planning checklist for Indian BFSI firms, stock brokers, AMCs, NBFCs, fintechs, and SaaS teams preparing for **SEBI CSCRF** audits, **CERT-In** empanelled VAPT, and **India DPDP Act** enforcement milestones. *Always verify latest circular deadlines directly against official SEBI, CERT-In, and MeitY publications.*

## 1. Organization Profile

- **Entity Type:** `[Stock Broker / DP / AMC / AIF / RTA / NBFC / FinTech / SaaS Enterprise]`
- **SEBI CSCRF Category (if applicable):** `[MII / Qualified RE / Mid-Size RE / Small-Size RE / Self-Certification RE]`
- **Existing CERT-In Auditor Engaged?** `[Yes / No / Shortlisting]`
- **Target Audit / ATR Submission Date:** `[YYYY-MM-DD]`

## 2. CERT-In Empanelled Audit Requirements

- [ ] Confirm auditor is **actively listed** on the official CERT-In empanelled organizations directory on the engagement start date *(verify legal entity name + validity dates)*.
- [ ] Confirm auditor independence (auditor cannot simultaneously manage or build the controls being audited).
- [ ] Ensure **manual VAPT** covers web apps, APIs, mobile apps, external/internal network, cloud configuration, and critical vendor integrations.
- [ ] Confirm closure audit / retest cycle is included in the quote so open Critical/High items do not delay Action Taken Report (ATR) filing.
- [ ] Verify written log-retention & data-residency commitment (India storage / secure deletion confirmation).

## 3. SEBI CSCRF Core Technical Readiness

- [ ] Asset inventory maintained across IT, cloud, endpoints, APIs, and third-party SaaS/vendors.
- [ ] VAPT & red-team schedules documented and tracked against entity category frequency.
- [ ] Software Bill of Materials (**SBOM**) and API inventory tracked for critical customer-facing systems.
- [ ] SOC / MDR monitoring (in-house, Market SOC, or managed SOC) configured with 24x7 alerting & documented escalation SLA.
- [ ] Incident response playbook covers mandatory **CERT-In 6-hour incident reporting** criteria and 180-day log retention in India.
- [ ] AI/ML usage inventory & vulnerability assessment reviewed where applicable to production workflows.
- [ ] Board / IT Committee sign-off process prepared for Audit Reports and Action Taken Reports (ATR).

## 4. DPDP Act Technical Safeguards Check

- [ ] Personal data inventory mapped (what personal data is collected, where stored, who processes it).
- [ ] Encryption at rest and in transit verified across databases, object storage, and backups.
- [ ] Role-based access control (RBAC) + MFA enforced for all systems touching personal data.
- [ ] Notice & consent records auditable; data erasure/deletion workflow tested.
- [ ] Breach notification workflow drafted (internal triage + Data Protection Board / affected Data Principals).
- [ ] Third-party Data Processor contracts updated with security safeguards and breach-notification SLAs.

## 5. Questions Before Signing an Auditor

1. Will you share your exact **CERT-In empanelment validity date** and legal entity name?
2. Who actually performs the manual testing (in-house senior testers vs junior contractors)?
3. How many retest rounds and executive sign-off calls are included for the fixed fee?
4. Do your deliverables map directly to **SEBI CSCRF annexures / ATR format**?

---

*Run the free interactive check: [SEBI CSCRF & DPDP Readiness Scorecard](https://secwaypoint.com/tools/india-compliance-check) · Read: [CERT-In Empanelled Auditors Guide](https://secwaypoint.com/guides/cert-in-empanelled-auditors-guide)*
