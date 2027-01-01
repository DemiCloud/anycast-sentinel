# Security Policy

## Supported versions

Only the latest release receives security fixes.

## Reporting a vulnerability

Report privately through this repository's **Security** tab
("Report a vulnerability"). Do not open a public issue.

## Scope

`command` checks run operator-supplied strings with `sh -c` by design; anyone
who can write the config file can run commands as the service user.
