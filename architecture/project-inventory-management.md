# Architecture Interview Notes: Inventory Management

> **Source:** project, HealthCore "Inventory Management with ORM & Dual Database" (4Geeks Academy, Milestone 5, started December 2026): one FastAPI app with users, suppliers, inventory, login and an AI knowledge base.
> **Stack:** Python, FastAPI, SQLModel, TinyDB, Qdrant.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Securing the API* architecture notes, which cover layers, coupling and cohesion, circular imports, folders by type or by feature, and KISS and YAGNI; the *Supplier Directory API* backend notes, which cover the data access layer; and this project's Python notes, which cover `__init__.py`, imports and Pydantic Settings.
> **Most of the plan in this file is now done:** `core/`, `inventory/`, `users/`, `auth/` and `suppliers/` exist. The `knowledge/` folder is still a plan. Where the text says "today", it means the flat layout before the move. I tested the claims on a copy with temporary data.

## Contents

1. A hybrid structure: features, central `routers/` and `core/`
2. Modular monolith: one app with clear parts inside
3. Two choices: where routers live, and prefixes in file names
4. What belongs in `core/`, and `utils.py` vs `config.py`
5. The repository pattern: one file per feature for the queries
6. Which layer may import which
7. The same structure doesn't mean the same code
8. `users/` and `auth/`: where to cut between two features
9. Keep the AI pipeline independent of the API
10. Moving files safely, and the path that breaks silently

---

### 1. A hybrid structure: features, central `routers/` and `core/`

Files can be grouped by **type** (all models together) or by **feature** (everything about inventory together). A **hybrid** structure mixes both: the business code is grouped by feature, and the HTTP code and shared code each have one folder.

```text
services/api/
├── main.py
├── core/                       shared by every feature
│   ├── config.py
│   ├── database.py
│   ├── dependencies.py
│   ├── security.py
│   └── utils.py
├── routers/                    all HTTP endpoints
│   ├── auth.py
│   ├── inventory.py
│   ├── knowledge.py
│   ├── suppliers.py
│   └── users.py
├── inventory/                  one feature
│   ├── inventory_models.py
│   ├── inventory_schemas.py
│   ├── inventory_service.py
│   └── inventory_repository.py
├── users/                      the same four kinds of files
├── suppliers/
├── auth/
└── knowledge/
```

(Each folder also has an `__init__.py`.)

```mermaid
flowchart TD
    FE["Frontend / Postman"] --> MAIN["main.py<br/>FastAPI Application"]
    MAIN --> R["routers/"]
    R --> RA["auth.py"] --> FA["auth/"]
    R --> RU["users.py"] --> FU["users/"]
    R --> RI["inventory.py"] --> FI["inventory/"]
    R --> RS["suppliers.py"] --> FS["suppliers/"]
    R --> RK["knowledge.py"] --> FK["knowledge/"]
    R --> CORE["core/<br/>Shared Infrastructure"]
    CORE --> DEP["dependencies.py"]
    CORE --> SEC["security.py"]
    CORE --> DB["database.py"]
    CORE --> CFG["config.py"]
    DB --> T[("TinyDB")]
    DB --> S[("Supabase / PostgreSQL")]
```

The diagram shows only the routers using `core/`. The features use it too: `user_service.py` needs `security.py`.

**What each file in a feature answers:**

| File | Question |
|---|---|
| `*_models.py` | How is the data represented inside the app? |
| `*_schemas.py` | What data can enter and leave the API? |
| `*_service.py` | Which business rules apply? |
| `*_repository.py` | How is the data read and saved? |

**A class goes by its job, not by its name.** Today `user_models.py` holds `User`, but also `UserCreate`, `UserRead` and `Token`. The last three describe requests and responses, so they are schemas and would move to `user_schemas.py` and `auth_schemas.py`. The database doesn't decide this: TinyDB users need the split as much as PostgreSQL tables.

**React comparison:** `features/inventory/` with its own `types.ts` and `services.ts`. One file is a mirror image: `api.ts` **sends** requests, and `router.py` **receives** them.

**Interview Q:** *How do you organise a FastAPI project with several areas?*

I group business code by feature: models, schemas, service and repository for inventory sit in one folder. Shared code, such as the database connection and security, is in `core/`. The routers can sit in each feature or in one folder. I keep them together, so all endpoints are easy to find.

---

### 2. Modular monolith: one app with clear parts inside

A **monolith** is one application that is deployed as a whole. In a **modular monolith**, the inside is split into modules with clear borders, such as `inventory/` and `users/`.

