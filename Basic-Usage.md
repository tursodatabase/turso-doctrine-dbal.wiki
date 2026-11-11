# Basic Usage

Everything below is exercised by `tests/Feature/*` or the Docker proof harnesses.

## Eloquent-style connections in plain PHP / Symfony

Create the connection with `DriverManager::getConnection($params)` and run
migrations or raw SQL.

```php
use Doctrine\DBAL\DriverManager;
use Doctrine\DBAL\Schema\Table;

$conn = DriverManager::getConnection([
    'url' => ':memory:',
    'driverClass' => \Turso\Doctrine\DBAL\Driver::class,
]);

$conn->executeStatement('CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)');
$conn->executeStatement("INSERT INTO users (name) VALUES ('Budi')");
$rows = $conn->fetchAllAssociative('SELECT * FROM users');
```

Transactions:

```php
$conn->beginTransaction();
try {
    $conn->executeStatement('INSERT INTO users (name) VALUES (?)', ['Sujiwo']);
    $conn->commit();
} catch (\Throwable $e) {
    $conn->rollBack();
    throw $e;
}
```

Schema builder and migrations work as usual; `doctrine/migrations` is used by
the proof harnesses (but is **not** a runtime dependency of this package).

## Read the full tour

- [Symfony proof harness](https://github.com/tursodatabase/turso-doctrine-dbal/tree/main/docker/symfony-proof) — full framework loop: fresh app → migration → CRUD → replica round-trip
- [Turso Cloud proof harness](https://github.com/tursodatabase/turso-doctrine-dbal/tree/main/docker/cloud-proof) — same for the Turso Cloud flavor
- Both print a single `PROOF(-CLOUD): {"ok":N,...}` line you can pipe into CI

## Verified

Query building, DDL, transactions, schema introspection, streaming iteration, vector types (through raw SQL): all covered in the test suite — see [Verification](Verification).
