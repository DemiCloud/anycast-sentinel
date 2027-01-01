Go, CLI, config, install and testing conventions with their reasons.

### Go

- **Always `CGO_ENABLED=0`.** Linux-only tool.
- Version metadata is injected at link time via `-ldflags` targeting
  `internal/version`'s package-level vars (`Version`, `Commit`, `BuildDate`, `BuiltBy`
  in `internal/version/version.go`) — see `LDFLAGS`/`RELEASE_LDFLAGS` in the
  `Makefile`. `make build` sets only `Version` (dev builds), `make release` sets all
  four. `version.Print()` is the only thing that reads them.
- CLI flag parsing uses `github.com/spf13/pflag`, scoped per-subcommand with its own
  `pflag.NewFlagSet` (see `runCmd`/`installCmd`/`uninstallCmd` in `main.go`) — there is
  no top-level flag set. `usage()`/`usageFor(sub)` in `main.go` hold the actual help
  text; each subcommand's `FlagSet.Usage` is wired to `usageFor`. When adding a flag to
  a subcommand, update both the `FlagSet` and its `usageFor` case — they aren't
  generated from each other.
- **Config is TOML, loaded once per invocation.** `internal/config.Load(path)` uses
  `go-toml/v2` with `DisallowUnknownFields()` — a typo'd key in an instance's TOML file
  is a load error, not a silently-ignored field. All validation (required fields,
  per-check-type field requirements, IP/duration parsing) happens in `Load`, not
  scattered through `run`/`health` — those packages trust a `*config.Config` they're
  handed.
- **Install is instance-based, not a single global action.** `install <instance>` and
  `uninstall <instance>` take the instance name as a positional argument (not a flag);
  the shared unit template files are written/removed once, and each instance gets its
  own timer (`anycast-sentinel@<instance>.timer`) enabled/disabled independently, plus
  its own config file that survives an uninstall.
- `internal/config`, `internal/health`, `internal/run`, `internal/systemd`, and
  `internal/install` don't reach into each other's internals — `run.Execute` takes a
  `*config.Config` and wires `health.AllHealthy` + the netlink calls; `install` knows
  nothing about health checks or netlink.

### Output and new check types

- Output lines follow the pattern `component [context]: status`, e.g.
  `check [tcp]: "my-port" → passed (connected)` or
  `route [eth0/203.0.113.10]: absent → adding`.
- Config validation errors follow `check "name": problem description`.
- A new check type touches `config/config.go` (constants), `config/load.go`
  (validation), `health/health.go` (engine), `config/load_test.go`,
  `health/health_test.go`, and the wiki's `Health-Checks.md` and `Configuration.md`.

### Testing

- `internal/config`'s tests are table-driven over raw TOML strings written to a temp
  file (`writeTemp` in `load_test.go`) — one case per validation path, both success and
  failure, plus TOML-structure errors (unknown fields, missing file).
- `internal/health`'s tests use a `mockQuerier` (satisfies the `stateQuerier` interface)
  for systemd checks so no real D-Bus connection is required; TCP checks bind a real
  listener on a random port; command checks run real shell commands (`true`/`false`).
  Don't mock the shell for command checks — that's the actual thing being tested.
- Any new install-path logic in `internal/install` should stay testable by taking
  instance name + explicit paths rather than reading flags directly.
