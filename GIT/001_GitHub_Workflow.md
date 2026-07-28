# Git & GitHub Workflow for My Learning Journal

This document explains the Git commands I use to maintain my `learning-journal` repository.

---

# Repository Structure

```text
learning-journal/
├── .git/
├── .gitignore
├── .obsidian/      (Ignored)
├── GIT/
├── JAVA_SCRIPT/
└── README.md
```

---

# One-Time Setup

## 1. Initialize Git

```bash
git init
```

### What it does

Creates a hidden `.git` folder.

Before:

```text
learning-journal/
```

After:

```text
learning-journal/
├── .git/
```

The `.git` folder stores:

- commits
- branches
- history
- configuration
- references

Without `.git`, the folder is just a normal directory.

---

## 2. Ignore files

Create a `.gitignore`

```text
.obsidian/
```

### Why?

I don't want to upload my personal Obsidian settings.

Git ignores everything inside:

```text
.obsidian/
```

but keeps the folder on my computer.

---

## 3. Remove tracked files

If Git already tracks them:

```bash
git rm -r --cached .obsidian
```

### Explanation

`rm`

Remove files.

`-r`

Recursive.

Remove everything inside the folder.

`--cached`

Remove from Git only.

Do NOT delete from my computer.

Without `--cached`

```bash
git rm -r .obsidian
```

Git deletes the folder from disk.

With `--cached`

```bash
git rm -r --cached .obsidian
```

Git forgets the folder but leaves it on my computer.

---

## 4. Stage changes

```bash
git add .
```

### Explanation

Git has three areas.

```
Working Directory
       ↓
git add .
       ↓
Staging Area
       ↓
git commit
       ↓
Repository
```

`git add .`

Stages every changed file.

Examples:

- new files
- modified files
- deleted files

---

## 5. Commit

```bash
git commit -m "Initial commit"
```

### Explanation

Creates a snapshot of the project.

Git stores

- every changed file
- author
- date
- message

Example

```
Commit A
↓

Commit B
↓

Commit C
```

Every commit has its own unique hash.

Example

```
dbfc0ea
```

---

# Creating GitHub Repository

Using GitHub CLI

```bash
gh repo create learning-journal --public --source=. --remote=origin --push
```

---

## Breakdown

### gh

GitHub CLI

---

### repo

Repository commands.

---

### create

Create a repository.

---

### learning-journal

Repository name.

---

### --public

Anyone can see it.

---

### --source=.

Use current folder.

`.` means

Current directory.

---

### --remote=origin

Create a remote named

```
origin
```

Origin simply means

"My GitHub repository."

---

### --push

Push commits immediately.

Equivalent to

```bash
git push
```

---

# Branches

Originally Git created

```
master
```

I renamed it.

---

Rename branch

```bash
git branch -M main
```

Explanation

```
branch
```

Branch commands.

```
-M
```

Force rename.

```
master
↓

main
```

---

Push new branch

```bash
git push -u origin main
```

Explanation

### push

Upload commits.

---

### -u

Set upstream.

After this,

I only need

```bash
git push
```

instead of

```bash
git push origin main
```

---

### origin

Remote repository.

---

### main

Branch name.

---

Make GitHub default

```bash
gh repo edit --default-branch main
```

Now GitHub opens

```
main
```

instead of

```
master
```

---

Delete old branch

```bash
git push origin --delete master
```

Deletes only

```
origin/master
```

Local history stays safe.

---

# Daily Workflow

## Step 1

Check status

```bash
git status
```

Shows

- modified files
- new files
- deleted files

---

## Step 2

Stage files

```bash
git add .
```

---

## Step 3

Commit

```bash
git commit -m "Day 5: Arrays"
```

Examples

```bash
git commit -m "Day 12: Functions"
```

```bash
git commit -m "Added Promise notes"
```

```bash
git commit -m "Completed Eloquent JavaScript Chapter 3"
```

---

## Step 4

Push

```bash
git push
```

Uploads commits to GitHub.

---

# Workflow Diagram

```
Create Notes
      │
      ▼
git status
      │
      ▼
git add .
      │
      ▼
git commit
      │
      ▼
Local Repository
      │
      ▼
git push
      │
      ▼
GitHub
```

---

# Useful Commands

Current branch

```bash
git branch
```

---

Remote branches

```bash
git branch -r
```

---

Remotes

```bash
git remote -v
```

---

Commit history

```bash
git log
```

Compact history

```bash
git log --oneline
```

Example

```
8ac321e Added Arrays
12ab452 Added Objects
9ab541c Initial commit
```

---

Tracked files in the current commit

```bash
git ls-tree -r --name-only HEAD
```

### Explanation

Lists every file stored in the current commit (`HEAD`).

It only shows files that Git is actually tracking.

Example

```text
.gitignore
README.md
GIT/001_GitHub_Workflow.md
JAVA_SCRIPT/004_Daily/Day-001.md
```

If a file is missing from this list, it means it has **not** been committed yet.

This command is useful for verifying exactly what exists in the repository, regardless of what files are present on your computer.

**Command Breakdown**

- `ls-tree` → Lists the contents of a Git tree (a commit or directory snapshot).
- `-r` → Recursively include files in all subdirectories.
- `--name-only` → Show only file paths, not hashes or metadata.
- `HEAD` → The latest commit on the current branch.

Example:

```bash
git ls-tree -r --name-only HEAD
```

Output:

```text
.gitignore
README.md
GIT/001_GitHub_Workflow.md
```

#### This means those are the only files currently stored in Git.

---


Ignored files

```bash
git status --ignored
```

---

Check ignore rule

```bash
git check-ignore -v filename
```

Example

```bash
git check-ignore -v .obsidian/workspace.json
```

---

# What Git Really Does

Git is **not** GitHub.

Git is software installed on my computer.

GitHub is a website that stores Git repositories online.

```
My Computer
───────────────
Git

↓

GitHub
```

Git works perfectly even without the Internet.

GitHub is mainly used for:

- backup
- collaboration
- sharing code
- version history online

---

# Summary

One-time setup

```bash
git init
```

```bash
git add .
```

```bash
git commit -m "Initial commit"
```

```bash
gh repo create learning-journal --public --source=. --remote=origin --push
```

Rename to `main`

```bash
git branch -M main
git push -u origin main
gh repo edit --default-branch main
git push origin --delete master
```

Daily workflow

```bash
git status
git add .
git commit -m "Meaningful message"
git push
```

This four-command workflow is all I need for maintaining my learning journal.