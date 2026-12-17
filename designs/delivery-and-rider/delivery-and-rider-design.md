# Delivery and Rider — Design

Spec: `specifications/delivery-and-rider/delivery-and-rider-spec.md`
Requirements: DL-01 … DL-05 · NFR: NFR-04, NFR-05 · Related: OR-03, EV-01, FC-02

---

## 1. What this module owns

The rider's batch view, the three delivery events (picked up, delivered, failed), handoff mode, and the offline queue with its idempotent sync. It is the only module with a meaningful client-side design, because DL-03 requires the app to work in an IT-park basement.

## 2. Domain model slice

`rider`, `delivery_event` (`data-model.md` §3.6), writing `order.status` and `batch.status`.

The `delivery_event` row carries **two timestamps**: `device_ts` (the rider's device, supplied by the client) and `received_at` (the server clock, set on arrival). Keeping both is what lets fault attribution distinguish "delivered late" from "synced late" (FC-02) and lets Ops detect events pending sync for too long (OP-01). Collapsing them into one would destroy exactly the evidence those two requirements need.

## 3. The batch view (DL-01)

`GET /riders/{id}/batch?date=` — polled every 15 s (NFR-04).

```json
{ "server_time": "2026-12-17T11:48:00",
  "batch_id": 7, "zone": "koramangala",
  "pickups": [
    {"cook_id": 3, "name": "Latha", "address": "...", "portions": 8,
     "ready_at": "11:12", "state": "picked_up"},
    {"cook_id": 9, "name": "Sushma", "address": "...", "portions": 4,
     "ready_at": null, "state": "waiting"}
  ],
  "drops": [
    {"order_id": 412, "customer": "Anil", "address": "...", "portions": 3,
     "deliver_by": "13:00", "status": "picked_up"}
  ] }
```

Pickups are grouped per kitchen and ordered so each kitchen is visited once (OR-03); drops follow in a stable address order. The response includes each order's **server-known status**, which is what the device reconciles its local queue against: anything the server already knows is cleared from "pending sync" even if the original response was lost.

## 4. Offline design (DL-03)

### On the device

1. Every action writes a record to local storage **first**, with a client-generated UUID (`client_event_id`) and the device timestamp — generated on the device, so it exists before any network call is attempted.
2. The record is rendered immediately with a **pending sync** badge. The rider always sees that the update has been marked (DL-03's last sentence), whether or not it has reached the server.
3. The queue is persisted, so it **survives an app reload** — the acceptance criterion. Nothing is held only in memory.
4. A sync loop flushes the queue whenever the browser reports online, and on every successful poll. On success the badge clears; on failure the record stays queued and is retried.
5. The queue is a FIFO, but each event is independent — one rejected event never blocks the ones behind it.

### On the server

```
POST /delivery-events/sync {events: [...]}
for e in events:                          # each in its own savepoint
    existing = find(client_event_id = e.client_event_id)
    if existing: results.append(replayed, existing)       # no new row, no error
    else:
        insert delivery_event(...)
        apply to order/batch status
        post ledger entries if delivered
        emit event
        results.append(applied)
return {results: [...]}                   # 200 even if some were rejected
```

The unique index on `client_event_id` **is** the idempotency mechanism. A replay inserts nothing and returns the original outcome with `status: replayed`, so re-sending the whole queue produces no duplicates — the second acceptance criterion — and the device can clear its badges from the response either way.

The sync endpoint returns 200 even when individual events are rejected, with a per-event verdict. A rider in a basement cannot debug a 400; a partial success they can see is strictly better than an all-or-nothing failure.

**Ordering within a replay.** Events are applied in `device_ts` order within one sync call, so a queue flushed as `[picked_up, delivered]` cannot be applied backwards. An event arriving for an order already past that state is recorded (the row is the evidence) but does not move the status backwards.

## 5. Events and their effects

| Type | Order status | Also |
|---|---|---|
| `picked_up` | `picked_up` | batch marked in progress; the order can no longer be cancelled (CD-03) |
| `delivered` | `delivered` | ledger postings fire (see §6); `handoff_mode` required |
| `failed` | `failed` | `failure_reason` required; Ops exception raised (DL-05, OP-01) |

**Handoff mode (DL-04)** is a required field on `delivered`: `hand` (door/hand delivery) or `reception` (offices that do not allow riders past reception). It is captured because it is the first thing asked when a customer reports a missing meal (FC-01), and reconstructing it afterwards is impossible.

## 6. Ledger postings (LG-04)

On **delivered**, the meal is finally consumed and the advance is released:

| Account | Dr | Cr |
|---|---|---|
| `customer_advance` | price | |
| `cook_payable` | | price − commission |
| `commission_revenue` | | commission |

On **failed**: no posting at delivery time. The order enters the fault path (FC), which decides compensation and who bears it; posting here and reversing there would put two modules in charge of the same rupee.

Rider pay is a cost to Dabba (FC-04) and is posted as `rider_cost` Dr / `cash` Cr when riders are paid. Rider payment scheduling is not part of the slice; the account exists (LG-03) and is used for rider-fault absorption.

## 7. Exceptions raised for Ops (OP-01)

- `rider_batch_not_picked_up` — batch still `waiting` past the pickup time.
- `delivery_overdue` — `now > deliver_by` and the order is not `delivered`.
- `failed_delivery` — on every `failed` event, with the reason.
- `rider_events_pending_sync` — detected as `received_at − device_ts > threshold` on arrival, and as "no sync from this rider since X" on the polled detector.

The last one is the subtle one: the server cannot see an event that never arrived. The detector therefore watches the **silence** — a rider with undelivered orders and no events received for longer than the threshold — rather than waiting for data that is, by definition, stuck on the device.

## 8. Acceptance criteria walkthrough

| Criterion | How the design satisfies it |
|---|---|
| Offline, 3 marked delivered → pending sync, survive an app reload | each action is written to persistent local storage with its UUID before any network attempt; the badge renders from local state, not from a server response |
| Connectivity returns → all 3 sync once; re-sending the queue produces no duplicates | one `POST /delivery-events/sync`; the unique `client_event_id` index makes the second send return `replayed` for all three with no inserts |

## 9. Tests this module must carry (NFR-07)

1. Sync 3 events → 3 `applied`; re-send the identical payload → 3 `replayed`, row count unchanged.
2. A mixed queue where one event is invalid returns per-event verdicts and still applies the rest.
3. `delivered` requires `handoff_mode`; `failed` requires `failure_reason`.
4. `device_ts` and `received_at` are both stored and differ when a queue is flushed late.
5. A `delivered` event posts the three ledger lines and the transaction balances.
6. An out-of-order replay (`delivered` then `picked_up`) does not regress the order status.

## 10. Traceability

| ID | Design element |
|---|---|
| DL-01 | `GET /riders/{id}/batch` with per-kitchen pickups and ordered drops |
| DL-02 | `delivery_event` rows with device and server timestamps |
| DL-03 | local-first queue, persisted, pending-sync badge, unique `client_event_id`, per-event sync verdicts |
| DL-04 | `handoff_mode` required on delivery |
| DL-05 | `failed` type with `failure_reason` + Ops exception |
| NFR-04 | polling, 15 s |
| NFR-05 | idempotent single and batch endpoints |
| FC-02 | both timestamps preserved as attribution evidence |
