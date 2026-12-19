# Security policy

## Reporting a vulnerability

Please **do not open a public issue** for security problems. Report them privately through GitHub's
[private vulnerability reporting](https://github.com/JSP-IT/handlet-computer/security/advisories/new)
for this repository. Include the affected tool, a description, and reproduction steps if possible.

We aim to acknowledge reports within 5 business days and will coordinate a fix and disclosure timeline with you.

## Supported versions

There are no releases yet. Fixes go to the `main` branch.

## Scope

Issues of particular interest include: scripts that run as root or as systemd services doing more than
they need to, unsafe handling of paths, arguments or configuration files (for example command injection
through the button mapping), deploy and backup scripts exposing data or weakening SSH settings, and
secrets appearing in logs.
