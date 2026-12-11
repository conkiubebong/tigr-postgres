# tigr-postgres

Encode PostgreSQL extended queries and identify complete protocol frames in pure Tigr. Implements the PostgreSQL v3 frontend protocol wire format; bring your own TCP connection (e.g. via tigr-net).

## Install

```
daomai install tigr-postgres
```

## Quick start

```tigr
import postgres

# Build a parameterized query frame (Parse + Bind + Execute + Sync)
sql_bytes: list[int] = "SELECT * FROM users WHERE id = $1".encode_utf8z()[:-1]
param: postgres.Parameter = postgres.Parameter([ord("4"), ord("2")], False)
frame = postgres.extended_query(sql_bytes, [param], 65536)
# Send `frame` over a tigr-net Conn

# Identify complete frames from an incoming buffer
buf: list[int] = ...  # bytes received from PostgreSQL
size = postgres.frame_size(buf, 0, 65536)
if size > 0:
    # buf[0:size] is a complete frame
    pass
elif size == 0:
    # incomplete — wait for more data
    pass
else:
    # size == -1: invalid header
    pass
```

## API

### `extended_query(sql: list[int], values: list[Parameter], max_bytes: int) -> list[int]`
Encode an unnamed Parse, Bind, Execute and Sync batch for a parameterized query. `sql` is the SQL text as UTF-8 bytes with positional parameters (`$1`, `$2`, ...). `values` are the parameter values in order. Returns the encoded bytes, or an empty list when input exceeds `max_bytes` or is invalid.

### `frame_size(data: list[int], offset: int, max_bytes: int) -> int`
Identify a complete PostgreSQL protocol frame starting at `offset` in `data`. Returns the total frame size (including the type byte) when complete, 0 when more data is needed, or -1 for an invalid header or size limit exceeded.

### `Parameter`
A PostgreSQL text-format parameter value or SQL NULL. Constructor: `Parameter(data: list[int], is_null: bool)`. For a NULL value pass an empty `data` list and `is_null=True`.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
