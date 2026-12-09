# 07-09 — INTERFACE SPECIFICATIONS

`Project-CareLink_07-09_Interface-Specifications_v1.0`
**Date:** 4 December 2026 · **Technical owner:** ST-12 Michael Chen · **Nine interfaces, eight built**

> `[Applied knowledge: Ch 24.1 Interface specification · Ch 13.4 Data flows across a system boundary · Ch 16.1 Non-functional requirements on an interface · Ch 20.5 Specifying against an interface you do not control]`

---

## 1. Interface register

| ID | Interface | Dir | Mode | Frequency | Volume/yr | Owner | Status |
|---|---|---|---|---|---|---|---|
| **INT-01** | Funder claim submission | Out | Batch, ≤ 500 lines | Weekly | **48,000 lines** | ST-09 | ✅ Built |
| **INT-02** | Funder acknowledgement and rejection | In | Batch | Weekly + 3–5 d | 48,000 | ST-09 | ✅ Built |
| **INT-03** | Remittance | In | Batch | Fortnightly | ~26 files | ST-02 | ✅ Built |
| **INT-04** | Payroll — shift hours | Out | Batch | Weekly | 73,383 records | ST-02 | ✅ Built |
| **INT-05** | MYOB — revenue and receivables | Out | Batch | Weekly | 52 files | ST-02 | ✅ Built |
| **INT-06** | MYOB — payments received | In | Batch | Weekly | 52 files | ST-02 | ✅ Built |
| **INT-07** | Notification gateway — SMS, email, **post** | Out | Event | Continuous | **~79,000 messages** | ST-03 | ✅ Built |
| **INT-08** | Identity and access | Bi | Real time | Continuous | — | ST-12 | ✅ Built |
| **INT-09** | Subcontractor service record | In | — | — | — | ST-03 | ⏸ **Release 2 — shape only** |

> **INT-01 and INT-02 carry 100% of revenue.** They are the interfaces where FND-51 occurred — silent truncation at 500 lines with no detection — and they are the only interfaces whose requirements `06-08` §7 declares non-descopable.

---

## 2. INT-01 — funder claim submission

| | |
|---|---|
| Protocol | SFTP, fixed-width file, funder specification v4.2 |
| Trigger | ST-09 authorises a fully validated batch — `FR-071` |
| **Line limit** | **500 per sub-batch. The funder truncates without notice above it** — `RULE-13` v1.1, specification §2.4 |
| Split | Automatic, recorded on the batch — `FR-073` |
| `lines_sent` | Written per sub-batch **before** transmission — constraint 6 |
| Idempotency | Batch reference unique; a resubmission of the same reference is rejected by the funder |
| Failure | Transmission failure leaves the sub-batch unsent and the batch open. **Never partially closed** |

### 2.1 What was found during the build

The specification's §2.4 states the 500-line limit. **It does not state what happens above it** — that was established by `02-03`'s protocol analysis, where ST-09 described a batch that *"just came back short one time and I never worked out why"*, and confirmed in Sprint 0 by test submission.

> **The behaviour that cost RCS an unknown amount over six years is documented nowhere.** It is in the specification as a limit and in practice as silent truncation, and the only reason the project knows is that a think-aloud session captured a six-year-old anomaly nobody had resolved.

---

## 3. INT-02 — acknowledgement and rejection · **the degraded interface**

This is the interface `ISS-06` was about, and the reason **FR-075 could not be built as written.**

| Message | Timing | Content | Line-level? |
|---|---|---|---|
| **Submission receipt** | Immediate | **Count of lines accepted into processing** | ❌ **No** |
| **Rejection advice** | 3–5 business days | Line references with rejection codes R01–R08 | ✅ Yes |
| **Remittance advice** | 10–14 business days | Line references with paid amounts | ✅ Yes |

### 3.1 What CareLink does with that

```mermaid
flowchart TB
    A["Sub-batch sent<br/>lines_sent recorded"] --> B["Receipt arrives<br/>**count only**"]
    B --> C{"count ==<br/>lines_sent?"}
    C -->|"Yes"| D(("Sub-batch<br/>receipted"))
    C -->|"**No**"| E["⚠ IMMEDIATE ALERT to ST-02<br/>number short + sub-batch id<br/>**FR-074**"]
    E --> F["Batch stays OPEN"]
    F --> G["Day 3–5 · rejection advice<br/>line references known"]
    G --> H["Day 10–14 · remittance<br/>line references known"]
    H --> I["**Reconstruct**: sent − (rejected ∪ paid ∪ in-flight)<br/>**FR-075 v1.2**"]
    I --> J["Specific lines named<br/>**within 15 business days**"]
    J --> K["Resubmit named lines"]

    classDef s fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef bad fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A
    classDef good fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    class A,B,F,G,H,I,K s
    class C s
    class E bad
    class D,J good
```

