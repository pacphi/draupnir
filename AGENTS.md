# Draupnir

A small Go agent that runs on each Sindri instance. It connects to the Mimir control plane over a WebSocket, and sends
metrics, opens remote terminals and runs commands. `CONTRIBUTING.md` has the full guide.

## Commands

```bash
make build   # binary for this computer, in dist/
make test    # unit tests with the race detector
make lint    # golangci-lint; CI pins the version in .github/workflows/test.yml
make audit   # known security problems in dependencies
make ci      # vet, format check, tests and all four builds
```

Run `make ci` and `make lint` before a pull request.

## Rules

- This agent gives remote terminal and command access to a machine. Treat any change to `internal/terminal/`,
  `internal/websocket/`, `internal/registration/` or the API key as a security change: say so in the pull request, and
  test the refusal cases too.
- Never log or print `SINDRI_CONSOLE_API_KEY`, terminal contents or LLM prompts.
- `pkg/protocol/` is a contract with [Mimir](https://github.com/pacphi/mimir). Change it with `docs/PROTOCOL.md`, and
  say which Mimir change it needs.
- Keep the binary static (`CGO_ENABLED=0`) and small. Ask before adding a dependency.
- Linux-only code needs a stub for other systems, like `internal/llm/ebpf/loader_other.go`.
- Settings come from environment variables. Update `docs/CONFIGURATION.md` when one changes.
- Design decisions are in `docs/architecture/adr/`. Add a record when you change one.

## Changes

Use [Conventional Commits](https://www.conventionalcommits.org/); the changelog is made from them. Work on a branch and
open a pull request against `main`. Tags publish a release, so never push one without asking.
