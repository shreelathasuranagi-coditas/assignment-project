# Ops Monitoring — Implementation Plan

Module prefix: **OP** · Build position: **11 of 11** (built last — it reads from every other module; EV, LG, CK, SB, SK, OR, CD, RP, DL and FC are all planned before it)
Sources: `requirements.md` §5.10, POL-07, POL-10, POL-19, SK-06, NFR-04 · `specifications/ops-monitoring/ops-monitoring-spec.md` · `specifications/ops-monitoring/ops-monitoring-test-cases.md` · `designs/ops-monitoring/ops-monitoring-design.md`
Cross-cutting design: `designs/architecture.md` §5.1 (the clock), §5.2 (working-day calendar), §5.8 · `designs/data-model.md` §3.9 · `designs/api-contract.md` §2.10 · `designs/README.md` §5 — DD-05, DD-06, DD-07

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

Ops's stated need is to **learn about problems before the customer calls**. Every choice below is measured against that sentence; a choice that only reports what already announced itself does not serve it.

**Built here:** the `ops_exception` store and its live feed, the six detectors that run on the read path, the acknowledge/resolve workflow, the holiday calendar and its guard, the Ops-facing waiver route that delegates to SK, the demo clock, and the Ops overview screen.

**Not built here:** the four pushed exception types. Each is *raised* by the service that owns the event (CD/CK, RP/OR, DL, FC), in that service's own transaction; this plan delivers the `raise_exception()` mechanism they call and the type catalogue they raise against. Also not built here: the waiver rule itself (it lives in SK), `working_days()` (it lives in the shared calendar module and merely *consumes* the `holiday` table), and any ledger posting — **OP posts nothing**.

## 2. Dependencies

| Needs first | Why |
|---|---|
| EV (`emit()`) | `exception.raised`, `exception.acknowledged`, `exception.resolved`, `holiday.added`, `holiday.removed`, `clock.changed` (design §9) |
| `clock.py` (`now_ist()`), `config.py` (`ready_buffer_minutes`, `delivery_window_ist`, `ready_by_ist`, capacity threshold, sync threshold) | every detector is a comparison against the demo clock and a configured threshold (architecture §5.1, §8) |
| CK, OR, RP, DL, FC, SK, LG, SB, CD | the detectors read their tables; the overview reads their counts; `LG.reconcile()` supplies the discrepancy check |
| SK (`waive_forfeit`) | OP-03 → SK-06 is a delegation, not a reimplementation |

**Depended on by:** nothing, structurally — OP is the last module because it **reads from everywhere and writes almost nothing**. The only rows OP owns are `ops_exception`, `holiday` and the single `demo_clock` row, plus the waiver command it delegates to SK. Two of those three are read back by other modules: `holiday` by `working_days()` (SB-04, OR-01, POL-09) and `demo_clock` by every service through `clock.now_ist()`.

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Models | `backend/app/models/ops.py` | `OpsException` (with unique `dedupe_key`), `Holiday`, `DemoClock` per `data-model.md` §3.9; `ExceptionType`, `ExceptionState` enums |
| Clock | `backend/app/clock.py` | `now_ist()`, `set_clock(mode, fixed_at, advance_seconds)` — single `demo_clock` row (architecture §5.1) |
| Calendar | `backend/app/domain/calendar.py` | `working_days(start, end)` — Mon–Fri minus `holiday` (architecture §5.2); consumed by SB/OR/SK |
| Service | `backend/app/services/exceptions.py` | `raise_exception(session, type, ...)` upserting by `dedupe_key`; the six detector functions; `run_detectors(now)`; `acknowledge()`, `resolve()` |
| Service | `backend/app/services/ops.py` | `holidays` CRUD with the DD-05 guard, `overview()` |
| Router | `backend/app/routers/ops.py` | the seven endpoints of `api-contract.md` §2.10 plus `POST /ops/adjustments/{id}/waive` |
| Tests | `backend/tests/test_ops_monitoring.py` | §6 |
| Frontend | `frontend/src/roles/ops/Exceptions.tsx`, `Overview.tsx`, `Holidays.tsx`, `ClockBar.tsx` | 5 s polled feed with detail/acknowledge/resolve, polled overview, holiday calendar, persistent demo-clock banner |

