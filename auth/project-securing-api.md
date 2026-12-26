# Authentication Interview Notes: Securing the API

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Stack:** Python 3.15, FastAPI, passlib (installed through `libpass`) with bcrypt, python-jose 3.5 for JWTs, TinyDB.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *StackMeet* authentication notes, which cover hashing vs encryption, why bcrypt is slow on purpose, why a wrong email and a wrong password get the same answer, and JWT sessions vs database sessions, that login timing can reveal an email, 401 vs 403, and mass assignment; the *Supplier Directory API* notes, which cover `os.getenv`, the leading underscore and why timestamps use UTC; and this project's Python notes, which cover the 72-byte password limit and `timedelta`. This project's backend notes explain `Depends` and the login form.
> Snippets come from `security.py`, `user_service.py`, `dependencies.py` and `routers/auth.py` in `services/api/`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it.

## Contents

**Passwords**
1. What is a salt? Inside a bcrypt hash
2. `hash_password` and `verify_password`: never compare two hashes
3. `except ValueError: return False`: fail closed

**Login tokens (JWT)**

4. What is inside a JWT? Signing is not encryption
5. `HS256`: one secret signs and verifies
6. `create_access_token`: the `sub` and `exp` claims
7. `_jwt_secret`: never sign with an empty secret
8. `decode_access_token`: from a token back to a user id
9. `isinstance(user_id, str) and user_id`: what is left to check?

**The whole flow**

10. Registration and login, step by step
11. From login to token: how the pieces fit
12. `authenticate_user`: three failures, one answer
13. The 401 and its `WWW-Authenticate` header
14. `get_current_user`: a valid token isn't enough
15. `GET /auth/me`: the whole request, and how it differs from login

**The project as a whole, and who may do what**

16. The whole workflow in six steps
17. Access levels: public, logged in, owner or admin
18. Changing a role needs its own rule
19. The big picture: one page to review before an interview

---

## Passwords

### 1. What is a salt? Inside a bcrypt hash

A **salt** is a random value that is mixed with the password before hashing. bcrypt creates a new one for every hash and stores it **inside** the result, so there's no separate salt column.

```text
$2b$12$oDs83qh.y1NtKnzzzBSiee.VN7Ue88oLcMDblRkFPtasJZ5abu7Du

$2b$      12$    oDs83qh.y1NtKnzzzBSiee    .VN7Ue88oLcMDblRkFPtasJZ5abu7Du
version   cost   salt (22 characters)      hash of password + salt (31 characters)
```

The whole text is always 60 characters.

**What the salt prevents:**

| Without a salt | With a salt |
|---|---|
| The same password always gives the same hash, so equal passwords are visible in a stolen database | Equal passwords give different hashes |
| Attackers can use a precomputed table of common passwords and their hashes (a **rainbow table**) | A table would be needed for every possible salt |
| One guess can be checked against every user at once | Each guess must be hashed again for each user |

**The salt isn't a secret.** It only has to be different for each hash. What slows down guessing is the **cost**: 12 means 2¹² = 4,096 rounds. On my laptop, one hash takes about 41 ms at cost 10, 162 ms at 12 and 332 ms at 13.

Because the cost is stored in each hash, you can raise it later. Old hashes keep working with their old cost, and each one can be replaced at the user's next login, the only time the plain password is available.

**Interview Q:** *What is a salt, and where does bcrypt keep it?*

A random value added to each password before hashing, so the same password gives a different hash each time and precomputed tables are useless. bcrypt stores it inside the hash, together with the version and the cost.

**Interview Q:** *An attacker steals the database, including the salts. Are the salts now useless?*

No. A salt isn't meant to be secret. The attacker still has to attack each user separately, and every guess costs a slow bcrypt hash. Weak passwords can still be guessed, which is why the cost and password rules matter.

---

### 2. `hash_password` and `verify_password`: never compare two hashes

`security.py` has two small functions. The rest of the app uses them and never touches bcrypt directly.

```python
from passlib.hash import bcrypt


def hash_password(password: str) -> str:
    """Return a bcrypt hash of the password. A new random salt is used every time."""
    return bcrypt.hash(password)


def verify_password(password: str, hashed_password: str) -> bool:
    try:
        return bcrypt.verify(password, hashed_password)
    except ValueError:
        return False
```

```mermaid
flowchart TD
    A["Plain-text password<br/><b>HealthCore123</b>"]
    B["<b>bcrypt.hash(password)</b><br/>Password + random salt + hashing algorithm"]
    C["Hashed password stored in TinyDB<br/><b>$2b$12$LQv3c1yqBWVHxkd0LHAkCO...</b>"]
    A --> B --> C
```

**The common mistake** is to hash the login password again and compare:

```python
# General example
stored = hash_password("HealthCore123")

hash_password("HealthCore123") == stored           # False: a new salt was used
verify_password("HealthCore123", stored)           # True
verify_password("WrongPassword", stored)           # False
```

**How `verify` works:**

1. Read the version, cost and salt from the stored hash.
2. Hash the submitted password with the **same** salt and cost.
3. Compare the two results.

Nothing is decrypted: the stored hash is never turned back into a password.

**Node comparison:** `bcrypt.hash(password, 12)` and `bcrypt.compare(password, hash)`. passlib uses cost 12 by default, so the Python call doesn't pass it.

**Interview Q:** *Hashing the same password twice gives different results. How can login work?*

