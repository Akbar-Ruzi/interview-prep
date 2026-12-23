# Python Interview Notes: Supplier Directory API

> **Source:** project, HealthCore "Supplier Directory, Lightweight Storage API" (4Geeks Academy, started December 2026).
> **Stack:** Python 3.15, Pydantic 2, FastAPI, TinyDB 4.9, uv.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Storing Data in Light Databases* course notes, which cover `ValidationError`, extra fields, `model_dump()` vs `model_dump_json()` and Python project setup.
> Snippets come from `services/api/models.py` and `services/api/database.py`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it.

## Contents

**Enums and comprehensions**
1. `class Status(str, Enum)`: a fixed set of string values
2. Using a string enum: models, logic, conversions, `model_dump()`
3. `[c.value for c in Category]`: a plain list from an enum

**Pydantic request models**

4. A request schema is not a database model
5. `ConfigDict(str_strip_whitespace=True)`: trim every string
6. `Field(...)` limits: `min_length`, `gt`, `ge`, `lt`, `le`
7. Optional fields: `str | None` vs `str | None = None`
8. `@field_validator(mode="before")`: check the raw input
9. `@model_validator(mode="after")`: rules across fields
10. `field_validator` vs `model_validator`, and the order they run in
11. `model_dump(mode="json")`: JSON-ready data for storage
12. `class SupplierOut(SupplierCreate)`: model inheritance
13. Gotcha: an output model inherits the input model's validators

**General Python**

14. `os.getenv("X") or default`, and `Path(__file__).parent`
15. `**dict` unpacking: the later key wins
16. A leading underscore: `_with_id`
17. `if x:` vs `if x is not None:`
18. Type hints aren't enforced at runtime
19. `x if condition else y`: a conditional expression

Pydantic ↔ Zod cheat sheet at the end.

---

## Enums and comprehensions

### 1. `class Status(str, Enum)`: a fixed set of string values

An **Enum** is a class whose members are a fixed set of named values. Inheriting from **both `str` and `Enum`** (multiple inheritance) makes each member a real string too:

- `str` gives the type: each member behaves like a string.
- `Enum` gives the allowed values: only `"active"` and `"suspended"` exist.

```python
from enum import Enum


class Status(str, Enum):
    ACTIVE = "active"
    SUSPENDED = "suspended"
```

**Why it's needed.** With `status: str`, Pydantic checks only the *type*, so `"hello"` passes. With `status: Status`, it checks the *allowed values* too:

```python
# General example
class Supplier(BaseModel):
    name: str
    status: Status

Supplier(name="MedLine", status="active")  # OK: Status.ACTIVE
Supplier(name="MedLine", status="hello")   # ValidationError: Input should be 'active' or 'suspended'
```

Values are case-sensitive: `"ACTIVE"` is rejected too.

**Only `Enum` vs `str, Enum`:**

| Check | `class Status(Enum)` | `class Status(str, Enum)` |
|---|---|---|
| `Status.ACTIVE == "active"` | `False` | `True` |
| `Status.ACTIVE.value == "active"` | `True` | `True` |
| `isinstance(Status.ACTIVE, str)` | `False` | `True` |
| `json.dumps({"s": Status.ACTIVE})` | `TypeError: not JSON serializable` | `{"s": "active"}` |

The last row is why `str, Enum` suits APIs: members go into JSON and TinyDB (a JSON file) as plain strings.

**Gotcha:** `str(Status.ACTIVE)` and `f"{Status.ACTIVE}"` give `"Status.ACTIVE"`, not `"active"`. Use `.value` when you build text. Python 3.11+ also has `StrEnum`, whose `str()` returns `"active"`.

**TypeScript comparison:** `enum Status { ACTIVE = "active", SUSPENDED = "suspended" }` looks the same, but TypeScript checks only at compile time, while Pydantic checks real data **at runtime**.

**Interview Q:** *Why use an Enum instead of a plain `str` for a field like `status`?*

A `str` accepts any text, so typos like `"activ"` would be stored. An Enum limits the field to fixed values, and Pydantic rejects anything else (FastAPI returns 422). It also gives one place to define the values, and named constants (`Status.ACTIVE`) instead of magic strings.

**Interview Q:** *Why inherit from both `str` and `Enum`?*

