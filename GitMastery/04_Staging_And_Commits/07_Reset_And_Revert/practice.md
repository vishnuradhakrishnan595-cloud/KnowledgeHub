# Git Reset and Revert Practice

Use a disposable test repository.

1. Create three commits.
2. Inspect the commit history.
3. Perform a soft reset of the latest commit.
4. Inspect the staging area.
5. Recreate the commit.
6. Perform a mixed reset.
7. Inspect the working directory.
8. Recreate the commit.
9. Revert the latest commit.
10. Inspect the new history.

## Interview Questions

1. What is git reset?
2. What is git revert?
3. What is the difference between soft, mixed and hard reset?
4. Which reset mode is the default?
5. Does git revert delete the original commit?
6. Why is revert preferred for shared branches?
7. What is HEAD~1?
8. What is the purpose of git reflog?

## Safety Exercise

Before any hard reset:
- Check git status.
- Check git log.
- Save important work elsewhere.
- Understand which files and commits will be affected.