# Daily Order Generation

## Overview

Daily order generation (requirement ID prefix **OR**, section 5.4 of `requirements.md`) is the module that turns active subscriptions into the actual set of meal orders to be fulfilled on a given working day. It applies skips, pauses, holidays and redirects to determine who gets a meal, enforces each cook's capacity limit, groups the resulting orders into rider pickup batches by zone, and stamps each order with the promised ready-by and deliver-by times that later feed fault attribution.

## Requirements

- **OR-01** Each working day the system generates orders from active subscriptions, minus skips, pauses and holidays, using the redirected address where applicable.
- **OR-02** Orders must respect each cook's daily capacity (CK-03).
- **OR-03** Orders are grouped into rider batches by zone, and a rider may collect from multiple kitchens.
- **OR-04** Each order records the promised **ready-by** and **deliver-by** times (POL-16) as evidence for fault attribution (5.8).

## Acceptance Criteria

Section 5.4 of `requirements.md` does not contain an explicit "Acceptance criteria" sub-list for the OR-01 through OR-04 requirements (unlike several neighboring sections, e.g. 5.1, 5.2, 5.3, which do have one). No acceptance criteria are stated in the source document for this module.

## Related Requirements and Policy Decisions

The following IDs are explicitly referenced in the text of section 5.4:

- **CK-03** (section 5.1, Cook onboarding and menu) — referenced by OR-02: *"A cook can set their own **maximum meals per day**. The system must **never assign more meals to a cook than this number**, counting every portion."*

  Related context from section 5.1's acceptance criteria for CK-03: *"Given a cook with capacity 10 and 10 assigned portions, when another meal would be assigned, then the assignment is refused and nothing is changed."*

- **POL-16** (section 4, Assumptions and Policy Decisions) — referenced by OR-04: *"**Delivery window:** 12:00–13:00 IST. Cooks must have meals ready by 11:15."*

## Related Non-Functional Requirements

- **NFR-06** — *"Capacity, ledger balance and allergen safety are enforced **on the server**. The UI is never the only guard."* This applies directly to order generation's enforcement of each cook's daily capacity (OR-02 / CK-03): the capacity check must be a server-side guarantee, not merely a client-side check.
- **NFR-07** — *"Core business rules (cutoff, capacity, replacement, attribution, ledger) are covered by automated tests tied to the acceptance criteria above."* Capacity enforcement during order generation is named explicitly as one of the core business rules requiring automated test coverage.
