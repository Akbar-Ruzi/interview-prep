# Backend Interview Notes: Supplier Directory API

> **Source:** project, HealthCore "Supplier Directory, Lightweight Storage API" (4Geeks Academy, started December 2026).
> **Stack:** FastAPI, Pydantic 2, TinyDB 4.9, Python 3.15.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Storing Data in Light Databases* course notes, which cover routes and `/docs`, request body validation, 400 vs 422, PUT vs PATCH, extra fields, returning the id, and `def` vs `async def`; the *StackMeet* backend notes, which cover what a data access layer is; the *StackMeet* frontend notes, which cover why browser validation can be bypassed; and the *Talent Pipeline Tracker* notes, which cover why a request type shouldn't reuse the response type.
> Snippets come from `main.py`, `models.py`, `database.py` and `routers/suppliers.py` in `services/api/`. The TypeScript and Express snippets are General examples. Snippets marked **General example** aren't in the project. Every output shown was checked by running it.

## Contents

**API design**
1. Input vs output models: who owns each field
2. One small model per PATCH route
3. `response_model`: checking and filtering what goes out
4. Pydantic models are server code

**FastAPI app and routes**

5. `APIRouter`: one file of routes per resource
6. CORS: letting the frontend's origin call the API
7. A full `POST` route: the life of a request
8. `GET /suppliers`: optional query parameters
9. `GET /suppliers/{supplier_id}`: path parameters and 404
10. The two `PATCH` routes: rate vs status

**Architecture**

11. Validation before the data access layer, and swapping the database
12. Soft delete: suspend instead of remove
13. `DELETE` vs `PATCH /status`: why both routes

**Production concerns**

14. Money as `float`

---

## API design

### 1. Input vs output models: who owns each field

Split the models by **direction**. **Input** models (request bodies) hold only what the client may decide. The **output** model (the response) adds the fields the **server owns**, such as `id` and `updated_at`.

```python
class SupplierOut(SupplierCreate):        # server → client: inherits every field and rule
    id: int                               # from TinyDB
    updated_at: datetime  # set by the server on create and on every rate change; never null


class RateUpdate(BaseModel):              # body of PATCH /suppliers/{id}/rate
    monthly_rate: float = Field(gt=0)


class StatusUpdate(BaseModel):            # body of PATCH /suppliers/{id}/status
    status: Status
```

