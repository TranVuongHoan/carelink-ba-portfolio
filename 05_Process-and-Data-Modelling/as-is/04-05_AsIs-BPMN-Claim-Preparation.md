# 04-05 — AS-IS BPMN: CLAIM PREPARATION AND SUBMISSION (PRC-05)

`Project-CareLink_04-05_AsIs-BPMN-Claim-Preparation_v1.0`
**Date:** 15 June 2026 · **Validated by:** ST-09 Colin Baptiste, ST-02 Raj Patel · **Maturity:** 2

> `[Applied knowledge: Ch 12.4 BPMN — the six element groups · Ch 5.6 Protocol analysis · Ch 11.4 The five components of a process · Ch 12.6 Business process improvement · Ch 2.5 Root cause analysis]`

---

## 1. Source

This model is built from the protocol analysis at `02-03` — three 90-minute think-aloud sessions on live claim batches — not from description. The distinction matters: **the process as described has 9 steps; the process as performed has 23.**

Before `02-03`, no written documentation of PRC-05 existed anywhere in the organisation. It had been transferred orally in 2020 and modified empirically for six years. This diagram is the first time it has been drawn.

---

## 2. The model

```mermaid
flowchart TB
    subgraph PREP["ASSEMBLE — 53 min"]
        S0(["Monday<br/>weekly batch cycle"])
        S1["Export shifts from<br/>rostering spreadsheet"]
        S2{"Status =<br/>pending?"}
        S2a["Exclude from batch"]
        S3["Cross-check paper<br/>timesheets received"]
        S4{"Timesheet<br/>missing?"}
        S4a["Telephone or message<br/>coordinator"]
        S5["Re-key paper<br/>timesheet data"]
    end

    subgraph RULES["APPLY 14 TACIT RULES — 2h 11m"]
        S6["Apply name translation<br/>TR-08 · private workbook"]
        S7{"Plan active at<br/>service date?"}
        S8["Search email for<br/>renewal · TR-04"]
        S9["Merge same-day shifts<br/>under 2h · TR-02"]
        S10["Apply rate code<br/>from PDF rate card"]
        S11["Rate overrides<br/>TR-01 holiday · TR-09 overnight<br/>TR-12 group · TR-03 travel"]
        S15["Check cancellation cap<br/>TR-06 · private tally"]
        S16["Split two-worker shifts<br/>TR-07"]
        S17["Attach subcontractor<br/>invoice ref · TR-10"]
        S18{"Open incident<br/>on this shift?"}
        S18a["Hold claim<br/>TR-11"]
    end

    subgraph SUB["REVIEW AND SUBMIT — 53 min"]
        S19["Total and review"]
        S20{"Batch over<br/>500 lines?"}
        S20a["Split batch<br/>TR-13"]
        S21{"Participant over<br/>AUD 2,000 this week?"}
        S21a["Email ST-03<br/>for co-signature · TR-05"]
        S22["Export CSV in<br/>funder format"]
        S23["Upload and record<br/>submission reference"]
        E1(("Submitted<br/>4h 50m elapsed"))
    end

    subgraph OUT["OUTCOME"]
        R1(("91.0% accepted"))
        R2(("9.0% rejected<br/>4,320 lines · AUD 2.0 m"))
        R3["Rework: correct and<br/>resubmit with original<br/>reference · TR-14"]
        SIL(("Silent truncation<br/>over 500 lines<br/>no detection control"))
    end

    S0 --> S1 --> S2
    S2 -->|Yes| S2a --> S3
    S2 -->|No| S3 --> S4
    S4 -->|Yes| S4a --> S5
    S4 -->|No| S5 --> S6 --> S7
    S7 -->|No| S8 --> S9
    S7 -->|Yes| S9 --> S10 --> S11 --> S15 --> S16 --> S17 --> S18
    S18 -->|Yes| S18a
    S18 -->|No| S19 --> S20
    S20 -->|Yes| S20a --> S21
    S20 -->|No| S21
    S21 -->|Yes| S21a --> S22
    S21 -->|No| S22 --> S23 --> E1
    E1 --> R1
    E1 --> R2 --> R3 --> S5
    S20a -.->|"if missed"| SIL

    classDef ev fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef task fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef hidden fill:#F7E3E3,stroke:#8B2F2F,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef bad fill:#EFC9C9,stroke:#6B1F1F,stroke-width:2px,color:#12202A
    class S0,E1,R1 ev
    class S1,S5,S10,S19,S22,S23,S21a task
    class S2a,S3,S4a,S6,S8,S9,S11,S15,S16,S17,S18a,S20a,R3 hidden
    class S2,S4,S7,S18,S20,S21 gate
    class R2,SIL bad
```

