# Faults and Compensation — Design

Spec: `specifications/faults-and-compensation/faults-and-compensation-spec.md`
Requirements: FC-01 … FC-05 · Policy: POL-16 · Related: DL-03, CD-02, LG-04

---

## 1. What this module owns

The customer's fault report, the attribution decision taken from timestamps, the compensation owed to the customer, and the posting that decides who bears the cost.

The design constraint that shapes everything here: **the customer is never made to wait on a dispute** (FC-02). Attribution and compensation are therefore decided **synchronously, at report time**, from evidence already on record. There is no review queue, no "we will get back to you", and no path where the cook's or rider's response is needed before the customer is made whole.

## 2. Domain model slice

`fault_report` (`data-model.md` §3.7), reading `order.ready_by`, `order.ready_at`, `order.deliver_by` and the `delivery_event` rows.

`evidence` is stored as a **JSON snapshot**, not as foreign keys. FC-05 requires every attribution to show the timestamps it was based on; a snapshot stays readable exactly as it was at decision time, and cannot drift if an order row is later touched.

## 3. The attribution function (FC-02)

A pure function — no database, directly testable:

```
def attribute(ready_by, ready_at, deliver_by, picked_up_at, delivered_at) -> Attribution:
    if ready_at is None or delivered_at is None:
        return undetermined                       # rider events never synced
    if ready_at > ready_by:
        return kitchen                            # kitchen ready late
    if picked_up_at > ready_by or delivered_at > deliver_by:
        return rider                              # ready on time, late after that
    return undetermined                           # cannot be determined / conflicting
```

The order of the clauses is the rule, read straight from FC-02:

1. **Kitchen first.** A late kitchen is a kitchen fault regardless of what happened afterwards — the rider was handed a problem.
2. **Rider only when the kitchen was on time.** FC-02's second clause is explicitly conditional on "ready on time".
3. **Undetermined otherwise, and Dabba bears it.** Missing evidence is not the customer's problem and is not the rider's problem either; it resolves to Dabba (FC-04). This is the branch the third acceptance criterion exercises: the rider's events never synced, so `delivered_at` is `None`.

A fourth, non-obvious case lands in `undetermined` correctly by construction: a meal reported late that the timestamps say was on time. The evidence conflicts with the report, Dabba bears it, and the customer is not argued with.

## 4. Compensation (FC-03)

```
late:     minutes_late = delivered_at - deliver_by
          if minutes_late > 30:  credit = round_floor(price * 25 / 100)
          else:                  no compensation, report recorded
wrong
missing:  customer chooses full refund or credit         # their choice, not ours
```

For `late`, compensation is automatic and is always **credit** — no choice is offered, because FC-03 does not offer one. For `wrong`/`missing`, the report response returns both options and `POST /faults/{id}/choice` records the decision; the compensation posting fires on that call.

A late report inside the 30-minute threshold still creates a `fault_report` row with its attribution and evidence, even though no money moves. It is signal Ops needs (OP-01), and discarding it would hide a kitchen that is late every day by 20 minutes.

## 5. Cost bearing (FC-04) and ledger postings (LG-04)

Let **A** = compensation amount, **P** = meal price, **c** = commission.

**Credit compensation (late, or wrong/missing where credit was chosen):**

| Attribution | Dr | Cr |
|---|---|---|
| kitchen | `cook_payable` A | `customer_credit` A |
| rider | `platform_absorbed` A | `customer_credit` A |
| undetermined | `platform_absorbed` A | `customer_credit` A |

The kitchen case debits `cook_payable`, which **is** the "deducted from that cook's next payout" of FC-04 — the payout calculation (LG-05) simply sums the account, so the deduction needs no separate mechanism and cannot be forgotten.

**Refund compensation (wrong/missing where refund was chosen), full price P:**

| Attribution | Dr | Cr |
|---|---|---|
| kitchen | `cook_payable` P × (1 − c), `commission_revenue` P × c | `refunds_paid` P |
| rider / undetermined | `platform_absorbed` P | `refunds_paid` P |
| settlement (both) | `refunds_paid` P | `cash` P |

On a kitchen-fault refund the commission is reversed as well as the cook's share: Dabba did not earn commission on a meal that was wrong or missing, and leaving it in would mean the platform profited from a failure.

**Rider fault** is borne by Dabba (`platform_absorbed`) **and recorded against the rider** — the `fault_report.borne_by = dabba` row carries the rider id from the delivery event, and the Ops view aggregates faults per rider. Riders are paid by Dabba (FC-04), so there is no deduction to make; the record exists for performance management, not for accounting.

## 6. Endpoints

`POST /orders/{id}/faults`, `POST /faults/{id}/choice`, `GET /faults/{id}` — see `api-contract.md` §2.8.

The report response is the FC-05 artefact: attribution, the evidence timestamps it was based on, the plain-language reason, the compensation and its basis, and who bears it. The same payload is shown to the customer, to Ops, and — for a kitchen fault — in the cook's payout detail, so both parties see the same reasoning (FC-05).

## 7. Events emitted (EV-01)

`fault.reported` (type, note), `fault.attributed` (attribution, evidence, reason), `compensation.issued` (kind, amount, borne_by).

## 8. Exceptions raised for Ops (OP-01)

- `customer_reported_fault` — on every report, carrying the attribution and the amount, so Ops sees it the moment it is filed.

## 9. Acceptance criteria walkthrough

| Criterion | How the design satisfies it |
|---|---|
| ready_by 11:15, ready at 11:40, delivered inside the window → kitchen | clause 1 fires on `ready_at > ready_by` before the delivery time is ever considered |
| ready at 11:05, delivered 13:40 → rider | clause 1 does not fire (ready on time); clause 2 fires on `delivered_at > deliver_by` |
| rider's events never synced → undetermined, Dabba bears it | `delivered_at is None` → `undetermined` → `platform_absorbed` |

## 10. Tests this module must carry (NFR-07)

1. The three acceptance-criterion cases, asserted on `attribute()` directly as pure-function tests.
2. Late by 31 minutes → 25% credit; late by 29 → report recorded, no posting.
3. Kitchen-fault credit debits `cook_payable` and shows up as a deduction in that week's payout.
4. Kitchen-fault refund reverses both the cook's share and the commission; the transaction balances.
5. Rider-fault credit debits `platform_absorbed` and leaves `cook_payable` untouched.
6. Every report's `evidence` snapshot contains the four timestamps used.
7. Compensation rounding: 25% of ₹99 produces an exact integer paise amount with no drift.

## 11. Traceability

| ID | Design element |
|---|---|
| FC-01 | `POST /orders/{id}/faults` with late / wrong / missing |
| FC-02 | pure `attribute()` with the clauses in requirement order; missing evidence → undetermined |
| FC-03 | 30-minute threshold, 25% credit; refund-or-credit choice for wrong/missing |
| FC-04 | kitchen → `cook_payable` (deduction via the payout sum); rider and undetermined → `platform_absorbed`, rider recorded |
| FC-05 | `evidence` JSON snapshot returned to customer, Ops and the cook's payout detail |
| POL-16 | 11:15 ready-by and 13:00 deliver-by as the promise being judged |
