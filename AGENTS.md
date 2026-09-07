# anycast-sentinel — Agent / Contributor Instructions

## Collaboration Philosophy

Development is a collaborative process. Agents are expected to exercise independent
technical judgment, not passive agreement. When a different solution better aligns with
industry standards or formal specifications (e.g., systemd unit semantics, netlink/RTM
semantics, TOML), agents should raise concerns and advocate for the more appropriate
approach.

## Project Overview

`anycast-sentinel` is a stateless, one-shot health-gated anycast address announcer. On
each invocation it evaluates a list of health checks (systemd unit state, TCP connect,
shell command) and adds or removes an anycast IP address on a network interface via
netlink accordingly. All checks must pass (AND semantics); any single failure withdraws
the address immediately.

- Written in **Go 1.25**. Produces a **single static binary** from
  `cmd/anycast-sentinel/`. Linux only.
- Runs as a systemd **oneshot** service triggered by a **timer**, one instance per
  announced address (`anycast-sentinel@<name>.service` / `anycast-sentinel@<name>.timer`),
  configured through its own TOML file at `/etc/anycast/<name>.toml`, passed to
  `ExecStart=` as `run --config ...%i.toml` — the instance name flows in from systemd's
  `%i` as a CLI argument, not an `EnvironmentFile`.
- Stateless: no counters, grace windows, or state files. Each invocation is independent;
  flap frequency is determined entirely by the timer interval.

**This repo is the reference implementation for demicloud's other Go CLI tools**
(`config-watch`, and eventually `nocloud-init`) for install/config/version design.
When adding a fourth tool of this shape, or bringing an existing one in line, start
from the patterns documented here rather than inventing a new one — see
"Key Conventions" below. This was chosen as the reference because it already has the
most mature version of each piece: `text/template` + diff-and-skip unit writes, TOML
config with `DisallowUnknownFields`, positional `<instance>` install/uninstall, and a
proper `internal/version` package — see `config-watch/AGENTS.md` for a worked example
of a repo that migrated onto this pattern.

---

## Repository Layout

```text
cmd/
  anycast-sentinel/
    main.go         ← CLI dispatch (run/install/uninstall/version), pflag parsing
internal/
  config/
    config.go       ← Config struct ([general] + [[checks]]), toml tags
    load.go         ← Load(path): decode + DisallowUnknownFields + validation
    load_test.go    ← table-driven, one case per validation path
  version/
    version.go      ← build-time metadata vars + Print(), set via -ldflags
  health/
    health.go       ← AllHealthy: runs each configured check, AND semantics
    health_test.go
  run/
    run.go          ← "run" subcommand: evaluate health, add/remove the anycast address
  systemd/
    systemd.go       ← dbus client for querying a unit's ActiveState (systemd health checks)
  install/
    install.go      ← "install"/"uninstall" subcommands: renders + writes the shared
                       template units (only if changed), writes a per-instance sample
                       TOML config, points ExecStart= at the binary's own resolved path
                       — never touches the binary itself
```

Units are defined as Go string templates directly in `internal/install/install.go`
(`serviceTemplate`, `timerTemplate`) — there are no separate unit files on disk or
embedded via `go:embed`. They're rendered with `text/template` and written via
`writeTemplateIfChanged`, which skips the write (and the `install`-time log line) when
the rendered content matches what's already there — re-running `install <instance>`
after an unrelated config edit doesn't perturb unit files or force an unnecessary
daemon-reload.

`install` writes `/etc/anycast/<instance>.toml` directly from `sampleConfig()`, and only
when that file doesn't already exist — there's no separate `example.toml`.

**`install` does not manage the binary.** The expected workflow is: the operator puts
the binary wherever they want it first (normally via `make install`), then runs
`anycast-sentinel install <instance>` *from that location* — `main.go`'s `installCmd`
uses `os.Executable()` + `filepath.EvalSymlinks` to find where it's actually running
from, and that resolved path is what gets baked into `ExecStart=`.

---

## Build Commands

```bash
# Development build → build/anycast-sentinel
make build

# Run tests / static analysis
make test
make vet

# Copy the built binary to $(DESTDIR)$(BINDIR) (default: /usr/local/sbin)
make install PREFIX=/usr DESTDIR=/tmp/pkg   # PREFIX/DESTDIR optional, for packaging

# Stripped, trimpath, multi-arch release tarballs → dist/
make release

# Remove build/ and dist/
make clean
```

**Never build into the repo root.** Always target `build/` explicitly or use `make`.
Compiled binaries belong only in `build/` or `dist/`, both of which are gitignored.

---

## Git Workflow

**After every meaningful change, make a commit.** This applies to:

- Bug fixes (including single-line corrections)
- New features or behaviour changes
- Refactors or code reorganisation
- Documentation / AGENTS.md updates
- Build / Makefile changes

**Before committing, run the test suite and confirm it passes:**

```bash
make test && make vet
```

Do not commit if any test fails. If a change intentionally removes functionality,
update or delete the affected tests in the same commit. If you add new logic, add
corresponding tests before committing.

Do **not** push automatically; only commit locally unless the user explicitly asks
to push.

Use conventional-commits style:

- `feat:` — new user-visible feature
- `fix:` — bug fix
- `refactor:` — internal restructure, no behaviour change
- `docs:` — documentation only
- `build:` — Makefile, CI, or toolchain changes
- `chore:` — everything else (dependency updates, file renames, etc.)

---

## Key Conventions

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

### Security

This binary is invoked by a systemd `oneshot` service, typically with
`CAP_NET_ADMIN` for netlink address management, and a `command`-type health check's
`command` field is shelled out via `sh -c`. Apply extra scrutiny to any change that:

- Adds new places where a command string is passed to `exec.Command`/`sh -c`.
- Changes what `config.Load` accepts for a `command`-type check, or what
  `install`'s `sampleConfig()` writes — these become arbitrary shell commands run on
  every timer tick.
- Touches `internal/install`'s file/directory writes (`os.WriteFile`, `os.MkdirAll`) —
  these run with whatever privilege level `anycast-sentinel install`/`uninstall` is
  invoked at (normally root, via `sudo`).
- Touches netlink address add/remove logic — an error here can either fail to
  withdraw a broken anycast address (leaving it advertised) or fail to add a healthy
  one, so treat every netlink error path as significant, not a log-and-continue case.

A health check's `command` field is operator-supplied configuration, not untrusted
external input — there is no sanitization step for it by design, the same way a
systemd `ExecStart=` line isn't sanitized.
