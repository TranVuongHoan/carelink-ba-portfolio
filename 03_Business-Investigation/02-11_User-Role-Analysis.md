# 02-11 — USER ROLE ANALYSIS

`Project-CareLink_02-11_User-Role-Analysis_v1.0`
**Date:** 3 April 2026 · **Resolves:** IQ-12 · **Feeds:** `05-04` Use Case Diagram, `06-03` Epics and User Stories, `07-07` canvas app design

> `[Applied knowledge: Ch 8.1 User role analysis · Ch 8.2 User stories · Ch 8.3 The RACI matrix · Ch 19.1 What a user story is · Ch 19.3 Who writes user stories]`

---

## 1. A user role is not a job title

This distinction is the whole value of the deliverable, and it is where most requirements work goes wrong.

ST-04, ST-05 and ST-06 share one job title — Rostering Coordinator. They perform the same tasks, in the same sequence, with the same authority. They are **one user role**.

Daniel Moss and the Regional workers share one job title too — Support Worker. But the evidence says they are **two roles**:

| Evidence | Metro support worker | Regional support worker | Source |
|---|---|---|---|
| Capable device | 93.8% | **70.8%** | FND-26 |
| Loses signal often or almost always | 10.0% | **54.2%** | FND-27 |
| Coordinator admin burden serving them | 10.5 hrs/week | **13.3 hrs/week** | FND-03 |
| Over-representation in the >5-day latency tail | baseline | **2.5×** | FND-05 |

> Two groups with the same title, the same training and the same duties, whose **operating conditions differ enough that a solution working for one will fail for the other.** Splitting them here is what causes the offline requirement to be written as a Must at Phase 6 rather than appearing as a defect at Phase 8.

**Rule applied throughout:** roles are separated when their *tasks*, *environment*, *authority* or *constraints* differ materially — not when their job titles do.

---

## 2. Role register

| ID | Role | Population | Derived from |
|---|---|---|---|
| **UR-01** | Support Worker — Metro | ~89 | FND-19, FND-20, FND-22, focus group, survey |
| **UR-02** | Support Worker — Regional | ~31 | FND-03, FND-05, FND-26, FND-27, FG-5 |
| **UR-03** | Rostering Coordinator | 3 | FND-01, FND-02, FND-11, FND-33, activity sampling |
| **UR-04** | Service Delivery Manager | 1 | FND-12, interview I-03 |
| **UR-05** | Billing Officer | 1 *(+1 to be trained, RSK-16)* | FND-06, FND-07, FND-08, protocol analysis |
| **UR-06** | Quality and Compliance Lead | 1 | FND-14, interview I-04 |
| **UR-07** | Participant or Family Member | ~400 households | FND-15, FND-16, interview I-08 |
| **UR-08** | System Administrator | 1 | FND-13, interview I-05, RSK-08 |
| **UR-09** | Subcontractor Worker | ~18 across 4 firms | RSK-13 — **release 2, defined for completeness only** |

---

## 3. Role profiles

### UR-01 — Support Worker (Metro)

| Attribute | Detail |
|---|---|
| **Goal** | Deliver the shift well, and spend as little time as possible on anything that is not care |
| **Population** | ~89 |
| **Environment** | Participant homes and community settings; often standing, often holding something, frequently interrupted |
| **Device** | Personal smartphone; 93.8% capable. 18.3% unwilling to use a personal device even with data covered *(FND-25, `02-07` §4.5)* |
| **Connectivity** | Reliable in 90% of locations |
| **Frequency of use** | 6–10 shifts per week; interaction required at the start and end of every shift |
| **Digital capability** | Observed 83.3% unaided task completion. **Self-reported confidence 2.4/5 understates it** *(FND-28)* |
| **Dominant constraint** | **Must be faster than a pen at the moment of use** *(FND-22)* |
| **Key tasks** | See today's shifts · see participant access and preference information · confirm arrival and departure · record what was delivered · record a progress note · report a change or incident |
| **What they need that they do not have** | Current information rather than information printed at roster time *(FND-18, FND-31)* · confirmation that what they reported was registered *(FND-31 — 34.6% have no confidence)* · recording that happens during the shift, not after it *(FND-19)* |
| **What they fear** | Making an irreversible mistake in a work system — **consequence anxiety, not capability gap** *(FND-28)* · being timed *(26.9%)*, though 31.7% see a timestamp as protective *(FND-32)* |
| **Design implications** | Under 30 seconds to record a shift · undo and clear error recovery · visible saved state · no mandatory app install · no data stored on the personal device |

