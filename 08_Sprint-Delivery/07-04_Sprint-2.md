# 07-04 — SPRINT 2 BA PACK

`Project-CareLink_07-04_Sprint-2_v1.0`
**Sprint 2:** W27–W29, 19 October – 6 November 2026
**Sprint goal:** *A support worker can record a service in the shift, with or without signal, and a coordinator cannot change a shift without recording it.*

> `[Applied knowledge: Ch 22.1 The BA in delivery · Ch 22.4 Sprint review as validation · Ch 16.2 Verifying a non-functional requirement · Ch 19.6 Field testing · Ch 11.7 Process change and the people in it]`

---

## 0. What rests on this sprint

| | |
|---|---|
| **BEN-01** coordinator admin reduction | **AUD 73,626/yr** — US-025 |
| **BEN-03** leakage recovery | **AUD 38,502/yr** — US-030 to US-035 |
| | **AUD 112,128 — 42% of the total benefit** |
| NFRs verified at exit | **NFR-01, 02, 08, 09, 12, 15** |
| Gate G2 conditions due | **3 — paper withdrawal date** · **4 — Regional field test** |
| Board condition | **If Sprint 2 lands below 150 points, Phase 7 extends and go-live slips** *(`07-03` §6.1)* |

---

## 1. Committed backlog — 166 points

| Story | Points | Delivered |
|---|---|---|
| US-012 one participant view *(FR-016 descoped)* | 3→0 | — |
| **US-023 allocation as `SHIFT_ALLOCATION`** | 8 | ✅ |
| US-024 released allocation retained | 5 | ✅ |
| **US-025 release and unfill as ONE action** | **13** | ✅ |
| US-026 instant credential check on reallocation | 5 | ✅ |
| US-027 override needs countersignature | 5 | ✅ |
| US-028 today's shifts on opening | 5 | ✅ |
| US-029 current participant information | 5 | ✅ |
| **US-030 arrival in one tap** | 8 | ✅ |
| US-031 completion in one tap | 5 | ✅ |
| US-032 actual times distinct from scheduled | 5 | ✅ |
| **US-033 whole shift captured with no signal** | **13** | ✅ |
| US-034 records send themselves on reconnection | 8 | ✅ |
| **US-035 idempotency key** | 8 | ✅ |
| US-036 worker sees whether a record arrived | 5 | ✅ |
| US-037 progress note required | 5 | ✅ |
| US-039 participant confirms | 3 | ✅ |
| US-040 duration variance to coordinator | 3 | ✅ |
| US-041 non-delivery with reason | 5 | ✅ |
| US-042 own portion of a shared shift | 5 | ✅ |
| **US-043 incident in the shift** | 8 | ✅ |
| US-044 shift change without telephoning | 5 | ✅ |
| **`CR-02` offline store as primary write path** | **13** | ✅ |
| `FR-051a` reversible completion, 15 min | 3 | ✅ |
| `FR-053a` offline-cancellation conflict to a human | 5 | ⚠️ **carried** |
| `FR-010a` backdated plan recomputation | 3 | ✅ |
| US-074 rebuilt — notification failure channel | 5 | ✅ |
| US-085 access-log retrieval *(carried from S1)* | 3 | ⚠️ **carried** |
| | **166** | **158 delivered · 8 carried** |

---

## 2. NFR verification at sprint exit

> Six NFRs verified here rather than at UAT, per `06-05` §5. **If the field app is wrong, the project needs to know in week 29, not week 38.**

| NFR | Target | Measured | Verdict |
|---|---|---|---|
| **NFR-01** | Confirm ≤ **1.5 s** from the local write | **0.5 s median, 0.9 s worst** · 60 trials, Moto G 2022 | ✅ **Pass** |
| **NFR-02** | Android 11+, iOS 15+, screen ≥ 5.0" | 11 device models tested, including 3 workers' own handsets | ✅ Pass |
| **NFR-08** | Capture independent of the back end | **Back end offline for a full 8-hour shift. 6 shifts captured, 0 lost** | ✅ **Pass** |
| **NFR-09** | 7 days of cached reference data | 7 days held, verified after a 9-day disconnection | ✅ Pass |
| **NFR-12** | Device data encrypted, ≤ 7 days retained | Inspection plus forensic test on a wiped handset | ✅ Pass |
| **NFR-15** | First unassisted capture after **≤ 20 min** training | **6 of 8 passed. 2 failed** — see §4 | ⚠️ **Conditional** |

### 2.1 The negative test that mattered most

**FR-054 — idempotency.** `07-01` §7 raised this from *desirable* to **mandatory** when `CR-02` made the sync path carry all 118 workers rather than 37.

