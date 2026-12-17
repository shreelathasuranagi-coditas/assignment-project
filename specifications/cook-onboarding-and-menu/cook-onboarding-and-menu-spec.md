# Cook Onboarding and Menu

## Overview

The Cook is one of Dabba's five actors, and per section 3 of the requirements, a Cook needs to: publish a weekly menu, set daily capacity and prices, never be pushed beyond capacity, and be paid weekly. This module (requirement prefix CK, section 5.1) covers the onboarding and menu-management functionality that lets a cook register on the platform, publish their weekly menu with diet and allergen information, declare their own daily meal capacity, mark themselves unavailable, and change their prices going forward without disturbing customers who have already paid for the month.

## Requirements

- **CK-01** A cook can register with name, phone, address, serviceable zone, and kitchen details.
- **CK-02** A cook can publish a weekly menu: for each working day, a meal description, diet tags (veg, Jain / no onion-no garlic) and allergen tags (e.g. peanut), and a price.
- **CK-03** A cook can set their own **maximum meals per day**. The system must **never assign more meals to a cook than this number**, counting every portion.
- **CK-04** A cook can mark a day unavailable (sick, gas cylinder finished, festival) at any time. The system treats that as a cancellation (see 5.6).
- **CK-05** A cook can change future prices. Existing prepaid subscriptions are unaffected (POL-13).

## Acceptance Criteria

- Given a cook with capacity 10 and 10 assigned portions, when another meal would be assigned, then the assignment is refused and nothing is changed.
- Given a published price change, when an existing prepaid subscription is displayed, then it still shows the old price.

## Related Policy Decisions

- **POL-13** — **Cook price changes:** a price change applies only to **new subscriptions and renewals**. A prepaid month keeps the price it was bought at.

## Related Seed Data

From section 7 (Seed Data for Demo):

- 3–4 cooks in one or two zones with different capacities and diet/allergen tags (including one Jain-friendly and one with peanut).
