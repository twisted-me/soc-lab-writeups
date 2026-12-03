# OverTheWire Bandit: Levels 0-5

My notes from the first six Bandit levels. I did these over SSH from my Kali VM (VirtualBox). Passwords are left out on purpose, so you'll see `<REDACTED>` where each one would be.

---

## Level 0 -> Level 1

**Goal:** Log in over SSH and read a file in the home directory.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls
cat readme
```
Password for next level: `<REDACTED>`

**What I learned:** The server runs SSH on port 2220, so I needed `-p`. After that it was just `ls` to see the file and `cat` to read it.

---

## Level 1 -> Level 2

**Goal:** Read a file that is literally named `-`.

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
ls
cat ./-
```
Password for next level: `<REDACTED>`

**What I learned:** `cat -` doesn't open a file called `-`. It reads from standard input. Writing `./-` tells the shell it's a path to a file.

---

## Level 2 -> Level 3

**Goal:** Read a file with spaces in its name and dashes at the start.

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
ls
cat ./"--spaces in this filename--"
```
Password for next level: `<REDACTED>`

**What I learned:** This level had two problems at once. `./` fixes the leading dashes, and the quotes stop the shell from splitting the name at the spaces.

---

## Level 3 -> Level 4

**Goal:** Find a hidden file inside a directory.

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
ls
cd inhere
ls -a
cat ./...Hiding-From-You
```
Password for next level: `<REDACTED>`

**What I learned:** A plain `ls` skips files that start with a dot, so I needed `ls -a` to see it. I'd already moved into `inhere`, which is why the path is `./...Hiding-From-You`.

---

## Level 4 -> Level 5

**Goal:** Out of several dash-prefixed files, find the one that's readable text.

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
cd inhere
ls
file ./*
cat ./-fileXX
```
Password for next level: `<REDACTED>`

`-fileXX` is a placeholder for whichever file `file ./*` reports as ASCII text.

**What I learned:** I didn't have to open every file one by one. `file ./*` told me what each one was, and the `./` meant the dashes in the names weren't read as options.

---

## Level 5 -> Level 6

**Goal:** Find one file in a pile of directories. It had to be human-readable, 1033 bytes, and not executable.

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
cd inhere
ls -la
find . -type f -size 1033c ! -executable
cat ./maybehere07/.file2
```
Password for next level: `<REDACTED>`

**What I learned:** `ls -la` showed 20 directories (`maybehere00` to `maybehere19`), which is too many to check by hand. `find` handled it with a few filters:
- `-type f` only matches regular files
- `-size 1033c` matches exactly 1033 bytes (`c` means bytes)
- `! -executable` leaves out executable files

Searching for files by their properties instead of by name is something I expect to use a lot when I'm looking through logs and file systems.

---

## Quick reference

| What I needed | Command |
|---|---|
| List and read files | `ls`, `cd`, `cat` |
| Filenames starting with `-` | `./` before the name |
| Filenames with spaces | quotes around the name |
| Hidden files | `ls -a`, `ls -la` |
| Check what type a file is | `file ./*` |
| Search by size, type and permissions | `find -type f -size 1033c ! -executable` |
