# 05-05 — USE CASE SPECIFICATIONS

`Project-CareLink_05-05_Use-Case-Specifications_v1.0`
**Date:** 16 July 2026 · **Reviewed:** ST-03, ST-04, ST-07, ST-08, ST-09

> `[Applied knowledge: Ch 14.4 Use case descriptions — the standard template · Ch 14.6 Alternate and exception flows · Ch 15.4 Writing testable acceptance criteria · Ch 13.5 Sequence diagrams]`

---

## 0. How this document is scoped

21 release-1 use cases. **Seven are specified in full** — the five that a Business Case benefit depends on directly, plus the two carrying the highest residual risk. The remaining fourteen are specified at summary level in §9, and are elaborated as user stories in Phase 6.

> Writing 21 full specifications would produce 60 pages, most of it describing create-read-update behaviour that a user story and acceptance criteria state more usefully. **The depth should follow the risk, not the inventory.** The seven below are where ambiguity is expensive.

Every flow step references its source — an As-Is finding, a tacit rule, or a design constraint. A step with no source is a step the analyst invented.

---

## 1. UC-01 — Register participant from referral

| | |
|---|---|
| **ID / Name** | UC-01 Register participant from referral |
| **Primary actor** | Coordinator (UR-03) |
| **Secondary actors** | Referrer (UR-09), Quality & Compliance (UR-06) |
| **Goal** | A referred person exists in CareLink once, completely, with every downstream view derived from that one record |
| **Trigger** | Referral received by any channel — email, telephone, funder portal, walk-in |
| **Process** | PRC-01 |
| **Gap** | GAP-01 · **Root cause RC-01 at the point of origin** |
| **Design constraint** | **1 — one record, created once** |
| **Frequency** | ~40/month |
| **Preconditions** | Coordinator authenticated; regional capacity data current |
| **Postconditions (success)** | One `PARTICIPANT` record; one `PLAN` with an identifier; coordinator, compliance and finance views derived; `UC-19` credential pool checked for the region |
| **Postconditions (failure)** | No partial record. **Either a complete participant exists or none does** |

### Main success scenario

| # | Actor | Step | Source |
|---|---|---|---|
| 1 | Coordinator | Opens intake capture and records the referral against a **standard form regardless of the channel it arrived by** | FND-53 — four inbound flows arrived by email to a person |
| 2 | System | Checks for an existing person on name, date of birth and funder reference; shows any near match | FND-61 — 45 duplicate participants, 51 rows |
| 3 | Coordinator | Confirms new, or selects the existing record | — |
| 4 | System | Validates mandatory intake fields against `RULE-01` eligibility criteria | `02-03` TR-01 |
| 5 | Coordinator | Records plan details — **plan start, plan end, funding reference, line item budgets** | FND-69 — `PLAN` had no identifier |
| 6 | System | **Assigns `plan_id`. Plan end date becomes the trigger for UC-12.3** | Constraint 1, CR-01 |
| 7 | System | Shows current allocated-versus-available capacity for the participant's region | FND-40 — capacity judged on quarter-old data |
| 8 | Coordinator | Confirms capacity and generates the service agreement | — |
| 9 | Referrer / Participant | Returns the signed agreement | — |
| 10 | Coordinator | Records consent and agreement execution | IMP-I04 |
| 11 | System | **Creates the single participant record.** Coordinator, compliance and finance views are derived, not copied | **Constraint 1 — FND-37** |
| 12 | System | Participant becomes allocatable; UC-03 can roster them | — |

### Alternate flows

| ID | At step | Alternate |
|---|---|---|
| **A1** | 2 | **Near match found.** Coordinator reviews and either merges into the existing record or confirms a genuinely different person. **A merge decision is recorded with its reason and author** — the precedence rule signed by ST-08 per `04-12` §7.3 |
| **A2** | 4 | **Information incomplete.** Referral held in *Awaiting information*; UC-01 pauses. System reminds the referrer at **5 working days** and escalates to ST-03 at **10** *(FND-38 — the As-Is loop had no timer)*. Resumes at step 4 |
| **A3** | 7 | **No capacity in region.** Coordinator records the capacity decline with a reason; participant placed on a waiting register, not discarded. Referrer notified |
| **A4** | 5 | **Plan document not yet issued.** Participant created with plan status *Pending*. **Not allocatable until a plan exists** — prevents the R01 pattern at source |