| | |
|---|---|
| **Detection latency** | **Immediate** — a loss is known the same day |
| **Identification latency** | **Up to 15 business days** |
| What is lost against the specified requirement | **12 days between knowing something was lost and knowing what** |
| What is gained against the As-Is | **Truncation becomes detectable at all** |
| Disclosed | Gate G4 pack · `RSK-21` at 4 |

> **The honest statement, which is in the gate G4 pack verbatim:** the control that carries all of RCS's revenue is weaker than the requirement specified, because the funder's interface does not support what the requirement assumed. It is enormously better than the control that exists today, which is none — and the reason it is weaker is documented rather than absorbed.

---

## 4. INT-07 — notification gateway

| | |
|---|---|
| Channels | **SMS · email · post** |
| Why post | **V5 defect 4** — two Advisory Group members asked for it. Not assumed; asked |
| Volume | ~73,000 service confirmations · ~4,800 plan balances · ~1,200 expiry warnings |
| Delivery outcome | Recorded against `NOTIFICATION` — `FR-094` |
| Failure | Queued, retried, **escalated to a human at 24 hours**; a failed **expiry** warning escalates to ST-03 |
| **Inbound replies** | **Routed to the coordinator queue. Not a no-reply number** — `FR-096` |
| Opt-out | Per channel and per type; **the coordinator-facing expiry alert is unaffected** — `FR-095` |
| Content | Year 8 reading level, `NFR-17`; templates signed by the Advisory Group 7 Oct |

### 4.1 The requirement that is verified by test, not configuration

`FR-096` — *a reply reaches a person*.

| Test | Result |
|---|---|
| Reply "ok" to a service confirmation | Appears in the coordinator queue within 2 min ✅ |
| Reply to a plan-expiry warning | Coordinator queue, **flagged as expiry-related** ✅ |
| Reply after opting out | **Still reaches a person** ✅ |
| Reply outside business hours | Queued; auto-acknowledgement states when someone will see it ✅ |

> **FND-16's condition for the whole feature was that a human remains reachable at every point.** A no-reply number would have satisfied every other notification requirement and broken the one that made the feature acceptable to the people receiving it.
>
> `US-076` was worth 3 points. It is the reason the Advisory Group signed off.

---

## 5. INT-04 to INT-06 — the retained systems

| | |
|---|---|
| **Payroll** | Outbound shift hours, weekly. **Payroll calculation is out of boundary** — `05-03` §4 |
| **MYOB out** | Revenue and receivables, weekly |
| **MYOB in** | Payments received, weekly, reconciled to `CLAIM_BATCH` and `PAYMENT` |

> `05-03` §6 recorded the decision not to replace MYOB: it would have added ~AUD 180,000 to an investment that already fails on ROI and carries on registration risk. **Three interfaces instead of a finance replacement.**

---

## 6. INT-09 — specified, not built · constraint 8

| | |
|---|---|
| Status | **Shape only.** `SUBCONTRACTOR` entity present and unpopulated — `FR-110`, `US-090` |
| Verified by | **Inspection: release 2 requires no schema change** |
| Not delivered | 324 R06 rejections a year survive release 1 |
| Risk | **`RSK-13` remains at full score** |

> Constraint 8 was *"model it now, populate it in release 2, so there is no rework when RSK-13 lifts."* Inspection confirms the schema accommodates it. **It does not reduce a single rejection**, and `06-09` §5.2 says so.

---

## 7. Non-functional requirements on the interfaces

| Requirement | Applies to | Verified |
|---|---|---|
| **No batch closes without `lines_sent` = receipt count** | INT-01/02 | ✅ Negative test, Sprint 3 |
| Automatic split at 500, recorded | INT-01 | ✅ |
| Malformed message → hold and alert, **never interpret optimistically** | INT-02, INT-03, INT-06 | ✅ |
| No acknowledgement within 48 h → escalate, batch stays open | INT-02 | ✅ |
| **Format change absorbed as configuration** — `FR-088` | INT-01, INT-02 | ⚠️ **Partial** — see §7.1 |
| Encryption in transit | All | ✅ |

### 7.1 Where `FR-088` fell short

`FR-088` — *hold the funder interface format as configuration rather than code* — was rated **Should**.

| | |
|---|---|
| What was built | **Field positions, lengths and the line limit are configuration.** ST-08 can change them |
| What was not | **A structural change** — a new field, a changed record type, a different file layout — **still requires a partner change** |
| Why | Full structural configurability was estimated at 21 points and was never affordable against AUD 1,827 of headroom |
| Consequence | **`RSK-17` is at 4 for a parameter change and effectively unchanged for a structural one** |
| Recorded | Gate G4 pack; carried into release 2 planning |

> This is the most honest thing in this document. `RSK-17` fell from 16 to 4 on the strength of `NFR-18`'s demonstration — **ST-08 published a rule unaided in eleven minutes** — and that demonstration was about a *business rule*, not an *interface format*. The two were bundled in `FR-088` and only one of them is genuinely configurable.
>
> **A risk score that improved on the strength of a related but different capability is the kind of thing a project reports to itself and nobody else notices.** It is in §7.1 so that release 2 planning starts from what is true.
