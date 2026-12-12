---
type: project
group: Personal Finance
status: prototype
stack:
  - Python
  - marimo
  - pandas
  - ofxtools
  - RapidFuzz
  - Altair
aliases:
  - OFX balance and spending notebook
tags:
  - project/personal-finance
  - tech/python
  - tech/marimo
  - tech/pandas
  - tech/ofxtools
  - tech/rapidfuzz
  - tech/altair
source: PERSONAL_FINANCE_README
---

# fiduciary

> [!abstract] Summary
> `fiduciary` is a working prototype. It reads bank exports in [[OFX]] format. It shows balance over time, income and spending, and spending per category. It runs as a [[Marimo Notebook]] with a labeling panel for payees.

> [!success] Implemented
> Implemented means the code runs today. Everything on this page describes running code, unless a callout says otherwise.

## Lineage and related

- [[Personal Finance Hub]]: hub for the personal finance group.
- [[finance-app]]: planned rewrite. It starts from an older copy of the OFX code of this project.
- `fiduciary` came first. Grow this prototype first, then move it into [[finance-app]].

## Purpose

`fiduciary` answers three questions from bank exports:

1. What is the total balance over time, across all accounts?
2. How much money comes in and goes out per day, week or month?
3. Which categories take the most spending?

## Architecture

```mermaid
flowchart LR
    OFX[OFX files] --> Load["_load in fiduciary_utils.py"]
    Labels[(merchant_labels.json)] <--> Cat[normalize and categorize]
    Cat --> Load
    Load --> Bal[get_balance_timeseries]
    Load --> Flow[get_transactions_timeseries]
    Load --> Tx[get_transactions]
    Bal --> NB["fiduciary.py marimo notebook"]
    Flow --> NB
    Tx --> NB
    NB -->|labeling panel| Cat
```

The data layer (`fiduciary_utils.py`) has no UI code. The notebook layer (`fiduciary.py`) holds the charts and the labeling panel.

## Data flow

All three public functions call the private loader `_load`.

```mermaid
flowchart TD
    P[Parse each OFX file with ofxtools] --> S["Keep statements with ledgerbal and transactions"]
    S --> K["Account key: bankid:acctid:brokerid:accttype"]
    K --> D["De-duplicate on (account, FITID)"]
    D --> B[Keep newest ledger balance per account]
    B --> T["_days: tz-naive midnight dates"]
    T --> X["_transfers: flag transfer pairs"]
    X --> C["categorize: label, fuzzy, Uncategorized, Transfer"]
    C --> R["Return (DataFrame, balance Series)"]
```

### Parsing and de-duplication

Source: `fiduciary/fiduciary_utils.py`, function `_load` (trimmed).

```python
def _load(filepath: OFXPaths, timezone: str, naive_timezone: str):
    """Parse OFX files into (transactions DataFrame, latest ledger balance per account)."""
    paths = [filepath] if isinstance(filepath, (str, Path)) else filepath
    txs: dict = {}       # (account, transaction id) -> row; later files win
    balances: dict = {}  # account -> (as-of datetime, ledger balance)

    for path in paths:
        tree = OFXTree()
        tree.parse(str(path))  # raises FileNotFoundError / ParseError itself
        statements = tree.convert().statements
        ...
        for stmt in statements:
            # Only bank / credit-card statements carry LEDGERBAL and STMTTRN records;
            # investment statements have neither.
            if not hasattr(stmt, "ledgerbal") or not stmt.transactions:
                continue
            ...
            for tx in stmt.transactions:
                name, memo = getattr(tx, "name", None), getattr(tx, "memo", None)
                # FITID is unique per account; fall back to content when absent.
                tid = tx.fitid or (tx.dtposted, tx.trnamt, name, memo)
                txs[account, tid] = {
```

### DataFrame and Series shapes

Source: `fiduciary/fiduciary_utils.py`, function `_load` (trimmed).

