# 00-04 — RISK MANAGEMENT PLAN

`Project-CareLink_00-04_Risk-Management-Plan_v1.0`

> `[Applied knowledge: Ch 21.2 What risk management is · Ch 21.3 The seven ISO risk management principles · Ch 21.4 The five components of a Risk Management Plan · Ch 21.5 Four risk identification methods · Ch 22.2 Quantitative and qualitative risk analysis · Ch 22.3 The four risk response strategies]`

---

## 1. The seven ISO principles applied to this project

| # | ISO principle | How CareLink implements it |
|---|---|---|
| 1 | Risk management **creates and protects value** | Every risk in the register must name the `BO-xx` it threatens; a risk that threatens no objective is removed from the register |
| 2 | It is an **integral part** of all organisational processes | Risk is reviewed at every fortnightly Project Board, not as a separate end-of-project activity |
| 3 | It is **part of decision making** | No gate G1–G6 is approved while a High risk lacks an approved response |
| 4 | It **explicitly addresses uncertainty** | Risks with high uncertainty (RSK-03, RSK-07) are analysed quantitatively using EMV, not scored qualitatively alone |
| 5 | It is **systematic, structured and timely** | Four fixed identification methods (section 4); a fixed scoring scale (section 3); a fixed review cadence |
| 6 | It is based on the **best available information** | Every risk records its evidence source and confidence level; unvalidated beliefs are linked to an `ASM-xx` |
| 7 | It is **tailored** to the organisation | Risk appetite thresholds are calibrated to RCS's scale (AUD 22m turnover, 1.0 FTE IT), not imported from a large-enterprise framework |

---

## 2. The five components of the plan

| Component | Content for CareLink |
|---|---|
| **1. Methodology** | Identify using four methods (section 4) → qualitative analysis for all risks, quantitative for those scoring ≥ 12 → response planning using the four strategies → monitor through the RAID log |
| **2. Roles and responsibilities** | Risk Owner is always a **named individual**, never a department. The PM owns the process. ST-08 Sandra Kovac is Accountable for this plan |
| **3. Risk categories** | Six: Strategic · Operational · Technical · Data and Compliance · People and Change · External |
| **4. Scales and risk appetite** | Probability 1–5 × Impact 1–5 (section 3). Appetite: **no tolerance** for compliance risk scoring ≥ 12; **conditional tolerance** for schedule risk scoring ≤ 12 |
| **5. Budget and contingency** | Contingency reserve of 8% of project budget = AUD 41,600, released by the Steering Committee, not held by the PM |

---

## 3. Scales

### Probability

| Score | Level | Interpretation |
|---|---|---|
| 1 | Very low | < 10% — has never occurred at RCS |
| 2 | Low | 10–30% — rare in the sector |
| 3 | Medium | 31–55% — has occurred once at RCS |
| 4 | High | 56–80% — recurs in comparable projects |
| 5 | Very high | > 80% — near certain without intervention |

### Impact

| Score | Level | Cost | Schedule | Compliance | Participant service |
|---|---|---|---|---|---|
| 1 | Negligible | < 5k | < 1 week | Internal observation | No effect |
| 2 | Minor | 5–15k | 1–2 weeks | Internally detected, self-corrected | Disruption < 2 hours |
| 3 | Moderate | 15–40k | 3–4 weeks | Minor NC at audit | Disruption 2–8 hours |
| 4 | Major | 40–90k | 5–8 weeks | Major NC requiring a remediation plan | Disruption 1–3 days |
| 5 | Severe | > 90k | > 8 weeks | Risk to practice registration | Disruption > 3 days, or a safety incident |

### Rating bands

1–5 Low (tolerate) · 6–11 Medium (monitor) · 12–16 High (must respond, report to Steering) · 17–25 Very high (respond immediately, report to Board)

---

## 4. The four identification methods in practice

> The point is that these four methods **do not substitute for each other — they compensate for each other's blind spots**. What follows is how each was run and what only that method found.

