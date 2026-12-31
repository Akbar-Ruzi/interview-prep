# Database Interview Notes: Inventory Management (PostgreSQL)

> **Source:** project, HealthCore "Inventory Management with ORM & Dual Database" (4Geeks Academy, Milestone 5, started December 2026).
> **Stack:** PostgreSQL (hosted by Supabase), SQLModel, SQLAlchemy 2.1, Python.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Securing the API* notes, which cover foreign keys, `UNIQUE`, `ON DELETE CASCADE`, writes without a transaction, UUIDs and using two databases; the *StackMeet* MongoDB notes, which cover indexes, atomic updates vs transactions and why a unique index beats "check, then insert"; and the *Storing Data in Light Databases* course notes, which cover seeders vs migrations.
> The engine and `get_db` are written in `services/api/core/database.py`. The three tables are written in `services/api/inventory/inventory_models.py`. The queries are written in `inventory_repository.py`, and the stock calculation and every `commit()` in `inventory_service.py`. I ran them all in a small test version on PostgreSQL 16, with SQLModel 0.0.52 and temporary data. Every output shown comes from that test.

## Contents

**From Python classes to tables**

1. What is an ORM? One class, one table
2. SQLAlchemy, SQLModel and Pydantic: who does what?
3. Engine, connection and session
4. `select` builds, `exec` runs, `all` collects
5. `session.get()`: one row by its primary key, and the session's memory
6. `add`, `flush`, `commit`, `refresh`: what happens at each step
7. All or nothing: two inserts in one transaction, and what a failed one leaves behind
8. `order_by`: without it, the order isn't promised
9. `join`: which rows belong together

**Columns, keys and rules**

10. `None` in Python, `NULL` in the database: where does the id come from?
11. `unique=True` and `index=True`: does `sku` need both?
12. A foreign key is a reference that the database checks
13. `created_at`: a time needs its time zone
14. `CHECK`: the database refuses bad values too
15. `create_all` only creates missing tables

**Calculating stock**

16. Calculate the stock, don't store it
17. `GROUP BY`: one total per supply, with an optional filter
18. Two traps with `SUM`: no rows, and joined rows
19. The N+1 query problem

**Several users at once**

20. Two people take the last units: a transaction isn't enough
21. `refresh(supply, with_for_update=True)`: what the lock stops, and when it ends

**Connecting to a hosted database**

22. What is Supabase, and who does what?
23. The connection string, the driver and the pooler
24. The engine connects late, and `pool_pre_ping` replaces dead connections
25. Supabase's second door: the Data API

---

## From Python classes to tables

### 1. What is an ORM? One class, one table

An **ORM** (object-relational mapper) connects classes to database tables. You work with objects, and the ORM writes the SQL.

| Python | Database |
|---|---|
| Class | Table |
| Object | Row |
| Attribute | Column |

**SQLModel** is built on two libraries: SQLAlchemy, which does the ORM work, and Pydantic, which describes the data.

```python
class MedicalSupply(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    name: str
    sku: str = Field(unique=True, index=True)
    category: str
    unit: str
    country: str


class SupplyDelivery(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    supply_id: int = Field(foreign_key="medicalsupply.id", index=True)
    quantity: int
    vendor_name: str
    clinic_id: int
    created_at: datetime = Field(default_factory=_utc_now, sa_type=DateTime(timezone=True))
    user_uuid: str
```

`SupplyConsumption` looks the same, with `consumption_type` instead of `vendor_name`.

```mermaid
erDiagram
    MedicalSupply ||--o{ SupplyDelivery : "supply_id"
    MedicalSupply ||--o{ SupplyConsumption : "supply_id"
    MedicalSupply {
        int id PK
        string name
        string sku UK
        string category
        string unit
        string country
    }
    SupplyDelivery {
        int id PK
        int supply_id FK
        int quantity
        string vendor_name
        int clinic_id
        datetime created_at
        string user_uuid
    }
    SupplyConsumption {
        int id PK
        int supply_id FK
        int quantity
        string consumption_type
        int clinic_id
        datetime created_at
        string user_uuid
    }
```

One supply has many deliveries and many consumptions: two **one-to-many** relationships.

**Reading the diagram:** PK is the primary key, FK a foreign key, UK a unique key. The two short lines (`||`) mean "exactly one". The circle with the crow's foot (`o{`) means "zero or many".

- **`table=True`** makes a real table. Without it, the class is only a data model.
- **`foreign_key="medicalsupply.id"`** uses the **table** name, which is the class name in lowercase.
- **`id` is `None` until it's saved,** because the database chooses the number. In my test it was `None` before `commit()` and `1` after.
- **`clinic_id` is not a foreign key.** There's no clinics table, so the API checks that it's between 1 and 12.
- **`user_uuid` is not a foreign key either.** The users are in another database.

Adding a delivery for supply 999 fails, even if the Python code forgot to check:

```text
ForeignKeyViolation: insert or update on table "supplydelivery" violates foreign key constraint
DETAIL:  Key (supply_id)=(999) is not present in table "medicalsupply".
```

**TypeScript comparison:** Prisma or Drizzle. A Mongoose model is similar, but for documents instead of tables.

**Interview Q:** *What is an ORM, and what are its disadvantages?*

It maps classes to tables, so I write Python instead of most SQL, with types and protection from SQL injection, because values are sent as parameters. The downsides: it can hide slow queries, such as N+1, and complex reports are often clearer in SQL. I still need to know SQL and look at the queries it makes.

---

### 2. SQLAlchemy, SQLModel and Pydantic: who does what?

**SQLAlchemy** is the library that talks to relational databases, such as PostgreSQL, MySQL or SQLite. It writes the SQL, turns rows into objects, and manages connections and transactions. **SQLModel** is a thin layer on top of it:

```mermaid
flowchart TD
    A["SQLModel"] --> B["SQLAlchemy"]
    A --> C["Pydantic"]
    B --> D["Database interaction and ORM"]
    C --> E["Data validation and serialization"]
```

`from sqlmodel import Session, create_engine` looks like SQLModel, but the work is done by SQLAlchemy. That's why errors and most documentation pages say "sqlalchemy".

**The whole way of a request:**

```mermaid
flowchart TD
    A["Frontend — Next.js"] -->|HTTP Request| B["FastAPI Router"]
    B --> C["Inventory Service"]
    C --> D["SQLModel Session and Models"]
    D --> E["SQLAlchemy ORM and Engine"]
    E --> F["psycopg2 Driver"]
    F --> G[("Supabase PostgreSQL")]
```

On the way back, SQLAlchemy turns the row into an object, and FastAPI turns the object into JSON.

**The four operations with a session:**

| Operation | Python | SQL |
|---|---|---|
| Create | `session.add(supply)` | `INSERT` |
| Read | `session.get(MedicalSupply, 1)` | `SELECT` |
| Update | `supply.name = "New Mask"` | `UPDATE` |
| Delete | `session.delete(supply)` | `DELETE` |

**There is no `update()` call.** The session watches the objects that it loaded and notices the change. This is called **change tracking**. I changed only the name and logged the SQL: nothing was sent until `commit()`, and then only the changed column:

```sql
UPDATE medicalsupply SET name=... WHERE medicalsupply.id = ...
```

**`commit()` isn't the only moment that sends changes.** A query also sends the waiting ones first, so that it sees them. This is called **autoflush**. They're still not saved for good.

| JavaScript / TypeScript | Python |
|---|---|
| Next.js API routes, Express | FastAPI |
| Zod | Pydantic |
| Prisma, TypeORM | SQLAlchemy ORM |
| Prisma together with Zod | Roughly SQLModel |
| `pg` (node-postgres) | psycopg2 |

TypeORM is similar too, but there you call `save()`. In Mongoose, you change the document and call `doc.save()`.

**Interview Q:** *What's the difference between SQLAlchemy and SQLModel?*

SQLAlchemy is the ORM: it makes the SQL and manages connections and transactions. SQLModel sits on top and adds Pydantic, so one class syntax works for tables and for API data. When I use SQLModel, SQLAlchemy still does the database work.

**Interview Q:** *How do you update a row with SQLAlchemy?*

I load the object, change its attribute and commit. The session tracks the change and sends an `UPDATE` with only the changed columns.

---

### 3. Engine, connection and session

| | What it is | How many |
|---|---|---|
| **Engine** | Knows the address of the database and keeps open connections | One for the whole app |
| **Connection** | One open line to the database | A few, kept in a **pool** |
| **Session** | A workspace for one piece of work: it tracks objects and runs one transaction at a time | One per request |

