# Linux Enterprise Lab

## Enterprise-Level Linux Administration, DevOps & Production Troubleshooting

This repository is a **hands-on Linux Enterprise Lab** designed to build real-world Linux administration, DevOps troubleshooting, production support, SRE and interview skills.

The goal is **not** to memorize Linux commands.

The goal is to understand:

> **What is happening inside a Linux server, why it is happening, how to troubleshoot it, how to fix it safely, and how to explain the incident in a real enterprise interview.**

---

# 1. Business Requirement

Modern DevOps applications run on Linux-based infrastructure.

A DevOps engineer may work with:

* AWS EC2
* Kubernetes nodes
* Jenkins servers
* Docker hosts
* Application servers
* Database servers
* Web servers
* Monitoring servers
* Bastion hosts
* CI/CD infrastructure

When an application fails, the DevOps engineer often needs Linux knowledge to identify the root cause.

Typical production incidents include:

```text
Application is DOWN
Server disk is FULL
CPU is HIGH
Memory is EXHAUSTED
Service is NOT STARTING
Port is ALREADY IN USE
Permission DENIED
SSH is NOT WORKING
DNS is NOT RESOLVING
Network connection is FAILED
Log files are consuming disk
Process is consuming CPU
Application was killed by OOM
Mount point is unavailable
Cron job did not execute
```

Therefore, this lab will simulate these situations in a controlled environment.

---

# 2. Lab Objective

By completing this lab, we should be able to:

* Understand Linux architecture
* Navigate Linux filesystems confidently
* Manage files and directories
* Understand users and groups
* Configure permissions
* Work with ACLs
* Manage processes
* Manage systemd services
* Troubleshoot failed services
* Understand Linux networking
* Troubleshoot connectivity
* Configure and troubleshoot SSH
* Manage packages
* Analyze logs
* Manage disks and filesystems
* Troubleshoot disk issues
* Troubleshoot CPU and memory issues
* Understand Linux performance
* Automate tasks with Bash
* Schedule jobs with cron
* Understand Linux security
* Configure web servers
* Troubleshoot production-like incidents
* Perform Root Cause Analysis
* Document incidents professionally
* Explain Linux concepts at senior DevOps interview level

---

# 3. Learning Philosophy

Every major topic follows this pattern:

```text
Concept
   ↓
Why do we need it?
   ↓
Enterprise use case
   ↓
Hands-on implementation
   ↓
Validation
   ↓
Intentional failure
   ↓
Troubleshooting
   ↓
Root Cause Analysis
   ↓
Fix
   ↓
Re-validation
   ↓
Interview Explanation
```

We will learn Linux by **doing**, not just reading.

---

# 4. Enterprise Learning Architecture

```text
                    Linux Enterprise Lab
                            |
        +-------------------+-------------------+
        |                   |                   |
   Administration       Troubleshooting      Automation
        |                   |                   |
   Users/Groups          CPU/Memory          Bash
   Permissions           Disk               Cron
   Services              Network             Scripts
   Storage               Logs
   Packages              Processes
        |                   |
        +---------+---------+
                  |
             Production
              Incidents
                  |
                  ↓
             RCA / Fix
                  |
                  ↓
          Interview Readiness
```

---

# 5. Repository Structure

The complete lab will be organized into the following folders:

```text
linux-enterprise-lab/
│
├── README.md
│
├── 01-linux-fundamentals/
│   └── README.md
│
├── 02-filesystem/
│   └── README.md
│
├── 03-users-and-groups/
│   └── README.md
│
├── 04-permissions-and-acl/
│   └── README.md
│
├── 05-process-management/
│   └── README.md
│
├── 06-systemd-and-services/
│   └── README.md
│
├── 07-package-management/
│   └── README.md
│
├── 08-linux-networking/
│   └── README.md
│
├── 09-ssh/
│   └── README.md
│
├── 10-logs-and-journald/
│   └── README.md
│
├── 11-storage-and-filesystems/
│   └── README.md
│
├── 12-cpu-memory-and-load/
│   └── README.md
│
├── 13-linux-performance/
│   └── README.md
│
├── 14-bash-scripting/
│   └── README.md
│
├── 15-cron-and-automation/
│   └── README.md
│
├── 16-linux-security/
│   └── README.md
│
├── 17-web-server/
│   └── README.md
│
├── 18-production-troubleshooting/
│   └── README.md
│
├── 19-incident-response-and-rca/
│   └── README.md
│
└── 20-linux-interview-labs/
    └── README.md
```

