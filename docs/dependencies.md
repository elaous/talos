# Dependencies on gojiberry and xango

talos imports the public modules [`github.com/elaous/gojiberry`](https://github.com/elaous/gojiberry) and
[`github.com/elaous/xango`](https://github.com/elaous/xango) as normal Go modules, so a fresh clone builds with no
sibling checkout. `go.mod` pins gojiberry to the release tag `v0.1.2` and xango to the release tag `v0.1.1`.

- gojiberry provides PDF text extraction (`pdftext`) and serving of the WASM UI (`wasmserve`).
- The UI generator and runtime come from xango: `go tool xgc ui` (`make generate`) runs the `xgc` declared as a
  `tool` directive in `go.mod`, and `ui/main.xg` imports `github.com/elaous/xango` and
  `github.com/elaous/xango/domrt`.

## Bumping

To bump xango:

```bash
go get github.com/elaous/xango@<tag>
go mod tidy
make generate
make test
```

Commit `go.mod`, `go.sum` and the regenerated `ui/main.xg.go`. Run `make ui` only to rebuild the distribution.

To bump gojiberry, run `go get github.com/elaous/gojiberry@<commit-or-tag>` and the same follow-up steps.

Dependabot proposes updates weekly (see [ci.md](ci.md)).

## Licence

gojiberry and xango are licensed under AGPL-3.0; see [licence.md](licence.md).
