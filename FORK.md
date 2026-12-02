# Public mirror

This repository is a **sanitized public mirror** of a private deployment fork of
[DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym), licensed
AGPL-3.0-or-later (see `LICENSE` and `NOTICE.md`).

It contains the upstream source plus deployment-only changes: CI, upstream sync, drift
enforcement, release/rollback workflows, and generic Unraid assets. Operator-specific
addresses, ports, credentials, environment files, and data are **not** published here.

Upstream is the source of truth for the application. The private repository builds and
deploys the images to a private host. This mirror is refreshed as a single squashed
commit; its history is not the development history.
