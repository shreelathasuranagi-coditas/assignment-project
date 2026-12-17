# Ops Monitoring — Design

Spec: `specifications/ops-monitoring/ops-monitoring-spec.md`
Requirements: OP-01 … OP-04 · Policy: POL-07, POL-10, POL-19 · Related: SK-06 · NFR: NFR-04

---

## 1. What this module owns

The live exceptions feed, its acknowledge/resolve workflow, the holiday calendar, the Ops waiver command, and the demo clock. Ops's stated need is to **learn about problems before the customer calls**, and every design choice here is measured against that.

The spec records that requirements section 5.10 states no acceptance criteria. The criteria this module is validated against are the ones it surfaces: the SK waiver criteria (via OP-03) and the LG reconciliation criteria (via the discrepancy exception).

## 2. Two sources of exceptions

This is the central design decision. The ten OP-01 exception types divide into two kinds, and they cannot be produced the same way:

**Pushed — something happened.** A service raises the exception in the same transaction as the event.

| Type | Raised by |
|---|---|
| `cook_cancelled` | CD-03 / CK-04 |
| `order_with_no_safe_replacement` | RP-01, OR-01 |
| `failed_delivery` | DL-05 |
| `customer_reported_fault` | FC-01 |

**Detected — something *failed to* happen.** No event will ever fire; a detector must notice an absence against the clock.

| Type | Condition |
|---|---|
| `cook_not_ready_by_buffer` | `now > ready_by − ready_buffer_minutes` and orders still `planned` |
| `rider_batch_not_picked_up` | `now > pickup_time` and batch still `waiting` |
| `delivery_overdue` | `now > deliver_by` and order not `delivered` |
| `rider_events_pending_sync` | no events received from a rider with open drops for longer than the threshold |
| `cook_near_or_over_capacity` | `assigned_portions >= max_meals_per_day × near_threshold` |
| `reconciliation_discrepancy` | the LG-06 checks fail |

The detected half is the half that actually fulfils OP-01's purpose. A customer calls because their lunch *did not arrive* — an absence. A system that only reports events can never see that.

**Detectors run on the read path.** `GET /ops/exceptions` evaluates every detector against the demo clock before returning, upserting rows by `dedupe_key`. No background scheduler, which means: the feed is correct the instant Ops moves the demo clock forward (POL-19) — essential for exercising a day in a short session — and there is one fewer moving part in a one-hour build (NFR-08). The feed is polled every 5 s (NFR-04), so the detectors run often enough to be "live".

**Deduplication.** Each exception carries a unique `dedupe_key` (`delivery_overdue:order:412`). A detector firing on every poll upserts the same row rather than creating a new one each time, so an overdue delivery is one line in the feed, not sixty.

## 3. Exception content (OP-02)

Every exception carries the affected orders, the affected customers, and a **suggested action** — the last being what turns a feed into a shift tool:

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

**Acknowledge and resolve are distinct** (OP-02): acknowledge means "I have seen this and I am on it" (it stops being a surprise, stays visible, and records who took it); resolve means "it is handled" with a note. During a busy lunch hour the difference between seen-and-owned and done is the difference between two people calling the same customer and nobody calling them.

Exceptions are **never auto-resolved** by the condition clearing. A delivery that arrives at 13:40 is no longer overdue, but it *was*, and the customer may still call. The detector stops re-raising; a human closes it.

## 4. Holiday calendar (OP-03, POL-10)

`GET/POST/DELETE /ops/holidays`. A holiday removes the date from `working_days()`, which means it is not charged (POL-10) and generates no orders (OR-01) — one fact, consumed everywhere, rather than a charge-then-refund path.

Guard: adding a holiday for a date whose orders already exist is rejected with a message pointing at the cancellation flow. Retroactively deleting a day that has been cooked and delivered would silently unbalance the books.

## 5. Waiver (OP-03 → SK-06, POL-07)

`POST /ops/adjustments/{id}/waive` is an Ops-facing route over the SK service. The rule lives in SK (reversing entries, outcome change, event); OP owns only the permission to invoke it and the reason text. One rule, one implementation.

## 6. Demo clock (OP-04, POL-19)

`GET /ops/clock` and `POST /ops/clock` with `{mode: real|fixed, fixed_at?, advance_seconds?}`.

Every service reads `clock.now_ist()`, so a single clock change moves the cutoff (POL-04), the ready-by and deliver-by checks (POL-16), the replacement deadline (POL-18) and every detector in §2 together. The demo script — subscribe, skip at 19:59, skip at 20:01, generate the day, cancel a cook, deliver offline, report a fault, close the week — is then a sequence of clock jumps rather than an hour of waiting.

The Ops UI shows the current demo time prominently and persistently. A clock that is silently fixed is a demo that confuses its own audience.

## 7. Overview (OP-03)

`GET /ops/overview` — polled: cooks with capacity and today's assigned portions, riders with batch progress, subscription counts, today's order counts by status, and the ledger balances. It is the "is today going well" screen; the exceptions feed is the "what is going wrong" screen.

## 8. Endpoints

See `api-contract.md` §2.10.

## 9. Events emitted (EV-01)

`exception.raised`, `exception.acknowledged`, `exception.resolved`, `holiday.added`, `holiday.removed`, `clock.changed`, `forfeit.waived` (emitted by SK).

## 10. Tests this module must carry (NFR-07)

1. Each of the four pushed types is raised by its originating service in the same transaction.
2. Each of the six detected types fires when the clock is advanced past its threshold, and not before.
3. Dedupe: polling the feed ten times with the condition still true yields one row.
4. Acknowledge then resolve records both actors and timestamps; a resolved exception leaves the open feed.
5. A no-longer-true condition stops re-raising but does not auto-resolve.
6. Adding a holiday for a generated date is rejected.
7. Advancing the clock past 20:00 flips `classify()` for the next day — the clock genuinely drives the rules.

## 11. Traceability

| ID | Design element |
|---|---|
| OP-01 | all ten types, split into pushed and detected; detectors on the read path |
| OP-02 | affected orders/customers + suggested action; separate acknowledge and resolve |
| OP-03 | waiver route delegating to SK; holiday CRUD; overview of cooks, riders, subscriptions |
| OP-04 | `GET`/`POST /ops/clock`, read by every service through `clock.now_ist()` |
| POL-07 | waiver implemented in SK, recorded in ledger and event log |
| POL-10 | holidays feed `working_days()` |
| POL-19 | one clock drives every cutoff and detector |