```python
engine = create_engine(_database_url(), pool_pre_ping=True)   # once, when the app starts

with Session(engine) as db:               # one session
    supply = MedicalSupply(name="Nitrile gloves", sku="HCR-PPE-001", ...)
    db.add(supply)                        # planned, not saved yet
    db.commit()                           # sends the INSERT and saves it
    db.refresh(supply)                    # reads the row again, now with its id
```

| Call | What it does |
|---|---|
| `db.add(x)` | Marks the object to be saved |
| `db.flush()` | Sends the SQL, but the transaction stays open: others can't see it yet |
| `db.commit()` | Saves everything for good |
| `db.rollback()` | Cancels everything since the last commit |
| `db.refresh(x)` | Loads the current values from the database |

**Forgetting `commit()` gives no error.** In my test, a route added a delivery of 1000 and called only `flush()`. Inside the route, the stock was right. In the next request, the delivery was gone, because closing the session cancels what wasn't committed.

**One engine, multiple sessions.** Each request has its own session. They all share the engine and its pool:

```mermaid
flowchart TD
    A["FastAPI Application"]
    A --> R1["Request 1"] --> S1["Session 1"]
    A --> R2["Request 2"] --> S2["Session 2"]
    A --> R3["Request 3"] --> S3["Session 3"]
    S1 --> E["Shared Engine"]
    S2 --> E
    S3 --> E
    E --> P["Connection Pool"]
    P --> D[("Supabase PostgreSQL")]
```

**A session is not a connection.** It borrows one from the pool for its first query and gives it back after `commit()` or when it closes. I counted the borrowed connections: 0 after opening the session, 1 after the first query, 0 after `commit()`.

**HTTP ends at FastAPI.** The session doesn't send HTTP requests to the database. The driver talks to PostgreSQL in the database's own protocol:

```mermaid
flowchart TD
    A["Frontend / Client"] -->|HTTP Request| B["FastAPI"]
    B --> C["Database Session"]
    C --> D["Engine"]
    D --> E["Database Driver - psycopg2"]
    E -->|SQL over PostgreSQL protocol| F["Supabase PostgreSQL"]
```

(Supabase also has a second way in that does use HTTP, the Data API. This project's code doesn't use it.)

**Why a pool?** Opening a connection is slow. I ran 20 small queries: about 1.4 ms with a pool and 28 ms with a new connection each time. That was on my own laptop. Over a network the difference is much larger. By default, SQLAlchemy keeps 5 connections and can open 10 more.

**Interview Q:** *Why one engine but many sessions?*

The engine holds the connection pool, so all requests should share it. A session holds the unsaved changes and the transaction of one task. If two requests shared a session, one could commit or cancel the other's work.

**Interview Q:** *What's the difference between `flush` and `commit`?*

`flush` sends the SQL inside the open transaction, for example to get a new id. It can still be cancelled. `commit` ends the transaction and makes the changes permanent and visible to others.

---

### 4. `select` builds, `exec` runs, `all` collects

```python
statement = select(MedicalSupply)        # 1. builds the query, nothing is sent
result = session.exec(statement)         # 2. sends the SQL to PostgreSQL
supplies = result.all()                  # 3. collects the rows as a list of objects
```

I counted the queries: 0 after `select`, 1 after `exec`. Printing the statement shows its SQL:

```text
SELECT medicalsupply.id, medicalsupply.name, medicalsupply.sku FROM medicalsupply
```

(My test model had only these three columns.)

What happens inside `session.exec`:

```mermaid
flowchart TD
    A["get_inventory()"] --> B["Session<br/>session.exec(select(Product))"]
    B --> C["Engine<br/>Acquire connection"]
    C --> D["Supabase<br/>Execute SQL through driver"]
```

(`Product` is the general name from the explanation. In this project, the model is `MedicalSupply`.)

**How to take the result:**

| Call | Gives | No row | Several rows |
|---|---|---|---|
| `.all()` | A list | `[]` | All of them |
| `.first()` | One object | `None` | The first one |
| `.one()` | One object | `NoResultFound` error | `MultipleResultsFound` error |
| `.one_or_none()` | One object | `None` | `MultipleResultsFound` error |
| `session.get(MedicalSupply, 1)` | The row with this primary key | `None` | Not possible |

**A result can be read only once.** A second `.all()` on the same result gave `[]`.

**Mongoose comparison:** `Product.find()` also only builds a query, and `await` sends it. `.first()` is like `findOne()`, and `session.get()` is like `findById()`.

**Interview Q:** *When does `select(MedicalSupply)` reach the database?*

Not by itself. `select` only describes the query, so I can add filters or a limit first. `session.exec()` sends it, and `.all()` turns the rows into a list of objects.

**Interview Q:** *`.first()` or `.one()`?*

`.first()` when the row may be missing, for example to return a 404. `.one()` when there must be exactly one row, such as a sum, because any other number is a bug and should raise an error.

---

### 5. `session.get()`: one row by its primary key, and the session's memory

```python
# inventory_repository.py
def get_supply(session: Session, supply_id: int) -> MedicalSupply | None:
    """One supply, or None if the id does not exist."""
    return session.get(MedicalSupply, supply_id)
```

Read it as `session.get(which table, which primary key)`. If the row exists, you get an object. If not, you get `None`, with no error. The route turns `None` into a 404.

**How does it know which column to search?** From the model: `id` has `primary_key=True`. The SQL that I logged ends with:

```sql
WHERE medicalsupply.id = 3
```

**Only the primary key works.** `sku` is unique, but it isn't the primary key. `session.get(MedicalSupply, "HCR-PPE-001")` would search for it in `id`, and PostgreSQL refuses: `invalid input syntax for type integer`. For any other column, use `select`:

```python
session.exec(select(MedicalSupply).where(MedicalSupply.sku == "HCR-PPE-001")).first()
```

**The session remembers what it loaded.** This memory is called the **identity map**: one object for each row, inside one session. So `get` looks there first:

```mermaid
flowchart TD
    A["session.get(MedicalSupply, 3)"] --> B{"Is this row already in the session?"}
    B -->|Yes| C["Return the same object, no query"]
    B -->|No| D["SELECT ... WHERE id = 3"]
    D --> E{"Row found?"}
    E -->|Yes| F["Create the object and remember it"]
    E -->|No| G["Return None"]
```

I counted the queries:

| Call, in one session | Queries | Result |
|---|---|---|
| `get(MedicalSupply, 3)` | 1 | The object |
| The same call again | **0** | The **same** object (`a is b` is `True`) |
| `select(...)` for id 3 | 1 | Also the same object |
| `get(MedicalSupply, 100)`, twice | 1 each time | `None`: a missing row isn't remembered |
| `get(MedicalSupply, 3)` after `commit()` | 1 | Loaded again |

**The trap: the remembered object can be old.** I loaded a supply, then changed its name in a second session. The first session still showed the old name, even after a new `select`. It saw the new name after `commit()`, or with `session.get(MedicalSupply, 3, populate_existing=True)`. With one short session per request, this is rarely a problem.

**Not the same as `dict.get()`.** `stock.get(3, 0)` reads from a Python dictionary, and its second value is the default. In `session.get(MedicalSupply, 3)`, the second value is the key.

**JavaScript comparison:** the result is like `supplies.find((s) => s.id === 3)`, with `None` in place of `undefined`. But `find` goes through an array in memory, while PostgreSQL uses the index of the primary key. In Prisma, it's `findUnique({ where: { id: 3 } })`.

**Interview Q:** *`session.get()` or `select().where()`?*

`get` for one row by its primary key: it's shorter, and it skips the query if the session already has the row. `select` for every other column, several rows, joins or sorting.

**Interview Q:** *What is the identity map?*

The session's memory of the objects it has loaded, by table and primary key. Loading the same row twice gives the same object, so there are never two different versions of one row in a session.

---

### 6. `add`, `flush`, `commit`, `refresh`: what happens at each step

```python
# The steps in one function. In the project, add and flush are in
# inventory_repository.py, commit and refresh in inventory_service.py.
def create_supply(session: Session, data: MedicalSupplyCreate) -> MedicalSupply:
    supply = MedicalSupply(**data.model_dump(mode="json"))
    session.add(supply)
    session.flush()
    session.commit()
    session.refresh(supply)
    return supply
```

**In short:** `add` prepares the change, `flush` sends it, `commit` makes it permanent, `refresh` reads it back.

I logged the SQL of each step:

| Step | SQL sent | `supply.id` | Can others see the row? |
|---|---|---|---|
| `session.add(supply)` | None | `None` | No |
| `session.flush()` | `INSERT` | 1 | No |
| `session.commit()` | `COMMIT` | 1 | **Yes** |
| `session.refresh(supply)` | `SELECT` | 1 | Yes |