| Test | Result |
|---|---|
| Submit the same record 50 times from a client simulating a flapping connection | **1 record created, 49 ignored** ✅ |
| Kill the app mid-upload, relaunch, resync | **1 record** ✅ |
| Two devices, same worker, same shift, both offline, both sync | **1 record, conflict flagged to a human** ✅ |
| 10,000-record replay at 3× expected volume | **0 duplicates** ✅ |

> **The failure this prevents is specific:** a duplicate service record becomes a duplicate claim line, becomes an R03 rejection — rebuilding the AUD 331,412 problem the project exists to remove, inside the new system. Four tests, all passing, on the requirement `06-04` called the highest-consequence line in the catalogue.

---

## 3. The Regional field test — gate G2 condition 4

| | |
|---|---|
| When | 28–30 October 2026 |
| Who | **5 Regional support workers**, 3 of whom had never seen the app |
| Where | Their actual rounds — 47 shifts over 3 days, across the three Regional subdistricts |
| Measured | Capture completion · time per capture · sync behaviour · **what went wrong** |

### 3.1 Results

| Measure | Result |
|---|---|
| Shifts captured in the shift | **47 of 47** — 100% |
| Median time, arrive + complete + note | **1 min 48 s**. **Paper baseline: 2 min 20 s** *(`02-02` observation)* |
| Shifts with no signal at some point | **31 of 47 — 66%** |
| Records lost | **0** |
| Records needing manual intervention | **0** |
| Sync delay, longest | **4 h 10 min** — a worker who had no signal until returning to town |

> **The app is 23% faster than paper.** FND-22 was the hardest constraint in the project, defended by the most experienced worker in the focus group on exactly these grounds, and it is met. **Gate G2 condition 4 is discharged.**

### 3.2 The thing the field test found that nothing else would have

> **FND-78. The phones run out of battery.**

A Regional round is 9 to 11 hours. The app keeps the screen awake at each capture and retries sync in the background. On day one, **two of five workers' phones were below 10% by 3pm**, and one was flat before the last shift.

| | |
|---|---|
| Why no requirement covered it | **The devices belong to the workers.** `02-11` recorded that they carry their own phones; NFR-02 accommodates it. Nobody asked what an 11-hour day does to a 4-year-old battery |
| Why it is serious | A flat phone at 4pm means the last shifts of the day go unrecorded — **which is the 11,007 problem, recreated by a design nobody questioned** |
| What it is not | A usability problem. It is a **failure mode that produces exactly the outcome the project exists to prevent** |

**Response, agreed with ST-03 on 30 October:**

| Action | Detail | Cost |
|---|---|---|
| **`NFR-20`** *(new)* | A full Regional round — 11 hours, 12 shifts — shall consume **no more than 35% of a 4-year-old handset's battery** | — |
| Technical | Screen wake removed; sync retry backs off aggressively on low battery; no background location | **+5 points, Sprint 3** |
| Operational | **RCS provides a power bank to every Regional worker** | **AUD 1,480** — `CR-04` |
| Verification | **Repeat field test in Sprint 4**, measured | — |

> `CR-04` is AUD 1,480 against **AUD 3,307 of remaining headroom.** Small, and it is the kind of cost that gets refused as *"not a project cost"* and reappears as a benefit that never lands. **It was put to the Board as a benefit-protection item, not an equipment request**, and approved on that basis. Headroom now **AUD 1,827**.

---

## 4. NFR-15 — the two who failed

