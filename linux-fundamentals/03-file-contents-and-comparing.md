# Linux Fundamentals 03: File Contents and Comparing

Reading files and comparing them from the terminal, from LabEx's **File Contents and Comparing** lab. These are the tools I'd use for reading logs and spotting what changed between two versions of a file.

**Skills covered:** `cat`, `cat -n`, `head`, `tail`, `diff`, `diff -r`

The practice file was `/tmp/hello`, which contains two lines:

```text
Hi,
I am Labby!
```

---

## Viewing a whole file

```bash
cat /tmp/hello
cat -n /tmp/hello
```

```text
     1	Hi,
     2	I am Labby!
```

- `cat` prints the full contents of a file.
- `cat -n` adds **line numbers**, which makes it easier to refer to a specific line when comparing or troubleshooting.

---

## Viewing the start of a file

```bash
head -c1 /tmp/hello
```

```text
H
```

- `head` shows the first 10 lines by default, which was the whole file here.
- `-n <number>` limits it to that many **lines**.
- `-c <number>` limits it to that many **bytes**. `-c1` returned just `H`.

### My mistake: a missing dash

My first attempt was `head c1 /tmp/hello`, without the `-`:

```text
head: cannot open 'c1' for reading: No such file or directory
==> /tmp/hello <==
Hi,
I am Labby!
```

Without the dash, `head` treated `c1` as a **filename**, so it errored on that and still printed `/tmp/hello`. The `==> /tmp/hello <==` header appears because `head` was given more than one file. Flags need their `-`.

---

## Viewing the end of a file

```bash
tail -n1 /tmp/hello
tail -c1 /tmp/hello
tail -c2 /tmp/hello
```

```text
I am Labby!

!
```

- `tail -n1` printed the last line, `I am Labby!`.
- `tail -c1` printed what looks like a blank line. The last byte of the file is the **newline character**, so bytes count invisible characters too.
- `tail -c2` printed `!` followed by that newline.

`tail` works from the end of the file, which is why it's the one I'd use on log files, where the newest entries are at the bottom.

---

## Comparing files

```bash
cd ~/project
diff file1 file2
```

```text
1c1
< this is file1
---
> this is file2
```

`diff` compares two files line by line and prints only the differences:

| Symbol | Meaning |
|---|---|
| `<` | A line from the **first** file |
| `>` | A line from the **second** file |
| `a` / `d` / `c` | Lines **added**, **deleted** or **changed** |

`1c1` reads as "line 1 of file1 was changed into line 1 of file2". If the files are identical, `diff` prints nothing.

---

## Comparing directories

```bash
diff -r ~/Desktop ~/Code
```

```text
Only in /home/labex/Desktop: code.desktop
Only in /home/labex/Desktop: gedit.desktop
Only in /home/labex/Desktop: gvim.desktop
Only in /home/labex/Desktop: xfce4-terminal.desktop
```

`-r` makes `diff` recursive across both directories. Files that exist on only one side are reported as `Only in <dir>: <file>`. Here the four launchers exist only on the Desktop, and nothing was unique to `~/Code`.

---

## Quick Reference

| Command | What it does |
|---|---|
| `cat <file>` | Prints the whole file |
| `cat -n <file>` | Prints the file with line numbers |
| `head -n <N> <file>` | First N lines |
| `head -c <N> <file>` | First N bytes |
| `tail -n <N> <file>` | Last N lines |
| `tail -c <N> <file>` | Last N bytes |
| `diff <f1> <f2>` | Shows differences between two files |
| `diff -r <d1> <d2>` | Compares two directories recursively |

---

## Key Takeaways

- `-n` counts lines and `-c` counts bytes, and newlines count as bytes.
- A missing dash turns a flag into a filename, and the error message makes that obvious once I read it.
- `diff` output is cryptic at first, but `<` and `>` just show which file each line came from.
- `diff -r` is a quick way to check whether two directories really match.
