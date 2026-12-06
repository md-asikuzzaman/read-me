

# Git Rebase – Complete Notes & Cheat Sheet

A practical guide to understanding and using `git rebase` in real-world development workflows.

## 1. What is Git Rebase?

`git rebase` moves or replays commits from your current branch on top of another branch.

**Main purpose:**
- Keep Git history clean and linear.
- Integrate the latest changes from another branch.
- Avoid unnecessary merge commits.
- Make commit history easier to understand.

## 2. Basic Syntax

```bash
git rebase <target-branch>
```

**Important:** Git rebases the current branch onto the target branch.

Example:

```bash
git switch feat/login
git rebase main
```

This replays commits from `feat/login` on top of `main`.

## 3. Understand the Branches

Suppose the initial history looks like this:

```text
       A---B  (main)
      /
C----+
      \
       D---E  (feat/login)
```

After running:

```bash
git switch feat/login
git rebase main
```

The history becomes:

```text
C---A---B  (main)
         \
          D'---E'  (feat/login)
```

**Note:** `D'` and `E'` are new commits with new hashes. Rebase creates new commits instead of moving the original commits unchanged.

## 4. Fetch vs Pull vs Rebase

| Command | Purpose |
|---|---|
| `git fetch origin` | Downloads remote updates without changing your working branch |
| `git pull origin main` | Fetches and merges `main` into the current branch (default behavior) |
| `git pull --rebase origin main` | Fetches and rebases the current branch onto `origin/main` |
| `git rebase main` | Rebases current branch onto local `main` |
| `git rebase origin/main` | Rebases current branch onto remote-tracking `origin/main` |

### What is `origin/main`?

- `origin` = Remote repository name.
- `main` = Remote branch name.
- `origin/main` = Local remote-tracking reference representing the latest fetched state of remote `main`.

## 5. Recommended Workflow

When working on a feature branch, use this workflow to get the latest changes from remote `main`.

### Step 1: Check working directory

```bash
git status
```

Commit or stash uncommitted changes before rebasing.

### Step 2: Fetch remote updates

```bash
git fetch origin
```

This fetches updates for configured remote-tracking branches.

**Remember:**
- Updates `origin/main`, `origin/feat/login`, etc.
- Does not update your local `main`.
- Does not merge changes into your current branch.
- Does not modify your working files.

### Step 3: Switch to your feature branch

```bash
git switch feat/login
```

### Step 4: Rebase onto latest remote main

```bash
git rebase origin/main
```

Now your feature commits are replayed on top of the latest fetched `origin/main`.

### Step 5: Verify history

```bash
git log --oneline --graph --all --decorate
```

## 6. Understanding `git fetch origin`

Can you run this command from any branch?

**Yes!**

```bash
git fetch origin
```

You can run it from `main`, `feat/login`, or any other local branch.

It fetches updates for all configured remote-tracking branches. It does not switch branches or merge changes.

## 7. Understanding Local and Remote Branches

| Local branch | Remote-tracking branch |
|---|---|
| `main` | `origin/main` |
| `feat/login` | `origin/feat/login` |
| `feat/blog` | `origin/feat/blog` |

Example:

```bash
git fetch origin
git log main --oneline -5
git log origin/main --oneline -5
```

The local `main` and `origin/main` can point to different commits.

To update local `main`:

```bash
git switch main
git pull --ff-only origin main
```

## 8. What Happens When a Conflict Occurs?

Sometimes Git cannot automatically apply a commit.

Example:

```text
CONFLICT (content): Merge conflict in app.txt
error: could not apply abc1234
```

### Step 1: Check conflicted files

```bash
git status
```

### Step 2: Open the conflicted file

You may see:

```text
<<<<<<< HEAD
Content from the target branch
=======
Content from your feature branch
>>>>>>> abc1234
```

Edit the file and keep the correct content. Remove the conflict markers.

### Step 3: Mark the conflict as resolved

```bash
git add app.txt
```

### Step 4: Continue rebase

```bash
git rebase --continue
```

Repeat if another conflict occurs.

### Useful conflict commands

```bash
# Continue after resolving conflicts
git rebase --continue

# Cancel the entire rebase
git rebase --abort

# Skip the current commit (only when intentionally discarding it)
git rebase --skip
```

## 9. Important Rebase Rules

1. `git rebase <target>` always rebases the current branch.
2. The target can be any suitable branch, not only `main`.
3. Rebase rewrites commit history and creates new commit hashes.
4. Avoid rebasing shared branches that other developers are using.
5. Resolve conflicts before continuing.
6. Check `git status` before starting a rebase.
7. `git fetch` does not automatically update local branches.

## 10. Rebase vs Merge

| Git Rebase | Git Merge |
|---|---|
| Replays commits | Combines branch histories |
| Rewrites commit hashes | Preserves existing commits |
| Can create linear history | May create a merge commit |
| Useful for updating feature branches | Useful for integrating shared branches |

### Rebase Example

```bash
git switch feat/login
git rebase main
```

### Merge Example

```bash
git switch main
git merge feat/login
```

## 11. Useful Git Commands

```bash
# Show all branches
git branch -a

# Show current branch
git branch --show-current

# Fetch remote updates
git fetch origin

# Show commit history
git log --oneline --graph --all --decorate

# Check working directory
git status

# Rebase current branch onto main
git rebase main

# Rebase current branch onto remote main
git rebase origin/main

# Abort rebase
git rebase --abort
```

## 12. Quick Revision – Most Important Workflow

```bash
git status
git fetch origin
git switch feat/login
git rebase origin/main
git status
```

**Remember this simple concept:**

- `fetch` → Get the latest remote updates.
- `rebase` → Replay your current branch commits on top of another branch.
- `merge` → Combine two branch histories.

---

**Golden Rule:** Rebase your own feature branches when needed, but avoid rewriting shared branch history unless your team explicitly agrees.

