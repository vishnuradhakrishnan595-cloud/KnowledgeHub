# Git Add Commands

## 1. Stage One File

```bash
git add index.html
```

## 2. Stage Multiple Files

```bash
git add index.html style.css
```

## 3. Stage All Changes Under Current Directory

```bash
git add .
```

## 4. Stage All Changes in the Repository

```bash
git add -A
```

## 5. Stage a Specific Folder

```bash
git add src/
```

## 6. Interactive Staging

```bash
git add -p
```

Allows you to select individual change sections (hunks).

## 7. Check Staging Status

```bash
git status
```

## 8. Unstage a File

```bash
git restore --staged index.html
```

## 9. Unstage All Files

```bash
git restore --staged .
```

This leaves working-directory changes intact.