# Cook Cancellation and Replacement

## Overview

This module governs what happens when a cook cancels a day or specific orders: the system must try to automatically reassign affected orders to another suitable cook, and must fall back to a refund-or-credit path when no safe replacement exists or the customer declines one. Note that RP-06 — never offering a replacement that conflicts with an eater's diet or allergen constraints — is a **hard constraint**, stronger than the general service "guarantee," and must never be relaxed for the sake of completing a reassignment.

## Requirements

- **RP-01** When a cook cancels, affected orders are automatically reassigned. The system searches for another cook who: serves the zone, has **spare capacity**, and **satisfies every eater's diet and allergen constraints**.
- **RP-02** The customer is offered the replacement as a **different meal** and may decline until the POL-18 deadline.
- **RP-03** If the customer declines, or no safe replacement exists, they choose **refund** or **credit** (account credit).
- **RP-04** The original cook receives no payment for a cancelled order. The replacement cook receives their own listed price. If that is higher than what the customer paid, Dabba absorbs the difference, and this is shown in the ledger.
- **RP-05** Ops sees every cancellation and every unresolved order in the exception feed.
- **RP-06** An unsafe replacement (allergen or diet conflict) must never be offered. This is a hard constraint, stronger than "guarantee".

## Acceptance Criteria

- Given cook A cancels with 6 orders and cook B has spare capacity 4 and cook C has 1, then only 4 and 1 can be moved. The remaining 1 goes to the refund-or-credit path.
- Given a Jain eater and a candidate cook whose meal contains onion, then that cook is never a candidate.
- Given a declined replacement, when the customer selects "credit", then credit increases by the meal price and the ledger reflects it.

## Related Policy Decisions

- **POL-18** **Replacement meal acceptance:** the customer has until 10:30 on the day to decline a replacement. No response counts as acceptance. A replacement is always diet-safe.
