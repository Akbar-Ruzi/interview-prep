# Python Interview Notes: Inventory Management

> **Source:** project, HealthCore "Inventory Management with ORM & Dual Database" (4Geeks Academy, Milestone 5, started December 2026).
> **Stack:** Python 3.12, SQLModel, FastAPI, Pydantic Settings.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Securing the API* Python notes, which cover type hints with `Annotated`, `Literal`, decorators, custom exceptions and how `User(**record)` converts each value; the *Supplier Directory API* Python notes, which cover string enums, list comprehensions, `Field` limits, `str_strip_whitespace` and model inheritance; and this project's backend notes, which cover `get_db` as a FastAPI dependency.
> The first four concepts explain one small function, `get_db` in `database.py`. The fifth is about `created_at` in `inventory_models.py`, the sixth and seventh are about `main.py`, the eighth to tenth are about `inventory_schemas.py`, the eleventh to fourteenth are about `inventory_service.py` and `inventory_repository.py`, the fifteenth is about the `Session` class, the sixteenth to nineteenth are about splitting the project into folders, the twentieth is about saving a delivery, the twenty-first to twenty-sixth come from the settings in `config.py`, the twenty-seventh is about `inventory_repository.py`, the twenty-eighth and twenty-ninth are about `user_service.py`, the thirtieth is about the order list in `inventory_service.py`, the thirty-first is about saving a supply, and the last one is about the seed script, `seed_inventory.py`. I ran every example. The outputs shown come from those runs, on a temporary PostgreSQL database.

## Contents

1. `with` and context managers: closing things for sure
2. Generator functions: `yield` pauses, `return` ends
3. `Iterator[Session]`: the return type of a generator
4. `get_db` by hand, step by step
5. `default` or `default_factory`: pass the function, don't call it
6. Importing a file only for its side effect, and `# noqa: F401`
7. `@asynccontextmanager`: a context manager from one function
8. `Quantity = Annotated[int, Field(...)]`: a rule with a name
9. `from_attributes=True`: from a database object to a schema
10. A discriminated union in Pydantic
11. `type[SupplyDelivery]`: the class itself, not an object
12. A dictionary comprehension over two dictionaries
13. `|`, `&` and `or`: joining two sets of keys
14. `list`: Python's array, and what `list[MedicalSupply]` means
15. `Session`, `Session(engine)` and `session`: class, call and object
16. Module, package and `__init__.py`
17. What to write in `__init__.py`: nothing, or a short list of exports
18. Three files called `models.py`: a later import replaces the earlier one
19. Pydantic Settings: read and check `.env` in one class
20. `SupplyDelivery(**data, user_uuid=...)`: into the table object and back
21. `raise ... from error`, `from None`, or outside `except`
22. `str()` and `repr()`: for people and for developers
23. `Settings()` without arguments: where the values come from
24. `settings = load_settings()`: one object, made by the first import
25. `error.errors()`: Pydantic's problems as a list
26. What the settings check doesn't prove
27. A function that returns `None` but changes its argument
28. `User(**record)` or `User(record)`: why the two stars?
29. Save and load: the full circle of an object
30. `orders.sort(key=lambda order: order.created_at, reverse=True)`
31. JSON, dictionary, schema, table object: one supply in four forms
32. `supply_ids[sku] = supply.id`: a dictionary to look things up

---

### 1. `with` and context managers: closing things for sure

Some things must be closed after use: a file, a lock, a database session. **`with`** closes them for you, even when an error happens.

```python
with Session(engine) as session:
    ...                          # use the session
# here it is closed
```

It does the same as this:

```python
session = Session(engine)
try:
    ...
finally:
    session.close()
```

An object that works with `with` is a **context manager**. It has two methods. General example:

```python
class Door:
    def __enter__(self):
        print("enter")
        return "key"                       # this becomes the value after "as"

    def __exit__(self, error_type, error, traceback):
        print("exit", error_type)          # always runs


with Door() as key:
    print("inside", key)
    raise ValueError("boom")
```

```text
enter
inside key
exit <class 'ValueError'>
ValueError: boom
```

`__exit__` ran first, and then the error continued. `with` cleans up, but it doesn't hide the error.

**Closing is not saving.** `with Session(engine)` never calls `commit()`. Changes that weren't committed are cancelled when the session closes.

**JavaScript comparison:** `try { ... } finally { await client.close() }`. In Python, the class itself knows how to clean up, so you can't forget the `finally`.

**Interview Q:** *What is a context manager?*

An object with `__enter__` and `__exit__`, used with `with`. `__enter__` prepares something and gives it to the block. `__exit__` always runs at the end, also after an error, so files, locks and sessions are closed for sure.

---

### 2. Generator functions: `yield` pauses, `return` ends

A function with **`yield`** in it is a **generator function**. `yield` gives a value and **pauses**. The function keeps its variables and can continue later from the same line.

| | `return` | `yield` |
|---|---|---|
| Gives a value | Yes | Yes |
| After that | The function is finished | The function is paused |
| Code on the next line | Never runs | Runs when the generator continues |
| How many values | One | Many, one at a time |

General example:

```python
def count():
    print("start")
    yield 1
    print("resume")
    yield 2


g = count()          # prints nothing: the code hasn't started
next(g)              # prints "start", gives 1
next(g)              # prints "resume", gives 2
next(g)              # StopIteration: no more values
```

- **Calling it doesn't run it.** `count()` only makes a generator object. The first `next()` starts the code.
- **`StopIteration`** means "finished". A `for` loop catches it for you.
- **`next(g, None)`** gives `None` instead of raising that error.

**The other use: saving memory.** A generator makes one value at a time, and a list holds them all. For a million numbers, the generator object was 192 bytes and the list about 8 MB. The price: a generator can be read only once.

**JavaScript comparison:** `function*` and `yield`. There, `next()` returns `{ value: 1, done: false }`, and at the end `done` is `true`. Python gives the value directly and raises `StopIteration` at the end.

**Interview Q:** *What's the difference between `return` and `yield`?*

`return` ends the function. `yield` gives a value and pauses, so the function can continue later with its variables still there. That's useful for large data, one item at a time, and for setup and cleanup in one function.

**Interview Q:** *You call a generator function and nothing happens. Why?*

The call only creates a generator object. Its code starts with the first `next()`, usually from a `for` loop. With a FastAPI dependency, FastAPI does it.

---

### 3. `Iterator[Session]`: the return type of a generator

```python
from collections.abc import Iterator


def get_db() -> Iterator[Session]:
    with Session(engine) as session:
        yield session
```

The function yields a `Session`, but calling it returns a **generator**. So the type isn't `Session`. It's "something that gives sessions, one at a time": `Iterator[Session]`.

| Word | Meaning | Example |
|---|---|---|
| **Iterable** | You can loop over it | A list, a string, a dict |
| **Iterator** | It remembers its position and works with `next()` | `iter([1, 2])`, an open file |
| **Generator** | An iterator made by a function with `yield` | `get_db()` |

Every generator is an iterator, and every iterator is iterable. A list is iterable but **not** an iterator: `next([1, 2])` raises a `TypeError`.

`Generator[Session, None, None]` is also correct and more exact. The two `None` say that nothing is sent in and nothing is returned at the end. `Iterator[Session]` is shorter and enough here.

**The route still gets a `Session`.** FastAPI takes the yielded value out, so the parameter is `session: Session`, not `Iterator[Session]`.

**TypeScript comparison:** `function* getDb(): Iterator<Session>`, or `Generator<Session>`.

**Interview Q:** *What's the difference between an iterable and an iterator?*

An iterable can be looped over, such as a list. An iterator does the walking: it remembers where it is and gives the next value with `next()`. `iter()` makes an iterator from an iterable, and a `for` loop does that automatically.

---

### 4. `get_db` by hand, step by step

FastAPI normally runs the generator. Doing it by hand shows what happens. The `print` lines are only for this test:

```python
def get_db() -> Iterator[Session]:
    print("1. Starting get_db")
    with Session(engine) as session:
        print("2. Session created")
        yield session
        print("4. Resuming get_db")
    print("5. Session closed")


generator = get_db()                 # nothing is printed yet
session = next(generator)            # runs until yield
print("3. Retrieving products")      # the route's work
next(generator, None)                # continues after yield
```

```text
1. Starting get_db
2. Session created
3. Retrieving products
4. Resuming get_db
5. Session closed
```

```mermaid
flowchart TD
    A["next(generator)"] --> B["Open the session"]
    B --> C["yield session: get_db is paused"]
    C --> D["The route uses the session"]
    D --> E["next(generator, None)"]
    E --> F["get_db continues, with closes the session"]
```

**If the route fails,** the error is thrown into the generator at the `yield` line. I tried it with `generator.throw(ValueError())`: "4" and "5" weren't printed, but `with` still closed the session. So cleanup must be in `with` or `finally`. A plain line after `yield` doesn't run after an error.

**The trap: `return` inside `with`.**

```python
def get_db():
    with Session(engine) as session:
        return session               # wrong: closed before the route gets it
```

There's no error, which makes it hard to find. A closed SQLAlchemy session silently opens again when it's used, and then nothing closes it. With a pool of 2 connections and the sessions still in memory, my third call failed:

```text
TimeoutError: QueuePool limit of size 2 overflow 0 reached, connection timed out
```

**Interview Q:** *What happens if you use `return` instead of `yield` inside a `with` block?*

`return` leaves the block, so the object is closed before the caller gets it. A file would raise an error. A SQLAlchemy session opens again without a warning, and no code closes it anymore, so connections can run out.

---

### 5. `default` or `default_factory`: pass the function, don't call it

