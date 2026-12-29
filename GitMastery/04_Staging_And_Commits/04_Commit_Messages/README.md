# Git Commit Messages

## 1. What is a Commit Message?

A commit message is a short description explaining the changes saved in a commit.

## 2. Why Are Commit Messages Important?

They help developers:
- Understand project history.
- Identify bug fixes.
- Track new features.
- Review code changes.
- Collaborate with team members.

## 3. Commit Message Syntax

```bash
git commit -m "Your commit message"
```

## 4. Good vs Bad Commit Messages

Bad:
- update
- changes
- fix
- test

Good:
- Add user authentication
- Fix password validation
- Update homepage design
- Remove unused API endpoint

## 5. Conventional Commits

A widely used commit message convention is:

```text
type(scope): description
```

Examples:

```text
feat(auth): add user login
fix(api): resolve authentication error
docs(readme): update installation guide
style(ui): improve button spacing
refactor(user): simplify registration logic
test(auth): add login unit tests
chore(deps): update dependencies
```

Common types:

| Type | Purpose |
|---|---|
| feat | New feature |
| fix | Bug fix |
| docs | Documentation |
| style | Formatting or styling changes |
| refactor | Code restructuring |
| test | Add or update tests |
| chore | Maintenance tasks |

## 6. Real-World Use Case

In a professional development team, developers use meaningful commit messages so other team members can understand the project history without opening every changed file.