# Dabba — Tasks

Status: Tasks v1 · Date: 2026-12-17
Derived **only** from [`requirements.md`](requirements.md) and [`plans/`](plans) (which themselves cite `specifications/` and `designs/`). No requirement, policy, feature or design decision is added here: every task is a step of some plan's §4 build sequence, restated as a unit of work with its artefacts and its requirement IDs attached.

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → Plan ✔ → **Tasks (this document)** → Implement.

---

## 1. How this list is built

Per [`plans/README.md`](plans/README.md) §6, the breakdown is: **the shared foundations of §3 as step 0**, then the tasks of each plan's **§4 build sequence**, in the **§2 build order** — EV, LG, CK, SB, SK, OR, CD, RP, DL, FC, OP.

| Column | Meaning |
|---|---|
| **ID** | `<prefix>-T<n>`; `F-T<n>` for the foundations. Stable — implementation commits and test names should quote it. |
| **Task** | one unit of work, small enough to finish and verify on its own |
| **Artefacts** | the file paths the owning plan §3 names |
| **Serves** | the requirement, policy and design-decision IDs the plan step cites |
| **Plan** | the plan §4 step this task comes from, so every task is checkable against its source |

**Ordering rule.** Tasks are listed in dependency order and should be done in it. Within a module the order is the plan's own build sequence, which is not arbitrary: `classify()` before the adjustment table, `attribute()` before the fault row, money arithmetic before the posting table, the demo clock before any detector.

**Two rules that hold across every task:**
- A rule named in [`plans/README.md`](plans/README.md) §4 — `assert_capacity()`, `is_safe()`, `classify()`, `post()`, `emit()`, `now_ist()` — is implemented **once**, in its owning task, and imported everywhere else. A task that reimplements one has failed even if its tests pass.
- Capacity, ledger balance and allergen safety are enforced **server-side** (NFR-06, A-01). A UI task never becomes the guard.

---

## 2. Step 0 — Shared foundations

No module owns these, and all eleven need them (`plans/README.md` §3). Nothing below this section can start until F-T1 … F-T4 are done.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| F-T1 | **App skeleton.** FastAPI app, the `routers → services → domain → repo` layering, SQLModel engine and session dependency, SQLite file, and the `{code, message, details}` error model with its exception handler. | `backend/app/main.py`, `db.py`, `errors.py` | NFR-01, NFR-02, `architecture.md` §7 | README §3 |
| F-T2 | **`config.py`.** Every threshold as configuration, not a literal: `commission_pct` = 15, `skip_cutoff_hour_ist` = 20:00 day-before, `ready_by_ist` = 11:15, `delivery_window_ist` = 12:00–13:00, `replacement_decline_time` = 10:30, late threshold = 30 min, `ready_buffer_minutes`, pending-sync threshold, near-capacity threshold, `payout_week` = Mon–Sun. | `backend/app/config.py` | POL-04, POL-12, POL-16, POL-17, POL-18, FC-03, `architecture.md` §8 | README §3 |
| F-T3 | **`clock.py` — the one time source.** `now_ist()` reading the single `demo_clock` row. Every cutoff, promise and detector reads this; **no `datetime.now()` is permitted anywhere else** (rider `device_ts` is the one documented exception, DL-03). Built here as a foundation; its Ops control surface is OP-T1. | `backend/app/clock.py` | POL-19, OP-04, A-05 | README §3 |
| F-T4 | **Pure domain package.** The DB-free rule functions the NFR-07 tests target directly, each as its own module: `calendar.working_days()`, `safety.is_safe()`, `money.py`, `address.py`, `cutoff.classify()`, `attribution.py`, `compensation.py`. Create the package and the two shared ones now (`working_days`, `is_safe`); the rest land with their owning module (SK-T1, LG-T1, SB-T1, FC-T1). | `backend/app/domain/` | SB-03, RP-06, POL-10, `architecture.md` §5.2, §5.3 | README §3 |
| F-T5 | **Frontend shell.** React app, generated API types from the OpenAPI contract, the mock role/user switcher (Customer / Cook / Rider / Ops), and the shared polling hook. No websockets anywhere. | `frontend/src/`, `frontend/src/api/`, `RoleSwitcher.tsx` | NFR-02, NFR-03, NFR-04 | README §3 |
| F-T6 | **`seed.py`.** The demo data of `requirements.md` §7 shaped by `data-model.md` §5: 3–4 cooks across `koramangala` / `whitefield` with different capacities and tags (one Jain-friendly, one with peanut), customers including a peanut-allergic one, a Jain eater and a shared flatmate subscription, 2 riders, 1 Ops/Finance user, a small holiday calendar. Run last among the foundations; extend as each module's tables land. | `backend/app/seed.py` | §7, POL-15, NFR-03 | README §3 |

---

## 3. Module 1 — Event log (EV)

Plan: [`event-log-plan.md`](plans/event-log/event-log-plan.md). First, because every module after it emits.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| EV-T1 | **`Event` table and enums.** `id` monotonic, `type`, `actor_type`, `actor_id`, `entity_type`, `entity_id`, `payload` JSON, **`occurred_at` and `recorded_at` as two separate columns**; indexes on `(entity_type, entity_id)` and `occurred_at`. | `backend/app/models/event.py` | EV-01, `data-model.md` §3.9 | §4.1 |
| EV-T2 | **`emit()`.** `emit(session, type, actor, entity, payload, occurred_at=None)` — adds to the **caller's** session, never opens or commits one of its own, so the state change and its event commit together or not at all. | `backend/app/services/events.py` | EV-01, A-02 | §4.2 |
| EV-T3 | **Append-only enforcement.** Repository with select-and-insert functions only; the **absence** of an update/delete function is the enforcement. | `backend/app/repo/events.py` | EV-01 | §4.3 |
| EV-T4 | **`EventType` catalogue.** Every event string from design §4 as one string enum, grouped by module, named `entity.past_tense_verb`, so a typo is an import error rather than an unqueryable row. Payloads carry **values, not references**. | `backend/app/services/events.py` | EV-01, FC-05 | §4.4, §5 |
| EV-T5 | **`GET /events` + Ops event trail.** Four filters (`entity_type`, `entity_id`, `type`, `from`/`to`), explicit `response_model`. **No `POST /events`** — an event writable outside a business transaction would be an event that did not happen. | `backend/app/routers/events.py`, `frontend/src/roles/ops/EventTrail.tsx` | EV-01, NFR-02 | §4.5 |
| EV-T6 | **Tests.** The six of plan §6 — rollback leaves no event, full-slice walk, `occurred_at` ≠ `recorded_at` for an offline rider event, replay adds no events, no update/delete exposed, value-carrying payload. Plus **EV-TC-01 … EV-TC-10**. | `backend/tests/test_event_log.py` | NFR-07 | §6 |

---

## 4. Module 2 — Ledger, payouts and reconciliation (LG)