| | Plain monolith | Modular monolith | Microservices |
|---|---|---|---|
| Deployed as | One app | One app | Many small apps |
| Borders between areas | None: any file calls any file | Folders and import rules | The network |
| A call to another area | A function call | A function call to its service | An HTTP request or a message |
| One transaction across areas | Easy | Easy, if they share a database | Hard |
| Scaled | As a whole | As a whole | Each app alone |

**The border must be real.** Folders alone don't make modules. The rule is: a feature calls another feature's **service**, never its repository or tables. For example, `auth_service` asks `user_service.get_user_by_email()` and doesn't query the users itself.

**Don't mix up two words:** a **monorepo** is one *repository* with many projects. A **monolith** is one *deployed app*. My repo is a monorepo, and its API is a monolith.

**Interview Q:** *Why not start with microservices?*

They add network calls, separate deployments and data in several places. A small team pays that cost before it has the problem they solve. A modular monolith gives clear borders now, and a module can become its own service later, if it needs its own scaling or its own team.

---

### 3. Two choices: where routers live, and prefixes in file names

Both options work for each choice. What matters is to choose one and use it everywhere.

**Where do the routers live?**

| | One `routers/` folder | A `router.py` in each feature |
|---|---|---|
| Find all endpoints | Easier | Look in each feature |
| Find all files of one feature | Two folders | Easier: one folder |
| Remove a feature or move it out | Two places | One folder |
| My project | Already has this | Needs more moving |

**Do file names repeat the feature?**

| | `inventory/inventory_models.py` | `inventory/models.py` |
|---|---|---|
| Import path | Longer, repeats a word | Shorter |
| Editor tabs and search | Each name is unique | Many tabs called `models.py` |
| Importing two whole modules | No clash | Needs `as`, or the second replaces the first |

