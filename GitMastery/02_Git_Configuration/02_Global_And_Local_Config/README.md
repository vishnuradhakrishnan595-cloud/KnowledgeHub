# Global vs Local Git Configuration

## 1. Definition

Git supports different configuration scopes.

The most commonly used scopes are:

1. System
2. Global
3. Local
4. Worktree

These scopes control where a setting applies.

## 2. System Configuration

### Definition

System configuration applies to all users and repositories on a computer.

### Command

```bash
git config --system user.name "Developer"
```

### Use Case

Useful when administrators want to configure Git settings for all users on a shared computer.

System-level changes may require administrator privileges.

## 3. Global Configuration

### Definition

Global configuration applies to repositories belonging to the current operating-system user.

### Command

```bash
git config --global user.name "Vishnu"
```

### Use Case

Useful when you use the same Git identity across your personal projects.

Global configuration is normally stored in the user's Git configuration file.

## 4. Local Configuration

### Definition

Local configuration applies only to the current repository.

### Command

Run inside a Git repository:

```bash
git config --local user.name "Work Developer"
```

### Use Case

Imagine you have two types of repositories:

- Personal projects.
- Company projects.

You can configure different identities for each repository.

## 5. Worktree Configuration

### Definition

Worktree configuration can apply to an individual linked working tree.

### Use Case

Useful when using Git worktrees to work on multiple branches simultaneously with separate working directories.

This is an advanced feature and requires the repository's extensions.worktreeConfig setting.

## 6. Configuration Priority

For the same setting, Git generally gives higher precedence to more specific configuration.

System < Global < Local < Worktree

Command-line and environment settings can also override configuration values.

## 7. Practical Example

Set a global identity:

```bash
git config --global user.name "Vishnu"
git config --global user.email "personal@example.com"
```

Now enter a particular repository and set a local identity:

```bash
git config --local user.name "Vishnu Work"
git config --local user.email "work@example.com"
```

Inside that repository, Git uses the local identity.

Other repositories continue to use the global identity unless overridden.

## 8. Useful Commands

```bash
git config --system --list
git config --global --list
git config --local --list
git config --list --show-origin
```

## 9. Practice Exercises

1. Set a global username and email.
2. Create a new repository.
3. Set a different local username.
4. Compare the effective username.
5. Inspect where the settings are stored.
6. Remove the local override and check again.

## 10. Interview Questions

**Q1. What is global configuration?**

Settings that apply to repositories for the current operating-system user.

**Q2. What is local configuration?**

Settings that apply only to one repository.

**Q3. Which has higher precedence: global or local?**

Local configuration generally takes precedence over global configuration for the same setting.

**Q4. When would you use different Git identities?**

When maintaining separate personal and professional repositories.

## 11. Summary

Global configuration provides default settings, while local configuration allows repository-specific customization.