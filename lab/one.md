Linux for DevOps Students — Complete Practical Training README
> **Audience:** Beginners learning Linux for DevOps  
> **Teaching style:** Simple English + real-time office scenarios  
> **Total topics:** 6  
> **Total labs:** 30 (5 labs per topic)  
> **Recommended OS:** Ubuntu/Debian Linux. Package-management notes also include RHEL/Amazon Linux equivalents.
---
1. Course Objectives
By the end of this module, students should be able to:
Navigate the Linux filesystem.
Create, copy, move, rename, and delete files and directories.
Understand Linux users, groups, ownership, and permissions.
Create users and safely provide access.
Inspect and manage processes and services.
Install, update, and remove software packages.
Check disk usage and identify storage problems.
Troubleshoot basic network connectivity.
Explain why each command is used in a real DevOps environment.
---
2. Lab Safety Rules
Practice first inside a test directory such as `~/linux-training`.
Never run destructive commands on production systems without approval.
Always verify the current directory before using `rm`, `mv`, `chown`, or `chmod`.
Do not execute commands copied from the internet without understanding them.
Use `sudo` only when administrative privileges are required.
Avoid `rm -rf` during beginner practice unless the target path has been checked carefully.
Never expose private keys, passwords, tokens, or secrets in screenshots or Git repositories.
Create the practice directory:
```bash
mkdir -p ~/linux-training
cd ~/linux-training
pwd
```
---
Topic 01 — Linux File System
1.1 Why this topic matters in DevOps
DevOps engineers work with:
Application source code
Configuration files
Log files
Deployment packages
Dockerfiles
Jenkins workspaces
Terraform files
Kubernetes manifests
Backup directories
A DevOps engineer must know where files are located and how to manage them safely.
1.2 Important Linux directories
Directory	Purpose	Real-time example
`/`	Root of the filesystem	Starting point of all paths
`/home`	Normal users' home directories	`/home/devopsuser`
`/root`	Root user's home directory	Root administration files
`/etc`	System and application configuration	NGINX configuration
`/var/log`	Log files	SSH, system, and application logs
`/tmp`	Temporary files	Temporary build files
`/opt`	Optional third-party software	Custom application installation
`/usr/bin`	User commands and binaries	`ls`, `cp`, `grep`
`/var/lib`	Persistent application state	Package or service data
`/mnt`	Temporary mount location	Mounted storage
1.3 Command reference
`pwd` — Print Working Directory
Shows the directory where you are currently working.
```bash
pwd
```
Why? Before modifying files, confirm your current location.
`ls` — List directory contents
```bash
ls
ls -l
ls -a
ls -lh
ls -la
ls -lt
ls -lS
```
Command	Meaning
`ls`	List visible files
`ls -l`	Long listing with permissions, owner, size, and time
`ls -a`	Include hidden files
`ls -h`	Human-readable sizes, normally combined with `-l`
`ls -t`	Sort by modification time
`ls -S`	Sort by file size
`ls -la`	Long listing including hidden files
Example:
```text
-rw-r--r-- 1 ubuntu ubuntu 1200 Sep 24 10:00 app.log
```
The first field represents permissions. The owner and group appear after the link count. The size is shown in bytes unless human-readable output is requested.
`cd` — Change Directory
```bash
cd /var/log
cd ..
cd ~
cd -
```
`cd ..` → Move to the parent directory.
`cd ~` → Go to the current user's home directory.
`cd -` → Return to the previous directory.
`mkdir` — Make Directory
```bash
mkdir project
mkdir -p project/src/main
```
`mkdir -p` creates missing parent directories and does not fail if the target directory already exists.
`touch` — Create an empty file or update timestamp
```bash
touch app.log
```
`cp` — Copy files or directories
```bash
cp app.conf backup.conf
cp -r project project-backup
```
`cp` → Copy a file.
`cp -r` → Copy a directory recursively.
`mv` — Move or rename
```bash
mv oldname.txt newname.txt
mv app.log logs/
```
`mv` is used both to rename files and to move files between directories.
`rm` — Remove files or directories
```bash
rm test.txt
rm -r test-directory
```
Use `rm -i` for interactive confirmation:
```bash
rm -i test.txt
```
Avoid using `rm -rf` on paths that have not been verified.
`cat`, `less`, `head`, and `tail`
```bash
cat app.conf
less app.log
head -n 10 app.log
tail -n 20 app.log
tail -f app.log
```
`tail -f` is useful for watching logs while an application is running.
`find` — Search for files
```bash
find . -name "*.log"
find /var/log -type f -name "*.log"
find . -type f -size +10M
```
`grep` — Search text
```bash
grep "ERROR" app.log
grep -R "server_name" /etc/nginx
```
---
Lab 01.1 — Navigate and Understand the Filesystem
Objective
Learn `pwd`, `ls`, `cd`, and common Linux directories.
Steps
```bash
cd ~
pwd
ls
ls -la
cd /tmp
pwd
cd /var/log
ls -lh
cd -
pwd
```
Why this lab?
In an incident, engineers must quickly move to log directories and configuration locations. `pwd` prevents accidental changes in the wrong location.
Validation
Students should explain:
What is the current directory?
What is the difference between `ls` and `ls -la`?
What does `cd -` do?
Why is `/var/log` important?
---
Lab 01.2 — Create a Project Directory Structure
Objective
Practice `mkdir`, `mkdir -p`, and `touch`.
Scenario
Create a basic application structure for a DevOps project.
```bash
cd ~/linux-training

mkdir -p shopsphere/{src,config,logs,backup,scripts}
touch shopsphere/config/app.conf
touch shopsphere/logs/app.log
touch shopsphere/scripts/deploy.sh

find shopsphere -print
```
Why?
Real applications separate source code, configuration, logs, scripts, and backups. `mkdir -p` is useful in automation because it creates the full directory path.
Validation
```bash
ls -R shopsphere
```
Expected structure:
```text
shopsphere/
├── backup/
├── config/
│   └── app.conf
├── logs/
│   └── app.log
├── scripts/
│   └── deploy.sh
└── src/
```
---
Lab 01.3 — Copy, Move, and Rename Files
Objective
Practice `cp` and `mv`.
Steps
```bash
cd ~/linux-training/shopsphere

echo "application=shopsphere" > config/app.conf

cp config/app.conf backup/app.conf.bak
mv backup/app.conf.bak backup/app-config-backup.conf
mv logs/app.log logs/application.log

ls -l config backup logs
```
Why?
`cp` is used for backups and creating copies.
`mv` is used to rename files and organize directories.
Configuration backups are useful before making changes.
Validation
```bash
cat config/app.conf
ls -l backup
ls -l logs
```
---
Lab 01.4 — Inspect Files and Search for Errors
Objective
Practice `cat`, `less`, `head`, `tail`, and `grep`.
Steps
```bash
cd ~/linux-training/shopsphere

cat > logs/application.log <<'EOF'
INFO Application started
INFO Database connection established
WARN High response time
ERROR Database timeout
INFO Retry completed
ERROR Payment service unavailable
EOF

cat logs/application.log
head -n 3 logs/application.log
tail -n 3 logs/application.log
grep "ERROR" logs/application.log
grep -n "ERROR" logs/application.log
```
Real-time scenario
An application is failing. The engineer searches logs for `ERROR` instead of reading thousands of lines manually.
Validation
```bash
grep -c "ERROR" logs/application.log
```
Students should identify the number of error lines.
---
Lab 01.5 — Find Files and Check File Sizes
Objective
Practice `find`, `du`, and sorting output.
Steps
```bash
cd ~/linux-training

find . -type f -name "*.log"
find . -type f -name "*.conf"
du -sh shopsphere
du -h shopsphere/logs
find . -type f -size +1k -ls
```
Why?
Disk usage and file discovery are common troubleshooting tasks. `find` helps locate logs, configuration files, and large files.
Validation questions
How do you find all `.log` files?
How do you find files larger than 1 MB?
What is the difference between `du` and `ls -lh`?
---
Topic 02 — File Permissions and Users
2.1 Why permissions matter
Linux servers are shared environments. Permissions help prevent:
Unauthorized reading of secrets.
Unauthorized modification of application files.
Accidental deletion.
Untrusted users executing scripts.
Exposure of SSH private keys.
The basic permission categories are:
User (u): File owner.
Group (g): Group assigned to the file.
Others (o): Everyone else.
The basic permission types are:
`r` = read
`w` = write
`x` = execute
2.2 Understand `ls -l`
Example:
```text
-rwxr-x--- 1 devops devops 120 Sep 24 10:00 deploy.sh
```
Breakdown:
```text
- rwx r-x ---
  │   │   │
  │   │   └── Others: no permissions
  │   └────── Group: read and execute
  └────────── Owner: read, write, execute
```
For regular files, the first character is `-`. For directories, it is commonly `d`.
2.3 Permission numbers
Permission	Number
Read (`r`)	4
Write (`w`)	2
Execute (`x`)	1
Examples:
Numeric mode	Meaning
`755`	Owner: rwx, group: r-x, others: r-x
`644`	Owner: rw-, group: r--, others: r--
`600`	Owner: rw-, group: ---, others: ---
`700`	Owner: rwx, group: ---, others: ---
2.4 Important commands
```bash
chmod 755 deploy.sh
chmod u+x deploy.sh
chmod 640 app.conf
chown ubuntu:ubuntu app.conf
chgrp developers app.conf
id
whoami
groups
sudo -l
```
`chmod`
Changes file permissions.
```bash
chmod 640 app.conf
chmod +x deploy.sh
```
`chown`
Changes file owner and optionally group.
```bash
sudo chown ubuntu:ubuntu app.conf
```
`chgrp`
Changes the group ownership.
```bash
sudo chgrp developers app.conf
```
`useradd` / `adduser`
Creates a user. `adduser` is an interactive helper on many Debian/Ubuntu systems, while `useradd` is a lower-level utility.
```bash
sudo useradd -m devopsuser
sudo passwd devopsuser
```
On Ubuntu, an interactive alternative is:
```bash
sudo adduser devopsuser
```
`usermod`
Modifies user properties, including group membership.
```bash
sudo usermod -aG docker devopsuser
```
The `-aG` combination appends the user to a supplementary group. Be careful not to omit `-a`, because replacing supplementary groups can remove existing memberships.
`userdel`
Deletes a user account.
```bash
sudo userdel devopsuser
```
To also remove the home directory:
```bash
sudo userdel -r devopsuser
```
Verify the username and check whether the user is logged in before deleting an account.
---
Lab 02.1 — Read and Interpret Permissions
Objective
Understand `ls -l`, owner, group, and permission bits.
Steps
```bash
cd ~/linux-training
touch permissions.txt
ls -l permissions.txt
chmod 640 permissions.txt
ls -l permissions.txt
```
Why?
Engineers must understand why a process receives `Permission denied`.
Validation
Students should explain:
Who owns the file?
Which permissions does the owner have?
Can other users write to the file?
What does `640` mean?
---
Lab 02.2 — Make a Deployment Script Executable
Objective
Practice `chmod`.
Steps
```bash
cd ~/linux-training
cat > deploy.sh <<'EOF'
#!/bin/bash
echo "Deployment started"
EOF

ls -l deploy.sh
./deploy.sh
chmod +x deploy.sh
./deploy.sh
```
Why?
Deployment scripts often need execute permission. A script with correct content can still fail if it does not have execute permission.
Validation
```bash
ls -l deploy.sh
```
Explain the change in the permission string before and after `chmod +x`.
---
Lab 02.3 — Create a User and Inspect Identity
Objective
Practice user creation and identity commands.
Steps
```bash
sudo adduser labdevops
id labdevops
groups labdevops
getent passwd labdevops
```
Switch to the user:
```bash
su - labdevops
whoami
pwd
exit
```
Why?
Different DevOps tools may run under service accounts or controlled users. Understanding identity helps troubleshoot ownership and access problems.
Cleanup
After confirming that the account is no longer needed:
```bash
sudo userdel -r labdevops
```
---
Lab 02.4 — Change Ownership and Group Access
Objective
Practice `chown`, `chgrp`, and group permissions.
Steps
Create a group:
```bash
sudo groupadd devteam
```
Create a test file:
```bash
sudo touch /tmp/team-config.conf
sudo chown root:devteam /tmp/team-config.conf
sudo chmod 640 /tmp/team-config.conf
ls -l /tmp/team-config.conf
```
Add a test user to the group only if appropriate:
```bash
sudo usermod -aG devteam labdevops
```
The user may need to log out and log back in for the new group membership to be reflected in their session.
Why?
A team may need shared access to configuration or deployment files without making them writable by everyone.
Cleanup
```bash
sudo rm -f /tmp/team-config.conf
sudo groupdel devteam
```
Do not delete a group while it is still needed by other accounts.
---
Lab 02.5 — Secure a Secret or SSH-Key-Like File
Objective
Practice restrictive permissions.
Steps
```bash
cd ~/linux-training
echo "demo-secret-do-not-use-in-production" > demo-secret.txt
chmod 600 demo-secret.txt
ls -l demo-secret.txt
```
For an SSH private key, a common permission is:
```bash
chmod 600 ~/.ssh/id_rsa
```
Use the actual private-key path only after confirming it exists.
Why?
Private keys and secrets should not be readable by unrelated users. SSH may reject keys that are too broadly accessible.
Validation
```bash
stat -c "%A %a %n" demo-secret.txt
```
Expected numeric mode:
```text
600
```
---
Topic 03 — Process Management
3.1 What is a process?
A process is a running instance of a program.
Examples:
NGINX
Jenkins
Java application
Docker daemon
SSH session
Shell script
Each process generally has a Process ID (PID).
3.2 Why process management matters in DevOps
Use process commands to:
Check whether an application is running.
Identify CPU or memory consumption.
Find the PID of a service.
Stop an unresponsive process.
Investigate high resource usage.
Check service status after deployment.
3.3 Important commands
```bash
ps aux
ps -ef
pgrep nginx
top
free -h
uptime
jobs
bg
fg
kill PID
kill -15 PID
kill -9 PID
systemctl status nginx
journalctl -u nginx
```
`ps`
Shows a snapshot of processes.
```bash
ps aux
ps -ef
```
`top`
Displays live process and resource information.
```bash
top
```
Press `q` to exit.
`pgrep`
Finds process IDs by name.
```bash
pgrep nginx
```
`kill`
Sends a signal to a process.
```bash
kill -15 PID
```
Signal 15 (`SIGTERM`) asks the process to terminate gracefully. Signal 9 (`SIGKILL`) forcibly stops a process and should be used only when appropriate.
`systemctl`
Manages systemd services on systems that use systemd.
```bash
sudo systemctl status nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
```
Do not restart production services without understanding the impact and following change procedures.
`journalctl`
Reads systemd journal logs.
```bash
sudo journalctl -u nginx --since "30 minutes ago"
```
---
Lab 03.1 — List and Filter Processes
Objective
Practice `ps`, `pgrep`, and process filtering.
Steps
```bash
ps aux
ps -ef
ps aux | grep ssh
pgrep -a ssh
```
Why?
When a service appears unavailable, you need to check whether its process exists.
Validation
```bash
ps -p 1 -o pid,comm,args
```
Explain why PID 1 is important on a systemd-based Linux host.
---
Lab 03.2 — Run a Background Process
Objective
Understand foreground and background processes.
Steps
```bash
sleep 300 &
jobs
ps -ef | grep "[s]leep 300"
```
Bring the job to the foreground:
```bash
fg
```
Press `Ctrl+C` to stop it.
Alternative
```bash
sleep 300 &
jobs
kill %1
```
Why?
Background jobs are useful for long-running commands, scripts, and temporary tasks. Students must understand how to identify and stop their own test processes.
---
Lab 03.3 — Monitor CPU and Memory
Objective
Practice `top`, `free`, `uptime`, and `vmstat`.
Steps
```bash
top
free -h
uptime
vmstat 1 5
```
Why?
During an incident, high CPU, memory pressure, or system load can cause application failures.
Validation questions
What is the difference between used and available memory?
What information does `uptime` provide?
How can `top` help identify a problematic process?
---
Lab 03.4 — Manage a Service with systemctl
Objective
Inspect and manage a system service.
Steps
On Ubuntu systems with NGINX installed:
```bash
sudo systemctl status nginx
sudo systemctl is-enabled nginx
sudo systemctl is-active nginx
```
If NGINX is not installed, use another known service such as `ssh` or `sshd`, depending on the distribution.
Start, stop, and restart only in a test environment:
```bash
sudo systemctl restart nginx
sudo systemctl status nginx
```
Why?
DevOps engineers frequently verify service health after installation, configuration changes, or deployment.
Validation
```bash
systemctl is-active nginx
```
---
Lab 03.5 — Investigate Service Logs
Objective
Use `journalctl` to troubleshoot a service.
Steps
```bash
sudo journalctl -u nginx -n 50 --no-pager
sudo journalctl -u nginx --since "1 hour ago" --no-pager
sudo systemctl status nginx
```
Why?
When a service fails to start, the service status and journal logs often reveal configuration errors, permission issues, port conflicts, or missing files.
Troubleshooting workflow
```text
Check service status
        |
        v
Read recent journal logs
        |
        v
Check configuration
        |
        v
Validate the fix
        |
        v
Restart only when appropriate
```
---
Topic 04 — Package Management
4.1 What is a package?
A package is a software bundle containing files and metadata needed to install software.
Examples:
`nginx`
`curl`
`git`
`tree`
`vim`
`openjdk`
4.2 Why package management matters in DevOps
DevOps engineers install and maintain:
Java
Maven
Git
Docker dependencies
NGINX
Monitoring agents
Security tools
Build utilities
Use the package manager instead of downloading random binaries whenever an approved repository package is available.
4.3 Debian/Ubuntu commands
```bash
sudo apt update
apt search nginx
apt show nginx
sudo apt install nginx
sudo apt remove nginx
sudo apt purge nginx
sudo apt autoremove
dpkg -l
dpkg -L nginx
```
`apt update` refreshes repository metadata.
`apt install` installs a package.
`apt remove` removes the package but may leave configuration files.
`apt purge` removes the package and its package-managed configuration files.
`dpkg -l` lists installed packages.
`dpkg -L` lists files installed by a package.
4.4 RHEL/Amazon Linux notes
Depending on the OS version:
```bash
sudo dnf install nginx
sudo dnf remove nginx
dnf search nginx
rpm -qa
rpm -ql nginx
```
Some older systems use `yum`, but `dnf` is common on current RHEL-family distributions.
---
Lab 04.1 — Refresh Package Metadata
Objective
Understand repository metadata.
Steps
On Ubuntu/Debian:
```bash
sudo apt update
```
On RHEL-family systems:
```bash
sudo dnf makecache
```
Why?
The package manager needs current repository metadata to know which package versions are available.
Validation
Check whether the command completed successfully. Explain why `apt update` does not itself upgrade every installed package.
---
Lab 04.2 — Search and Inspect a Package
Objective
Use package search and package information commands.
Steps
Ubuntu/Debian:
```bash
apt search nginx
apt show nginx
```
RHEL-family:
```bash
dnf search nginx
dnf info nginx
```
Why?
Before installation, engineers should understand the package description, version, repository, and dependencies.
Validation questions
What package version is available?
Which repository provides it?
What is the package description?
---
Lab 04.3 — Install and Verify a Utility
Objective
Install a safe utility such as `tree`.
Steps
Ubuntu/Debian:
```bash
sudo apt update
sudo apt install -y tree
tree ~/linux-training
which tree
tree --version
```
RHEL-family:
```bash
sudo dnf install -y tree
which tree
tree --version
```
Why?
Automation often requires repeatable package installation. The `-y` option automatically confirms package-manager prompts, so use it only when the action is understood.
---
Lab 04.4 — Inspect Installed Package Files
Objective
Understand package contents.
Steps
Ubuntu/Debian:
```bash
dpkg -s tree
dpkg -L tree
```
RHEL-family:
```bash
rpm -qi tree
rpm -ql tree
```
Why?
When troubleshooting a command or configuration file, knowing which package installed it helps identify ownership and supported update mechanisms.
---
Lab 04.5 — Remove a Test Package Safely
Objective
Practice package removal and cleanup.
Steps
Ubuntu/Debian:
```bash
sudo apt remove tree
sudo apt autoremove
```
RHEL-family:
```bash
sudo dnf remove tree
```
Why?
Unused packages increase maintenance overhead and may introduce unnecessary software into servers. Do not remove packages from production systems without checking dependencies and change impact.
Validation
```bash
command -v tree
```
If it returns no path, the command is no longer available in the current `PATH`.
---
Topic 05 — Disk Management
5.1 Why disk management matters in DevOps
Disk problems can cause:
Application crashes.
Database failures.
Jenkins builds to fail.
Docker image pulls to fail.
Log writing failures.
Package installation failures.
Kubernetes pods to enter error states.
A common incident is: "The server is up, but the application is failing because the disk is full."
5.2 Important commands
```bash
df -h
df -i
du -sh directory
du -ah directory
lsblk
blkid
mount
findmnt
free -h
```
`df -h`
Shows filesystem-level disk usage.
```bash
df -h
```
`df -i`
Shows inode usage.
```bash
df -i
```
A filesystem can run out of inodes even when it still has free storage space.
`du`
Shows disk usage of files and directories.
```bash
du -sh /var/log
du -ah ~/linux-training | sort -h
```
`lsblk`
Lists block devices and partitions.
```bash
lsblk
lsblk -f
```
`findmnt`
Shows mounted filesystems.
```bash
findmnt
findmnt /
```
`mount`
Displays or mounts filesystems. Mounting disks requires care and often administrative privileges.
---
Lab 05.1 — Check Filesystem Usage
Objective
Practice `df -h` and identify filesystem capacity.
Steps
```bash
df -h
df -h /
```
Why?
Before investigating application failures, check whether the filesystem is near capacity.
Validation
Students should identify:
Filesystem name.
Total size.
Used space.
Available space.
Mount point.
Usage percentage.
---
Lab 05.2 — Find Which Directory Uses Space
Objective
Practice `du` and sorting.
Steps
```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
du -sh ~/linux-training
du -ah ~/linux-training | sort -h | tail -n 10
```
Why?
`df` shows filesystem usage, while `du` helps investigate which directories and files are consuming space.
Validation
Explain the difference between:
```bash
df -h
du -sh /var/log
```
---
Lab 05.3 — Inspect Disks and Mount Points
Objective
Practice `lsblk`, `findmnt`, and `blkid`.
Steps
```bash
lsblk
lsblk -f
findmnt
findmnt /
```
If you have permission and a safe lab disk:
```bash
sudo blkid
```
Why?
Cloud engineers often attach EBS or other block storage volumes. They must identify devices, filesystems, and mount points before using them.
Safety note
Do not format or mount a disk based only on its device name. Confirm the device identity and follow the approved storage procedure.
---
Lab 05.4 — Identify Inode Usage
Objective
Understand inode exhaustion.
Steps
```bash
df -i
```
Create a controlled number of small files:
```bash
mkdir -p ~/linux-training/inode-lab
for i in $(seq 1 1000); do touch ~/linux-training/inode-lab/file-$i; done
```
Check usage:
```bash
find ~/linux-training/inode-lab -type f | wc -l
du -sh ~/linux-training/inode-lab
```
Cleanup:
```bash
rm -rf ~/linux-training/inode-lab
```
Why?
A large number of small files can consume inodes. This is relevant to log spooling, temporary files, and some build systems.
---
Lab 05.5 — Investigate Large and Recently Modified Files
Objective
Use `find` to identify possible disk consumers.
Steps
```bash
find /var/log -type f -size +50M -ls 2>/dev/null
find ~/linux-training -type f -mmin -60 -ls
```
Why?
During incidents, engineers may need to identify large logs or files modified recently.
Important practice
Do not delete logs immediately. First determine:
Which application created the file.
Whether retention rules exist.
Whether log rotation is configured.
Whether the file is still being written.
Whether deletion is approved.
---
Topic 06 — Networking Commands
6.1 Why networking matters in DevOps
Applications communicate over networks. DevOps engineers troubleshoot:
Server-to-server connectivity.
DNS resolution.
Application ports.
Load balancer connectivity.
HTTP responses.
Firewall and security-group issues.
Kubernetes service connectivity.
6.2 Important commands
```bash
ip addr
ip route
ping
ss -tulnp
curl
wget
dig
nslookup
getent hosts
traceroute
hostname
hostname -I
```
`ip addr`
Displays network interfaces and IP addresses.
```bash
ip addr
```
`ip route`
Displays routing information.
```bash
ip route
```
`ping`
Tests ICMP connectivity when ICMP is permitted.
```bash
ping -c 4 8.8.8.8
```
A failed ping does not always mean the application is unreachable because firewalls may block ICMP.
`ss`
Shows sockets and listening ports.
```bash
ss -tulnp
```
`t` = TCP
`u` = UDP
`l` = Listening
`n` = Numeric output
`p` = Process information, where permitted
`curl`
Tests HTTP/HTTPS endpoints.
```bash
curl -I https://example.com
curl -v http://localhost:8080
```
`dig` / `nslookup`
Test DNS resolution.
```bash
dig example.com
nslookup example.com
```
`getent hosts`
Uses the system's configured name-service mechanisms.
```bash
getent hosts example.com
```
`hostname`
Shows or manages the hostname.
```bash
hostname
hostname -I
```
---
Lab 06.1 — Inspect IP Addresses and Routes
Objective
Understand local network configuration.
Steps
```bash
ip addr
ip -br addr
ip route
hostname
hostname -I
```
Why?
When a server cannot reach another system, first understand its assigned IP address and default route.
Validation
Students should identify:
The active network interface.
The local IP address.
The default gateway.
The hostname.
---
Lab 06.2 — Test Network Connectivity
Objective
Use `ping` carefully.
Steps
```bash
ping -c 4 8.8.8.8
ping -c 4 example.com
```
Why?
Testing an IP can help separate basic network connectivity from DNS issues.
Testing a hostname checks both name resolution and network reachability, subject to ICMP availability.
Validation
Explain why these two tests can produce different results.
---
Lab 06.3 — Check Listening Ports
Objective
Practice `ss`.
Steps
```bash
ss -tuln
ss -tulnp
```
If NGINX is installed and running:
```bash
sudo ss -tulnp | grep ':80'
```
Why?
A service may be running but listening on the wrong port or interface. `ss` helps identify listening sockets.
Validation
Which port is NGINX listening on?
Is it listening on IPv4, IPv6, or both?
Which process owns the port?
---
Lab 06.4 — Test an HTTP Application with curl
Objective
Understand HTTP status codes and response headers.
Steps
```bash
curl -I https://example.com
curl -v https://example.com
```
For a local NGINX service:
```bash
curl -I http://localhost
```
Why?
`curl` is frequently used in health checks, CI/CD pipelines, monitoring scripts, and troubleshooting.
Validation
Students should identify:
HTTP status code.
Server response headers.
Whether the connection succeeded.
Whether TLS or DNS errors occurred.
---
Lab 06.5 — Troubleshoot DNS Resolution
Objective
Use `dig`, `nslookup`, and `getent`.
Steps
```bash
getent hosts example.com
nslookup example.com
dig example.com
dig example.com +short
```
Why?
Applications often fail because a hostname cannot be resolved, the wrong DNS record is returned, or a DNS server is unavailable.
Troubleshooting sequence
```text
Check hostname spelling
        |
        v
Check local resolver configuration
        |
        v
Run getent / dig / nslookup
        |
        v
Check route and connectivity
        |
        v
Test the application endpoint
```
---
7. Useful Additional Commands
These commands are useful across all six topics.
Command	Purpose
`whoami`	Show current user
`id`	Show user and group IDs
`history`	Show command history
`clear`	Clear terminal display
`man command`	Read command manual
`command -v command`	Find the command in `PATH`
`which command`	Locate an executable where available
`echo`	Print text or variable values
`date`	Show date and time
`uname -a`	Show kernel/system information
`hostnamectl`	Show system hostname information
`env`	Show environment variables
`export`	Set shell environment variables
`tar`	Archive/extract files
`zip` / `unzip`	Compress/extract ZIP archives
`awk`	Process structured text
`sed`	Stream editing and text replacement
`sort`	Sort lines
`uniq`	Remove adjacent duplicate lines
`wc`	Count lines, words, or bytes
`cut`	Extract columns or fields
`xargs`	Build command arguments from input
---
8. Real-Time DevOps Troubleshooting Workflows
Scenario 1 — Application log is not visible
```bash
pwd
ls -lh
find . -name "*.log"
tail -f application.log
grep -n "ERROR" application.log
```
Scenario 2 — Permission denied during deployment
```bash
whoami
id
ls -l deploy.sh
namei -l /path/to/deploy.sh
```
Then investigate ownership and permissions before changing them.
Scenario 3 — Application is down
```bash
systemctl status nginx
ps aux | grep "[n]ginx"
ss -tulnp
curl -I http://localhost
journalctl -u nginx -n 50 --no-pager
```
Scenario 4 — Disk is full
```bash
df -h
df -i
sudo du -xhd1 /var 2>/dev/null | sort -h
find /var/log -type f -size +100M -ls 2>/dev/null
```
Scenario 5 — Server cannot reach an application
```bash
ip addr
ip route
getent hosts application.example.com
ping -c 4 application.example.com
curl -v http://application.example.com:8080
ss -tuln
```
---
9. Student Assignment
Students should complete the following without copying commands blindly:
Create a directory named `devops-lab`.
Create `app`, `config`, `logs`, and `backup` directories using `mkdir -p`.
Create a deployment script and make it executable.
Create a log file and search for `ERROR` entries.
Create a test Linux user and explain its UID and groups.
Apply permission mode `640` to a configuration file.
Find the top five largest files in the practice directory.
Check the server's disk usage.
Identify listening TCP and UDP ports.
Use `curl` to verify an HTTP endpoint.
Explain the difference between a process and a service.
Explain why `sudo` should be used carefully.
---
10. Interview Questions
Linux File System
What is the difference between an absolute path and a relative path?
What is the use of `mkdir -p`?
What is the difference between `cp` and `mv`?
What is the purpose of `/etc` and `/var/log`?
How do you find files larger than 100 MB?
File Permissions
Explain `chmod 755`.
What is the difference between `chown` and `chmod`?
What is the difference between a user and a group?
Why should SSH private keys have restrictive permissions?
What is the difference between `userdel` and `userdel -r`?
Process Management
What is a PID?
What is the difference between `SIGTERM` and `SIGKILL`?
How do you check whether a service is running?
How do you investigate high CPU usage?
What is the purpose of `journalctl`?
Package Management
What is the difference between `apt update` and `apt upgrade`?
What is a package repository?
What is the difference between `apt` and `dpkg`?
What is the difference between `dnf` and `rpm`?
Why should packages be installed from approved repositories?
Disk Management
What is the difference between `df` and `du`?
What is inode exhaustion?
What does `lsblk` show?
How do you identify large log files?
What should you verify before formatting a disk?
Networking
What is the difference between an IP address and a port?
What does `ss -tulnp` show?
What is the difference between `ping` and `curl`?
How do you troubleshoot DNS resolution?
Why can ping fail even when an application is reachable?
---
11. Teaching Method for Each Lab
Use this sequence while teaching students:
```text
1. Explain the concept
        |
        v
2. Explain the command syntax
        |
        v
3. Demonstrate one example
        |
        v
4. Ask students to predict the output
        |
        v
5. Let students execute the command
        |
        v
6. Explain the real-time DevOps use case
        |
        v
7. Give a troubleshooting question
        |
        v
8. Ask students to explain the command in their own words
```
---
12. Completion Criteria
Students can be considered ready for the next Linux module when they can:
Navigate the filesystem without assistance.
Explain `ls -l` permissions.
Create and manage files and directories.
Create a test user and inspect ownership.
Explain and apply basic permission modes.
Identify and inspect running processes.
Install a package using the OS package manager.
Investigate filesystem usage.
Check IP addresses, routes, ports, and HTTP responses.
Explain their troubleshooting approach clearly.
---
Final Trainer Note
Linux is the foundation for DevOps. Students should practice commands repeatedly instead of memorizing only definitions.
The next recommended module after these six topics is:
Advanced Linux Administration
Shell scripting
Environment variables
SSH
systemd and services
Log rotation
Cron jobs
Archive and compression
Text processing with `awk` and `sed`
Security hardening
Linux troubleshooting and incident response