### Exception flows

| ID | Exception | Handling |
|---|---|---|
| **E1** | Ineligible referral | Decline recorded with reason and author; referrer notified; record retained per the retention class, not deleted |
| **E2** | System unavailable mid-capture | Capture state preserved. **No partial participant record is committed** — the failure mode that creates orphans |
| **E3** | Duplicate detected after creation | Merge handled under UC-20 by UR-08, with ST-08 approval. Not a coordinator action |

### Business rules invoked

`RULE-01` eligibility · `RULE-02` plan must exist and be current before allocation · `RULE-03` consent recorded before service · `RULE-14` participant identity precedence

### Acceptance criteria

1. Creating a participant produces **exactly one** record; no second store is written.
2. A participant with no current plan **cannot** be allocated to a shift.
3. A near match on name + date of birth is surfaced **before** the record is committed.
4. An incomplete referral triggers a reminder at 5 working days and an escalation at 10, without human action.
5. A merge is not possible without a recorded reason and author.
6. Interrupting capture at any step leaves **no** participant record.

---

## 2. UC-04 — Reallocate shift

> **The single most valuable use case in the project.** It carries BEN-01 (AUD 73,626/yr) in full, and it is where RC-02 is either closed or not.

| | |
|---|---|
| **Primary actor** | Coordinator (UR-03) |
| **Secondary actors** | Support Worker, Participant *(via UC-12)* |
| **Goal** | A shift that cannot run as planned is covered or marked unfilled, **and the record is correct because the change was made in the system** |
| **Trigger** | Worker unavailable, participant cancellation, or a coordinator-initiated change |
| **Includes** | **UC-19** credential currency · **UC-12** participant notification |
| **Extended by** | UC-10, when the worker or participant initiates |
| **Design constraint** | **2 — recording the change must *be* making the change** |
| **Frequency** | **~1,100/month** — 14.1% of shifts change after allocation |
| **Preconditions** | Shift exists and is allocated; shift has not yet been recorded as delivered |
| **Postconditions** | `SHIFT_ALLOCATION` reflects reality; both workers and the participant notified; no second system holds a different answer |

### Main success scenario

| # | Actor | Step | Source |
|---|---|---|---|
| 1 | Coordinator | Opens the shift from the live roster | FND-44 — the As-Is field view was a Wednesday printout |
| 2 | Coordinator | Marks the current allocation as falling through, with a reason from a fixed list | `02-02` — reasons were previously unrecorded |
| 3 | System | **Immediately releases the allocation.** The shift is now unfilled and visible as such | **Constraint 2** |
| 4 | System | Offers workers who are **available and credential-current for this service type** | FND-43 + UC-19 |
| 5 | Coordinator | Selects a replacement, applying continuity judgement the system does not attempt to automate | `05-03` §4 |
| 6 | System | Creates the new `SHIFT_ALLOCATION` row. **The old row is retained, not overwritten** | Constraint 4 — FND-60 |
| 7 | System | Notifies the outgoing worker, the incoming worker, and the participant | CR-01, FND-54 |
| 8 | System | New allocation appears in the incoming worker's UC-05 view immediately | FND-31 |

### Alternate flows

| ID | At step | Alternate |
|---|---|---|
| **A1** | 4 | **No credential-current worker available.** System states *why* each unavailable worker is unavailable. Coordinator may escalate to ST-03 for a documented exception — **the exception is recorded, not negotiated by telephone** |
| **A2** | 4 | **Pool exhausted.** Shift marked **Unfilled** with a reason, counted at KPI-02, and escalated to ST-03. *(The As-Is had no state for this — an unfilled shift simply did not appear)* |
| **A3** | 2 | **Participant cancels.** Recorded as a participant cancellation, which `RULE-07` treats differently for billing. The worker is still notified |
| **A4** | 5 | **Coordinator overrides a credential warning.** Allowed only with ST-08 countersignature, recorded against the shift and reported at KPI-09 |

