# Testing Interview Notes: Inventory Management

> **Source:** project, HealthCore "Inventory Management with ORM & Dual Database" (4Geeks Academy, Milestone 5, started December 2026).
> **Stack:** pytest 9, FastAPI `TestClient`, SQLModel, TinyDB, a RAG pipeline with OpenAI and Qdrant.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *Securing the API* notes, which cover what a fixture is, `parametrize`, making expired and forged tokens, `dependency_overrides`, and pytest's `pythonpath`; this project's Python notes, which cover `with`, `yield`, `|` for dictionaries, Pydantic Settings, exception chaining and `repr()`; and the *RAG Knowledge Base* notes, which cover the pipeline that is tested here.
> Snippets come from `tests/`. I ran the whole suite and every experiment on a copy of the project. When I wrote this, the outbound route didn't exist yet. The counts and times in the first nine concepts and the last one are from before `test_settings.py` was added. It brings the total from 54 to 61 tests.

## Contents

1. The test suite on one page: integration tests and unit tests
2. `conftest.py`: prepare everything before the app is imported
3. A temporary SQLite in place of Supabase, and what it hides
4. What a fixture is, and how pytest passes it in, step by step
5. Fixture scope: once per test or once per run
6. A factory fixture: a fixture that returns a function
7. Tests that fail for the right reason
8. `monkeypatch`: replace a function where it's used
9. A fake LLM: `SimpleNamespace` and recorded calls
10. `pytest.raises`: the test passes when the code fails
11. `autouse` and `setenv`: test the settings without the real `.env`
12. Test that a secret doesn't leak
13. What passing tests don't prove

---

### 1. The test suite on one page: integration tests and unit tests

- A **unit test** checks one function alone. Everything around it is replaced.
- An **integration test** checks that several parts work together.

```mermaid
flowchart TD
    P["Pytest"] --> C["tests/conftest.py"]
    C --> S["Temporary SQLite"]
    C --> T["Temporary TinyDB"]
    C --> E["Test environment variables"]
    C --> A["API Tests"]
    C --> R["RAG Tests"]
    A --> AC["api/conftest.py"]
    AC --> T1["test_auth.py"]
    AC --> T2["test_inventory.py"]
    AC --> T3["test_suppliers.py"]
    R --> TR["test_rag.py"]
    TR --> M1["Mocked Qdrant"]
    TR --> M2["Mocked Embeddings"]
    TR --> M3["Mocked LLM"]
```

| | API tests | RAG tests |
|---|---|---|
| Kind | Integration | Unit |
| Start with | An HTTP request | A function call |
| Real | Routes, login, validation, service, a database | Only the function under test |
| Replaced | The database address | Embeddings, Qdrant, the LLM |
| Number | 46 | 8 |

All 54 run in about 1.5 seconds.

**The API tests only use addresses,** such as `POST /inventory/products`. They import nothing from the project except `app`. So when I moved files into a `core/` folder, no API test needed a change. That's a sign of a good test: it checks **what** the code does, not **how**.

**From Jest to pytest:**

| Jest | pytest |
|---|---|
| `test("name", () => {})` | `def test_name():` |
| `expect(a).toBe(b)` | `assert a == b` |
| `beforeEach` | A fixture, but only for tests that ask for it |
| `beforeAll` | A fixture with a wider scope |
| `afterEach` | The code after `yield` in a fixture |
| `test.each` | `@pytest.mark.parametrize` |
| `jest.spyOn(...).mockReturnValue(...)` | `monkeypatch.setattr(...)` |
| `setupTests.js` | `conftest.py` |

**Useful commands** (with uv, put `uv run` in front):

| Command | Runs |
|---|---|
| `pytest` | Everything |
| `pytest tests/api` | One folder |
| `pytest tests/api/test_auth.py::test_no_token_is_401` | One test |
| `pytest -k sku` | Tests with "sku" in the name |
| `pytest -x --lf` | Only the tests that failed last time; stop at the first failure |
| `pytest --collect-only -q` | Nothing: it only lists the tests |
| `pytest --setup-show` | The tests, and shows when each fixture starts and ends |

