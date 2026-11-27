# todo

Meant to be a todo-list REST API in Go with [Gin](https://gin-gonic.com) and live reload through
[Air](https://github.com/air-verse/air).

Only the scaffolding is committed so far: `go.mod` (Gin 1.12), a `Makefile` and `.air.toml`. Both expect the entry
point at `internal/cmd/todo/main.go`, which isn't in the repository yet, so `make run` and `air` won't start
anything.

```bash
make get    # go mod tidy
make run    # go run internal/cmd/todo/main.go
air         # rebuilds ./todo on save
```
