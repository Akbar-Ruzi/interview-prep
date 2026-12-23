# Backend Interview Notes: Securing the API

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Stack:** Python 3.15, FastAPI, Pydantic 2, TinyDB 4.9.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Supplier Directory API* notes, which cover `APIRouter`, `response_model`, `HTTPException` and the data access layer; the *StackMeet* notes, which cover 409 Conflict and why a unique index beats "check, then insert"; and this project's Python notes, which cover the `UserCreate`, `User` and `UserRead` models and custom exceptions.
> Snippets come from `services/api/user_service.py` and `services/api/routers/users.py`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it on a temporary database.

## Contents

1. The service layer: business rules between the route and the database
2. The service raises its own error, the route turns it into a 409
3. `create_user` step by step, and its race condition
4. Why `-> User` when `response_model=UserRead`?

---

### 1. The service layer: business rules between the route and the database

A **service layer** is a set of plain functions that hold the business rules. The route calls the service, and the service calls the database module.

```python
# user_service.py: no FastAPI import anywhere in this file
from services.api import database
from services.api.security import hash_password


def create_user(data: UserCreate) -> User: ...
def get_user_by_email(email: str) -> User | None: ...
def get_user_by_id(user_id: str) -> User | None: ...
```

```mermaid
flowchart TD
    A["<b>API Routes</b><br/>HTTP requests, responses and status codes"]
    B["<b>user_service.py</b><br/>Business logic, registration rules and password hashing"]
    C["<b>database.py</b><br/>Database read and write operations"]
    D[("<b>TinyDB</b><br/>JSON file storage")]
    A <--> B <--> C <--> D
```

The same layers during a registration:

```mermaid
flowchart TD
    A["<b>API Route</b><br/>Receives the registration request"]
    B["<b>user_service.py</b><br/>Checks email, generates UUID, hashes password"]
    C["<b>database.py</b><br/>find_user_by_email() · insert_user() · find_user_by_id()"]
    D[("<b>TinyDB</b><br/>healthcore_db.json")]
    A --> B --> C --> D
```

