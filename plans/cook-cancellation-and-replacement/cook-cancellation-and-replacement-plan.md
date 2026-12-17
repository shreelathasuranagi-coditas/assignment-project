# Cook Cancellation and Replacement — Implementation Plan

Module prefix: **RP** · Build position: **8 of 11** (after CD, which invokes it; before DL, FC and OP)
Sources: `requirements.md` §5.6 (RP-01 … RP-06, POL-18) · `specifications/cook-cancellation-and-replacement/*` · `designs/cook-cancellation-and-replacement/cook-cancellation-and-replacement-design.md`
Cross-cutting design: `designs/architecture.md` A-07, §5.3, §5.4, §6 · `designs/data-model.md` §3.5 · `designs/api-contract.md` §2.6 · `designs/README.md` §5 (DD-01, DD-09)

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**RP-06 is the governing constraint of this module.** An unsafe replacement must never be offered, and that outranks the "guaranteed lunch" promise — architectural principle **A-07**: when the diet/allergen constraint and the guarantee conflict, the constraint wins and the order goes to the refund-or-credit path. Every step below is arranged so that producing an unsafe offer would require deleting a check, not taking an unusual path through one.

**Built here:** the `reassign()` search and placement, the `replacement_offer` table, the computed offer state, the decline endpoint, the refund-or-credit resolution endpoint, the four RP ledger postings, the two Ops exceptions, and the customer-facing replacement card.

**Not built here:** `is_safe()` (SB-03, architecture §5.3 — built with SB), `assert_capacity()` (CK-03 — built with CK), the ledger `post()` engine and its money arithmetic (LG), the cancellation action itself (CD-03). Reassignment is **not an endpoint**: it is a service function invoked by CD/CK cancellation inside that cancellation's transaction.

## 2. Dependencies

| Needs first | Why |
|---|---|
| EV (`emit()`) | `order.reassigned`, `replacement.offered`, `replacement.declined`, `replacement.auto_accepted`, `replacement.none_available`, `order.resolved` |
| LG (`post()`, `commission()`, `cook_share()`) | the four RP postings of §5 (RP-04, LG-04) |
| CK (`assert_capacity()`, menu days, cook unavailability) | capacity re-check inside the transaction (CK-03); the replacement cook's own menu (RP-02) |
| SB (`is_safe()`, subscription eaters and their diet/allergen tags) | the hard RP-06 filter (SB-03 — one implementation, two callers) |
| OR (`order` rows with `price_paise`, `ready_by`/`deliver_by`, zone) | the thing being reassigned; the replacement order is minted in its shape |
| CD (cancellation) | the only caller; RP runs inside the cancellation transaction |
| `clock.py` (`now_ist()`), `config.py` (`replacement_decline_time` = 10:30) | POL-18, POL-19, A-05 |

**Depended on by:** OP (exception feed, RP-05) and LG reconciliation (the `platform_absorbed` and `customer_credit` balances this module creates). RP calls CK, SB, LG and EV; none of them call back (`architecture.md` §4).

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Model | `backend/app/models/replacement.py` | `ReplacementOffer` per `data-model.md` §3.5; `OfferState` (`offered \| accepted \| declined \| none_available`), `CustomerChoice` (`refund \| credit`) enums |
| Service | `backend/app/services/replacement.py` | `reassign(session, order)`, `offer_state(offer, now)`, `decline(session, order_id)`, `resolve(session, order_id, choice)`, `no_safe_replacement(session, order)` |
| Candidate search | `backend/app/domain/replacement_search.py` | pure candidate filter + ordering over already-loaded cooks, menu days and eaters — directly unit-testable without a session |
| Postings | `backend/app/services/ledger.py` (RP rows, built in LG) | `post_replacement(original, replacement)`, `post_refund(order)`, `post_credit(order)` — called from here |
| Router | `backend/app/routers/replacement.py` | the three endpoints of `api-contract.md` §2.6 — **no accept endpoint** (DD-09) |
| Tests | `backend/tests/test_replacement.py` | §6 |
| Frontend | `frontend/src/roles/customer/ReplacementCard.tsx` | the offer as a *different meal*, the 10:30 countdown, Decline, then the refund-or-credit choice; polled (NFR-04) |

