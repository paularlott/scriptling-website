---
description: Python-compatible sqlite3 (DB-API 2.0) module built on the SQLite plugin, connections, cursors, Row, transactions and exceptions.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/databases/sqlite3/
sources:
    - resource: https://scriptling.dev/reference/libraries/databases/sqlite3/
status: stable
tags:
    - libraries
    - databases
    - sqlite
title: sqlite3
type: API Reference
---
# sqlite3

The `sqlite3` module is the Python standard library's SQLite interface (DB-API 2.0, PEP 249), so code written for Python's `sqlite3` runs unchanged: `connect()`, cursors, `?` and `:name` parameters, `fetchone()`/`fetchall()`, `sqlite3.Row`, implicit transactions with `commit()`/`rollback()`, and the DB-API exception classes. It is a layer over the [SQLite plugin](https://scriptling.dev/okf/scriptling-libraries/databases/sqlite.md) and exists only where that plugin is loaded.

```python
import sqlite3

con = sqlite3.connect(":memory:")
cur = con.cursor()
cur.execute("create table people (id integer primary key, name text, score real)")
cur.executemany("insert into people (name, score) values (?, ?)", [("ada", 9.5), ("grace", 8.0)])
con.commit()

for row in con.execute("select id, name, score from people order by id"):
    print(row)
con.close()
```

Expected output:

```text
(1, 'ada', 9.5)
(2, 'grace', 8.0)
```

Use `sqlite3` to run existing Python code or when you want the DB-API shape (tuples, cursors, Python's transaction rules). Use [scriptling.sqlite](https://scriptling.dev/okf/scriptling-libraries/databases/sqlite.md) for dict rows, explicit `begin()` transactions, streaming cursors and the [ORM](https://scriptling.dev/okf/scriptling-libraries/databases/orm.md).

## Available Functions

| Function / attribute | Description |
|----------------------|-------------|
| `connect(database, timeout=5.0, detect_types=0, isolation_level="DEFERRED", check_same_thread=True, factory=None, cached_statements=128, uri=False)` | Open a database and return a `Connection` |
| `complete_statement(statement)` | `True` if the text ends with a complete SQL statement |
| `Connection`, `Cursor`, `Row` | The DB-API classes |
| `sqlite_version`, `sqlite_version_info` | Version of the SQLite library the plugin uses, e.g. `"3.54.1"`, `(3, 54, 1)` |
| `paramstyle`, `apilevel`, `threadsafety` | `"qmark"`, `"2.0"`, `1` |
| `version`, `version_info` | The DB-API module version, `"2.6.0"` |
| `PARSE_DECLTYPES`, `PARSE_COLNAMES` | `1`, `2` (accepted; type detection is not performed) |
| `Warning`, `Error`, `InterfaceError`, `DatabaseError`, `DataError`, `OperationalError`, `IntegrityError`, `InternalError`, `ProgrammingError`, `NotSupportedError` | The DB-API exceptions, with Python's hierarchy |

## Functions

### `connect(database, timeout=5.0, detect_types=0, isolation_level="DEFERRED", check_same_thread=True, factory=None, cached_statements=128, uri=False)`

Opens a SQLite database and returns a [`Connection`](#connection).

**Parameters:**
- `database` (`str` or path-like): The database file, or `":memory:"` for a private in-memory database (always allowed).
- `timeout` (`float`): Seconds a statement waits for a lock held by another connection. Default: `5.0`.
- `isolation_level` (`str` or `None`): How implicit transactions begin: `"DEFERRED"` (default), `"IMMEDIATE"`, `"EXCLUSIVE"` or `""` (deferred); `None` turns implicit transactions off (autocommit).
- `uri` (`bool`): Treat `database` as a `file:` URI (for example `"file:app.db?mode=ro"`). Without it, a name starting with `file:` is an ordinary file name, as in Python.
- `factory` (callable or `None`): A `Connection` subclass to construct instead.
- `detect_types`, `check_same_thread`, `cached_statements`: Accepted for compatibility; they have no effect.

**Returns:** `Connection`.

**Raises:**
- The host's path refusal, exactly as [`scriptling.sqlite.connect`](https://scriptling.dev/okf/scriptling-libraries/databases/sqlite.md#functions) raises it, when the file is outside the allowed paths.
- `OperationalError` when the database cannot be opened.
- `ValueError` for an unknown `isolation_level`.

```python
import sqlite3

con = sqlite3.connect(":memory:", isolation_level=None)   # autocommit
con.execute("create table kv (k text primary key, v text)")
con.execute("insert into kv values (?, ?)", ("colour", "teal"))
print(con.in_transaction)
print(con.execute("select v from kv where k = :key", {"key": "colour"}).fetchone()[0])
```

Expected output:

```text
False
teal
```

### `complete_statement(statement)`

Returns `True` if `statement` ends with a complete SQL statement: a `;` outside string literals, quoted identifiers, comments and trigger bodies. It does not check the syntax.

```python
import sqlite3

print(sqlite3.complete_statement("select 1;"))
print(sqlite3.complete_statement("select ';'"))
```

Expected output:

```text
True
False
```

## Connection

| Member | Description |
|--------|-------------|
| `cursor(factory=None)` | Return a new `Cursor` |
| `execute(sql, parameters=())`, `executemany(sql, seq)`, `executescript(script)` | Create a cursor, call its method and return the cursor |
| `commit()` | Commit the open transaction (does nothing when none is open) |
| `rollback()` | Roll back the open transaction |
| `close()` | Close the connection; changes not committed are discarded |
| `row_factory` | `None` (rows are tuples), `sqlite3.Row`, or any `factory(cursor, row_tuple)` callable |
| `text_factory` | Accepted; text is always returned as `str` |
| `isolation_level` | Read and set; setting `None` commits an open transaction |
| `in_transaction` | `True` while a transaction is open |
| `total_changes` | Rows inserted, changed or deleted since the connection opened |
| `with connection:` | Commits when the block succeeds, rolls back when it raises; the connection stays open |

### Transactions

The rules are Python's (its default, "legacy" transaction control): `INSERT`, `UPDATE`, `DELETE` and `REPLACE` open a transaction when none is open, and it lasts until `commit()` or `rollback()`. Other statements (`SELECT`, `CREATE TABLE`, ...) run in autocommit mode unless a transaction is open. `close()` without `commit()` discards the changes. With `isolation_level=None` nothing is opened implicitly and you can run `BEGIN` / `COMMIT` / `ROLLBACK` yourself.

```python
import sqlite3

con = sqlite3.connect(":memory:")
con.execute("create table accounts (name text, balance int)")
con.execute("insert into accounts values ('ada', 100)")
print(con.in_transaction)
con.commit()

try:
    with con:
        con.execute("update accounts set balance = balance - 150 where name = 'ada'")
        raise ValueError("insufficient funds")
except ValueError:
    pass
print(con.execute("select balance from accounts").fetchone())
```

Expected output:

```text
True
(100,)
```

## Cursor

| Member | Description |
|--------|-------------|
| `execute(sql, parameters=())` | Run one statement; `parameters` is a sequence for `?` placeholders or a dict for `:name` (also `@name`, `$name`). Returns the cursor. |
| `executemany(sql, seq_of_parameters)` | Run an `INSERT`/`UPDATE`/`DELETE`/`REPLACE` once per parameter set |
| `executescript(script)` | Commit an open transaction, then run every statement in `script` (its own `BEGIN`/`COMMIT` included) |
| `fetchone()` | Next row, or `None` |
| `fetchmany(size=cursor.arraysize)` | Up to `size` rows |
| `fetchall()` | All remaining rows |
| `for row in cursor` | Iterate the rows |
| `description` | One 7-tuple `(name, None, None, None, None, None, None)` per column; `None` for statements without result columns |
| `rowcount` | Rows changed by the last DML statement (summed by `executemany`), `-1` otherwise |
| `lastrowid` | Row id of the last row inserted by `INSERT`/`REPLACE` through `execute()`; `None` before |
| `arraysize` | Default `fetchmany()` size, `1` |
| `connection` | The cursor's connection |
| `close()` | Close the cursor; using it afterwards raises `ProgrammingError` |
| `setinputsizes()`, `setoutputsize()` | Accepted, do nothing |

Values map as in Python: `None` ↔ `NULL`, `int` ↔ `INTEGER`, `float` ↔ `REAL`, `str` ↔ `TEXT`, `bytes` ↔ `BLOB`; `True`/`False` are stored as `1`/`0`.

```python
import sqlite3

con = sqlite3.connect(":memory:")
cur = con.execute("create table files (id integer primary key, name text, data blob)")
cur.execute("insert into files (name, data) values (?, ?)", ("logo.png", b"\x89PNG"))
print(cur.lastrowid, cur.rowcount)
cur.execute("select name, data from files")
print([d[0] for d in cur.description])
print(cur.fetchall())
```

Expected output:

```text
1 1
['name', 'data']
[('logo.png', b'\x89PNG')]
```

### `sqlite3.Row`

Set `connection.row_factory = sqlite3.Row` (or a cursor's `row_factory`) to get rows that support index access, case-insensitive access by column name, `keys()`, `len()`, iteration and equality.

```python
import sqlite3

con = sqlite3.connect(":memory:")
con.row_factory = sqlite3.Row
con.execute("create table people (name text, age int)")
con.execute("insert into people values ('ada', 36)")
row = con.execute("select name, age from people").fetchone()
print(row["name"], row["AGE"], row[1], row.keys(), tuple(row))
```

Expected output:

```text
ada 36 36 ['name', 'age'] ('ada', 36)
```

## Exceptions

Errors from SQLite are raised as the DB-API class Python uses for their result code: a constraint violation is an `IntegrityError`, a missing table or a syntax error an `OperationalError`, a misuse of the API (wrong number of parameters, a closed connection, two statements in `execute()`) a `ProgrammingError`. As in Python 3.11+, exceptions from SQLite carry `sqlite_errorcode` and `sqlite_errorname`.

```text
Exception
├── Warning
└── Error
    ├── InterfaceError
    └── DatabaseError
        ├── DataError
        ├── OperationalError
        ├── IntegrityError
        ├── InternalError
        ├── ProgrammingError
        └── NotSupportedError
```

```python
import sqlite3

con = sqlite3.connect(":memory:")
con.execute("create table users (email text unique)")
con.execute("insert into users values ('ada@example.com')")
try:
    con.execute("insert into users values ('ada@example.com')")
except sqlite3.IntegrityError as e:
    print("IntegrityError:", e, e.sqlite_errorname)

try:
    con.execute("select * from missing")
except sqlite3.DatabaseError as e:
    print(type(e).__name__ + ":", e)
```

Expected output:

```text
IntegrityError: UNIQUE constraint failed: users.email SQLITE_CONSTRAINT_UNIQUE
OperationalError: no such table: missing
```

## Security Considerations

`sqlite3` is not a built-in and not part of the standard library: it is a companion module of the SQLite database plugin and is registered exactly where `scriptling.sqlite` is.

- **Compiled in** (the default `scriptling` build, or the `plugin_sqlite` build tag): registered with the plugin by `plugin.RegisterLibraries` / `RegisterLibrariesConfigured`.
- **Embedded**: `sqlite.RegisterInProcess(p, policy)` from `plugins/sqlite` registers `scriptling.sqlite` and `sqlite3` together.
- **External plugin**: the `sqlite` plugin executable declares `sqlite3` as a companion module; the host registers it when it loads the plugin, provided no library of that name is already registered (a plugin never replaces one).
- **No plugin** (`scriptling-slim`, or a host that registers none): `import sqlite3` fails as an unknown library.

Databases are opened through the plugin, under the same policy as `scriptling.sqlite`: a file must be inside the host's allowed paths (`--allowed-paths`), and a path outside them is refused with the same error `scriptling.sqlite.connect()` raises, which `except sqlite3.Error` does not catch. `":memory:"` databases need no permission. `ATTACH DATABASE` and `VACUUM INTO` are held to the same allowed paths. See [Database Libraries](https://scriptling.dev/okf/scriptling-libraries/databases.md#availability) and [Library Registration](https://scriptling.dev/okf/scriptling-docs/go-integration/library-registration.md).

## Python Compatibility

- Results are read in full when a statement runs, so a very large `SELECT` is held in memory. For streaming, use [`scriptling.sqlite`](https://scriptling.dev/okf/scriptling-libraries/databases/sqlite.md#streaming-large-results)'s `query_iter()`.
- Transactions follow Python's default (legacy) transaction control. The `autocommit` parameter of Python 3.12 is not supported; use `isolation_level=None` for autocommit. Savepoints work when issued as SQL, but statements that end a transaction are tracked only for `BEGIN`, `COMMIT`, `END`, `ROLLBACK`, `SAVEPOINT` and `RELEASE` written at the start of a statement.
- `detect_types`, adapters and converters (`register_adapter`, `register_converter`) are not supported; values come back with SQLite's storage types.
- `text_factory` is accepted but text is always `str`.
- Not available: `create_function`, `create_aggregate`, `create_collation`, `set_authorizer`, `set_progress_handler`, `set_trace_callback`, `enable_load_extension`, `backup`, `iterdump`, `blobopen`, `interrupt`, `Blob`, `PrepareProtocol`.
- `executemany()` accepts only DML statements, as Python 3.12+ does.
- `check_same_thread` is ignored: a connection is safe to use from [concurrent.futures](https://scriptling.dev/okf/scriptling-libraries/runtime/concurrent.futures.md) workers, whose calls are serialized.
- In external plugin mode the plugin must be loaded under its own name, `scriptling.sqlite` (as the CLI's discovery does).

## See Also

- [scriptling.sqlite](https://scriptling.dev/okf/scriptling-libraries/databases/sqlite.md): the plugin's native API: dict rows, `begin()`, streaming cursors
- [Relational ORM](https://scriptling.dev/okf/scriptling-libraries/databases/orm.md): generated queries over a `scriptling.sqlite` connection
- [Database Libraries](https://scriptling.dev/okf/scriptling-libraries/databases.md): choosing a backend and deployment shape