So each member is also a real string: `Status.ACTIVE == "active"` is `True`, and it serialises to JSON as `"active"`. A plain `Enum` member isn't equal to its value and can't go into `json.dumps`.

**Interview Q:** *What does `f"{Status.ACTIVE}"` print for a `str, Enum`?*

`Status.ACTIVE`, not `active`. Use `Status.ACTIVE.value`, or `StrEnum` (Python 3.11+).

**Interview Q:** *When would you use `str`, `Enum`, `str, Enum`, or `int, Enum`?*

`str` for open text (names, addresses). `Enum` for named values used only inside your code. `str, Enum` for a fixed set of strings that travel through APIs and JSON. `int, Enum` for a fixed set of numbers, like priority levels.

---

### 2. Using a string enum: models, logic, conversions, `model_dump()`

The same class is used in every layer, so the values are defined once.

```python
class SupplierCreate(BaseModel):
    status: Status                      # rejects any other value

if supplier.status == Status.ACTIVE:    # a named constant, not a magic string
    ...

suppliers.search(Query().status == Status.ACTIVE.value)   # TinyDB stores the plain value
```

```python
Status("active")    # Status.ACTIVE: look up by value
Status["ACTIVE"]    # Status.ACTIVE: look up by name
Status("paused")    # ValueError: 'paused' is not a valid Status
```

**Interview Q:** *What's the difference between `Status("active")` and `Status["ACTIVE"]`?*

`Status("active")` looks up a member by its **value**, `Status["ACTIVE"]` by its **name**. Both return `Status.ACTIVE`. A wrong value raises `ValueError`, a wrong name raises `KeyError`.

**Interview Q:** *A model has `status: Status`. What does `model_dump()` return for it?*

The enum member: `{'status': <Status.ACTIVE: 'active'>}`. `model_dump(mode="json")` returns the plain value: `{'status': 'active'}` (see concept 11).

**Interview Q:** *A route saves `{"status": body.status.value}`. Why `.value`, and would `body.status` also work?*

Pydantic turns `"suspended"` into `Status.SUSPENDED`; `.value` is the plain string `"suspended"`. Here `body.status` would also work: a `str, Enum` member is a real string, so it is saved to the JSON file as `"suspended"` (checked by running). With a plain `Enum` it would fail with `TypeError: not JSON serializable`. `.value` makes it clear that a plain string is stored, and keeps working if the enum changes.

---

### 3. `[c.value for c in Category]`: a plain list from an enum

A **list comprehension** builds a list from a loop in one expression: `[expression for item in iterable]`. Looping over an enum class gives its members in order. Each member has a `.name` (`MEDICAL_SUPPLIES`) and a `.value` (`"medical_supplies"`).

```python
class Category(str, Enum):
    MEDICAL_SUPPLIES = "medical_supplies"
    LABORATORY_SERVICES = "laboratory_services"
    PHARMACEUTICAL = "pharmaceutical"
    # ... 7 more, copied word for word from the briefing

VALID_CATEGORIES = [c.value for c in Category]
VALID_STATUSES = [s.value for s in Status]   # ['active', 'suspended']
```

The same as a normal loop:

```python
VALID_CATEGORIES = []
for c in Category:
    VALID_CATEGORIES.append(c.value)
```

JavaScript: `categories.map(c => c.value)`; for a TypeScript string enum, `Object.values(Category)`.

Building the list from the enum follows **DRY** and keeps a **single source of truth**: add a category to the enum, and the list includes it. Pydantic doesn't need the list (it validates `list[Category]` directly); it's a helper for `in` checks, seed data or a `GET /categories` endpoint.

**Interview Q:** *What is a list comprehension, and when would you use one?*

A short way to build a list from a loop: `[expression for item in iterable]`, optionally with `if condition`. Use it for simple map or filter steps; switch to a normal loop when the logic needs several steps.

**Interview Q:** *Why build `VALID_CATEGORIES` from the enum instead of writing the list out?*

One source of truth. A hand-written copy can drift: validation would accept a new value, but the dropdown wouldn't show it.

**Interview Q:** *What's the difference between a member's `.name` and `.value`?*

`.name` is the Python identifier (`"MEDICAL_SUPPLIES"`). `.value` is the stored data (`"medical_supplies"`). APIs and databases use `.value`.

---

## Pydantic request models

