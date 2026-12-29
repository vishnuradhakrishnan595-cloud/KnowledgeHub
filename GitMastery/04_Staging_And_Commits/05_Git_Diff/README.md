# Git Diff

## 1. What is Git Diff?

Git diff is a command used to compare changes between files, the working directory, staging area and commits.

## 2. Why Is It Used?

Developers use git diff to:
- Review code changes.
- Find accidental modifications.
- Check changes before committing.
- Compare staged and unstaged changes.
- Compare different commits.

## 3. Important Concepts

### Unstaged Changes
Changes made to files but not added to the staging area.

### Staged Changes
Changes already added to the staging area.

### Commit Comparison
Differences between two saved commits.

## 4. How Diff Output Works

Example:

```diff
- old content
+ new content
```

`-` represents removed content.

`+` represents added content.

## 5. Real-World Use Case

Before submitting code for review, a developer runs git diff to check exactly what was modified.