# Commit History Commands

## 1. Full Commit History

```bash
git log
```

## 2. Compact Commit History

```bash
git log --oneline
```

## 3. Latest Five Commits

```bash
git log -5
```

## 4. Graphical Commit History

```bash
git log --oneline --graph --all
```

## 5. Show Commit Author

```bash
git log --format="%h %an %s"
```

## 6. Show Commit Dates

```bash
git log --date=short --format="%h %ad %s"
```

## 7. Search Commit Messages

```bash
git log --grep="login"
```

## 8. Show Changes in a Commit

```bash
git show COMMIT_HASH
```

## 9. Show History of a Specific File

```bash
git log -- README.md
```

## 10. Show Commits by an Author

```bash
git log --author="Author Name"
```

## 11. Show Commit Statistics

```bash
git log --stat
```