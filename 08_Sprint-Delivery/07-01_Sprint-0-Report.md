# 07-01 — SPRINT 0 REPORT

`Project-CareLink_07-01_Sprint-0-Report_v1.0`
**Sprint 0:** W22–W23, 14–25 September 2026
**Reported to the Project Board:** 28 September 2026 — **gate G3 condition 1**

> `[Applied knowledge: Ch 21.6 Spikes and technical investigation · Ch 15.5 Sequencing by risk · Ch 20.5 When a requirement proves infeasible · Ch 22.1 The BA's role in delivery]`

---

## 0. Why this report goes to the Board

Gate G3 condition 1: *"SP-01 and SP-03 results reported to the Board in writing before Sprint 2 begins. Sprint 2 does not start without them."*

The Board set that condition because `06-08` §5.1 told it that **one three-day spike determines whether the chosen solution can work at all**, and it declined to let that answer stay inside the delivery team.

**Headline: all four spikes answered. One requirement cannot be built as written. Two require a design change. One found something nobody was looking for.**

---

## 1. SP-01 — Can the platform meet NFR-01?

| | |
|---|---|
| **Question** | Can a capture be confirmed to the worker within **1.5 seconds** on a 4-year-old mid-range Android handset? |
| **V1 prototype baseline** | **4.2 seconds** *(`06-10` §3.1 defect 9)* |
| **Box** | 3 days |
| **Answer** | ⚠️ **Yes — but not as the requirement was written** |

### 1.1 What the 4.2 seconds was

The prototype confirmed the tap **after a server round trip**. On the test handset over 4G: 180 ms local processing, 3.4 s network and server, 620 ms render.

**The platform cannot do a round trip in 1.5 seconds on that device over that network, and no configuration makes it.** Measured across 40 trials, the best case was 2.9 s and the median 4.1 s.

### 1.2 What does work

Writing locally first and confirming from the local write:

| Measurement | 40 trials, 4-year-old Moto G, 4G |
|---|---|
| Local write and confirm | **0.4 s median, 0.7 s worst case** ✅ |
| Background sync to server | 2.8 s median — **invisible to the worker** |
| Same, with no connectivity | **0.4 s**, queued |

> **The requirement was right about the experience and wrong about the mechanism.** FND-22 is about how long the worker waits, not about when the server knows. A worker who taps *Arrive* and sees confirmation in 0.4 seconds has had a better experience than paper, whether or not a server has heard about it yet.

### 1.3 The design change this forces

**The offline store becomes the primary write path for *all* capture, not a fallback for Regional workers.**

| | Before SP-01 | After |
|---|---|---|
| Metro worker, good signal | Writes to server, local store unused | **Writes locally, syncs in background** |
| Regional worker, no signal | Writes locally, syncs later | Identical — **no mode switch** |
| What the worker is told | *"Saved"* | **Two states: *Saved on your phone* → *Sent***, per FR-055 |

| Consequence | Effect |
|---|---|
| One capture path instead of two | **Removes a whole class of defect** — the mode switch at the signal boundary, which is where Regional workers would have hit it most |
| FR-055's state model | **Was a usability requirement. Now load-bearing** |
| NFR-08 | **Satisfied structurally rather than by a fallback.** Capture genuinely does not depend on the back end |
| Effort | **+13 points, Sprint 2** — `CR-02` |
| Cost | **Nil.** Within the partner's fixed-price build scope; it is a smaller build than two paths |

### 1.4 NFR-01 amended

| | |
|---|---|
| **Was** | *"Arrival or completion shall be confirmed to the worker within 1.5 seconds"* |
| **Now** | *"Arrival or completion shall be confirmed to the worker within **1.5 seconds**, from the local record. Synchronisation to the server is not part of this measurement and shall be invisible to the worker."* |
| Measured | 0.4 s median, 0.7 s worst case — **passes with margin** |
| **RSK-19** | **12 → 6.** The single largest technical risk in the project, halved by three days of measurement |

> **This is the spike paying for itself twice.** It saved the project from a requirement that could not be met, and it produced a better design than the one it tested — one capture path, no mode switch, and NFR-08 met by architecture instead of by exception handling.

---

## 2. SP-02 — Does the platform's rules engine support versioning and simulation?

| | |
|---|---|
| **Box** | 3 days |
| **Answer** | ⚠️ **Versioning yes. Simulation no.** |

| Capability | Platform | Verdict |
|---|---|---|
| Rules as configuration, not code | ✅ Native | FR-079, FR-082 met |
| Versioning with effective dates | ✅ Native | FR-080, FR-081 met |
| Prior versions queryable | ✅ Native | FR-080 met |
| Conflict detection at publication | ⚠️ Partial — detects overlapping conditions, not contradictory outcomes | FR-087 needs configuration work |
| **Simulation against historical data** | ❌ **Not supported** | **FR-085 must be built** |

### 2.1 The decision

