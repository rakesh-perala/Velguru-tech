# Module 02 — Linux Filesystem Enterprise Lab

> **Project:** Linux Enterprise Lab
> **Module:** 02 — Linux Filesystem
> **Level:** Enterprise / Production / Interview Preparation
> **Environment:** Ubuntu 26.04.1 LTS on WSL2
> **Repository:** `linux-enterprise-lab`

---

## 1. Module Objective

This module provides hands-on experience with the Linux filesystem from a DevOps and production-support perspective.

The goal is not only to learn Linux commands, but to understand:

* Where Linux stores files and configuration
* How absolute and relative paths work
* How files and directories are created, copied, moved, and removed
* How `find` is used for production investigation
* What inodes are
* How hard links and symbolic links work
* How symbolic links can be used for deployments and rollbacks
* How to investigate disk usage
* How to identify large files
* Why deleted files can continue consuming disk space
* How inode exhaustion occurs
* How to perform safe filesystem cleanup
* How to troubleshoot filesystem incidents in production

---

# 2. Learning Flow

The approach used in this module is:

```text
Learn Concept
      ↓
Practice Command
      ↓
Capture Output
      ↓
Understand Result
      ↓
Document
      ↓
Troubleshoot
      ↓
Validate
      ↓
Git Commit
      ↓
Push
```

All filesystem labs were performed inside a controlled lab environment.

---

# 3. Environment

## 3.1 Environment Details

Actual environment used during the labs:

```text
User:       repsoft
Hostname:   DESKTOP-6FV4JUU
OS:         Ubuntu 26.04.1 LTS
Codename:   resolute
Kernel:     6.18.33.1-microsoft-standard-WSL2
Architecture: x86_64
Shell:      /bin/bash
Environment: WSL2
```

This is a WSL2 environment rather than an EC2 or physical production server.

Some filesystem behavior, mounted filesystems, and hardware visibility may therefore differ from a traditional Linux server.

---

# 4. Module Directory Structure

The module uses the following structure:

```text
02-filesystem/
├── README.md
└── lab-environment/
    ├── app/
    │   ├── backup/
    │   ├── config/
    │   │   ├── application.conf
    │   │   └── application.conf.softlink
    │   ├── data/
    │   │   └── application.db
    │   └── logs/
    │       └── application.log
    │
    ├── current -> releases/app-1.1
    │
    ├── disk-test/
    │   ├── small.dat
    │   ├── medium.dat
    │   └── large.dat
    │
    ├── link-test/
    │   ├── hardlink.conf
    │   └── softlink.conf
    │
    └── releases/
        ├── app-1.0/
        │   └── version.txt
        ├── app-1.1/
        │   └── version.txt
        └── app-1.2/
            └── version.txt
```

---

# 5. Linux Filesystem Hierarchy

Linux starts from a single root filesystem:

```text
/
```

Unlike Windows, Linux does not normally organize the system around drive letters such as `C:` and `D:`.

Everything is connected under `/`.

---

## 5.1 Important Directories

| Directory | Purpose                                   |
| --------- | ----------------------------------------- |
| `/`       | Root of filesystem hierarchy              |
| `/bin`    | Essential user commands                   |
| `/boot`   | Boot-related files                        |
| `/dev`    | Device files                              |
| `/etc`    | System and application configuration      |
| `/home`   | Normal user home directories              |
| `/lib`    | Shared libraries                          |
| `/lib64`  | 64-bit libraries                          |
| `/media`  | Removable media mount locations           |
| `/mnt`    | Temporary/manual mount locations          |
| `/opt`    | Optional/third-party application software |
| `/proc`   | Process and kernel information            |
| `/root`   | Root user's home directory                |
| `/run`    | Runtime state data                        |
| `/sbin`   | System administration commands            |
| `/srv`    | Service-related data                      |
| `/sys`    | Kernel/device information                 |
| `/tmp`    | Temporary files                           |
| `/usr`    | User-space programs and data              |
| `/var`    | Variable application/system data          |

---

# 6. LAB 01 — Inspect the Root Filesystem

## Objective

Understand the top-level Linux filesystem.

## Commands

```bash
cd /
pwd
ls
ls -la
ls -ld /*
```

## Observed Structure

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── init
├── lib
├── lib64
├── lost+found
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── snap
├── srv
├── sys
├── tmp
├── usr
└── var
```

Important symlinks observed:

```text
/bin   -> usr/bin
/lib   -> usr/lib
/lib64  -> usr/lib64
/sbin  -> usr/sbin
```

---

## Production Relevance

When troubleshooting a Linux server, knowing filesystem locations is essential.

Examples:

```text
Application configuration → /etc
Application logs          → /var/log or application-specific path
Temporary data            → /tmp
Application installation  → /opt
User data                 → /home
Runtime information       → /run
Kernel/process information → /proc and /sys
```

---

# 7. LAB 02 — Inspect Important Directories

Commands:

```bash
ls -ld /etc /var /home /opt /usr /tmp /dev /proc /sys /run
ls -la /etc | head -20
ls -la /var | head -20
ls -la /home
ls -la /opt
ls -la /usr | head -20
```

Observed examples:

```text
/tmp → drwxrwxrwt
/proc → virtual filesystem
/sys  → virtual filesystem
/run  → runtime state
```

The `/tmp` sticky bit was visible through:

```text
drwxrwxrwt
```

The final `t` is the sticky-bit indicator.

---

# 8. Important Lesson — Path Is Not a Command

A path such as:

```bash
/etc/ssh/sshd_config
```

is a file path, not a command.

Attempting to execute it directly can result in:

```text
No such file or directory
```

or:

```text
Permission denied
```

To inspect a configuration file, use commands such as:

```bash
cat /etc/ssh/sshd_config
less /etc/ssh/sshd_config
```

Always verify the file exists before assuming a particular configuration file is present.

---

# 9. LAB 03 — Absolute vs Relative Paths

Project location:

```text
/home/repsoft/PROJECT/02-Linux/linux-enterprise-lab
```

Commands:

```bash
cd ~/PROJECT/02-Linux/linux-enterprise-lab
pwd
ls
ls 01-linux-fundamentals
ls ./01-linux-fundamentals
ls ../
```

---

## Absolute Path

An absolute path starts from `/`.

Example:

```text
/home/repsoft/PROJECT/02-Linux/linux-enterprise-lab
```

It does not depend on the current directory.

---

## Relative Path

A relative path starts from the current working directory.

Example:

```bash
ls 01-linux-fundamentals
```

---

## Special Path Components

```text
.   → current directory
..  → parent directory
~   → current user's home directory
/   → filesystem root
```

---

# 10. LAB 04 — Create Directory Hierarchy

We created a controlled application filesystem:

```bash
mkdir -p lab-environment/app/config
mkdir -p lab-environment/app/logs
mkdir -p lab-environment/app/data
```

Result:

```text
lab-environment/
└── app/
    ├── config/
    ├── data/
    └── logs/
