# Git Interview Notes: Securing the API

> **Source:** project, HealthCore "Securing the API" (4Geeks Academy, started December 2026).
> **Tools:** Git.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *HealthCore AI-driven Engineering* notes, which cover the pre-commit workflow and why files are staged by name instead of with `git add .`.
> The staged files are the real ones from the project's `feature/auth-api` branch. Snippets marked **General example** aren't from the project. Every output shown was checked by running it.

## Contents

**Checking a commit before making it**
1. Working tree, staging area, last commit: what each `git diff` compares
2. `git diff --cached --name-only`: which files will be committed
3. Using the list in a pre-commit check

---

## Checking a commit before making it

### 1. Working tree, staging area, last commit: what each `git diff` compares

Git keeps a change in one of three places:

- **Working tree:** the files on disk, as you edit them.
- **Staging area** (also called the **index**): the exact content the next commit will contain.
- **HEAD:** the last commit on the current branch.

`git add` copies a file's **current content** into the staging area. `git diff` compares two of these places, and the option decides which two:

| Command | Compares | Answers |
|---|---|---|
| `git diff` | Working tree ↔ staging area | What have I **not** staged yet? |
| `git diff --cached` | Staging area ↔ HEAD | What will the next commit contain? |
| `git diff HEAD` | Working tree ↔ HEAD | What changed since the last commit, staged or not? |

```mermaid
flowchart LR
    W["Working tree<br/>files on disk"] -->|git add| S["Staging area<br/>next commit"]
    S -->|git commit| H["HEAD<br/>last commit"]
    S -->|git restore --staged| W
```

`git restore --staged <file>` takes a file out of the next commit. Your edits on disk stay as they are.

**A file can be in both lists.** Stage a file, then edit it again, and only the first version is staged:

```bash
# General example
echo v2 > pyproject.toml
git add pyproject.toml
echo v3 > pyproject.toml      # edited again after git add

git status --short            # MM pyproject.toml
git diff --cached             # -v1  +v2   (this gets committed)
git diff                      # -v2  +v3   (this doesn't)
```

In `git status --short`, the first letter is the staged change and the second is the unstaged one.

**Interview Q:** *You staged a file, edited it again, then committed. Which version is in the commit?*

The version from the moment of `git add`. The later edit stays in the working tree as an unstaged change. Run `git add` again to include it.

**Interview Q:** *`git diff` prints nothing, but you know you changed files. Why?*

They're probably already staged, and plain `git diff` shows only unstaged changes. Use `git diff --cached`. New files that were never added don't show either: Git isn't tracking them yet, so look at `git status`.

---

### 2. `git diff --cached --name-only`: which files will be committed

- `--cached` compares the staging area with the last commit. `--staged` is the same option under a clearer name.
- `--name-only` prints only the file paths, one per line, without the changed lines.

```bash
git diff --cached --name-only
# .env.example
# pyproject.toml
# uv.lock
```

It only reads, so it's always safe to run. Empty output means nothing is staged.

**Choose how much detail you want:**

| Option | Shows |
|---|---|
| (none) | Every changed line |
| `--stat` | Each file with its number of changed lines |
| `--name-status` | Each file with a letter: `A` added, `M` modified, `D` deleted, `R` renamed |
| `--name-only` | Only the paths |

**Gotcha: deleted files are in the list too**, and `--name-only` doesn't mark them. A script that opens each file would fail on one. `--diff-filter=d` leaves deleted files out (a lowercase letter excludes, an uppercase one selects):

```bash
# General example: old.txt was deleted
git diff --cached --name-status                    # A new.py   D old.txt
git diff --cached --name-only                      # new.py  old.txt
git diff --cached --name-only --diff-filter=d      # new.py
```

**Interview Q:** *How do you see exactly which files your next commit will include?*

`git diff --cached --name-only`. It lists the staged files only. `git status` shows them too, but mixed with unstaged and untracked files and written for people to read.

**Interview Q:** *What is the difference between `--cached` and `--staged`?*

None for `git diff`: they're synonyms. "Cache", "index" and "staging area" are all names for the same place.

---

### 3. Using the list in a pre-commit check

One plain path per line is easy to pass to another command. My project's `AGENTS.md` requires this check before every commit, to catch protected files:

```bash
# Shortened: the real pattern lists every protected path
git diff --cached --name-only | grep -E '(^|/)(uv\.lock|AGENTS\.md)$|^\.agents/'
# uv.lock
```

Here it caught `uv.lock`, a protected file. That isn't always a mistake: adding packages with `uv add` changes the lockfile, and it belongs in the same commit as `pyproject.toml`. The check makes a person confirm it instead of letting it through unnoticed.

Tools such as lint-staged use the same idea: they run the linter only on the staged files, so the check stays fast in a large repo.

**Interview Q:** *How would you stop a `.env` file from being committed?*

Put it in `.gitignore` first. As a second barrier, add a pre-commit hook that searches `git diff --cached --name-only` for `.env` and exits with an error if it finds it. If a secret was already pushed, removing the file isn't enough: it's still in the history, so replace the secret.
