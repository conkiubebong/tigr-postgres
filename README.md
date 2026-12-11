# tigr-postgres

Pure Tigr framing for PostgreSQL's extended query protocol. Encode SQL and its values separately and identify complete incoming frames in a caller-owned buffer.

## Capabilities

Install with `daomai install tigr-postgres`. Imports: `postgres`. No external Tigr packages. Verified targets: Windows x64 and Linux x64. See the [consumer example](#install-and-import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Encode an unnamed PostgreSQL Parse, Bind, Execute and Sync batch with text or NULL parameters | `Parameter`, `extended_query` | `postgres.tg` |
| Find the size of a complete reply frame in a caller-owned byte buffer | `frame_size` | `postgres.tg` |

The caller owns sockets, authentication, session encoding, TLS and row decoding.

## Install and import

```sh
daomai install tigr-postgres
```

The distribution exposes `postgres.tg` as `postgres` and has no runtime module dependencies. Save the example as `app.tg` and run `daomai run app.tg`.

```tigr
from postgres import Parameter, extended_query

# SELECT $1, supplied as bytes in the session's character encoding.
query: list[int] = [83, 69, 76, 69, 67, 84, 32, 36, 49]
data: list[int] = [104, 105]
params: list[Parameter] = [Parameter(data, False)]
packet: list[int] = extended_query(query, params, 4096)
print(len(packet))
```

- `extended_query` encodes unnamed Parse, Bind, Execute and Sync messages using text parameters. Set the null marker and pass an empty value for SQL NULL. An empty list return identifies invalid input or a batch that exceeds the caller's byte budget.
- `frame_size` returns the size of a complete frame, zero for partial input, or -1 for an invalid header or byte budget. Keep partial data for the next read, and consume complete frames using the returned length.

This release covers protocol framing. A connection driver still needs SSL, authentication, statement lifecycle and row decoding. The caller supplies the encoding used by the PostgreSQL session. The module performs no network I/O.

```sh
daomai run --strict --path . tests/protocol.tg
daomai build tests/protocol.tg --path . --release -o protocol-test
./protocol-test
```

On Windows use `protocol-test.exe` as the build output. Tested on Windows and Linux x64 with DaoMai 0.2.1.

References include the [PostgreSQL message formats](https://www.postgresql.org/docs/current/protocol-message-formats.html), [SQLx](https://github.com/transact-rs/sqlx), and [pgx](https://github.com/jackc/pgx). The source is available under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
## API reference

Import each symbol with `from postgres import <name>`.

| API | Behavior |
| --- | --- |
| `Parameter(data: list[int], is_null: bool)` | Hold one text-format bind value. Set `is_null=True` with `data=[]` for SQL `NULL`, or `is_null=False` with `data=[]` for empty text. |
| `extended_query(sql, values, max_bytes) -> list[int]` | Encode one unnamed Parse, Bind, Execute and Sync batch. Supply nonempty SQL and positional bind values in the session encoding. SQL and non-null text parameters reject NUL bytes. An invalid input or exhausted byte budget returns `[]`. |
| `frame_size(data, offset, max_bytes) -> int` | Inspect a frame at a zero-based byte offset. Return the complete length including the type byte, `0` if more bytes are needed, or `-1` if the type byte, encoded length, offset or budget is invalid. The complete length can equal `max_bytes`. |


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

