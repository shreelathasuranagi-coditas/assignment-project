# Ledger, Payouts and Reconciliation

## Overview

Finance needs books that tally every rupee: advances, refunds and payouts. This module is the accounting backbone of Dabba — it records every business event that moves money, pays cooks weekly, and gives Finance a reconciliation view that proves the books balance to the rupee at all times.

## Requirements

- **LG-01** All money is stored as **integer paise**. No floating point.
- **LG-02** The ledger is **append-only and double-entry**. Every transaction's debits equal its credits. Corrections are new reversing entries, never edits.
- **LG-03** Accounts include at least: customer advance (liability), customer credit (liability), cook payable, rider cost, Dabba commission revenue, refunds paid and platform absorbed costs.
- **LG-04** Every business event that moves money posts ledger entries: subscription payment, delivery, forfeit, refund, credit, replacement price difference, compensation, fault deduction, and payout.
- **LG-05** **Weekly payouts** are generated per cook (POL-17): meals delivered and forfeited, less commission, less fault deductions.
- **LG-06** A **reconciliation view** shows that total debits equal total credits, and that the money held in advance plus the movements equals the closing position. Any discrepancy is shown with the offending transaction.

## Acceptance Criteria

- Given any set of events, the sum of all debits equals the sum of all credits.
- Given a cook with 40 meals at ₹100 and 15% commission, the weekly payout is ₹3,400 before deductions.
- Given a refund is issued, the reconciliation still balances, and the original entries remain unchanged.

## Related Policy Decisions

- **POL-12** **Commission:** Dabba keeps a configurable percentage of each meal price, set to **15%** at launch.
- **POL-17** **Weekly payouts:** each Monday–Sunday week closes and payouts are generated for the following Monday.
