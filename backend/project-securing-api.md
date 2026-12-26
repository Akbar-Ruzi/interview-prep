# Backend Interview Notes: Securing the API

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Stack:** Python 3.15, FastAPI, Pydantic 2, TinyDB 4.9.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Supplier Directory API* notes, which cover `APIRouter`, `response_model`, `HTTPException` and the data access layer; the *StackMeet* notes, which cover 409 Conflict and why a unique index beats "check, then insert"; this project's Python notes, which cover the `UserCreate`, `User` and `UserRead` models, custom exceptions, `Annotated` and the pytest settings; and the *Talent Pipeline Tracker* notes, which cover `URLSearchParams`.
> Snippets come from `user_service.py`, `dependencies.py`, `database.py`, `routers/users.py` and `routers/auth.py` in `services/api/`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it on a temporary database.

## Contents

1. The service layer: business rules between the route and the database
2. The service raises its own error, the route turns it into a 409
3. `create_user` step by step, and its race condition
4. Why `-> User` when `response_model=UserRead`?
5. Dependency injection and `Depends`
6. `Annotated[OAuth2PasswordRequestForm, Depends()]`, piece by piece
7. The login is a form, not JSON
8. `Depends(get_current_user)`: pass the function, don't call it
9. A dependency with its own dependency
10. `get_user_by_id` and `find_user_by_id`: one lookup, two layers
11. Testing protected routes: an empty database for each test, and bad tokens
12. A test that finds the route you forgot to protect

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

**Why the supplier routes have no service.** They call `database.py` directly, because they have few rules. Users have several: the email must be new, the password must be hashed, and the role is always `user`. Login uses `get_user_by_email` too, so the logic belongs in one shared place.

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

**When does the conversion happen?** After the function returns. `GET /auth/me` works the same way: `read_me` returns a full `User`, and FastAPI then does roughly this:

```python
# General example
public = UserRead.model_validate(user, from_attributes=True)   # copies only the fields of UserRead
public.model_dump_json()                                       # turns them into JSON text
```

- `from_attributes=True` lets Pydantic read the values from an object. Without it, a `User` is refused: `Input should be a valid dictionary or instance of UserRead`.
- JSON has no date type, so `created_at` becomes text: `"2026-12-25T14:30:00Z"`.
- **The `User` object itself doesn't change.** I called `read_me(user)` directly in Python, and the result still had `hashed_password`. Only the HTTP response is filtered.

**Gotcha: returning a `Response` skips the filter.** If the route returns `JSONResponse(user.model_dump(mode="json"))`, FastAPI sends it as it is, and the hash is in the response even with `response_model=UserRead`.

**TypeScript comparison:** a function typed to return `UserRead` accepts a `User` variable, because TypeScript allows extra properties there. Nothing is removed at runtime, so `res.json(user)` in Express would send the hash. `type UserRead = Omit<User, "hashed_password">` doesn't help: types are gone when the code runs. You have to pick the fields yourself or parse with a Zod schema.

**Interview Q:** *Why is the return type `User` if the response model is `UserRead`?*

The function really returns a `User`, so the annotation is honest and the type checker passes. `response_model` tells FastAPI to convert it to `UserRead` before sending. When both are present, `response_model` decides the response.

**Interview Q:** *A route returns an object with a password hash. How does FastAPI keep it out of the response?*

With `response_model=UserRead`, FastAPI copies only the fields of `UserRead` from the returned object and sends those as JSON. The object inside the app still has the hash.

**Interview Q:** *Someone removes `response_model=UserRead` and leaves `-> User`. What breaks?*

No error appears, but the API starts returning `hashed_password`. A test that checks the hash isn't in the response would catch it.

---

### 5. Dependency injection and `Depends`

**Dependency injection** (DI) means a function **receives** the objects it needs from outside, instead of creating them itself.

- **Dependency:** something a function needs to do its job.
- **Injection:** giving it that thing from outside.

```python
# General example
# Without DI: the function creates its own database
def get_users():
    database = Database()
    return database.get_all_users()

# With DI, by hand: the caller passes it in
def get_users(database: Database):
    return database.get_all_users()

get_users(Database())
```

With `Depends`, FastAPI is the caller. It runs `get_database()` for each request and passes the result in:

```python
# General example
def get_database():
    return Database()


@app.get("/users")
def get_users(database: Annotated[Database, Depends(get_database)]):
    return database.get_all_users()
```

