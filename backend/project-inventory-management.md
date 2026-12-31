# Backend Interview Notes: Inventory Management

> **Source:** project, HealthCore "Inventory Management with ORM & Dual Database" (4Geeks Academy, Milestone 5, started December 2026).
> **Stack:** FastAPI, SQLModel, Pydantic 2, PostgreSQL (Supabase), TinyDB for the users.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Securing the API* notes, which cover `get_current_user`, `Depends`, protecting a whole router, `response_model`, the service layer, tests and using two databases; the *Supplier Directory API* notes, which cover input vs output models and `APIRouter`; and this project's database notes, which cover the ORM, sessions, the stock calculation and row locks.
> `get_db` is written in `services/api/database.py`. The queries in this file were first in `inventory_service.py`; they have since moved to `inventory_repository.py`, and the service calls them. The tables are written in `inventory_models.py`, and `main.py` creates them when the app starts. The schemas are written in `inventory_schemas.py`. The inventory router is protected and has the three product routes, the inbound route, the outbound route and the order list. The service, `inventory_service.py`, saves supplies, deliveries and consumptions and calculates the stock. Concept 12 shows the outbound route in one function, as first planned; concept 16 shows the finished version. I ran them in a small test version on PostgreSQL 16 with temporary data. Every output shown comes from that test.

## Contents

1. The big picture: one page to review before an interview
2. `get_db` with `yield`: one session per request
3. `lifespan`: code that runs once, at the start and at the end
4. From `uvicorn` to ready: what happens when the app starts
5. The whole life of a request, from React to Supabase and back
6. Two dependencies in one route, and passing the session on
7. One session object, all the way from `get_db` to `session.get()`
8. The login check on the router, and the user in the route
9. Table model or schema: `table=True` doesn't validate
10. `POST /inventory/orders/inbound`: three inputs become one row
11. `_get_supply_or_404`: a guard clause that turns `None` into a 404
12. `POST /inventory/orders/outbound`: check everything, then save
13. One list from two tables
14. What runs once, and what runs for each request
15. Registration through all layers: what travels on each arrow
16. An outbound order through three files: who decides what

---

### 1. The big picture: one page to review before an interview

**In one sentence:** 12 clinics track their medical supplies in separate spreadsheets. This API gives them one shared inventory, where the stock is always calculated and every movement shows who made it.

```mermaid
flowchart TD
    C["Client / API Request"]
    F["<b>FastAPI</b><br/>Pydantic validation<br/>/inventory router"]
    T["<b>TinyDB</b><br/>Existing database<br/>———<br/>Users<br/>Authentication<br/>User UUID"]
    S["<b>Supabase</b><br/>PostgreSQL + SQLModel<br/>———<br/>MedicalSupply<br/>SupplyDelivery<br/>SupplyConsumption"]
    C --> F
    F --> T
    F --> S
```

**The six routes, all behind a login:**

| Method | Route | What it does |
|---|---|---|
| GET | `/inventory/products` | List supplies with their stock |
| POST | `/inventory/products` | Create a supply; its stock starts at 0 |
| GET | `/inventory/products/{id}` | One supply with its stock |
| POST | `/inventory/orders/inbound` | Record a delivery: stock goes up |
| POST | `/inventory/orders/outbound` | Record a consumption: stock goes down, or 400 |
| GET | `/inventory/orders` | All movements, with the supply and `user_uuid` |

There is no route to change or delete a stock number. A mistake is corrected with a new movement.

**The story of one request:**

1. The client sends a request to the inventory router.
2. `get_current_user` checks the token and finds the user in TinyDB.
3. Pydantic validates the body, and FastAPI provides a database session.
4. The route does its work: create a supply, record a delivery, check the stock and record a consumption, or read.
5. A successful write is committed. A failed one leaves nothing behind. The session is closed after the request.

**The 6 phases:**

| Phase | Goal | Main result |
|---|---|---|
| 1. Discovery | Check the repo, the login and Supabase | Nothing is missing before coding |
| 2. Database and models | Engine, `get_db`, three tables | Tables and foreign keys in Supabase |
| 3. Schemas and stock logic | Input and output models, `get_stock` | One tested stock function |
| 4. API | The six routes | Working, protected endpoints |
| 5. Seed and check | Example data, all error cases | Correct totals |
| 6. Submission | Review, commit, push | Pull request |

On December 26, 2026, the login, the engine, `get_db`, the three tables, their creation at startup, the empty, protected router, the schemas and the stock calculation were written. The three product routes followed on December 27. The order routes were not written yet.

**Four things to remember:**

- **Two databases, one job each.** Users in TinyDB, inventory in PostgreSQL, linked by the user's UUID.
- **Stock is calculated, never stored.**
- **Check first, then save.** A refused request changes nothing.
- **The user comes from the token,** never from the request body.

**Interview Q:** *Describe this project in 30 seconds.*

"It's a FastAPI inventory for a healthcare company with 12 clinics. Login data stays in TinyDB, and supplies and movements are in PostgreSQL, through SQLModel. The stock isn't stored: it's deliveries minus consumptions, so it always matches the history. Each movement records the logged-in user. If someone asks for more than there is, the API refuses and saves nothing, and a row lock stops two people from taking the last units together."

(Change the tense to what is really built when you say it.)

---

### 2. `get_db` with `yield`: one session per request

```python
def get_db() -> Iterator[Session]:
    """Give one request its own database session, and close it when the request ends."""
    with Session(engine) as session:
        yield session


Db = Annotated[Session, Depends(get_db)]


@router.get("/products/{supply_id}", response_model=MedicalSupplyRead)
def read_supply(supply_id: int, db: Db): ...
```

A dependency with `return` only gives a value. With **`yield`**, it also cleans up:

```mermaid
flowchart TD
    A["Request arrives"] --> B["Code before yield: open the session"]
    B --> C["yield: the route gets the session and runs"]
    C --> D["Code after yield: close the session"]
```

**"The yielded session"** means the session that `yield` handed over, just as "the returned value" is what `return` gave back.

**Why pause, keep open and continue later?**

| Question | Answer |
|---|---|
| Why does `get_db` pause? | If it went on, it would leave the `with` block and close the session too early |
| Why must the session stay open? | The route and the service still need it for their queries |
| Why must it continue later? | Somebody has to clean up when the work is done |

Only `get_db` is paused. FastAPI goes on and runs the route.

**Like a library book:** the librarian takes a book from the shelf (`Session(engine)`), gives it to you (`yield session`) and waits. You read it (the route works). Then the librarian puts it back (the session is closed). With `return` inside `with`, you'd get a book that is already back on the shelf.

**What does closing do?** The session gives its connection back to the pool, cancels what wasn't committed, and lets go of its objects. The engine and the other requests aren't affected.

`with` closes the session even when the route raises an error. I logged each request: every `open` was followed by a `close`, also for the 400 and 404 answers.

