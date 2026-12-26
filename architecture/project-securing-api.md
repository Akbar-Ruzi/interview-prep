# Architecture Interview Notes: Securing the API

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026): registration, login and tokens for an outpatient company with 12 clinics and 200 employees in the US and the UK.
> **Stack:** Python 3.15, FastAPI, TinyDB, bcrypt, JWT.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: this project's backend notes, which cover the service layer, dependency injection and the duplicate-email race condition; its database notes, which cover UUIDs, foreign keys and orphaned records; its authentication notes, which cover bcrypt, JWTs, HS256 vs RS256 and login timing; the *Supplier Directory API* notes, which cover `APIRouter`, the data access layer and when to leave TinyDB; the *Storing Data in Light Databases* course notes, which cover uvicorn; and the *StackMeet* notes, which cover JWT vs database sessions.
> Snippets come from `services/api/`. Snippets marked **General example** aren't in the project. Times were measured on my laptop with temporary data.

## Contents

**Code structure**

1. Layered architecture: which layer does this code belong to?
2. Separation of concerns: one login, two ways to write it
3. `main.py`: the entry point that puts the app together
4. Coupling, cohesion and the direction of dependencies
5. SOLID, with examples from one API
6. Circular imports: why `dependencies.py` exists
7. Folders by type or by feature, and file names
8. KISS and YAGNI: when not to add a layer

**System design: a login system**

9. How to answer a system design question
10. Requirements and estimates
11. The design today, and what breaks first
12. Scaling out: keep the servers stateless
13. Ending access early: database lookup or refresh tokens
14. When a part fails, and who did what
15. One API, two databases

---

## Code structure

### 1. Layered architecture: which layer does this code belong to?

In a **layered architecture**, the code is split into layers. Each has one kind of job, and calls go in one direction: from the client down to the storage.

```mermaid
flowchart TD
    C["Client — React / Next.js"] -->|HTTP request| A["API Layer — routers/auth.py"]
    A --> M["Data Models —<br/>user_models.py"]
    A --> S["Service Layer —<br/>user_service.py"]
    A --> SEC["Security — security.py"]
    S --> M
    S --> D["Data Access Layer —<br/>database.py"]
    S --> SEC
    D --> T[("Storage — TinyDB")]
```

The layers are API, service, data access and storage. `user_models.py` and `security.py` aren't steps on the way down: they're shared files that more than one layer uses.

**Where does new code go?** Ask what it does:

| Question | Place | In a Next.js project, for example |
|---|---|---|
| Does it handle an HTTP request or response? | `routers/` | `app/api/auth/login/route.ts` |
| Is it a business rule? | `user_service.py` | `services/userService.ts` |
| Does it read or write the database? | `database.py` | `repositories/userRepository.ts` |
| Does it describe or validate data? | `user_models.py` | TypeScript types and Zod schemas |
| Does it hash passwords or handle tokens? | `security.py` | `lib/security.ts` |
| Is it something many routes need before they run? | `dependencies.py` | A shared auth helper |
| Does it configure the app? | `main.py` | `next.config.ts` and the root layout |
| Is it a small helper with no better place? | `utils.py` | `utils.ts` |

**Can a layer be skipped?** In a **strict** design, each layer calls only the next one. In a **relaxed** design, it can skip one. My project is relaxed: the supplier routes call `database.py` directly, because they have few rules. Calls that go back **up** are never fine: `database.py` must not import a router.

**Interview Q:** *Describe the architecture of your project.*

"It's a FastAPI app with a layered architecture. Routers handle HTTP, a service layer holds the business rules, and one data access module talks to the database. Pydantic models validate the data, and password and token code is in its own module. So I can test the rules without HTTP, and replace the database without touching the routes."

**Interview Q:** *What are the disadvantages of layers?*

A small change, such as a new field, can touch several files, and some layers only pass data along. For a simple route I skip the service layer until there's a rule to put in it.

---

### 2. Separation of concerns: one login, two ways to write it

**Separation of concerns** means that different kinds of work are in different places. This login works, but does everything itself:

```python
# General example: everything in one function
@router.post("/login")
def login(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    email = form.username.strip().lower()
    record = users.get(UserRecord.email == email)
    if record is None or not record["is_active"]:
        raise HTTPException(status_code=401)
    if not bcrypt.verify(form.password, record["hashed_password"]):
        raise HTTPException(status_code=401)
    payload = {"sub": record["id"], "exp": datetime.now(UTC) + timedelta(minutes=30)}
    token = jwt.encode(payload, JWT_SECRET, algorithm="HS256")
    return {"access_token": token, "token_type": "bearer"}
```

It knows about HTTP, cleaning emails, TinyDB queries, bcrypt, token contents and expiry. My route only says what happens:

```python
# routers/auth.py (docstring and comments left out)
@router.post("/login", response_model=Token)
def login(form: Annotated[OAuth2PasswordRequestForm, Depends(OAuth2PasswordRequestForm)]) -> Token:
    user = user_service.authenticate_user(form.username, form.password)
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect email or password",
            headers={"WWW-Authenticate": "Bearer"},
        )
    access_token = create_access_token(user.id)
    token = Token(access_token=access_token)
    return token
```

I sent both versions a right login, a wrong password, an unknown email and a deactivated user. **The status codes were the same.** Separation doesn't change what the code does; it changes how easy it is to read, test and reuse.

The full path of a login, function by function:

```mermaid
flowchart TD
    A["Frontend sends POST /auth/login"] --> B["FastAPI matches the route"]
    B --> C["auth.py — login()"]
    C --> D["user_service.py — authenticate_user()"]
    D --> E["get_user_by_email()"]
    E --> F["normalize_email()"]
    F --> G["database.py — find_user_by_email()"]
    G --> H[("TinyDB")]
    H --> I["User found?"]
    I -->|Yes| J["security.py — verify_password()"]
    I -->|No| X["Return HTTP 401"]
    J --> K["Password valid?"]
    K -->|Yes| L["Return authenticated user"]
    K -->|No| X
    L --> M["security.py — create_access_token(user.id)"]
    M --> N["Token(access_token=...)"]
    N --> O["Return HTTP 200 with JSON"]
```

One check isn't in the diagram: after "User found?", `authenticate_user` also checks `user.is_active`. A deactivated user gets the same 401.

**Interview Q:** *Separation of concerns or single responsibility: what's the difference?*

Separation of concerns is the general idea: keep different kinds of work apart, at any size, such as frontend and backend, or layers. Single responsibility applies it to one module or class: it should have one reason to change.

**Interview Q:** *Your one-function login works. Why split it?*

To reuse and test the parts. Password checking can be tested without HTTP, a script can call the service, and a database change doesn't touch the login route. For a tiny script, one function would be fine.

---

### 3. `main.py`: the entry point that puts the app together

`main.py` creates the app and connects the parts. It has no business rules.

```python
# main.py (shortened)
from services.api.routers import auth, knowledge, suppliers, users

app = FastAPI(title="HealthCore API")
app.add_middleware(CORSMiddleware, ...)
app.include_router(users.router)
app.include_router(auth.router)
```

In `app.include_router(auth.router)`, `auth` is the module `auth.py`, and `router` is the `APIRouter` object inside it.

The start command says where to find the app:

```text
uvicorn services.api.main:app --reload

services.api.main   the module: services/api/main.py
app                 the variable inside it
--reload            restart when the code changes (development only)
```

The name `main.py` is only a convention. With `application.py`, the command would be `services.api.application:app`.

**Two different moments:**

```mermaid
flowchart LR
    subgraph start["Once, when the server starts"]
        direction TB
        A["uvicorn imports main.py"] --> B["app is created"] --> C["Routers are registered"]
    end
    subgraph req["For each request"]
        direction TB
        D["POST /auth/login arrives"] --> E["FastAPI finds the route"] --> F["login() runs"]
    end
    start --> req
```

I checked it: after importing `main.py`, `/auth/login` was registered, but the login code had run 0 times. After one request, it had run once.

**What belongs here:** creating the app, routers, middleware such as CORS, exception handlers, and startup and shutdown code. A place where all parts are connected is called a **composition root**.

**Express comparison:** `app.ts` or `server.ts`, with `app.use("/auth", authRouter)`.

**Interview Q:** *What is a composition root?*