## 4. Build sequence

1. **The demo clock first (OP-04, POL-19).** `clock.py` over the single `demo_clock` row — `mode=real`, or `mode=fixed` with `offset_seconds` / `fixed_at`. Build it before the detectors because every detector is a comparison against it. **One clock, read by every service through `clock.now_ist()`:** one change moves the skip cutoff (POL-04), the ready-by and deliver-by checks (POL-16), the replacement deadline (POL-18) and all six detectors together, so the whole demo script is a sequence of clock jumps rather than an hour of waiting. Emit `clock.changed`.

2. **Table, enums and `raise_exception()` (OP-01).** `ops_exception` with `type`, `severity`, the nullable entity references, `detail` JSON, `suggested_action`, `state`, the four actor/timestamp columns, and a **unique `dedupe_key`**. `raise_exception()` upserts on that key, so one overdue delivery is one line in the feed, not sixty.

3. **The four pushed types (OP-01).** *Something happened.* The owning service raises the exception **in the same transaction as the event**, so an exception can never exist for a state change that rolled back, and a state change can never happen unseen:

| Type | Raised by |
|---|---|
| `cook_cancelled` | CD-03 / CK-04 |
| `order_with_no_safe_replacement` | RP-01, OR-01 |
| `failed_delivery` | DL-05 |
| `customer_reported_fault` | FC-01 |

4. **The six detected types (OP-01).** *Something **failed to** happen.* No event will ever fire for an absence, so a detector must notice it against the clock. This is the half that actually fulfils OP-01: a customer calls because lunch **did not arrive**, and a system that only reports events can never see that.

| Type | Condition |
|---|---|
| `cook_not_ready_by_buffer` | `now > ready_by − ready_buffer_minutes` and orders still `planned` |
| `rider_batch_not_picked_up` | `now > pickup_time` and batch still `waiting` |
| `delivery_overdue` | `now > deliver_by` and order not `delivered` |
| `rider_events_pending_sync` | no events received from a rider with open drops for longer than the threshold |
| `cook_near_or_over_capacity` | `assigned_portions >= max_meals_per_day × near_threshold` |
| `reconciliation_discrepancy` | the LG-06 checks fail |

5. **Detectors on the read path (DD-07, NFR-08).** `GET /ops/exceptions` runs `run_detectors(now_ist())` and upserts before it returns — **no background scheduler**. Two reasons, both decisive here: the feed is correct the *instant* Ops moves the demo clock forward (POL-19), which is what makes a day exercisable in a short session; and there is one fewer moving part in a one-hour build (NFR-08). The feed polls every 5 s (NFR-04, architecture §5.8), which is often enough for the detectors to count as "live", and every response carries `server_time` from the demo clock.

6. **Exception content (OP-02).** Every exception carries the affected orders, the affected customers, and a **suggested action** — the last being what turns a feed into a shift tool:

| Type | Suggested action |
|---|---|
| `cook_cancelled` | "Check reassignment outcomes; call customers with no safe replacement" |
| `order_with_no_safe_replacement` | "Call the customer and offer refund or credit" |
| `cook_not_ready_by_buffer` | "Call the cook; warn the rider of a possible delay" |
| `rider_batch_not_picked_up` | "Call the rider; consider reassigning the batch" |
| `delivery_overdue` | "Call the rider; pre-empt the customer with an apology and credit" |
| `failed_delivery` | "Call the customer; decide refund or credit" |
| `customer_reported_fault` | "Review the attribution evidence; confirm the compensation" |
| `rider_events_pending_sync` | "Call the rider to confirm deliveries; attribution will be undetermined until they sync" |
| `cook_near_or_over_capacity` | "Stop taking new subscriptions for this cook, or ask them to raise capacity" |
| `reconciliation_discrepancy` | "Inspect the offending transaction; post a reversing entry" |

7. **Acknowledge and resolve, kept distinct (OP-02).** `POST /ops/exceptions/{id}/acknowledge` records who and when and leaves the exception **visible**; `POST /ops/exceptions/{id}/resolve` records who, when and a note, and drops it from the open feed. Seen-and-owned is not done: during a busy lunch hour that difference is the difference between two people calling the same customer and nobody calling them. Emit both events.