```

---

# 11. LAB 05 — Create Files

Commands:

```bash
touch lab-environment/app/config/application.conf
touch lab-environment/app/data/application.data
touch lab-environment/app/logs/application.log
```

Later the data file was renamed:

```bash
mv lab-environment/app/data/application.data \
   lab-environment/app/data/application.db
```

Final structure:

```text
app/
├── config/
│   └── application.conf
├── data/
│   └── application.db
└── logs/
    └── application.log
```

---

# 12. LAB 06 — Understand `ls -l`

Command:

```bash
ls -l lab-environment/app/logs/application.log
```

Observed:

```text
-rw-r--r-- 1 repsoft repsoft 0 Sep 20 06:24 application.log
```

Breakdown:

```text
-rw-r--r-- 1 repsoft repsoft 0 Sep 20 06:24 application.log
│           │ │      │       │ │             │
│           │ │      │       │ │             └── filename
│           │ │      │       │ └── modification time
│           │ │      │       └──── size
│           │ │      └──────────── group
│           │ └─────────────────── owner
│           └───────────────────── link count
└───────────────────────────────── file type + permissions
```

---

# 13. `ls -d` vs `ls`

Important difference:

```bash
ls -l directory
```

shows the contents of the directory.

Whereas:

```bash
ls -ld directory
```

shows information about the directory itself.

This is especially useful when inspecting directory permissions.

---

# 14. LAB 07/08/09 — Copy, Move and Backup

## Copy a File

```bash
cp source destination
```

Example:

```bash
cp lab-environment/app/config/application.conf \
   lab-environment/app/config/application.conf.backup
```

---

## Copy into a Directory

```bash
cp lab-environment/app/config/application.conf \
   lab-environment/app/backup/
```

---

## Move/Rename

```bash
mv source destination
```

Example:

```bash
mv lab-environment/app/data/application.data \
   lab-environment/app/data/application.db
```

`mv` can both move and rename files.

---

# 15. LAB 10 — Output Redirection

Configuration file:

```text
APP_ENV=dev
APP_PORT=8080
APP_VERSION=1.0
```

## `>`

```bash
echo "APP_ENV=dev" > application.conf
```

`>` creates the file or truncates an existing file before writing.

Therefore:

```text
>
```

can destroy existing content if used incorrectly.

---

## `>>`

```bash
echo "APP_VERSION=1.0" >> application.conf
```

`>>` appends to the existing file.

---

## Production Warning

Always understand whether you need:

```bash
>
```

or:

```bash
>>
```

before modifying configuration files.

---

# 16. LAB 13 — `rm`

Example:

```bash
rm application.conf.backup
```

For directories:

```bash
rmdir directory
```

only works when the directory is empty.

Recursive removal:

```bash
rm -r directory
```

Force recursive removal:

```bash
rm -rf directory
```

## Production Warning

Never use:

```bash
rm -rf
```

blindly on production paths.

Always verify:

```bash
pwd
ls -la
```

before destructive operations.

---

# 17. LAB 14/15 — `find`

`find` is one of the most important Linux troubleshooting commands.

Basic syntax:

```bash
find <path> <conditions> <actions>
```

Example:

```bash
find lab-environment -type f
```

Find all regular files.

---

## Find `.log` Files

```bash
find lab-environment -type f -name "*.log"
```

---

## Find Files Modified Recently

```bash
find lab-environment -type f -mtime -1
```

---

## Find Files Modified Recently by Minutes

```bash
find lab-environment -type f -mmin -60
```

---

## Find Files by Size

```bash
find lab-environment -type f -size +20k
```

---

## Execute a Command for Each Match

```bash
find lab-environment -type f -exec ls -lh {} \;
```

Here:

```text
{}
```

represents the matched file.

```text
\;
```

terminates the `-exec` expression.

---

## Find `.conf` OR `.log`

```bash
find lab-environment -type f \
  \( -name "*.conf" -o -name "*.log" \)
```

---

## Combined Investigation

```bash
find lab-environment \
  -type f \
  -name "*.log" \
  -mmin -60 \
  -exec ls -lh {} \;
```

---

# 18. Important `find` Lesson

The following are **not standalone commands**:

```text
-mtime
-mmin
-size
-name
-exec
```

They are predicates/options/actions used with `find`.

Correct:

```bash
find . -type f -mtime +7 -print
```

Incorrect:

```bash
-mtime
```

---

# 19. LAB 16 — `stat` and Inodes

Command:

```bash
ls -li lab-environment/app/config/application.conf
```

Observed inode:

```text
63675
```

Example output:

```text
63675 -rw-r--r-- 1 repsoft repsoft 26 ... application.conf
```

---

## `stat`

Command:

```bash
stat lab-environment/app/config/application.conf
```

Important information observed:

```text
Size:       26
Blocks:     8
IO Block:   4096
regular file
Inode:      63675
Links:      1
Access:     0644
Uid:        1000
Gid:        1000
```

---

## What Is an Inode?

An inode stores filesystem metadata about a file.

It can contain information such as:

* File type
* Permissions
* Owner
* Group
* File size
* Timestamps
* Link count
* Data block references

The filename itself is associated with the inode through a directory entry.

---

# 20. File Timestamps

Linux commonly exposes:

```text
atime → access time
mtime → modification time
ctime → inode metadata/status change time
Birth → creation time, when supported
```

Important distinction:

### mtime

Content modification time.

### ctime

Metadata/inode change time.

Changing permissions can update ctime even if file content does not change.

---

# 21. LAB 16 — Hard Links

Created:

```bash
ln lab-environment/app/config/application.conf \
   lab-environment/app/config/application.conf.hardlink
