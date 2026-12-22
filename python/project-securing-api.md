# Python Interview Notes: Securing the API

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Stack:** Python 3.15, FastAPI, uv 0.13, pytest 9.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Storing Data in Light Databases* course notes, which cover `[project.scripts]`, `uv run start` and the uv build backend.
> Snippets come from the project's `pyproject.toml`, `uv.lock` and `tests/`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it.

## Contents

**Project configuration**
1. `pyproject.toml`: one file for the whole project
2. `>=` in a dependency: a minimum with no maximum
3. Extras: `python-jose[cryptography]`
4. Gotcha: an extra that doesn't exist is only a warning
5. `[dependency-groups]`: development-only packages

**Installing with uv**
6. `pyproject.toml` vs `uv.lock`
7. `uv sync` and `.venv/`

**Testing setup**
8. `[tool.pytest.ini_options]`: `pythonpath` and `testpaths`

Python ↔ JavaScript cheat sheet at the end.

---

## Project configuration

### 1. `pyproject.toml`: one file for the whole project

The standard configuration file of a Python project, close to `package.json`. It holds the project's metadata, its dependencies, and the settings of tools such as pytest.

```toml
[project]
name = "rag-knowledge-base"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "bcrypt>=5.1.0",
    "fastapi>=0.165.0",
    "libpass[bcrypt]>=1.9.6",
    "openai>=3.57.0",
    "python-dotenv>=1.2.4",
    "python-jose[cryptography]>=3.5.0",
    "python-multipart>=0.0.37",
    "qdrant-client>=1.20.0",
    "tinydb>=4.9.0",
    "uvicorn>=0.54.0",
]

[dependency-groups]
dev = [
    "pytest>=9.2.0",
]

[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["tests"]
```

| Section | What it holds |
|---|---|
| `[project]` | Name, version, required Python version, and the packages the app needs to run |
| `[dependency-groups]` | Packages only developers need |
| `[tool.<name>]` | Settings for one tool, here pytest |

`requires-python` is enforced. Running this project with Python 3.11 stops with `incompatible with the project's Python requirement: >=3.12`.

**What each package does:**

| Package | Purpose |
|---|---|
| `fastapi` | Building the REST API |
| `uvicorn` | The ASGI server that runs FastAPI |
| `libpass`, `bcrypt` | Hashing and verifying passwords (see concept 4) |
| `python-jose` | Creating and verifying JWTs |
| `python-multipart` | Reading form data and file uploads |
| `python-dotenv` | Loading environment variables from `.env` |
| `tinydb` | A small JSON-file database |
| `openai` | Calling OpenAI-compatible APIs |
| `qdrant-client` | Talking to the Qdrant vector database |

**Typical project structure:**

```text
rag-knowledge-base/
├── .venv/
├── tests/
├── main.py
├── .env
├── pyproject.toml
└── uv.lock
```

In my project, `main.py` is in `services/api/` instead of the root. `.venv/` and `.env` stay out of Git: the first can be rebuilt, the second holds secrets.

**Interview Q:** *What is `pyproject.toml`?*

Python's standard project file, similar to `package.json`. It declares the metadata, the required Python version and the dependencies, and holds tool settings under `[tool.*]`, so one file can replace several.

**Interview Q:** *Why does a FastAPI login form need `python-multipart`?*

FastAPI uses it to parse form data. Without it, a route that uses `OAuth2PasswordRequestForm` fails as soon as the app loads, with `RuntimeError: Form data requires "python-multipart" to be installed`. JSON bodies don't need it.

---

### 2. `>=` in a dependency: a minimum with no maximum

`"bcrypt>=5.1.0"` means version 5.1.0 **or any newer one**, including 6.0 with breaking changes. This is looser than npm's default `^`, which stays within the same major version.

