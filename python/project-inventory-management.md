# Python Interview Notes: Inventory Management

> **Source:** project, HealthCore "Inventory Management with ORM & Dual Database" (4Geeks Academy, Milestone 5, started December 2026).
> **Stack:** Python 3.12, SQLModel, FastAPI.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Securing the API* Python notes, which cover type hints with `Annotated`, decorators and custom exceptions; and this project's backend notes, which cover `get_db` as a FastAPI dependency.
> The first four concepts explain one small function, `get_db` in `database.py`. The last one is about `created_at` in `inventory_models.py`. I ran every example. The outputs shown come from those runs, on a temporary PostgreSQL database.

## Contents

1. `with` and context managers: closing things for sure
2. Generator functions: `yield` pauses, `return` ends
3. `Iterator[Session]`: the return type of a generator
4. `get_db` by hand, step by step
5. `default` or `default_factory`: pass the function, don't call it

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