### Exception flows

| ID | Exception | Handling |
|---|---|---|
| **E1** | Change arrives with under 2 hours' notice | Same flow. Notification switches to SMS. **The process is not different because it is urgent** — RC-02 lived in exactly that exception |
| **E2** | Shift already recorded as delivered | Reallocation refused. Correction goes through UC-07's amendment flow, which keeps the original record |
| **E3** | System unavailable to the coordinator | Degraded path: telephone, then record on restoration, **flagged as a retrospective entry** and counted at KPI-04. The degraded path exists and is measured rather than pretended away |

### Business rules invoked

`RULE-04` credential currency · `RULE-06` minimum notice · `RULE-07` cancellation billing · `RULE-08` maximum consecutive shifts

### Acceptance criteria

1. Releasing an allocation makes the shift unfilled **in the same action** — there is no second step and no way to skip it.
2. A worker whose credential expires before the shift date **cannot** be selected without a recorded ST-08 override.
3. Reallocation always notifies the outgoing worker, the incoming worker and the participant.
4. The previous allocation remains queryable after reallocation.
5. **No path exists through this use case that changes a shift without recording it.** *(This is the one criterion the whole benefit case rests on.)*
6. The retrospective entry path is available, distinguishable in reporting, and counted.

### Sequence

```mermaid
sequenceDiagram
    autonumber
    actor CO as Coordinator
    participant SYS as CareLink
    participant CRED as Credential<br/>check · UC-19
    participant NG as Notification<br/>gateway
    actor W1 as Outgoing worker
    actor W2 as Incoming worker
    actor PA as Participant

    CO->>SYS: Open shift SH-xxxxx
    CO->>SYS: Mark allocation fallen through (+ reason)
    SYS->>SYS: Release allocation — shift now Unfilled
    SYS->>CRED: Available and credential-current for service type?
    CRED-->>SYS: Eligible worker list (+ reason for each exclusion)
    SYS-->>CO: Eligible workers
    CO->>SYS: Select replacement
    SYS->>SYS: New SHIFT_ALLOCATION row (previous retained)
    par Notify all three
        SYS->>NG: Outgoing worker — shift removed
        NG->>W1: SMS
        SYS->>NG: Incoming worker — shift added
        NG->>W2: SMS
        SYS->>NG: Participant — who is coming instead
        NG->>PA: SMS
    end
    SYS-->>CO: Confirmed; roster updated
```

---

## 3. UC-07 — Record service delivery

> Carries BEN-03 (AUD 38,502/yr) and the whole of the registration exposure — 11,007 services a year with no evidence.

| | |
|---|---|
| **Primary actor** | Support Worker — Metro (UR-01) or **Regional (UR-02)** |
| **Goal** | A service that has been delivered has a complete record **before the worker leaves** |
| **Trigger** | Worker arrives at a rostered shift |
| **Includes** | **UC-08** progress note · **UC-12.1** service confirmation |
| **Extended by** | **UC-09** record incident |
| **Design constraint** | **3 — inside the shift, faster than a pen, offline with automatic sync** |
| **Frequency** | **~6,100/month** |
| **Preconditions** | Shift allocated to this worker; shift date is today or in the defined correction window |
| **Postconditions** | `SERVICE_RECORD` complete and billable; visible to the coordinator; available to UC-13; counted against the plan budget; **audit evidence exists as a by-product** |

### Main success scenario

