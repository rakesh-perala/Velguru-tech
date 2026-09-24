# Linux for DevOps Engineers

1. Linux Introduction
2. Linux Architecture
3. Linux File System
4. Navigation
5. File & Directory Management
6. File Viewing
7. File Searching
8. File Permissions
9. Users & Groups
10. Process Management
11. Systemd & Services
12. Package Management
13. Disk Management
14. Networking
15. Text Processing
16. Pipes & Redirection
17. Environment Variables
18. Logs
19. SSH
20. SCP
21. Archive & Compression
22. Bash/Shell
23. Bash Scripting
24. Cron Jobs
25. System Monitoring
26. Linux Security Basics
27. Linux Troubleshooting
28. DevOps Linux Commands
29. Real-Time Enterprise Scenarios
30. 5+ Labs for EVERY Major Section
31. Enterprise Troubleshooting Labs
32. Linux Interview Questions
33. Linux DevOps Cheat Sheet
34. Final Student Checklist
# 🐧 Linux for DevOps Engineers — Complete Course

> **Audience:** DevOps Beginners → Junior DevOps Engineers
> **Level:** Beginner → Intermediate → Enterprise
> **Goal:** Build strong Linux fundamentals required for AWS, Docker, Kubernetes, Jenkins, Terraform, GitOps and production troubleshooting.

---

# 📚 Table of Contents