Plan: [`ledger-payouts-and-reconciliation-plan.md`](plans/ledger-payouts-and-reconciliation/ledger-payouts-and-reconciliation-plan.md). The posting engine every money-moving module calls.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| LG-T1 | **Money arithmetic, first.** `commission(price) = price * pct // 100` (integer floor) and `cook_share(price) = price - commission(price)` — **derived by subtraction, never computed independently**. Integer paise throughout; no float enters the system, API included (`*_paise` fields). | `backend/app/domain/money.py` | LG-01, POL-12 | §4.1 |
| LG-T2 | **Tables and the eight-account chart.** `LedgerTransaction`, `LedgerEntry`, `Payout`, `Account` / `EntryDirection` enums. `refunds_paid` is a **clearing account** — released into, then settled from. Both tables insert-only. | `backend/app/models/ledger.py`, `backend/app/repo/ledger.py` | LG-02, LG-03, `data-model.md` §3.8 | §4.2 |
| LG-T3 | **`post()` — the balance guard.** Asserts `sum(debits) == sum(credits)` and `all(amount > 0)` **before commit, inside the caller's transaction**, raising `LEDGER_UNBALANCED` (500 — a bug, never a user path). This makes LG-02's first acceptance criterion an invariant rather than something reconciliation discovers later. | `backend/app/services/ledger.py` | LG-02, NFR-06 | §4.3 |
| LG-T4 | **The posting table.** One named function per row of design §3: subscription payment, delivery, forfeit, early-skip refund, refund settlement, credit issued, credit spent, replacement R≥P, replacement R<P, compensation kitchen / rider / undetermined, refund wrong-or-missing kitchen / Dabba, payout, rider payment, correction. Three properties to hold: the advance is released **meal by meal**; a **forfeit posts identically to a delivery** (one fact, not two code paths); a **cancelled order posts nothing**. | `backend/app/services/ledger.py` | LG-04, POL-03, RP-04 | §4.4 |
| LG-T5 | **Corrections.** A correction is a **new** transaction mirroring the original with `reverses_txn_id` set. Confirm no update path exists that a future caller could reach. | `backend/app/services/ledger.py` | LG-02 | §4.5 |
| LG-T6 | **Weekly payouts.** Mon–Sun week, `pay_on_date` the following Monday. Meals `delivered` **or** `forfeited` count; cancelled and replaced-away do not. Commission summed **per meal**, not on the weekly gross. Deductions are **not recomputed** — the payout pays out the `cook_payable` balance, so payout and ledger cannot disagree. | `backend/app/services/ledger.py` | LG-05, POL-17, POL-03 | §4.6 |
| LG-T7 | **Reconciliation — four checks.** Double-entry equality (naming any offending transaction with its entries); the `customer_advance` movement check; account balances with sign expectations; payout tie-out against `cook_payable` debits. A discrepancy is **displayed, never silently corrected**, and raises `reconciliation_discrepancy` for Ops. | `backend/app/services/ledger.py` | LG-06, OP-01 | §4.7 |
| LG-T8 | **Endpoints and Ops/Finance screens.** `GET /ledger/transactions`, `GET /ledger/balances`, `GET /ledger/reconciliation`, `POST /ops/payouts/generate`, `GET /payouts`. Balances, transaction list with entries, reconciliation panel, payout detail showing gross / commission / deductions / net. **No endpoint writes an entry directly** — entries exist only as the by-product of a business event. | `backend/app/routers/ledger.py`, `frontend/src/roles/ops/Books.tsx`, `Payouts.tsx` | LG-03, LG-04, LG-06, NFR-02 | §4.8, §5 |
| LG-T9 | **Tests.** The seven of plan §6 — the mixed-event balance property, 40 × ₹100 → ₹3,400 (and ₹3,150 after a ₹250 deduction), forfeit in the payout / cancelled not, `LEDGER_UNBALANCED` inserts nothing, refund leaves originals unchanged, the **₹99 rounding case**, advance returns to zero. Plus **LG-TC-01 … LG-TC-12**. | `backend/tests/test_ledger.py` | NFR-07, LG ACs 1–3 | §6 |

---

## 5. Module 3 — Cook onboarding and menu (CK)

Plan: [`cook-onboarding-and-menu-plan.md`](plans/cook-onboarding-and-menu/cook-onboarding-and-menu-plan.md). First domain module; SB and OR read what it publishes. Moves no money.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| CK-T1 | **Zone and cook tables.** `Zone`; `Cook` carrying `max_meals_per_day` as the **only** capacity source of truth, `phone` unique. | `backend/app/models/cook.py` | CK-01, CK-03, POL-02 | §4.1 |
| CK-T2 | **Versioned menu.** `cook_menu_day` **append-only**: a price or menu change *inserts* a new row with a new `effective_from` and stamps `superseded_at` on the superseded one; `DietTag` / `AllergenTag` enums; index `(cook_id, weekday, effective_from)`. The repository exposes **no update** for this table — a subscription stores the `menu_day_id` it bought at, so a prepaid month keeps its price by construction. | `backend/app/models/cook.py` | CK-02, CK-05, POL-13 | §4.2 |
| CK-T3 | **`assert_capacity(session, cook_id, date, portions)` — the only capacity check in the system.** Three properties: **portions, not orders** (a 3-eater subscription consumes 3); **inside the caller's transaction** with the cook row locked; **nothing changed on failure** — `CAPACITY_FULL` propagates and rolls back, with `capacity`, `used` and `requested` in the error body. | `backend/app/services/cooks.py` | CK-03, POL-15, NFR-06 | §4.3 |
| CK-T4 | **Unavailability.** Allowed **at any time** — a gas cylinder does not respect cutoffs. Insert the row, emit `cook.unavailable`, hand every already-generated affected order to the RP flow, raise `cook_cancelled` for Ops. Generation then treats the date as a hard block. | `backend/app/services/cooks.py` | CK-04, RP-01, OP-01 | §4.4 |
| CK-T5 | **Price change.** A new menu row with `effective_from` validated as **future against the demo clock**. Existing subscriptions and generated orders are untouched because they reference the old row by id. | `backend/app/services/cooks.py` | CK-05, POL-13 | §4.5 |
| CK-T6 | **Endpoints and cook screens.** The six endpoints of `api-contract.md` §2.1; `GET /cooks/{id}` returns `max_meals_per_day` **alongside today's `assigned_portions`**, so the cook and OP's near-capacity detector see headroom without a second call. Registration, weekly menu editor with tag pickers and price, capacity field. Emits `cook.registered`, `cook.capacity_changed`, `cook.menu_published`, `cook.price_changed`, `cook.unavailable`. | `backend/app/routers/cooks.py`, `frontend/src/roles/cook/Register.tsx`, `MenuEditor.tsx`, `Capacity.tsx` | CK-01, CK-02, EV-01, OP-01 | §4.6, §5 |
| CK-T7 | **Tests.** The five of plan §6 — capacity boundary (`used + portions == capacity` passes, `+1` raises and changes nothing), portion counting with a 3-eater subscription, price change invisible to a prepaid subscription and visible to a new one, unavailability routing every order to RP. Plus **CK-TC-01 … CK-TC-07**. | `backend/tests/test_cooks.py` | NFR-07, CK ACs 1–2 | §6 |

---

## 6. Module 4 — Discovery and subscription (SB)

