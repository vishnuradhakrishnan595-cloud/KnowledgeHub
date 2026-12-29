# Practical Example: Bare Repository

We will create a central bare repository and clone it as a developer workspace.

## Step 1: Create a Practice Folder

```cmd
mkdir BareGitPractice
cd BareGitPractice
```

## Step 2: Create a Bare Repository

```cmd
git init --bare central.git
```

## Step 3: Clone the Bare Repository

```cmd
git clone central.git developer1
```

## Step 4: Enter Developer Folder

```cmd
cd developer1
```

## Step 5: Create a File

```cmd
echo Hello from Developer 1 > README.md
```

## Step 6: Stage and Commit

```cmd
git add README.md
git commit -m "Add initial README"
```

## Step 7: Push to Central Repository

```cmd
git push -u origin main
```

## Step 8: Verify

Return to the parent directory:

```cmd
cd ..
```

You now have:
- `central.git`: bare repository
- `developer1`: normal working repository

## What Did You Learn?

- How to create a bare repository.
- How to clone a bare repository.
- How developers share changes.
- Why central repositories are useful.

Note: If your first clone uses a different default branch, check it with `git branch --show-current` and use the appropriate branch name when pushing.