8. **No auto-resolve (DD-06).** When a condition clears, the detector simply stops re-raising; the row stays open until a human closes it. A delivery that arrived at 13:40 is no longer overdue, but it **was**, and the customer may still call.

9. **Holiday calendar (OP-03, POL-10).** `GET`/`POST`/`DELETE /ops/holidays`. A holiday removes the date from `working_days()`, so it is never charged (POL-10) and never generates an order (OR-01) — one fact consumed everywhere, rather than a charge-then-refund path. **Guard (DD-05):** adding a holiday for a date whose orders already exist is rejected, with a message pointing at the cancellation flow; retroactively deleting a day that has been cooked and delivered would silently unbalance the books. Emit `holiday.added` / `holiday.removed`.

10. **Waiver route (OP-03 → SK-06, POL-07).** `POST /ops/adjustments/{id}/waive` is an Ops-facing route **over the SK service**. The rule — reversing entries, outcome change to early-skip, `forfeit.waived` — **lives in SK**; OP owns only the permission to invoke it and the reason text. One rule, one implementation.

11. **Overview screen (OP-03).** `GET /ops/overview`, polled: cooks with capacity and today's assigned portions, riders with batch progress, subscription counts, today's order counts by status, and the ledger balances. This is the "is today going well" screen; the exceptions feed is the "what is going wrong" screen — they answer different questions and stay separate.

12. **Ops UI shell (NFR-04).** The 5 s polled feed with detail panel and the two buttons, the 5 s polled overview, the holiday calendar, and a **persistent, prominent demo-clock banner** on every Ops screen. A clock that is silently fixed is a demo that confuses its own audience. No websockets anywhere.

## 5. Interfaces

**Exposes:** `raise_exception(session, type, entity, detail, suggested_action)` for the four pushed callers, `now_ist()` and `set_clock(...)` for every service, `working_days(start, end)` for SB/OR/SK, and `GET /ops/exceptions`, `POST /ops/exceptions/{id}/acknowledge`, `POST /ops/exceptions/{id}/resolve`, `GET`/`POST`/`DELETE /ops/holidays`, `GET /ops/overview`, `GET`/`POST /ops/clock`, `POST /ops/adjustments/{id}/waive`.

**Emits:** `exception.raised`, `exception.acknowledged`, `exception.resolved`, `holiday.added`, `holiday.removed`, `clock.changed`. `forfeit.waived` is emitted by **SK**, not here.

**Ledger:** **OP posts nothing.** Not one entry. The waiver's reversing entries are posted by SK, the discrepancy exception only *reports* what `LG.reconcile()` found, and a holiday prevents a charge rather than refunding one. A monitoring module that could move money would be a second truth about every rupee it watched.

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| Each of the four pushed types is raised by its originating service in the same transaction; a rolled-back state change leaves no exception | OP-01, design §10.1 |
| Each of the six detected types fires when the clock is advanced past its threshold, and not before | OP-01, OP-04, design §10.2 |
| Polling the feed ten times with the condition still true yields one row | OP-01, `dedupe_key`, design §10.3 |
| Acknowledge then resolve records both actors and both timestamps; an acknowledged exception stays in the open feed, a resolved one leaves it | OP-02, design §10.4 |
| A no-longer-true condition stops re-raising but does not auto-resolve | DD-06, design §10.5 |
| Adding a holiday for a date whose orders exist is rejected; a clean future date is accepted and leaves `working_days()` | DD-05, POL-10, design §10.6 |
| Advancing the clock past 20:00 flips SK's `classify()` for the next day — the clock genuinely drives the rules, not just the display | OP-04, POL-19, design §10.7 |
| The waiver route produces the identical outcome to calling SK directly — same reversing entries, same `forfeit.waived` event | OP-03, SK-06, POL-07 |
| An exception detail returns affected orders, affected customers and a non-empty suggested action for all ten types | OP-02 |

Spec test cases to satisfy: **OP-TC-01 … OP-TC-19** (`specifications/ops-monitoring/ops-monitoring-test-cases.md`).

