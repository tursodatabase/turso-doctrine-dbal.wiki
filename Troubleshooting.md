# Troubleshooting

Only entries that have actually happened in this repository are listed.

## Migration asks for MySQL-style driver

**Symptom:** `driver "PDO" is not supported` / `pdo_mysql` expected.
**Cause:** Doctrine configuration still points at a PDO-based driver.
**Fix:** set `driverClass: Turso\Doctrine\DBAL\Driver` in your DBAL config; do not set `driver:`/`driver_url:`.

## "Can not sync a database without a wal_index"

**Cause:** a stale local replica file exists from a previous run.
**Fix:** delete the local replica file and its `-wal`/`-shm` sidecars and retry.

## "No such table" on fresh connections

**Cause:** your code runs before migrations/commits; replica hasn't bootstrapped.
**Fix:** call `$conn->getNativeConnection()->sync()` on a fresh replica before the first transaction, or after migrations.

## Turso Cloud push fails with `frame conflict`

**Cause:** journal was flushed against an out-of-date replica; first write happened before bootstrap `sync()`.
**Fix:** always call `sync()` once on a fresh replica before any write.

## Empty results from replica right after insert

**Cause:** the replica reads its own local file; uncommitted-read visibility but not remote-pull visibility. Run `sync()`.
**Fix:** ensure `sync_interval` is ≥ 1 or call `sync()` manually.

## Error message says `'sqld_offline_mode' must be false`

**Cause:** you enabled both the sqld and the Turso Cloud flavors.
**Fix:** these are mutually exclusive. Choose one per connection.
