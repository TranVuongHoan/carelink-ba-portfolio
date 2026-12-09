# PHASE 7 — COMPLETION CHECK AND HANDOVER TO PHASE 8

`Project-CareLink_Phase-7-Completion-Check_v1.0` · **Date:** 19 December 2026

---

## 1. Definition of Done verification

*Checked against `00-06`: "Every release-1 requirement is built and demonstrated, or formally descoped; all negative tests pass; migration is rehearsed with a proven rollback."*

| Criterion | Status | Evidence |
|---|---|---|
| Every release-1 requirement built or formally descoped | ✅ **Pass** | **109 of 113 FR built, 4 descoped** through the agreed order · 20 of 20 NFR |
| Every story demonstrated to its owning role | ✅ **Pass** | `07-07` — 103 demonstrated, 97 accepted, 1 rejected and rebuilt |
| **All 12 negative tests pass** | ✅ **Pass** | `07-13` §4 |
| Sprint-exit NFRs verified, not deferred to UAT | ✅ **Pass** | `07-04` §2 — 6 NFRs at Sprint 2 exit |
| Business rules configured by the business, not the project | ✅ **Pass** | `07-08` — **16 of 16 by ST-08**; BA present for 4 |
| All interfaces built and tested | ✅ **Pass** | `07-09` — 8 of 8 · INT-09 shape only, release 2 |
| Migration rehearsed with reconciliation and rollback | ✅ **Pass** | `07-10` — exact reconciliation · **rollback in 41 min** |
| Training material ready, budget intact | ✅ **Pass** | `07-12` — **CST-08 AUD 34,200 untouched** |
| Gate G4 approved | ✅ **Pass** | `07-13` §8 — approved 18 December, four conditions |

---

## 2. Gate status

| Gate | Status |
|---|---|
| **G4 Build complete** | ✅ **APPROVED 18 December 2026**, four conditions |

### Conditions still live into Phase 8

| From | Condition | Owner | Due |
|---|---|---|---|
| G2-7 | Coordinator role conversation | ST-03 | **W38** |
| G3-4 | `ISS-05` three unverified rules closed | ST-08 | **Before G5** |
| G4-1 | `ISS-05` **and `ISS-10`** closed before the go-live decision | ST-08 | **Before G5** |
| G4-2 | **12 negative tests re-run at cutover** as a go/no-go input | ST-12 | **31 Jan** |
| G4-3 | `RSK-22` buddy scheme reported **as a result, not a plan** | ST-03 | **At G5** |
| G4-4 | Headroom reported at every Board meeting | BA | Standing |

---

## 3. New identifiers created in Phase 7

| Prefix | Object | New in Phase 7 |
|---|---|---|
| `SCR-xx` | Screen | **SCR-01 to SCR-14** |
| `CR-xx` | Change request | **CR-02 to CR-05** *(CR-05 declined)* |
| `FND-xx` | Finding | **FND-77, FND-78, FND-79** |
| `ISS-xx` | Issue | **ISS-08, ISS-09, ISS-10** |
| `RSK-xx` | Risk | **RSK-22** |
| `NFR-xx` | Non-functional requirement | **NFR-20** |
| `FR-xxx` | Functional requirement | **FR-010a** *(amendment, no CR)* |
| `RULE` versions | Rule versions published | **RULE-04 v1.1 · RULE-05 v1.1 · RULE-06 v1.1 · RULE-13 v1.1 · RULE-15 v1.4** |

Running totals: `ST` 14 · `PP` 7 · `BO` 5 · `CON` 7 · `ASM` 7 *(closed)* · **`RSK` 22** · **`ISS` 10** · `DEP` 5 · `DEC` 7 · `CSF` 6 · `KPI` 14 · `CAP` 14 · `ACT` 21 · `IQ` 12 · **`FND` 79** · `TR` 14 *(closed)* · `RC` 4 · `UR` 9 · `GAP` 14 · `OPT` 6 · `IMP` 34 · `BEN` 6 · `CST` 11 · `PRC` 16 · `ENT` 25 · `UC` 24 · `INT` 9 · `AP` 8 · `BR` 18 · **`FR` 122** · **`NFR` 20** · `RULE` 16 · `EP` 9 · `US` 96 · `SP` 4 · **`SCR` 14** · **`CR` 5**.

---

## 4. Financial and schedule position

| | Gate G2 | Gate G3 | **Gate G4** |
|---|---|---|---|
| Authorised investment | AUD 495,893 | AUD 507,293 | **AUD 518,173** |
| **Headroom** | AUD 24,107 | AUD 12,707 | **AUD 1,827** |
| Release-1 effort | 509 pts | 520 pts | **554 pts** |
| Delivered | — | — | **549 pts** |
| Go-live | W44 | W44 | **W44 — 1 February 2027** |

| Change | Cost |
|---|---|
| `CR-01` notification | +11,400 |
| `CR-03` rule simulation | +9,400 |
| `CR-04` power banks | +1,480 |
| `CR-05` interface configurability | **Declined — 9,800** |
| | **+22,280** |

