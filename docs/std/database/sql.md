# std/database/sql

SQL queries whose values never become SQL text, and typed rows from what
a database answers. `std/database/sqlite`, `std/database/postgres` and `std/database/mysql` run them.

## SqlNull

`type`, at line 8.

```vyrn
type SqlNull = {}
```

SQL's `NULL`.

## SqlBool

`type`, at line 11.

```vyrn
type SqlBool = { export value: Bool }
```

A truth value.

## SqlInt

`type`, at line 14.

```vyrn
type SqlInt = { export value: Int64 }
```

An integer.

## SqlFloat

`type`, at line 17.

```vyrn
type SqlFloat = { export value: Float64 }
```

A floating-point number.

## SqlText

`type`, at line 21.

```vyrn
type SqlText = { export value: String }
```

Text, and every value with no form of its own here, such as a date or a
`numeric`, as the database writes it.

## SqlBytes

`type`, at line 24.

```vyrn
type SqlBytes = { export value: Array<UInt8> }
```

Bytes.

## SqlValue

`type`, at line 27.

```vyrn
type SqlValue = SqlNull | SqlBool | SqlInt | SqlFloat | SqlText | SqlBytes
```

One value a query sends or a database answers.

## SqlOffline

`type`, at line 30.

```vyrn
type SqlOffline = { export why: String }
```

The database cannot be reached, or the connection to it ended.

## SqlConstraint

`type`, at line 34.

```vyrn
type SqlConstraint = { export code: String, export why: String }
```

The query breaks a rule of a table: a unique, foreign key, not null or check
constraint. `code` is the database's own.

## SqlRefused

`type`, at line 37.

```vyrn
type SqlRefused = { export code: String, export why: String }
```

The database refuses the query. `code` is its own.

## SqlMismatch

`type`, at line 40.

```vyrn
type SqlMismatch = { export why: String }
```

The answer does not fit the type it is read as.

## SqlError

`type`, at line 43.

```vyrn
type SqlError = SqlOffline | SqlConstraint | SqlRefused | SqlMismatch
```

Why a query gave no answer.

## SqlQuery

`type`, at line 58.

```vyrn
type SqlQuery = { text: String, places: Array<Int64>, export values: Array<SqlValue> }
```

A query or a part of one: its SQL with a `?` for each value, the byte where each of
these stands, and the values. `sql` makes one.

## ToSql

`protocol`, at line 62.

```vyrn
protocol ToSql {
    fn toSql(self) -> SqlQuery
}
```

A type that a hole of a `sql` literal takes. A type of your own writes the
SQL that stands for it: `return sql"\{self.id}"`.

## FromSql

`protocol`, at line 67.

```vyrn
protocol FromSql {
    fn fromSql(v: consume SqlValue) -> Result<Self, String>
}
```

A type that a column is read as, or why the value is none.

## FromRow

`protocol`, at line 72.

```vyrn
protocol FromRow {
    /// The columns it reads, in the order it takes them.
    fn columns() -> Array<String>
    /// The value of the row that `r` stands at.
    fn fromRow(r: modify RowReader) -> Result<Self, SqlError>
}
```

A type that a row is read as. `@row` before a record writes its impl.

## Database

`protocol`, at line 93.

```vyrn
protocol Database {
    /// Runs one statement. Each value is a hole: a place that the text writes
    /// itself, and a second statement, are refused.
    fn query(self, q: SqlQuery) -> Result<Rows, SqlError>

    /// Runs `work` as one change: every query it runs on the database it is given
    /// holds, or none does if it answers `Err`. A transaction in a transaction is a
    /// part of it that can fail alone.
    fn transaction<T>(self, work: fn(Self) -> Result<T, SqlError>) -> Result<T, SqlError>
}
```

A database that answers SQL: `Sqlite`, `Postgres`, `MySql`, or a type of your
own. A function that takes any of them writes `await`, since a server has to
be waited for; with `Sqlite` it finishes at once.

```vyrn
import { Database, SqlError, sql } from "std/database/sql"

fn move<D: Database>(db: D, from: Int64, to: Int64, n: Int64) -> Result<Int64, SqlError> {
    return await db.transaction(tx -> {
        await tx.query(sql"UPDATE accounts SET held = held - \{n} WHERE id = \{from}")?
        return Ok((await tx.query(sql"UPDATE accounts SET held = held + \{n} WHERE id = \{to}"))?.changed)
    })
}
```

