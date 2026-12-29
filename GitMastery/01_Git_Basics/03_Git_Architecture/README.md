# Git Architecture

## 1. Definition

Git architecture describes how Git manages project files, tracks modifications and stores committed snapshots.

Git primarily uses three local areas:

1. Working Directory
2. Staging Area
3. Local Repository

A remote repository is commonly used for sharing commits.

## 2. Working Directory

### Definition

The working directory is the folder containing the project files you are currently editing.

### Example

Your project contains:

- index.html
- style.css
- script.js

When you edit `index.html`, the change exists in your working directory.

### Use Case

Use the working directory to create, edit and delete project files before staging them.

### Important Command

`git status`

Shows which files have been modified, created or deleted.

## 3. Staging Area

### Definition

The staging area is where you select changes that should be included in your next commit.

It allows you to choose exactly which modifications you want to save.

### Example

You modify three files:

- index.html
- style.css
- script.js

You only want to commit the HTML changes.

Use:

`git add index.html`

Only that file's current staged contents are prepared for the next commit.

### Use Case

Useful when several files have changed but you want separate, meaningful commits.

### Important Commands

- `git add filename`
- `git add .`
- `git add -A`
- `git reset filename`

## 4. Local Repository

### Definition

The local repository stores Git commit history, snapshots, branches and other repository metadata.

Git stores this information in the hidden `.git` directory.

### Example

You stage your changes and execute:

`git commit -m "Add student page"`

Git creates a commit containing the staged snapshot.

### Use Case

Use the local repository to maintain project history and work offline.

### Important Commands

- `git commit`
- `git log`
- `git show`
- `git branch`

## 5. Remote Repository

### Definition

A remote repository is another copy of a Git repository, commonly hosted on GitHub, GitLab or Bitbucket.

### Example

Your project exists locally and you want to share it on GitHub.

You connect the local repository to a remote GitHub repository.

Then use:

- `git push`
- `git pull`
- `git fetch`

### Use Case

Useful for collaboration, backup of committed work and accessing projects across different computers.

## 6. Complete Git Architecture Workflow

Working Directory → Staging Area → Local Repository → Remote Repository

Explanation:

1. Modify project files.
2. Stage selected changes.
3. Commit the staged snapshot.
4. Push commits to the remote repository.

## 7. Important Differences

| Area | Purpose |
|---|---|
| Working Directory | Edit files |
| Staging Area | Prepare changes |
| Local Repository | Save commits |
| Remote Repository | Share commits |

## 8. Practice Example

Create a new Git repository.

Create three files:

- index.html
- style.css
- script.js

Modify all three files.

Stage only `index.html`.

Check the status.

Commit the staged changes.

Inspect the commit history.

Then stage and commit the remaining files separately.

## 9. Interview Questions

**Q1. What is the staging area?**

It is an intermediate area where changes are selected before creating a commit.

**Q2. Where does Git store repository data?**

Inside the `.git` directory.

**Q3. What is a working directory?**

The project directory where files are created, modified and deleted.

**Q4. Is the remote repository mandatory?**

No. Git works without a remote repository.

**Q5. What is a commit?**

A commit records a snapshot of the staged project contents.

## 10. Summary

Git architecture helps developers understand how changes move from editing to staging, committing and sharing.