**What isn't committed is cancelled.** `get_db` doesn't call `commit()`. The route or the service does, when the work is complete. So an error halfway saves nothing.

**Why not one global session?** FastAPI runs normal `def` routes in several threads. With a shared session, one request could commit another's half-finished work, and one failed query would break the session for everybody.

**In a test,** `app.dependency_overrides[get_db]` replaces the database with a temporary one. The routes don't change.

**JavaScript comparison:** `try { await handler(db) } finally { await db.release() }`. In Python, `yield` lets you write that once, outside the route.

**Interview Q:** *Why does `get_db` use `yield` instead of `return`?*

The code after `yield` runs when the route is finished, so the session is always closed, even after an error. With `return` inside `with`, the session is closed before the route even gets it. SQLAlchemy silently opens it again, and then no code closes it, so the connection pool can run empty.

---

### 3. `lifespan`: code that runs once, at the start and at the end

The **lifespan** of an app is the time between its start and its stop. FastAPI lets you run code at both ends, with one function:

```python
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncGenerator[None]:
    """Before the first request, create the inventory tables that do not exist yet."""
    SQLModel.metadata.create_all(engine)
    yield


app = FastAPI(title="HealthCore API", lifespan=lifespan)
```

```mermaid
flowchart TD
    A["Start FastAPI application"] --> B["Execute code before yield"]
    B --> C["Startup completed"]
    C --> D["yield — pause lifespan function"]
    D --> E["Application handles HTTP requests"]
    E --> F["Application receives shutdown signal"]
    F --> G["Resume lifespan function"]
    G --> H["Execute code after yield"]
    H --> I["Application stopped"]
```

The project has nothing after `yield`. With cleanup, it would look like this (general example):

```python
    SQLModel.metadata.create_all(engine)
    try:
        yield
    finally:
        engine.dispose()        # closes the connections in the pool
```

**`lifespan=lifespan`, without brackets.** FastAPI calls it later and passes the app in. `lifespan()` fails at once: `missing 1 required positional argument: 'app'`. The parameter must be there, even if the function doesn't use it.

**The same `yield` idea, on two levels:**

| | `lifespan` | `get_db` |
|---|---|---|
| Runs | Once per app start | Once per request that asks for it |
| Before `yield` | Create the tables | Open a session |
| Gives | Nothing | A `Session` |
| After `yield` | Clean up the app | Close the session |

```mermaid
flowchart TD
    A["Application startup"] --> B["lifespan()"]
    B --> C["Create missing inventory tables"]
    C --> D["yield — application ready"]
    D --> R1["Request 1"] --> S1["get_db creates Session 1"] --> O1["Execute database operations"] --> X1["Close Session 1"]
    D --> R2["Request 2"] --> S2["get_db creates Session 2"] --> O2["Execute database operations"] --> X2["Close Session 2"]
    D --> R3["Request 3"] --> S3["get_db creates Session 3"] --> O3["Execute database operations"] --> X3["Close Session 3"]
    X1 --> E["Application continues running"]
    X2 --> E
    X3 --> E
    E --> F["Server shutdown"]
    F --> G["Resume lifespan after yield"]
```

**Does the code after `yield` always run?** I stopped a small server in three ways:

| How it stopped | Code after `yield` |
|---|---|
| Ctrl+C | Runs |
| Normal stop signal (`SIGTERM`), used by Docker and hosting services | Runs |
| Killed (`SIGKILL`), or a power cut | **Doesn't run** |

So don't save important data only there.

**Three gotchas:**

- **In tests, `TestClient(app)` alone doesn't run it.** Only `with TestClient(app) as client:` does. That can be useful: tests without `with` don't touch the real database at startup.
- **With several workers, it runs once in each.** I let two processes call `create_all` on an empty database at exactly the same moment, 10 times. One of them failed every time with a `UniqueViolation`. Migrations as a separate step before the start avoid this.
- **The old way is `@app.on_event("startup")`.** It's deprecated. If an app has both, `on_event` is ignored **without a warning**.

**Express comparison:** `await createTables(); app.listen(3000)` for the start, and `process.on("SIGTERM", ...)` for the end.

**Interview Q:** *Where do you put code that must run once when a FastAPI app starts?*

In the `lifespan` function. The part before `yield` runs before the first request, and the part after it runs at shutdown. I pass the function to `FastAPI(lifespan=...)`.

**Interview Q:** *What's the difference between `lifespan` and a dependency with `yield`?*

The scope. `lifespan` runs once for the whole app, for shared things such as tables or a connection pool. A dependency runs for each request, for things that must not be shared, such as a session.

---

### 4. From `uvicorn` to ready: what happens when the app starts

```mermaid
flowchart TD
    A["Start Uvicorn"] --> B["Load main.py"]
    B --> C1["Import inventory_models.py"] --> D1["Register inventory table definitions"] --> E1["SQLModel.metadata"]
    B --> C2["Import database.py"] --> D2["Read DATABASE_URL from .env"] --> E2["Create SQLAlchemy engine"]
    E1 --> F["Create FastAPI application"]
    E2 --> F
    F --> G["Register lifespan handler"]
    G --> H["Begin application startup"]
    H --> I["SQLModel.metadata.create_all(engine)"]
    I --> J["Connect to Supabase PostgreSQL"]
    J --> K{"Does each table exist?"}
    K -->|No| L["Create missing table"]
    K -->|Yes| M["Keep existing table"]
    L --> N["All tables checked"]
    M --> N
    N --> O["Reach yield"]
    O --> P["Application ready"]
    P --> Q["Handle HTTP requests"]
    Q --> R["Application shutdown"]
    R --> T["Resume lifespan and finish"]
```

(The two imports run one after the other, in the order of the lines in `main.py`.)

**There are two phases, and errors look different in each:**

| Phase | What runs | Typical error |
|---|---|---|
| **Import** | The top level of every file | `DATABASE_URL is not set`: the app object is never created |
| **Startup** | `lifespan`, up to `yield` | Wrong password, or the database can't be reached |

I started a server with a wrong database address. Creating the engine was fine, and then `create_all` failed:

```text
ERROR:    Application startup failed. Exiting.
```

The process stopped with an error code, and no request was answered.

**Is that good?** It's called **failing fast**. A wrong setting is found when you deploy, not by the first user. The price: the whole API depends on Supabase at the start. While Supabase is down, a restart fails, and then the login and the suppliers, which only need TinyDB, don't work either.

**`create_all` is normal, blocking code inside an `async def`.** That would be bad in a route, because it blocks all other requests. Here there are no requests yet.

**Interview Q:** *What happens when your FastAPI app starts?*

Uvicorn imports `main.py`. The imports register the tables and create the engine, still without a connection. Then the app object is created. At startup, `lifespan` runs: `create_all` connects and creates missing tables. After `yield`, the server accepts requests.

**Interview Q:** *Should an API start when its database is down?*

It depends. Failing fast shows wrong settings immediately, which is good when the API is useless without the database. If other parts can work alone, I let it start and report the problem in a health check route.

