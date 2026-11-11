# Connection Types

| Conditions | Mode |
|---|---|
| `url` ends in `.db`/`.sqlite` with no `sync_url` | `local` |
| `url` ends in `.db`/`.sqlite` with `sync_url` + `auth_token` | `remote_replica` (embedded replica) |
| `sync_url` (`libsql://`/`https://`) without a local file | `remote` |
| `:memory:` (default) | memory |

> Do **not** write `sqlite://path/to.db`. This driver does not translate
> `sqlite://` URLs. Use a plain filename.

## In-Memory

Classic SQLite behavior. Used by the default feature test suite.

```php
$params = ['url' => ':memory:', 'driverClass' => \Turso\Doctrine\DBAL\Driver::class];
```

## Local file

No remote server involved. File survives across connections.

```php
$params = ['url' => 'storage/app.sqlite', 'driverClass' => \Turso\Doctrine\DBAL\Driver::class];
```

## Remote (Turso Cloud)

HTTP connection straight to a Turso Cloud database.

```php
$params = [
    'url' => ':memory:',
    'auth_token' => $_ENV['TURSO_AUTH_TOKEN'],
    'sync_url' => $_ENV['TURSO_SYNC_URL'],
    'driverClass' => \Turso\Doctrine\DBAL\Driver::class,
];
```

## Remote replica (embedded replica)

Local SQLite file backed by the remote; reads hit the local file; writes hit
the local file and are pushed on demand.

```php
$params = [
    'url' => 'storage/replica.sqlite',
    'auth_token' => $_ENV['TURSO_AUTH_TOKEN'],
    'sync_url' => $_ENV['TURSO_SYNC_URL'],
    'sync_interval' => 5,
    'driverClass' => \Turso\Doctrine\DBAL\Driver::class,
];
```

## Notes

- `read_your_writes=true` (default) makes writes visible to subsequent reads
  in the same connection.
- Replica sync happens in the background on `sync_interval`; on fresh replicas
  `sync()` bootstraps before any write.

## Verified

`local`, `remote`, `remote_replica` and `:memory:` modes are all exercised
by the test suite (manual and CI, the latter against two seeded sqlds on
`8081`/`8082`). The cloud flavor of `remote_replica` is exercised by
`tests/Feature/TursoCloudOfflineWriteTest.php` (opt-in).
