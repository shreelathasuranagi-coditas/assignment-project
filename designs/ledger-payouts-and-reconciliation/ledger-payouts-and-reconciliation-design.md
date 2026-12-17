# Ledger, Payouts and Reconciliation — Design

Spec: `specifications/ledger-payouts-and-reconciliation/ledger-payouts-and-reconciliation-spec.md`
Requirements: LG-01 … LG-06 · Policy: POL-12, POL-17 · NFR: NFR-06

---

## 1. What this module owns

The chart of accounts, the append-only double-entry store, every posting rule in the system, the weekly cook payout, and the reconciliation view. It is a **leaf service**: everything calls it, it calls nothing back.

## 2. Chart of accounts (LG-03)

| Account | Type | Meaning |
|---|---|---|
| `cash` | asset | money actually held by Dabba |
| `customer_advance` | liability | prepaid meals not yet consumed — **what we owe in food** |
| `customer_credit` | liability | account credit owed to customers |
| `cook_payable` | liability | earned by cooks, not yet paid out |
| `rider_cost` | expense | what Dabba pays riders |
| `commission_revenue` | revenue | Dabba's 15% (POL-12) |
| `refunds_paid` | clearing/expense | refunds released, then settled to cash |
| `platform_absorbed` | expense | price differences, rider faults, undetermined faults |

`refunds_paid` is modelled as a **clearing account**: the liability is released into it (Dr `customer_advance` / Cr `refunds_paid`) and settled from it (Dr `refunds_paid` / Cr `cash`). After settlement its balance returns to zero, and the period's total debits on it are exactly "refunds paid" — which is what LG-03 asks the account to tell Finance. A single-entry memo account would not balance; releasing straight to cash would make the account meaningless.

## 3. Posting rules (LG-04) — the complete table

P = meal price, c = commission rate, A = compensation amount.

| Business event | Dr | Cr | Source |
|---|---|---|---|
| Subscription payment | `cash` P×days | `customer_advance` P×days | SB-04 |
| Delivery | `customer_advance` P | `cook_payable` P−cP, `commission_revenue` cP | DL-02 |
| Late-skip forfeit | `customer_advance` P | `cook_payable` P−cP, `commission_revenue` cP | SK-04, POL-03 |
| Early skip → refund | `customer_advance` P | `refunds_paid` P | SK-03 |
| Early skip → extra day | *(no posting)* | | SK-03 |
| Refund settlement | `refunds_paid` P | `cash` P | LG-03 |
| Credit issued | `customer_advance` P | `customer_credit` P | RP-03 |
| Credit spent | `customer_credit` P | `customer_advance` P | — |
| Replacement, R ≥ P | `customer_advance` P, `platform_absorbed` R−P | `cook_payable` R−cR, `commission_revenue` cR | RP-04 |
| Replacement, R < P | `customer_advance` P | `cook_payable` R−cR, `commission_revenue` cR, `customer_credit` P−R | RP-04 + DD-01 |
| Compensation, kitchen fault | `cook_payable` A | `customer_credit` A | FC-04 |
| Compensation, rider / undetermined | `platform_absorbed` A | `customer_credit` A | FC-04 |
| Refund for wrong/missing, kitchen | `cook_payable` P−cP, `commission_revenue` cP | `refunds_paid` P | FC-03/04 |
| Refund for wrong/missing, Dabba | `platform_absorbed` P | `refunds_paid` P | FC-03/04 |
| Cook payout | `cook_payable` net | `cash` net | LG-05 |
| Rider payment | `rider_cost` amount | `cash` amount | FC-04 |
| Correction | mirror of the original | `reverses_txn_id` set | LG-02 |

Three structural properties follow from this table:

- **The advance is released meal by meal.** Revenue is recognised at delivery or forfeit, never at purchase. This is both correct accounting and the mechanical expression of "a customer pays only for what they actually get".
- **A forfeit posts identically to a delivery.** That is POL-03 — the cook is paid for a meal that was delivered *or* forfeited by a late skip — expressed as a single fact rather than two code paths.
- **A cancelled order posts nothing.** Because postings happen at delivery/forfeit and never at generation, RP-04's "the original cook receives no payment" needs no reversal logic.

## 4. Money arithmetic (LG-01)

```
commission(price_paise) = price_paise * commission_pct // 100     # floor, integer
cook_share(price_paise) = price_paise - commission(price_paise)   # derived, never floored twice
```

Integer paise throughout; no float enters the system at any point, including the API (`*_paise` fields, `api-contract.md` §1). The cook's share is **derived by subtraction**, never computed independently as `price × (1 − c)` — two independent roundings of the same amount are how a transaction ends up one paisa out of balance.

## 5. The balance guard (LG-02, NFR-06)

```
def post(kind, entries, event_id=None):
    assert sum(e.amount for e in entries if e.direction == debit) \
        == sum(e.amount for e in entries if e.direction == credit), LEDGER_UNBALANCED
    assert all(e.amount > 0 for e in entries)
    insert transaction + entries                      # insert-only
```

