# Database Interview Notes: Securing the API (TinyDB)

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Stack:** TinyDB 4.9, Python 3.15.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Storing Data in Light Databases* course notes, which cover `Query()`, `search`, `get` and combining conditions with `&` and `|`; and the *Supplier Directory API* notes, which cover TinyDB's structure in SQL terms and `doc_id`.
> Snippets come from the project's `services/api/database.py`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it on a temporary database.

## Contents

1. A `Query` is not tied to a table

---

### 1. A `Query` is not tied to a table

**What it is.** `Query()` creates a condition builder. Writing `UserRecord.email == "a@b.co"` doesn't search anything: it only builds a condition object (a `QueryInstance`) that describes a test. The search happens when you pass that condition to a table, and **the table you pass it to decides where to look**. So a `Query` belongs to no table, and one `Query` can be used on every table.

**Code** (from `services/api/database.py`). One TinyDB file holds a `suppliers` table and a `users` table, each with its own query name:

```python
db = TinyDB(TINYDB_PATH, indent=2)
suppliers = db.table("suppliers")
users = db.table("users")

Supplier = Query()
UserRecord = Query()


def find_user_by_email(email: str) -> dict | None:
    """One user by email (already lowercased by the caller), or None."""
    return users.get(UserRecord.email == email)
```

`Supplier` and `UserRecord` are two separate objects (`Supplier is UserRecord` is `False`), but they are the same kind of thing. The two names only make each line read like the data it searches. `UserRecord` isn't called `User` because the project already has a Pydantic model named `User`.

```mermaid
flowchart LR
    Q["<b>UserRecord = Query()</b><br/>a condition builder"]
    C["<b>UserRecord.email == #quot;a@b.co#quot;</b><br/>a condition: nothing is searched yet"]
    U["<b>users table</b><br/>returns the matching user"]
    S["<b>suppliers table</b><br/>returns None, no error"]
    Q --> C
    C -->|"users.get(condition)"| U
    C -->|"suppliers.get(condition)"| S
```

**General example**, run on a temporary database:

```python
cond = UserRecord.email == "a@b.co"
print(cond)                 # QueryImpl('==', ('email',), 'a@b.co')

users.get(cond)             # {'id': 'u-1', 'email': 'a@b.co'}
suppliers.get(cond)         # None: wrong table, but no error

q = Query()                 # one Query for both tables works too
users.get(q.email == "a@b.co")
suppliers.search(q.country == "UK")

users.get(UserRecord.emial == "a@b.co")   # None: a typo in the field name, no error
```

**Gotcha: mistakes fail silently.** Searching the wrong table, or misspelling a field, doesn't raise an error. TinyDB has no schema, so it can't know the field doesn't exist; the query just finds nothing. That's why the project keeps all TinyDB calls in one module (`database.py`) and reads the results through Pydantic models.

**Compared with SQL and MongoDB.** In SQL the table is part of the query text (`SELECT * FROM users WHERE email = ?`), and a wrong column name is an error. TinyDB's condition is like a MongoDB filter object such as `{ email: "a@b.co" }`: the filter says nothing about the collection, and you choose it when you run `users.findOne(filter)`.

**Interview Q:** *Two variables are both set to `Query()`. Are they the same? Why have two?*

They are two separate objects of the same kind. A `Query` isn't tied to a table, so one would work for every table. Two names are only for readability, so that `Supplier.country` and `UserRecord.email` read like the data they search.

**Interview Q:** *What happens if you use a condition on the wrong table, or misspell a field name?*

Nothing visible: `get` returns `None` and `search` returns an empty list, with no error. TinyDB has no schema, so it can't tell that the field or table is wrong. A bug like this shows up as "user not found", so keep queries in one place and test them.
