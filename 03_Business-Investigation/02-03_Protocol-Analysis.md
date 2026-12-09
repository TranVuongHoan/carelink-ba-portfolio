# 02-03 — PROTOCOL ANALYSIS: CLAIM PREPARATION

`Project-CareLink_02-03_Protocol-Analysis_v1.0`
**Sessions:** 17, 18 and 19 March 2026, 90 minutes each · **Subject:** ST-09 Colin Baptiste, Finance Officer (Billing)
**Resolves:** IQ-03, IQ-04 · **Closes:** ISS-01

> `[Applied knowledge: Ch 5.6 Protocol analysis · Ch 5.2 One-to-one interviews · Ch 11.4 The five components of a process · Ch 12.3 Flow charts and their limits · Ch 4.1 Data analysis]`

---

## 1. Why protocol analysis for this question

ISS-01 recorded a problem rather than a risk: **no written documentation of the claim process exists.** It lives in one person's head, and that person has run it for six years.

A process walkthrough in a meeting room would have produced the version ST-09 *believes* he follows — which is the nine-step process ST-03 described at Phase 1. Six years of practice compresses decisions into reflex. The steps that cause errors are precisely the ones that have become invisible to the person performing them.

**Protocol analysis — concurrent think-aloud while performing the real task on real data — is the only technique that recovers them.**

### Session design

| Parameter | Value |
|---|---|
| Method | Concurrent verbalisation; subject performs the live task and narrates continuously |
| Sessions | 3 × 90 minutes on consecutive days, using a different claim batch each time |
| Batches processed | Week 10 (routine), Week 11 (contains a subcontractor claim), Week 12 (contains two resubmissions) |
| Facilitator role | **Silent except for neutral prompts** — "what are you looking at now", "keep talking". No questions about *why* during the task; those are deferred to a 15-minute debrief after each session |
| Recording | Screen recording plus audio, with written consent. Destroyed 18 April 2026 |
| Output | Step inventory, decision-rule extraction, error-injection mapping |

> **A note on method.** Asking "why did you do that?" during a think-aloud destroys the protocol — the subject stops performing and starts explaining, and explanations are reconstructions. All *why* questions were held to the debrief. This single discipline is what separates protocol analysis from an over-the-shoulder interview.

---

## 2. Headline result

| Measure | Value |
|---|---|
| Steps in the process as described at Phase 1 | **9** |
| Steps actually performed and observed | **23** |
| Steps performed but not previously documented anywhere | **14** |
| Undocumented decision rules extracted | **14** *(`TR-01` to `TR-14`)* |
| Separate systems or artefacts touched in one batch | **7** |
| Manual re-keying events per batch | **4** |
| Elapsed time per weekly batch | **4h 50m** *(mean of three sessions)* |

> **FND-06.** The claim preparation process contains **23 steps, not 9.** Fourteen steps — 61% of the process — existed in no document, no procedure and no training material. They were performed from memory by one person. **ISS-01 is now closed: the process is documented in §3 and §4 of this deliverable.**
>
> The organisational exposure this represents is larger than the AUD 180,000 of rework. If ST-09 left RCS, **a process generating 100% of the organisation's revenue would have to be rediscovered.** This is recorded as a new risk, RSK-16.

---

## 3. Observed process

Steps marked 🔶 were undocumented before this analysis.

