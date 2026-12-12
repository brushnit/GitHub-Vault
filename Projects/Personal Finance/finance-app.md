---
type: project
group: Personal Finance
status: stub
stack:
  - Python
aliases:
  - Planned personal budget app
tags:
  - project/personal-finance
  - tech/python
source: PERSONAL_FINANCE_README
---

# finance-app

> [!abstract] Summary
> `finance-app` is the planned rewrite of [[fiduciary]]. It is mostly empty. Only a pseudo-code spec and an early copy of the [[OFX]] code exist. No dependencies are declared.

> [!note] Planned only
> Planned means only the spec describes it. Implemented means the code runs today. Almost nothing in this project is implemented.

## Lineage and related

- [[Personal Finance Hub]]: hub for the personal finance group.
- [[fiduciary]]: the working prototype. It came first. `finance-app` is the planned next step.

## Purpose

`finance-app` plans to add alerts for recurring expenses above a user limit, balance forecasts, and suggestions that keep the forecast in a desired range. See [[Recurring Expense Detection]].

## Architecture

> [!note] Planned only
> None of this exists in code yet.

```mermaid
flowchart LR
    Login[Username and password] --> Store[(Encrypted local history)]
    Upload[OFX upload or manual cash entry] --> Store
    Store --> Agg[Aggregate per account and total]
    Params[User parameters and config] --> Fc[Forecast]
    Agg --> Fc
    Ext["External data: weather, inflation"] --> Fc
    Fc --> Viz[Visualizations]
    Fc --> Alerts[Alerts and suggestions]
```

## Current status

Layout: `finance_app/ofx/ofx.py`, `finance_app/user/user.py`, `finance_app/main.py`, `tests/` (empty). `README.md`, `pyproject.toml` and `LICENSE` are empty. `finance-app` has nothing to run yet.

### Existing draft: OFX module

The draft is an older version of the [[fiduciary]] [[OFX]] code. It has no category logic and no transfer detection.

> [!bug] Known defect
> The draft returns `TimeSeries` but imports neither `TimeSeries` nor `pd`.

Source: `finance-app/finance_app/ofx/ofx.py` (trimmed).

```python
from decimal import Decimal
from pathlib import Path
from typing import Literal
from ofxtools.Parser import OFXTree

TransactionType = Literal["net", "debit", "credit"]
...
def _account_key(stmt):
    a = stmt.account
    return (
        getattr(a, "bankid", None),
        getattr(a, "acctid", None),
        getattr(a, "brokerid", None),
        getattr(a, "accttype", None),
    )
...
def get_balance_timeseries(
...
) -> TimeSeries:
...
    return TimeSeries.from_series(df.rename("balance"))
```

### Existing draft: user class and entry stub

> [!bug] Known defect
> `user.py` uses `database` and `aggregate`. Neither is defined. `main.py` calls `finance_app.main.main()`, which does not exist.

Source: `finance-app/finance_app/user/user.py` (trimmed).

```python
class MetaUser:
    def __call__(cls,username):
        ...
        theUser = database.get(username) # your custom code to get the object from the db goes here

        if not theUser:
            theUser = type.__call__(cls,username) # create a new one

        return theUser

class User():
    __metaclass__ = MetaUser

    def __init__(self, username, account_paths, ):
        self.username = username
        self.account_paths = account_paths

    def get_balance(self):
        return aggregate(self.account_paths) 
```

Source: `finance-app/finance_app/main.py`.

```python
if __name__ == '__main__':
    import finance_app.main
    raise SystemExit(finance_app.main.main())
```

## Key modules

| File | Role |
|---|---|
| `finance-app/psuedo.txt` | Pseudo-code spec. |
| `finance-app/finance_app/ofx/ofx.py` | Early OFX draft. Not runnable. |
| `finance-app/finance_app/user/user.py` | User class sketch. Not runnable. |
| `finance-app/finance_app/main.py` | Entry stub. |

## Planned: spec outline

> [!note] Planned only
> Nothing here is built.

Source: `finance-app/psuedo.txt` (trimmed).

```text
Goal: make an app to ingest multiple .ofx and user information, alongside user defined parameters, to perform personal budget analysis.

Analysis:
- Alert discrepency in recurrent expenses ...
- Forecast account standing
- Suggest account behavior changes, ...

* Parameters
    Expenses
    > Recurring
        - interval
        - type
            + debt
                - remaining total
                - interest rate
                - minimum payment
                - dynamic targets (x causes y interest rate)
            + expenses
                - amount
                - control (& priority)
    > Variable
        - priority (required/discretionary)
        - external dependency (e.g. price of gas, weather, electricity rates, etc.)
    > Non-recurring
        - cost
        - timeframe
        - priority
        - conditionals
```

Source: `finance-app/psuedo.txt`, implementation list (trimmed).

```text
Implementation:
- Enter usename & password
- IF user exists, retrieve encrypted account details from local save
- User can upload new .ofx which, if for same account just newer revision ..., concatenates to stored account history
- User parameters/config are loaded, as well as previous forecast ...
- User account balance is shown per account; and in aggregate ...
- Machine generated (but user overridable) localization, e.g. time zone, weather API, currency, inflation, etc. 
- Do markov or other suitable financial forecasting methods 
- Generate visualizations
- USer inputs for physical/cash transactions, updating config 
```

## Setup and run

`finance-app` has nothing to run yet. See [[fiduciary]] for the runnable prototype.

> [!success] Lessons learned
> - The `finance-app` OFX draft is older than the [[fiduciary]] data layer. Grow the working prototype first, then move it.

## Concepts

- [[OFX]]
- [[Recurring Expense Detection]]
