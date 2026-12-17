# Cook Cancellation and Replacement — Design

Spec: `specifications/cook-cancellation-and-replacement/cook-cancellation-and-replacement-spec.md`
Requirements: RP-01 … RP-06 · Policy: POL-18 · Related: CK-03, SB-03, LG-04, OP-01

---

## 1. What this module owns

What happens to an order whose cook has cancelled: the search for a safe replacement cook, the offer the customer may decline, and the refund-or-credit fallback when no safe replacement exists or the customer declines.

**RP-06 is the governing constraint of this module.** An unsafe replacement must never be offered, and that outranks the "guaranteed lunch" promise. Every design choice below is arranged so that the only way to produce an unsafe offer would be to delete a check, not to take an unusual path through one.

## 2. Domain model slice

`replacement_offer` (`data-model.md` §3.5), plus the replacement `order` row and the original order's status.

## 3. The reassignment algorithm (RP-01)

```
def reassign(original_order):
    eaters = eaters_of(original_order.subscription)
    candidates = [
        c for c in cooks_serving(original_order.zone_id)
        if  c.id != original_order.cook_id
        and not cook_unavailable(c.id, original_order.date)
        and is_safe(menu_day(c, original_order.date), eaters)      # RP-06 — hard
        and spare_capacity(c, original_order.date) >= original_order.portions
    ]
    if not candidates:
        return no_safe_replacement(original_order)                  # RP-03 path

    cook = min(candidates, key=lambda c: (price_delta(c, original_order),
                                          -spare_capacity(c, original_order.date)))
    with transaction:
        assert_capacity(cook.id, date, portions)        # re-checked, authoritative
        new_order = Order(... cook = cook,
                          price_paise = original_order.price_paise,   # what the customer paid
                          replaced_from_order_id = original_order.id,
                          ready_by/deliver_by = original_order's)
        original_order.status = replaced
        offer = ReplacementOffer(original, new_order, cook,
                                 decline_deadline = date @ 10:30,     # POL-18
                                 state = offered)
        post_replacement_ledger(original_order, new_order)            # RP-04
```

### Design points

**Safety is filtered before capacity, and re-checked inside the transaction.** The `is_safe()` filter removes unsafe cooks from the candidate list entirely, so there is no branch in which an unsafe cook is "considered but rejected late". Capacity is then re-asserted inside the transaction by the same `assert_capacity()` that order generation uses (CK-03), because the spare-capacity read is advisory and the transactional check is authoritative.

**Partial reassignment is the expected outcome, not a failure.** Orders are reassigned one at a time, each independently. When cook A cancels 6 orders and the only safe cooks have 4 and 1 spare, 5 orders move and the 6th goes to the refund-or-credit path — the acceptance criterion. The algorithm never tries to place all or nothing, and never splits one order's portions across two cooks (a subscription's eaters eat together).

**Candidate ordering** prefers the cook whose price is closest to what the customer paid (minimising what Dabba absorbs, RP-04), then the one with the most spare capacity (leaving the tightest cooks free for the orders that follow). Both are tie-breakers on an already-safe list; neither can ever promote an unsafe cook.

**The replacement is a different meal** (RP-02). The replacement cook's own menu for that day is what gets cooked — this module does not attempt to match the original meal, only the constraints.

## 4. Offer, decline and resolution (RP-02, RP-03, POL-18)

```
state(offer, now) =
    declined            if responded with decline before deadline
    accepted            if declined_at is null and now >= deadline      # silence = acceptance
    offered             otherwise
```

Acceptance is **computed**, not stored by a job. POL-18 says no response counts as acceptance; deriving that from the deadline and the clock means the rule is correct even if nothing ran at 10:30, and it stays correct when Ops moves the demo clock.

There is deliberately no "accept" endpoint — a second way to reach the accepted state would be a second source of truth about the same fact.

On decline (`POST /orders/{id}/replacement/decline`, rejected after the deadline with `TOO_LATE_TO_DECLINE`):

- the replacement order is cancelled, its cook's capacity released,
- the replacement ledger transaction is reversed,
- the customer is asked for `refund` or `credit` (RP-03).

When no candidate exists at all, the original order goes straight to `status = unresolved`, an Ops exception is raised (RP-05), and the same refund-or-credit choice is offered. The customer is never left with an order that silently does not arrive.

## 5. Ledger postings (RP-04, LG-04)

Let **P** = price the customer paid, **R** = replacement cook's listed price, **c** = commission rate.

**The original cook is paid nothing.** No reversal is needed: postings happen at delivery or forfeit, and a cancelled order never reached either.

**Replacement, R ≥ P** — Dabba absorbs the difference:

| Account | Dr | Cr |
|---|---|---|
| `customer_advance` | P | |
| `platform_absorbed` | R − P | |
| `cook_payable` (replacement cook) | | R × (1 − c) |
| `commission_revenue` | | R × c |

**Replacement, R < P** — the surplus is returned to the customer as credit:

| Account | Dr | Cr |
|---|---|---|
| `customer_advance` | P | |
| `cook_payable` | | R × (1 − c) |
| `commission_revenue` | | R × c |
| `customer_credit` | | P − R |

> **Design decision DD-01.** RP-04 states only what happens when the replacement price is *higher*. The requirements are silent on the cheaper case. Returning the surplus as customer credit follows the stated principle "a customer pays only for what they actually get", and keeps the transaction balanced without quietly converting the difference into margin. Flagged for the product owner in `README.md` §5; the alternative (credit it to `commission_revenue`) is a one-line change confined to this posting.

**Decline or no replacement, customer chooses refund:**

| Account | Dr | Cr |
|---|---|---|
| `customer_advance` | P | |
| `refunds_paid` | | P |

**…chooses credit:**

| Account | Dr | Cr |
|---|---|---|
| `customer_advance` | P | |
| `customer_credit` | | P |

Acceptance criterion: a declined replacement resolved as credit increases `customer_credit` by the meal price, and the ledger shows it.

Rounding: commission is `floor(price × pct / 100)` in paise, and the cook's share is `price − commission`. Computing both independently is how a rupee goes missing (LG-01, LG-06).

## 6. Endpoints

`GET /orders/{id}/replacement`, `POST /orders/{id}/replacement/decline`, `POST /orders/{id}/resolution` — see `api-contract.md` §2.6. Reassignment itself is not an endpoint; it is invoked by CD/CK cancellation inside their transaction.

## 7. Events emitted (EV-01)

`order.reassigned` (from cook, to cook, P, R, absorbed), `replacement.offered`, `replacement.declined`, `replacement.auto_accepted` (recorded when the deadline passes and the view is next computed), `replacement.none_available`, `order.resolved` (refund | credit).

## 8. Exceptions raised for Ops (OP-01, RP-05)

- `cook_cancelled` — every cancellation, with the per-order outcome.
- `order_with_no_safe_replacement` — every unresolved order, with the customer, the constraints that could not be met, and the suggested action ("offer refund or credit").

Both carry the affected orders and customers (OP-02) so Ops can call the customer before the customer calls them.

## 9. Acceptance criteria walkthrough

| Criterion | How the design satisfies it |
|---|---|
| A cancels 6; B has 4 spare, C has 1 → 4 and 1 move, 1 goes to refund-or-credit | per-order loop, `assert_capacity` per placement; when the list of candidates with sufficient spare capacity empties, the remaining order takes the `no_safe_replacement` path |
| Jain eater, candidate's meal contains onion → never a candidate | `is_safe()` requires the union of diet tags ⊆ the menu's tags; a non-Jain menu fails the subset test and is filtered out of the candidate list before any other consideration |
| Declined replacement, customer selects credit → credit increases by the meal price, ledger reflects it | decline reverses the replacement transaction; the credit posting debits `customer_advance` P and credits `customer_credit` P |

## 10. Tests this module must carry (NFR-07)

1. The 6/4/1 partial-reassignment scenario, asserting the final statuses of all six orders.
2. A Jain subscription never receives a non-Jain cook, even when that cook is the only one with capacity — the order goes unresolved instead (RP-06 over the guarantee).
3. Peanut allergen exclusion, same shape.
4. Decline before 10:30 succeeds; at 10:31 returns `TOO_LATE_TO_DECLINE` and the order stands as accepted.
5. Silence through the deadline computes as `accepted` with no job having run.
6. R > P: `platform_absorbed` equals R − P and the transaction balances.
7. R < P: `customer_credit` equals P − R and the transaction balances (DD-01).
8. The original cook's payable is zero for the cancelled order.

## 11. Traceability

| ID | Design element |
|---|---|
| RP-01 | `reassign()`: zone + spare capacity + `is_safe()` |
| RP-02 | `replacement_offer` with the replacement cook's own meal; decline endpoint |
| RP-03 | `no_safe_replacement` / decline → `POST /orders/{id}/resolution` |
| RP-04 | original cook unpaid by construction; absorbed-difference posting |
| RP-05 | `cook_cancelled` and `order_with_no_safe_replacement` exceptions |
| RP-06 | `is_safe()` as a filter, re-checked in-transaction; no override path exists |
| POL-18 | 10:30 deadline, acceptance computed from silence |
