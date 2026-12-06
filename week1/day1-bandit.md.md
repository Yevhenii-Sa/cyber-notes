# Bandit 0–12
Date: 2026-12-05 · overthewire.org/wargames/bandit · no passwords

## Summary (EN)
1. I practiced basic commands: navigation, copy, decompress, base64, grep, sort.
2. Now I can find a string in a big text file, find files, sort lines and decompress archives.
3. I can use these commands to sort and filter logs and find something suspicious.

## Level 0
- Command: `ls` → `file readme` → `cat readme`
- Why: check file type with `file` before opening it

## Level 1
- Command: `cat ./-`
- Why: `./-` is a path to a file, so it can't be confused with an option. A single `-` means stdin for cat, that's why `cat -- -` waited for input.

## Level 2
- Command: `cat ./"--spaces in this filename--"`
- Why: quotes keep spaces in one name, `./` stops it being read as an option

## Level 3
- Command: `cd inhere` → `ls -a` → `cat ...Hiding-From-You`
- Why: files starting with `.` are hidden, `ls -a` shows them

## Level 4
- Command: `file ./-file*`
- Why: checked 10 files at once, only one was ASCII text

## Level 5
- Command: `find . -type f -size 1033c ! -executable`
- Why: `c` = bytes. `!` = NOT, it reverses the condition: `! -executable` = not executable.

## Level 6
- Command: `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null`
- Why: `2>` redirects errors (stream 2) to `/dev/null` (the trash), so only results are shown. To see only errors, I would send stream 1 to /dev/null instead: `1>/dev/null`.

## Level 7
- Command: `grep millionth data.txt`
- Why: grep searches for text patterns

## Level 8
- Command: `sort data.txt | uniq -u`
- Why: `uniq -u` prints only unique lines. uniq only compares adjacent lines, so sort must first put identical lines next to each other.

## Level 9
- Command: `strings data.txt | grep "="`
- Why: strings extracts human-readable text from a binary file, grep finds lines with "="

## Level 10
- Command: `base64 -d data.txt`
- Why: `-d` = decode. It's encoding, not encryption: there is no key, anyone can decode it.

## Level 11
- Command: `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt`
- Why: tr (translate) replaces characters. This level uses ROT13: each letter is shifted by 13 places (digits and symbols stay the same).

## Level 12
| Step | Command | What it does |
|---|---|---|
| 1 | `mktemp -d` | create a temp directory |
| 2 | `cp data.txt /tmp/...` + `cd` | copy the file there and go in |
| 3 | `xxd -r data.txt > data` | convert hex dump back to binary |
| 4 | `file data` | check file type, **every round** |
| 5 | `mv data data.gz && gunzip data.gz` | add extension, decompress gzip |
| 6 | `mv data data.bz2 && bunzip2 data.bz2` | add extension, decompress bzip2 |
| 7 | `tar -xf data` | extract tar |
| → | repeat 4–7 | until `file` says ASCII text |

Why rename: gunzip and bunzip2 need the right extension (.gz / .bz2), tar doesn't. Linux itself doesn't care about extensions — `file` checks the content.