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

### LF vs CRLF Warning

Sometimes Git displays:

```text

warning: LF will be replaced by CRLF the next time Git touches it

```

This is **not an error**.

It means:

- **LF** (`\n`) is the standard line ending used by Linux and macOS.

- **CRLF** (`\r\n`) is the standard line ending used by Windows.

When `core.autocrlf=true`, Git automatically:

- stores files with **LF** inside the repository,

- converts them to **CRLF** in the Windows working directory.

This helps developers on different operating systems work on the same repository without unnecessary line-ending changes.