### 4. A request schema is not a database model

A **request schema** describes and validates the data a client must send. `SupplierCreate` is the body of `POST /suppliers`.

```python
class SupplierCreate(BaseModel):
    """Body of POST /suppliers. The server sets id and updated_at, never the client."""

    model_config = ConfigDict(str_strip_whitespace=True)

    name: str = Field(min_length=1)
    country: Country
    categories: list[Category] = Field(min_length=1)
    monthly_rate: float = Field(gt=0)
    currency: Currency
    status: Status
    compliance_agreement: ComplianceAgreement | None = None
    contract_renewal_date: date | None = None
    contact_email: str | None = None  # plain text: the briefing sets no email format rule
    notes: str | None = None
```

Its 4 jobs: define the shape of the data, check types and allowed values, enforce business rules, and stop invalid data before it reaches the database. `id` and `updated_at` are not in it: the server creates them.

**TypeScript comparison:** a TypeScript `type` plus a Zod schema in one.

**Interview Q:** *Is a Pydantic request model the same as a database model?*

No. It's a **validation contract** between the client and the API: it decides which data may enter the app. The database stores more (an `id`, timestamps) and may be shaped differently.

---

### 5. `ConfigDict(str_strip_whitespace=True)`: trim every string

`model_config` sets options for the whole model. `str_strip_whitespace=True` removes spaces at the start and end of every string field, like JavaScript's `.trim()`, **before** the other rules run.

| Client sends | Stored value |
|---|---|
| `"  MedLine  "` | `"MedLine"` |
| `"  a@b.com "` | `"a@b.com"` |
| `"   "` | `""`, so `min_length=1` rejects it |

**Interview Q:** *Why does `str_strip_whitespace` matter for a required name?*

`min_length=1` alone accepts `"   "`. Trimming first turns it into `""`, which then fails. It also stops near-duplicates like `"MedLine"` and `"MedLine "`.

---

### 6. `Field(...)` limits: `min_length`, `gt`, `ge`, `lt`, `le`

```python
name: str = Field(min_length=1)                     # at least 1 character
categories: list[Category] = Field(min_length=1)    # at least 1 item
monthly_rate: float = Field(gt=0)                   # greater than 0
```

| Parameter | Meaning | Operator |
|---|---|---|
| `gt` | greater than | `>` |
| `ge` | greater than or equal | `>=` |
| `lt` | less than | `<` |
| `le` | less than or equal | `<=` |
| `min_length` / `max_length` | length of a string **or** a list | `len()` |

`categories: list[Category]` has two rules: the list can't be empty, and every item must be a valid `Category`. `[]` and `["electronics"]` both fail.

**Interview Q:** *What's the difference between `gt=0` and `ge=0`?*

`gt=0` is strictly greater, so `0` fails; `ge=0` allows `0`. A monthly rate uses `gt=0`.

**Interview Q:** *What does `min_length` check on a list?*

The number of items: `Field(min_length=1)` rejects `[]`.

---

### 7. Optional fields: `str | None` vs `str | None = None`

| Part of `notes: str \| None = None` | Meaning |
|---|---|
| `str` | accepts a string |
| `\| None` | also accepts `null` |
| `= None` | the default if the field is left out |

TypeScript: `notes?: string | null`. The **default** makes a field optional, not the `| None`:

```python
# General example
class A(BaseModel):
    notes: str | None          # required, but may be None

A()            # ValidationError: missing
A(notes=None)  # OK
```

**Interview Q:** *In Pydantic v2, what's the difference between `x: str | None` and `x: str | None = None`?*

The first is **required** but may be `null`; leaving it out gives a `missing` error. The second is **optional**: leaving it out sets `None`.

---

### 8. `@field_validator(mode="before")`: check the raw input

A **field validator** is a custom function for one field. `mode="before"` runs it on the **raw** input, before Pydantic converts it to the field's type.

```python
DATE_PATTERN = re.compile(r"^\d{4}-\d{2}-\d{2}$")

@field_validator("contract_renewal_date", mode="before")
@classmethod
def date_must_be_yyyy_mm_dd(cls, value):
    """Only None or a 'YYYY-MM-DD' string. The date type then rejects impossible dates."""
    if value is None:
        return value
    if not isinstance(value, str) or not DATE_PATTERN.fullmatch(value):
        raise ValueError("contract_renewal_date must use the format YYYY-MM-DD")
    return value
```