```mermaid
flowchart TD
    A["session.add<br/>the object waits in the session"] --> B["session.flush<br/>INSERT, PostgreSQL makes the id"]
    B --> C{"Everything OK?"}
    C -->|Yes| D["session.commit<br/>permanent, others can see it"]
    C -->|No| E["session.rollback<br/>the row is gone"]
    D --> F["session.refresh<br/>SELECT, the object is filled again"]
```

**Is `flush()` needed before `commit()`?** Not for saving: `commit()` does it first, by itself. With only `add` and `commit`, the log showed `INSERT` and then `COMMIT`.

**When do I call `flush()` myself?** In two cases. In the project, the repository calls it, so that the `INSERT` and its errors happen there, while the service decides about the commit. And I need it when I use the new id **before** the commit. General example: a supply and its first delivery, both or neither:

```python
session.add(supply)
session.flush()                       # now supply.id exists

delivery = SupplyDelivery(supply_id=supply.id, quantity=100, ...)
session.add(delivery)
session.commit()                      # saves both together
```

| What I tried | Result |
|---|---|
| Both correct | Both saved |
| The delivery is wrong (no vendor) | Error, and the supply **isn't** saved either |
| Without `flush()` | `supply.id` is still `None`: `null value in column "supply_id"` |
| A `commit()` in place of `flush()` | The supply stays, although the delivery fails |

`flush()` also shows database errors early: a duplicate `sku` failed at `flush()`, before any commit.

**Why `refresh()`, if the id is already there after `flush()`?** Because `commit()` empties the object. SQLAlchemy marks all values as **expired**: another request may have changed the row since. The values come back in one of two ways:

| After `commit()`, without `refresh()` | Result |
|---|---|
| `supply.name` | Works: SQLAlchemy quietly sends a `SELECT` first |
| `supply.model_dump()` | **`{}`**: an empty dictionary, with no error |
| `supply.name` after the session is closed | `DetachedInstanceError` |

The second line is the reason in this project. The route builds its answer with `MedicalSupplyRead(**supply.model_dump(), current_stock=0)`. Without `refresh()`, all fields would be missing. So `refresh()` isn't there to get the id. It fills the whole object again.

(`Session(engine, expire_on_commit=False)` switches the emptying off. Then `model_dump()` worked without `refresh()`, but the values can be old.)

**The four states of an object:**

| State | Meaning |
|---|---|
| Transient | A normal Python object; the session doesn't know it |
| Pending | After `add`: waiting for the `INSERT` |
| Persistent | After `flush`: it has a row in the database |
| Detached | The session is closed; the object is alone again |

**Prisma comparison:** `prisma.medicalSupply.create()` does insert, commit and reading back in one call. For two rows, you use `$transaction`.

**Interview Q:** *When do you call `flush()` yourself?*

When I need a value that the database makes, usually the id, and the transaction must stay open. For example, I create a parent and its child together, so that both are saved or neither.

**Interview Q:** *Why call `refresh()` after `commit()`?*

After a commit, SQLAlchemy marks the object's values as expired. `refresh` loads them again with one `SELECT`. That matters when I turn the object into a dictionary or use it after the session is closed.

---

### 7. All or nothing: two inserts in one transaction, and what a failed one leaves behind

A new supply and its first delivery belong together: both are saved, or neither. This rule is **atomicity**, the A in **ACID**:

| Letter | Promise |
|---|---|
| **A**tomicity | All writes of a transaction are saved, or none |
| **C**onsistency | The rules of the database (keys, `UNIQUE`, `CHECK`) are true after it |
| **I**solation | Transactions at the same time disturb each other only as much as the isolation level allows |
| **D**urability | After the commit, the data survives a crash |

```python
# General example with the project's repository functions
def create_supply_with_delivery(session, supply, quantity):
    try:
        inventory_repository.insert_supply(session, supply)        # flush: supply.id exists now
        delivery = SupplyDelivery(supply_id=supply.id, quantity=quantity, ...)
        inventory_repository.insert_delivery(session, delivery)
        session.commit()                                           # one commit for both
    except Exception:
        session.rollback()
        raise                                                      # don't hide the error
```

```mermaid
flowchart TD
    A["Insert supply"] --> B["Flush and obtain supply ID"]
    B --> C["Insert delivery"]
    C --> D["Flush delivery"]
    D --> E{"Both successful?"}
    E -->|Yes| F["Commit both operations"]
    E -->|No| G["Rollback both operations"]
    A -->|Error| G
    B -->|Error| G
    C -->|Error| G
    D -->|Error| G
```

(The top of this diagram was cut off in my source. There was one more box before "Insert supply".) In the code, the question "Both successful?" isn't an `if`. An error jumps straight to `except`.

I tried it with a delivery for a supply that doesn't exist. The first insert had worked and had id 3. After the error, **neither** row was in the database.

**What if nobody calls `rollback()`?** Two cases:

| After a failed `flush()` | Result |
|---|---|
| The session is closed, for example at the end of `with Session(engine)` | It's rolled back by itself |
| The **same session** is used again | `PendingRollbackError`, even for a simple `SELECT` |

That's why `create_supply` calls `session.rollback()` before it raises `DuplicateSkuError`: the session is usable again.

**An id is never given back.** The failed insert had taken id 3, and a duplicate `sku` had taken id 4. The next supply got **5**. So gaps in the ids are normal, and `max(id)` isn't the number of rows.

**Keep the first part, although the second fails?** A **savepoint** undoes only a part of the transaction:

```python
# General example
insert_supply(session, first)
try:
    with session.begin_nested():          # SAVEPOINT
        insert_supply(session, second)    # duplicate sku
except IntegrityError:
    pass                                  # only the second one is undone
session.commit()                          # the first one is saved
```

**Interview Q:** *`flush()` already inserts the row and gives me the id. Why do I still need `commit()`?*

After `flush()`, the row exists only inside my open transaction. Other connections can't see it, and it disappears if the session closes. `commit()` makes it permanent and visible to everybody.

**Interview Q:** *What does ACID mean?*

Atomicity: all or nothing. Consistency: the database's rules are always kept. Isolation: transactions at the same time don't disturb each other, up to the chosen level. Durability: what is committed survives a crash.

---

### 8. `order_by`: without it, the order isn't promised

```python
# inventory_repository.py
query = select(MedicalSupply)
query = query.order_by(MedicalSupply.id)
```

| Code | SQL |
|---|---|
| `.order_by(MedicalSupply.id)` | `ORDER BY id`: 1, 2, 3 |
| `.order_by(MedicalSupply.id.desc())` | `ORDER BY id DESC`: 3, 2, 1 |
| `.order_by(MedicalSupply.category, MedicalSupply.name)` | By category, then by name inside each category |

**Without `order_by`, it often looks right, until a row changes.** I had the supplies 1, 2, 5 and 7, and changed the name of supply 1. The same `select` then returned **2, 5, 7, 1**. PostgreSQL writes a new version of a changed row, often in another place, and reads the rows as they lie there. A test with fresh data doesn't show this mistake.

**`order_by` returns a new query,** like `where`. Without `query =`, the sorting was missing, with no error.

**Is the lowest id the oldest?** Almost always, because ids are counted up. But an id is taken at the `INSERT`, not at the commit, so two requests at the same moment can be saved in the other order. If the time matters, sort by `created_at` and then by `id`. `MedicalSupply` has no `created_at`, so there the id is the best choice.

**JavaScript comparison:** `array.sort()` changes the array itself. `order_by` changes nothing, and the database does the sorting.

**Interview Q:** *Your list has the right order without `ORDER BY`. Why add it?*

SQL promises no order without it. An update, an index or a parallel scan can change the order at any time. With pages (`LIMIT` and `OFFSET`), rows could then appear twice or be missing. I sort by a unique column, or add the id at the end.

---

### 9. `join`: which rows belong together

An order stores only `supply_id`. To show the supply's name, the query needs both tables:

```python
# inventory_repository.py
query = select(order_table, MedicalSupply).join(
    MedicalSupply, order_table.supply_id == MedicalSupply.id
)
```

`order_table` is a parameter. The service calls the function twice, once with `SupplyDelivery` and once with `SupplyConsumption`. For deliveries, the SQL ends with:

```sql
FROM supplydelivery JOIN medicalsupply ON supplydelivery.supply_id = medicalsupply.id
```

```mermaid
flowchart LR
    subgraph D["SupplyDelivery"]
        direction TB
        D1["quantity = 100"] ~~~ D2["id = 1"] ~~~ D3["supply_id = 1"]
    end
    subgraph M["MedicalSupply"]
        direction TB
        M1["id = 1"] ~~~ M2["name = Medical Gloves"] ~~~ M3["sku = GLV-001"]
    end
    D3 -->|Matches| M1
```

