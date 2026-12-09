# Linux Fundamentals 02: Files and Directories

Copying, renaming and deleting files and directories from the command line, using LabEx's **Files and Directories** lab. I worked with a config file (`~/.zshrc`) and a project directory (`~/Code`), and used `ls -l` and `pwd` to confirm each step.

**Skills covered:** `cp`, `cp -r`, `mv`, `rm`, `rm -r`, `ls -l`, `pwd`

---

## Copying

### Copy a file

```bash
cp ~/.zshrc ~/Desktop/zshrc-copy
```

`cp <source> <destination>` duplicates a file and leaves the original where it is. Copying a config file like `.zshrc` before experimenting with it is a good habit.

### Copy a directory

```bash
cp -r ~/Code ~/Desktop/
```

`cp` alone won't copy a directory. `-r` (recursive) copies the directory **and everything inside it**. Because `~/Desktop/` is an existing directory, the copy lands inside it as `~/Desktop/Code`.

---

## Renaming with `mv`

```bash
pwd
mv ~/Desktop/zshrc-copy ~/Desktop/zshrc-move
mv ~/Desktop/Code ~/Desktop/Code-move
ls -l ~/Desktop
```

```text
/home/labex
total 36
-rwxr-xr-x 1 labex labex  636 Jul 18  2024 code.desktop
drwxr-xr-x 2 labex labex    6 Dec  9 16:26 Code-move
-rwxr-xr-x 1 labex labex  749 Jul 18  2024 gedit.desktop
-rwxr-xr-x 1 labex labex 5106 Jul 18  2024 gvim.desktop
-rwxr-xr-x 1 labex labex 8499 Jul 18  2024 xfce4-terminal.desktop
-rw-r--r-- 1 labex labex 5037 Dec  9 16:25 zshrc-move
```

- `pwd` confirmed I was in `/home/labex`, so `~` resolved where I expected.
- `mv` renames an item when the destination is a **new name** in the same location. If the destination were an existing directory, it would **move** the item into it instead.
- `mv` doesn't need `-r` for directories, and the original name no longer exists afterwards.
- In the `ls -l` output, the first character shows the type: `d` for a directory (`Code-move`), `-` for a regular file (`zshrc-move`).

---

## Removing

```bash
rm ~/Desktop/zshrc-move
rm -r ~/Desktop/Code-move
ls -l ~/Desktop
```

```text
total 28
-rwxr-xr-x 1 labex labex  636 Jul 18  2024 code.desktop
-rwxr-xr-x 1 labex labex  749 Jul 18  2024 gedit.desktop
-rwxr-xr-x 1 labex labex 5106 Jul 18  2024 gvim.desktop
-rwxr-xr-x 1 labex labex 8499 Jul 18  2024 xfce4-terminal.desktop
```

- `rm <file>` deletes a file permanently. There's no recycle bin.
- `rm -r <dir>` deletes a directory and its contents. Plain `rm` refuses to delete directories.
- The second `ls -l` shows only the original `.desktop` launchers left, which confirms both deletions worked.

---

## Quick Reference

| Command | What it does | Notes |
|---|---|---|
| `cp <src> <dest>` | Copies a file | Original is kept |
| `cp -r <src> <dest>` | Copies a directory and its contents | `-r` = recursive |
| `mv <src> <dest>` | Renames or moves | No `-r` needed for directories |
| `rm <file>` | Deletes a file | Permanent |
| `rm -r <dir>` | Deletes a directory and its contents | Permanent, check the path first |
| `ls -l` | Long-format listing | Type, permissions, owner, size, date |
| `pwd` | Prints the current directory | |

---

## Key Takeaways

- `cp` keeps the original and `mv` doesn't, which matters when I'm making backups.
- Directories need `-r` for `cp` and `rm`, but not for `mv`.
- The destination decides what `mv` does: a new name renames, an existing directory moves.
- Running `ls -l` after each change is a quick way to confirm what actually happened instead of assuming.
