# 09-06 — HANDOVER AND OPERATIONAL OWNERSHIP

`Project-CareLink_09-06_Handover-and-Operational-Ownership_v1.0`
**Handover date:** Friday 30 April 2027 · **From:** project team (BA, partner) · **To:** RCS line management · **Accepted by:** ST-03, ST-12, ST-08, ST-09

> `[Applied knowledge: Ch 29.2 Go-live plan and the BA's role · Ch 23.7 Maintenance under ISO 14764 and SLA · Ch 29.4 Traceability matrix · Ch 18.4 Change register and change log · Ch 22.4 RAID log · Ch 26.6 Registers for measurement and monitoring]`

---

## 1. The test of a handover

`RC-03` — *revenue rules held as tacit individual knowledge* — was the root cause that cost RCS the most. **A project that closes by leaving its own knowledge in the analyst's head would have reproduced it, one level up.**

| Question | Evidence it can be answered *without the BA* |
|---|---|
| Can ST-12 rerun the benefits measurement? | **Done unaided, 21 April.** KPI-04 week 11 read: **3 h 10 min**, result matched the BA's to the decimal |
| Can ST-08 change a rule? | **Done unaided, 11 minutes** *(`07-13`)*, and again on 6 April for a threshold simulation |
| Can ST-09 explain a rejection from the exception list? | ✅ Since 19 Feb *(`DEF-046` fixed)* |
| Can ST-03 say **why** each of the 3 RCS-owned rules exists? | ✅ Written down — §5.2 |
| Can someone other than the BA explain what was descoped and why? | ✅ §6 |

---

## 2. What is handed over

| ID | Item | To | Location | Accepted |
|---|---|---|---|---|
| **HO-01** | **CareLink production service** — runbook, monitoring, backup and restore | ST-12 | Runbook v1.2 | 26 Feb |
| **HO-02** | **Business rule catalogue** — `RULE-01` – `RULE-16`, versions, sources | **ST-08** | `BUSINESS_RULE` + `06-06` | 26 Feb |
| **HO-03** | **`04-11` workbook and `04-12` method** — *frozen instrument* | ST-12 | Controlled library | **21 Apr** |
| **HO-04** | **Benefits plan** — `09-05` | ST-03 | — | 30 Apr |
| **HO-05** | **Traceability matrix** — `06-09` + test + defect + CR links | ST-12 | Controlled library | 30 Apr |
| **HO-06** | **Change register** — `CR-01` – `CR-06`, `CR-05` priced | ST-03 | Change register | 30 Apr |
| **HO-07** | **Defect backlog** — 17 open, all Sev 3–4 | ST-12 | Backlog | 26 Feb |
| **HO-08** | **Release 2 backlog** — `09-07` | ST-03 | Backlog | 30 Apr |
| **HO-09** | **Training pack and buddy roster** | **ST-05** *Amara Okafor* | Training library | 26 Feb |
| **HO-10** | **Retention schedule and access matrix** *(`RETENTION_CLASS` as re-signed 20 Jan; role matrix as re-signed 26 Feb)* | ST-08 | Data model + matrix | 26 Feb |
| **HO-11** | **Operational risk register** — 6 transferred risks | ST-03 | RAID log | 30 Apr |
| **HO-12** | **`ISS-04` / `ISS-10` correspondence** and repayment schedule | **ST-02** | Finance file | 30 Apr |
| **HO-13** | **Partner contract** — support to 31 January 2028 | ST-12 | Contract file | 30 Apr |
| **HO-14** | **Do-not-merge list** — the mother and daughter, and others | ST-04 *Tomas Nilsen* | `PARTICIPANT_MERGE` | 30 Apr |

---

## 3. Process ownership

| Process | To-Be | **Owner** | Measure it answers to |
|---|---|---|---|
| **PRC-01** Referral and intake | `05-01` §2 | **ST-04** *Tomas Nilsen* | KPI-13a/b |
| **PRC-02** Rostering and allocation | `05-01` §3 | **ST-03** *Fiona Grady* | KPI-07 *(reason split)*, KPI-01 |
| **PRC-04** Service recording | `05-01` §4 | **ST-03**, with **ST-05** for training | KPI-03, 04, 14 |
| **PRC-05** Claim preparation and submission | `05-01` §5 | **ST-09** *Colin Baptiste* | KPI-05, BEN-04 |
| Other 12 processes | `05-01` | **Unchanged from the As-Is owner** | — |

> **Every process owner is a line manager, not a project role.** `ST-03` is named against three processes and one KPI set on purpose: she is the single person who can trade between them, and the one KPI-07 needs.

---

## 4. The operating model

### 4.1 Support tiers