I keep the prefixes, because unique names are easier to find. The usual argument against them is DRY (Don't Repeat Yourself). But DRY is about repeated **knowledge**, such as the same rule written in two places. A repeated word in a file name breaks nothing.

**Interview Q:** *Does `inventory/inventory_models.py` break DRY?*

No. DRY means that each piece of knowledge has one place, so that a change is made once. A file name isn't logic. It's a style choice: longer paths, but names that are easy to search for.

---

### 4. What belongs in `core/`, and `utils.py` vs `config.py`

`core/` holds code that **several features share** and that knows nothing about one feature's business rules.

| Function | Place | Why |
|---|---|---|
| `get_db()` | `core/database.py` | Every feature with tables needs it |
| `get_current_user()` | `core/dependencies.py` | Many routers use it |
| `verify_password()`, `create_access_token()` | `core/security.py` | Security tools |
| `authenticate_user()` | `auth/auth_service.py` | A login rule, not a tool |
| `get_stock_by_supply()` | `inventory/inventory_service.py` | Only about inventory |

**The risk:** `core/` turns into a drawer for everything. "It can be reused" isn't enough. Ask: *does more than one feature use it today?* If not, it stays in its feature.

**`utils.py` and `config.py` do different jobs:**

| | `utils.py` | `config.py` |
|---|---|---|
| Holds | Small helper **functions** | **Settings**: values that change per environment |
| Example | `current_utc_timestamp()` | `DATABASE_URL`, `JWT_SECRET`, allowed origins |
| Reads `.env` | No | Yes, and it's the only file that does |

Before, the settings were read in two files: `database.py` read `DATABASE_URL` and `TINYDB_PATH`, and `security.py` read `JWT_SECRET` and the token lifetime. Since the move, `config.py` reads all of them, and the other files import `settings`. A missing `JWT_SECRET` now stops the app at the start. Before, the app started, and the error came only when someone logged in.

**Interview Q:** *What is wrong with a big `utils.py`?*

Its name says nothing about its content, so unrelated functions collect there. It has low cohesion, and many files depend on it. I keep only small general helpers in it, and put a helper for one feature inside that feature.

---

### 5. The repository pattern: one file per feature for the queries

A **repository** is the layer that reads and saves the data of one feature. The rest of the app calls functions such as `insert_supplier()` and doesn't see the queries.

It's the same idea as the data access layer, but split. Before, `database.py` did three jobs:

```text
database.py before                    After the split

connections (TinyDB, engine, get_db)  →  core/database.py
insert_supplier, list_suppliers, ...  →  suppliers/supplier_repository.py
insert_user, find_user_by_email, ...  →  users/user_repository.py
```

**Service or repository?** The repository answers "how is it stored?". The service answers "what are the rules?".

```python
# users/user_repository.py: raw data in, raw data out
def find_user_by_id(user_id: str) -> dict | None:
    return users.get(UserRecord.id == user_id)


# users/user_service.py: turns the record into a checked object
def get_user_by_id(user_id: str) -> User | None:
    record = user_repository.find_user_by_id(user_id)
    return User(**record) if record else None
```

**Registering a user, through all layers:**

```mermaid
flowchart TD
    A["POST /register"] --> B["Router"]
    B --> C["User Service"]
    C --> D["Normalize email"]
    D --> E["Repository<br/>find_user_by_email"]
    E --> F[("TinyDB")]
    F --> G{"User exists?"}
    G -->|Yes| H["Raise duplicate email error"]
    G -->|No| I["Generate UUID and hash password"]
    I --> J["Repository insert_user"]
    J --> K[("TinyDB")]
    K --> L["Return user to service"]
    L --> M["Return public user response"]
```

My code differs in three points:

- The address is `POST /users`.
- The email is normalized **before** the service, by a validator in the `UserCreate` schema. `find_user_by_email` expects that: its docstring says "already lowercased by the caller". The login normalizes the email in the service, because its form has no such schema.
- The service returns the `User` that it built itself, and doesn't use the value that `insert_user` returns. The router's `response_model=UserRead` then removes the hash.

**In the project, inventory works this way now:**

```mermaid
flowchart TD
    A["Client / Frontend"] -->|HTTP Request| B["Router<br/>inventory.py"]
    B --> C["Service<br/>inventory_service.py"]
    C --> D["Repository<br/>inventory_repository.py"]
    D --> E["SQLModel / SQLAlchemy"]
    E --> F[("Supabase PostgreSQL")]
```

| Work | Layer |
|---|---|
| Load all supplies, find one by id | Repository |
| Insert a delivery | Repository |
| Add up the delivered or consumed quantity in SQL | Repository |
| Current stock = delivered − consumed | Service |
| Is there enough stock? | Service |
| When to commit or roll back | Service |
| Turn "not found" into a 404 | Router |

**`SUM` is in the repository, but the minus is in the service.** The sum is a question to one table. "Stock is what came in minus what went out" is a rule of the business. It would stay true with another database.

**The router doesn't skip a layer.** To check that a supply exists, it calls `inventory_service.get_supply`, although that function only passes the call on to the repository. The price is a one-line function. The gain: a later rule, such as "hide archived supplies", has one place.

**Creating a supplier, after the split:**

```mermaid
flowchart TD
    A["POST /suppliers"] --> B["routers/suppliers.py"]
    B --> C{"supplier_schemas.py<br/>SupplierCreate valid?"}
    C -->|No| X["422 Validation Error"]
    C -->|Yes| D["supplier_service.py"]
    D --> E["core/utils.py<br/>Generate timestamp"]
    E --> F["supplier_repository.py<br/>Insert supplier"]
    F --> G["core/database.py<br/>Shared TinyDB table"]
    G --> H[("healthcore_db.json")]
    H --> I["Return stored supplier"]
    I --> J["supplier_schemas.py<br/>SupplierOut"]
    J --> K["201 Created"]
```

(The first three boxes were cut off in my source, so I filled them in from the code.)

The rules moved from the router to the service: a new supplier gets a timestamp, a new rate renews it, and a delete only suspends the supplier. The 404 stays in the router, because it's HTTP.

**What is left in `database.py`? Only connections:** the TinyDB client `db`, the `engine` and `get_db`. It doesn't know what a supplier or a supply is. Each file now answers one question:

| Question | Responsible file |
|---|---|
| Where do configuration values come from? | `config.py` |
| How do we connect to the databases? | `database.py` |
| How do we retrieve and store data? | Repository |
| What business rules should we apply? | Service |
| How do we communicate with the frontend? | Router |

**Who calls `commit()`? The service, not the repository.** One business action can need several writes, and only the service knows when all of them are done. I tested an action with two inserts, where the second one fails:

| | After the error, the table holds |
|---|---|
| The repository commits after each insert | The first insert: **half** of the action |
| The repository calls `flush()`, the service commits at the end | Nothing from the action |

**Is it always worth it?** With SQLModel, the session already hides most of the SQL: `session.get(MedicalSupply, supply_id)` is one line. A repository around it only passes the call on. It's useful when queries are long, used in several places, or need to be replaced in tests. I add it to inventory for one reason: every feature then has the same shape.

**Interview Q:** *What is the repository pattern, and what does it give you?*

A layer that hides how data is stored behind simple functions. The service holds the rules and doesn't know the database. So I can test the rules with a fake repository, and change a query or a database in one place.

**Interview Q:** *Do you need a repository when you use an ORM?*

Not always. The ORM's session is already a layer over the database. I add a repository when there are complex or repeated queries, or when the team wants the same structure in every feature. For simple reads it's an extra file that passes calls along.

---

### 6. Which layer may import which

Each layer uses only the layers below it:

```mermaid
flowchart TD
    A["Router<br/>HTTP"] --> B["Service<br/>Business logic"]
    B --> C["Repository<br/>Data access"]
    C --> D["Database<br/>Connection and session"]
    D --> E["Configuration<br/>Application settings"]
```

(The first two boxes were cut off in my source. I filled them in from its table.)

| Layer | May import | Should not import |
|---|---|---|
| Router | Services, schemas, dependencies | Repositories |
| Service | Repositories, models, schemas, helpers | Routers |
| Repository | Database, models | Routers, services |
| Database | Configuration | Services of a feature |
| Configuration | Nothing from the project | Everything else in the project |

**The whole planned app:**

```mermaid
flowchart TD
    MAIN["main.py"] --> R["routers/"]
    R --> RI["inventory.py"] --> SI["inventory_service"] --> PI["inventory_repository"] --> SB[("Supabase")]
    R --> RA["auth.py"] --> SA["auth_service"]
    R --> RU["users.py"] --> SU["user_service"]
    R --> RS["suppliers.py"] --> SS["supplier_service"] --> PS["supplier_repository"] --> T[("TinyDB")]
    R --> RK["knowledge.py"] --> SK["knowledge_service"] --> PK["knowledge_repository"] --> Q[("Qdrant - proposed")]
    SA --> SEC["core/security.py"]
    SA --> SU
    SU --> PU["user_repository"] --> T
    CFG["core/config.py"] --> DB["core/database.py"]
    CFG --> SEC
    DB --> SB
    DB --> T
```

**Read the arrows from `config.py` with care.** Here they show where the *settings go*. The *import* goes the other way: `database.py` imports `config.py`, as in the first diagram. When you draw a diagram, say what an arrow means.

**One file breaks the rule: `core/dependencies.py`.** `get_current_user` needs `user_service`, so `core/` imports a feature, and that feature imports `core/`:

```text
core/dependencies.py  →  users/user_service.py  →  core/security.py, core/database.py
```

It works, because no *file* is in a circle. But the *folders* depend on each other, and one harmless-looking line makes it fail. I added this to `core/__init__.py`:

```python
from .dependencies import get_current_user
```

Starting the API still worked. But a script that imported `user_service` first got `ImportError: cannot import name 'get_user_by_id' from partially initialized module`. Any import from `core` now also loads `dependencies.py`. Two ways out: keep `core/__init__.py` empty, or move `get_current_user` to `auth/`, where a dependency on users is normal.

**Interview Q:** *How do you keep layers from getting mixed up over time?*

A clear rule: imports only go down. A router doesn't touch a repository, and a repository never raises an HTTP error. I check it in code review, and a tool such as import-linter can check it in CI.

---

### 7. The same structure doesn't mean the same code

There are two kinds of consistency:

- **Structure:** every feature has the same files, so you know where to look.
- **Behaviour:** each layer has the same job everywhere. A service never returns an HTTP response, in any feature.

Behaviour matters more. A feature doesn't need a model or a repository that has nothing to do:

| Feature | Models | Schemas | Service | Repository |
|---|---|---|---|---|
| Users | Yes | Yes | Yes | Yes |
| Suppliers | Enums and constants | Yes | Yes | Yes |
| Inventory | Yes | Yes | Yes | Yes |
| Auth | Empty for now | Yes (`Token`) | Yes | Empty for now |
| Knowledge | Empty for now | Yes | Yes | Empty for now |

**Why is the auth repository empty?** Login has no data of its own. It reads **users**, and that is the job of the users feature. A second `find_user_by_email()` in `auth/` would put the same query in two places. The file gets a real job when login stores something, such as refresh tokens or login attempts.

**`auth_service.py` or `core/security.py`?** The service runs the login steps. `security.py` holds the tools:

| `auth/auth_service.py` | `core/security.py` |
|---|---|
| Authenticate a user | Verify a password |
| Decide who may log in | Hash a password |
| Issue a token after the login (planned; today the router does it) | Encode and decode a JWT |

```mermaid
flowchart TD
    A["POST /auth/login"] --> B["routers/auth.py"]
    B --> C["auth_service.login()"]
    C --> D["auth_service.authenticate_user()"]
    D --> E["user_service.get_user_by_email()"]
    E --> F["user_repository.find_user_by_email()"]
    F --> G[("TinyDB")]
    G --> H["Retrieved user"]
    H --> I["core/security.py<br/>verify_password()"]
    I --> J{"Valid and active user?"}
    J -->|No| K["401 Unauthorized"]
    J -->|Yes| L["core/security.py<br/>create_access_token()"]
    L --> M["auth_schemas.py<br/>Token"]
    M --> N["200 OK"]
```

Three differences from my code. There's no `auth_service.login()` yet: the router calls `authenticate_user()` and then `create_access_token()` itself. The service only returns `None`, and the **router** turns it into the 401. And my code checks "does the user exist, and is the account active?" *before* it verifies the password.

**Empty files, yes or no?** They make every feature look the same. But an empty file is also something to open and find useless. YAGNI says: create it when it has a job. A team can choose either, if the choice is the same everywhere. I chose the same files everywhere, and `auth_models.py` and `auth_repository.py` hold only a docstring: why the file is empty, and what could go there later. An empty file without a reason looks like a mistake.

**Interview Q:** *When does consistency become over-engineering?*

When a layer exists only to look the same: a function that just calls another one, or a table nobody needs. I keep the same places and names in every feature, and add the code when there is a real job for it.

---

### 8. `users/` and `auth/`: where to cut between two features

At first, `authenticate_user` was in `user_service.py`, and `Token` was in `user_schemas.py`. Both seem to be "about users". Now they have their own folder:

```text
services/api/auth/
├── __init__.py          (new, empty)
├── auth_schemas.py      (Token, from user_schemas.py)
├── auth_service.py      (authenticate_user, from user_service.py)
├── auth_models.py       (new, only a description)
└── auth_repository.py   (new, only a description)
```

**Each folder answers one question:**

| Folder | The question it answers |
|---|---|
| `users/` | **Who** has an account? Create a user, find a user |
| `auth/` | **Can this person log in?** Check the email and password |

So registration belongs to `users/`, although it handles a password: it creates an account.

**How a login travels now:**

```mermaid
flowchart LR
    A["routers/auth.py"] --> B["auth_service.py"]
    B --> C["user_service.py"] --> D["user_repository.py"] --> E[("TinyDB")]
    B --> F["core/security.py<br/>compares the password with the hash"]
```

I recorded the calls of three logins:

| Login | Calls after `authenticate_user` | Answer |
|---|---|---|
| Correct | Find the user, compare the password, then the **router** creates the token | 200 |
| Wrong password | Find the user, compare the password | 401 |
| Unknown email | Find the user | 401 |

The diagram doesn't show the last step of the first row: `routers/auth.py` calls `core/security.py` too, for the token.

**The dependency goes only one way.** `auth/` imports `users/`, and `users/` doesn't know that `auth/` exists. I searched the imports to check it. That's a good test for a cut: if both folders need each other, the line is in the wrong place, or they are one feature.

**`auth_service` asks `user_service`, not `user_repository`.** Then the rules for finding a user, such as ignoring spaces and capital letters in the email, stay in one place. A login with `" ZZ@example.com"` worked, without any code for it in `auth/`. In general: a feature uses another feature through its **service**. The repository is private.

**Why does login have nothing to store?** The token is signed and sent to the client. The server keeps no copy. The price: it has no list of who is logged in. When the app needs refresh tokens or a login history, `auth_models.py` and `auth_repository.py` get their first real code.

**A move must not change behaviour.** The same tests passed after it: 61 of 61. Only the imports are different.

**Express comparison:** `modules/users/` and `modules/auth/`, where `auth.service.ts` imports `users.service.ts`. NestJS uses the same two modules in its own login guide.

**Interview Q:** *Should registration be in the users module or in the auth module?*

I put it in users, because it creates an account, and that's data the users module owns. Auth only answers whether someone may log in. Other teams put it in auth, because the pages belong together. More important than the choice is that the dependency goes one way: auth uses users.

**Interview Q:** *Module A needs data from module B. How should it get it?*

Through B's service, not through its repository or tables. Then B's rules always apply, and B can change how it stores the data. If B also needs A, I look at the cut again, because a circle means that the responsibilities are mixed.

---

### 9. Keep the AI pipeline independent of the API

The project answers questions from company documents. That code, the **RAG pipeline**, is in `data/`, outside the API. The API only calls it:

```python
# General example: the plan for knowledge/knowledge_service.py
from data.pipelines.rag import query


def answer_question(question: str) -> str:
    """Answer a question using the HealthCore RAG pipeline."""
    return query(question)
```

```mermaid
flowchart LR
    API["FastAPI<br/>knowledge_service.py"] --> P["RAG pipeline<br/>data/pipelines/rag.py"]
    CLI["Command line"] --> P
    EV["Evaluation script"] --> P
    AG["AI agents,<br/>MCP servers (later)"] -.-> P
```

**Why not move it into the API?** Other programs use it too: the file runs on its own from the command line, and a script measures the search quality. I checked it: importing the pipeline doesn't load FastAPI.

**The settings must follow the same rule.** If the pipeline imported `core/config.py`, it would need `JWT_SECRET` and `DATABASE_URL` just to answer a question. So each part has its own settings:

| Setting | Belongs to |
|---|---|
| `DATABASE_URL`, `TINYDB_PATH`, `JWT_SECRET`, allowed origins | The API: `core/config.py` |
| `LLM_MODEL`, `EMBEDDING_MODEL`, collection name, minimum score | The RAG pipeline: its own config |

Both can still read the same `.env` file:

```mermaid
flowchart TD
    OS["Operating system environment"] --> CFG["config.py"]
    ENV[".env file"] --> CFG
    ENV --> RAG["RAG configuration"] --> AI["OpenAI and Qdrant"]
    CFG --> V["Settings validation"] --> SET["Shared settings object"]
    SET --> DB["database.py"]
    SET --> JWT["JWT authentication"]
    SET --> TOK["Token expiration logic"]
    DB --> SB["Supabase PostgreSQL"]
    DB --> T["TinyDB"]
```

Two things the diagram doesn't show. The RAG configuration also reads the operating system environment, and there, too, the environment wins over `.env`. And "JWT authentication" and "Token expiration logic" are both in `security.py`.

**The independence goes only one way.** The pipeline runs without `JWT_SECRET` and `DATABASE_URL`. But the API doesn't start without `LLM_API_KEY`: `main.py` imports the knowledge router, the router imports the pipeline, and the pipeline creates its OpenAI client at the import. I tried it, and got `OpenAIError: Missing credentials`. So a missing AI key also stops the suppliers and the login. If that isn't wanted, create the client at the first question.

**Interview Q:** *Where do you put AI code in a backend project?*

In its own package, with no import from the web framework. The API has a thin service that calls it and turns errors into HTTP answers. So the same pipeline works from the API, a script, a test or an agent.

---

### 10. Moving files safely, and the path that breaks silently

A **refactor** changes the structure and keeps the behaviour. So do it in small steps, with a check after each one:

1. Create a branch only for this, for example `git switch -c refactor/api-folder-structure`.
2. Run the tests first, to know what passes today.
3. Create the folders with empty `__init__.py` files.
4. Move the shared code into `core/`, and fix the paths that depend on the file's place.
5. Move one feature at a time, and update its imports, also in scripts and tests.
6. Then split files: schemas out of models, queries out of `database.py`.
7. Run all the tests again, and try the API.

A forgotten import is easy to find: the app doesn't start. **A path is worse, because it gives no error.** This line finds the data folder next to `database.py`:

```python
DEFAULT_DB_PATH = Path(__file__).parent / "data" / "healthcore_db.json"
```

I moved the file into `core/` on a copy:

| | Path | Users found |
|---|---|---|
| Before the move | `services/api/data/healthcore_db.json` | 1 |
| After the move | `services/api/core/data/healthcore_db.json` | **0** |
| With `.resolve().parent.parent` | `services/api/data/healthcore_db.json` | 1 |

`__file__` moved, so the path moved with it. The next line, `mkdir(parents=True, exist_ok=True)`, creates the missing folder, and TinyDB creates a new empty file. The app starts normally, and all data seems to be gone. The old file is still there: only the path is wrong.

**Interview Q:** *How do you restructure a project without breaking it?*

On its own branch, in small steps, with tests before and after each one. I don't change behaviour in the same commits. I also search for things an import error doesn't show: paths built from `__file__`, start commands, and scripts that name a module as text.