---

### 5. The whole life of a request, from React to Supabase and back

```python
@router.get("/inventory")                # simplified; the real route is /inventory/products
def get_inventory(session: Session = Depends(get_db)):
    return session.exec(select(Product)).all()
```

```mermaid
sequenceDiagram
    participant R as React
    participant F as FastAPI
    participant G as get_db()
    participant I as Inventory endpoint
    participant S as Supabase
    R->>F: GET /inventory
    F->>G: Resolve Depends(get_db)
    G->>G: Create Session(engine)
    G-->>F: yield session
    F->>I: Inject session
    I->>S: Execute SQL query
    S-->>I: Return records
    I-->>F: Return inventory data
    F-->>R: JSON response
    F->>G: Resume generator for cleanup
    G->>G: Close session
```

**You never call `get_db()` yourself.** `Depends(get_db)` gets the function without brackets. With brackets, `Depends(get_db())`, the app didn't even start: `TypeError: <generator object get_db ...> is not a callable object`. FastAPI calls the function, runs it until `yield`, passes the session in, and continues it at the end.

**The response is sent first, and the session closes after it.** I logged the order with the project's FastAPI 0.165:

| | Order |
|---|---|
| Success | open → route → **response** → close |
| `HTTPException` in the route | open → route → close → **response** |

After an error, the cleanup comes first, so the diagram shows only the successful case.

**This order changed between versions.** FastAPI 0.115 and 0.117 closed first and then sent the response. Since 0.118, the response goes first again. So don't put `commit()` after `yield`: the client could get a "saved" answer before the save has failed.

**Missing in the diagram: the token.** All inventory routes need a login. A `fetch` without the `Authorization` header gets a 401:

```ts
const response = await fetch("/inventory/products", {
  headers: { Authorization: `Bearer ${token}` },
});
```

**Express comparison:** a middleware that sets `req.db` and closes it on `res.on("finish")`. In FastAPI, setup and cleanup are in one function, and only the routes that ask for it get a session.

**Interview Q:** *What happens between a request and its response when a route uses `Depends(get_db)`?*

FastAPI runs `get_db` until `yield` and passes the session to the route. The route runs its queries and returns data, and FastAPI sends it as JSON. Then it continues `get_db`, which closes the session and gives the connection back to the pool.

**Interview Q:** *Why not commit in `get_db`, after `yield`?*

In current FastAPI versions, that code runs after the response is sent. If the commit fails there, the client already has a success answer. I commit in the route or service, before returning.

---

### 6. Two dependencies in one route, and passing the session on

An inventory route needs to know **who** is asking and needs a **session**. These are two separate dependencies, one for each database:

```python
@router.get("/products")
def get_inventory(user: CurrentUser, session: Db):
    return inventory_service.list_supplies(session)
```

```mermaid
flowchart TD
    A["GET /inventory"] --> B["FastAPI"]
    B --> C["Depends(get_current_user)"]
    C --> D["Validate JWT"]
    D --> E["Find user in TinyDB"]
    E --> U["User object"]
    B --> G["Depends(get_db)"]
    G --> H["Create database session"]
    H --> S["Session object"]
    U --> I["get_inventory(user, session)"]
    S --> I
    I --> J["inventory_service.py"]
    J --> K[("Supabase")]
```

**They run one after the other,** in the order of the parameters, not at the same time as the two arrows suggest. I tested a request with a bad login:

| Parameter order | What ran before the 401 |
|---|---|
| `user` first | Only the user check |
| `session` first | The session was opened, then the user check, then the session was closed |

Both are safe, and an unused session never takes a connection. But "user first" does no useless work.

**The service gets the session as a normal argument:**

```python
# inventory_service.py
def list_supplies(session: Session) -> list[MedicalSupply]:
    return list(session.exec(select(MedicalSupply).order_by(MedicalSupply.id)).all())
```

`Depends` only works in functions that FastAPI calls: routes and other dependencies. In a service, `session = Depends(get_db)` would be a plain `Depends` object, not a session. Passing the session also means that several service functions can share **one transaction**, and a test can pass its own session.

**Which file talks to which database:**

```mermaid
flowchart TD
    M["main.py"] --> RA["routers/auth.py"]
    M --> RU["routers/users.py"]
    M --> RI["routers/inventory.py"]
    RA --> US["user_service.py"]
    RU --> US
    RI --> IS["inventory_service.py"]
    US --> DB["database.py"]
    IS --> DB
    DB --> T[("TinyDB")]
    DB --> E["SQLModel Engine"]
    T --> TU["Users"]
    T --> TS["Suppliers"]
    E --> P[("Supabase PostgreSQL")]
    P --> INV["Inventory"]
```

The diagram leaves out two existing routers, suppliers and knowledge. The supplier routes have no service: they call `database.py` directly.

**Interview Q:** *Why pass the session to the service instead of opening one there?*

The route's request owns the session, so everything in that request shares one transaction: all saved or nothing. The service also stays free of FastAPI, and a test can pass a session of a temporary database.

**Interview Q:** *Can you use `Depends` inside a service function?*

No, not if I call the function myself. FastAPI only fills in `Depends` for routes and dependencies. In a normal call, the parameter would be the `Depends` object itself. So the route gets the session and passes it on.

---

### 7. One session object, all the way from `get_db` to `session.get()`

Is the `session` in the service really the one that `get_db` created? **Yes, the same object.** I printed `id(session)` in all three places, and it was the same number each time.

```python
# database.py
def get_db() -> Iterator[Session]:
    with Session(engine) as session:          # 1. created here
        yield session                         # 2. handed to FastAPI


# routers/inventory.py (shortened)
DbSession = Annotated[Session, Depends(get_db)]

@router.get("/products/{supply_id}")
def get_product(supply_id: int, session: DbSession) -> MedicalSupplyRead:      # 3. FastAPI passes it in
    supply = inventory_service.get_supply(session, supply_id)                  # 4. I pass it on
    ...


# inventory_service.py
def get_supply(session: Session, supply_id: int) -> MedicalSupply | None:      # 5. same object
    return session.get(MedicalSupply, supply_id)
```

FastAPI makes step 3. Step 4 is a normal function call. `session: Session` in the service **doesn't create** a session. It's only a type hint: "please give me one".

**The whole way,** for `GET /inventory/supplies/5` (an example; in the project, the address is `/inventory/products/5` and the route is `get_product`):

```mermaid
flowchart TD
    A["HTTP GET Request"] --> B["FastAPI finds read_supply route"]
    B --> C["Extract supply_id = 5"]
    C --> D["Resolve Depends get_db"]
    D --> E["Call get_db"]
    E --> F["Create Session using engine"]
    F --> G["Yield session object"]
    G --> H["Inject session into read_supply"]
    H --> I["Call get_supply with session and 5"]
    I --> J["session.get MedicalSupply, 5"]
    J --> K["Retrieve record"]
    K --> L["Return HTTP response"]
    L --> M["Close session"]
```

