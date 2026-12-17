# Event Log — Implementation Plan

Module prefix: **EV** · Build position: **1 of 11** (leaf service, written first — every other module calls it)
Sources: `requirements.md` §5.11 · `specifications/event-log/event-log-spec.md` · `specifications/event-log/event-log-test-cases.md` · `designs/event-log/event-log-design.md`
Cross-cutting design: `designs/architecture.md` §5.6, A-02 · `designs/data-model.md` §3.9 · `designs/api-contract.md` §2.11

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**Built here:** the append-only `event` table, the `emit()` write function that every service calls inside its own transaction, the event-type catalogue, and the read-only query endpoint.

**Not built here:** the events themselves. Each module's plan lists the events it emits; this plan delivers only the mechanism they are written through. There is no UI for this module beyond the Ops event-trail panel noted in §4, step 5.

## 2. Dependencies

| Needs first | Why |
|---|---|
| Backend skeleton (`backend/app/main.py`, SQLModel session, `models/`, `routers/`, `services/`) | `designs/architecture.md` §7 layering |
| `clock.py` (`now_ist()`) | `occurred_at` / `recorded_at` are clock-sourced (A-05, POL-19) |

**Depended on by:** every other module. Nothing here may import a service — EV calls nobody back (`designs/architecture.md` §4, direction rule).

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Model | `backend/app/models/event.py` | `Event` table per `data-model.md` §3.9; `ActorType` enum; indexes on `(entity_type, entity_id)` and `occurred_at` |
| Service | `backend/app/services/events.py` | `emit(session, type, actor, entity, payload, occurred_at=None)` — **no update, no delete function defined** |
| Repository | `backend/app/repo/events.py` | filtered select only: `entity_type`, `entity_id`, `type`, `from`, `to` |
| Router | `backend/app/routers/events.py` | `GET /events` with an explicit `response_model` (NFR-02) |
| Tests | `backend/tests/test_event_log.py` | §6 |
| Frontend | `frontend/src/roles/ops/EventTrail.tsx` | read-only list over `GET /events`, used from the Ops exception detail |

## 4. Build sequence

1. **Table and enums.** `Event` with `id` monotonic, `type`, `actor_type`, `actor_id`, `entity_type`, `entity_id`, `payload` JSON, `occurred_at`, `recorded_at`. Two timestamps, not one — the gap is what FC-02 and OP-01 read (design §2).
2. **`emit()`.** Adds to the caller's session; never opens or commits a session of its own. This is what makes "the state change and its event commit together or not at all" (A-02) true by construction rather than by discipline.
3. **Append-only enforcement.** Write the repository with select-and-insert functions only. The absence of an update/delete function is the enforcement (design §2); add a test that asserts the module exposes neither.
4. **Catalogue constants.** The event-type strings from design §4, grouped by module, as a single `EventType` string enum so a typo is an import error rather than an unqueryable row. Naming convention `entity.past_tense_verb`.
5. **Read endpoint + Ops trail.** `GET /events` with the four filters; the Ops UI panel renders an order's whole life from `?entity_type=order&entity_id=…`.

**Deliberately absent:** no `POST /events`. An event writable from outside a business transaction would be an event that did not happen (design §7).

## 5. Interfaces

**Exposes:** `emit(...)`, `EventType`, `GET /events`.
**Payload rule to hold everywhere:** payloads carry **values, not references** (design §4) — `cook.price_changed` stores old and new prices, because resolving an id at read time would show today's value and break FC-05.

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| A rolled-back business transaction leaves no event row | EV-01, A-02, design §8.1 |
| Full-slice walk (subscribe → skip → generate → cancel → reassign → deliver → fault → waive → payout) asserts every EV-01-named event is present with an actor | EV-01, design §8.2 |
| `occurred_at` ≠ `recorded_at` for an offline rider event, equal for an online one | DL-03, FC-02, design §8.3 |
| A replayed rider sync adds no events | NFR-05, DL-03, design §8.4 |
| The repository exposes no update or delete for `event` | EV-01, design §8.5 |
| `cook.price_changed` payload still shows the old price after further changes | CK-05, FC-05, design §8.6 |

Spec test cases to satisfy: **EV-TC-01 … EV-TC-10** (`specifications/event-log/event-log-test-cases.md`).

Requirements §5.11 states no acceptance criteria for EV; the design records that it is validated indirectly through the FC attribution criteria and the DL idempotency criteria.

## 7. Risks and watch-points

- **A service committing before emitting** would silently break the audit trail. Guard: `emit()` takes the session as its first argument and has no commit path.
- **Event log mistaken for a message bus.** Nothing subscribes; services call each other directly (design §3). Introducing a dispatcher here would turn every business rule into an async chain — the wrong trade at NFR-08.
- **Growth in the demo** is irrelevant at seed scale; no retention logic is planned.

## 8. Done when

- [ ] `Event` table migrates and both indexes exist.
- [ ] `emit()` is in-transaction, with no update/delete sibling.
- [ ] `EventType` covers the full design §4 catalogue.
- [ ] `GET /events` returns filtered, typed results with `server_time`.
- [ ] EV-TC-01 … EV-TC-10 and the six tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| EV-01 | §4.1 table, §4.2 `emit()` in-transaction, §4.3 append-only, §4.4 catalogue |
| POL-07 | `forfeit.waived` in the catalogue (emitted by SK) |
| DL-02 / DL-03 | two timestamps preserved; no duplicate events on replay (§6) |
| FC-02 / FC-05 | value-carrying payloads as durable evidence (§5) |
| OP-01 / OP-02 | catalogue backs pushed exceptions; absence backs detected ones |
| NFR-05 | idempotency enforced at the state change, inherited by the log (§7) |
