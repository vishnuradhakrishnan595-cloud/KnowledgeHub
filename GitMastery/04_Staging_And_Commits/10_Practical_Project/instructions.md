# GitCommitLab – Project Instructions

## Step 1: Create Project

```cmd
mkdir GitCommitLab
cd GitCommitLab
git init -b main
```

## Step 2: Create Files

```cmd
mkdir src docs
type nul > README.md
type nul > src/index.html
type nul > src/style.css
type nul > docs/guide.md
```

## Step 3: Check Status

```bash
git status
```

## Step 4: Stage Only README

```bash
git add README.md
```

## Step 5: Commit README

```bash
git commit -m "docs: add project README"
```

## Step 6: Stage Source Files

```bash
git add src/
```

## Step 7: Commit Source Files

```bash
git commit -m "feat: add initial frontend files"
```

## Step 8: Modify a File

Edit `src/index.html`.

Check:

```bash
git diff
```

## Step 9: Stage and Inspect

```bash
git add src/index.html
git diff --staged
```

## Step 10: Commit

```bash
git commit -m "feat(ui): update homepage"
```

## Step 11: Inspect History

```bash
git log --oneline --graph
```

## Step 12: Practice Amend

Create a test modification and amend the latest commit.

## Step 13: Practice Revert

Use a separate test commit and reverse it with `git revert`.

## Step 14: Practice Reset

Use a disposable branch or repository to test soft and mixed resets.

Do not use hard reset on important work.

## Final Result

You should have a repository with multiple meaningful commits and practical experience with Git's staging and commit workflow.