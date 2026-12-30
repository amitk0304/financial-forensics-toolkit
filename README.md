# financial-forensics-toolkit

An open-source toolkit for financial forensics: a set of tests that read ledgers, invoice registers and bank statements and point an examiner to the entries worth a closer look.

> **Status: design stage.** This repository holds the idea, the design and the roadmap. There is no working code yet and nothing to install. See [docs/ROADMAP.md](docs/ROADMAP.md).

## Why

Most forensic checks on accounting data are well known and simple to state: digits that do not follow Benford's law, invoices paid twice, amounts just under an approval limit, entries posted at midnight or on holidays, money that goes round in a circle between related parties. In practice they are run by hand in spreadsheets, or inside expensive audit software that small firms, internal audit teams, journalists and students cannot afford.

This project aims to put those checks into one free tool that:

- runs on the examiner's own computer, so no financial data leaves it;
- reads the files people really have (CSV and Excel exports from accounting software, bank statements);
- explains every flag in plain words: which rule, which rows, why it matters;
- produces a working paper that can be attached to a report.

A flag is a question, never a verdict. The tool finds entries to look at; a person decides what they mean.

## Planned tests

| Area | Tests |
|---|---|
| Digits | Benford's law (first digit, first two digits), last-digit and round-number tests |
| Duplicates | same invoice number, same vendor + amount + date, near-duplicates (changed digit, swapped digits) |
| Limits | amounts just below approval limits, split invoices |
| Journal entries | entries at odd hours, on weekends and holidays, at period end, by unusual users, with blank or vague descriptions |
| Vendors and employees | shared bank account, address or phone between a vendor and an employee; vendors with no tax number; dormant vendors suddenly paid |
| Bank statements | reconciliation with the cash book, round-trip transfers, circular flows between related accounts |
| Statements of account | Beneish M-score, Altman Z-score, ratio trends over years |
| India | matching a purchase register against GST returns (GSTR-2B), GSTIN and PAN format checks |

## How it will work

```
files (CSV / Excel / bank statement)
        -> readers      map each file to one common table layout
        -> tests        each test reads the tables and returns findings
        -> report       findings with rule, rows, reason and a score (HTML, Excel, JSON)
```

Planned as a Python library with a command-line program. Details: [docs/DESIGN.md](docs/DESIGN.md).

## Contributing

The project is at the very start, which is the best time to shape it. Ideas for tests, file layouts of accounting packages and comments on the design are welcome as issues. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

Apache License 2.0. See [LICENSE](LICENSE).
