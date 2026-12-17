# Cook Day-of Operations — Implementation Plan

Module prefix: **CD** · Build position: **7 of 11** (after OR has orders to show; before RP, which it calls)
Sources: `requirements.md` §5.5 (CD-01 … CD-03) · POL-16, OR-04, FC-02 · `specifications/cook-day-of-operations/cook-day-of-operations-spec.md` · `specifications/cook-day-of-operations/cook-day-of-operations-test-cases.md` · `designs/cook-day-of-operations/cook-day-of-operations-design.md`
Cross-cutting design: `designs/architecture.md` A-01, A-05, §4 (module map), §5.8 (polling), §6 (transaction boundaries) · `designs/data-model.md` §3.4, §3.1 · `designs/api-contract.md` §2.5

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**Built here:** the cook's polled day view, the server-timestamped `ready` transition and its bulk variant, the per-order cancellation guard, whole-day cancellation with its capacity release and `cook_unavailability` row, the three CD events, and the cook-role screen that drives all of it.

**Not built here:** CD owns **no new tables**. It writes exactly two columns on an existing row — `order.ready_at` and `order.status` — and reads `ready_by`/`deliver_by` that OR already wrote (OR-04); it never recomputes them. It does not reassign, offer replacements, or resolve to refund-or-credit: every consequence of a cancellation is delegated to RP (RP-01 … RP-04). It posts **nothing** to the ledger. The `cook_not_ready_by_buffer` exception is OP's detector reading this module's output, not code written here.

## 2. Dependencies

| Needs first | Why |
|---|---|
| OR (orders, batches, `ready_by`/`deliver_by`) | the day view has nothing to show and `ready` has nothing to stamp until generation has run (OR-01 … OR-04) |
| CK (capacity, `cook_unavailability`, menu day) | the view's meal/diet/allergen tags and capacity line; whole-day cancel inserts a CK-04 row |
| EV (`emit()`) | `order.ready`, `order.cancelled_by_cook`, `cook.day_cancelled` |
| `clock.py` (`now_ist()`) | `ready_at` and `server_time` are clock-sourced, never request-sourced (A-05, POL-19) |
| RP — **entry point only** | `RP.reassign(order)` is called here; RP is built at position 8, so stub the call behind its signature and wire it when RP lands |

**Depended on by:** FC (reads `ready_at` as the kitchen-side evidence of FC-02), DL (only a `ready` order is sensibly picked up), OP (`cook_not_ready_by_buffer`, `cook_cancelled`), RP (receives the orders CD cancels).

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Service | `backend/app/services/cook_day.py` | `get_today(cook_id, date)`, `mark_ready(order_id)`, `mark_all_ready(cook_id, date)`, `cancel_order(order_id, reason)`, `cancel_day(cook_id, date, reason)` |
| Router | `backend/app/routers/cook_day.py` | the four endpoints of `api-contract.md` §2.5, each with an explicit `response_model` (NFR-02) |
| Schemas | `backend/app/schemas/cook_day.py` | the day-view response of design §2 — note it carries **no `ready_at` input field anywhere** |
| Repository | `backend/app/repo/orders.py` (extend) | `orders_for_cook_on(date)` with batch and menu-day joined; no new table, no new model file |
| Tests | `backend/tests/test_cook_day.py` | §6 |
| Frontend | `frontend/src/roles/cook/Today.tsx` | 15 s polled day view, per-order ready button, "mark all ready", cancel-order and cancel-day with the per-order outcome panel |

## 4. Build sequence

