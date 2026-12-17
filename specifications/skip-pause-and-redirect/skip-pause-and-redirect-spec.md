# Skip, Pause and Redirect

## Overview

This module lets a **Customer** flexibly change what happens to a day's meal — skip it, pause a range of days, or redirect it to another address — and have the outcome depend on whether the change is made before or after the daily cutoff. Per section 3 (Actors), the Customer's needs include to "flexibly skip, pause or redirect, and get fair treatment when things go wrong," while **Ops** needs to "learn about problems before the customer calls," which includes being able to waive a forfeit for a customer who reports sickness. The Skip, Pause and Redirect module (requirement prefix SK) covers skipping a single day, pausing a date range, redirecting a single day's delivery, applying the cutoff rule per affected day, recording the customer's choice on an early skip, warning and forfeiting on a late skip, rejecting invalid redirects, and allowing Ops to waive a late-skip forfeit for sickness.

## Requirements

- **SK-01** A customer can skip a single day, pause a date range, or redirect a single day to another address.
- **SK-02** The system applies POL-04 to each affected day separately.
- **SK-03** For an early skip, the customer chooses **refund** or **extra membership day**. The choice is recorded and the ledger entries follow it.
- **SK-04** For a late skip, the meal is forfeited. There is no refund and no extra day. The cook is paid. The customer is told this **before** confirming.
- **SK-05** A redirect after the cutoff is rejected. A redirect to a non-serviceable zone is rejected.
- **SK-06** Ops can waive a late-skip forfeit (POL-07). The waived meal is treated as an early skip.

## Acceptance Criteria

- Given it is 19:59 the day before, when the customer skips tomorrow, then it is an early skip and the choice of refund or extra day is shown.
- Given it is 20:01 the day before, when the customer skips tomorrow, then the warning "forfeited, no refund" is shown, and on confirmation the meal is marked forfeited and the cook's payable still includes it.
- Given a pause of 5 days of which 2 are inside the cutoff, then 3 days are early skips and 2 are forfeited.

## Related Policy Decisions

- **POL-04** **Skip cutoff:** 20:00 IST on the day before delivery. Cooks go to market early, so the cutoff is evening, not morning.
- **POL-07** **Sickness exception:** Ops may waive the late-skip forfeit for a specific meal. It becomes an early-skip outcome and is recorded in the ledger and event log.
- **POL-08** **Redirect** ("send to my other office") follows the same cutoff as a skip. The new address must be in a serviceable zone. Late redirects are rejected.
- **POL-09** **Pause** is a date range. Each day in the range follows the skip rules individually. Days after the cutoff are forfeited. Days before the cutoff are early skips.