---

# 6. Module 01 — Linux Fundamentals

Directory:

```text
01-linux-fundamentals/
└── README.md
```

Topics:

* What is Linux?
* Linux kernel
* Linux distributions
* Ubuntu
* Shell
* Bash
* Terminal
* Command structure
* Absolute path
* Relative path
* Environment variables
* `$PATH`
* `HOME`
* `PWD`
* `USER`
* `SHELL`
* `whoami`
* `hostname`
* `uname`
* `date`
* `uptime`
* `history`
* `man`
* command discovery

Hands-on:

```bash
pwd
ls
cd
whoami
hostname
uname -a
uptime
history
which
whereis
man
```

Enterprise scenario:

> You have logged into an unfamiliar production server. Identify the operating system, hostname, current user, uptime and shell before performing any changes.

---

# 7. Module 02 — Linux Filesystem

Directory:

```text
02-filesystem/
└── README.md
```

Topics:

* `/`
* `/etc`
* `/var`
* `/home`
* `/tmp`
* `/opt`
* `/usr`
* `/bin`
* `/sbin`
* `/dev`
* `/proc`
* `/sys`
* `/run`
* `/mnt`
* `/media`

Commands:

```bash
ls
cd
pwd
mkdir
touch
cp
mv
rm
find
locate
tree
file
stat
du
df
```

Enterprise scenario:

> An application is writing files somewhere under `/var`. Find where the files are being created, determine their size and identify what is consuming disk space.

---

# 8. Module 03 — Users and Groups

Directory:

```text
03-users-and-groups/
└── README.md
```

Topics:

* Users
* Groups
* `/etc/passwd`
* `/etc/shadow`
* `/etc/group`
* Primary group
* Supplementary groups
* Service accounts
* `sudo`
* User lifecycle

Commands:

```bash
useradd
usermod
userdel
passwd
groupadd
groupmod
groupdel
id
groups
who
w
last
```

Enterprise scenario:

> A new application team needs a service account with access to a specific application directory without giving unnecessary privileges.

---

# 9. Module 04 — Permissions and ACL

Directory:

```text
04-permissions-and-acl/
└── README.md
```

Topics:

* Read
* Write
* Execute
* Owner
* Group
* Others
* Numeric permissions
* Symbolic permissions
* `chmod`
* `chown`
* `chgrp`
* `umask`
* Special permissions
* SUID
* SGID
* Sticky bit
* ACL
* `getfacl`
* `setfacl`

Enterprise scenario:

> Application deployment is failing with `Permission denied`. Diagnose ownership and permissions without blindly using `chmod 777`.

Important principle:

```text
Never use chmod 777 as the first troubleshooting solution.
```

---

# 10. Module 05 — Process Management

Directory:

```text
05-process-management/
└── README.md
```

Topics:

* Process
* PID
* PPID
* Foreground process
* Background process
* Signals
* Process states
* Zombie process
* Orphan process
* CPU-consuming process
* Memory-consuming process

Commands:

```bash
ps
top
htop
pgrep
pkill
kill
killall
jobs
bg
fg
nohup
nice
renice
```

Enterprise scenarios:

```text
Application CPU = 100%
Application process is stuck
Zombie processes are increasing
Process needs graceful shutdown
Process needs emergency termination
```

---

# 11. Module 06 — systemd and Services

Directory:

```text
06-systemd-and-services/
└── README.md
```

Topics:

* systemd
* systemctl
* service lifecycle
* Unit files
* Targets
* Dependencies
* Startup
* Restart policies
* Enable vs start
* Service failure
* Service logs

Commands:

```bash
systemctl status
systemctl start
systemctl stop
systemctl restart
systemctl enable
systemctl disable
systemctl is-active
systemctl is-enabled
journalctl
```

Enterprise scenario:

> Nginx is down after a server reboot. Determine why it did not start automatically and fix the service configuration.

---

# 12. Module 07 — Package Management

Directory:

```text
07-package-management/
└── README.md
```

Topics:

* APT
* Packages
* Repositories
* Package installation
* Package removal
* Package upgrades
* Package information
* Dependency management

Commands:

```bash
apt update
apt install
apt remove
apt purge
apt upgrade
apt search
apt show
dpkg
```

Enterprise scenario:

> A security patch is required on an application server. Determine the installed package version and upgrade it safely.

---

# 13. Module 08 — Linux Networking