FR-085 — *simulate a proposed rule against the preceding eight weeks of claim lines* — was rated **Must**. It is the control that stops `RULE-05`-style drift becoming permanent, and `06-06` §5.1 is the evidence that drift happens.

| Option | Cost | Assessment |
|---|---|---|
| **A — Build simulation** | **+21 points, AUD 9,400** | Delivers FR-085 as specified |
| B — Downgrade to Should, defer to release 2 | Nil | **ST-08 would publish rules with no idea of their effect.** The `RULE-15` correction suggests she will be publishing in her first year |
| C — Manual simulation by ST-09 against the `04-11` workbook | Nil cash | **Reintroduces RSK-16.** The control would depend on the person it exists to protect against |
| **Chosen** | **A** — **`CR-03`** | Project Board, 28 September |

| | |
|---|---|
| Funded from | The remaining descope headroom — **AUD 12,707** |
| **Headroom after `CR-03`** | **AUD 3,307** |

> **Option C is the one worth naming.** It costs nothing and it would have been accepted in many projects. It also makes the rule-change control dependent on ST-09 running a spreadsheet — which is `RSK-16` rebuilt inside the solution that was bought to remove it.

---

## 3. SP-03 — Does the funder acknowledge claim lines individually?

| | |
|---|---|
| **Question** | `ISS-06`. **FR-075** requires the alert to name the specific unacknowledged lines |
| **Box** | 2 days |
| **Answer** | ❌ **No. FR-075 cannot be built as written** |

### 3.1 What the funder actually returns

Confirmed against the interface specification and a test submission.

| Message | Timing | Content |
|---|---|---|
| **Submission receipt** | Immediate | **A count of lines accepted into processing. No line identifiers** |
| **Rejection advice** | 3–5 business days | Line-level, with rejection codes |
| **Remittance** | 10–14 business days | Line-level, with paid amounts |

> **The receipt is count-only.** There is no message, at any point, that says *"these specific lines arrived"*. Line identity is only ever available **retrospectively**, by inference from what later comes back.

### 3.2 What can be built

| Control | Detection | Latency |
|---|---|---|
| **Count comparison** — `lines_sent` vs count on receipt | **Truncation detected** | **Immediate** ✅ |
| **Line reconstruction** — submitted set minus (rejected ∪ paid ∪ in-flight) | **Names the lost lines** | **10–14 business days** ⚠️ |

**So:** truncation is caught immediately; *which* lines were lost is known about two weeks later.

### 3.3 FR-074 and FR-075 amended

| | |
|---|---|
| **FR-074** | Unchanged. `lines_sent` compared against the receipt count on every sub-batch. **Alert immediate** |
| **FR-075 was** | *"raise an alert naming the specific unacknowledged lines"* |
| **FR-075 now** | *"On a count mismatch, raise an immediate alert stating the number of lines unaccounted for and the sub-batch. **Identify the specific lines by reconciliation against the rejection advice and remittance, and report them within 15 business days of submission.**"* |
| Version | `06-04` **v1.2** — amended under gate G3 condition 5 |
| Effort | +5 points, Sprint 3 *(the reconciliation job)* |
| Cost | Nil |

| | |
|---|---|
| **`RSK-21`** | **12 → 8.** The control is weaker than specified and it exists |
| What is lost | Two weeks of latency between *"we lost something"* and *"we lost these"* |
| What is gained | **Truncation becomes detectable at all.** The As-Is had nothing — which is why FND-51's history is unrecoverable and always will be |

> **Honest framing for the Board.** The requirement was written in Phase 5 against an assumption about an external interface that nobody checked, and it passed verification and traceability with that assumption inside it. Two days of investigation in Sprint 0 established the truth; the same discovery in Sprint 3 would have arrived with the batch submission code already built around it.
>
> **A control that detects a loss immediately and identifies it in two weeks is not the control that was specified. It is enormously better than the control that exists today, which is none.**

---

## 4. SP-04 — Can the 218 conflicting participant records be resolved mechanically?

| | |
|---|---|
| **Box** | 3 days, Sprint 1 — **brought forward to Sprint 0** |
| **Answer** | ⚠️ **164 mechanically, 54 need human review — and the count was wrong** |

### 4.1 Resolution profile

| Conflict type | Records | Resolvable under the precedence rule? |
|---|---|---|
| Plan end date disagrees between stores | 94 | **✅ 94** — funder record takes precedence |
| Funding reference disagrees | 38 | **✅ 38** — funder record takes precedence |
| Contact details disagree | 55 | **✅ 32** mechanically; **23** have no determinable recency |
| Name spelling or form disagrees | 24 | **⚠️ 0** — all 24 need a human |
| Participant appears twice | 7 | **⚠️ 0** — see §4.2 |
| | **218** | **164 mechanical · 54 review** |

**54 records × ~12 minutes review = ~11 hours**, ST-04 and ST-08, scheduled in Sprint 4 before cutover.

### 4.2 The thing nobody was looking for

Seven of the 218 are not conflicts. **They are the same person entered twice under two different funder references** — a participant whose plan was renewed under a new reference, with a second record created rather than the existing one updated.

