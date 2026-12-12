---
type: project
group: Standalone
status: implemented
stack:
  - Python
  - pymupdf
  - pymupdf4llm
  - pyyaml
  - llama.cpp
aliases:
  - PDF Summarization Pipeline
tags:
  - project/standalone
  - tech/python
  - tech/pymupdf
  - tech/llama-cpp
source: NLP_README
---

# nlp

> [!abstract] Summary
> Three Python scripts turn long report PDFs into short Markdown summaries. The summary step calls a local llama.cpp server, so no data leaves the machine. Most of the code removes noise (columns, headers, footnotes, references, appendices) before the model sees the text.

## Lineage and related

- [[GitHub Projects Index]]: this project has no hub. The index lists all projects.

## Purpose

Three Python scripts turn long report PDFs into short Markdown summaries. The summary step calls a local llama.cpp server. No data leaves the machine. Most of the code removes noise (columns, headers, footnotes, references, appendices) before the model sees the text.

## Architecture

The scripts do not import each other. They share data through folders and settings through `config.yml`.

```mermaid
flowchart LR
    PDF["data/*.pdf"] ==> E[extract.py]
    E ==> X["data/extract/*.txt"]
    X ==> C[clean.py]
    C ==> L["data/clean/*.txt"]
    L ==> S[summary.py]
    S <==> LS[llama-server]
    S ==> M["data/summary/*.md"]
    CFG[config.yml] -.-> E
    CFG -.-> C
    CFG -.-> S
```

Dependencies: Python 3.14 or newer, `pymupdf`, `pymupdf4llm` (only `column_boxes`) and `pyyaml`. The summary step uses the standard library for HTTP. See [[PDF Text Extraction]] and [[Local LLM Server]].

```toml
# pyproject.toml
requires-python = ">=3.14"
dependencies = [
    "pymupdf>=2.2",
]
```

> [!bug] Known defect
> `pymupdf4llm` and `pyyaml` are imported but missing from `dependencies`. Add them, or `uv sync` gives an incomplete environment.

## Data flow

Each step writes to a sibling folder of its input folder. The output file keeps the base name of the input file. Every script accepts a folder or one file.

| Step | Input | Output |
|------|-------|--------|
| extract.py | `data/*.pdf` | `data/extract/*.txt` |
| clean.py | `data/extract/*.txt` | `data/clean/*.txt` |
| summary.py | `data/clean/*.txt` | `data/summary/*.md` |

```mermaid
sequenceDiagram
    participant U as User
    participant S as summary.py
    participant L as llama-server
    U->>S: python summary.py data/clean/
    S->>L: start subprocess
    loop until HTTP 200 or startup_timeout
        S->>L: GET /health
    end
    loop each file without summary
        S->>L: POST /v1/chat/completions
        L-->>S: choices, usage, timings
        S->>S: write data/summary/name.md
    end
    S->>L: terminate, kill after 15 s
```

## Key modules

### extract.py

`column_boxes` returns text boxes in reading order. The margins remove running headers, footers and page numbers. `TEXT_DEHYPHENATE` joins words that a line break split. See [[PDF Text Extraction]].

```python
# extract.py
FLAGS = pymupdf.TEXTFLAGS_TEXT | pymupdf.TEXT_DEHYPHENATE  # default text flags plus joining of words split at line ends


def page_text(page, header, footer):
    # column_boxes returns text boxes in reading order. Text in the top and
    # bottom margins (running headers, footers, page numbers) is left out.
    boxes = column_boxes(page, header_margin=header, footer_margin=footer, no_image_text=False)
    return "\n".join(page.get_text(clip=box, flags=FLAGS) for box in boxes)


def extract(doc, header, footer):
    """Return the document text and the numbers of pages that hold only images."""
    texts, image_only = [], []
    for page in doc:
        text = page_text(page, header, footer)
        if text.strip():
            texts.append(text)
        elif page.get_images():
            image_only.append(page.number + 1)
    return CFG["separator"].join(texts), image_only
```

CLI options:

```python
# extract.py
ap.add_argument("path", type=Path, help="PDF file or folder of PDFs")
ap.add_argument("-o", "--out", type=Path, help="output folder (default: <input folder>/extract)")
ap.add_argument("--header", type=float, default=CFG["header_margin"], help="points to ignore at the top of each page (default: %(default)s)")
ap.add_argument("--footer", type=float, default=CFG["footer_margin"], help="points to ignore at the bottom of each page (default: %(default)s)")
```

