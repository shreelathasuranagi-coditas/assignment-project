# Skip, Pause and Redirect — Implementation Plan

Module prefix: **SK** · Build position: **5 of 11** (first module whose whole behaviour turns on the clock)
Sources: `requirements.md` §5.3 (POL-04 … POL-09) · `specifications/skip-pause-and-redirect/skip-pause-and-redirect-spec.md` · `specifications/skip-pause-and-redirect/skip-pause-and-redirect-test-cases.md` · `designs/skip-pause-and-redirect/skip-pause-and-redirect-design.md`
Cross-cutting design: `designs/architecture.md` §5.1, §5.2, §6, §7, A-05 · `designs/data-model.md` §3.3 · `designs/api-contract.md` §1 (error codes), §2.3

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**Built here:** the pure cutoff classifier, the `day_adjustment` table with one row per affected date, pause expansion over working days, the preview-then-confirm pair of endpoints with the stored acknowledgement, ordered redirect validation, the Ops sickness waiver, and the customer and Ops screens that drive them.

**Not built here:** the order rows the adjustments act on. SK records a decision about a date; OR-01 reads those rows when it generates that day's orders and uses `redirect_address`/`redirect_zone_id` where present. The ledger postings are *called* here and *implemented* in LG. The demo clock is read here and owned by OP-04. No exception type is raised by this module (design §7) — the waiver is an Ops action, not an exception.

## 2. Dependencies

| Needs first | Why |
|---|---|
| LG (`post()` and the named posting functions) | refund, forfeit and reversal postings (design §6, LG-04) |
| EV (`emit()`) | `skip.requested`, `skip.confirmed`, `pause.requested`, `redirect.confirmed`, `redirect.rejected`, `forfeit.waived` |
| SB (`subscription`, its price and zone) | an adjustment is always *of* a subscription day; the forfeit and refund amounts are the meal price |
| `clock.py` (`now_ist()`), `config.py` (`skip_cutoff_hour_ist` = 20:00 day before) | POL-04 and POL-19 — the cutoff is comparison against the demo clock, never `datetime.now()` (A-05) |
| `domain/calendar.py` (`working_days`) | pause expansion skips weekends and Ops holidays (`architecture.md` §5.2) |

**Depended on by:** OR (order generation honours skips, pause days and redirects), OP (the waiver command is delegated to SK — `architecture.md` §4 direction rule).

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Model | `backend/app/models/adjustment.py` | `DayAdjustment` per `data-model.md` §3.3; `AdjustmentKind` (`skip`, `pause_day`, `redirect`), `AdjustmentTiming` (`early`, `late`), `AdjustmentOutcome` (`refund`, `extra_day`, `forfeit`, `redirected`, `waived_to_early`); unique index on `(subscription_id, date)` |
| Domain | `backend/app/domain/cutoff.py` | `classify(target_date, now) -> early \| late` — pure, no session, no clock import |
| Service | `backend/app/services/adjustments.py` | `preview()`, `confirm()`, `list_for_subscription()`, `waive()` |
| Repository | `backend/app/repo/adjustments.py` | insert, select by subscription/date/`pause_group_id`; the waiver update touches only `outcome`, `waived_by`, `waived_at` |
| Router | `backend/app/routers/adjustments.py` | the four endpoints of `api-contract.md` §2.3, typed response models (NFR-02) |
| Tests | `backend/tests/test_skip_pause_redirect.py` | §6 |
| Frontend | `frontend/src/roles/customer/SkipPauseRedirect.tsx` | the three tabs of mock screen 3: skip a day, pause a range, redirect; preview panel showing the per-day outcome, the early-skip refund/extra-day radio, and the forfeit warning with its acknowledgement checkbox |
| Frontend | `frontend/src/roles/customer/AdjustmentHistory.tsx` | read-only list over `GET /subscriptions/{id}/adjustments`, pause rows grouped by `pause_group_id` |
| Frontend | `frontend/src/roles/ops/WaiveForfeit.tsx` | Ops opens a forfeited adjustment and applies the POL-07 waiver; shows the reversing transaction afterwards |

## 4. Build sequence

