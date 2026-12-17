# Event Log — Design

Spec: `specifications/event-log/event-log-spec.md`
Requirements: EV-01 · Related: POL-07, DL-02, DL-03, FC-02, FC-05, OP-01, OP-02, NFR-05, NFR-07

---

## 1. What this module owns

One append-only table and one write function. It is the system's memory: the evidence base for fault attribution (FC-02, FC-05), the audit trail for every policy decision, and a source for the Ops feed (OP-01).

The spec records that requirements section 5.11 states no acceptance criteria. The log is validated indirectly, through the FC attribution criteria that read it and the DL idempotency criteria that depend on events not duplicating.

## 2. The table

`event` (`data-model.md` §3.9): `id` (monotonic), `type`, `actor_type`, `actor_id`, `entity_type`, `entity_id`, `payload` (JSON), `occurred_at`, `recorded_at`.

**Append-only means no update and no delete function exists** in the repository — not merely no caller. The same discipline as the ledger (LG-02), for the same reason: a record that can be edited is not evidence.

**Two timestamps.** `occurred_at` is when the thing happened (the demo clock; for rider events, the device timestamp from DL-03); `recorded_at` is when the server stored it. For everything except offline rider events they are equal. For offline events the gap is the whole point: it is how FC-02 tells "delivered late" from "synced late", and how OP-01 detects events pending sync for too long. A single timestamp column would erase the distinction that two separate requirements depend on.

## 3. The write rule

```
def emit(session, type, actor, entity, payload, occurred_at=None):
    session.add(Event(type=type,
                      actor_type=actor.type, actor_id=actor.id,
                      entity_type=entity.type, entity_id=entity.id,
                      payload=payload,
                      occurred_at=occurred_at or clock.now_ist(),
                      recorded_at=clock.now_ist()))
```

**Called inside the caller's transaction, never after it.** If the state change commits and the event does not, the audit trail is a lie; if the event commits and the state change rolls back, it is a different lie. One transaction makes both impossible — this is architectural principle A-02.

**Events are not a message bus.** Nothing subscribes; no handler reacts. Services call each other directly (CD calls RP, RP calls LG). Making the event log a dispatcher would turn every business rule into an async chain, which is the wrong trade for a one-hour build (NFR-08) and would make the ordering guarantees in RP and LG much harder to hold.

## 4. The event catalogue (EV-01)

EV-01 names skip, cancel, reassign, ready, picked up, delivered, fault and waiver. The full set, by module:

| Module | Events |
|---|---|
| CK | `cook.registered`, `cook.capacity_changed`, `cook.menu_published`, `cook.price_changed`, `cook.unavailable` |
| SB | `customer.registered`, `eater.added`, `subscription.created`, `trial.claimed`, `trial.rejected` |
| SK | `skip.requested`, `skip.confirmed`, `pause.requested`, `redirect.confirmed`, `redirect.rejected`, **`forfeit.waived`** |
| OR | `day.generated`, `order.created`, `batch.created`, `order.unresolved` |
| CD | **`order.ready`**, `order.cancelled_by_cook`, `cook.day_cancelled` |
| RP | **`order.reassigned`**, `replacement.offered`, `replacement.declined`, `replacement.auto_accepted`, `replacement.none_available`, `order.resolved` |
| DL | **`order.picked_up`**, **`order.delivered`**, `order.delivery_failed` |
| FC | **`fault.reported`**, `fault.attributed`, `compensation.issued` |
| LG | `ledger.posted`, `payout.generated`, `reconciliation.discrepancy_found` |
| OP | `exception.raised`, `exception.acknowledged`, `exception.resolved`, `holiday.added`, `holiday.removed`, `clock.changed` |

Bold entries are the ones EV-01 names explicitly.

**Naming convention:** `entity.past_tense_verb`. A log of things that happened, never of things that should happen.

**Payloads carry values, not references.** `cook.price_changed` stores the old and new prices, not just the menu row id. Resolving an id at read time would show today's value, not the value at the time — which would break FC-05's requirement that an attribution shows the timestamps it was based on, and would make the whole log unreliable as history.

## 5. How the log is consumed

| Consumer | Use |
|---|---|
| FC-02 / FC-05 | `order.ready`, `order.picked_up`, `order.delivered` timestamps are the attribution evidence, and the evidence shown to both parties |
| OP-01 | pushed exceptions are raised alongside their events; detectors read event *absence* |
| SK-06 / POL-07 | the waiver is recorded in both the ledger and the event log, as POL-07 requires |
| LG-06 | `ledger.posted` events link a transaction back to the business event that caused it |
| Audit | `GET /events?entity_type=order&entity_id=412` reconstructs an order's entire life |

## 6. Relationship with idempotency (DL-03, NFR-05)

The event log is not itself the idempotency mechanism — `delivery_event.client_event_id`'s unique index is (DL design §4). But they reinforce each other: a replayed rider event inserts no `delivery_event` row, so it emits no event either, so the log stays free of duplicates without a de-duplication rule of its own. Idempotency is enforced once, at the point of the state change, and immutability follows.

## 7. Endpoint

`GET /events?entity_type=&entity_id=&type=&from=&to=` — read-only (`api-contract.md` §2.11). There is deliberately no POST: an event that could be written from outside a business transaction would be an event that did not happen.

## 8. Tests this module must carry (NFR-07)

1. A rolled-back business transaction leaves no event behind.
2. Every event EV-01 names is emitted by its flow — a test that walks the full slice (subscribe → skip → generate → cancel → reassign → deliver → fault → waive → payout) and asserts each is present with an actor.
3. `occurred_at` differs from `recorded_at` for an offline rider event and matches for an online one.
4. A replayed rider sync adds no events.
5. The repository exposes no update or delete for `event`.
6. `cook.price_changed` payload contains the old price even after further changes.

## 9. Traceability

| ID | Design element |
|---|---|
| EV-01 | append-only `event` table; `emit()` inside the caller's transaction; actor and timestamp on every row; the catalogue in §4 covering all eight named state changes |
| POL-07 | `forfeit.waived` emitted alongside the reversing ledger entries |
| DL-02/DL-03 | device vs server timestamps preserved; no duplicate events on replay |
| FC-02/FC-05 | timestamps and value-carrying payloads as durable evidence |
| OP-01/OP-02 | events back the pushed exceptions; absence backs the detected ones |
| NFR-05 | idempotency enforced at the state change, inherited by the log |
