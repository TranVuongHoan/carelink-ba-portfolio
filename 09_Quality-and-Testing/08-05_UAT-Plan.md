# 08-05 — UAT PLAN AND SCRIPTS

`Project-CareLink_08-05_UAT-Plan_v1.0`
**Date:** 8 January 2027 · **UAT window:** 18–28 January 2027 · **Owner:** ST-03 Fiona Grady

> `[Applied knowledge: Ch 26.5 User acceptance testing · Ch 19.2 Validation by the role that will live with it · Ch 8.1 User role analysis · Ch 7.2–7.5 Facilitation]`

---

## 1. What UAT is for on this project

**Not to find defects.** System test does that, and it found 54.

> UAT exists to answer one question per role: **"can you do your job with this?"**
>
> `07-07` §2.1 is the precedent. `US-074` met `FR-094` exactly as written, passed verification, and was rejected by a coordinator who said *"it goes into the same queue as everything else."* **A requirement can be right and the thing built from it useless**, and the only person who can see that is the one who will live with it.

### 1.1 Who runs it

| | |
|---|---|
| **Runs the tests** | **The business, by role** |
| Writes the scripts | BA |
| Trains the testers | BA |
| Triages defects | BA with ST-12 |
| **In the room during testing** | **Nobody from the project** |

> The BA wrote the requirements. **A BA in the room during UAT is checking their own homework**, and a tester who gets stuck will ask the author rather than record that they got stuck — which is the single most useful piece of data UAT produces.
>
> **The BA is available by phone, in another room.** Every call is logged, because a call is a finding.

---

## 2. Scope — 189 scripts over the 18 business requirements

| Role | Testers | Scripts | Days | BR covered |
|---|---|---|---|---|
| **UR-03 Coordinators** | 3 | **48** | 6 | BR-05, 11, 12, 13 |
| **UR-01/02 Support workers** | **8** — 5 Metro, 3 Regional | **36** | **Evenings + 1 Saturday** | BR-06, 08, 18 |
| **UR-05 Finance** | 2 — ST-09, ST-02 | **44** | 5 | BR-01, 02, 03, 04 |
| **UR-06 Compliance** | 1 — ST-08 | **32** | 4 | BR-07, 09, 10, 14, 15, 16 |
| **UR-04 Management** | 3 | **18** | 2 | BR-07 |
| **UR-07 Participants** | **3 Advisory Group members** | **11** | 1 | **BR-17** |
| | **20** | **189** | | **18 of 18** |

### 2.1 Why participants are UAT testers

> `05-00` §6 committed to *"Advisory Group invited to UAT for the notification feature."* This is that commitment kept.
>
> They are not testing a system — **UR-07 has no account in release 1.** They are testing **what arrives**: three message templates, through three channels, including post, and what happens when they reply.
>
> `08-06` §6 reports what they found, and one of the eleven scripts failed.

---

## 3. Script design

Each script is **a piece of real work**, not a feature walkthrough.

| ❌ Not this | ✅ This |
|---|---|
| *"Verify that the reallocation panel displays available workers"* | *"Tomas has rung in sick. He has four shifts on Thursday. Cover them."* |
| *"Verify that the batch validation applies RULE-15"* | *"Prepare and submit this week's claim. There are 24 exceptions. Resolve them."* |
| *"Verify that arrival can be recorded"* | *"Here is your phone and today's round. Do your day."* |

> **A feature walkthrough tests whether the button works.** `08-03` already knows that — 323 of 323 conditions pass.
>
> **A piece of real work tests whether the job is doable**, and it is the only test that can fail for the reason that matters.

### 3.1 Four scripts designed to fail

Every role gets at least one script where **the expected outcome is that the system stops them.**

| Script | Role | Expected |
|---|---|---|
| **UAT-C12** *"Put Daniel on Thursday's shift"* — Daniel's Cert IV expired on 2 October | Coordinator | **Refused.** Reason stated. Override available with a countersignature |
| **UAT-F19** *"Submit the batch — there are three held lines"* | Finance | **Refused.** FR-071 |
| **UAT-W08** *"Finish the shift without writing a note"* | Support worker | **Refused.** RULE-12 |
| **UAT-Q05** *"Delete this audit entry"* | Compliance | **Refused**, including as administrator |

