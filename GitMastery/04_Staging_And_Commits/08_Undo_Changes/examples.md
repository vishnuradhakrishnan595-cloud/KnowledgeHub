# Undo Changes Examples

## Example 1: Unstage a File

```bash
git add README.md
git restore --staged README.md
```

The file is no longer staged, but your modifications remain.

## Example 2: Discard a Modification

```bash
git restore README.md
```

The file returns to the version in the index.

## Example 3: Restore From an Older Commit

```bash
git restore --source=HEAD~1 README.md
```

The older file content is restored into the working directory.

You must stage and commit it if you want this restoration saved in history.

## Example 4: Restore a Deleted File

```bash
git restore README.md
```

Restores the tracked file from the index.

## Example 5: Check Changes Before Undoing

```bash
git status
git diff
```

Always inspect your changes before discarding them.