**Red steps are the fourteen that existed in no document before the protocol analysis.**

---

## 3. Where the time goes

| Phase | Steps | Elapsed | Share |
|---|---|---|---|
| Assemble | 1–5 | 1h 18m | 27% |
| **Apply the 14 tacit rules** | 6–18 | **2h 11m** | **45%** |
| Review and submit | 19–23 | 53m | 18% |
| Chasing missing timesheets | within assemble | 48m | 17% |
| **Total per weekly batch** | **23** | **4h 50m** | |

> **Forty-five per cent of the process is a human applying rules from memory**, at a volume of 48,000 claims a year. The error rate that produces is not a performance issue; it is the predictable output of the method.

---

## 4. The fourteen rules as process logic

Each rule is a decision the process cannot make without a person who knows it.

| Rule | Decision | Rejection code if missed | Volume |
|---|---|---|---|
| TR-01 | Public holiday → holiday rate code | R04 | — |
| TR-02 | Same-day shifts under 2h must merge | R04 | — |
| TR-03 | Travel claimable only over 15 min, same day | R04 | — |
| **TR-04** | **Plan expiring within 14 days → find the renewal** | **R01** | **1,037** |
| TR-05 | Over AUD 2,000/week/participant → manager co-sign | internal control | — |
| TR-06 | Short-notice cancellations capped at 10/participant/year | overclaim, clawback | — |
| TR-07 | Two workers on one shift → two lines, shared reference | R03 | — |
| **TR-08** | **23 participants spelled differently by the funder** | **R02** | **892** |
| TR-09 | Overnight shifts claim against the start date | R05 | — |
| TR-10 | Subcontracted service → different code plus invoice ref | R06 | 324 |
| TR-11 | Open incident → hold the claim | compliance exposure | — |
| TR-12 | Group of 3+ → ratio rate | overclaim | — |
| **TR-13** | **Batch over 500 lines truncates silently** | **invisible loss** | **unknown** |
| TR-14 | Resubmission must carry the original reference | R03 | — |

### 4.1 Five rules live outside the organisation

| Rule | Where it lives |
|---|---|
| TR-06 | `Colin_cancellation_tally.xlsx` — one laptop, **8 cells showing `#REF!`** |
| TR-08 | `name_translation_list.xlsx` — one laptop, entries added only after a rejection |
| TR-13 | Nowhere. It exists only as a remembered incident from two years ago |
| TR-02, TR-12 counts | Worked out per batch, not recorded |

> **RSK-16 is this table.** 100% of revenue depends on four files and one memory, outside backup and access control. `02-03` §8 copied them to controlled storage within ten days of discovery rather than waiting for the report.

---

## 5. The silent failure at gateway S20

`TR-13` deserves separate treatment because it is the only defect in the organisation that produces **no evidence of itself**.

> *"I found it by accident about two years ago. The totals didn't match and I went looking. Now I always check the line count. But I don't know how long it was happening before I noticed."*
> — ST-09, 18 March 2026

| | |
|---|---|
| Trigger | Batch exceeds 500 lines |
| Behaviour | Upload truncates, **no error returned** |
| Detection | None. The only control is ST-09 remembering to count |
| Appearance in rejection data | **None.** Truncated lines were never submitted |
| Historical loss | **Unknowable** |

