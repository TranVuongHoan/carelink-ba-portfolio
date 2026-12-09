# 07-10 — MIGRATION SPECIFICATION AND DRY RUN

`Project-CareLink_07-10_Migration_v1.0`
**Dry run:** 2–5 December 2026 · **Cutover:** 29–31 January 2027
**Technical owner:** ST-12 Michael Chen · **Data decisions:** ST-08 Sandra Kovac

> `[Applied knowledge: Ch 24.2 Data migration · Ch 13.6 Logical to physical mapping · Ch 24.4 Cutover and rollback · Ch 17.4 Reconciling conflicting sources]`

---

## 1. What is being moved, and from where

Thirteen physical stores into seven. `04-09` §4's fragmentation, resolved.

| Source | Records | Target | Defect to resolve first |
|---|---|---|---|
| **4 participant stores** | 400 participants | D1 | **218 conflicts · 52 duplicates across 58 rows** |
| Participant plan records | 612 plans | D1 | **`PLAN` had no identifier** — assigned on migration |
| Rostering tool + spreadsheet | 78,000 shifts FY2026 | D3 | **62% of post-allocation changes never recorded — unrecoverable** |
| Paper timesheets + 3 regional CSVs | **63,497 of 73,383** | D3 | **11,007 with no evidence — unrecoverable** |
| MYOB claim history | 48,000 lines | D4 | Historical R03 cases re-expressed through `CLAIM_LINE_SHIFT` |
| Credential spreadsheet | 118 workers, 284 credentials | D2 | Currency **recomputed**, not trusted |
| 2 rule spreadsheets + 1 person's memory | **14 statements → 16 rules** | D5 | **3 at `source_verified = false`** |
| Switchboard call log | 300 coded calls | — | **Not migrated.** Investigation evidence, retained as an artefact |

---

## 2. The 218 conflicting participants

> The precedence rule was the last gate G3 prerequisite to close *(`06-11` §3, signed ST-08 on 1 September)*. This is it applied.

### 2.1 The precedence rule, as signed

| Field group | Authoritative source | Rationale |
|---|---|---|
| **Plan dates, funding reference, line-item budgets** | **Funder record** | The funder issues them. RCS copies them |
| **Contact details, address, access notes, support preferences** | **RCS intake record** | RCS maintains them; the funder's copy is a snapshot at plan issue |
| **Name and date of birth** | **Neither automatically — human review** | A name mismatch may be a different person. §2.3 |
| Where recency is determinable and sources disagree within a group | **Most recent dated record** | — |
| Where recency is **not** determinable | **Human review** | — |

### 2.2 Resolution profile

| Conflict type | Records | Mechanical | Review |
|---|---|---|---|
| Plan end date disagrees | 94 | **94** | — |
| Funding reference disagrees | 38 | **38** | — |
| Contact details disagree | 55 | 32 | **23** |
| Name spelling or form disagrees | 24 | — | **24** |
| Participant appears twice | 7 | — | **7** |
| | **218** | **164 (75.2%)** | **54 (24.8%)** |

Every mechanical decision records **the rule applied, the source chosen, the value discarded and the timestamp** — `FR-109`. Every review decision records **the reviewer and the reason** — `FR-005`.

### 2.3 Human review — 54 records

| | |
|---|---|
| Reviewers | **ST-04** Tomas Nilsen *(coordinator knowledge)* and **ST-08** Sandra Kovac *(approval)* |
| Estimate | 11 hours |
| **Actual** | **9 h 20 min** |
| Outcome | 53 resolved · **1 escalated — §2.4** |

### 2.4 The record that was two people

One of the seven duplicate candidates was **two different people at the same address with the same surname** — a mother and an adult daughter, both RCS participants.

> Had the merge run mechanically it would have **combined two participants' plans, services and incident histories into a single record.**
>
> **The safeguard that caught it was `FR-005`:** a merge requires a recorded reason and an author. ST-08 could not write a reason, so she looked — and found two dates of birth and two funder references.
>
> **`FND-79`.** The requirement existed because an auditor would ask who merged two records and why. It turned out to be the control that prevented a serious data incident. **An accountability control and a safety control are frequently the same control**, and that is a better argument for audit fields than compliance is.

---

## 3. The two unrecoverable gaps

> A migration plan that claims to fix these is lying.

| Gap | Size | What migration does |
|---|---|---|
| **Services with no evidence** | **11,007 in FY2026** | Nothing. **No software creates a record of a service delivered in 2025 and never written down** |
| **Unrecorded roster changes** | **62% of post-allocation changes** | Nothing. The history does not exist |

### 3.1 How the 11,007 are handled

| | |
|---|---|
| Migrated | **62,376 service records with evidence**, of 73,383 delivered |
| The gap | **Explicitly represented** — shifts exist with `status = Delivered` and no `SERVICE_RECORD`, rather than being silently dropped |
| Why | A missing record that looks like a missing shift is worse than a missing record that is visible as one |
| Disclosure | **`03-03` IMP-I07** — carried as a disclosure item for the **July 2027 registration audit** |
| Owner | ST-08 |

> **The To-Be prevents recurrence from go-live. The gap before go-live is disclosed.** `05-01` §6 and `05-06` §8 both say this; it is repeated here because the migration is where the temptation to quietly reconstruct is strongest.

---

## 4. Dry run results — 2 to 5 December