### UR-02 — Support Worker (Regional)

> Inherits everything from UR-01. Only the differences are listed, because repeating the shared profile would hide what matters.

| Attribute | Difference from UR-01 |
|---|---|
| **Population** | ~31 |
| **Device** | **70.8% capable — below the 75% floor.** ~7 workers require funded provision *(FND-26)* |
| **Connectivity** | **54.2% lose signal often or almost always.** But only 20.8% near-constantly — gaps are intermittent and predictable *(FND-27)* |
| **Environment** | Long travel between participants; may be out of contact for hours |
| **Dominant constraint** | **Capture must work with no signal and synchronise automatically when signal returns, with no action required from the worker** *(FND-24, FND-27)* |
| **Additional need** | Shift information must be available offline for the whole day, not fetched on demand |
| **Design implications** | Offline capture as a **Must** at Phase 6, not a Should · automatic retry with no user action · visible sync state so the worker knows what has and has not reached the office · device provision costed in the Business Case |

> **Why UR-02 exists as a separate role.** Had Regional been treated as an attribute of UR-01, the offline requirement would have been written as "should work offline where possible" — which is how a Should-have becomes a Phase 8 defect affecting 31 people who already carry the heaviest burden.

### UR-03 — Rostering Coordinator

| Attribute | Detail |
|---|---|
| **Goal** | Every shift covered by a suitable worker, with the least possible chasing |
| **Population** | 3 |
| **Environment** | Desk-based, three regional offices, high interruption rate |
| **Device** | Desktop plus work mobile |
| **Frequency of use** | Continuous through the working day |
| **Digital capability** | High — advanced spreadsheet users |
| **Current burden** | **11.40 hrs/week non-value-adding** *(FND-01)* plus **~1,014 hrs/year across the three reading information aloud** *(FND-33)* |
| **Key tasks** | Build the weekly roster · reallocate when a shift falls through · answer worker queries · chase missing records · maintain the spreadsheet · produce reports |
| **What they need that they do not have** | A roster that stays true after Wednesday *(FND-11)* · workers who can see their own information without telephoning *(FND-21, FND-30)* · changes captured once, at the moment they are agreed |
| **Authority** | Allocates shifts; cannot approve budget-affecting decisions |
| **Design implications** | Reallocation in a few clicks, not a call cycle · change entered once and visible immediately to the worker · **this role's benefit comes mostly from what other roles can now do themselves** |

### UR-04 — Service Delivery Manager

| Attribute | Detail |
|---|---|
| **Goal** | Know what is happening across three regions in time to act on it |
| **Population** | 1 |
| **Current constraint** | Plan budget data arrives a mean of **28 days** after the service, maximum 42 *(FND-12)* |
| **Key tasks** | Monitor plan budget consumption · monitor service quality · approve exceptions · respond to escalations |
| **What they need that they do not have** | Budget consumption visible while it is still manageable rather than after write-off *(FND-12 — AUD 47,000 lost in FY2026)* · an exception view rather than a monthly report |
| **Authority** | Approves budget-affecting exceptions; co-signs claims over the weekly participant threshold *(TR-05)* |
| **Design implications** | Alerting on thresholds, not periodic reporting · a view that opens on what needs attention, not on everything |

### UR-05 — Billing Officer

| Attribute | Detail |
|---|---|
| **Goal** | Submit a clean claim batch that is accepted first time |
| **Population** | 1, plus a second to be trained under RSK-16 |
| **Current burden** | **4h 50m per weekly batch across 23 steps and 7 systems** *(FND-06, FND-10)* |
| **Key tasks** | Assemble the batch · apply 14 rules *(`02-03` §4)* · validate · obtain co-signature · submit · process rejections |
| **What they need that they do not have** | The 14 rules applied automatically rather than from memory *(FND-08 — 85.1% of rejections)* · validation before submission rather than rejection after it · **a reconciliation of lines submitted against lines acknowledged** *(FND-09 — silent truncation)* |
| **Authority** | Submits claims; cannot approve above the participant weekly threshold |
| **Design implications** | Rules configurable without a developer *(RSK-03, parking lot P4)* · pre-submission validation · mandatory submit-acknowledge reconciliation · **no private workbooks** |