| Tier | Who | Scope | Response |
|---|---|---|---|
| **1** | **Buddies and the two super-users** *(trained in Sprint 3)* | "Where is…?" · "How do I…?" · credentials | Same shift |
| **2** | **ST-12** — **11 hrs/week, 0.3 FTE** | Triage, configuration, rule publishing support, monitoring | Sev 1: 1 hr · Sev 2: 4 hrs · Sev 3: 5 days |
| **3** | **Implementation partner** — to **31 Jan 2028** | Defects, platform change | Per agreement `CST-10` |

`08-01` §5 severity definitions are **unchanged** and are the SLA language. *Hypercare showed the first tier absorbs 89% of demand* — the model is sized to that, not to the 118 users.

### 4.2 Maintenance — ISO 14764 categories applied

| Category | Example already seen | Funded from |
|---|---|---|
| **Corrective** | `DEF-068`, `DEF-074` | Partner agreement |
| **Adaptive** | **1 July pricing update** *(`09-05` §10)*; funder interface change | **BAU** — rule config; interface change → `CR-05` trigger |
| **Perfective** | Sync indicator *(2 pts)*; navigation | **Release 2 backlog** |
| **Preventive** | Quarterly access review; **the relationship check — §4.3** | ST-12, ST-08 |

### 4.3 The standing agenda item

> **`09-01` §8** found that after 66 defects found by testing, the first two Severity 2s found by operating were *relationship defects*. It is therefore **a standing item at every change control meeting: *"What two things did this change touch that are each correct alone?"*** — `LL-05`.

### 4.4 Change control after the project

| Change | Approver | Rule |
|---|---|---|
| **Rule version** *(any `RULE`)* | **ST-08**; **+ ST-09 if it affects a claim** | **Simulate against 8 weeks of shifts first** *(`CR-03`)*; publish with an effective date |
| Configuration within the delivered design | **ST-12** with ST-03 | Logged in the change register |
| Anything touching **access, retention or the audit trail** | **ST-08** + ST-12 | **Role matrix and `RETENTION_CLASS` re-signed** — the `DEF-038` and `DEF-061` rule |
| New requirement ≤ AUD 25,000 and ≤ 4 weeks | **ST-01** | The delegation that governed the project **continues** |
| Above delegation | Board *(ST-13)* | |

> **Why the delegation stays:** it contained five CRs and declined one *(`09-03` §6.1)*. A control that worked under pressure does not need replacing on the day the pressure ends.

---

## 5. The knowledge that was only in the BA's head

`RC-03` again. **A handover that transferred systems and left the reasons behind would have reproduced the root cause one level up.**

### 5.1 The things only the BA knew — now written down

| # | The thing | Why it matters | Where it lives now |
|---|---|---|---|
| 1 | **Why the baseline was measured the way it was** — n = 420, who, when, which classification | Without it the KPI-01 sample cannot be repeated | `02-02`, `04-12` |
| 2 | **Why `ISS-05` was a boolean problem** | Anyone adding a rule field will repeat it | `LL-07`, `FND-81` |
| 3 | **Why 4 requirements were descoped, and in what order** | The next scope conversation begins from the order, not the list | §6 |
| 4 | **That "KPI-13" meant three things** | A reader of the old gate packs will be misled | `09-05` §4 |
| 5 | **Why one proposed merge was refused** | The next data steward will be tempted | **HO-14** — mother/daughter, with the reason |
| 6 | **Why the reconciliation test uses a 920-line batch and a 450-line one** | Batches ≤ 500 lines **do not split** — `DEF-004` | `TC-010`, `08-07` §2 |
| 7 | **That the KPI-04 dashboard and `04-11` once disagreed, and why** | If they disagree again, check the clock first | `DEF-068` |

### 5.2 The three RCS-owned rules — why they exist

*`FND-81` found three rules carrying `source_verified = false` because their source is RCS, not the funder. ST-08 recorded the basis for each on 26 February and the `source_authority` field now says which kind of "ours" it is.*

| Rule | What it requires | `source_authority` | **Why RCS holds it** | **Who may change it** |
|---|---|---|---|---|
| **`RULE-04` v1.2** | Credential currency for the service type | Funder requires currency; the **30-day advance flag** is `rcs_policy` | 30 days is the lead time to renew before `FR-019` would stop a shift | **ST-03 + ST-08** jointly |
| **`RULE-11` v1.1** | An open incident holds the affected claim line | `empirically_derived` — from **R08 rejections** | No published guidance; six years of rejections are the evidence | **ST-08 + ST-09**, re-tested against R08 |
| **`RULE-12` v1.1** | A progress note is mandatory on a completed service record | `empirically_derived` — RCS registration conditions imply it | No explicit funder claim rule | **ST-08 + ST-09**, re-tested against audit sampling |

