# 08-07 — DEFECT REGISTER AND TRIAGE RECORD

`Project-CareLink_08-07_Defect-Register_v1.0`
**Period:** 4–29 January 2027 · **Triage:** BA with ST-12, daily at 09:00

> `[Applied knowledge: Ch 27.1 Defect management · Ch 27.2 Severity and priority · Ch 27.4 Deciding what goes live unfixed · Ch 20.1 When a defect is really a change]`

---

## 1. Totals

| Severity | Raised | Fixed | **Open at gate G5** | Disposition of open |
|---|---|---|---|---|
| **1 — Critical** | **4** | **4** | **0** | — |
| **2 — Major** | **16** | **12** | **4** | **4 accepted with Board-approved workarounds** |
| 3 — Minor | 34 | 24 | 10 | Hypercare |
| 4 — Cosmetic | 12 | 3 | 9 | Backlog |
| | **66** | **43** | **23** | |

| Also raised, **not** defects | Count |
|---|---|
| **Requirement issues** — the system did what was specified and the specification was wrong | **4** |
| **Training gaps** — the system was right and the tester could not find it | **3** |
| Environment or test-data issues | 11 |

> **Seven of the most valuable findings in this phase are in the second table, not the first.** `08-05` §6.1 required that a tester who could not do their job produces a finding, not a *"works as designed, closed."*

---

## 2. The four Severity 1 defects

| ID | Defect | Found by | Fixed | Regression |
|---|---|---|---|---|
| **DEF-004** | **Reconciliation silently passed on unsplit batches** — `lines_sent` never written, `0 == 0` evaluated true | **Negative suite, week 1**, on a condition added during coverage analysis | 7 Jan | 15 negative + 6 new `RULE-13` boundary conditions |
| **DEF-017** | **Offline capture across midnight recorded the sync date as `service_date`** — generates R01 rejections | System test, boundary condition | 12 Jan | 14 conditions incl. month and financial-year boundaries |
| **DEF-038** | **Retention deletion under R4 orphaned `SERVICE_RECORD` evidence under R1** | Retention test | 19 Jan | 12 retention conditions · **`RETENTION_CLASS` re-signed by ST-08, 20 Jan** |
| **DEF-061** | **Region scoping enforced in the UI and absent from the API** — a coordinator account could read out-of-region records directly | **External penetration test** | 20 Jan | Role-matrix re-inspection + 1 new negative condition |

### 2.1 All four are relationship defects

| Defect | The two things that were each correct alone |
|---|---|
| DEF-004 | **The split path** wrote `lines_sent`. **The unsplit path** returned early |
| DEF-017 | **The capture clock** and **the sync clock** |
| DEF-038 | **`SHIFT`'s retention class** and **`SERVICE_RECORD`'s retention class** |
| DEF-061 | **The access rule in the UI** and **the access rule in the API** |

> **No inspection of either half would have found any of them.** Each required putting two correct things beside each other and asking whether they agree — and in every case the two things were specified in the same document, often on the same page.
>
> `08-03` §7 drew this conclusion from three; the pen test made it four, and `08-06` added two more at Severity 2 *(`DEF-055` record vs. view, `DEF-058` merge vs. retrieval)*. **Six of the twenty most serious defects in this phase are the same shape.**

---

## 3. The four Severity 2 defects going live unfixed

> `08-01` §5: Severity 2 means a Must requirement is unusable with no workaround, or a KPI is unmeasurable. **Going live with one requires a Board-accepted workaround, named and owned.**

| ID | Defect | Workaround | Owner | Fix due |
|---|---|---|---|---|
| **DEF-029** | A credential override does not reach the **KPI-09** report until the next weekly refresh | ST-08 reads overrides from the audit log weekly | **ST-08** | Hypercare wk 2 |
| **DEF-046** | The exception list does not show **which rule version** applied to a line | Read it from the batch header — correct, one click away | **ST-09** | Hypercare wk 3 |
| **DEF-063** | The KPI dashboard's regional breakdown excludes shifts with **no region recorded** — 41 migrated records | Those 41 reported separately by ST-12 | **ST-12** | Hypercare wk 2 |
| **DEF-064** | Plan-balance notification rounds to the nearest dollar, so a balance of AUD 0.40 displays as **AUD 0** | Coordinator contacted for any participant under AUD 50 | **ST-03** | Hypercare wk 4 |

### 3.1 Why `DEF-046` is the one to watch

The information is available, correct, and one click away — which is precisely why it is dangerous.

> **A control that requires a click to another screen is a control that stops being used in March.** `02-03` found that ST-09 applied fourteen rules from memory because looking them up was slower than remembering; this defect recreates that incentive for rule *versions*.
>
> It is on the hypercare list at week 3, with ST-09 as owner, **and `08-08` §4 reports it to the Board in those terms** rather than as a cosmetic deferral.