| # | Actor | Step | Source |
|---|---|---|---|
| 1 | Worker | Opens today's shift from UC-05 | FND-44 |
| 2 | System | Shows **current** participant support information — not a Wednesday printout | FND-39 |
| 3 | Worker | **Confirms arrival — one tap** | FND-22 — paper is faster; the answer is fewer actions, not a better form |
| 4 | Worker | Delivers the service | — |
| 5 | Worker | **Confirms completion — one tap** | FND-22 |
| 6 | Worker | Records the progress note **while still present** *(UC-08)* | FND-47 — notes were written later from degraded memory |
| 7 | Worker | Participant or representative confirms the service | FND-57 |
| 8 | System | **Shows the record as complete and sent.** The worker sees confirmation | FND-31 — 34.6% had no confidence a report registered |
| 9 | System | Notifies the participant that the service occurred *(UC-12.1)* | CR-01 — 9 of 9 essential |

### Alternate flows

| ID | At step | Alternate |
|---|---|---|
| **A1** | 3–8 | **No connectivity.** Capture continues unchanged. Record stored locally with a visible *not yet sent* state; sync is automatic on reconnection with **no user action**; the worker sees the state change to *sent*. **UR-02 loses signal on 54.2% of shifts — this is the main flow for Regional, not an edge case** |
| **A2** | 4 | **Service delivered differently** — shorter, longer, different type. Worker records actuals; variance over `RULE-09` tolerance routes to the coordinator |
| **A3** | 3 | **Participant not home.** Recorded as a non-delivery with a reason; `RULE-07` governs billability. The visit is still recorded — the As-Is recorded nothing, which is part of the 11,007 |
| **A4** | 6 | **Two workers on one shift.** Each records their own portion against their own `SHIFT_ALLOCATION` row. **Constraint 4 — TR-07**, the rule behind 713 R03 rejections |
| **A5** | after 8 | **Correction within the window.** Amendment recorded with reason and author; **the original is retained** |

### Exception flows

| ID | Exception | Handling |
|---|---|---|
| **E1** | Device lost or failed mid-shift | **Controlled paper exception path.** Recorded on a numbered form, entered within 24 hours, flagged as an exception entry and counted at KPI-04. `05-01` §7 flags this for Phase 6 specification. *A To-Be with no exception path gets an uncontrolled one invented in the field* |
| **E2** | Sync fails repeatedly for over 48 hours | Escalated to the coordinator **and** to ST-12. The worker is not responsible for chasing a sync failure |
| **E3** | Incident occurring during the shift | **UC-09 extension at the point after delivery.** Recorded in the shift, by the person present — FND-71 |
| **E4** | Shift recorded after the correction window | Blocked for the worker; requires ST-03 authorisation and is reported. Prevents the As-Is practice of Sunday-evening bulk entry |

### Business rules invoked

`RULE-07` non-delivery billability · `RULE-09` duration variance tolerance · `RULE-10` correction window · `RULE-11` incident holds the claim line · `RULE-12` progress note mandatory

### Acceptance criteria

1. **The common case — arrive, deliver, complete — requires no more than two taps plus the progress note.** Measured against a stopwatch at KPI-14. *(If this fails, the model fails and BEN-03 fails with it — RSK-19.)*
2. Capture works with no connectivity for a full shift and syncs with no user action.
3. The worker can see whether a record has reached the system.
4. A completed service record **cannot** be saved without a progress note.
5. Two workers on one shift produce two allocation records and the correct claim treatment.
6. An amendment never destroys the original.
7. Field-tested in the Regional area before Sprint 2 closes — **gate G2 condition 4**.

---

## 4. UC-12 — Notify participant

| | |
|---|---|
| **Primary actor** | *(system-initiated)* |
| **Receiving actor** | **Participant / Family (UR-07) — receives only. No account, no login** |
| **Secondary actor** | ⚙ Notification Gateway (INT-07) |
| **Goal** | A participant knows what has happened and what is about to, without having to telephone |
| **Gap** | GAP-11 · **CR-01** |
| **Specialisations** | **UC-12.1** service confirmation · **UC-12.2** plan balance · **UC-12.3** plan expiry warning |
| **Frequency** | ~6,100 + 400 + ~35 per month |
| **Preconditions** | Consent recorded; a valid channel on the participant record; channel preference honoured |
| **Postconditions** | Notification sent and its delivery outcome recorded; **a failure is visible to a human** |