| # | Step | Artefact / system | Time | Documented before? |
|---|---|---|---|---|
| 1 | Export the week's shifts from the rostering spreadsheet | Rostering workbook | 5 m | ✅ |
| 2 | 🔶 Manually filter out shifts with status "pending confirmation" | Rostering workbook | 8 m | 🔶 |
| 3 | 🔶 Cross-check paper timesheets received against the exported list; list missing ones | Paper tray | 22 m | 🔶 |
| 4 | 🔶 Telephone or message coordinators chasing missing timesheets | Phone, Teams | 18 m | 🔶 |
| 5 | Re-key paper timesheet data for shifts not in the spreadsheet | Claim workbook | 25 m | ✅ |
| 6 | 🔶 Apply the name-translation list to align RCS spelling with funding body spelling | Private workbook, hand-maintained | 12 m | 🔶 *(`TR-08`)* |
| 7 | Check each participant's plan is active at the service date | Outlook folder, participant list | 20 m | ✅ |
| 8 | 🔶 Flag participants whose plan expires within 14 days and check for a renewal | Outlook, email search | 14 m | 🔶 *(`TR-04`)* |
| 9 | 🔶 Merge same-day shifts under two hours into a single claim line | Claim workbook | 11 m | 🔶 *(`TR-02`)* |
| 10 | Apply the service rate code | Claim workbook, rate card PDF | 18 m | ✅ |
| 11 | 🔶 Override the rate code to the holiday rate where the service date is a public holiday | Claim workbook | 6 m | 🔶 *(`TR-01`)* |
| 12 | 🔶 Reassign overnight shifts crossing midnight to the start date | Claim workbook | 7 m | 🔶 *(`TR-09`)* |
| 13 | 🔶 Recalculate group activity rates by participant ratio | Calculator, claim workbook | 9 m | 🔶 *(`TR-12`)* |
| 14 | 🔶 Check travel-time entries against the 15-minute and same-day rule | Claim workbook | 13 m | 🔶 *(`TR-03`)* |
| 15 | 🔶 Check cancellation claims against the 10-per-participant annual cap | Private tally workbook | 16 m | 🔶 *(`TR-06`)* |
| 16 | 🔶 Split two-worker shifts into separate lines with a shared reference | Claim workbook | 8 m | 🔶 *(`TR-07`)* |
| 17 | 🔶 Attach subcontractor invoice references to subcontracted services | Email, MYOB | 14 m | 🔶 *(`TR-10`)* |
| 18 | 🔶 Cross-check the incident register and hold claims for open incidents | Incident register | 11 m | 🔶 *(`TR-11`)* |
| 19 | Total the batch and review for obvious anomalies | Claim workbook | 12 m | ✅ |
| 20 | 🔶 Check the batch does not exceed 500 lines; split if it does | Claim workbook | 3 m | 🔶 *(`TR-13`)* |
| 21 | Obtain manager co-signature for participants over the weekly threshold | Email to ST-03 | 15 m | ✅ *(`TR-05`)* |
| 22 | Export the file in the funding body format | Claim workbook → CSV | 6 m | ✅ |
| 23 | Upload and record the submission reference | Funding body portal | 17 m | ✅ |
| | **Total** | **7 systems / artefacts** | **4h 50m** | **9 of 23 documented** |

---

## 4. Tacit decision rules extracted

These are the rules that governed the process while existing nowhere outside ST-09's memory. Each becomes a candidate `RULE-xx` at Phase 6, after validation with ST-08 and the funding body guidance.

| ID | Rule as stated by ST-09 | Trigger | Consequence if missed |
|---|---|---|---|
| **TR-01** | *"If it's a public holiday the rate code changes, even though the roster never says so."* | Service date is a declared SA public holiday | Underclaim, or rejection for invalid rate |
| **TR-02** | *"Anything under two hours on the same day, you have to join up — they won't take them separately."* | Two or more shifts, same participant, same day, each under 2h | Rejection R04 |
| **TR-03** | *"Travel only counts if it's more than fifteen minutes and it's the same day, between two participants."* | Travel line present | Rejection R04 |
| **TR-04** | *"If their plan runs out within a fortnight I go looking in my email for the renewal, because otherwise it bounces."* | Plan end date within 14 days of service date | Rejection R01 or R05 |
| **TR-05** | *"Over two thousand in a week for one person, Fiona has to sign it."* | Weekly participant total > AUD 2,000 | Internal control breach |
| **TR-06** | *"Short-notice cancellations pay ninety per cent, but only ten a year each — I keep the count in my own sheet."* | Cancellation with under 7 days notice | Overclaim, then clawback |
| **TR-07** | *"Two workers on one shift has to go in as two lines with the same shift reference, or it reads as a duplicate."* | Two support workers allocated to one shift | Rejection R03 |
| **TR-08** | *"Twenty-three of them are spelled differently on their system than ours. I've got the list."* | Participant appears on the name-translation list | Rejection R02 |
| **TR-09** | *"An overnight goes against the night it started, not the morning it finished."* | Shift crosses midnight | Rejection R05 |
| **TR-10** | *"Subcontracted work is a different code and needs their invoice number on it."* | Service delivered by ST-14 subcontractor | Rejection R06 |
| **TR-11** | *"If there's an open incident on that shift I hold the claim until it's closed."* | Shift linked to an open incident | Compliance exposure |
| **TR-12** | *"A group of three or more goes on the ratio rate — you divide it."* | Group activity, 3+ participants | Overclaim |
| **TR-13** | *"Over five hundred lines and the upload just cuts off. It doesn't tell you."* | Batch exceeds 500 lines | **Silent data loss** |
| **TR-14** | *"A resubmission has to carry the original reference in the right field or they treat it as a duplicate."* | Claim being resubmitted after rejection | Rejection R03 |

