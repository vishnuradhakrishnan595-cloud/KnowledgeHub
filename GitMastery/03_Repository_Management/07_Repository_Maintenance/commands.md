# Git Repository Maintenance Commands

## 1. Git GC

```bash
git gc
```

Performs repository housekeeping.

```bash
git gc --auto
```

Runs automatic garbage collection when Git considers it necessary.

```bash
git gc --prune=now
```

Uses an immediate pruning cutoff. This can permanently remove unreachable objects, so avoid it unless you understand the recovery implications.

## 2. Git FSCK

```bash
git fsck
```

Checks repository object integrity.

```bash
git fsck --full
```

Performs a more thorough check.

```bash
git fsck --unreachable
```

Reports unreachable objects.

## 3. Git Clean

Preview untracked files:

```bash
git clean -n
```

Preview untracked files and directories:

```bash
git clean -nd
```

Remove untracked files:

```bash
git clean -f
```

Remove untracked files and directories:

```bash
git clean -fd
```

Preview ignored files too:

```bash
git clean -ndx
```

Remove ignored and untracked files:

```bash
git clean -fdx
```

WARNING: `-f`, `-fd` and especially `-fdx` can permanently delete files. Always preview first.

## 4. Git Reflog

```bash
git reflog
```

Displays recent HEAD movements.

```bash
git reflog --all
```

Displays reflog information for all available references.

```bash
git reflog show main
```

Displays the reflog for the main branch.

## 5. Inspect a Previous Commit

```bash
git show HEAD@{1}
```

Displays the commit referenced by a previous HEAD reflog entry.

## 6. General Maintenance

```bash
git status
git log --oneline
git count-objects -v
```

These commands help inspect repository status, history and object storage.