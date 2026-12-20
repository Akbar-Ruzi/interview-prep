# Backend Interview Notes: Supplier Directory API

> **Source:** project, HealthCore "Supplier Directory, Lightweight Storage API" (4Geeks Academy, started December 2026).
> **Stack:** FastAPI, Pydantic 2, TinyDB 4.9, Python 3.15.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Storing Data in Light Databases* course notes, which cover routes and `/docs`, request body validation, 400 vs 422, PUT vs PATCH, extra fields, returning the id, and `def` vs `async def`; the *StackMeet* backend notes, which cover what a data access layer is; the *StackMeet* frontend notes, which cover why browser validation can be bypassed; and the *Talent Pipeline Tracker* notes, which cover why a request type shouldn't reuse the response type.
> Snippets come from `services/api/models.py` and `services/api/database.py`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it.

## Contents

**API design**
1. Input vs output models: who owns each field
2. One small model per PATCH route
3. `response_model`: checking and filtering what goes out
4. Pydantic models are server code

**Architecture**
5. Validation before the data access layer, and swapping the database
6. Soft delete: suspend instead of remove

**Production concerns**
7. Money as `float`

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
# General example (the project's routes come in a later task)
@router.patch("/suppliers/{id}/rate", response_model=SupplierOut)
def update_rate(id: int, body: RateUpdate):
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

## Architecture

### 5. Validation before the data access layer, and swapping the database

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

### 6. Soft delete: suspend instead of remove

```python
def update_supplier(supplier_id: int, fields: dict) -> dict | None:
    """Change some fields and return the updated supplier, or None if it doesn't exist.

    There is no delete helper on purpose: suppliers are never removed, only suspended,
    so an audit can still see which suppliers were used in the past.
    """
```

`DELETE /suppliers/{id}` calls `update_supplier(id, {"status": "suspended"})` and returns **200** with the supplier, or **404** for an unknown id. Repeating it is safe.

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

**Interview Q:** *What is a soft delete, and when would you use it?*

Instead of removing a record, you mark it (here `status = "suspended"`); it stays and can be restored. Use it when history matters: audits, regulations, undo. The briefing says "suspension, not deletion", because an audit may ask which suppliers were used in a given period.

**Interview Q:** *How should `DELETE` behave when the supplier is already suspended?*

Return 200 again with the supplier. The result is the same however many times you call it, which makes the operation **idempotent**, as HTTP expects of `DELETE`.

---

## Production concerns

### 7. Money as `float`

Floats can't store most decimals exactly: `0.1 + 0.2` is `0.30000000000000004`. Fine for a learning project; real financial code uses `Decimal` (stored as a string in JSON) or integer cents.

```python
# General example
from decimal import Decimal
monthly_rate: Decimal = Field(gt=0)
```

**Interview Q:** *Why not use `float` for money?*

Binary floats round many decimals, so `0.1 + 0.2 != 0.3`, and the cents drift over many calculations. Use `Decimal` or integer cents for exact values.