### UC-12.1 Service confirmation — *card sort rank 1, 9 of 9 essential*

| # | Step |
|---|---|
| 1 | Triggered by UC-07 step 9 — completion of a `SERVICE_RECORD` |
| 2 | System composes: date, service type, worker first name, duration |
| 3 | Sent via the participant's preferred channel |
| 4 | Delivery outcome recorded against the notification |

### UC-12.2 Plan balance — *rank 2, 8 of 9 essential*

| # | Step |
|---|---|
| 1 | Triggered monthly, and on crossing 75% / 90% of plan value |
| 2 | System composes remaining budget by line item and the period remaining |
| 3 | Sent to the participant **and** surfaced to the coordinator — UC-11 |

### UC-12.3 Plan expiry warning — *rank 5, 6 of 9 essential · closes GAP C*

| # | Step | Source |
|---|---|---|
| 1 | Triggered at **plan end minus 6 weeks**, repeated at minus 3 and minus 1 | `05-00` §3.3 |
| 2 | Sent to the participant **and** to the coordinator **in the same action** | **FND-76** — the person with the most reason to act was the only one not told |
| 3 | If the plan passes its end date with no renewal, shifts become non-allocatable under `RULE-02` and the coordinator is alerted | **Closes R01 at source — 1,037 rejections, AUD 486,023/yr** |

### Exception flows

| ID | Exception | Handling |
|---|---|---|
| **E1** | No valid channel on the record | Flagged to the coordinator as an action. **Not silently skipped** |
| **E2** | Gateway unavailable | Queued and retried; a notification unsent after 24 hours is escalated. **A notification nobody knows failed is worse than none** |
| **E3** | Participant opts out | Honoured per channel and per type. **UC-12.3 continues to reach the coordinator** — the internal half of the control does not depend on participant consent |
| **E4** | Participant replies to an SMS | Routed to the coordinator queue. **FND-16's condition: a human must be reachable at every point.** A no-reply number would breach it |

### Acceptance criteria

1. A completed service generates a confirmation within 15 minutes.
2. Plan expiry triggers at 6, 3 and 1 weeks, to the participant **and** the coordinator.
3. A notification that cannot be delivered produces a human-visible action within 24 hours.
4. Opt-out is honoured per channel and per type; the coordinator-facing expiry alert is unaffected.
5. **A reply reaches a person.** Verified by test, not by configuration review.

---

## 5. UC-14 — Validate claim batch

> Carries BEN-02 (AUD 142,308/yr). The largest single benefit in the Business Case.

| | |
|---|---|
| **Primary actor** | *(system-initiated, included by UC-13)* |
| **Secondary actor** | Finance Officer (UR-05) for exceptions |
| **Goal** | **No claim line is submitted that a known rule would reject** |
| **Includes** | UC-15 submit and reconcile |
| **Design constraint** | **5 — `BUSINESS_RULE` first-class, versioned, owned** |
| **Frequency** | Weekly, ~920 lines per batch, 48,000/year |
| **Preconditions** | Service records complete; **the rule set is a published version** |
| **Postconditions** | Every line either passes or is on the exception list with a named rule and a reason. **No line is in an unknown state** |

### Main success scenario

| # | Actor | Step | Source |
|---|---|---|---|
| 1 | System | Assembles candidate lines from completed `SERVICE_RECORD`s | — |
| 2 | System | Applies the **current published version** of `RULE-01` to `RULE-14` | FND-62, FND-66 |
| 3 | System | For each line: pass, or fail with the rule ID and reason | **Replaces 45% of elapsed time spent applying rules from memory — FND-49** |
| 4 | System | Applies `RULE-15` *(two short same-day shifts merge into one line)* and `RULE-16` *(two workers on one shift produce two lines)* | **Constraint 4 — the many-to-many behind 713 R03 rejections, AUD 331,412/yr** |
| 5 | System | Presents the exception list grouped by rule, highest value first | FND-73 — value-Pareto ≠ count-Pareto |
| 6 | Finance Officer | Resolves each exception; **the resolution and its reason are recorded** | — |
| 7 | System | Re-validates. Only a fully passing batch proceeds to UC-15 | — |

