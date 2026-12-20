# Safety notes

To report a vulnerability, see [SECURITY.md](../SECURITY.md). This page describes how talos behaves and what it
does not protect against.

## No login

The server listens on `127.0.0.1` by default. It refuses:

- requests whose `Host` is not the listen host, a loopback name or in `allowed_hosts` (DNS rebinding);
- cross-site requests (`Sec-Fetch-Site`, `Origin`);
- non-JSON asks.

Listening on all interfaces (`0.0.0.0`, `::`, `:8080`) needs `allowed_hosts` (the names you reach it by); talos
refuses to start otherwise. It still has no login: if others can reach it, it MUST sit behind something that
authenticates.

For the Docker setup, publishing the port on `127.0.0.1` is the only thing protecting it; see
[Who can reach it](docker.md#who-can-reach-it).

## Web access

`fetch_url` refuses loopback, LAN, link-local, CGNAT and cloud-metadata addresses.

- Direct requests use a dialler that checks the address it actually connects to, with no exemptions, so redirects,
  DNS tricks and odd spellings of a host (`127.1`, `0x7f.1`, `１２７…`, `LOCALHOST.`) do not help.
- With `HTTP(S)_PROXY` set (and `NO_PROXY` applied per request), a proxied request goes through a transport that can
  dial only the proxy, after its target is validated: not `localhost`, not a non-public address in any spelling,
  and not a name that resolves here to one. That validation is **best-effort**: the proxy resolves the name again,
  a hostile DNS server can answer the two lookups differently, and a name only the proxy can resolve is passed on,
  so with a proxy what the LAN exposes depends on the proxy.
- `fetch_url` opens only URLs from your message or from search results, so a hostile page cannot make the model
  request an attacker URL carrying private text.
- `web.allow_private` lifts the address check; a SearXNG on localhost works without it.
- A split-DNS or fake-IP resolver that answers with `198.18.0.0/15` or other private addresses for public names
  makes proxied fetches fail by design; set `allow_private` if that is your network.

## Search queries leave the machine

A model steered by hostile text could put private PDF text into a `web_search` query. That is inherent to giving an
agent both your documents and web search. Use a local SearXNG, or set `"web": {"disabled": true}` to drop the web
researcher entirely so nothing leaves the machine.

## Prompt injection

Tool results are fenced as untrusted data, but small models can still be steered by hostile text. The agents have
no write tools, so the risk is wrong answers, not changed files.

## Limits

4 questions at once, 100 jobs kept, history and question sizes capped, agent context bounded by `llm.num_ctx`
(see [configuration.md](configuration.md#settings-with-safety-effects)).

## Shutdown

Ctrl-C/SIGTERM stops indexing after the current file and saves what was finished; a long run also saves about
every 15 seconds.

## One process per index

Run `ingest` only while `serve` is stopped (or use the UI's re-index): two processes would overwrite each other's
saved index.

## Files in the PDF folder

- Files named `.upload-*` or `*.replaced~` are deleted when the server starts: they are an interrupted upload's
  leftovers.
- `*.recovered~` (and `*.recovered~2`, …) is never touched: it appears next to a PDF when an upload failed and
  putting the old file back failed too, and is the only copy of that file.
- A PDF with no text layer (a scan) or one that is corrupt is reported and skipped, and not retried until it
  changes; the rest are still indexed. An embedding-server outage is not held against the PDF: it is retried.
