# Module map

Public API and dependency map for **tigr-postgres**, checked against `postgres.tg`.

- Distribution/import identifiers: `postgres`

## Source ownership

- `postgres.tg`

## Public API

- `postgres.tg` — `Parameter(data: list[int], is_null: bool)`
- `postgres.tg` — `extended_query(sql: list[int], values: list[Parameter], max_bytes: int)`
- `postgres.tg` — `frame_size(data: list[int], offset: int, max_bytes: int)`

## Dependencies

- No import edges found.