The stored hash contains its salt and cost. `verify` hashes the submitted password with those same values, so the correct password gives the same result.

**Interview Q:** *Why wrap bcrypt in your own two functions?*

The algorithm is then used in one file only. Moving to Argon2 or changing the cost means editing `security.py`, not every route, and the functions are easy to test alone.

---

### 3. `except ValueError: return False`: fail closed

A wrong password makes `bcrypt.verify` return `False`. Other problems make it **raise** an error:

| Stored hash or input | `bcrypt.verify` | `verify_password` |
|---|---|---|
| Correct hash, wrong password | `False` | `False` |
| Empty text or `"not-a-hash"` | `ValueError: not a valid bcrypt hash` | `False` |
| A hash with its end cut off | `ValueError: malformed bcrypt hash` | `False` |
| Login password longer than 72 bytes | `ValueError: password cannot be longer than 72 bytes` | `False` |
| `None` instead of a hash | `TypeError` | `TypeError` (not caught) |

Without the `try`, one damaged record would give a 500 error at login instead of a 401. Returning `False` is called **failing closed**: when the check can't be completed, access is refused.

**Catch only what you expect.** `except ValueError` covers bad data. A bare `except Exception` would also hide real bugs, such as passing `None`, and every user would just see "wrong password".

The downside is that a damaged hash looks like a wrong password. Logging a warning in the `except` block, without the password or the hash, would make it visible.

**JavaScript comparison:** `try...except` is like `try...catch`, but Python picks the error type in the `except` line. In JavaScript, you catch everything and check with `instanceof`.

**Interview Q:** *What does "fail closed" mean?*

If a security check errors or can't finish, the answer is "no access". Failing open would let the request through, so an error would become a way in.

**Interview Q:** *Why is `except Exception` risky in a password check?*

It hides programming errors behind a normal-looking "wrong password". Catch the specific error you expect, and let the others surface in the logs.

---

## Login tokens (JWT)

### 4. What is inside a JWT? Signing is not encryption

A **JWT** (JSON Web Token) is a text that says who the user is, signed by the server. After login, the client sends it with each request, so the user doesn't send the password again.

It has three parts separated by dots. This one was made with `create_access_token` and a test secret:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJzdWIiOiIzZjJiOGMxZS01YTQ3LTRkMGUtOWI2MS03YzJkOGU0ZjFhOTAiLCJleHAiOjE3OTgwNjI1Mjh9
.3N6fzB2G0c3LzLVD-_pxzuiQ_vjutwUXQeOlYipbsdk
```

```text
┌─ Header ─────────────────────────────────────────────┐
│ { "alg": "HS256", "typ": "JWT" }                     │
└──────────────────────────────────────────────────────┘
┌─ Payload ────────────────────────────────────────────┐
│ { "sub": "user-uuid", "exp": 1798048800 }            │
└──────────────────────────────────────────────────────┘
┌─ Signature ──────────────────────────────────────────┐
│ Generated using the encoded header, encoded payload, │
│ and secret key.                                      │
└──────────────────────────────────────────────────────┘
```

**Anyone can read it.** The header and payload are only encoded with **base64url**, which has no key:

```python
# General example: no secret needed
from jose import jwt

jwt.get_unverified_claims(token)
# {'sub': '3f2b8c1e-5a47-4d0e-9b61-7c2d8e4f1a90', 'exp': 1798062528}
```

So never put a password, a password hash or medical data in the payload. An id is enough: the server can look up the rest.

| | Encoding (base64url) | Signing (HS256) | Encryption |
|---|---|---|---|
| Purpose | Make data safe to put in a URL or header | Detect changes | Hide the content |
| Needs a key | No | Yes | Yes |
| Others can read the data | Yes | Yes | No |

Some systems do encrypt the token. Auth.js does it with its session cookie, for example. A normal JWT like this one is only signed.

**Interview Q:** *Is the data inside a JWT secret?*

No. The payload is encoded, not encrypted, so anyone who has the token can read it. The signature only stops them from changing it.

**Interview Q:** *What are the three parts of a JWT?*

The header says which algorithm was used, the payload holds the claims (such as the user's id and the expiry time), and the signature proves that neither was changed.

---

### 5. `HS256`: one secret signs and verifies

`HS256` is **HMAC with SHA-256**: it mixes the header, the payload and a secret key into a 32-byte signature.

```python
# HS256 signs and checks tokens with the same secret, which fits one API that both
# creates and reads its own tokens.
JWT_ALGORITHM = "HS256"
```

```mermaid
flowchart TD
    A["<b>Create JWT</b><br/>Claims + secret key"]
    B["<b>HS256 signing algorithm</b>"]
    subgraph T[" "]
        direction LR
        H["Header"] ---|"."| P["Payload"] ---|"."| S["Signature"]
    end
    V["<b>Verify JWT</b><br/>Using the same secret key"]
    A --> B --> T --> V
```

Using one key for both is called **symmetric** signing. To verify, the server calculates the signature again and compares it with the one in the token.

**What verification catches** (shortened; the project does this in `decode_access_token`):

```python
# General example
from jose import jwt

