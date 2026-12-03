Settled decisions and their reasons.

## This repo is the reference implementation

**This repo is the reference implementation for demicloud's other Go CLI tools**
(`config-watch`, and eventually `nocloud-init`) for install/config/version design.
When adding a fourth tool of this shape, or bringing an existing one in line, start
from the patterns documented here rather than inventing a new one — see
docs/dev/conventions.md. This was chosen as the reference because it already has the
most mature version of each piece: `text/template` + diff-and-skip unit writes, TOML
config with `DisallowUnknownFields`, positional `<instance>` install/uninstall, and a
proper `internal/version` package — see `config-watch/AGENTS.md` for a worked example
of a repo that migrated onto this pattern.
