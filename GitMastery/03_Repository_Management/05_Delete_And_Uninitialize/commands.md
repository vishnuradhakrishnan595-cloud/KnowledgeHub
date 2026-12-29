# Delete and Uninitialize Commands

## 1. Check Hidden Git Directory

Windows CMD:

```cmd
dir /a
```

## 2. Verify Git Repository Root

```cmd
git rev-parse --show-toplevel
```

## 3. Remove Local Git Tracking

Windows CMD:

```cmd
rmdir /s /q .git
```

Run from the root of the intended repository only.

## 4. Verify Git Is Removed

```cmd
git status
```

Expected result:

```text
fatal: not a git repository (or any of the parent directories): .git
```

## 5. Check Project Files

```cmd
dir
```

Your project files should still exist.

## 6. Initialize Git Again

```cmd
git init -b main
```

This creates a new local repository with fresh history.

## 7. Important: Remote Removal Is Different

To disconnect a remote without deleting local Git history:

```cmd
git remote remove origin
```

To check configured remotes:

```cmd
git remote -v
```

This removes the remote connection from the local repository. It does not delete the GitHub repository.