**Interview Q:** *What's the difference between a unit test and an integration test?*

A unit test checks one piece alone, with everything around it replaced. It's fast and shows exactly where a bug is. An integration test runs several real parts together and finds mistakes between them, such as a wrong status code or a missing login check. For an API, I test the endpoints with a real test database, and I replace only the services I don't own.

---

### 2. `conftest.py`: prepare everything before the app is imported

pytest finds files called `conftest.py` by itself. Nobody imports them. What's inside is available for the tests in the same folder and below:

| File | For |
|---|---|
| `tests/conftest.py` | All tests |
| `tests/api/conftest.py` | Only the API tests |

```python
# tests/conftest.py
os.environ.setdefault("LLM_API_KEY", "test-key")

_temp_dir = tempfile.TemporaryDirectory(prefix="healthcore-tests-")
_temp_path = Path(_temp_dir.name)
os.environ["DATABASE_URL"] = f"sqlite:///{_temp_path / 'inventory.db'}"
os.environ["TINYDB_PATH"] = str(_temp_path / "tinydb.json")
os.environ["JWT_SECRET"] = "only-for-tests-0123456789abcdef0123456789abcdef"
os.environ["ACCESS_TOKEN_EXPIRE_MINUTES"] = "30"
```

**Why is this not in a fixture?** The app reads its settings and creates the engine at the moment it's **imported**. A fixture runs later, when the engine already points to Supabase. pytest loads the top `conftest.py` first, so these lines run before any import of the app.

**And `.env`?** Real environment variables win over the `.env` file, with `load_dotenv()` and with Pydantic Settings. So the test values win, and the tests can't reach the real data.

**`=` or `setdefault`?**

| | If the variable already exists | Used for |
|---|---|---|
| `os.environ["X"] = "..."` | Replaced | Databases and secrets: the real value must **never** be used |
| `os.environ.setdefault("X", "...")` | Kept | The LLM key: any value works |

The LLM key is needed only because `rag.py` creates the OpenAI client on import, and that fails without a key. The replaced functions prevent real calls, not the dummy key. With `setdefault`, a real key could even be there.

Values in `os.environ` are always text, so it's `"30"`, not `30`. The temporary folder is deleted at the end: after my runs, none was left.

**Interview Q:** *How do you make sure that tests never touch the production database?*

I set the database address in the top `conftest.py`, before the app is imported, and I overwrite it, even if a real one exists. The address points to a temporary file. So a forgotten setting can't lead to real data.

---

### 3. A temporary SQLite in place of Supabase, and what it hides

```mermaid
flowchart TD
    A["database.py"] --> B["Read DATABASE_URL"]
    B --> C["Environment"]
    C -->|Development| D["Supabase PostgreSQL"]
    C -->|Testing| E["Temporary SQLite"]
    D --> F["Development inventory data"]
    E --> G["Test inventory data"]
```

The same SQLModel code works with both, because only the address changes. SQLite is one file, needs no server, and makes the tests fast.

**But it isn't PostgreSQL.** I removed the check "does the supply exist?" from the route and sent a delivery for supply 999999:

| Database | Answer |
|---|---|
| PostgreSQL | 500: the foreign key refuses the row |
| SQLite | **201 Created**: a delivery for a supply that doesn't exist |

SQLite ignores foreign keys unless you switch them on for each connection: `PRAGMA foreign_keys = ON`.

More differences:

| | PostgreSQL | SQLite |
|---|---|---|
| `created_at` with time zone | `2026-12-27T21:39:53-05:00` | `2026-12-28T03:07:06`: the zone is **lost** |
| Row lock with `FOR UPDATE` | Locks the row | Left out without a message |
| Two writers at once | Fine | One waits: only one can write at a time |

So a test on SQLite can pass although the code fails on Supabase, and the other way round. A good mix: SQLite for most tests, and a few tests on a real PostgreSQL, for example in a Docker container, for locks, constraints and time zones.

**Interview Q:** *Is it fine to test with SQLite when production uses PostgreSQL?*

