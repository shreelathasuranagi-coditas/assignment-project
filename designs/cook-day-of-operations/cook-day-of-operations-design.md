# Cook Day-of Operations — Design

Spec: `specifications/cook-day-of-operations/cook-day-of-operations-spec.md`
Requirements: CD-01 … CD-03 · Related: POL-16, OR-04, FC-02, RP

---

## 1. What this module owns

The cook's view of the day being cooked, the `ready` timestamp, and cook-initiated cancellation before pickup. It owns no new tables — it writes to `order.ready_at` and `order.status`, and delegates cancellation consequences to RP.

The spec records that requirements section 5.5 states no acceptance criteria for CD. The design is therefore validated against the criteria that consume its output: FC-02's attribution criteria (which read `ready_at` against `ready_by`) and RP's reassignment criterion (which is triggered by CD-03).

## 2. The day view (CD-01)

`GET /cooks/{id}/today?date=` — polled every 15 s (NFR-04). One response, built to be cooked from:

```json
{ "server_time": "2026-12-17T10:42:00",
  "date": "2026-12-17",
  "ready_by": "2026-12-17T11:15:00",
  "minutes_to_ready_by": 33,
  "capacity": {"max": 10, "assigned": 8},
  "meal": {"description": "Dal, rice, 2 roti, sabzi", "diet_tags": ["veg"],
           "allergen_tags": []},
  "totals": {"orders": 5, "portions": 8},
  "orders": [
    {"id": 412, "portions": 3, "status": "planned", "batch_id": 7,
     "notes": {"diet": ["veg", "jain"], "allergens_to_avoid": ["peanut"]}}
  ],
  "batches": [{"id": 7, "zone": "koramangala", "rider": "Imran",
               "pickup_from": "11:30"}] }
```

Three deliberate choices:

- **Portions are shown separately from orders.** The cook cooks portions (8), not orders (5). Showing only the order count is how a cook under-cooks for a flatmate subscription.
- **Allergen notes are per order, phrased as a prohibition** (`allergens_to_avoid`), not as the eater's medical profile. The cook needs the instruction, not the diagnosis.
- **The countdown is computed from `server_time`** (the demo clock), so it stays correct when Ops moves the clock during a demo.

## 3. Marking ready (CD-02)

```
POST /orders/{id}/ready
    order.ready_at = clock.now_ist()
    order.status   = ready
    emit event order.ready {ready_by, ready_at, late_by_minutes}
```

The server sets the timestamp — the client never supplies it. This is the evidence half of FC-02's kitchen-fault test, and a client-supplied time would make it a claim rather than evidence. (The rider's device timestamps are the explicit exception, DL-03, and they are stored alongside a server receive time precisely so the difference stays visible.)

A bulk form, `POST /cooks/{id}/ready-all?date=`, marks every planned order of the day ready in one transaction — in practice a cook finishes a batch of tiffins at once, and five taps on a phone in a kitchen is five chances to miss one.

Marking ready after `ready_by` is allowed and recorded, not blocked. The lateness is a fact for attribution, not an error to prevent.

## 4. Cancelling (CD-03)

Two endpoints: `POST /cooks/{id}/cancel-day` and `POST /orders/{id}/cancel`.

```
guard: order.status must be in (planned, ready)
       once picked_up, reject ORDER_NOT_CANCELLABLE   # "before pickup"
for each affected order:
    release the cook's capacity for the day
    order.status = cancelled
    emit event order.cancelled_by_cook {reason}
    hand to RP.reassign(order)              # RP-01
raise ops exception cook_cancelled          # RP-05, OP-01
return the per-order outcome
```

"Before pickup" is enforced per order, not per day: if the rider has already collected three of a cook's five tiffins, those three cannot be cancelled and the other two can.

A whole-day cancellation also inserts a `cook_unavailability` row (CK-04), so re-running order generation for that date will not recreate the orders.

The response returns what happened to every order — reassigned to whom, or sent to the refund-or-credit path — because the cook is the person who most wants to know whether their customers are covered.

## 5. Events emitted (EV-01)

| Event | Payload |
|---|---|
| `order.ready` | ready_by, ready_at, late_by_minutes |
| `order.cancelled_by_cook` | reason, portions |
| `cook.day_cancelled` | date, reason, order_ids |

## 6. Ledger

None. A cancelled order is never paid for (RP-04), and because postings happen at delivery or forfeit rather than at generation, nothing needs reversing.

## 7. Exceptions raised for Ops (OP-01)

- `cook_cancelled` — on any cancellation.
- `cook_not_ready_by_buffer` — raised by the OP detector when `now > ready_by − ready_buffer_minutes` and orders are still `planned`. This module supplies `ready_at`/`status`; OP evaluates the condition.

## 8. Tests this module must carry (NFR-07)

1. `ready` sets `ready_at` from the demo clock, not from the request.
2. Marking ready at 11:40 against a ready_by of 11:15 is accepted and records `late_by_minutes = 25` — and a later late report attributes to the kitchen (FC-02 criterion).
3. Cancelling an order already `picked_up` → `ORDER_NOT_CANCELLABLE`.
4. Cancelling the day releases capacity and calls RP for every order.
5. The day view reports portions and orders separately for a 3-eater subscription.

## 9. Traceability

| ID | Design element |
|---|---|
| CD-01 | `GET /cooks/{id}/today` with meal, portion counts, per-order diet/allergen notes, batch |
| CD-02 | `POST /orders/{id}/ready`, server-timestamped; bulk variant |
| CD-03 | per-order status guard, capacity release, delegation to RP |
| POL-16 | `ready_by` 11:15 drives the countdown and the lateness record |
| OR-04 | `ready_by`/`deliver_by` read from the order, never recomputed |
| FC-02 | `ready_at` is the kitchen-side evidence |
| RP-01 | cancellation delegates rather than reimplementing |
