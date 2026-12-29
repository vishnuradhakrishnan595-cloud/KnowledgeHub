# Git Staging Area

## 1. What is the Staging Area?

The staging area is an intermediate area where you prepare changes before committing them.

It allows you to select exactly which file changes should be included in the next commit.

The staging area is also called the index.

## 2. Why Do We Need It?

Imagine you are working on a website.

You modify:
- index.html
- style.css
- script.js

But you only want to save the HTML and CSS changes in your next commit.

You can stage only those two files.

This gives you control over what gets committed.

## 3. Git's Three Main Areas

### Working Directory
The location where you create and edit project files.

### Staging Area
The location where you prepare selected changes for a commit.

### Local Repository
The location where Git stores committed project history.

## 4. Workflow

Working Directory → Staging Area → Local Repository

## 5. Important Points

- Editing a file does not automatically stage it.
- Staging does not create a commit.
- A commit records the staged changes.
- You can stage individual files or multiple files.
- You can unstage changes before committing.

## 6. Real-World Use Case

A developer modifies ten files but wants to commit only two related to a login feature.

The developer stages those two files and commits them separately.