- `re.compile` builds the pattern once. `^\d{4}-\d{2}-\d{2}$` means 4 digits, dash, 2 digits, dash, 2 digits, and nothing else.
- `@classmethod`: the function gets the class (`cls`), because no instance exists yet.
- Raising `ValueError` becomes a validation error (FastAPI: 422).

Two layers of checks:

| Input | 1. Format (`re`) | 2. Real date (`date` type) |
|---|---|---|
| `"2027-06-15"` | pass | pass |
| `"06/15/2027"` | fail | not run |
| `"2027-02-30"` | pass | fail: *day value is outside expected range* |
| `20270615` (a number) | fail | not run |

Why `before`: on its own, Pydantic's `date` type also accepts a number (read as a timestamp) and full datetime strings.

**Interview Q:** *What's the difference between `mode="before"` and `mode="after"` in a field validator?*

`before` gets the raw input and runs before type conversion; `after` gets the converted value. Use `before` to restrict the **input format**, `after` to check the **converted value** (for example "the date is in the future").

**Interview Q:** *Why does a field validator need `@classmethod`?*

It runs while the model is being built, before an instance exists, so it receives the class.

---

### 9. `@model_validator(mode="after")`: rules across fields

A **model validator** checks the whole model, so it can compare fields. `mode="after"` runs after every field passed its own checks, so `self` is a validated model.

```python
CURRENCY_BY_COUNTRY = {Country.USA: Currency.USD, Country.UK: Currency.GBP}

@model_validator(mode="after")
def currency_must_match_country(self):
    expected = CURRENCY_BY_COUNTRY[self.country]
    if self.currency != expected:
        raise ValueError(f"{self.country.value} suppliers must use {expected.value}")
    return self
```

`"USA"` and `"GBP"` are each valid; only the **combination** breaks the rule. The FastAPI 422 for `UK` + `USD`:

```
msg: "Value error, UK suppliers must use GBP"
loc: ["body"]
```

The error points at the whole body, not one field.

**Interview Q:** *When do you need a model validator instead of a field validator?*

When a rule depends on more than one field: country ↔ currency, start date before end date, password and confirm password.

**Interview Q:** *What must a `mode="after"` model validator return?*

The model itself, `return self`. In Pydantic 2.14, forgetting it shows a `UserWarning` ("A custom validator is returning a value other than `self`"), and other ways of validating may not support it.

---

### 10. `field_validator` vs `model_validator`, and the order they run in

| | `@field_validator` | `@model_validator` |
|---|---|---|
| Scope | one field | the whole model |
| Purpose | rules for one field | relationships between fields |
| In this project | date format | country ↔ currency |
| Mode used here | `before` | `after` |
| Receives | `cls, value` | `self` (in `after` mode) |
| Returns | the field value | the model (`self`) |
| Error location | that field | the whole body |

**Interview Q:** *In what order does Pydantic run validation?*

For each field: `before` field validators, then type conversion and `Field` limits, then `after` field validators. When every field is valid, `after` model validators run, which is why they can trust each field.

---

### 11. `model_dump(mode="json")`: JSON-ready data for storage

`model_dump()` keeps Python objects: `country` stays `Country.UK`, the date stays a `date`. `model_dump(mode="json")` gives JSON-safe values: `"UK"`, `"2027-06-15"`. TinyDB writes a JSON file, so store the JSON mode.

```python
data = supplier.model_dump(mode="json")
data["updated_at"] = datetime.now(timezone.utc).isoformat()
```

**Interview Q:** *Why use `model_dump(mode="json")` before saving to a JSON store?*

The plain dump contains enum members and `date` objects, which JSON can't store. `mode="json"` turns them into strings.

---

### 12. `class SupplierOut(SupplierCreate)`: model inheritance

The class in brackets is the **parent**. The **child** gets everything the parent has: its fields, its `model_config` and its validators. It only writes what is new.

```python
class SupplierCreate(BaseModel):         # parent: request body
    model_config = ConfigDict(str_strip_whitespace=True)

    name: str = Field(min_length=1)
    country: Country
    # ... 8 more fields and 2 validators


class SupplierOut(SupplierCreate):       # child: response body
    id: int
    updated_at: datetime
```

