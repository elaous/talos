# Configuration

The config file is optional. Without it, talos uses its defaults: it listens on `127.0.0.1:8080`, keeps the
index in `data/` and the PDFs in `pdfs/`, and uses Ollama at `http://localhost:11434` with `qwen2.5:7b-instruct`
for every agent and `nomic-embed-text` for embeddings, with DuckDuckGo for web search.

To change them, copy `talos.example.json` to `talos.json` (git-ignored) and edit it. talos reads `talos.json` from
the working directory by default; pass another path with `-c`:

```bash
./bin/talos -c /path/to/talos.json serve
```

Each agent can use its own model (`llm.models`); see [models.md](models.md).

In the container, `docker/talos.json` is used (copied to `/etc/talos/talos.json`), and the environment variables
below apply on top of it.

## Environment variables

These override the config file, except `TALOS_ALLOWED_HOSTS`, which adds to it. Empty variables are ignored. Bad
values are rejected at start-up.

| Variable | Effect |
| --- | --- |
| `TALOS_LISTEN` | overrides `listen` |
| `TALOS_ALLOWED_HOSTS` | adds to `allowed_hosts` (comma-separated bare host names, no port) |
| `TALOS_LLM_BASE_URL` | overrides `llm.base_url` |
| `TALOS_LLM_MODEL` | overrides `llm.model` |
| `TALOS_EMBED_BASE_URL` | overrides `embed.base_url` |
| `TALOS_EMBED_MODEL` | overrides `embed.model` |

In a container, `TALOS_LISTEN` MUST stay `:8080`: a loopback address inside the container makes the published port
unreachable.

## Settings with safety effects

- `listen` defaults to `127.0.0.1:8080`. Listening on all interfaces (`0.0.0.0`, `::`, `:8080`) needs
  `allowed_hosts`; talos refuses to start otherwise.
- `web.disabled` drops the web researcher, so nothing leaves the machine.
- `web.allow_private` lifts `fetch_url`'s address check (loopback, LAN and other non-public addresses).
- `llm.num_ctx` (default 16384) sets Ollama's context window, whose own default is small.

See [security.md](security.md) for what each of these protects against.