| Benefit | Why |
|---|---|
| Reusability | Many endpoints can share one dependency |
| Separation of concerns | Each function does its own job |
| Testability | A real dependency can be replaced with a fake one |
| Maintainability | Shared logic changes in one place |
| Less repeated code | FastAPI does the calling |

Common dependencies are a database connection, the logged-in user, permission checks and form data.

**In a test, replace the dependency** without touching the route:

```python
# General example
app.dependency_overrides[get_database] = lambda: FakeDatabase()
```

**Called once per request.** If two dependencies of the same request both need `get_database`, FastAPI calls it once and shares the result.

**JavaScript comparison:** passing `api` as a parameter, `getUsers(api)`, instead of writing `new ApiService()` inside the function. A test can then pass a mock: `getUsers(mockApi)`. Express has no built-in DI: middleware that sets `req.user` does a similar job.

**Interview Q:** *What is dependency injection?*

A function gets what it needs from outside instead of creating it. The function doesn't depend on how the object is made, so you can reuse it and test it with a fake.

**Interview Q:** *What does `Depends` do in FastAPI?*

It marks a parameter as a dependency. For each request, FastAPI calls the given function or class, fills in its inputs from the request, and passes the result to the route.

---

### 6. `Annotated[OAuth2PasswordRequestForm, Depends()]`, piece by piece

```python
@router.post("/login", response_model=Token)
def login(form: Annotated[OAuth2PasswordRequestForm, Depends(OAuth2PasswordRequestForm)]) -> Token:
    user = user_service.authenticate_user(form.username, form.password)
```

| Part | Meaning |
|---|---|
| `form` | The parameter that receives the object |
| `Annotated[type, extra]` | Joins a type with extra information |
| `OAuth2PasswordRequestForm` | The class: what type of object is needed |
| `Depends(...)` | Tells FastAPI to create that object and pass it in |

```mermaid
flowchart TD
    A["POST /auth/login request"] --> B["Extract and validate form fields"]
    B --> C["Create OAuth2PasswordRequestForm instance"]
    C --> D["Inject instance into login function"]
    D --> E["Execute login logic"]
```

It's as if FastAPI ran this for each request:

```python
# General example
form = OAuth2PasswordRequestForm(username="akbar@example.com", password="MyPassword123")
login(form)
```

**`Depends()` can be empty.** A class can be called like a function, so FastAPI can use the type itself as the dependency. These three do the same thing:

```python
# General example
form: Annotated[OAuth2PasswordRequestForm, Depends(OAuth2PasswordRequestForm)]   # explicit
form: Annotated[OAuth2PasswordRequestForm, Depends()]                            # short
form: OAuth2PasswordRequestForm = Depends()                                      # older style
```

FastAPI recommends the `Annotated` style.

**How to read the two forms:**

| Code | Read it as |
|---|---|
| `x: Annotated[SomeClass, Depends()]` | FastAPI, create a `SomeClass` object from the request and pass it in |
| `x: Annotated[SomeType, Depends(some_function)]` | FastAPI, call `some_function` and pass in what it returns |

**Three words to keep apart:** `OAuth2PasswordRequestForm` is the **class**, and `form` is an **instance** (object) of it. `Depends()` only **declares** what is needed. FastAPI's dependency injection system creates the object and passes it in.

**Why does `register_user(body: UserCreate)` not need `Depends`?** FastAPI creates that object too, but by another rule: a Pydantic model as a parameter means "read the JSON body". `OAuth2PasswordRequestForm` is a normal class, so FastAPI must be told what to do with it.

| | Registration | Login |
|---|---|---|
| Parameter | `body: UserCreate` | `form: Annotated[..., Depends(...)]` |
| Pydantic model | Yes | No |
| Request format | JSON | Form data |
| Needs `Depends` | No | Yes |

**What if it's wrong?**

- **`Depends` missing on the login form:** the app doesn't start. `FastAPIError: Invalid args for response field! Hint: check that <class '...OAuth2PasswordRequestForm'> is a valid Pydantic field type.`
- **`Depends()` added to a Pydantic model:** the app starts, but the fields are now read from the **URL**: `POST /users?email=...&password=...`. A password in a URL ends up in server logs.

**Interview Q:** *Why is `Depends()` empty in `Annotated[SomeClass, Depends()]`?*

