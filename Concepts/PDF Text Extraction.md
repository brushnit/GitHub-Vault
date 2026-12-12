---
type: concept
aliases: []
tags:
  - concept
  - nlp
---

# PDF Text Extraction

> [!note] General background
> This definition is general background. It does not come from the project source.

PDF text extraction reads the text layer of a PDF file. A PDF stores text by position, not as a flow. A tool must find reading order across columns and remove headers, footers and page numbers. A scanned PDF has no text layer, so it needs OCR.

## Used in

- [[nlp]]: `extract.py` uses `pymupdf` and the `column_boxes` function of `pymupdf4llm` to get text boxes in reading order.
- [[nlp]]: `header_margin` 80 points and `footer_margin` 50 points remove running headers, footers and page numbers. The options are `--header` and `--footer`.
- [[nlp]]: `TEXT_DEHYPHENATE` joins words that a line break split.
- [[nlp]]: a page with images and no text gives a warning with page numbers. A PDF with no text gives no output file and a warning. The pipeline does not do OCR.
- [[nlp]]: a password-protected or unreadable PDF gives a message on stderr. The script skips the file and exits with code 1 at the end.
