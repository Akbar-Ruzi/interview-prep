# Authentication Interview Notes: Securing the API

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Stack:** Python 3.15, FastAPI, passlib (installed through `libpass`) with bcrypt, TinyDB.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *StackMeet* authentication notes, which cover hashing vs encryption, why bcrypt is slow on purpose, and why a wrong email and a wrong password get the same answer; and this project's Python notes, which cover the 72-byte password limit.
> Snippets come from `services/api/security.py`. Snippets marked **General example** aren't in the project. Every output shown was checked by running it.

## Contents

**Passwords**
1. What is a salt? Inside a bcrypt hash
2. `hash_password` and `verify_password`: never compare two hashes
3. `except ValueError: return False`: fail closed

**The whole flow**

4. Registration and login, step by step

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

## The whole flow

### 4. Registration and login, step by step

Registration is built. The login route comes next in the project.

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
| `user_models.py` | User data models, roles and validation |
| `database.py` | TinyDB database operations |
| `security.py` | Password hashing and verification |
| `user_service.py` | Business rules, such as "the email must be new" |
| `routers/` | HTTP endpoints |

`security.py` knows nothing about HTTP or TinyDB: it takes text and returns text or a boolean. The route decides that `False` becomes a 401.

**Interview Q:** *Walk me through what happens to a password from sign-up to login.*

At sign-up, the server validates it, hashes it with a random salt, and stores only the hash. At login, it finds the user by email and verifies the submitted password against the stored hash. If it matches, the user is logged in; if not, or if the user doesn't exist, the answer is the same 401.

**Interview Q:** *Should the browser hash the password before sending it?*

Not as a replacement for hashing on the server. If the server accepted a hash from the browser, that hash would work as the password: anyone who stole it could log in with it. Send the password over HTTPS and hash it on the server.