The one place, close to the entry point, where the parts of an app are created and connected. The other files don't decide how the app is put together, so a part can be added or replaced there.

**Interview Q:** *When does code at the top level of a Python module run?*

Once per process, at the first import. So a slow or failing line there slows down or stops the start of the whole API. Code inside a route function runs for each request.

---

### 4. Coupling, cohesion and the direction of dependencies

- **Cohesion:** how well the things inside one file belong together. You want it **high**.
- **Coupling:** how much one file depends on the details of another. You want it **low**.

`security.py` has high cohesion: everything in it is about passwords and tokens. It has low coupling: it imports nothing else from the project.

The imports show who depends on whom:

```mermaid
flowchart TD
    M["main.py"] --> R["routers/auth.py, routers/users.py"]
    R --> S["user_service.py"]
    R --> DEP["dependencies.py<br/>get_current_user"]
    DEP --> S
    R --> SEC["security.py"]
    DEP --> SEC
    S --> SEC
    S --> DB["database.py"]
    S --> MOD["user_models.py"]
```

(Shortened: routers and `dependencies.py` also import `user_models.py`. Only `routers/auth.py` uses `get_current_user` so far, for `GET /auth/me`.)

**All arrows point down, and none point back up.** The files at the bottom don't know who uses them, so a change in a route can't break them. I checked it: loading `user_service.py` doesn't load FastAPI at all.

**Interview Q:** *What do low coupling and high cohesion mean?*

High cohesion: a module does one kind of job. Low coupling: modules know little about each other's details. Together they mean that most changes touch one file.

**Interview Q:** *How do you notice that coupling is too high?*

A small change needs edits in many files, a test needs half the app to run, or two files import each other.

---

### 5. SOLID, with examples from one API

Five principles for code that is easy to change. They were written for classes, but the ideas also fit modules and functions.

| | Principle | In simple words | In this project |
|---|---|---|---|
| **S** | Single responsibility | One reason to change | `security.py` changes when password or token rules change |
| **O** | Open/closed | Add behaviour without editing working code | A new permission rule is a new dependency on top of `get_current_user` |
| **L** | Liskov substitution | A child type works wherever its parent is expected | `except JWTError` also handles `ExpiredSignatureError`, its child |
| **I** | Interface segregation | Don't ask for more than you need | `create_access_token(user_id)` takes an id, not a whole `User` |
| **D** | Dependency inversion | Rules depend on an abstraction, not on a detail | **Not followed:** `user_service.py` imports the TinyDB module directly |

**Single responsibility: "one reason to change".** To check it, ask which files a change would touch:

| Change | Files |
|---|---|
| Another password hashing algorithm | `security.py`, and the 72-byte password limit in `user_models.py`, which exists only because of bcrypt |
| What is inside a token | `security.py` |
| How long a token is valid | Only `.env` |
| PostgreSQL instead of TinyDB | `database.py` and its settings |
| Who may log in | `user_service.py`; `dependencies.py` for tokens already given out |
| The login URL | `routers/auth.py`, and `tokenUrl` in `dependencies.py` |
| A new group of routes | A new router file, and one line in `main.py` |

The login URL is easy to miss. On a copy, I changed the prefix `/auth` to `/session` and used `get_current_user` in a test route. The login moved, but `/docs` still pointed to the old `auth/login`, so its Authorize button would fail. There was no error at startup.

**One responsibility doesn't mean one step.** `authenticate_user` finds the user, checks `is_active` and verifies the password. All three answer one question: may this person log in? A separate function for every line would only make the code harder to follow.

**Open/closed.** `require_role` adds a rule, and `get_current_user` stays as it is:

```python
# General example
def require_role(role: Role):
    def check(user: Annotated[User, Depends(get_current_user)]) -> User:
        if user.role != role:
            raise HTTPException(status_code=403, detail="Not allowed")
        return user
    return check


@router.get("/admin")
def admin_page(user: Annotated[User, Depends(require_role(Role.ADMIN))]): ...
```

**Dependency inversion.** Following it would mean that the service describes what it needs, and the database module fits that description:

```python
# General example
from typing import Protocol


class UserStore(Protocol):
    def find_user_by_email(self, email: str) -> dict | None: ...
    def insert_user(self, data: dict) -> dict: ...


def create_user(data: UserCreate, store: UserStore) -> User: ...
```

