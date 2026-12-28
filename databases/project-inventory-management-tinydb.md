# Database Interview Notes: Inventory Management (TinyDB)

> **Source:** project, HealthCore "Inventory Management with ORM & Dual Database" (4Geeks Academy, Milestone 5, started December 2026).
> **Stack:** TinyDB (users and suppliers), next to PostgreSQL with SQLModel (inventory).
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Securing the API* TinyDB notes, which cover why a `Query` isn't tied to a table, how `==` builds a condition, and UUID vs `doc_id`; the *Supplier Directory API* TinyDB notes, which cover `doc_id` and `Document`; and this project's PostgreSQL notes, which cover sessions, `flush` and `commit`.
> Snippets come from `user_repository.py`, `supplier_repository.py` and `core/database.py`. Snippets marked **General example** aren't in the project. Every output shown was checked on a temporary database.

## Contents

1. `UserRecord.email`: why any field name works
2. What `insert`, `get` and `search` give back
3. Two repositories, two databases: TinyDB next to SQLModel
4. One shared `db` for all repositories, and what threads do to the file
5. A relative `TINYDB_PATH`: another start folder, another database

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

---

### 4. One shared `db` for all repositories, and what threads do to the file

```python
# core/database.py
db = TinyDB(settings.tinydb_path, indent=2)

# users/user_repository.py
users = db.table("users")

# suppliers/supplier_repository.py
suppliers = db.table("suppliers")
```

```mermaid
flowchart TD
    A["database.py"] --> B["db = TinyDB(...)"]
    B --> C["user_repository.py"] --> E["users table"] --> G["healthcore.json"]
    B --> D["supplier_repository.py"] --> F["suppliers table"] --> G
```

(In the project, the file is called `healthcore_db.json`.) `database.py` opens the file, and each repository takes its own table. Both really use the same object: `user_repository.db is supplier_repository.db` is `True`.

**The tables are separate, but the file isn't.** Each write reads the whole file, changes it and writes all of it back. So a new user and a new supplier at the same moment can disturb each other.

FastAPI runs normal `def` routes in several threads. I let 8 threads insert 50 documents each:

| | Failed inserts | The file afterwards |
|---|---|---|
| No lock | Most of the 400 (`JSONDecodeError`) | **Broken: it can't be read any more** |
| One `threading.Lock` around each insert | 0 | All 400 documents |

This is much more traffic than a small internal app has. But the result isn't one lost row: it's the whole file, users and suppliers together.

```python
# General example (not in the project)
db_lock = threading.Lock()

def insert_user(data: dict) -> dict:
    with db_lock:
        users.insert(data)
    return data
```

- **One lock for the file,** so it belongs in `core/database.py`. A lock for each repository wouldn't help, because both write the same file.
- **Reads need it too:** a read in the middle of a write sees half a file.
- **It works only inside one process.** With `uvicorn --workers 4`, each process has its own lock.

**Why doesn't PostgreSQL have this problem?** Each request has its own session and connection, and the database server puts the writes in order. A file has no server that does this.

**Interview Q:** *Why does the TinyDB client live for the whole app, but an SQLModel session for one request?*

The TinyDB client has no transaction and no unsaved changes, so there's nothing to keep apart. A session has both, so sharing it would mix the work of two requests. But "can be shared" doesn't mean "thread-safe": for TinyDB I need a lock.

---

### 5. A relative `TINYDB_PATH`: another start folder, another database

```python
settings.tinydb_path.parent.mkdir(parents=True, exist_ok=True)
db = TinyDB(settings.tinydb_path, indent=2)
```

With `TINYDB_PATH=data/db/healthcore.json`, Pydantic makes a `Path` object, but **not an absolute one**: `is_absolute()` is `False`. A relative path starts from the folder where the program was started.

I started the same code from two folders and saved a user each time:

| Started from | File used |
|---|---|
| The project root | `<project>/data/db/healthcore.json` |
| Another folder | `<other folder>/data/db/healthcore.json`: new and **empty** |

There was no error. `mkdir` creates the missing folders and TinyDB creates the file, so the app starts with no users. The default in `config.py` doesn't have this problem, because it's built from `__file__`.

**Fix:** put the project root in front, in `config.py`:

```python
# General example (not in the project)
@field_validator("tinydb_path")
@classmethod
def start_from_repo_root(cls, value: Path) -> Path:
    return REPO_ROOT / value
```

An absolute path still works: `Path("/repo") / "/abs/x.json"` gives `/abs/x.json`, because an absolute right side wins.

**What `mkdir` does in each case:**

| Situation | Result |
|---|---|
| Without `mkdir`, the folder is missing | `TinyDB(...)` fails: `FileNotFoundError` |
| The folder already exists | Nothing happens, because of `exist_ok=True` |
| A **file** with this name is in the way | `FileExistsError`, also with `exist_ok=True` |

**Interview Q:** *The app starts, but all data is gone. The database is a local file. What do you check first?*

Which file it really opened: I print the absolute path with `.resolve()`. A relative path depends on the start folder, and code that creates missing files hides the mistake.
