# 07-11 — CHANGE REQUESTS RAISED IN BUILD

`Project-CareLink_07-11_Change-Requests_v1.0`
**Date:** 12 December 2026 · **Five change requests, Phase 5 to Phase 7**

> `[Applied knowledge: Ch 20.1 Change control · Ch 20.2 Impact analysis through traceability · Ch 15.5 Protecting a baseline without freezing a project]`

---

## 1. The register

| ID | Change | Type | Effort | Cost | Authority | Decision |
|---|---|---|---|---|---|---|
| **CR-01** | Outbound participant notification into release 1 | **Scope increase** | +29 pts | **+AUD 11,400** | Project Board | ✅ **Approved** 7 Jul |
| **CR-02** | Offline store as the primary write path for all capture | **Design change** | +13 pts | **Nil** | BA with ST-12, noted to Board | ✅ **Noted** 28 Sep |
| **CR-03** | Build rule simulation — platform does not support it | **Scope addition** | +21 pts | **+AUD 9,400** | Project Board | ✅ **Approved** 28 Sep |
| **CR-04** | Power banks for Regional workers | **Benefit protection** | +1.5 pts | **+AUD 1,480** | Project Board | ✅ **Approved** 6 Nov |
| **CR-05** | Interface structural configurability *(`FR-088` in full)* | Scope addition | +21 pts | **+AUD 9,800** | Project Board | ❌ **Declined** 11 Dec |

| | |
|---|---|
| Investment approved at gate G2 | **AUD 495,893** |
| Plus CR-01, CR-03, CR-04 | **AUD 518,173** |
| **Headroom remaining** | **AUD 1,827** |
| Baseline amendments **not** requiring a CR | 7 — §4 |

---

## 2. The two that changed the project

### 2.1 `CR-01` — the change that recovered a benefit

| | |
|---|---|
| Raised by | BA, after the `05-00` Advisory Group consultation |
| What | Service confirmation, plan balance and plan expiry warning as outbound notification. **Not the portal** |
| Cost | AUD 11,400, inside the AUD 24,107 descope headroom |
| **Why it was a change at all** | DEC-05 descoped the participant channel at gate G2. **BEN-05 (AUD 4,789/yr) was produced by that channel** and had nothing behind it from 28 May to 7 July |

> **The impact analysis took twenty minutes** because the traceability existed — objective BO-05, benefit BEN-05 recovered, no design constraint breached, five stories into Sprint 1, within the Board's delegation.
>
> **The framing given to the Board:** *the descope was correct and the thing descoped was the wrong thing.* Both statements are true. `05-00` found that the three information needs participants ranked highest are met by a text message, not a portal — so AUD 11,400 delivered what AUD 30,240 had been cut.

### 2.2 `CR-02` — a design change that made the solution better and the risk worse

| | |
|---|---|
| Raised by | **SP-01.** The platform cannot do a server round trip in 1.5 s on a 4-year-old handset |
| What | Local write first, background sync. **One capture path for everyone, no mode switch** |
| Cost | **Nil** — a smaller build than two paths |
| Benefit | `NFR-01` met at **0.5 s** against 1.5 · `NFR-08` satisfied structurally · a whole class of defect removed |
| **Cost that was not money** | **`FR-054`'s idempotency key now carries all 118 workers instead of 37** |

> `07-01` §7 raised **RSK-11 from desirable to mandatory** on the strength of this change. A good design decision tripled the consequence of a single requirement — and the response was four negative tests including a 10,000-record replay, not a reassurance.
>
> **This is what an impact analysis is for on a change that costs nothing.** A nil-cost change gets waved through, and `CR-02` was the most consequential change in the project.

---

## 3. `CR-05` — declined, and why that is recorded

| | |
|---|---|
| Raised by | BA, after `07-09` §7.1 found `FR-088` only partially delivered |
| What | Full structural configurability of the funder interface format — new fields, changed record types, different layouts, without a partner change |
| Cost | **AUD 9,800** against **AUD 1,827** of headroom |
| **Decision** | ❌ **Declined, 11 December** |
| Consequence | **`RSK-17` is at 4 for a parameter change and effectively unchanged for a structural one.** Re-scored — `07-13` §6 |
| Carried to | **Release 2 planning**, as a named item with a price |

