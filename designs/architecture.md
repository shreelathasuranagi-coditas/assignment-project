# Dabba — System Architecture Design

Status: Design v1 (Spec Driven Development, between step 1 *Requirements* and step 2 *Plan*)
Sources: `requirements.md`, `specifications/*/`
Scope: the vertical slice of requirements section 2.2 only. Section 2.3 ("Later") and 2.4 ("Out of scope") are not designed here.

---

## 1. System context

```
          ┌──────────────────────────────────────────────┐
          │              React SPA (one app)             │
          │  Customer │ Cook │ Rider │ Ops-Finance views │
          │     mock role/user switcher (NFR-03)         │
          └───────────┬──────────────────────────────────┘
                      │ HTTP/JSON, typed client generated
                      │ from the OpenAPI contract (NFR-02)
                      │ polling for live data (NFR-04)
          ┌───────────▼──────────────────────────────────┐
          │        FastAPI application (one process)     │
          │  routers → services (business rules) → repo  │
          └───────────┬──────────────────────────────────┘
                      │ SQLModel
          ┌───────────▼──────────────────────────────────┐
          │                SQLite file                   │
          └──────────────────────────────────────────────┘
```

There is no authentication (section 2.1). The role and acting user arrive as request context from the mock switcher; the server trusts it for identity only, never for authorisation of business rules.

## 2. Architectural principles

| # | Principle | Source |
|---|---|---|
| A-01 | **The server is the only guard.** Capacity, ledger balance and allergen/diet safety are enforced in service code inside a transaction. The UI may pre-filter for usability but is never the enforcement point. | NFR-06, CK-03, RP-06 |
| A-02 | **Every state change emits an immutable event.** Services never mutate domain state without appending to the event log in the same transaction. | EV-01 |
| A-03 | **Money only moves through the ledger.** No balance is a stored mutable number; every balance is the sum of append-only double-entry lines. | LG-01, LG-02 |
| A-04 | **All mutating endpoints the rider app may replay are idempotent**, keyed on a client-generated id. | NFR-05, DL-03 |
| A-05 | **Time comes from one place.** No service calls `datetime.now()` directly; all read the demo clock. | POL-19, OP-04 |
| A-06 | **Rules are explicit and small.** Each policy (POL-xx) is one named, testable function. Target build is about one hour. | NFR-08, NFR-07 |
| A-07 | **Safety beats the guarantee.** When the diet/allergen constraint and the "guaranteed lunch" promise conflict, the constraint wins and the order goes to the refund-or-credit path. | RP-06 |

## 3. Layering

```
routers/      thin: validate request, resolve actor, call one service function, map errors to HTTP
services/     all business rules; own the transaction boundary; emit events; post ledger entries
domain/       pure functions with no DB access: cutoff classification, diet matching, attribution,
              commission maths, working-day calendar. These are what NFR-07 tests target directly.
models/       SQLModel tables + enums
repo/         query helpers (selects with locking/ordering), no rules
clock.py      the demo clock (A-05)
seed.py       demo seed data (requirements section 7)
```

A router never touches a model directly. A service never formats an HTTP response. A domain function never opens a session — which is what makes the cutoff, capacity, replacement-match, attribution and commission rules unit-testable without a database.

## 4. Module boundaries

Eleven modules, one per `specifications/` folder, each with a design document in this folder.

| Module | Prefix | Owns | Depends on |
|---|---|---|---|
| Cook onboarding and menu | CK | cooks, weekly menus, price versions, capacity, unavailability | — |
| Discovery and subscription | SB | customers, eaters, subscriptions, trial claims | CK (menus/prices), LG (advance), domain diet matching |
| Skip, pause and redirect | SK | day adjustments and their outcomes | OR (orders), LG, clock |
| Daily order generation | OR | orders, batches, ready-by/deliver-by stamps | CK, SB, SK, OP (holidays) |
| Cook day-of operations | CD | ready timestamps, cook-initiated cancellation | OR, RP |
| Cook cancellation and replacement | RP | reassignment search, replacement offers/declines | CK, OR, SB, LG, OP |
| Delivery and rider | DL | batches, riders, pickup/delivery/fail events, offline sync | OR, EV |
| Faults and compensation | FC | fault reports, attribution, compensation, cost bearing | DL, CD, LG, EV |
| Ledger, payouts, reconciliation | LG | accounts, transactions, entries, payouts, reconciliation | all money-moving modules |
| Ops monitoring | OP | exceptions feed, holiday calendar, waivers, demo clock | all |
| Event log | EV | append-only event store | all (written by all, read by FC/OP) |

**Direction rule:** LG and EV are leaf services — they are called by others and call nobody back. OP reads from everywhere and writes only exceptions, holidays, the clock, and waiver commands that it delegates to SK.

## 5. Cross-cutting designs

### 5.1 The clock (POL-19, OP-04)

One module, `clock.py`, exposing `now_ist()`. Its state is a single `demo_clock` row holding either `mode=real` or `mode=fixed` with an `offset_seconds` applied to real time. Ops can set the offset, advance it by a delta, or reset it. Every cutoff comparison, ready-by check, deliver-by check and event timestamp uses this function, so a whole operating day can be exercised in a short session. Rider *device* timestamps are the one exception: they are supplied by the client (DL-03) and are stored as received, alongside the server receive time.

