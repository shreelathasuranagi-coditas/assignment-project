# Cook Onboarding and Menu — Implementation Plan

Module prefix: **CK** · Build position: **3 of 11** (first domain module — SB and OR read what it publishes)
Sources: `requirements.md` §5.1 · `specifications/cook-onboarding-and-menu/*` · `designs/cook-onboarding-and-menu/cook-onboarding-and-menu-design.md`
Cross-cutting design: `designs/architecture.md` §5.4, A-01 · `designs/data-model.md` §3.1 · `designs/api-contract.md` §2.1

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**Built here:** the cook record, the versioned weekly menu with diet/allergen tags and price, the declared daily capacity and the one `assert_capacity()` function the whole system shares, unavailability days, and the cook's registration/menu screens.

**Not built here:** orders, money, and the cancellation consequences of CK-04 — unavailability hands affected orders to RP rather than implementing its own cancellation. This module moves no money at all.

## 2. Dependencies

| Needs first | Why |
|---|---|
| EV (`emit()`) | five cook events |
| `clock.py` | `effective_from` must be future relative to the demo clock |
| Zone table | `cook.zone_id`; seeded as `koramangala` and `whitefield` (`data-model.md` §5) |

**Depended on by:** SB (menu, prices, safe matching), OR and RP (`assert_capacity()`), CD (day view, cancellation), OP (near-capacity detector reads the numbers this module supplies).

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Models | `backend/app/models/cook.py` | `Zone`, `Cook`, `CookMenuDay`, `CookUnavailability`; `DietTag`, `AllergenTag` enums (`data-model.md` §3.1) |
| Service | `backend/app/services/cooks.py` | register, set capacity, publish menu, read menu on a date, mark unavailable |
| Capacity rule | `backend/app/services/cooks.py` → `assert_capacity(session, cook_id, date, portions)` | **the only capacity check in the system** |
| Router | `backend/app/routers/cooks.py` | the six endpoints of `api-contract.md` §2.1 |
| Tests | `backend/tests/test_cooks.py` | §6 |
| Frontend | `frontend/src/roles/cook/Register.tsx`, `MenuEditor.tsx`, `Capacity.tsx` | registration, weekly menu with tag pickers and price, capacity field showing today's assigned portions |

## 4. Build sequence

1. **Zone and cook tables.** `cook` carries `max_meals_per_day` as the **only** capacity source of truth (CK-01, CK-03), `phone` unique.
2. **Versioned menu (CK-02, CK-05, POL-13).** `cook_menu_day` rows are **append-only**: a price or menu change *inserts* a new row with a new `effective_from` and stamps `superseded_at` on the superseded one. This is the structural decision of the module — a subscription stores the `menu_day_id` it bought at, so a prepaid month keeps its old price by construction, not by a rule someone has to remember in every future read path. Index `(cook_id, weekday, effective_from)`.
3. **`assert_capacity()` (CK-03) — the hard one.** Three properties it must have:
   - **Portions, not orders.** A 3-eater subscription consumes 3 (POL-15). Counting orders silently overbooks a cook by the number of shared subscriptions they serve.
   - **Inside the caller's transaction**, with the cook row locked, so a concurrent assignment cannot slip between check and insert.
   - **Nothing changed on failure.** The `CAPACITY_FULL` error propagates and rolls the transaction back — no partial assignment followed by compensation. That is the literal wording of the CK-03 acceptance criterion.
   The error body carries `capacity`, `used` and `requested` so the UI and the Ops feed can explain the refusal.
4. **Unavailability (CK-04).** Allowed **at any time** — a gas cylinder does not respect cutoffs. The service inserts the row, emits `cook.unavailable`, hands every already-generated affected order to the RP flow, and raises the `cook_cancelled` exception for Ops. Order generation then treats the date as a hard block for that cook.
5. **Price change (CK-05).** A new menu row with `effective_from` validated as future against the demo clock. Existing subscriptions and generated orders are untouched because they reference the old row by id.
6. **Endpoints and screens.** `GET /cooks/{id}` returns `max_meals_per_day` alongside today's `assigned_portions`, so the cook and the OP near-capacity detector can see headroom without a second call.

## 5. Interfaces

**Exposes:** `assert_capacity()` (called by OR-02 and RP-01 — one implementation, two callers, which is the only way those two can be guaranteed to agree), `menu_day(cook, date)`, `cook_unavailable(cook_id, date)`, `spare_capacity(cook, date)`, and the six CK endpoints.
**Emits:** `cook.registered`, `cook.capacity_changed`, `cook.menu_published`, `cook.price_changed`, `cook.unavailable`.
**Ledger:** none. Capacity and menu changes have no accounting consequence until a meal is delivered or forfeited (LG-04).

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| Capacity boundary: `used + portions == capacity` succeeds; `+1` raises `CAPACITY_FULL` and leaves the order count unchanged | CK-03, AC 1 |
| Portion counting: one 3-eater subscription consumes 3 of a capacity-10 cook | CK-03, POL-15 |
| Publish a price change, then read a pre-existing subscription → old price | CK-05, POL-13, AC 2 |
| Publish a price change, then create a new subscription → new price | POL-13 (its other half) |
| Unavailability on a day with existing orders routes every order into the RP flow | CK-04 |

Spec test cases to satisfy: **CK-TC-01 … CK-TC-07**.

## 7. Risks and watch-points

- **A second capacity check appearing elsewhere.** OR and RP must import this one. Two implementations of one rule are two chances to disagree (`designs/README.md` §2).
- **Mutating a menu row** instead of superseding it would quietly break POL-13 and the CK-05 acceptance criterion. The repository should expose no update for `cook_menu_day`.
- **Counting orders instead of portions** is the subtle overbooking bug; the 3-eater test in §6 is the guard.
- **UI-side capacity pre-filtering** is fine for usability but is never the enforcement point (NFR-06, A-01).

## 8. Done when

- [ ] A cook can register, set capacity, and publish a 5-day menu with diet tags, allergen tags and price.
- [ ] `cook_menu_day` has no update path; a change supersedes.
- [ ] `assert_capacity()` is portion-based, in-transaction, and rolls back entirely on refusal.
- [ ] Unavailability delegates to RP and raises `cook_cancelled`.
- [ ] `GET /cooks/{id}` returns capacity and today's assigned portions together.
- [ ] CK-TC-01 … CK-TC-07 and the five tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| CK-01 | §4.1 `cook` table, `POST /cooks` |
| CK-02 | §4.2 `cook_menu_day` with diet/allergen tags and price |
| CK-03 | §4.3 `assert_capacity()` — portions, in-transaction, nothing changed on failure |
| CK-04 | §4.4 `cook_unavailability`, delegation to RP, Ops exception |
| CK-05 | §4.5 new versioned row with future `effective_from` |
| POL-02 | cooks set their own capacity and prices |
| POL-13 | §4.2 versioned rows; subscription holds `menu_day_id` |
| POL-15 | §4.3 portions, not orders |
| NFR-06 | capacity enforced in the service, never in the UI |
