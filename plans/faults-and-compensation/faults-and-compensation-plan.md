# Faults and Compensation — Implementation Plan

Module prefix: **FC** · Build position: **10 of 11** (built late — it reads evidence that CD, DL and OR must already be writing, and posts through LG)
Sources: `requirements.md` §5.8, POL-16, related DL-03, CD-02, LG-04 · `specifications/faults-and-compensation/faults-and-compensation-spec.md` · `specifications/faults-and-compensation/faults-and-compensation-test-cases.md` · `designs/faults-and-compensation/faults-and-compensation-design.md`
Cross-cutting design: `designs/architecture.md` §4, §6 · `designs/data-model.md` §3.7 · `designs/api-contract.md` §2.8 and §3 (fault-report response shape) · `designs/README.md` §5, DD-03 and DD-11

Spec Driven Development position: Requirements ✔ → Specifications ✔ → Design ✔ → **Plan (this document)** → Tasks → Implement.

---

## 1. Scope of this plan

**The constraint that shapes everything built here: the customer is never made to wait on a dispute (FC-02).** Attribution and compensation are therefore decided **synchronously, at report time**, from evidence already on record. There is no review queue, no "we will get back to you", and no path anywhere in this module where the cook's or the rider's response is needed before the customer is made whole. Every design choice below exists to keep that true.

**Built here:** the `fault_report` table, the pure `attribute()` function, the compensation calculation and its 30-minute threshold, the refund-or-credit choice for wrong/missing, the cost-bearing postings through LG, the three endpoints, the FC-05 evidence payload, and the customer and Ops screens that render it.

**Not built here:** the timestamps themselves. `ready_by` and `deliver_by` are stamped by OR (OR-04, POL-16), `ready_at` by CD (CD-02), `picked_up_at` and `delivered_at` by DL (DL-03). FC reads them and never writes them. The ledger accounts and `post()` belong to LG; this module only calls the named posting functions. Rider performance management beyond the recorded fault count is out of the slice.

## 2. Dependencies

