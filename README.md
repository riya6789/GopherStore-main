# Gopher Store

Gopher Store is a lightweight relational database implemented in Go. It provides table-based storage, B-tree indexing, persistent storage, and transaction management.

## Features

- **Table Management:** Create tables with named columns and defined data types.
- **Data Types:** Supports `INT64` and `BYTES`.
- **Primary Keys:** Supports a single primary key per table.
- **Secondary Indexes:** Supports single-column and composite indexes.
- **B-Tree Storage:** Uses B-trees for record storage, indexed lookups, and range queries.
- **Persistent Storage:** Uses memory-mapped files to store database pages on disk.
- **Transactions:** Supports explicit transactions with commit and abort operations.
- **Concurrent Access:** Supports concurrent readers and serialized write transactions.
- **Query Operations:** Supports record lookup, range queries, and column-based filtering.

## Installation

**Prerequisites**
- Go 1.23.2 or newer.

**Build**

```bash
go build -o gopherstore.exe .
```

**Run (Windows)**

```powershell
.\gopherstore.exe
```

The database creates and uses `database.db` in the current working directory.

## Supported Commands

| Command | Description |
|---|---|
| `CREATE` | Create a table and define its columns and indexes |
| `INSERT` | Insert a record |
| `GET` | Retrieve records using index lookup, range query, or column filtering |
| `UPDATE` | Update an existing record |
| `DELETE` | Delete a record |
| `BEGIN` | Start a transaction |
| `COMMIT` | Commit the current transaction |
| `ABORT` | Roll back the current transaction |
| `HELP` | Display available commands |
| `EXIT` | Close the database and exit |

Commands use an interactive prompt to collect table definitions, column values, and query parameters.

## License

Released under the MIT License.