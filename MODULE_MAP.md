# Module map

Public API and dependency map for **tigr-postgres**, checked against `postgres.tg`.

- Distribution/import identifiers: `postgres`

## Capabilities

Install with `daomai install tigr-postgres`. Imports: `postgres`. No external Tigr packages. Verified targets: Windows x64 and Linux x64. See the [consumer example](README.md#install-and-import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Encode an unnamed PostgreSQL Parse, Bind, Execute and Sync batch with text or NULL parameters | `Parameter`, `extended_query` | `postgres.tg` |
| Find the size of a complete reply frame in a caller-owned byte buffer | `frame_size` | `postgres.tg` |

The caller owns sockets, authentication, session encoding, TLS and row decoding.

## Source ownership

- `postgres.tg`

## Public API

- `postgres.tg` — `Parameter(data: list[int], is_null: bool)`
- `postgres.tg` — `extended_query(sql: list[int], values: list[Parameter], max_bytes: int)`
- `postgres.tg` — `frame_size(data: list[int], offset: int, max_bytes: int)`

## Dependencies

- No import edges found.