**Why is `MedicalSupply` written twice?** The two places answer different questions:

| Part | Question |
|---|---|
| `select(order_table, MedicalSupply)` | **What** do I want back? |
| `.join(MedicalSupply, ...)` | **How** is this table connected? |

They really are independent. I tried it with 3 deliveries and 3 supplies:

| Query | Result |
|---|---|
| Both, as in the project | 3 rows: each delivery with its supply |
| `select(SupplyDelivery, MedicalSupply)`, no `join` | **9 rows**: every delivery with every supply |
| `select(SupplyDelivery).join(MedicalSupply)` | 3 deliveries, without the supply |

- **The second row is a cartesian product.** SQLAlchemy only gives a warning, so watch for it in the log.
- **The third is useful too:** with `.where(MedicalSupply.name == "Gloves")`, it finds the deliveries of gloves without loading the supplies.

**Can the condition be left out?** Yes: `.join(MedicalSupply)` gave the same rows, because SQLAlchemy finds the foreign key. Writing it is clearer, and necessary when there's no foreign key or more than one between the tables. **A wrong condition gives no error:** with `SupplyDelivery.id == MedicalSupply.id`, I also got 3 rows, but with the wrong supplies.

**What comes back?** A list of rows with two objects each. The loop unpacks them:

```python
for delivery, supply in deliveries:
    print(delivery.quantity, supply.name)
```

In TypeScript: `for (const [delivery, supply] of deliveries)`. A row isn't a delivery, so `row.quantity` fails with an `AttributeError`. Two orders of gloves share **one** `MedicalSupply` object in Python.

**Inner or outer?** `.join()` is an `INNER JOIN`: rows without a partner are left out. Here nothing is lost, because the foreign key makes sure that every order has a supply. The other way round, it matters: from the supplies to their deliveries, a supply without a delivery disappears. `isouter=True` makes it a `LEFT OUTER JOIN` and keeps it, with `None` as the delivery.

**A join changes nothing in the database.** It only combines rows for this one result.

**Interview Q:** *Why do you need `join()`, if both tables are already in `select()`?*

`select` says what I want back, and `join` says which rows belong together. Without the join condition, the database combines every row of one table with every row of the other.

**Interview Q:** *Your query returns far too many rows, each order with every product. What's wrong?*

The join condition is missing, so it's a cartesian product: 1,000 orders and 100 products give 100,000 rows. I add the `join` with the foreign key condition.

---

## Columns, keys and rules

### 10. `None` in Python, `NULL` in the database: where does the id come from?

```python
id: int | None = Field(default=None, primary_key=True)
```

A **primary key** identifies each row. It must be unique and can't be `NULL`. So why does the code allow `None`? Because these are two different places:

| | `None` | `NULL` |
|---|---|---|
| Where | A Python object in memory | A row in the database |
| Meaning here | "No id **yet**" | "No value" |
| Allowed for the id | Yes, before saving | Never |

```mermaid
flowchart TD
    A["Create MedicalSupply object<br/>id = None"] --> B["session.add(supply)<br/>id = None"]
    B --> C["session.commit()"]
    C --> D["SQLAlchemy executes INSERT<br/>without specifying id"]
    D --> E["PostgreSQL generates id = 1"]
    E --> F["PostgreSQL stores the record<br/>and returns id = 1"]
    F --> G["session.refresh(supply)"]
    G --> H["Python object<br/>id = 1"]
```

SQLAlchemy leaves the id out of the `INSERT` and asks for the new one:

```sql
INSERT INTO medicalsupply (name, sku, category, unit, country)
VALUES (...) RETURNING medicalsupply.id
```

**`refresh` is not what brings the id.** The diagram can look that way. The id comes back with the `INSERT`: after `flush()` alone, it was already there. After `commit()`, I could also read it without `refresh`, but SQLAlchemy then ran one more `SELECT` by itself, because a commit marks the object as outdated. `refresh` makes this reload visible in the code.

**Several objects with `id=None` are fine.** They're only Python objects. I saved three together, and they got the ids 3, 4 and 5.

**What PostgreSQL does with the id:**

| `INSERT` | Result |
|---|---|
| Without `id` | The database makes one |
| `id = DEFAULT` | The database makes one |
| `id = NULL` | `null value in column "id" ... violates not-null constraint` |
| An id that exists | `duplicate key value violates unique constraint` |

**The numbers come from a counter** (a **sequence**; the column type is `SERIAL`). Two surprises:

- **Gaps are normal.** I saved a supply and cancelled it. The next one got id 2, not 1, because the counter doesn't go back. Never use the id to count rows.
- **Don't write ids by hand,** for example in a seed script. I inserted id 7 myself. The next normal insert also got 7 and failed, because the counter didn't know about it.

**Why not `id: int`?** Then the type would promise a number that a new object doesn't have.

**TypeScript comparison:** `id: number | null` for a new object, or two types: one for creating without `id`, and one for reading with it. The API schemas do the second.

**Interview Q:** *A primary key can't be null. Why is `id` typed as `int | None`?*

`None` describes the Python object before it's saved. SQLAlchemy leaves the id out of the `INSERT`, PostgreSQL makes one and returns it. A stored row always has an id.

**Interview Q:** *Your ids go 1, 2, 5. Was data deleted?*

Not necessarily. The counter also moves when an insert is cancelled or fails. Ids are unique, but not without gaps.

---

### 11. `unique=True` and `index=True`: does `sku` need both?

```python
sku: str = Field(unique=True, index=True)
```

A **SKU** (stock keeping unit) is the product code that people use, such as `HCR-PPE-001`.

| | `id` | `sku` |
|---|---|---|
| Made by | The database | The company's rules |
| Used for | Relationships between tables | People, search, labels |
| Can it change? | No | Perhaps, if the company changes its codes |
| Name in database design | **Surrogate key** | **Natural key** |

Deliveries point to the `id`. So a changed SKU is changed in one row, not in every delivery.

**What the two options do:**

- **`unique=True`** is a **rule**: no two rows with the same value.
- **`index=True`** is for **speed**: a sorted structure, like the index at the back of a book, so the database doesn't read every row.

**`unique=True` alone is enough for speed too.** PostgreSQL checks uniqueness with an index, so it always creates one. I looked at what is really created:

| Written | Created in PostgreSQL |
|---|---|
| `unique=True` | A unique constraint, with its own index |
| `unique=True, index=True` | **One** unique index: `CREATE UNIQUE INDEX ix_medicalsupply_sku` |
| `index=True` | A normal index, duplicates allowed |

So `index=True` is not needed here, but it does no harm: there's no second index.

**What is indexed automatically?**

| Column | Index |
|---|---|
| Primary key | Yes |
| Unique column | Yes |
| **Foreign key** | **No** in PostgreSQL |

That's why `supply_id` has `index=True`: every stock calculation searches by it. I measured it on my laptop:

| Query | With index | Without index |
|---|---|---|
| One SKU in 300,000 supplies | 0.003 ms | 5 ms |
| Sum for one supply in 500,000 deliveries | 0.03 ms | 6 ms |

**`EXPLAIN ANALYZE`** before a query shows how it runs. `Index Scan` uses the index. `Seq Scan` reads the whole table, which is normal for a small one.

**The price of an index:** more storage, and each write must update it too. So index the columns you search, join or sort by, not all of them.

**Interview Q:** *A column is unique. Do you also need an index on it?*

No. PostgreSQL creates a unique index to check the rule, and searches use it as well. With `unique=True, index=True`, SQLAlchemy makes a single unique index.

**Interview Q:** *Does PostgreSQL index foreign keys automatically?*

No, only primary keys and unique columns. I add the index to a foreign key myself when I search or join by it.

**Interview Q:** *Why have an `id` if the SKU is already unique?*

The SKU belongs to the business and can change. The `id` has no meaning, so it never needs to change, and other tables can safely point to it.

---

### 12. A foreign key is a reference that the database checks

A **foreign key** is a column that points to a primary key or a unique column of a table **in the same database**. PostgreSQL then guarantees that the row it points to exists. This guarantee is called **referential integrity**.

```mermaid
flowchart TD
    A["MedicalSupply<br/>id = 1<br/>Surgical Gloves"] --> D1["Delivery 1<br/>supply_id = 1<br/>100 boxes"]
    A --> D2["Delivery 2<br/>supply_id = 1<br/>50 boxes"]
    B["MedicalSupply<br/>id = 2<br/>Face Masks"] --> D3["Delivery 3<br/>supply_id = 2<br/>200 boxes"]
```

**It works in both directions.** A delivery for a supply that doesn't exist is refused. Deleting a supply that still has deliveries is refused too:

```text
update or delete on table "medicalsupply" violates foreign key constraint
```

This protects the history. (With `ON DELETE CASCADE`, the deliveries would be deleted too, which is wrong for an inventory.)

**`user_uuid` is a reference, but not a foreign key:**

```mermaid
flowchart TD
    A["Authenticated User"] --> B["TinyDB User<br/>id = abc-123"]
    A --> C["Supabase Delivery<br/>user_uuid = abc-123"]
    B -.->|Same identifier| C
```

| | `supply_id` | `user_uuid` |
|---|---|---|
| Points to another record | Yes | Yes |
| Same database | Yes | No: the users are in TinyDB |
| Foreign key | Yes | Not possible |
| Who checks it | PostgreSQL | The application, through the login |

If I wrote `Field(foreign_key="users.id")`, the class would still load. The error comes at `create_all`:

```text
NoReferencedTableError: ... could not find table 'users'
```

**What the application can't guarantee:** if a user is later deleted from TinyDB, their `user_uuid` stays in the deliveries and points to nobody. For an audit trail, it's better to deactivate a user than to delete them.

**A foreign key can point to its own table.** General example: `manager_id` in an employees table points to the `id` of another employee. This is a **self-referencing** foreign key.

**MongoDB comparison:** `ref: 'User'` in Mongoose is only a reference. It helps `populate()`, but MongoDB doesn't check that the user exists.

**Interview Q:** *Is every reference a foreign key?*

No. A reference only stores the id of another record. A foreign key is a rule in the database that checks it. Between two databases only a reference is possible, so the application must keep it correct.

**Interview Q:** *What happens when you delete a row that others point to?*

By default, PostgreSQL refuses. I can choose something else with `ON DELETE`: `CASCADE` deletes the others too, and `SET NULL` empties their reference.

---

### 13. `created_at`: a time needs its time zone

```python
created_at: datetime = Field(default_factory=_utc_now, sa_type=DateTime(timezone=True))
```

Two names that look the same: **`datetime`** is Python's type for the value. **`DateTime`** is SQLAlchemy's type for the column. `sa_type` ("SQLAlchemy type") chooses the column type yourself, instead of the automatic one.

`DateTime(timezone=True)` becomes **`TIMESTAMP WITH TIME ZONE`** in PostgreSQL, also called `TIMESTAMPTZ`.

**What goes wrong without it?** I saved the same moment, 18:30 UTC, twice: once from a connection set to UTC, once from one set to Berlin.

| Column type | Saved from UTC | Saved from Berlin | Same moment? |
|---|---|---|---|
| `TIMESTAMP` | `18:30` | `19:30` | **Lost**: nobody knows which zone |
| `TIMESTAMPTZ` | `18:30+00` | `18:30+00` | Yes |

**The name is misleading.** `TIMESTAMPTZ` doesn't store a time zone. It stores the moment in UTC and shows it in the zone of the connection: the same row read from Berlin is `19:30+01`.

This matters here because the clinics are in two countries, the US and the UK.

**The rule:** store UTC, send UTC to the client, and convert to local time only on the screen.

**JavaScript comparison:** a `Date` is also one moment in UTC. `toISOString()` sends it, and `toLocaleString()` shows it in the user's zone.

**Interview Q:** *`TIMESTAMP` or `TIMESTAMPTZ`?*

`TIMESTAMPTZ` for things that happened, such as `created_at`. It keeps the exact moment, whatever the time zone of the server or connection. `TIMESTAMP` only keeps a clock time without saying where.

---

### 14. `CHECK`: the database refuses bad values too

`quantity: int` also accepts −5. The table model doesn't validate, so I could save a delivery with quantity −5 for clinic 99, with **no error**. The API schema will stop this. But a seed script, a second app or someone in the Supabase dashboard doesn't go through the API.

A **`CHECK` constraint** puts the rule into the table. General example, not in the project:

```python
from sqlalchemy import CheckConstraint


class SupplyDelivery(SQLModel, table=True):
    __table_args__ = (CheckConstraint("quantity > 0", name="quantity_positive"),)
    ...
```

```text
CheckViolation: new row for relation "..." violates check constraint "quantity_positive"
```

| Rule | API schema | Database |
|---|---|---|
| Quantity above 0 | `Field(gt=0)`: a clear 422 | `CHECK` |
| Field is required | A field without a default | `NOT NULL` |
| SKU only once | A check and a 409 | `UNIQUE` |
| Supply exists | A check and a 404 | Foreign key |
| Enough stock | A check and a 400 | Not with a simple `CHECK`: it sees one row, not the sum |

`name: str` in a table model already creates `NOT NULL`. `str | None` allows `NULL`.

**Both layers have a job.** The API gives a helpful message. The database protects the data from every other way in.

**Remember:** `create_all` doesn't add a new `CHECK` to a table that already exists.

**Interview Q:** *You validate in the API. Why also in the database?*

The API isn't the only way to the data: there are scripts, other services and manual changes, and code has bugs. Constraints always apply. The API validation is for good error messages, and the database is the last protection.

---

### 15. `create_all` only creates missing tables

```python
SQLModel.metadata.create_all(engine)      # in main.py, when the app starts
```

**Metadata** is data that describes other data. `SQLModel.metadata` is the list of all tables with their columns, types, keys and indexes. It exists only in Python's memory:

```python
print(list(SQLModel.metadata.tables))
# ['medicalsupply', 'supplydelivery', 'supplyconsumption']
```

`create_all` compares this list with the database and creates the tables that don't exist yet. I logged the SQL:

| Start | What it sent |
|---|---|
| First, empty database | 6 `CREATE` commands: 3 tables and 3 indexes |
| Second | No `CREATE`, only the check. The rows stay |

Two surprises:

**1. A model that wasn't imported doesn't exist for it.** A class adds itself to `SQLModel.metadata` when its file runs. I printed the known tables: `[]` before the classes, and all three after them. With no import, no table is created, and there's **no error**.

**2. It never changes an existing table.** I added a `notes` column to a model whose table existed and called `create_all` again. The column wasn't added. The first query that uses it then fails.

| | `create_all` | Migrations (Alembic) |
|---|---|---|
| New table | Yes | Yes |
| New or changed column | **No** | Yes |
| History of changes, and going back | No | Yes |
| Good for | Learning, tests, a first version | Production |

In this project, a changed model in development means: delete the inventory tables, start the app and seed again. Never do that on a shared database.

**Interview Q:** *You added a column to your model, but the API fails with "column does not exist". Why?*

`create_all` only creates missing tables and doesn't change existing ones. I need a migration, for example with Alembic, that runs `ALTER TABLE ... ADD COLUMN`.

---

## Calculating stock

### 16. Calculate the stock, don't store it

There is no `current_stock` column. The stock is **derived** from the history each time:

```text
current_stock = total delivered − total consumed
```

```python
# inventory_service.py
def get_stock_by_supply(session: Session, supply_id: int | None = None) -> dict[int, int]:
    delivered = inventory_repository.total_quantity_by_supply(session, SupplyDelivery, supply_id)
    consumed = inventory_repository.total_quantity_by_supply(session, SupplyConsumption, supply_id)
    return {
        id_: delivered.get(id_, 0) - consumed.get(id_, 0) for id_ in delivered.keys() | consumed.keys()
    }


def get_stock(session: Session, supply_id: int) -> int:
    return get_stock_by_supply(session, supply_id).get(supply_id, 0)
```

Three functions, each with one job:

```mermaid
flowchart TD
    A["get_stock"] --> B["get_stock_by_supply"] --> C["total_quantity_by_supply"]
```

| Function | Job | Example result |
|---|---|---|
| `total_quantity_by_supply` | Add up **one** table, per supply | `{1: 300, 2: 200, 3: 300}` |
| `get_stock_by_supply` | Delivered minus consumed, for all supplies or one | `{1: 250, 2: 150, 3: 300}` |
| `get_stock` | The stock of one supply, as a number | `250` |

The data behind these results:

| Supply | Delivered | Consumed | Stock |
|---|---|---|---|
| 1 | 100 + 200 | 30 + 20 | 250 |
| 2 | 150 + 50 | 50 | 150 |
| 3 | 300 | nothing | 300 |
| 4 | nothing | nothing | 0 |

**Zero has two meanings.** `get_stock` returned 0 for supply 4, which has no orders, and also for supply 999, which doesn't exist. So a route must check separately that the supply exists, and answer 404 if not.

This works like a bank account: the bank keeps every payment, and the balance is their sum. A list where rows are only added is called a **ledger**, or append-only log.

