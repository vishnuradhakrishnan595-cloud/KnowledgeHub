# Git Commit

## 1. What is a Git Commit?

A commit is a saved snapshot of the staged changes in a Git repository.

Each commit has a unique identifier called a commit hash.

## 2. Why Do We Need Commits?

Commits allow developers to:
- Save project progress.
- Track changes over time.
- Understand who changed something.
- Restore earlier versions.
- Collaborate with other developers.

## 3. How Does It Work?

1. Modify project files.
2. Stage selected changes.
3. Create a commit.
4. Git stores the commit in local repository history.

## 4. Commit Information

A commit generally contains:
- Commit hash.
- Author information.
- Committer information.
- Commit message.
- References to project content.
- Parent commit information (except root commits).

## 5. Real-World Example

A developer finishes implementing user registration.

They stage the related changes and create:

```text
Add user registration feature
```

This creates a new entry in the project's history.

## 6. Important Point

A normal Git commit is saved locally. It does not automatically upload changes to GitHub.