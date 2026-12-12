---
type: concept
aliases: []
tags:
  - concept
  - personal-finance
---

# Fuzzy Merchant Matching

> [!note] General background
> This definition is general background. It is not taken from the project source.

Fuzzy merchant matching links noisy payee text to a known merchant label. The text is first normalized. A string similarity score then finds the closest known key. A score cutoff rejects weak matches.

## Used in

- [[fiduciary]]: `normalize` lowercases the payee. It drops store numbers, IDs and trailing junk after `#` or `*`. It drops the words pos, debit, ach, purchase and online. `categorize` tries an exact key lookup first. Then it runs RapidFuzz `process.extractOne` with `fuzz.token_set_ratio` and `score_cutoff=85`. Results are cached with `lru_cache`. `save_label` writes the label file and clears the cache.