jwt.decode(token, secret, algorithms=["HS256"])
```

| Token | Result |
|---|---|
| Correct | The claims, as a dict |
| Payload changed, or signed with another secret | `JWTError: Signature verification failed.` |
| Expired | `ExpiredSignatureError: Signature has expired.` |
| Header says `"alg": "none"` or `HS512` | `JWTError: The specified alg value is not allowed` |

`ExpiredSignatureError` is a child of `JWTError`, so `except JWTError` catches all of them.

**Always pass `algorithms`.** The header comes from the client, so the server must decide which algorithm it accepts. In python-jose the argument is optional: without it, a token signed with `HS512` and the same secret was accepted too.

| | HS256 (symmetric) | RS256 (asymmetric) |
|---|---|---|
| Sign with | The shared secret | The private key |
| Verify with | The same secret | The public key |
| Who can create tokens | Everyone who can verify them | Only the holder of the private key |
| Fits | One API that creates and reads its own tokens | Several services that only need to verify |

**Interview Q:** *When would you choose RS256 instead of HS256?*

When other services must verify the tokens. With HS256 they'd need the secret, and could then create tokens too. With RS256 they get only the public key, which can verify but not sign.

**Interview Q:** *A user changes the id in their token's payload to an admin's id. What happens?*

The signature no longer matches the payload, so verification fails and the request gets a 401. They can't make a new signature without the secret.

---

### 6. `create_access_token`: the `sub` and `exp` claims

A **claim** is one piece of information in the payload. Some names are standard:

| Claim | Full name | Purpose |
|---|---|---|
| `sub` | Subject | Identifies the user |
| `exp` | Expiration time | Determines when the token expires |

```python
def create_access_token(user_id: str) -> str:
    claims = {
        "sub": user_id,
        "exp": datetime.now(UTC) + _token_lifetime(),
    }
    return jwt.encode(claims, _jwt_secret(), algorithm=JWT_ALGORITHM)
```

1. **Receive the user's id:** the UUID created at registration.
2. **Create the claims:** who the user is, and until when the token is valid.
3. **Calculate the expiry:** the current UTC time plus the lifetime from `.env`.
4. **Sign and encode:** `jwt.encode` gets the claims, the secret and the algorithm, and returns the text with three parts.

```text
Token lifetime: 30 minutes

Created at (UTC)                      Expires at (UTC)
14:00  ─────────────────────────────→  14:30

After expiration, the token must be rejected during verification.
```

`jwt.encode` turns the `datetime` into a **Unix timestamp**: the number of seconds since 1 January 1970 UTC. `1798048800` is 23 December 2026, 18:00 UTC.

**Gotcha: `datetime.now()` without `UTC`.** python-jose treats a time without a timezone as if it were UTC, so the expiry moves by your UTC offset. For a 30-minute token in December:

| Server's timezone | `datetime.now()` | `datetime.now(UTC)` |
|---|---|---|
| New York (UTC−5) | Already expired 4.5 hours ago: every new token is rejected | 30 minutes |
| Tokyo (UTC+9) | Valid for 9.5 hours | 30 minutes |

**Two more details:**

- **`sub` must be text.** With a number, `jwt.encode` works but `jwt.decode` fails with `Subject must be a string.` The UUID is already text here.
- **A token without `exp` never expires.** `jwt.decode` accepts it, unless you pass `options={"require_exp": True}`.

**Express comparison:** `jwt.sign({ sub: userId }, secret, { expiresIn: "30m" })` from the `jsonwebtoken` package.

**Interview Q:** *Why should an access token expire quickly?*

The server doesn't store it, so it's hard to cancel. If someone steals it, a short lifetime limits how long they can use it.

**Interview Q:** *Why put only the user's id in the token, and not the role?*

A role in the token stays the same until it expires, even if an admin changes it. With only the id, the server reads the current role from the database. The cost is one lookup per request.

---

### 7. `_jwt_secret`: never sign with an empty secret

```python
def _jwt_secret() -> str:
    """The signing secret from .env. Stops with a clear message if it is missing."""
    secret = os.getenv("JWT_SECRET")
    if not secret:
        raise RuntimeError("JWT_SECRET is not set. Add it to .env (see .env.example).")
    return secret
```

`if not secret` covers a missing variable (`None`) and an empty one (`""`). The **empty** one is the dangerous case:

| `JWT_SECRET` | `jwt.encode` without the check | With the check |
|---|---|---|
| Missing (`None`) | `JWSError: Expecting a string- or bytes-formatted key.` | `RuntimeError` with a clear message |
| Empty (`""`) | **Works.** Anyone can sign a valid token with `""` | `RuntimeError` with a clear message |
| `"abc"` | Works, but is easy to guess | Works: the check doesn't measure strength |

**Use a long random secret.** An attacker with one token can try secrets on their own computer, without sending any request to the server. The HS256 standard asks for at least 32 bytes:

```bash
openssl rand -hex 32    # 32 random bytes, written as 64 characters
```

**When does it fail?** The function runs when a token is created or checked, not when the app starts. With no secret, the server starts normally and the first login fails with a 500. Checking the settings at startup would show the problem at deployment instead (**fail fast**).

**Interview Q:** *What can someone do if your JWT secret leaks?*

Create a valid token for any user, without a password. Replace the secret at once. That also makes every existing token invalid, so all users must log in again.

**Interview Q:** *Why stop with an error instead of using a default secret?*

A default in the code is known to anyone who can read the code, and the app would seem to work. An error makes the problem visible, so someone sets a real secret.

---

### 8. `decode_access_token`: from a token back to a user id

`create_access_token` turns a user id into a token. `decode_access_token` does the opposite, and only for a token it can trust.

```python
def decode_access_token(token: str) -> str | None:
    try:
        claims = jwt.decode(
            token,
            _jwt_secret(),
            algorithms=[JWT_ALGORITHM],
            options={"require_exp": True, "require_sub": True},
        )
    except JWTError:
        return None
    user_id = claims.get("sub")
    return user_id if isinstance(user_id, str) and user_id else None
