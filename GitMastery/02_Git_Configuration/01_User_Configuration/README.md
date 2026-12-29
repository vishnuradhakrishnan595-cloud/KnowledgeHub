# Git User Configuration

## 1. Definition

Git user configuration defines the name and email address associated with commits.

Whenever you create a commit, Git records author information in the commit metadata.

This helps identify who created a particular commit.

## 2. Why Do We Need It?

Imagine five developers working on the same application.

Each developer makes changes and commits them.

Git records the author name and email for each commit, making it easier to identify who contributed the changes.

## 3. Important Commands

### Configure username

```bash
git config --global user.name "Your Name"
```

Defines the name associated with your commits across repositories using this global configuration.

### Configure email

```bash
git config --global user.email "your-email@example.com"
```

Defines the email associated with your commits.

Use an email verified on GitHub or your GitHub-provided noreply address if you want commits linked to your profile.

### Check username

```bash
git config user.name
```

### Check email

```bash
git config user.email
```

### View all configuration

```bash
git config --list
```

### View configuration with source files

```bash
git config --list --show-origin
```

## 4. Real-World Example

Suppose your name is Vishnu and you want your commits to display your developer identity.

Configure:

```bash
git config --global user.name "Vishnu Radhakrishnan Nair"
git config --global user.email "your-email@example.com"
```

Now create a commit.

Git stores the configured identity in the commit metadata.

## 5. Important Note

Git author identity and GitHub authentication are different.

- Git user.name and user.email identify the commit author.
- SSH keys or Git Credential Manager authenticate you when accessing remote repositories.

Setting your Git email does not log you into GitHub.

## 6. Practice Exercises

1. Configure your Git username.
2. Configure your Git email.
3. Display your configured username.
4. Display your configured email.
5. Inspect all Git configuration values.
6. Create a commit and inspect its author using git log.

## 7. Interview Questions

**Q1. Why do we configure user.name?**

To identify the author name recorded in Git commits.

**Q2. Does Git user.email authenticate us with GitHub?**

No. It is commit metadata, not an authentication credential.

**Q3. How do you check the configured username?**

Use `git config user.name`.

**Q4. What does --global mean?**

It applies the setting to repositories for the current operating-system user, unless a higher-precedence configuration overrides it.

## 8. Summary

Git user configuration establishes the author identity recorded in commits. It should be configured before making your first commit.