Eight support workers, **none involved in design** *(NFR-15's own condition)*, given 20 minutes of training and asked to complete a capture unassisted.

| | |
|---|---|
| Passed | **6** — median 11 minutes to first unassisted capture |
| **Failed** | **2** |

Both were workers with limited smartphone use outside calls and messages. Both completed a capture **with a second person present**; neither could do it alone inside 20 minutes.

### 4.1 What was changed, and what was not

| Changed | Not changed |
|---|---|
| SCR-01 now opens on **today's shifts** with no list navigation — one of the two failures was navigation, not capture | **The 20-minute target.** It is CST-08's assumption and the training budget was made non-transferable at gate G2 precisely so this could not be absorbed by *"more training"* |
| Training restructured: capture first, everything else later | **The two-tap design.** Both failures were before the taps, not at them |
| **A named buddy for the first week**, for anyone who wants one — ST-03's commitment | — |

### 4.2 Stated plainly

> **NFR-15 is conditionally met: 75% at 20 minutes.** The two failures are real and they are not a reason to redesign a screen that six people learned in eleven minutes.
>
> They are a reason to say, in the gate G4 pack, that **roughly a quarter of the workforce will need support beyond the training budget's assumption** — and to let ST-03 plan for it rather than discover it in the first week of go-live, which is `03-03` IMP-P01 arriving as a measured number instead of a concern.
>
> `03-01`'s congruence analysis warned that a technology-only change restores the same misfit around a newer system. **This is what that looks like in week 29.**

---

## 5. Gate G2 condition 3 — the paper withdrawal date

| | |
|---|---|
| **Decision** | Paper timesheets withdrawn **31 March 2027**, 8 weeks after go-live |
| **Owner** | **ST-03 Fiona Grady** |
| Why not at go-live | A parallel period is needed for the controlled exception path *(FR-057)* to prove itself, and to let the 2 workers from §4 reach competence without a cliff |
| Why a date at all | **A parallel run with no end date never ends.** `02-05` recorded that paper persisted for six years because nothing ever stopped it |
| Condition | **Exception-entry rate below 2% for 4 consecutive weeks** before withdrawal, measured at KPI-04 |

**Gate G2 condition 3 discharged.**

---

## 6. Sprint review, 6 November

| | |
|---|---|
| Stories accepted | **26 of 28** |
| Carried | `FR-053a` offline-cancellation conflict · US-085 access-log retrieval |
| **Delivered** | **158 points** |
| **Board threshold** | **150** |
| **Outcome** | ✅ **Above threshold. Phase 7 is not extended. Go-live holds at W44** |

### 6.1 US-025 demonstrated

The 13-point story — release and unfill as one action. ST-04 was asked, in the demo, to change a shift **without recording it**, by any route she could find.

> She tried four: closing the panel mid-change, the browser back button, assigning without selecting a reason, and leaving the screen open and timing out. **All four left the shift in its original state or in a recorded released state. None produced an unrecorded change.**
>
> **That is FR-032 verified by the person whose workaround it exists to remove**, and it is a better test than the automated negative test that also passed. RC-02 is closed structurally in the component where it lived.

---

## 7. Velocity and forecast

| | Sprint 1 | Sprint 2 |
|---|---|---|
| Committed | 139 | 166 |
| Delivered | 131 | **158** |
| Velocity/week | 43.7 | **52.7** |

| | |
|---|---|
| Release-1 demand after descope | 549 + 5 *(NFR-20)* + 1.5 *(`CR-04` admin)* ≈ **554** |
| Delivered to date | **289** |
| Remaining | **265 over 5 weeks = 53/week** |
| Forecast velocity | **53–55** |
| **Assessment** | ⚠️ **Achievable with no buffer** |

> **No buffer is the honest statement.** Every remaining sprint must land at forecast velocity, with AUD 1,827 of financial headroom and item 6 of the descope order — FR-017, 8 points — as the only remaining lever before the Business Case changes.
>
> `03-04` concluded that the contingency does not cover the two risks that matter and no reserve would. **Week 29 is where that stops being an analytical observation.**

---

## 8. Risk and issue movement

| Item | Movement |
|---|---|
| **RSK-19** field app slower than paper | **6 → 2.** Measured at **1:48 against paper's 2:20** in a real Regional round |
| **RSK-11** sync duplicates | **12 → 4.** Four negative tests passed, including 10,000-record replay |
| **RSK-01** delivery capacity | **9 → 7.** Velocity recovered; no buffer |
| **RSK-03** contingency inadequate | **held, 12 High.** Headroom AUD 1,827 |
| **`RSK-22`** | **NEW, 9.** **A quarter of the workforce needs support beyond the training budget's assumption.** ST-03 |
| **`FND-78`** | **NEW.** Battery exhaustion on worker-owned handsets over an 11-hour Regional round |
| **`CR-04`** | **APPROVED.** Power banks, AUD 1,480 |
| **`NFR-20`** | **NEW.** Battery consumption ceiling, verified by repeat field test in Sprint 4 |

---

## 9. One thing worth recording

The project spent five phases, 76 findings, 63 validation defects and a clickable prototype establishing that field capture had to be fast, offline-capable and in-shift. **All three were met.**

Then five workers took the app on their actual rounds for three days and found that **the phones go flat.**

> No requirement covered it. No model showed it. No stakeholder mentioned it — because the devices belong to the workers, and nobody owns a question about somebody else's battery.
>
> **It would have produced unrecorded late-afternoon shifts: the 11,007 problem, rebuilt by a solution designed to prevent it**, and discovered in production as a mysterious pattern of missing records after 3pm in the Regional area.
>
> **Three days of fieldwork found what six months of analysis could not**, and the reason is simple: analysis asks what people do, and fieldwork finds out what happens.
