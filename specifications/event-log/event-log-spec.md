# Event Log

## Overview

The Event Log is Dabba's immutable record of state changes across the system. It captures who did what and when for key lifecycle events (skips, cancellations, reassignments, readiness, pickup, delivery, faults, waivers), and underpins fault attribution, audit, and the Ops exceptions feed.

## Requirements

### 5.11 Event log (EV)

- **EV-01** Every state change (skip, cancel, reassign, ready, picked up, delivered, fault, waiver) is stored as an immutable event with actor and timestamp. This supports fault attribution, audit and the exceptions feed.

## Acceptance Criteria

Section 5.11 of requirements.md does not contain an explicit "Acceptance criteria" sub-list (unlike several other Functional Requirements sections, e.g. 5.1, 5.2, 5.3, 5.6, 5.7, 5.8, 5.9). No acceptance criteria are stated in the source document for the Event Log module.

## Related Requirements

- **POL-07 (section 4, Assumptions and Policy Decisions)** — Sickness exception: when Ops waives a late-skip forfeit for a specific meal, it becomes an early-skip outcome and "is recorded in the ledger and event log," directly invoking this module.
- **5.7 Delivery and rider (DL)** — DL-02 requires that a rider's "picked up" and "delivered" actions are each timestamped events. DL-03 (offline tolerance) requires status updates to be queued locally with a client-generated unique ID and device timestamp, synced automatically, and processed idempotently by the server so that "replaying the same event does not duplicate it" — consistent with EV-01's requirement that state changes be stored as immutable events.
- **5.8 Faults and compensation (FC)** — FC-02 (fault attribution) is decided from timestamps (kitchen ready time vs. ready-by; pickup/delivery time vs. promise). FC-05 requires that "every attribution shows the timestamps it was based on, so both parties can see why" — this is the audit/fault-attribution use of the event log that EV-01 calls out.
- **5.10 Ops monitoring (OP)** — OP-01 describes a live "exceptions feed" covering cases such as cook cancelled, delivery overdue, failed delivery, customer-reported fault, and rider events pending sync for too long. This feed is one of the stated purposes of the event log in EV-01. OP-02 further requires each exception to be acknowledgeable and resolvable, implying tracked state that an event record would support.
- **Section 6, Non-Functional Requirements** — NFR-05 requires that "all mutating endpoints that the rider app may replay are idempotent," which aligns with the immutability/no-duplication intent of EV-01 and DL-03. NFR-07 requires that core business rules (including attribution) are covered by automated tests tied to the acceptance criteria in the document.