Plan: [`discovery-and-subscription-plan.md`](plans/discovery-and-subscription/discovery-and-subscription-plan.md). First customer-facing module.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| SB-T1 | **Tables and the address normaliser.** `customer` storing `address_raw` **and** `address_normalised`; `eater` with its own diet and allergen tags; `subscription`, `subscription_eater`, `trial_claim`. `normalise_address()` is pure — lowercase, strip punctuation, collapse whitespace, expand common abbreviations — which is the only reason POL-11 is enforceable. `trial_claim` gets **two separate unique indexes**, on `phone` and on `address_normalised`, at creation: the rule must survive a race, so the database holds it as well as the service. | `backend/app/models/customer.py`, `backend/app/domain/address.py` | SB-02, SB-06, POL-11, `data-model.md` §4 | §4.1 |
| SB-T2 | **Account creation.** `POST /customers` takes name, phone, address, zone and the eater profiles in one request; the `otp` field is accepted and **any value passes** (mock, per §2.3). Emits `customer.registered` and one `eater.added` per profile. | `backend/app/services/subscription.py` | SB-02, NFR-03 | §4.2 |
| SB-T3 | **Safe matching.** `GET /customers/{id}/matches?date_from&date_to` loads cooks serving the customer's zone and evaluates the shared **`is_safe(menu_day, eaters)`** over **every working day** of the period. Three points as written: the constraint is the **union** across all eaters; a cook safe on four days and unsafe on the fifth is **not** a match; unsafe cooks are **omitted from the response body entirely**, not greyed out — a greyed-out card is still an offer. | `backend/app/services/subscription.py`, `backend/app/repo/customers.py` | SB-01, SB-03, SB-05, POL-15, A-01 | §4.3 |
| SB-T4 | **Subscription purchase.** `days = working_days(start, end)`, `portions = len(eater_ids)`, `amount = len(days) × price_paise × portions`. Holidays never enter `days`, so they are never charged and no holiday-refund path has to exist. The row stores `menu_price_paise`, `working_days`, `amount_paid_paise` and `menu_day_id` as a **snapshot nothing recomputes later**. | `backend/app/services/subscription.py` | SB-04, SB-05, POL-10, POL-13 | §4.4 |
| SB-T5 | **The advance posting.** Call LG's subscription-payment function: Dr `cash` / Cr `customer_advance` for the full amount — a **liability**, released meal by meal at delivery or forfeit. Subscription row, eater links, ledger transaction and `subscription.created` commit in **one transaction**. | `backend/app/services/subscription.py` | SB-04, LG-04, A-03, `architecture.md` §6 | §4.5 |
| SB-T6 | **Free trial.** `POST /trial` normalises the address, then runs **two independent lookups** — a match on phone rejects, a match on normalised address rejects, **either, not both**. 409 `TRIAL_ALREADY_CLAIMED` **naming which of the two matched**, because "not eligible" with no reason generates the support call Ops is trying to avoid. Emits `trial.claimed` / `trial.rejected`. | `backend/app/services/subscription.py` | SB-06, POL-11 | §4.6 |
| SB-T7 | **Customer screens.** Signup with mock OTP, eater profile editor, match list (only safe cooks ever arrive), purchase summary showing working days × price × portions, trial form rendering the server's reason **verbatim**. Every route carries an explicit `response_model`. | `backend/app/routers/subscription.py`, `frontend/src/roles/customer/Signup.tsx`, `EaterProfiles.tsx`, `CookBrowse.tsx`, `Subscribe.tsx`, `TrialClaim.tsx` | SB-01 … SB-06, NFR-02 | §4.7 |
| SB-T8 | **Tests.** The nine of plan §6 — union safety, cook unsafe on one weekday excluded entirely, peanut cook **absent from the body**, trial rejected on phone-only and address-only with distinguishable reasons, `"12, MG Road "` collides with `"12 mg road"`, a holiday charges one day fewer, 21 × ₹100 → 210000 paise balanced, price change leaves the prepaid subscription unchanged while a new one prices at the new rate, 3-eater stores `portions = 3`. Plus **SB-TC-01 … SB-TC-14**. | `backend/tests/test_discovery_and_subscription.py` | NFR-07, SB ACs 1–3 | §6 |

---

## 7. Module 5 — Skip, pause and redirect (SK)