```python
def _utc_now() -> datetime:
    return datetime.now(UTC)


class SupplyDelivery(SQLModel, table=True):
    ...
    created_at: datetime = Field(default_factory=_utc_now, sa_type=DateTime(timezone=True))
```

- **`default`** is one fixed value, made once, when Python reads the class.
- **`default_factory`** is a **function**. It's called again for each new object.

I created two objects with 50 ms between them:

| Written | The two times |
|---|---|
| `default=datetime.now(UTC)` | **The same**: the time when the app started |
| `default_factory=_utc_now` | Different, as they should be |

The first version is a quiet bug. Every delivery gets the start time of the server, and no error appears.

**`_utc_now` without brackets.** With brackets, the function runs immediately and gives a `datetime`, not a function. The class still loads. The error comes later, with the first object:

```text
TypeError: 'datetime.datetime' object is not callable
```

It's the same as `onClick={handleClick}` and `onClick={handleClick()}` in React.

**Other uses:** `default_factory=uuid4` for a new id, `default_factory=list` for an empty list.

**The same trap in a normal function.** A default value is made only once, so a list is shared between calls. General example:

```python
def add(item, items=[]):         # wrong
    items.append(item)
    return items


add(1)      # [1]
add(2)      # [1, 2]  ← the old list is still there
```

The fix is `items=None`, and then `if items is None: items = []` inside. Pydantic and SQLModel protect you here: they copy a list default for each object.

**JavaScript is different:** `function add(item, items = [])` makes a new list for each call.

**Interview Q:** *What's the difference between `default` and `default_factory`?*

`default` is one value, made when the class is defined. `default_factory` is a function that runs for each new object. I use it for everything that must be new each time: the current time, a UUID or an empty list.

**Interview Q:** *All your records have the same `created_at`. What's the likely bug?*

The code uses `default=datetime.now(UTC)`. It ran once, when the app started. It must be `default_factory` with a function.

---

### 6. Importing a file only for its side effect, and `# noqa: F401`

```python
# Not used by name here: importing the models registers their tables with SQLModel.
from services.api import inventory_models  # noqa: F401
```

`inventory_models` is never used in `main.py`. So why import it? Because **an import runs the file**. Each `class ...(SQLModel, table=True)` in it then adds its table to `SQLModel.metadata`. A change that happens elsewhere, just because a file was imported, is an **import side effect**.

```mermaid
flowchart TD
    A["main.py"] --> B["Import inventory_models.py"]
    B --> C["Execute model class definitions"]
    C --> D1["MedicalSupply"]
    C --> D2["Delivery model"]
    C --> D3["Consumption model"]
    D1 --> E["SQLModel.metadata"]
    D2 --> E
    D3 --> E
```

**What if someone deletes the "unused" line?** If no other file imports the models, `create_all` finds no tables and creates nothing, without an error. That's why the comment above the line is important.

**`# noqa: F401`** speaks to the linter, such as Ruff or Flake8. It changes nothing in Python itself:

| Part | Meaning |
|---|---|
| `noqa` | "No quality assurance": don't report this line |
| `F401` | Only this rule: "imported but unused" |

I ran Ruff on a small file. An unused `import os` was reported as F401, and the import with the comment wasn't. Always name the rule: `# noqa` alone hides **every** problem on that line.

**A file runs only at the first import.** Python remembers loaded files, so a second import doesn't register the tables again.

**JavaScript comparison:** `import "./globals.css"` or `import "./models/User"` in a Mongoose project, where the import registers the model. JavaScript has a form without a name for this. Python doesn't, so the linter needs the comment.

**Interview Q:** *Why would you import a module that you never use?*

For its side effect. Importing runs the file, for example to register database models. I explain it in a comment and turn off the "unused import" rule only for that line, so nobody deletes it.

---

### 7. `@asynccontextmanager`: a context manager from one function

A context manager normally needs a class with two methods. **`contextlib`** has a shorter way: a generator function with a decorator.

| Part of the function | Becomes |
|---|---|
| Before `yield` | `__aenter__`: runs when the block starts |
| The yielded value | The value after `as` |
| After `yield` | `__aexit__`: runs when the block ends |

General example:

```python
from contextlib import asynccontextmanager


@asynccontextmanager
async def door():
    print("before yield")
    yield "key"
    print("after yield")


async with door() as key:         # inside another async function
    print("inside", key)
```

```text
before yield
inside key
after yield
```

**How does FastAPI know when to continue after `yield`?** It doesn't have to know about `yield` at all. In simple words, it does this:

```python
async with lifespan(app):
    ...                           # the server runs and handles requests
```

Entering the block runs the first part. When the server stops, the block ends, and the decorator continues the function after `yield`.

**Normal and async:**

| | Normal | Async |
|---|---|---|
| Decorator | `@contextmanager` | `@asynccontextmanager` |
| Function | `def` with `yield` | `async def` with `yield` |
| Used with | `with` | `async with` |
| Methods | `__enter__`, `__exit__` | `__aenter__`, `__aexit__` |

Mixing them fails: a normal `with` on the async version raises a `TypeError`.

**`async def` doesn't make the code inside asynchronous.** It only **allows** `await`. In the project's `lifespan`, `create_all` is a normal, blocking call.

**Three rules, all tested:**

- **It must yield exactly once.** If `yield` isn't reached: `RuntimeError: generator didn't yield`.
- **After an error in the block, a plain line after `yield` doesn't run.** Put cleanup in `try: yield` / `finally:`.
- **A bare `yield`** gives `None`, which is enough when nobody needs a value.

**The return type `AsyncGenerator[None]`** says that the function yields `None`. The full form is `AsyncGenerator[None, None]`, where the second type is for values that are sent in. The short form is official since Python 3.13. On 3.12, it also worked when I imported it from `collections.abc`, as the project does. From `typing`, it raised a `TypeError`.

**Interview Q:** *How do you write a context manager without a class?*

With `@contextmanager` and a generator function. The code before `yield` is the setup, the yielded value goes to `as`, and the code after `yield` is the cleanup. I put the cleanup in `finally`, so it also runs after an error.

**Interview Q:** *Does `async def` make a slow function fast or non-blocking?*

No. It only allows `await`. A normal blocking call inside it still blocks the event loop, and all other requests wait. I need an async library, or a plain `def` route, which FastAPI runs in a thread.

---

### 8. `Quantity = Annotated[int, Field(...)]`: a rule with a name

```python
# The upper limit is the largest number a PostgreSQL integer column can hold.
Quantity = Annotated[int, Field(gt=0, le=2_147_483_647)]
# HealthCore has 12 clinics.
ClinicId = Annotated[int, Field(ge=1, le=12)]


class SupplyDeliveryCreate(BaseModel):
    supply_id: int
    quantity: Quantity
    vendor_name: str = Field(min_length=1)
    clinic_id: ClinicId
```

A type can be saved in a variable. This is a **type alias**. With `Annotated`, the rule travels with the type, so deliveries and consumptions share it. If a 13th clinic opens, one line changes. The name also explains the number: `ClinicId` says more than `int`.

**Why the upper limit?** A PostgreSQL `INTEGER` has 32 bits, so its largest value is 2,147,483,647. Python's `int` has no limit. I tried one more:

| Where it's caught | Result |
|---|---|
| In the schema, with `le=` | 422 with a clear message |
| Only in the database | `DataError: integer out of range`, which becomes a 500 |

`supply_id: int` has no such limit. An id of 3,000,000,000 passes the schema. Searching for it finds nothing, so checking that the supply exists gives a clean 404. Without that check, the insert fails with the `DataError`.

**`2_147_483_647`:** the underscores are only for reading, like in JavaScript.

**What `int` also accepts:** `"10"` becomes 10, `2.0` becomes 2, and even `true` becomes 1. `1.5` is refused. For exact types, there's `Field(strict=True)`.

**The rule works only where Pydantic runs.** In a normal function `def f(q: Quantity)`, I could pass −5 without an error.

**Zod comparison:** `const Quantity = z.number().int().gt(0).max(2_147_483_647)`, reused in several objects. But `z.number()` refuses `"10"`.

**Interview Q:** *Several schemas need the same validation rule. How do you avoid repeating it?*

I give the rule a name with `Annotated`, such as `Quantity = Annotated[int, Field(gt=0)]`, and use it as the type of each field. The rule is in one place, and the name shows its meaning.

**Interview Q:** *Why validate a maximum number?*

Because the database column has one. Without the check, a too large number causes a database error and a 500. With it, the client gets a 422 that says what's wrong.

---

### 9. `from_attributes=True`: from a database object to a schema

```python
class SupplySummary(MedicalSupplyCreate):
    model_config = ConfigDict(from_attributes=True)

    id: int


supply = session.get(MedicalSupply, 1)              # a database object
summary = SupplySummary.model_validate(supply)      # a schema object
```

`model_validate` normally expects a **dictionary** and reads `data["name"]`. A database object has no keys, only **attributes**: `supply.name`. `from_attributes=True` allows Pydantic to read those.

```mermaid
flowchart TD
    A[("Supabase PostgreSQL")] --> B["SQLModel Object<br/>MedicalSupply"]
    B --> C["SupplySummary.model_validate()"]
    C --> D["Read object attributes"]
    D --> E["Validate field values"]
    E --> F["SupplySummary instance"]
    F --> G["JSON Response"]
