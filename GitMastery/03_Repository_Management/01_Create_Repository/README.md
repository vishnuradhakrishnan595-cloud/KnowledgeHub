# Creating a Git Repository

## 1. What is a Git Repository?

A Git repository is a project folder tracked by Git.

Git records changes made to files and stores project history
so developers can track, compare, and restore previous versions.

A repository contains:
- Project files
- Commit history
- Branch information
- Git configuration
- Internal Git data

## 2. What is git init?

git init initializes a new Git repository.

It creates a hidden directory named `.git` inside the project folder.

This `.git` directory stores the repository's internal information
and version history.

## 3. Syntax

git init

## 4. Real-world use case

Suppose you are creating a Python project named StudentManagement.

You want Git to track every change in your project.

First, create the project folder, enter it, and initialize Git.

## 5. Important points

- git init does not automatically upload your project to GitHub.
- git init does not automatically create commits.
- It initializes local version control.
- Run it once at the project root.