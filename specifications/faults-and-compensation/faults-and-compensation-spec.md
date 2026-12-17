# Faults and Compensation

## Overview

The Faults and Compensation module (FC) handles what happens when a delivered meal goes wrong for a customer — late, wrong, or missing. It determines who is at fault (kitchen, rider, or undetermined/Dabba) from recorded timestamps, decides the compensation owed to the customer, and decides who bears the cost, so that disputes are resolved quickly and consistently without making the customer wait.

## Requirements

- **FC-01** A customer can report an order as **late**, **wrong** or **missing**.
- **FC-02** **Fault attribution** is decided from the timestamps:
  - Kitchen ready time later than ready-by → **kitchen at fault**.
  - Ready on time but pickup or delivery later than the promise → **rider at fault**.
  - Cannot be determined or conflicting → **Dabba bears it**. The customer is never made to wait on a dispute.
- **FC-03** **Customer compensation:** late beyond 30 minutes → 25% of the meal price as credit. Wrong or missing → the customer chooses a full refund or credit.
- **FC-04** **Cost bearing:** a kitchen fault is deducted from that cook's next payout. A rider fault is borne by Dabba and recorded against the rider (riders are paid by Dabba). An undetermined fault is borne by Dabba.
- **FC-05** Every attribution shows the timestamps it was based on, so both parties can see why.

## Acceptance Criteria

- Given ready-by 11:15, ready at 11:40, and delivered inside the window, then a late report is attributed to the kitchen.
- Given ready at 11:05, delivered at 13:40, then it is attributed to the rider.
- Given the rider's events never synced, then it is "undetermined" and Dabba bears the cost.

## Related Policy Decisions

- **POL-16** **Delivery window:** 12:00–13:00 IST. Cooks must have meals ready by 11:15.

### Compensation (Section 8 — Decisions Delegated by the Client)

| Point | Decision | Reference |
|---|---|---|
| Compensation | Late over 30 minutes: 25% of meal price as credit. Wrong or missing: full refund or credit, customer's choice. | FC-03 |
| Rider pay and rider fault | Dabba pays riders. A rider fault is borne by Dabba and recorded against the rider. | FC-04 |
| Delivery window and ready-by | 12:00–13:00 delivery. Meals ready by 11:15. | POL-16 |
