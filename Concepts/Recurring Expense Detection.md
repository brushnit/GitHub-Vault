---
type: concept
aliases: []
tags:
  - concept
  - personal-finance
---

# Recurring Expense Detection

> [!note] General background
> This definition is general background. It is not taken from the project source.

Recurring expense detection finds payments that repeat at a regular interval. Examples are bills, subscriptions and debt payments. A system can then alert the user when one of these payments changes or exceeds a limit.

## Used in

- [[finance-app]]: planned only. The spec lists "Alert discrepency in recurrent expenses" as an analysis goal. The purpose section plans alerts for recurring expenses above a user limit. The spec parameters for recurring expenses are interval and type. Type is debt (remaining total, interest rate, minimum payment, dynamic targets) or expenses (amount, control and priority). No detection code exists.
