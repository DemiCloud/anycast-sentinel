Security scrutiny areas for this binary.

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
