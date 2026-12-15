# Contributing

Thanks for considering a contribution to upvpn.

## Reporting issues

Include:

- Go version (`go version`).
- Affected provider (`urbanvpn`, `tunnelbearvpn`, `vpnbrowser`).
- Output of `upvpn --show`, `upvpn --check`, or `upvpn --self-test`.
- Relevant logs, with credentials and tokens removed.

Never paste extension tokens, `securityToken`, or other credentials in an issue.

## Development

```sh
go mod download
go test ./...
go vet ./...
```

## Pull requests

- Keep changes small and focused.
- Format with `gofmt`.
- Add tests for new logic (see `proxy/*_test.go` and `provider/*/*_test.go`).
- Update `README.md` if you change the CLI, config, or provider behavior.
- Follow the existing conventions: `log/slog` for logging, Spanish in user-facing CLI usage text.

By contributing, you agree that your contributions are licensed under the
project's [MIT License](LICENSE).
