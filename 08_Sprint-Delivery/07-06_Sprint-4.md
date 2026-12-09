# 07-06 — SPRINT 4 BA PACK

`Project-CareLink_07-06_Sprint-4_v1.0`
**Sprint 4:** W33–W34, 30 November – 11 December 2026
**Sprint goal:** *The organisation can see itself, prove what it did, and the data is ready to move.*

> `[Applied knowledge: Ch 22.1 The BA in delivery · Ch 24.2 Data migration · Ch 16.4 Retention and access · Ch 9.3 Designing a measurement view · Ch 22.6 Preparing for handover]`

---

## 1. Committed backlog — 95 points

| Story | Points | Delivered |
|---|---|---|
| FR-075 reconciliation job *(carried)* | 5 | ✅ |
| US-085 access-log retrieval *(carried)* | 3 | ✅ |
| US-061 unacknowledged escalation, rejection coding, remittance | 8 | ✅ |
| US-068 finance proposes, cannot publish | 3 | ✅ |
| US-069 conflicting rules blocked *(FR-089 descoped)* | 5→3 | ✅ |
| **US-077 all 14 KPIs from CareLink alone** | 8 | ✅ |
| US-078 latency and 24-hour compliance by region and cohort | 5 | ✅ |
| US-079 rejection by code and by value | 5 | ✅ |
| US-080 unfilled and changed shifts | 5 | ✅ |
| US-081 exception entries and overrides reported separately | 5 | ✅ |
| **US-086 audit log append-only for everyone** | 8 | ✅ |
| US-087 retention and deletion per signed classes | 5 | ✅ |
| US-088 participant evidence set in under 4 hours | 5 | ✅ |
| **US-089 218 conflicts migrated under the precedence rule** | 8 | ✅ |
| US-090 subcontractor entity present, unpopulated | 3 | ✅ |
| US-091 migrated records visibly marked | 3 | ✅ |
| `FR-108a` participant's own record on request | 3 | ✅ |
| `ISS-08` 7 further duplicate merges | 3 | ✅ |
| `NFR-20` repeat battery field test | 3 | ✅ |
| | **95** | **95 delivered · 0 carried** |

**First sprint to deliver its full commitment.**

---

## 2. The two negative tests that close the set

### 2.1 FR-106 / NFR-13 — the audit log

| Test | Result |
|---|---|
| Delete an audit row as a coordinator | **Refused** ✅ |
| Delete as ST-08 (Quality & Compliance) | **Refused** ✅ |
| **Delete as ST-12 (System Administrator)** | **Refused** ✅ |
| Delete via direct database access with the application's own credentials | **Refused — append-only enforced below the application** ✅ |
| Delete a participant record under retention class R4; check its audit rows | **Audit rows survive** ✅ *(V4 defect 2)* |

> **ST-12 agreed to the restriction on his own role at `06-04`**, and tested it himself. An audit trail an administrator can edit is not an audit trail, and the person who proposed the constraint being the person it binds is why it survived the build.

### 2.2 FR-107 — retention

All seven `RETENTION_CLASS` definitions tested against synthetic records aged past their boundaries, including the **R6 amendment from V4** — notification retention extended from 2 to 7 years where the notification is the only evidence of contact.

**7 of 7 classes enforce correctly.**

---

## 3. Migration dry run — the 218, and the 7

> Full dry run against a production copy, 2–5 December. Cutover rehearsal, not a test of the ruleset.

| Step | Records | Result |
|---|---|---|
| Mechanical resolution under the precedence rule | **164** | ✅ All resolved; each decision recorded with its rule |
| **Human review** — ST-04 and ST-08 | **54** | ✅ 9 h 20 min actual against an 11 h estimate |
| `ISS-08` duplicate merges | **7** | ⚠️ **6 merged. 1 is not a duplicate** — §3.1 |
| Participants migrated | **400** | ✅ |
| Plans | 612 | ✅ |
| Shifts, FY2026 | 78,000 | ✅ |
| Service records | **73,383 delivered, 62,376 with evidence** | ✅ **11,007 gap carried as declared** |
| Claim lines | 48,000 | ✅ |
| Workers and credentials | 118 / 284 | ✅ |
| **Rules** | **16, with 3 at `source_verified = false`** | ✅ |
| **Rollback rehearsal** | — | ✅ **Reversed to the pre-cutover state in 41 minutes** *(V6 defect 3)* |

### 3.1 The seventh record

One of the seven `ISS-08` candidates turned out to be **two different people at the same address with the same surname** — a mother and an adult daughter, both participants, both supported by RCS.

> Had the merge run mechanically it would have **combined two participants' plans, services and incident histories into one record.**
>
> The safeguard that caught it is `FR-005`: a merge requires a recorded reason and an author. ST-08 could not write a reason, so she looked, and found two different dates of birth and two different funder references.
>
> **The control existed because `06-04` required a reason for a merge, which was written because an auditor would ask.** It turned out to be the thing that prevented a serious data incident — and the lesson is that an accountability control and a safety control are often the same control.