```

**What `model_validate(supply)` does, step by step:**

1. It looks at the fields of `SupplySummary`, not at those of the object.
2. For each one, it reads the attribute with the same name, such as `supply.sku`.
3. It checks and converts the value: the text `"ppe"` becomes `SupplyCategory.PPE`.
4. It makes a **new** object. Attributes that aren't in the schema are left out.

Without the setting, the same call failed: `Input should be a valid dictionary or instance of ...`.

**The child keeps the parent's settings.** `SupplySummary` only writes `from_attributes`, but I printed its config, and `str_strip_whitespace=True` from `MedicalSupplyCreate` was still there. Pydantic **merges** the two.

**It doesn't calculate anything.** `MedicalSupplyRead.model_validate(supply)` failed with `current_stock: Field required`, because the table has no such column. So add it:

```python
MedicalSupplyRead(**summary.model_dump(), current_stock=75)
```

**Two traps:**

- **Old, wrong data gives a 500.** The output schema checks too. I put a row with the country `"USA"` directly into the table, and reading it through the API gave a 500, because only `"US"` and `"UK"` are allowed. So a seed script must use the same schemas.
- **Convert while the session is open.** After a commit and a closed session, reading the attributes failed with a `DetachedInstanceError`.

**When do I need to call it?** With `response_model`, FastAPI does this step itself after the route. I call it myself when I need the schema inside my code, such as for the `supply` in an order.

**Interview Q:** *What does `from_attributes=True` do?*

It lets Pydantic build a schema from an object's attributes, not only from a dictionary. That's how a database object becomes a response schema. In Pydantic 1, it was called `orm_mode`.

**Interview Q:** *A GET route suddenly returns 500, but the data is in the database. What could it be?*

The response schema may refuse a stored value, for example an old category that's no longer in the enum. The server log shows a `ResponseValidationError` with the field. I fix the data or widen the output schema.

---

### 10. A discriminated union in Pydantic

An inbound order has a vendor, and an outbound order has a consumption type. One schema with two optional fields can't enforce that. Two schemas can. General example:

```python
class InboundOrder(BaseModel):
    order_type: Literal[OrderType.INBOUND]
    vendor_name: str


class OutboundOrder(BaseModel):
    order_type: Literal[OrderType.OUTBOUND]
    consumption_type: ConsumptionType


Order = Annotated[InboundOrder | OutboundOrder, Field(discriminator="order_type")]
```

Pydantic reads `order_type` first and then checks only the matching schema:

| Data | Result |
|---|---|
| `inbound` with a vendor | `InboundOrder` |
| `inbound` without a vendor | One error: `vendor_name` is missing |
| `lost` | `does not match any of the expected tags: 'inbound', 'outbound'` |

**Without the `discriminator`,** it tried both schemas and reported the problems of both: three errors for one missing field.

**The field must be a `Literal`.** With the whole enum as its type, the class definition failed: `needs field 'order_type' to be of type Literal`.

**The same in TypeScript:**

```ts
type Order =
  | { order_type: "inbound"; vendor_name: string }
  | { order_type: "outbound"; consumption_type: ConsumptionType };
```

After `if (order.order_type === "inbound")`, TypeScript knows that `vendor_name` exists. In Zod, it's `z.discriminatedUnion("order_type", [...])`.

**Is it needed in this project?** The simple schema is fine while only the server builds the orders. For a request body from a client, the stricter version is better.

**Interview Q:** *What is a discriminated union, and why use it?*

A choice between several types, where one field with a fixed value says which one it is. Impossible combinations are refused, the error messages are clear, and the code knows which fields exist after checking that one field.

---

### 11. `type[SupplyDelivery]`: the class itself, not an object

One function adds up deliveries **or** consumptions. The caller passes the table's class:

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
    ...

# inventory_service.py (shortened)
delivered = inventory_repository.total_quantity_by_supply(session, SupplyDelivery, supply_id)   # no ()
```

In Python, a class is also a value: you can store it in a variable or pass it to a function.

| Type hint | What you pass | Meaning |
|---|---|---|
| `SupplyDelivery` | `SupplyDelivery(quantity=5, ...)` | One delivery: one **row** |
| `type[SupplyDelivery]` | `SupplyDelivery` | The class: the whole **table** |

The query needs the table. `SupplyDelivery.quantity` is the column. On an object, `delivery.quantity` is only a number, such as 5.

**What if I write `SupplyDelivery | SupplyConsumption`, without `type[]`?** The code still runs and gives the same result, because Python doesn't check type hints. But the hint is wrong. In a small test with two table classes `A` and `B`, mypy (a type checker) refused the correct call:

```text
Argument 1 to "bad" has incompatible type "type[A]"; expected "A | B"
```

The wrong hint also allows the wrong call: passing an object. With the real function, that failed only when it ran: `ArgumentError: GROUP BY expression expected`. With `type[...]`, the type checker finds this mistake before.

**The same in TypeScript:** `SupplyDelivery` is the type of an object, and `typeof SupplyDelivery` is the type of the class:

```ts
function total(orderTable: typeof SupplyDelivery | typeof SupplyConsumption) { ... }
```

**Interview Q:** *What's the difference between `x: User` and `x: type[User]`?*

`x: User` is an object, one user. `x: type[User]` is the class itself, for example to create objects from it or to use it as a table in a query.

**Interview Q:** *Does Python check type hints when the program runs?*

No, not by itself. They help the editor, a type checker such as mypy, and the reader. Some libraries, such as Pydantic and FastAPI, read them and do check the data.

---

### 12. A dictionary comprehension over two dictionaries

A **dictionary comprehension** builds a dictionary in one expression: `{key: value for item in iterable}`. The project uses one to subtract two dictionaries:

```python
# inventory_service.py
return {
    id_: delivered.get(id_, 0) - consumed.get(id_, 0) for id_ in delivered.keys() | consumed.keys()
}
```

The same as a normal loop:

```python
stock = {}
for id_ in delivered.keys() | consumed.keys():
    stock[id_] = delivered.get(id_, 0) - consumed.get(id_, 0)
return stock
```

With `delivered = {1: 150, 2: 200, 3: 300}` and `consumed = {1: 50, 2: 50, 4: 10}`:

| `id_` | `delivered.get(id_, 0)` | `consumed.get(id_, 0)` | Stock |
|---|---|---|---|
| 1 | 150 | 50 | 100 |
| 2 | 200 | 50 | 150 |
| 3 | 300 | 0 (missing) | 300 |
| 4 | 0 (missing) | 10 | −10 |

**Supply 4 has less than nothing.** The function only calculates. It doesn't refuse a wrong consumption. That check belongs in the route for outbound orders, before saving. The negative number is even useful: it shows that something went wrong.

**How to read the line:** start with the `for` part. "For every id in either dictionary, use the id as the key, and delivered minus consumed as the value."

**The whole function, step by step:**

```mermaid
flowchart TD
    A["get_stock_by_supply(session)"] --> B["total_quantity_by_supply"]
    B --> C["Query SupplyDelivery"]
    C --> D["delivered = {1:150, 2:200, 3:300}"]
    D --> E["total_quantity_by_supply"]
    E --> F["Query SupplyConsumption"]
    F --> G["consumed = {1:50, 2:50, 4:10}"]
    G --> H["Combine dictionary keys"]
    D --> H
    H --> I["Unique IDs = {1, 2, 3, 4}"]
    I --> J{"More IDs?"}
    J -->|Yes| K["Get delivered quantity or 0"]
    K --> L["Get consumed quantity or 0"]
    L --> M["Calculate delivered − consumed"]
    M --> N["Store result in stock dictionary"]
    N --> J
    J -->|No| O["Return stock dictionary"]
```

The database is only used in the two `Query` steps. Everything after that happens in memory.

**Three details in this line:**

**1. `.keys() | .keys()` joins the keys of both, each one once.** The result is a `set`. A loop over only `delivered` would miss an id that is only in `consumed`. A set has no fixed order, so sort it when the order matters.

**2. `.get(id_, 0)` gives 0 for a missing key.** `consumed[3]` would raise a `KeyError`.

**3. `id_` ends with an underscore** because `id()` is already a built-in Python function. The underscore avoids hiding it. At the **start** of a name, as in `_get_supply_or_404`, it means something else: "only for use inside this file".

**The sign `|` has several meanings:**

| Expression | Result |
|---|---|
| `int \| None` | A type: a number or `None` |
| `{1, 2} \| {2, 3}` | A set with all values: `{1, 2, 3}` |
| `a.keys() \| b.keys()` | A set with all keys |
| `a \| b` (two dictionaries) | A merged dictionary; for the same key, `b` wins |

The last one is a trap here: `delivered | consumed` gave `{1: 50, 2: 50, 3: 300, 4: 10}`. It replaces the values and doesn't calculate.

**The same in TypeScript,** with a `Map`, because the keys of a normal object become strings:

```ts
const ids = new Set([...delivered.keys(), ...consumed.keys()]);
const stock = new Map(
  [...ids].map((id) => [id, (delivered.get(id) ?? 0) - (consumed.get(id) ?? 0)] as const),
);
```

**Interview Q:** *How do you combine two dictionaries when some keys are missing in one of them?*

I loop over the union of the keys, `a.keys() | b.keys()`, and read each value with `.get(key, 0)`. So no key is lost and none raises a `KeyError`.

**Interview Q:** *What does an underscore before or after a name mean in Python?*

Before the name (`_helper`): internal, please don't use it from outside. Python doesn't enforce it. After the name (`id_`, `class_`): only there to avoid a conflict with a built-in name or a keyword.

---

### 13. `|`, `&` and `or`: joining two sets of keys

"Combine both" sounds like "and", so why is it `|` and not `&`? Because the question is asked **for each id**: is it in the first set **or** in the second?

With the ids `{1, 2, 3}` (delivered) and `{1, 2, 4}` (consumed):

| Operator | Name | Which ids? | Result |
|---|---|---|---|
| `a \| b` | Union | In at least one | `{1, 2, 3, 4}` |
| `a & b` | Intersection | In both | `{1, 2}` |
| `a - b` | Difference | Only in the first | `{3}` |
| `a ^ b` | Symmetric difference | In exactly one | `{3, 4}` |