For business rules and status codes, yes: it's fast and simple. But it hides differences. Foreign keys are off by default, time zones are lost and row locks don't exist. So I also run the important database tests on the real PostgreSQL version, in a container or in CI.

---

### 4. What a fixture is, and how pytest passes it in, step by step

A **fixture** is a function that prepares something a test needs. A test asks for it by writing its **name as a parameter**. You never call it yourself.

```python
# tests/api/conftest.py (shortened)
@pytest.fixture(scope="session")
def client() -> Iterator[TestClient]:
    with TestClient(app) as test_client:
        yield test_client


@pytest.fixture(scope="session")
def account(client: TestClient) -> dict:
    form = {"username": f"{uuid4().hex}@example.com", "password": "invented-for-tests"}
    ...                                  # registers, logs in
    return {"form": form, "id": user["id"], "headers": {"Authorization": f"Bearer {token}"}}


@pytest.fixture
def new_supply(client: TestClient, account: dict) -> Callable[..., dict]:
    ...
```

```python
# tests/api/test_inventory.py
def test_a_new_supply_has_no_stock(client, account, new_supply):
    supply = new_supply(current_stock=99)
    assert supply["current_stock"] == 0
```

**What pytest does for this test:**

```mermaid
flowchart TD
    A["pytest reads the parameter names:<br/>client, account, new_supply"] --> B["Looks for fixtures with these names<br/>in the test file, then in conftest.py"]
    B --> C["client<br/>starts the app, creates the tables"]
    C --> D["account needs client<br/>registers a user and logs in"]
    D --> E["new_supply needs client and account<br/>returns a function"]
    E --> F["Calls the test with the three values"]
    F --> G["After the test: ends new_supply"]
    G --> H["After the last test: ends account,<br/>then client"]
```

`--setup-show` prints the real order. Here for two tests (S = session, F = function):

```text
SETUP    S client
SETUP    S account (fixtures used: client)
        SETUP    F new_supply (fixtures used: account, client)
        test_a_new_supply_has_no_stock .
        TEARDOWN F new_supply
        SETUP    F new_supply (fixtures used: account, client)
        test_a_used_sku_is_409 .
        TEARDOWN F new_supply
TEARDOWN S account
TEARDOWN S client
```

`client` and `account` were made once and used twice. The end goes in the opposite order of the start.

**It's the same idea as `Depends` in FastAPI:**

| | FastAPI | pytest |
|---|---|---|
| How to ask | `session: Annotated[Session, Depends(get_db)]` | The parameter's **name** |
| Setup and cleanup | Before and after `yield` | Before and after `yield` |
| Used again within | One request | One scope |

The type hint `client: TestClient` is only for the editor. If the name is wrong, pytest says `fixture '...' not found`.

**Interview Q:** *What is a fixture in pytest?*

A function that prepares what a test needs and can clean up afterwards. A test asks for it by name, as a parameter, and pytest runs it first. Fixtures can use other fixtures, so a logged-in user can build on a running app. It's dependency injection for tests.

**Interview Q:** *Where does the cleanup code go?*

After `yield` in the fixture. pytest runs it when the scope ends, also when the test failed.

---

### 5. Fixture scope: once per test or once per run

The **scope** says how long a fixture's value is kept:

| Scope | Made |
|---|---|
| `function` (default) | For each test that asks for it |
| `class` | Once per test class |
| `module` | Once per file |
| `package` | Once per folder with tests |
| `session` | Once for the whole run |

(`scope="session"` means the test run. It has nothing to do with a database `Session`.)

**Why is `client` a session fixture?** Speed. I changed `client` and `account` to one per test:

| Scope of `client` and `account` | 46 API tests |
|---|---|
| `session` | 0.9 s |
| `function` | 8.1 s |

Much of the extra time is password hashing, which is slow on purpose: each new account hashes a password twice, to register and to log in.

**The price: all tests share one database.** A test can see what another one saved. So the tests follow two rules:

- **Create your own data, with unique values.** Each supply gets a new sku: `f"TEST-{uuid4().hex}"`.
- **Look only at your own data.** Not "the list has 2 products", but "*my* product has stock 25".