```mermaid
flowchart TD
    parent["<b>SupplierCreate</b><br/>Parent class: request body<br/><br/>name, country, categories, monthly_rate,<br/>currency, status, compliance_agreement,<br/>contract_renewal_date, contact_email, notes<br/><br/>+ model_config<br/>+ @field_validator, @model_validator"]
    child["<b>SupplierOut</b><br/>Child class: response body<br/><br/>Everything from SupplierCreate<br/><br/><b>+ id: int</b><br/><b>+ updated_at: datetime</b>"]

    parent -->|"is inherited by"| child
```

So `SupplierOut` has 12 fields: 10 inherited and 2 of its own. The two new ones have no default, so they are required.

**TypeScript comparison:** like `interface SupplierOut extends SupplierCreate`. The difference: a TypeScript interface disappears at runtime, while a Pydantic child also inherits validation that runs on real data.

**Interview Q:** *What does `class SupplierOut(SupplierCreate)` do, and why use it?*

It's class inheritance. `SupplierOut` gets all the fields, config and validators of `SupplierCreate`, and adds `id` and `updated_at`, which the server creates. The shared fields and rules are written once, so a change to the parent reaches both models.

---

### 13. Gotcha: an output model inherits the input model's validators

```python
class SupplierOut(SupplierCreate):   # the response model
    id: int
    updated_at: datetime
```

`SupplierOut` inherits **every validator**, including the date check, which accepts only `None` or a **string**:

```python
SupplierOut(id=1, updated_at=now, **supplier.model_dump())
# ValidationError: contract_renewal_date must use the format YYYY-MM-DD
#   (model_dump() made it a date object)

SupplierOut(id=1, updated_at=now, **supplier.model_dump(mode="json"))
# OK: the date is the string "2026-01-31" again
```

Fixes: let the validator also accept a real date (`isinstance(value, date)`), or put shared fields in a base class and keep input-only rules in the input model.

**Interview Q:** *Your output model inherits from the input model. What can go wrong?*

The input validators run on the output too. A rule written for raw client data ("must be a `YYYY-MM-DD` string") can reject the server's own valid data (a `date` object).

---

## General Python

### 14. `os.getenv("X") or default`, and `Path(__file__).parent`

```python
load_dotenv()   # reads .env into environment variables

DEFAULT_DB_PATH = Path(__file__).parent / "data" / "healthcore_db.json"
TINYDB_PATH = Path(os.getenv("TINYDB_PATH") or DEFAULT_DB_PATH)
TINYDB_PATH.parent.mkdir(parents=True, exist_ok=True)
```

| Expression | Meaning |
|---|---|
| `__file__` | the path of the current Python file |
| `Path(__file__).parent` | its folder |
| `/ "data"` | `pathlib` joins paths with `/` |
| `mkdir(parents=True)` | also create missing parent folders |
| `mkdir(exist_ok=True)` | no error if it already exists |

`database.py` sits in `services/api/`, so the default path ends up here:

```
services/
└── api/
    ├── database.py              ← __file__
    └── data/                    ← created by mkdir() if missing
        └── healthcore_db.json   ← DEFAULT_DB_PATH (TinyDB creates the file)
```

Which path is used:

```mermaid
flowchart TD
    start["os.getenv(#quot;TINYDB_PATH#quot;)"]
    check{"Is an environment path provided?"}
    env["Use environment path"]
    default["Use DEFAULT_DB_PATH"]

    start --> check
    check -->|Yes| env
    check -->|No| default
```

JavaScript: `process.env.TINYDB_PATH || DEFAULT_DB_PATH`.

```python
os.environ["E"] = ""
os.getenv("E", "default")   # ''
os.getenv("E") or "default" # 'default'
```

**Interview Q:** *What's the difference between `os.getenv("X", "d")` and `os.getenv("X") or "d"`?*

The default argument is used only when `X` is **missing**. `or` also replaces an **empty** value, because `''` is falsy.

**Interview Q:** *Why build a path from `__file__` instead of writing `"data/db.json"`?*

A relative path depends on the folder you run the program **from**. `Path(__file__).parent` always points to the file's own folder.

---

### 15. `**dict` unpacking: the later key wins

