# 02-01 — INVESTIGATION PLAN

`Project-CareLink_02-01_Investigation-Plan_v1.0`
**Date:** 6 March 2026 · **Author:** Lead Business Analyst · **Approved by:** ST-03 Fiona Grady

> `[Applied knowledge: Ch 1.3 Scope of BA work · Ch 4.3 The seven-step statistical analysis methodology · Ch 4.4 Common pitfalls of quantitative methods · Ch 5.4 Common pitfalls of qualitative research · Ch 16.3 Challenges in determining requirements · Ch 10.6 Choosing the right model]`

---

## 1. Purpose

Phase 1 produced a set of **hypotheses**: that coordinators lose 11.0 hours a week to administration, that 9% of claims are rejected, that value leakage totals AUD 528,707 a year. None of those figures has yet been independently measured by this project — they were drawn from existing operational reports and ledger reconciliation, and each carries the assumptions of whoever produced it.

Phase 2 exists to **test those hypotheses, not to confirm them**. If the investigation finds the leakage is AUD 300,000 rather than AUD 528,707, that is a successful investigation and the Business Case is built on the smaller number.

The deliverable that closes this phase, `02-12` Problem Statement Report, is the gate G1 artefact. Its evidentiary standard is set here: **every `PP-xx` must be supported by at least two independent sources, at least one of which is quantitative.**

---

## 2. Extension to the coding convention

Phase 2 introduces two identifier types, now added to the project convention in the README:

| Prefix | Object | Example |
|---|---|---|
| `FND-xx` | Investigation Finding — a confirmed, evidenced statement about the current state | FND-07 |
| `UR-xx` | User Role — a distinct category of system user defined by task, environment and capability | UR-03 |

Candidate business rules discovered during investigation are recorded as `TR-xx` (**tacit rule**) and converted to formal `RULE-xx` identifiers at Phase 6, after validation.

---

## 3. Investigation questions

Each question names the pain point, assumption or issue it resolves. A technique that answers no question on this list is not run.

| ID | Investigation question | Resolves | Required confidence |
|---|---|---|---|
| **IQ-01** | How much coordinator time goes to which category of work, and how much of it is non-value-adding? | PP-01, KPI-01 baseline | Quantitative, ±5% at 95% confidence |
| **IQ-02** | What proportion of shifts are recorded within 24 hours of delivery? | PP-03, **ISS-03**, KPI-04 baseline | Quantitative, measured not estimated |
| **IQ-03** | What are the actual steps of the claim preparation process, and what undocumented rules govern it? | PP-04, **ISS-01** | Qualitative, exhaustive step inventory |
| **IQ-04** | Where in the claim process do the errors causing the 9% rejection rate originate? | PP-04 | Mixed — rejection data plus observation |
| **IQ-05** | Why does participant data diverge across the four stores, and what is the true duplicate rate? | PP-02, KPI-13 baseline | Quantitative — record-level matching |
| **IQ-06** | What do support workers experience as the real cost of paper recording? | PP-03 | Qualitative, with frequency counts |
| **IQ-07** | Do at least 85% of support workers have a device capable of running a modern web application? | **ASM-03**, RSK-10 | Quantitative, census-level response |
| **IQ-08** | Does self-reported digital confidence reflect observed capability? | **ASM-07**, RSK-15 | Mixed — survey plus observation |
| **IQ-09** | What are the six repeat enquiry types, and what proportion of calls do they represent? | PP-07, KPI-11 baseline | Quantitative — call log coding |
| **IQ-10** | How late does participant plan budget information reach the decision maker? | PP-05 | Quantitative — latency measurement |
| **IQ-11** | What evidence must be assembled for an audit, and where does it currently live? | PP-06 | Qualitative — document trace |
| **IQ-12** | What distinct user roles exist, and what does each need from a system? | Input to `02-11`, Phase 6 | Qualitative — role definition |

---

## 4. Technique selection

> The selection principle stated in `00-06` applies throughout: **a quantitative method for the figure, a qualitative method for the reason.** A figure without an explanation cannot be acted on; an explanation without a figure cannot be funded.

