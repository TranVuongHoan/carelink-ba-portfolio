# 06-01 — REQUIREMENTS ENGINEERING APPROACH

`Project-CareLink_06-01_RE-Approach_v1.0`
**Date:** 29 July 2026 · **Accountable:** Lead Business Analyst · **Approved:** ST-03 Fiona Grady

> `[Applied knowledge: Ch 17.1 The Requirements Engineering Framework · Ch 17.2 The five RE activities · Ch 18.1 Requirements documentation · Ch 20.1 Requirements management and change control · Ch 19.2 Validation versus verification]`

---

## 1. Why this phase needs an approach document

Phase 6 produces the artefact the build is contracted against. Every earlier phase could be revisited cheaply; **after gate G3, a change costs money and a change request.**

Two specific failure modes this approach is designed to prevent:

| Failure mode | How it happens | Control |
|---|---|---|
| **The requirements become a wish list** | Every stakeholder's preference enters the catalogue because refusing is uncomfortable | §4 — every requirement traces to a `BO`, a `GAP` and a `UC`. **No trace, no requirement** |
| **The design constraints quietly evaporate** | Eight constraints were declared in Phase 4. A build team meets them or doesn't, and nobody checks | §5 — each constraint is a named acceptance criterion on a named requirement |

---

## 2. The RE Framework applied

> `[Applied knowledge: Ch 17.1]`

```mermaid
flowchart LR
    A["**ELICITATION**<br/>Phases 2 and 5<br/>already done"]
    B["**ANALYSIS**<br/>06-02, 06-03<br/>classify, resolve conflicts"]
    C["**VALIDATION**<br/>06-10<br/>walkthrough with each role"]
    D["**DOCUMENTATION**<br/>06-03 to 06-08<br/>the catalogues"]
    E["**MANAGEMENT**<br/>06-09, 06-11<br/>traceability, baseline, change control"]

    A --> B --> D --> C
    C -->|"defect found"| B
    D --> E
    E -.->|"post-baseline change"| B

    classDef done fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    classDef now fill:#E2EFEF,stroke:#0B5D63,stroke-width:2px,color:#12202A
    class A done
    class B,C,D,E now
```

| Activity | Where it happened | Deliverable |
|---|---|---|
| **Elicitation** | **Phases 2 and 5 — not repeated here** | `02-02` to `02-12`, `05-00` to `05-05` |
| **Analysis** | Classify, de-duplicate, resolve conflicts, prioritise | `06-02` |
| **Validation** | Walkthrough with each affected role; sign-off | `06-10` |
| **Documentation** | Five catalogues plus stories | `06-03` to `06-08` |
| **Management** | Traceability, baseline, change control | `06-09`, `06-11` |

> **Elicitation is deliberately closed.** `02-01` committed 22 BA days and 38.6% of investigation effort to it; `05-00` closed the one declared gap. Re-opening elicitation now would be scope creep wearing the clothes of thoroughness — and it is the most common way a requirements phase doubles in length.
>
> **One exception, planned:** the 14 tacit rules from `02-03` were recorded as `TR-01` to `TR-14` *pending validation*. Validating them is an elicitation activity and it happens in `06-02`, because they were never confirmed against anything but one person's memory.

---

## 3. Requirement types and where each lives

> `[Applied knowledge: Ch 18.1]`

| Type | Prefix | Answers | Catalogue |
|---|---|---|---|
| **Business requirement** | `BR-xx` | *What must the business be able to do?* | `06-03` |
| **Functional requirement** | `FR-xxx` | *What must the solution do?* | `06-04` |
| **Non-functional requirement** | `NFR-xx` | *How well must it do it?* | `06-05` |
| **Business rule** | `RULE-xx` | *What constrains the decision?* | `06-06` |
| **Epic / user story** | `EP-xx` / `US-xxx` | *What is built, in what order, for whom?* | `06-07` |

### 3.1 The distinction that gets blurred

A **business rule** is true whether or not a system exists. A **functional requirement** is something the system does.

| Statement | Type | Why |
|---|---|---|
| *"A participant's plan must be current before a service is claimed"* | **`RULE-02`** | True of RCS in 2019, when the whole process was paper |
| *"The system shall prevent allocation of a shift to a participant with no current plan"* | **`FR-014`** | A system behaviour that enforces `RULE-02` |

> Keeping them apart is what makes `UC-17` possible. **If rules are written as functional requirements, changing a funder rule means changing a requirement, which means a code change** — and RSK-17 stays at 16 forever.

---

## 4. Traceability rule

Every requirement carries, without exception:

| Field | Purpose |
|---|---|
| **Source** | A `FND`, `TR`, `IQ` or stakeholder statement. **An untraceable requirement is deleted, not debated** |
| **Business objective** | `BO-01` to `BO-05` |
| **Gap** | `GAP-01` to `GAP-14` |
| **Use case** | `UC-01` to `UC-24` |
| **Priority** | MoSCoW, with the reason |
| **Release / sprint** | 1 or 2; sprint 1–4 |
| **Verification method** | Test, inspection, demonstration or measurement |

> **The source field is the one that does the work.** `05-08` §5.3 rejected eight AI-suggested NFRs for exactly this reason: an unsourced requirement cannot be defended when somebody proposes cutting it to save money, and it is always the first one cut.

---

## 5. The eight design constraints — how they are protected

Each becomes a named acceptance criterion on a named requirement. A build that drops one fails a test, not a review.