| Case | Behavior |
|------|----------|
| Password-protected or unreadable PDF | Message on stderr, skip the file, exit code 1 at the end |
| Page with images and no text | Warning with page numbers (needs OCR) |
| PDF with no text at all | No output file, warning (needs OCR) |

### clean.py

The order of the rules is in `clean()`. The `clean` section of `config.yml` sets all thresholds.

```mermaid
flowchart TD
    A[raw text] ==> B["NFKC, join hyphen breaks, remove control chars, tidy"]
    B ==> C["cut_back: cut from first glossary or appendix heading"]
    C ==> D["drop_ref_blocks: refs heading plus citation lines"]
    D ==> E["drop_tail: citation run at the end"]
    E ==> F["STRIP: inline citations, URLs, emails"]
    F ==> G["NOTE: footnote numbers after words"]
    G ==> H["drop_noise: short, boilerplate, low alpha, repeated lines"]
    H ==> I[clean text]
```

Orchestration:

```python
# clean.py
def clean(text):
    text = unicodedata.normalize("NFKC", text)
    text = re.sub(r"(?<=[a-z])[-\xad]\n(?=[a-z])", "", text)
    text = tidy(CONTROL.sub("", text))
    lines = drop_tail(drop_ref_blocks(cut_back(text.split("\n"))))
    text = NOTE.sub(note, STRIP.sub("", "\n".join(lines)))
    return tidy(drop_noise(text)).strip() + "\n"
```

Heading patterns and citation detection:

```python
# clean.py
def heading(patterns, words=0):
    body = "|".join(patterns)
    return re.compile(rf"\s*(?:(?:\d+(?:\.\d+)*|[ivx]+)[.)]?\s+)?(?:\w+\s+){{0,{words}}}(?:{body})\s*:?\s*", re.I)


# A refs heading only counts when citation lines follow it, so it may carry extra words ("Source Endnotes", "Chapter 3 Notes").
REFS = heading(CFG["refs"], words=2)
BACK = heading(CFG["back"])

def kinds(lines):
    """None for lines that carry no signal (blank, bare numbers), else True if the line looks like a citation."""
    out = []
    for line in lines:
        s = line.strip()
        if len(s) < 3 or s.isdigit():
            out.append(None)
        else:
            dated = DATED.search(s)
            out.append(bool(CITE.search(s) or (";" in s and (dated or INDEX.match(s))) or (dated and INDEX.match(s))))
    return out
```

Regexes for the tidy and footnote rules:

```python
# clean.py
# Footnote number stuck to the end of a word and punctuation: "law.13 This", "groups.14,15"
NOTE = re.compile(r"\b([A-Za-z]{3,})([.,;!?)”’\"])\d{1,3}(?:,\s?\d{1,3})*(?=\s|$)")
INDEX = re.compile(r"\[?\d{1,3}[.\])]?\s+\S")

def tidy(text):
    """Normalize spaces, then join lines that a page or column wrapped in the middle of a sentence."""
    text = re.sub(r"[^\S\n]+", " ", text)
    text = re.sub(r" ?\n ?", "\n", text)
    text = re.sub(r"(?<=[^\s.!?:;])\n(?=[a-z])", " ", text)
    text = re.sub(r" ([.,;:!?)])", r"\1", text)
    return re.sub(r"\n{3,}", "\n\n", text)
```

Tail and noise rules:

```python
# clean.py
def drop_tail(lines):
    ...
    run = [k for k in kind[start:] if k is not None]
    if sum(run) < CFG["tail_min"] or sum(run) / len(run) < CFG["tail_ratio"]:
        return lines
    ...

def drop_noise(text):
    lines = [
        l
        for l in text.splitlines()
        if len(l.strip()) != 1
        and not BOILER.fullmatch(l.strip())
        and sum(map(str.isalpha, l)) >= len(l.strip()) * CFG["min_alpha"]
    ]
    keys = [re.sub(r"\d+", "#", l.strip()) for l in lines]
    counts = Counter(keys)
    limit, need = CFG["max_header_len"], CFG["repeat_min"]
    kept = [l for l, k in zip(lines, keys) if not 4 <= len(k) <= limit or counts[k] < need]
    return "\n".join(drop_repeats(kept))
```

Design of the guards:

| Rule | Guard |
|------|-------|
| `cut_back` | Headings before `cutoff` (30 percent of the text) are table of contents entries. |
| `drop_ref_blocks` | Remove the block only if at least `refs_min` citation lines follow. Text after the block stays. |
| `drop_tail` | Run needs `tail_min` citation lines, a share of `tail_ratio`, and at most `tail_slack` characters after it. |
| `kinds` | `cite_gap` non-citation lines are allowed inside a run (wrapped entries). |
| `note` | Words in `note_skip` (for example `Fig`) keep their number. |
| `drop_repeats` | Exact repeats of lines with `dup_min` or more characters keep only the first copy. |

