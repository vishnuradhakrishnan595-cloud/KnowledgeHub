# Practical Examples: Uninitializing Git

## Example 1: Create a Test Project

```cmd
mkdir GitDeletePractice
cd GitDeletePractice
```

## Example 2: Create a File

```cmd
echo Hello Git > index.txt
```

## Example 3: Initialize Git

```cmd
git init -b main
```

## Example 4: Check Hidden Files

```cmd
dir /a
```

You should find `.git`.

## Example 5: Remove Git Tracking

```cmd
rmdir /s /q .git
```

## Example 6: Verify

```cmd
git status
```

Git should report that this is not a repository.

## Example 7: Check Project Files

```cmd
dir
```

The `index.txt` file should still exist.

## What Did You Learn?

- Git tracking information is stored in `.git`.
- Removing `.git` removes local repository metadata.
- Project files remain untouched.
- GitHub's remote repository is not deleted by this operation.

Important: Never perform this exercise inside your actual KnowledgeHub or GitMastery project.