| # | Method | How it was run at RCS | Finding unique to this method |
|---|---|---|---|
| 1 | **Brainstorming** | 90-minute session on 20 Feb 2026 with nine people (BA, PM, ST-03, ST-04, ST-08, ST-09, ST-12 and two developers); silent round-robin writing for the first 10 minutes to prevent anchoring on the first speaker | **RSK-04** — coordinator resistance driven by fear of individual productivity measurement. Nobody had written this down anywhere; it only surfaced in the room |
| 2 | **Checklist / prompt list** | Worked systematically through the six risk categories in section 2 using standard prompt questions, supplemented with a community-services sector risk checklist | **RSK-09** — the seven-year record retention obligation. It sits in the Compliance category and nobody raised it unprompted |
| 3 | **SME interviews** | Four semi-structured 45-minute interviews: ST-08 (compliance), ST-09 (claims), ST-12 (IT), ST-06 (Regional area) | **RSK-05** — 23% of service locations have unreliable coverage. Only ST-06 knew this figure, and it led directly to CON-05 |
| 4 | **Document analysis** | Reviewed NCR-2025-03, the June 2025 audit report, the FY2026 finance incident log, and the post-mortem of the failed 2023 CRM project | **RSK-02** (source data quality) and **RSK-11** (precedent of a failed rollout caused by cutting training). Both were documented; nobody remembered to mention either |

**Sequencing used:** 4 → 2 → 1 → 3. *Documents first to load the facts → checklist for breadth of coverage → brainstorming to surface the unspoken → interviews to go deep by specialism.* Results were then consolidated and de-duplicated, and each risk owner confirmed their own scores. **31 raw risks → 14 after consolidation.**

---

## 5. Initial risk register

| ID | Risk | Category | BO threatened | P | I | Score | Rating | Strategy | Response action | Risk Owner | Residual |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **RSK-01** | Coordinators cannot commit 4 hours per week to Phases 2 and 8 because of operational pressure | People | BO-01 | 4 | 3 | **12** | High | **Mitigate** | ST-03 commits in writing to blocking diaries; engage 0.4 FTE operational cover for six peak weeks (AUD 12k from contingency) | ST-03 Fiona Grady | 6 |
| **RSK-02** | Participant data in Excel contains more errors than estimated, causing migration to fail | Data | BO-02, BO-03 | 4 | 4 | **16** | High | **Mitigate** | Run data profiling early at Phase 4 rather than Phase 9; make ASM-04 a mandatory validation item before gate G2 | ST-12 Michael Chen | 8 |
| **RSK-03** | The funding body changes the claim file format mid-project | External | BO-02 | 3 | 4 | **12** | High | **Transfer (partial) + Mitigate** | Build the claim module around a configurable mapping table rather than hard-coded logic; subscribe to regulatory change notifications; contract the vendor to supply format updates for 12 months | ST-09 Colin Baptiste | 6 |
| **RSK-04** | Coordinators and support workers resist, believing the system exists to monitor individual productivity | People | BO-01, BO-03 | 4 | 4 | **16** | High | **Mitigate** | Publish a transparent commitment at kick-off that CareLink data will not be used for individual performance assessment for the first 12 months, signed by ST-01; ST-05 acts as champion; involve support workers in design from Phase 2 | ST-03 Fiona Grady | 8 |
| **RSK-05** | Loss of mobile coverage at 23% of Regional service locations renders the field application unusable | Technical | BO-03 | 5 | 4 | **20** | Very high | **Mitigate** | Convert into a mandatory requirement: offline capture with sync on reconnection → becomes a Must-have NFR at Phase 6; field-test at the three worst locations during Sprint 2 | ST-12 Michael Chen | 8 |
| **RSK-06** | Budget breach of CON-01 through unbudgeted licence cost | Strategic | *(all)* | 3 | 4 | **12** | High | **Mitigate** | Validate ASM-01 before 28 Feb 2026; obtain a licence quotation valid for six months ahead of gate G2 | ST-02 Raj Patel | 4 |
| **RSK-07** | Go-live is not achieved before the July 2027 audit (CON-06) | Operational | BO-04 | 3 | 5 | **15** | High | **Mitigate** | Target go-live at March 2027, creating a four-month buffer; if gate G4 slips by more than three weeks, trigger the de-scope option (remove PP-07 from release 1) | PM | 6 |
| **RSK-08** | 1.0 FTE IT (CON-07) is insufficient to operate the platform after handover | Operational | BO-04 | 4 | 3 | **12** | High | **Mitigate + Transfer** | Cap configuration complexity; train two business super-users (ST-04, ST-05) as tier-one support; purchase a 12-month partner support agreement | ST-12 Michael Chen | 6 |
| **RSK-09** | The design fails to meet the seven-year record retention obligation and participant access rights | Compliance | BO-04 | 3 | 5 | **15** | High | **Avoid** | Build retention, deletion and record-extraction requirements into the data design at Phase 4 rather than retrofitting; ST-08 reviews and signs before gate G3 | ST-08 Sandra Kovac | 5 |
| **RSK-10** | Support workers lack capable devices (ASM-03 proves false) | Technical | BO-03 | 2 | 4 | **8** | Medium | **Mitigate** | Include a device question in the Phase 2 survey; if below 85%, activate shared-device provision at the three regional offices | ST-03 Fiona Grady | 4 |
| **RSK-11** | The 2023 CRM failure repeats because training is cut when the budget tightens | People | *(all)* | 3 | 4 | **12** | High | **Avoid** | Ring-fence AUD 38k of training budget as a non-transferable line; make 90% user training completion a mandatory gate G5 condition | ST-01 Helen Marsden | 4 |
| **RSK-12** | Scope expands during Phase 7 as stakeholders add new requirements | Operational | *(all)* | 4 | 3 | **12** | High | **Mitigate** | Enforce DEC-03 (every requirement traces to a `BO-xx`); hard baseline at G3; all additions route through a `CR-xx` and the Project Board | BA | 6 |
| **RSK-13** | Subcontractors (ST-14) do not follow the new recording process, creating data gaps | External | BO-02, BO-04 | 3 | 3 | **9** | Medium | **Accept with monitoring** | Retain the manual process for subcontractors in release 1; bring into release 2; monitor the missing-data rate monthly | ST-03 Fiona Grady | 9 |
| **RSK-14** | Participants and families react negatively to a chatbot channel, perceiving reduced human contact | People | BO-05 | 3 | 3 | **9** | Medium | **Mitigate** | Consult ST-10 from Phase 2; design a mandatory "speak to a person" exit at every conversational step → becomes a `RULE` at Phase 6 | ST-03 Fiona Grady | 4 |

