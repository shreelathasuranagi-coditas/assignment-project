# Dabba — API Contract Design

Status: Design v1
FastAPI, JSON over HTTP, OpenAPI published at `/openapi.json`; the React client's types are generated from it (NFR-02). All responses carry `server_time` (demo clock, POL-19). No authentication — the acting user is passed as context by the mock switcher (section 2.1, NFR-03).

---

## 1. Conventions

**Actor context.** Every request sends `X-Actor-Type` (`customer|cook|rider|ops|system`) and `X-Actor-Id`. The server uses them for event attribution (EV-01) and for scoping reads. They are identity, not authorisation.

**Money.** Every amount field is named `*_paise` and is an integer (LG-01). The UI formats rupees; the API never does.

**Time.** All datetimes are IST ISO-8601 without offset. Clients render countdowns against the `server_time` in the response body, never against device time.

**Errors.** `{"code": "CAPACITY_FULL", "message": "...", "details": {...}}`.

| Code | HTTP | Raised by |
|---|---|---|
| `CAPACITY_FULL` | 409 | CK-03, OR-02 |
| `UNSAFE_FOR_EATERS` | 409 | SB-03, RP-06 |
| `TRIAL_ALREADY_CLAIMED` | 409 | POL-11 |
| `REDIRECT_AFTER_CUTOFF` | 409 | POL-08, SK-05 |
| `ZONE_NOT_SERVICEABLE` | 409 | SK-05 |
| `ADJUSTMENT_EXISTS` | 409 | SK-02 |
| `TOO_LATE_TO_DECLINE` | 409 | POL-18 |
| `ORDER_NOT_CANCELLABLE` | 409 | CD-03 |
| `NO_SAFE_REPLACEMENT` | 200 (outcome, not error) | RP-06 |
| `LEDGER_UNBALANCED` | 500 | LG-02 — a bug, never a user path |

**Idempotency.** Every endpoint a rider device may replay takes `client_event_id` in the body. A replay returns `200` with the original result and `"replayed": true` (NFR-05, DL-03).

**Polling.** `GET` endpoints marked *(polled)* are designed to be cheap and to return the full current view rather than a delta (NFR-04).

## 2. Endpoints by module

### 2.1 Cook onboarding and menu — CK

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `POST` | `/cooks` | register a cook (name, phone, address, zone_id, kitchen_details, max_meals_per_day) | CK-01 |
| `GET` | `/cooks/{id}` | profile incl. current capacity and today's assigned portions | CK-01, CK-03 |
| `PUT` | `/cooks/{id}/capacity` | set max meals per day | CK-03 |
| `POST` | `/cooks/{id}/menu` | publish/replace the weekly menu — body is 5 day entries with `meal_description`, `diet_tags`, `allergen_tags`, `price_paise`, `effective_from` | CK-02, CK-05 |
| `GET` | `/cooks/{id}/menu?on=<date>` | the menu version effective on a date | CK-02, POL-13 |
| `POST` | `/cooks/{id}/unavailability` | mark a day unavailable with a reason → triggers the RP cancellation flow | CK-04 |

A menu publish never updates rows; it supersedes them (`data-model.md` §3.1), which is how POL-13 holds.

### 2.2 Discovery and subscription — SB

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `POST` | `/customers` | create account with eater profiles; mock OTP verify is a no-op that returns success | SB-02 |
| `GET` | `/customers/{id}/matches?date_from&date_to` | cooks serving the customer's zone whose menu is safe for **all** eaters, with menu, tags, price | SB-01, SB-03 |
| `POST` | `/subscriptions` | subscribe: `{customer_id, cook_id, eater_ids[], start_date, end_date, delivery_address}` → prices the working days at the cook's current menu price, locks it, posts the advance | SB-04, SB-05, POL-13 |
| `GET` | `/subscriptions/{id}` | subscription with locked price, working-day count, extra days earned | SB-04 |
| `POST` | `/trial` | claim the free trial `{phone, address, cook_id, date}` | SB-06, POL-11 |