With `&`, supply 3 would disappear from the list, although 300 units are in stock.

**Can I write `delivered.keys() or consumed.keys()`?** No. It runs without an error, but the result is wrong:

| Code | Result | What it does |
|---|---|---|
| `delivered.keys() \| consumed.keys()` | `{1, 2, 3, 4}` | Looks at **every item** and builds a new set |
| `delivered.keys() or consumed.keys()` | Only the keys 1, 2, 3 | Takes **one of the two**, whole |

`or` doesn't join anything. It returns the first value if it's truthy (here: not empty), and otherwise the second. Supply 4, which is only in `consumed`, would be missing.

**JavaScript comparison:** `or` works like `||`, and `and` like `&&`. For sets, new JavaScript versions have `a.union(b)` and `a.intersection(b)`. The older way is `new Set([...a, ...b])`. In JavaScript, `|` and `&` only work with the bits of numbers. Python does that too when both sides are numbers: `5 | 3` is 7.

**It works with sets and `.keys()`, not with lists:** `[1] | [2]` raises a `TypeError`. Write `set(a) | set(b)`.

**Interview Q:** *What's the difference between `|` and `or` in Python?*

`or` chooses one of two values: the first if it's truthy, otherwise the second. `|` is an operator that depends on the type: a union for sets, a merge for dictionaries, "one of these types" in a type hint.

**Interview Q:** *How do you find the items that two lists have in common?*

`set(a) & set(b)`. It's also fast, because a set finds an item without going through all the others. The order and duplicates are lost.

---

### 14. `list`: Python's array, and what `list[MedicalSupply]` means

A **list** stores several values in one variable, in a fixed order. It's Python's version of a JavaScript array.

| Property | Meaning |
|---|---|
| Ordered | Items keep the order in which they were added |
| Mutable | You can add, change and remove items |
| Indexed | The first item is `items[0]` |
| Allows duplicates | The same value can appear twice |
| Mixed types possible | `["Gloves", 30, True, None]` works, but one type per list is clearer |

**Python and JavaScript side by side:**

| Operation | Python | JavaScript |
|---|---|---|
| Add at the end | `items.append("apple")` | `items.push("apple")` |
| Remove the last item | `items.pop()` | `items.pop()` |
| Length | `len(items)` | `items.length` |
| Is it in there? | `"apple" in items` | `items.includes("apple")` |
| Last item | `items[-1]` | `items.at(-1)` |
| Index too high | `IndexError` | `undefined` |
| Same content? | `[1] == [1]` is `True` | `[1] == [1]` is `false` |
| Empty list in an `if` | Counts as false | Counts as **true** |

The last three are the ones that surprise JavaScript developers.

**In the project, `list` appears twice in one function,** with two different jobs:

```python
# inventory_repository.py (written in one line)
def list_supplies(session: Session) -> list[MedicalSupply]:                                # 1
    return list(session.exec(select(MedicalSupply).order_by(MedicalSupply.id)).all())      # 2
```

**1. `list[MedicalSupply]` is a type hint:** a list whose items are `MedicalSupply` objects. In TypeScript, it's `MedicalSupply[]` or `Array<MedicalSupply>`. Both `list[int]` and `list[float]` are `number[]` there.

**2. `list(...)` is a call:** it makes a new list from anything you can loop over. `list((1, 2, 3))` gives `[1, 2, 3]`, and `list("abc")` gives `['a', 'b', 'c']`. In JavaScript, it's `Array.from(...)`.

**Is `list()` needed after `.all()`?** Not for the program: I checked, and `.all()` already returned a real `list`. It's there for the **type checker**. SQLAlchemy declares the result of `.all()` as a `Sequence`, a more general type that promises only reading. Without `list()`, mypy reported:

```text
Incompatible return value type (got "Sequence[M]", expected "list[M]")
```

(`M` was the model in my small test.) Two correct solutions: keep `list()`, which copies the list, or write `-> Sequence[MedicalSupply]`.

**The hint isn't checked when the program runs:**

```python
numbers: list[int] = [1, 2, 3]
numbers.append("Hello")        # runs: [1, 2, 3, 'Hello']
```

mypy reports it: `Argument 1 to "append" of "list" has incompatible type "str"; expected "int"`.

**Assigning doesn't copy.** After `b = a`, both names point to the same list, as in JavaScript:

```python
a = [1, 2]
b = a               # the same list
c = list(a)         # a copy; also a.copy() or a[:]
b.append(3)
print(a)            # [1, 2, 3]
print(c)            # [1, 2]
```

```mermaid
flowchart LR
    A["a"] --> L1["One list: 1, 2, 3"]
    B["b"] --> L1
    C["c = list(a)"] --> L2["A copy: 1, 2"]
```

The copy is **shallow**: the list is new, but the objects in it are the same ones, like `[...a]` in JavaScript.

**List or tuple?** A tuple, `(1, 2)`, can't be changed after it's made: `'tuple' object does not support item assignment`. Use a list for many items of the same kind, and a tuple for a small, fixed group, such as `(supply_id, total)`.

**Interview Q:** *What's the difference between a list and a tuple?*

A list is mutable: I can add, change and remove items. A tuple is immutable. If its values are immutable too, it can also be a dictionary key, which a list can't.

**Interview Q:** *What's the difference between `b = a` and `b = list(a)`?*

`b = a` gives the same list a second name, so a change through one is visible through the other. `list(a)` makes a new list, but only a shallow copy: the items themselves are shared.

**Interview Q:** *Python doesn't check type hints when it runs. So why write `list[MedicalSupply]`?*

The editor knows the type of each item and suggests its fields, a type checker finds mistakes before the program runs, and the reader sees what the function returns. In FastAPI, the return type of a route is also used to check and document the response.

---

### 15. `Session`, `Session(engine)` and `session`: class, call and object

Three things with almost the same name:

```python
from sqlmodel import Session

with Session(engine) as session:
    supply = session.get(MedicalSupply, 5)
```

| Code | What it is | Where it comes from |
|---|---|---|
| `Session` | The class, a plan for objects | The SQLModel library |
| `Session(engine)` | A call that creates one object | Called in `get_db`, in `database.py` |
| `session` | A variable that holds this object | Created again for each request |
| `engine` | The object passed to the constructor | Created once in `database.py` |

**No `new` in Python.** TypeScript writes `const session = new Session(engine)`. Python calls the class like a function. By convention, class names start with a capital letter and variables with a small one. Python sees `Session` and `session` as two different names.

**Is `session.get()` a built-in function?** No. Built-in functions, such as `print()` and `len()`, are always there, without an import. `get()` is a **method**: a function that belongs to a class and is called on an object.

**Where is `get()` written?** Not in SQLModel. SQLModel's `Session` **inherits** it from SQLAlchemy's `Session`:

```mermaid
flowchart TD
    A["SQLAlchemy Session<br/>get, add, delete, commit, rollback, refresh"] -->|is inherited by| B["SQLModel Session<br/>adds exec"]
    B -->|"Session(engine)"| C["session: one object with all these methods"]
```

I checked what SQLModel's class defines itself: `exec`, plus its own versions of `execute` and `query`. Everything else in the diagram comes from SQLAlchemy. That's why the documentation for `session.get()` is on the SQLAlchemy site.

**To see it yourself:** in VS Code, hold Cmd (Ctrl on Windows) and click on `Session` or `get`. The editor opens the library's code.

**Interview Q:** *What's the difference between a class and an instance?*

The class is the definition: which data and methods the objects have. An instance is one object made from it, with its own data. `Session` is the class, and each request gets its own instance.

**Interview Q:** *What's the difference between a built-in function and a library method?*

A built-in function, such as `len()`, comes with Python and needs no import. A library method belongs to a class from an installed package, and I call it on an object: `session.get(...)`.

---

### 16. Module, package and `__init__.py`

- A **module** is one Python file: `user_models.py`.
- A **package** is a folder of modules: `users/`.
- **`__init__.py`** is a file that runs when its package is first imported. It makes the folder a **regular package**, and it can be empty. People say "dunder init", for *double underscore*.

`from services.api.users.user_models import User` works through the path from left to right. Each `__init__.py` runs before Python goes one level deeper:

```mermaid
flowchart TD
    A["services"] --> B["services/__init__.py"]
    B --> C["api"] --> D["api/__init__.py"]
    D --> E["users"] --> F["users/__init__.py"]
    F --> G["user_models.py"]
    G --> H["Import User class"]
```

(The first three boxes were cut off in my source, so I filled them in from the same pattern.)

**What happens without it?** Since Python 3.3 the import usually still works. The folder is then a **namespace package**. My project is an example: `services/` and `services/api/` have no `__init__.py`, and the API runs. I looked at both kinds:

| | With `__init__.py` | Without |
|---|---|---|
| Name | Regular package | Namespace package |
| Import works | Yes | Yes, if Python can find the folder |
| `services.__file__` | `.../services/__init__.py` | `None` |
| Can run code or re-export names | Yes | No |
| Can be spread over several folders | No | Yes: that's what it was made for |

**So why add it?** It says "this folder is a package on purpose". Some tools need it: a build tool or a test runner may skip a folder without it, or find the wrong name. And each folder needs its **own** file: one in `services/` doesn't count for `services/api/`. Folders without Python code, such as `docs/`, need none.

**Interview Q:** *Is `__init__.py` still required?*

Not for the import itself, since Python 3.3. Without it, the folder is a namespace package. I still add an empty one to each package, because it's clear and some tools expect it.

---

### 17. What to write in `__init__.py`: nothing, or a short list of exports

It has three uses:

**1. Leave it empty.** This is enough for most projects.

