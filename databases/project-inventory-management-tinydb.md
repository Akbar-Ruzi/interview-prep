# Database Interview Notes: Inventory Management (TinyDB)

> **Source:** project, HealthCore "Inventory Management with ORM & Dual Database" (4Geeks Academy, Milestone 5, started December 2026).
> **Stack:** TinyDB (users and suppliers), next to PostgreSQL with SQLModel (inventory).
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Securing the API* TinyDB notes, which cover why a `Query` isn't tied to a table, how `==` builds a condition, and UUID vs `doc_id`; the *Supplier Directory API* TinyDB notes, which cover `doc_id` and `Document`; and this project's PostgreSQL notes, which cover sessions, `flush` and `commit`.
> Snippets come from `services/api/users/user_repository.py`. Snippets marked **General example** aren't in the project. Every output shown was checked on a temporary database.

## Contents

1. `UserRecord.email`: why any field name works
2. What `insert`, `get` and `search` give back
3. Two repositories, two databases: TinyDB next to SQLModel

---

### 1. `UserRecord.email`: why any field name works

```python
users = db.table("users")
UserRecord = Query()

users.get(UserRecord.email == email)
```

Nobody told `UserRecord` that users have an email. **It doesn't know it.** `UserRecord.email` only means: "later, look for a key called `email`". Even `UserRecord.nonsense` works.

**How can an attribute exist that nobody wrote?** With the special method **`__getattr__`**. Python calls it when a normal attribute isn't found, and passes the name as text:

```python
# General example
class Field:
    def __getattr__(self, name):
        return f"field {name}"

Field().email      # 'field email'
```

TinyDB's `Query` does the same, and remembers the name. The three parts meet only in the last step:

```mermaid
flowchart LR
    A["UserRecord.email<br/>remembers the name #quot;email#quot;"] --> B["== email<br/>makes a condition"]
    B --> C["users.get(condition)<br/>chooses the table"]
    C --> D["For each user:<br/>is the value of #quot;email#quot; equal?"]
```

**What if a document doesn't have the field?** It doesn't match, and there's no error.

| Condition | Result |
|---|---|
| `UserRecord.age > 18`, no user has `age` | `None` |
| `UserRecord.age > 18`, one user has `age: "old"` | `TypeError: '>' not supported between instances of 'str' and 'int'` |
| `UserRecord.address.city == "Paris"` | Works: names can go deeper |

**The trap: names that `Query` already uses.** `__getattr__` is called only if the attribute **doesn't** exist. `Query` has its own methods, such as `search`, `any`, `all`, `map`, `test` and `exists`. For a field called `search`, `users.get(UserRecord.search == "x")` failed with `TypeError: 'bool' object is not callable`. Square brackets always mean the field:

```python
users.get(UserRecord["search"] == "x")      # works
```

**Compared with SQLModel:** `MedicalSupply.sku` is a real attribute, written in the class. A typing mistake such as `MedicalSupply.skuu` gives an `AttributeError` at once. In TinyDB, the same mistake silently finds nothing.

**JavaScript comparison:** a `Proxy` with a `get` handler: `new Proxy({}, { get: (_, name) => ... })`.

**Interview Q:** *`UserRecord = Query()` was never connected to the users table. How does `UserRecord.email` work?*

`Query` defines `__getattr__`, so any name after the dot is accepted and remembered. It's only a name, not a real field. The condition is connected to data when I pass it to `users.get(...)`, which checks each document of that table.

**Interview Q:** *What's the difference between `__getattr__` and `__getattribute__`?*

`__getattr__` runs only when the normal search finds nothing, so real attributes and methods win. `__getattribute__` runs for **every** access. It's rarely needed, and it's easy to cause endless recursion with it.

---

### 2. What `insert`, `get` and `search` give back

```python
def insert_user(data: dict) -> dict:
    """Store a new user record (it already contains its `id`) and return it."""
    users.insert(data)
    return data
```

**Why not `return users.insert(data)`?** Because `insert` returns TinyDB's own number:

| Call | Returns |
|---|---|
| `users.insert(data)` | `1`: the `doc_id`, an `int` |
| `users.get(condition)` | A `Document`: a dictionary with an extra `doc_id` attribute, or `None` |
| `users.search(condition)` | A list of `Document`s, maybe empty |

Returning that number would be a trap: a user's id is the UUID, and `1` looks like an id too. `insert` doesn't write the number into `data`. In SQLModel, it's different: there, `flush()` puts the new id into the object.

**There is no `commit()`.** `insert` writes the file at once. A second program that opened the file saw the new user immediately. The price: there's also no `rollback()`.

**Changing a result doesn't change the file.** But for `search`, it changes something else. I changed the email in a result, without calling `update`:

| I changed the result of | `get` afterwards | `search` afterwards | The file |
|---|---|---|---|
| `get` | Correct | Correct | Correct |
| `search` | Correct | **The wrong email** | Correct |

`search` keeps its results in a **query cache** and gives out the same dictionaries again. The next write to the table empties the cache. So treat results as read-only, or make a copy first. The project is safe here: `User(**record)` makes a new object.

**Interview Q:** *You change an object that a repository returned. Is the change saved?*

It depends on the database library. With an ORM such as SQLModel, the session watches the object and saves the change at the next commit. With TinyDB, the result is a plain dictionary, so nothing is saved until I call `update`. I never rely on it: the repository should have a clear function for each change.

---

### 3. Two repositories, two databases: TinyDB next to SQLModel

Both files answer the same question, "find one by id":

```python
# user_repository.py: TinyDB
def find_user_by_id(user_id: str) -> dict | None:
    return users.get(UserRecord.id == user_id)

# inventory_repository.py: PostgreSQL
def get_supply(session: Session, supply_id: int) -> MedicalSupply | None:
    return session.get(MedicalSupply, supply_id)
```

| | `user_repository.py` | `inventory_repository.py` |
|---|---|---|
| Storage | One JSON file | PostgreSQL |
| Works through | `users`, one shared table object | `session`, a new one for each request |
| Insert | `users.insert(data)` | `session.add(...)` and `flush()` |
| Saved when | At once | At `commit()`, in the service |
| Undo | Not possible | `rollback()` |
| Returns | A dictionary, not checked | A `MedicalSupply` object |
| Not found | `None` | `None` |
| Search by id | Goes through the documents | Uses the index of the primary key |
| Same email or sku twice | **Accepted** | `IntegrityError` |

**Three results for the service:**

- **It turns the dictionary into a model:** `User(**record)`. For the inventory, the repository already returns an object.
- **It must check the email itself,** because TinyDB doesn't refuse a second one. I inserted the same email twice, and both were saved. For the `sku`, the database does it.
- **It has no session to pass on.** So a user and a delivery can't be saved in one transaction.

**How slow is a file?** With 20,000 users, one `get` took about 15 ms, for the first user and for the last one. TinyDB reads and parses the **whole file** for each search. One insert took 12 ms, because the whole file is written again. That's fine for a small team, but not for a public app.

**Interview Q:** *Two repositories in one app use different databases. What stays the same for the rest of the app?*

The way they're used: simple functions with clear names, and `None` when nothing is found. The router notices nothing. The guarantees are different, though. Without transactions and unique constraints, the service must do more work, so a repository doesn't make two databases equal.

**Interview Q:** *Can you swap the database just by rewriting the repository?*

The queries, yes. But the rest often depends on more: who commits, which errors come back, and whether results are dictionaries or objects. In this project, moving the users to PostgreSQL would also change the service, which must then pass on a session and handle an `IntegrityError`.
