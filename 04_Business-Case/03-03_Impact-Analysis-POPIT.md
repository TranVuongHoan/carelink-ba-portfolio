# 03-03 — IMPACT ANALYSIS (POPIT)

`Project-CareLink_03-03_Impact-Analysis-POPIT_v1.0`
**Date:** 14 May 2026 · **Applies to:** OPT-03, the recommended option

> `[Applied knowledge: Ch 16.1 Impact Analysis and the POPIT model · Ch 2.3 Organisational culture assessment · Ch 8.1 User role analysis · Ch 15.4 Nadler-Tushman congruence]`

---

## 1. Why POPIT and not a risk register

`03-04` covers what might go wrong. This document covers what **will** change if the Board approves — the things that are certain, not probable.

POPIT forces all five dimensions to be considered. The failure mode it prevents is the one recorded in `01-01` §C.2 under W6: the 2023 CRM project, which changed the Technology and nothing else, and which 28 of 96 survey respondents still cite as the reason they do not believe this will last.

**Severity scale:** 🟢 Low — absorbed in normal operations · 🟠 Medium — requires a planned intervention · 🔴 High — requires a funded workstream with a named owner.

---

## 2. PEOPLE

| ID | Impact | Who | Severity | Response | Owner |
|---|---|---|---|---|---|
| **IMP-P01** | 120 support workers change how they record every shift, from paper written later to capture at the point of delivery | UR-01, UR-02 | 🔴 **High** | Micro-learning inside the shift, not classroom. Field interface must meet "usable without training" — 7 min per worker, delivered at shift briefings | ST-03 |
| **IMP-P02** | ~13 workers who answered *"I'd find this hard however it's taught"* need individual support | UR-01, UR-02 | 🟠 Medium | Named buddy pairing, identified from D3 responses. **Not a workforce-wide training problem** — FND-28 refuted that | ST-05 |
| **IMP-P03** | 3 coordinators lose 11.40 hrs/week of work that currently defines a large part of their role | UR-03 | 🔴 **High** | Role redefinition conversation **before** go-live, not after. Freed capacity goes to capacity planning (CAP-03, GAP-09), which is currently done on quarter-old data | ST-03 |
| **IMP-P04** | ST-09 loses exclusive ownership of the claim rules that have been his professional identity for six years | UR-05 | 🟠 Medium | ST-09 is the **author** of the codified rules, named as such. RSK-16 already requires a second officer trained — frame as succession, not replacement | ST-02 |
| **IMP-P05** | 26.9% of workers see automatic timestamping as a concern; 31.7% see it as protective | UR-01, UR-02 | 🟠 Medium | Written policy signed by ST-01 that CareLink data is not used for individual assessment for 12 months. Messaging leads with the protective framing *(FND-32)* | ST-01 |
| **IMP-P06** | 18.3% are unwilling to use a personal device even with data covered | UR-01, UR-02 | 🟠 Medium | No mandatory install — browser-based. Shared devices at the three regional offices for those who decline | ST-12 |
| **IMP-P07** | 31 Regional workers face a different change from their Metro colleagues — offline behaviour, sync state, and 7 of them receive a provided device | UR-02 | 🟠 Medium | Separate Regional briefing. ST-06 co-delivers | ST-06 |

> **IMP-P03 is the impact most likely to be mishandled.** Removing 30% of someone's workload is presented as a benefit and experienced as a threat, particularly by three people whose expertise *is* the manual workaround. The conversation belongs before go-live. A coordinator who believes the system is coming for their job is the most effective obstacle this project could encounter.

---

## 3. ORGANISATION

| ID | Impact | Severity | Response | Owner |
|---|---|---|---|---|
| **IMP-O01** | **A process owner must be appointed for the claim process.** None exists today — the Nadler-Tushman Formal ↔ Informal misfit | 🔴 **High** | ST-02 appointed accountable, ST-09 responsible. Recorded in the RACI before build starts | ST-01 |
| **IMP-O02** | **Rule ownership must be assigned.** OPT-03 places regulatory change on RCS, not a vendor. Parking lot P4 unresolved | 🔴 **High** | ST-08 owns rule governance; ST-09 maintains; changes go through the change register. Condition 2 at `03-02` §8.1 | ST-08 |
| **IMP-O03** | Documentation becomes a control rather than an aspiration — the 14 rules, the process, the data dictionary | 🟠 Medium | Folded into the QMS at `08-01`. Document Register established | ST-08 |
| **IMP-O04** | Two business super-users become tier-one support, a new responsibility inside existing roles | 🟠 Medium | ST-04 and ST-05 named; time allowance agreed with ST-03; this is the RSK-08 response | ST-12 |
| **IMP-O05** | The Participant Advisory Group acquires a standing consultation role rather than an occasional one | 🟢 Low | Scheduled before Phase 5; the UR-07 gate G3 condition depends on it | ST-03 |
| **IMP-O06** | Subcontractors continue on the manual process in release 1, creating a two-speed operation | 🟠 Medium | Accepted under RSK-13 with monthly monitoring of the missing-data rate. Release 2 scope | ST-03 |

