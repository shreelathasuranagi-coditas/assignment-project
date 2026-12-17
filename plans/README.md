# Dabba — Plans

Status: Plan v1 · Date: 2026-12-17
Derived **only** from `requirements.md`, `specifications/*/` and `designs/*/`. No requirement, feature or policy has been added here, and no design decision has been re-opened: where the design settled something, the plan restates it as the thing to build. Decisions the design had to make on its own remain registered in [`designs/README.md`](../designs/README.md) §5 as DD-xx, and the plans cite them rather than re-deriving them.

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this folder)** → Tasks → Implement.

---

## 1. What a plan contains

One plan per module, at `plans/<module>/<module>-plan.md`. Every one follows the same nine sections:

| § | Section | What it answers |
|---|---|---|
| 1 | Scope of this plan | what is built here, and — just as important — what is deliberately left to another module |
| 2 | Dependencies | what must exist first, and who depends on this |
| 3 | What gets built | artefacts with their file paths: models, domain functions, service, repository, router, tests, frontend |
| 4 | Build sequence | coarse ordered steps, each naming the requirement or policy it serves |
| 5 | Interfaces | what the module exposes, the events it emits, the ledger postings it makes |
| 6 | Verification (NFR-07) | tests mapped to requirement IDs, and the module's `*-TC-xx` spec cases |
| 7 | Risks and watch-points | the ways this module is most likely to be got wrong |
| 8 | Done when | a checklist |
| 9 | Traceability | requirement ID → plan step |

Plans stop at the plan. The small ordered task breakdown is the next artefact (`tasks.md`), per `requirements.md` §9.

## 2. Build order

The order follows the data dependencies, with the two leaf services first — every other module calls them, and neither calls anything back (`designs/architecture.md` §4).

| # | Module | Prefix | Plan | Spec cases |
|---|---|---|---|---|
| 1 | Event log | EV | [plan](event-log/event-log-plan.md) | EV-TC-01 … EV-TC-10 |
| 2 | Ledger, payouts and reconciliation | LG | [plan](ledger-payouts-and-reconciliation/ledger-payouts-and-reconciliation-plan.md) | LG-TC-01 … LG-TC-12 |
| 3 | Cook onboarding and menu | CK | [plan](cook-onboarding-and-menu/cook-onboarding-and-menu-plan.md) | CK-TC-01 … CK-TC-07 |
| 4 | Discovery and subscription | SB | [plan](discovery-and-subscription/discovery-and-subscription-plan.md) | SB-TC-01 … SB-TC-14 |
| 5 | Skip, pause and redirect | SK | [plan](skip-pause-and-redirect/skip-pause-and-redirect-plan.md) | SK-TC-01 … SK-TC-13 |
| 6 | Daily order generation | OR | [plan](daily-order-generation/daily-order-generation-plan.md) | OR-TC-01 … OR-TC-10 |
| 7 | Cook day-of operations | CD | [plan](cook-day-of-operations/cook-day-of-operations-plan.md) | CD-TC-01 … CD-TC-09 |
| 8 | Cook cancellation and replacement | RP | [plan](cook-cancellation-and-replacement/cook-cancellation-and-replacement-plan.md) | RP-TC-01 … RP-TC-12 |
| 9 | Delivery and rider | DL | [plan](delivery-and-rider/delivery-and-rider-plan.md) | DL-TC-01 … DL-TC-11 |
| 10 | Faults and compensation | FC | [plan](faults-and-compensation/faults-and-compensation-plan.md) | FC-TC-01 … FC-TC-18 |
| 11 | Ops monitoring | OP | [plan](ops-monitoring/ops-monitoring-plan.md) | OP-TC-01 … OP-TC-19 |

**Why this order.** EV and LG are written first because every module that follows emits events and posts entries; writing them last would mean retrofitting an audit trail and a ledger into finished services. CK precedes SB and OR because both read what it publishes — menus, prices and the one capacity function. SK precedes OR so that generation can subtract adjustments that already exist. CD precedes RP only to the extent that CD is what invokes it. OP is last because it reads from everywhere.

## 3. Shared foundations

Four things every plan lists as a prerequisite and none of them owns, because they belong to no single feature (`designs/architecture.md` §3, §5, §7, §8):

| Foundation | What it is |
|---|---|
| App skeleton | `backend/app/main.py`, the `routers → services → domain → repo` layering, SQLModel session, the `{code, message, details}` error model |
| `clock.py` | `now_ist()` over the `demo_clock` row — the single time source every cutoff, promise and detector reads (A-05, POL-19) |
| `config.py` | commission, cutoff hour, ready-by, delivery window, decline deadline, late threshold and the rest of `architecture.md` §8 — configured, not hard-coded |
| `domain/` | the pure, DB-free rule functions: `working_days()`, `is_safe()`, `classify()`, `money.py`, `attribution.py`. These are what NFR-07's tests target directly |
| `seed.py` | the demo data of `requirements.md` §7, shaped by `data-model.md` §5 so the interesting paths are reachable in a short session |

These are a step 0 for `tasks.md`, not a twelfth module.

## 4. The rules the plans are arranged to protect

Each is implemented **once**, and the plans name which module owns it so a second implementation never appears (`designs/README.md` §2):

| Rule | Owner | Callers |
|---|---|---|
| `assert_capacity()` — portions, in-transaction, nothing changed on failure | CK | OR, RP |
| `is_safe()` — the union of every eater's constraints | shared `domain/safety.py` | SB discovery, RP replacement search |
| `classify()` — the 20:00 day-before cutoff, inclusive boundary | SK | skip, pause and redirect alike |
| `post()` — debits equal credits, asserted before commit | LG | every money-moving module |
| `emit()` — in the caller's transaction, never after it | EV | every module |
| `now_ist()` — one clock | OP / `clock.py` | every service |

## 5. Scope boundary

The plans cover the vertical slice of `requirements.md` §2.2 only. Ratings and fairness ranking, referral reward mechanics, steel-box tracking and deposits, real payments, real OTP, push notifications and map routing are §2.3 "later" and have no plan. Hosting, native mobile apps and payment-gateway integration are §2.4, out of scope.

## 6. Next step

`tasks.md` — the small ordered tasks, taken from each plan's §4 build sequence in the order of §2 above, with the shared foundations of §3 as step 0. Then implementation, verified against the `*-TC-xx` cases in `specifications/` and the acceptance criteria in `requirements.md`.
