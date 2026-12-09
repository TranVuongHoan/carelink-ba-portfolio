# 00-01 — PROJECT CHARTER

`Project-CareLink_00-01_Project-Charter_v1.0`

> `[Applied knowledge: Ch 1.1 The nature of BA work · Ch 1.3 Scope of BA work · Ch 20.1 The five project phases and the BA's role · Ch 20.2 BA–PM collaboration and role boundaries · Ch 16.1 Impact Analysis and POPIT, applied at a preliminary level to bound impact]`

---

## 1. Document control

| Field | Value |
|---|---|
| Project name | **Project CareLink** |
| Project code | RCS-2026-PRJ-014 |
| Organisation | Riverbend Care Services Pty Ltd (RCS), Adelaide SA |
| Project Sponsor | ST-01 — Dr Helen Marsden, Chief Executive Officer |
| Business Owner | ST-03 — Fiona Grady, Service Delivery Manager |
| Lead Business Analyst | *(author of this document)* |
| Version | v1.0 — approved at Board Meeting, 14 Feb 2026 |
| Effective date | 17 Feb 2026 |
| Planned duration | 14 months (17 Feb 2026 → 30 Apr 2027) |

---

## 2. Business context

RCS provides disability support and aged-care services across three geographic regions in South Australia, with 180 staff, 400 participants and FY2026 revenue of AUD 22.1 million.

Over three years revenue grew **21.4%** while the net surplus margin fell from **3.4% to 1.5%**. The cause is not service pricing, which is set externally by the funding body, but **administrative cost growing faster than scale**: administrative cost per participant rose from AUD 7,719 to AUD 8,450, an increase of 9.5%.

The underlying cause has been preliminarily identified: RCS operates through a fragmented set of tools — Microsoft Excel, Outlook, paper records and the MYOB accounting package — with no single source of truth. Each 10% increase in scale produces a near-linear increase in manual effort rather than being absorbed by a system.

---

## 3. Confirmed pain points

| ID | Pain point | Existing quantitative evidence | Source |
|---|---|---|---|
| **PP-01** | Rostering performed manually in Excel and by telephone | 11.0 hours per week per coordinator spent on pure administration; 6.0% of shifts missed or allocated late | Operational report Q1–Q2 FY2026 |
| **PP-02** | Participant data spread across four stores | Estimated 14% duplicate records; no single source of truth | IT data inventory, Nov 2025 |
| **PP-03** | Support workers record shifts on paper and re-key 2–5 days later | Mean data latency 3.4 days | Sample of 200 shifts, Oct–Dec 2025 |
| **PP-04** | Claim preparation is manual and format-sensitive | 9.0% of claims rejected; rework cost AUD 180,000 per year | FY2026 ledger reconciliation |
| **PP-05** | No real-time view of participant plan budget consumption | Two budget overruns identified after the fact, AUD 47,000 unrecoverable | Finance incident log FY2026 |
| **PP-06** | Audit evidence is fragmented and must be reconstructed manually | One non-conformance at the June 2025 audit; 68 staff hours to assemble evidence | NCR-2025-03 |
| **PP-07** | Families telephone the office repeatedly with the same questions | 40% of inbound calls fall into six question types; approximately 310 calls per month | Switchboard, three-month average |

---

## 4. Business objectives

| ID | Objective | Closes | Measured by (set in Phase 1) |
|---|---|---|---|
| **BO-01** | Reduce coordinator administrative time by 30% within 12 months of go-live | PP-01, PP-03 | KPI-01, KPI-02 |
| **BO-02** | Reduce the claim rejection rate below 2.0% | PP-04, PP-02 | KPI-05, KPI-06 |
| **BO-03** | Reduce service-record data latency below 24 hours | PP-03, PP-05 | KPI-03, KPI-04 |
| **BO-04** | Achieve the next practice-standards audit with zero major non-conformances | PP-06, PP-02 | KPI-08, KPI-09 |
| **BO-05** | Reduce repeat switchboard calls by 35% | PP-07 | KPI-11 |

> **BA note.** BO-01 to BO-05 are **directional statements** at this stage. They become measurable only once attached to critical success factors and KPIs in deliverable `01-03`, and become a financial commitment only after the Business Case at Phase 3. The Charter commits to no monetary figure.

---

## 5. Scope

### 5.1 In scope

| Business area | Description | Related |
|---|---|---|
| Referral and Intake | Receive referrals, screen eligibility, create participant records | PP-02 |
| Rostering and Allocation | Build schedules, allocate support workers, handle shift changes | PP-01 |
| Service Delivery Recording | Record shifts in the field, progress notes, supporting evidence | PP-03, PP-06 |
| Claim Preparation | Prepare, validate and export payment data to the funding body | PP-04 |
| Operational Reporting | Operational reporting and participant plan budget tracking | PP-05 |
| Self-service FAQ | Automated response channel for participants and families | PP-07 |

### 5.2 Out of scope — with reasons

A scope exclusion without a reason is an invitation to reopen it. Each exclusion below carries its justification so it can be defended at Phase 7 when pressure to expand arrives.

| Item | Reason for exclusion |
|---|---|
| Accounting system and general ledger (MYOB) | Data export only; replacing MYOB is a separate finance project |
| Payroll and formal timesheets | Owned by HR; CareLink supplies hours data as reference input only |
| Clinical content and clinical decision support | Beyond the current regulatory scope of RCS; requires separate clinical governance |
| Network infrastructure and endpoint device upgrades | Independent IT project with its own FY2027 budget |
| Public website and marketing | No link to any confirmed pain point |
| Direct two-way API integration with the funding body | Not currently licensable; this phase exports files to the published format only |

---

## 6. Constraints