```python
                txs[account, tid] = {
                    "date": tx.dtposted,
                    "amount": float(tx.trnamt),
                    "account": account,
                    "fitid": tx.fitid,
                    "name": name,
                    "memo": memo,
                    "trntype": tx.trntype,
                }
...
    df = pd.DataFrame(txs.values())
    df["date"] = _days(df["date"], timezone, naive_timezone)
    df["transfer"] = _transfers(df)
    df["category"] = (
        df["name"].fillna(df["memo"]).fillna("").map(categorize)
        .fillna("Uncategorized")
        .mask(df["transfer"], "Transfer")
    )
    balance = pd.Series({a: b for a, (_, b) in balances.items()}, dtype=float)
    return df, balance
```

| Object | Shape |
|---|---|
| Transaction DataFrame | Columns `date`, `amount`, `account`, `fitid`, `name`, `memo`, `trntype`, `transfer`, `category`. |
| Balance Series | Index is the account key. Value is the latest ledger balance (float). |
| `get_balance_timeseries` | `pd.Series` named `balance`. One value per day. |
| `get_transactions_timeseries` | `pd.Series` of daily sums. One value per day. |
| `get_transactions` | `pd.DataFrame` sorted by `date`. Same columns as above. |

All three public functions accept optional `start` and `end`. They raise `ValueError` when the range has no data.

### Public function signatures

Source: `fiduciary/fiduciary_utils.py`.

```python
TransactionType = Literal["net", "debit", "credit"]
OFXPaths = str | Path | list[str | Path] | tuple[str | Path, ...]
...
def get_transactions_timeseries(
    filepath: OFXPaths,
    start: str | None = None,
    end: str | None = None,
    transaction_type: TransactionType = "net",
    include_transfers: bool = False,
    timezone: str = "UTC",
    naive_timezone: str = "UTC",
) -> pd.Series:
```

## Balance reconstruction

The [[OFX]] file gives one ledger balance at one date. The code rebuilds the history backwards from it. It drops accounts without a ledger balance.

Source: `fiduciary/fiduciary_utils.py`, function `get_balance_timeseries` (trimmed).

```python
    # One column per account, one row per day with activity.
    daily = (
        df.groupby(["account", "date"])["amount"].sum().unstack("account", fill_value=0.0)
    )
    daily = daily.loc[:, daily.columns.isin(balances.index)]
    ...
    # Fill idle days with 0 movement so a cumulative sum carries balances forward.
    daily = daily.asfreq("D", fill_value=0.0)

    # balance(day) = opening + cumulative movement, where opening = latest - total movement.
    opening = balances.loc[daily.columns] - daily.sum()
    total = (daily.cumsum() + opening).sum(axis=1).rename("balance")
```

## Transfer detection

A transfer is a debit and a credit with the same amount in cents. The two rows are in different accounts and at most 3 days apart. The closest pairs win. Transfers are out of the flow series by default and out of the spending-by-category chart.

Source: `fiduciary/fiduciary_utils.py`, function `_transfers`.

```python
def _transfers(df: pd.DataFrame, days: int = 3) -> pd.Series:
    """Flag equal-amount debit/credit pairs across different accounts within `days`."""
    cents = (df["amount"].abs() * 100).round().astype(int)
    d = df[df["amount"] < 0].assign(cents=cents).reset_index(names="d")
    c = df[df["amount"] > 0].assign(cents=cents).reset_index(names="c")
    m = d.merge(c, on="cents", suffixes=("_d", "_c"))
    m = m[m["account_d"] != m["account_c"]]
    m = m.assign(gap=(m["date_d"] - m["date_c"]).abs())
    m = m[m["gap"] <= pd.Timedelta(days=days)]
    m = m.sort_values("gap").drop_duplicates("d").drop_duplicates("c")  # closest pairs win
    return df.index.isin(m["d"]) | df.index.isin(m["c"])
```

## Categorization

`normalize` builds a key from the payee text. `categorize` looks up the key. If no exact match exists, it runs a fuzzy match with a score cutoff of 85. See [[Fuzzy Merchant Matching]]. The notebook labeling panel calls `save_label`. It writes the JSON file and clears the cache.

Source: `fiduciary/fiduciary_utils.py`.

