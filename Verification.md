# Verification & Proof Harnesses

How we prove what this package claims.

## Test suite (PHPUnit)

- 36 tests total across php runs 8.2 / 8.3 / 8.4 / 8.5 × dbal 4.0.2, 4.5.1, 5.0.x-dev
- Phase/scale in this order: `composer install → ./vendor/bin/phpunit`

Tables:

| Suite | Command | Needs |
|---|---|---|
| Default (unit + in-memory) | `vendor/bin/phpunit` | nothing |
| Remote/replica against sqld | `TURSO_SQLD_AVAILABLE=true` | sqld on 8081/8082 |
| Turso Cloud offline flavor | `TURSO_CLOUD_DB_URL=… TURSO_CLOUD_DB_TOKEN=… vendor/bin/phpunit --filter TursoCloudOfflineWriteTest` | live cloud DB |

## CI matrix

`.github/workflows/tests.yml`:

| dbal | PHP | Verifies |
|---|---|---|
| 4.0.2 | 8.2 / 8.3 / 8.4 / 8.5 | tests + seeded sqld |
| ^4.5 | 8.2 / 8.3 / 8.4 / 8.5 | same |
| ^5.0@dev | 8.4 / 8.5 | same |

## Docker proof harnesses

### `docker/symfony-proof/`

Fresh Symfony 7.4 app in Docker; driver installed from the checkout; real
`doctrine:migrations:migrate`; 10 assertions across migration, ORM CRUD,
transactions, offline sync-drain, remote read-back. Row:

```
PROOF: {"ok":10,"all_ok":true}
```

### `docker/cloud-proof/`

Same for the Turso Cloud flavor: embedded replica → bootstrap sync → journaled
DDL+INSERT → `sync()` → independent remote read-back → DROP + sync → server
verifies gone. Row:

```
PROOF-CLOUD: {"ok":3,"fail":0,"all_ok":true}
```

Both harnesses leave verified clean state (no residual tables/files on the
cloud side or locally).

## What is **not** proven

- Vector syntax end-to-end correctness via DBAL (verified via raw SQL only, not via `Schema::table(Vector)`).
- Offline-writes against Turso Cloud **in CI** (no credentials there; opt-in locally only).