```

| Argument | Meaning |
|---|---|
| `token` | The text from the `Authorization` header |
| `_jwt_secret()` | The same secret that signed the token |
| `algorithms=[...]` | The algorithms the server accepts. `encode` takes one `algorithm`; `decode` takes a list, because a server can accept several |
| `options={...}` | `exp` and `sub` must be there |

`jwt.decode` checks the signature and the claims, and returns the payload as a dict:

```python
{"sub": "3f2b8c1e-5a47-4d0e-9b61-7c2d8e4f1a90", "exp": 1798062528}
```

**Every bad token gives `None`.** I tried these:

| Token | Error from `jwt.decode` |
|---|---|
| Expired | `Signature has expired.` |
| Payload changed, or another secret | `Signature verification failed.` |
| No `exp`, or no `sub` | `missing required key "exp" among claims` (or `"sub"`) |
| `HS512`, or `"alg": "none"` | `The specified alg value is not allowed` |
| Not a JWT, such as `hello` | `Not enough segments` |

**Gotcha: a wrong option name gives no error.** python-jose ignores options it doesn't know. With `"requires_exp"`, or with PyJWT's style `{"require": ["exp"]}`, a token without `exp` was accepted. A test with such a token would catch it.

**Why `except JWTError` and not `except Exception`?** If `JWT_SECRET` is missing, `_jwt_secret()` raises a `RuntimeError`, which isn't caught. The request gets a 500, so the server's mistake is visible. `except Exception` would answer "bad token" to every user and hide the real cause.

**Express comparison:** `jwt.verify(token, secret, { algorithms: ["HS256"] })` inside `try/catch`. In the `jsonwebtoken` package, `jwt.decode()` does **not** check the signature. In python-jose, `jwt.decode()` does.

**Interview Q:** *What does a server check before it trusts a JWT?*

The algorithm is one it allows, the signature matches, the token hasn't expired, and the claims it needs are there. Then the application checks that the user still exists and is active.

**Interview Q:** *Why catch only `JWTError`?*

A bad token is the client's problem and is expected. A missing secret is the server's problem, and it should fail loudly, not look like a wrong login.

---

### 9. `isinstance(user_id, str) and user_id`: what is left to check?

The last line returns the id only if it's text **and** not empty:

```python
return user_id if isinstance(user_id, str) and user_id else None
```

`isinstance(x, str)` checks the type while the code runs. An empty text is **falsy**, so `and user_id` rejects `""`.

`require_sub` is already on. So what does this line still catch? I signed tokens with different values for `sub`:

| `sub` in the token | `jwt.decode` | Last line | Result |
|---|---|---|---|
| `"abc-123"` | Accepted | Accepted | `"abc-123"` |
| Missing | Rejected: required | Not reached | `None` |
| `123` or `null` | Rejected: `Subject must be a string.` | Not reached | `None` |
| `""` | **Accepted** | **Rejected** | `None` |
| `" "` | Accepted | Accepted | `" "` |

- **Only the empty text needs this line.** `require_sub` asks if the claim is there, not if it has a useful value.
- **`isinstance` repeats a check of python-jose.** It's still useful: it doesn't depend on the library's behaviour, and a type checker then knows that the result is `str`.
- **`" "` gets through,** and the function doesn't check that the id is a UUID. That does no harm here: the next step looks for the user and finds nobody.

Only someone with the secret can sign such a token, so this is a second safety net, not the main protection. Several checks on top of each other are called **defense in depth**.

**JavaScript comparison:** `typeof userId === "string" && userId ? userId : null`

**Interview Q:** *If `require_sub` is `True`, why check the value again?*

`require_sub` only makes sure that the claim is there. An empty string passes it. The extra check rejects that, and keeps the function's promise: a real id or `None`.

---

## The whole flow

### 10. Registration and login, step by step

Both routes are built: `POST /users` and `POST /auth/login`.

```mermaid
flowchart TD
    subgraph reg["User registration"]
        direction TB
        R1["POST /users"] --> R2["hash_password(password)"] --> R3[("Store hashed password in TinyDB")]
    end
    subgraph log["User login"]
        direction TB
        L1["Submit email and password"] --> L2["Retrieve user from TinyDB"] --> L3["verify_password(password, stored_hash)"]
        L3 --> T["<b>True</b><br/>Login successful"]
        L3 --> F["<b>False</b><br/>401 Unauthorized"]
    end
    reg ~~~ log
