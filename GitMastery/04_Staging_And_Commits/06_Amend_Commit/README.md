# Git Amend Commit

## 1. What is git commit --amend?

`git commit --amend` modifies the most recent commit.

You can use it to:
- Correct the previous commit message.
- Add forgotten changes to the previous commit.
- Replace the content of the latest commit.

## 2. Why Is It Used?

Suppose you created a commit but forgot to include a documentation file.

Instead of creating another commit, you can stage the missing file and amend the previous commit.

## 3. Important Point

Amending a commit creates a replacement commit with a different hash.

## 4. Real-World Use Case

A developer commits a feature but notices a small related file was missed.

They stage that file and amend the latest commit.

## 5. Important Warning

Avoid amending commits that have already been shared with other developers unless you understand the consequences of rewriting shared history.