| | Stored number | Calculated from history |
|---|---|---|
| Can it be wrong? | Yes: one forgotten update and it stays wrong | No: it always matches the history |
| Who changed it, when and why? | Unknown | Every row has a user, a time and a type |
| Reading | Very fast | Slower with millions of rows |
| Fixing a mistake | Overwrite it, and the old value is lost | Add a correcting row |

**When it gets slow:** an index on `supply_id` helps first. Later, save a total from time to time (a **snapshot**) and add only the newer rows. The history stays the source of truth.

**For the whole company, not per clinic.** The totals are grouped only by `supply_id`. So clinic 2 can consume what was delivered to clinic 1. The stock of one clinic needs a second filter, on `clinic_id`, in both sums. The project leaves this out on purpose.

**A quantity must be greater than 0.** A delivery of −5 would quietly remove stock and skip the "enough stock?" check.

**React comparison:** the same rule as derived state. Don't keep `total` in `useState` when it can be calculated from `items`.

**Interview Q:** *Would you store the stock quantity or calculate it?*

I calculate it from deliveries and consumptions, so it can't disagree with the history, and I get an audit trail for free. If reading becomes too slow, I add an index and then a snapshot or a cached total that can be rebuilt from the history.

---

### 17. `GROUP BY`: one total per supply, with an optional filter

**`SUM`** adds up rows. **`GROUP BY`** first sorts the rows into groups, so you get one sum **per group**:

```python
# inventory_repository.py
def total_quantity_by_supply(
    session: Session,
    order_table: type[SupplyDelivery] | type[SupplyConsumption],
    supply_id: int | None,
) -> dict[int, int]:
    query = select(order_table.supply_id, func.sum(order_table.quantity)).group_by(
        order_table.supply_id
    )
    if supply_id is not None:
        query = query.where(order_table.supply_id == supply_id)
    return dict(session.exec(query).all())
```

`func.sum(...)` writes `SUM(...)` in the SQL. `func.count`, `func.avg`, `func.min` and `func.max` work the same way. PostgreSQL does the adding, not Python.

```mermaid
flowchart TD
    D["SupplyDelivery"] --> S1["Supply ID 1"] --> A1["100 + 200"] --> R1["300"]
    D --> S2["Supply ID 2"] --> A2["150 + 50"] --> R2["200"]
    D --> S3["Supply ID 3"] --> A3["300"] --> R3["300"]
```

Without `GROUP BY`, `SELECT SUM(quantity)` gives one number for everything: 800.

**The whole function, step by step:**

```mermaid
flowchart TD
    A["Construct SELECT query"] --> B["Add GROUP BY"]
    B --> C{"Is supply_id provided?"}
    C -->|Yes| D["Add WHERE condition"]
    C -->|No| E["Keep original query"]
    D --> F["session.exec"]
    E --> F
    F --> G[("PostgreSQL")]
    G --> H["Retrieve rows using .all"]
    H --> I["Convert rows using dict"]
    I --> J["Return dictionary"]
```

**The filter is optional.** One function covers "all supplies" and "one supply". With `supply_id=1`, this SQL was sent:

```sql
SELECT supply_id, SUM(quantity)
FROM supplydelivery
WHERE supply_id = 1
GROUP BY supply_id;
```

`WHERE` comes before `GROUP BY`, although the code calls `.where()` last. SQLAlchemy puts the parts in the right order.

**Keep the result of `.where()`.** It doesn't change the query; it returns a **new** one. I wrote `query.where(...)` without `query =`, and got the totals of all three supplies, with no error. It's like `array.concat()` in JavaScript, not like `array.push()`.

**From rows to a dictionary.** `.all()` returned `[(3, 300), (2, 200), (1, 300)]`. Each item is a SQLAlchemy `Row`, which behaves like a tuple. `dict()` takes the first value as the key and the second as the value. It needs exactly two values per row. In JavaScript, it's `new Map(rows)`, which keeps the numbers as keys. `Object.fromEntries(rows)` turns them into strings.

The rows came back as 3, 2, 1. `GROUP BY` promises no order, so add `ORDER BY` when the order matters.

**No rows means no group.** A supply without orders is **missing** from the result; it doesn't appear with 0. That's why the code reads it with `.get(supply_id, 0)`.

**`WHERE` or `HAVING`?**

| | Filters | Example |
|---|---|---|
| `WHERE` | Rows, **before** grouping | Only supply 1 |
| `HAVING` | Groups, **after** the sum | Only supplies with more than 250 delivered |

`WHERE SUM(quantity) > 250` failed: `aggregate functions are not allowed in WHERE`. With `.having(func.sum(...) > 250)`, I got supplies 1 and 3.

**Interview Q:** *What does `GROUP BY` do?*

It puts rows with the same value into one group, and functions like `SUM` or `COUNT` then return one result per group. Every selected column must be in the `GROUP BY` or inside such a function. Otherwise, PostgreSQL refuses the query: `column ... must appear in the GROUP BY clause or be used in an aggregate function`.

**Interview Q:** *What's the difference between `WHERE` and `HAVING`?*

`WHERE` filters rows before they're grouped. `HAVING` filters the groups afterwards, so it can use the sum. If both would work, I use `WHERE`, because the database then has fewer rows to group.

**Interview Q:** *Why add up in SQL and not in Python?*

The database sends one row per supply instead of every order. With a million orders and 50 supplies, that's 50 rows over the network.

---

### 18. Two traps with `SUM`: no rows, and joined rows

**Trap 1: the sum of no rows is `NULL`, not 0.** A new supply has no deliveries:

| Query | Result in Python |
|---|---|
| `func.sum(SupplyDelivery.quantity)` | `None` |
| `func.coalesce(func.sum(SupplyDelivery.quantity), 0)` | `0` |

`None - None` raises a `TypeError`. **`COALESCE`** returns its first value that isn't `NULL`, like `sum ?? 0` in JavaScript.

The project's code doesn't need it: with `GROUP BY`, a supply without rows has no group at all, and `.get(id_, 0)` gives the 0. The trap is there when you use `SUM` **without** `GROUP BY`.

**Trap 2: joining two lists multiplies the rows.** It's tempting to get both sums in one query:

```sql
SELECT SUM(d.quantity), SUM(c.quantity)
FROM medicalsupply s
JOIN supplydelivery d    ON d.supply_id = s.id
JOIN supplyconsumption c ON c.supply_id = s.id
WHERE s.id = 1;
```

Each delivery is paired with **each** consumption:

```text
Deliveries: 100, 50        Consumptions: 30, 10

delivery   consumption
  100          30
  100          10
   50          30
   50          10
  ───         ───
  300          80      wrong: the real sums are 150 and 40
```

The query says 220 in stock. The right answer is 110. This is called a **fan-out**, and nothing warns you.

**The fix:** sum each table alone, then combine. There are two ways.

**Way 1, used in the project: two grouped queries, combined in Python.** Easy to read, and always two queries, for 1 or 1,000 supplies. Between the two queries, another request can save an order, so a list can be slightly out of date. Before recording a consumption, lock the supply row first.

**Way 2: one query.** Group in subqueries and join the two results. General example:

```python
delivered = (
    select(SupplyDelivery.supply_id, func.sum(SupplyDelivery.quantity).label("total"))
    .group_by(SupplyDelivery.supply_id)
    .subquery()
)
consumed = (
    select(SupplyConsumption.supply_id, func.sum(SupplyConsumption.quantity).label("total"))
    .group_by(SupplyConsumption.supply_id)
    .subquery()
)
stock = func.coalesce(delivered.c.total, 0) - func.coalesce(consumed.c.total, 0)

query = (
    select(MedicalSupply, stock)
    .outerjoin(delivered, delivered.c.supply_id == MedicalSupply.id)
    .outerjoin(consumed, consumed.c.supply_id == MedicalSupply.id)
)
```

Now each side has at most one row per supply, so nothing is multiplied. It's one query for the whole list. The **outer** join keeps supplies that have no movements: they get 0.

**Interview Q:** *Your totals are too high after adding a second `JOIN`. What happened?*

Both joined tables have several rows per item, so every row of one is paired with every row of the other, and the sum counts them more than once. I group each table in its own subquery first, then join the results.

**Interview Q:** *`INNER JOIN` or `LEFT JOIN` for a stock list?*

`LEFT JOIN`. An inner join drops products without any movement, and a new product should appear with a stock of 0.

---

### 19. The N+1 query problem

The order list must show each order **with its supply**. Suppose `SupplyDelivery` also has this attribute:

```python
supply: MedicalSupply = Relationship()    # needs the foreign key supply_id
```

By default, the ORM loads `delivery.supply` only when you use it (**lazy loading**). In a loop, that's one more query per supply:

```python
deliveries = db.exec(select(SupplyDelivery)).all()     # 1 query
for delivery in deliveries:
    print(delivery.supply.name)                        # + 1 query for each new supply
```

I counted the queries for 22 deliveries of 21 different supplies:

| Way | Queries |
|---|---|
| Lazy loading in a loop | **22** |
| A join: `select(SupplyDelivery, MedicalSupply).join(MedicalSupply)` | 1 |
| `.options(joinedload(SupplyDelivery.supply))` | 1 |
| `.options(selectinload(SupplyDelivery.supply))` | 2 |

(21 supplies and not 22, because the session remembers a supply that it already loaded.)

```mermaid
flowchart LR
    subgraph bad["N+1: one query per supply"]
        direction TB
        A1["Load the orders"] --> A2["Load supply 1"] --> A3["Load supply 2"] --> A4["... one more for each supply"]
    end
    subgraph good["Loaded together"]
        direction TB
        B1["Load the orders with their supplies<br/>in one query"]
    end
    bad ~~~ good
```

Each query travels over the network. With a hosted database and 20 ms per trip, 22 queries take almost half a second, and one takes 20 ms.

**It also happens without lazy loading.** Any function that runs a query becomes a problem inside a loop:

```python
for supply in supplies:
    stock = get_stock(session, supply.id)          # 2 queries for each supply

stock_by_supply = get_stock_by_supply(session)     # 2 queries in total
for supply in supplies:
    stock = stock_by_supply.get(supply.id, 0)      # no query
```

I counted 20 queries for 10 supplies in the first loop. The number grows with the list:

| Supplies | `get_stock` in a loop | `get_stock_by_supply` once |
|---|---|---|
| 10 | 20 | 2 |
| 100 | 200 | 2 |
| 1,000 | 2,000 | 2 |

**How to notice it:** `create_engine(url, echo=True)` prints every query. The number of queries must not grow with the number of rows.

**A related error: `DetachedInstanceError`.** If `delivery.supply` is used after the session is closed, there's no connection left to load it. Load it before, with a join.

**Interview Q:** *What is the N+1 problem, and how do you fix it?*

One query loads a list, and then one more query runs for each item. I load the related data together, with a join or eager loading. I find it by logging the SQL and checking that the number of queries stays the same for 10 or 1,000 rows.

**Interview Q:** *`joinedload` or `selectinload`?*

`joinedload` uses one query with a join, good for a single related object, such as an order's supply. `selectinload` runs a second query with `WHERE id IN (...)`, better for lists, because a join would repeat the parent row for each child.

---

## Several users at once

### 20. Two people take the last units: a transaction isn't enough

10 units are left. Two people consume 10 at the same moment:

```text
Request A   read stock: 10 ── 10 is enough ── save −10
Request B     read stock: 10 ── 10 is enough ── save −10
                                                  → stock is −10
```

Each request ran in its **own transaction**, and both were accepted. A transaction means that its writes are saved together or not at all. With PostgreSQL's default level (**Read Committed**), it doesn't stop another request from reading the same stock.

**The fix: lock the supply row first.**

```python
supply = db.exec(
    select(MedicalSupply)
    .where(MedicalSupply.id == body.supply_id)
    .with_for_update()                      # SELECT ... FOR UPDATE
).first()
available = get_stock(db, supply.id)
if body.quantity > available:
    ...                                     # refuse, nothing is saved
db.add(consumption)
db.commit()                                 # saves and releases the lock
```

```mermaid
sequenceDiagram
    participant A as Request A
    participant P as PostgreSQL
    participant B as Request B
    A->>P: Lock the supply row
    P-->>A: Locked
    B->>P: Lock the supply row
    Note over B,P: B waits
    A->>P: Stock is 10, save −10, commit
    P-->>B: Locked
    B->>P: Read the stock
    P-->>B: 0
    Note over B: Refused, nothing saved
```

I ran two threads at the same moment, each taking 10 of 10 units:

| Version | Answers | Stock after |
|---|---|---|
| Plain transactions | 201 and 201 | **−10** |
| `with_for_update()` | 201 and 400, `available 0` | 0 |
| `SERIALIZABLE` level, no lock | 201 and `SerializationFailure` | 0 |

- **Lock first, then read the stock.** Reading before the lock brings the problem back.
- **Only requests for the same supply wait.** Gloves don't block masks.
- **Keep it short.** No slow work, such as an email or an API call, while the lock is held.
- **Every path must use the lock.** It only stops others who also ask for it.
- **`SERIALIZABLE`** makes transactions behave as if they ran one after another. One of them fails, and the code must try it again.

Locking first is called **pessimistic** locking. **Optimistic** locking doesn't wait: it checks at the end that nothing changed, and tries again if it did.

**Interview Q:** *Two customers buy the last item at the same time. How do you prevent overselling?*

I lock the product row with `SELECT ... FOR UPDATE`, then read the stock, check it and save, all in one transaction. The second request waits, reads the new stock and is refused. A transaction without the lock isn't enough at the default isolation level.

**Interview Q:** *Pessimistic or optimistic locking?*

Pessimistic when conflicts are common and the work is short. Optimistic when conflicts are rare, because nobody waits, but the code must handle a failed attempt.

---

### 21. `refresh(supply, with_for_update=True)`: what the lock stops, and when it ends

```python
# inventory_repository.py
def lock_supply(session: Session, supply: MedicalSupply) -> None:
    session.refresh(supply, with_for_update=True)
```

The route has already loaded the supply. This line does two things with one query: it reads the row **again** and **locks** it. The SQL from the log, shortened:

```sql
SELECT ... FROM medicalsupply WHERE id = 1 FOR UPDATE
```

`refresh` changes the object you already have, so there's nothing to return. Another session renamed the supply in between: before the lock, `supply.name` was `Gloves`, and after it `Surgical Gloves`. The other side: a change you haven't saved is overwritten.

**Why not `session.get(MedicalSupply, 1, with_for_update=True)`?** It locks too, and it's good when the supply isn't loaded yet. But here it is, and then `get` keeps the **old** values: the name stayed `Gloves`.

**Why lock the supply, when the new row goes into `supplyconsumption`?** You can't lock a row that doesn't exist yet. All requests for gloves need something in common to wait for, and that's the gloves row. It works like a key to a room: it doesn't matter that nothing on the key changes.

**What waits?** I held the lock in one session and tried this in a second one:

| Second session | Result |
|---|---|
| Read the supply or its stock | Works at once |
| Consume the **same** supply | Waits |
| Consume another supply | Works at once |
| Save a **delivery** for the same supply | **Waits too** |

The last row is a surprise, because `create_delivery` never asks for the lock. But its foreign key does: PostgreSQL protects the supply row while it saves a row that points to it, and `FOR UPDATE` blocks that. A weaker lock is enough here. With it, the delivery didn't wait, and two consumptions still did:

```python
# General example
session.refresh(supply, with_for_update={"key_share": True})     # FOR NO KEY UPDATE
```

**When does the lock end?** With the **transaction**: at `commit()`, `rollback()` or when the session closes. An exception alone doesn't end it. After `InsufficientStockError`, the row was still locked until the session was closed. In the API, `get_db` closes it after each request.

**The lock depends on the isolation level.** Two requests at once, 8 and 7 of 10 boxes:

| Version | Answers | Stock |
|---|---|---|
| No lock | Both saved | −5 |
| Lock, `READ COMMITTED` (the default) | One saved, one refused | 3 |
| Lock, `REPEATABLE READ` | **Both saved** | **−5** |

With `READ COMMITTED`, each query sees what is committed **now**, so the second request sees the new stock after waiting. With `REPEATABLE READ`, the whole transaction sees the data as it was at its **first** query. It waits for the lock, and then still reads the old stock.

**Interview Q:** *You insert into the consumption table, but lock the supply row. Why?*

The rows that could conflict don't exist yet, so I can't lock them. The supply row exists once and is shared by all these requests, so it's a good place to wait. Every code path that lowers the stock must lock it.

**Interview Q:** *A request fails with an exception while it holds a row lock. What happens to the lock?*

It stays until the transaction ends. So the session must be closed or rolled back in every case, for example with `with Session(...)` or `finally`. If not, other requests keep waiting.

---

## Connecting to a hosted database

### 22. What is Supabase, and who does what?

**Supabase** is a cloud platform built around PostgreSQL. It's a **Backend as a Service** (BaaS): it offers ready-made backend parts, so you don't have to build or host them.

| Feature | What it gives | Used here? |
|---|---|---|
| PostgreSQL | A real, managed database | **Yes** |
| Authentication | Sign-up, login, tokens | No: my own JWT login |
| Storage | Files, such as images | No |
| Realtime | Messages when data changes | No |
| Automatic APIs | REST endpoints for the tables | No: FastAPI is the API |
| Dashboard | See tables and run SQL in the browser | Yes, to check the data |