---

## 4. PROCESS

| ID | Impact | Severity | Response | Owner |
|---|---|---|---|---|
| **IMP-PR01** | Referral and intake becomes a defined process with a single record created once | 🟠 Medium | To-Be BPMN at Phase 5; CAP-04 maturity 2 → 4 | BA |
| **IMP-PR02** | Rostering changes are entered once at the moment agreed, replacing verbal agreement and retrospective entry | 🔴 **High** | **This is the behaviour change the whole benefit depends on.** FND-11. The process must make entering the change easier than telephoning it | BA |
| **IMP-PR03** | Shift recording moves into the shift. The paper trail is **removed, not duplicated** | 🔴 **High** | 22 of 96 survey respondents predicted exactly this failure — *"then I have to enter it twice"*. Paper withdrawal is a planned, dated step, not a gradual fade | ST-03 |
| **IMP-PR04** | Claim preparation collapses from 23 steps to a validated submission | 🔴 **High** | Rules enforced before submission; reconciliation of lines sent against lines acknowledged becomes mandatory *(FND-09)* | ST-09 |
| **IMP-PR05** | Audit evidence becomes a by-product of normal operation rather than a retrieval exercise | 🟠 Medium | Evidence model designed at Phase 4 with seven-year retention built in *(RSK-09)* | ST-08 |
| **IMP-PR06** | Plan budget monitoring moves from monthly report to threshold alerting | 🟠 Medium | Exception-based. UR-04 profile requires a view that opens on what needs attention | ST-03 |
| **IMP-PR07** | A new process is required: **who maintains the rules when the funding body changes them** | 🟠 Medium | Defined under IMP-O02. Becomes a requirement at Phase 6 | ST-08 |

> **IMP-PR03 carries the project's single clearest failure condition.** If the paper form survives alongside the digital capture, workers do both, the predicted double-entry occurs, adoption collapses and KPI-14 is missed. Paper withdrawal must have a date, an owner and a go-live criterion.

---

## 5. INFORMATION

| ID | Impact | Severity | Response | Owner |
|---|---|---|---|---|
| **IMP-I01** | **One authoritative record replaces four stores.** A precedence rule must be written and applied where they disagree | 🔴 **High** | 218 participants with conflicting fields; 94 conflicting plan end dates. Precedence rule drafted at Phase 4, signed by ST-08 | ST-12 |
| **IMP-I02** | **Data remediation before migration.** ASM-04 is closed by this: the data is migratable but not as-is | 🔴 **High** | Funded workstream, CST-06, AUD 21,400. See §5.1 | ST-12 |
| **IMP-I03** | 14 tacit rules become codified, versioned and auditable business logic | 🔴 **High** | `TR-01`–`TR-14` validated against funder guidance, converted to `RULE-xx` at Phase 6 | ST-08 |
| **IMP-I04** | Seven-year retention, participant access rights and deletion must be designed in, not retrofitted | 🔴 **High** | RSK-09 response. ST-08 signs the data design before gate G3 | ST-08 |
| **IMP-I05** | Five private control artefacts are absorbed into the governed system | 🟠 Medium | RSK-16 interim mitigation complete; permanent closure at Sprint 1 | ST-02 |
| **IMP-I06** | Row-level security required so a regional manager sees only their region | 🟠 Medium | Designed at Sprint 4, tested at UAT | ST-12 |
| **IMP-I07** | 11,007 service records have no supporting evidence and cannot be reconstructed | 🟠 Medium | **Not a migration problem — a disclosure.** Reported to ST-08 for the audit position. Do not impute | ST-08 |

### 5.1 ASM-04 — closed

> **ASM-04:** *"Existing participant data in Excel is of sufficient quality to migrate after cleansing."* Open since 17 Feb 2026, due 30 Apr, with the note *"FND-13 suggests it will be harder than assumed."*

Data profiling across all four stores now gives the answer.

| Finding | Volume | Remediation |
|---|---|---|
| Participants with at least one conflicting field | 218 (54.5%) | Precedence rule, then exception review |
| Conflicting plan end dates | 94 | **Manual resolution against funder records** — the only source that settles it |
| Conflicting funding references | 38 | Resolve against MYOB, reconciled to payments received |
| Within-store duplicates | 45 participants, 51 rows | Automated merge on composite key |
| Missing funding references | 43 | Obtain from funder portal |
| Plan renewals held only in free text | 102 | Extract, verify, load |
| Transcription errors in participant ID | 775 | Fuzzy match; residual reported, not guessed |
| Service records with no evidence | 11,007 | **Not recoverable.** Disclosure item |
| Expired credentials in a personal spreadsheet | 24 | Immediate compliance action, ahead of the project |

**Verdict: ASM-04 is VALIDATED WITH A CONDITION.** The data is migratable, and the remediation is bounded, specified and costed at **AUD 21,400 (CST-06)** — approximately 35 person-days. It is a line item, not a risk.