**Schedule held throughout. No slip, and the Sprint 2 extension threshold was never triggered.**

---

## 5. Risk movement across Phase 7

| Direction | Risks |
|---|---|
| **Reduced sharply** | RSK-19 *(12→2)* · RSK-11 *(12→4)* · RSK-21 *(12→4)* · RSK-09 *(5→2)* · RSK-01 *(6→2)* |
| **Reduced** | RSK-16 *(3→2)* · RSK-02 *(4→3)* |
| **Raised** | **RSK-17 *(4→7)* — re-scored after a finding about the earlier score** |
| **Raised, new** | **RSK-22 *(9)* — ~30 workers need support beyond 20 minutes** |
| **Held High** | **RSK-13 *(12)* subcontractors · RSK-03 *(12)* contingency** |

**22 risks · 4 High · 0 Very High.** Was 8 High at gate G3.

---

## 6. Three things Phase 7 got wrong, recorded

| | |
|---|---|
| **1. `RSK-17` was scored down on the wrong evidence** | Reported at 4 after ST-08 published a rule unaided. That demonstration was about a **business rule**; `FR-088` is about an **interface format**. They were bundled in one requirement and only one was genuinely configurable. **Caught by writing the interface specification, two weeks after the score was reported** |
| **2. Gate G3 condition 2 was reported 23 days late** | `ISS-04` was due 30 September and reported 23 October. ST-08 was absorbed in rule configuration during Sprint 1, and the BA did not track the condition — **a gate condition with no owner in the sprint plan is a gate condition nobody is working on** |
| **3. `FR-089`'s descope created a manual control nobody flagged at the time** | Descope item 4, 2 points, invoked in Sprint 1. It was the **quarterly unverified-rule report**, so `ISS-05`'s three rules are now tracked by ST-08 in a spreadsheet. **Small, and it is exactly the shape of the problem the project exists to remove** |

> **The third is the most instructive.** The descope order was agreed before it was needed, the item was a genuine Could, and the decision took eleven minutes — all correct. **Nobody noticed that cutting an automated report creates a manual one**, and it took writing `07-08` §4 to see it.
>
> A descope is not free because an item is a Could. It is free only if nothing replaces it, and something almost always does.

---

## 7. Inputs carried into Phase 8

| Phase 7 output | How Phase 8 uses it |
|---|---|
| **12 negative tests, all passing** | **Re-run at cutover as a go/no-go input** — gate G4 condition 2 |
| 20 NFRs, 6 already verified at Sprint 2 exit | The remaining 14 verified in system test and UAT |
| `04-11` live-formula workbook | **Fourth use: the UAT reconciliation instrument.** Fifth use is the Phase 9 re-measurement |
| **Masked production copy at real volume** | UAT environment — the 500-line boundary only appears at volume |
| `07-10` cutover plan with a 41-minute rollback | Rehearsed again before 31 January |
| `07-12` training material, CST-08 intact | Delivered W36–W43 |
| **`ISS-05`, `ISS-10` open** | **Must close before the gate G5 go-live decision** |
| **FR-075's 12-day identification latency** | Tested in UAT as specified, not as originally written |
| **`RSK-22`** | Reported as a result at gate G5 |

---

## 8. What Phase 8 delivers

| Deliverable | Content |
|---|---|
| `08-01` Test strategy and approach | Levels, environments, entry and exit criteria |
| `08-02` Test conditions and coverage | `TC-xxx` traced to every FR, NFR and rule |
| `08-03` System and integration test report | Including the 8 interfaces |
| `08-04` Non-functional test report | The remaining 14 NFRs at production volume |
| `08-05` UAT plan and scripts | Business-run, by role |
| `08-06` UAT execution report | Defects, severity, disposition |
| `08-07` Defect register and triage record | — |
| `08-08` Gate G5 pack — **go-live decision** | Readiness across system, data, people and rollback |

---

## 9. One thing to carry forward

Phase 7's five most valuable findings all came from putting something in front of somebody and watching.

| Finding | Cost to find | Cost if found in production |
|---|---|---|
| **NFR-01 unachievable as written** | **3 days** — SP-01 | AUD 400,000 and a choice between two bad options |
| **FND-78** phones go flat on an 11-hour round | **3 days** of fieldwork | Unrecorded late-afternoon shifts — **the 11,007 problem rebuilt** |
| **FND-79** two people nearly merged into one | **One unfillable field** | A serious data incident involving two participants |
| **`ISS-10`** six expired credentials, live | **One instruction: recompute, don't trust** | A registration finding in the July 2027 audit |
| **US-074** right requirement, wrong build | **One rejection at a demo** | A coordinator discovering it in March |

> **Six phases of analysis produced 76 findings. Thirteen weeks of delivery produced three more and found two live compliance matters** — and every one of them came from a working thing, a real round, or a field somebody could not fill in.
>
> **The analysis was not wasted; it is what made the delivery legible.** But the specific lesson is narrower and harder: *everything a project believes about how its solution behaves in the world is a hypothesis until somebody uses it in the world.* Phase 8 is the last phase where testing that is cheaper than living with it.