> **FND-77.** The duplicate-participant count is understated. `04-10` found **45 duplicate participants across 51 rows** by matching on name and date of birth. These seven match on neither — one has a different name form, and three have no date of birth in one of the two records. They were found by matching on *address plus plan history*, which no earlier profile ran.
>
> **Revised: 52 duplicate participants, 58 rows.** The 45/51 figure in `04-10`, `04-12` and the `RECONCILIATION.md` note describes what name-and-date-of-birth matching finds. It is not wrong; it is the limit of the method that was used.

| Consequence | |
|---|---|
| Migration scope | 7 additional merges, each needing ST-08 approval under UC-20 |
| **Claim implication** | **A participant with two records may have had services claimed against both.** Whether this produced R03 duplicate-line rejections is being checked against the `04-11` dataset |
| Tracked as | **`ISS-08`**, ST-09 with ST-12 |
| Effort | +3 points, Sprint 4 |

> **This is the fourth time in two months that a figure the project was confident about turned out to be the output of one method rather than the truth.** `RULE-05`, `RULE-06`, `RULE-15`, and now the duplicate count. In every case the number was right for the question that was asked and wrong for the question people thought it answered.

---

## 5. Sprint 0 also delivered

| Item | Status |
|---|---|
| Development, Test, UAT, Production environments | ✅ Provisioned |
| UAT sized for a **masked production copy at real volume** | ✅ — `05-07` §6 |
| Partner team onboarded, 6 people | ✅ |
| Backlog refined to Sprint 1 Definition of Ready | ✅ 12 stories |
| `RULE_VERSION` seed structure agreed with ST-08 | ✅ — `07-08` |
| **Negative test suite scaffolded — 12 tests, all failing** | ✅ **Correct state: nothing is built** |

---

## 6. Baseline changes arising from Sprint 0

| Change | Type | Effort | Cost | Authority |
|---|---|---|---|---|
| **`CR-02`** Offline store as the primary write path | **Design change** | +13 pts | **Nil** | BA with ST-12, noted to Board |
| **`CR-03`** Build rule simulation | **Scope addition** | +21 pts | **AUD 9,400** | **Project Board, 28 Sep** |
| **NFR-01** amended — local confirm | Clarification | — | Nil | BA, ST-12 |
| **FR-075** amended — count immediate, lines in 15 days | **Degradation, disclosed** | +5 pts | Nil | **Board, condition 5** |
| **FND-77 / `ISS-08`** 7 further duplicates | **New finding** | +3 pts | Nil | ST-08 |

| | Before | After |
|---|---|---|
| Release-1 effort | 520 points | **562 points** |
| Investment | AUD 507,293 | **AUD 516,693** |
| **Headroom** | AUD 12,707 | **AUD 3,307** |

---

## 7. Risk position after Sprint 0

| Risk | Movement | Reason |
|---|---|---|
| **RSK-19** field app slower than paper | **12 → 6** | **SP-01. Measured at 0.4 s against a 1.5 s target** |
| **RSK-21** reconciliation not buildable | **12 → 8** | SP-03. Degraded control specified and buildable |
| **RSK-11** sync duplicates | **held, 12 High** | **`CR-02` makes the sync path universal — FR-054's idempotency key now carries *all* capture, not a third of it** |
| **RSK-17** funder rule change | **8 → 6** | SP-02 confirmed native versioning; `CR-03` adds simulation |
| **RSK-02** migration data quality | **4 → 6** | **Raised. FND-77 found the duplicate profile incomplete** |
| **RSK-03** contingency inadequate | **raised, 12 High** | **Headroom down to AUD 3,307.** `03-04` said the contingency does not cover the two risks that matter; it now barely covers anything |

**Two reduced sharply, two raised, one held. 21 risks, 7 High, 0 Very High.**

> **RSK-11 is the one to watch.** `CR-02` is a good design change and it triples the exposure of FR-054. Before Sprint 0, an idempotency defect would have corrupted records for 37 Regional workers; now it would corrupt records for all 118. The negative test for FR-054 moves from *desirable before Sprint 2 closes* to **mandatory**.

---

## 8. Board decision, 28 September 2026

| | |
|---|---|
| Gate G3 condition 1 | ✅ **Discharged.** SP-01 and SP-03 reported in writing |
| **`CR-02`** | **Noted.** No cost, better design |
| **`CR-03`** | **APPROVED.** AUD 9,400 from headroom |
| **FR-075 degradation** | **ACCEPTED**, with the latency stated in the gate G4 pack |
| **Sprint 2** | **Cleared to begin** |
| New condition | **Headroom below AUD 5,000 is reported at every Board meeting from now** |

> *"You've told us the thing we were most worried about is fixed, the thing we weren't worried about can't be built as written, and we have three thousand dollars left. That's a better position than we were in last month, and it doesn't feel like one."*
> — **ST-01, Dr Helen Marsden, CEO**