1. **The day read (CD-01).** `GET /cooks/{id}/today?date=` returns one response built to be cooked from: `server_time`, `date`, `ready_by`, `minutes_to_ready_by`, capacity, the meal, `totals`, the orders, the batches. Scope the query to the single date — CD-TC-03 is a query clause, not a UI filter.
2. **Portions beside orders (CD-01).** `totals` reports `orders` and `portions` separately, and each order carries its own `portions`. A cook cooks portions, not orders; showing only the order count is how a three-eater flatmate subscription gets under-cooked. This is the same unit capacity is counted in (`architecture.md` §5.3), so the two numbers cannot drift.
3. **Allergen notes as a prohibition (CD-01).** Per-order `notes.diet` and `notes.allergens_to_avoid`. The field name is the instruction the cook must follow, not the eater's medical profile — the kitchen needs "no peanut", not a diagnosis.
4. **The countdown from `server_time` (POL-16, A-05).** `minutes_to_ready_by` is computed server-side against the demo clock and the order's stored `ready_by` (11:15, OR-04). Computing it from the device clock would leave the cook view wrong the moment Ops moves the clock in a demo — which is the only way the whole day gets exercised in one session.
5. **Poll at 15 s (NFR-04).** The cook view polls this one endpoint; no websockets. Every response carries `server_time` so the countdown re-renders against system time (`architecture.md` §5.8).
6. **Mark ready (CD-02, FC-02).** `POST /orders/{id}/ready` sets `order.ready_at = clock.now_ist()` and `order.status = ready` in one transaction and emits `order.ready {ready_by, ready_at, late_by_minutes}`. **The server sets the timestamp; the client never supplies it** — there is no `ready_at` in any request schema. This is the evidence half of FC-02: a client-supplied time would be a kitchen's claim, not evidence against it. (The rider's device timestamps are the single, explicit exception, DL-03, and they are stored beside a server receive time precisely so the gap stays visible.)
7. **Bulk ready (CD-02).** `POST /cooks/{id}/ready-all?date=` marks every still-`planned` order of the day ready in **one transaction**. A cook finishes a batch of tiffins at once; five taps on a phone in a working kitchen is five chances to miss one.
8. **Late is recorded, not blocked (POL-16, FC-02).** Marking ready after `ready_by` succeeds and stores `late_by_minutes` in the event payload. Lateness is a fact for attribution, not an error to prevent — blocking it would destroy exactly the evidence FC-02's first acceptance criterion is decided on.
9. **Per-order cancel guard (CD-03).** `POST /orders/{id}/cancel`: `status` must be `planned` or `ready`; once `picked_up`, reject with `ORDER_NOT_CANCELLABLE`. "Before pickup" is guarded **per order, not per day** — if the rider has already collected three of five tiffins, those three stand and the other two cancel. A `ready` order is still cancellable (CD-TC-09): ready is not pickup.
10. **Cancellation consequences, delegated (CD-03 → RP-01, RP-05).** For each affected order: release the cook's capacity for the day, set `status = cancelled`, emit `order.cancelled_by_cook {reason, portions}`, then hand the order to `RP.reassign(order)` and raise the `cook_cancelled` Ops exception (OP-01). CD reimplements none of the search, the offer, or the refund-or-credit path — one reassignment rule, in RP, where RP-06's hard safety constraint already lives.
11. **Whole-day cancel (CD-03, CK-04).** `POST /cooks/{id}/cancel-day` runs step 10 over the day's cancellable orders, emits `cook.day_cancelled {date, reason, order_ids}`, **and inserts a `cook_unavailability` row for that date** — because that row is what order generation treats as a hard block, so re-running generation cannot quietly recreate the orders the cook just cancelled.
12. **Return the per-order outcome (CD-03).** Both cancel endpoints respond with what happened to every affected order — reassigned and to whom, or sent to the refund-or-credit path, or refused as already picked up. The cook is the person who most wants to know whether their customers are covered.
13. **Cook screen.** `Today.tsx` renders the polled view in cooking order: countdown, portions, per-order allergen prohibitions, batch and pickup time; buttons for ready, ready-all, cancel-order, cancel-day; the outcome panel from step 12.

**Deliberately absent:** no ledger call (§5), no reassignment logic, no ready-time field on any request body, and no "un-ready" endpoint.

## 5. Interfaces

**Exposes:** `GET /cooks/{id}/today?date=`, `POST /orders/{id}/ready`, `POST /cooks/{id}/ready-all?date=`, `POST /orders/{id}/cancel`, `POST /cooks/{id}/cancel-day`; and to other services, the two columns it writes — `order.ready_at`, `order.status`.
**Calls out to:** `RP.reassign(order)` (position 8), CK capacity release, `cook_unavailability` insert, `emit()`, `clock.now_ist()`.
**Emits (EV-01):** `order.ready {ready_by, ready_at, late_by_minutes}` · `order.cancelled_by_cook {reason, portions}` · `cook.day_cancelled {date, reason, order_ids}`.
**Ledger:** **nothing.** CD posts no transaction. A cancelled order is never paid for (RP-04), and because money moves at delivery or forfeit rather than at generation, there is nothing to reverse.
**Error code:** `ORDER_NOT_CANCELLABLE` (409) — the only one this module owns.

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| `ready` sets `ready_at` from the demo clock; a `ready_at` sent in the body is ignored/rejected | CD-02, FC-02, design §8.1 |
| Ready at 11:40 against `ready_by` 11:15 is accepted and records `late_by_minutes = 25`; a later late report attributes to the kitchen | CD-02, POL-16, FC-02 AC 1, design §8.2 |
| Cancelling a `picked_up` order → `ORDER_NOT_CANCELLABLE`; cancelling a `ready` one succeeds | CD-03, design §8.3 |
| Cancel-day releases capacity, calls RP for every order, and inserts a `cook_unavailability` row that blocks re-generation | CD-03, CK-04, RP-01, design §8.4 |
| The day view reports portions and orders separately for a 3-eater subscription | CD-01, design §8.5 |
| The day view returns today's orders only, with meal, count, diet/allergen notes and batch on each | CD-01 |
| `ready-all` marks every planned order in one transaction; each order keeps its own timestamp when marked individually | CD-02 |
| Mixed-state day: three `picked_up`, two `planned` → the three are refused and the two cancel, in one response | CD-03 |