```

Verification:

```bash
ls -li lab-environment/app/config/application.conf*
```

Observed:

```text
63675 -rw-r--r-- 2 repsoft repsoft 26 ... application.conf
63675 -rw-r--r-- 2 repsoft repsoft 26 ... application.conf.hardlink
```

Both names pointed to:

```text
inode 63675
```

Link count became:

```text
2
```

---

## Hard Link Model

```text
             inode 63675
                  │
          ┌───────┴───────┐
          ↓               ↓
 application.conf   application.conf.hardlink
```

Both directory entries reference the same underlying inode/data.

---

## Hard Link Experiment

After appending:

```text
APP_VERSION=1.0
```

through the original file, the hard link showed the same content.

Then the original filename was deleted:

```bash
rm application.conf
```

The hard link remained accessible.

This demonstrates:

> A hard link references the inode, not another filename.

Only when the inode's link count reaches zero and no process holds the file open can the filesystem reclaim the file's data.

---

# 22. LAB 17/18 — Symbolic Links

A symbolic link stores a pathname pointing to another file or directory.

Correct creation:

```bash
ln -s application.conf application.conf.softlink
```

Verification:

```bash
ls -li application.conf application.conf.softlink
```

Observed conceptually:

```text
63675 ... application.conf
63678 lrwxrwxrwx ... application.conf.softlink -> application.conf
```

The symbolic link has its **own inode**.

---

# 23. Relative Symbolic Link Pitfall

An initial link was created incorrectly using:

```bash
ln -s lab-environment/app/config/application.conf \
   lab-environment/app/config/application.conf.softlink
```

The link became effectively broken because relative symlink targets are resolved relative to the directory containing the symlink.

It was corrected with:

```bash
rm lab-environment/app/config/application.conf.softlink

ln -s application.conf \
   lab-environment/app/config/application.conf.softlink
```

This worked because both the link and target were in the same directory.

---

# 24. `readlink`

Show the stored target:

```bash
readlink application.conf.softlink
```

Resolve to a canonical path:

```bash
readlink -f application.conf.softlink
```

For existence checks, also verify the target itself.

Example:

```bash
test -e application.conf.softlink \
  && echo "TARGET EXISTS" \
  || echo "TARGET DOES NOT EXIST"
```

---

# 25. Hard Link vs Symbolic Link

| Feature                             | Hard Link                  | Symbolic Link |
| ----------------------------------- | -------------------------- | ------------- |
| Points to                           | Inode                      | Pathname      |
| Own inode                           | No separate inode for data | Yes           |
| Can cross filesystem boundaries     | Normally no                | Yes           |
| Can point to directory              | Normally restricted        | Yes           |
| Survives original filename deletion | Yes                        | No            |
| Broken link possible                | No in normal use           | Yes           |
| Common deployment usage             | No                         | Yes           |

---

# 26. LAB 20 — Hard Link vs Soft Link Experiment

Created:

```text
link-test/
├── original.conf
├── hardlink.conf
└── softlink.conf
```

Commands:

```bash
echo "DATABASE_HOST=mysql.internal" \
  > lab-environment/link-test/original.conf

ln lab-environment/link-test/original.conf \
   lab-environment/link-test/hardlink.conf

ln -s original.conf \
   lab-environment/link-test/softlink.conf
```

Verification showed:

```text
hardlink.conf  → same inode as original.conf
softlink.conf  → separate inode, points to original.conf
```

After:

```bash
rm lab-environment/link-test/original.conf
```

Result:

```text
hardlink.conf  → still readable
softlink.conf  → broken
```

This is the practical difference between inode-based and pathname-based links.

---

# 27. LAB 21 — Broken Symlink Investigation

Commands:

```bash
ls -l lab-environment/link-test/softlink.conf
readlink lab-environment/link-test/softlink.conf
readlink -f lab-environment/link-test/softlink.conf
ls -la lab-environment/link-test/
```

Observed:

```text
softlink.conf -> original.conf
```

but:

```text
original.conf
```

did not exist.

Therefore:

```text
softlink.conf
      ↓
original.conf
      ↓
MISSING
```

---

# 28. Broken Symlink Troubleshooting

Useful commands:

```bash
ls -l link
readlink link
test -e link
test -L link
```

Important distinction:

```bash
test -L link
```

checks whether the link itself is a symbolic link.

```bash
test -e link
```

checks whether the referenced target exists.

---

# 29. LAB 22 — Enterprise Release Switching

Created versioned release directories:

```text
releases/
├── app-1.0/
│   └── version.txt
├── app-1.1/
│   └── version.txt
└── app-1.2/
    └── version.txt
```

Each release contained:

```text
Application Version 1.0
Application Version 1.1
Application Version 1.2
```

Created stable application pointer:

```bash
ln -s releases/app-1.0 lab-environment/current
```

Architecture:

```text
                     current
                        │
                        ↓
                  releases/app-1.0
```

The application can use:

```text
current/
```

instead of hardcoding:

```text
app-1.0/
```

---

# 30. LAB 23 — Manual Deployment and Rollback

Switch to version 1.1:

```bash
rm lab-environment/current

ln -s releases/app-1.1 \
   lab-environment/current