```

Two steps aren't in the diagram:

- **Before hashing,** the request is validated: the email's shape and the password's length. Bad input gets a 422.
- **No user with this email:** there's no hash to check. The answer must be the same 401 as for a wrong password.

**Each file has one job (separation of concerns):**

| File | Responsibility |
|---|---|
| `main.py` | Creates the app and registers the routers |
| `user_models.py` | User data models, roles and validation, the `Token` response |
| `database.py` | TinyDB database operations |
| `security.py` | Password hashing and verification, creating and checking login tokens |
| `user_service.py` | Business rules, such as "the email must be new" |
| `dependencies.py` | `get_current_user`: finds the logged-in user for a route |
| `routers/` | HTTP endpoints |

`security.py` knows nothing about HTTP or TinyDB: it takes text and returns text or a boolean. The route decides that `False` becomes a 401.

**Interview Q:** *Walk me through what happens to a password from sign-up to login.*

At sign-up, the server validates it, hashes it with a random salt, and stores only the hash. At login, it finds the user by email and verifies the submitted password against the stored hash. If it matches, the user is logged in; if not, or if the user doesn't exist, the answer is the same 401.

**Interview Q:** *Should the browser hash the password before sending it?*

Not as a replacement for hashing on the server. If the server accepted a hash from the browser, that hash would work as the password: anyone who stole it could log in with it. Send the password over HTTPS and hash it on the server.

---

### 11. From login to token: how the pieces fit

The `POST /auth/login` route connects the functions:

```mermaid
flowchart TD
    A["<b>Client</b><br/>POST /auth/login: email and password"]
    B["<b>Authentication endpoint</b><br/>Receives login credentials"]
    C["<b>User service / database</b><br/>Retrieves the registered user"]
    D["<b>security.py</b><br/>verify_password()"]
    E["<b>security.py</b><br/>create_access_token(user.id)"]
    F["<b>Client</b><br/>Receives the JWT access token"]
    A --> B --> C --> D --> E --> F
```

```python
# routers/auth.py, after the user was found and the password checked
access_token = create_access_token(user.id)
token = Token(access_token=access_token)
return token      # {"access_token": "eyJ...", "token_type": "bearer"}
```

The diagram shows a successful login. If the user doesn't exist or the password is wrong, the flow stops with a 401 and no token is created.

The client then sends the token with each request:

```http
Authorization: Bearer <access_token>
```

**Bearer** means "whoever carries it": the server accepts the token from anyone who has it, so it must only travel over HTTPS.

**Creating tokens protects nothing by itself.** Each protected route must also verify the signature and the expiry before it answers. `get_current_user` in `dependencies.py` does this. So far, only `GET /auth/me` uses it.

**Interview Q:** *Explain token-based login from start to finish.*

The client sends the email and password. The server finds the user, verifies the password and returns a signed token with the user's id and an expiry time. The client sends it in the `Authorization: Bearer` header, and the server verifies the signature and expiry on each request.

**Interview Q:** *Why is this called stateless authentication?*

The server doesn't store a session. Everything it needs to check the token is in the token and the secret, so any copy of the server with the same secret can verify it.

---

### 12. `authenticate_user`: three failures, one answer

```python
def authenticate_user(email: str, password: str) -> User | None:
    user = get_user_by_email(email)
    if user is None or not user.is_active:
        return None
    if not verify_password(password, user.hashed_password):
        return None
    return user
```

```mermaid
flowchart TD
    A["Frontend submits email and password"] --> B["POST /auth/login"]
    B --> C["auth.py"]
    C --> D["user_service.authenticate_user"]
    D --> E["Find user by email"]
    E --> F["User exists and active?"]
    F -->|No| X["401 Unauthorized"]
    F -->|Yes| G["Verify password with bcrypt"]
    G --> H["Password correct?"]
    H -->|No| X
    H -->|Yes| I["Create JWT access token"]
    I --> J["Return Token response"]
```

| Failure reason | Response |
|---|---|
| Email doesn't exist | 401, `Incorrect email or password` |
| Password is incorrect | 401, `Incorrect email or password` |
| Account is deactivated | 401, `Incorrect email or password` |

One shared answer makes **user enumeration** harder: finding out which emails have an account.

An empty email or password never gets this far: FastAPI answers 422, `Field required`, before `login` runs. That reveals nothing about the account.

- **`or` protects `user.is_active`.** If `user` is `None`, Python stops there and never reads `.is_active`, which would raise an `AttributeError`.
- **`None`, not an error.** The service doesn't know about HTTP. The route turns `None` into the 401.
- **Text that isn't an email** also gives a 401: `get_user_by_email` catches the validation error and returns `None`.

**The time still gives it away.** bcrypt only runs when the user exists and is active. I measured the login route:

| Login attempt | Time |
|---|---|
| Unknown email, or deactivated account | About 1 ms |
| Wrong password | About 163 ms |

An attacker who measures this can tell which emails have an active account. The usual fix is to always run bcrypt once, with a fake hash when there's no user:

```python
# General example
DUMMY_HASH = hash_password("no user has this password")

user = get_user_by_email(email)
password_ok = verify_password(password, user.hashed_password if user else DUMMY_HASH)
if user is None or not user.is_active or not password_ok:
    return None
return user
```

With this version, both cases took the same time. My project doesn't have it yet. Registration also reveals emails, because a used email gets a 409. Limiting the number of attempts (**rate limiting**) helps against both.

**Interview Q:** *All login errors return the same message. Can an attacker still find out which emails exist?*

Yes, by timing. If the server skips the slow password check for unknown emails, those answers come back much faster. Run the check against a dummy hash so every attempt takes about the same time, and limit the number of attempts.

**Interview Q:** *Should a deactivated user see "Your account is deactivated"?*

Not before the password is checked, because that confirms the account exists. You can show it after a correct password, or keep one message for everything, as here.

---

### 13. The 401 and its `WWW-Authenticate` header

```python
if user is None:
    raise HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Incorrect email or password",
        headers={"WWW-Authenticate": "Bearer"},
    )