### Alternate flows

| ID | At step | Alternate |
|---|---|---|
| **A1** | 5 | **Over AUD 2,000 for one participant in one week** → routed to ST-03 for approval before submission. `RULE-05` |
| **A2** | 5 | **An open incident exists on a shift** → affected lines held, not failed. `RULE-11` |
| **A3** | 6 | A resolution requires a rule change rather than a line fix → raised to UC-17. **The rule is amended once; the batch is not patched repeatedly** |
| **A4** | 2 | A line fails a rule flagged *source unverified* → **held and reported separately.** Three of fourteen rules cannot be traced to published funder guidance *(FND-70)*; applying them silently would make a six-year-old guess permanent |

### Exception flows

| ID | Exception | Handling |
|---|---|---|
| **E1** | A rule cannot be evaluated — missing data | Line fails with *cannot evaluate*, never passes by default. **Fail closed** |
| **E2** | Rule set version changed mid-cycle | Batch is bound to the version in force at assembly. A version change mid-cycle requires reassembly, recorded |
| **E3** | Validation would reject over 10% of a batch | **Halted and escalated to ST-02.** A sudden rejection spike means the rules or the data changed, not that 10% of the work was wrong — the RSK-17 early warning |

### Business rules invoked

All sixteen rules, `RULE-01` to `RULE-16`. **This use case is the only place they are executed.**

### Acceptance criteria

1. Every line is pass, fail-with-reason, or held. **No line is in an unknown state.**
2. The rejection rate on submitted batches falls to **≤ 2.0%** — KPI-05, from a 9.00% baseline.
3. Rules R01–R05, which are 85.1% of rejections, are enforced **before** submission.
4. Two workers on one shift produce two lines; two short same-day shifts produce one. Both verified against the `04-11` dataset.
5. A missing-data line fails; it does not pass.
6. A batch is bound to one rule-set version, and the version is recorded on the batch.
7. The three unverified rules are reported separately until ST-08 closes them.

---

## 6. UC-15 — Submit and reconcile batch

> The use case that exists because of FND-51. Small, and non-negotiable.

| | |
|---|---|
| **Primary actor** | Finance Officer (UR-05) |
| **Secondary actor** | ⚙ Funder System (INT-01, INT-02) |
| **Goal** | Every line that was prepared is **known** to have reached the funder |
| **Design constraint** | **6 — `CLAIM_BATCH.lines_acknowledged`** |
| **Preconditions** | Batch fully validated by UC-14 |
| **Postconditions** | Lines sent and lines acknowledged are **compared**, and any difference raises an alert |

### Main success scenario

| # | Step | Source |
|---|---|---|
| 1 | Finance Officer authorises submission | — |
| 2 | System splits the batch at the funder's 500-line limit, automatically. `RULE-13` | FND-51 — the As-Is truncated silently |
| 3 | System records `lines_sent` per sub-batch | Constraint 6 |
| 4 | System transmits via INT-01 | — |
| 5 | Funder returns an acknowledgement; system records `lines_acknowledged` | — |
| 6 | **System compares sent against acknowledged** | **Constraint 6** |
| 7 | Equal → batch closed as submitted | — |
| 8 | Rejections arrive via INT-02 and route to UC-16 | — |

### Exception flows

