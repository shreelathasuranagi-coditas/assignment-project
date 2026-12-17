# Dabba — Requirements Specification

Status: Draft v1 (Spec Driven Development, step 1 of 4: Requirements → Plan → Tasks → Implement)
Source: Discovery call transcript (`Transcript.pdf`) plus decisions agreed in the brainstorm.

## 1. Product Summary

Dabba connects **home cooks** (aunties, retired people) with **subscribers** (office workers, students, flatmates, families) who want home-style lunch every working day, on a **monthly prepaid** subscription. Riders collect meals from one or more kitchens and deliver them before lunch. The Dabba ops team monitors the day and fixes problems. Finance needs the books to tally to the rupee.

**The promise (on the poster):** a subscriber is guaranteed lunch every working day.
**The principle:** a customer pays only for what they actually get.

### 1.1 Transcript terms assumed to be transcription errors

| Transcript | Meant |
|---|---|
| home books | home cooks |
| permission (on every meal) | commission |
| launch | lunch |
| writers | riders |
| jane | Jain |
| energies | allergies |
| paws | pause |
| bare the cost | bear the cost |

## 2. Scope

### 2.1 Delivery shape
One React app with four role views (Customer, Cook, Rider, Ops/Finance), backed by a FastAPI + SQLModel + SQLite service. There is no real authentication: a mock role/user switcher is used. No hosting.

### 2.2 In scope: the vertical slice
Subscribe → skip/pause with cutoff → generate the day's orders within cook capacity → cook cancels → diet-aware auto-reassign → rider delivery with offline-queued status → ledger entries → ops exception feed.

### 2.3 Later (documented, not built in the slice)
Ratings and new-cook fairness ranking, referral rewards, steel box tracking and deposits, real payments, real OTP, push notifications, map routing.

### 2.4 Out of scope
Hosting and deployment, native mobile apps, real payment gateway integration.

## 3. Actors

