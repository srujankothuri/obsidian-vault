---
tags: [linux, shell, commands]
---

# rm vs rmdir

## Quick Summary

| Command       | Deletes files? | Deletes empty dirs? | Deletes non-empty dirs? |
| ------------- | -------------- | ------------------- | ----------------------- |
| `rm`          | ✅             | ❌                  | ❌                      |
| `rm -d`       | ✅             | ✅                  | ❌                      |
| `rm -r`       | ✅             | ✅                  | ✅                      |
| `rmdir`       | ❌             | ✅                  | ❌                      |

> [!warning] No trash bin
> Neither command moves things to a Trash folder. Deleted = gone.

---

## rm — remove files

```bash
rm file.txt            # delete a file
rm a.txt b.txt c.txt   # delete multiple files
rm *.log               # delete all .log files in current dir
rm -i file.txt         # ask before deleting
rm -f file.txt         # force: no prompts, no error if file doesn't exist
rm -v file.txt         # verbose: print what was deleted
```

### Plain rm refuses directories
```bash
$ rm mydir
rm: cannot remove 'mydir': Is a directory
```

### Deleting directories with rm
```bash
rm -r mydir            # delete mydir and everything inside it
rm -rf mydir           # same, no prompts, no errors
rm -ri mydir           # ask before each file (safer)
rm -d mydir            # delete only if empty (like rmdir)
```

---

## rmdir — remove empty directories

```bash
rmdir mydir            # works only if mydir is empty
rmdir -p a/b/c         # removes c, then b, then a (each must become empty)
rmdir -v mydir         # verbose
```

### Fails on non-empty directories
```bash
$ rmdir mydir
rmdir: failed to remove 'mydir': Directory not empty
```

> [!tip] Why use rmdir?
> It's a safety check. If you *expect* a directory to be empty, `rmdir` will error out instead of silently deleting data you forgot about.

---


## Under the Hood (System Calls)

- `rm file` → calls `unlink()`, which removes a directory entry (a name pointing to an inode). The data is freed only when the inode's link count hits 0 **and** no process has it open.
- `rmdir dir` → calls `rmdir()`, which the kernel only allows on empty directories.
- `rm -r dir` → walks the tree bottom-up: `unlink()` every file, then `rmdir()` each directory once it's empty.

---

## Good Habits

- Run `ls` with the same path/glob before `rm`, to preview what will be deleted.
- Prefer `rm -ri` when unsure.
- Double-check paths and variables in scripts: `rm -rf "$DIR"/*` with an empty `$DIR` becomes `rm -rf /*`.