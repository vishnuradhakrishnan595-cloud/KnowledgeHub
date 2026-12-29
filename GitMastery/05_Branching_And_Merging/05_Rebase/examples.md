# Rebase Example

git switch feature-login
git fetch origin
git rebase origin/main

## If Conflicts Occur

Fix the files, then run:

git add .
git rebase --continue

## Cancel Rebase

git rebase --abort