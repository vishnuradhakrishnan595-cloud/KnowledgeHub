# Connect GitHub Using SSH

## 1. Create a GitHub Repository

Create a repository on GitHub.

## 2. Copy Its SSH URL

Example:

`git@github.com:USERNAME/REPOSITORY.git`

## 3. Configure the Remote

Inside your local Git repository:

```bash
git remote add origin git@github.com:USERNAME/REPOSITORY.git
```

## 4. Verify the Remote

```bash
git remote -v
```

## 5. Push Your Project

```bash
git branch -M main
git push -u origin main
```

## 6. Future Pushes

After setting the upstream branch:

```bash
git push
```

## Expected Result

Your local commits should appear in the corresponding GitHub repository.

Replace USERNAME and REPOSITORY with your actual GitHub details.