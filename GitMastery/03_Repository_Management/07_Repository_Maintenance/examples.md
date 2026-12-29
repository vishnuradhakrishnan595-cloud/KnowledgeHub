# Repository Maintenance Examples

## Example 1: Check Repository Integrity

Command:

```bash
git fsck
```

Purpose:

Checks the integrity of Git objects.

If no problems are found, Git may produce no output.

## Example 2: Preview Untracked Files

Command:

```bash
git clean -n
```

Example output:

```text
Would remove temp.txt
Would remove test.log
```

This is only a preview. No files are deleted.

## Example 3: Remove Untracked Files

After checking the preview:

```bash
git clean -f
```

Removes the listed untracked files.

## Example 4: View Reflog

Command:

```bash
git reflog
```

Example output:

```text
a34f21c HEAD@{0}: commit: Add login feature
b23d45a HEAD@{1}: commit: Create homepage
c12e56b HEAD@{2}: commit: Initial commit
```

This is illustrative output. Your hashes and messages will differ.

## Example 5: Optimize Repository

Command:

```bash
git gc
```

Git performs repository housekeeping.

## Example 6: Count Git Objects

Command:

```bash
git count-objects -v
```

Displays information about loose objects and packed storage.

## What Did You Learn?

- How to check repository integrity.
- How to preview and remove untracked files.
- How to inspect recent HEAD movements.
- How to optimize Git storage.