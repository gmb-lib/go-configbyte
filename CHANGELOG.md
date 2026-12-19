# Changelog

Notable changes to this library, newest first. Versions are git tags; this file is written
for whoever bumps the dependency — what changed, and what it means for code that already
uses it.

## v0.7.0

**Brings Azugo v0.53** (through go-platform-kit v1.16.0). No source change in this library.

### Changed

- **go-platform-kit v1.16.0, go-authbyte v0.52.0, Azugo v0.53.0 and Azugo Core v0.52.2**, with the remaining dependency
  graph refreshed. A service that takes this version inherits them. Read go-platform-kit v1.16.0's entry for what Azugo
  v0.53 changes for a service (a proxy listed by address stays trusted, `ctx.JSON` writes into a pooled buffer that must
  not be kept past the response, `ctx.Accepts` honours `q` weights).

## v0.6.0

**Requires Go 1.27.5** (was 1.27.4).

### Changed

- **go-platform-kit v1.15.0, Azugo v0.52.1, Azugo Core v0.52.1 and fasthttp v1.83.0**, with the remaining dependency
  graph refreshed. A service that takes this version inherits Azugo v0.52: read go-platform-kit v1.15.0's entry for what
  it changes (cookies secure by default and `CookieDefaultSecurity()` removed, the request context after the request
  ends, forwarded headers read from the right).
- **go-authbyte v0.51.0** (was v0.46.0; v0.51.0 carries Azugo v0.52 and otelhttp v0.73.0, whose client spans are named
  by the method alone, `GET` for `HTTP GET`). From v0.50.0 on, the proof check honours `X-Forwarded-Proto` and `X-Forwarded-Host` only from a proxy the service trusts (`REVERSE_PROXY_TRUSTED_IPS`, judged on the connection's own peer). A service that takes this version inherits it and, behind a TLS-ending proxy, must list that proxy there. Built with Go 1.27.5.

## v0.5.0

**Requires Go 1.27.4** (was 1.27.3) **and brings Azugo v0.50** to a service that imports `configserver`. No exported symbol or signature changed.

### Changed

- **`configserver`'s apply route reads its request body through the framework's checked read.** A body over the framework's limit now answers 413 and an unreadable one 400, through `ctx.Error`, where Azugo v0.40 read it unchecked. A service that takes this version inherits the limit (the route's `ctx.SetMaxBodySize`, else `SERVER_MAX_REQUEST_BODY_SIZE`, else 4 MiB), so a service whose configuration import is larger than 4 MiB must set its own.
- Azugo v0.50.2, Azugo Core v0.50.1 and fasthttp v1.79.0, `github.com/gmb-lib/go-authbyte` → v0.46.0 and `github.com/gmb-lib/go-platform-kit` → v1.13.0, with the remaining dependency graph refreshed. A service that takes this version inherits Azugo v0.50: `ctx.Body.Bytes()`, `ctx.Form.Values()`, `StringOptional()`, `FileOptional()` and `Files()` now return `(value, error)` and stop the build until the error is handled (answer it with `ctx.Error(err)`); a form or multipart body is read only when a handler asks for it; a gzip multipart body is held to the limit after unpacking.

## v0.4.1

Two fixes in `transfer`. Code that uses it compiles and runs unchanged, but both change what an import answers in
the cases below, and `partial` now also means "may have landed in part" where it meant "a restore failed".

### Fixed

- **A section's line carries only the public part of an owner's refusal or failure.** When an owner answered a
  section's preview or apply with an error, the line in the import's answer held the owner's problem word for word:
  the services it passed through and its internal detail, inside an answer of 200 that the host's own public
  projection never reaches. The line now keeps only the code, status, title, type and trace id, with the status the
  owner answered with and a title of at most 200 characters. A body that is no problem, or has no `err:` code,
  keeps only its status (`err:upstream:refused` for a 4xx, `502 err:upstream:unavailable` otherwise).

  ```json
  "orders": {"status": "failed", "problem": {"title": "Internal", "status": 500, "code": "err:owner:internal"}}
  ```

