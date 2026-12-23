# Database Interview Notes: Securing the API (TinyDB)

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Stack:** TinyDB 4.9, Python 3.15.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Storing Data in Light Databases* course notes, which cover `Query()`, `search`, `get` and combining conditions with `&` and `|`; and the *Supplier Directory API* notes, which cover TinyDB's structure in SQL terms and `doc_id`.
> Snippets come from the project's `services/api/database.py` and `services/api/user_service.py`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it on a temporary database.

## Contents

1. A `Query` is not tied to a table
2. How `UserRecord.email == email` builds a condition instead of `True` or `False`
3. Your own UUID vs TinyDB's `doc_id`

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

---

### 2. How `UserRecord.email == email` builds a condition instead of `True` or `False`

**What it is.** In Python, `==` is a method call: `a == b` runs `a.__eq__(b)`. A class can define its own `__eq__` and return anything. This is **operator overloading**. TinyDB's `Query` returns a condition object instead of a boolean.

```python
UserRecord.email                    # a Query that remembers the path ('email',)
cond = UserRecord.email == "a@b.co" # calls Query.__eq__, returns a QueryInstance

cond({"email": "a@b.co"})           # True:  the condition is a function to run on a document
cond({"email": "x@y.co"})           # False
```

`users.get(cond)` calls the condition on each document and returns the first one that gives `True`. A very small version of the idea:

```python
# General example
class Field:
    def __init__(self, name):
        self.name = name

    def __eq__(self, value):
        return lambda doc: doc.get(self.name) == value


test = Field("email") == "a@b.co"
test({"email": "a@b.co"})           # True
```

**Gotcha: a condition is always truthy.** `bool(cond)` is `True`, whatever is in the database. So `if UserRecord.email == email:` always runs. It's also why `cond1 and cond2` goes wrong silently: it returns only `cond2`. Conditions need `&`.

**JavaScript comparison:** JavaScript can't overload `===`, so its libraries use objects or functions instead: `{ email }` in MongoDB, `eq(users.email, email)` in Drizzle. Python's SQLAlchemy and SQLModel use the same `==` trick as TinyDB.

**Interview Q:** *How can `User.email == "a@b.co"` return a query instead of a boolean?*

`==` calls the object's `__eq__` method, and the library's class returns a condition object from it. The search runs later, when the condition is given to a table or a session.

---

### 3. Your own UUID vs TinyDB's `doc_id`

**What it is.** A **UUID** is a 128-bit identifier written as 36 characters. `uuid4()` makes a random one. Suppliers use TinyDB's `doc_id` as their id, but users get a UUID created by the app:

```python
from uuid import uuid4

id=str(uuid4())      # "f6a51160-36f9-407e-bd3c-445a2c760e56"
```

```text
TinyDB users table
┌────────────────────────────────────────────────────┐
│ doc_id: 1                        Managed by TinyDB │
├────────────────────────────────────────────────────┤
│ id           550e8400-e29b-41d4-a716-446655440000  │
│ email        akbar@example.com                     │
│ role         user                                  │
│ is_active    true                                  │
└────────────────────────────────────────────────────┘
The UUID is part of your application data,
while doc_id is managed internally by TinyDB.
```

(Shortened: the real record also has `hashed_password` and `created_at`.)

| Property | `id` | `doc_id` |
|---|---|---|
| Type | UUID string | Integer |
| Generated by | The application | TinyDB |
| Purpose | Identify a user across tables | Identify a TinyDB document |
| Example | `"550e8400-..."` | `1` |
| Find by it | `users.get(UserRecord.id == user_id)` | `suppliers.get(doc_id=supplier_id)` |

**Why users need their own id:**

- **Other databases will store it.** Later tables in PostgreSQL keep it as `user_uuid`, so it can't depend on TinyDB.
- **A `doc_id` can be used again.** I deleted the last document, reopened the file and inserted a new one: it got the **same** `doc_id`. An old reference, or an old login token, would then point to a different person.
- **It can't be guessed.** With 1, 2, 3, anyone can try the next number and see how many users exist. This doesn't replace permission checks.

**Why `str(...)`?** `uuid4()` returns a `UUID` object, not text. `json.dumps` fails on it (`Object of type UUID is not JSON serializable`), Pydantic rejects it for an `id: str` field, and `uuid_object == "f6a5..."` is `False` even when the characters are the same.

**The cost:** a UUID is longer, harder to read, and in random order. In PostgreSQL, random keys make large indexes slower to write; UUID version 7, which starts with the time, avoids this.

**JavaScript comparison:** `crypto.randomUUID()` also makes a version 4 UUID, but returns a string.

**Interview Q:** *Auto-increment integers or UUIDs: how do you choose?*

Integers are small, fast and easy to read, and good inside one database. Use UUIDs when ids are shared between systems, created before the insert, or shown publicly, where guessable numbers leak information.

**Interview Q:** *Do UUIDs in URLs protect a user's data?*

No. They're hard to guess, but they leak through logs, links and screenshots. The server must still check that the caller may see that record.
