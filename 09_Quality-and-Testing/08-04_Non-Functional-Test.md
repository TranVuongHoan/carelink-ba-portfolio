# 08-04 — NON-FUNCTIONAL TEST REPORT

`Project-CareLink_08-04_Non-Functional-Test_v1.0`
**Executed:** 11–22 January 2027 · **Environment:** UAT, masked production copy at full volume
**Technical sign-off:** ST-12 Michael Chen

> `[Applied knowledge: Ch 16.2 Making a non-functional requirement measurable · Ch 26.6 Performance and volume testing · Ch 16.4 Security and privacy verification · Ch 25.2 Measuring usability]`

---

## 1. Why these were tested at full volume

**400 participants, 78,000 shifts, 48,000 claim lines, 118 workers, 284 credentials — a masked copy of production.**

> `05-07` §6 required it and `08-01` §4 repeated it. The reason is specific: **the behaviours that matter only exist at volume.** The 500-line boundary, the 920-line batch, the 11,007-record gap, the 218 migrated conflicts. A non-functional test on 50 synthetic participants measures a database that is not the one going live.

---

## 2. Results — all 20 NFRs

Six were verified at Sprint 2 exit *(`07-04` §2)* and are re-confirmed here at volume. Fourteen are verified for the first time.

### Performance

| NFR | Requirement | Measured | Verdict |
|---|---|---|---|
| **NFR-01** | Confirm ≤ **1.5 s** from the local write | **0.5 s median · 0.9 s worst** · 60 trials, Moto G 2022 | ✅ **Pass** |
| **NFR-03** | Roster screen ≤ **3 s** at 400 participants, 1,500 weekly shifts | **1.8 s median · 2.6 s worst** | ✅ Pass |
| **NFR-04** | Claim batch of **920 lines** validates ≤ **5 min** | **11 min 20 s first run** → **3 min 10 s after fix** | ⚠️ **Pass after remediation — §3** |
| **NFR-05** | Credential and availability check on reallocation ≤ **1 s** | **0.6 s median · 0.9 s worst** | ✅ Pass |

### Capacity

| NFR | Requirement | Measured | Verdict |
|---|---|---|---|
| **NFR-06** | 78,000 shifts · 48,000 lines · 400 participants · 180 staff per year, **sized for 3×** | Loaded to **3× — 234,000 shifts, 144,000 lines.** Roster 2.9 s, batch validation 4 min 05 s | ✅ **Pass at 3×** |

### Availability and offline

| NFR | Requirement | Measured | Verdict |
|---|---|---|---|
| **NFR-02** | Android 11+, iOS 15+, screen ≥ 5.0" | **11 device models**, 3 of them workers' own | ✅ Pass |
| **NFR-07** | Core available **99.5%** of business hours | **Cannot be verified before go-live.** Measured in hypercare | ⏳ **Deferred — §5** |
| **NFR-08** | **Capture independent of the back end** | Back end offline **8 hours, 6 shifts captured, 0 lost** | ✅ **Pass** |
| **NFR-09** | 7 days of cached reference data | Verified after a 9-day disconnection | ✅ Pass |
| **NFR-10** | RPO 15 min · RTO 4 h for core | **Restore test: RPO 9 min · RTO 2 h 40 min** | ✅ Pass |
| **NFR-20** | ≤ **35%** battery over an 11-hour round | **22% median · 29% worst** · repeat field test | ✅ Pass |

### Security and privacy

| NFR | Requirement | Measured | Verdict |
|---|---|---|---|
| **NFR-11** | Encrypted in transit and at rest | Inspection + **external penetration test** — §4 | ✅ Pass |
| **NFR-12** | Device data encrypted, ≤ 7 days retained | Forensic test on a wiped handset | ✅ Pass |
| **NFR-13** | **Audit log append-only, not deletable by any role** | **Negative test incl. ST-12's own account and direct database access** | ✅ **Pass** |
| **NFR-14** | Access by role; no account over-permissioned | **Full role-matrix inspection — 1 finding, §4.1** | ⚠️ **Pass after remediation** |

### Usability and accessibility

| NFR | Requirement | Measured | Verdict |
|---|---|---|---|
| **NFR-15** | First unassisted capture after ≤ **20 min** training | **14 of 18 passed (77.8%)** | ⚠️ **Conditional — §6** |
| **NFR-16** | **WCAG 2.2 AA** | Automated scan + manual audit — **6 findings, 6 fixed** | ✅ Pass |
| **NFR-17** | Notification content at **Year 8** reading level | Flesch–Kincaid **7.4 · 7.1 · 6.8** for the three templates | ✅ Pass |

### Maintainability

| NFR | Requirement | Measured | Verdict |
|---|---|---|---|
| **NFR-18** | Rule or interface format change **with no software deployment** | **Rule: ✅ ST-08 unaided, 11 min.** **Interface structural change: ❌** | ⚠️ **Partial — §7** |
| **NFR-19** | Credential check performed on every allocation | 1,500-allocation run; **100% checked** | ✅ Pass |

**Summary: 16 pass · 3 conditional or partial · 1 deferred to hypercare.**

---

## 3. NFR-04 — the batch validation that was 2.3× too slow