Any object with these two methods fits, like a TypeScript `interface`. My project skips this on purpose: there is one database, and a test can point `TINYDB_PATH` at a temporary file.

**Dependency inversion is not dependency injection.** Injection is **how** a function gets an object: from outside. Inversion is about **what** it depends on: a description instead of a concrete module. You can have one without the other.

**Interview Q:** *Explain SOLID with an example from your own work.*

Pick one or two letters and be concrete. "Single responsibility: password hashing is in `security.py`, so the routes and the service don't change if I move from bcrypt to Argon2. Open/closed: I can add an admin check as a new dependency without touching the login check."

**Interview Q:** *Does single responsibility mean that a function should do only one thing?*

It should have one purpose, but it can take several steps. I split a function when a part has its own reason to change, or when something else needs that part.

**Interview Q:** *Where does your project break SOLID, and why?*

The user service imports the database module directly, so it breaks dependency inversion. With only one database, an extra abstraction had no benefit yet. I'd add it when a second storage is needed.

---

### 6. Circular imports: why `dependencies.py` exists

A **circular import** is when two files import each other. `get_current_user` seems to belong in `security.py`, but it needs `user_service.py`, which already imports `security.py`:

```text
Wrong:   security.py  →  user_service.py  →  security.py        a circle

Right:   dependencies.py  →  user_service.py  →  security.py    one direction
         dependencies.py  →  security.py
```

I tried the wrong version on a copy:

```text
ImportError: cannot import name 'hash_password' from partially initialized module
'services.api.security' (most likely due to a circular import)
```

Python runs a file from top to bottom at its first import. `security.py` stopped at its import line to load `user_service.py`, which asked for `hash_password` before that function existed.

| Fix | When |
|---|---|
| Move the code that needs both files into a third file **above** them | Usually the best: the direction becomes clear |
| Move the shared code into a file **below** both | Both files need the same helper |
| Import inside the function | A quick fix: it works, but hides the problem |

**JavaScript comparison:** ES modules allow a circle, but using the value too early gives `ReferenceError: Cannot access 'x' before initialization`.

**Interview Q:** *How do you fix a circular import?*

I treat it as a design problem. One of the files has two jobs, so I move the part that needs both into its own file. Importing inside a function only hides it.

---

### 7. Folders by type or by feature, and file names

```text
By type (my project now)          By feature

services/api/                     services/api/
├── main.py                       ├── main.py
├── database.py                   ├── database.py
├── security.py                   ├── suppliers/
├── models.py                     │   ├── router.py
├── user_models.py                │   └── models.py
├── user_service.py               └── users/
└── routers/                          ├── router.py
    ├── suppliers.py                  ├── models.py
    └── users.py                      ├── service.py
                                      └── security.py
```

(Only the main files are shown. `models.py` on the left holds the supplier models.)

| | By type | By feature |
|---|---|---|
| Good when | The app is small | The app has several areas |
| One change to "users" | Touches files in several places | Stays in one folder |
| Moving an area to its own service | Hard: its files are spread out | Easier: it's already together |

**File names while the files share one folder:** use `{domain}_{responsibility}.py`.

```text
Now                         Clearer

services/api/               services/api/
├── models.py               ├── supplier_models.py
├── user_models.py          ├── user_models.py
└── user_service.py         └── user_service.py
```

`models.py` was a good name while suppliers were the only area. Next to `user_models.py`, it no longer says whose models it holds. I plan to rename it. On a copy, only one import needed a change, in `routers/suppliers.py`. Until I changed it, the API didn't start: `ModuleNotFoundError: No module named 'services.api.models'`.

A `supplier_service.py` isn't needed yet: it makes sense when suppliers get real business rules.

**A sign that it's time for folders by feature:** many names repeat the same prefix, such as `user_models.py` and `user_service.py`. In a `users/` folder, the prefix goes away.

**Interview Q:** *How would you structure a growing backend?*

Start by type while it's small. When an area has four or five files, give it its own folder with its router, models and service. Shared code, such as the database connection, stays outside.

---

### 8. KISS and YAGNI: when not to add a layer

