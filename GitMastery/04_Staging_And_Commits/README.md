# Module 04 – Staging and Commits

## Overview

Learn how Git tracks changes, stages files, creates commits and manages project history.

## Topics

| No. | Topic | Level |
|---|---|---|
| 01 | Staging Area | Beginner |
| 02 | Git Add | Beginner |
| 03 | Git Commit | Beginner |
| 04 | Commit Messages | Beginner |
| 05 | Git Diff | Intermediate |
| 06 | Amend Commit | Intermediate |
| 07 | Reset and Revert | Advanced |
| 08 | Undo Changes | Intermediate |
| 09 | Commit History | Intermediate |
| 10 | Practical Project | Advanced |

## Important Commands

```bash
git status
git add .
git add -A
git commit -m "message"
git diff
git diff --staged
git commit --amend
git reset --soft HEAD~1
git reset --mixed HEAD~1
git revert COMMIT_HASH
git restore filename
git log --oneline
git show HEAD
```

## Main Git Workflow

```text
Modify Files
     |
     v
Working Directory
     |
     | git add
     v
Staging Area
     |
     | git commit
     v
Local Repository
     |
     | git push
     v
Remote Repository (GitHub)
```

## Learning Outcome

After completing this module, you should understand how to stage, commit, compare, undo and manage changes in Git.

## Practical Project

GitCommitLab – A hands-on project covering the complete staging and commit workflow.

## Important Safety Note

Practice destructive operations such as `git reset --hard` only in disposable repositories. Understand the effects before executing them.