| Step | Target | Result |
|---|---|---|
| Extract from 13 sources | — | ✅ 4 h 10 min |
| Transform and apply precedence | 164 mechanical | ✅ 0 failures |
| Human review | 54 | ✅ 53 resolved, 1 escalated |
| **`ISS-08` duplicate merges** | 7 | ⚠️ **6 merged, 1 was two people** |
| Load participants | 400 | ✅ |
| Load plans | 612 | ✅ All with a `plan_id` |
| Load shifts | 78,000 | ✅ |
| Load service records | 62,376 | ✅ **11,007 gap visible as specified** |
| Load claim lines | 48,000 | ✅ Re-expressed through `CLAIM_LINE_SHIFT` |
| Load workers and credentials | 118 / 284 | ✅ Currency recomputed; **6 found expired** |
| Load rules | 16 | ✅ 3 flagged |
| **Reconciliation against `04-11`** | Exact | ✅ **§5** |
| **Rollback rehearsal** | — | ✅ **Reversed in 41 minutes** |

### 4.1 Six expired credentials found on recomputation

Credential currency was recomputed from source documents rather than trusted from the spreadsheet. **Six credentials recorded as current had expired** — between 11 and 94 days.

| | |
|---|---|
| Services delivered against them | **Being checked by ST-08** |
| Why it happened | FND-43 — currency was tracked on a personal spreadsheet with manual date entry |
| Why it matters | **This is the registration exposure the credential control exists to close**, and it was live until the day the data was recomputed |
| Tracked as | **`ISS-10`**, ST-08 |
| What the To-Be does | `FR-019` makes allocation to an expired credential impossible. **From go-live, this cannot recur** |

> **Found by refusing to trust a source.** The migration specification said *recompute, do not trust* for exactly one data item, on the strength of one Phase 4 finding — and it surfaced a live compliance matter four weeks before cutover.

---

## 5. Reconciliation against `04-11`

Every migrated figure checked against the live-formula workbook built in Phase 4.

| Measure | `04-11` | Post-migration | Match |
|---|---|---|---|
| Revenue FY2026 | AUD 22,064,755 | AUD 22,064,755 | ✅ |
| Shifts | 78,000 | 78,000 | ✅ |
| Delivered | 73,383 | 73,383 | ✅ |
| Claim lines | 48,000 | 48,000 | ✅ |
| Rejection rate | 9.00% | 9.00% | ✅ |
| Record latency, mean | 3.54 days | 3.54 days | ✅ |
| Within 24 hours | 15.57% | 15.57% | ✅ |
| High-risk records | 2,227 | 2,227 | ✅ |
| **Participants** | 400 | **400** | ✅ |
| **Duplicate rows removed** | — | **58 → 52 participants** | ✅ |

**Exact reconciliation on every measure.**

> `04-12` §7 instructed: *"the `04-11` workbook is the Phase 9 re-measurement instrument. Do not rebuild it — rerun it."* It has now been used **four times** — as the baseline, as the `ISS-07` quantification instrument, as the dashboard acceptance test, and as the migration reconciliation. **It was the most skippable deliverable in Phase 4.**

---

## 6. Cutover plan — 29 to 31 January 2027

| | Time | Activity | Reversible? |
|---|---|---|---|
| **Fri 29 Jan** | 17:00 | Legacy systems read-only. Final extract | ✅ |
| | 18:00–23:00 | Transform, apply precedence, load | ✅ |
| **Sat 30 Jan** | 09:00–13:00 | **Reconciliation against `04-11`.** Go / no-go | ✅ |
| | 13:00–17:00 | 54 review decisions applied; 6 merges | ✅ |
| **Sun 31 Jan** | 09:00–12:00 | Smoke tests; **12 negative tests re-run** | ✅ |
| | 12:00 | **GO / NO-GO — ST-03 with ST-12** | **Last reversible point** |
| | 14:00 | Users enabled; notification gateway live | ⚠️ Partial |
| **Mon 1 Feb** | 07:00 | **Live. Rules v1.0 effective** | ❌ |
| | | Hypercare begins — 4 weeks | — |

| | |
|---|---|
| **Rollback window** | Until **Sunday 12:00** |
| Rehearsed | **41 minutes**, dry run |
| Trigger | Reconciliation failure, a negative test failing, or ST-03's judgement |
| Parallel running | **Paper timesheets continue until 31 March 2027** — gate G2 condition 3 |

> **The go/no-go sits at Sunday midday with ST-03**, not with ST-12 and not with the partner. The business owner decides whether to accept the data, because the question — *is this good enough to run the organisation on?* — is a business question.

---

## 7. Risk position

| Risk | Score | Position |
|---|---|---|
| **RSK-02** migration data quality | **3** | Dry run clean; reconciliation exact; rollback rehearsed |
| **`ISS-10`** six expired credentials | **Open** | ST-08 checking services delivered against them |
| `ISS-08` duplicates | **Closed** | 6 merged, 1 correctly refused |
| **FND-48** 11,007 unrecoverable | **Carried** | Disclosed, July 2027 audit |

---

## 8. One thing worth recording

The migration specification contained one instruction that was not in any requirement: **recompute credential currency, do not trust the source.**

> It was written because `04-10`'s data dictionary recorded that the credential spreadsheet had manual date entry and no validation — a single line in a 102-field document.
>
> It found **six credentials that were live and expired**, which is the exact registration exposure the whole credential control exists to prevent, sitting in the data on the day before cutover.
>
> **Every other source was migrated as found.** The one that was challenged was the one that failed. There is no general rule to draw from that except the uncomfortable one: **a migration trusts almost everything, and the things it trusts are untested.**
