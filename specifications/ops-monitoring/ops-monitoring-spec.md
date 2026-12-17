# Ops Monitoring

## Overview

Ops monitoring exists to serve the Ops actor's core need, as stated in section 3 (Actors) of the requirements: Ops ("Rahul's team") must **"learn about problems before the customer calls."** This module gives Ops a live view of what is going wrong across the day's operations — cancellations, delays, sync problems, capacity issues, and ledger discrepancies — plus the tools to act on those problems (waiving forfeits, managing the holiday calendar, overseeing cooks/riders/subscriptions) and to control the demo clock that drives the day's timing during a short demo session.

## Requirements

- **OP-01** Ops sees a live **exceptions feed**, so they learn of problems before customers call. Exception types:
  - cook cancelled
  - order with no safe replacement
  - cook not ready by ready-by minus a buffer
  - rider batch not picked up on time
  - delivery overdue
  - failed delivery
  - customer-reported fault
  - rider events pending sync for too long
  - cook near or over capacity
  - reconciliation discrepancy
- **OP-02** Each exception shows the affected orders, customers and a suggested action, and can be acknowledged and resolved.
- **OP-03** Ops can waive a late-skip forfeit (SK-06), manage the holiday calendar, and see cooks, riders and subscriptions.
- **OP-04** Ops can control the **demo clock** (POL-19).

## Acceptance Criteria

No "Acceptance criteria" sub-list is explicitly provided for section 5.10 (Ops monitoring) in requirements.md. Unlike several other sections (e.g. 5.1, 5.2, 5.3, 5.5's sibling sections, 5.6, 5.7, 5.8, 5.9), section 5.10 does not include a dedicated "Acceptance criteria" block.

## Related Requirements and Policy Decisions

The following items are cross-referenced directly from section 5.10's text:

- **SK-06** (section 5.3, Skip, pause and redirect): "Ops can waive a late-skip forfeit (POL-07). The waived meal is treated as an early skip."

- **POL-19** (section 4, Assumptions and Policy Decisions): "**Time zone:** all times are IST. A **demo clock** controllable by Ops allows the cutoffs and the day's flow to be exercised in a short session."

SK-06 itself references POL-07, which defines the sickness exception that the Ops waiver implements:

- **POL-07** (section 4, Assumptions and Policy Decisions): "**Sickness exception:** Ops may waive the late-skip forfeit for a specific meal. It becomes an early-skip outcome and is recorded in the ledger and event log."
