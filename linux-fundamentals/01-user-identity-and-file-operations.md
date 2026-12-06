# Linux Fundamentals 01: User Identity and File Operations

Three modules from LabEx's **Quick Start with Linux** path, all done in the LabEx browser terminal (`labex@...:~/project`). The first two are about answering "who am I on this system?", and the third is about creating, copying and deleting files without breaking things.

**Skills covered:** user and group identity, permissions context, file and directory management, safe vs. destructive deletion

---

## Lab 1: Your First Linux Lab

An introduction to the terminal, and my first look at how Linux reports identity.

```bash
whoami
id
id root
id -un
```

```text
labex

uid=5000(labex) gid=5000(labex) groups=5000(labex),27(sudo),121(ssl-cert),5002(public)

uid=0(root) gid=0(root) groups=0(root)

labex
```

### What I learned

- **`whoami`** prints the username of the account I'm currently running as (`labex`).
- **`id`** goes further and shows my numeric user ID (`uid`), primary group ID (`gid`) and every group I belong to.
- **`id root`** lets me inspect another account. `root` is `uid=0`, which is the superuser. It belongs only to its own group, while my `labex` user is also in `sudo`, which is what allows privilege escalation.
- **`id -un`** prints only the username (`-u` = user, `-n` = name instead of number). It's a cleaner output for scripts than parsing the full `id` line.

---

## Lab 2: Display User and Group Information

Practice with the same tools, this time focused on reading the output properly.

```bash
id -un      # effective username
id          # UID, primary GID, supplementary groups
man whoami  # manual page
man id      # manual page
```

### What I learned

- `id -un` confirms the **effective** username, which is the identity the system uses for permission checks.
- In the `id` output, `uid` identifies the user, `gid` is the **primary group**, and everything after `groups=` is the full list including **supplementary groups**.
- Group membership matters in practice. When I hit a "permission denied" error, checking `id` is one of the first things I should do.
- Checking identity is also a basic sanity step before running scripts or services, because it tells me what context they will execute in.
- The `man` pages for `whoami` and `id` are worth reading to see all the flags (`-u`, `-g`, `-n`, `-G`).

---

## Lab 3: Basic Files Operations

Moving around the filesystem and creating, listing and removing files and directories.

### Where am I, and what's here?

```bash
pwd
ls -a
```

```text
/home/labex/project
.  ..  .hiddenfile  file1_copy.txt  file2.txt  new_testdir  original_file1.txt  testdir
```

`ls -a` shows **hidden files** (names starting with `.`), including `.` (current directory) and `..` (parent directory). Plain `ls` would have skipped `.hiddenfile`.

### Removing files

```bash
rm original_file1.txt
rm -i file2.txt
```

```text
rm: remove regular file 'file2.txt'? y
```

- `rm` deletes immediately, with no confirmation and no recycle bin.
- `rm -i` prompts before each deletion. It's a good habit when I'm not 100% sure of the target.

### Removing directories

```bash
rmdir new_testdir
```

```text
rmdir: failed to remove 'new_testdir': Directory not empty
```

- `rmdir` only removes **empty** directories. `new_testdir` still contained a file (`file2.txt`), so it refused. That's a useful safety net.
- To remove a directory with contents, use `rm -r`:

```bash
rm -r testdir
```

- Dotfiles are removed like any other file, you just have to include the dot:

```bash
rm .hiddenfile
```

### Creating nested structure and listing it recursively

```bash
mkdir temp_dir
touch temp_dir/temp_file.txt
ls -R temp_dir
```

```text
temp_dir:
temp_file.txt
```

- `mkdir` creates a directory, and `touch` creates an empty file (or updates the timestamp of an existing one).
- `ls -R` lists a directory **recursively**, which is handy for seeing a whole tree at once.

### Force-removing a directory tree

```bash
rm -rf temp_dir
```

- `-r` = recursive, `-f` = force (no prompts, ignores missing files).
- This is the most dangerous command in this lab. There's no undo, and one typo in the path could wipe out the wrong thing. I'll double-check the path (and usually run `ls` on it first) before using it.

### Small mistakes worth noting

- I mistyped `ls tesdir` and got `ls: cannot access 'tesdir': No such file or directory`. A good reminder that most Linux errors are literal and mean exactly what they say.
- `man command` returned `No manual entry for command`. I used the literal word "command" instead of a real command name, so nothing to see there.

---

## Quick Reference

| Command | What it does | Notes |
|---|---|---|
| `whoami` | Prints current username | Quick identity check |
| `id` | Shows UID, GID and all groups | First stop when debugging permissions |
| `id <user>` | Shows identity info for another account | e.g. `id root` |
| `id -un` | Prints only the username | `-u` user, `-n` name |
| `man <cmd>` | Opens the manual page | `q` to quit |
| `pwd` | Prints current working directory | |
| `ls -a` | Lists all files, including hidden | Includes `.` and `..` |
| `ls -R <dir>` | Lists directory contents recursively | |
| `mkdir <dir>` | Creates a directory | |
| `touch <file>` | Creates an empty file / updates timestamp | |
| `rm <file>` | Deletes a file | Permanent, no confirmation |
| `rm -i <file>` | Deletes a file after prompting | Safer for manual cleanup |
| `rmdir <dir>` | Removes an **empty** directory | Fails if not empty |
| `rm -r <dir>` | Removes a directory and its contents | Recursive |
| `rm -rf <dir>` | Same, without prompts or errors | Use with extreme care |

---

## Takeaways

- `id` gives a much fuller picture than `whoami`, and it's what I'll reach for when checking privileges.
- Hidden files are easy to miss without `ls -a`.
- Linux assumes I know what I'm doing. `rm` and `rm -rf` don't ask twice, so I need to verify paths first.