Two details that the diagram doesn't show: the login check runs first, and the **type** of `supply_id` is checked after `get_db`. For `/supplies/abc`, I saw the session open, and then the answer was a 422. The route didn't run.

**What does each part do?**

| Part | Question it answers |
|---|---|
| `Session` | What type of object do I need? |
| `get_db` | Who provides the object? |
| `Depends` | How do I declare the dependency? |
| `Annotated` | How do I combine the type and the dependency? |
| `session` | Where do I receive the actual object? |
| FastAPI | Who passes it in and cleans up? |

**What is the metadata in `Annotated[Session, Depends(get_db)]`?** It's `Depends(get_db)`: extra information next to the type. `Annotated` holds an **instruction**, not the session. You can look inside:

```python
DbSession.__origin__       # Session: the type
DbSession.__metadata__     # (Depends(dependency=<function get_db>, ...),)
```

Read it as `Annotated[what I need, how to get it]`. This line runs once, when the app starts, and at that moment there is no session yet. For each request, FastAPI reads the instruction, calls `get_db` and gets a new session.

(This is a different metadata from `SQLModel.metadata`, which is the list of all tables. The word only means "data about something".)

**Interview Q:** *How does a database session get from `get_db` into your service function?*

`get_db` creates it and yields it. FastAPI sees `Depends(get_db)` on the route, runs `get_db` and passes the session in as a parameter. The route passes the same object on to the service as a normal argument.

**Interview Q:** *Does `Annotated[Session, Depends(get_db)]` contain a session?*

No. It contains the type and an instruction for FastAPI. The session is created later, separately for each request.

---

### 8. The login check on the router, and the user in the route

```python
# routers/inventory.py
# The login check is on the router, so no inventory route can be left open by mistake.
router = APIRouter(
    prefix="/inventory",
    tags=["inventory"],
    dependencies=[Depends(get_current_user)],
)
```

`get_current_user` **returns** a `User`, but on the router nobody receives it. FastAPI runs the function only for its check. The routes are protected, but they don't know who is asking.

| | On the router: `dependencies=[...]` | In the route: `user: Annotated[User, Depends(...)]` |
|---|---|---|
| Login needed | Yes | Yes |
| Applies to | All routes, also future ones | Only this route |
| Route gets the user | **No** | Yes |
| Good for | "Must be logged in" | "Who did this?" |

`GET /inventory/products` only needs the check. `POST /inventory/orders/inbound` must save `user_uuid`, so it needs the user too:

```python
@router.post("/orders/inbound")          # simplified
def create_inbound_order(user: Annotated[User, Depends(get_current_user)]):
    ...                                  # user.id is available here
```

**Forgetting `Depends` gives a strange error.** With only `user` as a parameter, FastAPI thinks it's part of the URL query. A logged-in client gets a **422**: `Field required`, in `query`, `user`.

**Now `get_current_user` is there twice. Does it run twice?** No. FastAPI remembers the result for the current request:

```mermaid
flowchart TD
    A["Incoming request"] --> B["Router-level dependency"]
    B --> C["Execute get_current_user()"]
    C --> D["Cache authenticated User"]
    D --> E["Endpoint-level dependency"]
    E --> F["Reuse cached User"]
    F --> G["Inject User into endpoint"]
    G --> H["Access user.id"]
```

I counted the calls:

| Case | Calls |
|---|---|
| On the router **and** in the route, one request | 1 |
| Two requests | 2: the memory is only for one request |
| In the route with `Depends(get_current_user, use_cache=False)` | 2 in one request |

So writing it twice costs nothing: the user is read from TinyDB only once. And a deactivated user is still stopped at their next request, because nothing is kept between requests.

The same memory gives **one session per request**: if the route and another dependency both use `Depends(get_db)`, they get the same session, and so one transaction.

**The whole way of a protected request:**

```mermaid
flowchart TD
    A["React / Next.js frontend"] --> B["GET /inventory/supplies"]
    B --> C["FastAPI application"]
    C --> D["Match inventory route"]
    D --> E["Depends(get_current_user)"]
    E --> F["Extract JWT"]
    F --> G["decode_access_token()"]
    G --> H{"Valid token?"}
    H -->|No| I["401 Unauthorized"]
    H -->|Yes| J["Extract user ID"]
    J --> K["get_user_by_id()"]
    K --> L[("TinyDB")]
    L --> M{"User exists and active?"}
    M -->|No| N["Reject request"]
    M -->|Yes| O["Execute inventory endpoint"]
    O --> P[("Supabase PostgreSQL")]
    P --> Q["Return JSON response"]
    Q --> A
```

(The path is an example. The real one is `/inventory/products`. "Reject request" is also a 401, with the same text, so nobody learns which check failed.)

**The route is matched before the login check.** Without a token, an unknown path such as `/inventory/zzz` gives 404, not 401, and a wrong method gives 405. So the login protects the data, but it doesn't hide which paths exist.

**Express comparison:** `router.use(requireAuth)` protects all routes, and the middleware puts the user in `req.user` for everyone. In FastAPI, a route sees the user only if it asks for it, and then the type is known.

**Interview Q:** *You put `Depends(get_current_user)` on the router. How does a route get the user?*

Not automatically: the router only runs the check and drops the result. The route also asks for it as a parameter. FastAPI caches dependencies within a request, so it still runs only once.

**Interview Q:** *Does FastAPI call the same dependency several times in one request?*

By default no. It calls it once and shares the result with everything in that request. The next request starts fresh. `use_cache=False` turns this off.

---

### 9. Table model or schema: `table=True` doesn't validate

SQLModel classes look like Pydantic models, so it's tempting to use one class for everything. But a class with `table=True` **skips validation** when you create an object:

```python
MedicalSupply(name=123, country="Mars")      # no error!
```

`name` is a number, `country` is wrong, and three required fields are missing. The error appears only at `commit()`, from the database: `NotNullViolation: null value in column "sku"`. And with all fields filled in, a supply from `"Mars"` was **saved**: for the database, it's just text.

Only the normal way of creating an object skips it. `MedicalSupply.model_validate({"name": 123})` did raise a `ValidationError`. But it's easy to forget, so don't rely on it.

So the project has two kinds of classes:

| | Table model (`inventory_models.py`) | Schema (`inventory_schemas.py`) |
|---|---|---|
| Example | `SupplyConsumption` | `SupplyConsumptionCreate`, `SupplyConsumptionRead` |
| Describes | How data is stored | What the API accepts and returns |
| Validates | No | Yes |
| Has `current_stock` | Never | Only in `MedicalSupplyRead` |
| Has `user_uuid` | Yes | Only in the output |

```python
class SupplyConsumptionCreate(BaseModel):
    """Body of POST /inventory/orders/outbound."""

    supply_id: int
    quantity: Quantity                    # 1 to 2,147,483,647
    consumption_type: ConsumptionType     # clinical_use or expiry_waste
    clinic_id: ClinicId                   # 1 to 12


class SupplyConsumptionRead(SupplyConsumptionCreate):
    """A saved consumption."""

    model_config = ConfigDict(from_attributes=True)

    id: int
    created_at: datetime
    user_uuid: str
```