| IQ | Technique chosen | Why this one | Technique rejected, and why |
|---|---|---|---|
| IQ-01 | **Activity sampling** *(`02-02`)* | Produces a statistically defensible distribution of time that will withstand CFO scrutiny at gate G2 | *Interviews* — people systematically underestimate repetitive work. *Timesheets* — change the behaviour being measured and add burden to RSK-01 |
| IQ-02 | **Record audit** *(stream B of `02-02`)* | Direct measurement from the artefacts themselves; no self-report involved | *Asking coordinators* — they do not see the delay, only its consequences |
| IQ-03 | **Protocol analysis** *(`02-03`)* | Concurrent think-aloud surfaces steps the practitioner performs without conscious awareness — exactly what ISS-01 requires | *Process walkthrough in a meeting room* — produces the idealised process, not the real one. This is the single most common failure in process discovery |
| IQ-04 | Rejection-data analysis **plus** protocol analysis | The data says *which* claims fail; the observation says *why* | *Root cause workshop alone* — would produce opinion, not evidence. RCA at `02-09` consumes both inputs rather than replacing them |
| IQ-05 | **Record matching** on extracts from the four stores | Only record-level comparison yields a true duplicate rate | *IT's existing estimate of 14%* — provenance unknown, so it is treated as a hypothesis, not a finding |
| IQ-06 | **Focus group** *(`02-05`)* **plus storytelling** *(`02-04` §6)* | Group discussion surfaces shared experience; storytelling surfaces the exceptions and edge cases that shared experience smooths over | *Survey alone* — gives frequency without texture, and the open-text boxes will be left blank by a workforce with 2.0/5 workload headroom |
| IQ-07, IQ-08 | **Census survey** *(`02-06`, `02-07`)* | Requires a near-complete count, not a sample, because ASM-03 is a threshold question | *Sample survey* — a threshold of 85% cannot be resolved by a sample with a wide confidence interval |
| IQ-08 | Survey **plus field observation** | A self-report instrument cannot validate itself. ASM-07 exists precisely because self-report is suspect | *Survey alone* — would validate the assumption with the same instrument that created it |
| IQ-09 | **Call log coding** | Six categories must be derived from the calls themselves, not assumed | *Asking the switchboard* — recall bias favours memorable calls over frequent ones |
| IQ-10 | **Latency measurement** on budget reports | Direct measurement | — |
| IQ-11 | **Document trace** against NCR-2025-03 | Follows the actual audit request backwards to source | — |
| IQ-12 | **User role analysis** *(`02-11`)* synthesising all of the above | Roles emerge from observed behaviour, not from job titles | *Using the org chart* — job title and system role are not the same thing |
| All | **Facilitated workshop** *(`02-08`)* | Validates and prioritises findings with all stakeholder groups present before gate G1 | — |

---

## 5. Participation and sampling plan

### 5.1 The 35% allocation rule

`00-06` commits at least **35% of Phase 2 effort to support workers and participants**, regardless of management availability. This is a deliberate counterweight to the loudest-voice failure mode. Actual allocation:

| Group | BA days | Share | Activities |
|---|---|---|---|
| Support workers *(ST-07 cohort)* | 7.5 | **34.1%** | Focus group, storytelling, census survey, field observation |
| Participants and families *(ST-10)* | 1.0 | **4.5%** | Advisory group consultation, call log review |
| Coordinators *(ST-04/05/06)* | 5.0 | 22.7% | Activity sampling, interviews, workshop |
| Finance and compliance *(ST-08, ST-09)* | 3.5 | 15.9% | Protocol analysis, interviews, document trace |
| Management *(ST-01, ST-02, ST-03)* | 2.0 | 9.1% | Interviews, workshop |
| Analysis and synthesis | 3.0 | 13.6% | RCA, mind map, Problem Statement |
| **Total** | **22.0** | **100%** | |

Support workers and participants together receive **38.6%** of effort — the rule is met.

### 5.2 Sampling decisions

