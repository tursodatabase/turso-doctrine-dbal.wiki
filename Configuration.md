# Configuration

Connection parameters feed into Doctrine's `DriverManager::getConnection([...])`.
The most common parameters:

| Param | Meaning | Default |
|---|---|---|
| `url` | `:memory:`, a local file path, or a `file:` URL | `:memory:` |
| `driverClass` | `Turso\Doctrine\DBAL\Driver` | — |
| `auth_token` | Bearer token for remote/replica | empty |
| `sync_url` | Remote sync endpoint | empty |
| `sync_interval` | Replica pull interval in seconds | `5` |
| `read_your_writes` | Replica reads see local writes | `true` |
| `encryptionKey` | At-rest encryption key | empty |
| `sqld_offline_mode` | sqld journaled-write flavor | `false` |
| `offline_writes` | Turso Cloud journaled-write flavor | `false` |

Example (embedded replica against Turso Cloud, syncing every 5 seconds):

```php
$params = [
    'url' => 'database.sqlite',
    'auth_token' => $_ENV['TURSO_AUTH_TOKEN'],
    'sync_url' => $_ENV['TURSO_SYNC_URL'],
    'sync_interval' => 5,
    'read_your_writes' => true,
    'driverClass' => \Turso\Doctrine\DBAL\Driver::class,
];
```

On Symfony: add `driver_class: Turso\Doctrine\DBAL\Driver` and a plain
filename in `DATABASE_URL` (never `sqlite://…`, which this driver does not
translate — use a plain path such as `var/proof.db`).

### Multiple connections

Each statically configured connection is independent — separate memory, WAL
and journal. No global default is forced onto additional connections.

## Verified

- The test suite builds parameters against the driver `Driver` → `Connection` path exactly this way, and CI exercises all connection modes against two seeded sqld servers.
