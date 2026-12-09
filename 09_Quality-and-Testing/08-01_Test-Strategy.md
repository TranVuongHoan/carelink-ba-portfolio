# 08-01 — TEST STRATEGY AND APPROACH

`Project-CareLink_08-01_Test-Strategy_v1.0`
**Phase 8:** W35–W39, 4–29 January 2027 · **Accountable:** ST-12 Michael Chen · **UAT owner:** ST-03 Fiona Grady

> `[Applied knowledge: Ch 26.1 The BA's role in testing · Ch 26.2 Test levels and the V-model · Ch 19.1 Testability and acceptance criteria · Ch 26.5 User acceptance testing · Ch 27.2 Defect severity and triage]`

---

## 1. The phase is four weeks, not five

| | |
|---|---|
| Planned at `00-06` | **5 weeks, W35–W39** |
| **Actual** | **4 weeks, 4–29 January 2027** |
| Why | Gate G4 closed 18 December. **A two-week organisational shutdown over Christmas**, and cutover is fixed at 29–31 January |
| Was a slip considered? | **Yes.** Moving go-live to March was put to the Board on 18 December |
| Decision | **Hold 1 February.** March go-live would put the first full claim cycle into the financial year-end close, which ST-02 refused |

### 1.1 What a compressed test phase means, stated plainly

| | |
|---|---|
| Removed | **Nothing from the test scope.** §3 is unchanged from the plan |
| Absorbed by | Two parallel test streams instead of sequential; UAT overlapping system test by one week |
| **Cost** | **Regression after a late fix has less room.** A Severity 1 found in week 4 has days, not weeks |
| Headroom | **AUD 1,827** |
| Risk | **`RSK-23`, new, 12 High** — §7 |

> **This is the project's thinnest point and the Board was told so at gate G4.** Four weeks of testing, two parallel streams, AUD 1,827 of contingency, and a fixed cutover date. `03-04` said the contingency does not cover the two risks that matter; a compressed test phase is now a third.

---

## 2. Test levels

> `[Applied knowledge: Ch 26.2]`

```mermaid
flowchart LR
    R1["**BR-01..18**<br/>business requirements"] -.->|"validated by"| T1["**UAT**<br/>business-run<br/>08-05, 08-06"]
    R2["**FR, NFR**<br/>121 + 20"] -.->|"verified by"| T2["**System test**<br/>08-03"]
    R3["**INT-01..08**<br/>interfaces"] -.->|"verified by"| T3["**Integration test**<br/>08-03"]
    R4["**NFR at volume**"] -.->|"measured by"| T4["**Non-functional test**<br/>08-04"]
    R5["**12 absences**"] -.->|"proven by"| T5["**Negative test suite**<br/>re-run at cutover"]

    classDef req fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef tst fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef key fill:#E3F0E8,stroke:#2E6A45,stroke-width:2px,color:#12202A
    class R1,R2,R3,R4,R5 req
    class T2,T3,T4 tst
    class T1,T5 key
```

| Level | Who runs it | Against what | Exit criterion |
|---|---|---|---|
| **Unit / component** | Partner | Story acceptance criteria | Done in Phase 7 |
| **System test** | Partner, BA witnessing | **121 FR** | 0 Sev 1, 0 Sev 2 open |
| **Integration test** | Partner with ST-12 | **8 interfaces** | 0 Sev 1 open; **INT-01/02 at the 500-line boundary** |
| **Non-functional test** | Partner with ST-12 | **14 remaining NFRs** at production volume | All pass or a Board-accepted variance |
| **Negative test suite** | ST-12 | **12 absences** | **12 of 12, re-run at cutover** |
| **UAT** | **The business — by role** | **18 BR**, through real work | **ST-03 signs, by role** |

### 2.1 Why UAT is run by the business and not by the BA

> The BA wrote the requirements. **A BA who also runs acceptance testing is checking their own homework**, and the thing UAT exists to catch — a requirement that is right and useless — is exactly the thing the author is least able to see.
>
> `07-07` §2.1 is the evidence: `US-074` met `FR-094` as written and was rejected by a coordinator looking at a working screen. The BA had verified it.

**The BA's role in UAT:** write the scripts *(`08-05`)*, train the testers, triage defects, and **stay out of the room while the business tests.**

---

## 3. Scope

| In scope | Out of scope | Why |
|---|---|---|
| 121 FR · 20 NFR · 16 rules · 8 interfaces | **INT-09 subcontractor** | Release 2 — shape only |
| 14 screens, 9 user roles | **The 4 descoped FR** | `07-03` §7 |
| Migration data at full volume | **Payroll calculation, MYOB internals** | Out of boundary — `05-03` §4 |
| Retention and deletion across all 7 classes | **The 11,007 historical gap** | Unrecoverable. Declared, not tested |
| **Negative test suite** | | |

### 3.1 Two things tested that are not requirements