| Study | Population | Approach | Rationale |
|---|---|---|---|
| Activity sampling | 3 coordinators | **Census of the role** — all three observed | Only three exist; regional variation (CON-05) makes sampling two insufficient |
| Record audit (IQ-02) | 78,000 annual shifts | **Random sample, n=200** | Gives ±5.0% precision at 95% confidence on a proportion near 15% |
| Survey | 120 support workers | **Census attempt**, target ≥ 85% response | ASM-03 is a threshold question; see §5.3 |
| Focus group | 120 support workers | **Purposive, n=6** | Stratified by region (2 each) and tenure (2 under 1 year, 2 at 1–4 years, 2 over 4 years) |
| Storytelling | Long-tenure support workers | **Purposive, n=2** | Selected for length of service — they hold the exception cases |
| Interviews | All stakeholder groups | **Purposive, n=8** | One per decision-relevant perspective |
| Claim rejection analysis | 4,320 rejected claims FY2026 | **Full population** | Data already exists; no reason to sample |
| Duplicate matching | 400 participant records | **Full population** | Small enough to match exhaustively |
| Call log coding | ~3,720 annual calls | **Random sample, n=300** | Sufficient to stabilise category proportions |

### 5.3 Lifting survey response above the Phase 1 level

The Phase 1 culture survey achieved 51.7% among support workers (`01-01` §B.2) — the group facing the largest change was the least represented. Three changes are made:

1. The survey is distributed during **paid shift briefings**, not by email to personal addresses. This directly addresses the 2.0/5 workload headroom score.
2. It is **short** — 22 items, under 7 minutes, piloted and timed.
3. ST-05 Amara Okafor, already designated change champion, introduces it in person at each of the three regional briefings.

Target: ≥ 85% response. If the result falls below 75%, the ASM-03 threshold finding is reported with an explicit non-response caveat rather than presented as settled.

---

## 6. Bias and validity controls

### 6.1 Quantitative pitfalls

> `[Applied knowledge: Ch 4.4 — common pitfalls of quantitative methods]`

| Pitfall | Where it threatens this investigation | Control |
|---|---|---|
| **Observer effect** — people work differently while watched | Activity sampling; coordinators may suppress administrative work to appear efficient | Randomised prompt self-recording over 10 days rather than continuous shadowing; day 1 discarded as acclimatisation; results anonymised at individual level before leaving the BA |
| **Measuring what is easy rather than what matters** | Counting keystrokes instead of classifying work purpose | Work classification taxonomy agreed with ST-03 *before* observation begins (`02-02` §3) |
| **Correlation read as causation** | A region with high rejection rates also has low coverage — the second does not prove the first | Rejection analysis reports association only; causation is tested by RCA at `02-09` |
| **Survivorship bias** | Claim rework cost calculated only from claims that were resubmitted | Written-off claims counted separately; both lines shown in `01-01` A.4 |
| **Insufficient sample presented as precise** | Quoting "15.5%" without an interval | Every proportion in Phase 2 is reported with a 95% confidence interval |
| **Baseline drift** | FY2026 data mixed with FY2025 data of different definition | All baselines drawn from a single 12-month window, 1 Jul 2025 – 30 Jun 2026 |

### 6.2 Qualitative pitfalls

> `[Applied knowledge: Ch 5.4 — common pitfalls of qualitative research]`

| Pitfall | Where it threatens this investigation | Control |
|---|---|---|
| **Leading questions** | Interview guide implying the solution ("would an app help?") | Guide uses open, non-directive phrasing; reviewed by ST-08 before use; no technology named in any question |
| **Dominant voice in group settings** | Focus group where one senior worker sets the tone | Silent individual writing precedes every group discussion; facilitator uses round-robin, not open floor |
| **Managerial presence suppressing candour** | Support workers will not criticise rostering with a coordinator in the room | Focus group and storytelling run with **no management present**; this is non-negotiable |
| **Confirmation bias in the analyst** | I already have a hypothesis from Phase 1 and will hear evidence for it | Every finding records disconfirming evidence where it exists; a second reader (ST-08) reviews the coded themes independently |
| **Over-generalising from a vivid story** | One dramatic account becomes "what everyone experiences" | Qualitative themes are reported with frequency counts; single-source items are labelled as such |
| **Anonymity promised but not delivered** | Three coordinators cannot be anonymised in a three-person dataset | Stated honestly at the outset: coordinator-level data is attributable and will be shared with ST-03 in aggregate only. No false promise is made |

