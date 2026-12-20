# Docker

```bash
git clone https://github.com/elaous/talos.git
cd talos
make docker-up                                # builds, then http://127.0.0.1:8080
```

It works on a fresh clone with no setup: the PDF library and the index live in named volumes (`talos-pdfs`,
`talos-data`) that the container's user owns, and you add PDFs with the UI's upload button. To keep them in
folders on the host instead, run `make docker-up-host` (creates `./pdfs` and `./data`, and runs the container as you).
`make docker-down` stops the stack.

The image is small (~33 MB, distroless, non-root), runs with a read-only root filesystem and no capabilities, and
has a health check. If the data folders are not writable, talos says so at start-up instead of at the first upload.

Without make: `docker build -t talos:local .` then `docker compose up -d`.

## Your data

The library and the index live in the named volumes `talos_talos-pdfs` and `talos_talos-data` (compose project
`talos`). `docker compose down` keeps them; **`docker compose down -v` deletes them**, including every uploaded PDF.

- Back up a volume with
  `docker run --rm -v talos_talos-pdfs:/v -v "$PWD":/b alpine tar czf /b/pdfs.tgz -C /v .`.
- Look inside with `docker run --rm -v talos_talos-pdfs:/v alpine ls -l /v`.
- Folders `./pdfs` and `./data` from an earlier bind-mount setup are not used by `make docker-up`: use
  `make docker-up-host` to keep using them (or copy their contents into the volumes).
- A PDF folder mounted read-only (`-v ./library:/pdfs:ro`) works for searching; uploads are then refused with a
  clear message.

## Models

By default the container talks to an Ollama on the host: that Ollama MUST listen beyond loopback
(`OLLAMA_HOST=0.0.0.0`).

To run Ollama in a container as well:

```bash
OLLAMA_URL=http://ollama:11434 docker compose --profile ollama up -d --build
docker compose exec ollama ollama pull qwen2.5:7b-instruct
docker compose exec ollama ollama pull nomic-embed-text
```

Any OpenAI-compatible server works too: mount your own config over `/etc/talos/talos.json` (start from
`docker/talos.json`). See [models.md](models.md).

## Settings without editing JSON

The `TALOS_*` environment variables override the config file; bad values are rejected at start-up. The full list
is in [configuration.md](configuration.md#environment-variables). In a container, leave `TALOS_LISTEN` as `:8080`:
a loopback address inside the container makes the published port unreachable.

## Who can reach it

**This matters.** talos has no login. The compose file publishes the port on `127.0.0.1` only, and **that is the
only thing protecting it**: `allowed_hosts` stops a web page in your browser from reaching it through DNS
rebinding, but not a client that sets its own `Host` header.

So `docker run -p 8080:8080 talos` (or editing the port to `8080:8080` / `0.0.0.0:8080:8080`) exposes an
unauthenticated agent that can read your library, upload files and fetch URLs, to everyone who can reach the
machine. An authenticating reverse proxy MUST be put in front before publishing it anywhere else, and the name you
use MUST be added to `TALOS_ALLOWED_HOSTS`. See [security.md](security.md).

## Behind a TLS-intercepting proxy

On a corporate network the build downloads Go modules, so it needs your proxy CA and address. Both are build-time
only and optional.

- The CA is passed as the BuildKit secret `cacert` (a PEM file). When the secret is present, the Dockerfile points
  `SSL_CERT_FILE` at it for `go mod download` and the build; the secret is not stored in the image.
- The proxy is the usual `HTTPS_PROXY` build argument.

```bash
docker build \
  --secret id=cacert,src=/path/to/ca.pem \
  --build-arg HTTPS_PROXY=http://proxy:3128 -t talos:local .
```

With make, `docker-up` builds first, so the same flags apply to it:

```bash
make docker-up DOCKER_BUILD_FLAGS="--secret id=cacert,src=ca.pem --build-arg HTTPS_PROXY=http://proxy:3128"
```

The running container does not use this CA. For web access through a proxy at run time, see
[Web access](security.md#web-access).

## Pinned versions

The Go build image is the `golang:1.26` series (`GO_VERSION` build argument); the Ollama image in the compose file
is pinned to a release (`ollama/ollama:0.40.22`). Update them deliberately. Dependabot proposes Docker and Compose
image updates weekly (see [ci.md](ci.md)).
