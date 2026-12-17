# Skip, Pause and Redirect — Design

Spec: `specifications/skip-pause-and-redirect/skip-pause-and-redirect-spec.md`
Requirements: SK-01 … SK-06 · Policy: POL-04, POL-07, POL-08, POL-09

---

## 1. What this module owns

Every customer-initiated change to a single delivery day — skip, pause (a range of days), redirect — the cutoff classification that decides the outcome, and the Ops waiver that converts a late skip into an early one.

## 2. Domain model slice

`day_adjustment`, one row **per affected date** (`data-model.md` §3.3).

A pause is not a range object. It is N adjustment rows sharing a `pause_group_id`. POL-09 says each day in the range follows the skip rules individually, and the only way for a range object to honour that would be to re-derive per-day outcomes on every read — including after the clock has moved past a cutoff, which would retroactively change a decision the customer already saw. Materialising one row per day freezes each decision at the moment it was made.

## 3. Rules

### The cutoff classifier (POL-04) — one pure function

```
def classify(target_date, now) -> early | late:
    cutoff = datetime(target_date - 1 day, 20:00 IST)
    return "early" if now <= cutoff else "late"
```

`now` comes from the demo clock (POL-19). The boundary is inclusive: at exactly 20:00:00 the skip is still early. The 19:59 and 20:01 acceptance criteria sit either side of it, and this is the single function both of them test.

### Outcomes

| Timing | Kind | Outcome | Money |
|---|---|---|---|
| early | skip / pause day | customer chooses `refund` or `extra_day` (SK-03) | refund: advance released to cash. extra day: no money moves |
| late | skip / pause day | `forfeit` (SK-04) | no refund, no extra day; **the cook is still paid** |
| early | redirect | address changed, meal still delivered | none |
| late | redirect | **rejected** (SK-05, POL-08) | none |
| any | redirect to non-serviceable zone | **rejected** (SK-05) | none |

An early skip that chooses `extra_day` posts **no ledger entry**. The advance stays on the books as a liability and is consumed later, on the extra day's delivery. This is deliberate: inventing a transaction here would mean paying out and re-collecting the same rupee, and the reconciliation would have to explain two movements that net to nothing.

### SK-04 Tell before confirming

Two endpoints, by design:

1. `POST /adjustments/preview` — classifies each date, returns the per-day consequence and warning text, changes nothing.
2. `POST /adjustments` — requires `acknowledged_forfeit: true` when any day in the request is late, and rejects the call otherwise.

The acknowledgement is stored on the row. SK-04's "the customer is told this **before** confirming" is then a server-enforced fact with an audit trail, not a UI promise.

### SK-05 Redirect validation

Order: cutoff first, then zone. `REDIRECT_AFTER_CUTOFF` and `ZONE_NOT_SERVICEABLE` are distinct codes so the customer learns the actual reason. A redirect changes the order's `delivery_address` and `zone_id`, which means order generation (OR-01) and batching (OR-03) pick it up at the new address automatically.

### SK-06 / POL-07 Ops waiver

```
adjustment.outcome = waived_to_early
adjustment.waived_by, waived_at = ops actor, clock now
post reversing ledger transaction      (reverses the forfeit)
post the early-skip outcome            (refund, or nothing if extra_day)
emit event forfeit.waived
```

The original forfeit entries are **not edited** — LG-02 forbids it. The waiver is a new transaction carrying `reverses_txn_id`, so the books still show that a forfeit happened and was reversed, which is exactly what Finance needs to see.

## 4. Endpoints

`POST /subscriptions/{id}/adjustments/preview`, `POST /subscriptions/{id}/adjustments`, `GET /subscriptions/{id}/adjustments`, `POST /ops/adjustments/{id}/waive` — see `api-contract.md` §2.3.

## 5. Events emitted (EV-01)

`skip.requested`, `skip.confirmed` (with timing and outcome), `pause.requested` (with the per-day breakdown), `redirect.confirmed`, `redirect.rejected` (with reason), `forfeit.waived`.

## 6. Ledger postings (LG-04)

| Case | Dr | Cr |
|---|---|---|
| Early skip → refund | `customer_advance` (price) | `refunds_paid` (price) |
| Refund settled in cash | `refunds_paid` | `cash` |
| Early skip → extra day | *(none)* | *(none)* |
| Late skip → forfeit | `customer_advance` (price) | `cook_payable` (price − commission), `commission_revenue` (commission) |
| Ops waiver | reversal of the forfeit transaction, then the early-skip outcome | |

The forfeit posting is identical to a delivery posting. That is the point of POL-03: a forfeited meal is, to the books, a meal the cook was paid for.

## 7. Exceptions raised for Ops

None directly. The waiver is an Ops *action*, not an exception. A customer-reported sickness arrives through support, outside the system.

## 8. Acceptance criteria walkthrough

| Criterion | How the design satisfies it |
|---|---|
| 19:59 the day before → early, choice shown | `classify()` returns `early`; preview returns `outcome_options: [refund, extra_day]` |
| 20:01 the day before → warning, then forfeited and the cook's payable still includes it | `classify()` returns `late`; preview returns the warning and `requires_acknowledgement`; confirm posts the forfeit transaction that credits `cook_payable` |
| Pause of 5 days, 2 inside the cutoff → 3 early, 2 forfeited | the range expands to 5 rows, each classified independently; the preview response lists all five with their individual outcomes |

## 9. Tests this module must carry (NFR-07)

1. `classify()` at 19:59, 20:00 (early), 20:01.
2. Pause expansion over a range containing a weekend and a holiday — non-working days produce no rows at all.
3. Confirm with a late day and `acknowledged_forfeit` absent → rejected.
4. Forfeit posting credits `cook_payable`; the cook's payout for that week includes the meal.
5. Redirect after cutoff → `REDIRECT_AFTER_CUTOFF`; redirect to a non-serviceable zone → `ZONE_NOT_SERVICEABLE`.
6. Waiver: ledger still balances, original forfeit entries unchanged, net effect equals an early skip.

## 10. Traceability

| ID | Design element |
|---|---|
| SK-01 | `day_adjustment.kind` ∈ skip, pause_day, redirect |
| SK-02 | per-date rows, each classified by `classify()` |
| SK-03 | `early_choice` recorded in `outcome`; ledger follows it |
| SK-04 | preview endpoint + `acknowledged_forfeit` + forfeit posting that pays the cook |
| SK-05 | ordered validation with distinct error codes |
| SK-06 | `waived_to_early` + reversing transaction |
| POL-04 | 20:00 day-before cutoff, inclusive boundary, from config |
| POL-07 | waiver recorded in both ledger and event log |
| POL-08 | redirect shares `classify()` with skip |
| POL-09 | range materialised as independent per-day rows |