`GET /matches` filters server-side with the same `is_safe()` the replacement search uses, so a cook hidden from browsing can never arrive as a replacement either.

### 2.3 Skip, pause and redirect — SK

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `POST` | `/subscriptions/{id}/adjustments/preview` | **dry run**: `{kind, dates[]  or date_range, redirect_address?}` → per-date `timing` (early/late) and the consequence, with no state change | SK-04 ("told before confirming"), POL-09 |
| `POST` | `/subscriptions/{id}/adjustments` | confirm: same body plus `early_choice: refund \| extra_day` and `acknowledged_forfeit: bool` | SK-01 … SK-05 |
| `GET` | `/subscriptions/{id}/adjustments` | list | SK-01 |
| `POST` | `/ops/adjustments/{id}/waive` | Ops waives a late forfeit → becomes an early-skip outcome, with reversing ledger entries | SK-06, POL-07 |

Preview-then-confirm is a contract requirement, not a UI nicety: SK-04 says the customer must be told about the forfeit **before** confirming, and `acknowledged_forfeit` is the server-side record that they were.

### 2.4 Daily order generation — OR

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `POST` | `/ops/days/{date}/generate` | generate the day's orders and batches; idempotent per date | OR-01 … OR-04 |
| `GET` | `/orders?date=&cook_id=&customer_id=&status=` | query orders | OR-01 |
| `GET` | `/batches?date=&zone_id=` | batches with pickups and drops | OR-03 |

Re-running generation for a date that already has orders returns the existing plan rather than duplicating it.

### 2.5 Cook day-of operations — CD

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `GET` | `/cooks/{id}/today?date=` *(polled)* | today's orders: meal, portion count, diet/allergen notes, batch, ready_by countdown | CD-01 |
| `POST` | `/orders/{id}/ready` | mark ready; server timestamps from the clock | CD-02 |
| `POST` | `/cooks/{id}/cancel-day` | cancel the whole day `{date, reason}` | CD-03, CK-04 |
| `POST` | `/orders/{id}/cancel` | cancel one order `{reason}` — rejected once picked up | CD-03 |

Both cancel endpoints return the replacement outcome for every affected order in one response, so the cook sees immediately what happened to their customers.

### 2.6 Cook cancellation and replacement — RP

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `GET` | `/orders/{id}/replacement` | the offer, its deadline and state | RP-02, POL-18 |
| `POST` | `/orders/{id}/replacement/decline` | decline before 10:30 | RP-02, RP-03 |
| `POST` | `/orders/{id}/resolution` | `{choice: refund \| credit}` when declined or nothing safe was found | RP-03 |

There is no "accept" endpoint. Acceptance is the absence of a decline by the deadline (POL-18), so adding one would create a second, divergent source of truth.

### 2.7 Delivery and rider — DL

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `GET` | `/riders/{id}/batch?date=` *(polled)* | pickups per kitchen and drops in order, plus each order's server-known status so the device can reconcile its queue | DL-01, DL-03 |
| `POST` | `/delivery-events` | **one** idempotent endpoint for all three event types: `{client_event_id, order_id?, batch_id?, type, handoff_mode?, failure_reason?, device_ts}` | DL-02, DL-04, DL-05 |
| `POST` | `/delivery-events/sync` | batch form: `{events: [...]}` → per-event `{client_event_id, applied \| replayed, error?}` | DL-03 |

The sync endpoint never fails as a whole. Each event resolves independently so one bad row cannot block a rider's queue, and the per-event verdict is what the device uses to clear "pending sync".

### 2.8 Faults and compensation — FC

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `POST` | `/orders/{id}/faults` | `{type: late \| wrong \| missing, note?}` → returns attribution, the evidence timestamps, and the compensation offered | FC-01, FC-02, FC-05 |
| `POST` | `/faults/{id}/choice` | `{choice: refund \| credit}` for wrong/missing | FC-03 |
| `GET` | `/faults/{id}` | report with evidence | FC-05 |

Attribution is decided synchronously at report time and the evidence is snapshotted into the response — the customer is never made to wait on a dispute (FC-02).

