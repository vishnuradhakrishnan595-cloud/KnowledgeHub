# Git Commit Commands

## 1. Create a Commit

```bash
git commit -m "Initial commit"
```

## 2. Commit With a Longer Message

```bash
git commit
```

Opens the configured text editor for a detailed commit message.

## 3. Commit Tracked Changes Without Explicitly Staging

```bash
git commit -a -m "Update existing files"
```

Stages modifications and deletions of tracked files before committing. It does not include new untracked files.

## 4. View Commit History

```bash
git log
```

## 5. View Compact History

```bash
git log --oneline
```

## 6. View Latest Commit

```bash
git show HEAD
```

## 7. Check Repository Status

```bash
git status
```

## 8. Commit With an Empty Message

Not recommended for normal project work. Git normally requires a message unless configured otherwise.