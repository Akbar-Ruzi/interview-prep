# Database Interview Notes: Storing Data in Light Databases

> **Source:** course lesson, "Storing Data in Light Databases" (4Geeks Academy, December 2026). Every snippet is from my exercise for it, shortened where needed.
> **Stack:** TinyDB 4.9.
> Snippets marked **Planned fix** show the fix I would make. They aren't in the exercise yet.
> For each concept: what it is, the code, and a likely interview question.
> **Only new knowledge.** Builds on: *StackMeet* (MongoDB), which covers document databases in practice and why a unique index beats "check, then insert".

## Contents

- [TinyDB](#tinydb)
  1. What TinyDB is, and when to use a light database
  2. Inserting: `insert` and `insert_multiple`
  3. Querying with `Query`: `search`, `get`, `&`, `|`, `exists()`
  4. Updating: `update` and its argument order
  5. `insert` vs `upsert`: avoiding duplicates
  6. Removing records: `remove`
- [Seeding data](#seeding-data)

  7. Seeders: filling the database with starting data

---

## TinyDB

### 1. What TinyDB is, and when to use a light database

TinyDB is a small **document database** written in pure Python. It stores Python dictionaries ("documents") in a single JSON file, with no server to install or run. Each document gets an integer ID (`doc_id`), and documents live in tables. The default table is `_default`.

```python
from tinydb import TinyDB

db = TinyDB("db.json", indent=4)  # indent=4 only makes the file readable
```

The file on disk:

```json
{
    "_default": {
        "1": { "name": "Ana", "email": "ana@mail.com" }
    }
}
```

**Interview Q:** *When would you choose TinyDB, and when wouldn't you?*

Use it for small apps, prototypes, scripts, tests and local tools: it needs no setup, and the data is easy to read. Don't use it when you have many concurrent users or a lot of data. It rewrites the whole JSON file on every write, has no indexes, and isn't safe for several processes writing at once. Then use SQLite, PostgreSQL or MongoDB.

**Interview Q:** *How does a document database differ from a relational one?*

A document database stores flexible, self-contained records (like JSON) with no fixed schema, so two documents can have different fields. A relational database stores rows in tables with a fixed schema and links tables with foreign keys and joins.

---

### 2. Inserting: `insert` and `insert_multiple`

`insert` adds one document and returns its new ID. `insert_multiple` adds a list and returns a list of IDs.

```python
contact_id = db.insert({"name": "Ana", "email": "ana@gmail.com"})
print(contact_id)  # 1

contacts = [
    {"name": "Juan", "age": 25, "city": "Rockville", "email": "juan@mail.com"},
    {"name": "Maria", "age": 35, "city": "Madrid", "email": "maria@mail.com"},
]
ids = db.insert_multiple(contacts)  # [2, 3]
```

**Interview Q:** *TinyDB has no schema. What problem does that cause?*

Nothing stops bad data. My database ended up with contacts missing an email, and even a `{"color": "red"}` record in the same table as the contacts. Queries then have to handle missing fields. The fix is to validate before storing (see "Pydantic as a schema layer" in the Python notes for this course).

---

### 3. Querying with `Query`: `search`, `get`, `&`, `|`, `exists()`

`Query()` creates an object you use to describe conditions on fields.

- `search(condition)` returns a **list** of all matches (an empty list if none match).
- `get(condition)` returns the **first** match, or `None`.
- `get(doc_id=3)` fetches one document by its ID.

```python
from tinydb import Query

Contact = Query()

adults = db.search(Contact.age >= 18)
others = db.search(Contact.city != "Madrid")

# Combine conditions with & (and) and | (or). The parentheses are required.
madrid_adults = db.search((Contact.age >= 18) & (Contact.city == "Madrid"))
ana_or_madrid = db.search((Contact.name == "Ana") | (Contact.city == "Madrid"))

with_email = db.search(Contact.email.exists())  # only documents that have the field

akbar = db.get(Contact.name == "Akbar")
if akbar:
    print("found Akbar:", akbar)
else:
    print("Akbar not found")  # get() returned None

record = db.get(doc_id=3)
```

**Interview Q:** *Why use `&` and `|` instead of `and` and `or`?*

Python's `and` and `or` can't be overloaded, so a library can't change what they do. TinyDB overloads the `&` and `|` operators to combine query conditions. Because `&` and `|` bind more tightly than `==` and `>=`, each condition needs its own parentheses.

**Interview Q:** *What's the difference between `search` and `get`?*

`search` returns a list of every match. `get` returns a single document or `None`, so always check for `None` before using the result.

---

### 4. Updating: `update` and its argument order

`update(fields, condition)` changes the matching documents and returns a list of their IDs. **The new data comes first and the condition second.**

```python
updated_ids = db.update({"email": "ana.new@mail.com"}, Contact.name == "Ana")
print(updated_ids)  # [1, 2]: both Ana records were changed

db.update({"email": "ana.new@gmail.com"}, doc_ids=[2])  # update by ID
```

**The bug I hit.** I wrote the arguments the other way round:

```python
db.update(Contact.name == "Ana", {"email": "ana.new@mail.com"})
# TypeError: 'dict' object is not callable
```

TinyDB calls the second argument like a function on each document to test the condition. A dictionary can't be called, which explains the confusing error message.

**Interview Q:** *Why does an update return a list?*

A condition can match many documents, and `update` changes all of them. The list of IDs tells you how many were changed. An empty list means nothing matched.

---

### 5. `insert` vs `upsert`: avoiding duplicates

`insert` never checks whether a record already exists, so running my script repeatedly added Ana again each time. `upsert(document, condition)` **updates** the matching documents, or **inserts** the document if nothing matches.

```python
Contact = Query()
contact = {"name": "Ana", "email": "ana@gmail.com"}

ids = db.upsert(contact, Contact.email == contact["email"])
# First run: inserts and returns [1]. Later runs: update and return [1].
```

**Interview Q:** *How do you prevent duplicate records?*

Match on a field that should be unique, such as email, then upsert, or check with `search` and insert only when nothing is found. TinyDB has no unique constraints, so this is the application's job. In a real database, a unique index is safer, because "check, then insert" can race when two requests run at once (see "A unique index beats check, then insert" in the StackMeet MongoDB notes).

**Interview Q:** *When is `insert` still the right choice?*

When every write should be a new record, such as log entries, orders or events.

---

### 6. Removing records: `remove`

`remove` deletes the matching documents and returns their IDs. Like `update`, it accepts a condition or `doc_ids`.

```python
removed = db.remove(Contact.name == "Ana")  # every Ana
db.remove(doc_ids=[3])                      # one document by ID
```

**Interview Q:** *What's risky about `remove` with a condition?*

It deletes **every** match, not just the first one. Run the same condition through `search` first to see what will be deleted, or delete by `doc_ids` when you mean one specific record.

---

## Seeding data

### 7. Seeders: filling the database with starting data

A **seeder** is a script that fills the database with starting data: realistic but fake (no real personal information), matching the schema, and the same every run. It gives everyone the same data for development, testing, demos and onboarding, without typing records by hand.

**My seeder.** It empties the database with `truncate()`, then validates and inserts each contact with the shared Pydantic model:

```python
# src/store_data/seed.py
from tinydb import TinyDB

from store_data.models import Contact


def main():
    db = TinyDB("contacts.json", indent=4)

    db.truncate()

    seed_data = [
        {"name": "Alice", "email": "alice@example.com"},
        {"name": "Bob", "email": "bob@example.com"},
        {"name": "Charlie", "email": "charlie@example.com"},
    ]

    for item in seed_data:
        contact = Contact(**item)
        db.insert(contact.model_dump())

    print(f"Seeded {len(seed_data)} contacts into the database.")


if __name__ == "__main__":
    main()
```

I run it with `uv run seed`, defined in `pyproject.toml` (the uv equivalent of a pipenv `[scripts]` entry):

```toml
[project.scripts]
seed = "store_data.seed:main"
```

**Running it many times still leaves 3 contacts.** Each run does the same two steps: empty the database, then insert Alice, Bob and Charlie. Without `truncate()`, each run would add another copy: 6 contacts, then 9, then 12.

**Another way: upsert.** Instead of emptying the database, match each contact on its email and update or insert it:

```python
ContactQuery = Query()
for item in seed_data:
    contact = Contact(**item)
    db.upsert(contact.model_dump(), ContactQuery.email == contact.email)
```

| Seeders | Migrations |
|---|---|
| Add **data** | Change the **structure** (tables, columns, indexes) |
| For development, testing and demos | For evolving the schema over time, in every environment |
| Can run many times, if idempotent | Run once per schema version |

Run a seeder when starting a project, after clearing the database, when setting up a new environment, and before a demo.

**Interview Q:** *What's the difference between a seeder and a migration?*

A migration changes the database's structure, such as adding a column, and runs once per version, in every environment including production. A seeder adds data, mainly for development and testing.

**Interview Q:** *How do you make a seeder safe to run more than once?*

Make it idempotent: running it again gives the same result. Match each record on a unique field and upsert it, as above, or clear the seeded data before inserting it again. A seeder that only calls `insert` creates duplicates on every run.

**Interview Q:** *You run your seeder five times. How many contacts are in the database, and why?*

Three, the same as after one run. The seeder calls `truncate()` first, so every run starts from an empty database and inserts the same 3 contacts. Getting the same result however many times it runs makes it **idempotent**.

**Interview Q:** *Should a seeder use `truncate()` or `upsert`?*

`truncate()` is simpler and gives an exact, known state, but it deletes **everything** in the table, including records added by hand. When I seeded, a contact I'd created through the API disappeared. `upsert` keeps other records and updates the seeded ones, but it never removes old seed records that are no longer in the list. Either way, never point a seeder that truncates at a production database.

**Interview Q:** *Should seed data come from real users?*

No. Use fake data, written by hand or generated with a library like Faker. Real personal data in development and test environments is a privacy and security risk.