Directory:

```text
08-linux-networking/
└── README.md
```

Topics:

* IP address
* Interface
* MAC address
* Routing
* Default gateway
* DNS
* TCP
* UDP
* Ports
* Sockets
* Loopback
* Network namespaces
* Connectivity troubleshooting

Commands:

```bash
ip addr
ip link
ip route
ss
ping
curl
wget
dig
nslookup
traceroute
hostname
```

Enterprise troubleshooting flow:

```text
Application
    ↓
Process
    ↓
Port
    ↓
Socket
    ↓
Interface
    ↓
Route
    ↓
Gateway
    ↓
DNS
    ↓
Remote Server
```

---

# 14. Module 09 — SSH

Directory:

```text
09-ssh/
└── README.md
```

Topics:

* SSH architecture
* SSH client
* SSH server
* Keys
* Public/private key
* `authorized_keys`
* `known_hosts`
* SSH configuration
* Password authentication
* Key authentication
* SSH permissions
* SSH troubleshooting

Commands:

```bash
ssh
scp
sftp
ssh-keygen
ssh-copy-id
sshd
systemctl status ssh
```

Enterprise scenario:

> A DevOps engineer cannot SSH into an EC2 server. Troubleshoot connectivity, SSH service, port, user, key and permissions.

---

# 15. Module 10 — Logs and Journald

Directory:

```text
10-logs-and-journald/
└── README.md
```

Topics:

* `/var/log`
* system logs
* application logs
* authentication logs
* journal
* journalctl
* log rotation
* log analysis

Commands:

```bash
journalctl
journalctl -u
journalctl -f
journalctl --since
tail
head
less
grep
awk
sed
cut
sort
uniq
```

Enterprise scenario:

> A production service failed at 02:15 AM. Identify what happened using system and application logs.

---

# 16. Module 11 — Storage and Filesystems

Directory:

```text
11-storage-and-filesystems/
└── README.md
```

Topics:

* Disk
* Partition
* Filesystem
* Mount
* `/etc/fstab`
* LVM
* Logical volume
* Volume group
* Physical volume
* Inodes
* Disk usage
* Mount points

Commands:

```bash
lsblk
blkid
df -h
df -i
du -sh
mount
umount
findmnt
fdisk
parted
```

Enterprise incidents:

```text
Disk 100% full
Inodes 100% full
Filesystem mounted read-only
Incorrect /etc/fstab
Application cannot write files
```

---

# 17. Module 12 — CPU, Memory and Load

Directory:

```text
12-cpu-memory-and-load/
└── README.md
```

Topics:

* CPU utilization
* Load average
* Memory
* Swap
* Cache
* Buffers
* Available memory
* OOM Killer
* Process memory

Commands:

```bash
top
free -h
uptime
vmstat
ps
dmesg
```

Enterprise scenarios:

```text
CPU = 95%
Memory = 98%
Swap usage increasing
Application killed by OOM
Load average continuously increasing
```

---

# 18. Module 13 — Linux Performance

Directory:

```text
13-linux-performance/
└── README.md
```

Topics:

* CPU bottleneck
* Memory bottleneck
* Disk I/O
* Network bottleneck
* Load average
* Context switching
* I/O wait
* Process analysis
* Performance baseline

Troubleshooting model:

```text
CPU
 │
 ├── User
 ├── System
 ├── Idle
 └── I/O Wait

Memory
 │
 ├── Used
 ├── Available
 ├── Cache
 └── Swap

Disk
 │
 ├── Capacity
 ├── Inodes
 └── I/O

Network
 │
 ├── Interface
 ├── Packets
 ├── Errors
 └── Connections
```

---

# 19. Module 14 — Bash Scripting

Directory:

```text
14-bash-scripting/
└── README.md
```

Topics:

* Shell scripts
* Variables
* Arguments
* Exit codes
* Conditions
* Loops
* Functions
* Arrays
* Command substitution
* Input/output
* Redirection
* Pipes
* Error handling
* Logging
* Defensive scripting

Example enterprise automation:

```text
Check Disk
    ↓
If usage > threshold
    ↓
Generate alert
    ↓
Write log
    ↓
Return non-zero exit code
```

Scripts will gradually become production-oriented.

---

# 20. Module 15 — Cron and Automation

Directory:

```text
15-cron-and-automation/
└── README.md
```

Topics:

* cron
* crontab
* scheduled jobs
* environment differences
* logging
* job failures
* `at`
* system timers

