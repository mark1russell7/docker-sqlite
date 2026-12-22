# Change history

## 0.3.5

### Patch Changes

- Release the files that the current dependencies build. The shipped files differed from npm at the same version, and no code of the package changed (a dependency or tool update).

## 0.3.4

### Patch Changes

- 863180f: Each entry of `exports` has a `default` condition, so a resolver with no `import` condition finds the entry. CI runs the conventions check, and the typecheck examines the tests.
- 7fa7338: An automated dependency update changes the shipped files, so this PATCH ships them.

## 0.3.3

### Deprecations

- The query functions (`query`, `execute`, `execMultiple`, `lastInsertRowId` and `tableExists`), the migrations (`runMigrations`, `getMigrationStatus`, `rollbackMigration` and `createMigration`), their types and the entry `/pure` are deprecated. Their home is `@mark1russell7/sqlite`. Its entry `/portable` operates on a database of sql.js through `sqlJsConnection`.
- The README has the replacement of each function, and the move of a file that `runMigrations` migrated.
- The deprecation is in the documentation only. The functions keep their behavior, and they give no warning at run time. `withConnection` and `createConnection` are not deprecated.

## 0.3.2

### Corrections

- `withConnection`, `createConnection` and `save()` refuse a file in WAL mode with a side file: the WAL file (`<path>-wal`) or the shared-memory file (`<path>-shm`). They throw a `WalFileInUseError` (`code: "WAL_FILE_IN_USE"`) and do not read or write the file. Another connection, for example of `node:sqlite`, has such a file open, or it stopped before its close. sql.js reads only the main file. Before, a read did not see the rows of the WAL file. A write reported success, but the next checkpoint of the other connection wrote over it, and the row was lost with no error. The error names the path, the side file and the next step: use a driver that reads the WAL file, or close the other connection.
- A file in WAL mode with no side files works as before. SQLite removes both side files when the last connection closes cleanly. A file in rollback-journal mode works as before.
- Limits of the check: the check and the save are two steps, and sql.js takes no lock. A connection that ran no statement yet has no side file, so the check does not see it.

## 0.3.1

### Corrections

- The package does not contain `dist/.tsbuildinfo`. This file is the build cache of TypeScript. It is not for users. In 0.3.0 it added 43 KB of file names from the `node_modules` folder of the build.

## 0.3.0

### Breaking changes

- `withConnection` does not write over a file that changed during its callback. When the callback changed the database and the file changed, the call throws a `DatabaseFileChangedError` and writes nothing. Before, it wrote its old copy over the file, and the other changes were lost with no error. An example is a `save()` of `createConnection` in the callback for the same file. Another process can also write the file. To continue, use `withConnection` again and make the change again.

### Corrections

- A `save()` of `createConnection` skips the queue of the file only while a `withConnection` call for the same file is active. Work that the callback starts can save after the callback ended, for example in a timer. Before, such a save also skipped the queue, at the same time as the next `withConnection` call for the same file. That call then wrote over the save. In this version, the save waits in the queue of the file.

## 0.2.1

### New

- The entry `@mark1russell7/docker-sqlite/pure` has the query functions, the migrations and their types. It imports no Node.js module, so a browser bundle can use it with sql.js. The main entry does not change.
- The site at [mark1russell7.github.io/docker-sqlite](https://mark1russell7.github.io/docker-sqlite/) runs the package on real SQLite in the browser. A visitor edits the migrations, runs them and queries the rows. The log shows the SQL of each call.
- The `homepage` of the package is the site.

### Fixes

- The package needs `sql.js` 1.14.2 or later. The browser build of `sql.js` 1.14.0 binds each parameter of `db.run` as NULL. A browser bundle of `./pure` got this bug in `execute` and `runMigrations`. The Node.js build does not have the bug.
- A read-only call of `withConnection` on a missing database does not make a file with `sql.js` 1.15. Version 1.15 exports one page for an empty database, and the old check expected no bytes.

## 0.2.0

### Breaking changes

- The `save` of `createConnection` does not write over a file that changed after the connection loaded it or saved it last. It throws a `DatabaseFileChangedError` and writes nothing. Before, it wrote the old copy of the connection with its change, and the changes of the other connection or process were lost. A program that keeps one connection open while another connection, another process or the web UI writes the same file now gets this error. To continue, close the connection, open a new one and make the change again.

### New

- `DatabaseFileChangedError`, with `code: "DATABASE_FILE_CHANGED"` and `dbPath`.

### Corrections

- The `save` of `createConnection` runs in the queue of the file, one call at a time with `withConnection` and the other saves of this process. Before, it ran outside the queue. In a `withConnection` callback for the same file, it runs at once, so it cannot wait for itself.

## 0.1.1

### Corrections

- `runMigrations` runs each migration and its record in a savepoint. Before, a migration that failed after its first statement kept the changes of those statements and had no record: the next run failed with "table already exists". `rollbackMigration` does the same for a `down` script.
- A migration whose SQL controls transactions itself (`BEGIN`, `COMMIT`, `VACUUM`, `PRAGMA` and some others) runs as before, without the savepoint. In a transaction, these statements fail or do nothing.
- `query` gives the column names also for a result with no rows. Before, `columns` was empty for such a result.
- A save flushes the temporary file to the disk before the rename, so a power loss cannot leave an empty or partial database.
- Each save has a temporary file with a random name. Before, the name had only the process id and the time in milliseconds, so two saves in one millisecond could write the same file.
- A save writes the database file directly only when the rename fails because Windows holds the file open (`EPERM`, `EACCES` or `EBUSY`). Before, each error of the rename started this direct write, which is not atomic.

## 0.1.0

The first version on npm. Before, projects installed the package from GitHub (`github:mark1russell7/docker-sqlite`).

`@mark1russell7/docker-sqlite` gives Node.js a SQLite database with no native build. It uses sql.js (SQLite compiled to WebAssembly) and adds safe access to database files, queries, migrations, and an optional Docker Compose file for a web UI (sqlite-web).

### Functions

- `withConnection` loads a database file, runs a callback and saves the file. `createConnection` gives a database and a `save` function.
- `query`, `execute` and the other query helpers, with parameters.
- Migrations: `runMigrations`, `getMigrationStatus`, `rollbackMigration` and `createMigration`.
- `docker-compose.yml` starts sqlite-web on `127.0.0.1:8080`.

### Corrections

- Calls for one file run one at a time in a process, and a save writes a temporary file and renames it. Before, 50 concurrent inserts into one file kept 1 row.
- A save happens only when the database changed. Before, each call wrote the file: a read failed on a read-only file, a read wrote an old copy over the rows of another process, and a query of a missing file made an empty file.
- `execute` runs every statement of SQL without parameters, and counts all changes. With parameters, several statements are an error. Before, sql.js ran only the first statement and the call reported success.
- On Windows, two spellings of one path (upper and lower case) share one queue.
- The web UI is published on `127.0.0.1` only, not on every network interface.
- The types of sql.js come from `@types/sql.js`, so the types of the package resolve for its users. Before, a local declaration in `src` was not part of the build.
