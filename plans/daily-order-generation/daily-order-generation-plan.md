# Daily Order Generation — Implementation Plan

Module prefix: **OR** · Build position: **6 of 11** (the first module that *consumes* the catalogue, subscription and adjustment data the previous five produced)
Sources: `requirements.md` §5.4 · `specifications/daily-order-generation/daily-order-generation-spec.md` · `specifications/daily-order-generation/daily-order-generation-test-cases.md` · `designs/daily-order-generation/daily-order-generation-design.md`
Cross-cutting design: `designs/architecture.md` §5.3 `working_days()`, §5.4 capacity, §7 layering · `designs/data-model.md` §3.4 · `designs/api-contract.md` §2.4 · `designs/README.md` §5 DD-02, DD-12

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**Built here:** the `order` and `batch` tables, the once-per-day `generate_day(date)` job, the adjustment filter, the per-zone batching pass, the `ready_by` / `deliver_by` stamp, the three endpoints of `api-contract.md` §2.4, and the Ops "Generate day" screen with its order and batch lists.

**Not built here:** the capacity rule itself (CK owns `assert_capacity()`; OR only calls it), the adjustments (SK writes `day_adjustment`), the holiday calendar (OP writes `holiday`; OR only reads it through `working_days()`), the refund-or-credit resolution of an `unresolved` order (RP-03), and everything that happens to an order after it is planned — ready stamps (CD), pickup and delivery (DL), replacement (RP). OR produces the day's plan and then stops.

## 2. Dependencies

| Needs first | Why |
|---|---|
| EV (`emit()`) | `day.generated`, `order.created`, `batch.created`, `order.unresolved` (design §5) |
| CK (`assert_capacity()`, cook, menu, `cook_unavailability`) | OR-02 / CK-03 delegate, and unavailability routing (design §3) |
| SB (`subscription`, `menu_day_id`, `price_paise`, zone, address) | the rows generation iterates, and the frozen price each order carries |
| SK (`day_adjustment`: skip, pause-day, redirect) | OR-01's "minus skips, pauses… using the redirected address" |
| `working_days()` (`architecture.md` §5.3), `holiday` table | POL-10 — weekends and holidays are never working days, so never orders |
| `clock.py`, `config.py` (`ready_by_ist` = 11:15, `delivery_window_end` = 13:00) | POL-16, stamped at generation (OR-04) |

**Depended on by:** CD, RP, DL, FC, OP. OR calls CK, SK, SB and EV; none of them call back (`architecture.md` §4, direction rule).

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Models | `backend/app/models/order.py` | `Order`, `Batch` per `data-model.md` §3.4; `OrderStatus`; **unique index `(subscription_id, date)`**, indexes on `(cook_id, date)` and `(batch_id)` |
| Service | `backend/app/services/orders.py` | `generate_day(date)`, `assign_batches(date)`, `GenerationResult` summary |
| Repository | `backend/app/repo/orders.py` | `orders_for(date)`, `active_subscriptions_covering(date)`, `adjustment(sub, date)`, zone/cook grouping selects |
| Router | `backend/app/routers/orders.py` | `POST /ops/days/{date}/generate`, `GET /orders`, `GET /batches` with explicit `response_model` (NFR-02) |
| Tests | `backend/tests/test_order_generation.py` | §6 |
| Frontend | `frontend/src/roles/ops/GenerateDay.tsx`, `Orders.tsx`, `Batches.tsx` | the Ops trigger button with its result summary, the day's order list, the per-zone batch view with pickups and drops |

## 4. Build sequence

