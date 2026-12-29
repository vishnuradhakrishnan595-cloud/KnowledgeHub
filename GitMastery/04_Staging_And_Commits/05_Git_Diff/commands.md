# Git Diff Commands

## 1. View Unstaged Changes

```bash
git diff
```

## 2. View Staged Changes

```bash
git diff --staged
```

## 3. Compare Two Commits

```bash
git diff COMMIT1 COMMIT2
```

## 4. Compare Two Branches

```bash
git diff main feature-login
```

## 5. Compare a Specific File

```bash
git diff -- README.md
```

## 6. Show Only Changed File Names

```bash
git diff --name-only
```

## 7. Show Change Statistics

```bash
git diff --stat
```

## 8. Compare Working Directory With a Commit

```bash
git diff HEAD
```