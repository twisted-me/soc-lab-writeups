# SOC Lab Write-Ups

Hands-on cybersecurity and Linux fundamentals lab notes documented as I build foundational skills for an entry-level IT Support / Security Operations Center (SOC) Analyst role.

## Lab Environment
- **Host:** Windows 11
- **Virtualization:** Oracle VirtualBox
- **Lab VM:** Kali Linux (`Day-1-Baseline` snapshot)
- **Tools:** SSH, Bash, Wireshark, Nmap

## Completed Write-Ups

### OverTheWire — Bandit
| Levels | Topic / Skills Practiced | Write-Up |
|---|---|---|
| Levels 0 – 5 | SSH, basic navigation, hidden files, dashed/spaced filenames, `file`, `find` | [levels-0-5.md](./overthewire-bandit/levels-0-5.md) |

### Linux Fundamentals (LabEx)

| Module | Topic / Skills Practiced | Write-Up |
|---|---|---|
| Quick Start (01) | User identity, groups, hidden files, safe vs. recursive deletion (`whoami`, `id`, `ls -a`, `rm`, `rmdir`) | [01-user-identity-and-file-operations.md](./linux-fundamentals/01-user-identity-and-file-operations.md) |
| Quick Start (02) | Copying, renaming, and deleting files and directories (`cp`, `cp -r`, `mv`, `rm -r`, `ls -l`, `pwd`) | [02-files-and-directories.md](./linux-fundamentals/02-files-and-directories.md) |
| Quick Start (03) | Viewing file contents, line/byte slicing, and file/directory comparison (`cat -n`, `head`, `tail`, `diff`, `diff -r`) | [03-file-contents-and-comparing.md](./linux-fundamentals/03-file-contents-and-comparing.md) |
| Quick Start (04) | Version comparison investigation, line-level diff analysis, and CLI troubleshooting (`cat -n`, `head`, `tail`, `diff`) | [04-manuscript-mystery.md](./linux-fundamentals/04-manuscript-mystery.md) |

## Security & Spoiler Policy
In line with wargame guidelines and basic operational security, all level passwords and sensitive tokens are redacted (`<REDACTED>`).
