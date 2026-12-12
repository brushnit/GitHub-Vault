---
type: concept
aliases: []
tags:
  - concept
  - nlp
---

# Recursive Chunked Summarization

> [!note] General background
> This definition is general background. It does not come from the project source.

A language model can read only a limited number of tokens. For a longer text, split the text into chunks and summarize each chunk. Then join the chunk summaries into a new text. Repeat until the text fits in one request, then write the final summary.

## Used in

- [[nlp]]: `summarize()` in `summary.py` ends the recursion when `len(text) <= chunk_chars`. Then it asks with `prompt` for the final summary.
- [[nlp]]: `chunks()` splits the text into equal parts of at most `chunk_chars` characters. Cuts fall on blank lines where possible.
- [[nlp]]: each part uses `part_prompt`, which asks for detail so that no key point is lost. Part summaries are joined with a blank line, then the function calls itself with `rnd + 1`.
- [[nlp]]: `chunk_chars` is 110000, about 4.6 characters per token. The ratio was measured on the sample reports.
- [[nlp]]: equal chunks avoid a small last chunk with little context.