> The 9.0% rejection rate therefore **understates** revenue leakage by an unquantifiable amount. This is why `02-12` §10 lists *"how long the silent truncation defect has been operating"* among the things Phase 2 could not establish, and why `03-03` IMP-PR04 makes submit-versus-acknowledge reconciliation a mandatory non-functional requirement rather than a feature.

---

## 6. Where the 9.0% originates

| Code | Count | Share | Originating step | Root cause |
|---|---|---|---|---|
| R01 Plan not active | 1,037 | 24.0% | S7 / S8 — plan status in Outlook, renewal by email | **RC-01** |
| R02 Name mismatch | 892 | 20.6% | S6 — hand-maintained translation list | **RC-01** |
| R03 Duplicate line | 713 | 16.5% | S16, rework — shared reference omitted | RC-03 |
| R04 Invalid rate code | 648 | 15.0% | S10, S11 — four rate rules applied by eye | RC-03 |
| R05 Date outside plan | 389 | 9.0% | S11 — overnight attribution, plan boundaries | RC-01, RC-03 |
| R06 Missing reference | 324 | 7.5% | S17 — subcontractor invoice arrives by email | RC-01 |
| R07 Exceeds budget | 212 | 4.9% | **no step** — the process cannot see plan balance | **RC-04** |
| R08 Other / format | 105 | 2.4% | S20, S22 | RC-03 |

> **R01 to R05 — 85.1% — are mechanical rule application.** They would not survive the rules being codified against one authoritative record.
>
> **R07 is different and must not be grouped with them.** 212 claims were rejected for exceeding a plan budget the process has no step to check, because the data arrives 30.6 days late. Those services were delivered and the staff were paid. R07 is not a claim problem; it is PRC-11 failing upstream, and no amount of rule codification touches it.

---

## 7. Process metrics

| Measure | Value |
|---|---|
| Claim lines, FY2026 | 48,000 |
| Revenue through this process | **AUD 22,064,755 — 100%** |
| Batches per year | 52 |
| Elapsed per batch | 4h 50m |
| Steps | **23** *(9 documented before Phase 2)* |
| Systems and artefacts touched | **7** |
| Manual re-keying events per batch | 4 |
| Rejection rate | **9.00%** |
| Rejected value | **AUD 2,004,708** |
| Rework and write-off cost | AUD 179,888 |
| Days service → submitted | 4.8 |
| Days submitted → paid | 31.1 |
| People who can run this process | **1** |

---

## 8. Findings

| ID | Finding | Evidence |
|---|---|---|
| **FND-49** | 45% of process duration is manual application of 14 tacit rules at a volume of 48,000 claims a year | §3 |
| **FND-50** | R07 (4.9%) is a PRC-11 failure appearing inside PRC-05 and **cannot be fixed by rule codification** | §6 |
| **FND-51** | Gateway S20 has no detection control. Truncated lines appear in no dataset, so the 9.0% rejection rate understates leakage by an unknown amount | §5 |
| **FND-52** | One person can run the process generating 100% of revenue, supported by four files outside backup | §4.1 |

---

## 9. What the To-Be must change

1. **The 14 rules become configuration**, validated before submission rather than discovered after rejection.
2. **Rules must be maintainable without a developer** — RSK-03, RSK-17, and gate G2 condition 1 assigns ownership to ST-08.
3. **Submit-versus-acknowledge reconciliation is mandatory** — FND-51 and IMP-PR04. A control, not a feature.
4. **Plan balance must be visible at claim time** — the only route to R07, and it depends on PRC-11.
5. **The five private artefacts are absorbed into the governed system** — IMP-I05, Sprint 1.
6. **ST-09 is named as author of the codified rules** — IMP-P04. He is losing exclusive ownership of six years of professional identity, and the framing is succession, not replacement.
