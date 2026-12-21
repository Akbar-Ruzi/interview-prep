# Database Interview Notes: Supplier Directory API

> **Source:** project, HealthCore "Supplier Directory, Lightweight Storage API" (4Geeks Academy, started December 2026).
> **Stack:** TinyDB 4.9, Python 3.15.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Storing Data in Light Databases* course notes, which cover what TinyDB is and when to use it, `insert`, `Query` with `&` and `|`, `search` vs `get`, `update`, `upsert` and `remove`; and the *StackMeet* MongoDB notes, which covers why a unique index beats "check, then insert".
> Snippets come from `services/api/database.py`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it.

## Contents

1. TinyDB's structure, in SQL terms
2. `doc_id` lives outside the document: returning it in an API
3. Querying a list field: `.any()` vs `.all()`
4. One function for every combination of optional filters
5. Check `contains` before `update`
6. When to move from TinyDB to a real database

---

### 1. TinyDB's structure, in SQL terms

```json
{
  "suppliers": {
    "1": {
      "name": "MedLine",
      "country": "USA",
      "categories": ["medical_supplies", "pharmaceutical"]
    }
  }
}
```

| TinyDB | SQL equivalent |
|---|---|
| database (the JSON file) | database |
| table (`suppliers`) | table |
| document (`{"name": ...}`) | row |
| `doc_id` (`"1"`) | primary key |
| field (`name`, `country`) | column |

```
healthcore_db.json                 ← database
├── suppliers                      ← table (now)
│   ├── "1": { name, country, … }  ← doc_id "1" → document
│   └── "2": { name, country, … }
├── users                          ← table (later, same file)
└── profiles                       ← table (later, same file)
```

One file can hold several tables: this project keeps `suppliers` now and adds `users` later, in the same file. `TinyDB(path, indent=2)` only formats the file so people can read it.

**Interview Q:** *Map TinyDB's terms to SQL terms.*

A TinyDB file is a database, a table is a table, a document is a row, `doc_id` is the primary key, and a field is a column. Unlike SQL, documents have no fixed schema, so two documents in one table can have different fields.

---

### 2. `doc_id` lives outside the document: returning it in an API

TinyDB stores the id as the document's **key** in the file (`"1"`), not inside its data. A returned `Document` is a `dict` subclass with an extra `doc_id` **attribute**:

```python
doc = suppliers.get(doc_id=1)
doc               # {'name': 'MedLine', 'country': 'USA', ...}   no "id" key
doc.doc_id        # 1
"doc_id" in doc   # False: an attribute, not a key
```

`doc_id` is TinyDB's own name: `insert()` returns it (an `int`), and `get(doc_id=...)` takes it. The API must return the id, so a helper copies it in:

```python
from tinydb.table import Document

def _with_id(doc: Document) -> dict:
    """TinyDB keeps the id outside the document: add it as `id`."""
    return {"id": doc.doc_id, **doc}
```

```mermaid
flowchart TD
    original["<b>Original document</b><br/>{ #quot;name#quot;: #quot;MedLine#quot;, #quot;country#quot;: #quot;USA#quot; }"]
    docid["doc.doc_id = 1"]
    withid["_with_id(doc)"]
    returned["<b>Returned dictionary</b><br/>{ #quot;id#quot;: 1, #quot;name#quot;: #quot;MedLine#quot;, #quot;country#quot;: #quot;USA#quot; }"]

    original --> docid --> withid --> returned
```

**Gotcha:** if a stored document ever contained its own `"id"` key, it would overwrite the real one, because the later key wins (`{"id": 1, **{"id": 999}}` gives `999`). `{**doc, "id": doc.doc_id}` is the safer order.

**Interview Q:** *Where does TinyDB keep a document's id, and how do you return it from an API?*

Outside the document data: it's the key in the JSON file, and the `doc_id` attribute on a returned `Document`. Copy it into the dict before returning, for example `{**doc, "id": doc.doc_id}`.

---

### 3. Querying a list field: `.any()` vs `.all()`

`categories` is a **list** field. `.any([...])` matches if the list contains **at least one** of the values; `.all([...])` matches only if it contains **every one**.

```python
has_category = Supplier.categories.any([category])
```

