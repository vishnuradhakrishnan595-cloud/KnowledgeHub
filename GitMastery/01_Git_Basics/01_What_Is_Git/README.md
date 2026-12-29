# What Is Git?

## 1. Definition

Git is a free, open-source, distributed version control system used to track changes in source code and other files.

It allows developers to save different versions of their projects, compare changes, restore previous versions, and collaborate with other developers.

Git was originally created by Linus Torvalds in 2005.

## 2. Why Do We Use Git?

Imagine you are developing a website.

You create:
- `index.html`
- `style.css`
- `script.js`

After several days, you modify the website and accidentally delete some important code.

Without Git, recovering the previous version can be difficult.

With Git, you can:
- Track every important change.
- Save project snapshots.
- Restore previous versions.
- Compare old and new code.
- Create separate branches for features.
- Work with multiple developers.
- Maintain project history.

## 3. Real-World Use Cases

### Use Case 1: Tracking Changes

A developer updates the login functionality.

Git records the changes so the developer can review what was modified.

### Use Case 2: Recovering Code

A developer accidentally removes an important function.

Git can help restore the previous committed version.

### Use Case 3: Team Collaboration

Three developers work on the same application.

- Developer A builds authentication.
- Developer B develops the dashboard.
- Developer C develops the profile page.

Git allows them to manage their work separately and integrate their changes.

### Use Case 4: Feature Development

You want to add a payment feature without affecting the existing application.

Create a separate branch, develop the feature, test it and merge it into the main branch.

## 4. Important Git Terminology

| Term | Definition |
|---|---|
| Repository | A project tracked by Git |
| Commit | A saved snapshot of project changes |
| Branch | An independent line of development |
| Merge | Combining changes from different branches |
| Clone | Copying an existing repository |
| Push | Uploading local commits to a remote repository |
| Pull | Fetching and integrating remote changes |
| Staging | Preparing changes for a commit |
| Working Directory | Your current project files |
| Remote | A reference to another repository |

## 5. How Git Works

Git generally follows this workflow:

1. Create or modify project files.
2. Check modified files using `git status`.
3. Stage selected changes using `git add`.
4. Save a snapshot using `git commit`.
5. Push commits to GitHub when working with a remote repository.

## 6. Basic Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository |
| `git status` | Check file status |
| `git add .` | Stage changes |
| `git commit -m "message"` | Create a commit |
| `git log` | View commit history |
| `git diff` | Compare changes |

## 7. Practical Example

Imagine creating a student management application.

Initially, you create a file called `students.txt`.

You add the first student and save the change in Git.

Later, you add another student and create another commit.

Now Git maintains two snapshots of your project.

You can inspect the history and compare the changes between those snapshots.

## 8. Advantages of Git

- Free and open source.
- Tracks project history.
- Supports offline development.
- Helps recover previous versions.
- Supports branching and merging.
- Enables team collaboration.
- Works with GitHub, GitLab and Bitbucket.

## 9. Disadvantages and Limitations

- Beginners need time to understand its workflow.
- Merge conflicts require manual resolution.
- Some advanced commands can be dangerous.
- Git tracks file changes, not a complete backup of every external service or database.

## 10. Practice Exercises

1. Explain Git in your own words.
2. What is version control?
3. Why do developers use Git?
4. Explain the difference between a repository and a commit.
5. Describe three real-world situations where Git is useful.

## 11. Interview Questions

**Q1. What is Git?**

Git is a distributed version control system used to track changes in files and manage source code history.

**Q2. Who created Git?**

Linus Torvalds created Git in 2005.

**Q3. Is Git free?**

Yes. Git is free and open source.

**Q4. Can Git work without an internet connection?**

Yes. Most Git operations, including commits and branch management, work locally without internet access.

**Q5. What is the main purpose of Git?**

To track changes, maintain project history, support collaboration and manage different versions of code.

## 12. Summary

Git is an essential tool in modern software development. It helps developers manage project history, track changes, recover code and collaborate efficiently.