| | |
|---|---|
| First run | **11 min 20 s** for 920 lines against a 5-minute requirement |
| Cause | The rules engine re-read `PLAN_LINE_ITEM` and `CREDENTIAL` **per line** rather than per batch — 920 lines × 16 rules × repeated lookups |
| Fix | Reference data loaded once per batch; rule evaluation unchanged | 
| After fix | **3 min 10 s** · at 3× volume **4 min 05 s** |
| Severity | **2** — a Must requirement unusable, with a workaround *(run the batch earlier)* |

> **Caught only at volume.** At 50 lines it ran in 11 seconds and nobody would have looked. **The requirement specified 920 lines because that is the production weekly volume**, and `06-05` §1's rule — *every NFR states a number and the condition under which it is measured* — is what made the test unambiguous.
>
> A requirement reading *"the system shall validate claims quickly"* would have passed at 11 minutes.

---

## 4. Security — external penetration test

| | |
|---|---|
| Conducted by | Independent third party, commissioned by ST-12 |
| Scope | Web application, mobile client, the eight interfaces, offline store |
| **Findings** | **1 Medium · 4 Low · 6 Informational** |
| All remediated | ✅ by 21 January · **retest clean** |

### 4.1 The Medium finding, and why it is in this report

> **A coordinator account could read participant records outside its own region through a direct API call**, although the user interface correctly restricted it to read-only within region.

| | |
|---|---|
| Related requirement | `FR-104` — access by role, **no account holding more than its role requires** |
| **Where it came from** | **`07-03` §3.1 escalation 3.** A developer asked whether a coordinator may see a participant outside their region. ST-08 decided **read yes, edit no**, because coverage sometimes crosses regions |
| What went wrong | The decision was implemented **in the interface** and the API was left open, because the API had been written before the escalation |
| Fixed | Region scoping enforced at the service layer, 20 January. **Negative condition added** |

> **An access decision made correctly, recorded correctly, and implemented in one of the two places it had to be.** The escalation log *(`07-03` §3.1)* shows the decision; the pen test shows where it did not reach.
>
> `08-03` §7 found that all three Severity 1 defects were **relationship defects** — two things each correct alone. This is a fourth: **a rule in the UI and the same rule absent from the API.**

---

## 5. NFR-07 — deferred, honestly

**99.5% availability of core services in business hours, measured monthly.**

| | |
|---|---|
| Can it be tested before go-live? | **No.** Availability is a measurement over operating time |
| What was done instead | Restore test *(NFR-10)*, failover rehearsal, monitoring verified as configured and alerting |
| Measured | **First full month of hypercare — February 2027** |
| Reported at | **Gate G6, Phase 9** |
| Risk if it fails | Should-priority. A workaround exists for one release |

> **Recorded as deferred rather than marked pass.** A monitoring dashboard that is correctly configured is not an availability measurement, and ticking NFR-07 on the strength of configuration is the kind of thing that makes a test report look complete and mean less.

---

## 6. NFR-15 at scale — 18 workers, 14 passed

`07-04` §4 measured 6 of 8. This is the full pre-go-live cohort.

| | |
|---|---|
| Tested | **18 support workers**, 11 Metro and 7 Regional, **none involved in design** |
| Passed unassisted inside 20 minutes | **14 — 77.8%** · median **9 min 40 s** |
| **Failed** | **4** |

| The four failures | |
|---|---|
| 2 | Navigation, not capture — **both passed after SCR-01's change** was explained |
| 2 | Limited smartphone use. **Completed with a second person present; not alone inside 20 minutes** |

| | |
|---|---|
| Extrapolated | **~26 of 118 workers will need support beyond the training budget's assumption** |
| **`RSK-22`** | **held at 9.** Measured on 18 rather than 8, which narrows it rather than reduces it |
| Response | **ST-03's buddy scheme, funded within CST-08.** `08-08` §5 reports it **as a result, not a plan** — gate G4 condition 3 |
| Not changed | The 20-minute target, and the two-tap design. **Fourteen people learned it in under ten minutes** |

---

## 7. NFR-18 — the partial pass, restated

| Half | Result |
|---|---|
| **Business rule change with no deployment** | ✅ **ST-08, unaided, 11 minutes** *(`07-05` §5)*. Re-verified here with a second rule |
| **Interface structural format change** | ❌ **Still requires the partner** |

> `07-09` §7.1 found that `FR-088` delivered field positions, lengths and the line limit as configuration — **not new fields, changed record types or a different layout.** `CR-05` would have delivered the rest at AUD 9,800 and was declined against AUD 1,827 of headroom.
>
> **`RSK-17` sits at 7**, re-scored upward at gate G4 after it had been reported at 4 on the strength of the rule-change demonstration. **The two halves of one requirement were bundled, and only one of them is true.**

---

## 8. One thing worth recording

Twenty non-functional requirements, and **three of the four that did not pass cleanly failed for the same reason: they were measured against a number.**

| NFR | Would have passed if the requirement had said… |
|---|---|
| **NFR-04** | *"validates claims quickly"* — it ran in 11 seconds on 50 lines |
| **NFR-15** | *"is easy to learn"* — 14 of 18 people learned it in ten minutes |
| **NFR-20** | *"has acceptable battery use"* — nobody's phone died in the office |

> `06-05` §1 set one rule: **every NFR states a number and the condition under which it is measured.** `05-08` §5.3 rejected eight AI-suggested NFRs for failing it.
>
> That rule is the reason these three were caught. A non-functional requirement without a number is not a weak requirement — **it is a requirement that cannot fail**, and one that cannot fail cannot protect anything.
