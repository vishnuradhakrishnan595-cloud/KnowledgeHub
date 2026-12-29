# Git Repository Maintenance

## 1. What is Repository Maintenance?

Repository maintenance means checking, cleaning, repairing and optimizing Git repository data.

As a project grows, Git stores more commits, objects and references.

Maintenance commands help manage this data.

## 2. Important Commands

| Command | Purpose |
|---|---|
| `git gc` | Optimize Git storage |
| `git fsck` | Check repository integrity |
| `git clean` | Remove untracked files |
| `git reflog` | View recent reference movements |

## 3. Git Garbage Collection

Git stores objects such as commits, trees and blobs.

`git gc` performs housekeeping and can optimize storage by packing objects and removing eligible unreachable objects.

## 4. Git File System Check

`git fsck` checks the integrity and connectivity of Git objects.

It can help identify missing or corrupted objects.

## 5. Git Clean

`git clean` removes untracked files from the working directory.

This is useful for cleaning temporary files that are not part of the repository.

## 6. Git Reflog

`git reflog` records recent changes to local references such as HEAD and branch tips.

It can help locate commits after a reset or other history-changing operation.

## 7. Real-World Use Case

Suppose:
- Your project contains many temporary files.
- You accidentally reset a branch.
- You want to check repository integrity.
- You want Git to optimize repository storage.

These commands help manage such situations.

## 8. Important Safety Warning

Commands like `git clean`, `git reset` and aggressive garbage collection can cause data loss.

Always inspect the effects before performing destructive operations.