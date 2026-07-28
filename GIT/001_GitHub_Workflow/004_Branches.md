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

```
push
```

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