| Actor | Needs |
|---|---|
| Customer | Find a cook nearby, subscribe, flexibly skip, pause or redirect, and get fair treatment when things go wrong. |
| Cook | Publish a weekly menu, set daily capacity and prices, never be pushed beyond capacity, and be paid weekly. |
| Rider | Pick up from multiple kitchens, deliver before lunch, and keep working with no network. |
| Ops (Rahul's team) | Learn about problems before the customer calls. |
| Finance | Books that tally every rupee: advances, refunds, payouts. |

## 4. Assumptions and Policy Decisions

These are final decisions. Some were made by the product owner in discovery. The client delegated the rest to us, and we chose the most feasible option for a one-hour build (see section 8).

| ID | Decision |
|---|---|
| POL-01 | **Scale:** design target is **50 cooks and 2,000 subscribers** (the transcript said both 15 and 50, so we take the larger figure). The rules do not depend on the number, because each **cook chooses their own daily capacity**. The demo seeds a small data set. |
| POL-02 | Cooks register themselves on the portal and set their own capacity per day and their own prices. |
| POL-03 | Orders are **prepaid**. A cook is paid the meal price for every meal that is delivered **or forfeited by a late skip**. |
| POL-04 | **Skip cutoff:** 20:00 IST on the day before delivery. Cooks go to market early, so the cutoff is evening, not morning. |
| POL-05 | **Early skip** (at or before cutoff): the customer chooses **a refund** or **an extra membership day**. |
| POL-06 | **Late skip** (after cutoff): **no cash refund and no extra membership day**. The meal is forfeited and the cook is still paid. |
| POL-07 | **Sickness exception:** Ops may waive the late-skip forfeit for a specific meal. It becomes an early-skip outcome and is recorded in the ledger and event log. |
| POL-08 | **Redirect** ("send to my other office") follows the same cutoff as a skip. The new address must be in a serviceable zone. Late redirects are rejected. |
| POL-09 | **Pause** is a date range. Each day in the range follows the skip rules individually. Days after the cutoff are forfeited. Days before the cutoff are early skips. |
| POL-10 | **Working days:** Monday–Friday, minus an Ops-managed holiday calendar. Holidays are not charged. |
| POL-11 | **Free trial:** one free trial meal per person. Eligibility is checked on phone number **and** normalised delivery address. A repeat on either is denied. |
| POL-12 | **Commission:** Dabba keeps a configurable percentage of each meal price, set to **15%** at launch. |
| POL-13 | **Cook price changes:** a price change applies only to **new subscriptions and renewals**. A prepaid month keeps the price it was bought at. |
| POL-14 | **Referral reward:** configurable value and trigger (default: both sides get ₹50 credit after the referee's first paid month). Reward is "later" in scope. |
| POL-15 | **Shared subscriptions:** one account may have 1 to N eaters. Each eater has their own diet and allergen profile. A meal must satisfy the **union** of all eaters' constraints. Portions count against the cook's capacity. |
| POL-16 | **Delivery window:** 12:00–13:00 IST. Cooks must have meals ready by 11:15. |
| POL-17 | **Weekly payouts:** each Monday–Sunday week closes and payouts are generated for the following Monday. |
| POL-18 | **Replacement meal acceptance:** the customer has until 10:30 on the day to decline a replacement. No response counts as acceptance. A replacement is always diet-safe. |
| POL-19 | **Time zone:** all times are IST. A **demo clock** controllable by Ops allows the cutoffs and the day's flow to be exercised in a short session. |

## 5. Functional Requirements

Requirement IDs are stable: the plan, tasks and tests reference them.

### 5.1 Cook onboarding and menu (CK)

- **CK-01** A cook can register with name, phone, address, serviceable zone, and kitchen details.
- **CK-02** A cook can publish a weekly menu: for each working day, a meal description, diet tags (veg, Jain / no onion-no garlic) and allergen tags (e.g. peanut), and a price.
- **CK-03** A cook can set their own **maximum meals per day**. The system must **never assign more meals to a cook than this number**, counting every portion.
- **CK-04** A cook can mark a day unavailable (sick, gas cylinder finished, festival) at any time. The system treats that as a cancellation (see 5.6).
- **CK-05** A cook can change future prices. Existing prepaid subscriptions are unaffected (POL-13).

**Acceptance criteria**
- Given a cook with capacity 10 and 10 assigned portions, when another meal would be assigned, then the assignment is refused and nothing is changed.
- Given a published price change, when an existing prepaid subscription is displayed, then it still shows the old price.

### 5.2 Discovery and subscription (SB)

- **SB-01** A customer can list cooks serving their zone, with menu, diet tags, allergen tags and price.
- **SB-02** A customer can set up an account with name, phone (mock OTP), address and **eater profiles** (diet, allergies).
- **SB-03** Cooks whose menu conflicts with any eater's allergen or diet must not be offered as a match.
- **SB-04** A customer can subscribe to a cook for a month. The payment up front covers the working days in the period at the cook's price (POL-13) and is posted to the ledger (5.9).
- **SB-05** A subscription can cover multiple eaters (POL-15).
- **SB-06** A new customer can claim one free trial meal. Eligibility follows POL-11. A repeat on phone or normalised address is rejected with a clear reason.

**Acceptance criteria**
- Given a customer with a peanut allergy, when they browse cooks, then no meal tagged with peanut is offered.
- Given phone P and address A already used for a trial, when a trial is requested with phone P and a different address, or with address A and a different phone, then the request is rejected.
- Given a month with 21 working days and a price of ₹100, when the subscription is purchased, then ₹2,100 is recorded as customer advance in the ledger.

### 5.3 Skip, pause and redirect (SK)

- **SK-01** A customer can skip a single day, pause a date range, or redirect a single day to another address.
- **SK-02** The system applies POL-04 to each affected day separately.
- **SK-03** For an early skip, the customer chooses **refund** or **extra membership day**. The choice is recorded and the ledger entries follow it.
- **SK-04** For a late skip, the meal is forfeited. There is no refund and no extra day. The cook is paid. The customer is told this **before** confirming.
- **SK-05** A redirect after the cutoff is rejected. A redirect to a non-serviceable zone is rejected.
- **SK-06** Ops can waive a late-skip forfeit (POL-07). The waived meal is treated as an early skip.

**Acceptance criteria**
- Given it is 19:59 the day before, when the customer skips tomorrow, then it is an early skip and the choice of refund or extra day is shown.
- Given it is 20:01 the day before, when the customer skips tomorrow, then the warning "forfeited, no refund" is shown, and on confirmation the meal is marked forfeited and the cook's payable still includes it.
- Given a pause of 5 days of which 2 are inside the cutoff, then 3 days are early skips and 2 are forfeited.

### 5.4 Daily order generation (OR)

- **OR-01** Each working day the system generates orders from active subscriptions, minus skips, pauses and holidays, using the redirected address where applicable.
- **OR-02** Orders must respect each cook's daily capacity (CK-03).
- **OR-03** Orders are grouped into rider batches by zone, and a rider may collect from multiple kitchens.
- **OR-04** Each order records the promised **ready-by** and **deliver-by** times (POL-16) as evidence for fault attribution (5.8).

### 5.5 Cook day-of operations (CD)

- **CD-01** A cook sees today's orders: meal, count, diet and allergen notes, and which pickup batch.
- **CD-02** A cook can mark each order **ready**. The system timestamps it.
- **CD-03** A cook can cancel the day or specific orders at any time before pickup.

### 5.6 Cook cancellation and replacement (RP)

- **RP-01** When a cook cancels, affected orders are automatically reassigned. The system searches for another cook who: serves the zone, has **spare capacity**, and **satisfies every eater's diet and allergen constraints**.
- **RP-02** The customer is offered the replacement as a **different meal** and may decline until the POL-18 deadline.
- **RP-03** If the customer declines, or no safe replacement exists, they choose **refund** or **credit** (account credit).
- **RP-04** The original cook receives no payment for a cancelled order. The replacement cook receives their own listed price. If that is higher than what the customer paid, Dabba absorbs the difference, and this is shown in the ledger.
- **RP-05** Ops sees every cancellation and every unresolved order in the exception feed.
- **RP-06** An unsafe replacement (allergen or diet conflict) must never be offered. This is a hard constraint, stronger than "guarantee".

**Acceptance criteria**
- Given cook A cancels with 6 orders and cook B has spare capacity 4 and cook C has 1, then only 4 and 1 can be moved. The remaining 1 goes to the refund-or-credit path.
- Given a Jain eater and a candidate cook whose meal contains onion, then that cook is never a candidate.
- Given a declined replacement, when the customer selects "credit", then credit increases by the meal price and the ledger reflects it.

### 5.7 Delivery and rider (DL)

- **DL-01** A rider sees their batch: pickups (per kitchen) and drops, in order.
- **DL-02** A rider marks **picked up** and **delivered**. Each event is timestamped.
- **DL-03** **Offline tolerance:** the rider app works with no network (e.g. an IT-park basement). Status updates are queued locally on the device with a client-generated unique ID and device timestamp, and show as **pending sync**. They sync automatically when the network returns. The server must be **idempotent**: replaying the same event does not duplicate it. The rider must always be able to see whether an update has been marked.
- **DL-04** **Handoff mode:** a rider can record **door/hand delivery** or **left at reception** (for offices that do not allow riders past reception).
- **DL-05** A rider can report a failed delivery with a reason.

**Acceptance criteria**
- Given the device is offline, when the rider marks 3 orders delivered, then they show "pending sync" and survive an app reload.
- Given connectivity returns, then all 3 sync once. When the same queue is sent again, then no duplicates appear.

### 5.8 Faults and compensation (FC)

- **FC-01** A customer can report an order as **late**, **wrong** or **missing**.
- **FC-02** **Fault attribution** is decided from the timestamps:
  - Kitchen ready time later than ready-by → **kitchen at fault**.
  - Ready on time but pickup or delivery later than the promise → **rider at fault**.
  - Cannot be determined or conflicting → **Dabba bears it**. The customer is never made to wait on a dispute.
- **FC-03** **Customer compensation:** late beyond 30 minutes → 25% of the meal price as credit. Wrong or missing → the customer chooses a full refund or credit.
- **FC-04** **Cost bearing:** a kitchen fault is deducted from that cook's next payout. A rider fault is borne by Dabba and recorded against the rider (riders are paid by Dabba). An undetermined fault is borne by Dabba.
- **FC-05** Every attribution shows the timestamps it was based on, so both parties can see why.

**Acceptance criteria**
- Given ready-by 11:15, ready at 11:40, and delivered inside the window, then a late report is attributed to the kitchen.
- Given ready at 11:05, delivered at 13:40, then it is attributed to the rider.
- Given the rider's events never synced, then it is "undetermined" and Dabba bears the cost.

### 5.9 Ledger, payouts and reconciliation (LG)

- **LG-01** All money is stored as **integer paise**. No floating point.
- **LG-02** The ledger is **append-only and double-entry**. Every transaction's debits equal its credits. Corrections are new reversing entries, never edits.
- **LG-03** Accounts include at least: customer advance (liability), customer credit (liability), cook payable, rider cost, Dabba commission revenue, refunds paid and platform absorbed costs.
- **LG-04** Every business event that moves money posts ledger entries: subscription payment, delivery, forfeit, refund, credit, replacement price difference, compensation, fault deduction, and payout.
- **LG-05** **Weekly payouts** are generated per cook (POL-17): meals delivered and forfeited, less commission, less fault deductions.
- **LG-06** A **reconciliation view** shows that total debits equal total credits, and that the money held in advance plus the movements equals the closing position. Any discrepancy is shown with the offending transaction.

**Acceptance criteria**
- Given any set of events, the sum of all debits equals the sum of all credits.
- Given a cook with 40 meals at ₹100 and 15% commission, the weekly payout is ₹3,400 before deductions.
- Given a refund is issued, the reconciliation still balances, and the original entries remain unchanged.

### 5.10 Ops monitoring (OP)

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

### 5.11 Event log (EV)

- **EV-01** Every state change (skip, cancel, reassign, ready, picked up, delivered, fault, waiver) is stored as an immutable event with actor and timestamp. This supports fault attribution, audit and the exceptions feed.

## 6. Non-Functional Requirements

- **NFR-01** Stack: React frontend; FastAPI + SQLModel + SQLite backend. No hosting; runs locally.
- **NFR-02** The API is described by an OpenAPI contract that the frontend types are generated from.
- **NFR-03** Role views use a mock user switcher with seeded data (a few cooks, customers, riders, and an Ops user).
- **NFR-04** The frontend uses polling for live data (ops feed, cook and rider views), not websockets.
- **NFR-05** All mutating endpoints that the rider app may replay are **idempotent**.
- **NFR-06** Capacity, ledger balance and allergen safety are enforced **on the server**. The UI is never the only guard.
- **NFR-07** Core business rules (cutoff, capacity, replacement, attribution, ledger) are covered by automated tests tied to the acceptance criteria above.
- **NFR-08** The whole build targets about one hour: keep each rule simple and explicit.

## 7. Seed Data for Demo
- 3–4 cooks in one or two zones with different capacities and diet/allergen tags (including one Jain-friendly and one with peanut).
- A handful of customers, including one with a peanut allergy, one Jain eater, and one shared (flatmates) subscription.
- 2 riders, 1 Ops/Finance user, and a small holiday calendar.

## 8. Decisions Delegated by the Client
The client gave us free rein over the points below. We decided each one for feasibility, and they are final unless the product owner changes them.

| Point | Decision | Reference |
|---|---|---|
| Launch scale | 50 cooks, 2,000 subscribers. Capacity is chosen by each cook. | POL-01 |
| Skip and redirect cutoff | 20:00 IST the evening before. | POL-04, POL-08 |
| Sickness waiver | Ops may waive a late-skip forfeit for one meal. | POL-07 |
| Compensation | Late over 30 minutes: 25% of meal price as credit. Wrong or missing: full refund or credit, customer's choice. | FC-03 |
| Commission | 15%, configurable. | POL-12 |
| Referral reward | ₹50 credit to each side, configurable. Built later. | POL-14 |
| Rider pay and rider fault | Dabba pays riders. A rider fault is borne by Dabba and recorded against the rider. | FC-04 |
| Delivery window and ready-by | 12:00–13:00 delivery. Meals ready by 11:15. | POL-16 |
| Pricing | Each cook sets their own price. Dabba sets only the commission. | POL-02, POL-12, POL-13 |
| Timeline | Build in about one hour as a vertical slice (section 2.2). | NFR-08 |
| Cut-off parts of the discovery call | Anything not covered is outside this scope. No further client input is needed. | Section 2 |

## 9. Traceability and Next Steps
Next: **plan.md** (data model, API contract, module boundaries), then **tasks.md** (small ordered tasks), then implementation and verification against the acceptance criteria in this document.