| ID | Constraint | Impact |
|---|---|---|
| **CON-01** | Budget ceiling AUD 520,000 over 14 months, licences included | Constrains the Build option; favours configuration on an existing platform |
| **CON-02** | No participant-facing service interruption longer than 2 hours in any deployment window | Rules out a big-bang cutover; decided at Phase 9 |
| **CON-03** | Participant data must be stored within Australian jurisdiction | Constrains cloud environment region |
| **CON-04** | Support workers use personal phones only (BYOD); no corporate devices issued | Field solution must run in a browser on a personal device and stay lightweight |
| **CON-05** | 23% of service locations in the Regional area have unreliable mobile coverage | Requires offline capability — becomes an NFR at Phase 6 |
| **CON-06** | Next practice-standards audit: July 2027 | Hard milestone; fixes the latest acceptable go-live date, allowing three months of stable running |
| **CON-07** | Internal IT capacity is 1.0 FTE | Limits acceptable operational complexity after handover |

---

## 7. Assumptions

| ID | Assumption | Consequence if false | Validator | Validate by |
|---|---|---|---|---|
| **ASM-01** | RCS already holds Microsoft 365 Business Premium licences for all office staff | Unbudgeted licence cost, breaching CON-01 | ST-12 Michael Chen | 28 Feb 2026 |
| **ASM-02** | The funding body retains the current claim file format for the next 18 months | Claim Preparation module must be rebuilt | ST-09 Colin Baptiste | 15 Mar 2026 |
| **ASM-03** | At least 85% of support workers have a smartphone capable of running a modern web application | Device investment required, breaching CON-01 | ST-03 Fiona Grady | 31 Mar 2026 *(validated by survey at Phase 2)* |
| **ASM-04** | Existing participant data in Excel is of sufficient quality to migrate after cleansing | A manual data remediation workstream is created | ST-08 Sandra Kovac | 30 Apr 2026 *(validated by profiling at Phase 4)* |
| **ASM-05** | The three coordinators can each commit 4 hours per week to the project during Phases 2 and 8 | Investigation and UAT schedules extend | ST-03 Fiona Grady | 24 Feb 2026 |
| **ASM-06** | The Board will approve configuration on a low-code platform over purchase of sector-specific software | Options appraisal at Phase 3 must be reopened | ST-13 Board | 30 May 2026 *(decision at gate G2)* |

---

## 8. Milestones and stage gates

| Gate | Name | Planned | Exit condition | Decision authority |
|---|---|---|---|---|
| **G0** | Charter approval | 14 Feb 2026 | Charter signed; discovery budget released | ST-13 Board |
| **G1** | Problem validated | 10 Apr 2026 | `02-12` Problem Statement accepted by the Business Owner; ASM-03 validated | ST-01, ST-03 |
| **G2** | Investment approved | 29 May 2026 | `03-05` Business Case approved by the Board | ST-13 Board |
| **G3** | Requirements baselined | 24 Jul 2026 | `06-01` Requirements Catalog signed; RTM initiated | ST-03, ST-08 |
| **G4** | Build complete | 18 Dec 2026 | Four sprints complete; sprint exit criteria met | ST-03, ST-12 |
| **G5** | UAT passed / Go-live decision | 26 Feb 2027 | `08-07` Test Execution Report recommends Go | ST-01, ST-03, ST-08 |
| **G6** | Benefits confirmed and closure | 30 Apr 2027 | Hypercare complete; Benefits Plan in operation *(delivered as `09-05` — the charter's reference to `09-06` pre-dated deliverable numbering)* | ST-01, ST-13 |

---

## 9. The Business Analyst role on this project

> `[Applied knowledge: Ch 20.2 — BA–PM collaboration and role boundaries]`

| Responsibility | BA | PM |
|---|---|---|
| Define the **problem** and its root causes | **Leads** | Consulted |
| Define the **solution** and the requirements | **Leads** | Consulted |
| Schedule, budget, resourcing | Consulted | **Leads** |
| Project risk management | Contributes business risks | **Leads the register** |
| Business stakeholder management | **Leads** | Shares |
| Vendor and contract management | Not involved | **Leads** |
| Design and sign the requirements baseline | **Leads** | Approves schedule impact |
| UAT scenarios and acceptance criteria | **Leads** | Coordinates resources |
| Go / No-Go decision | Recommends | Recommends |
| Post-go-live benefits realisation | **Leads** | Hands over and withdraws |

> **Agreed boundary.** The PM owns *when and how much*; the BA owns *what and why*. Every scope change passes through the BA first for business impact assessment, then to the PM for schedule and cost assessment.

---

## 10. Decisions taken at gate G0

| ID | Decision | Rationale | Date |
|---|---|---|---|
| **DEC-01** | The project runs a hybrid model: linear analysis and design (Phases 0–6), sprint-based build (Phase 7) | A full business case is required before funds are released (CON-01), but rapid feedback from field users is also required | 14 Feb 2026 |
| **DEC-02** | All analysis documents are held in SharePoint under a single naming convention; no email attachments | Traceability requirement arising from audit exposure (PP-06) | 14 Feb 2026 |
| **DEC-03** | Every requirement must trace to at least one `BO-xx`; requirements that cannot be traced are rejected at Phase 6 | Systematic scope-creep control | 14 Feb 2026 |

---

## 11. Approval

| Role | ID | Name | Signature | Date |
|---|---|---|---|---|
| Project Sponsor | ST-01 | Dr Helen Marsden | ☐ | |
| Business Owner | ST-03 | Fiona Grady | ☐ | |
| Chief Financial Officer | ST-02 | Raj Patel | ☐ | |
| Board Chair | ST-13 | *(Board representative)* | ☐ | |
