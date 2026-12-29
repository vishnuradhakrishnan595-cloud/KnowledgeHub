# Git Workflow

## 1. Definition

Git workflow is the sequence of operations developers follow to manage code changes using Git.

A typical basic workflow is:

1. Create or modify files.
2. Check changes.
3. Stage changes.
4. Commit changes.
5. Push commits to a remote repository.

## 2. Why Is Git Workflow Important?

Without a proper workflow:
- Changes may be committed accidentally.
- Project history may become confusing.
- Developers may overwrite each other's work.
- Recovering mistakes can become difficult.

A consistent workflow keeps project history organized.

## 3. Basic Git Workflow

### Step 1: Check Repository Status

Command:

`git status`

Purpose:

Shows modified, untracked and staged files.

### Step 2: Create or Modify Files

Example:

Create a file called `students.txt`.

Add student information.

### Step 3: Stage Changes

Command:

`git add students.txt`

Purpose:

Prepares the file's current contents for the next commit.

### Step 4: Create a Commit

Command:

`git commit -m "Add student information"`

Purpose:

Records the staged snapshot in the local repository.

### Step 5: View Commit History

Command:

`git log --oneline`

Purpose:

Displays a compact list of commits.

### Step 6: Push to GitHub

Command:

`git push origin main`

Purpose:

Uploads local commits to the remote main branch, assuming the branch and remote are configured.

## 4. Real-World Example

Imagine developing a student management application.

Day 1:
- Create the project.
- Add the initial HTML page.
- Commit the initial version.

Day 2:
- Add student information.
- Stage the changes.
- Commit the new feature.

Day 3:
- Add a search feature.
- Create a separate feature branch.
- Develop and test the search feature.
- Merge it into the main branch.

Day 4:
- Push your work to GitHub.

This is a simple practical Git workflow.

## 5. Important Workflow Commands

| Command | Use |
|---|---|
| `git status` | Inspect changes |
| `git add .` | Stage changes |
| `git commit -m "message"` | Record snapshot |
| `git diff` | Inspect unstaged changes |
| `git log --oneline` | Inspect history |
| `git push` | Upload commits |
| `git pull` | Integrate remote updates |

## 6. Best Practices

- Check `git status` before committing.
- Make small, meaningful commits.
- Write clear commit messages.
- Avoid committing passwords and API keys.
- Use feature branches for new features.
- Pull or fetch remote changes regularly.
- Review changes before staging.

## 7. Practice Exercises

1. Create a new Git repository.
2. Create a text file.
3. Add content to the file.
4. Stage and commit it.
5. Modify the file and inspect the difference.
6. Create a second commit.
7. Inspect the commit history.

## 8. Interview Questions

**Q1. What is Git workflow?**

It is the process of managing code changes using Git operations such as staging, committing, branching and pushing.

**Q2. What is the purpose of git add?**

It selects changes for the next commit.

**Q3. What does git commit do?**

It creates a commit from the staged snapshot.

**Q4. What is the difference between git push and git commit?**

Commit saves changes in the local repository. Push uploads local commits to a remote repository.

## 9. Summary

A consistent Git workflow helps developers track changes, maintain project history and collaborate efficiently.