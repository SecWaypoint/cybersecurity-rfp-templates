# MSSP / MDR RFP Questionnaire (25 Essential Questions)

> Send these 25 questions to every shortlisted Managed SOC / MDR vendor so proposals can be compared apples-to-apples on actual coverage, response authority, data ownership, and exit terms.

## A. Detection & Monitoring Coverage
1. Which telemetry sources are included in your base fee (EDR, SIEM, firewall, cloud IAM, SaaS/M365, identity/Entra ID, email, OT)?
2. Do you operate **24x7x365 human analyst coverage** (follow-the-sun SOC), or alert-forwarding only outside business hours?
3. What is your **bring-your-own-tool (BYOT)** vs bundled-platform support (e.g., CrowdStrike, SentinelOne, Defender, Splunk, Microsoft Sentinel, Wazuh)?
4. How do you tune detections and suppress false positives for our specific environment during the first 90 days?
5. Do you include threat hunting — and is it hypothesis-driven human hunting or automated scheduled queries?

## B. Response Authority & SLAs
6. What are your **contractual** (not marketing) SLAs for:
   - Mean Time to Acknowledge (MTTA) for Critical / High alerts?
   - Mean Time to Respond / Contain (MTTR)?
7. Are your analysts authorized to perform **active containment** (isolate host, disable user, block IP, revoke tokens) without waiting for customer sign-off?
8. What happens at 3:00 AM on a Sunday during an active ransomware event? Show your exact escalation matrix.
9. Is **full Incident Response (IR) retainer / forensics** included, or billed separately at hourly emergency rates?
10. What monthly financial credit or SLA remedy applies if contractual response times are missed?

## C. Transparency, Staffing & Certifications
11. Where are your **physical SOC delivery centers** located, and will our logs leave our required country/region?
12. What is your analyst-to-customer ratio and average Tier-2/Tier-3 analyst tenure?
13. Is any portion of monitoring or night-shift triage **subcontracted** to a third party?
14. Which current independent certifications do you hold for the SOC itself (`SOC 2 Type II`, `ISO/IEC 27001`, `CREST SOC`, `CERT-In`, `FedRAMP`)?
15. Will you provide a **sample anonymized monthly executive report** and **sample incident ticket** before signing?

## D. Architecture, Data Ownership & Privacy
16. **Who owns the SIEM instance, detection rules, and raw logs** — Client or Vendor?
17. What is your default **hot vs cold log retention** (e.g., 90 days hot / 180–365 days cold) and cost per extra TB?
18. How do you handle sensitive fields (PII, credentials, payment data) during ingestion and ticket notes?
19. Are there API/webhook integrations into our Jira, ServiceNow, Slack, Teams, or PagerDuty?
20. Do you sign a **Mutual NDA** and **Data Processing Addendum (DPA)** covering GDPR, DPDP, or HIPAA as applicable?

## E. Commercials, Onboarding & Exit Terms
21. How is pricing structured (per endpoint, per identity, per GB/day ingested, or flat tier)? What triggers surprise overage fees?
22. What is the **onboarding timeline**, one-time setup fee, and internal effort required from our team?
23. What is the minimum contract term, annual renewal price cap, and early-termination notice period?
24. **Exit & portability clause:** When the contract ends, do we retain exported raw logs, case history, and custom detection rules at zero extra fee?
25. Can you provide 2 reference customers of similar size, tech stack, and regulatory profile?

---

*Compare options: [SOC as a Service vs In-House SOC](https://secwaypoint.com/guides/soc-as-a-service-vs-in-house-soc) · Request private quotes: [secwaypoint.com/post-project](https://secwaypoint.com/post-project)*