```

Verify:

```bash
readlink lab-environment/current
cat lab-environment/current/version.txt
```

Result:

```text
releases/app-1.1
Application Version 1.1
```

Rollback:

```bash
rm lab-environment/current

ln -s releases/app-1.0 \
   lab-environment/current
```

Result:

```text
releases/app-1.0
Application Version 1.0
```

---

# 31. LAB 24 — Safer Symlink Switching

Instead of deliberately leaving a missing `current` link during a deployment, prepare the replacement first:

```bash
ln -s releases/app-1.1 \
   lab-environment/current.new
```

Verify:

```bash
ls -la lab-environment/current*
```

Example:

```text
current     -> releases/app-1.0
current.new -> releases/app-1.1
```

Then switch:

```bash
mv -Tf lab-environment/current.new \
       lab-environment/current
```

Result:

```text
current -> releases/app-1.1
```

---

## Why This Is Useful

The replacement is prepared before changing the active pointer.

A rename operation within the same filesystem can provide an atomic directory-entry switch, avoiding a deliberately created gap where the `current` name does not exist.

Exact atomicity semantics depend on the filesystem and operation.

---

# 32. LAB 25 — Deployment and Rollback Simulation

Initial:

```text
current -> releases/app-1.1
```

Prepared:

```bash
ln -s releases/app-1.2 \
   lab-environment/current.new
```

Validated:

```bash
ls -la lab-environment/releases/app-1.2/
cat lab-environment/current.new/version.txt
readlink -f lab-environment/current.new
```

Deployment:

```bash
mv -Tf lab-environment/current.new \
       lab-environment/current
```

Result:

```text
current -> releases/app-1.2
Application Version 1.2
```

Rollback:

```bash
ln -s releases/app-1.1 \
   lab-environment/current.rollback

mv -Tf lab-environment/current.rollback \
       lab-environment/current
```

Final result:

```text
current -> releases/app-1.1
Application Version 1.1
```

---

# 33. Enterprise Deployment Pattern

This pattern can be visualized as:

```text
                   Application
                       │
                       ↓
                    current
                       │
             ┌─────────┴─────────┐
             ↓                   ↓
        app-1.1              app-1.2
        previous               new
```

Deployment:

```text
current
   ↓
app-1.1
```

switches to:

```text
current
   ↓
app-1.2
```

Rollback:

```text
current
   ↓
app-1.1
```

The release directories remain intact.

---

# 34. LAB 26 — `df` vs `du`

## `df`

`df` reports filesystem-level disk usage.

Command:

```bash
df -h
```

Observed WSL filesystem:

```text
/dev/sdd       1007G  9.5G  947G   1% /
```

The filesystem had approximately:

```text
1007G total
9.5G used
947G available
```

---

## `du`

`du` reports disk usage for files/directories.

Example:

```bash
du -sh lab-environment
```

Observed:

```text
64K lab-environment
```

---

## Compare

```text
df
 ↓
Filesystem-level capacity

du
 ↓
