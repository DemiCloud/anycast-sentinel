Wiki pages and local wiki setup.

### Wiki pages

| File | Purpose |
|------|---------|
| `.wiki/Home.md` | Hub page and navigation |
| `.wiki/Installation.md` | Build, install, and uninstall steps |
| `.wiki/CLI-Reference.md` | All subcommands, flags, exit codes, and example output |
| `.wiki/Configuration.md` | TOML config format, all fields including `http` check |
| `.wiki/Health-Checks.md` | Per-type health check behaviour and field reference |
| `.wiki/Systemd-Units.md` | Unit templates, timer tuning, and drop-in override examples |

### Local setup

`.wiki/` is a standalone clone of the GitHub wiki, ignored by the main repo.

```sh
git clone https://github.com/DemiCloud/anycast-sentinel.wiki.git .wiki
```

Commit and push wiki changes from inside `.wiki/`.
