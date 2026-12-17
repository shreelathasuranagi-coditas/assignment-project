# Delivery and Rider — Implementation Plan

Module prefix: **DL** · Build position: **9 of 11** (built after the order exists, is ready and is batched — a rider can only carry what OR, CD and RP have already settled)
Sources: `requirements.md` §5.7, NFR-04, NFR-05 · `specifications/delivery-and-rider/delivery-and-rider-spec.md` · `specifications/delivery-and-rider/delivery-and-rider-test-cases.md` · `designs/delivery-and-rider/delivery-and-rider-design.md`
Cross-cutting design: `designs/architecture.md` §5.5 · `designs/data-model.md` §3.6 · `designs/api-contract.md` §2.7 · related OR-03, EV-01, FC-02

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**Built here:** the `rider` and `delivery_event` tables, the polled batch view, the three delivery event types with their effects on order and batch status, handoff mode, failed-delivery reporting, the idempotent single and batch sync endpoints, the delivery ledger posting, and — uniquely in this build — a real device-side design: a persistent local queue, a pending-sync badge and a sync loop under `frontend/src/roles/rider/`.

This is **the only module with a meaningful client-side design**, because DL-03 requires the app to work in an IT-park basement (design §1). Everywhere else the browser is a thin view over the server; here the device is the first writer and the server is the second, and the plan treats it that way.

**Not built here:** the ledger mechanics (LG owns `post()` and the posting functions; DL calls the delivery one), fault attribution and compensation (FC decides what a `failed` delivery costs and who bears it), the Ops exception feed itself (OP renders it; DL names the four exceptions it raises), rider pay scheduling (out of the slice — `rider_cost` exists for rider-fault absorption only), and batch formation (OR-03 builds the batch; DL reads it).

## 2. Dependencies

| Needs first | Why |
|---|---|
| EV (`emit()`) | `order.picked_up`, `order.delivered`, `order.delivery_failed`, each with the rider as actor (EV-01) |
| LG (`post()`, the delivery posting function, `commission()`) | the three delivery lines on `delivered` (LG-04) |
| OR | `batch`, `order.batch_id`, `deliver_by`, zone grouping — a batch to show at all (OR-03) |
| CD | `order.ready_at` and the `ready` state the pickup list reads; CD-03's "cannot be cancelled after pickup" is enforced from the `picked_up` event written here |
| RP | replaced-away orders must already be off the batch before a rider sees it |
| `clock.py` (`now_ist()`) | `received_at` is server-clock-sourced; `device_ts` never is (A-05) |

**Depended on by:** FC (reads both timestamps as attribution evidence, FC-02), OP (the four exceptions of §4 step 8), LG (the delivery posting is triggered from here).

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Models | `backend/app/models/delivery.py` | `Rider`, `DeliveryEvent` per `data-model.md` §3.6; `DeliveryEventType` (`picked_up`, `delivered`, `failed`) and `HandoffMode` (`hand`, `reception`) enums; **unique index on `client_event_id`** |
| Service | `backend/app/services/delivery.py` | `apply_event(session, payload)` — validate, insert, move status, post, emit; `sync_events(session, events)` — per-event savepoint loop; `get_batch(rider_id, date)` |
| Repository | `backend/app/repo/delivery.py` | `find_by_client_event_id()`, insert, batch/drop selects |
| Router | `backend/app/routers/delivery.py` | the three endpoints of `api-contract.md` §2.7, each with an explicit `response_model` (NFR-02) |
| Detectors | `backend/app/services/exceptions.py` (DL rows) | `rider_batch_not_picked_up`, `delivery_overdue`, `failed_delivery`, `rider_events_pending_sync` |
| Tests | `backend/tests/test_delivery.py` | §6 |
| Frontend — batch view | `frontend/src/roles/rider/Batch.tsx` | pickups grouped per kitchen, drops in order; polls `GET /riders/{id}/batch` every 15 s (NFR-04) |
| Frontend — action sheets | `frontend/src/roles/rider/DeliverSheet.tsx`, `FailSheet.tsx` | handoff mode choice (DL-04); failure reason capture (DL-05) |
| Frontend — **persistent local queue** | `frontend/src/roles/rider/queue.ts` | `enqueue(action)` generates the `client_event_id` UUID and `device_ts` and writes to persistent local storage **before any network call**; `list()`, `clear(client_event_id)`; the store is the single source of truth for "marked" |
| Frontend — **pending-sync badge** | `frontend/src/roles/rider/PendingBadge.tsx` | renders from local queue state, never from a server response, so a marked order reads "pending sync" with no network and after a reload |
| Frontend — **sync loop** | `frontend/src/roles/rider/sync.ts` | flushes the queue on `online` and on every successful poll; clears a record on `applied` **or** `replayed`; reconciles against the server-known status in the batch response |