(`find_user_by_id()` is in `database.py`, but registration doesn't call it.)

**Each layer answers one question:**

| Layer | Question |
|---|---|
| Route | How do we talk to the client? |
| Service | What should happen? |
| Database module | How is the data stored and found? |

**Why the supplier routes have no service.** They call `database.py` directly, because they have few rules. Users have several: the email must be new, the password must be hashed, and the role is always `user`. Login will need `get_user_by_email` too, so the logic belongs in one shared place.

**Express comparison:** the same as routes or controllers → services → repositories.

**Interview Q:** *What is a service layer, and when is it worth adding?*

Plain functions with the business rules, separate from HTTP and storage. It's worth it when there are real rules, or when more than one caller needs them: a route, a script, a test. For a route that only reads a record, it can be an empty extra step.

**Interview Q:** *Why should a service not import FastAPI?*

It can then be called from anywhere, such as a seed script or a test, without a request. Changing the web framework wouldn't touch the business rules.

---

### 2. The service raises its own error, the route turns it into a 409

The service knows that the email is taken, but not that HTTP exists. So it raises an error with a **business** meaning, and the route translates it into a status code.

```python
# user_service.py
if database.find_user_by_email(data.email) is not None:
    raise EmailAlreadyRegisteredError(data.email)
```

```python
# routers/users.py
@router.post("", response_model=UserRead, status_code=status.HTTP_201_CREATED)
def register_user(body: UserCreate) -> User:
    try:
        return user_service.create_user(body)
    except user_service.EmailAlreadyRegisteredError:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="An account with this email already exists",
        )
```

```mermaid
flowchart TD
    A["user_service.create_user(body)"] --> B["Does the email already exist?"]
    B -->|No| C["Create user<br/><b>201 Created</b>"]
    B -->|Yes| D["Raise custom exception<br/><b>409 Conflict</b>"]
```

The service only raises the exception. The 409 itself is added by the route.

| Request | Response |
|---|---|
| New email | 201, and the user without `hashed_password` |
| The same email again | 409, `{"detail": "An account with this email already exists"}` |
| If the route didn't catch the error | 500, `Internal Server Error` |

The function returns a full `User`, including the hash. `response_model=UserRead` removes it from the response (see concept 4).

**Error or `None`?** This service uses both. `get_user_by_email` returns `None`, because "not found" is a normal answer to a search. `create_user` raises, because it couldn't do what it was asked, and a returned `None` is easy to ignore.

**Interview Q:** *Why not raise `HTTPException` inside the service?*

It ties the business rules to HTTP and FastAPI. A script that calls `create_user` would get a "409" that means nothing there. With its own error, each caller decides: the route sends a 409, and a script can print a message or skip the user.

**Interview Q:** *When should a function return `None`, and when should it raise?*

Return `None` when "nothing" is a normal result, such as a search. Raise when the function can't do its job, so the caller can't continue by accident.

---

### 3. `create_user` step by step, and its race condition

```python
def create_user(data: UserCreate) -> User:
    if database.find_user_by_email(data.email) is not None:
        raise EmailAlreadyRegisteredError(data.email)

    user = User(
        id=str(uuid4()),
        email=data.email,
        hashed_password=hash_password(data.password),
        is_active=True,
        role=Role.USER,
        created_at=current_utc_timestamp(),
    )
    database.insert_user(user.model_dump(mode="json"))
    return user
```

```mermaid
flowchart TD
    A["Receive validated UserCreate"] --> B{"Does the email already exist?"}
    B -->|Yes| X["<b>Raise exception</b><br/>EmailAlreadyRegisteredError"]
    B -->|No| C["Generate UUID"] --> D["Hash password"] --> E["Construct User"] --> F["Save to TinyDB"] --> G["Return User"]
```

- The check comes **first**, so a duplicate email doesn't cost a slow bcrypt hash.
- The server chooses `role`. Letting a client set it would allow **privilege escalation**: a normal user getting admin rights.

**The race condition.** Two requests with the same email can both pass the check before either one saves:

```text
Request A   check: free ── hash password (about 160 ms) ── save
Request B      check: free ── hash password (about 160 ms) ── save
                                                              → two accounts, same email
```

I ran `create_user` in two threads at the same time with one email: **both succeeded, and the table had two rows**. The slow hash makes the gap wide, and FastAPI runs normal `def` routes in several threads, so this can really happen.

| Fix | Works when |
|---|---|
| A `threading.Lock` around the check and the save | The API runs as one process |
| A `UNIQUE` constraint on the email column (PostgreSQL) | Always: the database refuses the second row, and the service turns that into the same 409 |

TinyDB has no unique constraint, so this project accepts the risk for now.

**Interview Q:** *Your code checks that an email is free before inserting. Can duplicates still happen?*

Yes. Two requests can both check before either inserts. The check gives a friendly message, but only a unique constraint in the database guarantees it. Keep both, and handle the constraint error as a 409.

---

### 4. Why `-> User` when `response_model=UserRead`?

The route declares two different types, because they answer two different questions:

```python
@router.post("", response_model=UserRead, status_code=status.HTTP_201_CREATED)
def register_user(body: UserCreate) -> User:
    return user_service.create_user(body)      # shortened: the try/except is in concept 2
```

- **`-> User`** is for Python and the type checker: what the function really returns.
- **`response_model=UserRead`** is for FastAPI: what the client is allowed to see.

```text
User                              UserRead
Internal object                   Public response
─────────────────────             ─────────────────────
id                                id
email                             email
hashed_password         ───▶      (password hash excluded)
role                              role
is_active                         is_active

FastAPI filters the returned object according to the declared response model.
```

(`created_at` is in both models too.)

**What happens with each combination,** when the function returns a full `User`:

| Declared | Hash in the response? | Type checker |
|---|---|---|
| `response_model=UserRead` and `-> User` | No | OK |
| `-> UserRead` only | No | Error: got `User`, expected `UserRead` |
| `-> User` only | **Yes, leaked** | OK |
| Neither | **Yes, leaked** | Nothing to check |

Without `response_model`, FastAPI uses the return type as the response model. That's why `-> User` alone leaks the hash: the filter then allows every field of `User`.

**Gotcha: returning a `Response` skips the filter.** If the route returns `JSONResponse(user.model_dump(mode="json"))`, FastAPI sends it as it is, and the hash is in the response even with `response_model=UserRead`.

**TypeScript comparison:** a function typed to return `UserRead` accepts a `User` variable, because TypeScript allows extra properties there. Nothing is removed at runtime, so `res.json(user)` in Express would send the hash. You have to pick the fields yourself or parse with a Zod schema.

**Interview Q:** *Why is the return type `User` if the response model is `UserRead`?*

The function really returns a `User`, so the annotation is honest and the type checker passes. `response_model` tells FastAPI to convert it to `UserRead` before sending. When both are present, `response_model` decides the response.

**Interview Q:** *Someone removes `response_model=UserRead` and leaves `-> User`. What breaks?*

No error appears, but the API starts returning `hashed_password`. A test that checks the hash isn't in the response would catch it.