1. **`classify()` first, as a pure function (POL-04, SK-02).** `cutoff = 20:00 IST on target_date − 1 day`, read from `skip_cutoff_hour_ist`; `early` when `now <= cutoff`, else `late`. The boundary is **inclusive**: at exactly 20:00:00 the skip is still early. Keeping it pure and session-free is what lets the 19:59 / 20:00 / 20:01 acceptance criteria be three unit-test calls instead of three end-to-end scenarios, and `now` arriving as an argument is what makes the demo clock substitutable (A-05).
2. **The table (SK-01, POL-09).** `day_adjustment`, one row per affected date, with the unique `(subscription_id, date)` index — a day can carry only one adjustment, and a second attempt returns `ADJUSTMENT_EXISTS` (409). A pause is **not a range object**: it is N rows sharing a `pause_group_id`. A range would have to re-derive each day's outcome on every read, and once the clock passed a cutoff that re-derivation would retroactively change a decision the customer had already seen and confirmed. One row per day freezes each decision at the moment it was made.
3. **Pause expansion (POL-09, SK-02).** Expand the requested range through `working_days(start, end)`. Non-working days — weekends and Ops holidays — produce **no row at all**: they were never charged, so there is nothing to skip. Then classify each remaining date **independently against its own cutoff**, which is what makes the 5-day acceptance criterion (3 early, 2 forfeited) fall out of the data rather than out of a special case.
4. **`POST .../adjustments/preview` (SK-04).** Classifies every date, returns each day's `timing`, its consequence, `outcome_options: [refund, extra_day]` for early days and the "forfeited, no refund" warning plus `requires_acknowledgement` for late ones — and **changes nothing**. This endpoint exists because SK-04 says the customer must be told *before* confirming.
5. **`POST .../adjustments` — confirm (SK-03, SK-04, POL-05, POL-06).** Rejects the call when any day in the request is late and `acknowledged_forfeit` is not `true`; stores the acknowledgement on the row. That storage is the point: "the customer was told" becomes a server-enforced fact with an audit trail rather than a UI promise. All days of one request, their adjustment rows, their ledger entries and their events commit **together or not at all** (`architecture.md` §6).
6. **Outcomes and postings (SK-03, SK-04, POL-05, POL-06, LG-04).** Early + `refund` → Dr `customer_advance` / Cr `refunds_paid`, settled onward by LG's clearing rule. Early + `extra_day` → **post nothing**. The advance stays on the books as a liability and is consumed later, on the extra day's delivery; inventing a transaction here would pay out and re-collect the same rupee and leave reconciliation explaining two movements that net to zero. Late → `forfeit`, posted by calling LG's **delivery posting rule** — Dr `customer_advance`, Cr `cook_payable` (price − commission) and `commission_revenue` (commission). The forfeit is not a second code path: to the books a forfeited meal *is* a meal the cook was paid for (POL-03), which is exactly why the cook's weekly payout still includes it.
7. **Redirect validation, in order (SK-05, POL-08).** Cutoff first, then zone: `REDIRECT_AFTER_CUTOFF` (409) then `ZONE_NOT_SERVICEABLE` (409), two distinct codes so the customer learns the actual reason and the tests assert on the code, not on prose. An accepted redirect writes `redirect_address` and `redirect_zone_id` and moves no money; OR-01 and OR-03 then pick the order up at the new address and in the new zone with no further coordination. A rejection emits `redirect.rejected` with its reason and leaves the original delivery untouched.
8. **Ops waiver (SK-06, POL-07).** Set `outcome = waived_to_early`, stamp `waived_by`/`waived_at` from the Ops actor and the clock, post a **reversing transaction carrying `reverses_txn_id`**, then post the early-skip outcome (refund, or nothing for `extra_day`), then `emit('forfeit.waived')`. The original forfeit entries are **never edited** — LG-02 forbids it, and the books must keep showing that a forfeit happened and was reversed, which is what Finance reads.
9. **Screens.** Customer: the three-tab adjustment screen driven by preview-then-confirm, where the confirm button stays disabled until the forfeit box is ticked; the adjustment history grouped by pause. Ops: the waiver action on a forfeited adjustment.

## 5. Interfaces

**Exposes:** `classify(target_date, now)`, `preview(subscription_id, request)`, `confirm(...)`, `waive(adjustment_id, ops_actor)`, and `POST /subscriptions/{id}/adjustments/preview`, `POST /subscriptions/{id}/adjustments`, `GET /subscriptions/{id}/adjustments`, `POST /ops/adjustments/{id}/waive`.

**Emits (EV-01):** `skip.requested`, `skip.confirmed` (carrying timing and outcome), `pause.requested` (carrying the per-day breakdown), `redirect.confirmed`, `redirect.rejected` (carrying the reason), `forfeit.waived`.

**Ledger postings (LG-04, via LG — SK never inserts an entry itself):** early → refund (Dr `customer_advance` / Cr `refunds_paid`); early → extra day (**none**); late → forfeit (the delivery posting: Dr `customer_advance` / Cr `cook_payable` + `commission_revenue`); waiver (reversal of the forfeit transaction, then the early-skip outcome).

