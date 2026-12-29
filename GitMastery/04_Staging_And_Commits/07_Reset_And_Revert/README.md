# Git Reset and Revert

## 1. What is Git Reset?

`git reset` moves the current branch reference to another commit.

Depending on the reset mode, it can also change the staging area and working directory.

## 2. What is Git Revert?

`git revert` creates a new commit that reverses the changes introduced by an earlier commit.

## 3. Why Are They Used?

Developers use reset and revert to:
- Undo mistakes.
- Remove incorrect commits from local history.
- Unstage files.
- Reverse changes safely.
- Correct project history.

## 4. Types of Git Reset

### Soft Reset

```bash
git reset --soft HEAD~1
```

Moves the branch back one commit but keeps the undone commit's changes staged.

### Mixed Reset

```bash
git reset --mixed HEAD~1
```

Moves the branch back and unstages the undone commit's changes, keeping them in the working directory.

This is the default reset mode.

### Hard Reset

```bash
git reset --hard HEAD~1
```

Moves the branch back and discards changes in the index and working directory that differ from the target commit.

WARNING: This can destroy uncommitted work.

## 5. Git Revert

```bash
git revert COMMIT_HASH
```

Creates a new commit that reverses the specified commit.

## 6. Reset vs Revert

| Feature | Reset | Revert |
|---|---|---|
| Changes branch history | Yes | No, adds a new commit |
| Creates a new commit | No | Yes |
| Best for | Local history correction | Reversing shared changes |
| Shared branch safety | Use carefully | Generally safer |

## 7. Real-World Use Case

A developer makes an incorrect commit on a shared branch.

Instead of rewriting shared history, they use git revert to create a new commit that undoes the incorrect changes.