**2. Run code once.** I put a `print` in a package and imported three of its modules in one program. It printed **once**. Python remembers loaded modules in `sys.modules` and doesn't run them again.

**3. Re-export names,** so that others can use a shorter import:

```python
# General example: users/__init__.py
from .user_models import User
from .user_schemas import UserRead
from .user_service import get_user_by_id
```

```python
# Without it
from services.api.users.user_models import User
from services.api.users.user_schemas import UserRead

# With it
from services.api.users import User, UserRead
```

**TypeScript comparison:** this is a **barrel file**: `index.ts` with `export { User } from "./userModels"`. The difference is that Python has a fixed moment for it: `__init__.py` **always** runs before any module of the package, even when you import `users.user_models` directly.

**That is also the risk.** Each name in `__init__.py` loads its file, for everyone. This makes the start slower and can create a circular import. In my test, one re-export in `core/__init__.py` broke the import of `user_service.py`, which doesn't use that name at all.

**Interview Q:** *Would you re-export names in `__init__.py`?*

For a library, yes: users get short imports, and I can move files inside without breaking them. Inside an app, I keep it empty and import from the exact file. It's clear where a name comes from, and there are fewer circular imports.

---

### 18. Three files called `models.py`: a later import replaces the earlier one

`import` creates a **variable**. A second import with the same name puts a new value into it:

```python
# General example
from users import models
from inventory import models
from suppliers import models

models.User     # AttributeError: module 'suppliers.models' has no attribute 'User'
```

There is no warning at the import line. Only the last module is left.

| Solution | Code |
|---|---|
| Import the class (most common) | `from users.models import User` |
| Give the module another name | `from users import models as user_models` |
| Use unique file names | `from users import user_models` |

**TypeScript comparison:** `import * as models` twice in one file is an error before the program runs. Python just replaces the first one. A linter such as Ruff can report it.

**Relative imports.** Inside a package, a dot means "this package":

```python
from .user_models import User         # the same folder
from ..core.database import users     # one folder up, then core/
```

They're short, and still work when the whole package gets a new name. But the file must be loaded **as part of its package**. I started one directly:

| Command | Result |
|---|---|
| `python pk/users/rel.py` | `ImportError: attempted relative import with no known parent package` |
| `python -m pk.users.rel` | Works |

**Interview Q:** *What does "attempted relative import with no known parent package" mean?*

The file was started directly, so Python treats it as a single script and doesn't know its package. I run it with `python -m package.module` from the project root, or use an absolute import.

---

### 19. Pydantic Settings: read and check `.env` in one class

`os.getenv` returns text or `None`, so each setting needs its own check. **`BaseSettings`** does it for all of them: it reads the environment and `.env`, converts the types and checks the limits. It's in its own package, `pydantic-settings`.

```python
# core/config.py (shortened)
from pydantic import Field, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

API_DIR = Path(__file__).resolve().parent.parent     # services/api/
REPO_ROOT = API_DIR.parent.parent


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=REPO_ROOT / ".env",   # found from every folder
        env_ignore_empty=True,         # an empty value counts as missing
        extra="ignore",                # .env also holds the RAG settings
    )

    database_url: SecretStr
    tinydb_path: Path = API_DIR / "data" / "healthcore_db.json"
    jwt_secret: SecretStr
    access_token_expire_minutes: int = Field(gt=0)


settings = load_settings()             # runs once, at the first import
```

`load_settings()` calls `Settings()` and turns Pydantic's error into a short message.

**The two paths:** `.resolve()` makes the path absolute, and each `.parent` goes one step up: `config.py` → `core/` → `services/api/`. Two more steps lead to the project root, where `.env` is.

`jwt_secret` is filled from `JWT_SECRET`: upper and lower case don't matter. A field without a default is **required**.

```mermaid
flowchart LR
    A["Environment variables"] -->|first choice| S["Settings()"]
    B[".env file"] -->|second| S
    C["Default in the class"] -->|last| S
    S --> D{"All valid?"}
    D -->|Yes| E["The app starts"]
    D -->|No| F["ValidationError:<br/>the app doesn't start"]
```

**It fails at the start.** A missing `DATABASE_URL` stops the app when it's deployed, not at the first request. And all wrong settings are listed in one message.

**`SecretStr` hides a value when it's printed:**

```python
print(settings.jwt_secret)                       # **********
settings.jwt_secret.get_secret_value()           # the real value
```

**Four traps I found by testing:**

| Trap | What happened | Fix |
|---|---|---|
| Empty `JWT_SECRET=` | Accepted: an empty text is still a text | `env_ignore_empty=True` (used here), or `Field(min_length=32)` |
| Another setting is wrong or missing | The error showed the secret: `input_value={'jwt_secret': 'topsecret...` | A new error without the values (used here), or `hide_input_in_errors=True` |
| `CORS_ORIGINS=http://a,http://b` | `SettingsError`: a list must be JSON | `CORS_ORIGINS=["http://a","http://b"]` |
| App started from another folder | `.env` not found, all required fields missing | Build the path from `__file__` (used here), or always start from the project root |

`env_ignore_empty` stops an empty secret, but not a **weak** one: the project accepts `JWT_SECRET=abc`. Only `min_length` would refuse it.

The second trap surprised me. `SecretStr` protects the finished object, but the error is created before that, from the raw text. Such an error usually ends up in a log.

**TypeScript comparison:** like checking `process.env` with a Zod schema at startup.

**Interview Q:** *How do you manage configuration in a Python API?*

One settings class with Pydantic Settings, filled from environment variables. It checks types and required values when the app starts, so a wrong deployment fails at once. Secrets are `SecretStr`, and the real values are never in Git.

**Interview Q:** *Does `SecretStr` encrypt the secret?*

No. It only hides the value when the object is printed or logged. The real text is in memory, and `get_secret_value()` returns it. It protects from accidents, not from an attacker.

---

### 20. `SupplyDelivery(**data, user_uuid=...)`: into the table object and back

A delivery changes its class three times: request schema, table object, response schema. Two short lines do it.

**In: schema to table object**

```python
# inventory_service.py
delivery = SupplyDelivery(**data.model_dump(mode="json"), user_uuid=user_uuid)
```

`model_dump` makes a dictionary, and `**` turns each key into a **keyword argument**. `user_uuid` is added next to them. It's the same as:

```python
SupplyDelivery(supply_id=1, quantity=100, vendor_name="MedCo", clinic_id=3, user_uuid="e65e...")
```

In `user_uuid=user_uuid`, the left side is the parameter's name, and the right side is the value.

**Out: table object to schema**

```python
# routers/inventory.py
return SupplyDeliveryRead.model_validate(delivery)
```

```mermaid
flowchart TD
    A["Frontend JSON request"] --> B["SupplyDeliveryCreate"]
    B --> C["model_dump(mode='json')"]
    C --> D["Python dictionary"]
    D --> E["Dictionary unpacking **"]
    E --> F["SupplyDelivery"]
    U["Authenticated user ID"] --> F
    F --> G["Database session"]
    G --> H[("Supabase PostgreSQL")]
    H --> I["Refreshed SupplyDelivery object"]
    I --> J["SupplyDeliveryRead.model_validate()"]
    J --> K["SupplyDeliveryRead"]
    K --> L["Frontend JSON response"]
```

**The same key twice: an error in a call, no error in a dictionary**

| Code, when `data` already has a `quantity` | Result |
|---|---|
| `{**data, "quantity": 5}` | `5`: the later one wins, like `{ ...data, quantity: 5 }` in JavaScript |
| `SupplyDelivery(**data, quantity=5)` | `TypeError: ... got multiple values for keyword argument 'quantity'` |

The error is useful here. If someone adds `user_uuid` to the request schema by mistake, the server fails loudly and doesn't pick one of the two values.

**`model_validate(delivery)` or `SupplyDeliveryRead(**delivery.model_dump())`?** After a `refresh`, both gave the same result in my test. The project uses both, for a reason:

| | `Read.model_validate(obj)` | `Read(**obj.model_dump(), extra=...)` |
|---|---|---|
| Reads | The attributes of the object | A dictionary made from it |
| Needs `from_attributes=True` | Yes | No |
| Can add a value that isn't in the table | No | **Yes** |
| Used for | A delivery: every field is in the table | A supply: `current_stock` is calculated |
| After `commit()` without `refresh()` | Works: reading an attribute loads the row again | Fails: `model_dump()` gives `{}`, so every field is missing |

So: `model_validate` when the object has everything, and `**` when I need to add something.

**Interview Q:** *Why `model_validate(delivery)` for a delivery, but `**supply.model_dump()` for a supply?*

A delivery has all the fields of its response schema, so Pydantic can read them from the object. The supply's response also needs `current_stock`, which isn't a column. With `**`, I can pass it as one more argument.

**Interview Q:** *What happens if you pass the same keyword argument twice, once through `**`?*

Python raises a `TypeError`. In a dictionary, the later value wins without a word. So a call is safer when the values must not overwrite each other.

---

### 21. `raise ... from error`, `from None`, or outside `except`

When you raise a new exception while handling another one, Python remembers the first and prints **both**. This is **exception chaining**. There are four ways, and the project uses three of them:

| Code | The log shows | Good for |
|---|---|---|
| `raise New(...)` inside `except` | Both: "During handling of the above exception, another exception occurred" | Often an accident |
| `raise New(...) from error` | Both: "The above exception was the direct cause of ..." | Keeping the cause for the developer |
| `raise New(...) from None` | Only the new one | Hiding a detail that doesn't help |
| `raise New(...)` **after** the `except` block | Only the new one | The first error must not be attached at all |