Checked **before commit**, inside the caller's transaction. An unbalanced transaction cannot reach the database, which means "the sum of all debits equals the sum of all credits" (the first acceptance criterion) is an invariant rather than something reconciliation discovers afterwards. Reconciliation then re-checks it as a defence against a bug that bypassed `post()`.

There is no update or delete path in the ledger repository — not merely no caller, but no function (LG-02).

## 6. Weekly payouts (LG-05, POL-17)

```
def generate_payouts(week_start):            # Monday
    week_end = week_start + 6 days           # Sunday
    for cook in active_cooks:
        meals      = orders(cook, week) where status in (delivered, forfeited)
        gross      = sum(o.price_paise for o in meals)
        commission = sum(commission(o.price_paise) for o in meals)
        deductions = fault deductions already posted to cook_payable this week
        net        = gross - commission - deductions
        insert Payout(..., pay_on_date = week_end + 1 day)      # the following Monday
        post("payout", Dr cook_payable net, Cr cash net)
```

- **Delivered *and* forfeited** meals both count (POL-03, SK-04).
- **Cancelled and replaced-away** orders do not — they never posted.
- Commission is summed **per meal**, not taken on the weekly gross, so the per-meal floor is applied consistently and the payout equals the sum of the `cook_payable` credits exactly.
- Deductions are not recomputed here: they are already debits against `cook_payable` posted by FC-04. The payout therefore pays out **the account balance**, which is the only way the payout and the ledger can never disagree.

Acceptance criterion: 40 meals at ₹100 with 15% commission → gross ₹4,000, commission ₹600, net **₹3,400** before deductions (400000 − 60000 = 340000 paise).

## 7. Reconciliation (LG-06)

`GET /ledger/reconciliation?from&to` returns:

1. **Double-entry check** — total debits vs total credits across all entries; any transaction where they differ is listed with its id, kind and entries.
2. **Movement check** — opening `customer_advance` + payments in − (deliveries + forfeits + refunds + credits issued) = closing `customer_advance`. Any difference is reported with the transactions in the period, so the offending one is visible.
3. **Account balances** — every account with its balance and its sign expectation (a liability showing a debit balance is itself a discrepancy worth seeing).
4. **Payout tie-out** — sum of generated payouts vs the `cook_payable` debits in the period.

A discrepancy is never silently corrected. It is displayed with the offending transaction (LG-06) and raised as a `reconciliation_discrepancy` exception for Ops (OP-01).

Because corrections are reversing entries rather than edits (LG-02), a refund leaves the original entries untouched and reconciliation still balances — the third acceptance criterion.

## 8. Endpoints

`GET /ledger/transactions`, `GET /ledger/balances`, `GET /ledger/reconciliation`, `POST /ops/payouts/generate`, `GET /payouts` — see `api-contract.md` §2.9. There is no endpoint that writes an entry directly; entries exist only as the by-product of a business event.

## 9. Events emitted (EV-01)

`ledger.posted` (kind, txn_id, totals), `payout.generated` (cook, week, gross, commission, deductions, net), `reconciliation.discrepancy_found`.

## 10. Acceptance criteria walkthrough

| Criterion | How the design satisfies it |
|---|---|
| For any set of events, debits equal credits | asserted per transaction in `post()` before commit; re-verified by reconciliation check 1 |
| Cook with 40 meals at ₹100 and 15% → ₹3,400 before deductions | per-meal commission floor, `net = gross − commission − deductions` |
| A refund still balances and leaves the original entries unchanged | refunds are new transactions; the ledger has no update path |

## 11. Tests this module must carry (NFR-07)

1. Property test: generate a mixed sequence of every event in §3; assert total debits == total credits.
2. The ₹3,400 payout, and the same cook with a ₹250 fault deduction → ₹3,150.
3. A forfeited meal appears in the payout; a cancelled one does not.
4. `post()` with deliberately unbalanced entries raises `LEDGER_UNBALANCED` and inserts nothing.
5. Refund then reconciliation: balanced, original entries byte-identical.
6. Commission rounding on an odd price (₹99 → 1485 paise commission, 8415 paise cook share, summing to 9900).
7. `customer_advance` after a full month of deliveries returns to zero.

## 12. Traceability

| ID | Design element |
|---|---|
| LG-01 | integer paise everywhere; `*_paise` field naming; derived cook share |
| LG-02 | insert-only tables, no update path, `reverses_txn_id`, per-transaction balance assertion |
| LG-03 | the eight-account chart, `refunds_paid` as a clearing account |
| LG-04 | the complete posting table in §3 |
| LG-05 | `generate_payouts()` paying the `cook_payable` balance, delivered + forfeited, less commission and deductions |
| LG-06 | four-part reconciliation with the offending transaction shown |
| POL-12 | `commission_pct` from config, default 15 |
| POL-17 | Mon–Sun week, `pay_on_date` the following Monday |