Directory/file-level consumption
```

---

# 35. Useful `du` Commands

```bash
du -sh lab-environment
```

Total directory usage.

```bash
du -sh lab-environment/*
```

Usage of immediate children.

```bash
du -sh lab-environment/releases/*
```

Usage of each release.

```bash
du -sh lab-environment/app/*
```

Usage of application directories.

---

# 36. Why `du` and `ls -l` Can Differ

`ls -l` shows logical file size.

`du` reports allocated filesystem blocks.

For example, a small file may show:

```text
ls -l → 1 byte
du    → 4K
```

because the filesystem allocates space in blocks.

---

# 37. Important Production Incident — `df` High but `du` Low

A common reason is a deleted file still held open by a process.

Example:

```text
Application
    │
    ↓
opens application.log
    │
    ↓
file deleted
    │
    ├── directory entry gone
    │
    └── process still holds file descriptor
                 │
                 ↓
          disk blocks remain allocated
```

`du` cannot see the deleted directory entry.

`df` can still show the allocated blocks.

---

# 38. LAB 27 — Finding Large Files

Baseline:

```bash
du -sh lab-environment
```

Observed:

```text
64K
```

Created controlled test files:

```bash
mkdir -p lab-environment/disk-test

dd if=/dev/zero \
   of=lab-environment/disk-test/small.dat \
   bs=1K count=10

dd if=/dev/zero \
   of=lab-environment/disk-test/medium.dat \
   bs=1K count=100

dd if=/dev/zero \
   of=lab-environment/disk-test/large.dat \
   bs=1K count=1024
```

Expected logical sizes:

```text
small.dat   → 10 KiB
medium.dat  → 100 KiB
large.dat   → 1 MiB
```

---

# 39. Find Large Files

```bash
find lab-environment/disk-test \
   -type f \
   -size +50k \
   -exec ls -lh {} \;
```

Matched:

```text
large.dat
medium.dat
```

---

## Find Files Larger Than 500 KiB

```bash
find lab-environment/disk-test \
   -type f \
   -size +500k \
   -exec ls -lh {} \;
```

Matched:

```text
large.dat
```

---

## Sort by Size

```bash
find lab-environment/disk-test \
   -type f \
   -exec du -h {} \; | sort -hr
```

Observed order:

```text
1.0M large.dat
100K medium.dat
12K small.dat
```

---

## Top 5 Files

```bash
find lab-environment \
   -type f \
   -exec du -h {} \; | sort -hr | head -5
```

Observed:

```text
1.0M lab-environment/disk-test/large.dat
100K lab-environment/disk-test/medium.dat
12K lab-environment/disk-test/small.dat
4.0K lab-environment/releases/app-1.2/version.txt
4.0K lab-environment/releases/app-1.1/version.txt
```

---

# 40. Production Large-File Investigation

When disk usage becomes high:

```bash
df -h /
```

Then:

```bash
du -xh /var | sort -h
```

Then narrow down:

```bash
find /var/<identified-directory> \
   -type f \
   -size +500M \
   -exec ls -lh {} \;
```

Never delete the files before understanding:

* What application owns them
* Whether they are logs
* Whether they are database files
* Whether they are backups
* Whether retention policy allows deletion
* Whether a process currently has them open

---

# 41. LAB 28 — Deleted File Still Consuming Disk

A controlled 50 MiB file was created:

```bash
mkdir -p lab-environment/open-file-test
cd lab-environment/open-file-test

dd if=/dev/zero \
   of=application.log \
   bs=1M count=50
```

Observed:

```text
50M application.log
```

Started a process holding the file open:

```bash
tail -f application.log > /dev/null &
```

Process observed:

```text
PID 13562
```

---

## Delete the File

```bash
rm application.log
```

Directory became empty:

```text
total 0
```

But:

```bash
lsof +L1
```

showed:

```text
COMMAND PID   USER    FD TYPE DEVICE SIZE/OFF NLINK NODE NAME
tail    13562 repsoft 6r REG 8,48 52428800 0 63697 .../application.log (deleted)
```

Important information:

```text
SIZE/OFF = 52428800 bytes
NLINK    = 0
NAME     = application.log (deleted)
```

The directory entry was gone, but the process still held the file open.

---

# 42. Release the Space

The process was terminated:

```bash
kill 13562
```

Then:

```bash
lsof +L1
```

returned no matching deleted-open file.

This demonstrated that closing the final file descriptor releases the deleted file's filesystem space.

---

# 43. Production Troubleshooting for Deleted-Open Files

Use:

```bash
df -h
```

If filesystem usage is unexpectedly high, compare with:

```bash
du -xh /var | sort -h
```

If there is a significant unexplained difference:

```bash
sudo lsof +L1
```

Identify:

* Process
* PID
* User
* File descriptor
* Size
* Deleted file

Then follow the application's operational procedure.

Do **not** blindly kill production processes.

Preferred approach:

```text
Identify application
      ↓
Assess impact
      ↓
Check change/incident procedure
      ↓
Graceful restart if appropriate
      ↓
Validate disk usage
```

---

# 44. LAB 29 — Inode Exhaustion

Disk space is not the only filesystem resource.

A filesystem can have plenty of free GB but run out of inodes.

Baseline:

```bash
df -h .
df -i .
```

Observed:

```text
Filesystem capacity:
1007G total
947G available

Inodes:
67108864 total
113884 used
66994980 free
```

---

# 45. Create Thousands of Tiny Files

Created:

```bash
mkdir -p lab-environment/inode-test
cd lab-environment/inode-test
```

Attempted:

```bash
for i in {1..10000}; do
    touch "file-$i"
done
```

The loop was intentionally stopped during the lab.

Approximately:

```text
4355 files
```

were created.

Verification:

```bash
find . -type f | wc -l
```

Result:

```text
4355
```

---

# 46. Observe Inode Consumption

Before:

```text
IUsed = 113884
```

After creating thousands of files:

```text
IUsed = 118240
```

The inode usage increased by approximately the number of created files plus directory metadata.

However, the actual data consumed was tiny:

```text
du -sh .
→ 128K
```

This proves:

> A large number of small files can consume inode resources without consuming large amounts of disk space.

---

# 47. Cleanup Inode Test

Files were removed:

```bash
rm -f file-*
```

Validation:

```bash
find . -type f | wc -l
```

Result:

```text
0
```

Then:

```bash
df -i .
```

Returned close to the original inode usage:

```text
IUsed = 113885
```

The temporary directory was then removed.

---

# 48. Production Inode Troubleshooting

First check:

```bash
df -h
df -i
```

If:

```text
df -h → plenty of free space
df -i → near 100%
```

the filesystem may be inode-exhausted.

Investigate directories containing many files:

```bash
find /path -xdev -type f | wc -l
```

or investigate application-specific directories.

Typical causes include:

* Temporary files
* Cache files
* Session files
* Small log files
* Application-generated artifacts
* Container/runtime metadata
* Misconfigured applications

Never delete files blindly.

---

# 49. LAB 30 — Production-Safe Cleanup

A controlled directory was created:

```bash
mkdir -p cleanup-test
cd cleanup-test
```

Created:

```text
app-current.log
app-yesterday.log
app-old.log
```

Timestamps were simulated:

```bash
touch -d "today" app-current.log
touch -d "1 day ago" app-yesterday.log
touch -d "10 days ago" app-old.log
```

Verification:

```bash
ls -l --time-style=long-iso
```

Observed:

```text
app-current.log     2026-09-20
app-yesterday.log   2026-09-19
app-old.log         2026-09-10
```

---

# 50. `mtime` Cleanup Investigation

Find files newer than two days:

```bash
find . -type f -mtime -2 -print
```

Result:

```text
./app-current.log
./app-yesterday.log
```

Find files older than seven days:

```bash
find . -type f -mtime +7 -print
```

Result:

```text
./app-old.log
```

---

# 51. Filter by Name and Age

Command:

```bash
find . \
   -type f \
   -name "*.log" \
   -mtime +7 \
   -print
```

Result:

```text
./app-old.log
```

This combines:

```text
regular file
+
.log extension
+
older than 7 days
```

---

# 52. Review Before Deletion

Before deleting:

```bash
find . \
   -type f \
   -name "*.log" \
   -mtime +7 \
   -exec ls -lh {} \;
```

Observed:

```text
-rw-r--r-- 1 repsoft repsoft 0 Sep 10 09:26 ./app-old.log
```

Then the specific known test file was removed:

```bash
rm app-old.log
```

Validation:

```bash
ls -lh --time-style=long-iso
```

Remaining:

```text
app-current.log
app-yesterday.log
```

---

# 53. LAB 30 — `mmin`

Minutes are useful for recent activity.

Command:

```bash
find . -type f -mmin -60 -print
```

Observed:

```text
./app-current.log
```

Meaning:

```text
-mmin -60
```

means:

> Modified within the last 60 minutes.

---

# 54. `mtime` vs `mmin`

| Option   | Unit            | Example     |
| -------- | --------------- | ----------- |
| `-mtime` | 24-hour periods | `-mtime +7` |
| `-mmin`  | Minutes         | `-mmin -60` |

Examples:

```bash
find . -type f -mtime +7
```

Older files.

```bash
find . -type f -mmin -30
```

Files modified during the last 30 minutes.

---

# 55. Safe Cleanup Philosophy

Production cleanup should follow:

```text
Identify filesystem
        ↓
Identify consuming directory
        ↓
Identify candidate files
        ↓
Review candidates
        ↓
Verify retention policy
        ↓
Confirm application impact
        ↓
Delete approved files
        ↓
Validate
```

Avoid blindly executing commands such as:

```bash
find /var/log -mtime +7 -delete
```

without first understanding the application's logging, retention, compliance, and operational requirements.

---

# 56. `rmdir` vs `rm -r` vs `rm -rf`

## `rmdir`

```bash
rmdir directory
```

Only removes an empty directory.

During the lab:

```text
rmdir cleanup-test
→ Directory not empty
```

because files remained inside.

After removing the files:

```bash
rmdir cleanup-test
```

worked successfully.

---

## `rm -r`

```bash
rm -r directory
```

Removes a directory recursively.

---

## `rm -rf`

```bash
rm -rf directory
```

Recursive + force.

This is powerful and potentially dangerous.

---

# 57. Production Troubleshooting Command Set

## Filesystem Capacity

```bash
df -h
```

## Inodes

```bash
df -i
```

## Directory Usage

```bash
du -xh /var | sort -h
```

## Largest Files

```bash
find /path \
   -type f \
   -exec du -h {} \; | sort -hr | head
```

## Recent Files

```bash
find /path -type f -mmin -60 -print
```

## Old Files

```bash
find /path -type f -mtime +7 -print
```

## Deleted Open Files

```bash
lsof +L1
```

## File Metadata

```bash
stat file
```

## Inode

```bash
ls -li file
```

## Symbolic Link

```bash
ls -l link
readlink link
readlink -f link
```

---

# 58. Production Incident Scenario 1 — Disk Full

## Problem

Application server reports:

```text
No space left on device
```

## Investigation

```bash
df -h
```

Identify affected filesystem.

Then:

```bash
du -xh /var | sort -h
```

Narrow down the directory.

Then:

```bash
find /var/<directory> \
   -type f \
   -size +500M \
   -exec ls -lh {} \;
```

Investigate ownership and retention.

Possible causes:

```text
Large application logs
Database files
Backups
Temporary files
Container storage
Core dumps
```

---

# 59. Production Incident Scenario 2 — `df` High, `du` Low

Commands:

```bash
df -h
du -xh /var | sort -h
sudo lsof +L1
```

If `lsof +L1` identifies a large deleted file:

```text
application.log (deleted)
```

then a process still has it open.

Resolution:

```text
Identify process
      ↓
Determine application impact
      ↓
Gracefully restart/stop process
      ↓
Close file descriptor
      ↓
Validate df
```

---

# 60. Production Incident Scenario 3 — Inodes Exhausted

Symptoms:

```text
df -h
```

shows free disk space.

But:

```text
df -i
```

shows:

```text
100% inode usage
```

Application may still report:

```text
No space left on device
```

Investigate directories generating huge numbers of small files.

Typical sources:

```text
/tmp
application cache
session directories
temporary uploads
application-generated artifacts
```

---

# 61. Production Incident Scenario 4 — Broken Symlink

Problem:

```text
Application cannot find configuration/release
```

Check:

```bash
ls -l current
readlink current
test -e current
```

If:

```text
current -> releases/app-1.2
```

but `releases/app-1.2` does not exist, the symlink is broken.

Investigate:

```bash
ls -la releases/
```

Then restore the correct release pointer according to deployment procedure.

---

# 62. Production Incident Scenario 5 — Deployment Rollback

Application version:

```text
1.2
```

has a problem.

Previous version:

```text
1.1
```

exists.

Check:

```bash
readlink current
```

Prepare rollback:

```bash
ln -s releases/app-1.1 current.rollback
```

Validate:

```bash
cat current.rollback/version.txt
```

Switch:

```bash
mv -Tf current.rollback current
```

Validate:

```bash
readlink current
cat current/version.txt
```

---

# 63. Enterprise Best Practices

## 63.1 Verify Current Directory

Before destructive commands:

```bash
pwd
```

---

## 63.2 List Before Modifying

```bash
ls -la
```

---

## 63.3 Use `find` to Identify Before Deleting

Prefer:

```bash
find ... -print
```

or:

```bash
find ... -exec ls -lh {} \;
```

before deletion.

---

## 63.4 Follow Retention Policies

Do not assume that an old log is safe to delete.

Consider:

* Application retention
* Compliance
* Audit requirements
* Backup requirements
* Incident investigation
* Legal retention

---

## 63.5 Do Not Blindly Kill Processes

For deleted-open files:

```bash
lsof +L1
```

identifies the process.

Do not immediately execute:

```bash
kill -9 <PID>
```

in production.

Assess impact first.

---

## 63.6 Use Versioned Deployments

Keep releases separate:

```text
app-1.0
app-1.1
app-1.2
```

Use:

```text
current
```

as the stable pointer.

---

# 64. Common Mistakes Encountered During the Lab

## Mistake 1 — Running a path as a command

Example:

```bash
/etc/ssh/sshd_config
```

Lesson:

> A path is not automatically an executable command.

---

## Mistake 2 — Running `-mtime` alone

```bash
-mtime
```

Lesson:

> `-mtime` is a `find` predicate.

---

## Mistake 3 — Running `-exec` alone

```bash
-exec ls -lh
```

Lesson:

> `-exec` only has meaning as part of a `find` command.

---

## Mistake 4 — Using `...` as a real path

```bash
find ... -mtime +7
```

Lesson:

> `...` was only explanatory shorthand; it is not a wildcard placeholder.

---

## Mistake 5 — Removing a non-empty directory with `rmdir`

```bash
rmdir cleanup-test
```

returned:

```text
Directory not empty
```

Lesson:

> `rmdir` only removes empty directories.

---

## Mistake 6 — Incorrect Relative Symlink

A relative target was initially created incorrectly.

Lesson:

> Relative symlink targets are interpreted relative to the symlink's containing directory.

---

# 65. RCA Example — Broken Symlink

## Incident

Application could not access expected configuration/release.

## Investigation

```bash
ls -l symlink
readlink symlink
ls -la target-directory
```

## Root Cause

The symbolic link referenced an incorrect relative path or the target was removed.

## Resolution

Recreated the symbolic link using the correct relative target.

## Validation

```bash
readlink -f symlink
test -e symlink
```

Then application access was verified.

---

# 66. RCA Example — Disk Usage Mismatch

## Symptom

```text
df
```

reported high usage while:

```text
du
```

did not explain the usage.

## Root Cause

A deleted file remained open by a running process.

## Evidence

```bash
lsof +L1
```

showed:

```text
(deleted)
```

with a large `SIZE/OFF`.

## Resolution

The responsible process was gracefully stopped/restarted according to operational procedure.

## Validation

```bash
df -h
lsof +L1
```

---

# 67. RCA Example — Inode Exhaustion

## Symptom

Application reports:

```text
No space left on device
```

while disk capacity remains available.

## Investigation

```bash
df -h
df -i
```

## Root Cause

The filesystem was approaching inode exhaustion because of a very large number of small files.

## Resolution

Identify and safely clean unnecessary files according to application retention rules.

## Prevention

* Monitor inode usage
* Monitor temporary directories
* Monitor application cache
* Configure retention
* Alert before inode exhaustion

---

# 68. Interview Q&A

## Q1. What is the Linux root filesystem?

The Linux root filesystem is `/`. All files and directories are organized under this hierarchy.

---

## Q2. What is the difference between `/etc`, `/var`, `/opt`, and `/home`?

`/etc` contains configuration, `/var` contains variable data such as logs and application state, `/opt` is commonly used for optional or third-party software, and `/home` contains normal user home directories.

---

## Q3. What is an inode?

An inode stores metadata and references for a filesystem object, including ownership, permissions, timestamps, size, link count, and references to file data.

---

## Q4. What is the difference between a hard link and a symbolic link?

A hard link references the same inode as the original file. A symbolic link stores a pathname pointing to another file or directory.

---

## Q5. What happens if you delete the original file of a hard link?

The hard link continues to work because another directory entry still references the same inode.

---

## Q6. What happens if you delete the target of a symbolic link?

The symbolic link becomes broken because it still references the pathname, but the target no longer exists.

---

## Q7. What is `df` used for?

`df` reports filesystem-level disk capacity and usage.

---

## Q8. What is `du` used for?

`du` reports disk usage for files and directories.

---

## Q9. Why can `df` show high usage while `du` shows less?

One common cause is a deleted file that is still open by a running process. `lsof +L1` can identify such files.

---

## Q10. What is inode exhaustion?

Inode exhaustion occurs when a filesystem runs out of available inodes even though it may still have free disk blocks.

---

## Q11. How do you investigate a disk-full incident?

I first use `df -h` to identify the affected filesystem. Then I use `du` to locate directories consuming space. I use `find` to identify large or old files. If `df` and `du` do not explain the usage, I check `lsof +L1` for deleted files still held open by processes. I then clean up only after understanding ownership, retention, and application impact.

---

## Q12. How do you safely clean old logs?

I first identify candidate files using `find`, for example with `-name "*.log"` and `-mtime`. I review the results before deletion and verify the application's retention policy. After cleanup I validate filesystem usage.

---

## Q13. What does `find -mtime +7` mean?

It selects files whose modification age is beyond seven 24-hour periods according to `find`'s age calculation.

---

## Q14. What does `find -mmin -60` mean?

It finds files modified within the last 60 minutes.

---

## Q15. What does `{}` mean in `find -exec`?

`{}` is replaced by the current matched pathname.

Example:

```bash
find . -type f -exec ls -lh {} \;
```

---

## Q16. What is a broken symlink?

A symbolic link whose referenced target pathname does not currently resolve to an existing object.

---

## Q17. Why are symbolic links useful for deployments?

They allow an application to use a stable path such as `current` while deployment automation changes which versioned release directory the path points to.

---

## Q18. How would you rollback a symlink-based deployment?

I would prepare a symlink pointing to the known-good previous release, validate it, then switch the active `current` pointer using the approved deployment procedure.

---

## Q19. What is the difference between `rmdir` and `rm -r`?

`rmdir` only removes empty directories. `rm -r` recursively removes directory contents.

---

## Q20. What is the danger of `rm -rf`?

It recursively removes files and directories without interactive confirmation in typical use. A wrong path can therefore cause significant data loss.

---

# 69. Senior-Level Interview Scenario

### Question

> A production Linux server reports "No space left on device", but `df -h` shows several GB available. What would you check?

### Answer

I would not immediately assume disk capacity is the problem.

First I would check:

```bash
df -h
df -i
```

This tells me whether the problem is block capacity or inode availability.

If inode usage is normal, I would investigate the application and filesystem involved.

If `df` shows high usage but `du` cannot explain it, I would check:

```bash
sudo lsof +L1
```

for deleted files that are still open.

I would also check application logs, temporary directories, container storage, and other filesystem-specific locations.

After identifying the root cause, I would follow the application's operational procedure rather than deleting files or killing processes blindly.

---

# 70. Senior-Level Interview Scenario — Deployment Rollback

### Question

> How would you implement a simple Linux deployment and rollback mechanism?

### Answer

I can maintain versioned release directories:

```text
releases/
├── app-1.1/
├── app-1.2/
└── app-1.3/
```

Then expose the active release through:

```text
current -> releases/app-1.2
```

During deployment, I prepare the new pointer and validate it before switching the active link.

For example:

```bash
ln -s releases/app-1.3 current.new
mv -Tf current.new current
```

If the new version has an issue, I can point `current` back to the previous known-good release.

This separates release artifacts from the active deployment pointer and provides a simple rollback mechanism.

---

# 71. Senior-Level Interview Scenario — Disk Investigation

### Question

> A server has reached 95% disk usage. What is your troubleshooting process?

### Answer

My approach is:

```text
1. df -h
       ↓
2. Identify affected filesystem
       ↓
3. du -xh <directory> | sort -h
       ↓
4. Identify largest directories
       ↓
5. find large files
       ↓
6. Investigate application ownership
       ↓
7. Check deleted-open files if usage doesn't match
       ↓
8. Check inode usage
       ↓
9. Apply approved cleanup
       ↓
10. Validate
```

Commands:

```bash
df -h
df -i
du -xh /var | sort -h
find /var/<path> -type f -size +500M -exec ls -lh {} \;
sudo lsof +L1
```

I would avoid blindly deleting files because logs, databases, backups, and application data can have operational or compliance requirements.

---

# 72. Production Checklist

## Filesystem Investigation

```text
[ ] Run df -h
[ ] Run df -i
[ ] Identify affected filesystem
[ ] Run du
[ ] Identify large directories
[ ] Identify large files
[ ] Check old files
[ ] Check deleted-open files
[ ] Check inode usage
[ ] Understand application ownership
```

## Cleanup

```text
[ ] Confirm retention policy
[ ] Review candidate files
[ ] Confirm files are safe to remove
[ ] Perform controlled cleanup
[ ] Validate filesystem usage
[ ] Document incident if production
```

---

# 73. Commands Learned

```bash
pwd
ls
ls -la
ls -l
ls -ld
cd
mkdir
mkdir -p
touch
cp
mv
rm
rmdir
cat
echo
stat
ln
ln -s
readlink
find
du
df
dd
sort
head
wc
lsof
test
```

---

# 74. Filesystem Mental Model

The key concepts can be summarized as:

```text
Linux Filesystem
       │
       ├── Paths
       │     ├── Absolute
       │     └── Relative
       │
       ├── Files
       │     ├── Regular files
       │     └── Metadata
       │
       ├── Inodes
       │
       ├── Links
       │     ├── Hard link
       │     └── Symbolic link
       │
       ├── Disk Usage
       │     ├── df
       │     └── du
       │
       ├── Investigation
       │     └── find
       │
       └── Production Troubleshooting
             ├── Disk full
             ├── Deleted-open files
             ├── Inode exhaustion
             ├── Broken symlinks
             └── Deployment rollback
```

---

# 75. Module Completion Checklist

## Filesystem Basics

* [x] Linux filesystem hierarchy
* [x] Root filesystem
* [x] Important Linux directories
* [x] Absolute paths
* [x] Relative paths
* [x] Navigation
* [x] Directory creation
* [x] File creation
* [x] Copy
* [x] Move
* [x] Delete
* [x] `ls`
* [x] `ls -l`
* [x] `ls -d`
* [x] Redirection

## File Investigation

* [x] `find`
* [x] `-name`
* [x] `-mtime`
* [x] `-mmin`
* [x] `-size`
* [x] `-exec`
* [x] `stat`
* [x] inode
* [x] timestamps

## Links

* [x] Hard links
* [x] Symbolic links
* [x] Broken symlinks
* [x] Relative symlink behavior
* [x] Release switching
* [x] Deployment rollback
* [x] Atomic symlink switching concept

## Disk Troubleshooting

* [x] `df`
* [x] `du`
* [x] Large-file investigation
* [x] `df` vs `du` mismatch
* [x] Deleted-open files
* [x] `lsof +L1`
* [x] Inode exhaustion
* [x] Production-safe cleanup

## Interview Preparation

* [x] Linux filesystem interview questions
* [x] Hard vs soft links
* [x] Disk-full troubleshooting
* [x] Inode troubleshooting
* [x] Deleted-open file troubleshooting
* [x] Symlink deployment/rollback
* [x] Production cleanup methodology
* [x] Senior-level troubleshooting scenarios

---

# 76. Git Workflow

After completing the module:

```bash
git status
git diff
```

Review changes carefully.

Then:

```bash
git add 02-filesystem/README.md
git add 02-filesystem/lab-environment/
```

Before committing, verify:

```bash
git status
git diff --cached
```

Then commit:

```bash
git commit -m "LINUX-002: add Linux filesystem enterprise lab"
```

Push:

```bash
git push origin main
```

---

# 77. Git Safety

Never commit:

```text
Passwords
Private SSH keys
.pem files
API tokens
AWS credentials
Database passwords
.env files
Production secrets
```

The repository `.gitignore` protects common secret and temporary-file patterns.

---

# 78. Final Enterprise Takeaway

Linux filesystem knowledge is not just about knowing commands.

A DevOps engineer should be able to reason from a production symptom to the underlying filesystem resource.

For example:

```text
Application error
      ↓
"No space left on device"
      ↓
df -h
      ↓
Disk blocks or inode problem?
      ↓
df -i
      ↓
Filesystem investigation
      ↓
du
      ↓
find
      ↓
lsof +L1 if necessary
      ↓
Identify root cause
      ↓
Controlled remediation
      ↓
Validation
      ↓
RCA
```

The most important production principle from this module is:

> **Investigate first, verify second, modify third, and validate afterward.**

---

# 79. Module Status

```text
Module:      02 — Linux Filesystem
Status:      COMPLETED
Environment: Ubuntu 26.04.1 LTS / WSL2
Labs:        30
Focus:       Enterprise Linux + Production Troubleshooting
```

**Next Module:** Linux Users and Groups