| Specifier | Allows |
|---|---|
| `>=5.1.0` | 5.1.0 and everything after it |
| `>=5.1.0,<6.0.0` | Any 5.x from 5.1.0 (like npm's `^5.1.0`) |
| `==5.1.0` | Only 5.1.0 |

`uv add` writes `>=` by default. It can add the upper limit for you:

```bash
# General example
uv add httpx                  # "httpx>=0.28.1"
uv add --bounds major rich    # "rich>=15.0.0,<16.0.0"
```

**Interview Q:** *If `>=` has no upper limit, why doesn't a new major version break the app tomorrow?*

Because the lockfile pins the exact version. A newer one is only picked when someone upgrades the lockfile. The risk appears at that moment, so upgrade on purpose and run the tests.

---

### 3. Extras: `python-jose[cryptography]`

The square brackets ask for an **extra**: an optional set of dependencies that the package's author defined. `python-jose` works on its own, and `[cryptography]` also installs the `cryptography` package:

```text
python-jose v3.5.0
├── ecdsa v0.19.2
├── pyasn1 v0.6.5
├── rsa v4.9.1
└── cryptography v51.0.1 (extra: cryptography)
```

(Output of `uv tree --package python-jose`, shortened to the first level.)

`python-jose` checks which packages are installed and picks a backend:

| Installed | Backend that signs an HS256 token |
|---|---|
| With the extra | `jose.backends.cryptography_backend` |
| Without it | `jose.backends.native` (plain Python) |

Both work, but `python-jose`'s documentation recommends `cryptography`, and picks it first when it's installed. npm has no direct equivalent: the nearest is an optional peer dependency that you install yourself.

**Interview Q:** *What do the square brackets mean in `python-jose[cryptography]`?*

They request an extra: optional dependencies the package offers under that name. You get `python-jose` plus the `cryptography` library, its recommended backend.

---

### 4. Gotcha: an extra that doesn't exist is only a warning

My project asks for `libpass[bcrypt]`, but `libpass` 1.9.6 has no `bcrypt` extra. The library moved back to its original name, `passlib`, and `libpass` is now an empty package that only installs `passlib`. uv doesn't stop:

```text
warning: The package `libpass==1.9.6` does not have an extra named `bcrypt`
```

With only `libpass[bcrypt]` installed, the import works and the first hash fails:

```python
# General example
from passlib.hash import bcrypt

bcrypt.hash("secret-pw")
# MissingBackendError: bcrypt: no backends available
```

My project works because `bcrypt` is also listed as its own dependency. The cleaner line is `passlib[bcrypt]`, where the extra exists. The import stays the same.

```text
libpass[bcrypt]  →  libpass  →  passlib             no bcrypt: hashing fails
passlib[bcrypt]  →  passlib  +  bcrypt              hashing works
```

**Interview Q:** *A package installs without errors, but fails at runtime with a missing backend. What do you check?*

The install warnings and the dependency tree (`uv tree`). The extra may be misspelled or removed in that version: installers only warn about it, so the optional package was never installed.

---

### 5. `[dependency-groups]`: development-only packages

Groups hold packages needed to work on the project but not to run it, like `devDependencies`. `pytest` is one: production never runs the tests.

```bash
uv add --dev pytest    # adds it to the dev group
uv sync                # installs the app's packages AND the dev group
uv sync --no-dev       # leaves the dev group out: use it for production
```

In my project, `uv sync --no-dev` removes `pytest` and the four packages only it needs (`iniconfig`, `packaging`, `pluggy`, `pygments`).

**Extras and dependency groups are different things:**

| | Extra | Dependency group |
|---|---|---|
| Defined in | `[project.optional-dependencies]` | `[dependency-groups]` |
| For | People who **install** the package | People who **develop** the project |
| Published with the package | Yes | No |
| Example | `python-jose[cryptography]` | `dev = ["pytest"]` |

**Interview Q:** *What is the difference between an extra and a dependency group?*

An extra is a public, optional feature of a published package, and users request it with brackets. A dependency group is private to the project, for tools like pytest, and is never published.

---

## Installing with uv

### 6. `pyproject.toml` vs `uv.lock`

`pyproject.toml` says which versions are **acceptable**. `uv.lock` records the **exact** versions that were chosen, for every package, including the dependencies of dependencies. My project lists 10 packages plus pytest, and the lockfile holds 54 entries (one is the project itself).

```toml
# pyproject.toml: written by me
"openai>=3.57.0"

# uv.lock: written by uv, never by hand (shortened)
[[package]]
name = "openai"
version = "3.57.0"
```

Each entry also stores the file hashes, so a changed download is rejected.

```mermaid
flowchart LR
    A["pyproject.toml<br/>acceptable versions"] -->|uv lock| B["uv.lock<br/>exact versions + hashes"]
    B -->|uv sync| C[".venv/<br/>installed packages"]
```

| Command | What it does |
|---|---|
| `uv sync` | Updates `uv.lock` if `pyproject.toml` changed, then installs |
| `uv sync --locked` | Fails if `uv.lock` is out of date. Good for CI, close to `npm ci` |
| `uv sync --frozen` | Installs from `uv.lock` without checking that it's up to date |
| `uv lock --upgrade` | Moves every package to the newest acceptable version |
| `uv lock --upgrade-package openai` | Upgrades only that package |

**Example.** `openai` 3.74.1 is out and `>=3.57.0` accepts it, but `uv sync` keeps installing 3.57.0. Only an upgrade command changes the lockfile.

**Interview Q:** *Why commit both `pyproject.toml` and `uv.lock`?*

`pyproject.toml` is the intent and `uv.lock` is the exact result. With both, every developer, CI and production install the same versions. Without the lockfile, two installs on different days could get different packages.

**Interview Q:** *Which `uv sync` option would you use in CI, and why?*

`--locked`. It fails if someone changed `pyproject.toml` without updating the lockfile. A plain `uv sync` would quietly choose new versions, so CI would test something nobody committed.

---

### 7. `uv sync` and `.venv/`

`.venv/` is the project's **virtual environment**: a folder with its own Python and packages, so two projects can use different versions of the same library. It's the counterpart of `node_modules/`.

`uv sync` makes `.venv/` match the lockfile **exactly**. It installs what is missing and removes what isn't in the lockfile:

```text
$ uv pip install rich     # installed by hand: not in pyproject.toml or uv.lock
$ uv sync
 - markdown-it-py==4.4.0
 - mdurl==0.1.2
 - rich==15.0.0
```

So add packages with `uv add`, which updates `pyproject.toml`, `uv.lock` and `.venv/` together.

`uv run <command>` syncs first, then runs the command inside `.venv/`. There's no need to activate the environment.

**Interview Q:** *What is a virtual environment, and why use one?*

An isolated folder with a project's own Python and packages. It stops projects from sharing one global set of packages, where upgrading a library for one project could break another. Node does this by default with `node_modules/`.

**Interview Q:** *A teammate says a package "disappeared" after `uv sync`. What happened?*

They probably installed it with `uv pip install`, which doesn't record it. `uv sync` removes anything that isn't in the lockfile. The fix is `uv add`.

---

## Testing setup

### 8. `[tool.pytest.ini_options]`: `pythonpath` and `testpaths`

pytest is Python's most used testing tool, similar to Jest. It reads its settings from `pyproject.toml`:

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["tests"]
```

- `pythonpath = ["."]` adds the project root to the folders Python searches for imports (`sys.path`) while the tests run.
- `testpaths = ["tests"]` is where pytest looks when you run it without a path.

**Why `pythonpath` is needed here.** The test imports code from a folder in the project root:

```python
# tests/pipelines/test_rag.py
from data.pipelines import rag
```

| Command | Without `pythonpath` | With it |
|---|---|---|
| `uv run pytest` | `ModuleNotFoundError: No module named 'data'` | 8 passed |
| `uv run python -m pytest` | 8 passed | 8 passed |

`python -m` adds the current folder to `sys.path`, and the `pytest` command doesn't. The setting makes both work.

My project also has no `[build-system]` section, so uv installs its dependencies but not the project itself. If it were installed as a package, like in the course project, its own modules could be imported without this setting.

**Interview Q:** *`uv run pytest` fails with `ModuleNotFoundError` for your own code, but the app runs. Why?*

The project root isn't in Python's import path when pytest starts. Set `pythonpath = ["."]` in the pytest settings, run `python -m pytest` from the root, or install the project as a package.

---

## Python ↔ JavaScript cheat sheet

| Python | JavaScript |
|---|---|
| `pyproject.toml` | `package.json` |
| `dependencies` | `dependencies` |
| `dependency-groups.dev` | `devDependencies` |
| `uv sync` | `npm install` |
| `uv sync --locked` | `npm ci` (closest match) |
| `uv add fastapi` | `npm install fastapi` |
| `uv add --dev pytest` | `npm install -D jest` |
| `uv.lock` | `package-lock.json` |
| `.venv/` | `node_modules/` |
| `pytest` | `jest` |
