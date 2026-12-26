# Database Interview Notes: Securing the API (TinyDB)

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Stack:** TinyDB 4.9, Python 3.15.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Storing Data in Light Databases* course notes, which cover `Query()`, `search`, `get` and combining conditions with `&` and `|`; and the *Supplier Directory API* notes, which cover TinyDB's structure in SQL terms and `doc_id`; and the *StackMeet* MongoDB notes, which cover atomic updates vs transactions.
> Snippets come from the project's `services/api/database.py` and `services/api/user_service.py`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it on a temporary database.

## Contents

1. A `Query` is not tied to a table
2. How `UserRecord.email == email` builds a condition instead of `True` or `False`
3. Your own UUID vs TinyDB's `doc_id`
4. A one-to-one relationship: `User` and `Profile`
5. Two writes without a transaction: orphaned records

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

---

### 4. A one-to-one relationship: `User` and `Profile`

**What it is.** In a **one-to-one** (1:1) relationship, one record in a table belongs to exactly one record in another. In the project's plan, each user has one profile. The profile points to the user with `user_id`:

```text
User.id ─────── Profile.user_id
          1:1
```

| `User`: login data | `Profile`: personal data |
|---|---|
| `id`, a UUID | `id`, a UUID |
| `email` | `user_id`, the id of its user |
| `hashed_password` | `name`, optional |
| `is_active` | `phone`, optional |
| `role` | `address`, optional |
| `created_at` | |

(My project has the `users` table. The `profiles` table is planned.)

**Why two tables, if it's always one to one?**

- **Different readers.** The login needs the hash and never the address. A contact page needs the name and never the hash. Kept apart, one can't leak with the other by accident.
- **Different rules.** A user edits their own phone number freely. `role` and `is_active` are only for admins.
- **Different reasons to change.** New contact fields don't touch the login code.

**The cost:** showing both needs two lookups, and creating or deleting needs two writes (concept 5). For a small app, one table with good response models is also a fair choice.

**Who keeps it one-to-one?** In SQL, the database does:

```sql
-- General example
CREATE TABLE profiles (
    id      TEXT PRIMARY KEY,
    user_id TEXT NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    name    TEXT
);
```

| Part | What it does | I tried (in SQLite) |
|---|---|---|
| `REFERENCES users(id)` | The user must exist | `FOREIGN KEY constraint failed` |
| `UNIQUE` | One profile per user; without it, it's one-to-many | `UNIQUE constraint failed: profiles.user_id` |
| `ON DELETE CASCADE` | Deleting the user deletes the profile | 0 profiles left |

TinyDB has none of these. It saved two profiles for the same user, and that user didn't even exist. So the service must check before it saves.

**One thing SQL doesn't check here:** a user with no profile at all. These rules give "at most one". "Exactly one" depends on creating both together.

**Interview Q:** *How do you model a one-to-one relationship in SQL?*

A foreign key with a `UNIQUE` constraint: `user_id UNIQUE REFERENCES users(id)`. Another way is to use the user's id as the primary key of the profile table.

**Interview Q:** *Why not keep the profile fields in the users table?*

It works, and it's simpler. I split them when the data has different readers and rules: credentials are needed only at login, and contact data is personal data that users edit themselves.

---

### 5. Two writes without a transaction: orphaned records

**What it is.** Registration must save a user **and** a profile. If the second write fails, the first one stays. An **orphaned record** points to something that doesn't exist, such as a profile whose user is gone. A user without a profile is the same kind of problem: half of the data is missing.

A **transaction** solves this in SQL: both writes are saved, or neither. TinyDB has no transactions, so the code must undo the first write itself. This is a **compensating action**:

```python
# General example
def create_user_with_profile(user: dict, profile: dict) -> None:
    database.insert_user(user)
    try:
        database.insert_profile(profile)
    except Exception:
        database.delete_user(user["id"])     # undo the first write
        raise                                # and still report the error
```

```mermaid
flowchart TD
    A["Save user"] --> B["Save profile"]
    B --> C{"Did it work?"}
    C -->|Yes| D["Both saved"]
    C -->|No| E["Delete the user again"] --> F["Raise the error: nothing saved"]
```

I made the profile write fail with `disk full`:

| Version | Users | Profiles |
|---|---|---|
| Without the undo | **1** | 0 |
| With the undo | 0 | 0 |

Without the undo, the person sees an error and tries again, but now gets a 409: the email is already taken.

**Not as safe as a transaction.** If the server stops between the two writes, the undo never runs. Other requests can also see the user before the profile exists.

**Choose the order so that a crash does little harm:**

| Operation | First | Second | If it stops in between |
|---|---|---|---|
| Delete | Profile | User | The account still exists, and the delete can be repeated |
| Delete, wrong order | User | Profile | Personal data stays behind, and nobody owns it |

The second row matters for privacy: someone who asks to be deleted still has a name and address in the file.

**Another way: one write.** In a document database, the profile can be stored inside the user document: `{"id": ..., "email": ..., "profile": {...}}`. Then there's no second write that can fail, but login data and personal data are together again.

**Interview Q:** *You create two records, and the second one fails. What do you do?*

With SQL, I put both in one transaction, so the first is rolled back. Without transactions, I undo the first write in the error handler. I also choose the order so that a crash in between leaves something harmless that can be repeated or cleaned up.

**Interview Q:** *What is an orphaned record, and how do you prevent it?*

A record that points to a parent that doesn't exist. In SQL, a foreign key prevents it, and `ON DELETE CASCADE` or `RESTRICT` decides what happens when the parent is deleted. Without foreign keys, the service deletes the children first.
