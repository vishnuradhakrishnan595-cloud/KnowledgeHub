# Git Aliases

## 1. Definition

Git aliases are shortcuts for frequently used Git commands.

They help developers save time by reducing repetitive typing.

## 2. Why Do We Use Aliases?

Imagine you frequently use:

```bash
git status
```

Instead of typing the full command every time, create an alias:

```bash
git config --global alias.st status
```

Now you can type:

```bash
git st
```

Git executes the status command.

## 3. Common Git Aliases

### Short status

```bash
git config --global alias.st status
```

Usage:

```bash
git st
```

### Short log

```bash
git config --global alias.lg "log --oneline --graph --decorate --all"
```

Usage:

```bash
git lg
```

### Short branch

```bash
git config --global alias.br branch
```

Usage:

```bash
git br
```

### Short checkout

```bash
git config --global alias.co checkout
```

Usage:

```bash
git co main
```

### Short commit

```bash
git config --global alias.ci commit
```

Usage:

```bash
git ci -m "Add feature"
```

## 4. Real-World Use Case

Developers use Git commands repeatedly throughout the day.

Aliases reduce typing and make frequently used operations easier.

They are particularly useful when working on large projects with many branches and commits.

## 5. List Your Git Aliases

```bash
git config --global --get-regexp '^alias\.'
```

## 6. Remove an Alias

```bash
git config --global --unset alias.st
```

## 7. Important Note

Git aliases are command shortcuts, not new Git features.

They do not change the underlying Git behavior.

## 8. Practice Exercises

1. Create an alias named `st` for status.
2. Create an alias named `br` for branch.
3. Create an alias named `lg` for a graphical commit log.
4. Execute all aliases.
5. List your configured aliases.
6. Remove one alias and test it.

## 9. Interview Questions

**Q1. What is a Git alias?**

A shortcut for a frequently used Git command.

**Q2. How do you create an alias?**

Use `git config --global alias.shortcut command`.

**Q3. Can aliases be repository-specific?**

Yes. Use local configuration instead of global configuration.

## 10. Summary

Git aliases make repetitive Git operations faster and easier to remember.