```python
products = client.get(PRODUCTS, headers=headers).json()
stock = {product["id"]: product["current_stock"] for product in products}
assert stock[delivered["id"]] == 25
assert stock[other["id"]] == 0
```

| Way to separate tests | Good | Bad |
|---|---|---|
| Unique data in one database (my project) | Fast, simple | Every test must follow the rules |
| A new database for each test | Fully separate | Slower |
| One transaction per test, rolled back at the end | Fast and separate | Harder to set up when the app commits itself |

**A wide fixture can't use a narrow one.** A session fixture that asks for a function fixture stops with `ScopeMismatch`: the value would be gone while it's still needed.

**`with TestClient(app)`** also runs the app's startup code, which creates the tables. A request then goes through the real app, without a server:

```mermaid
flowchart TD
    A["Pytest"] --> B["TestClient"] --> C["FastAPI Application"]
    C --> D["Router"] --> E["Dependencies"] --> F["Service Layer"]
    F --> G["Temporary Database"] --> H["Response"] --> I["Assertions"]
```

**Interview Q:** *Your tests pass alone but fail together. Why?*

They share something: a database row, a global variable or a session fixture. One test changes it, and another one expects the old value. I give each test its own data or reset the state between tests. Running the tests in random order helps to find such cases.

---

### 6. A factory fixture: a fixture that returns a function

Some tests need two supplies, or one with a special value. A normal fixture gives **one** ready value. A **factory fixture** gives a **function** that makes as many as you want:

```python
@pytest.fixture
def new_supply(client: TestClient, account: dict) -> Callable[..., dict]:
    """A function that adds a supply with a unique sku and returns it."""

    def create(**changes) -> dict:
        body = {
            "name": "Test gloves",
            "sku": f"TEST-{uuid4().hex}",
            "category": "ppe",
            "unit": "box",
            "country": "US",
        }
        response = client.post(
            "/inventory/products", json=body | changes, headers=account["headers"]
        )
        assert response.status_code == 201, response.text
        return response.json()

    return create                  # the function itself, without brackets
```

```python
delivered, other = new_supply(), new_supply()       # two supplies
supply = new_supply(country="UK")                   # one changed value
```

| Part | Meaning |
|---|---|
| `Callable[..., dict]` | A function with any parameters that returns a `dict`. TypeScript: `(...args: any[]) => Record<string, any>` |
| `return create` | Gives the function. `return create()` would make one supply and give that |
| `**changes` | Collects named arguments in a dictionary: `{"country": "UK"}`, or `{}` |
| `body \| changes` | Merges two dictionaries; `changes` wins. JavaScript: `{ ...body, ...changes }` |

`create` still knows `client` and `account` after `new_supply` has ended. That's a **closure**, as in JavaScript.

**Default values keep tests short.** A test names only what matters to it. In `delivery(supply_id, quantity=0)`, you see at once that the quantity is the point.

**Interview Q:** *When would you return a function from a fixture?*

When a test needs several objects, or objects with different values. The function has good defaults, and the test passes only what is special. That avoids many similar fixtures, such as `uk_supply` and `us_supply`.

---

### 7. Tests that fail for the right reason

A test is only useful if it fails when something is wrong, and shows why.

**1. Compare everything, not only one field:**

```python
assert set(user) == {"id", "email", "role", "is_active", "created_at"}
```

`set()` of a dictionary gives its keys. If the API one day also returns `hashed_password`, this test fails, although nobody thought of that case.

```python
assert changed == supplier | {"status": "suspended"}
```

This says: the status changed, and **nothing else** did.

**2. Show the answer when a check fails.** The text after the comma is the error message:

```python
assert response.status_code == 201, response.text
```

**3. Check inside fixtures too.** `account` doesn't check its first request. I broke the registration on purpose:

| `account` fixture | Error |
|---|---|
| Without a check | `KeyError: 'access_token'`: points to the login |
| With `assert ... == 201, response.text` | `"loc":["body","password"],"msg":"String should have at least 1 character"` |

The first one points to the wrong place: the login failed only because the registration did.