**Managed** means that Supabase runs the server. The tables, queries and rules are still my job.

```mermaid
flowchart TD
    A["FastAPI"] --> B["SQLModel"] --> C["SQLAlchemy"] --> D["psycopg2 Driver"]
    D --> P
    subgraph cloud["Supabase Cloud"]
        P[("PostgreSQL")]
    end
```

| Layer | Its job |
|---|---|
| FastAPI | Receives the request and sends the answer |
| SQLModel | Describes the tables as Python classes |
| SQLAlchemy | Writes the SQL and manages connections |
| psycopg2 | Sends the SQL over the network |
| PostgreSQL | Runs the SQL and stores the data |
| Supabase | Hosts PostgreSQL |

**Compared with my Next.js and MongoDB projects** (StackMeet):

| StackMeet | This project |
|---|---|
| Next.js API routes | FastAPI |
| Mongoose (ODM, for documents) | SQLModel (ORM, for tables) |
| MongoDB Node.js driver | psycopg2 |
| MongoDB | PostgreSQL |
| MongoDB Atlas | Supabase |
| `MONGODB_URI` | `DATABASE_URL` |

So Supabase is not a kind of database, just as Atlas isn't one. Both **host** a database.

**No lock-in for the database part.** The code only knows a PostgreSQL address. Neon, AWS RDS, Google Cloud SQL, Docker or a local PostgreSQL would also work with another `DATABASE_URL`. That's less true for a project that also uses Supabase's login or storage.

**Interview Q:** *Is Supabase a database?*

No, it's a platform that hosts a PostgreSQL database and adds services such as login, storage and automatic APIs. In this project I use only the database, and FastAPI talks to it like to any other PostgreSQL.

**Interview Q:** *Why Supabase and not your own PostgreSQL server?*

Supabase runs the server and gives me a dashboard, so I can work on the API. The price is less control, a network trip for each query, and the limits of the plan. Because it's standard PostgreSQL, I can move later.

---

### 23. The connection string, the driver and the pooler

```text
postgresql+psycopg2://postgres.abcd:PASSWORD@aws-0-eu.pooler.supabase.com:6543/postgres
└───┬────┘ └──┬───┘   └─────┬─────┘ └──┬───┘ └────────────┬─────────────┘ └┬─┘ └──┬───┘
 database   driver         user     password             host             port   name
```

It contains the password, so it's in `.env` as `DATABASE_URL` and never in Git.

**The driver** is the package that really talks to PostgreSQL. SQLAlchemy only writes the SQL.

**Gotcha: name the driver.** Supabase gives an address that starts with `postgresql://`. Since SQLAlchemy 2.1, that means the newer driver, `psycopg`. My project installs `psycopg2-binary`, so it failed:

```text
ModuleNotFoundError: No module named 'psycopg'
```

Two fixes: write `postgresql+psycopg2://`, or install `psycopg[binary]` instead. The project adds the driver in code, so the address from the dashboard can be pasted as it is:

```python
def _database_url() -> str:
    url = os.getenv("DATABASE_URL")
    if not url:
        raise RuntimeError("DATABASE_URL is not set. Add it to .env (see .env.example).")
    return url.replace("postgresql://", "postgresql+psycopg2://", 1)
```

- **`1`** means: replace only the first match. An address that already names a driver doesn't match, so it stays as it is.
- **A missing address stops the app at the start,** with a clear message, not at the first request. The message never shows the address itself, because it contains the password.

Older tutorials don't mention this, because `psycopg2` was the default before 2.1.

**A special character in the password** breaks the address, because `@`, `/` and `#` have a meaning there. Encode them (`@` becomes `%40`).

**The pooler.** PostgreSQL uses one process per connection, so it can only handle a limited number. A **pooler** stands between the apps and the database and shares a few real connections among many clients:

| Supabase option | Port | A real connection is yours for |
|---|---|---|
| Session mode | 5432 | The whole time you're connected |
| Transaction mode | 6543 | One transaction, then someone else gets it |

Transaction mode fits many short requests and serverless functions. The price: nothing stays between two transactions, so **prepared statements** (queries the database remembers) don't work there. Supabase's guide also says to use `poolclass=NullPool` with it, so that SQLAlchemy doesn't keep a second pool.

`FOR UPDATE` still works in transaction mode, because the lock lives inside one transaction.

**Interview Q:** *Why use a connection pooler?*

Each PostgreSQL connection costs memory, and opening one is slow. With many app servers or serverless functions, the database runs out of connections. A pooler lets many clients share a few.

**Interview Q:** *What's the difference between session mode and transaction mode?*

In session mode, a client keeps its connection until it disconnects. In transaction mode, it gets one only for each transaction, so far more clients fit, but features that need a lasting session, such as prepared statements, don't work.

---

### 24. The engine connects late, and `pool_pre_ping` replaces dead connections

```python
# One engine for the whole app. pool_pre_ping replaces connections that Supabase has closed.
engine = create_engine(_database_url(), pool_pre_ping=True)
```

**`create_engine` doesn't connect.** This line runs once, when `database.py` is imported. The first connection opens with the first query (**lazy connecting**). I made an engine with a wrong address: no error. Only `connect()` failed, with an `OperationalError`. So a working `create_engine` line doesn't prove that the database works.

**The problem with a pool: old connections can be dead.** The server may close a connection that wasn't used for a while, or restart. The pool doesn't notice and gives the dead one to the next request.

**`pool_pre_ping=True`** tests a connection each time it leaves the pool:

```mermaid
flowchart TD
    A["Request needs a connection"] --> B["Get connection from pool"]
    B --> C{"Connection alive?"}
    C -->|Yes| D["Use connection"]
    C -->|No| E["Create new connection"]
    E --> D
    D --> F["Execute database operation"]
```

I closed the pooled connection from the server side and then ran a query:

| | First query | Second query |
|---|---|---|
| Without pre-ping | `OperationalError: server closed the connection unexpectedly` | Works |
| With `pool_pre_ping=True` | Works | Works |

Without it, one unlucky user gets a 500 error, and trying again works. Such bugs are hard to find.

- **The price** is a very small check before each use.
- **It doesn't help in the middle of a transaction.** If the connection dies there, the request fails.

**Pre-ping or `NullPool`?** `.env.example` uses Supabase's transaction pooler, and Supabase's guide suggests `NullPool` for it: no pool in the app, because Supabase already has one. This project keeps the default pool with pre-ping. For one long-running server that's reasonable, because connections are reused. For serverless functions, `NullPool` fits better.

**Interview Q:** *The first request after a quiet night fails, and the second works. What do you check?*

Dead connections in the pool. The database closed them while they were unused. `pool_pre_ping=True` tests each connection before use and replaces it if needed.

**Interview Q:** *Your app starts without errors. Is the database reachable?*

Not necessarily. `create_engine` doesn't connect until the first query. In this project it was reachable at that moment, because `create_all` runs a query at startup, and the app stops if it fails. Without something like that, I'd run `SELECT 1` at the start. To know it later, I use a health check route.

---

### 25. Supabase's second door: the Data API

Supabase isn't only a database. It can also create a REST API for the tables, called the **Data API**. A table that is reachable there can be read and changed **without going through my FastAPI app**: no `get_current_user`, no stock check.

```mermaid
flowchart LR
    C["Client"] -->|"JWT, validation,<br/>stock rules"| F["FastAPI"] --> D[("PostgreSQL")]
    X["Anyone with the<br/>public API key"] -->|"Data API: only the<br/>database's own rules"| D
```

| Protection | What it does |
|---|---|
| Turn the Data API off | Best here: only FastAPI uses the database |
| **Row Level Security** (RLS) | Rules inside PostgreSQL that decide which rows a role may see. Enabled without any rule, it shows nothing |
| Remove the rights (`REVOKE`) | The public roles can't use the table |

In 2026, Supabase started to change its default, so that new tables aren't exposed automatically. Older projects can still have the old setting, so check it in the dashboard.

FastAPI connects as the owner of the tables, and RLS normally doesn't apply to the owner. So turning it on doesn't break the API.

**Interview Q:** *Your API checks every request. Can someone still reach the data without it?*

Yes, if the database has another way in, such as Supabase's Data API, a public port or a leaked connection string. I close the ways I don't use and turn on Row Level Security, so the database protects itself too.

**Interview Q:** *What is Row Level Security?*

Rules in the database that filter rows for each role, for example "a user sees only their own rows". They apply to every query of that role, so a forgotten `WHERE` in the code doesn't leak data.
