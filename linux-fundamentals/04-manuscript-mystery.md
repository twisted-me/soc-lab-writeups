# Linux Fundamentals 04: The Manuscript Mystery

A hands-on investigation lab from LabEx. The task was to work out what changed between two versions of a short manuscript, `manuscript_v1.txt` and `manuscript_v2.txt`, using only the command line.

**Skills covered:** `cat -n`, `head`, `tail`, `diff`, reading error messages, cleaning up command flags

---

## The approach

1. Read the first version with line numbers.
2. Check the start and end of both versions.
3. Let `diff` confirm exactly what changed.

---

## Step 1: Read the original

```bash
cat -n manuscript_v1.txt
```

```text
     1	The old clock struck midnight.
     2	A shadow moved across the room.
     3	The detective's eyes narrowed.
```

Three lines. Line numbers give me something to point at when comparing.

## Step 2: Check the start and end of both versions

```bash
head -n1 -n2 manuscript_v1.txt
head -n1 -n2 manuscript_v2.txt
tail -n1 manuscript_v1.txt
tail -n1 manuscript_v2.txt
```

```text
The old clock struck midnight.
A shadow moved across the room.
The old clock struck midnight.
A figure darted behind the curtains.
The detective's eyes narrowed.
The detective's eyes narrowed.
```

- The **first line** is the same in both versions.
- The **last line** is the same in both versions.
- The **second line** differs: "A shadow moved across the room." became "A figure darted behind the curtains."

By this point I already had a good guess, and `head` and `tail` narrowed it down without reading everything.

## Step 3: Confirm with `diff`

```bash
diff manuscript_v1.txt manuscript_v2.txt
```

```text
2c2
< A shadow moved across the room.
---
> A figure darted behind the curtains.
```

`2c2` means **line 2 was changed**. The `<` line is the original from `manuscript_v1.txt` and the `>` line is the revision in `manuscript_v2.txt`. Everything else was identical, so this single line was the whole mystery.

---

## Mistakes I hit along the way

### A filename typo

```bash
head -n1 -n2 manuscrpit_v2.txt
```

```text
head: cannot open 'manuscrpit_v2.txt' for reading: No such file or directory
```

I swapped two letters in `manuscript`. The error says exactly what's wrong: no file with that name exists. I retyped it correctly and it worked. Running `ls` to confirm filenames, or using tab completion, avoids this.

### Redundant flags

I typed `-n1 -n2` in the same command. It worked, because the last `-n` wins and `head` printed two lines, but repeating the option is unnecessary. The clean version is a single flag:

```bash
head -n 2 manuscript_v1.txt
```

---

## Quick Reference

| Task | Command |
|---|---|
| Read a file with line numbers | `cat -n <file>` |
| First N lines | `head -n <N> <file>` |
| Last N lines | `tail -n <N> <file>` |
| Find what changed between two files | `diff <file1> <file2>` |
| Confirm a filename exists | `ls` |

---

## Key Takeaways

- `head` and `tail` let me check the edges of a file quickly, and `diff` gives the exact answer.
- Reading `2c2` as "line 2 changed" turns cryptic output into something obvious.
- `No such file or directory` usually means a typo or the wrong working directory, so check the spelling, then `pwd` and `ls`.
- Comparing two versions of a file this way is the same habit I'd use on the job for config changes or before-and-after checks.
