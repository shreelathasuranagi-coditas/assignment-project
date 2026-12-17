# Ledger, Payouts and Reconciliation — Implementation Plan

Module prefix: **LG** · Build position: **2 of 11** (leaf service — the posting engine every money-moving module needs)
Sources: `requirements.md` §5.9 · `specifications/ledger-payouts-and-reconciliation/*` · `designs/ledger-payouts-and-reconciliation/ledger-payouts-and-reconciliation-design.md`
Cross-cutting design: `designs/architecture.md` A-03, §6, §8 · `designs/data-model.md` §3.8 · `designs/api-contract.md` §2.9

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**Built here:** the eight-account chart, the insert-only double-entry store, the `post()` balance guard, the integer-paise money arithmetic, the complete posting-rule table, weekly cook payouts, and the four-part reconciliation view plus its Ops/Finance screen.

**Not built here:** the business events that trigger postings. Each posting rule is *implemented* here as a named function; the module that owns the event *calls* it (SB calls the subscription payment, DL calls the delivery posting, and so on). Rider payment scheduling is out of the slice — the `rider_cost` account exists and is used for rider-fault absorption only.

## 2. Dependencies

| Needs first | Why |
|---|---|
| EV (`emit()`) | `ledger.posted`, `payout.generated`, `reconciliation.discrepancy_found` |
| `clock.py`, `config.py` (`commission_pct` = 15, `payout_week`) | POL-12, POL-17, A-05 |

**Depended on by:** SB, SK, RP, DL, FC, OP. LG calls nobody back (`architecture.md` §4).

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Models | `backend/app/models/ledger.py` | `LedgerTransaction`, `LedgerEntry`, `Payout`, `Account` and `EntryDirection` enums (`data-model.md` §3.8) |
| Money domain | `backend/app/domain/money.py` | `commission(price_paise)`, `cook_share(price_paise)` — pure, integer, directly unit-tested |
| Service | `backend/app/services/ledger.py` | `post()`, the named posting functions of §4 step 4, `generate_payouts()`, `reconcile()` |
| Repository | `backend/app/repo/ledger.py` | **insert and select only — no update, no delete function exists** |
| Router | `backend/app/routers/ledger.py` | the five endpoints of `api-contract.md` §2.9 |
| Tests | `backend/tests/test_ledger.py` | §6 |
| Frontend | `frontend/src/roles/ops/Books.tsx`, `Payouts.tsx` | balances, transaction list with entries, reconciliation panel, payout detail |

## 4. Build sequence

1. **Money first.** `commission = price_paise * commission_pct // 100` (floor, integer) and `cook_share = price_paise - commission` — **derived by subtraction, never computed independently** (design §4). Two independent roundings of one amount is how a transaction ends a paisa out of balance. No float enters the system, API included (`*_paise` fields).
2. **Tables and the chart of accounts.** The eight accounts of LG-03, with `refunds_paid` modelled as a **clearing account**: released into (Dr `customer_advance` / Cr `refunds_paid`), settled from (Dr `refunds_paid` / Cr `cash`). Both tables insert-only.
3. **`post()` — the balance guard.** Asserts `sum(debits) == sum(credits)` and `all(amount > 0)` **before commit, inside the caller's transaction**, raising `LEDGER_UNBALANCED` (500 — a bug, never a user path). This makes LG-02's first acceptance criterion an invariant rather than something reconciliation discovers later.
4. **The posting table.** One named function per row of design §3 — subscription payment, delivery, forfeit, early-skip refund, refund settlement, credit issued, credit spent, replacement R≥P, replacement R<P, compensation kitchen / rider-undetermined, refund for wrong-or-missing kitchen / Dabba, payout, rider payment, correction. Three properties to hold while writing them: the advance is released **meal by meal**; a **forfeit posts identically to a delivery** (POL-03, one fact not two code paths); a **cancelled order posts nothing** (so RP-04 needs no reversal logic).
5. **Corrections.** A correction is a new transaction mirroring the original with `reverses_txn_id` set (LG-02). Confirm no update path exists that a future caller could reach.
6. **Weekly payouts (LG-05, POL-17).** Mon–Sun week, `pay_on_date` the following Monday. Meals `delivered` **or** `forfeited` count; cancelled and replaced-away do not. Commission summed **per meal**, not on the weekly gross. Deductions are **not recomputed** — they are already debits against `cook_payable` posted by FC-04, so the payout pays out the account balance and payout and ledger cannot disagree.
7. **Reconciliation (LG-06).** Four checks: double-entry equality (listing any offending transaction with its entries); the `customer_advance` movement check (opening + payments in − deliveries, forfeits, refunds, credits = closing); account balances with sign expectations; payout tie-out against `cook_payable` debits. A discrepancy is **displayed, never silently corrected**, and raises `reconciliation_discrepancy` for Ops (OP-01).
8. **Ops/Finance screens.** Balances, transaction list, reconciliation panel, payout detail showing gross / commission / deductions / net.