**One supply, three classes on its way:**

```mermaid
flowchart TD
    A["MedicalSupplyCreate<br/>What the client sends"] --> B["Endpoint / Business Logic"]
    B --> C["MedicalSupply<br/>What the database stores"]
    C --> D[("PostgreSQL")]
    D --> E["Retrieve saved supply"]
    E --> F["Calculate current stock"]
    F --> G["MedicalSupplyRead<br/>What the client receives"]
```

The names follow a common pattern: `...Create` for input, `...Read` for output, `...Summary` for a short version, and the plain name for the table.

I sent wrong values to a test route with the real schemas:

| Body contains | Answer |
|---|---|
| `quantity: 0` or `-5` | 422 |
| `clinic_id: 13` | 422 |
| `consumption_type: "lost"` | 422 |
| `category: "PPE"` instead of `"ppe"` | 422: upper and lower case matter |
| Three wrong fields at once | One 422 that lists all three |
| `user_uuid: "x"` (pretending to be someone else) | Accepted, but the field is **ignored** |

**Ignore extra fields, or refuse them?** Pydantic has three settings:

| `ConfigDict(extra=...)` | Unknown field | Good for |
|---|---|---|
| `"ignore"` (default, used here) | Silently removed | Clients that send a bit too much |
| `"forbid"` | 422, `Extra inputs are not permitted` | Finding typing mistakes in field names |
| `"allow"` | Kept | Data with free fields; dangerous for a request body |

Ignoring is safe here, because the server always takes `user_uuid` from the token. The price: a client that sends `current_stock: 100000` gets a success answer and may believe that it worked.

**What a schema can't check.** It sees only the request, not the database. Whether supply 999 exists, or whether there's enough stock, must be checked in the service.

**Don't return the table object where the schema needs more.** `current_stock` isn't in the table. Returning a `MedicalSupply` with `response_model=MedicalSupplyRead` gave a **500**. Build the answer yourself:

```python
return MedicalSupplyRead(**supply.model_dump(), current_stock=get_stock(db, supply.id))
```

**Interview Q:** *A client sends `user_uuid` in the body, although the API sets it. What should happen?*

It must never be used. Either Pydantic drops it, which is the default, or I refuse it with `extra="forbid"`. Refusing is stricter and helps to find mistakes. In both cases, the server takes the value from the token.

**Interview Q:** *SQLModel combines Pydantic and SQLAlchemy. Why still write separate schemas?*

Table models don't validate when they're created, and the table and the API need different fields: the client must not send `id` or `user_uuid`, and the answer has a calculated `current_stock`. Separate classes also let me change the table without breaking the API.

---

### 10. `POST /inventory/orders/inbound`: three inputs become one row

Recording a delivery needs three things: **what** (the body), **who** (the user) and **where to save it** (the session). FastAPI prepares all three before the route runs:

```python
# routers/inventory.py
@router.post("/orders/inbound", status_code=status.HTTP_201_CREATED)
def create_inbound_order(
    data: SupplyDeliveryCreate, session: DbSession, user: CurrentUser
) -> SupplyDeliveryRead:
    """Record a delivery, which raises the stock. 404 if the supply does not exist."""
    _get_supply_or_404(session, data.supply_id)
    # The user id comes from the login token, never from the request body.
    delivery = inventory_service.create_delivery(session, data, user_uuid=user.id)
    return SupplyDeliveryRead.model_validate(delivery)


# inventory_service.py
def create_delivery(session: Session, data: SupplyDeliveryCreate, user_uuid: str) -> SupplyDelivery:
    """Save a delivery, with the user who recorded it. The supply must exist."""
    delivery = SupplyDelivery(**data.model_dump(mode="json"), user_uuid=user_uuid)
    session.add(delivery)
    session.commit()
    session.refresh(delivery)
    return delivery
```

The service gets only the user's **id**, not the whole `User`. It doesn't need more, and a test can pass any text.

```mermaid
flowchart TD
    A["Frontend POST request"] --> B["FastAPI Router"]
    B --> C1["Request Schema"] --> D1["Validated data"]
    B --> C2["Depends get_current_user"] --> D2["Authenticated user"]
    B --> C3["Depends get_db"] --> D3["Database Session"]
    D1 --> E["Inventory Service"]
    D2 --> E
    D3 --> E
    E --> F["Create SupplyDelivery object"]
    F --> G["session.add"]
    G --> H["session.commit"]
    H --> I[("Supabase PostgreSQL")]
    I --> J["session.refresh"]
    J --> K["Return delivery"]
    K --> L["JSON response"]
    L --> M["Close session"]
```

**The three branches don't run at the same time.** I logged the order: first the dependencies, one after the other, and then the body is checked.

| Request | Answer | What ran |
|---|---|---|
| No token, wrong body | 401 | Only the user check |
| Valid token, wrong body | 422 | User check, session opened, route **not** run |
| Valid token, correct body | Success | Everything |

So a stranger gets a 401 and learns nothing about which fields the API expects.

**Where does `user_uuid` come from?** From the token to the row:

```mermaid
flowchart TD
    A["Frontend sends JWT"] --> B["get_current_user"]
    B --> C["decode_access_token"]
    C --> D["Extract user ID from sub"]
    D --> E["get_user_by_id"]
    E --> F["database.find_user_by_id"]
    F --> G[("TinyDB")]
    G --> H["Authenticated User object"]
    H --> I["user.id"]
    I --> J["SupplyDelivery.user_uuid"]
    J --> K[("Supabase")]
```

This path is the only link between the two databases.

**Each file answers one question:**

| File | Question |
|---|---|
| `main.py` | Where does the app start? |
| `database.py` | How do we connect? |
| `inventory_models.py` | How is the data stored? |
| `inventory_schemas.py` | What does the API accept and return? |
| `inventory_service.py` | Which business rules apply? |
| `routers/inventory.py` | Which URLs can the client use? |

**How the files work together** (a **layered architecture**):

```mermaid
flowchart TD
    C["Client / Frontend"] --> M["main.py"]
    M --> R["routers/inventory.py"]
    R --> S["inventory_schemas.py"]
    R --> D["database.py"]
    R --> V["inventory_service.py"]
    D -->|Provides Session| V
    V --> O["inventory_models.py"]
    V -->|Executes queries| P[("Supabase PostgreSQL")]
```

The session doesn't go directly from `database.py` to the service. The route gets it with `Depends(get_db)` and passes it on.

**The service and the database share the work.** For the stock:

| PostgreSQL | Python (`inventory_service.py`) |
|---|---|
| Filters the rows (`WHERE`) | Builds the query |
| Groups them by supply (`GROUP BY`) | Turns the rows into a dictionary |
| Adds up each group (`SUM`) | Subtracts consumed from delivered, with 0 for a missing supply |