**4. Prove that a refused request changed nothing.** After a wrong delivery, the test checks the 422 and also that the stock is still 0.

**5. Add a control test.** Four bad tokens must give a 401. But they would also give a 401 if `make_token()` itself was broken. So one test makes a **valid** token in the same way and expects a 200. Now the 401s mean something.

```python
def make_token(user_id: str, *, minutes: int, key: str | None = None) -> dict:
```

The `*` means: everything after it must be passed **by name**. `make_token(id, 5)` gives a `TypeError`, and `make_token(id, minutes=5)` is clear to read.

**6. Give parametrized cases names.** With dictionaries, pytest calls them `body0`, `body1`, `body2`. With `ids=["bad email", "empty password", "password too long"]`, the report says which case failed.

**Interview Q:** *How do you know that your tests are good?*

I break the code on purpose and see if a test fails. If all tests stay green, something isn't tested. Tools for **mutation testing** do this automatically. Coverage only shows which lines ran, not whether anything checked the result.

---

### 8. `monkeypatch`: replace a function where it's used

`monkeypatch` is a fixture that comes with pytest. It replaces something during **one** test and puts the original back afterwards, also when the test fails.

```python
@pytest.fixture
def fake_embed(monkeypatch):
    """Replace embed() so no OpenAI embedding call is made."""
    monkeypatch.setattr(rag, "embed", lambda text: [0.1, 0.2, 0.3])
```

| Argument | Meaning |
|---|---|
| `rag` | Where to replace: the module |
| `"embed"` | What: the name, as text |
| `lambda text: [0.1, 0.2, 0.3]` | With what: a function that always returns this list |

A **`lambda`** is a small function without a name. In JavaScript: `(text) => [0.1, 0.2, 0.3]`. It holds one expression and returns it.

**Why replace OpenAI and Qdrant?** Real calls cost money, need a network, are slow, and an LLM can answer differently each time. The test also becomes exact, because I choose the scores:

```python
def test_retrieve_drops_hits_below_min_score(monkeypatch, fake_embed):
    low = {**CHUNK, "section": "Automated reminders"}
    monkeypatch.setattr(rag, "_search", lambda vector, k: [hit(0.9), hit(0.5, low)])

    results = rag.retrieve("cancellation fee?", min_score=0.75)

    assert results == [CHUNK]
```

```mermaid
flowchart TD
    A["Score 0.90"] --> B{"Score at least 0.75?"}
    B -->|Yes| C["Keep Chunk"]
    C --> D["Assert Expected Result"]
    E["Score 0.50"] --> F{"Score at least 0.75?"}
    F -->|No| G["Discard Chunk"]
```

(The top of this diagram was cut off in my source.)

**The most common mistake: replacing it in the wrong module.** `embed` is written in `data/process/rag.py`. The tested module has its own name for it, because of `from data.process.rag import embed`:

| Replaced in | Does `retrieve()` use the fake? |
|---|---|
| `data.process.rag`, where it's **written** | **No**: it still calls the real one |
| `data.pipelines.rag`, where it's **used** | Yes |

I checked both. The rule: **patch where it's used, not where it's defined.**

A typing mistake is safe: `setattr(rag, "embedd", ...)` stops with an `AttributeError`, because the name doesn't exist.

**Interview Q:** *You patched a function, but the test still calls the real one. Why?*

`from x import f` gives the importing module its own reference. Patching `x.f` doesn't change that. I must patch the name in the module that uses it.

**Interview Q:** *What should you mock, and what not?*

I mock what I don't control or what is slow, paid or random: an LLM, a payment service, the time. I don't mock the code I want to test, and rarely my own database. With too many mocks, a test only proves that the mocks work.

---

### 9. A fake LLM: `SimpleNamespace` and recorded calls

The code calls `openai_client.chat.completions.create(...)` and reads `response.choices[0].message.content`. The fake needs only these parts:

```python
class FakeLLM:
    """Stands in for openai_client: records the request, returns a fixed answer."""

    def __init__(self, answer: str):
        self.answer = answer
        self.calls: list[dict] = []
        self.chat = SimpleNamespace(completions=SimpleNamespace(create=self._create))

    def _create(self, **kwargs):
        self.calls.append(kwargs)
        message = SimpleNamespace(content=self.answer)
        return SimpleNamespace(choices=[SimpleNamespace(message=message)])
```

**`SimpleNamespace`** makes a small object with the attributes you name. You read them with a dot: `hit.score`. A dictionary needs `hit["score"]`, and the real code uses the dot. In JavaScript, a plain object `{ score: 0.9 }` does both.

**It does two jobs:** it returns a fixed answer, and it **records** what it was asked. So the test can check the request:

```python
def test_query_sends_retrieved_chunks_to_the_model(monkeypatch):
    llm = FakeLLM("answer")
    monkeypatch.setattr(rag, "openai_client", llm)
    monkeypatch.setattr(rag, "retrieve", lambda question: [CHUNK])

    rag.query("Is there a charge for cancelling 12 hours in advance?")

    [call] = llm.calls
    user_message = call["messages"][-1]["content"]
    assert call["messages"][0]["content"] == rag.SYSTEM_PROMPT
    assert CHUNK["text"] in user_message
```

**`[call] = llm.calls`** takes the only item out of the list. It's also a hidden check: with two calls or none, it raises a `ValueError`. JavaScript's `const [call] = calls` would say nothing.

**The names:** a **stub** gives fixed answers. A **mock** or **spy** also remembers how it was called. A **fake** is a small working version. In daily work, people call all of them "mocks". Python has a ready one too: `unittest.mock.Mock`. It accepts **any** attribute, so a typing mistake in the code can stay hidden. The class above fails for everything it doesn't have.

**Interview Q:** *How do you test code that calls an LLM?*

I replace the client with a fake that returns a fixed answer and records the request. Then I test my own code: is the right context in the prompt, is the right model used, what happens when nothing was found? The quality of the answers is a different question, and needs an evaluation with real calls.

---

### 10. `pytest.raises`: the test passes when the code fails

Normally, an exception makes a test fail. Here it's the **right** result: the API must not start with wrong settings.

```python
# tests/api/test_settings.py
with pytest.raises(RuntimeError) as error:
    load_settings()
assert name in str(error.value)
```

| What the code in the block does | Test |
|---|---|
| Raises `RuntimeError`, or a child class of it | Goes on after the block |
| Raises something else, such as `ValueError` | Fails with that error |
| Raises nothing | Fails: `DID NOT RAISE RuntimeError` |

**`error` isn't the exception.** It's a small box around it, an `ExceptionInfo`:

| | Gives |
|---|---|
| `error.value` | The exception object |
| `str(error.value)` | Its message |
| `error.type` | Its class |

Read it **after** the block, when it's filled.

**Three mistakes that keep a test green:**

| Mistake | Why it's bad |
|---|---|
| An `assert` **inside** the block, after the failing line | It never runs. I put `assert 1 == 2` there, and the test passed |
| `pytest.raises(Exception)` | Too wide. I misspelled the function's name, and the test passed because of the `NameError` |
| Several calls in the block | You don't know which one failed |

So: **one line** in the block, and the exact exception class.

**Check the message in one step** with `match`:

```python
with pytest.raises(RuntimeError, match="DATABASE_URL"):
    load_settings()
```

`match` is a regular expression, and it searches anywhere in the message. Brackets and dots have a special meaning there: `match="JWT_SECRET (now)"` didn't find the text `JWT_SECRET (now)`. Use `re.escape(...)` for such texts.

**Jest comparison:** `expect(() => loadSettings()).toThrow("DATABASE_URL")`.

**For an API route, you rarely need it.** FastAPI turns an `HTTPException` into a response, so the test checks `response.status_code`.

**Interview Q:** *How do you test that a function raises an error?*

With `pytest.raises` and the exact exception class. Only the failing call is in the block. After it, I check the message, so I know that it failed for the reason I expected.

---

### 11. `autouse` and `setenv`: test the settings without the real `.env`

```python
@pytest.fixture(autouse=True)
def ignore_the_real_env_file(monkeypatch):
    monkeypatch.setitem(Settings.model_config, "env_file", None)
```

