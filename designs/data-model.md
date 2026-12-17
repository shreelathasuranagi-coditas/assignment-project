# Dabba — Data Model Design

Status: Design v1
Stack: SQLModel over SQLite (NFR-01). All money columns are `int` paise (LG-01). All timestamps are stored as IST-naive datetimes written by the demo clock (POL-19), except rider device timestamps, which are stored as received.

---

## 1. Entity relationship overview

```
Zone ──< Cook ──< CookMenuDay ──< (diet_tags, allergen_tags as JSON lists)
         │   └──< CookUnavailability
         │   └──< Payout
         │
Customer ──< Eater
    │    └──< Subscription >── Cook
    │              └──< SubscriptionEater >── Eater
    │              └──< DayAdjustment            (skip / pause-day / redirect)
    │
Subscription ──< Order >── Cook
                   │   └──< ReplacementOffer >── Cook (replacement)
                   │   └──< DeliveryEvent >── Rider
                   │   └──< FaultReport
                   └──> Batch >── Rider, Zone

LedgerTransaction ──< LedgerEntry  (debit/credit against Account)
Event            (append-only, references any entity)
OpsException     (open / acknowledged / resolved)
Holiday, TrialClaim, DemoClock, Config
```

## 2. Enumerations

| Enum | Values | Source |
|---|---|---|
| `DietTag` | `veg`, `jain` (no onion / no garlic) | CK-02, POL-15 |
| `AllergenTag` | `peanut`, `dairy`, `gluten`, … (open list, seeded) | CK-02 |
| `SubscriptionStatus` | `active`, `paused`, `ended` | SB-04 |
| `AdjustmentKind` | `skip`, `pause_day`, `redirect` | SK-01 |
| `AdjustmentTiming` | `early`, `late` | POL-04 |
| `AdjustmentOutcome` | `refund`, `extra_day`, `forfeit`, `waived_to_early` | SK-03, SK-04, SK-06 |
| `OrderStatus` | `planned`, `ready`, `picked_up`, `delivered`, `failed`, `cancelled`, `replaced`, `unresolved`, `refunded`, `credited`, `forfeited` | OR, CD, DL, RP |
| `DeliveryEventType` | `picked_up`, `delivered`, `failed` | DL-02, DL-05 |
| `HandoffMode` | `hand`, `reception` | DL-04 |
| `FaultType` | `late`, `wrong`, `missing` | FC-01 |
| `Attribution` | `kitchen`, `rider`, `undetermined` | FC-02 |
| `Account` | `cash`, `customer_advance`, `customer_credit`, `cook_payable`, `rider_cost`, `commission_revenue`, `refunds_paid`, `platform_absorbed` | LG-03 |
| `EntryDirection` | `debit`, `credit` | LG-02 |
| `ExceptionType` | the ten types listed in OP-01 | OP-01 |
| `ExceptionState` | `open`, `acknowledged`, `resolved` | OP-02 |
| `ActorType` | `customer`, `cook`, `rider`, `ops`, `system` | EV-01 |

## 3. Tables

### 3.1 Cook domain (CK)

**`zone`** — `id`, `name`, `is_serviceable: bool`

**`cook`** — `id`, `name`, `phone` (unique), `address`, `zone_id → zone`, `kitchen_details`, `max_meals_per_day: int`, `is_active: bool`, `created_at`
Covers CK-01, CK-03. `max_meals_per_day` is the only capacity source of truth.

**`cook_menu_day`** — `id`, `cook_id → cook`, `weekday: int (0=Mon … 4=Fri)`, `meal_description`, `diet_tags: JSON list[DietTag]`, `allergen_tags: JSON list[AllergenTag]`, `price_paise: int`, `effective_from: date`, `published_at`, `superseded_at: datetime | null`
Covers CK-02, CK-05. Rows are **versioned, never updated**: a price or menu change inserts a new row with a new `effective_from` and stamps `superseded_at` on the old one. This is what makes POL-13 structural rather than a rule someone has to remember — a prepaid subscription stores the id of the menu row it bought, so it keeps showing the old price by construction.
Index: `(cook_id, weekday, effective_from)`.

**`cook_unavailability`** — `id`, `cook_id → cook`, `date`, `reason`, `created_at`, `created_by`
Covers CK-04. Its existence for a date is a hard block on order generation and triggers the RP cancellation flow for any orders already generated.

### 3.2 Customer domain (SB)

**`customer`** — `id`, `name`, `phone` (unique), `address_raw`, `address_normalised` (indexed), `zone_id → zone`, `created_at`
`address_normalised` is produced by a pure function: lowercase, collapse whitespace and punctuation, expand common abbreviations. It exists solely to make POL-11 enforceable.

