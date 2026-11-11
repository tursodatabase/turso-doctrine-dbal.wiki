# Offline Writes

**libSQL's offline-write mode lets a local replica journal writes and push
them later** — the server never sees an unsynced write, even if it happens
during a network outage.

There are two flavors. They attach to different databases and are selected by
two different connection flags. They are **not interchangeable**.

## Flavor 1 — Self-hosted sqld (`sqld_offline_mode`)

```php
$params = [
    'url' => 'storage/replica.sqlite',
    'auth_token' => $_ENV['TURSO_AUTH_TOKEN'],
    'sync_url' => 'http://127.0.0.1:8080',
    'sync_interval' => 0,
    'read_your_writes' => true,
    'driverClass' => $_ENV['TURSO_CLOUD_DB_TOKEN']urso\Doctrine\DBAL\Driver::class,
    'sqld_offline_mode' => true,
    'offline_writes' => true,
];
```

Behavior: journal (DDL+DML) stays local until `sync()` pushes it to sqld.

### Verified

`tests/Feature/OfflineWriteTest.php`:

- opens against an unreachable endpoint (`isOnline() === false`);
- journals `CREATE TABLE` + `INSERT` (`getPendingOperationsCount()` grows);
- reopens against the real server;
- `sync()` drains the journal (`getPendingOperationsCount() === 0`);
- a separate `:memory:` remote connection verifies the rows arrived.

## Flavor 2 — Turso Cloud (`offline_writes`)

```php
$params = [
    'url' => 'storage/replica.sqlite',
    'auth_token' => $_ENV['TURSO_AUTH_TOKEN'],
    'sync_url' => 'libsql://<db-org>.turso.io',
    'sync_interval' => 0,
    'driverClass' => \Turso\Doctrine\DBAL\Driver::class,
    'offline_writes' => true,   // sqld_offline_mode stays false
];
```

Behavior: journaled writes sync via `sync()` to Turso Cloud.

**Bootstrap requirement (Turso Cloud):** call `sync()` once on a fresh
replica file **before** any write. Otherwise the first push fails with a
frame conflict.

### Verified

`tests/Feature/TursoCloudOfflineWriteTest.php` — opt-in (env-gated on
`TURSO_CLOUD_DB_URL` / `TURSO_CLOUD_DB_TOKEN`). Full cycle: bootstrap pull →
journaled DDL+INSERT → `sync()` push → server-verified row → DROP + sync push
→ server verifies gone. Leaving the cloud database clean is verified after
every run.

## NOT supported

- **sqld flavor** against `libsql://…` URLs — that scheme belongs to Turso Cloud.
- **Turso Cloud flavor against plain `sqld`**.
- **`:memory:` + offline_writes** — memory is gone on connection close; nothing journaled syncs.

See also [Known Limitations](Known-Limitations).
