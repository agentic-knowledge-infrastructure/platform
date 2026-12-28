# Platform

A shared platform that turns the work of people and agents into knowledge that others can rely on.

**Status: design only.** This repository describes the platform and its open challenges. There is no
code yet.

## The idea

The platform maintains four levels as one system.

| Level | Example | What it must guarantee |
|---|---|---|
| Data | a delivery record, an agent trace | its source and time are known |
| Information | "P was short on May 3" | it matches the current source |
| Knowledge | "supplier S is often late" | its evidence is independent |
| Insights | "order from S two weeks early" | a contract limits what it controls |

When evidence fails, everything that rests only on it is withdrawn, and its actions are repaired.

One principle shapes the design: **models propose, and the commit path decides.** The commit path is
ordinary code and calls no model.

```mermaid
flowchart LR
  A[People and agents] -->|propose, act, report| C{{Commit path}}
  C -->|accept| P[(Data, information,<br/>knowledge, insights)]
  P -->|context| A
  E[Evidence fails] -->|retract| P
  P -->|repair the actions| A
```

## Interface

A harness connects through five calls.

| Call | What it does |
|---|---|
| `context(goal, limit)` | returns what is known within a token limit, with the contracts |
| `propose(item, support, contract)` | submits a lesson with its evidence |
| `act(action, insight)` | runs an action under a contract |
| `report(trace)` | returns the trace of a run |
| `retract(item, reason)` | declares an item wrong |

## An insight and its contract

The values are illustrative.

```
INSIGHT  order_P_early            LEVEL insights
CONTENT  order part P from supplier S two weeks early
SUPPORT  { S_late_2025, S_late_2026 }     -- deliveries
      OR { plant_A_report, plant_B_report }
CONTRACT
  actions  create_purchase_order(part = P)
  guard    supplier(P) = S
  budget   $20,000 per week, shared by all agents
  owner    procurement team
  after    report the order; if support falls, cancel it
VALIDATED  test on 41 past orders not steered by it
```

## Open challenges

| | Challenge | Question |
|---|---|---|
| C1 | Automated validation | Which check is enough for each commit? |
| C2 | Context assembly | What is the smallest context that is enough for the next action? |
| C3 | Agent coordination | Which running tasks serve the same need? |
| C4 | Semantic transactions | How does the commit condition hold across millions of items and many stores? |
| C5 | Integration and distillation | How do traces of one team become insights for another? |
| C6 | Adaptive materialization | What should be built before an agent asks for it? |

## First step

The prototype starts where a check is objective: loops over database engines. It needs three parts.

- [ ] Support sets: record what justifies each item
- [ ] Contracts: record what each insight may control
- [ ] Commit path: accept, reject, and retract

## How to contribute

Open an [issue](https://github.com/agentic-knowledge-infrastructure/platform/issues/new/choose) with a
challenge that you want to work on, a use case, or a counterexample.

First experiments are in [experiments](https://github.com/agentic-knowledge-infrastructure/experiments).

## License

Apache License 2.0.
