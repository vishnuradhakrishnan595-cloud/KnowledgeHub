# Git Status Examples

## Example 1: Untracked file

Create a file:

type nul > notes.txt

Run:

git status

Git will report notes.txt as untracked.

## Example 2: Modified file

Edit an already tracked file.

Run:

git status

Git will report the file as modified.

## Example 3: Staged file

Run:

git add notes.txt

Then:

git status

Git will report the file as staged.

## Example 4: Clean working tree

After committing all changes, run:

git status

Git may report:

nothing to commit, working tree clean