Spec test cases to satisfy: **CD-TC-01 … CD-TC-09** (`specifications/cook-day-of-operations/cook-day-of-operations-test-cases.md`).

Requirements §5.5 states **no acceptance criteria for CD** — the spec records this explicitly. The module is therefore validated against the criteria that **consume its output**: FC-02's attribution criteria, which read `ready_at` against `ready_by` (ready-by 11:15, ready at 11:40, delivered in window → kitchen at fault), and RP's reassignment criterion, which is triggered by a CD-03 cancellation (cook A cancels 6 orders; 4 and 1 move, 1 goes to refund-or-credit). If those two pass over CD's writes, CD is correct.

## 7. Risks and watch-points

- **A client-supplied `ready_at`** would convert FC-02's evidence into the kitchen's own claim. Keep the field out of the request schema entirely; the absence is the enforcement, and §6 test 1 asserts it.
- **Guarding cancellation per day instead of per order** would either refuse a whole day because one tiffin was collected, or cancel tiffins already on a rider's bike. The guard is on `order.status`, evaluated per row.
- **Forgetting the `cook_unavailability` row** on a whole-day cancel leaves generation free to recreate the orders on the next run — the cancellation would appear to undo itself.
- **Reimplementing reassignment here** would create a second replacement search that does not carry RP-06's hard allergen/diet constraint. CD delegates; it never searches.
- **Blocking a late ready** to "protect" the cook destroys the evidence FC-02 needs. Late is recorded, never refused.
- **RP arriving after CD.** Build against `RP.reassign(order)`'s signature with a stub; the cancel path's own tests assert the call happened, and the outcome panel is wired when RP lands at position 8.

## 8. Done when

- [ ] `GET /cooks/{id}/today` returns the design §2 shape — `server_time`, `ready_by`, `minutes_to_ready_by`, capacity, meal, separate order/portion totals, per-order `allergens_to_avoid`, batches — scoped to one date.
- [ ] The cook view polls it at 15 s and renders the countdown from `server_time`.
- [ ] `POST /orders/{id}/ready` stamps `ready_at` from the clock; no request schema anywhere accepts a ready time.
- [ ] `POST /cooks/{id}/ready-all` marks the day's planned orders in one transaction.
- [ ] A ready after `ready_by` is accepted and records `late_by_minutes`.
- [ ] Cancellation is guarded per order; `picked_up` → `ORDER_NOT_CANCELLABLE`.
- [ ] Cancel-day releases capacity, inserts `cook_unavailability`, delegates every order to RP, and raises `cook_cancelled`.
- [ ] Both cancel endpoints return the per-order outcome.
- [ ] The three CD events appear in the event log; no ledger transaction exists for any CD action.
- [ ] CD-TC-01 … CD-TC-09 and the eight tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| CD-01 | §4.1 day read, §4.2 portions beside orders, §4.3 allergen prohibition, §4.5 polling |
| CD-02 | §4.6 server-timestamped ready, §4.7 bulk variant, §4.8 late recorded not blocked |
| CD-03 | §4.9 per-order guard, §4.10 capacity release + delegation, §4.11 whole-day + unavailability, §4.12 per-order outcome |
| POL-16 | §4.4 countdown to 11:15, §4.8 lateness recorded |
| OR-04 | `ready_by`/`deliver_by` read from the order, never recomputed (§4.1, §4.4) |
| FC-02 | §4.6 `ready_at` as server-set kitchen evidence; §6 validation against FC-02's criteria |
| RP-01 / RP-05 | §4.10 delegation to `RP.reassign` and the `cook_cancelled` exception |
| CK-04 | §4.11 `cook_unavailability` row blocks re-generation |
| EV-01 | §5 three events, emitted in the same transaction as the state change |
| NFR-04 | §4.5 15 s polling, `server_time` on every response |
| NFR-06 / A-01 | every guard (status, clock, capacity) is server-side |
| NFR-08 | no new tables, no new money path, one delegated call — the module is two columns and four endpoints |