It's a shortcut. With no argument, FastAPI uses the annotated class itself as the dependency, so you don't write its name twice.

**Interview Q:** *FastAPI also creates the `UserCreate` object. Why does only the login form need `Depends`?*

`UserCreate` is a Pydantic model, and FastAPI reads those from the JSON body by default. `OAuth2PasswordRequestForm` is a normal class that describes form fields, so `Depends` tells FastAPI to call it and fill in its parameters.

---

### 7. The login is a form, not JSON

`OAuth2PasswordRequestForm` follows the OAuth2 standard's "password" login. The standard says the data is sent as a **form**, with fields named `username` and `password`. This app logs in with an email, so the email goes in `username`.

```text
Registration (JSON)                          Login (form)
Content-Type: application/json               Content-Type: application/x-www-form-urlencoded

{                                            username=akbar%40example.com&password=MyPassword123
  "email": "akbar@example.com",
  "password": "MyPassword123"
}
```

From a React or Next.js frontend:

```ts
// General example
const response = await fetch("http://localhost:8000/auth/login", {
  method: "POST",
  body: new URLSearchParams({ username: email, password }),
});
const data = await response.json();   // { access_token: "...", token_type: "bearer" }
```

`fetch` sets the form `Content-Type` by itself when the body is a `URLSearchParams`.

| Request to `/auth/login` | Response |
|---|---|
| Form with the right email and password | 200 and the token |
| Form with a wrong password | 401 |
| Username or password missing, or left empty | 422, `Field required` |
| Only spaces in both fields | 401 |
| The same data as JSON | 422, `Field required` for both fields |

**Gotcha: don't build the text by hand.** In a form, `+` means a space and `&` starts a new field. With the email `a+b@example.com` and the password `p&q+1`, a hand-built body gave a 401. `URLSearchParams` encodes them (`a%2Bb%40example.com`), and the login worked.

**Why accept a form at all?** The **Authorize** button in FastAPI's `/docs` page sends the login this way. The form alone doesn't show the button: it appears when a route depends on an `OAuth2PasswordBearer`. In my project, `GET /auth/me` does, through `get_current_user`:

```python
# dependencies.py
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="auth/login")

def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]) -> User: ...

# routers/auth.py
@router.get("/me", response_model=UserRead)
def read_me(user: Annotated[User, Depends(get_current_user)]) -> User: ...
```

`oauth2_scheme` reads the token from the `Authorization` header, and answers 401 if there is none. It does **not** check the token: `get_current_user` does that next, as this project's authentication notes explain.

**Other ways to read a form:** `Annotated[str, Form()]` for one field, or `Annotated[LoginForm, Form()]` for a Pydantic model. Neither needs `Depends`.

**Interview Q:** *Your login gets a 422 "Field required", but the frontend sends both fields. What do you check?*

The request format. `OAuth2PasswordRequestForm` reads form data, so a JSON body looks empty to it. The field must also be named `username`, not `email`.

**Interview Q:** *A user leaves the password empty. Is that a 401 or a 422?*

A 422. FastAPI treats an empty form field as missing, so the request is rejected before the login code runs. A 401 means the fields were filled in, but the login was wrong.

**Interview Q:** *Why is the field called `username` when users log in with an email?*

The OAuth2 standard fixes the name. The value can be any identifier, so the route passes `form.username` as the email.

---

### 8. `Depends(get_current_user)`: pass the function, don't call it

```python
# routers/auth.py (docstring left out)
@router.get("/me", response_model=UserRead)
def read_me(user: Annotated[User, Depends(get_current_user)]) -> User:
    return user
```

There are no parentheses after `get_current_user`. You give FastAPI the **function itself**, and FastAPI calls it later, once for each request.

| Code | What happens |
|---|---|
| `Depends(get_current_user)` | FastAPI keeps the function and calls it for each request |
| `Depends(get_current_user())` | Python calls it right away, while the file loads. There is no request yet, so there is no token |

I tried the second version. The app doesn't start:

```text
TypeError: get_current_user() missing 1 required positional argument: 'token'
```

A dependency without required parameters fails too, with a different message. `Depends` then gets the returned value, and a text such as `"v"` can't be called: `TypeError: 'v' is not a callable object`.

**React comparison:** the same rule as an event handler.

```tsx
// General example
<button onClick={handleClick}>Login</button>     // runs on each click
<button onClick={handleClick()}>Login</button>   // runs during rendering
```