---

## 4. The KPI dashboard — and what it shows

US-077 delivers all 14 KPIs from CareLink alone. Run against the migrated FY2026 data, it reproduces the baseline:

| KPI | Baseline *(`04-11`)* | Dashboard | Match |
|---|---|---|---|
| KPI-01 coordinator admin hrs/wk | 11.40 | 11.40 | ✅ |
| KPI-03 record latency, mean days | 3.54 | 3.54 | ✅ |
| KPI-04 recorded within 24 h | 15.57% | 15.57% | ✅ |
| KPI-05 claim rejection rate | 9.00% | 9.00% | ✅ |
| KPI-07 audit evidence retrieval | 68 h | **3 h 10 min** *(tested)* | ✅ |
| KPI-13 physical data stores | 13 | **7** | ✅ |
| *(8 others)* | | | ✅ |

> **Reproducing the baseline exactly is the acceptance test for the dashboard**, not a formality. A reporting layer that cannot reproduce a known past is a reporting layer nobody should trust about the present — and `04-11` was built as a live-formula workbook in Phase 4 specifically so this comparison would be possible. *(`04-12` §7: "do not rebuild it — rerun it.")*

### 4.1 What the organisation is about to see

`05-02` §5 warned that work which was invisible becomes measurable, and that **5.92% missed-or-late was always true.**

The dashboard was shown to ST-03 and ST-01 on 9 December, loaded with the real FY2026 baseline.

> ST-01's response, recorded: *"That's a lot of red."*
>
> It is the same red that was there last year, last month and this morning. **The system did not create it; it stopped hiding it.** `01-01` §5 identified this as the cultural readiness risk nine months ago and no system design addresses it — which is why `08-xx` carries a management briefing before go-live, not after.

---

## 5. `NFR-20` — the repeat battery field test

| | |
|---|---|
| When | 7–8 December, same 5 Regional workers, 31 shifts |
| Target | **≤ 35% of battery over an 11-hour round** |
| **Measured** | **22% median, 29% worst case** ✅ |
| Power banks | Issued; **used on 1 of 31 rounds** |

> `FND-78` closed. The technical change — no screen wake, aggressive sync backoff, no background location — did the work; `CR-04`'s AUD 1,480 of power banks is now a safety net rather than a dependency.

---

## 6. Sprint review, 11 December

| | |
|---|---|
| Stories accepted | **19 of 19** ✅ |
| Delivered | **95 points** · velocity **47.5/week** over a 2-week sprint |
| Carried | **None** |

---

## 7. Release-1 position at end of Sprint 4

| | |
|---|---|
| Release-1 demand after descope | **554 points** |
| **Delivered** | **549** |
| Outstanding | **5** — `US-057` unverified-rule separate reporting, part-descoped |
| Requirements delivered | **109 of 113 release-1 FR** · **19 of 19 NFR** |
| **Descoped** | **5 requirements, 13 points** — items 1, 2, 4, 5 and FR-016 |
| **Descope item 6 — FR-017** | **Never invoked** |
| Investment | **AUD 518,173** *(incl. `CR-01`, `CR-03`, `CR-04`)* |
| **Headroom** | **AUD 1,827** |
| Schedule | **On plan. Go-live W44 unchanged** |

---

## 8. Risk and issue movement

| Item | Movement |
|---|---|
| **RSK-02** migration data quality | **6 → 3.** Dry run clean; rollback rehearsed at 41 minutes |
| **RSK-09** retention and access | **5 → 2.** 7 of 7 classes enforced; audit append-only verified against ST-12's own account |
| **RSK-01** delivery capacity | **4 → 2.** Full commitment delivered |
| **RSK-22** training reach | **held, 9.** ST-03's buddy scheme is a plan, not a result |
| **RSK-03** contingency inadequate | **held, 12 High.** AUD 1,827 into a five-week test phase |
| **`FND-79`** | **NEW.** One `ISS-08` candidate was two people, not one. Mechanical merge would have combined two participants' records |
| **`ISS-05`** | **Open.** Three unverified rules, ST-08, before go-live |
| **`ISS-04`** | **Open.** Voluntary disclosure lodged 11 Nov; funder response pending |

---

## 9. One thing worth recording

The dashboard reproduced the FY2026 baseline exactly — 11.40 hours, 3.54 days, 9.00%, 15.57% — because `04-11` was built in Phase 4 as live formulas over real data rather than as a set of asserted figures in a report.

> Four months later, that workbook became the **acceptance test for the reporting layer**, and in Sprint 3 it became the instrument that quantified `ISS-07` at AUD 106,418 a year.
>
> It was the most skippable deliverable in Phase 4 — a spreadsheet, produced after eleven diagrams, duplicating numbers that were already written down. **It has since been used three times for things it was not built for**, and that is the argument for making an analysis auditable rather than merely correct: you cannot predict which question someone will need to re-ask.
