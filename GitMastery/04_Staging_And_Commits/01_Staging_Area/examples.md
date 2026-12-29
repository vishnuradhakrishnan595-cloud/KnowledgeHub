# Staging Area Examples

## Example 1: Create a File

```cmd
echo Hello Git > index.html
```

Check:

```bash
git status
```

The file appears as untracked.

## Example 2: Stage the File

```bash
git add index.html
```

Check:

```bash
git status
```

The file appears under changes to be committed.

## Example 3: Modify a File After Staging

Edit `index.html` again.

Then:

```bash
git status
```

Git can show both:
- A staged version of the file.
- Additional unstaged modifications.

## Example 4: Unstage a File

```bash
git restore --staged index.html
```

This removes the file from the staging area without deleting its changes from the working directory.