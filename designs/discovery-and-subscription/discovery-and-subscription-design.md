# Discovery and Subscription — Design

Spec: `specifications/discovery-and-subscription/discovery-and-subscription-spec.md`
Requirements: SB-01 … SB-06 · Policy: POL-11, POL-13, POL-15 · Ledger: LG-04

---

## 1. What this module owns

Customer accounts and their eater profiles, the safe-match search over cooks, the monthly prepaid subscription, and the one-per-person free trial.

## 2. Domain model slice

`customer`, `eater`, `subscription`, `subscription_eater`, `trial_claim` (see `data-model.md` §3.2).

## 3. Rules

### SB-03 Safe matching — the union rule (POL-15)

Discovery calls the shared `is_safe()` (architecture §5.3). Two points that decide whether this is correct:

- The constraint is the **union** across all eaters on the subscription, not any single eater. A flatmate account with a Jain eater and a peanut-allergic eater may only be served a meal that is Jain *and* peanut-free. Taking an intersection, or evaluating per eater and offering a cook that suits "most", would violate SB-03 for the remaining eater.
- Matching is done **server-side** and the unsafe cooks are not returned at all — not returned-and-greyed-out. The peanut acceptance criterion says no meal tagged with peanut is *offered*, and a greyed-out card is still an offer.

A cook matches only if **every working day** of their menu in the requested period is safe. A cook who is safe on four days and serves peanuts on Friday is not a match, because a subscription buys the whole period and the guarantee is per day.

### SB-04 Pricing a subscription

```
days   = working_days(start, end)                  # Mon–Fri minus holidays (POL-10)
price  = menu price effective at purchase time     # locked (POL-13)
amount = len(days) * price_paise * portions
```

Holidays are excluded from `days`, so they are not charged (POL-10) — there is no separate "holiday refund" path to get wrong. `portions = len(eater_ids)` (POL-15), and the same number is what will count against the cook's capacity every day.

The subscription stores `menu_price_paise`, `working_days`, `amount_paid_paise` and `menu_day_id`. These are a snapshot: nothing recomputes the price later.

### SB-06 Free trial (POL-11)

```
normalised = normalise_address(address)   # pure: lowercase, strip punctuation,
                                          # collapse whitespace, expand abbreviations
if trial exists with phone == P  -> reject TRIAL_ALREADY_CLAIMED (reason: phone)
if trial exists with addr  == A  -> reject TRIAL_ALREADY_CLAIMED (reason: address)
```

The check is **either, not both** — a repeat on phone *or* on normalised address is denied, which is what stops one household claiming a trial per flatmate or one person claiming per address. The rejection body names which of the two matched, because SB-06 requires a clear reason; "not eligible" with no reason generates a support call, which is the thing Ops is trying to avoid.

Both conditions are also unique indexes, so the rule survives a race between two simultaneous claims.

## 4. Endpoints

`POST /customers`, `GET /customers/{id}/matches`, `POST /subscriptions`, `GET /subscriptions/{id}`, `POST /trial` — see `api-contract.md` §2.2.

Mock OTP (SB-02): `POST /customers` accepts an `otp` field and accepts any value. It exists so the UI flow is real; there is no OTP service (section 2.3).

## 5. Events emitted (EV-01)

| Event | Payload |
|---|---|
| `customer.registered` | zone, eater count |
| `eater.added` | diet_tags, allergen_tags |
| `subscription.created` | cook_id, period, portions, price_paise, working_days, amount_paise |
| `trial.claimed` / `trial.rejected` | phone, normalised address, reason |

## 6. Ledger postings (LG-04)

**Subscription payment** — the customer pays up front and Dabba now owes them meals:

| Account | Dr | Cr |
|---|---|---|
| `cash` | amount | |
| `customer_advance` | | amount |

The advance is a **liability** and is only released meal by meal, at delivery or forfeit (see the LG design). Recognising revenue at purchase would be both wrong accounting and would break "a customer pays only for what they actually get".

Acceptance criterion: 21 working days at ₹100 posts `cash` Dr 210000 paise / `customer_advance` Cr 210000 paise.

## 7. Acceptance criteria walkthrough

| Criterion | How the design satisfies it |
|---|---|
| Peanut-allergic customer browses, no peanut meal offered | `GET /matches` filters with `is_safe()` before serialising; peanut cooks are absent from the response |
| Trial repeat on phone-with-new-address, or address-with-new-phone, rejected | two independent lookups, either one rejects; backed by two unique indexes |
| 21 days × ₹100 recorded as customer advance | `working_days()` returns 21, `amount = 21 × 10000 paise`, posted as above |

## 8. Tests this module must carry (NFR-07)

1. Union safety: a 2-eater subscription (Jain + peanut-allergic) matches only cooks satisfying both.
2. A cook unsafe on one weekday of the period is excluded entirely.
3. Trial rejection on phone-only match and on address-only match, with the reason distinguishing them.
4. Address normalisation: `"12, MG Road "` and `"12 mg road"` collide.
5. Subscription over a period containing a holiday charges one day fewer.
6. Ledger: subscription payment balances, and `customer_advance` equals the amount paid.

## 9. Traceability

| ID | Design element |
|---|---|
| SB-01 | `GET /customers/{id}/matches` with menu, tags, price |
| SB-02 | `customer` + `eater` tables, mock OTP no-op |
| SB-03 | shared `is_safe()`, server-side exclusion |
| SB-04 | `working_days()` × locked price, ledger advance posting |
| SB-05 | `subscription_eater`, `portions` |
| SB-06 | `trial_claim` with two unique indexes, reasoned rejection |
| POL-11 | phone **and** normalised address, either-match denial |
| POL-13 | price locked at purchase via `menu_day_id` |
| POL-15 | union constraint; portions count against capacity |