JavaScript: `supplier.categories.includes(category)`. Checked with two documents, `c = ["a", "b"]` and `c = ["a"]`:

| Query | Matches |
|---|---|
| `Q.c.any(["b", "z"])` | 1 |
| `Q.c.all(["a", "b"])` | 1 |
| `Q.c.any(["a"])` | 2 |

**Interview Q:** *How do you query a list field in TinyDB?*

`Query().field.any([values])` matches if the list contains at least one value; `.all([values])` only if it contains all of them.

---

### 4. One function for every combination of optional filters

```python
Supplier = Query()

def list_suppliers(country: str | None = None, category: str | None = None) -> list[dict]:
    """All suppliers, or only those matching the given country and/or category (AND)."""
    condition = None
    if country:
        condition = Supplier.country == country
    if category:
        has_category = Supplier.categories.any([category])
        condition = has_category if condition is None else condition & has_category
    docs = suppliers.all() if condition is None else suppliers.search(condition)
    return [_with_id(doc) for doc in docs]
```

`Supplier.country == country` only **builds** a condition, like a SQL `WHERE` clause waiting to be used. Nothing is searched until `search()` runs.

| Country | Category | Query |
|---|---|---|
| no | no | `all()` |
| yes | no | country only |
| no | yes | category only |
| yes | yes | country **AND** category |

```mermaid
flowchart TD
    start["condition = None"]
    c1{"country given?"}
    setc["condition = country matches"]
    c2{"category given?"}
    addc["condition = category matches<br/>or condition AND category matches"]
    c3{"condition is None?"}
    all["suppliers.all()"]
    search["suppliers.search(condition)"]

    start --> c1
    c1 -->|yes| setc --> c2
    c1 -->|no| c2
    c2 -->|yes| addc --> c3
    c2 -->|no| c3
    c3 -->|yes| all
    c3 -->|no| search
```

SQL equivalent of the last row: `SELECT * FROM suppliers WHERE country = 'UK' AND 'medical_supplies' IN categories`.

**Interview Q:** *How would you write one function that handles every combination of optional filters?*

Start with no condition, add a condition for each filter given, and combine them with AND. Run `all()` if nothing was added, otherwise `search(condition)`. One function covers all four cases without repeated query code.

---

### 5. Check `contains` before `update`

```python
def update_supplier(supplier_id: int, fields: dict) -> dict | None:
    if not suppliers.contains(doc_id=supplier_id):
        return None                                  # the route turns this into a 404
    suppliers.update(fields, doc_ids=[supplier_id])  # changes only the given fields
    return get_supplier(supplier_id)                 # update() returns ids, not the document
```

```mermaid
flowchart TD
    request["update_supplier(1, { monthly_rate: 2500 })"]
    exists{"suppliers.contains(doc_id=1)?"}
    none["return None<br/>route sends 404"]
    update["update only monthly_rate<br/>other fields stay the same"]
    back["return get_supplier(1)<br/>route sends 200 with the new data"]

    request --> exists
    exists -->|no| none
    exists -->|yes| update --> back
```

```
Before update_supplier(1, {"monthly_rate": 2500})    After
┌──────────────────────────┐                         ┌──────────────────────────┐
│ id: 1                    │                         │ id: 1                    │
│ name: MedLine            │         ───▶            │ name: MedLine            │
│ country: USA             │                         │ country: USA             │
│ monthly_rate: 2000       │                         │ monthly_rate: 2500       │
└──────────────────────────┘                         └──────────────────────────┘
                                                      only the given field changed
```

**Interview Q:** *Why check `contains` before `update`?*

To tell "not found" apart from "updated". An update on a missing id silently changes nothing, so without the check the API would return 200 instead of 404.

---

### 6. When to move from TinyDB to a real database

TinyDB rewrites the whole file on every write and has no indexes, no unique constraints (so this project's `supplier_exists(name, country)` duplicate check is only a check in code, and case-sensitive), no transactions and no safe concurrent writes. Fine for a small internal tool; not for a large healthcare system.

**Interview Q:** *When would you move from TinyDB to a real database, and how hard is it?*

When you need many concurrent writers, a lot of data, fast indexed queries, unique constraints, transactions or relations between tables. With a data access layer, the move means rewriting one module (`database.py`); the routes don't change.
