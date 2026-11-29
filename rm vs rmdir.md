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

## Edge Cases

### 1. Hidden files make rmdir fail
`ls` shows nothing, but `rmdir` still says "Directory not empty".
```bash
$ ls mydir
$ rmdir mydir
rmdir: failed to remove 'mydir': Directory not empty
$ ls -a mydir
.  ..  .DS_Store
```
Use `ls -a` to see hidden files (names starting with `.`).

### 2. rm -f on a missing file
```bash
rm missing.txt     # error: No such file or directory
rm -f missing.txt  # silent, exit code 0
```
Useful in scripts and Makefiles (e.g. `clean:` targets).

### 3. Filenames starting with a dash
`rm -file.txt` is treated as options, not a filename.
```bash
rm -- -file.txt    # "--" means: no more options after this
rm ./-file.txt     # or give a path
```

### 4. Filenames with spaces
```bash
rm my file.txt     # ❌ tries to delete "my" and "file.txt"
rm "my file.txt"   # ✅
rm my\ file.txt    # ✅
```

### 5. Write-protected files
```bash
$ rm readonly.txt
rm: remove write-protected regular file 'readonly.txt'?
```
`rm -f` skips this prompt.

### 6. Permissions: it's the directory that matters
Deleting a file needs **write + execute permission on the directory** containing it, not on the file itself. You can delete a read-only file in a directory you own, and you *can't* delete your own file inside a directory you can't write to.

### 7. Symlinks to directories
```bash
rm mylink          # ✅ removes the symlink only, target untouched
rm mylink/         # ❌ error: treats it as the directory
rm -r mylink/      # ⚠️ can delete the CONTENTS of the target directory!
```
Rule: no trailing slash when removing a symlink.

### 8. Can't rmdir the current directory
```bash
rmdir .            # fails
cd .. && rmdir mydir   # do this instead
```

### 9. rm -rf / protection
GNU `rm` has `--preserve-root` on by default, so `rm -rf /` is refused.
But `rm -rf /*` is **not** protected (the shell expands it into a list first). Never run it.

### 10. Deleting a file that's still open
If a process has the file open, `rm` removes the name, but the disk space isn't freed until the process closes it. (This is why deleting a huge log file sometimes doesn't free space until you restart the program writing to it.)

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