# Git Configuration Comparison

| Scope | Applies To | Command |
|---|---|---|
| System | All users and repositories | `git config --system` |
| Global | Current operating-system user | `git config --global` |
| Local | Current repository | `git config --local` |
| Worktree | Specific linked worktree | `git config --worktree` |

## Practical Example

Global:

```bash
git config --global user.name "Personal Developer"
```

Local:

```bash
git config --local user.name "Professional Developer"
```

Check the effective value:

```bash
git config user.name
```

## Important

Use local configuration when a repository needs a different identity or behavior.

Do not configure company email addresses in public repositories unless appropriate for your organization.