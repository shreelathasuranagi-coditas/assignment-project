# Discovery and Subscription — Implementation Plan

Module prefix: **SB** · Build position: **4 of 11** (first customer-facing module — EV, LG and CK are in place before it)
Sources: `requirements.md` §5.2 (POL-11, POL-13, POL-15; cites POL-10, LG-04) · `specifications/discovery-and-subscription/discovery-and-subscription-spec.md` · `specifications/discovery-and-subscription/discovery-and-subscription-test-cases.md` · `designs/discovery-and-subscription/discovery-and-subscription-design.md`
Cross-cutting design: `designs/architecture.md` A-01, A-02, A-03, §5.2, §5.3, §5.7, §6 · `designs/data-model.md` §3.2, §4 · `designs/api-contract.md` §2.2

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**Built here:** customer accounts with eater profiles and the mock-OTP no-op, the address normaliser, the server-side safe-match search over cooks in the customer's zone, the monthly prepaid subscription with its price snapshot, the multi-eater (portions) link, and the one-per-person free trial with its two unique indexes.

**Not built here:** the menus, prices and capacity the search reads — CK owns those; the posting engine — LG owns `post()` and SB calls its subscription-payment function; the working-day calendar and the holiday table — `domain/calendar.py` and OP own those, SB only consumes `working_days()`; the shared `is_safe()` — it lives in `domain/safety.py` (`architecture.md` §5.3) and is called, never re-implemented. Capacity is not checked at subscribe time: portions are counted against the cook per **day**, which is OR's check at generation (`architecture.md` §5.4).

## 2. Dependencies

| Needs first | Why |
|---|---|
| CK (`cook`, `cook_menu_day`, zones) | the match search reads menus, tags and prices; `menu_day_id` is what locks the price (POL-13, CK-05) |
| LG (subscription-payment posting function) | SB-04's advance is posted, not stored as a number (A-03, LG-04) |
| EV (`emit()`) | `customer.registered`, `eater.added`, `subscription.created`, `trial.claimed`, `trial.rejected` |
| `domain/safety.py` `is_safe()` | SB-03 and RP-06 must decide safety in one place (`architecture.md` §5.3) |
| `domain/calendar.py` `working_days()`, `clock.py` | SB-04 prices working days only; holidays are never priced (POL-10) |