---

## 7. Ethics, consent and data handling

| Area | Control |
|---|---|
| Consent | Written consent for protocol analysis, interviews and storytelling. Verbal recorded consent for focus group. Survey participation is voluntary and anonymous |
| Participant data | **No participant-identifiable data leaves RCS systems.** All extracts for duplicate matching are pseudonymised by ST-12 before the BA sees them |
| Performance use | Reaffirmed in writing at every session: nothing gathered in Phase 2 is used for individual performance assessment. This is the operational expression of the RSK-04 response |
| Recording | Audio recording only with explicit consent; destroyed within 30 days of transcription |
| Storage | SharePoint project site only, per DEC-02. No local copies, no email attachments |
| Right to withdraw | Any participant may withdraw their contribution up to the date of the workshop (7 Apr 2026) |

---

## 8. Schedule

| Wk | Dates (2026) | Activity | Deliverable | Participants |
|---|---|---|---|---|
| W4 | 9–13 Mar | Data access, instrument design, pilot survey | `02-01`, `02-06` draft | BA, ST-12 |
| W4 | 11–13 Mar | Claim rejection data extraction and coding | Input to `02-03` | ST-09, ST-02 |
| W5 | 16–20 Mar | **Activity sampling week 1**; protocol analysis sessions 1–3 | `02-02`, `02-03` | ST-04/05/06, ST-09 |
| W5 | 17–19 Mar | Protocol analysis with ST-09 *(3 × 90 min)* | `02-03` | ST-09 |
| W6 | 23–27 Mar | **Activity sampling week 2**; survey in field; interviews 1–5 | `02-02`, `02-07`, `02-04` | All |
| W6 | 25 Mar | **Focus group** *(no management present)* | `02-05` | 6 support workers |
| W6 | 26 Mar | **Storytelling session** | `02-04` §6 | 2 senior support workers |
| W7 | 30 Mar – 3 Apr | Interviews 6–8; duplicate record matching; call log coding; field observation for ASM-07 | `02-04`, `02-07` | ST-01, ST-02, ST-10, ST-12 |
| W7 | 2–3 Apr | Analysis, root cause analysis, mind map, user role analysis | `02-09`, `02-10`, `02-11` | BA |
| W8 | **7 Apr** | **Facilitated workshop — half day** | `02-08` | All stakeholder groups |
| W8 | 8–9 Apr | Problem Statement Report drafting and review | `02-12` | BA, ST-03 |
| W8 | **10 Apr** | **Gate G1 — Problem validated** | — | ST-01, ST-03 |

---

## 9. Investigation sequence

