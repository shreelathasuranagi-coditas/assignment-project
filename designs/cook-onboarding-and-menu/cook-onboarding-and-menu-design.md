# Cook Onboarding and Menu — Design

Spec: `specifications/cook-onboarding-and-menu/cook-onboarding-and-menu-spec.md`
Requirements: CK-01 … CK-05 · Policy: POL-13 · NFR: NFR-06, NFR-07

---

## 1. What this module owns

The cook's own record, their weekly menu with diet/allergen tags and price, their declared daily capacity, and their unavailability days. It owns no orders and no money — it publishes the facts that order generation and subscription pricing read.

## 2. Domain model slice

`cook`, `cook_menu_day`, `cook_unavailability` (see `data-model.md` §3.1).

The central design decision is that **`cook_menu_day` is append-only and versioned**. A price or menu change inserts a new row with a new `effective_from` and stamps `superseded_at` on the superseded row. A subscription stores the `menu_day_id` it bought at, and an order stores it too.

This makes POL-13 structural. There is no "did we remember to keep the old price?" question anywhere in the code, because the old row still exists and is still what the prepaid subscription points at. The alternative — a mutable `price` column plus a rule in the pricing service — would put the acceptance criterion at the mercy of every future code path that reads a price.

## 3. Rules

### CK-03 Capacity (the hard one)

```
def assert_capacity(session, cook_id, date, portions):
    cook = session.get(Cook, cook_id)                     # FOR UPDATE
    used = sum(o.portions for o in orders(cook_id, date)
               if o.status not in (cancelled, replaced))
    if used + portions > cook.max_meals_per_day:
        raise BusinessError(CAPACITY_FULL,
                            details={"capacity": cook.max_meals_per_day,
                                     "used": used, "requested": portions})
```

Three properties this must have:

- **Portions, not orders.** A 3-eater subscription consumes 3 (POL-15). Counting orders would silently overbook a cook by the number of shared subscriptions they serve.
- **Inside the caller's transaction.** The check and the insert are one transaction, so a concurrent assignment cannot slip between them.
- **Nothing changed on failure.** The exception propagates out of the transaction and rolls it back; the service never performs a partial assignment and then compensates. This is the literal wording of the CK-03 acceptance criterion.

The function lives here and is called by order generation (OR-02) and replacement search (RP-01). It is the only capacity check in the system.

### CK-04 Unavailability

Marking a day unavailable is allowed **at any time** — a gas cylinder does not respect cutoffs. The service:

1. inserts the `cook_unavailability` row,
2. emits `cook.unavailable`,
3. if the day's orders already exist, hands every affected order to the RP cancellation flow (section 5.6) rather than implementing its own,
4. raises a `cook_cancelled` exception for Ops (OP-01, RP-05).

Order generation then treats the date as a hard block for that cook.

### CK-05 Price change

A new `cook_menu_day` row with `effective_from = requested date`. Validation: `effective_from` must be in the future relative to the demo clock. Existing subscriptions and already-generated orders are untouched because they reference the old row by id.

## 4. Endpoints

`POST /cooks`, `GET /cooks/{id}`, `PUT /cooks/{id}/capacity`, `POST /cooks/{id}/menu`, `GET /cooks/{id}/menu?on=`, `POST /cooks/{id}/unavailability` — see `api-contract.md` §2.1.

`GET /cooks/{id}` returns `max_meals_per_day` alongside today's `assigned_portions` so the cook (and the Ops near-capacity detector, OP-01) can see headroom without a second call.

## 5. Events emitted (EV-01)

| Event | Payload |
|---|---|
| `cook.registered` | zone, capacity |
| `cook.capacity_changed` | from, to |
| `cook.menu_published` | weekday entries, effective_from, superseded ids |
| `cook.price_changed` | weekday, old_price_paise, new_price_paise, effective_from |
| `cook.unavailable` | date, reason, affected_order_ids |

## 6. Ledger

None. This module moves no money. Capacity and menu changes have no accounting consequence until an order is delivered or forfeited (LG-04).

## 7. Exceptions raised for Ops (OP-01)

- `cook_cancelled` — on CK-04 when orders already exist.
- `cook_near_or_over_capacity` — raised by the OP detector reading `assigned_portions` against `max_meals_per_day`; this module supplies the numbers, it does not raise it.

## 8. Acceptance criteria walkthrough

| Criterion | How the design satisfies it |
|---|---|
| Capacity 10, 10 assigned, another meal refused and nothing changed | `assert_capacity` raises before any insert; the whole transaction rolls back. The caller receives `CAPACITY_FULL` with capacity/used/requested so the UI and the Ops feed can explain it. |
| Price change, existing prepaid subscription still shows old price | The subscription holds `menu_price_paise` (copied at purchase) and `menu_day_id` (pointing at the superseded row). Nothing in the read path consults the current menu version. |

## 9. Tests this module must carry (NFR-07)

1. Capacity boundary: `used + portions == capacity` succeeds, `+1` raises and leaves the order count unchanged.
2. Portion counting: one 3-eater subscription consumes 3 of a capacity-10 cook.
3. Price version: publish a change, then read a pre-existing subscription — old price.
4. Price version: publish a change, then create a new subscription — new price (POL-13's other half).
5. Unavailability on a day with existing orders routes every order into the RP flow.

## 10. Traceability

| ID | Design element |
|---|---|
| CK-01 | `cook` table, `POST /cooks` |
| CK-02 | `cook_menu_day` with `diet_tags`/`allergen_tags`/`price_paise`, `POST /cooks/{id}/menu` |
| CK-03 | `assert_capacity()`, portion-based, in-transaction |
| CK-04 | `cook_unavailability`, delegation to RP |
| CK-05 | versioned menu rows with `effective_from`/`superseded_at` |
| POL-13 | subscription holds `menu_day_id` + locked `menu_price_paise` |
| NFR-06 | capacity enforced in the service, never in the UI |
