# Delivery and Rider

## Overview

The Delivery and Rider module supports the Rider actor, who needs to pick up from multiple kitchens, deliver before lunch, and keep working with no network. It covers how a rider views their batch of pickups and drops, records pickup and delivery events (including handoff mode and failed deliveries), and how the rider app tolerates offline conditions while staying idempotent with the server so that queued status updates can sync later without creating duplicates.

## Requirements

- **DL-01** A rider sees their batch: pickups (per kitchen) and drops, in order.
- **DL-02** A rider marks **picked up** and **delivered**. Each event is timestamped.
- **DL-03** **Offline tolerance:** the rider app works with no network (e.g. an IT-park basement). Status updates are queued locally on the device with a client-generated unique ID and device timestamp, and show as **pending sync**. They sync automatically when the network returns. The server must be **idempotent**: replaying the same event does not duplicate it. The rider must always be able to see whether an update has been marked.
- **DL-04** **Handoff mode:** a rider can record **door/hand delivery** or **left at reception** (for offices that do not allow riders past reception).
- **DL-05** A rider can report a failed delivery with a reason.

## Acceptance Criteria

- Given the device is offline, when the rider marks 3 orders delivered, then they show "pending sync" and survive an app reload.
- Given connectivity returns, then all 3 sync once. When the same queue is sent again, then no duplicates appear.

## Related Non-Functional Requirements

- **NFR-04** The frontend uses polling for live data (ops feed, cook and rider views), not websockets.
- **NFR-05** All mutating endpoints that the rider app may replay are **idempotent**.
