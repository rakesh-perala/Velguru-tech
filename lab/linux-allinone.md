# 🐧 Linux Zero to Hero — Complete DevOps Training

> **Training Level:** Beginner → Intermediate → Advanced → Production
> **Audience:** DevOps Students, Junior Engineers, System Administrators, Cloud Engineers
> **Teaching Style:** Institute Trainer + Team Lead → Junior Engineer
> **Goal:** Learn Linux by understanding **WHY**, not by memorizing commands.

---

# 📚 Table of Contents

1. [Training Philosophy](#1-training-philosophy)
2. [Linux Introduction](#2-linux-introduction)
3. [Linux Architecture](#3-linux-architecture)
4. [Linux Installation and Lab Setup](#4-linux-installation-and-lab-setup)
5. [Linux Terminal Fundamentals](#5-linux-terminal-fundamentals)
6. [Linux File System](#6-linux-file-system)
7. [Essential File and Directory Commands](#7-essential-file-and-directory-commands)
8. [File Viewing Commands](#8-file-viewing-commands)
9. [Searching Files and Data](#9-searching-files-and-data)
10. [Redirection and Pipes](#10-redirection-and-pipes)
11. [Text Processing](#11-text-processing)
12. [Users and Groups](#12-users-and-groups)
13. [File Permissions](#13-file-permissions)
14. [Ownership](#14-ownership)
15. [Process Management](#15-process-management)
16. [Package Management](#16-package-management)
17. [Environment Variables](#17-environment-variables)
18. [Shell and Bash](#18-shell-and-bash)
19. [Disk and Storage](#19-disk-and-storage)
20. [Filesystems and Mounting](#20-filesystems-and-mounting)
21. [Linux Networking](#21-linux-networking)
22. [DNS Troubleshooting](#22-dns-troubleshooting)
23. [SSH Remote Administration](#23-ssh-remote-administration)
24. [Archives and Compression](#24-archives-and-compression)
25. [systemd and Services](#25-systemd-and-services)
26. [Logs and journalctl](#26-logs-and-journalctl)
27. [Cron and Scheduling](#27-cron-and-scheduling)
28. [Linux Security](#28-linux-security)
29. [Sudo and Privilege Management](#29-sudo-and-privilege-management)
30. [Resource Monitoring](#30-resource-monitoring)
31. [Linux Performance Troubleshooting](#31-linux-performance-troubleshooting)
32. [Application Troubleshooting](#32-application-troubleshooting)
33. [Shell Scripting](#33-shell-scripting)
34. [Linux for Docker](#34-linux-for-docker)
35. [Linux for Kubernetes](#35-linux-for-kubernetes)
36. [Linux for Jenkins](#36-linux-for-jenkins)
37. [Linux for AWS](#37-linux-for-aws)
38. [Production Server Operations](#38-production-server-operations)
39. [Incident Management](#39-incident-management)
40. [RCA Methodology](#40-rca-methodology)
41. [Production Troubleshooting Scenarios](#41-production-troubleshooting-scenarios)
42. [Linux Interview Preparation](#42-linux-interview-preparation)
43. [Final Linux Projects](#43-final-linux-projects)
44. [Linux Cheat Sheet](#44-linux-cheat-sheet)

---

# 1. Training Philosophy

## 1.1 Trainer → Student Approach

This course does not teach Linux as:

```text
Command → Memorize → Exam
```

Instead:

```text
Business Problem
       ↓
Understand the Problem
       ↓
Identify Linux Concept
       ↓
Choose Command
       ↓
Execute Command
       ↓
Read Output
       ↓
Validate
       ↓
Troubleshoot
       ↓
Document
```

## 1.2 Team Lead Teaching Example

### Trainer

> "You joined a DevOps team today. The application is running on an
> Ubuntu server. The application team says the service is down."

I don't want you to immediately restart the server.

First ask:

```text
Where am I?
What server am I on?
Is the application process running?
Is the service running?
Is the required port listening?
Is the disk full?
Is memory available?
Are there errors in the logs?
Can the application reach its dependency?
```

Then Linux commands become tools for answering those questions.

---

# 2. Linux Introduction

## 2.1 What is Linux?

Linux is an open-source operating system kernel.

A Linux distribution combines:

```text
Linux Kernel
     +
System Utilities
     +
Package Manager
     +
Libraries
     +
Applications
```

Examples:

* Ubuntu
* Debian
* Red Hat Enterprise Linux
* Rocky Linux
* AlmaLinux
* Amazon Linux

---

## 2.2 Why DevOps Engineers Need Linux

Most DevOps infrastructure uses Linux extensively:

```text
Developer
   ↓
Git
   ↓
Jenkins
   ↓
Docker
   ↓
Kubernetes
   ↓
AWS EC2 / EKS
   ↓
Linux Infrastructure
```

A DevOps engineer should be comfortable with:

* Files
* Permissions
* Processes
* Networking
* Services
* Logs
* Storage
* Users
* SSH
* Shell scripting
* Troubleshooting

---

# 3. Linux Architecture

```text
+----------------------------------+
|          Applications            |
+----------------------------------+
|       Shell / Utilities          |
+----------------------------------+
|          System Libraries        |
+----------------------------------+
|          Linux Kernel            |
+----------------------------------+
|             Hardware             |
+----------------------------------+
```

## 3.1 Kernel

The kernel communicates with hardware.

It manages:

* CPU
* Memory
* Processes
* Storage
* Networking
* Devices

---

## 3.2 Shell

The shell allows us to interact with Linux.

Example:

```bash
bash
```

Common shells:

```text
bash
zsh
sh
fish
```

---

# 4. Linux Installation and Lab Setup

For training, use an Ubuntu-based environment.

Recommended environments:

```text
Laptop
  ↓
WSL / Virtual Machine
  ↓
Ubuntu
```

or:

```text
Local Machine
      ↓
AWS EC2
      ↓
Ubuntu / Amazon Linux
```

## Basic verification

```bash
cat /etc/os-release
uname -a
hostname
whoami
pwd
```

---

# 5. Linux Terminal Fundamentals

Before learning commands, students must understand:

```text
Command
Option
Argument
Path
Output
Exit Status
```

Example:

```bash
ls -lah /var/log
```

Breakdown:

```text
ls       → command
-l       → option
-a       → option
-h       → option
/var/log → argument
```

---

# 6. Linux File System

Linux uses a hierarchical filesystem.

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

## Important directories

| Directory  | Purpose                        |
| ---------- | ------------------------------ |
| `/`        | Root of filesystem             |
| `/home`    | Normal users' home directories |
| `/root`    | Root user's home               |
| `/etc`     | Configuration                  |
| `/var`     | Variable data and logs         |
| `/var/log` | Logs                           |
| `/tmp`     | Temporary files                |
| `/opt`     | Optional/application software  |
| `/usr`     | User-space programs/libraries  |
| `/bin`     | Essential commands             |
| `/sbin`    | System administration commands |
| `/dev`     | Device files                   |
| `/proc`    | Process/kernel information     |
| `/sys`     | Kernel/device information      |
| `/boot`    | Boot-related files             |

---

# 7. Essential File and Directory Commands

> **Rule:** Every important command below has **5 labs**.

---

# 7.1 `pwd`

## What is `pwd`?

`pwd` means:

```text
Print Working Directory
```

It tells us where we currently are.

### Syntax

```bash
pwd
```

### Real-Time Scenario

### Trainer

> "You SSH into a production server. Before touching anything,
> how do you confirm which directory you're currently working in?"

### Student

```bash
pwd
```

---

## Lab 1 — Check Current Directory

```bash
pwd
```

### Objective

Understand the current working directory.

---

## Lab 2 — Navigate and Verify

```bash
cd /tmp
pwd
```

---

## Lab 3 — Home Directory

```bash
cd ~
pwd
```

---

## Lab 4 — Parent Directory

```bash
cd ..
pwd
```

---

## Lab 5 — Production Directory Verification

```bash
cd /var/log
pwd
ls
```

### Interview Questions

1. What does `pwd` do?
2. Difference between absolute and relative paths?
3. What does `~` represent?

---

# 7.2 `ls`

## What is `ls`?

Lists files and directories.

### Basic syntax

```bash
ls
```

### Important options

```bash
ls -l
ls -a
ls -h
ls -lh
ls -la
ls -ltr
```

---

## Understanding `ls -l`

Example:

```text
-rw-r--r-- 1 ubuntu ubuntu 2456 Sep 24 10:30 app.conf
```

Breakdown:

```text
-              → File type
rw-r--r--      → Permissions
1              → Link count
ubuntu         → Owner
ubuntu         → Group
2456           → Size
Sep 24 10:30   → Modification time
app.conf       → Filename
```

---

## Lab 1 — Basic Listing

```bash
ls
```

---

## Lab 2 — Detailed Listing

```bash
ls -l
```

---

## Lab 3 — Hidden Files

```bash
ls -la
```

---

## Lab 4 — Human-Readable Sizes

```bash
ls -lh
```

---

## Lab 5 — Production Log Investigation

```bash
cd /var/log
ls -ltr
```

### Why `-ltr`?

```text
-l → detailed
-t → time sorted
-r → reverse
```

This is useful for identifying recently modified files.

---

# 7.3 `cd`

## Purpose

Change directory.

```bash
cd /var/log
```

---

## Lab 1

```bash
cd /tmp
pwd
```

## Lab 2

```bash
cd ..
pwd
```

## Lab 3

```bash
cd ~
pwd
```

## Lab 4

```bash
cd -
pwd
```

## Lab 5

Navigate:

```text
/opt
/opt/app
/opt/app/config
/opt/app/logs
```

using only `cd`.

---

# 7.4 `mkdir`

## Purpose

Create directories.

```bash
mkdir devops
```

### Important option

```bash
mkdir -p
```

`-p` creates parent directories when required.

---

## Lab 1

```bash
mkdir project
ls
```

## Lab 2

```bash
mkdir app logs config
ls
```

## Lab 3

```bash
mkdir -p project/application/config
```

## Lab 4 — Application Structure

```bash
mkdir -p shopsphere/{app,config,logs,backup}
```

Verify:

```bash
ls -R shopsphere
```

## Lab 5 — Production Directory

Create:

```text
/opt/company/app/
├── config
├── logs
├── releases
└── backup
```

Command:

```bash
sudo mkdir -p /opt/company/app/{config,logs,releases,backup}
```

---

# 7.5 `touch`

## Purpose

Create an empty file or update timestamps.

```bash
touch app.log
```

---

## Lab 1

```bash
touch file1.txt
```

## Lab 2

```bash
touch app.log error.log access.log
```

## Lab 3

```bash
mkdir logs
touch logs/application.log
```

## Lab 4

Create configuration files:

```bash
mkdir config
touch config/app.conf config/db.conf config/cache.conf
```

## Lab 5

Create a production-style structure:

```bash
mkdir -p application/{config,logs}
touch application/config/application.conf
touch application/logs/application.log
```

---

# 7.6 `cp`

## Purpose

Copy files/directories.

```bash
cp source destination
```

Important options:

```bash
-r
-p
-i
```

---

## Lab 1 — Copy File

```bash
touch app.conf
cp app.conf app.conf.backup
```

---

## Lab 2 — Copy Multiple Files

```bash
touch a.txt b.txt c.txt
mkdir backup
cp a.txt b.txt c.txt backup/
```

---

## Lab 3 — Copy Directory

```bash
mkdir -p application/config
touch application/config/app.conf

cp -r application application-backup
```

---

## Lab 4 — Preserve Attributes

```bash
cp -p app.conf app.conf.backup
```

---

## Lab 5 — Production Configuration Backup

Before modifying:

```bash
sudo cp /etc/nginx/nginx.conf \
/etc/nginx/nginx.conf.backup
```

### Team Lead Rule

> Never modify an important production configuration without knowing
> how you will recover it.

---

# 7.7 `mv`

## Purpose

Move or rename files/directories.

---

## Lab 1 — Rename

```bash
mv old.txt new.txt
```

## Lab 2 — Move File

```bash
mv app.log logs/
```

## Lab 3 — Move Directory

```bash
mv application /opt/
```

## Lab 4 — Rename Configuration

```bash
mv app.conf app.conf.old
```

## Lab 5 — Release Deployment

```text
releases/
├── app-1.0.0
├── app-1.1.0
└── current
```

Practice switching:

```bash
mv current current-old
mv app-1.1.0 current
```

Discuss why this pattern can support controlled deployments and why atomic deployment mechanisms are preferable in production.

---

# 7.8 `rm`

## Purpose

Remove files/directories.

```bash
rm file.txt
```

Important:

```bash
rm -r directory
rm -i file
```

### WARNING

```bash
rm -rf
```

is dangerous.

### Trainer Rule

> Never run `rm -rf` blindly in production.

---

## Lab 1

```bash
touch test.txt
rm test.txt
```

## Lab 2

```bash
touch a b c
rm a b c
```

## Lab 3

```bash
mkdir testdir
touch testdir/file
rm -r testdir
```

## Lab 4

```bash
touch important.txt
rm -i important.txt
```

## Lab 5 — Safe Cleanup

Find files first:

```bash
find /tmp -type f -name "*.log"
```

Then decide what can safely be removed.

---

# 7.9 `rmdir`

Removes empty directories.

```bash
rmdir directory
```

## 5 Labs

```bash
mkdir test
rmdir test
```

```bash
mkdir empty1 empty2
rmdir empty1 empty2
```

Create a file and observe:

```bash
mkdir test
touch test/file
rmdir test
```

Why does it fail?

Because the directory isn't empty.

---

# 7.10 `tree`

Displays directory structure.

```bash
tree
```

Example:

```text
project
├── app
├── config
│   └── application.conf
├── logs
│   └── application.log
└── backup
```

### 5 Labs

Practice:

```bash
tree project
tree -L 2 project
tree -a project
tree -d project
tree /etc 2>/dev/null | head
```

---

# 8. File Viewing Commands

---

# 8.1 `cat`

Displays file contents.

```bash
cat file.txt
```

## Lab 1

```bash
echo "Hello Linux" > file.txt
cat file.txt
```

## Lab 2

```bash
cat /etc/hostname
```

## Lab 3

```bash
cat file1 file2
```

## Lab 4

```bash
cat -n file.txt
```

## Lab 5

Create an application configuration and inspect it:

```bash
cat application.conf
```

### Trainer Note

For very large files, don't blindly use `cat`.

Use:

```bash
less
```

---

# 8.2 `less`

Useful for reading large files.

```bash
less application.log
```

Useful keys:

```text
Space → Next page
b     → Previous page
/word → Search
n     → Next match
q     → Quit
```

### 5 Labs

```bash
less /var/log/syslog
```

Search:

```text
/error
```

Next:

```text
n
```

Practice with:

* application logs
* access logs
* system logs
* configuration files
* large text files

---

# 8.3 `head`

Displays beginning of a file.

```bash
head file.txt
```

Options:

```bash
head -n 5 file.txt
```

### 5 Labs

```bash
head /var/log/syslog
head -n 5 /var/log/syslog
head -n 20 application.log
head -n 1 file.txt
head -n 50 access.log
```

---

# 8.4 `tail`

Displays the end of a file.

```bash
tail application.log
```

Important:

```bash
tail -f application.log
```

`-f` follows a changing file.

### Production Scenario

Application is running:

```text
User
 ↓
Load Balancer
 ↓
Application
 ↓
application.log
```

Trainer:

> "The user reports HTTP 500. Show me what the application is logging right now."

```bash
tail -f application.log
```

### 5 Labs

```bash
tail file.txt
tail -n 20 file.txt
tail -f application.log
tail -F application.log
tail -n 100 access.log
```

---

# 9. Searching Files and Data

---

# 9.1 `find`

One of the most important DevOps Linux commands.

Syntax:

```bash
find <path> <conditions>
```

---

## Lab 1 — Find by Name

```bash
find /tmp -name "*.log"
```

## Lab 2 — Find Files

```bash
find . -type f
```

## Lab 3 — Find Directories

```bash
find . -type d
```

## Lab 4 — Find Large Files

```bash
find /var -type f -size +100M 2>/dev/null
```

## Lab 5 — Production Log Search

```bash
find /var/log -type f -name "*.log" -mtime -1
```

Discuss:

```text
What files?
Where?
How old?
Why?
Can they be deleted?
```

---

# 9.2 `grep`

Search text.

```bash
grep "ERROR" application.log
```

Important options:

```bash
-i
-n
-r
-v
-c
```

---

## Lab 1

```bash
grep "ERROR" application.log
```

## Lab 2

```bash
grep -i "error" application.log
```

## Lab 3

```bash
grep -n "ERROR" application.log
```

## Lab 4

```bash
grep -r "database" /opt/app/
```

## Lab 5 — Incident Investigation

```bash
grep -i "error\|exception\|failed" application.log
```

Then:

```bash
grep -i "timeout" application.log
```

---

# 9.3 `wc`

Count lines, words and bytes.

```bash
wc file.txt
```

Examples:

```bash
wc -l application.log
wc -w file.txt
wc -c file.txt
```

### 5 Labs

Count:

* log lines
* configuration lines
* users
* errors
* HTTP requests

Example:

```bash
grep -i "ERROR" application.log | wc -l
```

---

# 9.4 `sort`

Sort text.

```bash
sort file.txt
```

Labs:

```bash
sort names.txt
sort -r names.txt
sort -n numbers.txt
sort -k2 data.txt
sort access.log
```

---

# 9.5 `uniq`

Remove/count adjacent duplicate lines.

```bash
sort names.txt | uniq
```

Count:

```bash
sort names.txt | uniq -c
```

Labs:

```bash
sort names.txt | uniq
sort names.txt | uniq -c
sort access.log | uniq -c
sort errors.log | uniq -c
sort users.txt | uniq -c
```

---

# 10. Redirection and Pipes

This is a **must-know DevOps concept**.

---

# 10.1 Standard Streams

```text
stdin  → 0
stdout → 1
stderr → 2
```

---

# 10.2 `>`

Overwrite output.

```bash
echo "hello" > file.txt
```

---

# 10.3 `>>`

Append output.

```bash
echo "new line" >> file.txt
```

---

# 10.4 `2>`

Redirect errors.

```bash
command 2> error.log
```

---

# 10.5 `|`

Pipe output from one command into another.

```bash
ps aux | grep nginx
```

---

## 5 Practical Labs

### Lab 1

```bash
ls > files.txt
cat files.txt
```

### Lab 2

```bash
echo "deployment successful" >> deployment.log
```

### Lab 3

```bash
find /root -name "*.log" 2>errors.log
```

### Lab 4

```bash
ps aux | grep java
```

### Lab 5 — Production Log Analysis

```bash
grep -i "ERROR" application.log | \
sort | \
uniq -c | \
sort -nr
```

Trainer asks:

> "What happened to the data after each pipe?"

Students must explain every stage.

---

# 11. Text Processing

---

# 11.1 `sed`

Stream editor.

Common use:

```bash
sed 's/old/new/g' file
```

### Labs

```bash
sed 's/dev/prod/g' config.txt
sed -n '1,10p' config.txt
sed '/ERROR/p' application.log
sed '/DEBUG/d' application.log
sed -i 's/localhost/db-server/g' application.conf
```

### Production Warning

Never use `sed -i` on production configuration without:

1. Backup
2. Validation
3. Change record
4. Rollback plan

---

# 11.2 `awk`

Useful for column-based processing.

Example:

```bash
awk '{print $1}' file.txt
```

### Labs

```bash
awk '{print $1}' access.log
awk '{print $1,$7}' access.log
awk '/ERROR/ {print $0}' application.log
awk '{count[$1]++} END {for (ip in count) print ip,count[ip]}' access.log
awk '{sum += $1} END {print sum}' numbers.txt
```

---

# 12. Users and Groups

Linux is a multi-user operating system.

```text
User
 ↓
Group
 ↓
Permissions
 ↓
Resources
```

---

# 12.1 `whoami`

```bash
whoami
```

### 5 Labs

```bash
whoami
sudo whoami
id
who
w
```

Discuss the difference between:

```text
current user
effective user
logged-in users
```

---

# 12.2 `id`

```bash
id
id username
```

Shows:

* UID
* GID
* Groups

### 5 Labs

```bash
id
id root
id nobody
id "$USER"
groups
```

---

# 12.3 `useradd`

Create users.

```bash
sudo useradd -m devuser
```

### 5 Labs

Create:

```text
developer1
developer2
appuser
backupuser
monitoruser
```

Then validate:

```bash
id developer1
```

---

# 12.4 `passwd`

```bash
sudo passwd devuser
```

Labs:

1. Set password
2. Change password
3. Test login
4. Lock account
5. Unlock account

---

# 12.5 `usermod`

Examples:

```bash
sudo usermod -aG docker devuser
```

### Critical point

Use:

```bash
-aG
```

rather than accidentally replacing supplementary groups.

### 5 Labs

Practice:

* change shell
* add group
* remove/modify account attributes
* lock account
* unlock account

---

# 12.6 `groupadd`

```bash
sudo groupadd developers
```

### 5 Labs

Create groups:

```text
developers
devops
qa
operations
security
```

Assign users and verify with:

```bash
id username
groups username
```

---

# 13. File Permissions

This is one of the most important Linux topics.

Example:

```text
-rwxr-xr--
```

Break it into:

```text
Owner       Group       Others
rwx         r-x         r--
```

Values:

```text
r = 4
w = 2
x = 1
```

Therefore:

```text
rwx = 7
r-x = 5
r-- = 4
```

---

# 13.1 `chmod`

Syntax:

```bash
chmod permissions file
```

---

## Lab 1 — Numeric Permission

```bash
chmod 644 file.txt
ls -l file.txt
```

## Lab 2

```bash
chmod 755 script.sh
```

## Lab 3

```bash
chmod 600 secret.txt
```

## Lab 4 — Symbolic Mode

```bash
chmod u+x script.sh
chmod g+w file.txt
chmod o-r file.txt
```

## Lab 5 — Production Scenario

Application:

```text
appuser → application
devops  → deployment
```

Create:

```bash
chmod 750 deploy.sh
```

Discuss why permissions should follow **least privilege**.

---

# 13.2 `chown`

Change owner.

```bash
sudo chown appuser file.txt
```

Owner + group:

```bash
sudo chown appuser:developers file.txt
```

### 5 Labs

Practice:

```bash
chown
chown user:group
chown -R
```

Use a controlled lab directory, not system-critical directories.

---

# 13.3 `chgrp`

```bash
sudo chgrp developers project.txt
```

### 5 Labs

Create:

```text
developers
qa
devops
operations
```

Change group ownership and validate.

---

# 13.4 `umask`

Controls default permission creation.

```bash
umask
```

Practice:

```bash
umask 022
touch file1
mkdir dir1
ls -ld file1 dir1
```

Then test another umask.

---

# 14. Process Management

A process is a running program.

```text
Application
     ↓
Process
     ↓
PID
     ↓
CPU / Memory
```

---

# 14.1 `ps`

```bash
ps
ps aux
ps -ef
```

### 5 Labs

```bash
ps
ps aux
ps -ef
ps -ef | grep java
ps aux --sort=-%cpu | head
```

---

# 14.2 `top`

```bash
top
```

Observe:

* CPU
* Memory
* Load
* Processes
* PID

### 5 Labs

1. Identify top CPU process
2. Identify memory-consuming process
3. Find Java process
4. Find process PID
5. Monitor during a test workload

---

# 14.3 `pgrep`

```bash
pgrep nginx
pgrep -a java
```

### 5 Labs

Search for:

```text
nginx
java
sshd
docker
jenkins
```

---

# 14.4 `kill`

```bash
kill PID
```

Signals:

```text
15 → SIGTERM
9  → SIGKILL
```

### Team Lead Rule

Try graceful termination first.

```bash
kill PID
```

Use force only when appropriate:

```bash
kill -9 PID
```

### 5 Labs

Practice with a test process:

```bash
sleep 1000 &
```

Find:

```bash
pgrep sleep
```

Terminate gracefully:

```bash
kill PID
```

Repeat and test force termination only in the lab.

---

# 14.5 Background Processes

```bash
command &
```

Examples:

```bash
sleep 100 &
jobs
```

Then:

```bash
fg
```

and:

```bash
bg
```

Practice:

```text
jobs
bg
fg
```

---

# 14.6 `nohup`

Useful when a process should continue after logout.

```bash
nohup ./deploy.sh > deploy.log 2>&1 &
```

### 5 Labs

Practice:

* background process
* redirect output
* logout simulation
* verify process
* inspect log

---

# 15. Package Management

Ubuntu/Debian:

```text
apt
dpkg
```

RHEL-family:

```text
dnf
rpm
```

---

# 15.1 `apt`

Examples:

```bash
sudo apt update
sudo apt install nginx
sudo apt remove nginx
sudo apt upgrade
```

### 5 Labs

1. Update repository metadata
2. Search package
3. Install package
4. Inspect package
5. Remove package

Example:

```bash
apt search nginx
apt show nginx
```

---

# 15.2 `dpkg`

```bash
dpkg -l
dpkg -L nginx
```

### 5 Labs

Inspect:

* installed packages
* package files
* package status
* package version
* `.deb` package

---

# 16. Environment Variables

Check:

```bash
env
printenv
echo $PATH
```

Set:

```bash
export APP_ENV=dev
```

---

## 5 Labs

### Lab 1

```bash
export APP_ENV=dev
echo $APP_ENV
```

### Lab 2

```bash
export DB_HOST=db.internal
echo $DB_HOST
```

### Lab 3

Inspect PATH:

```bash
echo $PATH
```

### Lab 4

Use variable in a command:

```bash
APP_NAME=shopsphere
echo "$APP_NAME"
```

### Lab 5

Create:

```bash
export JAVA_HOME=/path/to/java
```

Then discuss why environment variables are heavily used in CI/CD.

---

# 17. Shell and Bash

---

# 17.1 Command History

```bash
history
```

Labs:

```bash
history
history | tail
history | grep ssh
```

---

# 17.2 `which`

```bash
which java
which docker
which kubectl
```

---

# 17.3 `whereis`

```bash
whereis java
whereis nginx
```

---

# 17.4 `type`

```bash
type cd
type ls
type echo
```

Explain:

```text
alias
builtin
function
external command
```

---

# 18. Disk and Storage

A production DevOps engineer must know disk troubleshooting.

Common problem:

```text
Application Down
      ↓
Disk 100%
      ↓
Logs filled disk
      ↓
Application cannot write
      ↓
Service fails
```

---

# 18.1 `df`

```bash
df -h
```

### 5 Labs

```bash
df -h
df -h /
df -h /var
df -i
df -Th
```

Explain:

```text
filesystem
size
used
available
use%
mount point
```

---

# 18.2 `du`

```bash
du -sh directory
```

### 5 Labs

```bash
du -sh /var/log
du -sh /var/*
du -h --max-depth=1 /var
du -sh /tmp/*
du -sh /opt/*
```

---

# 18.3 `lsblk`

```bash
lsblk
```

Used to identify disks and partitions.

### 5 Labs

```bash
lsblk
lsblk -f
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
lsblk -p
lsblk -e7
```

---

# 19. Filesystems and Mounting

Important commands:

```text
mount
umount
blkid
lsblk
fdisk
```

---

# 19.1 `mount`

Example:

```bash
mount
```

Mounting storage requires understanding:

```text
Disk
 ↓
Partition
 ↓
Filesystem
 ↓
Mount point
```

---

# 19.2 `blkid`

```bash
sudo blkid
```

Find filesystem UUID.

---

# 19.3 `fdisk`

Use only in a controlled lab.

```bash
sudo fdisk -l
```

Never modify production partition tables without an approved procedure and backup.

---

# 20. Linux Networking

Networking is critical for DevOps.

Basic flow:

```text
Application
   ↓
Port
   ↓
Socket
   ↓
IP
   ↓
Route
   ↓
DNS
   ↓
Remote Service
```

---

# 20.1 `ip`

Modern Linux networking command.

```bash
ip addr
ip route
ip link
```

### 5 Labs

```bash
ip addr
ip -br addr
ip route
ip link
ip neigh
```

---

# 20.2 `ss`

Check listening ports.

```bash
ss -lntp
```

### Production Scenario

Application team:

> "Application is running, but users cannot connect."

Check:

```bash
ss -lntp
```

Questions:

```text
Is the process running?
Is the port listening?
Which address is it bound to?
Which process owns the port?
```

### 5 Labs

```bash
ss -lnt
ss -lntp
ss -lunp
ss -ant
ss -s
```

---

# 20.3 `ping`

```bash
ping google.com
```

Used to test basic IP reachability, but remember that ICMP may be blocked.

### 5 Labs

Test:

```bash
ping localhost
ping gateway
ping known server
ping domain
ping dependency
```

---

# 20.4 `curl`

Extremely important for DevOps.

```bash
curl http://localhost:8080
```

### 5 Labs

```bash
curl http://localhost
curl -I http://localhost
curl -v http://localhost:8080
curl -s http://localhost
curl -X POST http://localhost:8080/api/test
```

Use a safe local/test endpoint for POST exercises.

---

# 20.5 `wget`

```bash
wget https://example.com/file
```

Labs:

* download file
* save file
* resume download
* inspect response
* download package/test artifact

---

# 20.6 `traceroute`

Shows network path.

```bash
traceroute example.com
```

If unavailable:

```bash
tracepath example.com
```

---

# 21. DNS Troubleshooting

Commands:

```text
dig
nslookup
host
```

---

# 21.1 `dig`

```bash
dig example.com
```

### 5 Labs

```bash
dig example.com
dig example.com A
dig example.com AAAA
dig example.com MX
dig +short example.com
```

---

# 21.2 `nslookup`

```bash
nslookup example.com
```

---

# 21.3 `host`

```bash
host example.com
```

---

# 22. SSH Remote Administration

SSH is fundamental to infrastructure operations.

```text
Engineer
   ↓
SSH
   ↓
EC2 / Linux Server
```

Basic:

```bash
ssh user@server
```

---

# 22.1 SSH Labs

### Lab 1

Connect to a lab server.

### Lab 2

Specify key:

```bash
ssh -i key.pem user@server
```

### Lab 3

Specify port:

```bash
ssh -p 22 user@server
```

### Lab 4

Run remote command:

```bash
ssh user@server "hostname"
```

### Lab 5

Troubleshoot SSH:

```bash
ssh -v user@server
```

Check:

```text
network
security group/firewall
port
username
key permissions
sshd
authorized_keys
```

---

# 22.2 `scp`

Copy files over SSH.

```bash
scp file.txt user@server:/tmp/
```

### 5 Labs

Practice:

* local → remote
* remote → local
* directory transfer
* key-based transfer
* configuration backup

---

# 22.3 `rsync`

Efficient synchronization.

```bash
rsync -av source/ destination/
```

Useful options:

```text
-a → archive
-v → verbose
-z → compression
```

Practice:

```bash
rsync -av project/ backup/
```

---

# 23. Archives and Compression

---

# 23.1 `tar`

Create archive:

```bash
tar -cvf app.tar app/
```

Extract:

```bash
tar -xvf app.tar
```

Compressed:

```bash
tar -czvf app.tar.gz app/
```

Extract:

```bash
tar -xzvf app.tar.gz
```

### 5 Labs

1. Create tar
2. Extract tar
3. Create tar.gz
4. Extract tar.gz
5. Inspect archive without extracting

```bash
tar -tzf app.tar.gz
```

---

# 23.2 `gzip`

```bash
gzip file.log
gunzip file.log.gz
```

Practice with log files.

---

# 24. systemd and Services

Modern Linux systems commonly use systemd.

Important command:

```bash
systemctl
```

---

# 24.1 `systemctl`

Check service:

```bash
systemctl status nginx
```

Start:

```bash
sudo systemctl start nginx
```

Stop:

```bash
sudo systemctl stop nginx
```

Restart:

```bash
sudo systemctl restart nginx
```

Enable at boot:

```bash
sudo systemctl enable nginx
```

---

## 5 Labs

### Lab 1

```bash
systemctl status nginx
```

### Lab 2

```bash
sudo systemctl stop nginx
sudo systemctl start nginx
```

### Lab 3

```bash
sudo systemctl restart nginx
```

### Lab 4

```bash
systemctl is-enabled nginx
```

### Lab 5 — Service Incident

Application team:

> "Nginx is down."

Investigate:

```bash
systemctl status nginx
journalctl -u nginx
ss -lntp
curl http://localhost
```

Do not immediately restart without understanding the failure when the situation calls for RCA.

---

# 25. Logs and `journalctl`

Logs are evidence.

Production troubleshooting flow:

```text
Symptom
  ↓
Application status
  ↓
Service status
  ↓
Logs
  ↓
Error
  ↓
Timeline
  ↓
Root Cause
```

---

# 25.1 `journalctl`

```bash
journalctl
```

Service logs:

```bash
journalctl -u nginx
```

Recent:

```bash
journalctl -u nginx --since "1 hour ago"
```

### 5 Labs

```bash
journalctl -u nginx
journalctl -u nginx -n 50
journalctl -u nginx --since today
journalctl -p err
journalctl -f
```

---

# 26. Cron and Scheduling

Cron is used for scheduled tasks.

```bash
crontab -e
```

Example:

```text
*/5 * * * * /opt/scripts/health-check.sh
```

Meaning:

```text
Every 5 minutes
```

---

## 5 Labs

1. Every minute test
2. Every 5 minutes
3. Daily backup
4. Weekly cleanup
5. Log scheduled task execution

Always use a lab account and safe commands.

---

# 27. Linux Security

Important concepts:

```text
Authentication
Authorization
Least Privilege
Permissions
SSH Security
Sudo
Secrets
Processes
Network Exposure
```

---

# 28. Sudo and Privilege Management

Check sudo:

```bash
sudo -l
```

Switch:

```bash
sudo -i
```

Run one command:

```bash
sudo systemctl restart nginx
```

### Team Lead Rule

Prefer:

```bash
sudo specific-command
```

over unnecessarily operating an entire session as root.

---

# 29. Resource Monitoring

Important commands:

```text
top
free
vmstat
uptime
iostat
sar
```

---

# 29.1 `free`

```bash
free -h
```

Understand:

```text
total
used
free
available
swap
```

### 5 Labs

Monitor memory under:

* idle
* normal workload
* test process
* cache usage
* swap usage

---

# 29.2 `uptime`

```bash
uptime
```

Shows:

* uptime
* users
* load average

---

# 29.3 `vmstat`

```bash
vmstat
vmstat 2
```

Observe CPU, memory and process activity.

---

# 30. Linux Performance Troubleshooting

## Production Scenario

Application is slow.

Do NOT immediately say:

> "CPU is high."

Investigate.

```text
Application Slow
      ↓
CPU?
      ↓
Memory?
      ↓
Disk I/O?
      ↓
Network?
      ↓
Process?
      ↓
Dependency?
      ↓
Logs?
```

Useful commands:

```bash
uptime
top
free -h
vmstat 2
df -h
iostat
ss -s
ps aux
```

---

# 31. Application Troubleshooting

## Scenario

Application URL:

```text
http://server:8080
```

is not responding.

Use:

```bash
ps -ef | grep java
ss -lntp
curl -v http://localhost:8080
systemctl status application
journalctl -u application
df -h
free -h
```

### Decision Tree

```text
URL fails
   |
   +-- Process running?
   |       |
   |       No → investigate process/service
   |
   +-- Port listening?
   |       |
   |       No → investigate application startup
   |
   +-- Local curl works?
   |       |
   |       Yes → investigate network/LB/firewall
   |
   +-- Logs show error?
           |
           Yes → investigate root cause
```

---

# 32. Shell Scripting

DevOps engineers automate repetitive work.

Basic script:

```bash
#!/bin/bash

echo "Server Health Check"

hostname
uptime
df -h
free -h
```

---

# 32.1 Variables

```bash
APP_NAME="shopsphere"
echo "$APP_NAME"
```

---

# 32.2 Conditions

```bash
if [ -f application.log ]; then
    echo "Log exists"
else
    echo "Log missing"
fi
```

---

# 32.3 Loops

```bash
for server in server1 server2 server3
do
    echo "$server"
done
```

---

# 32.4 Functions

```bash
check_disk() {
    df -h
}
```

---

# 32.5 Shell Script Labs

Create scripts for:

1. Server health check
2. Disk usage alert
3. Process check
4. Application health check
5. Log error counter

Example:

```bash
#!/bin/bash

DISK=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

if [ "$DISK" -gt 80 ]; then
    echo "WARNING: Disk usage is ${DISK}%"
else
    echo "Disk usage is ${DISK}%"
fi
```

---

# 33. Linux for Docker

Docker depends heavily on Linux concepts.

```text
Docker
  ↓
Namespaces
  ↓
cgroups
  ↓
Filesystem
  ↓
Networking
  ↓
Linux Kernel
```

Students should understand:

* processes
* namespaces
* cgroups
* filesystem
* mounts
* networking
* ports
* users
* permissions

Useful commands:

```bash
docker ps
docker exec
docker logs
docker inspect
```

Inside a container:

```bash
ps
ls
cat
env
ip
ss
```

---

# 34. Linux for Kubernetes

Kubernetes workloads ultimately depend on Linux nodes in many common deployments.

Important Linux concepts:

```text
Process
Filesystem
Networking
Namespaces
cgroups
CPU
Memory
Mounts
Permissions
Signals
```

When a pod fails, Linux knowledge helps investigate:

```text
Container
   ↓
Process
   ↓
Filesystem
   ↓
Network
   ↓
Node
```

Useful concepts to teach alongside Kubernetes:

```bash
ps
top
free
df
du
ss
ip
mount
journalctl
systemctl
```

---

# 35. Linux for Jenkins

Jenkins is commonly deployed on Linux servers.

A Jenkins troubleshooting workflow:

```text
Jenkins Job Failed
       ↓
Jenkins service?
       ↓
Disk?
       ↓
Memory?
       ↓
Java process?
       ↓
Network?
       ↓
Docker?
       ↓
Permissions?
       ↓
Logs?
```

Useful commands:

```bash
systemctl status jenkins
journalctl -u jenkins
ps -ef | grep java
df -h
free -h
ss -lntp
docker ps
```

---

# 36. Linux for AWS

When connecting to an EC2 instance:

```text
Laptop
   ↓
Internet
   ↓
AWS
   ↓
Security Group
   ↓
Network
   ↓
SSH
   ↓
Linux
```

Common checks:

```bash
hostname
whoami
ip addr
ip route
ss -lntp
df -h
free -h
systemctl
journalctl
```

---

# 37. Production Server Operations

A DevOps engineer should develop a repeatable server checklist.

## Server Health Check

```bash
hostname
uptime
whoami
date
df -h
free -h
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
ss -lntp
```

Then inspect:

```bash
systemctl --failed
journalctl -p err -b
```

---

# 38. Incident Management

## Incident Example

> Users cannot access the application.

### Step 1 — Confirm

```bash
curl -I http://localhost:8080
```

### Step 2 — Process

```bash
ps -ef | grep java
```

### Step 3 — Port

```bash
ss -lntp
```

### Step 4 — Service

```bash
systemctl status application
```

### Step 5 — Logs

```bash
journalctl -u application --since "30 minutes ago"
```

### Step 6 — Resources

```bash
df -h
free -h
```

### Step 7 — Dependency

```bash
curl -v http://dependency:8080/health
```

### Step 8 — Fix

Apply the smallest safe corrective action.

### Step 9 — Validate

```bash
curl -I http://localhost:8080
```

### Step 10 — Document

Record:

```text
Incident
Impact
Timeline
Evidence
Root Cause
Fix
Validation
Preventive Action
```

---

# 39. RCA Methodology

Never write:

> "Server was down."

That is a symptom.

Better:

```text
Symptom:
Application returned HTTP 500.

Evidence:
Application log showed database connection failures.

Investigation:
Database endpoint was unreachable from the application server.

Root Cause:
Network connectivity to the database dependency was unavailable.

Corrective Action:
Restored the required connectivity according to the approved change process.

Validation:
Application health endpoint returned successfully.

Preventive Action:
Add dependency monitoring and alerting.
```

---

# 40. Production Troubleshooting Scenarios

---

## Scenario 1 — Disk Full

Symptoms:

```text
Application cannot write files.
```

Investigate:

```bash
df -h
du -sh /var/*
du -sh /var/log/*
find /var/log -type f -size +500M
```

Questions:

```text
Which filesystem is full?
Which directory is consuming space?
Which files are large?
Can they be safely removed?
Is log rotation working?
```

---

## Scenario 2 — High CPU

```bash
uptime
top
ps aux --sort=-%cpu | head
```

Investigate:

```text
Which PID?
Which application?
What changed?
Is CPU sustained?
Is it expected workload?
```

---

## Scenario 3 — High Memory

```bash
free -h
top
ps aux --sort=-%mem | head
```

Investigate:

```text
application memory
cache
swap
OOM events
```

---

## Scenario 4 — Port Already in Use

Error:

```text
Address already in use
```

Check:

```bash
ss -lntp
```

Identify process.

Then determine:

```text
Is another valid service using the port?
Was an old process left behind?
Was configuration changed?
```

---

## Scenario 5 — Permission Denied

Check:

```bash
ls -l file
namei -l /path/to/file
id
```

Then investigate:

```text
owner
group
permissions
parent directories
ACLs if applicable
```

Never blindly use:

```bash
chmod 777
```

---

## Scenario 6 — DNS Failure

```bash
dig application.example.com
nslookup application.example.com
getent hosts application.example.com
```

Compare:

```text
DNS resolution
IP connectivity
Port connectivity
Application response
```

---

## Scenario 7 — SSH Failure

Check from client:

```bash
ssh -v user@server
```

Server-side checks when access is available:

```bash
systemctl status ssh
ss -lntp | grep :22
```

Also investigate:

```text
Security Group
Firewall
Route
Username
SSH key
authorized_keys
file permissions
sshd configuration
```

---

# 41. Linux Security Checklist

Before production access:

```text
✓ Use individual accounts
✓ Avoid shared credentials
✓ Use SSH keys where appropriate
✓ Use least privilege
✓ Use sudo instead of permanent root sessions
✓ Protect private keys
✓ Avoid secrets in shell history
✓ Avoid chmod 777
✓ Keep packages patched according to policy
✓ Monitor authentication logs
✓ Restrict unnecessary network ports
```

---

# 42. Linux Interview Preparation

## Beginner

### Q1. What is Linux?

Explain:

```text
Kernel
Distribution
Shell
Utilities
```

### Q2. What is the difference between absolute and relative path?

Example:

```text
Absolute:
/var/log/application.log

Relative:
logs/application.log
```

### Q3. What does `ls -l` show?

Explain every column.

### Q4. What is `chmod 755`?

```text
Owner  → rwx
Group  → r-x
Others → r-x
```

### Q5. What is a process?

A running instance of a program.

---

## Intermediate

### Q6. Difference between `df` and `du`?

```text
df → filesystem-level space
du → directory/file usage
```

### Q7. How do you find which process uses port 8080?

```bash
ss -lntp | grep :8080
```

### Q8. How do you troubleshoot a service?

```bash
systemctl status service
journalctl -u service
ss -lntp
process checks
resource checks
configuration checks
```

### Q9. Difference between SIGTERM and SIGKILL?

```text
SIGTERM → graceful request
SIGKILL → forceful termination
```

### Q10. How do you troubleshoot disk full?

```bash
df -h
du -sh
find
```

---

# 43. Advanced Interview Questions

## Scenario 1

> Application is running but port 8080 is not reachable.

Expected investigation:

```bash
ps -ef
ss -lntp
curl localhost:8080
systemctl status application
journalctl -u application
```

---

## Scenario 2

> Server has 100% disk usage.

Expected:

```bash
df -h
du -xhd1 /
find /var -type f -size +500M
```

Then determine whether:

* logs
* deleted-but-open files
* application data
* package cache
* temporary data

is responsible.

---

## Scenario 3

> Server is slow.

Expected investigation:

```bash
uptime
top
free -h
vmstat
iostat
ss -s
df -h
journalctl
```

---

# 44. Final Linux Projects

The final projects should combine multiple commands instead of testing commands individually.

---

# Project 1 — Linux Server Health Check

Build:

```text
server-health.sh
```

Requirements:

```text
Hostname
Uptime
CPU
Memory
Disk
Top processes
Listening ports
Failed services
```

---

# Project 2 — Application Deployment Server

Create:

```text
/opt/shopsphere/
├── app
├── config
├── logs
├── releases
└── backup
```

Implement:

```text
permissions
application user
configuration backup
log handling
service management
health check
```

---

# Project 3 — Production Log Analyzer

Create a script that reports:

```text
Total requests
HTTP 200
HTTP 4xx
HTTP 5xx
ERROR count
Top IPs
Top endpoints
```

Use:

```text
grep
awk
sort
uniq
wc
```

---

# Project 4 — Disk Monitoring

Build:

```text
disk-monitor.sh
```

Requirements:

```text
If disk < 70%:
    NORMAL

70–85%:
    WARNING

>85%:
    CRITICAL
```

---

# Project 5 — Application Troubleshooting

Simulate:

```text
Service stopped
Port unavailable
Permission denied
Disk nearly full
Bad configuration
Process consuming CPU
```

Students must investigate without being told the root cause.

---

# 45. Linux Production Command Reference

## Navigation

```bash
pwd
ls
cd
```

## Files

```bash
touch
cp
mv
rm
mkdir
rmdir
```

## Viewing

```bash
cat
less
head
tail
```

## Searching

```bash
find
grep
locate
```

## Text Processing

```bash
sed
awk
sort
uniq
cut
tr
wc
```

## Users

```bash
whoami
id
useradd
usermod
userdel
passwd
groupadd
groups
```

## Permissions

```bash
chmod
chown
chgrp
umask
```

## Processes

```bash
ps
top
pgrep
pkill
kill
jobs
bg
fg
nohup
```

## Packages

```bash
apt
dpkg
dnf
rpm
```

## Storage

```bash
df
du
lsblk
blkid
mount
umount
fdisk
```

## Networking

```bash
ip
ss
ping
curl
wget
traceroute
tracepath
```

## DNS

```bash
dig
nslookup
host
getent
```

## SSH

```bash
ssh
scp
rsync
```

## Services

```bash
systemctl
journalctl
```

## Scheduling

```bash
crontab
```

## Archives

```bash
tar
gzip
gunzip
zip
unzip
```

## Monitoring

```bash
top
free
uptime
vmstat
iostat
```

---

# 46. Trainer's Golden Rules

## Rule 1

Don't memorize commands.

Understand:

```text
Problem → Command → Output → Decision
```

---

## Rule 2

Don't run commands blindly.

Before:

```bash
sudo
rm
chmod
chown
systemctl restart
```

ask:

```text
What am I changing?
Why?
What is the impact?
How will I validate?
How will I rollback?
```

---

## Rule 3

Don't use `chmod 777` as a troubleshooting shortcut.

Understand the actual ownership and access requirement.

---

## Rule 4

Don't immediately restart production services.

First collect evidence where the incident allows it:

```bash
systemctl status
journalctl
ps
ss
df
free
```

---

## Rule 5

Every production change needs:

```text
Reason
Change
Validation
Rollback
Documentation
```

---

# 47. Linux Learning Roadmap

```text
LEVEL 1
Linux Basics
     ↓
LEVEL 2
Files + Directories
     ↓
LEVEL 3
Users + Permissions
     ↓
LEVEL 4
Processes
     ↓
LEVEL 5
Packages
     ↓
LEVEL 6
Storage
     ↓
LEVEL 7
Networking
     ↓
LEVEL 8
SSH
     ↓
LEVEL 9
Services + systemd
     ↓
LEVEL 10
Logs
     ↓
LEVEL 11
Shell Scripting
     ↓
LEVEL 12
Troubleshooting
     ↓
LEVEL 13
Docker Linux Concepts
     ↓
LEVEL 14
Kubernetes Linux Concepts
     ↓
LEVEL 15
AWS Linux Operations
     ↓
LEVEL 16
Production Incident Handling
     ↓
LEVEL 17
Linux Zero → Hero
```

---

# 🎯 Final Trainer Message

### Trainer → Student

> "Linux is not about remembering 200 commands.
>
> Linux is about understanding what is happening on a server."

When an application fails, a good DevOps engineer doesn't randomly execute commands.

They think:

```text
What is the symptom?
        ↓
What layer could cause it?
        ↓
What evidence do I need?
        ↓
Which Linux command gives me that evidence?
        ↓
What does the output mean?
        ↓
What is the safest corrective action?
        ↓
How do I validate?
        ↓
How do I prevent it from happening again?
```

That mindset is the real goal of **Linux Zero → Hero**.

---

# 🚀 Completion Criteria

A student can consider this Linux training complete when they can independently:

```text
✓ Navigate Linux filesystem
✓ Create/manage files and directories
✓ Understand permissions
✓ Manage users and groups
✓ Manage processes
✓ Install software
✓ Troubleshoot disk issues
✓ Troubleshoot networking
✓ Troubleshoot DNS
✓ Connect through SSH
✓ Manage Linux services
✓ Read system/application logs
✓ Schedule jobs
✓ Write Bash scripts
✓ Monitor server resources
✓ Troubleshoot application failures
✓ Perform production-style RCA
✓ Understand Linux requirements for Docker
✓ Understand Linux requirements for Kubernetes
✓ Operate Linux servers in AWS
✓ Explain their troubleshooting process in an interview
```

# 🏆 Linux Zero → Hero

```text
Learn the command.
        ↓
Understand the concept.
        ↓
Practice the command.
        ↓
Break something safely.
        ↓
Troubleshoot it.
        ↓
Understand the RCA.
        ↓
Automate it.
        ↓
Explain it to another engineer.
        ↓
Use it in production.
```

**That is how a Linux beginner becomes a DevOps engineer.** 🐧🚀