## 4. Build sequence

1. **Tables and enums (DL-02, NFR-05).** `rider`; `delivery_event` with `client_event_id` **unique**, `order_id`/`batch_id` nullable, `type`, `handoff_mode`, `failure_reason`, `device_ts`, `received_at`. Store **both** timestamps. Collapsing them into one would destroy exactly the evidence FC-02 (delivered late vs synced late) and OP-01 (pending sync for too long) need; there is no later way to recover the gap.
2. **Batch view (DL-01, OR-03, NFR-04).** `GET /riders/{id}/batch?date=` returns pickups grouped per kitchen so each kitchen is visited once, drops in a stable address order, and — the load-bearing field — **each order's server-known status**. That field is what the device reconciles its queue against: anything the server already knows is cleared from pending sync even when the original response was lost. Polled at 15 s; no websocket (NFR-04).
3. **Device-side offline queue (DL-03).** Every rider action writes a record to **persistent local storage first**, carrying a client-generated `client_event_id` UUID and the device timestamp, generated on the device so it exists before any network attempt. The record renders immediately with a pending-sync badge drawn from local state. Because the queue is persisted and the badge reads local state, three deliveries marked offline survive an app reload — that is the first acceptance criterion, satisfied by construction rather than by a retry. The queue is FIFO but each event is independent: one rejected event never blocks the ones behind it.
4. **Sync loop (DL-03).** Flush on `online` and on every successful poll. A record is cleared on `applied` **or** `replayed` — both mean the server holds it. On failure the record stays queued and is retried; nothing is ever silently dropped, so the rider can always see whether an update has been marked.
5. **Server-side idempotent apply (NFR-05, architecture §5.5).** `POST /delivery-events` for one event, `POST /delivery-events/sync` for the queue. Per event, in its own savepoint: look up `client_event_id`; if found, return `replayed` with the original outcome and **insert nothing**; otherwise insert, apply, post, emit, return `applied`. The unique index on `client_event_id` **is** the idempotency mechanism — not a guard bolted on top of one — so re-sending a whole queue produces no duplicates (the second acceptance criterion). The sync endpoint returns **200 even when individual events are rejected**, with a per-event verdict: a rider in a basement cannot debug a 400, and one bad row must never block the queue.
6. **Ordering and non-regression (DL-03).** Within one sync call, events are applied in **`device_ts` order**, so a queue flushed as `[picked_up, delivered]` cannot be applied backwards. An event arriving for an order already past that state is still **recorded** — the row is the evidence — but **never moves the status backwards**.
7. **Event effects (DL-02, DL-04, DL-05, CD-03).** `picked_up` → order `picked_up`, batch marked in progress, and the order can no longer be cancelled (CD-03). `delivered` → order `delivered`, **`handoff_mode` required** (`hand` or `reception`), because it is the first thing asked when a customer reports a missing meal (FC-01) and cannot be reconstructed afterwards. `failed` → order `failed`, **`failure_reason` required**, Ops exception raised (DL-05). Each effect emits its EV-01 event with the rider as actor.
8. **Ledger posting on `delivered` (LG-04).** Call LG's delivery posting: Dr `customer_advance` price, Cr `cook_payable` price − commission, Cr `commission_revenue` commission — the advance released meal by meal. **No posting on `failed`**; see §5.
9. **Ops exceptions (OP-01).** `rider_batch_not_picked_up`, `delivery_overdue`, `failed_delivery`, and `rider_events_pending_sync` — the last detected both as `received_at − device_ts > threshold` on arrival and, on the polled detector, as **silence**: a rider with undelivered orders and no events received for longer than the threshold. The server cannot see an event that never arrived, so the detector watches the silence rather than waiting for data that is, by definition, stuck on a device.

## 5. Interfaces