The big work, going through all orders, stays in the database. Python gets only one row per supply.

**Interview Q:** *A request has no token and an invalid body. Is the answer 401 or 422?*

401. FastAPI runs the dependencies first, so the login check fails before the body is validated. That's also safer, because a stranger doesn't learn the shape of the data.

**Interview Q:** *Walk me through a POST request in your API.*

FastAPI checks the token and loads the user, opens a session and validates the body. The route passes all three to the service, which builds the table object with the user's id, adds it and commits. PostgreSQL makes the id. The route returns the row as JSON, and the session is closed.

---

### 11. `_get_supply_or_404`: a guard clause that turns `None` into a 404

A **guard clause** is a check at the top of a function that stops it early when something is wrong. The code below it can then trust that everything is fine.

```python
# routers/inventory.py
def _get_supply_or_404(session: Session, supply_id: int) -> MedicalSupply:
    """Return the supply, or stop the request with 404 if the id does not exist."""
    supply = inventory_service.get_supply(session, supply_id)
    if supply is None:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Supply not found")
    return supply
```

**Compare the two return types:**

| Function | Returns | If the supply is missing |
|---|---|---|
| `inventory_service.get_supply` | `MedicalSupply \| None` | `None`: the caller must check |
| `_get_supply_or_404` | `MedicalSupply` | It raises, so nothing is returned |

So after `_get_supply_or_404`, no route needs another `if`. The type checker knows it too.

**Two routes use it in two ways:**

```python
supply = _get_supply_or_404(session, supply_id)     # GET one product: needs the supply
_get_supply_or_404(session, data.supply_id)         # POST a delivery: needs only the check
```

The second call ignores the returned object. That looks like a mistake, but it isn't: if the supply is missing, the exception stops the route at this line.

**Why is it in the router, not in the service?** A 404 is HTTP. The service only says "there is none". A script that uses the same service can then decide on its own what to do.

**The whole way of a delivery, with every exit:**

```mermaid
flowchart TD
    A["POST /inventory/orders/inbound"] --> B["FastAPI"]
    B --> C["Resolve authentication"]
    C --> D{"Valid user?"}
    D -->|No| D1["401 Unauthorized"]
    D -->|Yes| E["Provide database session"]
    E --> F["Validate request body"]
    F --> G{"Valid data?"}
    G -->|No| G1["422 Validation Error"]
    G -->|Yes| H["create_inbound_order()"]
    H --> I["_get_supply_or_404()"]
    I --> J["inventory_service.get_supply()"]
    J --> K{"Supply exists?"}
    K -->|No| K1["404 Supply not found"]
    K -->|Yes| L["inventory_service.create_delivery()"]
    L --> M["Construct SupplyDelivery object"]
    M --> N["session.add()"] --> O["session.commit()"]
    O --> P[("Supabase PostgreSQL")]
    P --> Q["session.refresh()"]
    Q --> R["Return SupplyDelivery"]
    R --> S["SupplyDeliveryRead.model_validate()"]
    S --> T["201 Created and JSON response"]
    T --> U["Session cleanup"]
```

I sent these requests to the real route, on a temporary database, and logged the SQL:

| Request | Answer | SQL sent |
|---|---|---|
| No token, empty body | 401 | None |
| No `vendor_name` | 422 | None |
| Supply 999 **and** quantity 0 | 422 | None |
| Supply 999 | 404 | One `SELECT` |
| Correct | 201 | `SELECT`, `INSERT`, `SELECT` (the refresh) |

The cheap checks come first, and the database is asked only when the body is valid.

**Isn't the foreign key enough?** I removed the guard and sent supply 999 again. PostgreSQL refused the row, so the data stayed correct. But the client got a **500 Internal Server Error** with no explanation. The guard gives a clear answer, and the foreign key protects the data.

**Express comparison:** a helper that throws `new NotFoundError()`, and an error middleware that turns it into a 404. In TypeScript, the type also changes from `Supply | null` to `Supply`.

**Interview Q:** *What is a guard clause?*

A check at the start of a function that returns or raises early. The normal case then follows without nested `if` blocks. In my API, one helper raises a 404, so every route after it works with a supply that exists.

**Interview Q:** *You check that the row exists, and you have a foreign key. Isn't that double work?*

They do different jobs. The check gives the client a clear 404. The foreign key is the guarantee: it also works when code forgets the check, or when the row is deleted between the check and the insert.

---

### 12. `POST /inventory/orders/outbound`: check everything, then save

```python
@router.post("/orders/outbound", response_model=SupplyConsumptionRead, status_code=201)
def log_consumption(
    body: SupplyConsumptionCreate,
    db: Db,
    user: Annotated[User, Depends(get_current_user)],
):
    supply = db.exec(
        select(MedicalSupply).where(MedicalSupply.id == body.supply_id).with_for_update()
    ).first()
    if supply is None:
        raise HTTPException(status_code=404, detail="Supply not found")

    available = get_stock(db, supply.id)
    if body.quantity > available:
        raise HTTPException(
            status_code=400,
            detail=f"Insufficient stock for supply '{supply.name}'. "
            f"Available: {available}, requested: {body.quantity}.",
        )

    row = SupplyConsumption(**body.model_dump(), user_uuid=user.id)
    db.add(row)
    db.commit()
    db.refresh(row)
    return row
```

```mermaid
flowchart TD
    A["Request with a token"] --> B{"Valid token, active user?"}
    B -->|No| B1["401"]
    B -->|Yes| C{"Valid body?"}
    C -->|No| C1["422"]
    C -->|Yes| D{"Does the supply exist?"}
    D -->|No| D1["404"]
    D -->|Yes| E["Calculate the stock"] --> F{"Enough?"}
    F -->|No| F1["400, nothing saved"]
    F -->|Yes| G["Save with the user's UUID"] --> H["201"]
```

What I tried, with 110 gloves in stock (in this test, the user id was a fixed value):

| Request | Answer | Rows added |
|---|---|---|
| Consume 500 | 400, `Insufficient stock for supply 'Gloves'. Available: 110, requested: 500.` | 0 |
| Supply 999 | 404 | 0 |
| Consume 5, then exactly the remaining 105 | 201 and 201, stock is 0 | 2 |

**Test the border.** Taking exactly what is left must work: the check is `>`, not `>=`.

**The API check and the database rules work together.** The API gives a clear message. The foreign key is the last protection if some code forgets the check. The lock stops two requests from passing the check together.

**Why 400 and not 409?** The company's briefing asks for a 400 with this exact text. Without that rule, a **409 Conflict** also fits: the request is correct, but it conflicts with the current state. A 422 doesn't fit, because the body itself is valid.

**Interview Q:** *How do you make sure that a refused request leaves no data behind?*

All checks run before the first write, and everything is in one transaction that is committed only at the end. A test sends too large an amount, then checks the status, the message, and that the number of rows didn't change.