```

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer

{"detail": "Incorrect email or password"}
```

`WWW-Authenticate` tells the client which kind of login the server expects. The HTTP standard says a 401 must include it. `HTTPException` adds it only if you pass `headers`.

| Header | Direction | Purpose |
|---|---|---|
| `WWW-Authenticate: Bearer` | Server → client | "Use a bearer token" |
| `Authorization: Bearer <token>` | Client → server | "Here is my token" |

The frontend adds the token to each request:

```ts
// General example
const response = await fetch("http://localhost:8000/suppliers", {
  headers: { Authorization: `Bearer ${accessToken}` },
});
```

**From a browser, CORS must allow the token header.** My API allows only `Content-Type`, so a browser request with `Authorization` is stopped: the preflight gets a 400, `Disallowed CORS headers`. The login works, because it doesn't send that header. Before a frontend calls a protected route, the setting must become:

```python
# General example
allow_headers=["Content-Type", "Authorization"]
```

**Interview Q:** *What's the difference between `WWW-Authenticate` and `Authorization`?*

The server sends `WWW-Authenticate` with a 401 to say how to log in. The client sends `Authorization` with its token or credentials.

**Interview Q:** *Calls with a token work in Postman but fail in the browser. Why?*

Probably CORS. `Authorization` triggers a preflight request, and the server must list that header in its allowed headers. Postman isn't a browser, so it doesn't check CORS.

---

### 14. `get_current_user`: a valid token isn't enough

`decode_access_token` proves that **my server created the token** and that it hasn't expired. It doesn't know if the user was deleted or deactivated since then. `get_current_user` adds that check:

```python
# dependencies.py (docstring left out)
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="auth/login")


def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]) -> User:
    credentials_error = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    user_id = decode_access_token(token)
    if user_id is None:
        raise credentials_error
    user = get_user_by_id(user_id)
    if user is None or not user.is_active:
        raise credentials_error
    return user
```

```mermaid
flowchart TD
    A["React Frontend"] --> B["Request with Bearer token"]
    B --> C["Extract JWT"]
    C --> D["decode_access_token(token)"]
    D --> E["Valid token?"]
    E -->|No| N["Return None"]
    E -->|Yes| F["Extract user ID from sub"]
    F --> G["Find user by ID"]
    G --> H["User exists and active?"]
    H -->|No| X["401 Unauthorized"]
    N --> X
    H -->|Yes| Y["Allow authenticated request"]
```

"Extract JWT" is the job of `oauth2_scheme`. If there is no token to extract, the request stops there with a 401. This diagram doesn't show that, but the one in concept 15 does.

**Why the database lookup matters:**

| Time | Event |
|---|---|
| 10:00 | The user logs in and gets a token that is valid for 30 minutes |
| 10:10 | An administrator deactivates the account |
| 10:15 | The user requests `/auth/me` |
| 10:30 | The token expires |

At 10:15 the token is still valid: the signature is right and it hasn't expired. Only the database knows about the change, so the lookup is what stops the request. Without it, the user would keep access until 10:30.

**`credentials_error` is created once and raised in two places.** Creating an exception doesn't stop anything; only `raise` does. It's like `const error = new Error("...")` and a later `throw error` in JavaScript. Both failures then give exactly the same answer.

A route is protected when it asks for the user:

```python
# routers/auth.py (docstring left out)
@router.get("/me", response_model=UserRead)
def read_me(user: Annotated[User, Depends(get_current_user)]) -> User:
    return user
```

`response_model=UserRead` keeps the password hash out of the answer. I sent `GET /auth/me` different requests:

| Request | Answer | Stopped by |
|---|---|---|
| No `Authorization` header, or `Basic ...` | 401, `Not authenticated` | `oauth2_scheme` |
| The token without the word `Bearer` | 401, `Not authenticated` | `oauth2_scheme` |
| `Bearer x` | 401, `Could not validate credentials` | `decode_access_token` |
| Valid token, user deleted | 401, `Could not validate credentials` | `get_user_by_id` |
| Valid token, user deactivated | 401, `Could not validate credentials` | `is_active` |
| Valid token, active user | 200 | |

**Express comparison:** an auth middleware that sets `req.user` and calls `next()`, or answers 401.

**Interview Q:** *The token is valid. Why look up the user in the database?*

The token only shows what was true at login. The account may have been deleted or deactivated since then. The lookup also gives the route the current role: in my test, a user who became an admin after login could use an admin route with the old token.

**Interview Q:** *Walk me through a request to a protected route.*

The client sends `Authorization: Bearer <token>`. The server takes out the token, checks the signature and expiry, reads the user id from `sub`, and loads the user. If any step fails, the answer is a 401. If not, the route runs with that user.

---

### 15. `GET /auth/me`: the whole request, and how it differs from login

`/auth/me` answers "who am I?". A frontend calls it after login, or after a page reload, to show the user's email and role.

```ts
// General example
const response = await fetch("http://localhost:8000/auth/me", {
  headers: { Authorization: `Bearer ${accessToken}` },
});
const user = await response.json();   // { id, email, role, is_active, created_at }
```

The request has no user id and no email. The server takes the id from the signed token.

