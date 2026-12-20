# talos

A local multi-agent RAG assistant, written in Go. A **supervisor** agent delegates to specialists — a
**PDF researcher** (semantic search over your PDF library), a **web researcher** (search + page reading) and a
**writer** — all running on models you host yourself. No Python: the model servers speak HTTP, vectors live in a
gob file, PDFs are read with gojiberry's `pdftext`, and the UI is a WASM app built with
[gojiberry and xango](docs/dependencies.md).

```
browser (xango WASM) ──HTTP──> talos server ──> supervisor ─┬─> pdf_researcher ──> PDF index (embeddings)
                                                            ├─> web_researcher ──> DuckDuckGo / SearXNG, fetch_url
                                                            └─> writer
                                       every agent ──> Ollama  or  any OpenAI-compatible local server
```

## Requirements

- Go 1.26 or newer.
- A model server: [Ollama](https://ollama.com) or any OpenAI-compatible server. Models are not bundled.
- Docker 23+ with BuildKit and Compose, only for the container setup.

## Quick start

```bash
ollama pull qwen2.5:7b-instruct && ollama pull nomic-embed-text
mkdir -p pdfs && cp ~/papers/*.pdf pdfs/
make run                      # builds the WASM UI + server, serves http://127.0.0.1:8080
# or without the UI (stop `serve` first):
./bin/talos ingest && ./bin/talos ask "What do my PDFs say about X, and what's new on the web?"
```

PDFs can also be uploaded in the UI. Indexing is incremental (unchanged files are skipped, removed files dropped).
Run `ingest` only while `serve` is stopped: see [One process per index](docs/security.md#one-process-per-index).

## Docker

```bash
git clone https://github.com/elaous/talos.git
cd talos
make docker-up                                # builds, then http://127.0.0.1:8080
```

The PDF library and the index live in named volumes; **`docker compose down -v` deletes them**. Volumes, backups,
host folders, models, proxies and pinned versions are in [docs/docker.md](docs/docker.md).

## Configuration

talos runs without a config file, using the defaults in the quick start. To change models, folders or the listen
address, see [docs/configuration.md](docs/configuration.md): the config file, per-agent models and the `TALOS_*`
environment variables.

## Tests

```bash
make test                      # go vet + go test for all packages, plus a GOOS=js GOARCH=wasm vet of ./ui
scripts/targeted-tests.sh      # only the packages affected by your diff against origin/main
make lint                      # needs a local golangci-lint v2.15.0 (config in .golangci.yml)
```

The LLM is scripted in tests, so no model is needed.

## Safety

**talos has no login.** It listens on `127.0.0.1` by default, and the Docker setup publishes its port on
`127.0.0.1` only. It MUST stay on loopback unless an authenticating reverse proxy sits in front of it; otherwise
anyone who can reach the machine can read your library, upload files and make it fetch URLs.
`docker run -p 8080:8080`, or a compose port without `127.0.0.1:`, exposes it to the network. Read
[docs/security.md](docs/security.md) before changing the listen address or the published port.

Web search sends queries off the machine; set `"web": {"disabled": true}` to keep everything local (see
[Search queries leave the machine](docs/security.md#search-queries-leave-the-machine)).

## Documentation

- [docs/docker.md](docs/docker.md): container setup, volumes and backups, host folders, models, build proxies.
- [docs/configuration.md](docs/configuration.md): the config file and the `TALOS_*` environment variables.
- [docs/models.md](docs/models.md): Ollama, Hugging Face and other OpenAI-compatible model servers.
- [docs/security.md](docs/security.md): safety notes in full: network exposure, web access, limits, index files.
- [docs/ci.md](docs/ci.md): GitHub Actions workflows and Dependabot.
- [docs/dependencies.md](docs/dependencies.md): the gojiberry and xango pins and how to bump them.
- [docs/licence.md](docs/licence.md): MIT and the AGPL-3.0 obligations of every talos build.
- [docs/layout.md](docs/layout.md): where each part of the code lives.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities
privately as described in [SECURITY.md](SECURITY.md).

## Licence

talos's own source is released under the [MIT licence](LICENSE). It links the
[`gojiberry`](https://github.com/elaous/gojiberry) and [`xango`](https://github.com/elaous/xango) modules, which are
each licensed under the GNU AGPL-3.0, so every build of talos is a combined work conveyed under the AGPL-3.0. See
[docs/licence.md](docs/licence.md) for the full obligations and the commercial licence option.
