# Proposal

## Why

Echo v5.5.0 (2026-12-11) together with v5.4.5–v5.4.7 (we pin v5.4.4) brings security fixes for Proxy, Static and X-Forwarded-Proto, case-insensitive `Content-Type` in `BindBody`, stale query cache after `SetRequest` (used by our JWT and observability middleware) and pooled-context path leaks. Go 1.27.5 is the current patch release; `go.mod` still declares `go 1.27.0`, so builds can resolve an older toolchain with known fixes missing.

## What Changes

- Bump `github.com/labstack/echo/v5` from v5.4.4 to v5.5.0.
- Bump the `go` directive in `go.mod` from `1.27.0` to `1.27.5`; pin `go-version: '1.27.5'` in the release workflow. The Docker builder image `golang:1.27-alpine` already tracks the latest 1.27 patch.
- Behavior change that applies: since v5.4.5 `ExtractIPFromXFFHeader` (our `clientIPExtractor`) returns zoned link-local peers without the zone (`fe80::1`, not `fe80::1%eth0`) and matches them against trusted ranges. This changes rate-limit keys and audit-log IPs only for zoned IPv6 peers; accepted as-is, covered by new tests.
- No other code changes expected: the project does not use any API listed under v5.5.0 "Behavior changes" (Echo `StartTLS`, `JSONP`, `Stream`, CSRF middleware `ErrorHandler`, `Router.Remove`, `Response().(*echo.Response)` assertions, embedded-pointer binding).

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. Dependency/toolchain upgrade only; no spec-level behavior changes (`skip_specs: true`).

## Impact

- `go.mod`, `go.sum`, `.github/workflows/release.yml`.
- All HTTP handling goes through Echo; regression covered by `go test ./...`, `go vet ./...` and `make build` plus a server smoke test (`/api/v1` health/login, SPA, `/swagger/`).
