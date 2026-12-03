Detailed repository layout and how install writes units.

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