## 4. Build sequence

1. **`replacement_offer` table and enums** (RP-02, POL-18, `data-model.md` §3.5). `decline_deadline` is **stored on the row** at offer time (the day's 10:30), not computed at read time from config, so an Ops config change cannot retroactively move a deadline a customer was already shown. `state` carries only the facts that were *written* — `declined` and `none_available`; `accepted` is derived in step 4.
2. **Candidate search** (RP-01, RP-06). Filter, in this order: serves the order's zone → not the cancelling cook → not unavailable that date → **`is_safe(menu_day(cook, date), eaters)`** → `spare_capacity >= order.portions`. Safety is filtered **before** capacity so there is no branch in which an unsafe cook is "considered but rejected late"; an unsafe cook never exists as a candidate at all. `is_safe()` is SB's shared function, imported, never re-implemented — SB-03 and RP-06 must be the same decision or they are two chances to disagree.
3. **Candidate ordering** (RP-04). `min(candidates, key=(price_delta, -spare_capacity))`: the cook whose price is closest to what the customer paid first, minimising what Dabba absorbs; then the cook with the most spare capacity, leaving the tightest cooks free for the orders still to be placed. Both are **tie-breakers on an already-safe list** — neither can promote an unsafe cook, because unsafe cooks are not in the list being sorted.
4. **Placement, per order** (RP-01, RP-02, CK-03). Inside the cancellation transaction, for **one order at a time**: re-assert capacity with CK's `assert_capacity()` — the spare-capacity read in step 2 is advisory, the transactional check is authoritative and is the same function order generation uses (OR-02) — then mint the replacement `order` with the **replacement cook and the replacement cook's own menu for that day** (RP-02: a *different meal*; this module matches constraints, not dishes), `price_paise` = what the customer paid, `replaced_from_order_id` set, and the original's `ready_by`/`deliver_by` carried over. Original order → `replaced`. Insert the `ReplacementOffer` with `decline_deadline` = that day 10:30 and `state = offered`.
   **Partial reassignment is the expected outcome, not a failure.** The loop is per order and never all-or-nothing; when the candidate list with sufficient spare capacity empties, the remaining orders take the `no_safe_replacement` path. One order's portions are **never split across two cooks** — a subscription's eaters eat together. This is exactly the 6 / 4 / 1 acceptance criterion.
5. **Replacement ledger postings** (RP-04, LG-04). Call the LG functions of §5 in the same transaction. **The original cook is paid nothing by construction** — postings happen at delivery or forfeit, and a cancelled order reached neither, so there is nothing to reverse (this is why LG's cancelled-order rule needs no RP reversal logic).
6. **Computed offer state** (RP-02, POL-18, DD-09). `offer_state(offer, now)`: `declined` if a decline was recorded before the deadline; `accepted` if no decline and `now >= decline_deadline`; `offered` otherwise. Acceptance is **computed, never written by a job** — the rule stays correct when nothing ran at 10:30, and when Ops moves the demo clock (POL-19). `GET /orders/{id}/replacement` returns the computed state. **There is deliberately no accept endpoint** — a second way to reach `accepted` would be a second source of truth about the same fact.
7. **Decline** (RP-02, RP-03). `POST /orders/{id}/replacement/decline`, rejected at or after the deadline with `TOO_LATE_TO_DECLINE` (the offer then stands as `accepted`). On a valid decline, in one transaction: cancel the replacement order and **release the replacement cook's capacity**, **reverse the replacement ledger transaction** (a new reversing transaction with `reverses_txn_id`, LG-02 — never an update), set `state = declined`, and present the refund-or-credit choice.
8. **No safe replacement** (RP-03, RP-05, A-07). Original order → `status = unresolved`, offer row recorded as `none_available`, Ops exception raised, and the **same** refund-or-credit choice offered. The customer is never left with an order that silently does not arrive.
9. **Resolution** (RP-03). `POST /orders/{id}/resolution` with `{choice: refund | credit}`, valid from both the declined and the `none_available` paths, idempotent on re-submission (NFR-05). Posts the refund or credit transaction of §5 and emits `order.resolved`.
10. **Ops exceptions** (RP-05, OP-01, OP-02). `cook_cancelled` on every cancellation with its per-order outcome, and `order_with_no_safe_replacement` on every unresolved order with the customer, the constraints that could not be met, and the suggested action "offer refund or credit". Both carry affected orders and customers so Ops can call the customer before the customer calls them; both use OP's `dedupe_key`.
11. **Customer replacement card** (RP-02). The new cook, the new meal labelled as a replacement, the countdown to 10:30, Decline, and — after a decline or when nothing safe was found — the refund-or-credit choice. Polled, not pushed (NFR-04).

## 5. Interfaces

**Exposes:** `reassign(session, order)` (called by CD/CK inside their cancellation transaction — not an endpoint), `offer_state(offer, now)`, `decline()`, `resolve()`, and `GET /orders/{id}/replacement`, `POST /orders/{id}/replacement/decline`, `POST /orders/{id}/resolution`.

**Emits (EV-01):** `order.reassigned` (from cook, to cook, P, R, absorbed), `replacement.offered`, `replacement.declined`, `replacement.auto_accepted` (recorded when the deadline has passed and the view is next computed), `replacement.none_available`, `order.resolved` (refund | credit). Payloads carry values, not references.

**Ledger postings.** P = price the customer paid, R = replacement cook's listed price, c = commission rate. Commission is `floor(price × pct / 100)` in paise and the cook's share is `price − commission` — derived by subtraction, never computed independently (LG-01).

*Replacement, R ≥ P* — Dabba absorbs the difference:

| Account | Dr | Cr |
|---|---|---|
| `customer_advance` | P | |
| `platform_absorbed` | R − P | |
| `cook_payable` (replacement cook) | | R × (1 − c) |
| `commission_revenue` | | R × c |

*Replacement, R < P* — the surplus returns to the customer as credit:

| Account | Dr | Cr |
|---|---|---|
| `customer_advance` | P | |
| `cook_payable` (replacement cook) | | R × (1 − c) |
| `commission_revenue` | | R × c |
| `customer_credit` | | P − R |

This is **DD-01**, an already-registered design decision (`designs/README.md` §5), flagged for the product owner — not a choice invented in this plan. RP-04 states only the higher case; the plan implements the registered decision and keeps it confined to this one posting, so reversing it is a one-line change.

*Decline or no replacement, customer chooses refund:*

| Account | Dr | Cr |
|---|---|---|
| `customer_advance` | P | |
| `refunds_paid` | | P |

*…chooses credit:*

| Account | Dr | Cr |
|---|---|---|
| `customer_advance` | P | |
| `customer_credit` | | P |

**Contract to hold:** there is no endpoint that triggers a reassignment, and no endpoint that accepts an offer.

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| Cook A cancels 6 orders; B has 4 spare, C has 1 → 4 move to B, 1 to C, the 6th is `unresolved` on the refund-or-credit path; all six final statuses asserted | RP-01, AC 1, design §10.1 |
| Jain subscription, the only cook with spare capacity serves onion → never a candidate; the order goes `unresolved` rather than relaxing the constraint | RP-06, A-07, AC 2, design §10.2 |
| Peanut-allergen exclusion, same shape — unsafe cook is absent from the candidate list, not rejected later | RP-06, SB-03, design §10.3 |
| Decline at 10:29 succeeds and reverses the replacement transaction; at 10:31 returns `TOO_LATE_TO_DECLINE` and the offer stands as `accepted` | RP-02, POL-18, design §10.4 |
| Silence through the deadline computes as `accepted` with no job having run; moving the demo clock back returns it to `offered` | POL-18, DD-09, design §10.5 |
| R > P: `platform_absorbed` equals R − P and the transaction balances | RP-04, design §10.6 |
| R < P: `customer_credit` equals P − R and the transaction balances | DD-01, design §10.7 |
| The original cook's `cook_payable` is unchanged by the cancelled order, with no reversal transaction present | RP-04, design §10.8 |
| Declined replacement resolved as credit → `customer_credit` up by the meal price and the ledger shows it | RP-03, AC 3 |
| A cancellation raises `cook_cancelled`; an unresolved order raises `order_with_no_safe_replacement` with its customer and suggested action | RP-05, OP-01, OP-02 |

Spec test cases to satisfy: **RP-TC-01 … RP-TC-12** (`specifications/cook-cancellation-and-replacement/cook-cancellation-and-replacement-test-cases.md`).

## 7. Risks and watch-points

- **A second safety check.** Any locally written diet/allergen comparison in this module would be a second implementation of RP-06 and a second chance to disagree with SB-03. `is_safe()` is imported; add a test that a safe-looking but unsafe cook is absent from the candidate list, not merely unselected.
- **Capacity read used as the authority.** `spare_capacity` in the filter is advisory; two cancellations placing concurrently could both read spare room. `assert_capacity()` inside the transaction is what actually holds CK-03 — never skip it because the filter already looked.
- **All-or-nothing reassignment.** Tempting, and wrong: it would fail the 6/4/1 criterion and strand customers who could have been served. Per-order loop, each order independent.
- **Splitting one order across two cooks** to use up scraps of spare capacity. Not permitted — a subscription's eaters eat together.
- **A materialised `accepted` state.** Writing acceptance from a scheduled job would make the rule wrong whenever the job did not run and whenever Ops moves the clock. Acceptance stays computed (DD-09).
- **Reversal on decline forgotten.** A decline that cancels the replacement order without reversing its ledger transaction leaves `platform_absorbed` carrying a meal nobody cooked; LG reconciliation would surface it, but the test in §6 should catch it first.
- **DD-01 is a flagged decision, not settled policy.** Keep the R < P branch confined to the one posting function so the product owner's answer costs one line.

## 8. Done when

- [ ] `replacement_offer` migrates with its stored `decline_deadline` and the four states.
- [ ] The candidate filter applies `is_safe()` before capacity and imports it from SB.
- [ ] `assert_capacity()` is re-asserted inside the placement transaction for every order.
- [ ] Reassignment is per order, never all-or-nothing, and never splits one order's portions.
- [ ] Offer state is computed from the deadline and the clock; no accept endpoint exists.
- [ ] Decline cancels the replacement order, releases capacity and reverses the posting.
- [ ] All four postings of §5 balance, including the DD-01 R < P case.
- [ ] `cook_cancelled` and `order_with_no_safe_replacement` appear in the Ops feed with affected customers.
- [ ] RP-TC-01 … RP-TC-12 and the ten tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| RP-01 | §4.2 zone + unavailability + safety + spare capacity, §4.3 ordering, §4.4 per-order placement |
| RP-02 | §4.4 replacement cook's own menu (a different meal), §4.6 computed state, §4.7 decline, §4.11 card |
| RP-03 | §4.7 decline → choice, §4.8 none-available → choice, §4.9 `POST /orders/{id}/resolution` |
| RP-04 | §4.5 original cook unpaid by construction; §5 R ≥ P absorbed, R < P credit postings |
| RP-05 | §4.10 `cook_cancelled` and `order_with_no_safe_replacement` exceptions |
| RP-06 | §1, §4.2 `is_safe()` as a filter before capacity, §4.4 no override path; §6 tests 2 and 3 |
| POL-18 | §4.1 stored 10:30 deadline, §4.6 silence computes as acceptance, §4.7 `TOO_LATE_TO_DECLINE` |
| CK-03 / OR-02 | §4.4 shared `assert_capacity()` in-transaction |
| SB-03 | §4.2 shared `is_safe()` |
| LG-04 | §5 four postings via LG's `post()` |
| OP-01 / OP-02 | §4.10 both exception types with affected orders, customers and suggested action |
| A-07 | §1 safety beats the guarantee; unsafe → refund-or-credit, never relaxed |
| DD-01 | §5 R < P surplus as customer credit — registered decision, PO-flagged |
| DD-09 | §4.6 no accept endpoint; acceptance computed |
| NFR-04 | §4.11 polled replacement card |
| NFR-07 | §6 |