Plan: [`skip-pause-and-redirect-plan.md`](plans/skip-pause-and-redirect/skip-pause-and-redirect-plan.md). The first module whose whole behaviour turns on the clock.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| SK-T1 | **`classify(target_date, now)` — pure, first.** `cutoff = 20:00 IST on target_date − 1 day` from config; `early` when `now <= cutoff`, else `late`. The boundary is **inclusive**: at exactly 20:00:00 the skip is still early. Pure and session-free, with `now` as an argument — that is what makes the three acceptance criteria three unit-test calls and the demo clock substitutable. | `backend/app/domain/cutoff.py` | SK-02, POL-04, POL-19, A-05 | §4.1 |
| SK-T2 | **`day_adjustment` table.** One row **per affected date**, unique index `(subscription_id, date)` (a second attempt → `ADJUSTMENT_EXISTS`, 409); `AdjustmentKind`, `AdjustmentTiming`, `AdjustmentOutcome` enums. A pause is **not a range object**: it is N rows sharing a `pause_group_id`. A range would re-derive each day's outcome on every read, and once the clock passed a cutoff that would retroactively change a decision the customer had already confirmed. | `backend/app/models/adjustment.py`, `backend/app/repo/adjustments.py` | SK-01, SK-02, POL-09, `data-model.md` §3.3 | §4.2 |
| SK-T3 | **Pause expansion.** Expand the range through `working_days()`. Weekends and Ops holidays produce **no row at all** — they were never charged, so there is nothing to skip. Classify each remaining date **independently against its own cutoff**. | `backend/app/services/adjustments.py` | SK-02, POL-09, POL-10 | §4.3 |
| SK-T4 | **`POST .../adjustments/preview`.** Classifies every date and returns each day's `timing`, its consequence, `outcome_options: [refund, extra_day]` for early days, and the "forfeited, no refund" warning plus `requires_acknowledgement` for late ones — and **changes nothing**. This endpoint exists because SK-04 says the customer must be told *before* confirming. | `backend/app/services/adjustments.py` | SK-04 | §4.4 |
| SK-T5 | **Confirm.** Rejects the call when any day is late and `acknowledged_forfeit` is not `true`, and **stores the acknowledgement on the row** — "the customer was told" becomes a server-enforced fact with an audit trail rather than a UI promise. All days, their rows, their ledger entries and their events commit **together or not at all**. | `backend/app/services/adjustments.py` | SK-03, SK-04, POL-05, POL-06 | §4.5 |
| SK-T6 | **Outcomes and postings, via LG only.** Early + `refund` → Dr `customer_advance` / Cr `refunds_paid`. Early + `extra_day` → **post nothing** (the advance stays a liability, consumed on the extra day's delivery; inventing a transaction here would pay out and re-collect the same rupee). Late → forfeit, posted by calling LG's **delivery posting rule** — to the books a forfeited meal *is* a meal the cook was paid for, which is why the weekly payout still includes it. | `backend/app/services/adjustments.py` | SK-03, SK-04, POL-03, POL-05, POL-06, LG-04 | §4.6 |
| SK-T7 | **Redirect validation, in order.** Cutoff first, then zone: `REDIRECT_AFTER_CUTOFF` (409) then `ZONE_NOT_SERVICEABLE` (409) — two distinct codes so the customer learns the actual reason and tests assert on the code, not on prose. An accepted redirect writes `redirect_address` / `redirect_zone_id` and **moves no money**; OR picks it up with no further coordination. | `backend/app/services/adjustments.py` | SK-05, POL-08 | §4.7 |
| SK-T8 | **Ops sickness waiver.** Set `outcome = waived_to_early`, stamp `waived_by` / `waived_at`, post a **reversing transaction carrying `reverses_txn_id`**, then post the early-skip outcome, then emit `forfeit.waived`. The original forfeit entries are **never edited** — the books must keep showing that a forfeit happened and was reversed. | `backend/app/services/adjustments.py` | SK-06, POL-07, LG-02 | §4.8 |
| SK-T9 | **Screens.** Customer: the three-tab skip / pause / redirect screen driven by preview-then-confirm, confirm disabled until the forfeit box is ticked; adjustment history grouped by `pause_group_id`. Ops: the waiver action on a forfeited adjustment, showing the reversing transaction afterwards. | `backend/app/routers/adjustments.py`, `frontend/src/roles/customer/SkipPauseRedirect.tsx`, `AdjustmentHistory.tsx`, `frontend/src/roles/ops/WaiveForfeit.tsx` | SK-01 … SK-06, NFR-02 | §4.9 |
| SK-T10 | **Tests.** The eleven of plan §6 — `classify()` at 19:59 / 20:00:00 / 20:01, pause rows only on working days, 5-day pause → 3 early + 2 forfeit sharing a `pause_group_id`, confirm without acknowledgement writes nothing, acknowledged forfeit credits `cook_payable` and reaches the payout, `extra_day` posts nothing, `refund` releases the advance, the two redirect rejections, an accepted redirect changes address and zone and moves no money, the waiver balances with originals byte-identical, duplicate day → `ADJUSTMENT_EXISTS`. Plus **SK-TC-01 … SK-TC-13**. | `backend/tests/test_skip_pause_redirect.py` | NFR-07, SK ACs 1–3 | §6 |

> **Watch-point carried from plan §7:** capture `now` **once** at the top of `preview()` and `confirm()`. Two reads could straddle 20:00 and give one request two different truths about the same cutoff.

---

## 8. Module 6 — Daily order generation (OR)

Plan: [`daily-order-generation-plan.md`](plans/daily-order-generation/daily-order-generation-plan.md). Consumes what the previous five produced; posts nothing.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| OR-T1 | **`order` and `batch` tables, with the idempotency index.** The unique index on `(subscription_id, date)` goes in **now**, not later — it is the *mechanism* of idempotency, not a safety net over one. Indexes on `(cook_id, date)` and `(batch_id)`; `OrderStatus` enum. | `backend/app/models/order.py` | OR-01, NFR-05, `data-model.md` §3.4 | §4.1 |
| OR-T2 | **Working-day gate.** `generate_day()` returns early with `skipped="not a working day"` on a weekend or a `holiday` date. Holidays produce **no orders at all** rather than cancelled ones — the same fact SB-T4 uses when it declines to price them. | `backend/app/services/orders.py` | OR-01, POL-10 | §4.2 |
| OR-T3 | **Adjustment filter — before capacity.** For each active subscription covering the date: `skip` and `pause_day` → `continue`; `redirect` → substitute `redirect_address` / `redirect_zone_id`. This runs **before** `assert_capacity()` so a skipped meal consumes no capacity; reversed, a cook reads as full on a day when half their customers skipped. | `backend/app/services/orders.py`, `backend/app/repo/orders.py` | OR-01, OR-02 | §4.3 |
| OR-T4 | **Capacity by delegation.** Call CK's `assert_capacity(cook_id, date, portions)` per order, inside the generation transaction. One implementation with two callers — here and RP — is the only arrangement in which OR-02 and RP-01 are guaranteed to agree. **No local capacity count.** | `backend/app/services/orders.py` | OR-02, CK-03, NFR-06 | §4.4 |
| OR-T5 | **Overflow is loud, never silent (DD-02).** If capacity is exhausted (a cook *lowered* their maximum mid-month) or the cook is unavailable, the order is still created with `status = unresolved`, an `order_with_no_safe_replacement` exception is raised, and the customer enters RP's refund-or-credit path. Nothing already assigned is changed. | `backend/app/services/orders.py` | DD-02, RP-03, OP-01 | §4.5 |
| OR-T6 | **Frozen promises.** `ready_by = date @ 11:15` and `deliver_by = date @ 13:00`, written once at insert and **never recomputed on read** — a promise that moved with a later config change would make every past FC attribution unreproducible. | `backend/app/services/orders.py` | OR-04, POL-16, FC-02, FC-05 | §4.6 |
| OR-T7 | **Batching per zone.** `assign_batches(date)`: one batch per zone per day spanning **every kitchen in that zone**, pickups ordered by cook so each kitchen is visited once, drops ordered by address; where a zone has more than one rider, split round-robin by portion count. A **stable sort, not route optimisation** (DD-12 — map routing is §2.3 "later"). | `backend/app/services/orders.py` | OR-03, DD-12 | §4.7 |
| OR-T8 | **Idempotency guard and the Ops trigger.** `POST /ops/days/{date}/generate` returns the **existing plan** when orders for the date already exist. Generation is Ops-triggered (and by the demo clock crossing into a new day), **not a background scheduler** — one fewer moving part, and the step is visible on stage. The whole day is one transaction: a mid-way failure leaves zero orders, never half a day. | `backend/app/services/orders.py`, `backend/app/routers/orders.py` | OR-01, NFR-05, NFR-08 | §4.8 |
| OR-T9 | **Events and the summary.** `day.generated` (subscriptions considered / created / skipped / unresolved), `order.created`, `batch.created`, `order.unresolved`; `cook_near_or_over_capacity` raised with the summary when a cook finishes at or above their declared maximum. | `backend/app/services/orders.py` | EV-01, OP-01 | §4.9 |
| OR-T10 | **Ops screens.** The generate button rendering the `GenerationResult` counts, the day's orders filtered by cook / customer / status, the per-zone batch view with pickups and drops. Polled. | `frontend/src/roles/ops/GenerateDay.tsx`, `Orders.tsx`, `Batches.tsx` | OR-01, OR-03, NFR-04 | §4.10 |
| OR-T11 | **Tests.** The eight of plan §6 — holiday produces no orders, a skipped day **consumes no capacity**, a paused day produces none, a redirected day lands at the new address in the **new zone's** batch, the eleventh portion becomes `unresolved` with nothing already assigned changed, re-running returns the existing plan, every order carries 11:15 / 13:00 on its own date, three cooks in one zone land in one batch. Plus **OR-TC-01 … OR-TC-10**. | `backend/tests/test_order_generation.py` | NFR-07, CK-03 AC (inherited) | §6 |

> **No ledger call exists anywhere in this module.** Money moves at delivery or forfeit, never when an order is merely planned — which is exactly why a cook who cancels before pickup is simply never paid, with nothing to reverse.

---

## 9. Module 7 — Cook day-of operations (CD)

Plan: [`cook-day-of-operations-plan.md`](plans/cook-day-of-operations/cook-day-of-operations-plan.md). **No new tables** — CD writes two columns, `order.ready_at` and `order.status`, and posts nothing.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| CD-T1 | **The day read.** `GET /cooks/{id}/today?date=` returning one response built to be cooked from: `server_time`, `date`, `ready_by`, `minutes_to_ready_by`, capacity, the meal, `totals`, the orders, the batches — **scoped to the single date in the query**, not filtered in the UI. | `backend/app/services/cook_day.py`, `backend/app/schemas/cook_day.py`, `backend/app/repo/orders.py` (extend) | CD-01 | §4.1 |
| CD-T2 | **Portions beside orders.** `totals` reports `orders` and `portions` separately and each order carries its own `portions`. A cook cooks portions, not orders; showing only the order count is how a three-eater flatmate subscription gets under-cooked — and it is the same unit capacity is counted in, so the two cannot drift. | `backend/app/schemas/cook_day.py` | CD-01, POL-15 | §4.2 |
| CD-T3 | **Allergen notes as a prohibition.** Per-order `notes.diet` and `notes.allergens_to_avoid`. The field name is the instruction the cook must follow, not the eater's medical profile — the kitchen needs "no peanut", not a diagnosis. | `backend/app/schemas/cook_day.py` | CD-01 | §4.3 |
| CD-T4 | **Countdown from `server_time`.** `minutes_to_ready_by` computed server-side against the demo clock and the order's **stored** `ready_by`. A device-clock countdown would be wrong the moment Ops moves the clock — which is the only way the whole day gets exercised in one session. | `backend/app/services/cook_day.py` | POL-16, OR-04, A-05 | §4.4 |
| CD-T5 | **Poll at 15 s.** The cook view polls this one endpoint; no websockets. Every response carries `server_time` so the countdown re-renders against system time. | `frontend/src/roles/cook/Today.tsx` | NFR-04 | §4.5 |
| CD-T6 | **Mark ready.** `POST /orders/{id}/ready` sets `ready_at = clock.now_ist()` and `status = ready` in one transaction, emitting `order.ready {ready_by, ready_at, late_by_minutes}`. **The server sets the timestamp; there is no `ready_at` field in any request schema** — a client-supplied time would be a kitchen's claim, not evidence against it. | `backend/app/services/cook_day.py` | CD-02, FC-02 | §4.6 |
| CD-T7 | **Bulk ready.** `POST /cooks/{id}/ready-all?date=` marks every still-`planned` order of the day ready in **one transaction** — a cook finishes a batch of tiffins at once, and five taps on a phone in a working kitchen is five chances to miss one. | `backend/app/services/cook_day.py` | CD-02 | §4.7 |
| CD-T8 | **Late is recorded, not blocked.** Marking ready after `ready_by` succeeds and stores `late_by_minutes` in the event payload. Lateness is a fact for attribution, not an error to prevent — blocking it would destroy exactly the evidence FC-02's first acceptance criterion is decided on. | `backend/app/services/cook_day.py` | CD-02, POL-16, FC-02 | §4.8 |
| CD-T9 | **Per-order cancel guard.** `POST /orders/{id}/cancel`: status must be `planned` or `ready`; once `picked_up`, reject with `ORDER_NOT_CANCELLABLE`. "Before pickup" is guarded **per order, not per day** — if the rider has collected three of five tiffins, those three stand and the other two cancel. A `ready` order is still cancellable: ready is not pickup. | `backend/app/services/cook_day.py` | CD-03 | §4.9 |
| CD-T10 | **Cancellation consequences, delegated.** Per affected order: release the cook's capacity, set `status = cancelled`, emit `order.cancelled_by_cook {reason, portions}`, hand the order to **`RP.reassign(order)`**, raise `cook_cancelled`. CD reimplements none of the search, the offer or the refund-or-credit path — one reassignment rule, in RP, where RP-06's hard safety constraint already lives. Build against the signature with a stub; wire it when RP lands. | `backend/app/services/cook_day.py` | CD-03, RP-01, RP-05, OP-01 | §4.10 |
| CD-T11 | **Whole-day cancel.** `POST /cooks/{id}/cancel-day` runs CD-T10 over the day's cancellable orders, emits `cook.day_cancelled {date, reason, order_ids}`, **and inserts a `cook_unavailability` row** — that row is what generation treats as a hard block, so re-running it cannot quietly recreate the orders the cook just cancelled. | `backend/app/services/cook_day.py` | CD-03, CK-04 | §4.11 |
| CD-T12 | **Return the per-order outcome.** Both cancel endpoints respond with what happened to **every** affected order — reassigned and to whom, sent to refund-or-credit, or refused as already picked up. The cook is the person who most wants to know whether their customers are covered. | `backend/app/routers/cook_day.py` | CD-03, NFR-02 | §4.12 |
| CD-T13 | **Cook screen.** `Today.tsx` in cooking order: countdown, portions, per-order allergen prohibitions, batch and pickup time; ready, ready-all, cancel-order, cancel-day; the outcome panel. **Deliberately absent:** no ledger call, no reassignment logic, no ready-time request field, no "un-ready" endpoint. | `frontend/src/roles/cook/Today.tsx` | CD-01 … CD-03, NFR-04 | §4.13 |
| CD-T14 | **Tests.** The eight of plan §6 — `ready_at` from the clock with a body-supplied one ignored, ready at 11:40 vs 11:15 records `late_by_minutes = 25` and attributes to the kitchen, `picked_up` → `ORDER_NOT_CANCELLABLE` while `ready` cancels, cancel-day releases capacity + calls RP + blocks re-generation, portions vs orders for a 3-eater subscription, the day view scoped to today with notes and batch, `ready-all` in one transaction, a mixed-state day answered in one response. Plus **CD-TC-01 … CD-TC-09**. | `backend/tests/test_cook_day.py` | NFR-07, FC-02 + RP ACs (inherited) | §6 |

---

## 10. Module 8 — Cook cancellation and replacement (RP)

Plan: [`cook-cancellation-and-replacement-plan.md`](plans/cook-cancellation-and-replacement/cook-cancellation-and-replacement-plan.md).

> **RP-06 governs this module.** An unsafe replacement must never be offered, and that **outranks the "guaranteed lunch" promise** (A-07): when the constraint and the guarantee conflict, the constraint wins and the order goes to refund-or-credit. Every task is arranged so that producing an unsafe offer would require **deleting a check**, not taking an unusual path through one.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| RP-T1 | **`replacement_offer` table and enums.** `decline_deadline` is **stored on the row** at offer time (that day's 10:30), not computed at read time, so an Ops config change cannot retroactively move a deadline a customer was already shown. `state` carries only what was *written* — `declined`, `none_available`; `accepted` is derived in RP-T6. | `backend/app/models/replacement.py` | RP-02, POL-18, `data-model.md` §3.5 | §4.1 |
| RP-T2 | **Candidate search — safety before capacity.** Filter in this order: serves the zone → not the cancelling cook → not unavailable that date → **`is_safe(menu_day(cook, date), eaters)`** → `spare_capacity >= order.portions`. Safety filters **first** so there is no branch in which an unsafe cook is "considered but rejected late" — an unsafe cook never exists as a candidate at all. `is_safe()` is **imported from the shared domain, never re-implemented**. | `backend/app/domain/replacement_search.py` | RP-01, RP-06, SB-03, A-07 | §4.2 |
| RP-T3 | **Candidate ordering.** `min(candidates, key=(price_delta, -spare_capacity))` — closest price first, minimising what Dabba absorbs; then most spare capacity, leaving the tightest cooks free for the orders still to be placed. Both are **tie-breakers on an already-safe list**; neither can promote an unsafe cook. | `backend/app/domain/replacement_search.py` | RP-04 | §4.3 |
| RP-T4 | **Placement, one order at a time.** Inside the cancellation transaction: re-assert **CK's `assert_capacity()`** (the spare-capacity read is advisory; the transactional check is authoritative), mint the replacement order with the **replacement cook's own menu for that day** (a *different meal* — this module matches constraints, not dishes), `price_paise` = what the customer paid, `replaced_from_order_id` set, the original's `ready_by` / `deliver_by` carried over; original → `replaced`; insert the offer with `state = offered`. **Partial reassignment is the expected outcome, not a failure** — the loop is per order and never all-or-nothing, and one order's portions are **never split across two cooks**. | `backend/app/services/replacement.py` | RP-01, RP-02, CK-03, OR-02 | §4.4 |
| RP-T5 | **Replacement postings.** Call LG in the same transaction: **R ≥ P** → Dr `customer_advance` P + Dr `platform_absorbed` R−P, Cr `cook_payable` R×(1−c) + Cr `commission_revenue` R×c; **R < P** → the surplus returns as Cr `customer_credit` P−R (**DD-01**, a registered PO-flagged decision — keep it confined to this one function so reversing it costs one line). **The original cook is paid nothing by construction**: postings happen at delivery or forfeit, and a cancelled order reached neither, so there is nothing to reverse. | `backend/app/services/ledger.py` (RP rows), `backend/app/services/replacement.py` | RP-04, DD-01, LG-04 | §4.5, §5 |
| RP-T6 | **Computed offer state.** `offer_state(offer, now)`: `declined` if a decline was recorded before the deadline; `accepted` if no decline and `now >= decline_deadline`; `offered` otherwise. Acceptance is **computed, never written by a job** — the rule stays correct when nothing ran at 10:30 and when Ops moves the demo clock. **There is deliberately no accept endpoint** (DD-09). | `backend/app/services/replacement.py` | RP-02, POL-18, DD-09 | §4.6 |
| RP-T7 | **Decline.** `POST /orders/{id}/replacement/decline`, rejected at or after the deadline with `TOO_LATE_TO_DECLINE` (the offer then stands as `accepted`). On a valid decline, in one transaction: cancel the replacement order, **release the replacement cook's capacity**, **reverse the replacement ledger transaction** with `reverses_txn_id` (never an update), set `state = declined`, present the refund-or-credit choice. | `backend/app/services/replacement.py` | RP-02, RP-03, LG-02 | §4.7 |
| RP-T8 | **No safe replacement.** Original → `status = unresolved`, offer recorded as `none_available`, Ops exception raised, and the **same** refund-or-credit choice offered. The customer is never left with an order that silently does not arrive. | `backend/app/services/replacement.py` | RP-03, RP-05, A-07 | §4.8 |
| RP-T9 | **Resolution.** `POST /orders/{id}/resolution` with `{choice: refund \| credit}`, valid from both the declined and the `none_available` paths, **idempotent on re-submission**. Posts Dr `customer_advance` / Cr `refunds_paid` or Cr `customer_credit`, and emits `order.resolved`. | `backend/app/services/replacement.py`, `backend/app/routers/replacement.py` | RP-03, LG-04, NFR-05 | §4.9, §5 |
| RP-T10 | **Ops exceptions.** `cook_cancelled` on every cancellation with its per-order outcome; `order_with_no_safe_replacement` on every unresolved order with the customer, the constraints that could not be met, and the suggested action "offer refund or credit". Both carry affected orders and customers, so Ops can call the customer before the customer calls them; both use OP's `dedupe_key`. | `backend/app/services/replacement.py` | RP-05, OP-01, OP-02 | §4.10 |
| RP-T11 | **Customer replacement card.** The new cook, the new meal labelled as a replacement, the 10:30 countdown, Decline, and — after a decline or when nothing safe was found — the refund-or-credit choice. Polled. **No endpoint triggers a reassignment and none accepts an offer.** | `frontend/src/roles/customer/ReplacementCard.tsx` | RP-02, RP-03, NFR-04, DD-09 | §4.11 |
| RP-T12 | **Tests.** The ten of plan §6 — the 6 / 4 / 1 split with all six final statuses asserted, a Jain subscription where the only cook with spare capacity serves onion (order goes `unresolved`, constraint never relaxed), the peanut case **absent from the candidate list rather than rejected later**, decline at 10:29 vs `TOO_LATE_TO_DECLINE` at 10:31, silence computing as `accepted` with no job having run (and reverting to `offered` when the clock moves back), R > P → `platform_absorbed` = R − P balanced, R < P → `customer_credit` = P − R balanced, the original cook's `cook_payable` unchanged with **no reversal present**, declined-then-credit raises `customer_credit` by the meal price, both exceptions carrying customer and suggested action. Plus **RP-TC-01 … RP-TC-12**. | `backend/tests/test_replacement.py` | NFR-07, RP ACs 1–3 | §6 |

---

## 11. Module 9 — Delivery and rider (DL)

Plan: [`delivery-and-rider-plan.md`](plans/delivery-and-rider/delivery-and-rider-plan.md). **The only module with a meaningful client-side design** — the device is the first writer and the server the second, because DL-03 requires the app to work in an IT-park basement.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| DL-T1 | **Tables and enums.** `rider`; `delivery_event` with **`client_event_id` unique**, nullable `order_id` / `batch_id`, `type`, `handoff_mode`, `failure_reason`, and **both** `device_ts` and `received_at`. Collapsing the two timestamps would destroy exactly the evidence FC-02 (delivered late vs synced late) and OP-01 (pending sync too long) need, with no later way to recover the gap. | `backend/app/models/delivery.py`, `backend/app/repo/delivery.py` | DL-02, DL-03, NFR-05, FC-02 | §4.1 |
| DL-T2 | **Batch view.** `GET /riders/{id}/batch?date=` — pickups grouped per kitchen so each is visited once, drops in a stable address order, and the load-bearing field: **each order's server-known status**, which the device reconciles its queue against so anything the server already holds clears from pending sync even when the original response was lost. Polled at 15 s. | `backend/app/services/delivery.py`, `frontend/src/roles/rider/Batch.tsx` | DL-01, OR-03, NFR-04 | §4.2 |
| DL-T3 | **Device-side offline queue.** Every rider action writes a record to **persistent local storage first**, carrying a client-generated `client_event_id` UUID and the device timestamp, **minted on the device before any network attempt** — in the basement there is no request. The record renders immediately with a pending-sync badge drawn from **local state, never from a server response**. FIFO, but each event independent: one rejected event never blocks those behind it. | `frontend/src/roles/rider/queue.ts`, `PendingBadge.tsx` | DL-03, DL-03 AC 1 | §4.3 |
| DL-T4 | **Sync loop.** Flush on `online` and on every successful poll. A record clears on `applied` **or** `replayed` — both mean the server holds it. On failure the record stays queued and is retried; nothing is silently dropped, so the rider can always see whether an update has been marked. | `frontend/src/roles/rider/sync.ts` | DL-03 | §4.4 |
| DL-T5 | **Server-side idempotent apply.** `POST /delivery-events` and `POST /delivery-events/sync`. Per event, in its own savepoint: look up `client_event_id` → found, return `replayed` with the original outcome and **insert nothing**; else insert, apply, post, emit, return `applied`. The unique index **is** the idempotency mechanism, not a guard bolted over one. The sync endpoint returns **200 even when individual events are rejected**, with a per-event verdict — a rider in a basement cannot debug a 400, and one bad row must never block the queue. | `backend/app/services/delivery.py`, `backend/app/routers/delivery.py` | DL-03 AC 2, NFR-05 | §4.5 |
| DL-T6 | **Ordering and non-regression.** Within one sync call, events apply in **`device_ts` order**, so a queue flushed as `[picked_up, delivered]` cannot be applied backwards. An event arriving for an order already past that state is still **recorded** — the row is the evidence — but **never moves the status backwards**. | `backend/app/services/delivery.py` | DL-03 | §4.6 |
| DL-T7 | **Event effects.** `picked_up` → order `picked_up`, batch in progress, and the order can no longer be cancelled. `delivered` → **`handoff_mode` required** (`hand` / `reception`), because it is the first thing asked when a customer reports a missing meal and cannot be reconstructed afterwards. `failed` → **`failure_reason` required**, Ops exception raised. Each effect emits its event with the **rider as actor**. | `backend/app/services/delivery.py`, `frontend/src/roles/rider/DeliverSheet.tsx`, `FailSheet.tsx` | DL-02, DL-04, DL-05, CD-03, EV-01 | §4.7 |
| DL-T8 | **Ledger posting on `delivered`.** Call LG's delivery posting — Dr `customer_advance` price, Cr `cook_payable` price − commission, Cr `commission_revenue` commission; the advance released meal by meal. **No posting on `failed`**: that order enters the FC path, and posting here then reversing there would put two modules in charge of the same rupee. | `backend/app/services/delivery.py` | LG-04 | §4.8 |
| DL-T9 | **Ops exceptions.** `rider_batch_not_picked_up`, `delivery_overdue`, `failed_delivery`, and `rider_events_pending_sync` — the last detected both as `received_at − device_ts > threshold` on arrival **and as silence** (a rider with undelivered orders and no events received past the threshold). The server cannot see an event that never arrived, so the detector watches the silence rather than waiting for data stuck on a device. | `backend/app/services/exceptions.py` (DL rows) | OP-01, DL-05 | §4.9 |
| DL-T10 | **Tests.** The nine of plan §6 — 3 `applied` then 3 `replayed` with the row count unchanged, a mixed queue returning per-event verdicts at HTTP 200, `delivered` without `handoff_mode` and `failed` without `failure_reason` both rejected, both timestamps stored and differing on a late flush, a `delivered` posting three balanced lines, an out-of-order replay recording both rows without regressing status, three offline marks writing three persisted UUID records **before any request** and surviving a reload, the server-known status clearing a badge whose response was lost, `failed` posting nothing. Plus **DL-TC-01 … DL-TC-11**. | `backend/tests/test_delivery.py` | NFR-07, DL ACs 1–2 | §6 |

---

## 12. Module 10 — Faults and compensation (FC)

Plan: [`faults-and-compensation-plan.md`](plans/faults-and-compensation/faults-and-compensation-plan.md).

> **The constraint that shapes every task here: the customer is never made to wait on a dispute (FC-02).** Attribution and compensation are decided **synchronously, at report time**, from evidence already on record. **No review queue, no "pending investigation" status, and no endpoint that lets Ops change an attribution** — a reversible attribution would be a path on which the customer waits.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| FC-T1 | **`attribute()` first, pure.** The **clause order is the rule**, read straight from FC-02: (1) `ready_at is None or delivered_at is None` → `undetermined`; (2) `ready_at > ready_by` → `kitchen`, **regardless of what happened afterwards** — the rider was handed a problem, so delivery time is never consulted; (3) `picked_up_at > ready_by or delivered_at > deliver_by` → `rider`, **only when the kitchen was on time**, strictly greater-than so ready exactly at 11:15 falls through; (4) otherwise `undetermined` — which also catches, with no extra branch, timestamps that conflict with the report. No DB access, no session argument. | `backend/app/domain/attribution.py` | FC-02, DL-03 | §4.1 |
| FC-T2 | **Compensation arithmetic.** `minutes_late(delivered_at, deliver_by)`; `late_credit_paise(price) = price * 25 // 100` — floored **once**, no drift; the 30-minute threshold from config. | `backend/app/domain/compensation.py` | FC-03, LG-01 | §4.1, §3 |
| FC-T3 | **`fault_report` table and the evidence snapshot.** `FaultType`, `Attribution`, `CompensationKind`, `BorneBy` enums; `evidence` as a **JSON snapshot of the four timestamps used, not foreign keys** — FC-05 requires the attribution to be readable exactly as it was at decision time, and a join would show today's order row and could silently change the reason after the fact. Written once, never updated. | `backend/app/models/fault.py`, `backend/app/repo/faults.py` | FC-05, `data-model.md` §3.7 | §4.2 |
| FC-T4 | **`report_fault()` — one synchronous transaction.** Load the order, snapshot the timestamps, call `attribute()`, compute compensation, insert the row, post, emit, raise the Ops exception, return the FC-05 payload. Nothing deferred, nothing waiting on another party. | `backend/app/services/faults.py` | FC-01, FC-02 | §4.3 |
| FC-T5 | **Compensation for `late`.** Strictly over 30 minutes → credit of `price * 25 // 100`, **always credit with no choice offered**, because FC-03 offers none. A late report **at or under the threshold is still recorded** — row, attribution, evidence — **with no posting** (DD-11), so a kitchen late by 20 minutes every day is visible to Ops rather than discarded. | `backend/app/services/faults.py` | FC-03, DD-11, OP-01 | §4.4 |
| FC-T6 | **Compensation for `wrong` / `missing`.** The report response returns **both** options; `POST /faults/{id}/choice` records `refund` or `credit` and **the posting fires on that call**. The choice is the customer's: no default, no deciding for them. | `backend/app/services/faults.py` | FC-03 | §4.5 |
| FC-T7 | **Cost bearing.** Call the LG function matching `(compensation_kind, attribution)`. **Credit:** kitchen → Dr `cook_payable`; rider and undetermined → Dr `platform_absorbed`; Cr `customer_credit` throughout. The kitchen debit to `cook_payable` **is** FC-04's "deducted from that cook's next payout" — the weekly payout sums the account, so the deduction needs no separate mechanism and cannot be forgotten. **Refund:** kitchen → reverse the cook's share **and the commission** (DD-03 — Dabba did not earn commission on a meal that was wrong or missing); rider/undetermined → `platform_absorbed`; settled through the `refunds_paid` clearing account. | `backend/app/services/faults.py` | FC-04, DD-03, LG-04, LG-05 | §4.6, §5 |
| FC-T8 | **Recording a rider fault.** `borne_by = dabba`, cost to `platform_absorbed`, and the **rider id from the delivery event stored on the row**. Riders are paid by Dabba, so there is no deduction to make — the record is evidence for performance management, not accounting. | `backend/app/services/faults.py` | FC-04 | §4.7 |
| FC-T9 | **Endpoints and the FC-05 payload.** `POST /orders/{id}/faults`, `POST /faults/{id}/choice`, `GET /faults/{id}` — **one response shape**: attribution, evidence timestamps, plain-language reason, compensation with its basis, borne-by — served identically to the customer, to Ops and into the cook's payout detail, so both parties see the same reasoning. Emits `fault.reported`, `fault.attributed`, `compensation.issued`; raises `customer_reported_fault` on **every** report, the DD-11 no-posting case included. | `backend/app/routers/faults.py` | FC-05, EV-01, OP-01, NFR-02 | §4.8, §5 |
| FC-T10 | **Screens.** Customer report form (late / wrong / missing + note) then the attribution-and-evidence card, with refund-or-credit buttons for wrong/missing only; Ops fault list with attribution, amount, borne-by and per-cook / per-rider counts. Polled. | `frontend/src/roles/customer/ReportFault.tsx`, `FaultOutcome.tsx`, `frontend/src/roles/ops/Faults.tsx` | FC-01, FC-05, NFR-04 | §4.9 |
| FC-T11 | **Tests.** The twelve of plan §6 — the three acceptance criteria as table-driven `attribute()` cases (11:15/11:40 → kitchen; 11:05/13:40 → rider; `delivered_at is None` → undetermined), ready **exactly** at 11:15 falling through, a late report with every timestamp inside the promise → undetermined, 31 min → credit posted while 30 and 29 record a row with **no posting**, a `late` response offering no choice, kitchen credit appearing as a payout deduction, kitchen refund reversing cook share **and** commission, rider credit leaving `cook_payable` untouched with the rider id on the row, the evidence snapshot unchanged after the order row is touched, 25% of ₹99 exact in paise. Plus **FC-TC-01 … FC-TC-18**. | `backend/tests/test_faults.py` | NFR-07, FC ACs 1–3 | §6 |

---

## 13. Module 11 — Ops monitoring (OP)

Plan: [`ops-monitoring-plan.md`](plans/ops-monitoring/ops-monitoring-plan.md). Built last — it reads from everywhere and **posts nothing, not one entry**.

> Ops's stated need is to **learn about problems before the customer calls**. Every task below is measured against that sentence; a task that only reports what already announced itself does not serve it.

| ID | Task | Artefacts | Serves | Plan |
|---|---|---|---|---|
| OP-T1 | **The demo clock, first.** `demo_clock` row and `set_clock(mode, fixed_at, advance_seconds)` over F-T3's `now_ist()` — built before the detectors because every detector is a comparison against it. **One clock:** one change moves the skip cutoff, the ready-by and deliver-by checks, the replacement deadline and all six detectors together, so the whole demo script is a sequence of clock jumps rather than an hour of waiting. Emit `clock.changed`. | `backend/app/models/ops.py`, `backend/app/clock.py` | OP-04, POL-19, A-05 | §4.1 |
| OP-T2 | **`ops_exception` and `raise_exception()`.** `type`, `severity`, nullable entity references, `detail` JSON, `suggested_action`, `state`, four actor/timestamp columns, and a **unique `dedupe_key` keyed on type plus entity only — never the timestamp**. `raise_exception()` upserts on that key, so one overdue delivery is one line in the feed, not sixty. | `backend/app/models/ops.py`, `backend/app/services/exceptions.py` | OP-01, `data-model.md` §3.9 | §4.2 |
| OP-T3 | **Wire the four pushed types.** *Something happened* — each raised by its owning service **in the same transaction as the event**, so an exception can never exist for a state change that rolled back, and a state change can never happen unseen: `cook_cancelled` (CD-T10/CK-T4), `order_with_no_safe_replacement` (RP-T8/OR-T5), `failed_delivery` (DL-T7), `customer_reported_fault` (FC-T9). | the four owning services | OP-01 | §4.3 |
| OP-T4 | **The six detected types.** *Something **failed to** happen* — no event will ever fire for an absence, so a detector must notice it against the clock. This is the half that actually fulfils OP-01: a customer calls because lunch **did not arrive**. `cook_not_ready_by_buffer`, `rider_batch_not_picked_up`, `delivery_overdue`, `rider_events_pending_sync`, `cook_near_or_over_capacity`, `reconciliation_discrepancy` (from `LG.reconcile()`). | `backend/app/services/exceptions.py` | OP-01, LG-06 | §4.4 |
| OP-T5 | **Detectors on the read path.** `GET /ops/exceptions` runs `run_detectors(now_ist())` and upserts before it returns — **no background scheduler**. Two decisive reasons: the feed is correct the *instant* Ops moves the demo clock forward, which is what makes a day exercisable in a short session; and it is one fewer moving part in a one-hour build. Poll at 5 s; every response carries `server_time` from the demo clock. | `backend/app/services/exceptions.py`, `backend/app/routers/ops.py` | OP-01, DD-07, NFR-04, NFR-08 | §4.5 |
| OP-T6 | **Exception content.** Every exception carries the **affected orders**, the **affected customers** and a **suggested action** — the last being what turns a feed into a shift tool. All ten strings are given verbatim in plan §4.6; implement that table, not paraphrases of it. | `backend/app/services/exceptions.py` | OP-02 | §4.6 |
| OP-T7 | **Acknowledge and resolve, kept distinct.** Acknowledge records who and when and leaves the exception **visible**; resolve records who, when and a note, and drops it from the open feed. Seen-and-owned is not done: during a busy lunch hour that difference is the difference between two people calling the same customer and nobody calling them. Emit both events. | `backend/app/services/exceptions.py` | OP-02 | §4.7 |
| OP-T8 | **No auto-resolve.** When a condition clears, the detector simply stops re-raising; the row stays open until a human closes it. A delivery that arrived at 13:40 is no longer overdue, but it **was**, and the customer may still call. No detector has a path to `resolve()`. | `backend/app/services/exceptions.py` | DD-06 | §4.8 |
| OP-T9 | **Holiday calendar.** `GET`/`POST`/`DELETE /ops/holidays`, feeding `working_days()` so a holiday is never charged and never generates an order — one fact consumed everywhere, rather than a charge-then-refund path. **Guard (DD-05):** adding a holiday for a date whose orders already exist is **rejected server-side**, with a message pointing at the cancellation flow; retroactively deleting a cooked-and-delivered day would silently unbalance the books. Emit `holiday.added` / `holiday.removed`. | `backend/app/services/ops.py`, `backend/app/domain/calendar.py` | OP-03, POL-10, DD-05 | §4.9 |
| OP-T10 | **Waiver route.** `POST /ops/adjustments/{id}/waive` is an Ops-facing route **over the SK service**. The rule — reversing entries, outcome change, `forfeit.waived` — **lives in SK-T8**; OP owns only the permission to invoke it and the reason text. The route contains **no rule logic**. | `backend/app/routers/ops.py` | OP-03, SK-06, POL-07 | §4.10 |
| OP-T11 | **Overview.** `GET /ops/overview`, polled: cooks with capacity and today's assigned portions, riders with batch progress, subscription counts, today's order counts by status, ledger balances. This is the "is today going well" screen; the exceptions feed is the "what is going wrong" screen — different questions, kept separate. | `backend/app/services/ops.py` | OP-03 | §4.11 |
| OP-T12 | **Ops UI shell.** The 5 s polled feed with detail panel and the two buttons, the polled overview, the holiday calendar, and a **persistent, prominent demo-clock banner on every Ops screen** — a clock that is silently fixed is a demo that confuses its own audience. No websockets anywhere. | `frontend/src/roles/ops/Exceptions.tsx`, `Overview.tsx`, `Holidays.tsx`, `ClockBar.tsx` | OP-01 … OP-04, NFR-04 | §4.12 |
| OP-T13 | **Tests.** The nine of plan §6 — each pushed type raised in its originating transaction (a rollback leaves no exception), each detected type firing past its threshold and not before, ten polls of a standing condition yielding **one** row, acknowledge-then-resolve recording both actors with the acknowledged one still in the open feed, a cleared condition **not** auto-resolving, the DD-05 holiday guard, **advancing the clock past 20:00 flipping SK's `classify()`** (the clock genuinely drives the rules, not just the display), the waiver route producing an outcome identical to calling SK directly, and all ten types returning affected orders, customers and a non-empty suggested action. Plus **OP-TC-01 … OP-TC-19**. | `backend/tests/test_ops_monitoring.py` | NFR-07, SK + LG ACs (surfaced) | §6 |

---

## 14. Final — the vertical slice end to end

| ID | Task | Serves |
|---|---|---|
| Z-T1 | **Seed refresh.** Bring `seed.py` to the full §7 set now that every table exists, and confirm each interesting path is reachable in a short session: a peanut-allergic customer, a Jain eater, a shared flatmate subscription, a Jain-friendly cook and a peanut cook, two zones, two riders, a holiday. | §7, NFR-03 |
| Z-T2 | **Slice walk-through.** Drive `requirements.md` §2.2 end to end from the UI with the demo clock: subscribe → skip/pause with cutoff → generate the day within capacity → cook cancels → diet-aware auto-reassign → rider delivery with offline-queued status → ledger entries → ops exception feed. Assert the event log holds every EV-01 state change with an actor. | §2.2, EV-01 |
| Z-T3 | **Books tally.** Run `GET /ledger/reconciliation` over the walked day: all four checks pass, total debits equal total credits, and `customer_advance` movement reconciles. **This is the finance promise — the books tally to the rupee.** | LG-06, §1 |
| Z-T4 | **Acceptance-criteria sweep.** Confirm every acceptance criterion in `requirements.md` §5.1, §5.2, §5.3, §5.6, §5.7, §5.8 and §5.9 has a passing test naming it, and that the four modules with **no stated criteria** (OR, CD, OP, EV) pass the inherited ones their plans §6 nominate. | NFR-07 |

---

## 15. Traceability — requirement to task

| Requirement | Tasks |
|---|---|
| CK-01 … CK-05 | CK-T1 … CK-T6 |
| SB-01 … SB-06 | SB-T1 … SB-T7 |
| SK-01 … SK-06 | SK-T1 … SK-T9 |
| OR-01 … OR-04 | OR-T1 … OR-T10 |
| CD-01 … CD-03 | CD-T1 … CD-T13 |
| RP-01 … RP-06 | RP-T1 … RP-T11 |
| DL-01 … DL-05 | DL-T1 … DL-T9 |
| FC-01 … FC-05 | FC-T1 … FC-T10 |
| LG-01 … LG-06 | LG-T1 … LG-T8 |
| OP-01 … OP-04 | OP-T1 … OP-T12 |
| EV-01 | EV-T1 … EV-T5 |
| POL-03 forfeit paid as delivered | LG-T4, LG-T6, SK-T6 |
| POL-04 / POL-08 cutoff | F-T2, SK-T1, SK-T7 |
| POL-05 / POL-06 skip outcomes | SK-T5, SK-T6 |
| POL-07 sickness waiver | SK-T8, OP-T10 |
| POL-09 pause as per-day rows | SK-T2, SK-T3 |
| POL-10 working days and holidays | F-T4, SB-T4, OR-T2, OP-T9 |
| POL-11 one trial per person | SB-T1, SB-T6 |
| POL-12 commission | F-T2, LG-T1 |
| POL-13 price locked at purchase | CK-T2, CK-T5, SB-T4 |
| POL-15 shared subscriptions, portions | CK-T3, SB-T3, SB-T4, CD-T2 |
| POL-16 ready-by and delivery window | F-T2, OR-T6, CD-T4, CD-T8 |
| POL-17 weekly payouts | LG-T6 |
| POL-18 replacement acceptance | RP-T1, RP-T6, RP-T7 |
| POL-19 demo clock | F-T3, OP-T1, OP-T12 |
| NFR-01 / NFR-02 stack and contract | F-T1, F-T5, every router task |
| NFR-03 mock roles and seed | F-T5, F-T6, Z-T1 |
| NFR-04 polling | CD-T5, OR-T10, RP-T11, DL-T2, FC-T10, OP-T5, OP-T12 |
| NFR-05 idempotency | OR-T1, OR-T8, RP-T9, DL-T1, DL-T5 |
| NFR-06 server-side enforcement | CK-T3, SB-T3, LG-T3, OR-T4, RP-T4, OP-T9 |
| NFR-07 tests | EV-T6, LG-T9, CK-T7, SB-T8, SK-T10, OR-T11, CD-T14, RP-T12, DL-T10, FC-T11, OP-T13, Z-T4 |
| NFR-08 one-hour vertical slice | OR-T8, OP-T5, DL-T3 (no sync framework), CD (no new tables) |
| DD-01 R < P surplus as credit | RP-T5 |
| DD-02 overflow → `unresolved` | OR-T5 |
| DD-03 kitchen refund reverses commission | FC-T7 |
| DD-05 holiday guard | OP-T9 |
| DD-06 no auto-resolve | OP-T8 |
| DD-07 detectors on the read path | OP-T5 |
| DD-09 no accept endpoint | RP-T6 |
| DD-11 sub-threshold late recorded, unposted | FC-T5 |
| DD-12 stable sort, not routing | OR-T7 |

---

## 16. Scope boundary

These tasks cover the vertical slice of `requirements.md` §2.2 only, matching `plans/README.md` §5. **Not tasked here:** ratings and new-cook fairness ranking, referral reward mechanics, steel-box tracking and deposits, real payments, real OTP, push notifications and map routing (§2.3, "later"); hosting and deployment, native mobile apps and payment-gateway integration (§2.4, out of scope). Rider pay scheduling is out of the slice — `rider_cost` exists for rider-fault absorption only.

## 17. Next step

Implementation, verified against the `*-TC-xx` cases in [`specifications/`](specifications) and the acceptance criteria in [`requirements.md`](requirements.md) §5 — Z-T4 is the sweep that proves it.
