# Dabba — Spec Driven Development Assignment

Dabba connects **home cooks** with **subscribers** who want home-style lunch every working day on a monthly prepaid subscription. Riders collect meals from one or more kitchens and deliver them before lunch, Ops monitors the day and fixes problems, and Finance needs the books to tally to the rupee.

> **The promise:** a subscriber is guaranteed lunch every working day.
> **The principle:** a customer pays only for what they actually get.

This repository is the **documentation deliverable** for that product — the artefacts produced by walking a discovery transcript through Spec Driven Development. There is no application code here: the pipeline stops at the task breakdown.

```
Requirements ✔ → Specifications ✔ → Design ✔ → Plan ✔ → Tasks ✔ → Implement
```

## Repository layout

| Path | What it holds |
|---|---|
| [`requirements.md`](requirements.md) | The requirements specification — product summary, scope, actors, 19 policy decisions (POL-xx), functional requirements by module, and non-functional requirements (NFR-xx) |
| [`conversations/`](conversations) | Raw transcripts of the working sessions the artefacts came out of — the brainstorm, the specifications pass, the plan pass, and the task breakdown |
| [`specifications/`](specifications) | One folder per module, each with a `*-spec.md` and a `*-test-cases.md` |
| [`designs/`](designs) | The design pass — see [`designs/README.md`](designs/README.md) for its own index, traceability matrix and design-decision register |
| [`plans/`](plans) | The plan pass — one implementation plan per module; see [`plans/README.md`](plans/README.md) for the build order, the shared foundations and the rules each plan protects |
| [`tasks.md`](tasks.md) | The task breakdown — the shared foundations as step 0, then every plan’s build sequence as small ordered tasks, each carrying its artefact paths and requirement IDs |

## The eleven modules

Requirement IDs are stable and carry their module prefix through every layer, so `SK-04` names the same rule in the requirements, its spec, its test cases and its design.

| Module | Prefix |
|---|---|
| Cook onboarding and menu | CK |
| Discovery and subscription | SB |
| Skip, pause and redirect | SK |
| Daily order generation | OR |
| Cook day-of operations | CD |
| Cook cancellation and replacement | RP |
| Delivery and rider | DL |
| Faults and compensation | FC |
| Ledger, payouts and reconciliation | LG |
| Ops monitoring | OP |
| Event log | EV |

## Reading order

1. **[`requirements.md`](requirements.md)** — start here; everything downstream traces back to its IDs.
2. **[`specifications/<module>/`](specifications)** — the spec and test cases for whichever module you care about.
3. **[`designs/README.md`](designs/README.md)** — the five decisions everything else follows from, the requirement → design traceability table, and the twelve design decisions (DD-xx) the requirements were silent on.
4. **[`designs/architecture.md`](designs/architecture.md)**, **[`data-model.md`](designs/data-model.md)**, **[`api-contract.md`](designs/api-contract.md)** — the cross-cutting design.
5. **[`designs/ui/dabba-mock-screens.html`](designs/ui/dabba-mock-screens.html)** — twelve mock screens across the four role views; open it in a browser.
6. **[`plans/README.md`](plans/README.md)** — the build order and the shared foundations, then the plan for whichever module you are about to build.
7. **[`tasks.md`](tasks.md)** — the ordered tasks to implement, starting at step 0.

## Intended delivery shape

The design targets one React app with four role views (Customer, Cook, Rider, Ops/Finance) over a FastAPI + SQLModel + SQLite service, with a mock role switcher in place of real authentication and an Ops-controllable demo clock so a whole operating day can be exercised in a short session.

## Commit history

The repository is committed in the phases the work was done in — brainstorm and requirements, then specifications, then design, then plans, then tasks — so the history reads as the Spec Driven Development pipeline itself.