* [1. What is Linux?](#1-what-is-linux)
* [2. Why Linux is Important for DevOps](#2-why-linux-is-important-for-devops)
* [3. Linux Architecture](#3-linux-architecture)
* [4. Linux File System](#4-linux-file-system)
* [5. Linux Navigation](#5-linux-navigation)
* [6. File and Directory Management](#6-file-and-directory-management)
* [7. Viewing Files](#7-viewing-files)
* [8. Searching Files and Text](#8-searching-files-and-text)
* [9. Pipes and Redirection](#9-pipes-and-redirection)
* [10. File Permissions](#10-file-permissions)
* [11. Users and Groups](#11-users-and-groups)
* [12. Process Management](#12-process-management)
* [13. Systemd and Service Management](#13-systemd-and-service-management)
* [14. Package Management](#14-package-management)
* [15. Disk Management](#15-disk-management)
* [16. Networking](#16-networking)
* [17. Text Processing](#17-text-processing)
* [18. Logs and Troubleshooting](#18-logs-and-troubleshooting)
* [19. Environment Variables](#19-environment-variables)
* [20. Archive and Compression](#20-archive-and-compression)
* [21. SSH](#21-ssh)
* [22. SCP and Remote File Transfer](#22-scp-and-remote-file-transfer)
* [23. Shell and Bash](#23-shell-and-bash)
* [24. Bash Scripting](#24-bash-scripting)
* [25. Cron Jobs](#25-cron-jobs)
* [26. System Monitoring](#26-system-monitoring)
* [27. Linux Security Basics](#27-linux-security-basics)
* [28. Important DevOps Commands](#28-important-devops-commands)
* [29. Enterprise Troubleshooting](#29-enterprise-troubleshooting)
* [30. Real-Time DevOps Scenarios](#30-real-time-devops-scenarios)
* [31. Practical Labs](#31-practical-labs)
* [32. Enterprise Troubleshooting Labs](#32-enterprise-troubleshooting-labs)
* [33. Linux Interview Questions](#33-linux-interview-questions)
* [34. Linux Command Cheat Sheet](#34-linux-command-cheat-sheet)
* [35. Student Final Checklist](#35-student-final-checklist)
* [36. DevOps Learning Roadmap](#36-devops-learning-roadmap)

---

# 1. What is Linux?

Linux is an open-source operating system widely used for servers, cloud infrastructure, containers and DevOps platforms.

Common Linux distributions:

```text
Ubuntu
Debian
RHEL
Rocky Linux
AlmaLinux
Amazon Linux
CentOS
```

In DevOps, Linux is commonly used for:

```text
AWS EC2
Jenkins
Docker
Kubernetes Nodes
Nginx
Apache
Tomcat
Databases
Monitoring
Logging
CI/CD Servers
Application Servers
```

---

# 2. Why Linux is Important for DevOps

Most enterprise DevOps infrastructure is built on Linux.

A typical DevOps environment:

```text
Developer
    |
    v
Git Repository
    |
    v
Jenkins
    |
    v
Maven
    |
    v
Docker
    |
    v
Container Registry
    |
    v
Kubernetes
    |
    v
Linux Nodes
    |
    v
AWS
```

A DevOps engineer should understand:

```text
Files
Directories
Permissions
Users
Processes
Services
Packages
Storage
Networking
Logs
SSH
Shell
Automation
Troubleshooting
```

---

# 3. Linux Architecture

A simplified Linux architecture:

```text
+----------------------------------+
|          Applications            |
|  Java | Nginx | Docker | Jenkins |
+----------------------------------+
|             Shell                |
|       bash | sh | zsh            |
+----------------------------------+
|         System Utilities         |
| ls | cp | mv | ps | grep | etc. |
+----------------------------------+
|             Kernel               |
| CPU | Memory | Disk | Network    |
+----------------------------------+
|            Hardware              |
| CPU | RAM | Disk | NIC           |
+----------------------------------+
```

## Kernel

The kernel communicates with hardware.

It manages:

```text
CPU
Memory
Processes
Disk
Network
Devices
```

---

# 4. Linux File System

Linux has a single filesystem tree.

The top-level directory is:

```text
/
```

Important directories:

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

---

## `/`

Root of the filesystem.

```bash
cd /
pwd
```

---

## `/home`

Home directories for normal users.

Example:

```text
/home/rakesh
/home/devops
```

---

## `/root`

Home directory of the root user.

```text
/root
```

---

## `/etc`

System configuration files.

Examples:

```text
/etc/hosts
/etc/passwd
/etc/group
/etc/fstab
/etc/ssh/sshd_config
```

---

## `/var`

Variable data.

Important:

```text
/var/log
/var/lib
/var/cache
```

Application and system logs are commonly found under:

```text
/var/log
```

---

## `/tmp`

Temporary files.

```bash
cd /tmp
```

---

## `/opt`

Commonly used for optional or third-party applications.

Example:

```text
/opt/tomcat
/opt/sonarqube
/opt/nexus
```

---

## `/usr`

Contains many system programs, libraries and utilities.

---

## `/dev`

Contains device files.

Examples:

```text
/dev/sda
/dev/nvme0n1
```

---

## `/proc`

Virtual filesystem containing information about processes and the Linux kernel.

Examples:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
```

---

# 5. Linux Navigation

## `pwd`

Print current working directory.

```bash
pwd
```

Example:

```text
/home/devops
```

Meaning:

```text
Where am I?
```

---

## `ls`

List files and directories.

```bash
ls
```

---

## `ls -l`

Long listing format.

```bash
ls -l
```

Example:

```text
-rw-r--r-- 1 devops devops 1250 Sep 24 application.log
```

Breakdown:

```text
-rw-r--r--
│
└── permissions

1
│
└── hard link count

devops
│
└── owner

devops
│
└── group

1250
│
└── size

Sep 24
│
└── modification date

application.log
│
└── filename
```

---

## `ls -a`

Show hidden files.

```bash
ls -a
```

Examples:

```text
.bashrc
.profile
.gitconfig
```

---

## `ls -h`

Human-readable sizes when combined with long listing:

```bash
ls -lh
```

---

## `ls -la`

Very commonly used:

```bash
ls -la
```

Shows:

```text
Hidden files
Permissions
Owner
Group
Size
Date
Filename
```

---

## `cd`

Change directory.

```bash
cd /var/log
```

---

## `cd ..`

Move to parent directory.

```bash
cd ..
```

---

## `cd ~`

Go to user's home directory.

```bash
cd ~
```

---

## `cd -`

Go to previous directory.

```bash
cd -
```

---

## Absolute Path

Starts from `/`.

Example:

```text
/var/log/nginx/access.log
```

---

## Relative Path

Starts from current directory.

Example:

```text
logs/application.log
```

---

# 6. File and Directory Management

## `mkdir`

Create directory.

```bash
mkdir devops
```

---

## `mkdir -p`

Create nested directories.

```bash
mkdir -p project/application/config
```

This creates:

```text
project/
└── application/
    └── config/
```

Even if the parent directories don't exist.

This command is heavily used in scripts and automation.

---

## `touch`

Create an empty file.

```bash
touch application.log
```

Multiple files:

```bash
touch file1.txt file2.txt file3.txt
```

---

## `cp`

Copy a file.

```bash
cp source.txt destination.txt
```

Example:

```bash
cp application.conf /tmp/
```

---

## `cp -r`

Copy directories recursively.

```bash
cp -r application backup/
```

---

## `mv`

Move a file:

```bash
mv application.log /tmp/
```

Rename a file:

```bash
mv old.conf new.conf
```

---

## `rm`

Remove a file.

```bash
rm application.log
```

---

## `rm -r`

Remove directory recursively.

```bash
rm -r test/
```

---

## `rm -rf`

Forcefully remove directory and its contents.

```bash
rm -rf test/
```

### Important

Be extremely careful with `rm -rf`.

Never execute destructive commands against important production paths without verifying the path first.

---

## `file`

Identify file type.

```bash
file application.jar
```

---

## `stat`

Display detailed file metadata.

```bash
stat application.log
```

---

# 7. Viewing Files

## `cat`

Display complete file.

```bash
cat application.conf
```

Best for small files.

---

## `less`

View large files page by page.

```bash
less application.log
```

Useful keys:

```text
Space  → Next page
b      → Previous page
/word  → Search
q      → Quit
```

---

## `head`

Display first lines.

```bash
head application.log
```

First 20:

```bash
head -20 application.log
```

---

## `tail`

Display last lines.

```bash
tail application.log
```

Last 50:

```bash
tail -50 application.log
```

---

## `tail -f`

Follow a log continuously.

```bash
tail -f application.log
```

This is one of the most important commands for application troubleshooting.

---

# 8. Searching Files and Text

## `find`

Search files.

```bash
find /var/log -name "*.log"
```

Search current directory:

```bash
find . -name "*.yaml"
```

Search only files:

```bash
find . -type f -name "*.log"
```

Search directories:

```bash
find . -type d -name "logs"
```

Search by size:

```bash
find /var/log -type f -size +100M
```

---

# `grep`

Search text inside files.

```bash
grep "ERROR" application.log
```

Case insensitive:

```bash
grep -i "error" application.log
```

Show line number:

```bash
grep -n "ERROR" application.log
```

Recursive:

```bash
grep -r "database" /opt/application/
```

---

## `grep -v`

Exclude matching lines.

```bash
grep -v "INFO" application.log
```

---

## Real-Time Log Filtering

```bash
tail -f application.log | grep ERROR
```

Flow:

```text
Application
     |
     v
application.log
     |
     v
tail -f
     |
     v
grep ERROR
     |
     v
Only ERROR messages
```

---

# 9. Pipes and Redirection

## Pipe `|`

Pass output from one command to another.

```bash
ps aux | grep java
```

Another example:

```bash
cat application.log | grep ERROR
```

---

## Output Redirection `>`

Write command output to a file.

```bash
echo "Hello" > file.txt
```

If the file exists, content is overwritten.

---

## Append `>>`

Append content.

```bash
echo "New line" >> file.txt
```

Existing content remains.

---

## Input Redirection `<`

```bash
sort < names.txt
```

---

## Error Redirection

```bash
command 2> error.log
```

---

## Redirect Output and Error

```bash
command > output.log 2>&1
```

---

# 10. File Permissions

Linux permissions are based on:

```text
Owner
Group
Others
```

Example:

```text
-rwxr-xr--
```

Breakdown:

```text
- rwx r-x r--
  │   │   │
  │   │   └── Others
  │   └────── Group
  └────────── Owner
```

Permissions:

```text
r = read
w = write
x = execute
```

---

## Numeric Permissions

```text
Read    = 4
Write   = 2
Execute = 1
```

Therefore:

```text
rwx = 4 + 2 + 1 = 7
rw- = 4 + 2     = 6
r-x = 4 + 1     = 5
r-- = 4         = 4
```

---

## `chmod 755`

```bash
chmod 755 script.sh
```

Means:

```text
Owner  = rwx = 7
Group  = r-x = 5
Others = r-x = 5
```

---

## Common Permissions

```text
644 → Files
755 → Executable/scripts/directories
600 → Private files
700 → Private executable/directory
```

These are common conventions, but the correct permission depends on the application and security requirements.

---

## `chmod`

Change permissions:

```bash
chmod 755 deploy.sh
```

Add execute:

```bash
chmod +x deploy.sh
```

Remove write:

```bash
chmod -w application.conf
```

---

## Symbolic Permissions

```bash
chmod u+x script.sh
```

Where:

```text
u = user/owner
g = group
o = others
a = all
```

Example:

```bash
chmod g+w file.txt
```

---

## `chown`

Change owner:

```bash
sudo chown devops application.log
```

Owner and group:

```bash
sudo chown devops:devops application.log
```

---

## `chgrp`

Change group:

```bash
sudo chgrp developers application.log
```

---

# 11. Users and Groups

Linux supports multiple users.

Important files:

```text
/etc/passwd
/etc/shadow
/etc/group
```

---

## `whoami`

```bash
whoami
```

Shows current user.

---

## `id`

```bash
id
```

Shows:

```text
UID
GID
Groups
```

---

## `groups`

```bash
groups
```

---

## `who`

```bash
who
```

Shows logged-in users.

---

## `w`

```bash
w
```

Shows logged-in users and their activity.

---

## `sudo`

Run command with elevated privileges.

```bash
sudo apt update
```

---

## Create User

Ubuntu:

```bash
sudo adduser devops
```

---

## Switch User

```bash
su - devops
```

---

## Create Group

```bash
sudo groupadd developers
```

---

## Add User to Group

```bash
sudo usermod -aG developers devops
```

Important:

```text
-a = append
-G = supplementary group
```

Verify:

```bash
id devops
```

---

# 12. Process Management

A process is a running instance of a program.

Example:

```text
Java Application
       |
       v
Java Process
       |
       v
Linux Kernel
       |
       v
CPU / Memory
```

---

## `ps`

Show processes.

```bash
ps
```

---

## `ps aux`

Show running processes.

```bash
ps aux
```

---

## Find Java Processes

```bash
ps aux | grep java
```

---

## `top`

Real-time process monitoring.

```bash
top
```

Shows:

```text
CPU
Memory
Load
Processes
```

---

## `htop`

Interactive process monitoring.

```bash
htop
```

Install:

```bash
sudo apt install htop
```

---

## `pgrep`

Find process ID:

```bash
pgrep java
```

---

## `pidof`

```bash
pidof java
```

---

## `kill`

Terminate process gracefully:

```bash
kill 1234
```

---

## `kill -9`

Force termination:

```bash
kill -9 1234
```

Use only when appropriate because it does not allow the process to perform normal cleanup.

---

## `pkill`

Kill by process name:

```bash
pkill nginx
```

Use carefully.

---

## Background Process

```bash
sleep 500 &
```

---

## `jobs`

```bash
jobs
```

---

## `fg`

Bring background job to foreground:

```bash
fg
```

---

## `bg`

Resume stopped job in background:

```bash
bg
```

---

# 13. Systemd and Service Management

Modern Linux distributions commonly use `systemd`.

Main command:

```bash
systemctl
```

---

## Check Service

```bash
sudo systemctl status nginx
```

---

## Start

```bash
sudo systemctl start nginx
```

---

## Stop

```bash
sudo systemctl stop nginx
```

---

## Restart

```bash
sudo systemctl restart nginx
```

---

## Reload

```bash
sudo systemctl reload nginx
```

Reload is generally used when an application supports reloading configuration without fully stopping the service.

---

## Enable at Boot

```bash
sudo systemctl enable nginx
```

---

## Disable at Boot

```bash
sudo systemctl disable nginx
```

---

## Check Enabled

```bash
systemctl is-enabled nginx
```

---

## Check Active

```bash
systemctl is-active nginx
```

---

## Failed Services

```bash
systemctl --failed
```

---

# `journalctl`

View systemd logs.

```bash
journalctl
```

Service logs:

```bash
journalctl -u nginx
```

Last 100 lines:

```bash
journalctl -u nginx -n 100
```

Follow:

```bash
journalctl -u nginx -f
```

Recent logs:

```bash
journalctl -u nginx --since "1 hour ago"
```

---

# 14. Package Management

Package management is used to:

```text
Install software
Update software
Remove software
Search packages
```

Ubuntu/Debian commonly use:

```text
apt
dpkg
```

RHEL/Amazon Linux commonly use:

```text
dnf
rpm
```

---

# Ubuntu / Debian

## Update Repository Information

```bash
sudo apt update
```

---

## Upgrade Packages

```bash
sudo apt upgrade
```

---

## Install

```bash
sudo apt install nginx
```

---

## Remove

```bash
sudo apt remove nginx
```

---

## Search

```bash
apt search nginx
```

---

## Package Information

```bash
apt show nginx
```

---

## `dpkg`

Install `.deb`:

```bash
sudo dpkg -i package.deb
```

List installed packages:

```bash
dpkg -l
```

---

# RHEL / Amazon Linux

Install:

```bash
sudo dnf install nginx
```

Update:

```bash
sudo dnf update
```

Remove:

```bash
sudo dnf remove nginx
```

---

## `rpm`

List installed packages:

```bash
rpm -qa
```

Search:

```bash
rpm -qa | grep nginx
```

---

# 15. Disk Management

Disk issues are common production incidents.

Typical problem:

```text
Application
    |
    v
Cannot write logs
    |
    v
Disk full
    |
    v
Application failure
```

---

## `df`

Show filesystem usage:

```bash
df
```

Human-readable:

```bash
df -h
```

---

## `du`

Directory usage:

```bash
du -sh /var/log
```

---

## Find Large Directories

```bash
du -sh /var/*
```

---

## Find Large Files

```bash
find /var -type f -size +500M 2>/dev/null
```

---

## `lsblk`

Show block devices:

```bash
lsblk
```

Example:

```text
nvme0n1
├── nvme0n1p1
└── nvme0n1p2
```

---

## `mount`

Show mounted filesystems:

```bash
mount
```

Mount:

```bash
sudo mount /dev/sdb1 /mnt/data
```

---

## `umount`

```bash
sudo umount /mnt/data
```

---

## `/etc/fstab`

```bash
cat /etc/fstab
```

Defines filesystems that can be mounted automatically.

---

# 16. Networking

Networking is one of the most important Linux topics for DevOps engineers.

---

## `ip addr`

Show IP addresses:

```bash
ip addr
```

Short form:

```bash
ip a
```

---

## `ip route`

Show routing table:

```bash
ip route
```

---

## `ping`

Test network connectivity:

```bash
ping 8.8.8.8
```

Test DNS and connectivity:

```bash
ping google.com
```

---

## `curl`

Test HTTP:

```bash
curl http://localhost:8080
```

Headers:

```bash
curl -I http://localhost:8080
```

Verbose troubleshooting:

```bash
curl -v http://localhost:8080
```

---

## `wget`

Download:

```bash
wget https://example.com/file.zip
```

---

## `ss`

Show listening ports:

```bash
ss -lntp
```

All TCP/UDP listening ports:

```bash
ss -tulnp
```

---

## `hostname`

```bash
hostname
```

---

## `hostnamectl`

```bash
hostnamectl
```

Set hostname:

```bash
sudo hostnamectl set-hostname web-server
```

---

## `nslookup`

DNS lookup:

```bash
nslookup google.com
```

---

## `dig`

Detailed DNS lookup:

```bash
dig google.com
```

---

## `traceroute`

Trace network path:

```bash
traceroute google.com
```

---

## `/etc/hosts`

Local hostname mappings.

Example:

```text
10.0.1.10 web01
10.0.1.20 db01
```

Test:

```bash
ping web01
```

---

# 17. Text Processing

These commands are extremely useful in automation and shell scripting.

---

## `echo`

```bash
echo "Hello DevOps"
```

---

## `wc`

Count lines:

```bash
wc -l application.log
```

Count words:

```bash
wc -w file.txt
```

---

## `sort`

```bash
sort names.txt
```

---

## `uniq`

```bash
sort names.txt | uniq
```

Count duplicates:

```bash
sort names.txt | uniq -c
```

---

## `cut`

Example:

```bash
cut -d: -f1 /etc/passwd
```

Meaning:

```text
-d: → delimiter is :
-f1 → first field
```

---

## `awk`

Print first column:

```bash
awk '{print $1}' employees.txt
```

Print multiple columns:

```bash
awk '{print $1, $3}' employees.txt
```

---

## `sed`

Replace text:

```bash
sed 's/old/new/g' file.txt
```

---

## `tr`

Convert lowercase to uppercase:

```bash
echo "hello" | tr 'a-z' 'A-Z'
```

Output:

```text
HELLO
```

---

# 18. Logs and Troubleshooting

Logs provide evidence about what happened in a system.

Important directory:

```text
/var/log
```

List:

```bash
ls -lh /var/log
```

Common logs include:

```text
/var/log/syslog
/var/log/auth.log
/var/log/kern.log
```

Exact filenames vary by distribution and configuration.

---

## Application Logs

Example:

```bash
tail -f /opt/app/logs/application.log
```

Search errors:

```bash
grep -i "error" /opt/app/logs/application.log
```

Search HTTP 500:

```bash
grep "500" /opt/app/logs/application.log
```

---

## `journalctl`

Service logs:

```bash
journalctl -u myapp
```

Last 100 lines:

```bash
journalctl -u myapp -n 100
```

Follow:

```bash
journalctl -u myapp -f
```

---

# 19. Environment Variables

Environment variables store configuration values.

---

## Show Variable

```bash
echo $HOME
```

---

## Show Environment

```bash
env
```

---

## Create Variable

```bash
export APP_ENV=dev
```

Check:

```bash
echo $APP_ENV
```

---

## `PATH`

```bash
echo $PATH
```

`PATH` tells the shell where to look for executable commands.

---

## Add Directory to PATH

```bash
export PATH=$PATH:/opt/myapp/bin
```

---

## Persistent Variables

Edit:

```bash
~/.bashrc
```

Example:

```bash
export APP_ENV=dev
export APP_NAME=shopsphere
```

Reload:

```bash
source ~/.bashrc
```

---

# 20. Archive and Compression

## `tar`

Create archive:

```bash
tar -cvf backup.tar application/
```

Create compressed archive:

```bash
tar -czvf backup.tar.gz application/
```

Extract:

```bash
tar -xzvf backup.tar.gz
```

List:

```bash
tar -tzvf backup.tar.gz
```

---

## `gzip`

Compress:

```bash
gzip application.log
```

Decompress:

```bash
gunzip application.log.gz
```

---

## `zip`

```bash
zip -r application.zip application/
```

---

## `unzip`

```bash
unzip application.zip
```

---

# 21. SSH

SSH = Secure Shell.

It is used to securely connect to remote Linux systems.

Architecture:

```text
Developer Laptop
       |
       | SSH
       v
Linux Server
       |
       v
Application
```

---

## Basic SSH

```bash
ssh username@server-ip
```

Example:

```bash
ssh ubuntu@10.0.1.10
```

---

## SSH Using Private Key

```bash
ssh -i devops.pem ubuntu@10.0.1.10
```

---

## Private Key Permissions

```bash
chmod 400 devops.pem
```

---

# SSH Authentication

Typical key-based authentication:

```text
Client
  |
  | Private Key
  v
SSH Authentication
  |
  v
Server
  |
  | Public Key
  v
~/.ssh/authorized_keys
```

Important:

```text
Private Key
→ Keep secret
→ Never commit to Git
→ Never send to others

Public Key
→ Can be installed on the server
```

---

# 22. SCP and Remote File Transfer

## Local → Remote

```bash
scp -i devops.pem application.jar ubuntu@10.0.1.10:/opt/app/
```

---

## Remote → Local

```bash
scp -i devops.pem ubuntu@10.0.1.10:/var/log/application.log .
```

---

# 23. Shell and Bash

A shell allows users to execute commands.

Common shells:

```text
bash
sh
zsh
```

Check current shell:

```bash
echo $SHELL
```

---

## Command History

```bash
history
```

Run previous command:

```bash
!!
```

Search history interactively:

```text
Ctrl + R
```

---

## `clear`

```bash
clear
```

---

## `man`

Read command documentation:

```bash
man ls
```

---

## `which`

Find command location:

```bash
which python3
```

---

## `type`

Identify command type:

```bash
type cd
type ls
```

---

# 24. Bash Scripting

Shell scripting is important for DevOps automation.

---

## Create Script

```bash
vi script.sh
```

Example:

```bash
#!/bin/bash

echo "Starting application"

echo "Application started successfully"
```

Make executable:

```bash
chmod +x script.sh
```

Run:

```bash
./script.sh
```

---

# Variables

```bash
NAME="DevOps"

echo $NAME
```

---

# Command Substitution

```bash
DATE=$(date)

echo $DATE
```

---

# Arguments

Script:

```bash
#!/bin/bash

echo "Application: $1"
```

Run:

```bash
./script.sh shopsphere
```

---

# Conditions

```bash
#!/bin/bash

ENV="prod"

if [ "$ENV" = "prod" ]; then
    echo "Production environment"
else
    echo "Non-production environment"
fi
```

---

# File Condition

```bash
if [ -f application.log ]; then
    echo "Log file exists"
else
    echo "Log file does not exist"
fi
```

---

# Directory Condition

```bash
if [ -d /opt/app ]; then
    echo "Application directory exists"
fi
```

---

# Loop

```bash
for server in web01 web02 web03
do
    echo "Checking $server"
done
```

---

# Function

```bash
check_service() {
    systemctl status "$1"
}

check_service nginx
```

---

# Exit Codes

Linux commands return exit codes.

Success:

```text
0
```

Failure:

```text
Non-zero
```

Check:

```bash
echo $?
```

Example:

```bash
ls /tmp
echo $?
```

---

# 25. Cron Jobs

Cron is used for scheduled tasks.

Edit cron:

```bash
crontab -e
```

List cron jobs:

```bash
crontab -l
```

Example:

```text
0 2 * * * /opt/scripts/backup.sh
```

Meaning:

```text
Minute      = 0
Hour        = 2
Day         = every day
Month       = every month
Weekday     = every day
```

Therefore:

```text
Every day at 2:00 AM
```

Example backup:

```bash
0 2 * * * /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
```

---

# 26. System Monitoring

Important commands:

## CPU

```bash
top
```

```bash
uptime
```

---

## Memory

```bash
free -h
```

---

## Disk

```bash
df -h
```

---

## Directory Usage

```bash
du -sh /var/log
```

---

## Processes

```bash
ps aux
```

---

## Load Average

```bash
uptime
```

Example:

```text
load average: 0.20, 0.30, 0.40
```

The three values represent system load averages over approximately:

```text
1 minute
5 minutes
15 minutes
```

Interpret load in context of the system's CPU count and workload.

---

# 27. Linux Security Basics

Security fundamentals every DevOps engineer should understand:

```text
Least privilege
File permissions
User management
SSH key authentication
Secrets management
Firewall
Patch management
Audit logs
```

---

## Principle of Least Privilege

Give users/processes only the permissions they need.

Avoid unnecessarily running applications as:

```text
root
```

---

## Check File Permissions

```bash
ls -l application.conf
```

---

## Check Current User

```bash
whoami
```

---

## Check SSH Configuration

```bash
sudo cat /etc/ssh/sshd_config
```

Always understand the existing configuration before making production changes.

---

## Firewall

On systems using UFW:

```bash
sudo ufw status
```

Example:

```bash
sudo ufw allow 22/tcp
```

Firewall tooling differs between Linux distributions and environments.

---

# 28. Important DevOps Commands

A DevOps engineer should be comfortable with:

```text
pwd
ls
cd
mkdir
mkdir -p
touch
cp
cp -r
mv
rm
cat
less
head
tail
tail -f
find
grep
chmod
chown
chgrp
whoami
id
groups
sudo
ps
top
htop
pgrep
kill
systemctl
journalctl
apt
dnf
df
du
lsblk
mount
umount
ip
ping
curl
wget
ss
dig
nslookup
hostname
hostnamectl
awk
sed
cut
sort
uniq
wc
echo
env
export
tar
gzip
zip
unzip
ssh
scp
crontab
```

---

# 29. Enterprise Troubleshooting

Never troubleshoot randomly.

Use evidence.

Recommended flow:

```text
Incident
   |
   v
Understand Symptom
   |
   v
Check Server Health
   |
   +---- CPU
   |
   +---- Memory
   |
   +---- Disk
   |
   +---- Load
   |
   v
Check Application
   |
   +---- Process
   |
   +---- Service
   |
   +---- Port
   |
   +---- Logs
   |
   v
Check Network
   |
   +---- IP
   |
   +---- Route
   |
   +---- DNS
   |
   +---- Connectivity
   |
   v
Identify Root Cause
   |
   v
Apply Safe Fix
   |
   v
Validate
   |
   v
Monitor
   |
   v
Document RCA
```

---

# 30. Real-Time DevOps Scenarios

# Scenario 1 — Application is Down

Application:

```text
ShopSphere User Service
Port: 8080
```

Check service:

```bash
systemctl status shopsphere-user
```

Check process:

```bash
ps aux | grep java
```

Check port:

```bash
ss -lntp | grep 8080
```

Test:

```bash
curl http://localhost:8080
```

Check logs:

```bash
journalctl -u shopsphere-user -n 100
```

---

# Scenario 2 — Disk Full

Check:

```bash
df -h
```

Find large directories:

```bash
du -sh /var/*
```

Find large files:

```bash
find /var -type f -size +500M 2>/dev/null
```

Investigate:

```bash
du -sh /var/log/*
```

Do not blindly delete production data. First identify retention requirements and ownership.

---

# Scenario 3 — High CPU

Check:

```bash
top
```

Then:

```bash
ps aux --sort=-%cpu | head
```

Identify PID:

```bash
ps -fp <PID>
```

Then inspect:

```text
Application logs
Application metrics
Process behavior
Recent deployments
Dependencies
```

---

# Scenario 4 — High Memory

Check:

```bash
free -h
```

Find memory-consuming processes:

```bash
ps aux --sort=-%mem | head
```

Then investigate the application and JVM/container configuration if applicable.

---

# Scenario 5 — Port Not Listening

Check:

```bash
ss -lntp | grep 8080
```

If nothing is listening:

```bash
systemctl status shopsphere-user
```

Check process:

```bash
ps aux | grep java
```

Check logs:

```bash
journalctl -u shopsphere-user
```

---

# Scenario 6 — DNS Problem

Check:

```bash
nslookup application.example.com
```

or:

```bash
dig application.example.com
```

Then:

```bash
ping application.example.com
```

Also test the application endpoint:

```bash
curl -v https://application.example.com
```

---

# Scenario 7 — Permission Denied

Suppose:

```bash
./deploy.sh
```

returns:

```text
Permission denied
```

Check:

```bash
ls -l deploy.sh
```

If execute permission is missing:

```bash
chmod +x deploy.sh
```

Then:

```bash
./deploy.sh
```

---

# Scenario 8 — Jenkins Cannot Execute Script

Jenkins executes:

```bash
./deploy.sh
```

Error:

```text
Permission denied
```

Check:

```bash
ls -l deploy.sh
```

Fix:

```bash
chmod +x deploy.sh
```

Then validate:

```bash
./deploy.sh
```

In CI/CD, also verify:

```text
Jenkins user
Workspace ownership
File permissions
Git checkout mode
Agent environment
PATH
Required tools
```

---

# Scenario 9 — Nginx Not Starting

Check:

```bash
sudo systemctl status nginx
```

Validate configuration:

```bash
sudo nginx -t
```

Check logs:

```bash
sudo journalctl -u nginx -n 100
```

Check ports:

```bash
sudo ss -lntp
```

Fix the identified issue and then:

```bash
sudo systemctl restart nginx
```

Validate:

```bash
curl -I http://localhost
```

---

# Scenario 10 — Application Works Locally but Not Remotely

Test locally:

```bash
curl http://localhost:8080
```

If successful, check:

```bash
ss -lntp | grep 8080
```

Check listening address.

Then investigate:

```text
Linux firewall
Cloud security group
Network ACL
Load balancer
Routing
DNS
Application bind address
```

For AWS:

```text
EC2
Security Group
NACL
Route Table
Load Balancer
Target Group
```

---

# 31. Practical Labs

Each lab should be performed by students instead of only reading commands.

---

# LAB 01 — Navigation

## Objective

Learn:

```text
pwd
ls
cd
cd ..
cd ~
cd -
```

## Tasks

```bash
pwd
ls
cd /tmp
pwd
cd ..
pwd
cd ~
pwd
cd -
pwd
```

## Expected Learning

Student should understand:

```text
Current directory
Absolute path
Relative path
Parent directory
Home directory
Previous directory
```

---

# LAB 02 — Directory Structure

Create:

```text
devops/
├── linux/
│   ├── commands/
│   ├── scripts/
│   └── logs/
├── projects/
│   ├── application1/
│   └── application2/
└── backup/
```

Commands:

```bash
mkdir -p devops/linux/commands
mkdir -p devops/linux/scripts
mkdir -p devops/linux/logs
mkdir -p devops/projects/application1
mkdir -p devops/projects/application2
mkdir -p devops/backup
```

Validate:

```bash
find devops -type d
```

---

# LAB 03 — File Management

Create:

```bash
touch application.log
touch application.conf
touch deploy.sh
```

Copy:

```bash
cp application.log application-backup.log
```

Rename:

```bash
mv application.conf app.conf
```

Move:

```bash
mv app.conf /tmp/
```

Validate:

```bash
ls -l
ls -l /tmp/app.conf
```

---

# LAB 04 — Permissions

Create:

```bash
touch deploy.sh
```

Check:

```bash
ls -l deploy.sh
```

Add execute:

```bash
chmod +x deploy.sh
```

Check:

```bash
ls -l deploy.sh
```

Create different permissions:

```bash
chmod 644 application.conf
chmod 755 deploy.sh
chmod 600 secret.txt
```

Compare:

```bash
ls -l
```

---

# LAB 05 — Users and Groups

Create:

```bash
sudo adduser devops
sudo groupadd engineers
sudo usermod -aG engineers devops
```

Verify:

```bash
id devops
groups devops
```

Switch:

```bash
su - devops
```

Check:

```bash
whoami
```

---

# LAB 06 — Process Management

Start:

```bash
sleep 500 &
```

Find:

```bash
pgrep sleep
```

Check:

```bash
ps aux | grep sleep
```

Kill:

```bash
kill <PID>
```

Validate:

```bash
pgrep sleep
```

---

# LAB 07 — Nginx Service Management

Install:

```bash
sudo apt update
sudo apt install nginx -y
```

Check:

```bash
sudo systemctl status nginx
```

Start:

```bash
sudo systemctl start nginx
```

Enable:

```bash
sudo systemctl enable nginx
```

Test:

```bash
curl http://localhost
```

Check port:

```bash
ss -lntp | grep :80
```

---

# LAB 08 — Disk Investigation

Check:

```bash
df -h
```

Check:

```bash
du -sh /var/log
```

Find large files:

```bash
find /var/log -type f -size +10M
```

Challenge:

```text
Find the top directories consuming space.
```

---

# LAB 09 — Networking

Check IP:

```bash
ip addr
```

Check route:

```bash
ip route
```

Test connectivity:

```bash
ping 8.8.8.8
```

Test DNS:

```bash
nslookup google.com
```

Test HTTP:

```bash
curl -I https://google.com
```

Check ports:

```bash
ss -lntp
```

---

# LAB 10 — Log Monitoring

Create:

```bash
touch application.log
```

Add logs:

```bash
echo "INFO Application started" >> application.log
echo "INFO User service started" >> application.log
echo "ERROR Database connection failed" >> application.log
```

Search:

```bash
grep ERROR application.log
```

Watch:

```bash
tail -f application.log
```

In another terminal:

```bash
echo "ERROR Payment service unavailable" >> application.log
```

Observe the live output.

---

# LAB 11 — SSH

Generate SSH key:

```bash
ssh-keygen
```

Check:

```bash
ls -la ~/.ssh
```

Connect to a lab server:

```bash
ssh user@server-ip
```

Using key:

```bash
ssh -i devops.pem user@server-ip
```

Check permissions:

```bash
chmod 400 devops.pem
```

---

# LAB 12 — SCP

Create:

```bash
echo "DevOps Lab" > test.txt
```

Copy to remote server:

```bash
scp -i devops.pem test.txt user@server-ip:/tmp/
```

Login:

```bash
ssh -i devops.pem user@server-ip
```

Verify:

```bash
cat /tmp/test.txt
```

---

# LAB 13 — Archive and Backup

Create:

```bash
mkdir application
touch application/app.jar
touch application/application.conf
```

Create archive:

```bash
tar -czvf application-backup.tar.gz application/
```

List:

```bash
tar -tzvf application-backup.tar.gz
```

Extract:

```bash
tar -xzvf application-backup.tar.gz
```

---

# LAB 14 — Bash Script

Create:

```bash
vi server-info.sh
```

Script:

```bash
#!/bin/bash

echo "Hostname:"
hostname

echo "Current User:"
whoami

echo "Current Directory:"
pwd

echo "Disk Usage:"
df -h

echo "Memory:"
free -h

echo "Uptime:"
uptime
```

Make executable:

```bash
chmod +x server-info.sh
```

Run:

```bash
./server-info.sh
```

---

# LAB 15 — Service Health Script

Create:

```bash
vi service-health.sh
```

Example:

```bash
#!/bin/bash

SERVICE="nginx"

if systemctl is-active --quiet "$SERVICE"; then
    echo "$SERVICE is running"
else
    echo "$SERVICE is NOT running"
fi
```

Make executable:

```bash
chmod +x service-health.sh
```

Run:

```bash
./service-health.sh
```

---

# LAB 16 — Disk Health Script

Create:

```bash
vi disk-check.sh
```

Example:

```bash
#!/bin/bash

USAGE=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

echo "Disk Usage: $USAGE%"

if [ "$USAGE" -ge 80 ]; then
    echo "WARNING: Disk usage is high"
else
    echo "Disk usage is normal"
fi
```

Run:

```bash
chmod +x disk-check.sh
./disk-check.sh
```

---

# LAB 17 — Cron Backup

Create:

```bash
vi backup.sh
```

Example:

```bash
#!/bin/bash

DATE=$(date +%Y-%m-%d)

tar -czf "/tmp/application-$DATE.tar.gz" /opt/app 2>/dev/null

echo "Backup completed: $DATE"
```

Make executable:

```bash
chmod +x backup.sh
```

Edit cron:

```bash
crontab -e
```

Add:

```text
0 2 * * * /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
```

---

# LAB 18 — Complete Linux Troubleshooting

Simulate an application:

```bash
python3 -m http.server 8080 &
```

Find process:

```bash
ps aux | grep http.server
```

Check port:

```bash
ss -lntp | grep 8080
```

Test:

```bash
curl http://localhost:8080
```

Stop:

```bash
pkill -f "http.server 8080"
```

Test again:

```bash
curl http://localhost:8080
```

Students must explain:

```text
What changed?
What evidence proves the process stopped?
Why did curl fail?
How would you troubleshoot this in production?
```

---

# 32. Enterprise Troubleshooting Labs

# Enterprise Lab 01 — Application Down

## Ticket

```text
Production application is not responding.

Application:
ShopSphere User Service

Port:
8080
```

Student must investigate:

```bash
uptime
free -h
df -h
ps aux | grep java
systemctl status shopsphere-user
ss -lntp | grep 8080
journalctl -u shopsphere-user -n 100
curl http://localhost:8080
```

Students must produce:

```text
Symptom
Evidence
Root Cause
Fix
Validation
Prevention
```

---

# Enterprise Lab 02 — Disk Full

## Ticket

```text
Application is unable to write logs.
Server disk usage alert is triggered.
```

Commands:

```bash
df -h
du -sh /var/*
du -sh /var/log/*
find /var/log -type f -size +100M
```

Students must identify:

```text
Which filesystem is full?
Which directory is consuming space?
Which files are large?
What caused growth?
What is the safe remediation?
How can log rotation/retention prevent recurrence?
```

---

# Enterprise Lab 03 — High CPU

## Ticket

```text
CPU alert triggered above threshold.
```

Investigate:

```bash
uptime
top
ps aux --sort=-%cpu | head
```

Students must identify the process and gather evidence before making changes.

---

# Enterprise Lab 04 — Service Failure

## Ticket

```text
Nginx is not running after server restart.
```

Commands:

```bash
systemctl status nginx
systemctl is-enabled nginx
nginx -t
journalctl -u nginx -n 100
ss -lntp
```

Students must identify the failure and validate the service after remediation.

---

# Enterprise Lab 05 — Network Issue

## Ticket

```text
Application server cannot reach database server.
```

Investigate:

```bash
ip addr
ip route
ping <database-ip>
nc -vz <database-ip> 5432
curl
```

If `nc` is not installed, use an appropriate available connectivity test.

Students should distinguish:

```text
DNS problem
Routing problem
Firewall problem
Port problem
Application problem
Database problem
```

---

# 33. Linux Interview Questions

## Beginner

### 1. What is Linux?

Linux is an open-source operating system widely used for servers, cloud infrastructure and DevOps environments.

---

### 2. What is the root directory?

```text
/
```

It is the top-level directory of the Linux filesystem.

---

### 3. What does `pwd` do?

Displays the current working directory.

---

### 4. What does `ls -l` show?

It shows detailed file information including:

```text
Permissions
Owner
Group
Size
Modification time
Filename
```

---

### 5. What does `mkdir -p` do?

Creates parent directories automatically when required.

---

### 6. Difference between `cp` and `mv`?

```text
cp → copy
mv → move / rename
```

---

### 7. Difference between `>` and `>>`?

```text
>  → overwrite
>> → append
```

---

# Intermediate

### 8. Explain Linux permissions.

Permissions are assigned to:

```text
Owner
Group
Others
```

Permission types:

```text
Read
Write
Execute
```

---

### 9. What does `chmod 755` mean?

```text
Owner  = rwx
Group  = r-x
Others = r-x
```

---

### 10. How do you find a process?

```bash
ps aux
pgrep java
pidof java
```

---

### 11. How do you terminate a process?

```bash
kill <PID>
```

Forcefully if necessary:

```bash
kill -9 <PID>
```

---

### 12. How do you check disk usage?

```bash
df -h
du -sh
```

---

### 13. How do you check listening ports?

```bash
ss -lntp
```

---

### 14. How do you check a service?

```bash
systemctl status <service>
```

---

### 15. How do you check service logs?

```bash
journalctl -u <service>
```

---

# Advanced DevOps Questions

### 16. Application is down. What will you check?

A structured approach:

```text
Server health
CPU
Memory
Disk
Process
Service
Port
Logs
Network
Application endpoint
Dependencies
```

---

### 17. Server disk is 100% full. How will you troubleshoot?

Start:

```bash
df -h
```

Then:

```bash
du -sh /*
```

Then identify large directories/files:

```bash
find /var -type f -size +500M 2>/dev/null
```

Then investigate application logs, retention, deleted-but-open files, temporary files and other relevant consumers.

---

### 18. Application works on localhost but not remotely. What do you check?

Check:

```text
Application bind address
Listening port
Linux firewall
Cloud Security Group
Network ACL
Route table
Load balancer
DNS
Network path
```

---

### 19. Jenkins says `Permission denied`. What do you check?

```text
File permissions
File ownership
Jenkins user
Workspace ownership
Executable bit
Mount options
SELinux/AppArmor where applicable
```

Commands:

```bash
ls -l
whoami
id
```

---

### 20. How do you find the process using a port?

```bash
ss -lntp
```

Example:

```bash
ss -lntp | grep 8080
```

---

### 21. How do you monitor logs in real time?

```bash
tail -f application.log
```

or:

```bash
journalctl -u myapp -f
```

---

### 22. How do you find large files?

```bash
find /var -type f -size +500M
```

---

### 23. What is SSH?

SSH is a secure protocol for remote access to systems.

---

### 24. Why should private keys not be committed to Git?

Because anyone who obtains the private key may be able to authenticate to systems where that key is trusted.

Use:

```text
Secrets Manager
Vault
Jenkins Credentials
AWS Secrets Manager
Kubernetes Secrets
```

according to the environment and security design.

---

# 34. Linux Command Cheat Sheet

| Requirement            | Command             |
| ---------------------- | ------------------- |
| Current directory      | `pwd`               |
| List files             | `ls`                |
| Long listing           | `ls -l`             |
| Hidden files           | `ls -a`             |
| Human-readable listing | `ls -lh`            |
| Detailed + hidden      | `ls -la`            |
| Change directory       | `cd`                |
| Parent directory       | `cd ..`             |
| Home directory         | `cd ~`              |
| Previous directory     | `cd -`              |
| Create directory       | `mkdir`             |
| Nested directories     | `mkdir -p`          |
| Create file            | `touch`             |
| Copy                   | `cp`                |
| Copy directory         | `cp -r`             |
| Move / Rename          | `mv`                |
| Delete file            | `rm`                |
| Delete directory       | `rm -r`             |
| View file              | `cat`               |
| Large file             | `less`              |
| First lines            | `head`              |
| Last lines             | `tail`              |
| Follow log             | `tail -f`           |
| Search files           | `find`              |
| Search text            | `grep`              |
| File metadata          | `stat`              |
| File type              | `file`              |
| Change permissions     | `chmod`             |
| Change owner           | `chown`             |
| Change group           | `chgrp`             |
| Current user           | `whoami`            |
| User information       | `id`                |
| Groups                 | `groups`            |
| Processes              | `ps`                |
| Process monitor        | `top`               |
| Find PID               | `pgrep`             |
| Kill process           | `kill`              |
| Service status         | `systemctl status`  |
| Start service          | `systemctl start`   |
| Stop service           | `systemctl stop`    |
| Restart service        | `systemctl restart` |
| Service logs           | `journalctl`        |
| Install Ubuntu package | `apt install`       |
| Install RHEL package   | `dnf install`       |
| Disk filesystem usage  | `df -h`             |
| Directory usage        | `du -sh`            |
| Block devices          | `lsblk`             |
| IP address             | `ip addr`           |
| Route                  | `ip route`          |
| Connectivity           | `ping`              |
| HTTP testing           | `curl`              |
| Download               | `wget`              |
| Listening ports        | `ss -lntp`          |
| DNS                    | `dig`               |
| DNS lookup             | `nslookup`          |
| Hostname               | `hostname`          |
| Text columns           | `awk`               |
| Text replacement       | `sed`               |
| Extract fields         | `cut`               |
| Sort                   | `sort`              |
| Remove duplicates      | `uniq`              |
| Count                  | `wc`                |
| Environment            | `env`               |
| Set variable           | `export`            |
| Archive                | `tar`               |
| Compress               | `gzip`              |
| SSH                    | `ssh`               |
| Copy remotely          | `scp`               |
| Scheduled tasks        | `crontab`           |

---

# 35. Student Final Checklist

Before moving to Docker and Kubernetes, students should be able to confidently perform:

## Linux Basics

* [ ] Understand Linux
* [ ] Understand Linux filesystem
* [ ] Understand absolute path
* [ ] Understand relative path
* [ ] Use `pwd`
* [ ] Use `ls`
* [ ] Use `cd`

## Files

* [ ] Create directories
* [ ] Create nested directories
* [ ] Create files
* [ ] Copy files
* [ ] Move files
* [ ] Rename files
* [ ] Delete files
* [ ] Read files
* [ ] Search files
* [ ] Search text

## Permissions

* [ ] Understand owner
* [ ] Understand group
* [ ] Understand others
* [ ] Understand read/write/execute
* [ ] Understand numeric permissions
* [ ] Use `chmod`
* [ ] Use `chown`

## Users

* [ ] Create users
* [ ] Create groups
* [ ] Add users to groups
* [ ] Understand sudo
* [ ] Understand UID/GID

## Processes

* [ ] Understand process
* [ ] Use `ps`
* [ ] Use `top`
* [ ] Find PID
* [ ] Kill process
* [ ] Understand background processes

## Services

* [ ] Understand systemd
* [ ] Start service
* [ ] Stop service
* [ ] Restart service
* [ ] Enable service
* [ ] Check service status
* [ ] Read service logs

## Packages

* [ ] Install packages
* [ ] Remove packages
* [ ] Update packages
* [ ] Understand apt
* [ ] Understand dnf

## Storage

* [ ] Check disk usage
* [ ] Check directory size
* [ ] Find large files
* [ ] Understand mount
* [ ] Understand `/etc/fstab`
* [ ] Understand block devices

## Networking

* [ ] Check IP
* [ ] Check route
* [ ] Test connectivity
* [ ] Test HTTP
* [ ] Check ports
* [ ] Troubleshoot DNS
* [ ] Understand `/etc/hosts`

## Logs

* [ ] Understand `/var/log`
* [ ] Use `tail`
* [ ] Use `grep`
* [ ] Use `journalctl`
* [ ] Follow logs
* [ ] Search errors

## SSH

* [ ] Understand SSH
* [ ] Generate SSH key
* [ ] Understand public/private keys
* [ ] Connect to server
* [ ] Use SCP
* [ ] Understand `authorized_keys`

## Shell

* [ ] Understand Bash
* [ ] Variables
* [ ] Conditions
* [ ] Loops
* [ ] Functions
* [ ] Arguments
* [ ] Exit codes
* [ ] Environment variables

## Automation

* [ ] Write Bash scripts
* [ ] Create cron jobs
* [ ] Automate backups
* [ ] Create health-check scripts

## Troubleshooting

* [ ] CPU troubleshooting
* [ ] Memory troubleshooting
* [ ] Disk troubleshooting
* [ ] Process troubleshooting
* [ ] Service troubleshooting
* [ ] Port troubleshooting
* [ ] Network troubleshooting
* [ ] Log troubleshooting
* [ ] Root-cause analysis
* [ ] Validation after remediation

---

# 36. DevOps Learning Roadmap

Linux is the foundation.

```text
                    LINUX
                      |
          +-----------+-----------+
          |           |           |
        Files      Processes   Network
          |           |           |
      Permissions   Services     DNS
          |           |           |
          +-----------+-----------+
                      |
                      v
               SHELL SCRIPTING
                      |
                      v
                    GIT
                      |
                      v
                   MAVEN
                      |
                      v
                  JENKINS
                      |
                      v
                   DOCKER
                      |
                      v
                 KUBERNETES
                      |
                      v
                    HELM
                      |
                      v
                  TERRAFORM
                      |
                      v
                    AWS
                      |
                      v
                   GITOPS
                      |
                      v
             MONITORING / LOGGING
```

---

# 🏢 Enterprise DevOps Mindset

Learning Linux is not about memorizing 100 commands.

The real objective is to understand:

```text
What is happening?
       |
       v
Where is it happening?
       |
       v
Which component is responsible?
       |
       v
What evidence do I have?
       |
       v
What is the root cause?
       |
       v
What is the safest fix?
       |
       v
How do I validate the fix?
       |
       v
How do I prevent recurrence?
```

For every production incident, think:

```text
SYMPTOM
   ↓
EVIDENCE
   ↓
ANALYSIS
   ↓
ROOT CAUSE
   ↓
REMEDIATION
   ↓
VALIDATION
   ↓
MONITORING
   ↓
RCA / DOCUMENTATION
```

---

# 🎯 Final Goal for Students

After completing this Linux course, a student should be able to log into a Linux server and confidently answer:

```text
Where am I?
        ↓
What files are present?
        ↓
Who owns them?
        ↓
What permissions do they have?
        ↓
What processes are running?
        ↓
What services are running?
        ↓
How much CPU is being used?
        ↓
How much memory is available?
        ↓
How much disk space is available?
        ↓
Which ports are listening?
        ↓
Is networking working?
        ↓
Is DNS working?
        ↓
Where are the logs?
        ↓
How do I connect remotely?
        ↓
How do I automate a task?
        ↓
How do I troubleshoot a production issue?
```

---

# 🚀 Linux → DevOps Transition

Once students are comfortable with this README, the next learning sequence should be:

```text
Linux
  ↓
Git
  ↓
Maven
  ↓
Docker
  ↓
Jenkins
  ↓
AWS
  ↓
Terraform
  ↓
Kubernetes
  ↓
Helm
  ↓
GitOps
  ↓
Monitoring
  ↓
Logging
  ↓
Production Troubleshooting
```

> **Linux is not just another DevOps tool. Linux is the foundation on which a large part of the DevOps ecosystem runs.**