### 5.2 Working-day calendar (POL-10)

A pure function `working_days(start, end) -> list[date]`: Monday–Friday minus the Ops-managed `holiday` table. Used by subscription pricing (SB-04), pause expansion (POL-09) and daily order generation (OR-01). Holidays are not charged, which means they simply never become a working day and therefore never become an order or a priced day.

### 5.3 Diet and allergen safety (SB-03, RP-06, POL-15)

One pure function:

```
is_safe(menu_day, eaters) -> bool
    required_diets  = union of each eater's diet constraints
    forbidden_tags  = union of each eater's allergens
    return required_diets ⊆ menu_day.diet_tags  and  menu_day.allergen_tags ∩ forbidden_tags = ∅
```

Union, not intersection — a shared subscription's meal must satisfy every eater (POL-15). This single function is the only place safety is decided; discovery (SB-03) and replacement search (RP-01/RP-06) both call it, so they can never disagree.

### 5.4 Capacity (CK-03, OR-02)

Capacity is counted in **portions**, not orders — a 3-eater subscription consumes 3. The check is `assigned_portions(cook, date) + portions <= cook.max_meals_per_day`, performed inside the same transaction as the insert, with the day's assignment rows selected for update. On failure the transaction rolls back entirely so that "nothing is changed" (CK-03 acceptance criterion) holds literally.

### 5.5 Idempotency (NFR-05, DL-03)

Replayable endpoints carry a `client_event_id` (a UUID the device generates before it is ever online). The server stores it with a unique index. On replay the server does not error — it returns the stored result of the first application with HTTP 200, so a rider replaying a whole queue sees every item confirmed exactly once.

### 5.6 Event log (EV-01)

Every service writes `events` rows in the same transaction as the state change. The event carries actor type/id, event type, entity reference, an occurred-at (clock) timestamp and a JSON payload. Events are never updated or deleted. They are the evidence base for fault attribution (FC-05) and the source of several exception types (OP-01).

### 5.7 Error model

All business-rule rejections return a structured body — `{code, message, details}` — with HTTP 409 for a rule violation (capacity full, late redirect, duplicate trial) and 422 for malformed input. The code is stable and maps to the requirement that rejected the call, e.g. `CAPACITY_FULL` (CK-03), `TRIAL_ALREADY_CLAIMED` (POL-11), `REDIRECT_AFTER_CUTOFF` (POL-08), `NO_SAFE_REPLACEMENT` (RP-06). The UI renders the message; the test suite asserts on the code.

### 5.8 Polling (NFR-04)

No websockets. The Ops feed, the cook's day view and the rider's batch view poll their read endpoint on an interval (suggested: Ops 5 s, cook and rider 15 s). Every polled response carries a `server_time` field from the demo clock so the client can render countdowns against system time rather than device time.

## 6. Transaction boundaries

One HTTP request = one transaction. The composite operations that must be atomic:

| Operation | Must be atomic over |
|---|---|
| Subscribe (SB-04) | subscription + eater links + ledger transaction + event |
| Skip/pause confirm (SK-03/04) | adjustment rows + ledger entries + events, all days together |
| Generate day (OR-01) | all orders + batches + capacity checks + events |
| Mark delivered (DL-02) | delivery event + order status + ledger postings + event |
| Cook cancels (CD-03/RP-01) | release capacity + reassign + offers + exceptions + events |
| Weekly payout (LG-05) | payout row + ledger transaction + events |

Partial application of any of these is what would break the books, so none of them is split across requests.

## 7. Repository layout (proposed)

```
backend/
  app/
    main.py            FastAPI app, router registration
    clock.py
    config.py          commission_pct, cutoff_hour, ready_by, window — all configurable
    models/            one file per module's tables
    domain/            calendar.py  cutoff.py  safety.py  money.py  attribution.py
    services/          one file per module
    routers/           one file per module
    seed.py
  tests/               one file per module, named for the acceptance criteria they cover (NFR-07)
frontend/
  src/
    api/               generated from OpenAPI (NFR-02)
    roles/customer/ cook/ rider/ ops/
    components/
```

## 8. Configuration (not hard-coded)

| Key | Default | Source |
|---|---|---|
| `commission_pct` | 15 | POL-12 |
| `skip_cutoff_hour_ist` | 20:00 day before | POL-04 |
| `ready_by_ist` | 11:15 | POL-16 |
| `delivery_window_ist` | 12:00–13:00 | POL-16 |
| `replacement_decline_deadline_ist` | 10:30 | POL-18 |
| `late_threshold_minutes` | 30 | FC-03 |
| `late_compensation_pct` | 25 | FC-03 |
| `ready_buffer_minutes` | Ops alert buffer | OP-01 |
| `payout_week` | Mon–Sun, paid following Mon | POL-17 |
| `referral_credit_paise` | 5000 | POL-14 — stored, not used in the slice |

## 9. What this design deliberately does not include

Ratings and new-cook fairness ranking, referral reward mechanics, steel-box tracking and deposits, real payments, real OTP, push notifications and map routing are "later" (section 2.3) and have no tables, endpoints or services here. Hosting, native apps and payment-gateway integration are out of scope (section 2.4). Where a later feature needs a seat at the table now — the referral credit value, for instance — it exists only as a configuration key.
