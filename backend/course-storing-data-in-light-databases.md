# Backend Interview Notes: Storing Data in Light Databases

> **Source:** course lesson, "Storing Data in Light Databases" (4Geeks Academy, December 2026). Every snippet is from my exercise for it, shortened where needed.
> **Stack:** FastAPI, Pydantic 2, TinyDB 4.9.
> Snippets marked **Planned fix** show the fix I would make. They aren't in the exercise yet.
> For each concept: what it is, the code, and a likely interview question.
> **Only new knowledge.** Builds on: *Talent Pipeline Tracker* (frontend), which covers HTTP methods, including PUT vs PATCH.

## Contents

- [FastAPI with TinyDB](#fastapi-with-tinydb)
  1. A small API: routes, uvicorn and `/docs`
  2. Decorators: how `@app.get` and `@app.post` register routes
  3. Request body validation: a Pydantic model as a parameter
  4. Building the response: `{"id": doc_id, **contact_dict}`
  5. `def` endpoints and TinyDB's thread safety

---

## FastAPI with TinyDB

### 1. A small API: routes, uvicorn and `/docs`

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

### 2. Decorators: how `@app.get` and `@app.post` register routes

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

**Interview Q:** *Can two endpoints share a path?*

Yes, if they use different HTTP methods. `GET /contacts` and `POST /contacts` are separate routes, because the router matches the method and the path together.

---

### 3. Request body validation: a Pydantic model as a parameter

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

By default, Pydantic ignores them (see "Type coercion and extra fields" in the Python notes for this course). Sending `"age": 30` returns and stores only `name` and `email`.

---

### 4. Building the response: `{"id": doc_id, **contact_dict}`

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

### 5. `def` endpoints and TinyDB's thread safety

FastAPI runs a plain `def` endpoint in a **thread pool**, so several requests can run at the same time, each in its own thread. An `async def` endpoint runs on the event loop instead, and must not block it with slow calls.

My app opens TinyDB once, at module level, and every request shares that one `db` object. TinyDB is **not thread-safe**: it reads and rewrites the whole JSON file, so two simultaneous writes can lose data or corrupt the file.

**Interview Q:** *Is this API ready for production?*

No. It's fine for learning and for a single user. For real traffic, I'd use a database built for concurrent access, such as SQLite or PostgreSQL, or at least protect TinyDB writes with a lock. I'd also add IDs to the list response, `GET`/`DELETE` by ID with a `404` when the ID doesn't exist, and a check for duplicate emails.

**Interview Q:** *When should an endpoint be `def`, and when `async def`?*

Use `async def` when the endpoint awaits async libraries, such as an async database driver or HTTP client. Use plain `def` when it calls blocking code, like TinyDB's file access, so FastAPI runs it in a thread instead of blocking the event loop for every other request.