**`autouse=True`** means: run for every test in this file, without being asked. No test has it as a parameter. In a `conftest.py`, it would run for every test in the folder.

| | Normal fixture | `autouse` fixture |
|---|---|---|
| Runs for | Tests that name it | All tests in its place |
| You see it in the test | Yes | **No** |
| Good for | Values that the test uses | A safety rule that nobody may forget |

**`monkeypatch` can change more than functions,** and it puts everything back after the test:

| Method | Changes |
|---|---|
| `setattr(rag, "embed", fake)` | An attribute of a module or an object |
| `setenv("JWT_SECRET", "x")` | An environment variable |
| `delenv("JWT_SECRET")` | Removes it; a `KeyError` if it isn't there, except with `raising=False` |
| `setitem(some_dict, "key", value)` | One entry of a dictionary |
| `delitem(some_dict, "key")` | Removes the entry |

**If `.env` is ignored, where does the 30 come from?** `test_the_test_settings_are_valid` expects `access_token_expire_minutes == 30`. The value was set by `tests/conftest.py`, directly in `os.environ`. `env_file=None` switches off only the **file**.

**So why ignore the file at all?** The tempting answer is "my `.env` could say 60". But that can't happen: the environment variable wins. I tried it with such a file and without the fixture. The test for 30 still passed, but **three others failed**:

| Test case | Without the fixture |
|---|---|
| `DATABASE_URL=""`, `JWT_SECRET=""`, `ACCESS_TOKEN_EXPIRE_MINUTES=""` | **Fail**: no error is raised |
| `"0"` and `"soon"` | Pass |

The settings use `env_ignore_empty=True`: an empty variable counts as **missing**. Pydantic then looks in the next place, the `.env` file, and finds a good value there. On a computer without `.env`, such as in CI, the same tests would pass. The fixture makes the result the same everywhere.

**One function, five cases:**

```python
@pytest.mark.parametrize(
    ("name", "value"),
    [
        ("DATABASE_URL", ""),
        ("JWT_SECRET", ""),
        ("ACCESS_TOKEN_EXPIRE_MINUTES", ""),
        ("ACCESS_TOKEN_EXPIRE_MINUTES", "0"),
        ("ACCESS_TOKEN_EXPIRE_MINUTES", "soon"),
    ],
)
def test_a_wrong_setting_is_named_and_no_value_is_shown(monkeypatch, name, value):
```

`name` and `value` come from the list, and `monkeypatch` is a fixture. pytest fills both by name.

```mermaid
flowchart TD
    A["Run pytest"] --> B["Discover test_settings.py"]
    B --> C["Prepare next test case"]
    C --> D["Execute autouse fixture"]
    D --> E["Disable .env file loading"]
    E --> F{"Which test?"}
    F --> G["Valid settings"] --> G1["Load settings"] --> G2["Check expiration equals 30"]
    F --> H["Invalid settings<br/>5 separate cases"] --> H1["Set temporary environment variables"]
    H1 --> H2["Call load_settings()"] --> H3["Expect RuntimeError"] --> H4["Check setting name and secret"]
    F --> I["Hidden secret"] --> I1["Set temporary JWT secret"]
    I1 --> I2["Get repr of settings"] --> I3["Check secret is hidden"]
    G2 --> R["Record test result"]
    H4 --> R
    I3 --> R
    R --> S["Restore monkeypatch changes"]
    S --> M{"More tests?"}
    M -->|Yes| C
    M -->|No| N["Display test summary"]
```

**Interview Q:** *A test passes in CI but fails on your laptop. What do you check first?*

What is different outside the code: a local `.env` file, environment variables, an old database file, versions, the time zone. A good test sets everything it depends on. Here, a fixture switches the local `.env` off.

**Interview Q:** *When do you use `autouse=True`?*

Rarely. For a rule that every test must follow, such as "never read the real `.env`" or "never call the network". For normal data, I name the fixture as a parameter, so a reader sees where it comes from.

---

### 12. Test that a secret doesn't leak

