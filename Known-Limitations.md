# Known Limitations

Explicitly listed — nothing hidden.

## `:memory:` + offline_writes does not persist

Writes journal nowhere durable. Use a file-backed replica.

## Remote URLs must be bare `sqld` HTTP or `libsql://…`

Plain `http://127.0.0.1:8080` works for sqld (in combination with the offline
flavor). `libsql://…` implies HTTPS/TLS — use it only against Turso Cloud.

## `sqlite://…` URLs are not translated

This driver does not map `sqlite://` to its file mode. Use a plain filename.

## Offline-write support is in beta (extension-side)

The sqld/Turso Cloud offline modes depend on the libSQL PHP extension's
offline machinery, which itself is beta. Upstream bugs surface here as they
appear in the extension.

## Nested transactions unsupported

The extension does not expose savepoints — nested `beginTransaction()` is not
supported.

## `prepare()` restrictions in offline mode (driver workarounds)

In offline mode, `prepare()` is refused so journaled statements cannot bypass
the journal — this driver uses `execute()`/`query()` paths; raw prepared SQL
strings should avoid `prepare()` in offline mode.

## `getColumnName()` requires dbal ≥ 4.1

Driver-level column introspection (for schema tooling) requires dbal 4.1+.
