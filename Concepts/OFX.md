---
type: concept
aliases: []
tags:
  - concept
  - personal-finance
---

# OFX

> [!note] General background
> This definition is general background. It is not taken from the project source.

OFX (Open Financial Exchange) is a file format for bank and credit-card data. A file holds statements. Each statement has an account, a ledger balance and a list of transactions. Each transaction has a unique id per account, called FITID.

## Used in

- [[fiduciary]]: parses OFX files with ofxtools (`OFXTree`). It keeps statements that have `ledgerbal` and transactions. It keys accounts as `bankid:acctid:brokerid:accttype`. It de-duplicates on (account, FITID). It keeps the newest ledger balance per account. It rebuilds balance history backwards from that balance.
- [[finance-app]]: an early OFX draft exists. It is not runnable. The plan lets the user upload new OFX files. A newer revision of the same account joins the stored history.