An error message ends up in logs, in CI output and in monitoring tools. So the tests use a secret that's easy to find, and check that it's **not** there:

```python
monkeypatch.setenv("JWT_SECRET", "must-stay-hidden")
monkeypatch.setenv(name, value)
with pytest.raises(RuntimeError) as error:
    load_settings()
assert name in str(error.value)                     # says which setting is wrong
assert "must-stay-hidden" not in str(error.value)   # but shows no secret
```

A second test checks the printed object: `assert "must-stay-hidden" not in repr(load_settings())`.

**"Not in" is a weak check.** It also passes when the message is empty, or when the secret was never set. In the case `JWT_SECRET=""`, the second line replaces the fake secret, so nothing could leak there. The other assert, `name in ...`, makes sure that there is a real message.

**These tests miss the most likely leak.** Python also prints the exception that came **before** (exception chaining). I moved the `raise` into the `except` block. All 7 tests still passed, but the log of a real start showed this:

```text
  Field required [type=missing, input_value={'jwt_secret': 'topsecret...en_expire_minutes': '5'}, ...
During handling of the above exception, another exception occurred:
RuntimeError: Check these settings in .env (see .env.example):
DATABASE_URL: Field required
```

`str(error.value)` is only the last part. My first idea was to search the complete log for the fake secret. **That test passed too,** even with the mistake: Pydantic cuts long input in the middle, and in the tests the secret was in the part that was cut out. What works is to check that no old error is attached:

```python
# General example (not in my project yet)
monkeypatch.delenv("DATABASE_URL")
with pytest.raises(RuntimeError) as error:
    load_settings()
assert error.value.__context__ is None
```

This one passed with the project's code, and failed when I moved the `raise` into the `except` block.

**Break the code on purpose, once.** Only then do you know that a new test can fail.

**Interview Q:** *How do you test that your app doesn't log secrets?*

I set a fake secret that is easy to search for, cause an error, and check that the message names the setting but doesn't contain the secret. I also check that no earlier exception is attached, because Python prints it in the log. Then I break the code once, to see that the test really fails.

---

### 13. What passing tests don't prove

I broke the project in three ways and ran the tests:

| Change | Result |
|---|---|
| The stock is always 7 | 1 test fails |
| Consumption is ignored: `stock = delivered` | **All 54 pass** |
| The minimum score is 0.9 and not 0.3 | **All 8 RAG tests pass** |

**The second one is a gap.** No test uses the outbound side, because its route doesn't exist yet. The tests to add with it: a consumption lowers the stock, only for its own supply, and too large an amount is refused and changes nothing.

**The third one can't be fixed with a unit test.** Its scores are invented, so it can't know that a real, correct chunk may only reach 0.39. With 0.9, the assistant would almost always say "I don't know", and all tests would be green.

| Question | Unit test with a fake | Evaluation with real calls |
|---|---|---|
| Are low scores removed? | Yes | |
| Is the context in the prompt? | Yes | |
| Is the **right** chunk found? | | Yes |
| Is the answer correct, and based on the chunks? | | Yes |
| Is the minimum score good? | | Yes |
| Runs | At every commit, free | Sometimes, costs money |

So RAG also needs an **evaluation**: a list of questions with the expected chunk. My project measures **Recall@3**: for how many questions is the right chunk among the first three results? The target is 80%.

| Measure | Question it answers |
|---|---|
| **Recall@K** | Is what I need among the first K results? |
| **Precision@K** | How many of the first K results are useful? |
| **Faithfulness** | Does the answer say only what the chunks say? |
| **Correctness** | Is the answer right? |

**Interview Q:** *All your tests are green. Is the feature correct?*

Only for the cases that the tests check. I look at what's missing: which business rule has no test, and does a test fail when I break that rule? For AI features, I also measure the quality with real questions, because fake answers say nothing about it.

**Interview Q:** *How do you test a RAG system?*

In two layers. Unit tests with fakes check my code: filtering, building the prompt, the empty case. They run at every commit. An evaluation with real questions measures the search, for example with Recall@K, and the answers, for example whether they stick to the sources.
