# Python Interview Notes: Securing the API

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Stack:** Python 3.15, FastAPI, Pydantic 2, uv 0.13, pytest 9.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Storing Data in Light Databases* course notes, which cover `[project.scripts]`, `uv run start`, the uv build backend, and what a decorator is (`f = decorator(f)`); the *Supplier Directory API* notes, which cover `str, Enum`, `**` unpacking, `Field` limits, `field_validator` modes, `response_model` and `os.getenv`; and the *StackMeet* authentication notes, which cover bcrypt hashing and mass assignment.
> Snippets come from the project's `pyproject.toml`, `uv.lock`, `tests/`, and `user_models.py`, `user_service.py` and `security.py` in `services/api/`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it.

## Contents

**Project configuration**
1. `pyproject.toml`: one file for the whole project
2. `>=` in a dependency: a minimum with no maximum
3. Extras: `python-jose[cryptography]`
4. Gotcha: an extra that doesn't exist is only a warning
5. `[dependency-groups]`: development-only packages

**Installing with uv**

6. `pyproject.toml` vs `uv.lock`
7. `uv sync` and `.venv/`

**Testing setup**

8. `[tool.pytest.ini_options]`: `pythonpath` and `testpaths`

**Pydantic user models**

9. Three models for one user: `UserCreate`, `User`, `UserRead`
10. A validator that changes the value: `normalize_email`
11. `@classmethod`, `self` and `cls`: is it required on a validator?
12. Stacked decorators: applied from the bottom up

**Text and patterns**

13. `match()` vs `search()` vs `fullmatch()`
14. Characters vs bytes: `len(text)` and `len(text.encode("utf-8"))`

**Errors**

15. A custom exception with only a docstring

**Settings and time**

16. A number from `.env` is text: check it before `int()`
17. `timedelta`: a length of time

**Types and models**

18. `Literal["bearer"]`: a default value is not a limit
19. `Annotated`: a type plus extra information
20. `User(**record)`: from a database record to an object

**Functions and methods**

21. Function or method? A dot isn't enough to tell

**Dictionaries**

22. `claims["sub"]` or `claims.get("sub")`: when the key is missing

Python ↔ JavaScript cheat sheet at the end.

---

## Project configuration

### 1. `pyproject.toml`: one file for the whole project

The standard configuration file of a Python project, close to `package.json`. It holds the project's metadata, its dependencies, and the settings of tools such as pytest.

```toml
[project]
name = "rag-knowledge-base"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "bcrypt>=5.1.0",
    "fastapi>=0.165.0",
    "libpass[bcrypt]>=1.9.6",
    "openai>=3.57.0",
    "python-dotenv>=1.2.4",
    "python-jose[cryptography]>=3.5.0",
    "python-multipart>=0.0.37",
    "qdrant-client>=1.20.0",
    "tinydb>=4.9.0",
    "uvicorn>=0.54.0",
]

[dependency-groups]
dev = [
    "pytest>=9.2.0",
]

[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["tests"]
```

| Section | What it holds |
|---|---|
| `[project]` | Name, version, required Python version, and the packages the app needs to run |
| `[dependency-groups]` | Packages only developers need |
| `[tool.<name>]` | Settings for one tool, here pytest |

`requires-python` is enforced. Running this project with Python 3.11 stops with `incompatible with the project's Python requirement: >=3.12`.

**What each package does:**

| Package | Purpose |
|---|---|
| `fastapi` | Building the REST API |
| `uvicorn` | The ASGI server that runs FastAPI |
| `libpass`, `bcrypt` | Hashing and verifying passwords (see concept 4) |
| `python-jose` | Creating and verifying JWTs |
| `python-multipart` | Reading form data and file uploads |
| `python-dotenv` | Loading environment variables from `.env` |
| `tinydb` | A small JSON-file database |
| `openai` | Calling OpenAI-compatible APIs |
| `qdrant-client` | Talking to the Qdrant vector database |

**Typical project structure:**

```text
rag-knowledge-base/
├── .venv/
├── tests/
├── main.py
├── .env
├── pyproject.toml
└── uv.lock
```

In my project, `main.py` is in `services/api/` instead of the root. `.venv/` and `.env` stay out of Git: the first can be rebuilt, the second holds secrets.

**Interview Q:** *What is `pyproject.toml`?*

Python's standard project file, similar to `package.json`. It declares the metadata, the required Python version and the dependencies, and holds tool settings under `[tool.*]`, so one file can replace several.

**Interview Q:** *Why does a FastAPI login form need `python-multipart`?*

FastAPI uses it to parse form data. Without it, a route that uses `OAuth2PasswordRequestForm` fails as soon as the app loads, with `RuntimeError: Form data requires "python-multipart" to be installed`. JSON bodies don't need it.

---

### 2. `>=` in a dependency: a minimum with no maximum

`"bcrypt>=5.1.0"` means version 5.1.0 **or any newer one**, including 6.0 with breaking changes. This is looser than npm's default `^`, which stays within the same major version.

