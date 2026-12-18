# Module 5 — Walkthrough: Data Validation and Reproducibility

This module works on `transactions.csv`, a raw extract of card transactions. Copy it into your project's `data/raw/` (the command is in [datasets/README.md](../../datasets/README.md)).

Run §1–4 in your notebook, `notebooks/explore.ipynb` (Module 4 moved it there). The notebook runs from its own folder, so the data is at `../data/raw/transactions.csv`. §5–6 are `pytest` tests, which live in files under `tests/` and run from the terminal. §7 goes back to the notebook, with a small module in `src/`.

## 1. Look, then write inline asserts

Load the file and look at it before you analyze anything:

```python
import pandas as pd

df = pd.read_csv("../data/raw/transactions.csv")
df.head()
```

Two problems show up straight away. `date` is a US-format timestamp (`7/19/2014 0:00`), and `amount` is text (`$450.00 `), with a currency symbol, a trailing space, and parentheses for credits (`($45.10)`). Pandas can't compare or add text as numbers, so convert both columns first:

```python
df["date"] = pd.to_datetime(df["date"], format="%m/%d/%Y %H:%M")

s = df["amount"].str.strip()
is_neg = s.str.startswith("(")
vals = s.str.replace(r"[$,()]", "", regex=True).str.strip().astype(float)
df["amount"] = vals.mask(is_neg, -vals)
```

Blank dates become `NaT` ("not a time", the datetime version of a missing value). A date that is present but in a different format raises an error instead of being guessed at. That's what you want: don't pass `errors="coerce"` here, because it would quietly turn every unparseable date into `NaT` too, and you would never learn they existed.

Now write down what you *expect* about the data:

```python
assert len(df) > 0, "transactions file is empty"
assert {"date", "amount", "vendor"}.issubset(df.columns), \
    f"missing required columns; got {df.columns.tolist()}"
assert df["amount"].notna().all(), "amount column has nulls"
assert (df["amount"] >= 0).all(), "negative amounts not allowed"
```

The last assert fails, and it's supposed to. That's the point of writing your expectations down: the file has negative amounts, and now you know before any number reaches your manager. If any assertion fails, the code stops *immediately* with a clear message, which is far better than letting bad data flow silently into a final number.

But an assert stops at the *first* failure. You've learned there are negatives; you haven't learned whether anything else is wrong too.

## 2. Step up to a `pandera` schema

`assert` is fine for one-off checks. For real data, use a schema: it checks every rule and reports every failure at once.

```bash
uv add pandera
```

Start by writing the strict version, with every rule you'd like to be true:

```python
import pandera.pandas as pa
from pandera.typing import Series

class TransactionSchema(pa.DataFrameModel):
    date: Series[pa.DateTime]                 # every row has a date
    amount: Series[float] = pa.Field(ge=0)    # no negative amounts
    vendor: Series[str] = pa.Field(str_length={"min_value": 1})

try:
    TransactionSchema.validate(df, lazy=True)
except pa.errors.SchemaErrors as err:
    print(err.failure_cases.groupby(["column", "check"]).size())
```

`lazy=True` tells `pandera` to collect every failure instead of stopping at the first one. The report has two lines:

- **`date` / `not_nullable`: 222,881 rows.** Half the file has no date. Your asserts never checked this.
- **`amount` / `greater_than_or_equal_to(0)`: 14,518 rows.** These are the negatives the assert caught.

Each failure needs a decision, and the schema can't make it for you:

- **Negative amounts.** In card data, a negative is a credit: a refund or a reversal. If you're measuring spend net of refunds, they belong in the data, so drop the `ge=0` rule. If a negative would be impossible in your setting, keep the rule and go find out where they came from.
- **Missing dates.** A row with no date can't be put in a month, so a monthly analysis can't use it. Drop those rows *on purpose*, and record how many you dropped. Don't make `date` nullable instead: the schema would pass, and then half the data would silently fall out of every monthly total later.

Here are both decisions as code. The schema now describes the data you've *decided* to analyze:

```python
undated = df["date"].isna()
print(f"dropping {undated.sum():,} of {len(df):,} rows with no date")
df = df[~undated]

class TransactionSchema(pa.DataFrameModel):
    date: Series[pa.DateTime]     # still required: undated rows were dropped above, on purpose
    amount: Series[float]         # credits allowed: negatives are refunds
    vendor: Series[str] = pa.Field(str_length={"min_value": 1})

TransactionSchema.validate(df, lazy=True)
```

It passes, with 214,698 rows left. Both choices, and the 222,881 dropped rows, belong in your write-up's caveats (Module 7's `results.md`). If the data ever violates the schema, `pandera` reports exactly which row, which column, and which rule.

*Optional further reading: [pandera Quickstart](https://pandera.readthedocs.io/en/stable/) — the library's own reference for lightweight schema validation on pandas DataFrames.*

## 3. Set random seeds (everywhere)

If your analysis uses any randomness — sampling, train/test split, simulation — set the seed at the top of the script:

```python
import random
import numpy as np

random.seed(42)
np.random.seed(42)

np.random.rand(3)
```

Run the cell several times: you get the same three numbers every time. Comment out the two `seed` lines and run it again: the numbers change on every run. The same holds for a whole analysis. Run it twice, and the output should be identical bit-for-bit. If it isn't, you have unseeded randomness somewhere — find it.

*Optional further reading: [The Turing Way — Guide for Reproducible Research](https://the-turing-way.netlify.app/) — broad community guide on reproducibility; its Reproducible Research chapter is the entry point for the practices in this module.*

## 4. Sort before you aggregate

```python
df = df.sort_values(["date", "vendor"]).reset_index(drop=True)
```

Pandas' groupby and merge can produce different row orders on different runs. Sorting at known checkpoints makes your output deterministic.

## 5. Write your first `pytest` test

```bash
uv add --dev pytest
mkdir -p tests
touch tests/__init__.py tests/test_analysis.py
```

`tests/__init__.py` makes `tests` a package, so pytest puts the project root on the import path and `from src.analysis import …` works. Delete it and `uv run pytest` fails with `ModuleNotFoundError: No module named 'src'`.

The test imports `summary_stats` from `src/analysis.py`. If yours is still in `main.py`, move it now (Module 4 §2 shows how). The test also pins down what the function returns: one row per numeric column. If yours returns one row per statistic instead, which is what `df.agg(["mean", "median"])` does, transpose it:

```python
# src/analysis.py
def summary_stats(df):
    """Mean and median of each numeric column, one row per column."""
    return df.select_dtypes("number").agg(["mean", "median"]).T
```

In `tests/test_analysis.py`:

```python
import pandas as pd
from src.analysis import summary_stats   # written in Module 3, moved into src/ in Module 4

def test_summary_stats_returns_a_row_per_column():
    df = pd.DataFrame({"a": [1, 2, 3], "b": [4, 5, 6], "c": [7, 8, 9]})
    result = summary_stats(df)
    assert len(result) == 3
```

Three columns, not two, on purpose. With two, a function that returns one row per *statistic* (mean, median) would also have length 2 and pass for the wrong reason.

Run:

```bash
uv run pytest
```

Green dots = passing. If not, fix the function or the test.

*Optional further reading: [pytest — Get Started](https://docs.pytest.org/en/stable/getting-started.html) — pytest's own quickstart; the first ten minutes gets you most of the value.*

## 6. Snapshot test for analysis results

For larger analyses, snapshot the answer so a regression breaks the test loudly. This example assumes a `compute_monthly_totals(df)` function — if you don't have one yet, add a minimal version to `src/analysis.py` first:

```python
# src/analysis.py
def compute_monthly_totals(df):
    """Total `amount` per calendar month."""
    return (
        df.assign(month=df["date"].dt.to_period("M").astype(str))
          .groupby("month", as_index=False)["amount"].sum()
    )
```

Then create the fixtures directory and the test:

```bash
mkdir -p tests/fixtures
```

Write `tests/fixtures/sample_transactions.csv` by hand, a few rows with ISO dates and plain numbers:

```
date,amount,vendor
2014-07-03,120.00,OFFICE DEPOT
2014-07-19,-20.00,OFFICE DEPOT
2014-08-02,45.50,AMAZON.COM
```

Don't paste rows from `data/raw/transactions.csv`. `compute_monthly_totals` expects data that has already been cleaned the way §1 cleans it. Given a raw `$450.00 ` string in `amount`, `.sum()` would glue the text together instead of adding the numbers.

```python
# tests/test_monthly_totals_snapshot.py
import pandas as pd
from src.analysis import compute_monthly_totals

def test_monthly_totals_match_snapshot():
    df = pd.read_csv("tests/fixtures/sample_transactions.csv", parse_dates=["date"])
    result = compute_monthly_totals(df)
    expected = pd.read_csv("tests/fixtures/expected_monthly_totals.csv")
    pd.testing.assert_frame_equal(
        result.reset_index(drop=True),
        expected.reset_index(drop=True),
    )
```

Generate the expected file once by hand (after you've eyeballed the result and confirmed it's right), commit it, and any future change that breaks the answer will fail this test. (These fixtures live under `tests/fixtures/`, not `data/`, so the Module 4 `.gitignore` data rules don't touch them — `git add` commits them normally.)

> `assert_frame_equal` compares **dtypes**, not just values. Reading `expected` back from a CSV can change a column's dtype (an `Int64` or a `Period` column can come back as `int64`/`object`), so the test can fail on dtype even when the numbers match. If that happens, cast the columns to plain `str`/`float` before saving the snapshot, or pass `check_dtype=False`.

## 7. Keep a record of what each step did

A schema checks one table at one moment. But a dataset is built in steps (load, clean, drop, join), and when the final table is wrong, the question is which step made it wrong. So keep a record: after each step, write down how many rows there are, what identifies a row, which rows were dropped and why, and what's missing. Two things are always errors, whatever the data, so they stop the build instead of just being written down:

- **A row disappears without a reason.** Rows in, minus rows dropped for a stated reason, must equal rows out.
- **A key repeats, or a join adds rows it shouldn't.** If `vendor` is supposed to identify a row, two rows with the same vendor is a bug. If a join is supposed to attach one category to each transaction, a transaction that comes out twice is a bug.

Save this as `src/data_report.py`:

```python
"""A record of what each step of a data build did, written to a Markdown file."""
from pathlib import Path


class DataReport:
    def __init__(self):
        self.rows = []

    def step(self, name, df, key=None, rows_in=None, dropped=None):
        """Record one step. Stop if a row vanished without a reason, or if `key` repeats."""
        dropped = dropped or {}
        if rows_in is not None and rows_in - sum(dropped.values()) != len(df):
            raise ValueError(f"{name}: {rows_in:,} rows in, {sum(dropped.values()):,} dropped "
                             f"with a reason, but {len(df):,} rows out")
        if key is not None and df.duplicated(key).any():
            raise ValueError(f"{name}: {df.duplicated(key).sum():,} rows repeat a value of {key}")
        notes = [f"missing {c}: {n:,}" for c, n in df.isna().sum().items() if n]
        if key is None:
            notes.append(f"exact duplicate rows: {df.duplicated().sum():,}")
        self._add(name, len(df), ", ".join(key) if key else "no key",
                  "; ".join(f"{r}: {n:,}" for r, n in dropped.items()), "; ".join(notes))
        return df

    def merge(self, name, left, right, on, validate, how="left"):
        """Join, stopping if the join would add rows that `validate` rules out."""
        out = left.merge(right, on=on, how=how, validate=validate, indicator=True)
        n = out["_merge"].value_counts()
        self._add(name, len(out), f"join on {on}, {validate}", "",
                  f"matched: {n['both']:,}; left only: {n['left_only']:,}; right only: {n['right_only']:,}")
        return out.drop(columns="_merge")

    def _add(self, *cells):
        self.rows.append(" | ".join(str(c) if not isinstance(c, int) else f"{c:,}" for c in cells))

    def write(self, path="reports/data_report.md"):
        Path(path).parent.mkdir(parents=True, exist_ok=True)
        lines = ["# Data report", "", "| Step | Rows | One row is | Dropped | Notes |",
                 "|---|---:|---|---|---|"] + [f"| {r} |" for r in self.rows]
        Path(path).write_text("\n".join(lines) + "\n")
```

`validate` is pandas' own check on a join: `"many_to_one"` says each left row should match at most one right row, and pandas raises a `MergeError` if any would match more. `indicator=True` adds a column saying whether each row matched, which is where the matched and left-only counts come from.

Now redo §1–2's steps with a record, in your notebook. The notebook runs from `notebooks/`, so the report path goes up one level:

```python
import sys
sys.path.insert(0, "..")   # the notebook runs from notebooks/; this makes `src` importable
from src.data_report import DataReport

report = DataReport()
df = report.step("load", pd.read_csv("../data/raw/transactions.csv"))

# ... §1's conversion of date and amount, unchanged ...
report.step("parse date and amount", df)

rows_in = len(df)
undated = df["date"].isna()
df = df[~undated]
report.step("drop undated", df, rows_in=rows_in, dropped={"no date": int(undated.sum())})
```

Next, give each transaction a merchant category. `transactions_wcategory.csv` has one, so copy it into `data/raw/` too (same command as before, with the other file name) and build a vendor-to-category lookup from it:

```python
cats = pd.read_csv("../data/raw/transactions_wcategory.csv")
vendor_category = cats[["vendor", "category"]].drop_duplicates()
df = report.merge("add category", df, vendor_category, on="vendor", validate="many_to_one")
```

It stops with a `MergeError`: *Merge keys are not unique in right dataset*. Without `validate`, the same join runs without complaint and returns **228,652 rows from 214,698 transactions**. That's 13,954 transactions counted twice, because 277 vendors appear under two categories. Every total by category would have been wrong, and nothing would have said so.

The fix is a decision, like the ones in §2: which category does a vendor with two get? One defensible rule is its most frequent one. Write it in code, record the lookup as its own step with `vendor` as its key, so that the rule is checked to leave one row per vendor, and join again:

```python
vendor_category = (
    cats.dropna(subset=["category"])
        .groupby(["vendor", "category"]).size().reset_index(name="n")
        .sort_values(["vendor", "n", "category"], ascending=[True, False, True])
        .drop_duplicates("vendor")[["vendor", "category"]]
)
report.step("one category per vendor", vendor_category, key=["vendor"])
df = report.merge("add category", df, vendor_category, on="vendor", validate="many_to_one")
report.write("../reports/data_report.md")
```

Open `reports/data_report.md`:

| Step | Rows | One row is | Dropped | Notes |
|---|---:|---|---|---|
| load | 437,579 | no key |  | missing date: 222,881; exact duplicate rows: 47,784 |
| parse date and amount | 437,579 | no key |  | missing date: 222,881; exact duplicate rows: 47,784 |
| drop undated | 214,698 | no key | no date: 222,881 | exact duplicate rows: 10,305 |
| one category per vendor | 48,358 | vendor |  |  |
| add category | 214,698 | join on vendor, many_to_one |  | matched: 214,696; left only: 2; right only: 0 |

Read it the way you'd read anyone else's work. Two things in it deserve a sentence in your caveats:

- **"No key", and 10,305 exact duplicates.** Nothing in this file identifies a transaction: there's no transaction ID. So 10,305 dated rows are identical to another row in date, amount, and vendor. They may be two real purchases, or one purchase recorded twice; the data can't tell you which. Say what you assumed.
- **Two transactions with no category.** They belong to the two vendors whose only category is blank. Say what you did with them.

**Commit the report.** It holds counts, not transactions, so it's safe to commit, and it's what makes it useful: the next time you change a step, `git diff reports/` shows exactly which numbers moved. Module 8 and the optional Part 4 build the same habit up for much bigger datasets.

## You're done if…

- [ ] Every input dataset in your project is validated by `pandera` or `assert`.
- [ ] All randomness is seeded.
- [ ] You have a `tests/` directory with at least 3 passing tests.
- [ ] `uv run pytest` is green.
- [ ] `reports/data_report.md` records every step of your data build, with a reason for every dropped row, and it's committed.