**`eater`** — `id`, `customer_id → customer`, `name`, `diet_tags: JSON list[DietTag]`, `allergen_tags: JSON list[AllergenTag]`
Covers SB-02, POL-15. One row per eater; the union across the subscription's eaters is the meal constraint.

**`subscription`** — `id`, `customer_id → customer`, `cook_id → cook`, `start_date`, `end_date`, `portions: int`, `menu_price_paise: int` (locked at purchase), `working_days: int`, `amount_paid_paise: int`, `extra_days_earned: int`, `status: SubscriptionStatus`, `delivery_address`, `created_at`
Covers SB-04, SB-05, POL-13. `menu_price_paise` is copied at purchase; `extra_days_earned` is incremented by early skips that chose the extra-day outcome (SK-03) and extends the effective end date.

**`subscription_eater`** — `subscription_id`, `eater_id` (composite PK)

**`trial_claim`** — `id`, `phone`, `address_normalised`, `customer_id → customer`, `claimed_at`
Covers SB-06, POL-11. **Two separate unique indexes** — one on `phone`, one on `address_normalised` — so a repeat on *either* is rejected by the database as well as by the service.

### 3.3 Day adjustments (SK)

**`day_adjustment`** — `id`, `subscription_id → subscription`, `date`, `kind: AdjustmentKind`, `timing: AdjustmentTiming`, `outcome: AdjustmentOutcome`, `redirect_address: str | null`, `redirect_zone_id: int | null`, `pause_group_id: str | null`, `requested_at`, `actor_type`, `actor_id`, `waived_by: int | null`, `waived_at: datetime | null`
Covers SK-01 … SK-06, POL-04, POL-08, POL-09. One row **per affected date**, which is what makes "each day in the range follows the skip rules individually" (POL-09) a data fact rather than a special case; `pause_group_id` just ties the rows of one pause request together for display. A waiver (SK-06) does not edit the row's history: it sets `outcome = waived_to_early`, stamps `waived_by`/`waived_at`, and posts reversing ledger entries.
Unique index on `(subscription_id, date)` — a day can carry only one adjustment.

### 3.4 Orders and batches (OR, CD)

**`batch`** — `id`, `date`, `zone_id → zone`, `rider_id → rider`, `status`, `created_at`
Covers OR-03. A batch is per zone per day; one batch spans several kitchens.

**`order`** — `id`, `date`, `subscription_id → subscription`, `cook_id → cook`, `customer_id → customer`, `menu_day_id → cook_menu_day`, `portions: int`, `price_paise: int` (the price the customer paid, from the subscription), `delivery_address`, `zone_id`, `batch_id → batch | null`, `ready_by: datetime`, `deliver_by: datetime`, `ready_at: datetime | null`, `status: OrderStatus`, `replaced_from_order_id: int | null`, `generated_at`
Covers OR-01 … OR-04, CD-01, CD-02. `ready_by` and `deliver_by` are **stamped at generation** from POL-16 config and never recomputed — they are the promise that fault attribution (FC-02) is judged against, so they must be frozen evidence.
Unique index on `(subscription_id, date)`; index on `(cook_id, date)` for the capacity count; index on `(batch_id)`.

### 3.5 Replacement (RP)

**`replacement_offer`** — `id`, `original_order_id → order`, `replacement_order_id → order | null`, `replacement_cook_id → cook | null`, `offered_at`, `decline_deadline: datetime` (10:30 on the day, POL-18), `state: offered | accepted | declined | none_available`, `responded_at`, `customer_choice: refund | credit | null`
Covers RP-01 … RP-03, POL-18. No response by the deadline resolves to `accepted` — the resolution is computed from the deadline and the clock, so it is correct even if no background job ran.

### 3.6 Delivery (DL)

**`rider`** — `id`, `name`, `phone`, `zone_id → zone`, `is_active`

**`delivery_event`** — `id`, `client_event_id` (**unique**), `order_id → order | null`, `batch_id → batch | null`, `rider_id → rider`, `type: DeliveryEventType`, `handoff_mode: HandoffMode | null`, `failure_reason: str | null`, `device_ts: datetime`, `received_at: datetime`
Covers DL-02 … DL-05, NFR-05. The unique index on `client_event_id` *is* the idempotency mechanism (A-04): a replayed queue inserts nothing new and returns the original rows. `device_ts` is the rider's device time, kept distinct from `received_at` so that attribution can tell "delivered late" from "synced late" — the difference between the two is also what drives the "pending sync for too long" exception (OP-01).

### 3.7 Faults (FC)