> **A rule RCS owns is changed more carefully than one the funder owns**, because there is nobody to cite when a change is questioned. All three are simulated *(`CR-03`)* before any change.


---

## 6. What was descoped, and the order it would be restored in

`07-13` set the descope order at the point of maximum pressure. **The order is the information.**

| | |
|---|---|
| **Delivered** | **109 of 113** release-1 functional requirements |
| **Descoped at gate G4** | **4**, under the order agreed in advance — **no debate was needed** |
| **Not used** | **Item 6 of the order — `FR-017`, 8 points** — the last lever before the Business Case would have changed *(`07-13`)* |
| **Where they are** | Release 2 backlog, **`R2-04`** — `09-07` §7 |
| **Restoration rule** | **Reverse order of descoping.** Anything touching money, access or the audit trail goes through §4.4 |


---

## 7. The nine workers, and the 7 devices

| | |
|---|---|
| **The nine** *(`09-01` §6)* | Seven in two Regional services. **A conversation with each, by ST-03 and the Regional coordinator, by 28 May** — not a deadline |
| **The 15% without a capable phone** *(`ASM-03`)* | **7 devices bought.** Two assigned; **five in reserve** — the *"loan device"* process is **ST-12's**, not the worker's |
| **Paper timesheets** | **Withdrawn Wednesday 7 April** *(`09-08` §3, `DEC-08`)*. **A coordinator keying from a phone call or a photograph is the exception route** — logged, and counted in KPI-14a |

---

## 8. Data stewardship

| | Owner |
|---|---|
| **Participant master** | **ST-04** *(business)* · ST-12 *(technical)* |
| **Merge decisions and the do-not-merge list** | ST-04, **two-person rule** *(FND-79)* |
| **Retention classes `R1`–`R7`** | **ST-08** |
| **Access reviews** | **Quarterly** — ST-08 and ST-12, role matrix re-signed |
| **Data-subject requests** | ST-08 |
| **Use of CareLink data to assess an individual worker's productivity** | **Requires ST-01 sign-off, recorded** *(`RSK-04`'s kick-off commitment, now a standing rule)* |

> **The `RSK-04` commitment** — *"CareLink data will not be used to judge individual productivity"* — was made at kick-off. **It is the commitment most likely to be broken** by a well-meaning manager with a dashboard in month 9. It is written into the operating model so that breaking it takes a signature.

---

## 9. Operational readiness — closing checklist

| # | Check | Result |
|---|---|---|
| 1 | Backup and restore tested | ✅ **24 Feb** — RPO 11 min, RTO 2 h 05 |
| 2 | Monitoring and alerting | ✅ Availability **99.65%** *(Feb)* |
| 3 | **Platform changes on the RCS change calendar** | ✅ **After 17 Feb** — partner agreed |
| 4 | Runbook owned and current | ✅ Runbook v1.2 |
| 5 | **Licence and certificate renewal dates** in the change calendar | ✅ |
| 6 | Support model sized to measured demand | ✅ §4.1 |
| 7 | Partner dependency understood | 🟡 **`RSK-18` — support ends 31 Jan 2028.** Renewal or replacement decided by **31 Oct 2027** |
| 8 | **Single point of failure in IT** | 🟡 `CON-07` — **1.0 FTE.** Super-users and the partner cover; **ST-12 is still the only person who can do tier 2** |

> **Item 8 is not resolved by this handover.** It is carried to the `RSK-18` decision, and the honest statement is that *RCS has replaced a process that lived in one person's head with a system that is operated by one person.*

---

## 10. The BA's exit

| | |
|---|---|
| **What the BA stops doing** | Weekly KPI reads · triage · rule publishing · KPI-04 rerun |
| **What the BA does until 31 May 2027** | **Answers questions only** — logged in the change register, not performed |
| **What the BA hands over that is not a document** | **A list of the five places this solution is most likely to fail first** — §11 |

---

## 11. The five places it will fail first

| # | Where | Because | Early signal |
|---|---|---|---|
| 1 | **1 July pricing update** | Rule published late, or without simulation | R01–R05 rejection rate rises |
| 2 | **The Regional area** | Offline backlog, device loss, phones that cannot run it | KPI-14a Regional below 95% |
| 3 | **A coordinator override of `FR-019`** during a staffing crunch | Pressure on the credential control *(`DEF-029`)* | Override count in the audit log |
| 4 | **A merge** | Someone sees a "duplicate" and merges it | Participant count falls without a reason |
| 5 | **Interface to the funder changes** | `RSK-17`, `CR-05` declined | A run of rejections with the same new reason code |

> **Each has an owner in §3 or §4.4 and an early signal in `09-05` §8.** The handover is the document that says who is looking when the BA is not.
