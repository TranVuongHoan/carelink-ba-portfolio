# PHASE 8 — COMPLETION CHECK AND HANDOVER TO PHASE 9

`Project-CareLink_Phase-8-Completion-Check_v1.0` · **Date:** 1 February 2027

---

## 1. Definition of Done verification

*Checked against `00-06`: "Every requirement has a passing test condition or a dispositioned defect; all negative tests pass; UAT is signed by every affected role; the go-live decision is evidence-based."*

| Criterion | Status | Evidence |
|---|---|---|
| Every requirement has a passing condition or a dispositioned defect | ✅ **Pass** | `08-02` — 100% requirement coverage · `08-07` — 66 defects, all dispositioned |
| **All negative conditions pass** | ✅ **Pass** | **15 of 15** · re-run at cutover |
| Non-functional requirements verified at production volume | ✅ **Pass** | `08-04` — 16 pass, 3 conditional, **1 deferred and declared** |
| All interfaces tested | ✅ **Pass** | `08-03` §4 — 31 of 31 conditions |
| Migration reconciled and rollback proven | ✅ **Pass** | **Exact against `04-11` · rollback 44 min** |
| **UAT signed by every affected role** | ✅ **Pass** | `08-06` §5 — **6 of 6, 3 qualified** |
| Severity 1 open at go-live | ✅ **Pass** | **0** — 4 raised, 4 fixed, all regression-tested |
| Severity 2 open at go-live | ✅ **Pass** | **4, each with a Board-accepted workaround, owner and date** |
| Gate G5 approved | ✅ **Pass** | `08-08` §8 — **GO, 29 January, five conditions** |

---

## 2. Cutover outcome

| | Planned | Actual |
|---|---|---|
| Legacy read-only | Fri 29 Jan 17:00 | ✅ 17:00 |
| Transform and load | Fri 18:00–23:00 | ✅ **22:10** |
| **Reconciliation against `04-11`** | Sat 09:00–13:00 | ✅ **Exact. 11:40** |
| 53 review decisions + 6 merges | Sat 13:00–17:00 | ✅ 16:20 |
| **15 negative conditions re-run** | Sun 09:00–12:00 | ✅ **15 of 15 — gate G5 condition 1** |
| **GO / NO-GO — ST-03** | **Sun 12:00** | ✅ **GO, 12:00** |
| Users enabled, gateway live | Sun 14:00 | ✅ |
| **Live** | **Mon 1 Feb 07:00** | ✅ |

| | |
|---|---|
| Rollback invoked | **No** |
| **KPI-13 — physical data stores** | **13 → 7.** True at 22:10 on Friday night |

> **The only KPI that was true the moment the cutover completed.** Every other number now depends on 118 people doing something differently.

---

## 3. New identifiers created in Phase 8

| Prefix | Object | New |
|---|---|---|
| `TC-xxx` | Test condition | **412**, of which `TC-001`–`TC-015` are the negative suite |
| `DEF-xxx` | Defect | **66** |
| `FND-xx` | Finding | **FND-80, FND-81** |
| `CR-xx` | Change request | **CR-06** *(nil cost, noted)* |
| `RSK-xx` | Risk | **RSK-23** |
| `RULE` versions | Published | **RULE-04 v1.2 · RULE-11 v1.1 · RULE-12 v1.1** |

Running totals: `ST` 14 · `PP` 7 · `BO` 5 · `CON` 7 · `ASM` 7 · **`RSK` 23** · `ISS` 10 *(all closed)* · `DEP` 5 · `DEC` 7 · `CSF` 6 · `KPI` 14 · `CAP` 14 · `ACT` 21 · `IQ` 12 · **`FND` 81** · `TR` 14 · `RC` 4 · `UR` 9 · `GAP` 14 · `OPT` 6 · `IMP` 34 · `BEN` 6 · `CST` 11 · `PRC` 16 · `ENT` 25 · `UC` 24 · `INT` 9 · `AP` 8 · `BR` 18 · `FR` 123 · `NFR` 20 · `RULE` 16 · `EP` 9 · `US` 96 · `SP` 4 · `SCR` 14 · **`CR` 6** · **`TC` 412** · **`DEF` 66**.

---

## 4. All ten issues closed

| Issue | Outcome |
|---|---|
| ISS-01 claim process undocumented | Closed Phase 2 |
| ISS-02, ISS-03 | Closed Phase 2 |
| **ISS-04** `RULE-06` compliance exposure | **AUD 64,980 disclosed. Repayment over four quarters. No sanction** |
| **ISS-05** three unverified rules | **Closed — they were RCS policy, not unverified. `FND-81`** |
| ISS-06 reconciliation feasibility | Closed Sprint 0 — degraded control specified and built |
| **ISS-07** `RULE-15` threshold | **AUD 106,418/yr under-claiming quantified** |
| ISS-08 seven further duplicates | Closed — 6 merged, **1 correctly refused** |
| ISS-09 notification failure channel | Closed Sprint 2 |
| **ISS-10** six expired credentials | **12 services disclosed. `FR-019` prevents recurrence** |

