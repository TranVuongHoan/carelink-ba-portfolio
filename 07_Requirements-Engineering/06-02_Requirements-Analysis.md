# 06-02 — REQUIREMENTS ANALYSIS AND RULE VALIDATION

`Project-CareLink_06-02_Requirements-Analysis_v1.0`
**Date:** 4 August 2026 · **Rule validation workshop:** 31 July 2026, 3 hours
**Attending:** ST-09 Colin Baptiste, ST-08 Sandra Kovac, ST-02 Raj Patel, BA

> `[Applied knowledge: Ch 17.3 Requirements analysis — filtering, classifying, resolving conflicts · Ch 18.2 Business rules as a separate concern · Ch 2.4 Protocol analysis follow-up · Ch 19.3 Resolving conflicting requirements]`

---

## 1. What came into this phase

| Source | Raw items |
|---|---|
| `02-12` seven problems, four root causes | 7 problem statements |
| `02-03` tacit rules recovered by think-aloud | **14, all `pending validation`** |
| `03-01` capability gaps | 14 |
| `05-04`/`05-05` use cases | 24 |
| Stakeholder statements captured across Phases 2 and 5 | **212 raw statements** |
| | |

**212 raw statements → 136 requirements.** What happened to the other 76 is §4.

---

## 2. Filtering the 212 raw statements

> `[Applied knowledge: Ch 17.3]`

| Disposition | Count | % |
|---|---|---|
| Became a requirement | **136** | 64.2% |
| **Duplicate** — the same need stated by two or more roles | 31 | 14.6% |
| **Already a business rule**, not a requirement | 14 | 6.6% |
| **A solution, not a requirement** — reworded to state the need | 18 | 8.5% |
| **Out of boundary** — `05-03` §4 | 9 | 4.2% |
| **Rejected** — no traceable business need | **4** | 1.9% |
| | **212** | |

### 2.1 Eighteen solutions restated as needs

The most common defect in raw elicitation output is a stakeholder describing *how*, which freezes a design decision before anyone has evaluated it.

| As stated | Restated as |
|---|---|
| *"We need a dropdown with all the service types"* | `FR-041` — the worker must record the service type delivered against the rostered type |
| *"Give Colin a button to re-run the batch"* | `FR-072` — a batch rejected by validation must be correctable and re-validated without re-keying |
| *"It should email me every morning"* | `FR-026` — a coordinator must be notified of unfilled shifts in time to act |
| *"Put it on a tablet"* | `NFR-02` — field capture must work on the devices support workers actually carry |

> The last one matters. *"Put it on a tablet"* would have procured 118 tablets. `02-11` found support workers carry their own phones and shared-device sites have a custody problem, and `NFR-02` states the need in a way that lets ST-12 answer it.

### 2.2 Nine statements outside the boundary

Each was taken to `05-03` §4 and answered there rather than argued about.

| Statement | Answer |
|---|---|
| *"It should pick the best worker automatically"* | Out — `05-03` §4. The matching judgement is a capability to protect |
| *"It should do our payroll too"* | Out — separate statutory domain, existing system works |
| *"Clinical notes should be in there"* | Out — regulated separately, no gap identified |
| *"It should track leave"* | Out — HR. Credential *currency* is in scope; management is not |
| *(five similar)* | Out, each with a recorded reason |

### 2.3 Four rejected outright

| Statement | Source | Why rejected |
|---|---|---|
| *"A dashboard showing which workers are slowest at recording"* | A manager | **No business objective.** Would convert a support tool into a surveillance tool. `02-05` §5 recorded the focus group's fear of exactly this, and `03-03` IMP-P01 made psychological safety an explicit implementation concern |
| *"Automatic warning when a participant complains too often"* | A manager | No `BO` trace. Characterises a participant by complaint volume. Raised with ST-08, who agreed |
| *"Let coordinators edit a submitted claim"* | A coordinator | Conflicts with `RULE-10` and `AP-02`. The need behind it — correcting a mistake — is met by `FR-084` |
| *"Hide the unfilled-shift count from the dashboard"* | A manager | **The count is KPI-02.** Hiding an inconvenient measure is the behaviour `05-02` §5 identified as the real implementation risk |

