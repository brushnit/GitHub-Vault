---
type: concept
aliases: []
tags:
  - concept
  - nlp
---

# Local LLM Server

> [!note] General background
> This definition is general background. It does not come from the project source.

A local LLM server runs a language model on the same machine as the client program. Clients send requests over HTTP to a loopback address. No text leaves the machine. The llama.cpp `llama-server` program is one example, and it offers an OpenAI-style chat endpoint.

## Used in

- [[nlp]]: `summary.py` starts `llama-server` as a subprocess with `cfg["args"]`, `--host 127.0.0.1` and `--port` from `config.yml`. The server log goes to the file in `log` (`llama-server.log`).
- [[nlp]]: the script polls `GET /health` until HTTP 200 or `startup_timeout` (1800). The request timeout is `timeout` (900).
- [[nlp]]: each request is `POST /v1/chat/completions` with `temperature` 0.3, `top_p` 0.95, `top_k` 64, `max_tokens` 2048, `cache_prompt` false and `enable_thinking` false.
- [[nlp]]: the script stops the server after the run, even after an error. It calls terminate, then kill after 15 seconds.
- [[nlp]]: `chunk_chars / 4.6 + max_tokens` must stay below the context size (`-c` in `args`). Fallback: `-c 16384` with `chunk_chars` 50000.