```python
# inventory_service.py: the database error is useful in the log
except IntegrityError as error:
    session.rollback()
    raise DuplicateSkuError(data.sku) from error

# routers/inventory.py: a normal 409, nothing more to say
except inventory_service.DuplicateSkuError:
    raise HTTPException(status_code=409, detail="...") from None
```

**In `config.py`, the first error is dangerous.** Pydantic's message can contain the secret:

```python
def load_settings() -> Settings:
    try:
        return Settings()
    except ValidationError as error:
        problems = [
            f"{str(problem['loc'][0]).upper()}: {problem['msg']}"
            for problem in error.errors()
        ]
    # Raised outside the `except`, because pydantic's own error can show secret values.
    raise RuntimeError(
        "Check these settings in .env (see .env.example):\n" + "\n".join(problems)
    )
```

It takes only the **name** and the **message** of each problem, never the value.

**Why not simply `from None`?** The normal log is clean then, too. But the old error is only hidden. It's still attached, as `__context__`, and a monitoring tool could read it:

| | Printed | `error.__context__` |
|---|---|---|
| `from None` inside `except` | Only the new error | Still the old error, with the secret |
| `raise` after the block | Only the new error | `None` |

Two details: the `except` block doesn't stop the function here, so the code goes on to the `raise`. And the variable `error` is deleted at the end of the block. That's why `problems` is made inside it.

**JavaScript comparison:** `throw new Error("...", { cause: error })` is like `from error`. JavaScript doesn't chain by itself.

**Interview Q:** *What does `raise X from Y` do?*

It raises `X` and stores `Y` as its cause, so the log shows both. I use it to turn a technical error into one of my own without losing the reason. `from None` hides the first error when it only confuses the reader.

---

### 22. `str()` and `repr()`: for people and for developers

Every object has two text forms:

| | `str(x)` | `repr(x)` |
|---|---|---|
| For | A reader | A developer who looks for a bug |
| `"it"` | `it` | `'it'`, with quotes |
| `date(2026, 12, 27)` | `2026-12-27` | `datetime.date(2026, 12, 27)` |
| `SecretStr("abc")` | `**********` | `SecretStr('**********')` |
| Used by | `print(x)`, `f"{x}"` | `f"{x!r}"`, the Python console, and **inside lists and dictionaries** |

The last point surprises many people: `print([d])` shows `[datetime.date(2026, 12, 27)]`, although `print(d)` shows `2026-12-27`.

**Why `repr` helps when you search for a bug:** `print("30")` and `print(30)` look the same. `repr` shows `'30'` and `30`, so you see that one is text. It also shows a space at the end: `'abc '`.

**In your own class,** you write `__repr__`. If there's no `__str__`, `str()` uses `__repr__` too. Pydantic models have both. For the settings, the test checks `repr`, and I checked that `str` hides the secrets as well.

**JavaScript comparison:** `str` is close to `String(x)`, and `repr` is close to what `console.log` shows for an object, or `JSON.stringify("30")`, which keeps the quotes.

**Interview Q:** *What's the difference between `__str__` and `__repr__`?*

`__str__` is the readable form for users, and `print` uses it. `__repr__` is the exact form for developers, and the console, logs and lists use it. If I write only one, it's `__repr__`, because `str()` falls back to it.

---

### 23. `Settings()` without arguments: where the values come from

`database_url` is required, but the code calls `Settings()` with nothing in the brackets. With a normal Pydantic model, that's an error: `Field required`. It works because `Settings` inherits from **`BaseSettings`**. Its `__init__` collects the values first, and then runs the normal Pydantic check.

1. It looks at the **field names** of the class: `database_url`, `jwt_secret` and so on.
2. For each one, it looks for a variable with the same name. Upper and lower case don't matter, so `DATABASE_URL` fits `database_url`.
3. It converts and checks the values: `"30"` becomes `30`.

| | `BaseModel` | `BaseSettings` |
|---|---|---|
| Checks and converts values | Yes | Yes |
| Values come from | The arguments | Arguments, environment, `.env` |
| Unknown field, by default | Ignored | **Refused** |
| Used for | Requests and responses | Configuration |

**If a value is in several places, the first one in this list wins:**

| Order | Place | My test |
|---|---|---|
| 1 | Argument: `Settings(access_token_expire_minutes=5)` | 5 |
| 2 | Environment variable: 60 | 60, if there's no argument |
| 3 | `.env` file: 30 | 30, if the first two are missing |
| 4 | Default in the class | Only if nothing else is set |

That's why the same code works everywhere: `.env` on my laptop, real environment variables on the server.

**Why `extra="ignore"` is needed here.** The `.env` file also holds the keys of the AI part, such as `LLM_API_KEY`. Without this option, the app didn't start, and the message **showed the key**:

```text
llm_api_key
  Extra inputs are not permitted [type=extra_forbidden, input_value='sk-abc', input_type=str]
```

Only unknown names in the **`.env` file** are refused. The environment always has many other variables, such as `PATH`, and Pydantic doesn't complain about them. The price of `"ignore"`: a typing mistake in the name of an optional setting, such as `TINYDB_PTH`, gives no message, and the default is used.

**When the names differ:**

```python
# General example
db: str = Field(validation_alias="DATABASE_URL")      # another name for one field
model_config = SettingsConfigDict(env_prefix="API_")  # port is read from API_PORT
```

**Interview Q:** *How does `Settings()` know that `DATABASE_URL` belongs to `database_url`?*

`BaseSettings` reads the field names of the class and looks for variables with the same names, in any case. It takes them from the arguments first, then from the environment, then from `.env`, then from the defaults. After that, it's a normal Pydantic check.

---

### 24. `settings = load_settings()`: one object, made by the first import

Three names look alike:

| Name | What it is |
|---|---|
| `Settings` | The class: which settings exist, and their rules |
| `load_settings()` | The function: makes one object, or stops with a clear message |
| `settings` | The object that the other files import |

The last line of `config.py` isn't inside a function. So it runs when the file is **imported** for the first time:

```mermaid
flowchart TD
    A["Start FastAPI application"] --> B["Import main.py"]
    B --> C["A module imports settings"]
    C --> D["Execute config.py"]
    D --> E["Calculate API_DIR and REPO_ROOT"]
    E --> F["Define Settings class"]
    F --> G["Define load_settings function"]
    G --> H["Execute settings = load_settings()"]
    H --> I["Create Settings() instance"]
    I --> J["Read environment variables and .env"]
    J --> K["Apply defaults and convert types"]
    K --> L{"Validation successful?"}
    L -->|Yes| M["Return Settings object"] --> N["Share settings with other modules"] --> O["Continue API startup"]
    L -->|No| Q["Catch ValidationError"] --> R["Extract field names and messages"] --> T["Raise RuntimeError"] --> U["Application startup fails"]
```

In this project, "a module" is `database.py`. It's the first import in `main.py` that needs the settings.

**Everybody gets the same object.** Python runs a module once per process and keeps it in `sys.modules`. I checked it: `database.settings is security.settings` is `True`.

**So a later change isn't seen:**

```python
os.environ["ACCESS_TOKEN_EXPIRE_MINUTES"] = "99"
settings.access_token_expire_minutes          # 30: the old object
load_settings().access_token_expire_minutes   # 99: a new object
```

Two results of this:
- After a change in `.env`, restart the API.
- In a test, `setenv` must come **before** the import, or the test calls `load_settings()` itself.

**The other common way** is a function with a cache. It reads the settings at the first **call**, not at the import:

```python
# General example
@lru_cache
def get_settings() -> Settings:
    return Settings()
```

| | `settings = load_settings()` | `@lru_cache` function |
|---|---|---|
| A wrong setting is found | At the start | At the first call, maybe in a request |
| Importing the file without a `.env` | Fails | Works |
| Other settings in a test | Set the variables before the import | `dependency_overrides`, or `get_settings.cache_clear()` |

This project needs the settings at the import anyway, because `database.py` creates the engine there.

**JavaScript comparison:** `export const settings = loadSettings()` in a module. Node also runs a module once and shares the result.

**Interview Q:** *Your settings are created at module level. How often is `.env` read?*

Once per process, at the first import. Python keeps the module in `sys.modules`, so all files share one object. With four worker processes, it's read four times, once in each. A change needs a restart.

---

### 25. `error.errors()`: Pydantic's problems as a list

A `ValidationError` holds **all** problems, not only the first. `errors()` returns them as a list of dictionaries. For an empty `DATABASE_URL`, an empty `JWT_SECRET` and `-10` minutes, I got three. This is the last one:

```python
{
    "type": "greater_than",
    "loc": ("access_token_expire_minutes",),
    "msg": "Input should be greater than 0",
    "input": "-10",
    "ctx": {"gt": 0},
    "url": "https://errors.pydantic.dev/...",
}
```

| Key | Meaning | Safe to show? |
|---|---|---|
| `type` | A fixed name for the problem, good for code | Yes |
| `loc` | Where: a tuple with the path to the field | Yes |
| `msg` | The text for people | Yes, but a message from your own validator can contain anything |
| `input` | What was sent | **No**: it can be a secret |

For a **missing** field, `input` is the whole input, so it can hold the *other* secrets.

**`config.py` builds one line per problem:**

```python
problems = [
    f"{str(problem['loc'][0]).upper()}: {problem['msg']}"
    for problem in error.errors()
]
"\n".join(problems)
```

```text
("access_token_expire_minutes",)  →  [0]  →  .upper()  →  ACCESS_TOKEN_EXPIRE_MINUTES
```

`"\n".join(problems)` puts a line break between the texts. In JavaScript it's the other way round: `problems.join("\n")`. Python's version accepts only strings: a number in the list gives a `TypeError`.

**Why is `loc` a tuple?** Because a field can be deep inside:

| Problem | `loc` |
|---|---|
| A field of the model | `("jwt_secret",)` |
| `sku` in the second item of a list | `("items", 1, "sku")` |
| A rule for the whole model (`@model_validator`) | `()`, empty |

The number in the second row is the reason for `str(...)`. And the last row is a trap: `loc[0]` on an empty tuple gives an `IndexError`. The project has no such rule today. With one, use `".".join(map(str, problem["loc"]))`, which works for all three.

FastAPI's 422 answer is the same list, with `"body"`, `"path"` or `"query"` in front of `loc`.

**Interview Q:** *How do you turn a Pydantic error into a message for users?*

I loop over `error.errors()` and use only `loc` and `msg`. I leave out `input`, because it can contain passwords. The user sees all problems at once and can fix them in one go.

---

### 26. What the settings check doesn't prove

`DATABASE_URL=hello` and `JWT_SECRET=123` **pass** the check. `SecretStr` only means "a text that is hidden when printed". I started the app with different mistakes to see where each one is found:

| Mistake | Found by | When |
|---|---|---|
| `DATABASE_URL` missing or empty | `config.py` | At the import, with a clear message |
| `ACCESS_TOKEN_EXPIRE_MINUTES` is `0`, `-10` or `soon` | `config.py` | At the import, with a clear message |
| `DATABASE_URL=hello` | `create_engine` in `database.py` | At the import: `Could not parse SQLAlchemy URL` |
| Good URL, but the database doesn't answer | `create_all` in `lifespan` | At the start: `OperationalError` |
| `JWT_SECRET=123` | **Nobody** | Never |

The last one is the dangerous one, because everything seems to work. A short secret can be guessed, and then anybody can sign a token for any user.

**Stricter rules, still hidden when printed:**

```python
# General example
jwt_secret: SecretStr = Field(min_length=32)
database_url: SecretStr

@field_validator("database_url")
@classmethod
def must_be_postgres(cls, value: SecretStr) -> SecretStr:
    if not value.get_secret_value().startswith("postgresql"):
        raise ValueError("must start with postgresql")   # don't put the value in here
    return value
```

**Careful with `PostgresDsn`.** This Pydantic type checks the format of the URL and refuses `hello`. But it isn't a secret type. Printing it showed the password: `PostgresDsn('postgresql://u:pw@localhost:5432/db')`.

**Should the settings check also connect to the database?** Better not. Reading settings should be fast and work without a network, also in tests. The connection is checked at the start, or by a health check.

**Interview Q:** *What does "fail fast" mean for configuration?*

The app checks its settings when it starts and stops if one is wrong. So a bad deployment is seen at once, not by the first user. But a valid format isn't a working value: the database can still be down, and a secret can still be weak. The first needs a connection check, the second a minimum length.

---

### 27. A function that returns `None` but changes its argument

`insert_supply` returns nothing. Still, the service has the new id afterwards:

```python
# inventory_repository.py
def insert_supply(session: Session, supply: MedicalSupply) -> None:
    session.add(supply)
    session.flush()

# in the service
supply = MedicalSupply(...)                             # supply.id is None
inventory_repository.insert_supply(session, supply)     # returns None
supply.id                                               # 1
```

**Python passes the object itself, not a copy.** `supply` in the service and `supply` in the repository are two names for **one** object. `flush()` writes the id into it, so both see it.

```mermaid
flowchart LR
    A["supply<br/>in the service"] --> O["One MedicalSupply object<br/>id: None, then 1"]
    B["supply<br/>in insert_supply"] --> O
```

**Changing the object is not the same as giving the name a new value:**

```python
def change(product):
    product.id = 100          # changes the shared object

def replace(product):
    product = Product()       # only the local name points to a new object
    product.id = 7
```

After `change(p)`, `p.id` is 100. After `replace(p)`, it's unchanged. For numbers and strings, only the second way exists, because they can't be changed. So a function can't change the caller's `int`.

**JavaScript comparison:** exactly the same rule for objects: `function insert(supply) { supply.id = 1 }` changes the caller's object, and `supply = {...}` inside the function doesn't.

**Why return `None`?** It shows: "this function *does* something, it doesn't make something new". Python's own methods follow this rule:

| Changes the object, returns `None` | Returns something new |
|---|---|
| `items.sort()` | `sorted(items)` |
| `items.append(x)` | `items + [x]` |

The typical mistake: `items = items.sort()`. Now `items` is `None`. In the same way, `supply = insert_supply(session, supply)` would lose the supply.

**A required argument can still be `None`:**

| Parameter | Call without it |
|---|---|
| `supply_id: int \| None` (repository) | `TypeError: missing 1 required positional argument: 'supply_id'` |
| `supply_id: int \| None = None` (service) | Works, and means "all supplies" |

`| None` is about the **allowed values**. Only `= None` makes the argument **optional**. The strict version in the repository means that nobody asks for all supplies by accident.

**Interview Q:** *Does Python pass arguments by value or by reference?*

Neither fits exactly. The function gets a reference to the same object, but its parameter is a new name. If it changes the object, the caller sees it. If it assigns something new to the parameter, the caller doesn't. It's often called "pass by object reference".

**Interview Q:** *What's the difference between `x: int | None` and `x: int | None = None`?*

The first must be passed, but may be `None`. The second can be left out. In TypeScript, it's `x: number | null` and `x?: number`.

---

### 28. `User(**record)` or `User(record)`: why the two stars?

```python
# user_service.py
record = user_repository.find_user_by_id(user_id)
return User(**record) if record else None
```

A Pydantic model takes its values **by name**. `**record` opens the dictionary and passes each key as a named argument:

```python
User(**record)
# the same as
User(id=record["id"], email=record["email"], role=record["role"], ...)
```

`User(record)` passes **one** value without a name: the whole dictionary. Pydantic doesn't know which field that should be:

```text
TypeError: BaseModel.__init__() takes 1 positional argument but 2 were given
```

(The "1" is `self`, the new object. The "2" are `self` and your dictionary.)

| Code | Result |
|---|---|
| `User(**record)` | A checked `User` |
| `User.model_validate(record)` | The same `User`, **without stars**: this method expects the whole dictionary |
| `User(record)` | `TypeError` |
| `User(*record)` | `TypeError`: one star passes only the **keys** |

**The stars aren't a Pydantic feature.** They work with every function, and the function decides what it needs. `users.insert(data)` has no stars, because `insert` wants one dictionary.

**Why `if record else None`?** The search can give `None`, and `None` can't be opened:

```text
User(**None)    TypeError: Value after ** must be a mapping, not NoneType
```

**JavaScript comparison:** a class constructor often takes one object, `new User(record)`, so no spread is needed. That's why `User(record)` looks right at first. `User.model_validate(record)` is closest to it, or `UserSchema.parse(record)` in Zod.

**Interview Q:** *Why `User(**record)` and not `User(record)`?*

A Pydantic model accepts only named arguments. `**` turns each key of the dictionary into one. If I want to pass the dictionary as it is, I use `User.model_validate(record)`, which gives the same result.

**Interview Q:** *What's the difference between `*` and `**` in a call?*

`*` opens a list or tuple into arguments by position. `**` opens a dictionary into arguments by name. With `*` on a dictionary, I'd pass only its keys.

---

### 29. Save and load: the full circle of an object

A JSON file can't hold a Python object. So the project converts it in both directions:

```python
user_repository.insert_user(user.model_dump(mode="json"))    # save
User(**record)                                               # load
```

```mermaid
flowchart LR
    A["User Object"] -->|model_dump| B["Dictionary"]
    B -->|insert| C[("TinyDB")]
    C -->|get| D["Dictionary"]
    D -->|User construction| E["User Object"]
```

| Word | Direction | Here |
|---|---|---|
| **Serialization** | Object → a form you can store or send | `model_dump(mode="json")` |
| **Deserialization** | Stored form → object | `User(**record)`, which also **checks** the values |

**Is it the same user at the end?** I saved one and loaded it: `loaded == user` is `True`, but `loaded is user` is `False`. It's a new object with the same values. `role` is a `Role` again, and `created_at` is a `datetime` again.

**Only the right dump can be saved:**

| Given to `insert` | Result |
|---|---|
| `user.model_dump(mode="json")` | Saved |
| `user.model_dump()` | `TypeError: Object of type datetime is not JSON serializable` |
| `user.model_dump_json()` | `ValueError: Document is not a Mapping`: it's text, not a dictionary |

After both errors, the file was unchanged and still readable.

**The circle can break without an error.** `SecretStr` hides its value, also in the JSON dump:

```python
# General example
class Account(BaseModel):
    password: SecretStr

Account(password="hello").model_dump(mode="json")   # {'password': '**********'}
```

If you save that, the real value is lost: only stars are in the database. Here it's no problem, because `User` stores a hash as a normal `str`.

**JavaScript comparison:** `JSON.stringify` and `JSON.parse`. But there, a `Date` comes back as a **string**, and nothing checks the data. You need a schema such as Zod for the second half. `User(**record)` does both.

**Interview Q:** *What are serialization and deserialization?*

Serialization turns an object into a form that can be stored or sent, such as JSON. Deserialization builds the object again from it. The second direction should also validate, because the stored data may be old or changed by hand.

**Interview Q:** *How do you test that saving and loading loses nothing?*

With a round trip: create an object, save it, load it, and compare the two with `==`. This finds a type that doesn't come back correctly, or a hidden value that was saved as stars.

---

### 30. `orders.sort(key=lambda order: order.created_at, reverse=True)`

```python
# inventory_service.py
orders.sort(key=lambda order: order.created_at, reverse=True)
```

| Part | Meaning |
|---|---|
| `orders.sort(...)` | Changes this list, and returns `None` |
| `key=` | A function that gives the value to compare, for **one** item |
| `lambda order: order.created_at` | This function, written in place, without a name |
| `reverse=True` | Largest first. For dates: newest first |