1. **Tables first, with the idempotency index.** `Order` and `Batch` per `data-model.md` §3.4. The unique index on `(subscription_id, date)` goes in now, not later — it is the *mechanism* of idempotency (design §3), not a safety net over one. A second generation run for the same date cannot produce a duplicate even if the guard in step 5 were removed. Serves OR-01.
2. **Working-day gate (POL-10).** `generate_day()` returns early with `skipped="not a working day"` when the date is a weekend or carries a `holiday` row. Holidays produce *no orders at all* rather than cancelled ones, which is the same fact SB-04 uses when it declines to price them. Serves OR-01, OR-TC-04.
3. **The adjustment filter — before capacity.** For each active subscription covering the date, read its `day_adjustment`: `skip` and `pause_day` `continue`; `redirect` substitutes `redirect_address` / `redirect_zone_id` for the subscription's own. This runs **before** `assert_capacity()` so a skipped meal consumes no capacity — reversed, a cook would read as full on a day when half their customers had skipped, and a customer who could have been served would be refused. Serves OR-01, OR-TC-02/03/05.
4. **Capacity by delegation (OR-02 / CK-03, NFR-06).** Call CK's `assert_capacity(cook_id, date, portions)` per order, inside the generation transaction. One implementation with two callers — here and RP's replacement search — is the only arrangement in which OR-02 and RP-01 are guaranteed to agree; a second capacity count written here would be a second truth about the same cook. Server-side by construction: the UI never performs this check.
5. **Overflow is loud, never silent (DD-02).** If capacity is exhausted (a cook *lowered* their maximum mid-month) or the cook is unavailable, the order is still created, with `status = unresolved`; an `order_with_no_safe_replacement` exception is raised for Ops (OP-01) and the customer enters RP-03's refund-or-credit path. This is design decision **DD-02**, already registered in `designs/README.md` §5 — dropping the customer quietly would leave a sold meal with no trace. Nothing already assigned is changed. Serves OR-TC-07.
6. **Frozen promises (OR-04, POL-16).** `ready_by = date @ config.ready_by_ist` (11:15) and `deliver_by = date @ config.delivery_window_end` (13:00), written once at insert and **never recomputed on read**. FC-02 judges actual timestamps against these, and FC-05 requires showing the evidence an attribution rested on; a promise that moved with a later config change would make every past attribution unreproducible. Serves OR-TC-10.
7. **Batching per zone (OR-03, DD-12).** `assign_batches(date)` groups the day's orders by zone, one batch per zone per day, spanning **every kitchen in that zone** — pickups ordered by cook so the rider visits each kitchen once, drops ordered by address. Where a zone has more than one rider, split round-robin by portion count. This is a **stable sort, not route optimisation** (DD-12; map routing is section 2.3 "later"). Serves OR-TC-08/09.
8. **Idempotency guard and the Ops trigger.** `POST /ops/days/{date}/generate` returns the existing plan when orders for the date already exist. Generation is triggered by Ops (and by the demo clock crossing into a new day), **not by a background scheduler** — one fewer moving part at NFR-08, and the step is visible on stage. Serves OR-01, OR-TC-01, and NFR-05's idempotency.
9. **Events and the summary (EV-01).** `day.generated` carrying subscriptions considered / orders created / skipped / unresolved, plus `order.created`, `batch.created`, `order.unresolved`. `cook_near_or_over_capacity` is emitted with the summary when a cook finishes the day at or above their declared maximum (design §7).
10. **Ops screens.** The generate button rendering the `GenerationResult` counts, the day's orders filtered by cook / customer / status, and the batch view. Polling, not websockets.

## 5. Interfaces

**Exposes:** `generate_day(date) -> GenerationResult`, `assign_batches(date)`, and `POST /ops/days/{date}/generate`, `GET /orders?date=&cook_id=&customer_id=&status=`, `GET /batches?date=&zone_id=`.
**Emits:** `day.generated`, `order.created`, `batch.created`, `order.unresolved`; exceptions `order_with_no_safe_replacement` and `cook_near_or_over_capacity` for Ops (OP-01).
**Ledger postings: none.** OR posts **nothing**. Money moves at delivery or at forfeit, never when an order is merely planned (LG-04, design §6). This is precisely why a cook who cancels before pickup is simply never paid (RP-04) — there is nothing to reverse.

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| A holiday inside the period produces no orders at all | OR-01, POL-10, design §8.1 |
| A skipped day produces no order **and consumes no capacity** (a later subscription on the same cook still fits) | OR-01, OR-02, design §8.2 |
| A paused day produces no order | OR-01, OR-TC-03 |
| A redirected day produces an order at the new address and in the **new zone's** batch | OR-01, OR-03, design §8.3 |
| Ten portions against a capacity of 10 all generate; the eleventh becomes `unresolved` with an Ops exception and nothing already assigned changes | OR-02, CK-03 criterion (inherited), DD-02, design §8.4 |
| Re-running generation for the same date creates nothing new and returns the existing plan | OR-01, NFR-05, design §8.5 |
| Every created order carries `ready_by` = 11:15 and `deliver_by` = 13:00 **on its own date** | OR-04, POL-16, design §8.6 |
| A zone's orders across three different cooks land in one batch; a second zone's orders land in a different one | OR-03, design §8.7 |