- **An import whose write to a section had no clear answer is no longer reported rolled back while that section may
  hold the document.** No answer at all, a server error (a proxy's timeout in front of the owner, say) or a 200 that
  is no report: the section is read back. When its version is still the one the apply named, the import rolls back
  as before; when it moved, or cannot be read, its line says so and the outcome is `partial`. A section that moved
  is not written back over, since a move cannot be told from someone else's change made in between. An apply the
  token authority refused was never sent and is not read back. A restore without a clear answer says the section
  may hold either version. A read-back that finds the version unchanged cannot rule out a write still held up
  somewhere that lands later; only the owner could.

### Added

- **`Transfer.AfterRequest`** bounds each call made after the request may have ended (a restore, a read-back),
  which runs to the end even when the request has ended. Zero means 30 seconds.

## v0.4.0

Two packages added; nothing that existed changed. Code that already uses this library needs no change.

### Added

- **`transfer`: a tenant's whole configuration carried as one document, for any service that hosts it** — an
  administration service, or an application's own backend. `Export` reads every owner's section the person holds
  anything of, as an export, and answers the file; one refusal or one owner that cannot be reached ends it.
  `Import` previews a document (each section's version answered) or applies it whole or not at all: it stops when
  a section moved after its preview, writes nothing when one is refused, writes in the owners' order, and restores
  the sections already written, newest first, when a later one fails. The host brings a `Caller` that makes one
  call to an owner on the person's behalf, and the person's tenant and scopes; the package never sees a session or
  a token. `Problem` turns its errors into the problem answers every host gives alike: `403
  err:request:forbidden` for someone who holds nothing any owner accepts, `422 err:config:badDocument`, `428
  err:config:versionRequired`, `412 err:config:versionMoved`, an owner's own refusal relayed as it came, and `502
  err:upstream:unavailable` when a call produced no answer.
- **`owners`: a deployment's owners found from their addresses alone.** `Discover` asks each address for its
  section answer, retrying while an owner starts, and `Arrange` works out the order an import writes the sections
  in: a section after the sections it refers to, and the role register's last.

### Changed

- The module now lists five more indirect requirements, all of them go-authbyte's own, because `transfer` reads
  the token authority's refusal through go-authbyte's client. No direct requirement was added.

## v0.3.2

This release requires **Go 1.27.3** (was 1.27.2). Raise your own module's `go` directive before upgrading.
No library source or public API changed.

### Changed

- `azugo.io/azugo` → v0.40.2, `azugo.io/core` → v0.40.1, `go-authbyte` → v0.31.2,
  `go-platform-kit` → v1.11.5, and `fasthttp` → v1.77.0. Their transitive dependencies were refreshed.

## v0.3.1

A security and dependency release with two things to act on: **this library now needs Go 1.27.2**, and it
**requires azugo v0.40.0, go-platform-kit v1.11.4 and go-authbyte v0.29.1**, which your service inherits when it
takes this version. Nothing this library does behaves differently.

### Changed

- **The module declares `go 1.27.2`** (was `1.27.0`). Go 1.27.2 and `golang.org/x/net` v0.60.0 fix
  vulnerabilities that this library's code reaches under 1.27.0: `govulncheck` found seven it calls,
  GO-2026-6603, -6607, -6608, -6611, -6612, -6613 and -6617, in `net/http`, `crypto/tls`, `net/textproto` and
  `golang.org/x/net`, and none after the move. Raise your own module's `go` directive to `1.27.2`; from there the
  go command downloads and uses that toolchain by itself.

- **`azugo.io/azugo` and `azugo.io/core` → v0.40.0** (were v0.39.4 and v0.39.3), with **`go-platform-kit` →
  v1.11.4** and **`go-authbyte` → v0.29.1** (was v0.27.0; the releases between add permission planes this library
  does not use). None of azugo v0.40.0's changes reaches this library's code: it makes no calls through azugo's
  HTTP client, sets no cookies, issues no redirects and implements no azugo cache, and it encodes and decodes its
  documents with the standard `encoding/json`, so azugo's move to a newer JSON library touches only the bodies
  azugo itself writes.

### Notes

- **Also moved:** `fasthttp` → **v1.75.0**, `golang.org/x/net` → **v0.61.0**, and indirect modules with them,
  OpenTelemetry → v1.47.0 among them.

- **CI's linter moved to golangci-lint v2.14.0** (was v2.13.1). The earlier release cannot read Go 1.27.2's
  compiled standard library and stops before linting anything. No code changed with it.

- The gate is green on Go 1.27.2: `go mod verify`, `go mod tidy -diff`, build, vet, `gofmt`, golangci-lint
  v2.14.0, `go test -race` with **0 races**, and both fuzz targets for 30 seconds each with no failing input;
  `govulncheck` reports nothing this library calls.

## v0.3.0

### Added

- **`contract.Skipped`, a fifth item status**: an item the owner does not take from any document, by design —
  something a document may carry that only the owner's own acts change (a list the deployment keeps, say). The
  item names its reason and says why; unlike `refused`, it holds nothing else in the document back. `Count`
  leaves it out of the four counts it keeps.

  ```json
  {"key": "reports/report:export", "status": "skipped", "reason": "config_deployment_owned",
   "detail": "not on this deployment's list; only whoever runs the deployment adds to it"}
  ```

## v0.2.0

Every owner now records each transport of its own section in its own history, and the section answer is asked with
no token at all, naming what a token for the service carries. **This release changes the API: a service bumping to
it changes its wiring, its store and its contract tests.**

- **The section answer needs no token.** `Owner.Mount(r, open)` takes a second router: the same versioned root
  with no authentication, where only `GET <root>/config/section` is mounted. The other four stay behind `r`'s
  authentication. Mounting with either router missing is an error.
- **The answer names the service's audience and scope keys.** Set `Owner.Audience` (such as `"svc:orders"`) and
  `Owner.ScopeKeys` (the keys of every scope the service's routes check: its ladder's groups and its permissions'
  service key). The answer gains `audience` and `scopeKeys`; `contract.NewSectionAnswer` takes both, and an
  answer missing either fails its check, so a reader using `configclient.Section` refuses an owner still on
  v0.1.0.

  Before: `{"section":"orders","schema":"orders-config/1","refersTo":[]}`
  After: `{"section":"orders","schema":"orders-config/1","refersTo":[],"audience":"svc:orders","scopeKeys":["orders"]}`
- **An export is recorded.** A section read sent with `Config-Purpose: export` is answered exactly as the read is,
  once the store's new `ConfigExported` has recorded who took the part out and its hash. Only a caller who passes
  the write rule may make it (`403` otherwise); a purpose other than `export` is `400`; a failed record fails
  the read. A plain read records nothing.
- **An apply carries what it records.** `Apply` gains `PartHash` (the part as it arrived) and `Document` (the
  content hash the caller names in `Config-Document`, or empty). A `Config-Document` that is not a sha256 hash is
  refused as `config_bad_document`, before the store is asked.
- **`contract.PartHash` and `contract.ValidHash`.** A part's hash is taken over the section as it travels —
  compacted and escaped as an encoder writes it — which is the form each section takes inside a document's content
  hash, so a part read from a file hashes to the value its owner recorded.
- **`configtest`.** `Service` gains `Audience` and `ScopeKeys`. `Gates` checks the section answer with no
  token, and that only a writer may read the section as an export. `Live` requires `Exports` and `Imports`, read
  from the service's own history, and checks one line for each export and for each apply that was not refused,
  none for a plain read, a refused document or a refused version.

## v0.1.0

Initial code: the tenant configuration contract for a service that owns a section, and for
anything that reads one.

- **`contract`** — the five operations' paths, the `<section>-config/1` schema name, the version
  token derived from a section's bytes, the item report (`added` · `changed` · `unchanged` ·
  `refused`), the tenant-free section answer, and the four reasons (`config_bad_document` 422 ·
  `config_key_conflict` 409 · `config_version_required` 428 · `config_version_moved` 412),
  registered with the error taxonomy when the package loads.
- **`configserver`** — mounts the five operations on a service's versioned API root, behind its
  permissions gate: members read, the write rule's holders preview and apply, an apply naming no
  version is refused before the store is asked. Contributes the `setup:import` permission to the
  service's list.
- **`configclient`** — reads another owner's version, section and section answer on the caller's
  own authority, with a cache that hands a copy out only against the version its owner just
  confirmed.
- **`document`** — the configuration document (`gmbConfig` 1.0): its types, its content hash, the
  checks an import makes before any owner is asked, and the words an import answers with.
- **`match`** — judging a document's items against what an owner holds, by key, for an owner whose
  apply is written in Go.
- **`configtest`** — the proof ladder a service runs from its own tests: the gates with no store
  behind them, and the whole contract against a real one.
