# Git Interview Notes: Supplier Directory API

> **Source:** project, HealthCore "Supplier Directory, Lightweight Storage API" (4Geeks Academy, started December 2026), worked on in the HealthCore monorepo fork with pull requests into `main`.
> **Tools:** Git, GitHub pull requests.
> **Only new knowledge:** concepts already in earlier notes are left out. Builds on: the *HealthCore AI-driven Engineering* notes, which cover the pre-commit workflow (feature branch, `git status`, `git diff --stat`, staging files by name); and the *Magic Gourd portfolio* notes, which cover `git mv` and `git worktree`.
> Commands and branch names come from the project (`main`, `feature/supplier-directory`, `feature/auth-api`, and the extra `feature/memory-bank-update` that was removed). Every output shown was checked by running it in a throwaway repository.

## Contents

**Branches and merging**
1. Fast-forward: moving a branch name forward
2. `git merge --ff-only`: catch up without surprises
3. Moving a commit to another branch with a fast-forward

**Cleaning up branches**

4. Deleting a branch deletes the name, not the commits
5. One branch per project: a follow-up PR from a merged branch

---

## Branches and merging

### 1. Fast-forward: moving a branch name forward

A branch is just a **name that points at one commit**. When a branch has no commits of its own and the other branch is simply further along the same line, Git can update it by **sliding the name forward**. That is a **fast-forward**: no new commit is created, and the history doesn't change.

In the project, `feature/auth-api` was created from an older `main` and never got its own commits. Then `main` gained 13 commits (the supplier code and two merged PRs):

```
Before:
main              A ─ B ─ C ─ ... ─ 377d01a   (13 new commits)
feature/auth-api  A                            (still points at the old spot)

After the fast-forward:
main              A ─ B ─ C ─ ... ─ 377d01a
feature/auth-api                    377d01a   (moved forward, same commit)
```

```bash
git switch feature/auth-api
git merge --ff-only main
# Updating 9d7e1c7..bce717e
# Fast-forward
```

**Interview Q:** *What is a fast-forward merge?*

When the current branch has no commits of its own, and the branch being merged contains everything it has plus newer commits, Git just moves the branch pointer forward to the newer commit. No merge commit is created, and the history stays one straight line.

---

### 2. `git merge --ff-only`: catch up without surprises

`--ff-only` means: update the branch **only** if a fast-forward is possible. If both branches have their own new commits (they have **diverged**), a plain `git merge` would quietly create an extra **merge commit**. With `--ff-only`, Git refuses and changes nothing:

```bash
git merge --ff-only main
# fatal: Not possible to fast-forward, aborting.
```

```mermaid
flowchart TD
    start["git merge --ff-only main"]
    own{"Does the current branch<br/>have commits of its own?"}
    ff["Fast-forward:<br/>the branch name moves forward"]
    stop["Refuse:<br/>fatal: Not possible to fast-forward<br/>nothing changes"]

    start --> own
    own -->|No| ff
    own -->|Yes| stop

    style ff fill:#e6f5e6,stroke:#e6f5e6
    style stop fill:#fdecec,stroke:#fdecec
```

| Command | Branch has no own commits | Branch has own commits |
|---|---|---|
| `git merge main` | moves forward | creates a merge commit (two parents) |
| `git merge --ff-only main` | moves forward | refuses, nothing changes |

Checked by running: after a plain `git merge` on diverged branches, the new commit's message was `Merge branch 'main' into feature/auth-api` and it had two parents.

**Interview Q:** *Why use `--ff-only` instead of a plain `git merge`?*

When a branch should only be catching up, `--ff-only` guarantees nothing unexpected happens: either the branch moves forward, or Git stops with an error and you decide what to do (merge, rebase, or check what went wrong). A plain merge would silently add a merge commit when the branches have diverged.

**Interview Q:** *Git says "Not possible to fast-forward". What does it mean, and what are your options?*

Both branches have commits the other doesn't have. The options are a real merge (`git merge`, which creates a merge commit) or a rebase (`git rebase main`, which replays your commits on top of `main`). Nothing was changed by the failed command, so it is safe to look first, for example with `git log --oneline main..HEAD`.

---

### 3. Moving a commit to another branch with a fast-forward