| Model | Direction | Has `updated_at`? |
|---|---|---|
| `SupplierCreate` | client → server | ❌ |
| `RateUpdate` | client → server | ❌ |
| `StatusUpdate` | client → server | ❌ (a status change doesn't touch it) |
| `SupplierOut` | server → client | ✅ |

A rate change, step by step:

1. The client sends `{"monthly_rate": 4500}`.
2. `RateUpdate` checks the rate is > 0, or the client gets a 422.
3. **The route** sets `updated_at = datetime.now(timezone.utc)`.
4. The rate and `updated_at` are saved together.
5. The response is a `SupplierOut`, so the client sees the new time.

**Why it matters here:** the briefing's "rate traceability" rule. The compliance officer uses `updated_at` in audits to show when each cost changed. If the client could send it, someone could change a rate and backdate it.

**Interview Q:** *Why doesn't the PATCH body model include `updated_at`?*

It's a **server-owned** field. The server sets it at the moment of the change, so it can be trusted. If the client could send it, it could fake the history, which here is used in compliance audits.

**Interview Q:** *How do you avoid repeating the fields in the output model?*

Inheritance: `class SupplierOut(SupplierCreate)` gets every field and validator and only adds `id` and `updated_at`.

---

### 2. One small model per PATCH route

`PATCH /rate` accepts `RateUpdate` (only `monthly_rate`), and `PATCH /status` accepts `StatusUpdate` (only `status`), instead of reusing `SupplierCreate`.

**Interview Q:** *Why a small `RateUpdate` model instead of reusing `SupplierCreate` for PATCH?*

A PATCH changes one thing. A dedicated model accepts only that field with its rule (`gt=0`), so `PATCH /rate` can't change the name or the status by accident. Each route accepts exactly what it is meant to change.

**Interview Q:** *Why design schemas per endpoint instead of copying the database structure?*

Each endpoint has its own job and rules: create needs every field, a rate change needs only the rate, and the response adds server-owned fields. Schemas built around those jobs are safer, easier to validate, and document each endpoint exactly. The database can change without breaking the API.

---

### 3. `response_model`: checking and filtering what goes out

Request models check what comes **in**. `response_model` makes FastAPI check what goes **out**: it validates the return value against `SupplierOut`, drops fields the model doesn't declare, and shows the response shape in `/docs`.

```python
@router.patch("/{supplier_id}/rate", response_model=SupplierOut)
def update_rate(supplier_id: int, body: RateUpdate) -> dict:
    ...
```

| Model | Direction | Route |
|---|---|---|
| `SupplierCreate` | request | `POST /suppliers` |
| `RateUpdate` | request | `PATCH /suppliers/{id}/rate` |
| `StatusUpdate` | request | `PATCH /suppliers/{id}/status` |
| `SupplierOut` | response | every `/suppliers` route |

Checked by running:

| The route returns… | The client gets |
|---|---|
| a dict with every field, plus an extra `"secret"` key | **200**, and `secret` is **not** in the JSON |
| a dict with no `updated_at` | **500** Internal Server Error |

**Interview Q:** *What does `response_model` do in FastAPI?*

It validates and serialises the return value with that model. Undeclared fields are removed, so internal data can't leak, and Swagger (`/docs`) shows the exact response shape.

**Interview Q:** *A bad request gets 422. What happens when the **response** is missing a required field?*

A **500**. A bad request is the client's fault (422); a response that breaks its own contract is a server bug, so FastAPI refuses to send it and logs the error.

**Interview Q:** *Why set `response_model=SupplierOut` if the function already says `-> dict`?*

`-> dict` only says "some dictionary": FastAPI sends every key, and `/docs` shows a generic object. `response_model=SupplierOut` names the exact fields, so FastAPI checks, filters and documents them. When both are present, `response_model` wins, and `-> dict` stays as an honest hint of what the function really returns. If the function returned a `SupplierOut` object, `-> SupplierOut` alone would do the same job.

---

### 4. Pydantic models are server code

The Pydantic models are **server code**: they run inside FastAPI, and the browser never runs them. Request models check what comes in; the response model shapes what goes out, like a guard at the server's door.

```
Browser (client)                          Server (FastAPI)
types/supplier.ts  ──── JSON request ────▶ models.py checks it (SupplierCreate)
 (TypeScript, help                          → saves to TinyDB
  while coding)    ◀──── JSON response ─── models.py shapes it (SupplierOut)
```

The frontend gets its own TypeScript types (planned), which only help while writing frontend code.

**Interview Q:** *Are Pydantic models frontend or backend code?*

Backend. The frontend has separate TypeScript types for the same data, which exist only at compile time and don't protect the API.

---

## FastAPI app and routes

### 5. `APIRouter`: one file of routes per resource

An `APIRouter` is a group of routes that lives in its own file. `main.py` creates the app and plugs each router in, so it stays short as the API grows.

```python
# routers/suppliers.py
router = APIRouter(prefix="/suppliers", tags=["suppliers"])

@router.post("")            # prefix + "" = POST /suppliers
def create_supplier(...): ...


# main.py
from services.api.routers import knowledge, suppliers

app = FastAPI(title="HealthCore API")
app.include_router(knowledge.router)
app.include_router(suppliers.router)
```

- `prefix="/suppliers"` is added in front of every path in the router.
- `tags=["suppliers"]` groups the routes under one heading in `/docs`.
- `include_router()` connects the routes to the app. Without it, they return 404.

```mermaid
flowchart TD
    main["<b>main.py</b><br/>FastAPI application<br/>app = FastAPI()"]
    knowledge["<b>knowledge.py</b><br/>knowledge.router"]
    suppliers["<b>suppliers.py</b><br/>suppliers.router<br/><br/>POST /suppliers<br/>GET /suppliers<br/>GET /suppliers/{supplier_id}<br/>PATCH /suppliers/{supplier_id}/rate<br/>PATCH /suppliers/{supplier_id}/status"]

    main -->|"app.include_router(...)"| knowledge
    main -->|"app.include_router(...)"| suppliers

    style suppliers fill:#e0ecfd,stroke:#e0ecfd
```

**Gotcha: `""` vs `"/"`.** With the prefix, `@router.post("")` is `/suppliers`, and `@router.post("/")` would be `/suppliers/`. Calling the wrong one gives a **307 redirect** to the other (checked by running).

| FastAPI | Express |
|---|---|
| `FastAPI()` | `express()` |
| `APIRouter()` | `express.Router()` |
| `app.include_router(router)` with `prefix="/suppliers"` | `app.use("/suppliers", router)` |
| `@router.post("")` | `router.post("/", handler)` |
| `CORSMiddleware` | `cors()` |

**Interview Q:** *What is `APIRouter`, and why use it?*

It groups related routes in their own file, with a shared URL prefix and docs tag. The main file only creates the app and includes the routers. Each resource is then easy to find, change and test, like `express.Router()`.

---

### 6. CORS: letting the frontend's origin call the API

An **origin** is scheme + host + port. The frontend at `http://localhost:3000` and the API at `http://localhost:8000` have different ports, so they are different origins. By default the browser doesn't let a page read a response from another origin (the **same-origin policy**). **CORS** (Cross-Origin Resource Sharing) is how the server tells the browser which origins are allowed, using response headers.

```python
# Let the backoffice (served on localhost:3000) call this API from the browser.
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Content-Type"],
)
```

**Middleware** is code that runs around every request: before the route, and again on the response.

| Setting | Meaning |
|---|---|
| `allow_origins` | which frontends may read responses |
| `allow_methods` | which HTTP methods they may use |
| `allow_headers` | which request headers they may send. JSON bodies need `Content-Type`; a JWT would also need `Authorization` |

Before a cross-origin `PATCH`, `DELETE` or JSON `POST`, the browser first sends an `OPTIONS` request, the **preflight**, to ask permission:

```mermaid
flowchart TD
    front["<b>Frontend: Next.js</b><br/>http://localhost:3000<br/>wants to POST JSON"]
    pre["<b>Browser</b><br/>sends the preflight: OPTIONS /suppliers"]
    cors{"<b>CORSMiddleware</b><br/>origin, method and<br/>headers allowed?"}
    ok["<b>Backend: FastAPI</b><br/>http://localhost:8000<br/>the real POST is sent and the route runs"]
    no["Preflight gets 400<br/>The browser blocks the call:<br/>CORS error in the console"]

    front --> pre --> cors
    cors -->|Yes| ok
    cors -->|No| no

    style cors fill:#e6f5e6,stroke:#e6f5e6
```

Checked by running against this API:

| Request | Result |
|---|---|
| preflight from `localhost:3000` | 200, with `access-control-allow-origin` |
| preflight from `localhost:3001` | 400 `Disallowed CORS origin` |
| preflight asking for `PUT` | 400 `Disallowed CORS method` |
| preflight asking to send `Authorization` | 400 `Disallowed CORS headers` |
| direct `POST` from a script, no preflight | **201: the supplier is saved** |

**Interview Q:** *What is CORS?*

A browser mechanism that lets a server say which other origins may read its responses. Without it, the same-origin policy blocks the frontend's JavaScript from reading the API's response when the origins differ, even if only the port is different.

**Interview Q:** *Does CORS protect the API? Why does a call work in Postman but fail in the browser?*

No. The **browser** enforces CORS, so Postman, `curl` and scripts ignore it. It isn't authentication: the API still needs login and permission checks.

**Interview Q:** *What is a preflight request?*

An `OPTIONS` request the browser sends by itself before a "non-simple" cross-origin call, such as `PATCH`, `DELETE` or a JSON `POST`. It asks whether the origin, method and headers are allowed. The real request is sent only if the answer is yes.

---

### 7. A full `POST` route: the life of a request

```python
def current_utc_timestamp() -> str:
    """Current UTC time as text, because TinyDB stores plain JSON."""
    return datetime.now(UTC).isoformat()      # "2026-12-21T19:11:14.327454+00:00"


@router.post("", response_model=SupplierOut, status_code=status.HTTP_201_CREATED)
def create_supplier(supplier: SupplierCreate) -> dict:
    """Add a supplier. The server sets `id` and `updated_at`; values sent by the client are ignored."""
    # mode="json" turns enums and dates into plain text that TinyDB can save.
    data = supplier.model_dump(mode="json")
    data["updated_at"] = current_utc_timestamp()
    return database.insert_supplier(data)
```

```mermaid
flowchart TD
    front["<b>Frontend</b><br/>POST /suppliers with a JSON body"]
    check{"<b>SupplierCreate</b><br/>is the data valid?"}
    bad["<b>HTTP 422</b><br/>create_supplier() never runs"]
    route["<b>create_supplier()</b><br/>converts to a dict, adds updated_at"]
    db[("<b>database.insert_supplier()</b><br/>saves to TinyDB, returns it with its id")]
    out["<b>SupplierOut</b><br/>validates and serialises the response"]
    done["<b>HTTP 201 Created</b><br/>the new supplier, as JSON"]

    front --> check
    check -->|No| bad
    check -->|Yes| route --> db --> out --> done

    style done fill:#e6f5e6,stroke:#e6f5e6
```

- **`status_code=201`**: FastAPI sends 200 unless told otherwise. `status.HTTP_201_CREATED` is the number 201 with a readable name.
- **`datetime.now(UTC)`** is timezone-aware, so the text ends in `+00:00`. `datetime.now()` alone gives the server's local time with no timezone, which is ambiguous when read elsewhere. HealthCore works in the US and the UK.
- **`.isoformat()`** turns it into text, because JSON has no date type. JavaScript: `new Date().toISOString()`.
- **A client can't fake server fields.** Sending `id: 99` and an `updated_at` from the year 2000 returned `id: 1` and the current time (checked by running).

**Interview Q:** *Walk me through what happens on `POST /suppliers`.*

FastAPI matches the route and validates the JSON body with `SupplierCreate`; invalid data gets a 422 and the function never runs. The route turns the model into a JSON-safe dict, adds `updated_at`, and calls the data access layer, which saves it and returns it with its new `id`. FastAPI checks the result against `SupplierOut` and sends it with 201 Created.

**Interview Q:** *Why store timestamps in UTC?*

UTC is one reference for everyone: no time zones and no daylight-saving jumps, so times can be compared and sorted safely. Convert to local time only when showing it to a user.

---

### 8. `GET /suppliers`: optional query parameters

A **query parameter** is the part of the URL after `?`, such as `?country=USA`. In FastAPI, any function parameter that isn't in the path and isn't a Pydantic model is read from the query string. A default of `None` makes it optional.

```python
@router.get("", response_model=list[SupplierOut])
def list_suppliers(country: Country | None = None, category: Category | None = None) -> list[dict]:
    """All suppliers, suspended ones included. Optional filters; with both, a supplier must match both.

    Using the enums as parameter types makes FastAPI reject unknown values with 422.
    """
    return database.list_suppliers(
        country=country.value if country else None,
        category=category.value if category else None,
    )
```

| Code | Meaning |
|---|---|
| `country` | parameter name, so the URL uses `?country=` |
| `Country` | enum type: only `USA` or `UK` are accepted |
| `\| None` | the parameter may be missing |
| `= None` | default value, which makes it optional |
| `response_model=list[SupplierOut]` | the response is a JSON **array**, and each item is checked against `SupplierOut` |

Checked by running:

| Request | Result |
|---|---|
| `/suppliers` | 200, all suppliers |
| `/suppliers?country=USA` | 200, US suppliers |
| `/suppliers?country=UK` | 200, UK suppliers |
| `/suppliers?category=medical_supplies` | 200, suppliers in that category |
| `/suppliers?country=China` | 422: `Input should be 'USA' or 'UK'` |
| `/suppliers?category=PPE` | 422: `PPE` isn't one of the 10 categories |

**Why `.value`?** FastAPI turns `"USA"` into `Country.USA`. The database layer takes plain strings, so the route passes `country.value`, which is `"USA"`.

```mermaid
flowchart TD
    req["<b>Frontend request</b><br/>GET /suppliers?country=USA"]
    val["<b>FastAPI validation</b><br/>country = Country.USA<br/>category = None"]
    route["<b>routers/suppliers.py</b><br/>database.list_suppliers(country=#quot;USA#quot;, category=None)"]
    db[("<b>database.py</b><br/>Filter and retrieve suppliers from TinyDB")]
    out["<b>SupplierOut</b><br/>Validate and serialize each supplier"]
    ok["<b>HTTP 200 OK</b><br/>Return a JSON array"]

    req --> val --> route --> db --> out --> ok

    style ok fill:#e6f5e6,stroke:#e6f5e6
```

**Two functions named `list_suppliers()`:** they live in different modules and have different jobs.

| | `routers/suppliers.py` | `database.py` |
|---|---|---|
| Responsibility | HTTP request and response | Database operations |
| Parameter types | `Country \| None` | `str \| None` |
| Validation | FastAPI and enums | none: it receives clean values |
| Accesses TinyDB directly | No | Yes |

**Express comparison:** `req.query.country` is always a string or `undefined`, and you check it yourself. FastAPI reads, converts and validates it from the type hint.

**Interview Q:** *How does FastAPI know whether a parameter comes from the path, the query string or the body?*

From the function signature. A name that appears in the path (`{supplier_id}`) is a path parameter. A Pydantic model is the body. Any other simple type, such as `str`, `int` or an enum, is a query parameter. It's optional if it has a default.

**Interview Q:** *Why type a query parameter as an enum instead of `str`?*

FastAPI then rejects unknown values with a 422 before the function runs, and `/docs` shows the allowed values as a dropdown. With `str`, a typo such as `?country=usa` would just return an empty list, which looks like "no suppliers" instead of an error.

---

### 9. `GET /suppliers/{supplier_id}`: path parameters and 404

A **path parameter** is a variable part of the URL path: `{supplier_id}` in `/suppliers/{supplier_id}`. FastAPI takes `3` from `/suppliers/3`, converts it to the type hint (`int`), and passes it to the function.

```python
@router.get("/{supplier_id}", response_model=SupplierOut)
def get_supplier(supplier_id: int) -> dict:
    """One supplier by id, suspended or not. 404 if the id doesn't exist."""
    supplier = database.get_supplier(supplier_id)
    if supplier is None:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Supplier not found")
    return supplier
```

Checked by running:

| Request | Result |
|---|---|
| `GET /suppliers/1` | 200, the supplier |
| `GET /suppliers/999` | 404: `{"detail": "Supplier not found"}` |
| `GET /suppliers/abc` | 422: `Input should be a valid integer` |

- **`raise`** stops the function, like `throw` in JavaScript, so `return supplier` never runs.
- **`HTTPException`** is FastAPI's exception for an error response: FastAPI catches it and sends the status code, with `detail` as the JSON body.

```mermaid
flowchart TD
    req["GET /suppliers/3"]
    fast["<b>FastAPI</b><br/>supplier_id = 3"]
    db[("database.get_supplier(3)")]
    exists{"Does the supplier exist?"}
    ok["<b>200 OK</b><br/>Return supplier"]
    nf["<b>404 Not Found</b><br/>Raise HTTPException"]

    req --> fast --> db --> exists
    exists -->|Yes| ok
    exists -->|No| nf

    style ok fill:#e6f5e6,stroke:#e6f5e6
    style nf fill:#fdecec,stroke:#fdecec
```

**The same route in Express:**

```typescript
// General example
router.get("/:supplier_id", async (req, res) => {
  const supplierId = Number(req.params.supplier_id);

  const supplier = await database.getSupplier(supplierId);

  if (supplier == null) {
    return res.status(404).json({
      detail: "Supplier not found",
    });
  }

  return res.status(200).json(supplier);
});
```

In Express you convert and check the id yourself: `Number("abc")` is `NaN`, not an error. FastAPI converts it, validates it and serialises the response for you.

**Interview Q:** *Who decides that a missing supplier is a 404: the database layer or the route?*

The route. The database layer only returns `None`, because it knows nothing about HTTP. The route turns `None` into a 404. The data layer can then be reused by code that isn't an API, such as the seed script.

**Interview Q:** *What's the difference between a 404 and a 422 here?*

422: the request itself is malformed, for example `abc` isn't an integer, so the function never runs. 404: the request is valid, but no supplier has that id.

**Interview Q:** *Path parameter or query parameter?*

A path parameter identifies **one resource**: `/suppliers/3`. Query parameters **filter or shape** a collection, and are usually optional: `/suppliers?country=UK`.

---

### 10. The two `PATCH` routes: rate vs status

```python
@router.patch("/{supplier_id}/rate", response_model=SupplierOut)
def update_rate(supplier_id: int, body: RateUpdate) -> dict:
    """Change the monthly rate. `updated_at` is renewed, because it records when the rate last changed."""
    supplier = database.update_supplier(
        supplier_id,
        {"monthly_rate": body.monthly_rate, "updated_at": current_utc_timestamp()},
    )
    if supplier is None:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Supplier not found")
    return supplier


@router.patch("/{supplier_id}/status", response_model=SupplierOut)
def update_status(supplier_id: int, body: StatusUpdate) -> dict:
    """Set the status to active or suspended. `updated_at` stays the same: it only tracks rate changes."""
    supplier = database.update_supplier(supplier_id, {"status": body.status.value})
    if supplier is None:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Supplier not found")
    return supplier
```

The client sends only the field it changes: `PATCH /suppliers/3/rate` with `{"monthly_rate": 2500}`, or `PATCH /suppliers/3/status` with `{"status": "suspended"}`.

```mermaid
flowchart TD
    send["Client sends PATCH request"]
    val["FastAPI validates RateUpdate"]
    upd[("database.update_supplier()")]
    exists{"Does the supplier exist?"}
    ok["<b>Update fields</b><br/>200 OK"]
    nf["<b>Raise exception</b><br/>404 Not Found"]

    send --> val --> upd --> exists
    exists -->|Yes| ok
    exists -->|No| nf

    style ok fill:#e6f5e6,stroke:#e6f5e6
    style nf fill:#fdecec,stroke:#fdecec
```

The existence check and the update both happen inside `update_supplier()`. An invalid body, such as `{"monthly_rate": 0}`, is a 422 at the validation step, before the database is touched, even for an id that doesn't exist (checked by running).

**Rate change:** only `monthly_rate` and `updated_at` change.

```
Before update                       After update
┌────────────────────────┐          ┌────────────────────────┐
│ Supplier #3            │          │ Supplier #3            │
│ Name: MedLine          │   ───▶   │ Name: MedLine          │
│ Rate: $2,000           │          │ Rate: $2,500           │
│ Updated: Dec 15, 2026  │          │ Updated: Dec 21, 2026  │
└────────────────────────┘          └────────────────────────┘
        Only monthly_rate and updated_at change.
```

**Status change:** only `status` changes. `updated_at` stays the same.

```
Before update                       After update
┌────────────────────────┐          ┌────────────────────────┐
│ MedLine — ID: 3        │          │ MedLine — ID: 3        │
│ active                 │   ───▶   │ suspended              │
│ Monthly rate: $2,500   │          │ Monthly rate: $2,500   │
│ Updated: Dec 15, 2026  │          │ Updated: Dec 15, 2026  │
└────────────────────────┘          └────────────────────────┘
        Only the status field changes.
```

| Behavior | `update_rate()` | `update_status()` |
|---|---|---|
| HTTP method | PATCH | PATCH |
| Request model | `RateUpdate` | `StatusUpdate` |
| Updates `monthly_rate` | Yes | No |
| Updates `status` | No | Yes |
| Renews `updated_at` | Yes | No |
| Database function | `update_supplier()` | `update_supplier()` |
| Response model | `SupplierOut` | `SupplierOut` |

Results, checked by running: supplier exists → 200 with the updated supplier; unknown id → 404; invalid status such as `"paused"` → 422.

Both routes reuse one database function and only pass different fields: the **DRY** principle (Don't Repeat Yourself).

**Edge case:** sending the **same** rate again still renews `updated_at` (checked by running). If `updated_at` must mean "the price really changed", compare with the stored rate first and skip the update when it's equal.

**Interview Q:** *Why does a rate change renew `updated_at` but a status change doesn't?*

In this project, `updated_at` answers one audit question: when did this supplier's price last change? A suspension isn't a price change, so it leaves the timestamp alone. The field's meaning comes from the business rule, not from "any change".

**Interview Q:** *A client sends the same rate twice. What happens, and is it a problem?*

Both calls return 200, and the second one renews `updated_at` although the price didn't change. For a strict audit trail that's misleading. The fix is to compare the new rate with the stored one and leave `updated_at` alone when they're equal.

**Interview Q:** *Why two `PATCH` routes instead of one `PATCH /suppliers/{id}` that accepts any field?*

Each route accepts exactly one change with its own rule, and has its own side effect: only the rate route renews `updated_at`. A generic PATCH would need to work out which fields changed and apply different rules to each. Separate routes are easier to validate, secure and audit.

---

## Architecture

### 11. Validation before the data access layer, and swapping the database

Here the data access layer is `database.py`, the only module that talks to TinyDB. What's new in this project is **where validation sits** and how the layers split the work:

```mermaid
flowchart TD
    frontend["<b>Frontend (React / Next.js)</b><br/>HTTP requests"]
    routes["<b>FastAPI Routes</b><br/>GET, POST, PATCH, DELETE"]
    schemas["<b>Pydantic Models</b><br/>Data validation and response schemas"]
    dal["<b>database.py — Current file</b><br/>Database access and CRUD operations"]
    storage["<b>TinyDB</b><br/>healthcore_db.json"]
    t1["<b>suppliers</b><br/>Current"]
    t2["<b>users</b><br/>Future"]
    t3["<b>profiles</b><br/>Future"]

    frontend --> routes --> schemas --> dal --> storage
    storage --- t1
    storage --- t2
    storage --- t3

    style dal fill:#e0ecfd,stroke:#e0ecfd
```

Each layer only talks to the one below it. Swapping TinyDB for PostgreSQL replaces the bottom two boxes; the top three stay the same.

```python
"""Shared TinyDB storage for the HealthCore API. The only module that talks to TinyDB."""

db = TinyDB(TINYDB_PATH, indent=2)
suppliers = db.table("suppliers")   # later: db.table("users") in the same file
```

| Function | Used by |
|---|---|
| `insert_supplier()` | `POST /suppliers` |
| `list_suppliers(country, category)` | `GET /suppliers` |
| `get_supplier(id)` | `GET /suppliers/{id}` |
| `update_supplier(id, fields)` | `PATCH .../rate`, `PATCH .../status`, `DELETE` |
| `supplier_exists(name, country)` | the seed script |

The DAL **doesn't validate**: the route validates with Pydantic first and passes a clean, JSON-ready dict.

**The most important concept:** `database.py` is a **Data Access Layer (DAL)**.

```mermaid
flowchart TD
    route["<b>Route layer — routes/suppliers.py</b><br/>Handles HTTP requests and responses."]
    schema["<b>Schema layer — Pydantic models</b><br/>Defines and validates the structure of data."]
    dal["<b>Data access layer — database.py</b><br/>Handles database queries and persistence."]
    storage["<b>Storage layer — TinyDB</b><br/>Persists data inside a JSON file."]

    route --> schema --> dal --> storage

    style dal fill:#e0ecfd,stroke:#e0ecfd
```

**Interview Q:** *How does a data access layer help if you later switch databases?*

Routes only call functions like `get_supplier(id)`. Moving from TinyDB to PostgreSQL means rewriting `database.py` with the same function names; no route changes. Tests also get easy: point `TINYDB_PATH` at a temporary file.

**Interview Q:** *Should validation live in the data access layer or before it?*

Before it, at the API boundary, with Pydantic. Every write is then already valid, and the DAL only stores and reads. Database constraints (`UNIQUE`, `NOT NULL`) are a last safety net on top.

**Interview Q:** *Why share one database file between suppliers and (later) users?*

One client and one setup instead of two; tables keep the data apart.

---

### 12. Soft delete: suspend instead of remove

```python
def update_supplier(supplier_id: int, fields: dict) -> dict | None:
    """Change some fields and return the updated supplier, or None if it doesn't exist.

    There is no delete helper on purpose: suppliers are never removed, only suspended,
    so an audit can still see which suppliers were used in the past.
    """
```

The route calls that helper with a fixed status. It returns **200** with the supplier, or **404** for an unknown id:

```python
@router.delete("/{supplier_id}", response_model=SupplierOut)
def delete_supplier(supplier_id: int) -> dict:
    """Soft delete: suspend the supplier instead of removing it."""
    supplier = database.update_supplier(supplier_id, {"status": Status.SUSPENDED.value})
    if supplier is None:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Supplier not found")
    return supplier
```

**Why `Status.SUSPENDED.value` and not `"suspended"`?** Both give the same text (checked by running), but the enum is checked by Python: a typo such as `Status.SUSPENDDED` raises an `AttributeError` the first time the route runs, and the editor underlines it before that. A typo in the text `"suspendded"` would be saved silently and break every filter on status.

Only `status` changes. `updated_at` stays the same, because in this project it records rate changes only.

```
Before DELETE /suppliers/1          After DELETE /suppliers/1
┌──────────────────────────┐        ┌──────────────────────────┐
│ id: 1                    │        │ id: 1                    │
│ name: MedLine            │  ───▶  │ name: MedLine            │
│ status: active           │        │ status: suspended        │
└──────────────────────────┘        └──────────────────────────┘
                                     still in the file, still visible to audits
```

| Hard delete | Soft delete (this project) |
|---|---|
| `suppliers.remove(...)` | `update_supplier(id, {"status": "suspended"})` |
| the record is gone | the record stays, and can be reactivated |
| history is lost | history is kept for audits |

**Calling it twice** gives the same final state (checked by running; the second response is identical to the first):

```mermaid
flowchart TD
    a(["active"])
    b(["suspended"])
    c(["suspended"])
    a -->|"DELETE /suppliers/5 → 200 OK"| b
    b -->|"DELETE /suppliers/5 again → 200 OK"| c

    style a fill:#e6f5e6,stroke:#e6f5e6
    style b fill:#fdecec,stroke:#fdecec
    style c fill:#fdecec,stroke:#fdecec
```

The supplier can be reactivated with `PATCH /suppliers/5/status` and the body `{"status": "active"}`.

**Interview Q:** *What is a soft delete, and when would you use it?*

Instead of removing a record, you mark it (here `status = "suspended"`); it stays and can be restored. Use it when history matters: audits, regulations, undo. The briefing says "suspension, not deletion", because an audit may ask which suppliers were used in a given period.

**Interview Q:** *How should `DELETE` behave when the supplier is already suspended?*

Return 200 again with the supplier. The result is the same however many times you call it, which makes the operation **idempotent**, as HTTP expects of `DELETE`.

### 13. `DELETE` vs `PATCH /status`: why both routes

Two routes can suspend a supplier. `DELETE` is a **fixed action**: it can only suspend. `PATCH /status` is a **switch**: the client chooses `active` or `suspended`.

```python
# DELETE /suppliers/{id}: no body, always the same value
database.update_supplier(supplier_id, {"status": Status.SUSPENDED.value})

# PATCH /suppliers/{id}/status: the value comes from the client
database.update_supplier(supplier_id, {"status": body.status.value})
```

| | `DELETE /suppliers/{id}` | `PATCH /suppliers/{id}/status` |
|---|---|---|
| Body | none | `{"status": "active"}` or `{"status": "suspended"}` |
| Can suspend | yes | yes |
| Can reactivate | no | yes |
| Used by the backoffice for | the Delete button (with a confirm message) | the active/suspended toggle |

`DELETE /suppliers/5` and `PATCH /suppliers/5/status` with `{"status": "suspended"}` leave the supplier in exactly the same state (checked by running).

```javascript
// General example: the same soft delete in Express
router.delete("/suppliers/:id", async (req, res) => {
  const supplier = await updateSupplier(Number(req.params.id), { status: "suspended" });
  if (!supplier) return res.status(404).json({ detail: "Supplier not found" });
  res.json(supplier);
});
```

**Interview Q:** *Why have a `DELETE` route if `PATCH /status` can already suspend a supplier?*

They mean different things. `DELETE` is the standard HTTP verb for "remove this", so any client or tool can call it without knowing the status field; here it is made safe by suspending instead of erasing. `PATCH /status` is the general on/off switch, and the only way back to `active`. The overlap is deliberate, and both routes reuse one database helper, so there is no duplicated storage logic.

**Interview Q:** *Isn't it misleading that `DELETE` doesn't really delete?*

It can be, so it must be documented: the route's docstring, `/docs` and the API description all say it suspends. The behaviour comes from a business rule ("suspension, not deletion"), and the response makes it visible, because it returns the supplier with `status: "suspended"` instead of an empty `204`.

---

## Production concerns

### 14. Money as `float`

Floats can't store most decimals exactly: `0.1 + 0.2` is `0.30000000000000004`. Fine for a learning project; real financial code uses `Decimal` (stored as a string in JSON) or integer cents.

```python
# General example
from decimal import Decimal
monthly_rate: Decimal = Field(gt=0)
```

**Interview Q:** *Why not use `float` for money?*

Binary floats round many decimals, so `0.1 + 0.2 != 0.3`, and the cents drift over many calculations. Use `Decimal` or integer cents for exact values.