> **This is the assumption that has sat open longest in the project.** It closed because the raw data was profiled rather than discussed. The 24 expired credentials found in that profiling were escalated to ST-08 on discovery, ahead of any report.

---

## 6. TECHNOLOGY

| ID | Impact | Severity | Response | Owner |
|---|---|---|---|---|
| **IMP-T01** | A platform RCS has never operated enters production, supported by 1.0 FTE IT | 🔴 **High** | Configuration complexity capped as a design constraint; two business super-users; 12-month partner support, CST-10 | ST-12 |
| **IMP-T02** | Offline capture with automatic deferred sync — not optional, a Must | 🔴 **High** | Field-tested at the three worst Regional locations in Sprint 2. Condition 4 at `03-02` §8.1 | ST-12 |
| **IMP-T03** | 120 personal devices access organisational data | 🟠 Medium | Browser-based, no local storage, full logout, no location tracking outside shift hours — the four conditions workers named *(`02-07` §4.5)* | ST-12 |
| **IMP-T04** | 7 Regional workers receive a provided device | 🟢 Low | CST-07, AUD 2,940 plus data plans | ST-12 |
| **IMP-T05** | Data loss prevention policy required across the platform | 🟠 Medium | Designed at Sprint 1, signed by ST-08 | ST-12 |
| **IMP-T06** | Export to MYOB replaces manual re-keying; no two-way integration with the funder | 🟠 Medium | File export to the published format. RSK-03 mitigated by configurable mapping, not by integration | ST-09 |
| **IMP-T07** | Three regional offices and the organisation's own connectivity become a dependency | 🟢 Low | Parking lot P2, raised by ST-06 at the workshop. Phase 5 architecture | ST-12 |

---

## 7. Impact summary

| Dimension | High | Medium | Low | Total |
|---|---|---|---|---|
| People | 2 | 5 | 0 | 7 |
| Organisation | 2 | 3 | 1 | 6 |
| Process | 4 | 3 | 0 | 7 |
| Information | 4 | 3 | 0 | 7 |
| Technology | 2 | 3 | 2 | 7 |
| **Total** | **14** | **17** | **3** | **34** |

```mermaid
flowchart TB
    OPT["OPT-03<br/>Configure on the<br/>existing low-code platform"]

    P["PEOPLE — 7 impacts<br/>2 high<br/>━━━━━<br/>120 workers change how they record<br/>3 coordinators lose 30% of their work<br/>ST-09 loses exclusive rule ownership"]
    O["ORGANISATION — 6 impacts<br/>2 high<br/>━━━━━<br/>Process owner appointed<br/>Rule governance assigned<br/>Documentation becomes a control"]
    PR["PROCESS — 7 impacts<br/>4 high<br/>━━━━━<br/>Changes entered once, at the time<br/>Paper withdrawn, not duplicated<br/>23 claim steps collapse to one validated submission"]
    I["INFORMATION — 7 impacts<br/>4 high<br/>━━━━━<br/>One record replaces four<br/>Remediation funded at AUD 21,400<br/>14 rules codified · 7-year retention designed in"]
    T["TECHNOLOGY — 7 impacts<br/>2 high<br/>━━━━━<br/>New platform on 1.0 FTE IT<br/>Offline sync as a Must<br/>120 personal devices"]

    OPT --> P & O & PR & I & T

    NT(["Nadler-Tushman check<br/>Work · People · Formal · Informal<br/>all four components touched"])
    P --> NT
    O --> NT
    PR --> NT
    I --> NT
    T --> NT

    classDef opt fill:#0B5D63,stroke:#063A3E,color:#fff
    classDef dim fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef chk fill:#E3F0E8,stroke:#2E6A45,stroke-width:2px,color:#12202A
    class OPT opt
    class P,O,PR,I,T dim
    class NT chk
```

---

## 8. The congruence check

`03-01` §3.3 concluded that a change improving only the Work component would restore the same misfit around a newer system — which is what happened in 2023.

| Nadler-Tushman component | Addressed by | Verdict |
|---|---|---|
| **Work** | IMP-PR01 to IMP-PR07, IMP-T01 to IMP-T07 | ✅ Addressed |
| **People** | IMP-P01 to IMP-P07 | ✅ Addressed |
| **Formal organisation** | **IMP-O01** process ownership · **IMP-O02** rule ownership · **IMP-O03** documentation as control | ✅ Addressed |
| **Informal organisation** | IMP-I03 rules codified · IMP-I05 private artefacts absorbed · IMP-P04 ST-09 as author | ✅ Addressed |

> **All four components are touched.** The three impacts that make the difference — IMP-O01, IMP-O02 and IMP-O03 — cost almost nothing and appear in no technology plan. They are the difference between this project and the 2023 CRM.
>
> If budget pressure later forces something out of scope, **these are the items most likely to be cut and least able to be spared.** Recorded here so that cutting them is a visible decision rather than a quiet one.