```python
LABEL_FILE = Path("merchant_labels.json")
labels = json.loads(LABEL_FILE.read_text()) if LABEL_FILE.exists() else {}


def normalize(payee: str) -> str:
    s = payee.lower()
    s = re.sub(r"[#*].*|\d+", " ", s)  # drop store #s, IDs, trailing junk
    s = re.sub(r"\b(pos|debit|ach|purchase|online)\b", " ", s)
    return re.sub(r"\s+", " ", s).strip()


@lru_cache(maxsize=None)
def categorize(payee: str) -> str | None:
    key = normalize(payee)
    if key in labels:
        return labels[key]
    hit = process.extractOne(key, labels.keys(), scorer=fuzz.token_set_ratio, score_cutoff=85)
    return labels[hit[0]] if hit else None


def save_label(payee: str, category: str):
    labels[normalize(payee)] = category
    LABEL_FILE.write_text(json.dumps(labels, indent=2))
    categorize.cache_clear()
```

Label file structure (fake keys):

```json
{
  "merchant_a": "CategoryX",
  "merchant_b": "CategoryY"
}
```

Normalization example with generic text: `ACH PURCHASE Example Store #1234` becomes `example store`.

## Notebook (fiduciary.py)

The notebook is a [[Marimo Notebook]].

Source: `fiduciary/fiduciary.py`, first cell (trimmed, values replaced).

```python
    from fiduciary_utils import get_balance_timeseries, get_transactions_timeseries

    paths = [
        ...
    ]
    tz = "<IANA time zone>"

    balance = get_balance_timeseries(paths, timezone=tz)
    ...
    "income": get_transactions_timeseries(paths, transaction_type="credit", timezone=tz),
    "spending": get_transactions_timeseries(paths, transaction_type="debit", timezone=tz),
```

| View | Content |
|---|---|
| Balance and flow | Line chart of total balance above a bar chart of income and spending. A dropdown groups bars by day, week or month. A brush on the line sets the bar date range. |
| Category and table | Bar chart of spending per category. Paged table of all transactions. |
| Labeling panel | Lists uncategorized payees by normalized key, with count and total. Select rows, type a category, save. A marimo state value reruns the cell. |

## Key modules

| File | Role |
|---|---|
| `fiduciary/fiduciary_utils.py` | OFX loading, de-duplication, transfers, categorization, time series. |
| `fiduciary/fiduciary.py` | marimo notebook. Charts, table and labeling panel. |
| `fiduciary/merchant_labels.json` | Map of normalized payee text to category. |
| `fiduciary/requirements.txt` | Pinned dependencies. |

## Design decisions

| Decision | Reason |
|---|---|
| Notebook prototype. | marimo cells rerun on state change. This suits the labeling loop. |
| Data layer separate from UI. | The three functions return pandas objects. A later app can reuse them. |
| Local files only. | Input is a manual OFX export. No bank API or credentials. |
| Balance from one anchor. | The newest ledger balance is the anchor. No full statement history is needed. |
| Idempotent loading. | Keys on FITID prevent double counts in overlapping exports. |
| Label file is user data. | Plain JSON. It is in `.gitignore`. |
| Exact match first, fuzzy second. | Exact is cheap and certain. Fuzzy covers small text changes. |
| Categorize by name, label by name plus memo. | `categorize` uses memo only when name is empty. The labeling panel groups by name plus memo. |
| Paths and timezone set in the notebook. | The label file path is relative to the working directory. |

## Setup and run

> [!bug] Known defect
> `fiduciary/requirements.txt` is UTF-16 encoded. Convert it to UTF-8 if your tool fails to read it.

```bash
cd fiduciary
python -m venv .venv
pip install -r requirements.txt
marimo edit fiduciary.py     # edit mode
marimo run fiduciary.py      # app mode
```

Edit the `paths` list and `tz` in the first notebook cell. Start the notebook from inside the `fiduciary` folder.

> [!success] Lessons learned
> - OFX gives one balance and many transactions. Anchor on the balance and walk backwards.
> - Overlapping exports are normal. De-duplicate by FITID from the start.
> - Transfers between your own accounts distort income and spending. Remove them before you chart.
> - Raw payee text is noisy. Normalize it before you match it.
> - Keep data code free of UI code.
> - The `finance-app` OFX draft is older than the `fiduciary` data layer. Grow the working prototype first, then move it.

## Concepts

- [[OFX]]
- [[Fuzzy Merchant Matching]]
- [[Marimo Notebook]]
