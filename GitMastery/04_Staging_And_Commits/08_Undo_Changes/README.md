# Undo Changes in Git

## 1. What Does Undo Mean?

Undoing changes means reversing unwanted modifications made to project files or the Git staging area.

Git provides several commands for handling different situations.

## 2. Common Situations

- Modified a file accidentally.
- Staged the wrong file.
- Deleted a tracked file.
- Want to restore an older version.
- Want to discard local modifications.

## 3. Important Commands

### Unstage a File

```bash
git restore --staged filename
```

Removes the file from staging but keeps its working-directory changes.

### Discard Unstaged Changes

```bash
git restore filename
```

Restores the file to its index version, discarding its unstaged changes.

### Restore a File From a Commit

```bash
git restore --source=HEAD~1 filename
```

Restores the file content from the previous commit into the working directory.

### Restore a Deleted File

```bash
git restore filename
```

Restores a deleted tracked file if the version exists in the index.

## 4. Real-World Use Case

A developer accidentally changes an important configuration file.

If the changes are not needed, they can restore the file to its staged version or latest committed version.

## 5. Important Warning

`git restore` can overwrite uncommitted changes. Check `git status` and preserve anything important before using it.