**Ten issues raised across eight phases. Ten closed.**

---

## 5. Risk position

| | G2 | G3 | G4 | **G5** |
|---|---|---|---|---|
| Total risks | 20 | 21 | 22 | **23** |
| **High** | 8 | 8 | 4 | **2** |
| Very High | 0 | 0 | 0 | **0** |

**The two remaining High risks:**

| Risk | Score | Why it is still High |
|---|---|---|
| **RSK-13** subcontractor records | **12** | GAP-13 not closed in release 1. **324 R06 rejections a year survive.** Release 2 |
| **RSK-03** contingency inadequate | **12** | **AUD 1,827** into a four-week hypercare period |

---

## 6. Three things Phase 8 got wrong, recorded

| | |
|---|---|
| **1. `DEF-004` had been passing for the wrong reason since Sprint 3** | The reconciliation control carrying 100% of revenue passed its negative test, its Sprint 3 demo in front of ST-09 and ST-02, and `TC-010` as originally written — **because every test used a 920-line batch, which always splits.** It was found by a half-hour coverage count, not by testing |
| **2. `DEF-038` was found once, fixed once, and not generalised** | V4 found retention orphaning for `AUDIT_EVENT` in August and the fix was applied to that entity. **Nobody asked the general question — which parent is shorter-lived than its child? — across the other 24.** Five months later it was a Severity 1 |
| **3. `ISS-05` was a risk-register entry for four months because of a field type** | Three rules carried `source_verified = false` and were reported as a risk at every gate. **They were correct RCS policy rules. A boolean cannot distinguish *"we don't know"* from *"it's ours"*** — and nobody questioned the field until ST-08 checked the rules and found nothing to check them against |

> **All three are the same failure as `08-07` §2.1's defect pattern, one level up.** Each involves two things that were individually correct and never placed beside each other: a split path and an unsplit path; a fix and its general case; a field's values and the distinctions it needed to carry.
>
> **The transferable version:** when you fix something, ask what class of thing it belongs to. When a test passes, ask which case it actually exercised. When a field reports a problem for months, ask whether the field is the problem.

---

## 7. Inputs carried into Phase 9

| Phase 8 output | How Phase 9 uses it |
|---|---|
| **`04-11` live-formula workbook** | **Sixth use: the benefits re-measurement instrument.** Rerun, not rebuilt — `04-12` §7 |
| **KPI-14 and KPI-04 weekly for 8 weeks** | Gate G5 condition 2. **The support workers asked to be asked again in March** |
| Four Severity 2 defects | **Fixed by 28 February** — gate G5 condition 3 |
| 10 Severity 3 defects | Hypercare backlog |
| **Paper withdrawal 31 March** | Conditional on the exception rate < 2% for 4 weeks |
| **NFR-07 availability** | Measured over February, reported at gate G6 |
| `ISS-04` repayment schedule | Four quarters, ST-02 |
| **`RSK-13`, `RSK-03` — the two High risks** | Carried into release 2 planning and the closure report |
| `CR-05` declined at AUD 9,800 | **Release 2 planning starts from a priced item, not a risk entry** |

---

## 8. What Phase 9 delivers

| Deliverable | Content |
|---|---|
| `09-01` Hypercare report | Four weeks: defects, adoption, calls, what broke |
| `09-02` Benefits realisation measurement | **All 14 KPIs rerun through `04-11`** against baseline and target |
| `09-03` Post-implementation review | Did the solution solve the problem the Business Case stated? |
| `09-04` Lessons learned | Technique by technique, what paid and what did not |
| `09-05` Benefits realisation plan — ongoing | Who measures what, for how long, after the project ends |
| `09-06` Handover and operational ownership | Process owners, rule ownership, the BA's exit |
| `09-07` Release 2 recommendation | GAP-13, the participant channel, `CR-05`, priced |
| `09-08` Gate G6 pack — **project closure** | — |

---

## 9. One thing to carry forward

Four Severity 1 defects, and **not one was found by testing a requirement.**

| Defect | Found by |
|---|---|
| `DEF-004` reconciliation silently passing | **Counting conditions against thresholds** |
| `DEF-017` wrong clock for `service_date` | **A midnight boundary condition** |
| `DEF-038` retention orphaning evidence | **A cross-entity question** |
| `DEF-061` access rule in the UI, absent from the API | **An independent adversary** |

Every requirement had 100% condition coverage. **All four defects sat inside that coverage, and none was caught by it.**

> `08-02` §2.1 drew the distinction before testing began: *coverage of requirements is a counting exercise; coverage of behaviour is a judgement.*
>
> The four most serious defects in this project lived in the gap between them — **in what the requirements did not say** — and finding all four before 1 February is the whole of what Phase 8 was for.
>
> **The next project's version of this is not "write better requirements."** It is: budget for the four mechanisms that look like overhead — a coverage count, boundary conditions on every threshold, a cross-entity sweep, and somebody from outside trying to break it.