| ID | Exception | Handling |
|---|---|---|
| **E1** | **`lines_acknowledged` < `lines_sent`** | **ALERT to ST-02, batch not closed.** The missing lines are identified individually and resubmitted. *This is the control. In the As-Is nobody knew how often it happened, and the history is unrecoverable* |
| **E2** | No acknowledgement within 48 hours | Escalated to ST-02 and the funder. Batch stays open — **an unacknowledged batch is not a submitted batch** |
| **E3** | Acknowledgement malformed or unparseable | Batch held, ST-12 alerted. **Never interpreted optimistically** |
| **E4** | Funder changes the acknowledgement format | **RSK-17.** Format handled as configuration, owned by ST-08 under UC-17 |

### Acceptance criteria

1. **No batch closes without `lines_sent = lines_acknowledged`.** Not configurable, not overridable.
2. A batch over 500 lines splits automatically; the split is recorded.
3. A mismatch names the specific missing lines, not just a count.
4. A silent partial submission is **impossible** — verified by negative test, with a deliberately truncated acknowledgement.
5. An unacknowledged batch is visibly open until resolved.

---

## 7. UC-17 — Maintain business rule

| | |
|---|---|
| **Primary actor** | Quality & Compliance Officer (UR-06 / ST-08) |
| **Secondary actor** | Finance Officer (UR-05 / ST-09) — proposes |
| **Goal** | A funder rule change takes effect **through configuration, not code** |
| **Gap** | GAP-12 · **Closes RSK-16 key-person dependency and mitigates RSK-03/RSK-17** |
| **Design constraint** | **5** |
| **Frequency** | Low — ~6/year. **Highest consequence per occurrence in the system** |
| **Preconditions** | ST-08 authenticated; a published rule set exists |
| **Postconditions** | New version published with an effective date, an author, a source citation and the previous version intact |

### Main success scenario

| # | Actor | Step | Source |
|---|---|---|---|
| 1 | Finance Officer | Proposes a change, citing the funder guidance or the rejection pattern | FND-70 |
| 2 | Quality Officer | Reviews against the published funder guidance | GAP-12 |
| 3 | Quality Officer | Records: rule text, **`source_authority`**, effective date, rationale | FND-70 — 3 of 14 rules untraceable |
| 4 | System | Creates a **new version.** The previous version is retained and remains queryable | Constraint 5 |
| 5 | System | **Simulates the new rule against the last 8 weeks of claim lines and reports what would change** | `02-03` — the As-Is learned rules from rejections, after the money was lost |
| 6 | Quality Officer | Reviews the simulation and publishes, or abandons | — |
| 7 | System | Rule takes effect at its effective date; batches in flight keep their bound version | UC-14 E2 |

### Exception flows

| ID | Exception | Handling |
|---|---|---|
| **E1** | Simulation shows a change affecting over 5% of lines | Requires ST-02 countersignature. A 5% swing is a financial event |
| **E2** | Rule has no traceable source | **Published with `source_authority = 'empirically derived'` and reported until verified.** It is still enforced — ST-09's rules work — but the project refuses to record a guess as guidance |
| **E3** | Conflict with an existing rule | Blocked. Conflicts are resolved before publication, not discovered at validation |

### Acceptance criteria

1. A rule change requires no code deployment and no developer.
2. Every version records author, effective date, rationale and source authority.
3. Simulation against historical lines runs before publication.
4. The previous version stays queryable, so a past batch can be explained by the rule in force at the time.
5. A rule with no traceable source is flagged, not hidden.
6. **ST-09 can go on leave without stopping 100% of revenue.** *(RSK-16 stated as a test.)*

---

## 8. Sequence diagram — the claim cycle

