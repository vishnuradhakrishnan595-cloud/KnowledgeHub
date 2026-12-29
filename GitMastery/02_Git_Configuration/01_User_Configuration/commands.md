# Git User Configuration – Command Reference

| Command | Purpose |
|---|---|
| `git config --global user.name "Name"` | Set global username |
| `git config --global user.email "email"` | Set global email |
| `git config user.name` | Display effective username |
| `git config user.email` | Display effective email |
| `git config --list` | Show configuration |
| `git config --list --show-origin` | Show values and their source |
| `git config --unset user.name` | Remove a local username setting |
| `git config --global --unset user.name` | Remove global username |

## Example

```bash
git config --global user.name "Vishnu"
git config --global user.email "your-email@example.com"

git config user.name
git config user.email
```

## Important

Do not share passwords, access tokens or private SSH keys in your repository.

Your username and email are not passwords. Consider email privacy when publishing commits.