A **lambda** is a small function with one expression. The result is returned without the word `return`. The same with `def`:

```python
def get_created_at(order):
    return order.created_at

orders.sort(key=get_created_at, reverse=True)      # no () after the name
```

**Why is a `key` needed?** Python doesn't know which order is "smaller". Without it: `TypeError: '<' not supported between instances of 'OrderRead' and 'OrderRead'`.

**Python and JavaScript do it differently:**

| | Python | JavaScript |
|---|---|---|
| The function gets | One item | Two items, `a` and `b` |
| It returns | The value to compare | A negative number, 0 or a positive number |
| Newest first | `reverse=True` | `b` before `a` |
| Without a function | Compares the values: `[2, 10]` | Compares them **as text**: `[10, 2]` |

```ts
orders.sort((a, b) => new Date(b.created_at).getTime() - new Date(a.created_at).getTime());
```

**Sort by two values** with a tuple. The first counts, and the second decides when the first is equal:

```python
# General example: largest quantity first, then by name
items.sort(key=lambda item: (-item.quantity, item.name))
```

**Equal values keep their old order.** This is called a **stable** sort, also with `reverse=True`. So two orders with exactly the same time stay as they were: the delivery first, because the service adds deliveries first.

**Two traps with real data:**

| The values contain | Error |
|---|---|
| A `None` | `TypeError: '<' not supported between instances of 'NoneType' and 'int'` |
| Dates with and without a time zone | `TypeError: can't compare offset-naive and offset-aware datetimes` |

Here both are impossible: `created_at` is required, and always has a time zone.

**Why sort in Python and not with `order_by`?** The orders come from two queries. `order_by` could sort each one, but the joined list would still be mixed up. For one table, let the database sort.

**Interview Q:** *What is a lambda, and when do you use `def` instead?*

A function without a name, with one expression. I use it for something short that's needed once, such as a sort key. If it needs several steps, a test or a name that explains it, I write a `def`.

**Interview Q:** *What does it mean that Python's sort is stable?*

Items with equal keys keep the order they had before. So I can sort by name first and then by date, and within one date, the names are still sorted.

---

### 31. JSON, dictionary, schema, table object: one supply in four forms

The words sound alike, and `mode="json"` makes it worse. The same supply exists in four forms on its way to the database:

| Form | What it is | How I read the name | Its job |
|---|---|---|---|
| JSON | **Text** | Not possible before parsing | Travels over HTTP |
| `MedicalSupplyCreate` | Pydantic object | `data.name` | Checks the request |
| `dict` | Python dictionary | `supply_data["name"]` | Carries the values from one class to the other |
| `MedicalSupply` | SQLModel object | `supply.name` | Becomes one row |

```python
# The steps in one function. In the project, add is in the repository.
supply_data = data.model_dump(mode="json")     # schema -> dictionary
supply = MedicalSupply(**supply_data)          # dictionary -> table object
session.add(supply)
session.commit()                               # table object -> row
```

```mermaid
flowchart TD
    A["React Frontend — JSON text"] --> B["FastAPI — Parse and validate"]
    B --> C["MedicalSupplyCreate — Pydantic object"]
    C --> D["model_dump(mode='json') — Python dictionary"]
    D --> E["MedicalSupply(**supply_data) — SQLModel object"]
    E --> F["session.add() and session.commit()"]
    F --> G["Supabase PostgreSQL — Database row"]
```

**Is the supply saved as JSON?** No. PostgreSQL saves a **row**, with one value in each column. The dictionary lives only in memory, for a moment. (The users are different: TinyDB really writes a JSON file.)

**`mode="json"` doesn't return JSON.** It returns a dictionary whose values would fit into JSON:

| Call | Type | `category` in the result |
|---|---|---|
| `data.model_dump()` | `dict` | `<SupplyCategory.PPE: 'ppe'>` |
| `data.model_dump(mode="json")` | `dict` | `'ppe'` |
| `data.model_dump_json()` | `str` | `"category":"ppe"`, inside one long text |

**Why not go directly from the schema to the database?** They are two classes with two jobs. The schema checks values but has no table. The table object has a table but doesn't check values. The wrong form fails at once:

| Code | Error |
|---|---|
| `session.add(data)` | `UnmappedInstanceError: Class '...MedicalSupplyCreate' is not mapped` |
| `MedicalSupply(**data.model_dump_json())` | `TypeError: Value after ** must be a mapping, not str` |

**Is `mode="json"` required here?** I tried it without. PostgreSQL stored the same `ppe`, because these enums are also strings (`str, Enum`). The difference was in Python: until the next `refresh`, `supply.category` was an enum member, although the model says `str`. With `mode="json"`, it's plain text from the start. For TinyDB, the mode is needed as soon as there's a date.

**JavaScript comparison:**

| JavaScript | Python |
|---|---|
| `JSON.stringify(obj)` gives text | `model_dump_json()` |
| A plain object `{ name: "..." }` | `model_dump()`, a dictionary |
| `new MedicalSupply({ ...supplyData })` | `MedicalSupply(**supply_data)` |

**Interview Q:** *Is a Python dictionary the same as JSON?*

No. JSON is text in a fixed format. A dictionary is an object in memory, and it can hold values that JSON doesn't have, such as a `datetime`. `json.dumps` turns a dictionary into JSON, and `json.loads` turns it back.

**Interview Q:** *What's the difference between `model_dump(mode="json")` and `model_dump_json()`?*

The first returns a dictionary with JSON-safe values, so I can still unpack it with `**`. The second returns finished JSON text, for sending or writing to a file.

---

### 32. `supply_ids[sku] = supply.id`: a dictionary to look things up

The seed script creates six supplies and then their deliveries. A delivery needs the supply's **id**, but the example data only knows the **sku**. A dictionary remembers which id belongs to which sku:

```python
# seed_inventory.py (shortened)
supply_ids = {}
for name, sku, category, unit, country in SUPPLIES:
    data = MedicalSupplyCreate(name=name, sku=sku, category=category, unit=unit, country=country)
    supply = MedicalSupply(**data.model_dump(mode="json"))
    inventory_repository.insert_supply(session, supply)     # add and flush
    supply_ids[sku] = supply.id                             # write

for sku, quantity, clinic_id, vendor_name in DELIVERIES:
    data = SupplyDeliveryCreate(
        supply_id=supply_ids[sku],                          # read
        quantity=quantity,
        clinic_id=clinic_id,
        vendor_name=vendor_name,
    )
```

**Read the line from right to left:** take `supply.id`, and store it in `supply_ids` under the key `sku`. `sku` has no quotes, so it's a **variable**: Python uses its value, for example `"HCR-PPE-001"`. With quotes, `supply_ids["sku"]` would use the same key `sku` in every round, and only the last id would be left. If the ids start at 1:

```text
start      {}
round 1    {"HCR-PPE-001": 1}
round 2    {"HCR-PPE-001": 1, "HCR-PPE-002": 2}
round 3    {"HCR-PPE-001": 1, "HCR-PPE-002": 2, "HCR-WND-001": 3}
```

| Position of `supply_ids[sku]` | Meaning |
|---|---|
| Left of `=` | **Write**: add the key, or replace its value |
| Anywhere else | **Read**: `KeyError` if the key is missing |

**Where does `supply.id` come from, before any commit?** From `flush()`, inside `insert_supply`. It sends the `INSERT`, and PostgreSQL answers with the new id. I watched it for each supply:

| Moment | `supply.id` | Another session sees |
|---|---|---|
| Before `insert_supply` | `None` | No supplies |
| After `flush()` | A number | Still no supplies |
| After the one `commit()` at the end | The same number | All six |

```mermaid
flowchart LR
    A["MedicalSupply<br/>id = None"] -->|"add and flush"| B["PostgreSQL<br/>makes the id"]
    B --> C["supply.id = 1"]
    C -->|"write"| D["supply_ids<br/>HCR-PPE-001: 1"]
    D -->|"read"| E["SupplyDeliveryCreate<br/>supply_id = 1"]
```

**Why not simply write `supply_id=1`?** Because the ids don't always start at 1. I made two test inserts, ran the script, deleted the rows, and let one run fail and roll back. The next run gave the gloves id **15**: PostgreSQL doesn't reuse old numbers. The dictionary still gave each delivery the right supply. A fixed `1` failed with `Key (supply_id)=(1) is not present in table "medicalsupply"`.

**A typo in the example data.** I added a delivery for `HCR-PPE-999`. `supply_ids[sku]` stopped with `KeyError: 'HCR-PPE-999'`, and nothing was saved, because the only `commit()` is at the end. So `[sku]` is better than `.get(sku)` here: a missing key is a mistake, and the error names it.

**JavaScript comparison:** `supplyIds[sku] = supply.id` looks the same. Two things differ:

| | Python `dict` | JavaScript object |
|---|---|---|
| Missing key | `KeyError` | `undefined`, and the code goes on |
| `supplyIds.sku` | `AttributeError` | Works, but reads the key `"sku"`, not the variable |

The closest match in JavaScript is a `Map`: `supplyIds.set(sku, supply.id)` and `supplyIds.get(sku)`.

**Interview Q:** *Why do you build a dictionary first, and don't search the list each time?*

A dictionary finds a key directly, however many entries it has. Searching a list means going through it again for every order. With one dictionary, I go through the supplies once, and then each lookup is fast.

**Interview Q:** *Your seed script needs the ids of rows it has just created. How do you get them?*

I flush after each insert, so the database makes the id while the transaction stays open. I keep the ids in a dictionary, under a value I know, such as the sku. One commit at the end saves everything or nothing. I never write the ids by hand, because they differ between databases.
