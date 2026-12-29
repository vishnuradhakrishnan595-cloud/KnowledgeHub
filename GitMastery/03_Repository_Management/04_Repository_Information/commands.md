# Repository Information Commands

## 1. View Commit History

```bash
git log
```

Displays commit history with details such as:
- Commit hash
- Author
- Date
- Commit message

## 2. Compact Commit History

```bash
git log --oneline
```

Displays commits in a shorter format.

## 3. View Recent Commits

```bash
git log -5
```

Displays the latest five commits.

## 4. View Commit Details

```bash
git show
```

Displays details of the latest commit.

```bash
git show COMMIT_HASH
```

Displays details of a specific commit.

## 5. View Branches

```bash
git branch
```

Displays local branches.

```bash
git branch -a
```

Displays local and remote-tracking branches.

## 6. View Remote Names

```bash
git remote
```

Displays configured remote names.

## 7. View Remote URLs

```bash
git remote -v
```

Displays fetch and push URLs.

## 8. View Repository Root

```bash
git rev-parse --show-toplevel
```

Displays the root directory of the current repository.

## 9. View Current Branch

```bash
git branch --show-current
```

Displays the current branch name.

## 10. View Changes

```bash
git diff
```

Displays unstaged changes.

```bash
git diff --staged
```

Displays staged changes.