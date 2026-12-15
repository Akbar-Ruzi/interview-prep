# Interview Notes: TinyDB and Pydantic

> Every snippet is from my 4Geeks Academy exercise "Storing Data in Light Databases" (Python 3.12, TinyDB 4.9, Pydantic 2, FastAPI, uv), shortened where needed.
> Snippets marked **Planned fix** show the fix I would make. They aren't in the project yet.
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
  10. Pydantic model methods: `model_dump`, `model_validate`, `model_dump_json`, `model_copy`
- [FastAPI with TinyDB](#fastapi-with-tinydb)
  11. A small API: routes, uvicorn and `/docs`
  12. Decorators: how `@app.get` and `@app.post` register routes
  13. Request body validation: a Pydantic model as a parameter
  14. Building the response: `{"id": doc_id, **contact_dict}`
  15. `def` endpoints and TinyDB's thread safety
- [Python project setup](#python-project-setup)
  16. `def main()` and `if __name__ == "__main__"`
  17. `pyproject.toml` scripts with uv: `uv run start`
- [Seeding data](#seeding-data)
  18. Seeders: filling the database with starting data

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

**Interview Q:** *When would you choose TinyDB, and when wouldn't you?*

Use it for small apps, prototypes, scripts, tests and local tools: it needs no setup, and the data is easy to read. Don't use it when you have many concurrent users or a lot of data. It rewrites the whole JSON file on every write, has no indexes, and isn't safe for several processes writing at once. Then use SQLite, PostgreSQL or MongoDB.

**Interview Q:** *How does a document database differ from a relational one?*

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

**Interview Q:** *TinyDB has no schema. What problem does that cause?*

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

**Interview Q:** *Why use `&` and `|` instead of `and` and `or`?*

Python's `and` and `or` can't be overloaded, so a library can't change what they do. TinyDB overloads the `&` and `|` operators to combine query conditions. Because `&` and `|` bind more tightly than `==` and `>=`, each condition needs its own parentheses.

**Interview Q:** *What's the difference between `search` and `get`?*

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

**Interview Q:** *Why does an update return a list?*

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

**Interview Q:** *How do you prevent duplicate records?*

Match on a field that should be unique, such as email, then upsert, or check with `search` and insert only when nothing is found. TinyDB has no unique constraints, so this is the application's job. In a real database, a unique index is safer, because "check, then insert" can race when two requests run at once (see [MongoDB concept 7](mongodb-mongoose-from-StackMeet.md)).

**Interview Q:** *When is `insert` still the right choice?*

When every write should be a new record, such as log entries, orders or events.

---

### 6. Removing records: `remove`

`remove` deletes the matching documents and returns their IDs. Like `update`, it accepts a condition or `doc_ids`.

```python
removed = db.remove(Contact.name == "Ana")  # every Ana
db.remove(doc_ids=[3])                      # one document by ID
```

**Interview Q:** *What's risky about `remove` with a condition?*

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

**Interview Q:** *Why validate data before storing it?*

To keep the database consistent. Bad data caught at the boundary gives a clear error immediately. Bad data that gets stored breaks queries and reports later, and it's harder to trace back to its source.

**Interview Q:** *Why call `model_dump()`?*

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

**Interview Q:** *How would this look in a web API?*

Frameworks like FastAPI use Pydantic models as request bodies. If validation fails, FastAPI returns a `422 Unprocessable Entity` response listing the errors, before your endpoint code runs (concept 13).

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

**Interview Q:** *How would you validate the email format, and reject unknown fields?*

Use `EmailStr` from Pydantic (it needs the `email-validator` package) to check the format. Set `model_config = ConfigDict(extra="forbid")` on the model to raise an error for unknown fields instead of dropping them.

---

### 10. Pydantic model methods: `model_dump`, `model_validate`, `model_dump_json`, `model_copy`

`model_dump()` is a **serialization** method: it turns a model into a plain Python dictionary. It doesn't save anything. Storing the dictionary is TinyDB's job.

```python
contact = Contact(name="John", email="john@example.com")  # a Pydantic object, not a dict

data = contact.model_dump()
# {'name': 'John', 'email': 'john@example.com'}

db.insert(data)
```

The workflow: raw dictionary → **Pydantic model** (validation and type checks) → `model_dump()` (dictionary) → **TinyDB** (saved to a JSON file).

| Method | What it does | Returns |
|---|---|---|
| `Contact.model_validate(raw_data)` | Validates a dictionary and creates the model, like `Contact(**raw_data)` | A model |
| `Contact.model_validate_json(text)` | Same, from a JSON string | A model |
| `contact.model_dump()` | Converts the model to a dictionary | `dict` |
| `contact.model_dump_json()` | Converts the model to a JSON string | `str`: `'{"name":"John","email":"john@example.com"}'` |
| `contact.model_copy(update={"email": "new@example.com"})` | Copies the model, optionally changing fields | A new model, the original is unchanged |

`model_validate` and `model_validate_json` are called on the **class**. The others are called on an **instance**.

**Interview Q:** *What's the difference between `model_dump()` and `model_dump_json()`?*

`model_dump()` returns a Python dictionary, for code that works with Python objects, such as TinyDB. `model_dump_json()` returns a JSON string, ready to send over the network or write to a file.

**Interview Q:** *What changed from Pydantic v1 to v2?*

The methods were renamed with a `model_` prefix: `.dict()` became `model_dump()`, `.json()` became `model_dump_json()`, `parse_obj()` became `model_validate()` and `.copy()` became `model_copy()`. Pydantic v2 is also much faster, because its core was rewritten in Rust. Use the v2 names in new projects.

---

## FastAPI with TinyDB

### 11. A small API: routes, uvicorn and `/docs`

FastAPI turns Python functions into HTTP endpoints. A decorator such as `@app.post("/contacts")` connects an HTTP method and a URL path to the function below it.

```python
# src/store_data/api.py
from fastapi import FastAPI
from pydantic import BaseModel
from tinydb import TinyDB

app = FastAPI()
db = TinyDB("contacts.json", indent=4)


class Contact(BaseModel):
    name: str
    email: str


@app.post("/contacts")
def create_contact(contact: Contact):
    contact_dict = contact.model_dump()
    doc_id = db.insert(contact_dict)
    return {"id": doc_id, **contact_dict}


@app.get("/contacts")
def get_contacts():
    return db.all()
```

FastAPI doesn't run the app by itself: a server called **uvicorn** does.

```bash
uv run uvicorn store_data.api:app --reload
```

- `store_data.api:app` means: in the `store_data` package, open `api.py` and use the object named `app`.
- `--reload` restarts the server whenever a file is saved. Use it in development only.
- **http://127.0.0.1:8000/docs** is an interactive page FastAPI generates from the code, where you can send test requests.

**The bug I hit.** Uvicorn failed with `Attribute "app" not found in module "store_data.api"`. I had pasted the code into `api.py` but hadn't saved it, so the file on disk was empty. The command was right: Uvicorn found the module but no `app` inside it.

**Interview Q:** *What is uvicorn, and why does FastAPI need it?*

Uvicorn is an ASGI server: it listens for HTTP requests and passes them to the app. FastAPI is the framework that defines what each endpoint does. ASGI (Asynchronous Server Gateway Interface) is the standard that connects the two, the async successor to WSGI, which Flask and Django traditionally use.

**Interview Q:** *Where does the `/docs` page come from?*

FastAPI builds an OpenAPI description of the API (served at `/openapi.json`) from the routes, type hints and Pydantic models. `/docs` shows that description in Swagger UI. Because it comes from the code, the documentation stays up to date.

---

### 12. Decorators: how `@app.get` and `@app.post` register routes

**What a decorator is.** A decorator is a function that takes another function and returns a function, to extend it, change it or register it, without editing its code. The `@` syntax is a shortcut:

```python
@decorator
def my_function():
    pass

# is the same as:
def my_function():
    pass

my_function = decorator(my_function)
```

A decorator you write yourself usually returns a **wrapper** function that adds behavior around the original:

```python
import functools


def log_calls(func):
    @functools.wraps(func)  # keeps func's name and docstring on the wrapper
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)

    return wrapper


@log_calls
def greet(name):
    return f"Hello, {name}"


greet("Ana")  # prints "Calling greet", returns "Hello, Ana"
```

**How FastAPI uses them.** `@app.post("/contacts")` tells FastAPI: when a POST request arrives at `/contacts`, call `create_contact()`. `app.post("/contacts")` returns a decorator, which registers the function as a route and returns it unchanged.

```python
@app.post("/contacts")
def create_contact(contact: Contact):
    ...

# is the same as:
def create_contact(contact: Contact):
    ...

create_contact = app.post("/contacts")(create_contact)
```

Registering happens **once**, when Python imports the module at startup. The function body runs **on every matching request**.

| Code | Purpose |
|---|---|
| `@app.get` | The HTTP method |
| `"/contacts"` | The URL path |
| `get_contacts()` | The handler: the function that runs |

The function's name doesn't set the URL: renaming `get_contacts` to `retrieve_all_contacts` keeps the endpoint at `GET /contacts`. FastAPI uses the name only for the `/docs` page, where `get_contacts` appears as "Get Contacts".

**The request workflow in my API:**

```mermaid
flowchart TD
    client["Client<br/>React app, Postman or /docs<br/>sends an HTTP request"]
    router{"FastAPI router<br/>matches the HTTP method and URL"}
    validate{"Pydantic validates<br/>the JSON body"}
    error["422 response<br/>create_contact() never runs"]
    post["POST /contacts<br/>create_contact()<br/>inserts the contact"]
    get["GET /contacts<br/>get_contacts()<br/>reads every contact"]
    db[("TinyDB<br/>contacts.json")]

    client --> router
    router -->|POST| validate
    validate -->|invalid| error
    validate -->|valid| post
    router -->|GET| get
    post -->|"db.insert()"| db
    get -->|"db.all()"| db
```

**Common route decorators:**

| Decorator | Purpose | Example |
|---|---|---|
| `@app.get()` | Read data | `GET /contacts` |
| `@app.post()` | Create data | `POST /contacts` |
| `@app.put()` | Replace a whole resource | `PUT /contacts/1` |
| `@app.patch()` | Update part of a resource | `PATCH /contacts/1` |
| `@app.delete()` | Delete data | `DELETE /contacts/1` |

**Compared with Express.** Both register a handler for a method and path. Express passes the handler as a callback argument; FastAPI uses a decorator. FastAPI also validates the request and converts the return value to JSON for you, where Express needs `res.json()`.

```js
// Express (JavaScript)
app.get('/contacts', (req, res) => {
  res.json(db.all());
});
```

```python
# FastAPI (Python)
@app.get("/contacts")
def get_contacts():
    return db.all()
```

**Interview Q:** *What is a decorator in Python?*

A function that takes a function and returns a function. `@decorator` above `def f` is shorthand for `f = decorator(f)`. Decorators add behavior such as logging, timing, caching (`@functools.lru_cache`) or access checks, or they register the function somewhere, like FastAPI routes, without changing the function's code.

**Interview Q:** *Why use `functools.wraps` in a decorator?*

Without it, the decorated function takes the wrapper's identity: its `__name__` becomes `"wrapper"` and its docstring is lost. That breaks debugging, logs and tools that rely on function names. `@functools.wraps(func)` copies them from the original.

**Interview Q:** *When does FastAPI register a route, and when does the handler run?*

The decorator registers the route once, when the module is imported at startup. The handler runs each time a request matches that method and path. That's why the `db = TinyDB(...)` line at the top of the module also runs only once.

**Interview Q:** *What's the difference between PUT and PATCH?*

PUT replaces the whole resource with the data sent, so fields left out are lost. PATCH updates only the fields sent. PUT is idempotent: sending the same PUT twice gives the same result as sending it once. PATCH isn't guaranteed to be, for example when it means "add 1 to the counter".

**Interview Q:** *Can two endpoints share a path?*

Yes, if they use different HTTP methods. `GET /contacts` and `POST /contacts` are separate routes, because the router matches the method and the path together.

---

### 13. Request body validation: a Pydantic model as a parameter

When an endpoint parameter is a Pydantic model, FastAPI reads the request's JSON body and validates it against the model **before** calling the function. Pydantic validates automatically: the function never sees invalid data.

```python
@app.post("/contacts")
def create_contact(contact: Contact):  # FastAPI validates the JSON body here
    ...
```

A request missing `email` gets a `422 Unprocessable Entity` response, and `create_contact` never runs:

```json
{
  "detail": [
    {"type": "missing", "loc": ["body", "email"], "msg": "Field required", "input": {"name": "Bo"}}
  ]
}
```

`loc` says where the problem is: in the request body, field `email`.

**Interview Q:** *What's the difference between a 400 and a 422 error?*

`400 Bad Request` means the request itself is broken, such as malformed JSON. `422 Unprocessable Entity` means the JSON is valid but its content fails validation, such as a missing field or a wrong type. FastAPI returns 422 for Pydantic validation errors.

**Interview Q:** *What happens to extra fields in the request?*

By default, Pydantic ignores them (concept 9). Sending `"age": 30` returns and stores only `name` and `email`.

---

### 14. Building the response: `{"id": doc_id, **contact_dict}`

`**contact_dict` unpacks the dictionary into a new one, so the response merges the new ID with the contact's fields:

```python
contact_dict = contact.model_dump()  # {'name': 'Ana', 'email': 'ana@mail.com'}
doc_id = db.insert(contact_dict)     # 1
return {"id": doc_id, **contact_dict}
# {"id": 1, "name": "Ana", "email": "ana@mail.com"}
```

FastAPI converts the returned dictionary to JSON automatically.

**A naming slip in my code.** I first named the `model_dump()` result `contact_id`, but it holds a dictionary of the contact's data, not an ID. `contact_dict` describes it correctly. Clear names matter most when two values, like the data and the `doc_id`, are used side by side.

**A gap: `GET /contacts` doesn't return IDs.** TinyDB keeps the ID outside the stored data, as `.doc_id`, so `db.all()` returns `[{"name": "Ana", "email": "ana@mail.com"}]` with no `id`. A client can't then ask for, update or delete a specific contact.

**Planned fix:**

```python
@app.get("/contacts")
def get_contacts():
    return [{"id": doc.doc_id, **doc} for doc in db.all()]
```

**Interview Q:** *Why should every resource in an API response include its ID?*

The ID is how clients refer to the resource in later requests, such as `GET /contacts/1` or `DELETE /contacts/1`. Without it, a client can only list the data, not work with one item.

---

### 15. `def` endpoints and TinyDB's thread safety

FastAPI runs a plain `def` endpoint in a **thread pool**, so several requests can run at the same time, each in its own thread. An `async def` endpoint runs on the event loop instead, and must not block it with slow calls.

My app opens TinyDB once, at module level, and every request shares that one `db` object. TinyDB is **not thread-safe**: it reads and rewrites the whole JSON file, so two simultaneous writes can lose data or corrupt the file.

**Interview Q:** *Is this API ready for production?*

No. It's fine for learning and for a single user. For real traffic, I'd use a database built for concurrent access, such as SQLite or PostgreSQL, or at least protect TinyDB writes with a lock. I'd also add IDs to the list response, `GET`/`DELETE` by ID with a `404` when the ID doesn't exist, and a check for duplicate emails.

**Interview Q:** *When should an endpoint be `def`, and when `async def`?*

Use `async def` when the endpoint awaits async libraries, such as an async database driver or HTTP client. Use plain `def` when it calls blocking code, like TinyDB's file access, so FastAPI runs it in a thread instead of blocking the event loop for every other request.

---

## Python project setup

### 16. `def main()` and `if __name__ == "__main__"`

```python
def main():
    db = TinyDB("db.json", indent=4)
    # ...


if __name__ == "__main__":
    main()
```

Python sets `__name__` to `"__main__"` when you run the file directly, and to the module's name (here `"store_data.main"`) when the file is imported.

**Interview Q:** *What does `if __name__ == "__main__"` do?*

It runs `main()` only when the file is run directly, not when another file imports it. Without it, importing the module would also run the script, such as inserting into the database. Putting the code in a `main()` function also lets other tools call it, like the `uv run start` command in concept 17.

---

### 17. `pyproject.toml` scripts with uv: `uv run start`

`[project.scripts]` defines commands. `start = "store_data.main:main"` means: in the `store_data` package, open `main.py` and call its `main` function.

```toml
[project.scripts]
start = "store_data.main:main"

[tool.uv.build-backend]
module-name = "store_data"
```

**The bug I hit.** At first `uv run` failed with `Expected a Python module at: src/storing_data_in_light_databases/__init__.py`. The uv build backend expects the package folder to match the project name (`storing-data-in-light-databases`), but mine was `src/store_data/`. Setting `module-name = "store_data"` fixed it. Putting `start = ...` under the wrong section also failed, with `Failed to spawn: start`: commands must go under `[project.scripts]`.

**Interview Q:** *Why does `uv run` build your project before running it?*

`uv run` installs the project into its virtual environment so its package can be imported and its scripts exist. If the build fails, nothing runs, and dependencies like `tinydb` aren't installed either.

---

## Seeding data

### 18. Seeders: filling the database with starting data

A **seeder** is a script that fills the database with starting data: realistic but fake (no real personal information), matching the schema, and the same every run. It gives everyone the same data for development, testing, demos and onboarding, without typing records by hand.

**My seeder.** It empties the database with `truncate()`, then validates and inserts each contact with the shared Pydantic model:

```python
# src/store_data/seed.py
from tinydb import TinyDB

from store_data.models import Contact


def main():
    db = TinyDB("contacts.json", indent=4)

    db.truncate()

    seed_data = [
        {"name": "Alice", "email": "alice@example.com"},
        {"name": "Bob", "email": "bob@example.com"},
        {"name": "Charlie", "email": "charlie@example.com"},
    ]

    for item in seed_data:
        contact = Contact(**item)
        db.insert(contact.model_dump())

    print(f"Seeded {len(seed_data)} contacts into the database.")


if __name__ == "__main__":
    main()
```

I run it with `uv run seed`, defined in `pyproject.toml` (the uv equivalent of a pipenv `[scripts]` entry):

```toml
[project.scripts]
seed = "store_data.seed:main"
```

**Running it many times still leaves 3 contacts.** Each run does the same two steps: empty the database, then insert Alice, Bob and Charlie. Without `truncate()`, each run would add another copy: 6 contacts, then 9, then 12.

**Another way: upsert.** Instead of emptying the database, match each contact on its email and update or insert it:

```python
ContactQuery = Query()
for item in seed_data:
    contact = Contact(**item)
    db.upsert(contact.model_dump(), ContactQuery.email == contact.email)
```

| Seeders | Migrations |
|---|---|
| Add **data** | Change the **structure** (tables, columns, indexes) |
| For development, testing and demos | For evolving the schema over time, in every environment |
| Can run many times, if idempotent | Run once per schema version |

Run a seeder when starting a project, after clearing the database, when setting up a new environment, and before a demo.

**Interview Q:** *What's the difference between a seeder and a migration?*

A migration changes the database's structure, such as adding a column, and runs once per version, in every environment including production. A seeder adds data, mainly for development and testing.

**Interview Q:** *How do you make a seeder safe to run more than once?*

Make it idempotent: running it again gives the same result. Match each record on a unique field and upsert it, as above, or clear the seeded data before inserting it again. A seeder that only calls `insert` creates duplicates on every run.

**Interview Q:** *You run your seeder five times. How many contacts are in the database, and why?*

Three, the same as after one run. The seeder calls `truncate()` first, so every run starts from an empty database and inserts the same 3 contacts. Getting the same result however many times it runs makes it **idempotent**.

**Interview Q:** *Should a seeder use `truncate()` or `upsert`?*

`truncate()` is simpler and gives an exact, known state, but it deletes **everything** in the table, including records added by hand. When I seeded, a contact I'd created through the API disappeared. `upsert` keeps other records and updates the seeded ones, but it never removes old seed records that are no longer in the list. Either way, never point a seeder that truncates at a production database.

**Interview Q:** *Should seed data come from real users?*

No. Use fake data, written by hand or generated with a library like Faker. Real personal data in development and test environments is a privacy and security risk.
