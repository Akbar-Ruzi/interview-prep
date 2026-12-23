# Python Interview Notes: Storing Data in Light Databases

> **Source:** course lesson, "Storing Data in Light Databases" (4Geeks Academy, December 2026). Every snippet is from my exercise for it, shortened where needed.
> **Stack:** Python 3.12, Pydantic 2, uv.
> **Builds on:** nothing. These are my first Python notes.
> Snippets marked **Planned fix** show the fix I would make. They aren't in the exercise yet.
> For each concept: what it is, the code, and a likely interview question.

## Contents

- [Pydantic](#pydantic)
  1. Pydantic as a schema layer: validate, then store
  2. `ValidationError`: what fails and how to handle it
  3. Type coercion and extra fields
  4. Pydantic model methods: `model_dump`, `model_validate`, `model_dump_json`, `model_copy`
- [Python project setup](#python-project-setup)

  5. `def main()` and `if __name__ == "__main__"`
  6. `pyproject.toml` scripts with uv: `uv run start`

---

## Pydantic

### 1. Pydantic as a schema layer: validate, then store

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

### 2. `ValidationError`: what fails and how to handle it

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

Frameworks like FastAPI use Pydantic models as request bodies. If validation fails, FastAPI returns a `422 Unprocessable Entity` response listing the errors, before your endpoint code runs (see "Request body validation" in the Backend notes for this course).

---

### 3. Type coercion and extra fields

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

### 4. Pydantic model methods: `model_dump`, `model_validate`, `model_dump_json`, `model_copy`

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

## Python project setup

### 5. `def main()` and `if __name__ == "__main__"`

```python
def main():
    db = TinyDB("db.json", indent=4)
    # ...


if __name__ == "__main__":
    main()
```

Python sets `__name__` to `"__main__"` when you run the file directly, and to the module's name (here `"store_data.main"`) when the file is imported.

**Interview Q:** *What does `if __name__ == "__main__"` do?*

It runs `main()` only when the file is run directly, not when another file imports it. Without it, importing the module would also run the script, such as inserting into the database. Putting the code in a `main()` function also lets other tools call it, like the `uv run start` command in concept 6.

---

### 6. `pyproject.toml` scripts with uv: `uv run start`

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
