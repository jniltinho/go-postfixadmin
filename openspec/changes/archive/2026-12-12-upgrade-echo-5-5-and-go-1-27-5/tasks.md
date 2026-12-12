## 1. Upgrade

- [x] 1.1 `go get github.com/labstack/echo/v5@v5.5.0` and set `go 1.27.5` in `go.mod`; `go mod tidy` + `go mod download` to confirm reproducibility.
- [x] 1.2 Pin `go-version: '1.27.5'` in `.github/workflows/release.yml`.

## 2. Verify

- [x] 2.0 Add zoned IPv6 cases (trusted and untrusted peer) to `internal/server/client_ip_test.go`.

- [x] 2.1 `go vet ./...` and `go test ./...` pass.
- [x] 2.2 `make build` succeeds.
- [x] 2.3 Smoke test the server: SPA `/`, `/swagger/index.html`, `/api/v1` public endpoint and an unauthenticated protected endpoint return expected statuses.

## 3. Release

- [x] 3.1 Commit, push, archive the change and create the release.
