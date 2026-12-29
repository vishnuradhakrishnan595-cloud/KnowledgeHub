# Git Alias Examples

## Recommended Personal Aliases

```bash
git config --global alias.st status
git config --global alias.br branch
git config --global alias.co checkout
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --decorate --all"
```

## Usage

```bash
git st
git br
git co main
git ci -m "Update README"
git lg
```

## View Aliases

```bash
git config --global --get-regexp '^alias\.'
```

## Remove Alias

```bash
git config --global --unset alias.co
```

## Important

Do not create aliases that hide destructive operations or make dangerous commands easier to execute accidentally.