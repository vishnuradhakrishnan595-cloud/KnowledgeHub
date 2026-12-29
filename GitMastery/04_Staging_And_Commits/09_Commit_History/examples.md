# Commit History Examples

## Example 1: Compact History

```bash
git log --oneline
```

Example:

```text
a34f21c Add registration
b23d45a Add login
c12e56b Create homepage
```

## Example 2: Graph History

```bash
git log --oneline --graph --all
```

Displays commit relationships and branches.

## Example 3: Search Commit Messages

```bash
git log --grep="login"
```

Displays commits with matching messages.

## Example 4: File History

```bash
git log -- README.md
```

Displays commits that changed README.md.

## Example 5: Inspect a Commit

```bash
git show HEAD
```

Displays details of the latest commit.