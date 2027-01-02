# Records and methods

Group values in a record, add methods to its type, and derive one record type from another.

## Records

```vyrn
import { print } from "std/io"

type Named = { name: String }
type User = { name: String, age: Int64 }

fn greet(who: Named) -> String {
    return "hello, \{who.name}"
}

fn main() -> Int64 {
    let user = User { name: "Ada", age: 36 }
    print(greet(user))

    let mut older = user.copy()
    older.age += 1
    print("\{user.age}, then \{older.age}")
    return 0
}
```

Built output:

```
hello, Ada
36, then 37
```

1. `fn greet` Takes any record with a `name` that is a `String`.
2. `let user` The same value as `User("Ada", 36)`, with the fields in the order of the declaration.
3. `greet(user)` Compiles although a `User` has one field more. The two types need no declared relation.
4. `user.copy()` Without `copy`, the record would move to `older`, and `user` could not be used again.
5. `older.age += 1` Changing a field requires `let mut`.

Inside an array, the fields have to be the same. An `Array<User>` is not an `Array<Named>`.

[Ownership](https://vyrn-lang.github.io/guide/ownership.html) covers moves and copies.

## Methods

A method is a function in an `impl` block:

```vyrn
import { print } from "std/io"

type Account = { owner: String, cents: Int64 }

impl Account {
    fn forOwner(owner: String) -> Account {
        return Account { owner: owner.copy(), cents: 0 }
    }

    fn deposit(modify self, cents: Int64) {
        self.cents += cents
    }

    fn line(self) -> String {
        return "\{self.owner} has \{self.cents} cents"
    }
}

fn main() -> Int64 {
    let mut account = Account.forOwner("Ada")
    account.deposit(250)
    account.deposit(50)
    print(account.line())
    return 0
}
```

Built output:

```
Ada has 300 cents
```

1. `fn forOwner` Has no `self` and is called on the type, here as a constructor.
2. `fn deposit` Changes the account. The variable needs `let mut`.
3. `fn line` Reads the account.

A method with `consume self` takes the record over, and the caller cannot use it afterwards.

Fields are private to their file unless `export` stands before them. [Modules](https://vyrn-lang.github.io/guide/modules.html#export) shows how another file uses a type.

## A type from another type

```vyrn
import { print } from "std/io"

type User = { name: String, email: String, password: String }

type Public = Omit<User, password>

type Login = Pick<User, email, password>

fn card(p: Public) -> String {
    return "\{p.name} <\{p.email}>"
}

fn canLogIn(l: Login) -> Bool {
    return l.password.byteLength >= 8
}

fn main() -> Int64 {
    let ada = User { name: "Ada", email: "ada@example.com", password: "analytical" }
    print(card(ada))
    print("can log in: \{canLogIn(ada)}")
    return 0
}
```

Built output:

```
Ada <ada@example.com>
can log in: true
```

1. `type Public` All fields except `password`.
2. `type Login` Only these two fields.
3. `card(ada)` A `User` has the fields of a `Public`, and no conversion is needed.

When a field of `User` changes its type, the derived types follow. Two more forms exist:

| Type | Fields |
| --- | --- |
| `Merge<A, B>` | those of both records |
| `Partial<T>` | the same as `T`, each one an `Option` |

## Compare records

Records work with these three without an `impl`, if all their fields do:

| Code | Effect |
| --- | --- |
| `a == b` | compares field by field |
| `print(ada)` | prints `User { name: Ada, age: 36 }` |
| `Map<User, String>` | uses the record as a key |

A record that contains a function has none of them. [Protocols](https://vyrn-lang.github.io/guide/protocols.html#derive) shows how to choose your own.

## Values without a name

A tuple groups values by position. It suits a function that returns two results:

```vyrn
import { print } from "std/io"

fn divide(a: Int64, b: Int64 where value != 0) -> (Int64, Int64) {
    return (a / b, a % b)
}

fn main() -> Int64 {
    let (boxes, left) = divide(17, 5)
    print("\{boxes} boxes, \{left} left")

    let both = divide(20, 6)
    print(both.1)
    return 0
}
```

Built output:

```
3 boxes, 2 left
2
```

1. `let (boxes, left)` Takes the tuple apart.
2. `both.1` The second value.

Tuples can be compared, printed and used as map keys. They have no JSON form.

For more than two or three values, a record with named fields is easier to read.

## A field worked out on demand

A `lazy` field stores a function, and reading the field calls it. This suits a part of a record that is slow to compute and rarely read.

```vyrn
import { print } from "std/io"

type Article = { title: String, body: lazy String }

fn load(id: Int64) -> String {
    print("loading \{id}")
    return "text of article \{id}"
}

fn main() -> Int64 {
    let page = Article { title: "One", body: () -> load(1) }
    print(page.title)
    print(page.body)
    return 0
}
```

Built output:

```
One
loading 1
text of article 1
```

1. `body: lazy String` Read like any other field.
2. `() -> load(1)` Not called yet.
3. `print(page.body)` Loads the text. A second read would load it again; read it into a `let` to have it twice.

---

From https://vyrn-lang.github.io/guide/records.html — generated by `site/export.vyrn` from the Vyrn repository.
