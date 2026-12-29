# Repository Information Examples

## Example 1: View Commit History

Command:

```bash
git log --oneline
```

Example output:

```text
a34f21c Add login feature
b23d45a Create homepage
c12e56b Initial commit
```

Explanation:

Each line represents a commit.

The first part is the shortened commit hash, followed by the commit message.

## Example 2: Inspect a Commit

Command:

```bash
git show a34f21c
```

This displays:
- Commit information
- Author details
- Commit message
- Files changed
- Added and removed lines

## Example 3: Check Remote Repository

Command:

```bash
git remote -v
```

Example output:

```text
origin https://github.com/username/project.git (fetch)
origin https://github.com/username/project.git (push)
```

Explanation:

`origin` is the conventional name given to the primary remote repository.

## Example 4: Check Repository Root

Command:

```bash
git rev-parse --show-toplevel
```

Example output:

```text
D:/KnowledgeHub
```

This identifies the root of the current Git repository.

Note: The actual result depends on where you execute the command.