### UR-06 — Quality and Compliance Lead

| Attribute | Detail |
|---|---|
| **Goal** | Be able to produce evidence on demand, not reconstruct it under audit pressure |
| **Population** | 1 |
| **Current burden** | **68 hours across 6 locations, 4 of them paper**, for one evidence request *(FND-14)* |
| **Key tasks** | Monitor credential currency · assemble audit evidence · manage incidents and corrective action · maintain registers |
| **What they need that they do not have** | Contemporaneous, tamper-evident proof of who delivered which service *(FND-14 item 7 — the current proof is a spreadsheet FND-11 shows to be unreliable)* · credential expiry alerting rather than spreadsheet lookup |
| **Authority** | Can hold a claim; can raise a non-conformance; co-signs test and UAT exit |
| **Design implications** | Evidence as a by-product of normal operation, not a retrieval exercise · immutable record of who recorded what and when · seven-year retention designed in from Phase 4 *(RSK-09)* |

### UR-07 — Participant or Family Member

| Attribute | Detail |
|---|---|
| **Goal** | Know what is happening with their own support, and reach a person when something is wrong |
| **Population** | ~400 households |
| **Device and capability** | Unknown and highly variable — **not surveyed.** See §5 |
| **Current behaviour** | 310 calls per month in six repeat types, 40.3% of all inbound *(FND-15)* |
| **Key tasks** | Find out who is coming and when · find out who is replacing a regular worker · check remaining plan budget · change or cancel a booking · confirm a service happened · raise a concern |
| **What they need that they do not have** | Four of their six most common questions answered without telephoning *(FND-15 — these are visibility failures, not service failures)* |
| **Hard constraint** | **A human must be reachable at every point.** Support for self-service is conditional on this *(FND-16)* — *"if it means I can't get a person when something's actually wrong, absolutely not"* |
| **Design implications** | Self-service for lookup only, never for exception handling · a visible route to a person at every step — becomes a `RULE` at Phase 6 · no assumption about device or digital capability |

### UR-08 — System Administrator

| Attribute | Detail |
|---|---|
| **Goal** | Keep the platform running without it consuming the entire IT capacity |
| **Population** | 1 — **and CON-07 caps this at 1.0 FTE** |
| **Key tasks** | Manage users and permissions · maintain configuration · monitor data quality · support users |
| **Hard constraint** | **RSK-08** — 1.0 FTE cannot operate a complex platform. Configuration complexity is a design constraint, not an implementation detail |
| **Open question from the workshop** | *"Who fixes it when it's wrong? Right now I ring Tom. Who do I ring then?"* — asked by a support worker, parking lot P3 |
| **Design implications** | Configuration by business users where safe · two business super-users as tier-one support *(ST-04, ST-05)* · no component requiring developer intervention for routine change |

### UR-09 — Subcontractor Worker *(release 2)*

Defined for completeness and deliberately out of scope for release 1, per RSK-13. ~18 workers across four firms, outside RCS identity management, delivering services that must still appear in the record. Carrying the role definition now prevents the data model at Phase 4 from being built in a way that cannot accommodate them later.

---

## 4. Role and task matrix

| Task | UR-01 | UR-02 | UR-03 | UR-04 | UR-05 | UR-06 | UR-07 | UR-08 |
|---|---|---|---|---|---|---|---|---|
| View own upcoming shifts | ● | ● | | | | | ○ | |
| View participant access and preference information | ● | ● | ● | ○ | | ○ | | |
| Record shift start and end | ● | ● | | | | | | |
| Record a progress note | ● | ● | | | | ○ | | |
| Report a change, cancellation or incident | ● | ● | ● | ○ | | ● | ● | |
| Build and publish the roster | | | ● | ○ | | | | |
| Reallocate a shift | | | ● | ○ | | | | |
| View plan budget consumption | | | ○ | ● | ○ | | ● | |
| Assemble and validate a claim batch | | | | ○ | ● | | | |
| Approve a claim above threshold | | | | ● | | | | |
| Hold a claim pending incident closure | | | | ○ | ○ | ● | | |
| Retrieve audit evidence | | | | ○ | | ● | | |
| Monitor credential currency | | | ○ | ○ | | ● | | |
| Check who is attending and when | | | | | | | ● | |
| Manage users and permissions | | | | | | | | ● |
| Configure business rules | | | | ○ | ○ | ● | | ● |