## 5. Interfaces

**Exposes:** `post(kind, entries, event_id)`, the named posting functions, `generate_payouts(week_start)`, `reconcile(from, to)`, `commission()`, `cook_share()`, and `GET /ledger/transactions`, `GET /ledger/balances`, `GET /ledger/reconciliation`, `POST /ops/payouts/generate`, `GET /payouts`.
**Contract to hold:** there is **no endpoint that writes an entry directly** (design §8). Entries exist only as the by-product of a business event (LG-04).

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| Property test over a mixed sequence of every event in the posting table: total debits == total credits | LG-02, AC 1 |
| 40 meals × ₹100 at 15% → net ₹3,400 (340000 paise); same cook with a ₹250 deduction → ₹3,150 | LG-05, AC 2 |
| A forfeited meal appears in the payout; a cancelled one does not | POL-03, RP-04 |
| `post()` with unbalanced entries raises `LEDGER_UNBALANCED` and inserts nothing | LG-02 |
| Refund, then reconciliation: balanced, original entries unchanged | LG-06, AC 3 |
| Commission rounding on ₹99 → 1485 paise commission + 8415 paise cook share = 9900 | LG-01 |
| `customer_advance` returns to zero after a full month of deliveries | LG-06 |

Spec test cases to satisfy: **LG-TC-01 … LG-TC-12**.

## 7. Risks and watch-points

- **A bypass of `post()`.** Any future code that inserts a `LedgerEntry` directly defeats the guard. Keep the entry constructor private to the service and let reconciliation check 1 stand as the second line of defence.
- **Double rounding.** The single highest-value rule in the module (§4 step 1); assert it with the ₹99 case.
- **Recomputing deductions at payout time** would create a second truth about the same rupee. The payout pays the account balance (§4 step 6).
- **Floats via JSON.** Every API amount field is named `*_paise` and typed `int`; the UI formats rupees, the API never does.

## 8. Done when

- [ ] `commission`/`cook_share` are integer-only and the ₹99 case passes.
- [ ] Both ledger tables are insert-only with no update/delete function.
- [ ] `post()` rejects an unbalanced transaction before commit.
- [ ] Every row of the design §3 posting table has a named function.
- [ ] `generate_payouts()` produces ₹3,400 for the acceptance scenario.
- [ ] `GET /ledger/reconciliation` runs all four checks and names the offending transaction.
- [ ] LG-TC-01 … LG-TC-12 and the seven tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| LG-01 | §4.1 integer paise, derived cook share |
| LG-02 | §4.2 insert-only tables, §4.3 balance guard, §4.5 reversing corrections |
| LG-03 | §4.2 eight-account chart, `refunds_paid` clearing |
| LG-04 | §4.4 complete posting table |
| LG-05 | §4.6 weekly payout off the `cook_payable` balance |
| LG-06 | §4.7 four-part reconciliation, discrepancy shown with its transaction |
| POL-03 | forfeit posts identically to delivery (§4.4) |
| POL-12 | `commission_pct` from config, default 15 |
| POL-17 | Mon–Sun week, paid the following Monday (§4.6) |
| NFR-06 | balance enforced server-side in `post()` |