**Exposes:** `GET /riders/{id}/batch?date=`, `POST /delivery-events`, `POST /delivery-events/sync`; `apply_event()`, `sync_events()` for FC and OP to read against.
**Emits (EV-01):** `order.picked_up`, `order.delivered` (payload carries `handoff_mode`), `order.delivery_failed` (payload carries `failure_reason`) — all with `device_ts` and `received_at` as values in the payload, not as references.
**Ledger postings (LG-04):** on `delivered`, three lines — Dr `customer_advance`, Cr `cook_payable`, Cr `commission_revenue`.
**No posting on `failed`.** The order enters the FC path, which decides compensation and who bears it. Posting here and reversing there would put two modules in charge of the same rupee.

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| Sync 3 events → 3 `applied`; re-send the identical payload → 3 `replayed`, row count unchanged | DL-03 AC 2, NFR-05, design §9.1 |
| A mixed queue with one invalid event returns per-event verdicts, HTTP 200, and still applies the rest | DL-03, design §9.2 |
| `delivered` without `handoff_mode` is rejected; `failed` without `failure_reason` is rejected | DL-04, DL-05, design §9.3 |
| `device_ts` and `received_at` are both stored and differ when a queue is flushed late | DL-03, FC-02, design §9.4 |
| A `delivered` event posts the three ledger lines and the transaction balances | LG-04, design §9.5 |
| An out-of-order replay (`delivered` then `picked_up`) records both rows but does not regress the order status | DL-03, design §9.6 |
| Marking 3 orders offline writes 3 persisted queue records with UUIDs before any request, and the badges render after a reload | DL-03 AC 1 |
| The batch response's server-known status clears a pending badge whose original response was lost | DL-01, DL-03 |
| A `failed` event posts nothing to the ledger | design §6 |

Spec test cases to satisfy: **DL-TC-01 … DL-TC-11** (`specifications/delivery-and-rider/delivery-and-rider-test-cases.md`).

## 7. Risks and watch-points

- **Generating the `client_event_id` server-side, or after the network call.** Either defeats DL-03 entirely: the id must exist on the device before any request, because in the basement there is no request. Guard: `queue.ts` is the only place that mints it, and it mints it on the write to storage.
- **Holding the queue in memory.** An in-memory queue passes a demo and fails the reload criterion. Persistent local storage only.
- **A badge driven by server response.** The badge must render from local state; derived from a response it would go blank exactly when the rider is offline and needs it most.
- **An all-or-nothing sync.** A 400 on the batch endpoint would strand a whole queue behind one bad row. The endpoint returns 200 with per-event verdicts; keep it that way.
- **Treating `replayed` as an error on the device.** It means the server holds the event; the record must be cleared, or badges never go away after a retry.
- **Collapsing the two timestamps** to "simplify" the model. It is the one irreversible loss in this module (FC-02, OP-01).
- **Clock skew on `device_ts`.** It is the rider's device time and is trusted only for ordering within a sync and as attribution evidence alongside `received_at` — never as the server's record of arrival.

## 8. Done when

- [ ] `delivery_event` migrates with a **unique** index on `client_event_id` and both timestamp columns.
- [ ] `GET /riders/{id}/batch` returns per-kitchen pickups, ordered drops and each order's server-known status, polled at 15 s.
- [ ] A rider action writes a UUID-bearing record to persistent local storage before any network call, and the pending-sync badge survives an app reload.
- [ ] Re-sending a synced queue returns `replayed` for every event and inserts no rows.
- [ ] The sync endpoint returns 200 with per-event verdicts when one event is invalid.
- [ ] Events apply in `device_ts` order and never regress an order's status.
- [ ] `delivered` requires `handoff_mode`; `failed` requires `failure_reason`.
- [ ] `delivered` posts the three ledger lines; `failed` posts nothing.
- [ ] The four Ops exceptions fire, `rider_events_pending_sync` from silence as well as from the timestamp gap.
- [ ] DL-TC-01 … DL-TC-11 and the nine tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| DL-01 | §4.2 batch view, pickups per kitchen, ordered drops |
| DL-02 | §4.1 two timestamps, §4.7 event effects |
| DL-03 | §4.3 persisted local queue + badge, §4.4 sync loop, §4.5 unique-index idempotency and per-event verdicts, §4.6 `device_ts` ordering |
| DL-04 | §4.7 `handoff_mode` required on `delivered` |
| DL-05 | §4.7 `failure_reason` required on `failed`, §4.9 `failed_delivery` exception |
| OR-03 | §4.2 one batch, several kitchens, visited once |
| EV-01 | §5 three emitted events with rider actor |
| FC-02 | §4.1 both timestamps kept as attribution evidence; §5 no posting on `failed` |
| LG-04 | §4.8 three delivery lines |
| OP-01 | §4.9 four exceptions, silence-based pending-sync detector |
| NFR-04 | §4.2 15 s polling, no websockets |
| NFR-05 | §4.5 idempotent single and batch endpoints |
| NFR-07 | §6 |
| NFR-08 | no sync framework or service worker — a storage-backed queue and a unique index are the whole offline design |