```mermaid
flowchart TD
    A["Frontend requests GET /auth/me"] --> B["FastAPI resolves dependencies"]
    B --> C["oauth2_scheme"]
    C --> D["Bearer token provided?"]
    D -->|No| X["401 Unauthorized"]
    D -->|Yes| E["get_current_user"]
    E --> F["decode_access_token"]
    F --> G["Valid token and user ID?"]
    G -->|No| X
    G -->|Yes| H["get_user_by_id"]
    H --> I[("TinyDB")]
    I --> J["User exists and is active?"]
    J -->|No| X
    J -->|Yes| K["Return User object"]
    K --> L["Inject User into read_me"]
    L --> M["Filter through UserRead"]
    M --> N["200 OK"]
```

All three "No" arrows give a 401, but the first one comes from `oauth2_scheme` and has its own message, `Not authenticated`. The other two say `Could not validate credentials`.

**Login and protected route side by side:**

| | `POST /auth/login` | `GET /auth/me` |
|---|---|---|
| Purpose | Authenticate credentials | Identify the current user |
| Input | Email and password | Bearer token |
| Dependency | `OAuth2PasswordRequestForm` | `get_current_user` |
| Database lookup | By email | By user ID |
| Security operation | Verify password | Verify JWT |
| JWT function | `create_access_token()` | `decode_access_token()` |
| Response model | `Token` | `UserRead` |

The slow bcrypt check runs only at login. The other requests check a signature, which is fast.

**Interview Q:** *Why does `/auth/me` not take a user id?*

The client could send someone else's id. The id in the token is signed, so the client can't change it. If a route does take an id from the client, the server must check that this user may see that record. Forgetting that check is a common security hole, called **IDOR** (insecure direct object reference).

**Interview Q:** *What's the difference between the login route and a protected route?*

Login checks a password and creates a token. A protected route checks the token and loads the user. The password is sent only once, and the token goes with every request after that.

---

## The project as a whole, and who may do what

### 16. The whole workflow in six steps

The goal of the project: before it, anyone who knew an address of the API could call it. After it, a request must show who sends it.

```mermaid
flowchart TD
    A["<b>1. Register</b><br/>POST /users"]
    B["<b>2. Store user and profile</b><br/>Hash password → TinyDB"]
    C["<b>3. Login</b><br/>POST /auth/login"]
    D["<b>4. Verify credentials</b><br/>Compare password with bcrypt hash"]
    E["<b>5. Generate JWT</b><br/>Return access_token"]
    F["<b>6. Access protected endpoint</b><br/>Authorization: Bearer #lt;token#gt;"]
    G["Valid token → 200"]
    H["Invalid token → 401"]
    A --> B --> C --> D --> E --> F
    F --> G
    F --> H
```

- **The diagram is the plan.** My project stores the user in step 2, but the profile isn't built yet.
- **"Valid token → 200" is the simple case.** A valid token only proves who you are. The answer can still be a 403 (not allowed) or a 404 (not found). Concept 17 adds that step.

**Interview Q:** *Tell me about a project where you added authentication.*

"I secured a FastAPI backend for a healthcare company. Users register, and the password is stored only as a bcrypt hash. Login checks it and returns a signed JWT that expires after 30 minutes. A shared dependency, `get_current_user`, verifies the token and loads the user, so a route is protected by one line. A deactivated user is blocked at once, because the user is loaded on every request."

---

### 17. Access levels: public, logged in, owner or admin

"Protected" can mean two things: **any** logged-in user, or only the **right** user. Decide this for each route before writing code.

| Route | Plan says | Safe rule |
|---|---|---|
| `POST /users`, `POST /auth/login` | Public | Public: nobody has a token yet |
| `GET /auth/me`, `GET /profiles/me`, `PUT /profiles/me` | Logged in | Logged in: the id comes from the token |
| `PUT /users/{id}` | Owner or admin | Owner or admin |
| `GET /users/{id}`, `DELETE /users/{id}` | Protected | **Owner or admin** |
| `GET /users` | Protected | **Admin only** |

**Why "protected" isn't enough for the last two rows.** I built `DELETE /users/{id}` with only `get_current_user`. User B sent a request with A's id: **204, and A's account was gone**. The token was valid, but nobody asked whose account it was. The plan itself warns about this: the official requirements don't say who may list or delete users, so the developer must decide.

**Code.** The rule is one dependency, built on `get_current_user`:

```python
# General example
def require_owner_or_admin(
    user_id: str,                                          # from the URL: /users/{user_id}
    current: Annotated[User, Depends(get_current_user)],   # from the token
) -> User:
    if current.id != user_id and current.role != Role.ADMIN:
        raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="Not allowed")
    return current


@router.get("/{user_id}", response_model=UserRead, dependencies=[Depends(require_owner_or_admin)])
def read_user(user_id: str) -> User: ...
```

A dependency can read the path parameter of its route: it only needs the **same name**, `user_id`.

```mermaid
flowchart TD
    A["Request with a user id in the URL"] --> B{"Valid token and active user?"}
    B -->|No| X["401 Unauthorized"]
    B -->|Yes| C{"Owner or admin?"}
    C -->|No| Y["403 Forbidden"]
    C -->|Yes| D{"Does the record exist?"}
    D -->|No| Z["404 Not Found"]
    D -->|Yes| E["200 OK"]
```

I sent `GET /users/{id}` as four different callers:

| Caller | Id of an existing user | Id that doesn't exist |
|---|---|---|
| No token | 401 | 401 |
| The owner | 200 | 403 |
| Another user | 403 | 403 |
| Admin | 200 | 404 |

