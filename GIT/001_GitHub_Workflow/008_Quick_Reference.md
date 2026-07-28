# Quick Reference

## Daily Workflow

```bash
git status
git add .
git commit -m "Meaningful message"
git push
```

---

## One-Time Setup

Initialize Git:
```bash
git init
```

Stage and commit:
```bash
git add .
git commit -m "Initial commit"
```

Create GitHub repo:
```bash
gh repo create learning-journal --public --source=. --remote=origin --push
```

Rename to `main`:
```bash
git branch -M main
git push -u origin main
gh repo edit --default-branch main
git push origin --delete master
```

---

## Useful Commands

Check branches:
```bash
git branch
git branch -r
```

Check remotes:
```bash
git remote -v
```

View history:
```bash
git log
git log --oneline
```

View tracked files:
```bash
git ls-tree -r --name-only HEAD
```

Check ignored files:
```bash
git status --ignored
git check-ignore -v <filename>
```