> **FND-07.** Fourteen business rules governing 100% of RCS revenue existed only as the undocumented practice of a single employee. Five of them (`TR-06`, `TR-08`, `TR-13`, and the counts behind `TR-02` and `TR-12`) were maintained in **private workbooks on one laptop**, outside any backup, audit trail or access control.
>
> This has a compliance dimension beyond the financial one. ST-08 confirmed on 20 March that `TR-11` — holding claims where an incident is open — is a **control the auditor would expect to see evidenced**. It is currently evidenced by nothing.

---

## 5. Where the 9% rejection rate originates

### 5.1 Rejection reason analysis

Full population: **4,320 rejected claims, FY2026.**

| Code | Rejection reason | Count | Share | Governing tacit rule | Mechanism |
|---|---|---|---|---|---|
| **R01** | Participant or plan not active at service date | 1,037 | **24.0%** | TR-04 | Plan status held in Outlook, not in a system; renewal arrives by email and may be missed |
| **R02** | Participant name or identifier mismatch | 892 | **20.6%** | TR-08 | Hand-maintained translation list of 23 names; new participants are added only after the first rejection |
| **R03** | Duplicate claim line | 713 | **16.5%** | TR-07, TR-14 | Two-worker shifts and resubmissions both read as duplicates when the shared reference is omitted |
| **R04** | Invalid rate code for the service type | 648 | **15.0%** | TR-01, TR-02, TR-03, TR-12 | Four separate rate rules applied manually from a PDF rate card |
| **R05** | Service date outside the plan period | 389 | **9.0%** | TR-09, TR-04 | Overnight date attribution plus plan-period boundary cases |
| **R06** | Missing or invalid supporting reference | 324 | **7.5%** | TR-10 | Subcontractor invoice reference obtained by email, sometimes after submission |
| **R07** | Exceeds remaining plan budget | 212 | **4.9%** | — | No real-time budget visibility *(PP-05)* |
| **R08** | Other or file format | 105 | **2.4%** | TR-13 | Includes silent truncation at 500 lines |
| | **Total** | **4,320** | **100%** | | |

### 5.2 The structural finding

> **FND-08.** **76.1% of all claim rejections (R01–R04, 3,290 claims) are caused by a human applying a rule from memory that a system could apply deterministically.** They are not judgement failures. They are the predictable failure rate of manual rule application at a volume of 48,000 claims a year.
>
> A further **9.0% (R05)** derives from date-attribution rules that are equally mechanical. **85.1% of rejections are therefore addressable by codifying the fourteen rules in §4** — before any other change is made.
>
> **4.9% (R07) is not addressable by rule codification.** It requires real-time plan budget visibility, which is a different capability (CAP-13) and a different pain point (PP-05).

### 5.3 The silent failure

`TR-13` deserves separate treatment. A batch exceeding 500 lines **truncates without an error message**. ST-09 described it at session 2:

> *"I found it by accident about two years ago. The totals didn't match and I went looking. Now I always check the line count. But I don't know how long it was happening before I noticed."*

> **FND-09.** A silent truncation defect exists in the claim submission path with **no detection control**. Claims lost this way never appear in the rejection data, because they were never submitted. **The 9% rejection rate therefore understates the true revenue leakage by an unknown amount.** The AUD 165,200 of unbilled delivered shifts estimated in `01-01` A.4 may include losses from this mechanism.
>
> **Recommendation for Phase 5:** any future submission path requires a reconciliation control — lines submitted versus lines acknowledged — as a mandatory non-functional requirement, not an optional feature. This is logged as a design constraint for Phase 6.

---

## 6. Observed process flow

