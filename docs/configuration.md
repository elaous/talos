# Configuration

Copy `talos.example.json` to `talos.json` (git-ignored) and edit it. talos reads `talos.json` from the working
directory by default; pass another path with `-c`:

```bash
./bin/talos -c /path/to/talos.json serve
```

Each agent can use its own model (`llm.models`); see [models.md](models.md).

In the container, `docker/talos.json` is used (copied to `/etc/talos/talos.json`), and the environment variables
below override the file.

## Environment variables

These override the config file. Bad values are rejected at start-up.

| Variable | Overrides |
| --- | --- |
| `TALOS_LISTEN` | `listen` |
| `TALOS_ALLOWED_HOSTS` | `allowed_hosts` (bare host names, no port) |
| `TALOS_LLM_BASE_URL` | `llm.base_url` |
| `TALOS_LLM_MODEL` | `llm.model` |
| `TALOS_EMBED_BASE_URL` | `embed.base_url` |
| `TALOS_EMBED_MODEL` | `embed.model` |

In a container, `TALOS_LISTEN` MUST stay `:8080`: a loopback address inside the container makes the published port
unreachable.

## Settings with safety effects

- `listen` defaults to `127.0.0.1:8080`. Listening on all interfaces (`0.0.0.0`, `::`, `:8080`) needs
  `allowed_hosts`; talos refuses to start otherwise.
- `web.disabled` drops the web researcher, so nothing leaves the machine.
- `web.allow_private` lifts `fetch_url`'s address check (loopback, LAN and other non-public addresses).
- `llm.num_ctx` (default 16384) sets Ollama's context window, whose own default is small.

See [security.md](security.md) for what each of these protects against.
