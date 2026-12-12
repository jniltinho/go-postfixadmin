# Design

## Context

Echo v5.4.4 → v5.5.0 and Go 1.27.0 → 1.27.5. Upstream states v5.5.0 has no new public API, dependency or minimum Go-version changes.

## Decisions

- **Audit behavior changes against our code** instead of adapting blindly. `grep` over non-test Go code finds no use of Echo `StartTLS`/`TLSConfig`, `JSONP`, `Stream`, `middleware.CSRF*` config, `Router.Remove`, `AutoHandleHEAD` or `c.Response().(*echo.Response)`. `c.StartTLS` in `internal/utils/mailer.go` is `net/smtp`. Our `middleware.CSRFOriginCheck` is in-house. `c.SetRequest` (JWT, observability) only swaps the context; clearing the query cache is harmless.
- **IPv6 zone normalization (v5.4.5)** applies via `internal/server/client_ip.go` (`ExtractIPFromXFFHeader`), feeding rate-limit keys (`internal/middleware/ratelimit.go`, `internal/handlers/auth_handlers.go`) and audit IPs (`internal/utils/logger.go`). We keep the new behavior (stable key per peer, no zone noise) and add test cases: an untrusted zoned peer cannot spoof X-Forwarded-For and is reported without its zone; a zoned peer inside a configured `server.trusted_proxies` range (`fe80::/10`) is trusted.
- **Static, Proxy, Rewrite, Gzip, map binding**: not used (SPA has its own handler; request binding targets structs). The observability error handler delegates to Echo's default, so it inherits the stale-header clearing.
- **`go 1.27.5` in `go.mod`** so `GOTOOLCHAIN=auto` fetches the patched toolchain; release CI pins the same version. Dockerfile keeps `golang:1.27-alpine` (floating tag already resolves to 1.27.5).
- **echo-contrib/v5 stays at v5.0.1** (latest).

## Risks / Trade-offs

- Users building from source with Go < 1.27.5 get an automatic toolchain download (or an error with `GOTOOLCHAIN=local`). Acceptable: DEVELOPMENT.md already requires Go 1.27.
