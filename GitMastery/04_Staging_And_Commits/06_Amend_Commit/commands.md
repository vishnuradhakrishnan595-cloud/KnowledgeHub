# Git Amend Commands

## 1. Change the Latest Commit Message

```bash
git commit --amend -m "Correct commit message"
```

## 2. Add a Forgotten File to the Latest Commit

```bash
git add README.md
git commit --amend --no-edit
```

## 3. Amend and Edit the Message

```bash
git commit --amend
```

Opens the configured editor.

## 4. Inspect the Latest Commit

```bash
git show HEAD
```

## 5. Check Commit History

```bash
git log --oneline
```