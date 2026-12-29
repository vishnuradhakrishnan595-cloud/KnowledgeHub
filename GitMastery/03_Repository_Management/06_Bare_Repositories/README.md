# Bare Git Repositories

## 1. What is a Bare Repository?

A bare repository is a Git repository that contains Git version-control data without a normal working directory.

It does not contain checked-out project files like a normal repository.

## 2. What is a Normal Repository?

A normal repository contains:
- Working directory
- Project files
- Git metadata in `.git`

Example:

```text
MyProject/
├── .git/
├── README.md
├── index.html
└── style.css
```

## 3. Bare Repository Structure

A bare repository stores Git metadata directly in its root.

Example:

```text
MyProject.git/
├── HEAD
├── config
├── objects/
├── refs/
└── hooks/
```

## 4. Why Are Bare Repositories Used?

Bare repositories are commonly used as central remote repositories.

Developers push commits to them and fetch or clone changes from them.

## 5. Normal vs Bare Repository

| Feature | Normal | Bare |
|---|---|---|
| Working directory | Yes | No |
| Project files checked out | Yes | No |
| Git history | Yes | Yes |
| Can commit normally | Yes | No |
| Central remote use | Possible | Common |

## 6. Real-World Use Case

Imagine three developers working on the same project.

A central bare repository stores shared Git history.

Each developer clones it, works locally, and pushes their commits to the central repository.

GitHub repositories operate using remote Git repository infrastructure; you normally interact with them through clone, fetch and push rather than managing their server-side bare storage yourself.