# Git Amend Examples

## Example 1: Correct a Commit Message

Previous commit:

```bash
git commit -m "Add logn page"
```

Correct it:

```bash
git commit --amend -m "Add login page"
```

## Example 2: Add a Forgotten File

Suppose you committed `index.html` but forgot `style.css`.

Stage the missing file:

```bash
git add style.css
```

Amend the commit:

```bash
git commit --amend --no-edit
```

The latest commit now includes the staged stylesheet.

## Example 3: Check the Result

```bash
git log --oneline
git show HEAD
```

## Important

Amend replaces the previous commit rather than creating an ordinary additional commit.

If the original commit was already pushed, updating the remote may require a force push. Do not use this casually on shared branches.