```mermaid
flowchart TB
    subgraph PREP["PREPARE — W4"]
        A1["Secure data access<br/>DEP-02"]
        A2["Agree work<br/>classification taxonomy<br/>with ST-03"]
        A3["Pilot survey<br/>n=8"]
    end

    subgraph QUANT["QUANTITATIVE — W5 to W7"]
        B1["Activity sampling<br/>420 observations<br/>→ IQ-01"]
        B2["Record audit<br/>n=200 shifts<br/>→ IQ-02"]
        B3["Claim rejection analysis<br/>4,320 claims<br/>→ IQ-04"]
        B4["Duplicate matching<br/>400 records<br/>→ IQ-05"]
        B5["Census survey<br/>120 support workers<br/>→ IQ-07, IQ-08"]
        B6["Call log coding<br/>n=300<br/>→ IQ-09"]
    end

    subgraph QUAL["QUALITATIVE — W5 to W7"]
        C1["Protocol analysis<br/>ST-09, 3 sessions<br/>→ IQ-03"]
        C2["Interviews x8<br/>→ IQ-04, IQ-10, IQ-11"]
        C3["Focus group n=6<br/>no management present<br/>→ IQ-06"]
        C4["Storytelling n=2<br/>→ IQ-06 edge cases"]
        C5["Field observation<br/>→ IQ-08 validation"]
    end

    subgraph SYNTH["SYNTHESISE — W7 to W8"]
        D1["Root cause analysis<br/>fishbone + 5 Whys"]
        D2["Findings mind map"]
        D3["User role analysis<br/>→ IQ-12"]
        D4["Facilitated workshop<br/>validate and prioritise"]
        D5["Problem Statement Report"]
    end

    G1(["GATE G1<br/>Problem validated<br/>10 Apr 2026"])

    A1 --> B3
    A1 --> B4
    A2 --> B1
    A3 --> B5

    B1 --> D1
    B2 --> D1
    B3 --> D1
    B4 --> D1
    B5 --> D3
    B6 --> D1

    C1 --> D1
    C2 --> D1
    C3 --> D3
    C4 --> D3
    B5 --> C5
    C5 --> D3

    D1 --> D2
    D2 --> D4
    D3 --> D4
    D4 --> D5
    D5 --> G1

    classDef prep fill:#E7EDF4,stroke:#3C5370,color:#12202A
    classDef quant fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    classDef qual fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef synth fill:#E2EFEF,stroke:#0B5D63,stroke-width:2px,color:#12202A
    classDef gate fill:#0B5D63,stroke:#063A3E,color:#fff

    class A1,A2,A3 prep
    class B1,B2,B3,B4,B5,B6 quant
    class C1,C2,C3,C4,C5 qual
    class D1,D2,D3,D4,D5 synth
    class G1 gate
```

---

## 10. Evidence standard for gate G1

| Pain point | Quantitative source | Independent second source | Status at plan date |
|---|---|---|---|
| PP-01 | Activity sampling *(`02-02`)* | Protocol analysis and coordinator interviews *(`02-03`, `02-04`)* | Planned |
| PP-02 | Duplicate record matching | Intake process observation and ST-12 interview | Planned |
| PP-03 | Record audit, n=200 *(`02-02` stream B)* | Focus group and storytelling *(`02-05`, `02-04`)* | Planned |
| PP-04 | Rejection analysis, 4,320 claims | Protocol analysis with ST-09 *(`02-03`)* | Planned |
| PP-05 | Budget report latency measurement | ST-03 interview and the FY2026 incident log | Planned |
| PP-06 | Document trace against NCR-2025-03 | ST-08 interview | Planned |
| PP-07 | Call log coding, n=300 | Participant Advisory Group consultation | Planned |

**A pain point that fails to reach two sources by 8 April is reported as unproven in `02-12`, not quietly retained.**

---

## 11. Risks to the investigation itself

| Risk | Link | Mitigation |
|---|---|---|
| Coordinators cannot free 4 hours per week, degrading activity sampling | **RSK-01** | Randomised self-recording chosen precisely because it adds under 4 minutes a day; 0.4 FTE operational cover engaged for weeks 5–6 |
| Survey response repeats the Phase 1 shortfall | — | Distribution moved into paid shift briefings; see §5.3 |
| ST-09 is the single source for IQ-03 and is absent or unwell | **ISS-01** | Three sessions scheduled across three days rather than one long session; claim rejection data analysed independently as a cross-check |
| Participants in the focus group self-censor despite no management presence | — | Silent writing before discussion; facilitator is the BA, not an RCS manager |
| Claim data access is delayed past 13 March | **DEP-02** | Escalation to ST-02 scheduled for 9 March if not granted; fallback is to begin with the FY2025 extract already held by finance |
| Findings contradict the Phase 1 leakage figure, undermining the Business Case narrative | — | Treated as a legitimate outcome, not a risk to manage away. `02-12` reports measured figures; `03-05` is built on those, whatever they are |

---

## 12. Approval

| Role | ID | Name | Approval | Date |
|---|---|---|---|---|
| Business Owner | ST-03 | Fiona Grady | ☑ Approved | 6 Mar 2026 |
| Quality and Compliance Lead | ST-08 | Sandra Kovac | ☑ Approved *(ethics and consent, §7)* | 6 Mar 2026 |
| Project Manager | — | — | ☑ Noted *(schedule, §8)* | 6 Mar 2026 |