### summary.py

The script starts a [[Local LLM Server]] and runs [[Recursive Chunked Summarization]]. Server life cycle (a context manager) and health check:

```python
# summary.py
@contextmanager
def llama_server(cfg):
    exe = ...  # path of the llama-server program in cfg["dir"]
    args = [exe, *map(str, cfg["args"]), "--host", "127.0.0.1", "--port", str(cfg["port"])]
    print("Starting llama-server ...", flush=True)
    with open(cfg["log"], "w", encoding="utf-8") as log:
        proc = subprocess.Popen(args, cwd=cfg["dir"], stdout=log, stderr=subprocess.STDOUT)
        try:
            start = time.time()
            wait_until_ready(proc, cfg)
            boot = time.time() - start
            print(f"Server ready in {boot:.1f}s\n")
            yield boot
        finally:
            proc.terminate()
            try:
                proc.wait(timeout=15)
            except subprocess.TimeoutExpired:
                proc.kill()
                proc.wait()
            print("Server stopped")
```

Request to the local server:

```python
# summary.py
def ask(cfg, instruction, text, label):
    ...
    payload = {
        "messages": [{"role": "user", "content": f"{instruction}\n\n{text}"}],
        "temperature": cfg["temperature"],
        "max_tokens": cfg["max_tokens"],
        **{k: cfg[k] for k in ("top_p", "top_k") if k in cfg},
        "cache_prompt": False,
        "chat_template_kwargs": {"enable_thinking": False},
    }
    req = urllib.request.Request(
        f"http://127.0.0.1:{cfg['port']}/v1/chat/completions",
        data=json.dumps(payload).encode("utf-8"),
        headers={"Content-Type": "application/json"},
    )
    ...
    cut = " | CUT OFF at max_tokens" if choice.get("finish_reason") == "length" else ""
    ...
    return choice["message"]["content"].strip()
```

Chunking and recursion:

```python
# summary.py
def chunks(text, size):
    """Split into equal parts of at most size chars. Cuts fall on blank lines where possible."""
    target = len(text) / math.ceil(len(text) / size)
    out, cur = [], ""
    for line in text.splitlines(keepends=True):
        if cur and len(cur) >= target and (not line.strip() or len(cur) + len(line) > size):
            out.append(cur)
            cur = ""
        cur += line
    return out + [cur]


def summarize(text, cfg, rnd=1):
    if len(text) <= cfg["chunk_chars"]:
        return ask(cfg, cfg["prompt"], text, "final summary")
    parts = chunks(text, cfg["chunk_chars"])
    sums = [ask(cfg, cfg["part_prompt"], p, f"round {rnd} part {i}/{len(parts)}") for i, p in enumerate(parts, 1)]
    return summarize("\n\n".join(sums), cfg, rnd + 1)
```

```mermaid
flowchart TD
    T[text] ==> Q{"len(text) <= chunk_chars"}
    Q ==>|yes| F["ask with prompt: final summary"]
    Q ==>|no| P["chunks: equal parts, cut at blank lines"]
    P ==> M["ask each part with part_prompt"]
    M ==> J["join part summaries with blank line"]
    J ==> T
```

CLI and error handling:

```python
# summary.py
ap = argparse.ArgumentParser(description="Summarize text files with a local llama.cpp server.")
ap.add_argument("path", type=Path, help="text file or folder of .txt files")
ap.add_argument("-f", "--force", action="store_true", help="summarize again even if the summary exists")
```

An error on one file prints a message and the script continues. At the end, the script prints totals and exits with an error if any file failed.

### config.yml

Placeholder values replace machine-specific settings. Edit `dir` and `args` for your own setup.

```yaml
# config.yml
extract:
  glob: "*.pdf"
  separator: "\n\n"
  header_margin: 80
  footer_margin: 50

clean:
  cutoff: 0.3          # appendix and glossary headings before this fraction of the text are ignored (table of contents)
  min_alpha: 0.5
  repeat_min: 5
  max_header_len: 80
  dup_min: 30          # lines of at least this many characters are kept only once when repeated exactly
  cite_gap: 4          # non-citation lines allowed inside a run of citation lines (wrapped entries)
  refs_min: 5          # citation lines needed after a refs heading before the block is removed
  tail_min: 15         # citation lines needed to remove a run at the end of the text that has no heading
  tail_ratio: 0.4      # minimum share of citation lines in that run
  tail_slack: 400      # characters of other text allowed after that run (back cover, contact lines)
  cite_marks:          # a line with any of these looks like a citation (a line with a year and a ; or a leading number does too)
    - 'https?://'
    - 'www\.'
    - '\bdoi\b'
    - '\bet\s+al\b'
    - '\bibid\b'
    - '\b(?:accessed|retrieved)\b'
    - '\bpp?\.\s*\d'
  note_skip:           # words that may be followed by a number without being a footnote (Fig.3)
    - fig
    ...
```