● primary user · ○ secondary or read-only

### 4.1 What the matrix shows

| Observation | Consequence |
|---|---|
| **UR-01 and UR-02 have identical task sets** | Confirms they are the same role functionally. They are separated purely by operating constraint — which means **one interface serving two constraint profiles**, not two interfaces |
| **UR-07 appears in only three rows, two of them read-only** | The participant-facing scope is genuinely small. It can be delivered last without blocking anything — consistent with the Sprint 4 sequencing in `01-04` §5 |
| **"Configure business rules" has three roles and no clear primary** | This is parking lot item P4 unresolved. **Flagged for Phase 6: rule ownership must be decided before the rules are built.** RSK-03 depends on it |
| **UR-03's row is thin relative to its 11.4 hrs/week burden** | Confirms FND-33's logic — the coordinator's benefit comes mostly from tasks moving to UR-01, UR-02 and UR-07, not from new coordinator features |

---

## 5. Gaps and limitations

| Gap | Why it matters | Action |
|---|---|---|
| **UR-07 was never surveyed** | The entire participant profile derives from one Advisory Group representative and coded call logs. We have no measure of device capability, digital access or language needs across 400 households | **Raised at the workshop by ST-10** *(`02-08` §6.5)*, and accepted. Advisory Group session scheduled before Phase 5. **UR-07 requirements must not be baselined at Phase 6 until this is done** |
| **UR-08 is a population of one** | Every statement about this role comes from one interview with ST-12 | Accepted. It is the true population |
| **UR-05 is a population of one, and is the subject of the protocol analysis** | The role profile and the process documentation share a single source | RSK-16 mitigation — training a second officer — also validates this profile |
| **UR-09 is defined without any contact with subcontractors** | Release 2 scope, defined from RCS's side only | Acceptable for a data model constraint; **not** acceptable as a requirements basis later |
| **Regional population estimates assume current distribution** | ~31 workers; the figure moves with recruitment | Treat as indicative, re-check at Phase 9 |

---

## 6. Candidate user stories

> `[Applied knowledge: Ch 8.2, Ch 19.1, Ch 19.3]`
> These are **seeds**, written at Phase 2 to capture intent while the investigation is fresh. They are not requirements. They carry no acceptance criteria, no INVEST check and no MoSCoW rating — all of which are Phase 6 work. They exist so that the voice captured here is not lost in translation.

| Role | Candidate story | Traces to |
|---|---|---|
| UR-01 | As a support worker, I want to record the shift while I am still with the participant, so that I do not have to write it up from memory later | FND-19, RC-02 |
| UR-02 | As a Regional support worker, I want my records to save and send themselves when signal returns, so that I never have to remember to retry | FND-24, FND-27, RC-02 |
| UR-01 | As a support worker, I want to see the current access and preference information for a participant, so that I am not working from a sheet printed last week | FND-18, FND-31, RC-04 |
| UR-01 | As a support worker, I want to see that a change I reported was received, so that I am not left wondering | FND-31, RC-01 |
| UR-03 | As a coordinator, I want workers to see their own shift information, so that I stop reading spreadsheets aloud | FND-02, FND-33, RC-04 |
| UR-03 | As a coordinator, I want a change entered once to be visible to everyone immediately, so that the roster stays true after Wednesday | FND-11, RC-01 |
| UR-04 | As the service delivery manager, I want to be alerted when a participant's plan budget passes a threshold, so that I can manage it rather than write it off | FND-12, RC-04 |
| UR-05 | As the billing officer, I want the claim rules applied and checked before submission, so that errors are caught before the funding body catches them | FND-08, RC-03 |
| UR-05 | As the billing officer, I want every batch reconciled between lines sent and lines acknowledged, so that nothing is lost silently | FND-09, RC-03 |
| UR-06 | As the compliance lead, I want evidence of who delivered which service to exist as a by-product of normal work, so that I am not reconstructing it under audit pressure | FND-14, RC-01, RC-02 |
| UR-07 | As a family member, I want to see who is coming and when, so that I do not have to telephone to find out | FND-15, RC-04 |
| UR-07 | As a family member, I want to reach a person whenever something is actually wrong, so that self-service never becomes a barrier | FND-16 |
| UR-08 | As the system administrator, I want routine configuration changes to be made without a developer, so that one FTE can actually run this | RSK-08, CON-07 |