```mermaid
flowchart TB
    START([Monday: weekly<br/>claim cycle begins])

    S1["1. Export week's shifts<br/>Rostering workbook"]
    S2{"2. Status =<br/>pending confirmation?"}
    S3["3. Cross-check paper<br/>timesheets received"]
    S4{"4. Timesheet<br/>missing?"}
    S4a["Chase coordinator<br/>by phone or Teams"]
    S5["5. Re-key paper<br/>timesheet data"]
    S6["6. Apply name-translation list<br/>TR-08 — private workbook"]
    S7{"7. Plan active at<br/>service date?"}
    S8["8. Search email<br/>for renewal<br/>TR-04"]
    S9["9. Merge same-day<br/>shifts under 2h<br/>TR-02"]
    S10["10. Apply rate code<br/>from PDF rate card"]
    S11["11-14. Apply rate overrides<br/>TR-01 holiday · TR-09 overnight<br/>TR-12 group ratio · TR-03 travel"]
    S15["15. Check cancellation cap<br/>TR-06 — private tally"]
    S16["16. Split two-worker shifts<br/>TR-07"]
    S17["17. Attach subcontractor<br/>invoice reference<br/>TR-10"]
    S18{"18. Open incident<br/>on this shift?"}
    S18a["Hold claim<br/>TR-11"]
    S19["19. Total and review"]
    S20{"20. Batch over<br/>500 lines?"}
    S20a["Split batch<br/>TR-13 — silent truncation"]
    S21{"21. Participant over<br/>AUD 2,000 this week?"}
    S21a["Email ST-03<br/>for co-signature<br/>TR-05"]
    S22["22. Export CSV in<br/>funding body format"]
    S23["23. Upload and record<br/>submission reference"]

    END([Submitted])
    REJ([9% returned rejected<br/>→ rework, TR-14])

    START --> S1 --> S2
    S2 -- yes --> S2x["Exclude from batch"] --> S3
    S2 -- no --> S3
    S3 --> S4
    S4 -- yes --> S4a --> S5
    S4 -- no --> S5
    S5 --> S6 --> S7
    S7 -- no --> S8 --> S9
    S7 -- yes --> S9
    S9 --> S10 --> S11 --> S15 --> S16 --> S17 --> S18
    S18 -- yes --> S18a
    S18 -- no --> S19
    S19 --> S20
    S20 -- yes --> S20a --> S21
    S20 -- no --> S21
    S21 -- yes --> S21a --> S22
    S21 -- no --> S22
    S22 --> S23 --> END
    END -.-> REJ
    REJ -.-> S5

    classDef hidden fill:#F7E3E3,stroke:#8B2F2F,color:#12202A
    classDef known fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef term fill:#0B5D63,stroke:#063A3E,color:#fff

    class S2,S3,S4a,S6,S8,S9,S11,S15,S16,S17,S18a,S20a,S2x hidden
    class S1,S5,S7,S10,S19,S21a,S22,S23 known
    class S2,S4,S7,S18,S20,S21 gate
    class START,END,REJ term
```

**Red steps are the fourteen that existed in no document before this analysis.**

---

## 7. Findings register

| ID | Finding | Evidence | Confidence | Feeds |
|---|---|---|---|---|
| **FND-06** | The claim process has 23 steps, not 9; 14 were undocumented. ISS-01 closed | Protocol analysis, 3 sessions, screen-recorded | **High** | PP-04, RSK-16, Phase 4 BPMN of ACT-D05 |
| **FND-07** | 14 business rules governing all revenue existed only in one person's memory; 5 in unbacked private workbooks | Protocol analysis plus artefact inspection | **High** | PP-04, PP-06, CSF-01, CSF-03 |
| **FND-08** | 85.1% of rejections (R01–R05) arise from manual application of mechanical rules | Full population, 4,320 rejected claims | **High** | PP-04, KPI-05, `03-05` |
| **FND-09** | A silent truncation defect exists at 500 lines with no detection control; losses do not appear in rejection data | ST-09 account plus artefact inspection | **Medium** *(single source, no log evidence)* | PP-04, becomes a Phase 6 NFR |
| **FND-10** | The process touches 7 systems and involves 4 manual re-keying events per batch | Protocol analysis step inventory | **High** | PP-02, CAP-11, Phase 4 DFD |

---

## 8. New risk raised

| ID | Risk | Category | BO threatened | P | I | Score | Rating | Strategy | Response | Owner |
|---|---|---|---|---|---|---|---|---|---|---|
| **RSK-16** | Key-person dependency: the process generating 100% of revenue is undocumented outside one employee's knowledge, and five control artefacts sit in unbacked private workbooks | Operational | BO-02, BO-04 | 3 | 5 | **15** | High | **Mitigate — act now, not at go-live** | (1) This document is the interim procedure, effective immediately; (2) ST-09's private workbooks copied to the controlled SharePoint site by 27 Mar 2026; (3) a second finance officer shadow-trained on the batch cycle before 30 Jun 2026; (4) the 14 rules codified in the solution at Phase 7 | ST-02 Raj Patel |

> This risk is raised, scored and given an immediate response **during Phase 2 rather than being held for the Phase 3 Business Case.** Items (1) and (2) cost nothing and remove the most severe exposure within ten days. An analyst who discovers a key-person risk of this magnitude and files it for later has not done the job.

---

## 9. Debrief extract — the most useful thing said

From the session 3 debrief, after the think-aloud ended:

> *"Nobody ever asked me to write it down. They asked me how long it takes, and I said about a day, and that was the end of it. I've been doing it this way since Rachel left in 2020 and she showed me over about two weeks. Some of it I worked out myself after things bounced."*
> — ST-09 Colin Baptiste, 19 March 2026

Three things in one answer: the process was transferred orally, it has been modified empirically by trial and error for six years, and **nobody had ever asked the question this analysis asked.** The organisation knew how long the process took. It did not know what the process was.