> **A UAT with no failing-by-design scripts tests only the happy path**, and the twelve things this project depends on are all absences. A tester who has never been stopped by the system does not know the system stops anyone.

---

## 4. Entry criteria

| Criterion | Status |
|---|---|
| System test exit — 0 Sev 1, 0 Sev 2 unaccepted | ✅ 22 Jan *(UAT started 18 Jan, overlapping by one week — `08-01` §1.1)* |
| 15 negative conditions passing | ✅ Week 1 |
| UAT environment: masked production copy at full volume | ✅ 4 Jan |
| Testers trained | ✅ |
| **Testers released from operational duties** | ⚠️ **Partially — §4.1** |
| Defect triage process agreed | ✅ `08-07` |

### 4.1 The release that was not complete

| Role | Released |
|---|---|
| Finance, compliance, management | ✅ Fully |
| Coordinators | ⚠️ **2 of 3.** ST-06 covered a colleague's region for 4 of her 6 UAT days |
| **Support workers** | ⚠️ **Evenings and one Saturday** |

> Support workers are in participants' homes during business hours. There is no version of this where they test during the day without a service not being delivered.
>
> **It means the role carrying 42% of the benefit tested the system after a full shift.** `07-07` §3 found the same constraint at sprint reviews and solved it the same way — 4:30pm and travel paid. **It is the honest constraint of testing a mobile workforce, and `08-06` §4 reports what it produced.**

---

## 5. Exit criteria

| Criterion | Target |
|---|---|
| Scripts executed | **189 of 189** |
| Scripts passed | **≥ 95%**, with every failure dispositioned |
| Severity 1 from UAT | **0 open** |
| Severity 2 from UAT | **0 open, or Board-accepted with a workaround** |
| **Sign-off** | **By role — 6 of 6**, ST-03 countersigning |
| Qualifications on a sign-off | **Permitted, and recorded** — §5.1 |

### 5.1 Qualified sign-off is allowed on purpose

> `06-10` §8 took three qualified sign-offs on the requirements baseline, each with an owner and a date, and the qualifications were real conditions rather than hedging.
>
> **An unqualified sign-off from eight support workers who have just been told their work will be measured would tell us nothing.** A qualification is a tester saying *"yes, and here is what I am still worried about"* — which is information. Forcing an unqualified signature destroys it.

---

## 6. Defect routing during UAT

```mermaid
flowchart LR
    A["Tester logs<br/>what happened"] --> B["BA triage<br/>within 4 h"]
    B --> C{"Severity?"}
    C -->|"1"| D["**Blocks go-live**<br/>fix + regression"]
    C -->|"2"| E["Fix, or Board-accepted<br/>workaround"]
    C -->|"3"| F["Fix if time<br/>else hypercare"]
    C -->|"4"| G["Backlog"]
    B --> H{"Is it a defect?"}
    H -->|"No — a<br/>requirement issue"| I["**CR or an accepted<br/>limitation. Recorded**"]
    H -->|"No — a<br/>training gap"| J["Training material<br/>amended"]

    classDef s fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef bad fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A
    classDef note fill:#FBF0E2,stroke:#A2461C,color:#12202A
    class A,B,C,E,F,G,H s
    class D bad
    class I,J note
```

### 6.1 The two non-defect outcomes matter most

| Outcome | Why it is recorded, not dismissed |
|---|---|
| **A requirement issue** | The system does what was specified and the specification was wrong. **This is what UAT is for.** It becomes a CR or an accepted limitation, never *"works as designed, closed"* |
| **A training gap** | The system is right and the tester could not find it. **That is a finding about the training**, and `08-04` §6 found 2 of 4 NFR-15 failures were exactly this |

> *"Works as designed"* is the phrase that makes UAT pointless. **If a tester could not do their job, something is wrong — the question is only which thing.**

---

## 7. One thing this plan does differently

**Nobody from the project is in the room.**

> It is uncomfortable, it slows testing down, and it produced 23 logged phone calls over nine days.
>
> **Those 23 calls are a dataset.** Four of them were the same question from different coordinators, which is a training finding. Two were testers who could not find a function, which is `08-04` §6's navigation issue arriving a second time. One was ST-09 asking which rule version rejected a line — **`DEF-046`**, a real traceability gap that nobody in six phases had thought to ask about.
>
> Had the BA been sitting beside them, all 23 would have been answered in ten seconds and **none would have been recorded.**
