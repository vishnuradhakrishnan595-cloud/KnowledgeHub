# Git Add

## 1. What is git add?

`git add` is a Git command used to add new files or changes to the staging area.

It prepares changes for the next commit.

## 2. Why Is It Used?

Before saving changes through a commit, developers select the files they want Git to include.

`git add` performs this selection.

## 3. Syntax

```bash
git add filename
```

## 4. Common Uses

- Stage one file.
- Stage multiple files.
- Stage all changes.
- Stage a specific folder.
- Stage selected portions of a file.

## 5. Real-World Example

Suppose you modify:
- login.html
- register.html
- style.css

You can stage only login.html if you want to commit that change separately.

## 6. Important Point

`git add .` stages changes under the current directory, including new, modified and deleted files. It does not stage ignored files.