> **The first and last are worth keeping on the record.** Both came from management, both were reasonable from where the person sat, and both would have damaged the project in ways no test would catch.
>
> A requirements phase that only documents what was accepted gives no evidence that anything was filtered. **The rejections are the proof that the filter ran.**

---

## 3. Rule validation — the 14 tacit rules

> This closes the `pending validation` status that `02-03` attached to every `TR` code.

### 3.1 What happened in the workshop

| Outcome | Count |
|---|---|
| **Confirmed as stated** | 7 |
| **Confirmed with a correction** | 3 |
| **Found to be two rules conflated into one** | **2 → 4** |
| **Could not be traced to funder guidance** — carried as `source_verified = false` | 3 *(overlapping the above)* |
| | **14 `TR` → 16 `RULE`** |

### 3.2 The conflation — a defect in my own earlier work

Two `TR` codes each turned out to contain two independent rules.

| `TR` as recorded at `02-03` | Actually two rules |
|---|---|
| **`TR-02`** *"Short same-day shifts are sometimes combined"* | **`RULE-15`** two shifts under 2 hours on the same day for the same participant and service type merge into one claim line · **`RULE-09`** a delivered duration outside tolerance of the scheduled duration routes to the coordinator |
| **`TR-07`** *"Two workers on one shift is handled differently"* | **`RULE-16`** two workers on one shift produce two claim lines · **`RULE-08`** a worker may not exceed the consecutive-shift maximum |

> **How this happened, honestly.** `02-03` was a think-aloud on the live claim process. ST-09 described both halves of each rule in one breath, because in his head they *are* one consideration — *"two short ones on the same day, unless the durations are off, then I check with the coordinator."* The analyst recorded the sentence, not the two decisions inside it.
>
> It was caught here because `05-05` had to cite a specific rule ID at a specific step, and the citation did not resolve cleanly. **Writing use case specifications forced a precision that the protocol analysis did not.** That is an argument for doing both, and it is the most useful methodological finding in this phase.

**Consequence:** the catalogue is **16 rules, not 14**. Every reference to *"the fourteen rules"* in Phases 2 to 5 describes the As-Is state accurately — ST-09 held fourteen statements. The To-Be executes sixteen.

### 3.3 The three corrections

| Rule | As remembered | As verified |
|---|---|---|
| **`RULE-05`** | *"Over two thousand needs Fiona's okay"* | AUD 2,000 **per participant per week**, not per claim. ST-09 had been applying it per claim — **more conservatively than required**, routing ~40 approvals a year that did not need one |
| **`RULE-06`** | *"About a day's notice"* | Funder guidance specifies **clear business days**, not 24 hours. A Friday-to-Monday change had been treated as compliant and is not |
| **`RULE-13`** | *"Around five hundred lines"* | Exactly **500**, and the funder **truncates silently** above it. Confirmed against the interface specification — **FND-51, now with a documented source** |

> **`RULE-06` is a live compliance finding.** A rule applied as *"about a day"* where the funder means *"clear business days"* means some weekend changes were out of compliance. Raised with ST-08 on 31 July; quantification of historical exposure is `ISS-04`.

### 3.4 The three unverified rules

| Rule | Statement | Status |
|---|---|---|
| **`RULE-04`** | Credential currency required for the service type | **Partly empirical.** The funder requires currency; the 30-day advance flag is RCS practice, not guidance |
| **`RULE-11`** | An open incident holds the affected claim line | **Empirical.** Derived from R08 rejections. No published guidance found |
| **`RULE-12`** | A progress note is mandatory on a completed service record | **Empirical.** RCS registration conditions imply it; no explicit funder claim rule |

