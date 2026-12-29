# Git Reset vs Git Revert

## Git Reset

- Moves the current branch to an earlier commit.
- Does not create a new commit.
- Can change staged and working-directory changes.
- Can rewrite local history.

## Git Revert

- Creates a new commit.
- Reverses changes from an earlier commit.
- Preserves existing commit history.
- Is usually preferred for undoing commits already shared with others.

## Reset Modes

| Mode | Branch | Staging area | Working directory |
|---|---|---|---|
| --soft | Moves | Keeps changes staged | Keeps changes |
| --mixed | Moves | Unstages changes | Keeps changes |
| --hard | Moves | Resets to target | Resets to target |

## Example

Suppose history is:

```text
A → B → C
```

If you reset to B, your branch points to B.

If you revert C, Git creates another commit D:

```text
A → B → C → D
```

D reverses the changes introduced by C.

## Which Should You Use?

- Use reset when correcting private, local history.
- Use revert when reversing changes already shared with a team.
- Avoid hard reset unless you understand exactly what will be discarded.