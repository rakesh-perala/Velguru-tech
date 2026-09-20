# Module 03 — Linux Users and Groups Enterprise Lab

[svg](https://github.com/rakesh-perala/Velguru-tech/tree/main/03-users-and-groups#module-03--linux-users-and-groups-enterprise-lab)

> **Project:** Linux Enterprise Lab
> **Module:** 03 — Linux Users and Groups
> **Level:** Enterprise / Production / Interview Preparation
> **Environment:** Ubuntu 26.06.1 LTS on WSL2
> **Repository:** linux-enterprise-lab

---

# 1. Module Objective

This module provides hands-on experience with Linux users, groups, UID/GID management, account files, service accounts, sudo access, permissions, process ownership, and production troubleshooting.

The objective is to understand not only Linux commands, but how user and group management is used in real DevOps and enterprise environments.

### Topics Covered

* Linux users
* UID and GID
* `/etc/passwd`
* `/etc/shadow`
* `/etc/group`
* `useradd`
* `usermod`
* `userdel`
* `groupadd`
* `groupdel`
* `gpasswd`
* Primary groups
* Supplementary groups
* `groups`
* `id`
* `passwd`
* `chage`
* Login shells
* Home directories
* Service accounts
* `nologin`
* sudo
* Shared application directories
* Setgid
* `umask`
* File ownership
* Permission troubleshooting
* Process ownership
* Process states
* CPU/memory troubleshooting
* Disk/inode troubleshooting
* Network troubleshooting
* Enterprise RCA

---

# 2. Learning Flow

```text
Learn Concept
      ↓
Practice Command
      ↓
Capture Actual Output
      ↓
Understand What Happened
      ↓
Document
      ↓
Troubleshoot
      ↓
Validate
      ↓
Git Commit
      ↓
Git Push
```

---

# 3. Environment

## Actual Lab Environment

```text
User:          repsoft
Hostname:      DESKTOP-6FV4JUU
OS:            Ubuntu 26.06.1 LTS
Codename:      resolute
Kernel:        6.18.33.1-microsoft-standard-WSL2
Architecture:  x86_64
Shell:         /bin/bash
Environment:   WSL2
```

> The labs were performed in WSL2. Some behavior can differ from a traditional Ubuntu server or AWS EC2 instance.

---

# 4. Module Directory Structure

```text
03-users-and-groups/
└── README.md
```

---

# 5. Linux Identity Model

Linux identifies users and groups using numeric IDs.

```text
User
 │
 ├── Username
 ├── UID
 ├── Primary GID
 ├── Supplementary Groups
 ├── Home Directory
 └── Login Shell
```

Example:

```text
devopsuser
    │
    ├── UID = 1001
    ├── Primary Group = devops
    ├── Supplementary Group = deploy
    ├── Home = /home/devopsuser
    └── Shell = /bin/bash
```

---

# 6. Important Linux Account Files

| File              | Purpose                           |
| ----------------- | --------------------------------- |
| `/etc/passwd`     | User account information          |
| `/etc/shadow`     | Password hashes and account aging |
| `/etc/group`      | Group information                 |
| `/etc/gshadow`    | Group authentication information  |
| `/etc/sudoers`    | sudo policy                       |
| `/etc/sudoers.d/` | Additional sudo policies          |

---

# 7. LAB 01 — Current Identity

## Objective

Understand the current Linux user's identity.

## Commands

```bash
cd ~/PROJECT/02-Linux/linux-enterprise-lab

whoami
id
id -u
id -g
groups
```

## Actual Output

```text
repsoft

uid=1000(repsoft) gid=1000(repsoft) groups=1000(repsoft),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),106(docker)

1000

1000

repsoft adm cdrom sudo dip plugdev users docker
```

## Key Understanding

Current user:

```text
repsoft
```

UID:

```text
1000
```

Primary GID:

```text
1000
```

Additional groups include:

```text
adm
sudo
docker
users
```

## Production Relevance

When troubleshooting any access problem, first identify the effective identity:

```bash
whoami
id
groups
```

Never assume which user is executing a command.

---

# 8. LAB 02 — `/etc/passwd`

## Commands

```bash
cat /etc/passwd | grep '^repsoft:'

getent passwd repsoft

grep '^repsoft:' /etc/passwd

awk -F: '{print "USER="$1, "UID="$3, "GID="$4, "HOME="$6, "SHELL="$7}' /etc/passwd | grep '^USER=repsoft '
```

## Actual Output

```text
repsoft:x:1000:1000::/home/repsoft:/bin/bash
```

```text
USER=repsoft UID=1000 GID=1000 HOME=/home/repsoft SHELL=/bin/bash
```

## `/etc/passwd` Format

```text
username:x:UID:GID:GECOS:home:shell
```

Example:

```text
repsoft:x:1000:1000::/home/repsoft:/bin/bash
```

Fields:

```text
1 → Username
2 → Password placeholder
3 → UID
4 → GID
5 → GECOS/comment
6 → Home directory
7 → Login shell
```

The `x` means password information is stored separately in `/etc/shadow`.

---

# 9. LAB 03 — `/etc/group`

## Commands

```bash
grep '^repsoft:' /etc/group

getent group repsoft

getent group sudo

getent group docker

getent group adm

cat /etc/group | head -20
```

## Actual Relevant Output

```text
repsoft:x:1000:

sudo:x:27:repsoft

docker:x:106:repsoft

adm:x:4:syslog,repsoft
```

## Group Format

```text
groupname:x:GID:members
```

Example:

```text
sudo:x:27:repsoft
```

Means:

```text
Group = sudo
GID   = 27
User  = repsoft
```

---

# 10. LAB 04 — `/etc/shadow`

## Commands

```bash
ls -l /etc/shadow

stat /etc/shadow

sudo awk -F: '$1=="repsoft" {
    print "USER=" $1, "PASSWORD_FIELD=" $2
}' /etc/shadow

sudo getent shadow repsoft | cut -d: -f1,2
```

## Actual Permissions

```text
-rw-r----- 1 root shadow ... /etc/shadow
```

Mode:

```text
0640
```

Owner:

```text
root
```

Group:

```text
shadow
```

## Security

`/etc/shadow` contains password hashes and account aging information.

Never:

```text
Commit /etc/shadow
Paste password hashes
Store passwords in README
Share credentials
```

The actual password hash from the lab is intentionally not included in this documentation.

---

# 11. LAB 05 — Create Users and Groups

## Create Groups

```bash
sudo groupadd devops
sudo groupadd deploy
sudo groupadd appteam
```

## Create Users

```bash
sudo useradd -m -s /bin/bash devopsuser
sudo useradd -m -s /bin/bash deployuser
sudo useradd -m -s /bin/bash appsvc
```

## Actual Users

```text
devopsuser → UID 1001
deployuser → UID 1002
appsvc     → UID 1003
```

The environment created private primary groups for these users.

---

# 12. LAB 05B — Supplementary Groups

```bash
sudo usermod -aG devops devopsuser

sudo usermod -aG deploy deployuser

sudo usermod -aG appteam appsvc
```

Actual memberships:

```text
devopsuser → devopsuser + devops

deployuser → deployuser + deploy

appsvc → appsvc + appteam
```

---

# 13. `usermod -aG`

Syntax:

```bash
sudo usermod -aG <group> <user>
```

Meaning:

```text
-a → append
-G → supplementary groups
```

Example:

```bash
sudo usermod -aG devops devopsuser
```

This adds the user without removing existing supplementary memberships.

---

# 14. LAB 06 — Enterprise Shared Directory

Created:

```bash
sudo mkdir -p /opt/enterprise-app/shared

sudo chown root:devops /opt/enterprise-app/shared

sudo chmod 2770 /opt/enterprise-app/shared
```

Created deployment file:

```bash
sudo touch /opt/enterprise-app/shared/deployment.txt

sudo chown root:devops \
/opt/enterprise-app/shared/deployment.txt

sudo chmod 660 \
/opt/enterprise-app/shared/deployment.txt
```

Actual directory:

```text
drwxrws--- root devops /opt/enterprise-app/shared
```

The `s` indicates the setgid bit.

---

# 15. Real-Time Enterprise Example — Shared Deployment Directory

A real enterprise deployment environment can look like:

```text
Jenkins
   ↓
Deployment Server
   ↓
/opt/enterprise-app/shared
   ↓
Application Files
```

Multiple users may require access:

```text
devopsuser
deployuser
release-engineer
automation-account
```

Instead of giving each user individual permissions, create a common group:

```text
devops
```

Then:

```text
              /opt/enterprise-app/shared
                         │
                         ↓
                      devops
                    group access
                         │
              ┌──────────┼──────────┐
              ↓          ↓          ↓
         devopsuser  deployuser  automation
```

This is easier to manage and supports group-based access control.

---

# 16. LAB 06B — Setgid

Command:

```bash
sudo -u devopsuser touch \
/opt/enterprise-app/shared/app-release.txt
```

Verification:

```bash
sudo ls -l \
/opt/enterprise-app/shared/app-release.txt
```

Actual ownership:

```text
devopsuser devops
```

The directory's setgid bit caused the new file to inherit the directory group.

---

# 17. LAB 07 — Change Primary Group

```bash
sudo usermod -g devops devopsuser

id devopsuser

groups devopsuser
```

Actual:

```text
uid=1001(devopsuser) gid=1001(devops) groups=1001(devops)
```

Now:

```text
Primary group = devops
```

---

# 18. Primary vs Supplementary Groups

## Primary Group

Default group identity.

Change using:

```bash
usermod -g
```

## Supplementary Groups

Additional group memberships.

Set using:

```bash
usermod -G
```

Append using:

```bash
usermod -aG
```

---

# 19. LAB 08 — Multiple Supplementary Groups

```bash
sudo usermod -aG appteam,deploy devopsuser

id devopsuser
```

Actual:

```text
uid=1001(devopsuser)
gid=1001(devops)
groups=1001(devops),1002(deploy),1003(appteam)
```

This demonstrates that one user can belong to multiple enterprise groups.

---

# 20. LAB 09 — Password Status

```bash
sudo passwd -S devopsuser

sudo chage -l devopsuser

getent passwd devopsuser
```

Initial status:

```text
devopsuser L ...
```

`L` means the password was locked.

---

# 21. LAB 10 — Set Lab Password

```bash
sudo passwd devopsuser
```

Verification:

```bash
sudo passwd -S devopsuser
```

Result:

```text
devopsuser P ...
```

`P` means a usable password is configured.

The temporary lab password is intentionally not documented.

---

# 22. LAB 11 — Home Directory and Shell

```bash
sudo -u devopsuser -H bash -c \
'cd "$HOME"; whoami; echo "HOME=$HOME"; echo "SHELL=$SHELL"; pwd'
```

Actual:

```text
devopsuser
HOME=/home/devopsuser
SHELL=/bin/bash
PWD=/home/devopsuser
```

Account configuration:

```text
Home  = /home/devopsuser
Shell = /bin/bash
```

---

# 23. LAB 12 — Service Account

The `appsvc` account simulated an enterprise application service identity.

Initial:

```text
appsvc:x:1003:1006::/home/appsvc:/bin/bash
```

Changed shell:

```bash
sudo usermod -s /usr/sbin/nologin appsvc
```

Verification:

```bash
getent passwd appsvc
```

Actual:

```text
appsvc:x:1003:1006::/home/appsvc:/usr/sbin/nologin
```

---

# 24. Why Service Accounts Use `nologin`

Example:

```text
Tomcat
   ↓
tomcat

Nginx
   ↓
www-data

Enterprise Application
   ↓
appsvc
```

If interactive login is not required:

```text
appsvc
   ↓
/usr/sbin/nologin
```

This reduces unnecessary interactive access.

---

# 25. LAB 13 — Test `nologin`

```bash
sudo -u appsvc /usr/sbin/nologin
```

Actual:

```text
This account is currently not available.
```

This demonstrates the behavior of the configured `nologin` program.

> This is not a complete SSH authentication test.

---

# 26. LAB 14 — Service Account Can Execute Processes

```bash
sudo -u appsvc id

sudo -u appsvc sh -c \
'whoami; echo "Service account command executed successfully"'
```

Actual:

```text
uid=1003(appsvc) gid=1006(appsvc) groups=1006(appsvc),1003(appteam)

appsvc

Service account command executed successfully
```

Important:

```text
nologin
   ≠
cannot execute processes
```

`nologin` is primarily used to prevent interactive login.

---

# 27. LAB 15 — User Deletion and Cleanup

Before deleting:

```bash
getent passwd devopsuser
getent passwd deployuser
getent passwd appsvc

getent group devops
getent group deploy
getent group appteam

id devopsuser
id deployuser
id appsvc
```

Process check:

```bash
ps -u appsvc
```

No active process was found.

Delete:

```bash
sudo userdel appsvc
```

The home directory remained because `-r` was not used.

---

# 28. Orphaned UID Investigation

After deleting the account:

```bash
sudo find /home/appsvc -uid 1003 -ls

sudo find /home/appsvc -gid 1006 -ls

sudo find / -xdev -uid 1003 -ls 2>/dev/null
```

The remaining ownership was identified under the lab home directory.

After review, lab-only data was removed:

```bash
sudo rm -rf /home/appsvc
```

---

# 29. Enterprise Account Decommission Workflow

```text
Identify Account
      ↓
Check Running Processes
      ↓
Check Group Memberships
      ↓
Check Owned Files
      ↓
Archive / Migrate Required Data
      ↓
Disable or Delete Account
      ↓
Remove Obsolete Memberships
      ↓
Remove Unused Groups
      ↓
Validate
```

Never blindly delete a production account.

---

# 30. LAB 16 — `-G` vs `-aG`

Created:

```bash
sudo groupadd monitoring
```

Then:

```bash
sudo usermod -G monitoring devopsuser
```

This replaced the supplementary group list.

Result:

```text
uid=1001(devopsuser)
gid=1001(devops)
groups=1001(devops),1006(monitoring)
```

Then:

```bash
sudo usermod -aG deploy devopsuser
```

Result:

```text
uid=1001(devopsuser)
gid=1001(devops)
groups=1001(devops),1002(deploy),1006(monitoring)
```

---

# 31. Critical Production Rule

Be careful with:

```bash
usermod -G
```

because it replaces supplementary group memberships.

When adding access, prefer:

```bash
usermod -aG
```

---

# 32. LAB 17 — Remove Supplementary Group

```bash
sudo gpasswd -d devopsuser monitoring
```

Actual:

```text
Removing user devopsuser from group monitoring
```

Verification:

```bash
id devopsuser

getent group monitoring
```

Result:

```text
uid=1001(devopsuser) gid=1001(devops)
groups=1001(devops),1002(deploy)
```

The group remained, but the user was removed from it.

---

# 33. LAB 18 — Primary and Supplementary Groups

```bash
id -gn devopsuser

id -Gn devopsuser
```

Actual:

```text
devops
```

and:

```text
devops deploy
```

Therefore:

```text
Primary:
devops

Groups:
devops deploy
```

---

# 34. LAB 19 — New File Group Ownership

```bash
sudo -u devopsuser touch /tmp/devops-test.txt

ls -l /tmp/devops-test.txt

stat -c 'OWNER=%U GROUP=%G UID=%u GID=%g MODE=%A' \
/tmp/devops-test.txt
```

Actual:

```text
OWNER=devopsuser
GROUP=devops
UID=1001
GID=1001
MODE=-rw-r--r--
```

Normally:

```text
Owner = creating user
Group = effective primary group
```

Setgid directories can change group inheritance behavior.

---

# 35. LAB 20 — `umask`

```bash
sudo -u devopsuser sh -c 'umask'

sudo -u devopsuser sh -c 'umask -S'
```

Actual:

```text
0022
```

Symbolic:

```text
u=rwx,g=rx,o=rx
```

---

# 36. LAB 20B — Observe `umask`

```bash
sudo -u devopsuser sh -c \
'cd /tmp && touch umask-test.txt && mkdir -p umask-test-dir'
```

Verification:

```bash
ls -l /tmp/umask-test.txt

ls -ld /tmp/umask-test-dir
```

Actual:

```text
-rw-r--r-- ... umask-test.txt

drwxr-xr-x ... umask-test-dir
```

Concept:

```text
File:
666 - 022 = 644

Directory:
777 - 022 = 755
```

The temporary files were cleaned up using `sudo` because `/tmp` has the sticky bit.

---

# 37. LAB 21 — `passwd` vs `chage`

```bash
sudo passwd -S devopsuser

sudo chage -l devopsuser
```

Actual:

```text
devopsuser P 2026-09-20 0 99999 7 -1
```

Account aging:

```text
Last password change : Sep 20, 2026
Password expires : never
Password inactive : never
Account expires : never
Minimum number of days between password change : 0
Maximum number of days between password change : 99999
Number of days of warning before password expires : 7
```

---

# 38. LAB 22 — Lock and Unlock User

Lock:

```bash
sudo passwd -l devopsuser

sudo passwd -S devopsuser
```

Result:

```text
devopsuser L ...
```

Unlock:

```bash
sudo passwd -u devopsuser

sudo passwd -S devopsuser
```

Result:

```text
devopsuser P ...
```

Enterprise use:

```text
Employee leaves
      ↓
Account locked
      ↓
Access revoked
      ↓
Data reviewed
```

---

# 39. LAB 23 — Login Shell

```bash
getent passwd devopsuser
```

Actual:

```text
devopsuser:x:1001:1001::/home/devopsuser:/bin/bash
```

This shows:

```text
UID  = 1001
GID  = 1001
HOME = /home/devopsuser
SHELL = /bin/bash
```

---

# 40. LAB 24 — System Users

```bash
awk -F: '$3 < 1000 {print $1, $3, $6, $7}' /etc/passwd | head -20
```

Actual examples included:

```text
root 0 /root /bin/bash
daemon 1 /usr/sbin /usr/sbin/nologin
www-data 33 /var/www /usr/sbin/nologin
systemd-network 998 / /usr/sbin/nologin
dhcpcd 996 /usr/lib/dhcpcd /bin/false
messagebus 995 /nonexistent /usr/sbin/nologin
```

These are generally system/service identities.

---

# 41. LAB 25 — UID 1000+

```bash
awk -F: '$3 >= 1000 {print $1, $3, $6, $7}' /etc/passwd
```

Actual:

```text
nobody 65534 /nonexistent /usr/sbin/nologin
repsoft 1000 /home/repsoft /bin/bash
devopsuser 1001 /home/devopsuser /bin/bash
deployuser 1002 /home/deployuser /bin/bash
```

Important:

`nobody` is a special system account even though it has a high UID.

Do not classify accounts only by UID.

---

# 42. LAB 26 — UID/GID Mapping

```bash
getent passwd devopsuser

getent group devops
```

Actual:

```text
devopsuser:x:1001:1001::/home/devopsuser:/bin/bash

devops:x:1001:
```

Therefore:

```text
devopsuser UID = 1001
Primary GID    = 1001
Primary Group  = devops
```

---

# 43. LAB 27 — Group Membership

```bash
groups devopsuser

getent group deploy
```

Actual:

```text
devopsuser : devops deploy
```

```text
deploy:x:1002:deployuser,devopsuser
```

---

# 44. LAB 28 — Home Directory Ownership

```bash
ls -ld /home/devopsuser

stat -c 'OWNER=%U GROUP=%G MODE=%A' \
/home/devopsuser
```

Actual:

```text
drwxr-x--- 2 devopsuser devops ... /home/devopsuser
```

Therefore:

```text
Owner = devopsuser
Group = devops
Mode  = 750
```

---

# 45. LAB 29 — Effective Access

```bash
sudo -u devopsuser sh -c \
'touch /home/devopsuser/test.txt && echo "write access: OK"'

sudo -u devopsuser ls -l \
/home/devopsuser/test.txt
```

Actual:

```text
write access: OK
```

```text
-rw-r--r-- 1 devopsuser devops ... test.txt
```

---

# 46. LAB 30 — sudo Access Check

```bash
sudo -l -U devopsuser
```

Actual:

```text
User devopsuser is not allowed to run sudo on DESKTOP-6FV4JUU.
```

Creating a user does not automatically grant administrative access.

---

# 47. LAB 31 — Verify sudo Group

```bash
getent group sudo

id devopsuser
```

Actual:

```text
sudo:x:27:repsoft
```

`devopsuser` was not a member of the sudo group.

---

# 48. LAB 32 — Add sudo Access

```bash
sudo usermod -aG sudo devopsuser

id devopsuser
```

Actual:

```text
uid=1001(devopsuser)
gid=1001(devops)
groups=1001(devops),27(sudo),1002(deploy)
```

---

# 49. LAB 33 — Verify sudo

```bash
sudo -l -U devopsuser
```

Actual:

```text
User devopsuser may run the following commands on DESKTOP-6FV4JUU:

    (ALL : ALL) ALL
```

This confirmed full sudo capability through the configured sudo policy.

---

# 50. LAB 34 — Remove sudo Access

```bash
sudo gpasswd -d devopsuser sudo

id devopsuser

sudo -l -U devopsuser
```

Actual:

```text
Removing user devopsuser from group sudo
```

Result:

```text
uid=1001(devopsuser) gid=1001(devops)
groups=1001(devops),1002(deploy)
```

And:

```text
User devopsuser is not allowed to run sudo on DESKTOP-6FV4JUU.
```

---

# 51. LAB 35 — Account and Group Database

```bash
getent passwd devopsuser

getent group devops

getent group deploy

getent group sudo
```

Actual:

```text
devopsuser:x:1001:1001::/home/devopsuser:/bin/bash

devops:x:1001:

deploy:x:1002:deployuser,devopsuser

sudo:x:27:repsoft
```

---

# 52. LAB 36 — User Access Troubleshooting

```bash
sudo -u devopsuser test -r \
/home/devopsuser/test.txt && echo "READ: OK"

sudo -u devopsuser test -w \
/home/devopsuser/test.txt && echo "WRITE: OK"

sudo -u devopsuser test -x \
/home/devopsuser && echo "DIRECTORY ACCESS: OK"
```

Actual:

```text
READ: OK
WRITE: OK
DIRECTORY ACCESS: OK
```

This verifies effective access as the target user.

---

# 53. LAB 37 — Permission Troubleshooting

```bash
ls -ld /home/devopsuser

ls -l /home/devopsuser/test.txt

namei -l /home/devopsuser/test.txt
```

The initial access check produced:

```text
Permission denied
```

The important finding was:

```text
/home/devopsuser
```

had:

```text
drwxr-x---
```

The current user was not initially a member of the `devops` group.

`namei -l` helped identify the directory-level access problem.

---

# 54. LAB 38 — Fix Access Through Group Membership

```bash
sudo usermod -aG devops repsoft

id repsoft
```

Actual:

```text
uid=1000(repsoft) ... 1001(devops)
```

Then:

```bash
sudo -u repsoft id

sudo -u repsoft ls -l \
/home/devopsuser/test.txt
```

Access succeeded.

---

# 55. LAB 39 — Group Write Troubleshooting

Initial:

```bash
sudo -u repsoft sh -c \
'echo "group access test" >> /home/devopsuser/test.txt'
```

Failed:

```text
Permission denied
```

File permissions were:

```text
-rw-r--r-- ... devopsuser devops
```

The group had read permission but not write permission.

Fix:

```bash
sudo chmod 660 /home/devopsuser/test.txt
```

Then:

```bash
sudo -u repsoft sh -c \
'echo "group access test" >> /home/devopsuser/test.txt'
```

Validation:

```bash
sudo -u repsoft tail -1 \
/home/devopsuser/test.txt
```

Actual:

```text
group access test
```

---

# 56. Real-Time Permission Incident

Typical enterprise incident:

```text
Deployment Engineer
        ↓
Permission denied
        ↓
whoami / id
        ↓
ls -l
        ↓
namei -l
        ↓
Check Groups
        ↓
getent group
        ↓
Correct Group Membership
        ↓
Correct File Permission
        ↓
Validate
```

Never immediately use:

```bash
chmod 777
```

---

# 57. LAB 40 — Find Process Owner

```bash
ps -eo user,pid,comm --sort=user | head -20
```

Actual examples:

```text
repsoft 19303 git
root    1     systemd
root    214   containerd
root    366   dockerd
```

This identifies which Linux account owns a process.

---

# 58. LAB 41 — Find Process by Name

```bash
pgrep -a git

pgrep -a systemd
```

Actual Git process:

```text
19303 git diff -- README.md
```

Systemd examples:

```text
1 /sbin/init
50 /usr/lib/systemd/systemd-journald
85 /usr/lib/systemd/systemd-resolved
91 /usr/lib/systemd/systemd-udevd
153 /usr/lib/systemd/systemd-logind
```

---

# 59. LAB 42 — Process Details and PPID

```bash
ps -o pid,ppid,user,%cpu,%mem,stat,cmd -p 19303
```

Actual:

```text
19303 664 repsoft 0.0 0.1 T git diff -- README.md
```

Important:

```text
PID  = 19303
PPID = 664
USER = repsoft
STAT = T
```

`T` means stopped.

---

# 60. LAB 43 — Resume Process

```bash
kill -CONT 19303

ps -o pid,ppid,user,stat,cmd -p 19303
```

State changed:

```text
T → S
```

The process was resumed.

---

# 61. LAB 44 — Process Tree

```bash
pstree -p 664
```

Actual:

```text
bash(664)─┬─git(19303)───pager(19304)
          └─pstree(22056)
```

Relationship:

```text
bash
 ↓
git
 ↓
pager
```

---

# 62. LAB 45 — Process State

```bash
ps -o pid,user,stat,wchan,cmd -p 19303,19304
```

Actual:

```text
19303 repsoft S anon_p git diff -- README.md
19304 repsoft T do_sig /usr/bin/pager
```

This helps identify process state and kernel wait information.

---

# 63. LAB 46 — Kill Stuck Process

Normal termination:

```bash
kill 19303
```

The processes did not immediately disappear.

For the controlled lab:

```bash
kill -9 19303 19304
```

Validation:

```bash
ps -p 19303,19304 -o pid,user,stat,cmd
```

No rows were returned.

> In production, graceful termination should normally be preferred. `kill -9` should not be the first response.

---

# 64. LAB 47 — Zombie Process Check

```bash
ps -eo pid,ppid,user,stat,cmd |
awk '$4 ~ /^Z/ {print}'
```

Actual:

```text
No output
```

Therefore:

```text
No zombie processes detected.
```

---

# 65. LAB 48 — High CPU Investigation

```bash
ps -eo pid,user,%cpu,%mem,stat,cmd \
--sort=-%cpu | head -10
```

Actual examples:

```text
91  root 0.2 0.3 Ss  /usr/lib/systemd/systemd-udevd
214 root 0.1 1.0 Ssl /usr/bin/containerd
366 root 0.0 2.1 Ssl /usr/bin/dockerd
```

No significant CPU pressure was observed during the lab.

---

# 66. LAB 49 — Memory Usage

```bash
free -h
```

Actual:

```text
Mem:
3.8Gi total
590Mi used
2.9Gi free
500Mi buff/cache
3.2Gi available

Swap:
4.0Gi total
0B used
4.0Gi free
```

---

# 67. LAB 50 — Top Memory Processes

```bash
ps -eo pid,user,%mem,%cpu,stat,cmd \
--sort=-%mem | head -10
```

Actual examples:

```text
366 root 2.1 0.0 Ssl /usr/bin/dockerd
214 root 1.0 0.1 Ssl /usr/bin/containerd
```

---

# 68. LAB 51 — Disk Usage

```bash
df -h /
```

Actual:

```text
/dev/sdd  1007G  9.5G  947G  1% /
```

The filesystem had significant free capacity.

---

# 69. LAB 52 — Find Large `/var` Directories

```bash
sudo du -xh /var --max-depth=1 2>/dev/null |
sort -h | tail -10
```

Actual:

```text
/var/lib 4.4G
/var/log 172M
/var   4.7G
```

---

# 70. LAB 53 — Investigate `/var/lib`

```bash
sudo du -xh /var/lib --max-depth=1 2>/dev/null |
sort -h | tail -10
```

Actual major usage:

```text
/var/lib/containerd 3.2G
/var/lib/docker      1023M
/var/lib/apt         150M
/var/lib/dpkg        22M
```

This demonstrates how container runtimes can consume significant disk space.

---

# 71. LAB 54 — Inode Usage

```bash
df -i /
```

Actual:

```text
/dev/sdd
67108864 total
113944 used
66994920 free
1%
```

Important:

```text
Disk space ≠ inode capacity
```

A filesystem can have free disk space but still run out of inodes.

---

# 72. LAB 55 — Deleted-Open Files

```bash
sudo lsof +L1 2>/dev/null | head -10
```

Actual:

```text
No output
```

Therefore:

```text
No deleted-open files detected.
```

---

# 73. LAB 56 — Listening Ports

```bash
sudo ss -lntup
```

Notable listeners:

```text
DNS         → 53
chrony      → UDP 323
containerd  → TCP 33465 localhost
```

No application port such as `8080` was listening during the check.

---

# 74. LAB 57 — Network Interfaces

```bash
ip -br addr
```

Actual:

```text
lo               UNKNOWN 127.0.0.1/8
eth0             UP      172.30.53.58/20
br-0e43b500be29  DOWN    192.168.49.1/24
docker0          DOWN    172.17.0.1/16
br-5bd1a988d72e  DOWN    172.18.0.1/16
```

Primary interface:

```text
eth0
```

IP:

```text
172.30.53.58/20
```

---

# 75. LAB 58 — DNS and Connectivity

```bash
getent hosts google.com

ping -c 2 google.com
```

DNS resolution succeeded.

Actual ping:

```text
2 packets transmitted
2 received
0% packet loss
```

Latency:

```text
min/avg/max/mdev =
15.812/16.333/16.854/0.521 ms
```

Therefore external DNS and network connectivity were working.

---

# 76. LAB 59 — Routing Table

```bash
ip route
```

Actual important route:

```text
default via 172.30.48.1 dev eth0 proto kernel
```

Network:

```text
172.30.48.0/20
```

Interface:

```text
eth0
```

---

# 77. LAB 60 — Gateway Connectivity

```bash
ping -c 2 172.30.48.1
```

Actual:

```text
2 packets transmitted
0 received
100% packet loss
```

However:

```text
ping google.com
```

worked with:

```text
0% packet loss
```

## Important WSL2 Lesson

A gateway not responding to ICMP does not automatically prove that the network is broken.

The gateway may not respond to ICMP echo requests.

Always correlate:

```text
Interface
   ↓
Route
   ↓
Gateway
   ↓
DNS
   ↓
External Connectivity
```

---

# 78. Real-Time DevOps Enterprise Scenario

A typical enterprise Linux deployment environment:

```text
                    CI/CD Pipeline
                          │
                          ↓
                       Jenkins
                          │
                          ↓
                   Deployment Host
                          │
             ┌────────────┴────────────┐
             ↓                         ↓
        devopsuser                   appsvc
             │                         │
             ↓                         ↓
       Deployment Tasks          Application Process
             │
             ↓
      /opt/enterprise-app
             │
             ↓
           devops
```

User access is controlled through:

```text
Linux User
    +
UID
    +
Primary Group
    +
Supplementary Groups
    +
File Ownership
    +
Permissions
    +
sudo Policy
```

---

# 79. Enterprise User Lifecycle

```text
Employee Joins
      ↓
Create Account
      ↓
Assign UID
      ↓
Create Home Directory
      ↓
Assign Primary Group
      ↓
Assign Required Supplementary Groups
      ↓
Grant Required Application Access
      ↓
Grant sudo Only If Required
      ↓
Validate
      ↓
Role Change
      ↓
Update Group Membership
      ↓
Employee Leaves
      ↓
Disable Account
      ↓
Check Processes
      ↓
Review Owned Files
      ↓
Archive Required Data
      ↓
Delete Account
      ↓
Remove Obsolete Access
```

---

# 80. Enterprise Access Troubleshooting

When a user reports:

```text
Permission denied
```

follow:

```text
Identify User
      ↓
whoami / id
      ↓
Check File
      ↓
ls -l
      ↓
Check Path
      ↓
namei -l
      ↓
Check Groups
      ↓
groups / getent group
      ↓
Check Permissions
      ↓
stat / getfacl
      ↓
Apply Least-Privilege Fix
      ↓
Validate
```

---

# 81. Enterprise RCA Example

## Incident

Deployment engineer received:

```text
Permission denied
```

while accessing application deployment files.

## Investigation

```text
id
 ↓
ls -l
 ↓
namei -l
 ↓
groups
 ↓
getent group
```

## Root Cause

The user was not a member of the required application group.

## Resolution

```bash
sudo usermod -aG devops repsoft
```

## Validation

```bash
sudo -u repsoft test -r file
sudo -u repsoft test -w file
```

## Prevention

Use:

```text
Group-based access
+
Least privilege
+
Access reviews
+
Documented onboarding/offboarding
```

---

# 82. Process Troubleshooting Flow

For a production process issue:

```text
Application Problem
       ↓
Find Process
       ↓
ps / pgrep
       ↓
Identify Owner
       ↓
Check PID / PPID
       ↓
Check Process State
       ↓
Check CPU
       ↓
Check Memory
       ↓
Check Logs
       ↓
Take Controlled Action
       ↓
Validate
```

---

# 83. Disk Troubleshooting Flow

When an application reports:

```text
No space left on device
```

use:

```text
df -h
    ↓
Disk blocks full?
    ↓
df -i
    ↓
Inodes full?
    ↓
du
    ↓
find
    ↓
lsof +L1
    ↓
Identify Root Cause
    ↓
Controlled Cleanup
    ↓
Validate
```

---

# 84. Network Troubleshooting Flow

```text
Application Cannot Connect
          ↓
ip -br addr
          ↓
Interface UP?
          ↓
ip route
          ↓
Default Route?
          ↓
ss -lntup
          ↓
Application Listening?
          ↓
getent hosts
          ↓
DNS Working?
          ↓
ping External Host
          ↓
Validate Connectivity
```

---

# 85. Important Commands

## Identity

```bash
whoami
id
groups
```

## Account Database

```bash
getent passwd
getent group
getent shadow
```

## User Management

```bash
useradd
usermod
userdel
```

## Group Management

```bash
groupadd
groupmod
groupdel
gpasswd
```

## Password

```bash
passwd
chage
```

## Permissions

```bash
ls -l
stat
namei
```

## Processes

```bash
ps
pgrep
pstree
kill
```

## Resources

```bash
free
df
du
lsof
```

## Network

```bash
ip
ss
ping
getent
```

---

# 86. Security Best Practices

## Least Privilege

Give users only the access required.

## Group-Based Access

Prefer:

```text
Correct Group
```

instead of:

```text
chmod 777
```

## Service Accounts

Use dedicated identities:

```text
appsvc
```

and configure:

```text
/usr/sbin/nologin
```

when interactive login is not required.

## Protect Password Information

Never expose:

```text
/etc/shadow
Password hashes
Passwords
Private keys
Credentials
```

## Control sudo

Administrative access should be granted only when required.

## Review Before Deleting

Before removing a user:

```bash
ps -u username

find / -uid <UID>
```

---

# 87. Interview Questions

## Q1. What is UID?

UID is the numeric identifier assigned to a Linux user.

Example:

```text
devopsuser → UID 1001
```

Linux uses UID internally for ownership and access decisions.

---

## Q2. What is GID?

GID is the numeric identifier assigned to a Linux group.

Example:

```text
devops → GID 1001
```

---

## Q3. Primary vs Supplementary Group?

Primary group is the user's default group.

Supplementary groups provide additional access.

Example:

```text
devopsuser

Primary:
devops

Supplementary:
deploy
```

---

## Q4. `-G` vs `-aG`?

`-G` replaces the supplementary group list.

`-aG` appends a supplementary group.

Therefore when adding access I normally use:

```bash
usermod -aG group user
```

---

## Q5. What is `/etc/passwd`?

It contains account information:

```text
username
UID
GID
home directory
login shell
```

Password hashes are stored separately in `/etc/shadow`.

---

## Q6. What is `/etc/shadow`?

It contains password hashes and account aging information.

It must be protected because password hashes are sensitive security data.

---

## Q7. Why use service accounts?

Service accounts provide dedicated identities for applications.

Example:

```text
Application
     ↓
appsvc
```

This supports isolation and least privilege.

---

## Q8. Does `nologin` prevent processes?

No.

It prevents normal interactive login through that shell.

A service can still execute as that UID.

---

## Q9. How do you troubleshoot permission denied?

I start with:

```bash
id
ls -l file
namei -l path
groups
getent group groupname
```

Then determine whether the issue is:

```text
Owner
Group
Group membership
Permission bits
ACL
Parent directory
```

Then apply the minimum required fix and validate.

---

## Q10. Why avoid chmod 777?

Because it gives everyone read, write, and execute permissions.

It violates least privilege and can create security risks.

---

## Q11. What is setgid on a directory?

It causes newly created files/directories to inherit the directory's group ownership.

Useful for shared application directories.

---

## Q12. What is umask?

`umask` controls which permission bits are removed from default permissions.

For:

```text
umask = 022
```

typical results are:

```text
File      → 644
Directory → 755
```

---

## Q13. How do you check sudo access?

```bash
sudo -l -U username
```

Also:

```bash
id username
getent group sudo
```

---

## Q14. How do you safely delete a user?

First:

```bash
ps -u username
```

Then find owned files:

```bash
find / -uid UID
```

Review and archive required data.

Then disable/delete the account and remove obsolete access.

---

## Q15. How do you identify process owner?

```bash
ps -eo user,pid,cmd
```

or:

```bash
ps -o pid,user,cmd -p <PID>
```

---

# 88. Interview Scenario — Permission Denied

### Question

A deployment engineer receives permission denied while accessing `/opt/app`. What will you check?

### Answer

First I identify the effective user:

```bash
id
```

Then:

```bash
ls -ld /opt/app
namei -l /opt/app
```

Then:

```bash
groups
getent group <application-group>
```

I determine whether the issue is:

```text
wrong owner
wrong group
missing group membership
insufficient permission
ACL
parent directory permissions
```

Then I apply the least-privilege fix and validate using the affected user.

I would not immediately use `chmod 777`.

---

# 89. Interview Scenario — User Cannot Sudo

Check:

```bash
sudo -l -U username

id username

getent group sudo
```

If administrative access is genuinely required and approved:

```bash
sudo usermod -aG sudo username
```

Then validate the resulting sudo policy.

---

# 90. Interview Scenario — Application Runs as Root

### Question

Why should an application not normally run as root?

### Answer

Running an application as root increases the impact of an application vulnerability or compromise.

I prefer:

```text
Dedicated service account
        ↓
Minimum required permissions
        ↓
Correct application ownership
        ↓
No interactive login if unnecessary
        ↓
Controlled administrative access
```

Example:

```text
appsvc
```

with:

```text
/usr/sbin/nologin
```

---

# 91. Enterprise Best-Practice Model

```text
                 Linux Server
                     │
        ┌────────────┼────────────┐
        ↓            ↓            ↓
      Users        Groups      Services
        │            │            │
        ↓            ↓            ↓
       UID          GID       Service UID
        │            │            │
        └────────────┼────────────┘
                     ↓
              File Ownership
                     ↓
             Permissions / ACL
                     ↓
              Application Access
                     ↓
                  sudo
                     ↓
                 Processes
                     ↓
              Production System
```

---

# 92. Module 03 Lab Summary

| Lab | Topic                      | Status   |
| --: | -------------------------- | -------- |
|  01 | Current identity           | Complete |
|  02 | `/etc/passwd`              | Complete |
|  03 | `/etc/group`               | Complete |
|  04 | `/etc/shadow`              | Complete |
|  05 | Create users/groups        | Complete |
| 05B | Supplementary groups       | Complete |
|  06 | Shared directory           | Complete |
| 06B | Setgid                     | Complete |
|  07 | Primary group              | Complete |
|  08 | Multiple groups            | Complete |
|  09 | Password status            | Complete |
|  10 | Set password               | Complete |
|  11 | Home/shell                 | Complete |
|  12 | Service account            | Complete |
|  13 | `nologin`                  | Complete |
|  14 | Service process            | Complete |
|  15 | User deletion              | Complete |
|  16 | `-G` vs `-aG`              | Complete |
|  17 | Remove group               | Complete |
|  18 | Primary/supplementary      | Complete |
|  19 | File ownership             | Complete |
|  20 | `umask`                    | Complete |
| 20B | `umask` practice           | Complete |
|  21 | `passwd`/`chage`           | Complete |
|  22 | Lock/unlock                | Complete |
|  23 | Login shell                | Complete |
|  24 | System users               | Complete |
|  25 | UID 1000+                  | Complete |
|  26 | UID/GID mapping            | Complete |
|  27 | Group membership           | Complete |
|  28 | Home ownership             | Complete |
|  29 | Effective access           | Complete |
|  30 | sudo check                 | Complete |
|  31 | sudo group                 | Complete |
|  32 | Add sudo                   | Complete |
|  33 | Verify sudo                | Complete |
|  34 | Remove sudo                | Complete |
|  35 | Account DB                 | Complete |
|  36 | Access troubleshooting     | Complete |
|  37 | Permission troubleshooting | Complete |
|  38 | Group access fix           | Complete |
|  39 | Group write fix            | Complete |
|  40 | Process owner              | Complete |
|  41 | Process lookup             | Complete |
|  42 | PID/PPID                   | Complete |
|  43 | Resume process             | Complete |
|  44 | Process tree               | Complete |
|  45 | Process state              | Complete |
|  46 | Kill process               | Complete |
|  47 | Zombie check               | Complete |
|  48 | CPU                        | Complete |
|  49 | Memory                     | Complete |
|  50 | Top memory                 | Complete |
|  51 | Disk                       | Complete |
|  52 | `/var` usage               | Complete |
|  53 | `/var/lib` usage           | Complete |
|  54 | Inodes                     | Complete |
|  55 | Deleted-open files         | Complete |
|  56 | Listening ports            | Complete |
|  57 | Interfaces                 | Complete |
|  58 | DNS/connectivity           | Complete |
|  59 | Routing                    | Complete |
|  60 | Gateway test               | Complete |

---

# 93. Validation Checklist

```text
[✓] Users created
[✓] Users inspected
[✓] UID/GID understood
[✓] Primary groups understood
[✓] Supplementary groups understood
[✓] /etc/passwd understood
[✓] /etc/group understood
[✓] /etc/shadow understood
[✓] usermod practiced
[✓] userdel practiced
[✓] group management practiced
[✓] passwd practiced
[✓] chage practiced
[✓] Account lock/unlock practiced
[✓] Service account practiced
[✓] nologin practiced
[✓] Shared directory practiced
[✓] Setgid practiced
[✓] umask practiced
[✓] sudo access practiced
[✓] Permission troubleshooting practiced
[✓] Process ownership practiced
[✓] Process troubleshooting practiced
[✓] CPU troubleshooting practiced
[✓] Memory troubleshooting practiced
[✓] Disk troubleshooting practiced
[✓] Inode troubleshooting practiced
[✓] Network troubleshooting practiced
[✓] DNS troubleshooting practiced
[✓] Routing troubleshooting practiced
[✓] Enterprise RCA practiced
[✓] Interview scenarios practiced
```

---

# 94. Git Documentation Workflow

All completed Linux practice should be preserved in the repository.

```text
Practice
   ↓
Capture Output
   ↓
Understand
   ↓
Document
   ↓
Troubleshoot
   ↓
Validate
   ↓
Git Commit
   ↓
Git Push
```

Check:

```bash
git status
```

Review:

```bash
git diff
```

Stage:

```bash
git add 03-users-and-groups/README.md
```

Commit:

```bash
git commit -m \
"LINUX-003: add Linux users and groups enterprise lab"
```

Push:

```bash
git push origin main
```

---

# 95. Final Enterprise Takeaway

Linux user and group management is not simply about creating users.

In a real DevOps environment it connects:

```text
Identity
   ↓
UID/GID
   ↓
Groups
   ↓
Authentication
   ↓
Authorization
   ↓
File Ownership
   ↓
Permissions
   ↓
Service Accounts
   ↓
sudo
   ↓
Processes
   ↓
Applications
   ↓
Security
   ↓
Production Troubleshooting
```

The most important production principle is:

> **Investigate first, apply the minimum required access, validate the result, and document the change.**

---

# 96. Module 03 Status

```text
Module:
03 — Linux Users and Groups

Labs:
60

Environment:
Ubuntu LTS / WSL2

Status:
COMPLETED

Documentation:
COMPLETED

Git:
READY FOR COMMIT

Next Module:
04 — Linux Permissions and ACL
```

---

````

**Now bro, don’t create anything else.** Just save this as:

```text
~/PROJECT/02-Linux/linux-enterprise-lab/03-users-and-groups/README.md
````

Then run:

```bash
git status
```


