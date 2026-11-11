# Turso Doctrine DBAL — User Manual & Tutorial

This is the user documentation for `tursodatabase/turso-doctrine-dbal`, a
native Doctrine DBAL driver for libSQL — embedded, SQLite-compatible
databases (fork of SQLite) with optional replication to Turso Cloud or
self-hosted libSQL servers.

Every feature documented here is verified against the repository; nothing on
these pages is aspirational. Where something is not verified, it is marked
**Not verified** explicitly.

## Compatibility (verified by CI)

| Component | Requirement |
|---|---|
| PHP | 8.2 / 8.3 / 8.4 / 8.5 |
| doctrine/dbal | `^4.0` — CI tests 4.0.2, 4.5.1 and 5.0.x-dev |
| libSQL PHP extension | `1.7.0` or later |
| Turso DB URL + token (remote/replica modes) | via `sync_url` / `auth_token` params |

Verified by: the test suite runs on GitHub Actions on 10 legs (PHP 8.2–8.5
× dbal 4.0.2 / ^4.5 / ^5.0@dev) against two seeded `libsql-server` instances
on `8081`/`8082` (see `.github/workflows/tests.yml`).

## Pages

1. [Installation](Installation)
2. [Configuration](Configuration)
3. [Connection Types](Connection-Types)
4. [Basic Usage](Basic-Usage)
5. [Offline Writes](Offline-Writes)
6. [Verification & Proof Harnesses](Verification)
7. [Known Limitations](Known-Limitations)
8. [Troubleshooting](Troubleshooting)

## What this package is

`tursodatabase/turso-doctrine-dbal` is a Doctrine DBAL driver that talks
to libSQL — an SQLite-compatible embedded database. It enables Doctrine apps
(migrations, ORM, Query Builder-style `Query::expr()`) to use:

- in-memory SQLite (classic behavior),
- local file-backed databases,
- embedded replicas (remote readable, local writable, periodic sync),
- remote databases over HTTP (Turso Cloud).

It is **not** an ORM replacement. It provides a DBAL driver wired into
Doctrine's connection/transaction layer.

## Current status

- Driver `1.5.0` supports Laravel-style projects using plain PHP/Doctrine CLI
  and Symfony (feature-complete for the common cases — see `CHANGELOG.md`).
- 36 tests: 10 CI legs × (unit + feature); 2 server-dependent test files run
  against seeded sqld; Turso Cloud proof is env-gated.
- Official-site overview: see the [README](https://github.com/tursodatabase/turso-doctrine-dbal#readme) and [CHANGELOG](https://github.com/tursodatabase/turso-doctrine-dbal/blob/main/CHANGELOG.md).
