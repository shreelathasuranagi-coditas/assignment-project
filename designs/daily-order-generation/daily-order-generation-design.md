# Daily Order Generation — Design

Spec: `specifications/daily-order-generation/daily-order-generation-spec.md`
Requirements: OR-01 … OR-04 · Related: CK-03, POL-10, POL-16 · NFR: NFR-06, NFR-07

---

## 1. What this module owns

The once-per-working-day job that turns active subscriptions into concrete orders, enforces capacity while doing so, groups the orders into rider batches by zone, and stamps the ready-by and deliver-by promise on every order.

The spec notes that requirements section 5.4 states no acceptance criteria for OR. The criteria this module is tested against are therefore the ones it inherits: CK-03's capacity criterion (via OR-02) and the DL/FC criteria that depend on the timestamps OR-04 stamps.

## 2. Domain model slice

`order`, `batch` (`data-model.md` §3.4), reading `subscription`, `day_adjustment`, `cook`, `cook_unavailability`, `holiday`.

## 3. The generation algorithm

```
def generate_day(date):
    if date not in working_days(date, date):        # weekend or holiday (POL-10)
        return GenerationResult(skipped="not a working day")
    if orders already exist for date:
        return existing plan                        # idempotent per date

    with transaction:
        for sub in active_subscriptions_covering(date):
            adj = adjustment(sub, date)
            if adj and adj.kind in (skip, pause_day):   continue        # OR-01
            if cook_unavailable(sub.cook_id, date):     route to RP; continue
            address, zone = (adj.redirect_address, adj.redirect_zone_id)
                            if adj and adj.kind == redirect
                            else (sub.delivery_address, sub.zone_id)
            assert_capacity(sub.cook_id, date, sub.portions)            # OR-02 / CK-03
            insert Order(
                date, sub, cook, portions = sub.portions,
                price_paise   = sub.menu_price_paise,
                menu_day_id   = sub.menu_day_id,
                delivery_address = address, zone_id = zone,
                ready_by   = date @ config.ready_by_ist,        # 11:15  (OR-04, POL-16)
                deliver_by = date @ config.delivery_window_end, # 13:00  (OR-04, POL-16)
                status = planned)
        assign_batches(date)
```

### Design points

**Order of operations.** Adjustments are applied *before* the capacity check, so a skipped meal does not consume capacity that another customer could have used. Getting this backwards would make a cook look full on a day when half their customers had skipped.

**Capacity is not this module's rule.** It calls `assert_capacity()` from CK. One implementation, two callers (here and replacement search), which is the only way OR-02 and RP-01 can be guaranteed to agree.

**What happens when capacity is exceeded.** It should not happen — subscriptions were sold against capacity — but if it does (a cook *lowered* their capacity mid-month), generation does not silently drop a customer. The order is created with `status = unresolved`, an `order_without_safe_replacement`-class exception is raised for Ops (OP-01), and the customer enters the refund-or-credit path (RP-03). A guarantee that fails silently is worse than one that fails loudly.

**Idempotency.** Re-running `POST /ops/days/{date}/generate` returns the existing plan rather than duplicating it, enforced by the unique index on `(subscription_id, date)`. During a demo this endpoint will be pressed more than once.

**Frozen promises.** `ready_by` and `deliver_by` are written once, at generation, from config. They are never recomputed on read. Fault attribution (FC-02) compares actual timestamps against them, so if a later config change could move the promise, every past attribution would become unreproducible — and FC-05 requires showing the evidence an attribution was based on.

### OR-03 Batching

```
def assign_batches(date):
    for zone, orders in group_by_zone(orders_for(date)):
        batch = Batch(date, zone, rider = next_active_rider(zone))
        orders.batch_id = batch.id
```

A batch is per zone per day and spans every kitchen in that zone — a rider collects from several cooks, which is exactly what OR-03 asks for. Pickups are ordered by cook (so the rider visits each kitchen once), drops are ordered by address within the zone. There is no map routing in this slice (section 2.3); ordering is a stable sort, not an optimisation.

If a zone has more than one rider, orders are split round-robin by portion count so the batches are of comparable size.

## 4. Endpoints

`POST /ops/days/{date}/generate`, `GET /orders`, `GET /batches` — see `api-contract.md` §2.4.

Generation is triggered by Ops (and by the demo clock crossing into a new day), not by a background scheduler. One fewer moving part, and it makes the step visible in a demo.

## 5. Events emitted (EV-01)

`day.generated` (counts: subscriptions considered, orders created, skipped, unresolved), `order.created`, `batch.created`, `order.unresolved`.

## 6. Ledger

None at generation. Money moves at delivery or forfeit, not when an order is planned (LG-04). This is why a cook who cancels before pickup is simply never paid (RP-04) — there is nothing to reverse.

## 7. Exceptions raised for Ops (OP-01)

- `order_with_no_safe_replacement` — when capacity or unavailability leaves an order unresolved.
- `cook_near_or_over_capacity` — emitted with the generation summary when a cook finishes the day at or above their declared maximum.

## 8. Tests this module must carry (NFR-07)

1. A holiday inside the period produces no orders at all.
2. A skipped day produces no order and consumes no capacity.
3. A redirected day produces an order at the new address and in the new zone's batch.
4. Generation stops at the cook's capacity and marks the overflow `unresolved` rather than overbooking (CK-03 criterion, inherited).
5. Re-running generation for the same date creates nothing new.
6. Every created order carries `ready_by = 11:15` and `deliver_by = 13:00` on its own date.
7. A zone's orders across three different cooks land in one batch (OR-03).

## 9. Traceability

| ID | Design element |
|---|---|
| OR-01 | `generate_day()`: subscriptions minus skips, pauses, holidays, with redirected address |
| OR-02 | `assert_capacity()` per order, inside the transaction |
| OR-03 | `assign_batches()` grouping by zone, multi-kitchen pickups |
| OR-04 | `ready_by` / `deliver_by` stamped at generation from POL-16 config |
| CK-03 | shared capacity function, portion-counted |
| POL-10 | `working_days()` excludes weekends and the Ops holiday calendar |
| POL-16 | 11:15 ready-by, 12:00–13:00 window |
| NFR-06 | capacity enforced server-side during generation |
