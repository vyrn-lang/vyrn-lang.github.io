# Databases

Run SQL on SQLite, PostgreSQL and MySQL, read rows as records, and group changes in a transaction.

## Ask a question

`std/database/sqlite` opens a database file. `:memory:` is a database that exists only while the program runs:

```vyrn
import { print } from "std/io"
import { Database, row, sql, SqlError } from "std/database/sql"
import { Sqlite } from "std/database/sqlite"

@row
type Novel = { title: String, pages: Int64 }

fn longNovels(db: Sqlite, least: Int64) -> Result<Array<Novel>, SqlError> {
    let long = sql"SELECT title, pages FROM novels WHERE pages >= \{least}"
    return db.query(long)?.records<Novel>()
}

fn run() -> Result<Unit, SqlError> {
    let db = Sqlite.open(":memory:")?
    db.query(sql"CREATE TABLE novels (title TEXT, pages INTEGER)")?
    db.query(sql"INSERT INTO novels VALUES (\{"Dune"}, \{612}), (\{"Emma"}, \{474})")?
    for novel in longNovels(db, 500)? {
        print("\{novel.title}: \{novel.pages} pages")
    }
    return Ok(print("done"))
}

fn main() -> Int64 {
    if let Err(e) = run() {
        print("the database failed: \{e}")
        return 1
    }
    return 0
}
```

1. `@row` Writes the code that reads a row as a `Novel`. The columns have the names of the fields.
2. `\{least}` Sent to the database as a value, never as part of the SQL.
3. `records<Novel>()` One record for each row.

```console
$ vyrn run site/guide/sqlite.vyrn
Dune: 612 pages
done
```

Because each `\{ }` is a value, text from a user cannot change the query.

## What a query returns

`query` returns `Rows`. These methods read them:

| Method | Result |
| --- | --- |
| `records<Novel>()` | all rows, as an array of records |
| `first<Novel>()` | the first row, or `None` |
| `values<String>()` | the values of the only column |
| `value<Int64>()` | the only value of the only row, such as a `count(*)` |

`changed` is the number of rows that the query wrote.

A column that can be `NULL` is read into an `Option`.

## When a query fails

| Error | Cause |
| --- | --- |
| `SqlOffline` | the database cannot be reached |
| `SqlConstraint` | the change breaks a rule of a table, such as `UNIQUE` |
| `SqlRefused` | any other refusal, such as a mistake in the SQL |
| `SqlMismatch` | the answer does not fit the type it is read as |

## All changes or none

`transaction` keeps its changes only if the function returns `Ok`. Ada has 50 here and tries to pay 80:

```vyrn
import { print } from "std/io"
import { Database, sql, SqlConstraint, SqlError } from "std/database/sql"
import { Sqlite } from "std/database/sqlite"

fn add(db: Sqlite, name: String, amount: Int64) -> Result<Int64, SqlError> {
    let change = sql"UPDATE accounts SET held = held + \{amount} WHERE name = \{name}"
    return Ok(db.query(change)?.changed)
}

fn pay(db: Sqlite, from: String, to: String, amount: Int64) -> Result<Int64, SqlError> {
    return db.transaction(tx -> {
        add(tx, to, amount)?
        return add(tx, from, 0 - amount)
    })
}

fn run() -> Result<Int64, SqlError> {
    let db = Sqlite.open(":memory:")?
    db.query(sql"CREATE TABLE accounts (name TEXT, held INTEGER CHECK (held >= 0))")?
    db.query(sql"INSERT INTO accounts VALUES ('Ada', 50), ('Bob', 0)")?
    if let Err(SqlConstraint(code, why)) = pay(db, "Ada", "Bob", 80) {
        print("not paid: \{why}")
    }
    return db.query(sql"SELECT held FROM accounts WHERE name = 'Bob'")?.value<Int64>()
}

fn main() -> Int64 {
    if let Ok(held) = run() {
        print("Bob has \{held}")
    }
    return 0
}
```

1. `db.transaction(tx` Starts the transaction. `tx` is the database inside it.
2. `add(tx, to, amount)` Bob receives the money first.
3. `0 - amount` This breaks the rule `held >= 0`. The function returns the error, and Bob's change is undone.
4. `SqlConstraint(code, why)` The reason, in the words of the database.

```console
$ vyrn run site/guide/sqlmove.vyrn
not paid: CHECK constraint failed: held >= 0
Bob has 0
```

## PostgreSQL and MySQL

A server is opened by its address. The queries are the same, with `await` before them:

```vyrn
import { env } from "std/env"
import { Postgres } from "std/database/postgres"
import { Database, sql, SqlError } from "std/database/sql"

let db: Postgres = Postgres.at(env("DATABASE_URL") ?? "postgres://app@localhost/shop")

export fn bookCount() -> Result<Int64, SqlError> {
    return (await db.query(sql"SELECT count(*) FROM books"))?.value<Int64>()
}
```

1. `let db: Postgres` One value for the whole program. It holds up to ten connections and gives each query a free one.
2. `env("DATABASE_URL")` Keeps the password out of the code.
3. `await db.query` Other tasks run during the wait.

For MySQL and MariaDB, use `MySql.at("mysql://...")` from [std/database/mysql](https://vyrn-lang.github.io/docs/std/database/mysql.html).

- `Postgres.at` opens no connection. A wrong address is the error of the first query.
- A connection to another machine is encrypted, and the certificate of the server is checked.
- Inside `transaction`, run the queries on `tx`. A query on `db` takes another connection and is not part of it.

## What you need

| Database | On your machine |
| --- | --- |
| SQLite | the library `sqlite3` and `clang`. Windows already has the library |
| PostgreSQL, MySQL | nothing. The drivers are written in Vyrn |

A program in a browser cannot open any of them. It asks a [server](https://vyrn-lang.github.io/web/api.html).

---

From https://vyrn-lang.github.io/guide/databases.html — generated by `site/export.vyrn` from the Vyrn repository.