**On acceptance criteria:** requirements §5.10 states **no acceptance criteria** for OP — unlike §5.1, §5.2, §5.3, §5.6, §5.7, §5.8 and §5.9, it carries no criteria block. OP is therefore validated against the criteria it **surfaces**: the **SK waiver criteria** (reached via OP-03's delegated route) and the **LG reconciliation criteria** (reached via the `reconciliation_discrepancy` exception). If those two pass *through* OP's surfaces, OP is doing its job.

## 7. Risks and watch-points

- **Reimplementing the waiver rule in OP** — the single highest-value mistake available in this module. Two implementations of POL-07 would drift, and the ledger would record whichever one the caller happened to reach. The route must contain no rule logic, only the call into SK and the reason text (§4.10).
- **A detector with no `dedupe_key`, or a key that includes the timestamp.** Either turns a 5 s poll into a flood that hides the one line Ops needed to see — which is the exact failure OP-01 exists to prevent. Key on type plus entity only.
- **Auto-resolving on a cleared condition** looks tidy and is wrong (DD-06). Guard: the detectors only ever call `raise_exception()`; no detector has a path to `resolve()`.
- **Moving the detectors onto a scheduler** "for performance" would break the one property that makes the demo work — the feed would lag the clock (DD-07). At seed scale the read-path cost is irrelevant.
- **A second clock.** Any `datetime.now()` left anywhere in the codebase silently exempts that rule from the demo clock and from every detector. Rider *device* timestamps are the one legitimate exception (DL-03, architecture §5.1), stored as received alongside the server receive time.
- **A holiday added for a date that already has orders** would unbalance delivered-and-paid books (DD-05); the guard is server-side, not a disabled button.
- **Websockets.** Tempting for a "live" feed; out of scope by NFR-04 and unnecessary at 5 s.

## 8. Done when

- [ ] `clock.py` drives every service through `now_ist()`, and advancing it past 20:00 flips SK's classification.
- [ ] The demo time is shown prominently and persistently on every Ops screen.
- [ ] All four pushed types are raised by their owning services inside the same transaction as the event.
- [ ] All six detectors run on the read path of `GET /ops/exceptions` and fire only past their thresholds.
- [ ] `dedupe_key` is unique and ten polls of a standing condition yield one row.
- [ ] Every exception carries affected orders, affected customers and its suggested action from the §4.6 table.
- [ ] Acknowledge and resolve are separate endpoints with separate actor/timestamp columns; nothing auto-resolves.
- [ ] Holiday CRUD works, feeds `working_days()`, and rejects a date whose orders exist.
- [ ] `POST /ops/adjustments/{id}/waive` delegates to SK and contains no rule logic.
- [ ] `GET /ops/overview` returns cooks, riders, subscriptions, today's order counts and ledger balances, polled.
- [ ] OP posts no ledger entries.
- [ ] OP-TC-01 … OP-TC-19 and the nine tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| OP-01 | §4.2 store and `raise_exception()`, §4.3 four pushed types, §4.4 six detected types, §4.5 read-path detectors |
| OP-02 | §4.6 affected orders/customers + suggested action, §4.7 distinct acknowledge and resolve, §4.8 no auto-resolve |
| OP-03 | §4.9 holiday calendar, §4.10 waiver route delegating to SK, §4.11 overview of cooks, riders, subscriptions |
| OP-04 | §4.1 demo clock, §4.12 persistent clock banner |
| SK-06 | §4.10 — rule in SK, route in OP |
| POL-07 | §4.10 waiver recorded in ledger and event log **by SK** |
| POL-10 | §4.9 holidays feed `working_days()`; not charged, no orders |
| POL-19 | §4.1 one clock drives every cutoff and every detector |
| NFR-04 | §4.5, §4.12 — 5 s polling, no websockets |
| DD-05 | §4.9 guard on a date whose orders exist |
| DD-06 | §4.8 never auto-resolved |
| DD-07 | §4.5 detectors on the read path, not a scheduler |
| EV-01 | §5 — six events emitted; `forfeit.waived` emitted by SK |
| NFR-08 | §4.5 one fewer moving part |