### 2.9 Ledger, payouts and reconciliation — LG

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `GET` | `/ledger/transactions?from&to&kind&cook_id&customer_id` | transactions with their entries | LG-02, LG-04 |
| `GET` | `/ledger/balances` | balance per account | LG-03 |
| `GET` | `/ledger/reconciliation?from&to` | totals, debit/credit equality, advance-plus-movements-equals-closing, and any offending transaction | LG-06 |
| `POST` | `/ops/payouts/generate` | `{week_start}` → one payout per cook | LG-05, POL-17 |
| `GET` | `/payouts?cook_id=&week_start=` | payouts with their working | LG-05 |

There is no endpoint that writes a ledger entry directly. Entries exist only as the by-product of a business event (LG-04).

### 2.10 Ops monitoring — OP

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `GET` | `/ops/exceptions?state=` *(polled)* | the live feed with affected orders, customers and a suggested action | OP-01, OP-02 |
| `POST` | `/ops/exceptions/{id}/acknowledge` | acknowledge | OP-02 |
| `POST` | `/ops/exceptions/{id}/resolve` | resolve with a note | OP-02 |
| `GET`/`POST`/`DELETE` | `/ops/holidays` | holiday calendar | OP-03, POL-10 |
| `GET` | `/ops/overview` *(polled)* | cooks, riders, subscriptions, today's counts | OP-03 |
| `GET` | `/ops/clock` | current demo time | POL-19 |
| `POST` | `/ops/clock` | `{mode, fixed_at? , advance_seconds?}` | OP-04, POL-19 |

### 2.11 Event log — EV

| Method | Path | Purpose | Covers |
|---|---|---|---|
| `GET` | `/events?entity_type=&entity_id=&type=&from=&to=` | immutable event stream | EV-01 |

Read-only. There is no POST: events are written only by services, inside the transaction that caused them.

### 2.12 Demo support

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/demo/reset` | drop and re-seed (section 7) |
| `GET` | `/demo/users` | the mock switcher's list of seeded customers, cooks, riders and the Ops user (NFR-03) |

## 3. Request/response shapes worth fixing now

**Adjustment preview response** — the shape SK-04's warning is rendered from:

```json
{ "server_time": "2026-12-16T19:59:00",
  "cutoff_for": {"2026-12-17": "2026-12-16T20:00:00"},
  "days": [
    {"date": "2026-12-17", "timing": "early", "outcome_options": ["refund", "extra_day"],
     "amount_paise": 10000},
    {"date": "2026-12-18", "timing": "late", "outcome": "forfeit", "amount_paise": 0,
     "warning": "Forfeited — no refund and no extra day. The cook is still paid."}
  ],
  "requires_acknowledgement": true }
```

**Fault report response** — the shape FC-05's "show the timestamps it was based on" is rendered from:

```json
{ "attribution": "kitchen",
  "evidence": {"ready_by": "11:15", "ready_at": "11:40",
               "deliver_by": "13:00", "delivered_at": "12:50"},
  "reason": "Kitchen ready time later than ready-by",
  "compensation": {"kind": "credit", "amount_paise": 2500, "basis": "25% of 100.00"},
  "borne_by": "cook" }
```

**Rider sync response** — the shape the pending-sync badge is cleared from:

```json
{ "results": [
    {"client_event_id": "a1…", "status": "applied"},
    {"client_event_id": "b2…", "status": "replayed"},
    {"client_event_id": "c3…", "status": "rejected", "code": "ORDER_NOT_CANCELLABLE"}
  ] }
```

## 4. OpenAPI generation notes

- Every enum in `data-model.md` §2 is a Python `str, Enum` so it lands in the schema as a named enum and the generated TypeScript gets a union type rather than `string`.
- Every endpoint declares an explicit `response_model`; no bare dicts, or the generated client loses its types.
- The error body is declared once as a `ProblemResponse` model and attached to the 409/422 responses of every mutating route.
- Operation ids are set explicitly (`cooks_publish_menu`, `riders_sync_events`) so the generated client's function names stay stable across regeneration.
