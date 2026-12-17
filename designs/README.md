# Dabba — Design

Status: Design v1 · Date: 2026-12-16
Derived **only** from `requirements.md` and `specifications/*/`. No requirement, feature or policy has been added here; where the requirements are silent on something the design had to settle, it is recorded in §5 as a design decision (DD-xx) with its rationale, and flagged where a product-owner confirmation would be worth having.

Spec Driven Development position: Requirements ✔ → **Design (this folder)** → Plan → Tasks → Implement.

---

## 1. Contents

**Cross-cutting**

| Document | What it settles |
|---|---|
| [`architecture.md`](architecture.md) | system context, architectural principles, layering, module boundaries, clock, calendar, safety, capacity, idempotency, error model, transaction boundaries, repo layout, configuration |
| [`data-model.md`](data-model.md) | every table and enum, the invariants the schema enforces, seed-data shape |
| [`api-contract.md`](api-contract.md) | every endpoint by module, error codes, idempotency, the three response shapes the hard requirements are rendered from |

**Visual design**

| Artefact | What it settles |
|---|---|
| [Dabba Design System](https://claude.ai/artifact/TFNE9PG6QNjSzUoSZN7iVp) | colour tokens (light and dark), the type trio, spacing, radius, and nine components with guidelines — Button, StatusBadge, DietChip, Card, Banner, ChoiceField, DataTable, EvidenceBlock, RoleBar |
| [Dabba Screens](https://claude.ai/artifact/J2xXuYhegXDwZHePss9gzD) · [`ui/dabba-mock-screens.html`](ui/dabba-mock-screens.html) | twelve mock screens across the four role views, each rendering a real API response shape from `api-contract.md` and labelled with the requirement IDs it satisfies |

**Per module** — one folder per `specifications/` module, each containing `<module>-design.md`:

| Module | Prefix | Design |
|---|---|---|
| Cook onboarding and menu | CK | [design](cook-onboarding-and-menu/cook-onboarding-and-menu-design.md) |
| Discovery and subscription | SB | [design](discovery-and-subscription/discovery-and-subscription-design.md) |
| Skip, pause and redirect | SK | [design](skip-pause-and-redirect/skip-pause-and-redirect-design.md) |
| Daily order generation | OR | [design](daily-order-generation/daily-order-generation-design.md) |
| Cook day-of operations | CD | [design](cook-day-of-operations/cook-day-of-operations-design.md) |
| Cook cancellation and replacement | RP | [design](cook-cancellation-and-replacement/cook-cancellation-and-replacement-design.md) |
| Delivery and rider | DL | [design](delivery-and-rider/delivery-and-rider-design.md) |
| Faults and compensation | FC | [design](faults-and-compensation/faults-and-compensation-design.md) |
| Ledger, payouts and reconciliation | LG | [design](ledger-payouts-and-reconciliation/ledger-payouts-and-reconciliation-design.md) |
| Ops monitoring | OP | [design](ops-monitoring/ops-monitoring-design.md) |
| Event log | EV | [design](event-log/event-log-design.md) |

Each module design follows the same shape: what it owns → domain model slice → rules (with pseudocode) → endpoints → events → ledger postings → Ops exceptions → acceptance-criteria walkthrough → tests → traceability.

## 2. The five decisions everything else follows from

1. **The server is the only guard** (NFR-06). Capacity, diet/allergen safety and ledger balance are enforced in service code inside a transaction. The UI pre-filters for usability and is never relied on.
2. **One implementation per rule.** `is_safe()` is the only safety decision (SB-03 and RP-06 call the same function). `assert_capacity()` is the only capacity check (OR-02 and RP-01 call the same function). `classify()` is the only cutoff decision (skip, pause and redirect call the same function). Two implementations of one rule is two chances to disagree.
3. **History is never rewritten.** Menu rows are versioned, ledger entries and events are insert-only, corrections are reversing entries. This is what makes POL-13 (prepaid keeps its price), LG-02 (append-only) and FC-05 (show the evidence) structural rather than remembered.
4. **Money moves at delivery or forfeit, never at planning.** The advance is a liability released meal by meal. This gives POL-03 (forfeit pays the cook) and RP-04 (a cancelled order pays nobody) for free, with no reversal logic.
5. **One clock** (POL-19). Every cutoff, promise and Ops detector reads `clock.now_ist()`, so a whole operating day can be exercised in a short demo by moving it.

## 3. Requirement → design traceability

| ID | Where designed |
|---|---|
| CK-01 … CK-05 | CK design; `cook`, `cook_menu_day` (versioned), `cook_unavailability` |
| SB-01 … SB-06 | SB design; `is_safe()` match, locked pricing, two-index trial rule |
| SK-01 … SK-06 | SK design; per-day `day_adjustment`, `classify()`, preview-then-confirm, waiver reversal |
| OR-01 … OR-04 | OR design; `generate_day()`, `assign_batches()`, frozen ready-by/deliver-by |
| CD-01 … CD-03 | CD design; day view, server-timestamped ready, per-order cancel guard |
| RP-01 … RP-06 | RP design; safety-filtered candidate search, computed acceptance, absorbed difference |
| DL-01 … DL-05 | DL design; local-first queue, unique `client_event_id`, handoff mode, failure reason |
| FC-01 … FC-05 | FC design; pure `attribute()`, synchronous compensation, evidence snapshot |
| LG-01 … LG-06 | LG design; eight-account chart, complete posting table, payout, four-part reconciliation |
| OP-01 … OP-04 | OP design; pushed vs detected exceptions, acknowledge/resolve, holidays, demo clock |
| EV-01 | EV design; append-only `event`, `emit()` in-transaction, full catalogue |
| POL-01 | capacity is per cook (CK-03), so no rule depends on the 50/2000 figure |
| POL-02 | CK design — cooks set their own capacity and prices |
| POL-03 | LG design — forfeit posts identically to delivery |
| POL-04 | SK design — `classify()`, 20:00 day-before, inclusive boundary |
| POL-05 / POL-06 | SK design — early choice (refund / extra day) and late forfeit |
| POL-07 | SK design (rule) + OP design (route); reversing entries, event logged |
| POL-08 | SK design — redirect shares the cutoff; zone validated |
| POL-09 | SK design — a pause is N independent per-day rows |
| POL-10 | architecture §5.2 `working_days()`; OP design holiday calendar |
| POL-11 | SB design — phone **and** normalised address, two unique indexes |
| POL-12 | LG design — `commission_pct` from config, per-meal floor |
| POL-13 | CK + SB designs — versioned menu rows, price locked at purchase |
| POL-14 | architecture §8 — `referral_credit_paise` config key only; feature is "later" |
| POL-15 | architecture §5.3 union rule; SB design; portions count against capacity |
| POL-16 | OR design stamps ready-by/deliver-by; CD and FC read them |
| POL-17 | LG design — Mon–Sun week, paid the following Monday |
| POL-18 | RP design — 10:30 deadline, silence computes as acceptance |
| POL-19 | architecture §5.1 + OP design — the demo clock |
| NFR-01 | architecture §1, §7 |
| NFR-02 | api-contract §4 — explicit response models, named enums, stable operation ids |
| NFR-03 | api-contract §2.12 `/demo/users`; actor headers |
| NFR-04 | polled endpoints marked in api-contract; OP detectors on the read path |
| NFR-05 | architecture §5.5; DL design §4 |
| NFR-06 | architecture §2 A-01; enforced in CK, OR, RP, LG |
| NFR-07 | every module design carries a "tests this module must carry" section tied to its criteria |
| NFR-08 | no scheduler, no message bus, no background jobs; rules are small pure functions |

## 4. Acceptance criteria → design coverage

Every acceptance criterion stated in `requirements.md` and reproduced in the specs is walked through in its module's design. Summary of where:

| Criterion | Module design §8 / §9 |
|---|---|
| Capacity 10 + 1 refused, nothing changed | CK |
| Price change invisible to a prepaid subscription | CK |
| Peanut-allergic customer never offered a peanut meal | SB |
| Trial repeat on phone or address rejected | SB |
| 21 days × ₹100 = ₹2,100 customer advance | SB |
| 19:59 early with a choice; 20:01 forfeited, cook still paid | SK |
| Pause of 5 days → 3 early, 2 forfeited | SK |
| 6 orders, spare 4 and 1 → 5 moved, 1 to refund-or-credit | RP |
| Jain eater never matched to an onion meal | RP |
| Declined replacement → credit, ledger reflects it | RP |
| 3 delivered offline show pending sync and survive a reload | DL |
| Re-sent queue produces no duplicates | DL |
| Ready at 11:40 → kitchen fault | FC |
| Delivered at 13:40 after an on-time kitchen → rider fault | FC |
| Rider events never synced → undetermined, Dabba bears it | FC |
| Debits always equal credits | LG |
| 40 meals at ₹100, 15% → ₹3,400 | LG |
| A refund still reconciles, originals unchanged | LG |

Four modules (CD, OR, OP, EV) have no acceptance criteria in the source document — each design says so explicitly and names the inherited criteria it is validated against instead.

## 5. Design decision register

Decisions the design had to make because the requirements do not state them. Each is confined to one place in the code, so reversing one is a small change.

| ID | Decision | Rationale | Confirm with PO? |
|---|---|---|---|
| DD-01 | Replacement cook cheaper than the price paid → the surplus is credited to the customer | RP-04 covers only the higher case; "a customer pays only for what they actually get" points this way, and the alternative quietly becomes margin | **Yes** |
| DD-02 | An order that cannot be placed at generation (e.g. a cook lowered capacity mid-month) becomes `unresolved` and enters the refund-or-credit path, with an Ops exception | a guarantee that fails silently is worse than one that fails loudly | **Yes** |
| DD-03 | A kitchen-fault refund for a wrong/missing meal reverses the commission as well as the cook's share | Dabba should not profit from a failed meal | **Yes** |
| DD-04 | Account credit is consumed by posting `customer_credit` → `customer_advance` when it pays for a subscription | LG-04 lists credit but not its consumption; keeps the liability transfer visible | **Yes** |
| DD-05 | A holiday cannot be added retroactively for a date whose orders already exist | would unbalance delivered-and-paid books | Optional |
| DD-06 | Ops exceptions are never auto-resolved when the condition clears; the detector stops re-raising and a human closes it | an overdue delivery that eventually arrived still happened | Optional |
| DD-07 | Exception detectors run on the read path, not on a scheduler | correct the instant the demo clock moves; one fewer moving part (NFR-08) | No |
| DD-08 | A pause is materialised as one row per date rather than a range object | POL-09 requires per-day rules and decisions must not change retroactively when the clock passes a cutoff | No |
| DD-09 | There is no "accept replacement" endpoint; acceptance is computed from the deadline and the clock | POL-18 defines acceptance as silence; a second path would be a second truth | No |
| DD-10 | `refunds_paid` is a clearing account (released into it, settled from it) | makes LG-03's account meaningful while keeping every transaction balanced | No |
| DD-11 | A late report under the 30-minute threshold is still recorded, with no posting | signal Ops needs; a cook late by 20 minutes daily would otherwise be invisible | No |
| DD-12 | Zone/rider assignment is a stable sort, not route optimisation | map routing is "later" (section 2.3) | No |

## 6. What is deliberately absent

Ratings and new-cook fairness ranking, referral reward mechanics, steel-box tracking and deposits, real payments, real OTP, push notifications and map routing have no tables, endpoints or services in this design — they are section 2.3 "later". Hosting, native mobile apps and payment-gateway integration are section 2.4, out of scope. Authentication is explicitly replaced by a mock role switcher (section 2.1, NFR-03). The only concession to a later feature is `referral_credit_paise` existing as a configuration key.

## 7. Next step

`plan.md` (section 9 of the requirements): sequence these designs into module build order, then `tasks.md`. The suggested order follows the data dependencies: CK → SB → LG (the posting engine, needed by everything that follows) → SK → OR → CD → RP → DL → FC → OP → EV, with EV and LG written first as leaf services since every other module calls them.