Enterprise scenario:

> A daily backup script was scheduled but did not run. Determine whether cron executed it, whether the script failed and where the output went.

---

# 21. Module 16 — Linux Security

Directory:

```text
16-linux-security/
└── README.md
```

Topics:

* Least privilege
* sudo
* SSH hardening
* File permissions
* Service accounts
* Password policies
* File ownership
* Security logs
* Firewall concepts
* UFW
* Security auditing

Security principle:

```text
Give users and services only the permissions they actually need.
```

---

# 22. Module 17 — Web Server

Directory:

```text
17-web-server/
└── README.md
```

Topics:

* Nginx
* HTTP
* HTTPS concepts
* Ports
* Virtual hosts
* Configuration
* Logs
* Reverse proxy
* Service management

Enterprise scenario:

```text
Client
  ↓
Nginx
  ↓
Application
  ↓
Database
```

Incident:

> Nginx returns `502 Bad Gateway`. Determine whether the issue is Nginx, the upstream application, port configuration or network connectivity.

---

# 23. Module 18 — Production Troubleshooting

Directory:

```text
18-production-troubleshooting/
└── README.md
```

This module will combine everything learned so far.

Major incidents:

### Incident 01 — Service Down

```text
Service unavailable
       ↓
systemctl status
       ↓
journalctl
       ↓
process
       ↓
port
       ↓
configuration
       ↓
dependency
       ↓
RCA
```

### Incident 02 — Disk Full

```text
df -h
   ↓
df -i
   ↓
du
   ↓
find
   ↓
large files
   ↓
deleted-but-open files
   ↓
log rotation
   ↓
Fix
```

### Incident 03 — High CPU

```text
uptime
   ↓
top
   ↓
ps
   ↓
identify PID
   ↓
inspect process
   ↓
logs
   ↓
root cause
   ↓
fix
```

### Incident 04 — High Memory

```text
free -h
   ↓
top
   ↓
ps
   ↓
memory-consuming process
   ↓
OOM logs
   ↓
application analysis
   ↓
fix
```

### Incident 05 — Port Conflict

```text
Application failed
       ↓
ss -lntp
       ↓
Identify PID
       ↓
Identify process
       ↓
Check service
       ↓
Configuration
       ↓
Fix port/service
```

---

# 24. Module 19 — Incident Response and RCA

Directory:

```text
19-incident-response-and-rca/
└── README.md
```

We will practice professional incident handling.

Standard process:

```text
Detect
  ↓
Understand Impact
  ↓
Collect Evidence
  ↓
Identify Root Cause
  ↓
Mitigate
  ↓
Fix
  ↓
Validate
  ↓
Monitor
  ↓
Document RCA
  ↓
Prevent Recurrence
```

Each incident will document:

```text
Incident ID
Date
Environment
Severity
Impact
Symptoms
Detection
Timeline
Commands Used
Evidence
Root Cause
Immediate Fix
Permanent Fix
Validation
Rollback
Preventive Actions
Lessons Learned
```

---

# 25. Module 20 — Linux Interview Labs

Directory:

```text
20-linux-interview-labs/
└── README.md
```

This section will prepare for senior DevOps/Linux interviews.

Topics will include:

* Linux architecture
* Process troubleshooting
* CPU troubleshooting
* Memory troubleshooting
* Disk troubleshooting
* Networking troubleshooting
* Permission troubleshooting
* SSH troubleshooting
* systemd
* Logs
* Bash
* Production incidents
* RCA questions
* Scenario-based questions

Example:

> "A production server has 100% CPU. What will you check?"

Expected thinking:

```text
Check load
    ↓
Identify CPU-consuming process
    ↓
Identify application/service
    ↓
Check logs
    ↓
Check recent deployment/configuration
    ↓
Determine root cause
    ↓
Mitigate
    ↓
Validate
    ↓
Prevent recurrence
```

---

# 26. Enterprise Incident Lab Method

We will intentionally create failures.

For example:

```text
Healthy Environment
       ↓
Create Failure
       ↓
Observe Symptoms
       ↓
Do NOT Guess
       ↓
Collect Evidence
       ↓
Analyze
       ↓
Find Root Cause
       ↓
Fix
       ↓
Validate
       ↓
Document RCA
```

This is one of the most important parts of the entire lab.

---

# 27. Troubleshooting Golden Rule

Never jump directly to a fix.

Use:

```text
SYMPTOM
   ↓
EVIDENCE
   ↓
ANALYSIS
   ↓
ROOT CAUSE
   ↓
FIX
   ↓
VALIDATION
```

Example:

Wrong approach:

```bash
chmod 777 application-directory
```

Better approach:

```text
Permission denied
      ↓
Who is running the process?
      ↓
What user owns the file?
      ↓
What group owns the file?
      ↓
What permissions exist?
      ↓
What directory permissions exist?
      ↓
Is ACL configured?
      ↓
Determine exact problem
      ↓
Apply least-privilege fix
```

---

# 28. Enterprise Documentation Standard

Every module README should contain:

```text
1. Business Requirement
2. What is it?
3. Why do we need it?
4. Where is it used?
5. Enterprise Real-Time Scenario
6. Architecture / Flow
7. Concepts
8. Commands
9. Command Explanation
10. Hands-on Lab
11. Expected Output
12. Validation
13. Intentional Failure
14. Troubleshooting
15. RCA
16. Fix
17. Rollback
18. Best Practices
19. Security Considerations
20. Production Considerations
21. Interview Questions
22. Scenario-Based Questions
23. Exercises
24. Review Checklist
```

---

# 29. Enterprise Troubleshooting Framework

For almost every Linux incident we will use:

```text
1. What is the symptom?
2. What changed?
3. Is the server reachable?
4. Is the service running?
5. Is the process running?
6. Is the port listening?
7. Is the network working?
8. Is DNS working?
9. Is CPU healthy?
10. Is memory healthy?
11. Is disk healthy?
12. Are permissions correct?
13. What do the logs say?
14. What configuration changed?
15. What is the root cause?
16. What is the safest fix?
17. How do we validate?
18. How do we prevent recurrence?
```

---

# 30. Real-Time Enterprise Environment

During later modules we will simulate a small enterprise environment:

```text
                    Client
                      |
                      v
                   Nginx
                      |
                      v
              Application Service
                      |
          +-----------+-----------+
          |                       |
          v                       v
       Logs                    Database
          |
          v
       Storage
```

Supporting Linux components:

```text
Users
Groups
Permissions
systemd
Processes
Networking
SSH
Logs
Storage
Monitoring
Automation
Security
```

---

# 31. Production-Like Practice

We will practice commands in a safe lab environment first.

Then we will simulate production situations.

Examples:

```text
Scenario A:
Application is not starting.

Scenario B:
Server disk is full.

Scenario C:
CPU suddenly increased.

Scenario D:
Memory is exhausted.

Scenario E:
SSH login failed.

Scenario F:
Port 8080 is already occupied.

Scenario G:
Application returns 502.

Scenario H:
User receives Permission denied.

Scenario I:
Cron job is not running.

Scenario J:
Filesystem cannot be mounted.

Scenario K:
DNS resolution is failing.

Scenario L:
Application process keeps restarting.
```

---

# 32. Skills We Should Have After Completing the Lab

At the end of this lab, we should be comfortable answering:

### Linux

```text
How does Linux boot?
What is the Linux filesystem?
What is a process?
What is PID?
What is systemd?
What is a service?
```

### Permissions

```text
What is chmod?
What is chown?
What is umask?
What is ACL?
What is SUID?
What is SGID?
```

### Processes

```text
How do you find a process?
How do you kill a process?
How do you find a CPU-consuming process?
What is a zombie process?
```

### Storage

```text
How do you check disk usage?
How do you check inode usage?
How do you find large files?
What happens when /var becomes full?
```

### Memory

```text
How do you check memory?
What is swap?
What is OOM?
How do you identify memory-consuming processes?
```

### Networking

```text
How do you check an IP?
How do you check routing?
How do you check listening ports?
How do you troubleshoot connectivity?
How do you troubleshoot DNS?
```

### Services

```text
How do you troubleshoot a failed systemd service?
Where do you check service logs?
What is the difference between start and enable?
```

### SSH

```text
How does SSH key authentication work?
Where is authorized_keys?
How do you troubleshoot SSH?
```

### Automation

```text
How do you write a Bash script?
How do you handle errors?
How do you schedule a script?
```

---

# 33. Enterprise Interview Level

The objective is to move from:

```text
Beginner
   ↓
Linux User
   ↓
Linux Administrator
   ↓
DevOps Engineer
   ↓
Production Troubleshooter
   ↓
Senior DevOps Engineer
```

Interview answers should focus on **reasoning**, not command memorization.

Instead of:

> "I use `top` for CPU."

We should be able to explain:

> "First I confirm whether the issue is system-wide by checking load and CPU utilization. Then I identify the process consuming CPU using tools such as `top` or `ps`. After identifying the process, I correlate it with the service, recent changes and application logs. I avoid immediately killing the process because that may only remove the symptom. I first determine the root cause, apply the safest mitigation and then validate the system."

That is the level we are targeting.

---

# 34. Lab Progress Tracking

We will maintain progress through the modules:

```text
[ ] 01 Linux Fundamentals
[ ] 02 Filesystem
[ ] 03 Users and Groups
[ ] 04 Permissions and ACL
[ ] 05 Process Management
[ ] 06 systemd and Services
[ ] 07 Package Management
[ ] 08 Linux Networking
[ ] 09 SSH
[ ] 10 Logs and Journald
[ ] 11 Storage and Filesystems
[ ] 12 CPU Memory and Load
[ ] 13 Linux Performance
[ ] 14 Bash Scripting
[ ] 15 Cron and Automation
[ ] 16 Linux Security
[ ] 17 Web Server
[ ] 18 Production Troubleshooting
[ ] 19 Incident Response and RCA
[ ] 20 Linux Interview Labs
```

The checklist will be updated as each module is completed.

---

# 35. Final Enterprise Workflow

The final goal is to connect all Linux skills together:

```text
                  Linux Server
                       |
        +--------------+--------------+
        |              |              |
      Users         Processes      Network
        |              |              |
   Permissions       Services        SSH
        |              |              |
        +--------------+--------------+
                       |
                    Storage
                       |
                    Logging
                       |
                  Monitoring
                       |
                  Automation
                       |
                 Troubleshooting
                       |
                      RCA
                       |
                 Production Fix
                       |
                Prevent Recurrence
```

---

# 36. Golden Enterprise Mindset

Throughout this lab:

### Don't memorize.

Understand.

### Don't guess.

Collect evidence.

### Don't immediately fix.

Find the root cause.

### Don't use excessive privileges.

Follow least privilege.

### Don't delete production data blindly.

Understand impact first.

### Don't say "it works on my machine."

Investigate the environment.

### Don't stop after the fix.

Validate the system.

### Don't close the incident without documentation.

Create an RCA and preventive action.

---

# 37. Final Goal

After completing this Linux Enterprise Lab, the target skill is:

```text
Given a Linux production incident
            ↓
Understand the symptom
            ↓
Collect evidence
            ↓
Use Linux tools
            ↓
Analyze the system
            ↓
Identify root cause
            ↓
Apply safe remediation
            ↓
Validate service health
            ↓
Document RCA
            ↓
Explain the incident professionally
```

This lab will become our **Linux foundation for the broader DevOps learning path**.

```text
Git
 ↓
Linux
 ↓
Python
 ↓
Docker
 ↓
Kubernetes
 ↓
Helm
 ↓
Terraform
 ↓
Jenkins
 ↓
GitOps
 ↓
Monitoring
```

Linux will therefore be treated as a **core production troubleshooting skill**, not just a collection of commands.

---

# 38. Repository Location

Local repository:

```text
~/PROJECT/02-Linux/linux-enterprise-lab
```

Current structure:

```text
linux-enterprise-lab/
└── README.md
```

We will create the remaining module directories progressively as we start each section.

---

# 39. Starting Point

The first hands-on module will be:

```text
01-linux-fundamentals/
└── README.md
```

We will begin with:

```text
Linux server orientation
        ↓
Filesystem
        ↓
Shell
        ↓
Environment
        ↓
Command execution
        ↓
Paths
        ↓
Basic administration
        ↓
Enterprise scenario
```

Then we will progressively move toward production troubleshooting and incident response.

---

# Linux Enterprise Lab Status

**Repository:** `linux-enterprise-lab`

**Location:**

```text
~/PROJECT/02-Linux/linux-enterprise-lab
```

**Current Phase:**

```text
Phase 0 — Repository Setup
```

**Next Phase:**

```text
Phase 1 — Linux Fundamentals
```

**Target:**

```text
Enterprise Linux Administration
+
DevOps Troubleshooting
+
Production Incident Handling
+
RCA
+
Senior-Level Interview Preparation
```

---

## Core Principle

> **Learn the command → understand what it does → use it in a real scenario → break the environment intentionally → troubleshoot it → find the root cause → fix it → validate it → explain it in an interview.**