---

## 6. Quantitative analysis for risks scoring ≥ 12

> `[Applied knowledge: Ch 22.2 — Quantitative risk analysis]`
> **Expected Monetary Value (EMV) = Probability (%) × Monetary impact (AUD)**

| ID | Probability | Estimated impact (AUD) | EMV before response | Response cost | EMV after response | Net benefit |
|---|---|---|---|---|---|---|
| RSK-05 | 85% | 96,000 *(rebuild of field module plus six-week delay)* | **81,600** | 9,500 | 16,300 | **+55,800** |
| RSK-02 | 65% | 74,000 *(manual data remediation workstream)* | **48,100** | 14,000 | 18,500 | **+15,600** |
| RSK-04 | 60% | 68,000 *(low adoption, benefits not realised)* | **40,800** | 7,200 | 13,600 | **+20,000** |
| RSK-07 | 45% | 85,000 *(manual audit preparation plus NC exposure)* | **38,250** | 0 *(schedule management)* | 12,800 | **+25,450** |
| RSK-09 | 40% | 110,000 *(retrospective compliance remediation)* | **44,000** | 5,000 | 8,800 | **+30,200** |
| RSK-01 | 70% | 22,000 *(Phase 2 and Phase 8 delay)* | **15,400** | 12,000 | 5,500 | −2,100 ⚠️ |
| RSK-06 | 45% | 46,000 | **20,700** | 1,200 | 6,900 | **+12,600** |
| RSK-11 | 50% | 62,000 | **31,000** | 0 *(budget ring-fence)* | 9,300 | **+21,700** |
| RSK-08 | 60% | 31,000 | **18,600** | 18,000 *(support agreement)* | 7,400 | −6,800 ⚠️ |
| RSK-03 | 40% | 54,000 | **21,600** | 3,500 | 8,100 | **+10,000** |
| RSK-12 | 65% | 35,000 | **22,750** | 0 *(process discipline)* | 10,500 | **+12,250** |
| | | **Total EMV before** | **382,800** | **70,400** | **117,700** | **+194,700** |

> **Two deliberate exceptions.** RSK-01 and RSK-08 show a negative net benefit on pure EMV. I still recommend responding to both.
>
> RSK-01 does not only cost money — it destroys the quality of the Phase 2 investigation data, a consequence that cannot be monetised but undermines the foundation of everything downstream. RSK-08 occurs after handover, where impact persists for years rather than ending with the project, so a single-period EMV model systematically understates it.
>
> **This is the clearest illustration of the limit of quantitative analysis: it does not replace judgement, it makes judgement transparent.**

---

## 7. Monitoring cycle

| Activity | Frequency | Responsible |
|---|---|---|
| Update risk status in the RAID log | Continuous | Each Risk Owner |
| Review all High and Very high risks | Fortnightly at Project Board | PM |
| Review the full register and identify new risks | At each gate G1–G6 | BA and PM |
| Re-run the four identification methods | At G2 and G4 | BA |
| Risk report to Steering | Monthly | PM |