**Interview Q:** *Why does `Depends` take a function without parentheses?*

FastAPI must run it for every request, with that request's data. Parentheses would run it once, when the file loads, before any request exists.

---

### 9. A dependency with its own dependency

A dependency can ask for another dependency. This is a **sub-dependency** (or nested dependency). `read_me` needs a user, and `get_current_user` needs a token:

```python
# dependencies.py
def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]) -> User: ...

# routers/auth.py
def read_me(user: Annotated[User, Depends(get_current_user)]) -> User: ...
```

```mermaid
flowchart BT
    A["oauth2_scheme"] -->|Returns token string| B["get_current_user()"]
    B -->|Returns User object| C["read_me()"]
```

FastAPI starts with the innermost one and works outward. If one raises an error, everything after it is skipped: without a token, `get_current_user` never runs.

**Without `Depends`, you would write this in every route:**

```python
# General example: what FastAPI does for GET /auth/me
token = oauth2_scheme(request)             # really async, so FastAPI awaits it
user = get_current_user(token)
result = read_me(user=user)
response = UserRead.model_validate(result, from_attributes=True)
```

**The next step: roles.** A role check can build on `get_current_user` in the same way:

```python
# General example
def require_admin(user: Annotated[User, Depends(get_current_user)]) -> User:
    if user.role != Role.ADMIN:
        raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="Admin role required")
    return user
```

I tested it: no token gives 401, a normal user 403, and an admin 200.

**Protect a whole router at once.** When the routes don't need the user object, put the dependency on the router:

```python
# General example
router = APIRouter(prefix="/suppliers", dependencies=[Depends(get_current_user)])
```

Every route in it now answers 401 without a valid token, and a new route can't be forgotten. The returned user isn't passed to the routes. A route that needs it asks for it as a parameter too.

**Express comparison:** a chain of middleware, `router.get("/admin", requireAuth, requireAdmin, handler)`. In Express, you choose the order yourself. In FastAPI, the order comes from what each function asks for.

**Interview Q:** *What is a sub-dependency?*

A dependency that needs another dependency. FastAPI resolves the inner one first and passes its result to the outer one. For a protected route: token, then user, then route.

**Interview Q:** *How would you protect twenty routes without repeating code?*

I write the check once as a dependency and add it to the router with `dependencies=[Depends(get_current_user)]`. Routes that need the user also take it as a parameter. FastAPI still runs it only once per request.

---

### 10. `get_user_by_id` and `find_user_by_id`: one lookup, two layers

The names look alike, but both functions exist, and one calls the other:

```python
# dependencies.py
user = get_user_by_id(user_id)

# user_service.py
def get_user_by_id(user_id: str) -> User | None:
    record = database.find_user_by_id(user_id)
    return User(**record) if record else None

# database.py
def find_user_by_id(user_id: str) -> dict | None:
    return users.get(UserRecord.id == user_id)
```

```mermaid
flowchart TD
    A["dependencies.py<br/>get_current_user()"] --> B["user_service.py<br/>get_user_by_id()"]
    B -->|User or None| A
    B --> C["database.py<br/>find_user_by_id()"]
    C -->|dict or None| B
    C --> D[("TinyDB")]
    D -->|Record or None| C
```

| | `get_user_by_id()` | `find_user_by_id()` |
|---|---|---|
| File | `user_service.py` | `database.py` |
| Layer | Service layer | Data access layer |
| Responsibility | Retrieve and construct a `User` object | Query the database |
| Return type | `User \| None` | `dict \| None` |
| `role` in the result | `"user"` turned into `Role.USER` | `"user"`, plain text |

**Why not call `find_user_by_id` directly?** `get_current_user` reads `user.is_active`. A dict has no such attribute, and nobody has checked its values. The service gives back a real `User`, and `dependencies.py` doesn't need to know that TinyDB exists.

**Interview Q:** *Two functions look up a user by id. Isn't that duplicate code?*

No, they have different jobs. The database function runs the query and returns raw data. The service function turns that data into a checked `User`. If I replace TinyDB with PostgreSQL, only the database function changes.

---

### 11. Testing protected routes: an empty database for each test, and bad tokens

A test must never touch the real data file, and must not depend on what another test saved. A pytest **fixture** prepares what a test needs. Here it gives each test its own empty database in memory:

