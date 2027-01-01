# anycast-sentinel — Agent Instructions

Exercise independent technical judgment: raise concerns and advocate when another
approach better fits standards or specs (systemd unit semantics, netlink/RTM, TOML).

## Project

`anycast-sentinel` is a stateless, one-shot health-gated anycast address announcer. Each
run evaluates health checks (systemd unit state, TCP connect, HTTP, shell command) and adds or
removes an anycast IP on an interface via netlink. All checks must pass (AND); any failure
withdraws the address immediately.

- Go 1.25, single static binary from `cmd/anycast-sentinel/`, Linux only.
- systemd oneshot service + timer per address (`anycast-sentinel@<name>.service/.timer`),
  config `/etc/anycast/<name>.toml`, passed as `run --config ...%i.toml` (CLI arg, not
  `EnvironmentFile`).
- Stateless: no counters, grace windows or state files; flap rate = timer interval.
- Reference implementation for demicloud's other Go CLIs (`config-watch`, `nocloud-init`):
  reuse these patterns for install/config/version design.

## Commands

```bash
make build     # -> build/anycast-sentinel
make test && make vet
make install PREFIX=/usr DESTDIR=/tmp/pkg   # copy binary; PREFIX/DESTDIR optional
make release   # multi-arch tarballs -> dist/
make clean
```

Never build into the repo root; binaries belong only in `build/` or `dist/` (gitignored).

## Layout

- `cmd/anycast-sentinel/main.go` CLI dispatch (run/install/uninstall/version), pflag
- `internal/config` TOML `Load` + validation; `internal/health` checks; `internal/run`
  `run` subcommand; `internal/systemd` dbus ActiveState; `internal/install`
  install/uninstall + unit templates; `internal/version` ldflags metadata

## Git

- Commit after every meaningful change (fixes, features, refactors, docs, build).
- Run `make test && make vet` first; never commit failing tests. Add/update tests with logic.
- Never push unless asked.
- Conventional commits: `feat:` `fix:` `refactor:` `docs:` `build:` `chore:`.

## Rules

- Always `CGO_ENABLED=0`.
- Version vars in `internal/version` are set only via `-ldflags` (see `Makefile`).
- pflag with one `FlagSet` per subcommand; adding a flag means updating the `FlagSet` and its `usageFor` case in `main.go`.
- Config is TOML via `config.Load` with `DisallowUnknownFields`; all validation lives in `Load`, not in `run`/`health`.
- `install`/`uninstall` take `<instance>` positionally; shared units written once, per-instance timer and config (config survives uninstall).
- `install` never manages the binary; `ExecStart=` uses its resolved own path.
- Units are Go templates in `internal/install/install.go`, written only if changed.
- Packages `config`, `health`, `run`, `systemd`, `install` don't reach into each other's internals.
- Tests: table-driven config tests; mock only the systemd querier, never the shell or TCP; install logic takes instance and explicit paths.
- Security: extra scrutiny for anything touching `command` checks (`sh -c`), `install` file writes, or netlink error paths (never log-and-continue). `command` is operator config, deliberately unsanitized.

## Privacy in docs and examples

- Never use a real name, username or email in docs, comments, examples or sample output; use invented ones (`alice`, `Jane Doe`).
- Paths with a username use a placeholder (`/home/${user}/.config/<app>/`).
- Sample hosts and IPs are documentation-only: `example.com`, `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`.

## Wiki

- In-depth docs live in the GitHub wiki (local clone `.wiki/`, gitignored); `README.md` is a brief overview.
- Update the wiki page when changing subcommands, flags, config fields, check types, defaults, unit templates, or build/install steps; update `README.md` if its lists go stale.

## Read when relevant

| Situation | Read |
|---|---|
| Changing packages, install/unit writing | docs/dev/layout.md |
| Changing CLI flags, config, install, tests | docs/dev/conventions.md |
| Exec of commands, install writes, netlink | docs/dev/security.md |
| Why this is the reference implementation | docs/dev/decisions.md |
| Setting up or editing the wiki | docs/dev/wiki.md |