**The order matters.** The permission check runs before the search. So another user gets a 403 in both columns, and can't find out which ids exist. If the route searched first, a 404 or a 403 would tell them.

**When the owner is stored in the record,** as in `order.user_id`, you must load the record first. Then answer **404** both for "doesn't exist" and "not yours", so the difference isn't visible. GitHub does this for private repositories.

**Interview Q:** *All your routes need a valid token. Is the API secure?*

Not yet. A token shows who the caller is, not what they may touch. Any logged-in user could read or delete someone else's record by changing the id in the URL. Each route that takes an id needs an ownership or role check. OWASP calls this **broken object level authorization**, and it's first on their list of API risks.

**Interview Q:** *Someone asks for a record that isn't theirs. 403 or 404?*

403 is the clear answer when it's no secret that the record exists. If its existence is private, 404 is better, because a 403 confirms that it's there. The same choice must be used everywhere.

---

### 18. Changing a role needs its own rule

"Owner or admin may update a user" has a hidden problem: **the owner may update the owner's role too**.

```python
# General example: the mistake
class UserUpdate(BaseModel):
    email: str | None = None
    role: Role | None = None       # an owner can send this
```

A normal user sent `PUT /users/{own id}` with `{"role": "admin"}`. I tried it with three versions of the model:

| `UserUpdate` | Answer | Role after |
|---|---|---|
| Has a `role` field | 200 | **`admin`**: the user could then read every account |
| No `role` field | 200 | `user`: the extra field is ignored |
| No `role` field, and `extra="forbid"` | 422, `Extra inputs are not permitted` | `user` |

The ownership check passed each time, because the user really was the owner. It protects the **record**, not each **field**.

**The fix:** leave `role` out of `UserUpdate`, and change roles in a separate route for admins only.

```python
# General example
class RoleUpdate(BaseModel):
    role: Role


@router.patch("/{user_id}/role", response_model=UserRead, dependencies=[Depends(require_admin)])
def change_role(user_id: str, body: RoleUpdate) -> User: ...
```

`UserCreate` in my project already works this way: it has no `role` field, and the service always sets `Role.USER`. An invalid role such as `"boss"` never gets in, because `Role` is an enum.

**Where does the first admin come from?** Nobody can register as one. A script or a direct change in the database creates it, never a public route.

**Interview Q:** *Users may edit their own account. How do you stop them from making themselves admin?*

The update model has no `role` field, so the server never reads it. Roles change only through a separate admin route. A test sends `role: "admin"` as a normal user and checks that the role didn't change.

**Interview Q:** *What are vertical and horizontal privilege escalation?*

**Vertical** is getting a higher role, such as a user who becomes an admin. **Horizontal** is reaching the data of another user with the same role. A role rule stops the first, and an ownership check stops the second.

---

### 19. The big picture: one page to review before an interview

**In one sentence:** before this project, anyone who knew a URL could call the API. After it, every sensitive request must show **who** is calling, and the API decides **what** they may do.

**The parts** (`/profiles` and Supabase are planned):

```text
React frontend
      │  HTTP + JWT
      ▼
FastAPI
  routers/          /auth  /users  /profiles  /suppliers    HTTP only
  dependencies.py   get_current_user                        the guard
  user_service.py   business rules
  security.py       bcrypt + JWT
  database.py       the only file that talks to TinyDB
      │
      ├── TinyDB      users, profiles, suppliers
      └── Supabase    inventory (next project)
```

**The story of one user:**

1. **Register:** the password is hashed, and the role is always `user`.
2. **Log in:** the password is checked against the hash, and the user gets a signed token that expires.
3. **Call a protected route:** the token goes in the `Authorization: Bearer` header.
4. **The guard checks:** is the token valid, and is the user still active? If not, **401**.
5. **The rule checks:** may this user do this? If not, **403**.
6. **The route runs.**

Steps 1 to 4 are **authentication** (who are you?). Step 5 is **authorization** (what may you do?).

**The 8 phases, and what was done by December 25, 2026:**

| Phase | Goal | Status |
|---|---|---|
| 1. Setup | Inspect the repo, add packages | Done |
| 2. Models | `User`, `Profile`, roles | User done, profile missing |
| 3. Services | Business rules | Register and find a user done, update and delete missing |
| 4. Security | bcrypt, JWT, `get_current_user` | Done |
| 5. Endpoints | 9 routes | 3 of 9: register, login, `/auth/me` |
| 6. Protection | Lock existing routes, add owner and admin rules | Missing: 7 routes are still open |
| 7. Testing | Good and bad requests | No tests for these routes yet |
| 8. Delivery | Docs and pull request | First part merged |

**The next project needs two things from here:** `get_current_user`, to know who is acting, and the user's UUID, saved as `user_uuid` in each inventory record. Both work already.

**Four things to remember:**

- **Hash passwords, sign tokens.** A JWT is signed, not encrypted, so never put secrets in it.
- **A valid token isn't permission.** Check the owner or the role too.
- **Load the user on each request,** so a deactivated account is blocked at once.
- **Each layer has one job,** so TinyDB can be replaced without touching the routes.

**Interview Q:** *Describe this project in 30 seconds, including what's left to do.*

"I secured a FastAPI backend for a healthcare company. Passwords are stored as bcrypt hashes, and login returns a signed JWT that expires. One shared dependency verifies the token and loads the user, so protecting a route takes one line. The code is layered: routes, services and data access. Next, I'm adding ownership and role checks, because a valid token only proves who you are."