**`fault_report`** — `id`, `order_id → order`, `reported_by_customer_id`, `type: FaultType`, `reported_at`, `attribution: Attribution`, `evidence: JSON` (the ready_by/ready_at/deliver_by/delivered_at values used), `minutes_late: int | null`, `compensation_kind: credit | refund | none`, `compensation_paise: int`, `borne_by: cook | dabba`, `resolved_at`
Covers FC-01 … FC-05. `evidence` is a snapshot, not a join — FC-05 requires the attribution to show the timestamps it was based on, and those must remain readable exactly as they were at decision time.

### 3.8 Ledger (LG)

**`ledger_transaction`** — `id`, `kind: str` (subscription_payment, delivery, forfeit, refund, credit, replacement_difference, compensation, fault_deduction, payout, reversal), `occurred_at`, `description`, `event_id → event | null`, `reverses_txn_id: int | null`
**`ledger_entry`** — `id`, `txn_id → ledger_transaction`, `account: Account`, `direction: EntryDirection`, `amount_paise: int` (always positive), `cook_id | customer_id | rider_id | order_id` (nullable dimension columns)

Covers LG-01 … LG-04. Both tables are **insert-only**; there is no update or delete path in any repository function. A correction is a new transaction with `reverses_txn_id` set (LG-02). The balance invariant — per transaction, `sum(debits) == sum(credits)` — is asserted by the ledger service before commit, so an unbalanced transaction can never reach the database.

**`payout`** — `id`, `cook_id → cook`, `week_start`, `week_end`, `meals_count`, `gross_paise`, `commission_paise`, `deductions_paise`, `net_paise`, `status: generated | paid`, `pay_on_date`, `txn_id → ledger_transaction`
Covers LG-05, POL-17.

### 3.9 Ops and events (OP, EV)

**`holiday`** — `date` (PK), `label`, `created_by` — POL-10, OP-03.

**`ops_exception`** — `id`, `type: ExceptionType`, `severity`, `order_id | cook_id | rider_id | batch_id | txn_id` (nullable), `detail: JSON`, `suggested_action: str`, `state: ExceptionState`, `created_at`, `acknowledged_by`, `acknowledged_at`, `resolved_by`, `resolved_at`, `dedupe_key` (unique)
Covers OP-01, OP-02. `dedupe_key` (e.g. `delivery_overdue:order:412`) stops a polled detector from re-raising the same exception on every pass.

**`event`** — `id` (monotonic), `type: str`, `actor_type: ActorType`, `actor_id: int | null`, `entity_type: str`, `entity_id: int`, `payload: JSON`, `occurred_at`, `recorded_at`
Covers EV-01. Append-only. Index on `(entity_type, entity_id)` and on `occurred_at`.

**`demo_clock`** — single row: `mode: real | fixed`, `offset_seconds: int`, `fixed_at: datetime | null`, `updated_by` — POL-19, OP-04.

**`config`** — `key` (PK), `value` — the table in architecture.md section 8.

## 4. Invariants the schema enforces

| Invariant | How | Source |
|---|---|---|
| A cook is never over capacity | service check inside the transaction over `(cook_id, date)` portions | CK-03, OR-02 |
| One trial per phone **and** per normalised address | two unique indexes on `trial_claim` | POL-11 |
| One adjustment per subscription-day | unique `(subscription_id, date)` | SK-02 |
| One order per subscription-day | unique `(subscription_id, date)` on `order` | OR-01 |
| A rider event applies once | unique `client_event_id` | DL-03, NFR-05 |
| Debits equal credits | asserted per transaction before commit; re-checked by reconciliation | LG-02, LG-06 |
| No floating point money | every amount is `int` paise | LG-01 |
| History is never rewritten | menu versions, ledger entries and events are insert-only | CK-05, LG-02, EV-01 |

## 5. Seed data shape (requirements section 7)

| Entity | Seed |
|---|---|
| Zones | 2 — `koramangala`, `whitefield` |
| Cooks | 4 — one Jain-friendly (`jain`, no onion/garlic, capacity 10), one whose menu carries `peanut` (capacity 25), two plain veg (capacities 15 and 8), spread across the two zones with different prices |
| Customers | 4 — one with a peanut allergy, one Jain eater, one flatmate account with 3 eaters, one plain |
| Riders | 2 — one per zone |
| Ops user | 1, also acting as Finance |
| Holidays | 2 dates inside the demo month |
| Subscriptions | one per customer for the current month, prepaid, posted to the ledger |

The seed must make the interesting paths reachable in a short demo: the Jain customer can only match the Jain cook, the peanut-allergic customer must never see the peanut cook, and the capacity-10 cook is small enough that an eight-portion cancellation cannot be fully reassigned — which is exactly the RP acceptance criterion.
