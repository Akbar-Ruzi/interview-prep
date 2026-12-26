# Backend Interview Notes: Inventory Management

> **Source:** project, HealthCore "Inventory Management with ORM & Dual Database" (4Geeks Academy, Milestone 5, started December 2026).
> **Stack:** FastAPI, SQLModel, Pydantic 2, PostgreSQL (Supabase), TinyDB for the users.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Securing the API* notes, which cover `get_current_user`, `Depends`, protecting a whole router, `response_model`, the service layer, tests and using two databases; the *Supplier Directory API* notes, which cover input vs output models and `APIRouter`; and this project's database notes, which cover the ORM, sessions, the stock calculation and row locks.
> The project is still a plan, so its code isn't written yet. The snippets follow the plan. I ran them in a small test version on PostgreSQL 16 with temporary data. Every output shown comes from that test.

## Contents

1. The big picture: one page to review before an interview
2. `get_db` with `yield`: one session per request
3. Table model or schema: `table=True` doesn't validate
4. `POST /inventory/orders/outbound`: check everything, then save
5. One list from two tables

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

On December 25, 2026, the login was ready, and none of the inventory code was written.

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
def get_db():
    with Session(engine) as db:
        yield db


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

`with` closes the session even when the route raises an error. I logged each request: every `open` was followed by a `close`, also for the 400 and 404 answers.

**What isn't committed is cancelled.** `get_db` doesn't call `commit()`. The route or the service does, when the work is complete. So an error halfway saves nothing.

**Why not one global session?** FastAPI runs normal `def` routes in several threads. With a shared session, one request could commit another's half-finished work, and one failed query would break the session for everybody.

**In a test,** `app.dependency_overrides[get_db]` replaces the database with a temporary one. The routes don't change.

**JavaScript comparison:** `try { await handler(db) } finally { await db.release() }`. In Python, `yield` lets you write that once, outside the route.

**Interview Q:** *Why does `get_db` use `yield` instead of `return`?*

The code after `yield` runs when the route is finished, so the session is always closed, even after an error. With `return`, nobody would close it, and the connection pool would run empty.

---

### 3. Table model or schema: `table=True` doesn't validate

SQLModel classes look like Pydantic models, so it's tempting to use one class for everything. But a class with `table=True` **skips validation** when you create an object:

```python
MedicalSupply(name=123, country="Mars")      # no error!
```

`name` is a number, `country` is wrong, and three required fields are missing. The error appears only at `commit()`, from the database: `NotNullViolation: null value in column "sku"`. And with all fields filled in, a supply from `"Mars"` was **saved**: for the database, it's just text.

So the project has two kinds of classes:

| | Table model (`models.py`) | Schema (`schemas.py`) |
|---|---|---|
| Example | `SupplyConsumption` | `SupplyConsumptionCreate`, `SupplyConsumptionRead` |
| Describes | How data is stored | What the API accepts and returns |
| Validates | No | Yes |
| Has `current_stock` | Never | Only in `MedicalSupplyRead` |
| Has `user_uuid` | Yes | Only in the output |

```python
class OrderCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")

    supply_id: int
    quantity: int = Field(gt=0)
    clinic_id: int = Field(ge=1, le=12)


class SupplyConsumptionCreate(OrderCreate):
    consumption_type: Literal["clinical_use", "expiry_waste"]
```

I sent wrong values to the route:

| Body contains | Answer |
|---|---|
| `quantity: 0` or `-5` | 422 |
| `clinic_id: 13` | 422 |
| `consumption_type: "lost"` | 422 |
| `user_uuid: "x"` (pretending to be someone else) | 422, because of `extra="forbid"` |

**Don't return the table object where the schema needs more.** `current_stock` isn't in the table. Returning a `MedicalSupply` with `response_model=MedicalSupplyRead` gave a **500**. Build the answer yourself:

```python
return MedicalSupplyRead(**supply.model_dump(), current_stock=get_stock(db, supply.id))
```

**Interview Q:** *SQLModel combines Pydantic and SQLAlchemy. Why still write separate schemas?*

Table models don't validate when they're created, and the table and the API need different fields: the client must not send `id` or `user_uuid`, and the answer has a calculated `current_stock`. Separate classes also let me change the table without breaking the API.

---

### 4. `POST /inventory/orders/outbound`: check everything, then save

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

From the verified token, through `get_current_user`. If the client could send it, anyone could record a movement in another person's name. The input schema doesn't have the field and refuses extra ones.

---

### 5. One list from two tables

`GET /inventory/orders` shows deliveries and consumptions together, but they're in two tables with different fields. The output schema covers both:

```python
class OrderRead(BaseModel):
    order_type: Literal["inbound", "outbound"]
    id: int
    supply: SupplySummary                  # id, name, sku, category, unit, country
    quantity: int
    clinic_id: int
    vendor_name: str | None = None         # only for inbound
    consumption_type: str | None = None    # only for outbound
    created_at: datetime
    user_uuid: str
```

- **`order_type` is necessary.** Each table counts its own ids, so there can be a delivery 1 **and** a consumption 1. Only the type and the id together are unique. In React, the key must be `` `${order.order_type}-${order.id}` ``.
- **Two queries, always.** One joins deliveries with their supplies, the other consumptions with theirs. Python puts the two lists together and sorts them by `created_at`.
- **The stricter way** is two schemas, one per type, with `order_type` as the **discriminator**. The client then knows that an inbound order always has a `vendor_name`. In TypeScript, this is a discriminated union.

**Why two tables and not one `movements` table with a type?**

| | Two tables | One table with `type` |
|---|---|---|
| Fields that fit only one type | Always filled in | Often `NULL` |
| Stock | Two sums | One sum, with plus and minus |
| List of everything, with pages | Harder: two sources to combine | Easy |

Here the briefing asks for two tables. For a new design, one table is also a good choice, and paging is the main reason.

**Interview Q:** *You combine two tables in one list. How would you add pages?*

Not in Python, because it would load everything first. I'd use `UNION ALL` in SQL with `ORDER BY created_at` and a limit, or store all movements in one table.

**Interview Q:** *Two records in your list have the same id. Is that a bug?*

Not here. The ids come from two tables. The list needs a type field, and the client must use both together as the key.
