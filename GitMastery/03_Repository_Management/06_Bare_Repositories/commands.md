# Bare Repository Commands

## 1. Create a Bare Repository

```bash
git init --bare project.git
```

Creates a bare repository.

## 2. Clone a Bare Repository

```bash
git clone project.git developer-project
```

Creates a normal working repository.

## 3. Check Bare Repository Configuration

From inside the bare repository:

```bash
git config --get core.bare
```

Expected output:

```text
true
```

## 4. Check Normal Repository Configuration

From inside a normal repository:

```bash
git config --get core.bare
```

Expected output:

```text
false
```

## 5. Add a Bare Repository as a Remote

```bash
git remote add origin ../project.git
```

## 6. Push to the Bare Repository

```bash
git push -u origin main
```

## 7. View Remote Information

```bash
git remote -v
```