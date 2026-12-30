# Design

Status: draft. Nothing here is built yet; this is the plan the first code will follow.

## Goals

1. **Local first.** All work happens on the user's computer. No account, no upload, no telemetry.
2. **Explainable.** Every finding names the rule, the rows it rests on and the reason in plain words.
3. **Repeatable.** The same files and the same settings give the same findings; the settings are saved with the report.
4. **Small pieces.** A test is one file with one function. Adding a test must not need knowledge of the rest.

## Not goals

- No verdicts. The tool never says "fraud"; it says "look here, because".
- No accounting system. It reads exports; it does not keep books.
- No machine-learning black box in the first versions. Rules first; statistics that can be explained second.

## Parts

### 1. Readers

A reader turns one kind of file into one of a few common tables:

| Table | Main columns |
|---|---|
| `journal` | entry id, date, posting time, user, account, debit, credit, description |
| `invoices` | invoice number, vendor id, date, amount, tax, payment date, approver |
| `vendors` | vendor id, name, tax number, bank account (hashed), address, phone |
| `employees` | employee id, name, bank account (hashed), address, phone |
| `bank` | account, date, amount, counterparty, reference, balance |

First readers: plain CSV and Excel with a column map the user writes once (a small YAML file). Later: ready-made maps for common accounting packages.

Bank account numbers and similar identifiers are hashed on reading. Tests compare the hashes; reports never print the numbers.

### 2. Tests

```python
def run(tables, settings) -> list[Finding]: ...
```

A `Finding` holds: test name, severity (info / look / strong), the table and row ids, a one-line reason, and the figures behind it.

Tests declare which tables they need. A test whose tables are missing is skipped and listed as skipped in the report, so that silence is never read as "clean".

### 3. Report

- HTML working paper: summary, findings by test, the rows behind each finding, settings used, files read with their checksums.
- Excel: one sheet per test, for the examiner's own notes.
- JSON: for other programs.

### 4. Command line

```
fft check --map map.yaml --out report/ ledger.csv invoices.xlsx bank.csv
fft tests            # list the tests and what each needs
fft explain benford  # what a test does and how to read it
```

## Technology

Python 3.11+, pandas or polars for tables, no network access at run time. Tests with pytest; each forensic test comes with small made-up data files that show a hit and a miss.

## Open questions

- pandas or polars as the table layer.
- How to score a row that several tests flag.
- Which accounting exports to support first.
- Sample data: only made-up data may be committed; a generator for realistic made-up ledgers is needed.