---

## 4. The four requirement issues

> Not defects. **The system did what was specified and the specification was wrong.** Each is recorded as a change or an accepted limitation.

| ID | Issue | Outcome |
|---|---|---|
| **`FND-80`** / `DEF-052` | **No notification when a shift is unfilled.** `CR-01` scoped three message types; *"nobody is coming"* was not one | **`CR-06`** — built before go-live. 5 points, nil cost |
| **UAT-P09** | **Postal notification timing.** A one-week warning posted arrives 2–4 days out | Fixed — **postal triggers at 8, 4 and 2 weeks** |
| **`DEF-058`** | Evidence retrieval did not follow **merge lineage** for the 52 merged participants | Fixed — merge shown in the output with its reason and author |
| **`FR-088` partial** | Interface **field positions** are configurable; **structural changes** are not | **`CR-05` declined.** `RSK-17` re-scored to 7. Carried to release 2 at AUD 9,800 |

---

## 5. The three training gaps

| Gap | Response |
|---|---|
| The incident path was found by 6 of 8 workers | **Training material amended.** `SCR-05` is one action from the shift, which is correct; the training did not say so |
| The same navigation question from 3 coordinators and 1 worker *(4 of the 23 logged calls)* | Training material amended. **The function was in the right place and not where people looked** |
| 2 of 4 NFR-15 failures were navigation, not capture | SCR-01 change explained in training; **both passed afterwards** |

> **None of these became a build change**, and that restraint matters. `08-04` §6 measured 14 of 18 workers learning capture in under ten minutes. **Redesigning a screen that fourteen people learned quickly, because four did not, would have traded a measured success for an unmeasured one.**

---

## 6. Triage discipline

| Rule | Why |
|---|---|
| **Severity set before priority, and by definition** | `08-01` §5 fixed the definitions **before testing began**, so severity is a classification rather than a negotiation |
| **Any negative test failing is Severity 1, automatically** | The twelve absences are unconditional. **An absence that holds 99% of the time is not an absence** |
| **"Works as designed" is not a disposition** | If a tester could not do their job, something is wrong. The question is which thing — §4 and §5 |
| Severity is never reduced to meet an exit criterion | §6.1 |
| Every open defect at go-live has a **named owner and a date** | §3 |

### 6.1 The pressure that was refused

> On 21 January, with UAT at 94.2% against a 95% exit criterion and eight days to cutover, it was proposed that `DEF-038` — the retention orphaning — be reclassified **Severity 2** on the grounds that no deletion would occur for three years.
>
> **Refused.** The three-year horizon is true and it is not the point: the defect **degrades the registration evidence BO-02 exists to protect**, and the project's entire investment case rests on registration risk rather than return *(`03-05`)*.
>
> It was fixed on 19 January, two days before the proposal was made, which is the only reason the refusal cost nothing. **Had it not been, the honest answer would have been to move the date** — and `08-08` §6 records that the Board was told the reclassification had been proposed and refused.

---

## 7. Defect source analysis

| Source | Defects | Severity 1 or 2 |
|---|---|---|
| **Negative test suite** | 1 | **1 — DEF-004** |
| System test | 44 | 6 |
| Integration test | 6 | 1 |
| **Non-functional test** | 2 | **2 — NFR-04, NFR-14** |
| **External penetration test** | 11 | **1 — DEF-061** |
| Retention test | 2 | **1 — DEF-038** |
| **UAT** | **11** | **4 — all from real work** |
| Coverage analysis *(not a test)* | — | **DEF-004's condition** |

> **The negative suite raised one defect and it was the worst one in the project.** One test, run in week 1, on a condition that did not exist until a half-hour counting exercise asked whether every threshold had a condition on both sides.
>
> **The external penetration test found the one access defect that six phases of internal review did not** — a decision implemented in one of the two places it had to be. Commissioning an independent test is a cost that looks avoidable until it finds something nobody inside could.

---

## 8. One thing worth recording

Sixty-six defects, four critical, and **the four critical ones were found by four different mechanisms — none of them "testing the requirement."**

| Defect | Mechanism |
|---|---|
| **DEF-004** | **Coverage analysis** — counting conditions against thresholds |
| **DEF-017** | **A boundary condition** — midnight |
| **DEF-038** | **A cross-entity question** — which parent outlives its child? |
| **DEF-061** | **An independent adversary** |

> Each requirement had 100% condition coverage *(`08-02` §2)*. **All four defects were inside that coverage and none was caught by it**, because a condition derived from a requirement tests what the requirement says and these four defects live in what it does not say.
>
> `08-02` §2.1 made the distinction before testing started: **coverage of requirements is a counting exercise; coverage of behaviour is a judgement.** Four Severity 1 defects is the price of the gap between them, and finding all four before go-live is what Phase 8 was for.