| Tested | Why |
|---|---|
| **Reproduction of the FY2026 baseline** from migrated data | `07-06` §4 made it the dashboard's acceptance test. Re-run here at full volume against `04-11` |
| **Rollback** | Rehearsed at 41 minutes in the dry run. Re-run under test conditions, because **a rollback that has only been rehearsed once has been rehearsed under the conditions that worked** |

---

## 4. Environments

| Environment | Data | Used for |
|---|---|---|
| Test | Synthetic + masked | System, integration, negative |
| **UAT** | **Masked production copy at real volume** — 400 participants, 78,000 shifts, 48,000 claim lines | **UAT and non-functional** |
| Production | Live from 1 Feb | — |

> **`05-07` §6 required UAT at real volume and this is why:** the 500-line boundary, the 920-line batch, the 11,007-record gap and the 218 migrated conflicts **only exist at volume.** A UAT on 50 synthetic participants tests the screens and none of the behaviour that matters.
>
> It is also how `08-03` §2.1's Severity 1 was found, and that defect is invisible below 500 lines.

---

## 5. Defect severity

> `[Applied knowledge: Ch 27.2]` · Agreed with ST-03 and ST-12 **before** testing began, so that severity is a classification rather than a negotiation.

| Sev | Definition | Resolution |
|---|---|---|
| **1 — Critical** | Loss or corruption of a record · a claim submitted or lost incorrectly · a registration obligation breached · **any negative test failing** | **Fix and retest. Blocks go-live** |
| **2 — Major** | A Must requirement unusable, no workaround · a KPI unmeasurable | Fix, or go-live with a Board-accepted workaround |
| **3 — Minor** | A requirement works with a workaround · a Should or Could defective | Fix if time allows; otherwise hypercare |
| **4 — Cosmetic** | Wording, layout, convenience | Backlog |

### 5.1 The rule that matters most

> **Any negative test failing is Severity 1, automatically, regardless of how unlikely the path looks.**
>
> The twelve negative tests prove absences — no path that skips the record, no line that passes unevaluated, no batch that closes unreconciled. **An absence that holds 99% of the time is not an absence**, and the whole benefit case rests on these twelve being unconditional.

---

## 6. Entry and exit criteria

| Entry to Phase 8 | Status |
|---|---|
| Gate G4 approved | ✅ 18 Dec |
| 12 negative tests passing at G4 | ✅ |
| UAT environment loaded with a masked production copy | ✅ 4 Jan |
| Test conditions written and traced | ✅ `08-02` |
| **Business testers released from operational duties** | ⚠️ **Partially — §6.1** |

| Exit to gate G5 | Target |
|---|---|
| Severity 1 defects open | **0** |
| Severity 2 defects open | **0, or Board-accepted with a workaround** |
| **Negative tests passing** | **12 of 12** |
| NFRs verified | **20 of 20**, or a Board-accepted variance |
| UAT signed by role | **6 of 6 roles** |
| `ISS-05`, `ISS-10` closed | **Gate G4 condition 1** |
| `RSK-22` reported as a result | **Gate G4 condition 3** |

### 6.1 The entry criterion that was only partly met

Business testers were to be released from operational duties for their UAT days.

| Role | Released? |
|---|---|
| ST-09, ST-02 finance | ✅ Fully |
| ST-08 compliance | ✅ Fully |
| Coordinators | ⚠️ **2 of 3.** ST-06 covered a colleague's region for four of her six UAT days |
| **Support workers** | ⚠️ **Evenings and one Saturday.** They are in participants' homes during business hours |

> **Recorded rather than smoothed over.** `07-07` §3 showed that support worker attendance at sprint reviews required paying travel and meeting at 4:30pm. UAT has the same constraint and the same answer, and it means **the role carrying 42% of the benefit tested the system while tired.**
>
> `08-06` §4 reports what that produced.

---

## 7. New risk

| | |
|---|---|
| **`RSK-23`** | **Compressed test phase leaves no room for a late Severity 1** |
| Score | **12 — High** |
| Likelihood | Medium — three Sev 1s is a normal yield for a build this size |
| Impact | High — a Sev 1 in week 4 must be fixed, regression-tested and re-verified inside days |
| Mitigation | Two parallel streams · **negative tests run in week 1, not week 4** · the 500-line boundary tested first · rollback re-rehearsed |
| **Residual** | **Accepted by the Board at gate G4.** AUD 1,827 and a fixed date is the position |

---

## 8. One thing this strategy does differently

**The twelve negative tests run in week 1.**

> The ordinary sequence is functional test, then integration, then non-functional, then the edge cases — and the negative tests are edge cases by construction.
>
> But they are also the **twelve things the business case depends on being impossible**, and a failure in any one of them is Severity 1 with a four-week phase and a fixed cutover. Running them last means discovering in week 4 that a control does not hold.
>
> **Running them first cost nothing and bought three weeks of recovery room.** `08-03` §2.1 is why that decision mattered: the Severity 1 it found is in `FR-074`, the control that carries 100% of RCS's revenue, and it had been passing for a reason that was wrong.