- **KISS** (Keep It Simple, Stupid): choose the simplest design that solves the problem.
- **YAGNI** (You Aren't Gonna Need It): don't build something for a need you only imagine.

Two parts of the same API, with different answers:

| | Suppliers | Users |
|---|---|---|
| Path | route → `database.py` | route → `user_service.py` → `database.py` |
| Rules | Few | Unique email, hashing, default role, active accounts |
| Service layer | No: it would only pass data along | Yes |

**Each layer has a cost:** one more file to read, one more place to change, one more step when you look for a bug.

**Interview Q:** *Can code be too well designed?*

Yes. Layers and abstractions that nobody uses make code slower to read and change. I add one when there's a real reason: a second caller, a second implementation, or rules that need a home.

---

## System design: a login system

### 9. How to answer a system design question

The interviewer wants to see how you think. There isn't one correct design.

```mermaid
flowchart TD
    A["<b>1. Requirements</b><br/>What must it do? For how many users?"]
    B["<b>2. Estimates</b><br/>Requests per second, amount of data"]
    C["<b>3. API and data</b><br/>Main endpoints and tables"]
    D["<b>4. Simple design</b><br/>Client, API, database"]
    E["<b>5. What breaks first?</b><br/>Find the limit, then fix it"]
    F["<b>6. Trade-offs and failures</b><br/>What did you give up? What if a part stops?"]
    A --> B --> C --> D --> E --> F
```

**Common mistakes:**

- Drawing boxes before asking questions.
- Adding a cache, a queue and ten services without a number that shows they're needed.
- Never saying what the design is bad at.

**Interview Q:** *"Design a login system." What do you say first?*

I ask questions. Who logs in: employees or the public? How many, and how many at the same time? Which kinds of login: password, Google, two-factor? How fast must a blocked user lose access? Are there legal rules for the data?

---

### 10. Requirements and estimates

**Two kinds of requirements:**

| Functional: what it does | Non-functional: how well it does it |
|---|---|
| Register with email and password | A login takes less than a second |
| Log in and get a token | Works when one server stops |
| Block a user | A blocked user loses access at once |
| Different rights for each role | Passwords and tokens never appear in logs |

HealthCore works with patient data in two countries, so HIPAA (US) and UK GDPR (UK) add requirements too, such as recording who accessed what.

**Estimates are simple maths.** The method matters more than the exact result:

```text
Requests per second (average)  =  requests per day / 86,400
Peak                           =  average × 10        (a rough guess: ask or measure)
```

| | HealthCore employees | Example: a public app |
|---|---|---|
| Users | 200 | 1,000,000 |
| Logins | All within 5 minutes in the morning | 200,000 a day (20% of users) |
| Logins per second at the peak | 200 / 300 = **0.7** | 2.3 × 10 = **23** |
| One bcrypt check | 0.16 s of one CPU core | 0.16 s of one CPU core |
| CPU cores for passwords | 0.7 × 0.16 = **0.1** | 23 × 0.16 = **about 4** |

So for HealthCore's employees, one small server is enough. The slow part of a login is bcrypt, and that uses the **CPU**, not the database.

**Interview Q:** *What's the difference between functional and non-functional requirements?*

Functional is what the system does: "a user can log in". Non-functional is how well: speed, availability, security. The second kind usually decides the design.

**Interview Q:** *Your login takes 160 ms because of bcrypt. Would you make it faster?*

No, the slowness protects the passwords. I'd add CPU cores or servers for the peak, and limit attempts, so an attacker can't keep the CPU busy with fake logins.

---

### 11. The design today, and what breaks first

```mermaid
flowchart LR
    B["Browser"] -->|"HTTP"| A["FastAPI<br/>one process"]
    A --> F[("TinyDB<br/>one JSON file")]
```

I filled the `users` table with different amounts of data and measured:

| Users | File size | Find one user | Add one user |
|---|---|---|---|
| 1,000 | 0.2 MB | 0.9 ms | 0.8 ms |
| 10,000 | 2.5 MB | 10 ms | 8 ms |
| 100,000 | 25.5 MB | 124 ms | 98 ms |

Ten times more users makes it about ten times slower, because TinyDB reads the **whole file** each time. A database **index** finds one row without reading all the others.

**A second process is worse than slow.** I let two processes add 200 users each to the same file. One of them crashed with `ValueError: Document with ID 2 already exists`, and only 200 of the 400 users were saved. So this design can't use more than one process.

**What breaks, in order:**

| | Problem | Fix |
|---|---|---|
| 1 | Only one process can use the file | PostgreSQL |
| 2 | Lookups get slower with every user | An index on `email` and on `id` |
| 3 | Two accounts with the same email | A `UNIQUE` constraint |
| 4 | One server's CPU is full of bcrypt checks | More servers |

One change, the database, solves the first three.

**Interview Q:** *What is a bottleneck, and how do you find it?*

The part that reaches its limit first and slows everything else. Measure each step under load. In my login, bcrypt takes 160 ms at any size, but at 100,000 users the file lookup takes almost as long.

---

### 12. Scaling out: keep the servers stateless

| | Vertical scaling | Horizontal scaling |
|---|---|---|
| Means | A bigger server | More servers |
| Good | Simple, no code change | Can keep growing, and one server can stop |
| Bad | Has a maximum size, and it's still one server | Needs a load balancer and shared data |

```mermaid
flowchart TD
    B["Browser"] -->|HTTPS| LB["<b>Load balancer</b><br/>sends each request to a healthy server"]
    LB --> A1["API server 1"]
    LB --> A2["API server 2"]
    LB --> A3["API server 3"]
    A1 & A2 & A3 --> PG[("<b>PostgreSQL</b><br/>users")]
    A1 & A2 & A3 --> RD[("<b>Redis</b><br/>login attempts")]
```

**Stateless** means a server keeps nothing between requests that another server would need. Any server can then answer any request.

| In my project | Ready for several servers? |
|---|---|
| Login tokens | Yes: every server with the same `JWT_SECRET` can check them |
| Users in a JSON file | No: move to PostgreSQL |
| A lock in memory against duplicate emails | No: each server has its own. Use a `UNIQUE` constraint |
| Counting failed logins in memory (not built) | No: with 3 servers, an attacker gets 3 times the attempts. Use Redis |

**Redis** is a very fast store that keeps its data in memory. It fits counters and other small, short-lived data.

**Interview Q:** *What must change before you can run your API on three servers?*

Everything a server keeps for itself must move to a shared place: users to PostgreSQL, counters to Redis, and the duplicate check to a database constraint. The tokens already work, because each server can verify them with the shared secret.

**Interview Q:** *Vertical or horizontal scaling: which first?*

Vertical, because it's quick and needs no code change. Horizontal when one server isn't enough, or when the system must survive losing one.

---

### 13. Ending access early: database lookup or refresh tokens

A signed token stays valid until it expires. What if an employee leaves today?

**My project looks up the user for each request** (in `get_current_user`):

```python
user_id = decode_access_token(token)
if user_id is None:
    raise credentials_error
user = get_user_by_id(user_id)
if user is None or not user.is_active:
    raise credentials_error
return user
```

I tested it with one token. After I deactivated the user, the same token got a **401** at once. After I changed the role, the new role also worked at once, because the role isn't in the token.

**The other way is two tokens:**

- **Access token:** short, for example 15 minutes. Checked without the database.
- **Refresh token:** long, for example 7 days. Stored in the database, and used only to get a new access token. Deleting it ends the login.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database
    C->>A: Log in
    A->>D: Save refresh token
    A-->>C: Access token (15 min) + refresh token (7 days)
    C->>A: Request + access token
    A-->>C: Data (no database check of the user)
    Note over C,A: 15 minutes later
    C->>A: Refresh token
    A->>D: Still valid, user still active?
    A-->>C: New access token
```

| | Lookup on each request (mine) | Access + refresh token |
|---|---|---|
| A blocked user loses access | At once | When the access token expires, up to 15 minutes |
| Database work | One lookup per request | One lookup per refresh |
| Code | Simple | More: storing, renewing and deleting tokens |
| Fits | An internal app, or sensitive data | Very many requests, or several services |

For patient data and 200 employees, the lookup is the better choice: blocking someone at once matters more than saving a fast query.

**Interview Q:** *Your token is stateless, but you query the user on every request. Isn't that pointless?*

It gives up part of the benefit on purpose. In return, a blocked user or a changed role takes effect at once. The lookup uses an indexed id, so it's cheap in a real database, and I still don't store sessions.

**Interview Q:** *Why have a refresh token at all? Why not one token for 7 days?*

A stolen 7-day token works for 7 days, and nothing can stop it if the server never checks the database. With two tokens, the one sent with every request is only useful for minutes, and the long one can be deleted.

---

### 14. When a part fails, and who did what

A **single point of failure** is a part that stops the whole system when it stops.

| Part | If it stops | What helps |
|---|---|---|
| One API server | Nobody can log in | Several servers and a **health check**, so the load balancer skips a broken one |
| Database | Nobody can log in | A **replica** (a live copy) that can take over |
| Database, data deleted by mistake | The replica deletes it too | **Backups**, and testing that they can be restored |
| Redis | Failed logins can't be counted | Decide first: allow logins without the limit, or refuse them all |

**A replica is not a backup.** It copies mistakes within seconds.

**Audit log.** A healthcare system must be able to show who did what. A login system should record successful and failed logins, blocked users and role changes:

```json
{ "time": "2026-12-25T17:17:23Z", "event": "login_failed", "user_id": null, "ip": "203.0.113.7" }
```

Never write a password or a token to a log. My project doesn't have an audit log yet.

**Interview Q:** *What's the difference between a replica and a backup?*

A replica is a live copy, used when the main database stops. A backup is an old copy, used when the data itself is wrong or deleted. You need both.

**Interview Q:** *What would you improve first in your own login system?*

I'd move the users to PostgreSQL with a unique email, because that fixes lost data, slow lookups and duplicates together. Then I'd limit login attempts and add an audit log. I wouldn't add more servers yet: 200 employees need about a tenth of one CPU core.

---

### 15. One API, two databases

The next project adds an inventory. Its data goes to Supabase (hosted PostgreSQL), and the users stay in TinyDB. Using a different storage for each kind of data is called **polyglot persistence**.

```mermaid
flowchart TD
    F["<b>HealthCore Frontend</b><br/>React application"]
    subgraph API["FastAPI Backend"]
        direction TB
        A["/auth"]
        U["/users"]
        P["/profiles"]
        S["<b>Security & Service Layer</b><br/>JWT · bcrypt · get_current_user()"]
        P --- S
        U --- S
        A --- S
    end
    T["<b>TinyDB</b><br/>Users + Profiles<br/>JSON storage"]
    B["<b>Supabase</b><br/>Inventory data<br/>Future milestone"]
    F -->|HTTP + JWT| API
    API --- T
    API --- B
    style B stroke-dasharray: 5 5
```

The diagram is the plan. Today, `/auth` and `/users` exist, `/profiles` and Supabase don't. The existing `/suppliers` and `/knowledge` routes aren't in it.

**The link between the two** is the user's UUID. An inventory row in PostgreSQL stores it as `user_uuid`. The id comes from `get_current_user`, never from the request body, so nobody can act in another user's name.

**What you lose with two databases:**

| Inside one PostgreSQL database | Across TinyDB and PostgreSQL |
|---|---|
| A foreign key checks that the user exists | Nothing checks it: `user_uuid` is just a value |
| A `JOIN` gets the row and the user's email | Two lookups, combined in Python |
| One transaction covers both writes | Each database saves on its own |
| One backup, from one moment | Two backups that may not match |

**So the application must do that work:** `get_current_user` proves that the user exists before anything is saved. A user with inventory records should be **deactivated**, not deleted, so that old records don't point to nobody.

**When is it worth it?** When the data has really different needs, such as orders in PostgreSQL and a search index or a cache next to it. Here, it's a rule of the assignment. In a real product, I'd move the users to PostgreSQL too, and all four problems would be gone.

**Interview Q:** *Your users are in one database and your orders in another. What problems do you expect?*

No foreign keys, joins or transactions across them. The application checks that the user exists, combines the data itself, and must handle one write working while the other fails. I share a stable UUID between them and deactivate users instead of deleting them.

**Interview Q:** *When would you use more than one database?*

When one can't do both jobs well, for example PostgreSQL for orders and Redis for a cache. Each extra database adds backups, monitoring and consistency problems, so I start with one.
