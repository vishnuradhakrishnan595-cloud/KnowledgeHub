# Practice: Repository Maintenance

## Beginner Tasks

1. Run `git status`.
2. Run `git fsck`.
3. View the Git reflog.
4. Run `git count-objects -v`.
5. Create an untracked temporary file.
6. Preview it using `git clean -n`.
7. Remove it using `git clean -f` after checking the preview.

## Intermediate Tasks

1. Understand unreachable Git objects.
2. Explain how `git gc` works.
3. Inspect previous HEAD movements using `git reflog`.
4. Compare `git clean -fd` and `git clean -fdx`.
5. Understand why reflog can help recover a previous commit.

## Interview Questions

1. What is git gc?
2. What is git fsck?
3. What is git clean?
4. What is git reflog?
5. What are unreachable Git objects?
6. What is the difference between git clean -f and git clean -fd?
7. Can git reflog help recover a deleted commit?
8. Why should you preview git clean before running it?

## Challenge

Create a disposable repository, make several commits, create untracked files, inspect the reflog, and safely clean the untracked files.