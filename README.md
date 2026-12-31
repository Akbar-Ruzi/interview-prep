# Interview Prep

Personal interview prep notes: key concepts in TypeScript, React, Next.js, Python, AI, backend, software architecture and system design, authentication, databases, and testing. Each concept comes with a definition, real code, and likely interview questions.

## Subjects

Within each subject, files are listed oldest first.

| Subject | Notes |
|---|---|
| Frontend | [TypeScript, React, Next.js (Talent Pipeline Tracker)](frontend/project-talent-pipeline-tracker.md)<br>[React, Next.js, CSS animation, web performance (Magic Gourd portfolio)](frontend/project-magic-gourd-portfolio.md)<br>[Next.js rendering and config, `satisfies` (StackMeet)](frontend/project-stackmeet.md) |
| Backend | [Next.js API and server code (StackMeet)](backend/project-stackmeet.md)<br>[FastAPI routes, request validation, 400 vs 422 (course: Storing Data in Light Databases)](backend/course-storing-data-in-light-databases.md)<br>[API design, `APIRouter`, CORS, the POST, GET, PATCH and DELETE routes, data access layer, soft delete, `DELETE` vs `PATCH /status` (Supplier Directory API)](backend/project-supplier-directory-api.md)<br>[Service layer, turning a business error into a 409, the check-then-insert race condition, return type vs `response_model`, dependency injection with `Depends`, sub-dependencies, protecting a whole router, form login vs JSON, service vs database lookup, testing protected routes, finding unprotected routes (Securing the API)](backend/project-securing-api.md)<br>[The project on one page, `get_db` with `yield`, `lifespan`, what happens when the app starts, the life of a request, two dependencies in one route, one session from `get_db` to the service, router vs route dependencies and their cache, table models vs schemas, extra fields, a POST from request to row, how the files work together, 401 before 422, guard clauses and a 404 helper, checking stock before saving, one list from two tables, a registration and an outbound order through all layers (Inventory Management)](backend/project-inventory-management.md) |
| Software Architecture and System Design | [Layered architecture, separation of concerns, `main.py` as composition root, coupling and cohesion, SOLID, circular imports, folders by feature, file names, KISS and YAGNI, designing a login system: estimates, bottlenecks, scaling, refresh tokens, failures, one API with two databases (Securing the API)](architecture/project-securing-api.md)<br>[Hybrid folder structure, `core/`, modular monolith vs microservices, central or feature routers, `utils.py` vs `config.py`, repository pattern, who commits, which layer imports which, consistency vs over-engineering, users vs auth as separate features, an AI pipeline independent of the API, moving files safely (Inventory Management)](architecture/project-inventory-management.md) |
| Authentication | [Authentication and authorization (StackMeet)](auth/project-stackmeet.md)<br>[Salts and the parts of a bcrypt hash, verifying passwords, failing closed, what's inside a JWT, HS256 vs RS256, `sub` and `exp`, the signing secret, verifying a token, protecting a route with `get_current_user`, `GET /auth/me` vs login, the login checks and their timing leak, `WWW-Authenticate`, the whole workflow, access levels, owner or admin, 403 vs 404, role changes, the project on one page (Securing the API)](auth/project-securing-api.md) |
| Python | [Pydantic validation, `if __name__ == "__main__"`, uv scripts (course: Storing Data in Light Databases)](python/course-storing-data-in-light-databases.md)<br>[`str, Enum`, Pydantic validators, model inheritance, `**` unpacking, conditional expressions, type hints (Supplier Directory API)](python/project-supplier-directory-api.md)<br>[`pyproject.toml`, version specifiers, extras vs dependency groups, `uv.lock`, `uv sync`, pytest setup, create/store/read models, validators that change the value, `@classmethod`, stacked decorators, `fullmatch()`, characters vs bytes, custom exceptions, checking numbers from `.env`, `timedelta`, `Literal`, `Annotated`, database record to model, function vs method, `d["key"]` vs `.get()` (Securing the API)](python/project-securing-api.md)<br>[`with` and context managers, generators and `yield`, iterable vs iterator, `get_db` step by step, `default` vs `default_factory`, import side effects and `# noqa`, `@asynccontextmanager`, reusable `Annotated` types, `from_attributes`, discriminated unions, `type[...]` for a class, dictionary comprehensions, joining dictionary keys, set operators, `|` vs `or`, lists vs JavaScript arrays, list vs tuple, class vs instance, modules, packages and `__init__.py`, re-exports, import name clashes, relative imports, Pydantic Settings and `SecretStr`, `**` in a function call, `model_validate` vs `**model_dump()`, exception chaining, `str` vs `repr`, where `Settings()` gets its values, one settings object per process, `error.errors()`, what a settings check doesn't prove, functions that change their argument, `User(**record)` vs `User(record)`, serialization and round trips, sorting with `key` and `lambda`, JSON vs dictionary vs model, a dictionary for lookups (Inventory Management)](python/project-inventory-management.md) |
| Git | [Fast-forward and `--ff-only`, moving a commit between branches, deleting branches, a follow-up PR from a merged branch (Supplier Directory API)](git/project-supplier-directory-api.md)<br>[Staging area, what each `git diff` compares, `git diff --cached --name-only` (Securing the API)](git/project-securing-api.md) |
| AI | [AI agent infrastructure: memory bank, AGENTS.md, rules, skills (HealthCore AI-driven Engineering)](ai/project-healthcore-ai-driven-engineering.md)<br>[RAG: indexing and retrieval, embeddings, minimum score, changing the embedding model, stable ids and old chunks, naming functions that delete (RAG Knowledge Base)](ai/project-rag-knowledge-base.md) |
| Databases | [MongoDB and Mongoose (StackMeet)](databases/project-stackmeet-mongodb.md)<br>[TinyDB basics and seeders (course: Storing Data in Light Databases)](databases/course-storing-data-in-light-databases-tinydb.md)<br>[TinyDB in SQL terms, `doc_id`, list queries, optional filters (Supplier Directory API)](databases/project-supplier-directory-api-tinydb.md)<br>[A `Query` is not tied to a table, how `==` builds a condition, UUID vs `doc_id`, one-to-one relationships, orphaned records without transactions (Securing the API)](databases/project-securing-api-tinydb.md)<br>[ORM, SQLAlchemy vs SQLModel, change tracking, engine vs session, `select` vs `exec`, `session.get()` and the identity map, `flush` vs `commit` vs `refresh`, ACID and rollback, `order_by`, `join` and cartesian products, `None` vs `NULL` ids, unique vs index, foreign key vs reference, `TIMESTAMPTZ`, `CHECK`, `create_all` vs migrations, calculated stock, `GROUP BY`, `WHERE` vs `HAVING`, `SUM` traps, N+1 queries, row locks, what a row lock stops and when it ends, what Supabase is, drivers and poolers, `pool_pre_ping`, Row Level Security (Inventory Management)](databases/project-inventory-management-postgresql.md)<br>[`__getattr__` behind `UserRecord.email`, what `insert`, `get` and `search` return, the query cache, a TinyDB repository next to an SQLModel one, threads and one JSON file, relative database paths, why `.any([value])` needs a list, three ways to get an id (Inventory Management)](databases/project-inventory-management-tinydb.md) |
| Testing | [Unit vs integration tests, pytest for Jest users, `conftest.py`, SQLite vs PostgreSQL in tests, fixtures step by step, scopes, factory fixtures, tests that fail for the right reason, `monkeypatch`, a fake LLM, `pytest.raises`, `autouse`, tests without the real `.env`, testing for leaked secrets, what tests don't prove, RAG evaluation (Inventory Management)](testing/project-inventory-management.md) |
| Data Engineering | [Telemetry design (HealthCore Telemetry Plan)](data-engineering/project-healthcore-telemetry-plan.md) |
| Issues and fixes | [Real bugs, their causes and fixes (StackMeet)](issues/project-stackmeet.md) |

## Find by topic

The folders are subjects, not libraries. This is where to find one library or framework across the files. The concepts are listed by name, because their numbers can change.

### FastAPI

| Concepts | File |
|---|---|
| First routes, uvicorn and `/docs`, decorators, request body validation, `def` endpoints | [backend: Light Databases course](backend/course-storing-data-in-light-databases.md) |
| `APIRouter`, `response_model`, input vs output models, path and query parameters, CORS, POST, GET, PATCH and DELETE | [backend: Supplier Directory API](backend/project-supplier-directory-api.md) |
| `Depends` and dependency injection, dependencies with their own dependency, service layer and errors, form login, testing protected routes | [backend: Securing the API](backend/project-securing-api.md) |
| `get_db` with `yield`, `lifespan`, app startup, the life of a request, router vs route dependencies, one session through all layers, what runs once and what runs per request, a 404 helper, a registration and an outbound order through all layers | [backend: Inventory Management](backend/project-inventory-management.md) |
| Central `routers/` folder or a router per feature, `core/dependencies.py` | [architecture: Inventory Management](architecture/project-inventory-management.md) |
| Testing an API with `TestClient`, a temporary database, pytest fixtures | [testing: Inventory Management](testing/project-inventory-management.md) |
| `@asynccontextmanager`, the function behind `lifespan` | [python: Inventory Management](python/project-inventory-management.md) |

### Pydantic

| Concepts | File |
|---|---|
| Validate then store, `ValidationError`, type coercion, extra fields, `model_dump` and `model_validate` | [python: Light Databases course](python/course-storing-data-in-light-databases.md) |
| Enums, `ConfigDict`, `Field` limits, optional fields, `field_validator` and `model_validator`, model inheritance | [python: Supplier Directory API](python/project-supplier-directory-api.md) |
| Three models for one user, a validator that changes the value, `@classmethod`, `Literal`, `Annotated` | [python: Securing the API](python/project-securing-api.md) |
| Reusable `Annotated` types, `from_attributes`, discriminated unions, Pydantic Settings, `BaseModel` vs `BaseSettings`, `SecretStr`, `error.errors()`, `model_validate` vs `**model_dump()`, `User(**record)` vs `User(record)`, saving and loading a model, `model_dump(mode="json")` vs `model_dump_json()` | [python: Inventory Management](python/project-inventory-management.md) |
| Pydantic models are server code | [backend: Supplier Directory API](backend/project-supplier-directory-api.md) |
| Table model vs schema, ignoring or refusing extra fields | [backend: Inventory Management](backend/project-inventory-management.md) |

### SQLAlchemy and SQLModel

| Concepts | File |
|---|---|
| ORM, engine and session, `select` and `exec`, `session.get()`, `flush`, `commit` and `refresh`, atomicity, rollback and savepoints, `order_by`, `join`, keys and indexes, `GROUP BY`, `SUM` traps, N+1 queries, row locks, `refresh` with `with_for_update` | [databases: Inventory Management](databases/project-inventory-management-postgresql.md) |
| `get_db` step by step, `type[...]` for a table class, `Session` vs `session` | [python: Inventory Management](python/project-inventory-management.md) |
| Repository pattern with an ORM, who calls `commit()` | [architecture: Inventory Management](architecture/project-inventory-management.md) |
| One session per request, table model vs schema, saving an order | [backend: Inventory Management](backend/project-inventory-management.md) |

## Format

Each concept follows the same structure:

1. **What it is**: a short definition.
2. **Code**: a real snippet from a project or exercise.
3. **Interview Q**: a likely question and a short answer.

Where a picture helps, a concept also gets a **diagram** between the code and the question: a Mermaid flowchart for flows, layers and decisions, and a plain-text box or tree for folder layouts, file structure and before/after states.

## How notes are organised

- **One file per source, per subject.** A source is a project or a knowledge source such as a course, article, video or set of docs. Files are named `<subject>/<type>-<source-name>.md`. The type is one of `project`, `course`, `article`, `video` or `docs`. Examples: `python/project-supplier-directory-api.md`, `python/course-storing-data-in-light-databases.md`.
- **Database files also name the database.** Files in `databases/` end with the database used, because sources use different databases. Example: `databases/project-supplier-directory-api-tinydb.md`.
- **Only new knowledge.** A file covers only concepts that no earlier source (by date) has covered. Each file's header has a **Source** line and a **Builds on** line naming the earlier notes it relies on.
- **"Find by topic" follows the notes.** When a new concept is about FastAPI, Pydantic, SQLAlchemy or SQLModel, its name is also added to that table.
- **Each file stands on its own,** so it can be printed and read without the others.
- **Printed files move to `printed/`.** A file stays editable until it is printed. Then it moves to `printed/<subject>/` with the same name, and is only edited to fix a real mistake. Nothing is printed yet.