```mermaid
sequenceDiagram
    autonumber
    actor FO as Finance Officer
    participant SYS as CareLink
    participant RE as Rules engine<br/>UC-14
    participant FS as ⚙ Funder
    actor ST02 as CFO · ST-02

    FO->>SYS: Initiate weekly batch · UC-13
    SYS->>RE: Validate against published rule set
    RE->>RE: RULE-01..14 · merge and split per constraint 4
    RE-->>SYS: 894 pass · 26 exceptions
    SYS-->>FO: Exception list, highest value first
    FO->>SYS: Resolve 26 (reason recorded)
    SYS->>RE: Re-validate
    RE-->>SYS: 920 pass
    FO->>SYS: Authorise submission · UC-15
    SYS->>SYS: Split at 500 · RULE-13 · lines_sent = 500 + 420
    SYS->>FS: Sub-batch 1 (500)
    FS-->>SYS: Acknowledged 500
    SYS->>FS: Sub-batch 2 (420)
    FS-->>SYS: Acknowledged 406
    SYS->>SYS: RECONCILE — 420 sent vs 406 acknowledged
    SYS->>ST02: ⚠ ALERT · 14 lines unacknowledged, identified
    Note over SYS,ST02: In the As-Is this was invisible.<br/>FND-51 — and its history is unrecoverable.
    SYS->>FS: Resubmit the 14 named lines
    FS-->>SYS: Acknowledged 14
    SYS->>SYS: Batch closed · 920 = 920
    FS-->>SYS: Rejections (target ≤ 2.0%)
    SYS->>SYS: Map to code · UC-16.1 mechanical / UC-16.2 discretionary
```

---

## 9. Remaining release-1 use cases — summary specifications

Elaborated as user stories with acceptance criteria in Phase 6 (`06-05`).

| ID | Actor | Goal | Key constraint or rule | Critical acceptance criterion |
|---|---|---|---|---|
| **UC-02** | Coordinator | Maintain plan and funding record | Includes UC-11; `plan_id` mandatory | A plan amendment recomputes the budget position and re-arms UC-12.3 |
| **UC-03** | Coordinator | Build the weekly roster | Includes UC-19 | No shift can be allocated to an expired credential |
| **UC-05** | Support Worker | View my shifts | Offline-readable | Current roster is readable with no connectivity |
| **UC-06** | Support Worker | View participant support information | Live, not printed | Shows information as at open, never as at last Wednesday |
| **UC-08** | Support Worker | Record progress note | Included by UC-07; `RULE-12` | A service record cannot complete without a note |
| **UC-09** | Support Worker | Record incident | Extends UC-07; `RULE-11` | Recorded in the shift; holds the claim line |
| **UC-10** | Support Worker | Report a shift change | Extends UC-04 | A worker-initiated change reaches the coordinator without a telephone call |
| **UC-11** | Coordinator, Finance | Monitor plan budget | Includes UC-12.2 | 75% and 90% thresholds alert before R07 occurs |
| **UC-13** | Finance Officer | Prepare claim batch | Includes UC-14 | Zero manual re-keying between service record and claim line |
| **UC-16** | Finance Officer | Process rejection | UC-16.1 / UC-16.2 | Mechanical rejections auto-map to a code; discretionary route to a human |
| **UC-18** | Quality & Compliance | Retrieve audit evidence | Reads UC-07 output | A named participant's 12-month evidence is retrievable in **under 4 hours** — from 68 (KPI-07) |
| **UC-19** | Quality & Compliance | Check credential currency | Included by UC-03, UC-04 | An expiring credential is flagged 30 days ahead |
| **UC-20** | System Administrator | Administer users and access | GAP-14; retention classes | Access follows role; deletion follows the signed retention class |
| **UC-21** | SDM, Management | View KPI dashboard | All 14 KPIs on one record | Every KPI computes from CareLink alone — no spreadsheet assembly |

---

## 10. Traceability summary

| | |
|---|---|
| Use cases, release 1 | **21** |
| Specified in full here | **7** |
| Summary-specified | **14** |
| Capability gaps covered | **12 of 14** — GAP-13 release 2, GAP-10 partial |
| Benefit lines with a use case behind them | **6 of 6** |
| KPIs with a use case behind them | **14 of 14** |
| Design constraints carried | **8 of 8** |
| User roles represented as actors | **9 of 9** |

> **Two checks matter more than the counts.** Every benefit in an approved Business Case has a use case that produces it; and every one of the eight design constraints appears as an acceptance criterion somewhere above, not as an aspiration in a design document.
>
> A constraint that is not a testable criterion is a constraint the build will quietly drop.