| Specifier | Allows |
|---|---|
| `>=5.1.0` | 5.1.0 and everything after it |
| `>=5.1.0,<6.0.0` | Any 5.x from 5.1.0 (like npm's `^5.1.0`) |
| `==5.1.0` | Only 5.1.0 |

`uv add` writes `>=` by default. It can add the upper limit for you:

```bash
# General example
uv add httpx                  # "httpx>=0.28.1"
uv add --bounds major rich    # "rich>=15.0.0,<16.0.0"
```

**Interview Q:** *If `>=` has no upper limit, why doesn't a new major version break the app tomorrow?*

Because the lockfile pins the exact version. A newer one is only picked when someone upgrades the lockfile. The risk appears at that moment, so upgrade on purpose and run the tests.

---

### 3. Extras: `python-jose[cryptography]`

The square brackets ask for an **extra**: an optional set of dependencies that the package's author defined. `python-jose` works on its own, and `[cryptography]` also installs the `cryptography` package:

```text
python-jose v3.5.0
├── ecdsa v0.19.2
├── pyasn1 v0.6.5
├── rsa v4.9.1
└── cryptography v51.0.1 (extra: cryptography)
```

(Output of `uv tree --package python-jose`, shortened to the first level.)

`python-jose` checks which packages are installed and picks a backend:

| Installed | Backend that signs an HS256 token |
|---|---|
| With the extra | `jose.backends.cryptography_backend` |
| Without it | `jose.backends.native` (plain Python) |

Both work, but `python-jose`'s documentation recommends `cryptography`, and picks it first when it's installed. npm has no direct equivalent: the nearest is an optional peer dependency that you install yourself.

**Interview Q:** *What do the square brackets mean in `python-jose[cryptography]`?*

They request an extra: optional dependencies the package offers under that name. You get `python-jose` plus the `cryptography` library, its recommended backend.

---

### 4. Gotcha: an extra that doesn't exist is only a warning

My project asks for `libpass[bcrypt]`, but `libpass` 1.9.6 has no `bcrypt` extra. The library moved back to its original name, `passlib`, and `libpass` is now an empty package that only installs `passlib`. uv doesn't stop:

```text
warning: The package `libpass==1.9.6` does not have an extra named `bcrypt`
```

With only `libpass[bcrypt]` installed, the import works and the first hash fails:

```python
# General example
from passlib.hash import bcrypt

bcrypt.hash("secret-pw")
# MissingBackendError: bcrypt: no backends available
```

My project works because `bcrypt` is also listed as its own dependency. The cleaner line is `passlib[bcrypt]`, where the extra exists. The import stays the same.

```text
libpass[bcrypt]  →  libpass  →  passlib             no bcrypt: hashing fails
passlib[bcrypt]  →  passlib  +  bcrypt              hashing works
```

**Interview Q:** *A package installs without errors, but fails at runtime with a missing backend. What do you check?*

The install warnings and the dependency tree (`uv tree`). The extra may be misspelled or removed in that version: installers only warn about it, so the optional package was never installed.

---

### 5. `[dependency-groups]`: development-only packages

Groups hold packages needed to work on the project but not to run it, like `devDependencies`. `pytest` is one: production never runs the tests.

```bash
uv add --dev pytest    # adds it to the dev group
uv sync                # installs the app's packages AND the dev group
uv sync --no-dev       # leaves the dev group out: use it for production
```

In my project, `uv sync --no-dev` removes `pytest` and the four packages only it needs (`iniconfig`, `packaging`, `pluggy`, `pygments`).

**Extras and dependency groups are different things:**

| | Extra | Dependency group |
|---|---|---|
| Defined in | `[project.optional-dependencies]` | `[dependency-groups]` |
| For | People who **install** the package | People who **develop** the project |
| Published with the package | Yes | No |
| Example | `python-jose[cryptography]` | `dev = ["pytest"]` |

**Interview Q:** *What is the difference between an extra and a dependency group?*

An extra is a public, optional feature of a published package, and users request it with brackets. A dependency group is private to the project, for tools like pytest, and is never published.

---

## Installing with uv

### 6. `pyproject.toml` vs `uv.lock`

`pyproject.toml` says which versions are **acceptable**. `uv.lock` records the **exact** versions that were chosen, for every package, including the dependencies of dependencies. My project lists 10 packages plus pytest, and the lockfile holds 54 entries (one is the project itself).

```toml
# pyproject.toml: written by me
"openai>=3.57.0"

# uv.lock: written by uv, never by hand (shortened)
[[package]]
name = "openai"
version = "3.57.0"
```

Each entry also stores the file hashes, so a changed download is rejected.

```mermaid
flowchart LR
    A["pyproject.toml<br/>acceptable versions"] -->|uv lock| B["uv.lock<br/>exact versions + hashes"]
    B -->|uv sync| C[".venv/<br/>installed packages"]
```

| Command | What it does |
|---|---|
| `uv sync` | Updates `uv.lock` if `pyproject.toml` changed, then installs |
| `uv sync --locked` | Fails if `uv.lock` is out of date. Good for CI, close to `npm ci` |
| `uv sync --frozen` | Installs from `uv.lock` without checking that it's up to date |
| `uv lock --upgrade` | Moves every package to the newest acceptable version |
| `uv lock --upgrade-package openai` | Upgrades only that package |

**Example.** `openai` 3.74.1 is out and `>=3.57.0` accepts it, but `uv sync` keeps installing 3.57.0. Only an upgrade command changes the lockfile.

**Interview Q:** *Why commit both `pyproject.toml` and `uv.lock`?*

`pyproject.toml` is the intent and `uv.lock` is the exact result. With both, every developer, CI and production install the same versions. Without the lockfile, two installs on different days could get different packages.

**Interview Q:** *Which `uv sync` option would you use in CI, and why?*

`--locked`. It fails if someone changed `pyproject.toml` without updating the lockfile. A plain `uv sync` would quietly choose new versions, so CI would test something nobody committed.

---

### 7. `uv sync` and `.venv/`

`.venv/` is the project's **virtual environment**: a folder with its own Python and packages, so two projects can use different versions of the same library. It's the counterpart of `node_modules/`.

`uv sync` makes `.venv/` match the lockfile **exactly**. It installs what is missing and removes what isn't in the lockfile:

```text
$ uv pip install rich     # installed by hand: not in pyproject.toml or uv.lock
$ uv sync
 - markdown-it-py==4.4.0
 - mdurl==0.1.2
 - rich==15.0.0
```

So add packages with `uv add`, which updates `pyproject.toml`, `uv.lock` and `.venv/` together.

`uv run <command>` syncs first, then runs the command inside `.venv/`. There's no need to activate the environment.

**Interview Q:** *What is a virtual environment, and why use one?*

An isolated folder with a project's own Python and packages. It stops projects from sharing one global set of packages, where upgrading a library for one project could break another. Node does this by default with `node_modules/`.

**Interview Q:** *A teammate says a package "disappeared" after `uv sync`. What happened?*

They probably installed it with `uv pip install`, which doesn't record it. `uv sync` removes anything that isn't in the lockfile. The fix is `uv add`.

---

## Testing setup

### 8. `[tool.pytest.ini_options]`: `pythonpath` and `testpaths`

pytest is Python's most used testing tool, similar to Jest. It reads its settings from `pyproject.toml`:

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["tests"]
```

- `pythonpath = ["."]` adds the project root to the folders Python searches for imports (`sys.path`) while the tests run.
- `testpaths = ["tests"]` is where pytest looks when you run it without a path.

**Why `pythonpath` is needed here.** The test imports code from a folder in the project root:

```python
# tests/pipelines/test_rag.py
from data.pipelines import rag
```

| Command | Without `pythonpath` | With it |
|---|---|---|
| `uv run pytest` | `ModuleNotFoundError: No module named 'data'` | 8 passed |
| `uv run python -m pytest` | 8 passed | 8 passed |

`python -m` adds the current folder to `sys.path`, and the `pytest` command doesn't. The setting makes both work.

My project also has no `[build-system]` section, so uv installs its dependencies but not the project itself. If it were installed as a package, like in the course project, its own modules could be imported without this setting.

**Interview Q:** *`uv run pytest` fails with `ModuleNotFoundError` for your own code, but the app runs. Why?*

The project root isn't in Python's import path when pytest starts. Set `pythonpath = ["."]` in the pytest settings, run `python -m pytest` from the root, or install the project as a package.

---

## Pydantic user models

### 9. Three models for one user: `UserCreate`, `User`, `UserRead`

The same user has a different shape at each step: what the client **sends**, what the app **stores**, and what the API **returns**. Each shape gets its own model.

```python
class UserCreate(BaseModel):          # request body of POST /users
    email: str
    password: str = Field(min_length=1)


class User(BaseModel):                # stored in TinyDB
    id: str
    email: str
    hashed_password: str
    is_active: bool = True
    role: Role = Role.USER
    created_at: datetime


class UserRead(BaseModel):            # response: no hashed_password
    id: str
    email: str
    role: Role
    is_active: bool
    created_at: datetime
```

```mermaid
flowchart TD
    A["<b>UserCreate</b><br/>Client sends registration data<br/>email, password"]
    B["<b>User</b><br/>Internal model stored in TinyDB<br/>id, email, hashed_password, role, is_active, created_at"]
    C["<b>UserRead</b><br/>Safe API response returned to the client<br/>id, email, role, is_active, created_at"]
    A -->|Validate email, hash password, generate UUID| B
    B -->|Exclude password hash| C
```

The app also sets `created_at` in the first step. `role` and `is_active` come from the defaults in `User`.

| Field | `UserCreate` | `User` | `UserRead` |
|---|---|---|---|
| `id` | – | ✓ | ✓ |
| `email` | ✓ | ✓ | ✓ |
| `password` | ✓ | – | – |
| `hashed_password` | – | ✓ | – |
| `role` | – | ✓ | ✓ |
| `is_active` | – | ✓ | ✓ |
| `created_at` | – | ✓ | ✓ |

- **The plain password exists only in `UserCreate`**, and the hash only in `User`. The different names make it hard to store the wrong one.
- **`UserCreate` has no `role`.** Sending `"role": "admin"` is ignored, and the new user still gets `user`.
- **Only `UserCreate` has the email validator.** `User(email="NOT AN EMAIL", ...)` is accepted, so every new user must come in through `UserCreate`.

**Why `UserRead` doesn't inherit from `User`:** a child class gets every parent field, including `hashed_password`. Listing the fields also means that a new private field on `User` stays private by default.

**Interview Q:** *Why use separate models for creating, storing and returning a user?*

Each one is a different contract. The client may send only an email and a password, the database needs the hash and the server-set fields, and the response must never contain the hash. With one shared model, a client could set fields it shouldn't, or the API could leak the hash.

**Interview Q:** *Is it a problem to return a password hash? It isn't the password.*

Yes. Anyone who has the hash can guess passwords against it offline, with no login limit to slow them down. Leave it out of every response.

---

### 10. A validator that changes the value: `normalize_email`

`@field_validator("email")` without a `mode` means `mode="after"`: Pydantic checks the type first, then calls the function. **Whatever the function returns becomes the field's value**, so a validator can clean data as well as check it.

```python
def normalize_email(value: str) -> str:
    """Trim and lowercase the email, so the same address is never stored twice."""
    email = value.strip().lower()
    if not EMAIL_PATTERN.fullmatch(email):
        raise ValueError("email must look like name@example.com")
    return email


class UserCreate(BaseModel):
    email: str

    @field_validator("email")
    @classmethod
    def email_must_be_valid(cls, value: str) -> str:
        return normalize_email(value)
```

```mermaid
flowchart TD
    A["<b>Incoming data</b><br/>email = #quot; WOLF@GMAIL.COM #quot;"]
    B["<b>Built-in type validation</b><br/>Check whether the email is a string"]
    C["<b>Custom field validator</b><br/>email_must_be_valid(cls, value)"]
    D["<b>Normalize email</b><br/>normalize_email(value)"]
    E["<b>Validated value</b><br/>#quot;wolf@gmail.com#quot;"]
    A --> B --> C --> D --> E
```

The diagram shows the successful path. If the type is wrong (`email=5`), the custom validator never runs. If the pattern doesn't match, `normalize_email` raises `ValueError`, and FastAPI returns 422.

**Normalizing isn't validating.** Normalizing puts the value in one standard form. Validating checks whether it's allowed. `" HELLO "` becomes `"hello"`, which is clean but still not an email. `normalize_email` does both, in that order.

**Why a separate function?** Login has to clean the email in the same way, or `Wolf@Gmail.com` wouldn't find `wolf@gmail.com`. A plain function can be used in both places.

**Gotcha: a forgotten `return`.** The function then returns `None`, and Pydantic stores it without an error, even though the field is typed `str`:

```python
# General example
@field_validator("email")
@classmethod
def clean(cls, value):
    value.lower()          # no return: email becomes None
```

**Zod comparison:** a validator that only checks is like `.refine()`; one that changes the value is like `.transform()`.

**Interview Q:** *Does cleaning the email prevent duplicate accounts?*

Not by itself. It makes the same address always look the same, so that a uniqueness check can work. The app or the database must still check whether the email exists. TinyDB has no unique constraint, so here the app has to do it.

**Interview Q:** *A Pydantic field is suddenly `None` after you added a validator. What's the likely cause?*

The validator doesn't return the value. Its return value replaces the field, and a Python function without `return` gives `None`.

---

### 11. `@classmethod`, `self` and `cls`: is it required on a validator?

Python has three kinds of methods. They differ in what Python passes as the first argument:

| Method type | First parameter | Receives |
|---|---|---|
| Instance method | `self` | The object |
| Class method (`@classmethod`) | `cls` | The class itself |
| Static method (`@staticmethod`) | Neither | Nothing extra |

```python
# General example
class User:
    def instance_method(self):
        print(self)

    @classmethod
    def class_method(cls):
        print(cls)

    @staticmethod
    def static_method(value):
        print(value)

User.class_method()       # works without creating a User
User.instance_method()    # TypeError: missing 1 required positional argument: 'self'
```

A TypeScript `static` method covers both of the last two: inside it, `this` is the class, like `cls`.

**Can `@field_validator` work without `@classmethod`?** Yes. Pydantic turns the function into a class method itself. The Pydantic docs still recommend writing it, so type checkers understand that the first parameter is the class.

| Written as | Result |
|---|---|
| `@field_validator`, then `@classmethod` | Works. The recommended form |
| `@field_validator` only, first parameter `cls` | Works |
| `@field_validator` only, first parameter `self` | `PydanticUserError`: cannot be applied to instance methods |
| `@classmethod`, then `@field_validator` (wrong order) | **No error, and the validator never runs** |

The last row is the dangerous one: invalid data gets through with no warning. `@field_validator` must be **on top**.

**Interview Q:** *What's the difference between `@classmethod` and `@staticmethod`?*

A class method receives the class as `cls`, so it can create instances or read class attributes, and in a subclass `cls` is the subclass. A static method receives nothing extra: it's a plain function placed inside the class.

**Interview Q:** *Your Pydantic validator never runs, and there's no error. What do you check?*

The decorator order. `@field_validator` must be above `@classmethod`. Reversed, Pydantic doesn't register the function. A test that sends invalid data would catch it.

---

### 12. Stacked decorators: applied from the bottom up

**What it is.** A decorator is a function that takes a function and returns a new one, and `@decorator` above `def f` is shorthand for `f = decorator(f)`. When several decorators are stacked, Python applies them **from the bottom up**: the line closest to `def` wraps the function first, and each line above wraps the result of the one below.

**Code** (from `services/api/user_models.py`):

```python
class UserCreate(BaseModel):
    email: str

    @field_validator("email")
    @classmethod
    def email_must_be_valid(cls, value: str) -> str:
        return normalize_email(value)
```

The same thing written out by hand, inside the class body:

```python
    def email_must_be_valid(cls, value): ...
    email_must_be_valid = classmethod(email_must_be_valid)                 # 1. bottom line
    email_must_be_valid = field_validator("email")(email_must_be_valid)    # 2. top line
```

`field_validator("email")` is called first with its argument and returns the real decorator, which then wraps the class method. Both forms behave the same: run, the long form also lowercases `" A@B.CO "` to `a@b.co` and rejects `"bad"`.

```mermaid
flowchart TD
    A["<b>def email_must_be_valid(cls, value)</b><br/>a plain function"]
    B["<b>classmethod object</b><br/>first parameter is now the class"]
    C["<b>Pydantic validator</b><br/>registered for the #quot;email#quot; field"]
    A -->|"1. @classmethod (the line closest to def) wraps it"| B
    B -->|"2. @field_validator(#quot;email#quot;) (the top line) wraps the result"| C
```

This is why the order in concept 11 matters: `@field_validator` has to be on top, so it receives the finished class method and registers it. Reversed, `@classmethod` is applied last and wraps Pydantic's validator, which then never gets registered.

**General example**, to see the order when it runs:

```python
def bold(func):
    print("applying bold")
    return lambda: "<b>" + func() + "</b>"

def italic(func):
    print("applying italic")
    return lambda: "<i>" + func() + "</i>"

@bold
@italic
def hello():
    return "hi"

# prints when the module loads:
#   applying italic
#   applying bold
hello()   # '<b><i>hi</i></b>'
```

`italic` is applied first, so it ends up on the inside; `bold` wraps it from the outside.

**TypeScript comparison:** TypeScript decorators stacked on one method are also applied from the bottom up (`@A @B method()` means `A(B(method))`). In plain JavaScript you would write the nesting yourself: `const hello = bold(italic(() => "hi"))`.

**Interview Q:** *Two decorators are stacked on a function. Which one runs first?*

They are applied from the bottom up: `@a` over `@b` over `def f` means `f = a(b(f))`. So `b` wraps `f` first, and `a` wraps the result. When the function is called, the outer wrapper (`a`) starts first and the inner one (`b`) is closest to the original function.

**Interview Q:** *What does `@field_validator("email")` with parentheses do, compared with `@classmethod` without them?*

`classmethod` is the decorator itself. `field_validator("email")` is a call that returns a decorator configured for the `email` field. Python runs that call first, then applies the decorator it returned.

---

## Text and patterns

### 13. `match()` vs `search()` vs `fullmatch()`

Three ways to apply a regular expression. Each returns a `Match` object (truthy) or `None`.

| Input, with `r"\d+"` | `match()` | `search()` | `fullmatch()` |
|---|---|---|---|
| `"123"` | ✓ | ✓ | ✓ |
| `"123abc"` | ✓ | ✓ | ✗ |
| `"abc123"` | ✗ | ✓ | ✗ |
| `"abc123xyz"` | ✗ | ✓ | ✗ |

- `match()`: the pattern must fit at the **beginning**.
- `search()`: the pattern may be **anywhere**.
- `fullmatch()`: the pattern must fit the **entire** string. Use it for validation.

```python
EMAIL_PATTERN = re.compile(r"^[^@\s]+@[^@\s]+\.[^@\s]+$")
```

| Part | Meaning |
|---|---|
| `^` and `$` | Beginning and end of the string |
| `[^@\s]+` | One or more characters that aren't `@` or whitespace |
| `@` | A literal `@` |
| `\.` | A literal dot (a plain `.` means "any character") |

It only checks the basic shape. `wolf@gmail` and `a@b@c.com` fail, but `wolf@example..com` passes. Only a confirmation email proves that an address works.

**Gotcha: `$` also matches just before a final newline.** With `^\d+$`, `match("123\n")` succeeds and `fullmatch("123\n")` doesn't. So `^` and `$` are redundant with `fullmatch()`, but they don't replace it. In JavaScript, `/^\d+$/.test("123\n")` is `false`.

The `r` before the quotes makes a **raw string**: Python leaves the backslashes alone, so `\s` and `\.` reach the regex unchanged.

**Interview Q:** *Which regex method do you use to validate input, and why?*

`fullmatch()`. The whole string has to fit the pattern. `match()` accepts extra text after a valid start, and `search()` accepts it on both sides.

---

### 14. Characters vs bytes: `len(text)` and `len(text.encode("utf-8"))`

A `str` is a sequence of characters. `.encode("utf-8")` turns it into `bytes`, the form used in files, networks and hashing. One character takes 1 to 4 bytes.

| Text | `len(text)` | `len(text.encode("utf-8"))` |
|---|---|---|
| `"hello"` | 5 | 5 |
| `"é"` | 1 | 2 |
| `"你好"` | 2 | 6 |
| `"😀"` | 1 | 4 |

bcrypt's limit is 72 **bytes**, so the validator measures bytes:

```python
MAX_PASSWORD_BYTES = 72

@field_validator("password")
@classmethod
def password_must_fit_bcrypt(cls, value: str) -> str:
    if len(value.encode("utf-8")) > MAX_PASSWORD_BYTES:
        raise ValueError(f"password must be at most {MAX_PASSWORD_BYTES} bytes long")
    return value
```

`Field(max_length=72)` isn't enough: it counts characters, so 37 `é` characters (74 bytes) would pass.

**Python's bcrypt raises an error.** Many bcrypt versions silently ignore everything after byte 72. The `bcrypt` 5 package used here raises `ValueError: password cannot be longer than 72 bytes`. Without the validator, a long password would crash the request with a 500 instead of a clear 422.

**JavaScript comparison:** `"😀".length` is 2, because JavaScript counts UTF-16 units. The byte count is `new TextEncoder().encode(text).length`.

**Interview Q:** *Why can't you check bcrypt's limit with `len(password)`?*

`len()` on a string counts characters, and bcrypt's limit is in bytes. Letters with accents, Chinese characters and emoji take 2 to 4 bytes each in UTF-8, so check `len(password.encode("utf-8"))`.

---

## Errors

### 15. A custom exception with only a docstring

A custom exception is a class that inherits from `Exception`. Its main value is its **name**: callers can catch this one problem and nothing else.

```python
class EmailAlreadyRegisteredError(Exception):
    """Raised when someone registers with an email that already has an account."""
```

```mermaid
flowchart BT
    B["<b>EmailAlreadyRegisteredError</b><br/>Child class (custom)"] --> A["<b>Exception</b><br/>Parent class (built-in)"]
```

**Why is there no code inside?** The class inherits everything it needs: the constructor, `args`, and the text form.

```python
error = EmailAlreadyRegisteredError("ana@example.com")
str(error)      # 'ana@example.com'
error.args      # ('ana@example.com',)
```

A class body needs at least one statement, or Python raises `IndentationError`. A docstring counts as one, so `pass` isn't needed, and it explains the error too.

**Add code only to carry more data:**

```python
# General example
class EmailAlreadyRegisteredError(Exception):
    def __init__(self, email: str):
        self.email = email
        super().__init__(f"Email {email} is already registered")
```

Now `error.email` is `"ana@example.com"` and `str(error)` is the full sentence. `super().__init__(...)` sets that message; without it, `str(error)` is only the email.

**Gotcha: the order of `except` blocks.** Python uses the **first** one that matches, and `except Exception` matches the child class too. Put the specific error first:

```python
# General example
try:
    user = create_user(data)
except EmailAlreadyRegisteredError:
    print("Email already exists")
except Exception:                       # last: everything else
    print("An unexpected error occurred")
```

**TypeScript comparison:** `class EmailAlreadyRegisteredError extends Error {}`, checked with `instanceof` inside one `catch`. In JavaScript, `error.name` stays `"Error"` unless you set it yourself.

**Interview Q:** *Why create a custom exception instead of `raise Exception("Email already registered")`?*

A caller can catch the exact problem by its type. With a generic `Exception`, it would have to compare message text, or catch everything and hide real bugs.

**Interview Q:** *You have `except Exception` above `except EmailAlreadyRegisteredError`. What happens?*

The second block never runs. The first matching block wins, and every normal error is an `Exception`. Order them from specific to general.

---

## Settings and time

### 16. A number from `.env` is text: check it before `int()`

`os.getenv` always returns text or `None`, never a number. `ACCESS_TOKEN_EXPIRE_MINUTES=30` gives `"30"`.

```python
def _token_lifetime() -> timedelta:
    """How long a token stays valid, from ACCESS_TOKEN_EXPIRE_MINUTES in .env."""
    value = os.getenv("ACCESS_TOKEN_EXPIRE_MINUTES")
    if not value or not value.isdigit() or int(value) <= 0:
        raise RuntimeError("ACCESS_TOKEN_EXPIRE_MINUTES must be a whole number of minutes above 0.")
    return timedelta(minutes=int(value))
```

| Condition | What it checks |
|---|---|
| `not value` | Missing or empty value |
| `not value.isdigit()` | Contains non-digit characters |
| `int(value) <= 0` | Number is not positive |

| Value | Result |
|---|---|
| `"30"`, `"60"` | Valid |
| `"0"` | Invalid: not above 0 |
| `"-10"`, `"2.5"`, `"abc"` | Invalid: `-`, `.` and letters aren't digits |
| `None`, `""` | Invalid: missing or empty |

**The order matters.** `or` stops at the first true condition (**short-circuit evaluation**), so each check protects the next one:

```python
# General example: without the earlier checks
None.isdigit()    # AttributeError: 'NoneType' object has no attribute 'isdigit'
int("abc")        # ValueError: invalid literal for int() with base 10: 'abc'
```

**Gotcha: `isdigit()` accepts more than 0 to 9.** `"²".isdigit()` is `True`, but `int("²")` raises a `ValueError`. `isdecimal()` is the closer match for `int()`: it returns `False` for `"²"`. It hardly matters for your own `.env` file, but it does for user input.

**JavaScript comparison:** `process.env` values are text too. `Number("abc")` gives `NaN` instead of an error, so a bad value can travel further before anyone notices.

**Interview Q:** *Why check `not value` before `value.isdigit()`?*

If the variable is missing, `value` is `None`, which has no `isdigit` method. `or` stops at the first true condition, so `isdigit()` only runs when there is text.

**Interview Q:** *Why not just write `int(os.getenv("X"))`?*

It still fails on bad input, but with an unclear message, and it accepts `0` and negative numbers. A negative lifetime would create tokens that are already expired. The check gives one message that says what to fix.

---

### 17. `timedelta`: a length of time

A `datetime` is a moment. A `timedelta` is a **duration**, not tied to any date.

```python
# General example
from datetime import UTC, datetime, timedelta

timedelta(minutes=30)     # 0:30:00
timedelta(hours=2)        # 2:00:00
timedelta(days=7)         # 7 days, 0:00:00

now = datetime.now(UTC)
expiration = now + timedelta(minutes=30)
```

```text
datetime  +  timedelta  =  datetime       14:00 + 30 min = 14:30
datetime  -  datetime   =  timedelta      14:30 - 14:00  = 30 min
```

- `timedelta(minutes=30).total_seconds()` is `1800.0`.
- The unit is written in the call, so `timedelta(minutes=30)` can't be mistaken for 30 seconds. That's why `_token_lifetime` returns a `timedelta` and not a number.
- Both datetimes need a timezone, or neither. Comparing `datetime.now()` with `datetime.now(UTC)` raises `TypeError: can't compare offset-naive and offset-aware datetimes`.

**JavaScript comparison:** there you add milliseconds by hand: `new Date(Date.now() + 30 * 60 * 1000)`.

**Interview Q:** *What's the difference between `datetime` and `timedelta`?*

`datetime` is a point in time, and `timedelta` is a duration. Adding a duration to a point gives another point; subtracting two points gives a duration.

---

## Types and models

### 18. `Literal["bearer"]`: a default value is not a limit

`Literal` allows only the exact values you list.

```python
class Token(BaseModel):
    access_token: str
    token_type: Literal["bearer"] = "bearer"
```

| Part | Meaning |
|---|---|
| `token_type` | Field name |
| `: Literal["bearer"]` | Only `"bearer"` is allowed |
| `= "bearer"` | Used when the value is left out |

My first version was `token_type: str = "bearer"`. That only sets a default, and any other text was still accepted:

```python
# General example
Token(access_token="abc123").token_type                    # 'bearer' in both versions
Token(access_token="abc123", token_type="something_else")
# with str:      accepted
# with Literal:  ValidationError: Input should be 'bearer'
```

| Declaration | Allowed values | If left out |
|---|---|---|
| `token_type: str` | Any text | Error: required |
| `token_type: str = "bearer"` | Any text | `"bearer"` |
| `token_type: Literal["bearer"]` | Only `"bearer"` | Error: required |
| `token_type: Literal["bearer"] = "bearer"` | Only `"bearer"` | `"bearer"` |

- **Upper and lower case matter:** `"Bearer"` is rejected.
- **Only checked when the object is created.** `token.token_type = "zzz"` afterwards is accepted, unless the model sets `validate_assignment=True`.
- **In a normal function, `Literal` checks nothing at runtime.** Only Pydantic and type checkers use it.

**`Literal` or `Enum`?** `Literal` is short and fits one or two fixed values in one place. An `Enum` such as `Role` fits a set of names used in many files, because you can write `Role.ADMIN` and loop over the members.

**TypeScript comparison:** a literal type, `token_type: "bearer"`. In Zod, `z.literal("bearer").default("bearer")`.

**Interview Q:** *What's the difference between `x: str = "bearer"` and `x: Literal["bearer"] = "bearer"`?*

Both use `"bearer"` when nothing is given. The first accepts any other text; the second accepts only `"bearer"`. The part after `:` says what's allowed, and the part after `=` is the default.

---

### 19. `Annotated`: a type plus extra information

`Annotated[Type, extra]` attaches extra information to a type. **Python itself ignores the extra part.** A library can read it and act on it.

```python
# General example
from typing import Annotated, get_type_hints

def greet(email: Annotated[str, "User email address"]): ...

get_type_hints(greet)                         # {'email': <class 'str'>}
get_type_hints(greet, include_extras=True)    # {'email': Annotated[str, 'User email address']}
```

| Example | Who reads the extra part |
|---|---|
| `Annotated[str, "User email address"]` | Nobody: it works like a comment |
| `Annotated[str, Field(min_length=1)]` | Pydantic: checks the length |
| `Annotated[OAuth2PasswordRequestForm, Depends()]` | FastAPI: creates the object and passes it in |

To a type checker, the parameter is simply the first type, so `form.username` is still checked and autocompleted.

**Why FastAPI prefers it over `form: X = Depends()`:** in the older style, `Depends()` sits in the place of a default value. If you call the function yourself in a test and forget the argument, Python passes the `Depends` object and the error appears later. With `Annotated`, Python says at once that the argument is missing.

**TypeScript comparison:** there's no direct equivalent, because types are removed before the code runs. In NestJS, parameter decorators such as `@Body()` do a similar job.

**Interview Q:** *What does `Annotated` do at runtime?*

Nothing by itself. It keeps the extra information next to the type, and libraries such as FastAPI and Pydantic read it.

---

### 20. `User(**record)`: from a database record to an object

TinyDB returns a dict with plain JSON values. `User(**record)` checks it and converts each value to the type in the model:

```python
def get_user_by_email(email: str) -> User | None:
    try:
        email = normalize_email(email)
    except ValueError:
        return None  # not a valid email, so no user can have it
    record = database.find_user_by_email(email)
    return User(**record) if record else None
```

| Field | In TinyDB (JSON) | In `User` |
|---|---|---|
| `id`, `email`, `hashed_password` | text | `str` |
| `is_active` | `true` | `bool` |
| `role` | `"user"` | `Role.USER` |
| `created_at` | `"2026-12-25T17:17:23.767542Z"` | `datetime` |

`model_dump(mode="json")` does the opposite when saving.

**A missing required field breaks the login.** `is_active` and `role` have defaults, but `created_at` doesn't. I removed it from one stored user and logged in: the API answered with a 500, although the login never uses that field.

```text
1 validation error for User
created_at
  Field required [type=missing, ...]
```

So adding a required field to a stored model breaks every **old** record. Give the new field a default, or update the old records first (a **migration**).

**Interview Q:** *You add a required field to a model, and existing users get a 500 at login. Why?*

Their stored records don't have the field, so creating the model from the record fails. Add a default value, or run a migration that fills the field in the old records.

---

### 21. Function or method? A dot isn't enough to tell

- **Function:** stands on its own in a module.
- **Method:** belongs to a class, and is called through an object or through the class. Python passes that object or class in as the first argument.

Both can be written with a dot. What matters is **what's on the left of the dot**:

| Call | Left of the dot | It is a |
|---|---|---|
| `verify_password(...)` | Nothing | Function |
| `user_service.authenticate_user(...)` | A module (a file) | Function |
| `jwt.encode(...)` | A module | Function |
| `email.lower()` | A string object | Method |
| `app.include_router(...)` | The `FastAPI` object | Method |
| `user.model_dump()` | A `User` object | Method |
| `bcrypt.verify(...)` | A class | Class method |
| `Token(...)` | Nothing | Neither: it creates an object from a class |

`jwt.encode` and `bcrypt.verify` look the same, but python-jose's `jwt` is a module and passlib's `bcrypt` is a class. Python can tell you:

```python
# General example
import inspect

type(user_service)                        # <class 'module'>
inspect.ismethod(jwt.encode)              # False
inspect.ismethod(bcrypt.verify)           # True
```

The same login check as a method would need a class:

```python
# General example
class UserService:
    def authenticate_user(self, email, password): ...

service = UserService()
service.authenticate_user(email, password)    # Python passes service as self
```

My project uses plain functions, because the service has nothing to remember between calls. A class helps when several methods share data, such as a database connection given to `__init__`.

**JavaScript comparison:** after `import * as userService from "./userService"`, `userService.authenticateUser()` is a function from a module. `email.toLowerCase()` is a method.

**Interview Q:** *What's the difference between a function and a method in Python?*

A method belongs to a class, and Python passes the object (`self`) or the class (`cls`) in automatically. A function has no such owner. `module.function()` is still a function: the dot only says where to find it.

**Interview Q:** *Service class or plain functions: how do you choose?*

Plain functions when there's nothing to keep between calls. A class when the methods share data, or when I want to pass in different versions of it, for example a fake one in tests.

---

### 22. `claims["sub"]` or `claims.get("sub")`: when the key is missing

Both read a value from a dict. They differ only when the key isn't there:

```python
# General example
claims = {"sub": "abc-123"}

claims["sub"]              # 'abc-123'
claims.get("sub")          # 'abc-123'

claims["role"]             # KeyError: 'role'
claims.get("role")         # None
claims.get("role", "user") # 'user': a default value
```

| Use | When |
|---|---|
| `d["key"]` | The key must be there. If it isn't, that's a bug, and you want to see it |
| `d.get("key")` | The key may be missing, and the next line handles `None` |

In `decode_access_token`, the token comes from outside, and the next line checks the value:

```python
user_id = claims.get("sub")
return user_id if isinstance(user_id, str) and user_id else None
```

**Gotcha: the default is only for a missing key.** If the key is there with the value `None`, you get `None`:

```python
# General example
{"role": None}.get("role", "user")    # None, not 'user'
```

**JavaScript comparison:** `claims.role` on an object gives `undefined`, like `.get()`. JavaScript has no built-in version that raises an error.

**Interview Q:** *When would you use `d["key"]` instead of `d.get("key")`?*

When the key must exist. A `KeyError` shows the problem at the right line. With `.get()`, a `None` can travel further and cause a confusing error somewhere else.

---

## Python ↔ JavaScript cheat sheet

| Python | JavaScript |
|---|---|
| `pyproject.toml` | `package.json` |
| `dependencies` | `dependencies` |
| `dependency-groups.dev` | `devDependencies` |
| `uv sync` | `npm install` |
| `uv sync --locked` | `npm ci` (closest match) |
| `uv add fastapi` | `npm install fastapi` |
| `uv add --dev pytest` | `npm install -D jest` |
| `uv.lock` | `package-lock.json` |
| `.venv/` | `node_modules/` |
| `pytest` | `jest` |
| `os.getenv("X")` | `process.env.X` |
| `now + timedelta(minutes=30)` | `new Date(Date.now() + 30 * 60 * 1000)` |
| `Literal["bearer"]` | `"bearer"` (a TypeScript literal type) |
