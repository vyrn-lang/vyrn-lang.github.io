# Records and methods

Group values in a record, give the type its own functions, and make one record type from another.

## Records

A record type lists its fields. Build a value by name, `User { name: "Ada", age: 36 }`, or by position, `User("Ada", 36)`.

```vyrn
// A record type is a shape. A value with more fields fits where fewer are
// wanted, with no cast and no inheritance.

type Named = { name: String }
type User = { name: String, age: Int64 }

fn greet(who: Named) -> String {
    return "hello, \{who.name}"
}

export fn demo() -> String {
    let u = User { name: "Ada", age: 36 }
    let mut next = u.copy() // a copy, because both `u` and `next` are read below
    next.age = next.age + 1

    return String.join([greet(u), "was \{u.age}", "now \{next.age}"], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
hello, Ada
was 36
now 37
```

`greet` wants a record with a `name`, so a `User` fits: it has that field and one more. You declare no relation between the two types. Inside an array or another record the fields must be the same, because the elements are stored that way.

## Change a field

A field changes in place when the record is a `let mut`. `next = u` would move the record out of `u`, because a `User` owns the memory of its name. `u.copy()` makes a second one. [Ownership](https://vyrn-lang.github.io/guide/ownership.html) has the whole story.

## Methods

Functions that belong to a type go into its `impl` block. A method takes `self`:

- `self` reads the value.
- `modify self` may change it, so the caller needs a `let mut`.
- `consume self` takes it, and the caller cannot use it again.

A function without `self` is called on the type. `Account.forOwner` is an example, and it is how a type offers a constructor.

```vyrn
// Functions of a type live in its `impl` block. One with `self` is a method,
// and one without is called on the type.
type Account = { owner: String, cents: Int64 }

impl Account {
    fn forOwner(owner: String) -> Account {
        return Account { owner: owner.copy(), cents: 0 }
    }

    fn deposit(modify self, cents: Int64) {
        self.cents = self.cents + cents
    }

    fn line(self) -> String {
        return "\{self.owner} has \{self.cents} cents"
    }
}

export fn demo() -> String {
    let mut a = Account.forOwner("Ada")
    a.deposit(250)
    a.deposit(50)
    return a.line()
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
Ada has 300 cents
```

The fields of a type are private to its file unless you write `export` before them. Other files then use its functions.

## A type from another type

```vyrn
// `Omit`, `Pick`, `Merge` and `Partial` make a record type from another one, so
// a field is declared in one place.
type User = { name: String, email: String, password: String }

type Public = Omit<User, password>

type Login = Pick<User, email, password>

fn card(p: Public) -> String {
    return "\{p.name} <\{p.email}>"
}

fn canLogIn(l: Login) -> Bool {
    return l.password.byteLength >= 8
}

export fn demo() -> String {
    let u = User { name: "Ada", email: "ada@example.com", password: "analytical" }
    return String.join([card(u), "can log in: \{canLogIn(u)}"], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
Ada <ada@example.com>
can log in: true
```

`Merge<A, B>` joins two records, and in `Partial<T>` every field is an `Option`. All four are worked out while the program compiles.

## Compare records

`==` works on numbers, `Bool` and `String`. For a record, write `impl Eq for User {}` and the compiler compares field by field. [Protocols](https://vyrn-lang.github.io/guide/protocols.html#derive) shows it.

## A field worked out on demand

A `lazy` field holds a function, and reading the field runs it. Use it for a part that is slow to make and that few readers want.

```vyrn
// A lazy field runs its function at each read, and never when nobody reads it.
let mut loads: Int64 = 0

type Article = { title: String, body: lazy String }

fn load(id: Int64) -> String {
    loads = loads + 1
    return "text of article \{id}"
}

export fn demo() -> String {
    let list: Array<Article> = [
        Article { title: "One", body: () -> load(1) },
        Article { title: "Two", body: () -> load(2) },
    ]
    let titles = String.join(list.map(a -> a.title.copy()), ", ")
    let before = loads
    let body = list[1].body
    return "\{titles}\nloads before a read: \{before}\n\{body}\nloads after it: \{loads}"
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
One, Two
loads before a read: 1
text of article 2
loads after it: 2
```

The answer is not kept, so two reads run the function twice. Read it into a `let` when you need it more than once.

---

From https://vyrn-lang.github.io/guide/records.html — generated by `site/export.vyrn` from the Vyrn repository.
