# Day 1: Linux Filesystem & Navigation
Date: 2026-12-05 · Source: The Linux Command Line (W. Shotts), ch. 1–3

## Summary (EN)
1) I learned basic navigation through the system and the main Linux directories.
2) Now I can move between directories, open text files and sort the output of the ls command.
3) It's the foundation: if you don't know where to find the logs and how to open them, you can't do anything else.

## Command syntax
`command -option argument`
- Options can be combined: `ls -lt` = `-l` (long) + `-t` (sort by time)
- Linux is case-sensitive: `FILE1` ≠ `file1`

## Navigation
| Command    | What it does      |
| ---------- | ----------------- |
| `pwd`      | show current path |
| `cd <dir>` | change directory  |
| `cd .`     | current folder    |
| `cd ..`    | parent folder     |
| `ls`       | show items        |

## Absolute vs relative path
Absolute path: starts with / (root), works from any directory.
Relative path: starts from the current (working) directory, check with `pwd`.

I am in /usr:
cd /usr/lib -> /usr/lib
cd ./lib    -> /usr/lib
cd ..       -> /  (one level up)

## `ls` options
| Option                   | Meaning                                                                  |
| ------------------------ | ------------------------------------------------------------------------ |
| `-a`, `--all`            | show all items, including hidden                                         |
| `-A`, `--almost-all`     | like `-a`, but without `.` and `..`                                      |
| `-d`, `--directory`      | show info about the directory itself, not its contents                   |
| `-F`, `--classify`       | add symbol-indicator after name `/` for directories, `*` for executables |
| `-h`, `--human-readable` | sizes in KB/MB, not bytes                                                |
| `-l`                     | long format                                                              |
| `-r`, `--reverse`        | reverse order                                                            |
| `-S`                     | sort by size                                                             |
| `-t`                     | sort by time                                                             |

## Reading `ls -l` output
`-rw-r--r-- 1 root root 3576296 2017-04-03 11:05 Experience ubuntu.ogg`
- `-`: file type (`-` regular file, `d` directory)
- `rw-`: owner rights · `r--`: group · `r--`: everyone else
- `1`: number of links
- `root root`: owner user, owner group
- `3576296`: size in bytes
- `2017-04-03 11:05`: last modified
- `Experience ubuntu.ogg`: file name

## System info
| Command | What it does      |
| ------- | ----------------- |
| `df`    | disk space usage  |
| `free`  | free RAM          |
| `file`  | type of file      |
| `less`  | view file content |

## Filesystem hierarchy
| Dir        | Purpose                                         |
| ---------- | ----------------------------------------------- |
| `/`        | root directory                                  |
| `/bin`     | programs needed to boot and run the system      |
| `/boot`    | kernel, initial RAM disk, bootloader            |
| `/dev`     | device files                                    |
| `/etc`     | system config files                             |
| `/home`    | directory that contains users' home directories |
| `/lib`     | shared libraries                                |
| `/root`    | home directory of root user                     |
| `/sbin`    | system programs, superuser only                 |
| `/tmp`     | temporary files, cleaned on reboot              |
| `/usr`     | user apps and files                             |
| `/usr/bin` | installed programs                              |
| `/usr/lib` | libraries for `/usr/bin`                        |
| `/var`     | changing data: databases, caches, mail          |
| `/var/log` | logs                                            |
