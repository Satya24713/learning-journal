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