**Interview Q:** *Where does the user id of an order come from?*

From the verified token, through `get_current_user`. If the client could send it, anyone could record a movement in another person's name. The input schema doesn't have the field, so a value sent by the client is ignored.

---

### 13. One list from two tables

`GET /inventory/orders` shows deliveries and consumptions together, but they're in two tables with different fields. The output schema covers both:

```python
class OrderRead(BaseModel):
    order_type: OrderType                  # inbound or outbound
    id: int
    supply_id: int
    supply: SupplySummary                  # id, name, sku, category, unit, country
    quantity: int
    clinic_id: int
    vendor_name: str | None = None         # deliveries only
    consumption_type: ConsumptionType | None = None    # consumptions only
    created_at: datetime
    user_uuid: str
```

```mermaid
flowchart TD
    A[("SupplyDelivery Table")] --> D["Combine inventory transactions"]
    B[("SupplyConsumption Table")] --> D
    C[("MedicalSupply Table")] --> E["SupplySummary"]
    D --> F["OrderRead"]
    E --> F
    F --> G["List of Orders"]
    G --> H["Frontend Transaction History"]
```

- **`supply: SupplySummary` is a nested model:** one schema inside another. The client reads `order.supply.name` and needs no second request. But the schema doesn't load anything. The query must still join the supply.
- **Why `SupplySummary` and not `MedicalSupplyRead`?** The second one has `current_stock`, which is the stock **now**. Next to an order from last week, it would look like the stock at that time. It would also need extra calculations.
- **`order_type` is necessary.** Each table counts its own ids, so there can be a delivery 1 **and** a consumption 1. Only the type and the id together are unique. In React, the key must be `` `${order.order_type}-${order.id}` ``.
- **Two queries, always.** One joins deliveries with their supplies, the other consumptions with theirs. Python puts the two lists together and sorts them by `created_at`.
- **The stricter way** is two schemas, one per type, with `order_type` as the **discriminator**. The client then knows that an inbound order always has a `vendor_name`. In TypeScript, this is a discriminated union. The current schema accepts nonsense, such as an inbound order with a `consumption_type` and no vendor (I tried it), so the service must build each order correctly.

**The finished code.** The repository loads the pairs, and the service puts them into one list:

```python
# inventory_service.py
def list_orders(session: Session) -> list[OrderRead]:
    deliveries = inventory_repository.list_orders_with_supply(session, SupplyDelivery)
    consumptions = inventory_repository.list_orders_with_supply(session, SupplyConsumption)

    orders = []
    for delivery, supply in deliveries:
        orders.append(_to_order(OrderType.INBOUND, delivery, supply))
    for consumption, supply in consumptions:
        orders.append(_to_order(OrderType.OUTBOUND, consumption, supply))

    orders.sort(key=lambda order: order.created_at, reverse=True)
    return orders
```

```mermaid
flowchart TD
    A["Frontend — GET /inventory/orders"] --> B["inventory.py — Router"]
    B --> C["inventory_service.py — Service"]
    C --> D["inventory_repository.py — Repository"]
    D --> E["SupplyDelivery + MedicalSupply"]
    D --> F["SupplyConsumption + MedicalSupply"]
    E --> G["Convert into OrderRead objects"]
    F --> G
    G --> H["Combine and sort by created_at"]
    H --> I["Return JSON response"]
```

(The last three steps happen back in the service and the router.)

**`_to_order` builds one row from three parts:**

```python
def _to_order(order_type, order, supply) -> OrderRead:      # type hints left out
    return OrderRead(
        **order.model_dump(),
        order_type=order_type,
        supply=SupplySummary.model_validate(supply),
    )
```

```mermaid
flowchart TD
    A["SupplyDelivery object"] --> B["model_dump()"] --> C["Python dictionary"]
    D["MedicalSupply object"] --> E["SupplySummary.model_validate()"] --> F["SupplySummary object"]
    C --> H["OrderRead"]
    F --> H
    G["OrderType.INBOUND"] --> H
```

One function is enough for both tables. A consumption's dictionary has no `vendor_name`, so the default `None` stays, and the JSON shows `null`. The type can't be read from the row, because no column says "inbound". Only the caller knows which table the row came from.

I counted the queries: **2**, for 4 orders and also for 20,000. But all 20,000 are loaded, converted and sent, so the list will need pages one day.

**Why two tables and not one `movements` table with a type?**

| | Two tables | One table with `type` |
|---|---|---|
| Fields that fit only one type | Always filled in | Often `NULL` |
| Stock | Two sums | One sum, with plus and minus |
| List of everything, with pages | Harder: two sources to combine | Easy |

Here the briefing asks for two tables. For a new design, one table is also a good choice, and paging is the main reason.

**Interview Q:** *You combine two tables in one list. How would you add pages?*

Not in Python, because it would load everything first. I'd use `UNION ALL` in SQL with `ORDER BY created_at` and a limit, or store all movements in one table.

**Interview Q:** *Would you put the current stock into each order of a history?*

No. An order is a fact from the past, and the current stock belongs to today. Together they mislead the reader. The history shows the quantity of each movement, and the product shows the stock.

**Interview Q:** *Two records in your list have the same id. Is that a bug?*

Not here. The ids come from two tables. The list needs a type field, and the client must use both together as the key.

---

### 14. What runs once, and what runs for each request

Code at the top level of a file runs at the first import. Code in a function runs when somebody calls it. In `config.py` and `database.py`, both kinds are close together:

| Code | How often it runs |
|---|---|
| `settings = load_settings()` | Once per process |
| `settings.tinydb_path.parent.mkdir(...)` | Once, at the import |
| `db = TinyDB(...)` | Once, at the import |
| `_database_url()` | Once, for the engine |
| `engine = create_engine(...)` | Once, at the import |
| `get_db()` | Once for each request that needs it |
| `Session(engine)`, `yield session` | Once for each `get_db()` call |
| Closing the session | When the request is finished |

I sent three requests: **three sessions, one engine**. When a route asked for `Depends(get_db)` twice, it got the same session both times.

**The simple rule:** expensive and shareable things are made once, such as the engine with its connections. Things with a state that belongs to one user are made for each request.

**One request through all layers:**

```mermaid
sequenceDiagram
    participant R as Router
    participant G as get_db()
    participant S as Service
    participant P as Repository
    participant D as PostgreSQL
    R->>G: FastAPI resolves dependency
    G->>G: Create session
    G-->>R: Yield session
    R->>S: get_supply(session, 5)
    S->>P: get_supply(session, 5)
    P->>D: Retrieve supply with ID 5
    D-->>P: Supply record
    P-->>S: MedicalSupply object
    S-->>R: MedicalSupply object
    R-->>R: Prepare HTTP response
    R->>G: FastAPI finishes dependency
    G->>G: Close session
```

The arrows between the router and `get_db()` are really made by FastAPI: the router never calls `get_db()`. And the session is passed down as an argument, so the service and the repository don't know where it comes from.

