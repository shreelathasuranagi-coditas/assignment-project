# Cook Day-of Operations

## Overview

This module covers what a cook sees and does on the day a meal is actually produced: viewing the day's generated orders, marking them ready for pickup, and cancelling the day or specific orders before pickup if something goes wrong. It is the cook-facing counterpart to the order-generation step (section 5.4) and feeds directly into the rider pickup/delivery flow (section 5.7), the cancellation/replacement flow (section 5.6), and fault attribution (section 5.8).

## Requirements

- **CD-01** A cook sees today's orders: meal, count, diet and allergen notes, and which pickup batch.
- **CD-02** A cook can mark each order **ready**. The system timestamps it.
- **CD-03** A cook can cancel the day or specific orders at any time before pickup.

## Acceptance Criteria

Section 5.5 of requirements.md does not contain an explicit "Acceptance criteria" sub-list for the CD requirements (unlike several neighboring sections, e.g. 5.1 CK, 5.2 SB, 5.3 SK, 5.6 RP, 5.7 DL, 5.8 FC, 5.9 LG, which each have one). No acceptance criteria for CD-01 through CD-03 are stated in the source document, so none are reproduced here.

## Related Policy Decisions

Section 5.5 itself does not inline-cite any POL-xx decision ID (unlike, for example, OR-04 in section 5.4, which cites POL-16 directly, or SK-02/SK-06, which cite POL-04/POL-07). The policy most directly relevant to this module's content is POL-16, since CD-02's "ready" timestamp is the cook-side event that is checked against the ready-by time it defines, and CD-03's cancellation deadline ("before pickup") sits against the same timeline:

- **POL-16** — **Delivery window:** 12:00–13:00 IST. Cooks must have meals ready by 11:15.

For additional context, the requirement that explicitly ties order records to this policy is OR-04 (section 5.4, Daily order generation): "Each order records the promised **ready-by** and **deliver-by** times (POL-16) as evidence for fault attribution (5.8)." This is the mechanism by which a CD-02 "ready" timestamp is later compared to the POL-16 ready-by time (11:15) in fault attribution (section 5.8, FC-02).