`**doc` copies every key-value pair into a new dict, like JavaScript's spread `{ id, ...doc }`. When two keys have the same name, **the later one wins**:

```python
x = {"id": 999, "name": "X"}

{"id": 1, **x}["id"]   # 999: x's "id" overwrites
{**x, "id": 1}["id"]   # 1:   the last key wins
```

**Interview Q:** *In `{"id": 1, **data}`, what if `data` also has an `"id"` key?*

The later key wins, so `data["id"]` replaces `1`. Put the value that must win last: `{**data, "id": 1}`. JavaScript's spread works the same way.

---

### 16. A leading underscore: `_with_id`

```python
def _with_id(doc: Document) -> dict:
    """TinyDB keeps the id outside the document: add it as `id`."""
    return {"id": doc.doc_id, **doc}
```

**Interview Q:** *What does a leading underscore on a function name mean?*

"Private by convention": an internal helper of this module. Python doesn't block access, but linters, IDEs and `from module import *` treat it as internal.

---

### 17. `if x:` vs `if x is not None:`

```python
def get_supplier(supplier_id: int) -> dict | None:
    doc = suppliers.get(doc_id=supplier_id)
    return _with_id(doc) if doc else None     # ternary: doc ? withId(doc) : null
```

`if doc` tests **truthiness**. A TinyDB document is a dict, so an **empty** one is falsy:

```python
bool(Document({}, doc_id=5))   # False → would wrongly count as "not found"
```

**Interview Q:** *What's the difference between `if x:` and `if x is not None:`?*

`if x:` is false for `None` **and** every empty or zero value (`{}`, `[]`, `""`, `0`). `if x is not None:` is false only for `None`. Use it when you mean "exists".

---

### 18. Type hints aren't enforced at runtime

```python
# General example
def f(a: int) -> dict:
    return "not a dict"

f("x")   # runs fine: 'not a dict'
```

Hints help the editor and tools like `mypy` or Pyright, which check **before** running. Pydantic and FastAPI are the exception: they read the hints on purpose to validate data.

**Interview Q:** *Does Python enforce type hints?*

No. They're for people and tools. At runtime nothing checks them, unless a library such as Pydantic reads them.

**Interview Q:** *Compare Python type hints with TypeScript types.*

Both are checked by a tool beforehand (`tsc`, `mypy`) and ignored at runtime. TypeScript usually refuses to build on a type error; Python runs anyway. Runtime validation needs Zod in TypeScript, or Pydantic in Python.

---

### 19. `x if condition else y`: a conditional expression

A **conditional expression** picks one of two values in a single line. It's Python's version of the ternary operator `condition ? x : y`.

```python
return database.list_suppliers(
    country=country.value if country else None,
    category=category.value if category else None,
)
```

It's the same as:

```python
if country:
    country_value = country.value
else:
    country_value = None
```

The order differs from JavaScript: the value comes **first**, then the condition.

| Python | TypeScript |
|---|---|
| `country.value if country else None` | `country ? country.value : null` |
| | `country?.value ?? null` (optional chaining) |

The condition is needed because the filter is optional: `country` can be `None`, and `None.value` raises `AttributeError: 'NoneType' object has no attribute 'value'`. `if country` tests truthiness (see concept 17); here that's safe, because an enum member is always truthy.

**Interview Q:** *What is Python's equivalent of JavaScript's `a ? b : c`?*

`b if a else c`: the value when the condition is true, then the condition, then the other value. Use it for a short choice between two values; use a normal `if` block for anything longer.

**Interview Q:** *Does Python have optional chaining like `country?.value`?*

No. Use a conditional expression (`country.value if country else None`) or `getattr(country, "value", None)`.

---

## Pydantic ↔ Zod cheat sheet

| Pydantic | Zod |
|---|---|
| `class X(BaseModel)` | `z.object({...})` |
| `name: str` | `z.string()` |
| `Field(min_length=1)` | `.min(1)` |
| `Field(gt=0)` | `.positive()` |
| Enum field | `z.enum([...])` |
| `list[Category]` | `z.array(Category)` |
| `str \| None = None` | `.nullable().optional()` |
| `str_strip_whitespace=True` | `.trim()` |
| `@field_validator(mode="before")` | `z.preprocess()` |
| `@model_validator(mode="after")` | `.refine()` / `.superRefine()` on the object |