**A typical mistake** is a value that should be new each time, but is made at the import. `created_at = datetime.now()` as a default in a class gives every row the start time of the server.

**Interview Q:** *Which objects in a web app do you create once, and which for each request?*

Once: settings, the database engine with its pool, HTTP clients. They're expensive to make and can be shared safely. For each request: the database session, the current user, the transaction. They belong to one caller, and sharing them would mix data between users.

---

### 15. Registration through all layers: what travels on each arrow

`POST /users`, with the files in their folders: `routers/users.py`, `user_service.py` and `user_repository.py`.

```mermaid
sequenceDiagram
    participant F as Frontend
    participant A as API Router
    participant S as User Service
    participant R as User Repository
    participant T as TinyDB
    F->>A: Submit registration data
    A->>A: Validate UserCreate
    A->>S: create_user(data)
    S->>R: find_user_by_email()
    R->>T: Search email
    T-->>R: Record or None
    R-->>S: Record or None
    alt Email already exists
        S-->>A: EmailAlreadyRegisteredError
        A-->>F: Error response
    else New email
        S->>S: Generate UUID
        S->>S: Hash password
        S->>S: Construct User
        S->>S: model_dump(mode="json")
        S->>R: insert_user(dictionary)
        R->>T: Insert document
        T-->>R: Document ID
        R-->>S: Dictionary
        S-->>A: User object
        A-->>F: Public user response
    end
```

One case is missing in the diagram: if `Validate UserCreate` fails, FastAPI sends a **422**, and the service is never called. I recorded the calls of three requests:

| Request | Calls | Answer |
|---|---|---|
| New email | `find_user_by_email` → `hash_password` → `insert_user` | 201 |
| The same email again | `find_user_by_email` | 409 |
| `"nope"` as email | None | 422 |

**The data changes its form at each border:**

| Between | Form | Why |
|---|---|---|
| Frontend → router | JSON text | The only thing HTTP can carry here |
| Router → service | `UserCreate` | Checked, still with the plain password |
| Service → repository | A dictionary | Has the hash, and only values that fit into JSON |
| Service → router | `User` | The full user, **with the hash** |
| Router → frontend | JSON made from `UserRead` | Without the hash |

- **The plain password goes no further than the service.** The repository only ever sees the hash.
- **The service ignores what `insert_user` returns.** It already has the full `User`, with an id that it made itself.
- **The last border is the most important one.** The service returns the hash too. Only `response_model=UserRead` removes it.

**Interview Q:** *Walk me through a registration in your API, layer by layer.*

FastAPI checks the body against `UserCreate`, or sends a 422. The service checks that the email is new, creates the id, hashes the password and builds the `User`. The repository stores it as a dictionary. The router returns it through `UserRead`, so the hash never leaves the server. If the email is taken, the service raises its own error, and the router turns it into a 409.

**Interview Q:** *Why use a different type at each border, and not one dictionary for everything?*

Each type shows what is allowed there. `UserCreate` has no role, so a client can't choose one. `User` has the hash, and `UserRead` doesn't. With one dictionary, I'd have to remember at every step which keys are safe.

---

### 16. An outbound order through three files: who decides what

The route of concept 12 is now split into layers. The rules moved to the service, and the queries to the repository:

```python
# routers/inventory.py
supply = _get_supply_or_404(session, data.supply_id)
try:
    consumption = inventory_service.create_consumption(
        session, supply, data, user_uuid=user.id
    )
except inventory_service.InsufficientStockError as error:
    raise HTTPException(status_code=400, detail=str(error)) from None
return SupplyConsumptionRead.model_validate(consumption)

# inventory_service.py, inside create_consumption
inventory_repository.lock_supply(session, supply)
available = get_stock(session, supply.id)
if data.quantity > available:
    raise InsufficientStockError(supply.name, available, data.quantity)

consumption = SupplyConsumption(**data.model_dump(mode="json"), user_uuid=user_uuid)
inventory_repository.insert_consumption(session, consumption)
session.commit()
session.refresh(consumption)
return consumption
```

```mermaid
flowchart TD
    A["POST /orders/outbound"] --> B["Validate request and authenticate user"]
    B --> C["Find supply"] --> D{"Supply exists?"}
    D -->|No| X["404 Not Found"]
    D -->|Yes| E["Lock supply row"]
    E --> F["Calculate available stock"] --> G{"Enough stock?"}
    G -->|No| Y["Raise InsufficientStockError"] --> Z["HTTP 400 and transaction cleanup"]
    G -->|Yes| H["Create consumption object"]
    H --> I["session.add"] --> J["session.flush"]
    J --> K["session.commit and release lock"]
    K --> L["session.refresh"] --> M["Validate response schema"] --> N["201 Created"]
```

The full address is `/inventory/orders/outbound`: the prefix comes from the router. The diagram leaves out the 401 and the 422 of the second box.

**The error carries the numbers to the client.** Only the service knows the stock, and only the router knows HTTP. The exception connects them:

```python
class InsufficientStockError(Exception):
    def __init__(self, name: str, available: int, quantity: int) -> None:
        super().__init__(
            f"Insufficient stock for supply '{name}'. "
            f"Available: {available}, requested: {quantity}."
        )
```

`str(error)` gives this sentence back, and it becomes the `detail` of the 400. Only show the text of an exception that you wrote **for the client**. The text of an unknown error can contain SQL or file paths.

**Why pass `supply`, if `data.supply_id` is already there?**

| | `data.supply_id` | `supply` |
|---|---|---|
| What it is | A number from the client | A row that really exists |
| Needed for | Finding the supply, and the new row | The lock, and the name in the error message |

The router needs the object anyway for its 404. So passing it on saves the service a second search, and the type shows: "check first that it exists".

**The price: two sources for one id.** Nothing checks that they are the same. I called the service with supply A (100 in stock) and data for supply B (0 in stock):

```text
Checked and locked: A, 100 available     Saved for: B     → stock of B: −50
```

The router always passes a matching pair, but another caller could make this mistake. Two ways to rule it out:

```python
# General example, version 1: use only the id of the object
SupplyConsumption(
    **data.model_dump(mode="json", exclude={"supply_id"}),
    supply_id=supply.id,
    user_uuid=user_uuid,
)

# General example, version 2: the service takes only `data`, then finds and locks in one query
supply = session.get(MedicalSupply, data.supply_id, with_for_update=True)
```

In version 2, the service must also report a missing supply, with `None` or its own error.

**Interview Q:** *Should a service take an id or a loaded object?*

An object, if the caller has already loaded it: that saves a query, and it's clear that it exists. An id, if the service should be safe by itself, for example when several callers use it. I avoid passing the same id twice, because then the check and the write can be about different rows.

**Interview Q:** *How does a detail such as "Available: 20" get from the service into the response, without HTTP in the service?*

The service raises its own exception with the message. The router catches exactly this type and puts `str(error)` into a 400. Other exceptions aren't shown to the client.