**Depended on by:** SK (adjustments hang off a subscription), OR (generation reads subscriptions and portions), RP (replacement search re-uses the subscription's eaters), FC, LG payouts. SB calls CK, LG and EV and is called back by none of them.

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Models | `backend/app/models/customer.py` | `Customer`, `Eater`, `Subscription`, `SubscriptionEater`, `TrialClaim`, `SubscriptionStatus` enum (`data-model.md` §3.2); index on `customer.address_normalised`; **two separate unique indexes** on `trial_claim.phone` and `trial_claim.address_normalised` |
| Domain | `backend/app/domain/address.py` | `normalise_address(raw)` — pure: lowercase, strip punctuation, collapse whitespace, expand common abbreviations |
| Domain (consumed) | `backend/app/domain/safety.py`, `calendar.py` | `is_safe(menu_day, eaters)`, `working_days(start, end)` — called, not redefined here |
| Service | `backend/app/services/subscription.py` | `create_customer()`, `find_matches()`, `create_subscription()`, `claim_trial()` |
| Repository | `backend/app/repo/customers.py` | customer/eater selects, cooks-by-zone with effective menu days, trial lookups by phone and by normalised address |
| Router | `backend/app/routers/subscription.py` | the five endpoints of `api-contract.md` §2.2, each with an explicit `response_model` (NFR-02) |
| Tests | `backend/tests/test_discovery_and_subscription.py` | §6 |
| Frontend | `frontend/src/roles/customer/Signup.tsx`, `EaterProfiles.tsx`, `CookBrowse.tsx`, `Subscribe.tsx`, `TrialClaim.tsx` | account + OTP flow, eater diet/allergen editor, match list with menu/tags/price, purchase summary (working days × price × portions), trial form rendering the rejection reason |

## 4. Build sequence

1. **Tables and the address normaliser (SB-02, POL-11).** `customer` stores `address_raw` *and* `address_normalised`; the normaliser is pure and unit-testable, which is the only reason POL-11 is enforceable at all. `eater` carries its own `diet_tags` and `allergen_tags` so one profile can hold both (SB-02). `trial_claim` gets its two unique indexes at creation — the rule must survive a race between two simultaneous claims, so the database holds it as well as the service (design §3, `data-model.md` §4).
2. **Account creation (SB-02).** `POST /customers` takes name, phone, address, zone and the eater profiles in one request; the `otp` field is accepted and any value passes — a mock, so the UI flow is real without an OTP service (requirements §2.3, design §4). Emits `customer.registered` and one `eater.added` per profile.
3. **Safe matching (SB-03, SB-05, POL-15).** `GET /customers/{id}/matches?date_from&date_to` loads the cooks serving the customer's zone, then for each cook evaluates `is_safe(menu_day, eaters)` over **every working day** of the requested period. Three settled points to implement as written: the constraint is the **union** across all eaters, never a per-eater or "suits most" evaluation; a cook safe on four days and unsafe on the fifth is **not** a match, because a subscription buys the whole period; and unsafe cooks are **omitted from the response entirely**, not returned greyed-out — the acceptance criterion says no peanut meal is *offered*, and a greyed-out card is still an offer (design §3). Safe cooks serialise with menu, diet tags, allergen tags and price (SB-01).
4. **Subscription purchase (SB-04, SB-05, POL-10, POL-13).** `POST /subscriptions` computes `days = working_days(start, end)`, `portions = len(eater_ids)`, `amount = len(days) × price_paise × portions`. Holidays never enter `days`, so they are never charged and no holiday-refund path has to exist. The row stores `menu_price_paise`, `working_days`, `amount_paid_paise` and `menu_day_id` as a **snapshot**: nothing recomputes the price later, which is how a cook's later price change reaches only new subscriptions and renewals (POL-13, CK-05). `subscription_eater` rows link the eaters; the same `portions` number is what OR will count against the cook's capacity.
5. **The advance posting (SB-04, LG-04, A-03).** Call LG's subscription-payment function: Dr `cash` / Cr `customer_advance` for the full amount. The advance is a **liability**, released meal by meal at delivery or forfeit by LG — recognising revenue at purchase would be wrong accounting and would break "a customer pays only for what they actually get". 21 working days at ₹100 posts 210000 paise on both sides. Subscription row, eater links, ledger transaction and `subscription.created` commit in **one transaction** (`architecture.md` §6).
6. **Free trial (SB-06, POL-11).** `POST /trial` normalises the address, then runs **two independent lookups**: a match on phone rejects, a match on normalised address rejects — **either, not both**. That is what stops one household claiming a trial per flatmate and one person claiming a trial per address. The 409 body is `TRIAL_ALREADY_CLAIMED` (`architecture.md` §5.7) and **names which of the two matched**, because SB-06 requires a clear reason and "not eligible" with no reason generates the support call Ops is trying to avoid. Emits `trial.claimed` or `trial.rejected` with the reason.
7. **Customer screens.** Signup with mock OTP, the eater profile editor, the match list (menu, tags, price — only safe cooks ever arrive), the purchase summary showing working days × price × portions and the resulting amount, and the trial form that renders the server's reason verbatim.

## 5. Interfaces

**Exposes:** `POST /customers`, `GET /customers/{id}/matches`, `POST /subscriptions`, `GET /subscriptions/{id}`, `POST /trial`; `normalise_address()`; and the `subscription` row with its locked price, which SK, OR and RP all read.
**Emits:** `customer.registered` (zone, eater count), `eater.added` (diet_tags, allergen_tags), `subscription.created` (cook_id, period, portions, price_paise, working_days, amount_paise), `trial.claimed` / `trial.rejected` (phone, normalised address, reason).
**Ledger postings:** one — subscription payment, Dr `cash` / Cr `customer_advance` for `amount_paid_paise`. SB posts nothing else; every later release of that advance belongs to the module that causes it.

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| Union safety: a 2-eater subscription (Jain + peanut-allergic) matches only cooks satisfying both | SB-03, SB-05, POL-15, design §8.1 |
| A cook unsafe on one weekday of the period is excluded entirely | SB-03, design §8.2 |
| The peanut cook is absent from the response body, not flagged in it | SB-03, AC 1, design §3 |
| Trial rejected on phone-only match and on address-only match, with the reason distinguishing them | SB-06, AC 2, design §8.3 |
| Address normalisation: `"12, MG Road "` and `"12 mg road"` collide | POL-11, design §8.4 |
| A period containing a holiday charges one day fewer | SB-04, POL-10, design §8.5 |
| 21 working days × ₹100: `amount_paid_paise` = 210000 and `customer_advance` credit = 210000, balanced | SB-04, AC 3, LG-04, design §8.6 |
| A cook price change after purchase leaves the prepaid subscription's price and amount unchanged, while a new subscription prices at the new rate | SB-04, POL-13, CK-05 |
| A 3-eater subscription stores `portions = 3` and prices three portions per working day | SB-05, POL-15 |

Spec test cases to satisfy: **SB-TC-01 … SB-TC-14** (`specifications/discovery-and-subscription/discovery-and-subscription-test-cases.md`).

## 7. Risks and watch-points

- **A second safety implementation.** Any inline tag comparison in the match query would let discovery and replacement search disagree, and A-07 would hold in one place and not the other. `is_safe()` is the only decision point (`architecture.md` §5.3).
- **Filtering in the UI.** Pre-filtering for usability is allowed; it is never the guard (A-01, NFR-06). The test asserts on the response body, not on the rendered list.
- **Recomputing the price at read time.** `GET /subscriptions/{id}` must read the stored `menu_price_paise`; joining through to the cook's current menu would quietly undo POL-13.
- **Normalisation drift.** The normaliser is the trial rule. Changing it later without re-normalising existing `trial_claim` rows would silently open a second claim per address — so it stays a pure function with its own tests.
- **Trial checked only in the service.** The two unique indexes are the second line of defence against a concurrent double claim; both must exist, not one.

## 8. Done when

- [ ] `customer`, `eater`, `subscription`, `subscription_eater`, `trial_claim` migrate, with the address index and **both** trial unique indexes.
- [ ] `normalise_address()` is pure and its collision test passes.
- [ ] `GET /matches` omits unsafe cooks from the body and rejects a cook unsafe on any one working day of the period.
- [ ] A subscription stores `menu_price_paise`, `working_days`, `amount_paid_paise` and `menu_day_id`, and recomputes none of them afterwards.
- [ ] Subscribe commits subscription + eater links + ledger transaction + event atomically; 21 × ₹100 posts 210000 paise to `customer_advance`.
- [ ] `POST /trial` rejects on phone-only and on address-only with `TRIAL_ALREADY_CLAIMED` and a reason naming which matched.
- [ ] SB-TC-01 … SB-TC-14 and the nine tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| SB-01 | §4.3 match response carries menu, diet tags, allergen tags, price |
| SB-02 | §4.1 `customer` + `eater` tables, §4.2 account creation with mock-OTP no-op |
| SB-03 | §4.3 shared `is_safe()`, server-side exclusion, every-working-day rule |
| SB-04 | §4.4 `working_days()` × locked price × portions, §4.5 advance posting |
| SB-05 | §4.4 `subscription_eater`, `portions` |
| SB-06 | §4.1 two unique indexes, §4.6 either-match rejection with a reason |
| POL-10 | §4.4 holidays never become priced days |
| POL-11 | §4.1 normaliser + indexes, §4.6 phone **or** normalised address |
| POL-13 | §4.4 price snapshot via `menu_price_paise` and `menu_day_id` |
| POL-15 | §4.3 union constraint, §4.4 portions (counted against capacity by OR) |
| LG-04 | §4.5 Dr `cash` / Cr `customer_advance` |
| EV-01 | §5 events, emitted in the same transaction as the state change (A-02) |
| NFR-02 | §3 explicit `response_model` on every route |
| NFR-06 | §4.3 safety enforced server-side (A-01) |
