---
type: hub
group: Personal Finance
tags:
  - hub
  - project/personal-finance
---

# Personal Finance Hub

> [!abstract] Summary
> This group has two projects. [[fiduciary]] is a working prototype that reads bank exports. [[finance-app]] is a planned rewrite and is mostly empty. Back to [[GitHub Projects Index]].

> [!note] Implemented versus planned
> Implemented means the code runs today. Planned means only the spec describes it.

## Lineage

```mermaid
flowchart LR
    fiduciary["fiduciary (prototype)"] -->|OFX code copied early| finance-app["finance-app (planned rewrite)"]
```

`fiduciary` came first. `finance-app` is the planned next step. Only a pseudo-code spec and an early copy of the OFX code exist in it.

## Projects

| Project | Status | Purpose | Stack |
|---|---|---|---|
| [[fiduciary]] | Working prototype. | Balance over time, income and spending, and spending per category from bank exports. | Python, marimo, pandas, ofxtools, RapidFuzz, Altair |
| [[finance-app]] | Planned rewrite. Mostly empty. | Alerts for recurring expenses, balance forecasts and suggestions. | Python (no dependencies declared) |

## Shared concepts

- [[OFX]]
- [[Recurring Expense Detection]]
- [[Fuzzy Merchant Matching]]
- [[Marimo Notebook]]

## Reading order

1. [[fiduciary]]: read the running prototype first.
2. [[finance-app]]: read the plan and the early draft second.
3. [[OFX]]: read the input format.
4. [[Fuzzy Merchant Matching]]: read how payees get categories.
5. [[Marimo Notebook]]: read how the prototype runs.
6. [[Recurring Expense Detection]]: read the planned alert feature.