```yaml
# config.yml
  boilerplate:         # whole lines to delete
    - '(?:this page (?:is )?)?(?:left )?intentionally(?: left)? blank\.?'
    - '(?:image|photo|photograph|picture|graphic|map|chart)s?\s*(?:source|credit)s?\s*:.*'
    - '(?:sources?|credits?|photos?)\s*:.*'
    - 'page\s+\d+(?:\s+of\s+\d+)?'
  refs:
    - 'references'
    - 'reference\s+list'
    - 'bibliography'
    - 'works\s+cited'
    - 'citations'
    - 'sources'
    - '(?:end|foot)?\s*notes'
  back:
    - 'glossary(?:\s+of\s+terms)?'
    ...

dir: '<SERVER_DIR>'
port: <PORT>
log: llama-server.log
startup_timeout: 1800
timeout: 900
args: [-hf, "<MODEL>", ...]

temperature: 0.3
top_p: 0.95
top_k: 64
max_tokens: 2048
chunk_chars: 110000     # about 4.6 chars per token. Keep chunk_chars / 4.6 + max_tokens below -c in args (fallback: -c 16384 with 50000)
```

Prompt templates:

```yaml
# config.yml
prompt: |
  Write a summary of the following document. Cover what it is about, its key arguments or methods, its main findings or conclusions, and any notable limitations. Use whatever length and structure the content warrants (prose, bullets or both), favoring substance over brevity, with no filler or preamble.

part_prompt: |
  The following is one section of a longer document. Summarize it in detail, preserving key points, findings, figures, names and terminology, so the section summaries can later be merged into one overall summary. No preamble.
```

## Design decisions

| Decision | Reason |
|----------|--------|
| Separate scripts with files between them | You can run, check and repeat each step alone. A cleaning bug does not force a new extraction. |
| Rules in config, code in Python | You tune thresholds, heading words and patterns without code changes. |
| Remove noise before the model | References, URLs and footnote numbers add tokens and little meaning. |
| Conservative removal rules | A heading removes text only when enough citation lines follow it. The `cutoff` guard works for the same reason. |
| Map and merge summaries | Equal chunks avoid a small last chunk with little context. `part_prompt` asks for detail so that no key point is lost. |
| Context budget | `chunk_chars / 4.6 + max_tokens` must stay below the server context size (`-c` in `args`). The ratio 4.6 characters per token was measured on the sample reports. |
| Server started by the script | The server always stops after the run, even after an error. |
| Free-form Markdown output | The prompt lets the content set the length and structure. |
| Idempotent runs | The script skips files with an existing summary. A long batch can resume after a failure. |

## Setup and run

Requirements: Python 3.14 or newer, `uv`, and a llama.cpp `llama-server` program. Set `dir` and `args` in `config.yml` for your model and machine.

```
uv sync
python extract.py data/
python clean.py data/extract/
python summary.py data/clean/
```

Single-file example:

```
python extract.py data/report.pdf
python clean.py data/extract/report.txt
python summary.py data/clean/report.txt
```

Output layout:

```
data/
  report.pdf
  extract/report.txt
  clean/report.txt
  summary/report.md
```

If a run fails, read the file named in `log` (`llama-server.log`). The script rewrites it at each start. To change the summary style, edit `prompt` and `part_prompt`. To tune the cleaning, edit the `clean` section and run `clean.py` again.

> [!success] Lessons learned
> - Extraction quality sets the ceiling. Column order and page margins fixed most bad input.
> - Rules that need evidence (enough citation lines) work better than rules that match a heading alone.
> - Scanned PDFs give no text. The scripts report them, but the pipeline does not do OCR.
> - Measure the characters-per-token ratio on your own documents. A wrong ratio overflows the model context.
> - Keep model settings in config. The model, the context size and the chunk size depend on each other. Change them together.

## Concepts

- [[PDF Text Extraction]]
- [[Local LLM Server]]
- [[Recursive Chunked Summarization]]