All three carry `source_verified = false` *(`05-06` §4.1)* and are **still enforced** — ST-09's rules work, and six years of rejections is real evidence. They are flagged so ST-08 can close them one at a time instead of inheriting a guess as guidance.

| | |
|---|---|
| Owner | **ST-08** |
| Due | Before go-live |
| Tracked as | **`ISS-05`** |

---

## 4. Conflicts resolved

> `[Applied knowledge: Ch 19.3]`

| # | Conflict | Resolution | Authority |
|---|---|---|---|
| **1** | Coordinators want to reallocate quickly; compliance wants credential checks on every allocation | **No conflict once stated as time, not principle.** `FR-033` makes the check synchronous and sub-second. The check is not the delay; looking it up on a spreadsheet was | ST-08 |
| **2** | Workers want minimal typing; compliance wants a complete progress note | Note mandatory *(`RULE-12`)*, with structured prompts rather than a blank box. **Two taps plus a guided note, not two taps plus an essay** | ST-08, FG participants |
| **3** | Finance wants every rule enforced hard; coordinators want exceptions for real situations | **Exceptions allowed, recorded, and reported.** `FR-035` — an override needs ST-08 countersignature and appears at KPI-09. A rule with no exception path gets bypassed; one with a recorded path gets measured | ST-02 |
| **4** | Management wants the KPI dashboard on day one; everyone else wants capture working first | **Dashboard to Sprint 4.** A dashboard over incomplete data would report the migration, not the business | Project Board |
| **5** | ST-10 wants participants told everything; ST-08 cautious about disclosure | **Three notification types only** *(`05-00` card sort)*, each reviewed by ST-08 for content. Scope set by what participants ranked, not by what is technically possible | ST-08 with ST-10 |

> **Conflict 1 is the one worth studying.** It presented as a values clash — *speed versus compliance* — and dissolved once restated as a measurable: how long does the check take? Most requirement conflicts on this project were of that kind. **Two that were not — conflicts 3 and 5 — needed a decision, and both were taken by the accountable person rather than by the BA.**

---

## 5. Requirement counts

| Type | Count | Release 1 | Release 2 |
|---|---|---|---|
| **`BR`** Business requirements | **18** | 18 | — |
| **`FR`** Functional requirements | **118** | **110** | 8 |
| **`NFR`** Non-functional | **18** | 18 | — |
| **`RULE`** Business rules | **16** | 16 | — |
| **`EP`** Epics | **9** | 9 | — |
| **`US`** User stories | **96** | 91 | 5 |

> **136 requirements** — 118 `FR` + 18 `NFR` — is the set MoSCoW is applied to at `06-08`. `BR` and `RULE` are not prioritised: a business requirement is why the project exists, and a business rule is true whether anyone prioritises it.

---

## 6. New identifiers raised here

| ID | Item | Owner |
|---|---|---|
| **`ISS-04`** | `RULE-06` applied as "about a day" where funder guidance says clear business days. Historical compliance exposure unquantified | **ST-08** |
| **`ISS-05`** | Three rules carried as `source_verified = false` | **ST-08** |
| **`RULE-15`**, **`RULE-16`** | The two rules extracted from the `TR-02` / `TR-07` conflation | ST-08 |

---

## 7. One thing worth carrying forward

ST-09 had been applying `RULE-05` **more strictly than the funder requires** — per claim instead of per participant per week — routing roughly 40 unnecessary approvals a year to ST-03.

> Nobody was wrong. A rule learned from rejections drifts conservative, because the feedback is asymmetric: over-applying it costs an approval email, under-applying it costs a rejected claim. **Six years of that asymmetry produces a rule stricter than the source.**
>
> This is the strongest argument in the project for `RULE_VERSION.source_authority`. A rule with a citation can be checked against the citation. A rule in somebody's head can only be checked against their memory of the last time it went wrong.
