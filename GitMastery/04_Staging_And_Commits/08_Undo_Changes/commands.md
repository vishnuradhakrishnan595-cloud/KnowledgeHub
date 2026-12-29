# Undo Changes Commands

## 1. Unstage a File

```bash
git restore --staged README.md
```

## 2. Unstage All Changes

```bash
git restore --staged .
```

## 3. Discard Unstaged Changes

```bash
git restore README.md
```

## 4. Discard All Unstaged Tracked Changes

```bash
git restore .
```

## 5. Restore a File From HEAD

```bash
git restore --source=HEAD README.md
```

## 6. Restore a File From an Older Commit

```bash
git restore --source=HEAD~1 README.md
```

## 7. Restore a Deleted File

```bash
git restore README.md
```

## 8. View Current Status

```bash
git status
```

## 9. Inspect File Changes

```bash
git diff
```

Important: These commands affect tracked files. They do not automatically remove untracked files.