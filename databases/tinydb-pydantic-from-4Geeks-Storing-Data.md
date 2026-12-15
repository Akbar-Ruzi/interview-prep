# Interview Notes: TinyDB and Pydantic

> Every snippet is from my 4Geeks Academy exercise "Storing Data in Light Databases" (Python 3.12, TinyDB 4.9, Pydantic 2, uv), shortened where needed.
> For each concept: what it is, the project code, and a likely interview question.
> Related notes: [MongoDB and Mongoose (StackMeet)](mongodb-mongoose-from-StackMeet.md), another document database.

## Contents

- [TinyDB](#tinydb)
  1. What TinyDB is, and when to use a light database
  2. Inserting: `insert` and `insert_multiple`
  3. Querying with `Query`: `search`, `get`, `&`, `|`, `exists()`
  4. Updating: `update` and its argument order
  5. `insert` vs `upsert`: avoiding duplicates
  6. Removing records: `remove`
- [Pydantic](#pydantic)
  7. Pydantic as a schema layer: validate, then store
  8. `ValidationError`: what fails and how to handle it
  9. Type coercion and extra fields
- [Python project setup](#python-project-setup)
  10. `def main()` and `if __name__ == "__main__"`
  11. `pyproject.toml` scripts with uv: `uv run start`

---

## TinyDB

### 1. What TinyDB is, and when to use a light database

TinyDB is a small **document database** written in pure Python. It stores Python dictionaries ("documents") in a single JSON file, with no server to install or run. Each document gets an integer ID (`doc_id`), and documents live in tables. The default table is `_default`.

```python
from tinydb import TinyDB

db = TinyDB("db.json", indent=4)  # indent=4 only makes the file readable
```

The file on disk:

```json
{
    "_default": {
        "1": { "name": "Ana", "email": "ana@mail.com" }
    }
}
```

**Interview Q: When would you choose TinyDB, and when wouldn't you?**
Use it for small apps, prototypes, scripts, tests and local tools: it needs no setup, and the data is easy to read. Don't use it when you have many concurrent users or a lot of data. It rewrites the whole JSON file on every write, has no indexes, and isn't safe for several processes writing at once. Then use SQLite, PostgreSQL or MongoDB.

**Interview Q: How does a document database differ from a relational one?**
A document database stores flexible, self-contained records (like JSON) with no fixed schema, so two documents can have different fields. A relational database stores rows in tables with a fixed schema and links tables with foreign keys and joins.

---

### 2. Inserting: `insert` and `insert_multiple`

`insert` adds one document and returns its new ID. `insert_multiple` adds a list and returns a list of IDs.

```python
contact_id = db.insert({"name": "Ana", "email": "ana@gmail.com"})
print(contact_id)  # 1

contacts = [
    {"name": "Juan", "age": 25, "city": "Rockville", "email": "juan@mail.com"},
    {"name": "Maria", "age": 35, "city": "Madrid", "email": "maria@mail.com"},
]
ids = db.insert_multiple(contacts)  # [2, 3]
```

**Interview Q: TinyDB has no schema. What problem does that cause?**
Nothing stops bad data. My database ended up with contacts missing an email, and even a `{"color": "red"}` record in the same table as the contacts. Queries then have to handle missing fields. The fix is to validate before storing (concept 7).

---

### 3. Querying with `Query`: `search`, `get`, `&`, `|`, `exists()`

`Query()` creates an object you use to describe conditions on fields.

- `search(condition)` returns a **list** of all matches (an empty list if none match).
- `get(condition)` returns the **first** match, or `None`.
- `get(doc_id=3)` fetches one document by its ID.

```python
from tinydb import Query

Contact = Query()

adults = db.search(Contact.age >= 18)
others = db.search(Contact.city != "Madrid")

# Combine conditions with & (and) and | (or). The parentheses are required.
madrid_adults = db.search((Contact.age >= 18) & (Contact.city == "Madrid"))
ana_or_madrid = db.search((Contact.name == "Ana") | (Contact.city == "Madrid"))

with_email = db.search(Contact.email.exists())  # only documents that have the field

akbar = db.get(Contact.name == "Akbar")
if akbar:
    print("found Akbar:", akbar)
else:
    print("Akbar not found")  # get() returned None

record = db.get(doc_id=3)
```

**Interview Q: Why use `&` and `|` instead of `and` and `or`?**
Python's `and` and `or` can't be overloaded, so a library can't change what they do. TinyDB overloads the `&` and `|` operators to combine query conditions. Because `&` and `|` bind more tightly than `==` and `>=`, each condition needs its own parentheses.

**Interview Q: What's the difference between `search` and `get`?**
`search` returns a list of every match. `get` returns a single document or `None`, so always check for `None` before using the result.

---

### 4. Updating: `update` and its argument order

`update(fields, condition)` changes the matching documents and returns a list of their IDs. **The new data comes first and the condition second.**

```python
updated_ids = db.update({"email": "ana.new@mail.com"}, Contact.name == "Ana")
print(updated_ids)  # [1, 2]: both Ana records were changed

db.update({"email": "ana.new@gmail.com"}, doc_ids=[2])  # update by ID
```

**The bug I hit.** I wrote the arguments the other way round:

```python
db.update(Contact.name == "Ana", {"email": "ana.new@mail.com"})
# TypeError: 'dict' object is not callable
```

TinyDB calls the second argument like a function on each document to test the condition. A dictionary can't be called, which explains the confusing error message.

**Interview Q: Why does an update return a list?**
A condition can match many documents, and `update` changes all of them. The list of IDs tells you how many were changed. An empty list means nothing matched.

---

### 5. `insert` vs `upsert`: avoiding duplicates

`insert` never checks whether a record already exists, so running my script repeatedly added Ana again each time. `upsert(document, condition)` **updates** the matching documents, or **inserts** the document if nothing matches.

```python
Contact = Query()
contact = {"name": "Ana", "email": "ana@gmail.com"}

ids = db.upsert(contact, Contact.email == contact["email"])
# First run: inserts and returns [1]. Later runs: update and return [1].
```

**Interview Q: How do you prevent duplicate records?**
Match on a field that should be unique, such as email, then upsert, or check with `search` and insert only when nothing is found. TinyDB has no unique constraints, so this is the application's job. In a real database, a unique index is safer, because "check, then insert" can race when two requests run at once (see [MongoDB concept 7](mongodb-mongoose-from-StackMeet.md)).

**Interview Q: When is `insert` still the right choice?**
When every write should be a new record, such as log entries, orders or events.

---

### 6. Removing records: `remove`

`remove` deletes the matching documents and returns their IDs. Like `update`, it accepts a condition or `doc_ids`.

```python
removed = db.remove(Contact.name == "Ana")  # every Ana
db.remove(doc_ids=[3])                      # one document by ID
```

**Interview Q: What's risky about `remove` with a condition?**
It deletes **every** match, not just the first one. Run the same condition through `search` first to see what will be deleted, or delete by `doc_ids` when you mean one specific record.

---

## Pydantic

### 7. Pydantic as a schema layer: validate, then store

TinyDB accepts any dictionary. A Pydantic model defines the shape the data must have, and checks incoming data **before** it reaches the database. Here, the model acts like a Data Transfer Object (DTO): it's the contract, and TinyDB only handles storage.

```python
from pydantic import BaseModel
from tinydb import TinyDB


class User(BaseModel):
    name: str
    email: str


db = TinyDB("db.json", indent=4)

raw_data = {"name": "Ana", "email": "ana@mail.com"}  # e.g. from an API request
user = User(**raw_data)             # validates: raises ValidationError if invalid
user_id = db.insert(user.model_dump())
```

- `User(**raw_data)` unpacks the dictionary, so it's the same as `User(name="Ana", email="ana@mail.com")`.
- `model_dump()` turns the model back into a plain dictionary. TinyDB can only store dictionaries, not Pydantic objects.

**A naming clash I avoided.** The course example calls the model `Contact`, but my code already had `Contact = Query()`. Using one name for both would make the later assignment replace the earlier one, so I named the model `User`.

**Interview Q: Why validate data before storing it?**
To keep the database consistent. Bad data caught at the boundary gives a clear error immediately. Bad data that gets stored breaks queries and reports later, and it's harder to trace back to its source.

**Interview Q: Why call `model_dump()`?**
A Pydantic model is a Python object, not a dictionary, and TinyDB needs a dictionary it can save as JSON. `model_dump()` converts it. In Pydantic 1, this method was called `.dict()`.

---

### 8. `ValidationError`: what fails and how to handle it

Invalid data, such as a missing field or a wrong type, raises a `ValidationError` that lists every problem it found.

```python
from pydantic import ValidationError

raw_data = {"name": "Ana"}  # email is missing

try:
    user = User(**raw_data)
    db.insert(user.model_dump())
except ValidationError as error:
    print("Invalid contact:", error)
    # 1 validation error for User
    # email
    #   Field required [type=missing, ...]
```

**Interview Q: How would this look in a web API?**
Frameworks like FastAPI use Pydantic models as request bodies. If validation fails, FastAPI returns a `422 Unprocessable Entity` response listing the errors, before your endpoint code runs.

---

### 9. Type coercion and extra fields

Two default behaviors worth knowing:

| Input | Result |
|---|---|
| `age: int` given `"25"` | Accepted and converted to `25` |
| `age: int` given `"abc"` | `ValidationError` (`int_parsing`) |
| `name: str` given `123` | `ValidationError` (`string_type`): numbers aren't turned into strings |
| `email: str` given `"hello"` | Accepted: `str` only checks the type, not the format |
| Extra field such as `age` on the `User` model | Ignored: `model_dump()` doesn't include it |

```python
User(**{"name": "Ana", "email": "a@x", "age": 30}).model_dump()
# {'name': 'Ana', 'email': 'a@x'}: age is silently dropped
```

**Interview Q: How would you validate the email format, and reject unknown fields?**
Use `EmailStr` from Pydantic (it needs the `email-validator` package) to check the format. Set `model_config = ConfigDict(extra="forbid")` on the model to raise an error for unknown fields instead of dropping them.

---

## Python project setup

### 10. `def main()` and `if __name__ == "__main__"`

```python
def main():
    db = TinyDB("db.json", indent=4)
    # ...


if __name__ == "__main__":
    main()
```

Python sets `__name__` to `"__main__"` when you run the file directly, and to the module's name (here `"store_data.main"`) when the file is imported.

**Interview Q: What does `if __name__ == "__main__"` do?**
It runs `main()` only when the file is run directly, not when another file imports it. Without it, importing the module would also run the script, such as inserting into the database. Putting the code in a `main()` function also lets other tools call it, like the `uv run start` command in concept 11.

---

### 11. `pyproject.toml` scripts with uv: `uv run start`

`[project.scripts]` defines commands. `start = "store_data.main:main"` means: in the `store_data` package, open `main.py` and call its `main` function.

```toml
[project.scripts]
start = "store_data.main:main"

[tool.uv.build-backend]
module-name = "store_data"
```

**The bug I hit.** At first `uv run` failed with `Expected a Python module at: src/storing_data_in_light_databases/__init__.py`. The uv build backend expects the package folder to match the project name (`storing-data-in-light-databases`), but mine was `src/store_data/`. Setting `module-name = "store_data"` fixed it. Putting `start = ...` under the wrong section also failed, with `Failed to spawn: start`: commands must go under `[project.scripts]`.

**Interview Q: Why does `uv run` build your project before running it?**
`uv run` installs the project into its virtual environment so its package can be imported and its scripts exist. If the build fails, nothing runs, and dependencies like `tinydb` aren't installed either.