| Needs first | Why |
|---|---|
| EV (`emit()`) | `fault.reported`, `fault.attributed`, `compensation.issued` (design §7) |
| LG (`post()`, `commission()`, `cook_share()`, the compensation posting functions) | every cost-bearing outcome is a ledger posting (LG-04) |
| CK (`price_paise` at the order's price version) | compensation is a percentage of the meal price (FC-03) |
| OR (orders with `ready_by` / `deliver_by`) | the promise being judged (OR-04, POL-16) |
| CD (`ready_at`) | clause 1 of the attribution rule (CD-02) |
| DL (`picked_up_at`, `delivered_at`, rider id on the delivery event) | clause 2, and the rider the fault is recorded against (DL-03) |
| `clock.py` (`now_ist()`) | `reported_at`, `resolved_at` (A-05, POL-19) |

**Depended on by:** OP only — it raises the `customer_reported_fault` exception and surfaces the per-rider and per-cook fault aggregates. FC calls LG and EV and is called by nobody for a decision.

## 3. What gets built

| Artefact | Path | Contents |
|---|---|---|
| Attribution domain | `backend/app/domain/attribution.py` | **pure function, no DB access, no session argument** — `attribute(ready_by, ready_at, deliver_by, picked_up_at, delivered_at) -> Attribution`, plus `reason_for(attribution)` returning the plain-language string; directly unit-tested against the three acceptance criteria |
| Compensation domain | `backend/app/domain/compensation.py` | `minutes_late(delivered_at, deliver_by)`, `late_credit_paise(price_paise)` = `price_paise * 25 // 100` (integer floor, no drift), the 30-minute threshold read from config |
| Model | `backend/app/models/fault.py` | `FaultReport` per `data-model.md` §3.7; `FaultType`, `Attribution`, `CompensationKind`, `BorneBy` enums; `evidence` as a JSON column |
| Service | `backend/app/services/faults.py` | `report_fault()`, `record_choice()`, `get_fault()`; snapshots evidence, calls `attribute()`, calls the LG posting functions, emits events, raises the Ops exception |
| Repository | `backend/app/repo/faults.py` | insert and select; the only update is `compensation_*`, `borne_by` and `resolved_at` on the choice call |
| Router | `backend/app/routers/faults.py` | the three endpoints of `api-contract.md` §2.8, with explicit `response_model` (NFR-02) |
| Tests | `backend/tests/test_faults.py` | §6 |
| Frontend | `frontend/src/roles/customer/ReportFault.tsx`, `FaultOutcome.tsx` | report form (late / wrong / missing + note), then the attribution-and-evidence card; refund-or-credit buttons for wrong/missing only |
| Frontend | `frontend/src/roles/ops/Faults.tsx` | fault list with attribution, amount, borne-by; per-cook and per-rider counts |

`attribution.py` has its own module and its own row deliberately: it is the requirement itself, expressed as five arguments and four outcomes. Keeping it free of the session means FC-TC-04 … FC-TC-08 are table-driven unit tests with no fixtures, and the rule can be read in isolation by anyone arguing about an attribution.

## 4. Build sequence

1. **`attribute()` first, as a pure function (FC-02).** The **clause order is the rule**, read straight from FC-02 and not re-derived:
   1. `ready_at is None or delivered_at is None` → `undetermined`. This is the third acceptance criterion: the rider's events never synced, so `delivered_at` is `None` (DL-03), and Dabba bears it.
   2. `ready_at > ready_by` → `kitchen`. **Kitchen first, regardless of what happened afterwards** — the rider was handed a problem, so the delivery time is never even consulted.
   3. `picked_up_at > ready_by or delivered_at > deliver_by` → `rider`. **Rider only when the kitchen was on time**; FC-02's second clause is explicitly conditional on "ready on time". Strictly greater-than, so ready exactly at 11:15 is not a kitchen fault and the function falls through to this clause (FC-TC-07).
   4. otherwise → `undetermined`, borne by Dabba. This also catches, by construction and with no extra branch, the case where **the timestamps conflict with the report**: a meal reported late that the recorded times say arrived on time. The customer is not argued with and Dabba bears it.
2. **`fault_report` table and the evidence snapshot (FC-05, `data-model.md` §3.7).** `evidence` is a **JSON snapshot of the four timestamps used, not foreign keys**, because FC-05 requires the attribution to be readable exactly as it was at decision time; a join would show today's order row and could silently change the reason after the fact.
3. **`report_fault()` — one synchronous transaction (FC-01, FC-02).** Load the order, snapshot the timestamps, call `attribute()`, compute compensation, insert the row, post, emit, raise the Ops exception, return the FC-05 payload. Nothing is deferred and nothing waits on another party.
4. **Compensation for `late` (FC-03, DD-11).** `minutes_late = delivered_at − deliver_by`; **strictly over 30 minutes** → credit of `price_paise * 25 // 100`. **Always credit, with no choice offered**, because FC-03 offers none. A late report **at or under the threshold is still recorded** — row, attribution and evidence — **with no posting**; that is DD-11, already registered in `designs/README.md` §5, and it exists so a kitchen late by 20 minutes every day is visible to Ops (OP-01) rather than discarded.
5. **Compensation for `wrong` / `missing` (FC-03).** The report response returns both options; `POST /faults/{id}/choice` records `refund` or `credit` and **the posting fires on that call**. The choice is the customer's, not ours — the service offers no default and does not decide for them.
6. **Cost bearing (FC-04, LG-04).** Call the LG posting function matching `(compensation_kind, attribution)` per the tables in §5. Two properties to hold while wiring it: the kitchen case debits `cook_payable`, and a kitchen-fault refund reverses the **commission as well as the cook's share** (DD-03).
7. **Recording a rider fault (FC-04).** `borne_by = dabba`, cost to `platform_absorbed`, and the **rider id from the delivery event stored on the row**. Riders are paid by Dabba, so there is no deduction to make — the record exists for performance management, and the Ops view aggregates faults per rider.
8. **Endpoints and the FC-05 payload (`api-contract.md` §2.8, §3).** `POST /orders/{id}/faults`, `POST /faults/{id}/choice`, `GET /faults/{id}`. One response shape — attribution, evidence timestamps, plain-language reason, compensation with its basis, borne-by — served identically to the customer, to Ops and into the cook's payout detail, so both parties see the same reasoning.
9. **Screens.** Customer report form and outcome card; Ops fault list with per-cook and per-rider counts. Polling, not websockets (NFR-04).

**Deliberately absent:** no review queue, no "pending investigation" status, no endpoint that lets Ops change an attribution. A reversible attribution would be a path on which the customer waits.

## 5. Interfaces

**Exposes:** `attribute(...)`, `late_credit_paise(...)`, `report_fault()`, `record_choice()`, and `POST /orders/{id}/faults`, `POST /faults/{id}/choice`, `GET /faults/{id}`.
**Emits (EV-01):** `fault.reported` (type, note), `fault.attributed` (attribution, evidence, reason), `compensation.issued` (kind, amount, borne_by).
**Raises for Ops (OP-01):** `customer_reported_fault` on **every** report — including the DD-11 no-posting case — carrying the attribution and the amount.

**Ledger postings (LG-04).** Let **A** = compensation amount, **P** = meal price, **c** = commission.

**Credit compensation** (late, or wrong/missing where credit was chosen):

| Attribution | Dr | Cr |
|---|---|---|
| kitchen | `cook_payable` A | `customer_credit` A |
| rider | `platform_absorbed` A | `customer_credit` A |
| undetermined | `platform_absorbed` A | `customer_credit` A |

The kitchen row's debit to `cook_payable` **is** the "deducted from that cook's next payout" of FC-04. The weekly payout (LG-05) sums the account, so the deduction needs no separate mechanism and cannot be forgotten.

**Refund compensation** (wrong/missing where refund was chosen), full price P:

| Attribution | Dr | Cr |
|---|---|---|
| kitchen | `cook_payable` P × (1 − c), `commission_revenue` P × c | `refunds_paid` P |
| rider / undetermined | `platform_absorbed` P | `refunds_paid` P |
| settlement (both) | `refunds_paid` P | `cash` P |

On a kitchen-fault refund the **commission is reversed as well as the cook's share** (DD-03): Dabba did not earn commission on a meal that was wrong or missing, and leaving it in would mean the platform profited from a failure. `refunds_paid` is the clearing account of DD-10, so both legs balance.

## 6. Verification (NFR-07)

| Test | Covers |
|---|---|
| `attribute()` table test: ready-by 11:15 / ready 11:40 / delivered in window → kitchen | FC-02, AC 1, design §10.1 |
| `attribute()`: ready 11:05 / delivered 13:40 → rider | FC-02, AC 2, design §10.1 |
| `attribute()`: `delivered_at is None` → undetermined, borne by Dabba | FC-02, AC 3, DL-03 |
| `attribute()`: ready exactly at 11:15 → not kitchen, falls through to the rider clause | FC-02 boundary, FC-TC-07 |
| `attribute()`: late reported but all timestamps inside the promise → undetermined | FC-02 conflicting evidence |
| Late by 31 min → 25% credit posted; late by 30 and 29 → row recorded, evidence present, **no posting** | FC-03, DD-11 |
| `late` report response offers no refund/credit choice | FC-03 |
| Kitchen-fault credit debits `cook_payable` and appears as a deduction in that week's payout | FC-04, LG-05 |
| Kitchen-fault refund reverses cook share **and** commission; the transaction balances | DD-03, LG-02 |
| Rider-fault credit debits `platform_absorbed`, leaves `cook_payable` untouched, and the row carries the rider id | FC-04 |
| Every report's `evidence` snapshot holds the four timestamps used, unchanged after the order row is touched | FC-05 |
| 25% of ₹99 is an exact integer paise amount with no drift | FC-03, LG-01 |

Spec test cases to satisfy: **FC-TC-01 … FC-TC-18** (`specifications/faults-and-compensation/faults-and-compensation-test-cases.md`).

## 7. Risks and watch-points

- **Reordering the clauses of `attribute()`** would change the rule while every test still looked plausible. The order is FC-02's own order; keep the four branches in one function with the requirement quoted above each.
- **Evidence by reference.** Any future refactor that resolves `evidence` from the order at read time breaks FC-05 silently — the reason would change long after the decision. The JSON snapshot is written once, at report time, and never updated.
- **A "pending" or "under review" state creeping in.** It would read as harmless and would break the one constraint the module exists to hold (FC-02). The schema has no such status, and the choice endpoint only records a customer's decision, never a reviewer's.
- **Two roundings of one amount.** The credit is floored once in `late_credit_paise()`; the refund is the full price, with the kitchen split derived by LG's `commission()` / `cook_share()` pair. Never re-derive either side independently (LG-01).
- **Treating the rider record as a deduction.** Riders are paid by Dabba (FC-04); `platform_absorbed` is the only cost account for a rider fault, and the rider id on the row is evidence, not accounting.

## 8. Done when

- [ ] `backend/app/domain/attribution.py` is pure, imports no session, and passes the three acceptance criteria plus the two boundary cases as unit tests.
- [ ] `fault_report` migrates with `evidence` as a JSON snapshot of the four timestamps.
- [ ] A `late` report returns the `api-contract.md` §3 payload synchronously, with no choice offered.
- [ ] A late report at or under 30 minutes is recorded with no ledger posting (DD-11).
- [ ] `wrong` / `missing` return both options and post only on `POST /faults/{id}/choice`.
- [ ] All six posting rows of §5 exist as calls to LG, including the DD-03 commission reversal.
- [ ] A rider fault debits `platform_absorbed` and records the rider id; no rider deduction exists anywhere.
- [ ] The three events and the `customer_reported_fault` exception fire on every report.
- [ ] FC-TC-01 … FC-TC-18 and the twelve tests in §6 pass.

## 9. Traceability

| ID | Plan step |
|---|---|
| FC-01 | §4.3 `report_fault()`; `POST /orders/{id}/faults` with late / wrong / missing (§4.8) |
| FC-02 | §4.1 clause order as the rule; §4.3 synchronous decision, no review queue (§1, §4 deliberately absent) |
| FC-03 | §4.4 30-minute threshold and 25% credit with no choice; §4.5 refund-or-credit for wrong/missing |
| FC-04 | §4.6 kitchen → `cook_payable` as the payout deduction; §4.7 rider → `platform_absorbed`, recorded only |
| FC-05 | §4.2 JSON evidence snapshot; §4.8 one payload for customer, Ops and payout detail |
| POL-16 | 11:15 ready-by and 13:00 deliver-by as the promise judged (§4.1) |
| DL-03 | unsynced rider events → `delivered_at is None` → undetermined (§4.1 clause 1) |
| CD-02 | `ready_at` as the input to clause 2 (§2, §4.1) |
| LG-04 | §5 posting tables, all routed through LG's `post()` |
| DD-03 | kitchen-fault refund reverses commission and cook share (§4.6, §5) |
| DD-11 | sub-threshold late report recorded with no posting (§4.4) |
| EV-01 | §5 three events emitted inside the report transaction |
| OP-01 | §5 `customer_reported_fault` raised on every report |
| NFR-07 | §6 test table |