```python
# General example (my project has no tests for these routes yet)
@pytest.fixture
def client(monkeypatch):
    test_db = TinyDB(storage=MemoryStorage)                          # no file at all
    monkeypatch.setattr(database, "users", test_db.table("users"))   # undone after the test
    return TestClient(app)


@pytest.fixture
def user(client):
    body = {"email": "a@example.com", "password": "pw-123456"}
    return client.post("/users", json=body).json()
```

- A test gets a fixture by using its name as a parameter: `def test_x(client, user)`.
- `TestClient` sends requests to the app inside the same process. No server is started.
- This swap works because `database.py` is the only module that uses the table.
- `database.py` still opens its normal file when it's imported. Set `TINYDB_PATH` to a temporary path in `conftest.py`, before the app is imported.

**For security, the refused requests matter most.** The test makes its own tokens, so it can make bad ones:

```python
# General example
def make_token(user_id, secret=SECRET, minutes=30):
    exp = datetime.now(UTC) + timedelta(minutes=minutes)
    return jwt.encode({"sub": user_id, "exp": exp}, secret, algorithm="HS256")


@pytest.mark.parametrize(
    "changes",
    [{"minutes": -1}, {"secret": "another-secret"}],
    ids=["expired", "wrong signature"],
)
def test_bad_token(client, user, changes):
    token = make_token(user["id"], **changes)
    response = client.get("/auth/me", headers={"Authorization": f"Bearer {token}"})
    assert response.status_code == 401
```

`parametrize` runs the same test once for each value. An expired token needs no waiting: `minutes=-1` puts its end in the past.

| Group | What to test | Expected |
|---|---|---|
| Works | Register, login, valid token | 201, 200, 200 |
| Not logged in | No token, broken, expired, wrong signature, inactive user | 401 |
| Not allowed | Another user's record, own role change | 403, or the role stays the same |
| Bad input | Same email again, invalid data | 409, 422 |
| No leaks | `hashed_password` isn't in any response | |
| Nothing broke | Old routes still work with a valid token (**regression tests**) | Same as before |

**Gotcha: `dependency_overrides` can hide a bug.** Replacing `get_current_user` with a fake user is handy for testing other code. But then `GET /auth/me` answered 200 **without any token**. Use real tokens in the tests that check the protection.

**Jest comparison:** a fixture is like `beforeEach` plus its cleanup, `parametrize` is `test.each`, and `TestClient` is like `supertest`.

**Interview Q:** *How do you test an authenticated API?*

Each test gets its own empty database. I register a user, make tokens in the test and send real requests. I test a valid token, and then every way it can fail: missing, expired, wrong signature, deactivated user, someone else's record.

**Interview Q:** *How do you test an expired token without waiting 30 minutes?*

I sign a token in the test with the test secret and an `exp` in the past.

---

### 12. A test that finds the route you forgot to protect

Tests for single routes miss the route that nobody thought about. This test asks the app for **all** its routes and allows only a short public list:

```python
# General example
PUBLIC = {("POST", "/users"), ("POST", "/auth/login")}


def test_every_other_route_needs_a_token(client):
    open_routes = []
    for path, methods in app.openapi()["paths"].items():
        for method in methods:
            if (method.upper(), path) in PUBLIC:
                continue
            url = path.replace("{supplier_id}", "1")
            if client.request(method, url).status_code != 401:
                open_routes.append(f"{method.upper()} {path}")
    assert open_routes == []
```

I ran it on my project. It failed, and the list showed exactly the work that is left:

```text
POST /knowledge/query
POST /suppliers
GET /suppliers
GET /suppliers/{supplier_id}
DELETE /suppliers/{supplier_id}
PATCH /suppliers/{supplier_id}/rate
PATCH /suppliers/{supplier_id}/status
```

With `dependencies=[Depends(get_current_user)]` on the supplier router, all six supplier routes answered 401.

This is **secure by default**: a new route must be protected, or someone must add it to the public list on purpose, where a reviewer sees it.

**Gotcha: adding protection breaks old callers.** A frontend that calls `/suppliers` without a token starts getting 401. Change the frontend and the API together, and test the old routes again with a token.

**Interview Q:** *How do you make sure that nobody adds an unprotected route?*

A test goes through every route in the OpenAPI schema and calls it without a token. Anything outside a short public list must answer 401, or the build fails.
