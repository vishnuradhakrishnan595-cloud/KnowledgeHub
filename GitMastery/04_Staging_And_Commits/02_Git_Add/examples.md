# Git Add Examples

## Example 1: Stage One File

```bash
git add README.md
```

Only README.md is staged.

## Example 2: Stage Multiple Files

```bash
git add index.html style.css
```

Both files are staged.

## Example 3: Stage Everything

```bash
git add -A
```

Stages additions, modifications and deletions throughout the repository.

## Example 4: Stage One Folder

```bash
git add frontend/
```

Stages changes inside the frontend directory.

## Example 5: Select Changes Interactively

```bash
git add -p
```

Useful when you want to commit only selected parts of a file.