**Consumed by OR:** `day_adjustment` rows are read at generation time — skip and pause days suppress the order, redirect days change its address and zone.

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| `classify()` at 19:59 → early, 20:00:00 → early (inclusive boundary), 20:01 → late | POL-04, SK-02, design §9.1, both boundary ACs |
| Pause over a range containing a weekend and a holiday produces rows only for working days | POL-09, `architecture.md` §5.2, design §9.2 |
| A 5-day pause with 2 days past their own cutoff → 3 `early` rows, 2 `forfeit` rows, all sharing one `pause_group_id` | SK-02, POL-09, AC 3, design §8 |
| Confirm with a late day and `acknowledged_forfeit` absent → rejected, nothing written, no event | SK-04, design §9.3 |
| Confirm with acknowledgement → the forfeit transaction credits `cook_payable`, and the cook's payout for that week includes the meal | SK-04, POL-06, POL-03, design §9.4 |
| Early skip choosing `extra_day` posts **no ledger entries** and leaves `customer_advance` unchanged | SK-03, POL-05, design §3 |
| Early skip choosing `refund` releases the advance to `refunds_paid` | SK-03, POL-05 |
| Redirect after cutoff → `REDIRECT_AFTER_CUTOFF`; redirect before cutoff to a non-serviceable zone → `ZONE_NOT_SERVICEABLE`; original delivery unaffected in both | SK-05, POL-08, design §9.5 |
| Accepted redirect changes `delivery_address`/`zone_id` on the generated order and moves no money | SK-01, POL-08 |
| Waiver: ledger still balances, original forfeit entries byte-identical, net effect equals an early skip, `forfeit.waived` present | SK-06, POL-07, LG-02, design §9.6 |
| A second adjustment for the same `(subscription_id, date)` → `ADJUSTMENT_EXISTS` | SK-02, `data-model.md` §3.3 |

Spec test cases to satisfy: **SK-TC-01 … SK-TC-13** (`specifications/skip-pause-and-redirect/skip-pause-and-redirect-test-cases.md`).

## 7. Risks and watch-points

- **A second reading of the clock inside one request.** Classify every date against a single `now` captured once at the top of `preview()` and `confirm()`. Two reads could straddle 20:00 and give one request two different truths about the same cutoff.
- **The inclusive boundary written as `<`.** `now <= cutoff` is early. This is a one-character mistake that silently forfeits a meal; the 20:00:00 case in §6 exists to pin it.
- **The preview drifting from the confirm.** Both must call the same `classify()` and the same outcome table. A preview computed differently from the confirm would show the customer one consequence and apply another — precisely the failure SK-04 forbids.
- **Treating the forfeit as its own posting.** It is the delivery posting (POL-03). Writing a second, nearly identical rule is how the books end up with two facts about one meal.
- **Editing the forfeit entries on waiver.** Tempting and shorter; forbidden by LG-02. Only reversal.
- **A pause stored as a range** would reopen every settled decision each time the clock moved (§4 step 2).

## 8. Done when

- [ ] `classify()` is pure, config-driven and passes 19:59 / 20:00 / 20:01.
- [ ] `day_adjustment` migrates with the unique `(subscription_id, date)` index.
- [ ] A pause writes one row per **working** day, sharing a `pause_group_id`, each classified independently.
- [ ] `preview` changes no state; `confirm` rejects any late day without `acknowledged_forfeit` and stores the acknowledgement.
- [ ] Early+`extra_day` posts nothing; early+`refund` and late+`forfeit` post via LG's named functions.
- [ ] Redirect validation runs cutoff-then-zone with the two distinct 409 codes.
- [ ] The waiver reverses rather than edits, applies the early-skip outcome, and emits `forfeit.waived`.
- [ ] SK-TC-01 … SK-TC-13 and the eleven tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| SK-01 | §4.2 `kind` ∈ skip / pause_day / redirect; §4.3 pause expansion; §4.7 redirect |
| SK-02 | §4.1 `classify()`; §4.3 per-date independent classification; unique per-day row |
| SK-03 | §4.5 `early_choice` recorded; §4.6 ledger follows the choice |
| SK-04 | §4.4 preview; §4.5 stored `acknowledged_forfeit`; §4.6 forfeit posting that pays the cook |
| SK-05 | §4.7 ordered validation, `REDIRECT_AFTER_CUTOFF` / `ZONE_NOT_SERVICEABLE` |
| SK-06 | §4.8 `waived_to_early` + reversing transaction + `forfeit.waived` |
| POL-04 | §4.1 20:00 day-before cutoff from config, inclusive boundary |
| POL-05 | §4.6 refund or extra day on an early skip |
| POL-06 | §4.6 forfeit: no refund, no extra day, cook still paid |
| POL-07 | §4.8 waiver recorded in both ledger and event log |
| POL-08 | §4.7 redirect shares `classify()` with skip; zone must be serviceable |
| POL-09 | §4.2 / §4.3 range materialised as independent per-day rows over working days |
| POL-03 | §4.6 forfeit posts identically to a delivery |
| POL-19 | §4.1 `now` from the demo clock, captured once per request (§7) |
| EV-01 | §5 event list emitted in the state-change transaction |
| LG-02 / LG-04 | §4.6 postings via LG only; §4.8 reversal, never an edit |
| NFR-07 | §6 tests tied to the three acceptance criteria |
| NFR-08 | one pure classifier plus one table; no scheduler, no range object |