Spec test cases to satisfy: **OR-TC-01 … OR-TC-10** (`specifications/daily-order-generation/daily-order-generation-test-cases.md`).

Requirements §5.4 states **no acceptance criteria for OR** — unlike §5.1–5.3, it carries no "Acceptance criteria" sub-list. The module is therefore validated against the criteria it *inherits*: **CK-03's capacity criterion** ("given a cook with capacity 10 and 10 assigned portions, when another meal would be assigned, then the assignment is refused and nothing is changed") reached through OR-02, and the **DL and FC criteria that depend on the timestamps OR-04 stamps**. Those two inherited criteria are the ones the §6 table is tied to.

## 7. Risks and watch-points

- **Capacity checked before adjustments.** The single easiest ordering mistake in the module, and it fails quietly — a cook looks full and a payable customer is refused. §4 step 3 fixes the order; the "skip consumes no capacity" test is what keeps it fixed.
- **A local capacity count.** Counting `(cook_id, date)` portions here instead of calling CK's `assert_capacity()` would pass its own tests and still let RP overbook. Keep the delegation.
- **Recomputing `ready_by` / `deliver_by` on read.** Tempting as a one-line "derive it from config" simplification; it would silently invalidate every historical FC attribution. The fields are stored, and read paths must never recompute them.
- **Batching drifting into routing.** Portion-balanced round-robin is already the ceiling (DD-12). Distance, traffic or map ordering is section 2.3 and would cost the hour NFR-08 budgets.
- **A scheduler creeping in.** Generation stays Ops-triggered (design §4). A background job would make the demo's most important step invisible and its timing untestable.
- **Partial generation.** The whole day is one transaction (`architecture.md` §8); a failure mid-way must leave zero orders rather than half a day, so the idempotency guard sees a clean "not yet generated" state on retry.

## 8. Done when

- [ ] `order` and `batch` migrate, with the unique `(subscription_id, date)` index present.
- [ ] `generate_day()` returns early on weekends and holidays (POL-10).
- [ ] Adjustments are applied before `assert_capacity()`, and capacity comes only from CK.
- [ ] Overflow produces `status = unresolved` + an Ops exception, never a dropped customer (DD-02).
- [ ] `ready_by` / `deliver_by` are stamped once from config and no read path recomputes them.
- [ ] `assign_batches()` yields one batch per zone per day, spanning multiple kitchens.
- [ ] Re-running `POST /ops/days/{date}/generate` returns the existing plan.
- [ ] No ledger call exists anywhere in this module.
- [ ] OR-TC-01 … OR-TC-10 and the eight tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| OR-01 | §4.2 working-day gate, §4.3 adjustment filter and redirect address |
| OR-02 | §4.4 `assert_capacity()` per order inside the transaction |
| OR-03 | §4.7 per-zone, multi-kitchen batching |
| OR-04 | §4.6 `ready_by` / `deliver_by` stamped once from config |
| CK-03 | §4.4 shared, portion-counted capacity function; inherited acceptance criterion (§6) |
| POL-10 | §4.2 `working_days()` — weekends and the Ops holiday calendar |
| POL-16 | §4.6 11:15 ready-by, 12:00–13:00 window |
| DD-02 | §4.5 overflow → `unresolved` + Ops exception + refund-or-credit path |
| DD-12 | §4.7 stable sort, not route optimisation |
| EV-01 | §4.9 `day.generated`, `order.created`, `batch.created`, `order.unresolved` |
| LG-04 | §5 — OR posts nothing; money moves at delivery or forfeit |
| OP-01 | §4.5, §4.9 exceptions raised for Ops |
| NFR-05 | §4.1, §4.8 idempotency per date |
| NFR-06 | §4.4 capacity enforced server-side |
| NFR-08 | §4.8 Ops-triggered, no scheduler; §4.7 no routing |
</content>
</invoke>
