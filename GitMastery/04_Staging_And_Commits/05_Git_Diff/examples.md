# Git Diff Examples

## Example 1: Create a File

```cmd
echo Hello World > message.txt
```

Stage and commit:

```bash
git add message.txt
git commit -m "Add message file"
```

## Example 2: Modify the File

Change its contents:

```cmd
echo Hello Git > message.txt
```

Run:

```bash
git diff
```

Example output:

```diff
-Hello World
+Hello Git
```

## Example 3: Stage the Changes

```bash
git add message.txt
```

Now run:

```bash
git diff
```

It may show no output because the changes are staged.

Check staged changes:

```bash
git diff --staged
```

Now you can see the staged difference.

## Example 4: Check Statistics

```bash
git diff --stat
```

Displays a summary of changed files and lines.