| # | Constraint | Enforced by | Verification |
|---|---|---|---|
| 1 | One record, created once | `FR-003`, `NFR-11` | Test: creating a participant writes exactly one store |
| 2 | Recording the change **is** making the change | `FR-031`, `FR-032` | **Negative test: no API path changes a shift without persisting it** |
| 3 | Capture in-shift, offline, faster than a pen | `FR-052`, `NFR-05`, `NFR-02` | **Measurement: stopwatch, 4-year-old handset, Regional field test** |
| 4 | `SHIFT_ALLOCATION` and `CLAIM_LINE_SHIFT` | `FR-029`, `FR-061`, `RULE-15/16` | Test against the `04-11` dataset: 713 historical R03 cases resolve |
| 5 | `BUSINESS_RULE` first-class, versioned, owned | `FR-079` to `FR-089` | Demonstration: ST-08 changes a rule with no developer present |
| 6 | `lines_sent = lines_acknowledged` | `FR-074`, `NFR-12` | **Negative test: truncated acknowledgement must raise an alert** |
| 7 | Retention, access, deletion designed in | `FR-104` to `FR-107`, `NFR-07/08` | Inspection plus test against the 7 retention classes |
| 8 | `SUBCONTRACTOR` modelled, not populated | `FR-110` | Inspection: release 2 needs no schema change |

> **Constraints 2 and 6 are verified by negative test**, and that is deliberate. You cannot prove *"the change is always recorded"* by demonstrating a case where it was. You prove it by failing to find a path where it wasn't.

---

## 6. Prioritisation method

> `[Applied knowledge: Ch 18.4 MoSCoW]`

| Priority | Definition used on this project | Discipline |
|---|---|---|
| **Must** | **Release 1 is not deployable without it** — legal, registration, or a benefit line depends on it | Capped at **≤ 60% of release-1 effort** |
| **Should** | Painful to omit; there is a workaround for one release | — |
| **Could** | Desirable; omitted without a workaround being needed | — |
| **Won't** | **Explicitly out of release 1.** Recorded, not forgotten | Named with the release it returns in |

### 6.1 The rule that makes MoSCoW mean something

**Must is capped at 60% of release-1 effort.** Above that, "Must" is a synonym for "requirement" and the prioritisation has done no work.

Three questions decide a Must:

1. Is RCS in breach of its registration conditions without it?
2. Does a `BEN-xx` line in the approved Business Case fail without it?
3. Does a design constraint go unmet without it?

**Any yes → Must. No yes → not a Must, whoever is asking.**

---

## 7. Validation method

> `[Applied knowledge: Ch 19.2]`

| | |
|---|---|
| **Verification** | Is the requirement well-formed — testable, unambiguous, traceable, non-conflicting? → BA, by inspection |
| **Validation** | Is it the *right* requirement? → **the role that will live with it** |

| Role | Validates | Session |
|---|---|---|
| UR-01 / UR-02 support workers | `EP-03` field capture | **Hands-on walkthrough, not a document review** |
| UR-03 coordinators | `EP-01`, `EP-02` | Walkthrough |
| UR-05 finance | `EP-04`, `EP-05` | Walkthrough plus rule-by-rule confirmation |
| UR-06 compliance | `EP-05`, `EP-08`, retention | Document review plus sign-off |
| UR-07 participants | `EP-06` notification wording | **Advisory Group — the `05-00` commitment** |
| ST-12 | NFRs, interfaces, migration | Document review |

> **Support workers validate by doing, not by reading.** `02-05` found the most experienced worker defended paper on speed grounds, and `02-07` found 34.6% had no confidence a report registered. Neither view would survive a document walkthrough — a person asked to approve a requirements table will approve it.
>
> This is also the second of the four commitments made in `05-00` §6, and it is being kept.

---

## 8. Change control after baseline

| Change size | Authority | Route |
|---|---|---|
| Clarification, no scope change | BA | Version `v1.x`, logged, no CR |
| **Scope change ≤ AUD 25,000 or ≤ 4 weeks** | **Project Board** | `CR-xx` with impact analysis |
| Above that threshold | **RCS Board** | `CR-xx` plus a Business Case addendum |

> The AUD 25,000 / 4-week delegation was set at `00-02` §3 in week 1, before anybody needed it. **That is why `CR-01` took one meeting rather than a renegotiation** — the authority existed before the question arose.

---

## 9. Phase 6 deliverables

| # | Deliverable | Content |
|---|---|---|
| `06-02` | Requirements Analysis and Rule Validation | The 14 `TR` rules validated; conflicts resolved; what was rejected |
| `06-03` | Business Requirements Catalogue | `BR-01` to `BR-18` |
| `06-04` | Functional Requirements Catalogue | `FR-001` to `FR-118` |
| `06-05` | Non-Functional Requirements Catalogue | `NFR-01` to `NFR-18` |
| `06-06` | Business Rules Catalogue | `RULE-01` to `RULE-16`, versioned and owned |
| `06-07` | Epics and User Stories | `EP-01` to `EP-09`, `US-001` to `US-096` |
| `06-08` | MoSCoW Prioritisation and Release Plan | Four sprints, effort-weighted |
| `06-09` | Requirements Traceability Matrix | Both directions, with the coverage holes named |
| `06-10` | Requirements Validation Record | Six walkthroughs, defects found, sign-offs |
| `06-11` | **Requirements Baseline — gate G3 pack** | What is being approved, and what remains open |

---

## 10. Definition of Done for Phase 6

*From `00-06`.*

| Criterion | How it will be evidenced |
|---|---|
| Every requirement traced to a business objective **and** a use case | `06-09` — bidirectional, with holes named |
| Every requirement testable | `06-10` — verification method on each |
| MoSCoW applied with Must ≤ 60% of release-1 effort | `06-08` |
| The 14 tacit rules validated or explicitly carried as unverified | `06-02`, `06-06` |
| Each affected role has validated its own requirements | `06-10` — six sessions |
| Baseline approved at gate G3 | `06-11` |
| **All eight design constraints are named acceptance criteria** | §5 above, verified in `06-09` |