> **The decline is correct and it should be uncomfortable.** `03-04` concluded that the contingency does not cover the two risks that matter and that no reserve would; `RSK-17` is one of those two. The project is going live with a known partial mitigation on a risk the Business Case identified as material, because there is AUD 1,827 left.
>
> **What makes this a managed position rather than a failure is that it is written down with a price on it.** Release 2 planning starts from *"structural interface configurability, AUD 9,800, declined in December 2026 for lack of headroom"* rather than from a risk register entry nobody can price.

---

## 4. Seven amendments that did **not** require a change request

> `06-01` §8: *"Clarification, no scope change → version `v1.x`, logged, no CR."* Applying that consistently is what keeps change control usable — a process that treats every correction as a CR gets bypassed.

| Amendment | Why no CR |
|---|---|
| **`NFR-01`** reworded — confirmation measured from the local write | **Clarification of intent.** FND-22 is about how long the worker waits, not when the server knows |
| **`FR-075`** v1.2 — count immediate, lines within 15 business days | **Degradation disclosed under gate G3 condition 5**, which pre-authorised exactly this |
| **`FR-051a`** reversible completion, 15 min | From V1 validation. Within baseline effort |
| **`FR-053a`** offline-cancellation conflict to a human | From V1 validation — a gap, not a change |
| **`FR-108a`** participant's own record on request | **Statutory. ST-08 raised it; it does not wait for a card sort** |
| **`FR-010a`** backdated plan recomputation | Gap found by a developer in Sprint 1 |
| **`NFR-20`** battery consumption ceiling | **`FND-78`.** A new NFR protecting an existing benefit, not new scope |

> **`FR-108a` is the judgement call.** A participant's right to see what is held about them is arguably new scope, and it was accepted inside the baseline because it uses `FR-108`'s existing retrieval mechanism — the same query, a different requester.
>
> Had it needed its own build it would have been a CR. **The test applied was "does this need new capability?", not "did anybody ask for it before?"**

---

## 5. What the change register shows about the project

| | |
|---|---|
| Change requests raised | **5** |
| Approved | 3 · **AUD 22,280 total** |
| Noted at nil cost | 1 |
| **Declined** | **1, with a price** |
| Scope **increases** | 2 — `CR-01`, `CR-03` |
| Scope **reductions** | **5 requirements, 13 points** — the descope order, no CR required |
| Schedule changes | **None.** Go-live held at W44 throughout |

### 5.1 Why there were so few

Three reasons, and the first is the only transferable one.

1. **The AUD 25,000 / 4-week delegation was set in week 1** *(`00-02` §3)*, before anybody needed it. Every CR here except `CR-05` fell inside it, so each took one meeting rather than a renegotiation.
2. **The descope order was agreed in `06-08` §6 before it was needed.** When Sprint 1 came in 19% under plan, the reduction took eleven minutes and cost five Coulds — none of which required a CR, because reducing scope within an approved baseline is a delivery decision.
3. **Three of the five CRs came out of Sprint 0 and Sprint 2.** Spikes and field testing surfaced the changes early, when they were cheap.

> The second is worth dwelling on. **A project without an agreed descope order does not avoid descoping; it descopes under pressure, in the room, with whoever is loudest.** `06-08` §6 stopped at 21 points and named item 6 as the Board's — and item 6 was never invoked.

---

## 6. One thing worth recording

The most consequential change request in this project cost nothing and nearly went through as an implementation detail.

> `CR-02` changed the write path for every capture in the system. It improved `NFR-01` from unachievable to 0.5 seconds, satisfied `NFR-08` structurally, and removed the mode switch at the signal boundary — all good.
>
> It also **tripled the blast radius of a single requirement**, FR-054, from 37 workers to 118. Nobody asked for an impact analysis on a change that saved money and made the design simpler.
>
> **It got one because the change register requires one regardless of cost**, and the output was four negative tests on the idempotency key — including a 10,000-record replay at 3× volume that found zero duplicates.
>
> **A nil-cost change is the one most likely to skip its impact analysis, and the one where skipping it is hardest to detect afterwards.**