## sql

`fn`, at line 121.

```vyrn
fn sql(parts: Array<String>, holes: consume Array<SqlQuery>) -> SqlQuery
```

The query of a `sql` literal. A hole is data: the database gets it beside
the SQL, so no input changes what the query does. A hole that holds a
`SqlQuery` puts that query there with its values.

```vyrn
import { SqlQuery, sql } from "std/database/sql"

fn adults(city: Option<String>) -> SqlQuery {
    let place = match city { Some(c) => sql"city = \{c}", None => sql"true" }
    return sql"SELECT name FROM users WHERE age >= \{18} AND \{place}"
}
```

## SqlQuery.hole

`fn`, at line 134.

```vyrn
fn hole<T: ToSql>(x: T) -> SqlQuery
```

What the hole of a `sql` literal makes of `x`.

## SqlQuery.add

`fn`, at line 139.

```vyrn
fn add(modify self, more: consume SqlQuery)
```

Adds `more` at the end.

## SqlQuery.marked

`fn`, at line 151.

```vyrn
fn marked(self, mark: String, numbered: Bool) -> String
```

The SQL as a database reads it: `mark` stands for each value, with its
number from 1 if `numbered`.

## listed

`fn`, at line 173.

```vyrn
fn listed<T: ToSql>(items: Array<T>) -> SqlQuery
```

`items` with a comma between each two, for `IN (\{listed(ids)})` or a list
of columns. An empty list is `NULL`, which `IN` finds nothing in.

## sqlName

`fn`, at line 190.

```vyrn
fn sqlName(name: String) -> SqlQuery
```

`name` as the name of a table or a column, quoted, for a name the program
chooses as it runs.

## Rows

`type`, at line 332.

```vyrn
type Rows = {
    export columns: Array<String>,
    cells: Array<SqlValue>,
    export changed: Int64,
}
```

What a query answered. `changed` is how many rows it wrote.

## Rows.records

`fn`, at line 371.

```vyrn
fn records<T: FromRow>(consume self) -> Result<Array<T>, SqlError>
```

Each row as a `T`. The query names the columns that `T` reads, in any
order, and may answer more.

## Rows.first

`fn`, at line 388.

```vyrn
fn first<T: FromRow>(consume self) -> Result<Option<T>, SqlError>
```

The first row as a `T`, or `None` if the query found none.

## Rows.values

`fn`, at line 394.

```vyrn
fn values<T: FromSql>(consume self) -> Result<Array<T>, SqlError>
```

The values of the only column.

## Rows.value

`fn`, at line 409.

```vyrn
fn value<T: FromSql>(consume self) -> Result<T, SqlError>
```

The only value of the only row, as `SELECT count(*)` answers.

## RowReader

`type`, at line 430.

```vyrn
type RowReader = { rows: Rows, order: Array<Int64>, at: Int64, next: Int64 }
```

A row being read, for a `FromRow` impl: it hands out the columns in the
order `FromRow.columns` lists them.

## RowReader.take

`fn`, at line 434.

```vyrn
fn take<T: FromSql>(modify self) -> Result<T, SqlError>
```

The next column's value.

## RowReader.kept

`fn`, at line 446.

```vyrn
fn kept<T>(self, x: consume Option<T>) -> Result<T, SqlError>
```

The value `x` of the column taken last, or that it breaks the rule of
its type.

## RowReader.refused

`fn`, at line 453.

```vyrn
fn refused(self, why: String) -> SqlError
```

## Column

`type`, at line 460.

```vyrn
type Column = { export name: String }
```

The name of the column that a field is read from, if it is not the
field's own.

## row

`fn`, at line 516.

```vyrn
gen fn row(t: TypeCode, iface: ModuleInterface) -> Code
```

Reads a row into the record it stands before: each field from the column of
its name, or of the name that a `@Column` before the field gives. A field of
a refinement type takes the values its rule accepts, and `Option` takes
`NULL`.

```vyrn
import { Column, row } from "std/database/sql"

@row
type User = {
    id: Int64,
    email: Option<String>,
    @Column { name: "created_at" }
    created: String,
}
```

---

From https://vyrn-lang.github.io/docs/std/database/sql.html — generated by `site/export.vyrn` from the Vyrn repository.