In the project, a memory-bank fix was committed on a new branch, `feature/memory-bank-update`, created from `main`. The team keeps one remote branch per project, so the commit belonged on `feature/supplier-directory`. That branch was already contained in `main`, so it could simply fast-forward to the fix:

```bash
git switch feature/supplier-directory
git merge --ff-only feature/memory-bank-update
# Updating 717639c..d0c3b61
# Fast-forward

git log --oneline -1
# d0c3b61 (HEAD -> feature/supplier-directory, feature/memory-bank-update) FIX
```

```
Before:
feature/supplier-directory  ... ─ 34b6986
feature/memory-bank-update  ... ─ 34b6986 ─ 923eb05 ─ 51e7cb9 (the fix)

After git merge --ff-only feature/memory-bank-update:
feature/supplier-directory  ... ─ 34b6986 ─ 923eb05 ─ 51e7cb9
feature/memory-bank-update  ... ─ 34b6986 ─ 923eb05 ─ 51e7cb9   (same commit, two names)
```

The commit isn't copied or changed: both branch names now point at the same commit. Right after `git switch`, the files look old for a moment, because the working tree shows the branch you switched to; the fast-forward brings the fix in.

**Interview Q:** *You committed on the wrong branch. How can you get the commit onto the right one?*

If the right branch is an ancestor of the wrong one, switch to it and `git merge --ff-only <wrong-branch>`: the name moves forward and the commit is now on both. If the branches have diverged, use `git cherry-pick <commit>` to copy just that commit. Then delete the wrong branch.

---

## Cleaning up branches

### 4. Deleting a branch deletes the name, not the commits

Deleting a branch removes only the **name**. A commit stays in the history as long as another branch (or tag) still reaches it.

```bash
git branch -d feature/memory-bank-update              # local name
# Deleted branch feature/memory-bank-update (was d0c3b61).
git push origin --delete feature/memory-bank-update   # the branch on GitHub
```

| Command | What it does |
|---|---|
| `git branch -d <name>` | deletes the local name, but **refuses** if its commits aren't on another branch |
| `git branch -D <name>` | forces the delete, even if commits would be left without a branch |
| `git push origin --delete <name>` | deletes the branch on the remote (GitHub) |
| GitHub's **Delete branch** button on a PR | the same as the remote delete |

Checked by running: `git branch -d` on a branch with an unmerged commit printed `error: the branch 'side' is not fully merged` and kept it. After `git branch -D`, that commit could still be shown by its hash. It is no longer on any branch, though, so Git's cleanup removes it eventually.

**Interview Q:** *If you delete a branch, are its commits lost?*

No, if another branch still contains them: only the name is removed. That's why you check first that the commit is on the other branch (`git log --oneline -1 <other-branch>`), then use `-d`, which refuses when commits would be left without a branch. `-D` skips that check.

**Interview Q:** *What's the difference between `git branch -d` and `git branch -D`?*

`-d` is the safe delete: it refuses if the branch has commits that aren't merged anywhere else. `-D` forces the delete. Use `-D` only when you really want to throw that work away.

---

### 5. One branch per project: a follow-up PR from a merged branch

A branch can be used for **another** pull request after it was merged. In the project, `feature/supplier-directory` was merged in PR #6. A follow-up fix was then added to the same branch and merged in PR #7, so the remote kept one branch per project instead of a new branch for every small fix.

```mermaid
flowchart TD
    a["feature/supplier-directory<br/>supplier routes"]
    b["PR #6 merged into main"]
    c["New commit on the same branch<br/>memory bank fix"]
    d["PR #7 merged into main"]
    e["Branch kept<br/>(Delete branch not clicked)"]

    a --> b --> c --> d --> e
```

```bash
git switch feature/supplier-directory
git merge --ff-only feature/memory-bank-update   # bring the fix onto the project branch
git push
# then on GitHub: New pull request, base main, compare feature/supplier-directory
```

A PR only shows the commits that `main` doesn't have yet, so PR #7 showed just the new commit, not the work already merged in PR #6.

**Interview Q:** *Can you open a new pull request from a branch that was already merged?*

Yes. Add new commits to it and open a new PR. GitHub compares the branch with `main` and shows only the commits `main` doesn't have yet. Keeping one long-lived branch per project keeps the remote tidy; the trade-off is that the branch must stay up to date with `main` (for example with `git merge --ff-only main`) before new work starts on it.
