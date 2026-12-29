# Git Reset and Revert Commands

## 1. Unstage a File

```bash
git reset HEAD README.md
```

Alternative:

```bash
git restore --staged README.md
```

## 2. Soft Reset

```bash
git reset --soft HEAD~1
```

Keeps changes staged.

## 3. Mixed Reset

```bash
git reset --mixed HEAD~1
```

Keeps changes in the working directory but unstaged.

## 4. Hard Reset

```bash
git reset --hard HEAD~1
```

Discards changes in the working directory and staging area relative to the target commit.

Use only when you are certain.

## 5. Reset to a Specific Commit

```bash
git reset --soft COMMIT_HASH
```

## 6. Revert a Commit

```bash
git revert COMMIT_HASH
```

## 7. Revert Without Immediately Creating a Commit

```bash
git revert --no-commit COMMIT_HASH
```

## 8. View Commit History

```bash
git log --oneline
```

## 9. Inspect Reflog

```bash
git reflog
```

Reflog may help locate previous branch positions after a reset.