# Module 01 — Linux Fundamentals

> **Project:** Linux Enterprise Lab
> **Module:** 01 — Linux Fundamentals
> **Level:** Enterprise / DevOps / Senior Interview Preparation
> **Environment:** Ubuntu 26.04.1 LTS on WSL2
> **Shell:** Bash

---

# 1. Business Requirement

Linux is the foundation of most DevOps and cloud environments.

Production workloads commonly run on Linux servers, including:

* Application servers
* Web servers
* Database servers
* Jenkins servers
* Docker hosts
* Kubernetes nodes
* Monitoring servers
* Logging servers
* CI/CD infrastructure
* Bastion hosts
* Cloud virtual machines

A DevOps engineer must understand Linux beyond basic commands.

The engineer should be able to:

1. Understand the Linux environment.
2. Navigate the filesystem.
3. Understand users and processes.
4. Understand environment variables.
5. Understand command resolution.
6. Understand exit status.
7. Investigate executable files and symbolic links.
8. Troubleshoot command failures.
9. Understand how Linux concepts affect CI/CD systems.
10. Explain Linux concepts confidently in technical interviews.

---

# 2. Module Objective

The objective of this module is to build strong Linux fundamentals through hands-on enterprise-style practice.

The learning approach is:

```text
Concept
   ↓
Command
   ↓
Hands-On Practice
   ↓
Observe Output
   ↓
Understand Why
   ↓
Document Evidence
   ↓
Troubleshoot
   ↓
Connect to DevOps
   ↓
Interview Preparation
```

---

# 3. Learning Objectives

After completing this module, we should understand:

* Linux operating system basics
* Linux kernel
* Shell
* Bash
* Linux distributions
* Server orientation
* Filesystem basics
* Absolute paths
* Relative paths
* Environment variables
* `$PATH`
* Command discovery
* Aliases
* Shell built-ins
* Executables
* Exit status
* `$?`
* `true`
* `false`
* `man`
* `--help`
* Symbolic links
* ELF executables
* Enterprise troubleshooting mindset

---

# 4. What Is Linux?

Linux is an open-source operating system kernel.

In everyday conversation, people commonly use the term "Linux" to refer to a complete operating system distribution built around the Linux kernel.

Examples:

* Ubuntu
* Debian
* Red Hat Enterprise Linux
* Rocky Linux
* AlmaLinux
* Amazon Linux
* SUSE Linux Enterprise

Linux is heavily used in enterprise infrastructure because it provides:

* Stability
* Automation capabilities
* Strong networking support
* Security controls
* Process management
* Flexible configuration
* Excellent command-line tooling
* Strong cloud support

---

# 5. Linux Architecture — High Level

A simplified Linux architecture looks like this:

```text
+--------------------------------------------------+
|              Applications                        |
| Jenkins | Docker | Nginx | Java | Python       |
+--------------------------------------------------+
                     |
                     ↓
+--------------------------------------------------+
|              Shell / User Space                 |
| Bash | CLI Tools | Utilities                    |
+--------------------------------------------------+
                     |
                     ↓
+--------------------------------------------------+
|                 Linux Kernel                     |
| Process | Memory | Filesystem | Network | I/O  |
+--------------------------------------------------+
                     |
                     ↓
+--------------------------------------------------+
|                 Hardware                        |
| CPU | Memory | Disk | Network                   |
+--------------------------------------------------+
```

The kernel is responsible for interacting with hardware and providing core operating-system functionality.

The shell provides an interface for users and scripts to interact with the operating system.

---

# 6. Kernel

The Linux kernel is the core component of the operating system.

It manages resources such as:

* CPU
* Memory
* Processes
* Filesystems
* Networking
* Devices
* System calls

For example:

```text
Jenkins
   ↓
Java
   ↓
Linux system calls
   ↓
Linux kernel
   ↓
CPU / Memory / Disk
```

A DevOps engineer does not normally interact directly with the kernel.

Instead:

```text
Engineer
   ↓
Bash
   ↓
Linux commands
   ↓
System calls
   ↓
Kernel
```

---

# 7. Shell

A shell provides a command-line interface between the user and the operating system.

Examples:

* Bash
* Zsh
* Fish
* Sh
* Ksh

In this lab, we are using Bash.

Check the current shell:

```bash
echo $SHELL
```

Expected:

```text
/bin/bash
```

---

# 8. Bash

Bash stands for:

```text
Bourne Again Shell
```

Bash provides:

* Command execution
* Variables
* Environment variables
* Functions
* Conditions
* Loops
* Pipelines
* Redirection
* Exit status handling
* Shell scripting

Example:

```bash
NAME="Linux"
echo "Hello $NAME"
```

Bash is extremely important in DevOps automation.

Example:

```text
Jenkins
   ↓
Bash script
   ↓
Docker build
   ↓
Security scan
   ↓
Deployment
```

---

# 9. Linux Distributions

A Linux distribution combines the Linux kernel with system utilities, package management, libraries, and other components.

Examples:

| Distribution | Common Enterprise Usage              |
| ------------ | ------------------------------------ |
| Ubuntu       | Cloud / DevOps / Application Servers |
| RHEL         | Enterprise environments              |
| Rocky Linux  | RHEL-compatible environments         |
| Amazon Linux | AWS environments                     |
| Debian       | Servers / Infrastructure             |
| SUSE         | Enterprise workloads                 |

For this lab we use:

```text
Ubuntu 26.04.1 LTS
```

---

# 10. Enterprise Server Orientation

Before troubleshooting a Linux server, first understand where you are and what system you are working on.

Important commands:

```bash
whoami
hostname
uname -a
cat /etc/os-release
uptime
pwd
echo $SHELL
```

These commands answer:

```text
Who am I?
     ↓
Which server?
     ↓
Which kernel?
     ↓
Which OS?
     ↓
How long has it been running?
     ↓
Where am I?
     ↓
Which shell am I using?
```

---

# 11. Command: whoami

Shows the current user.

```bash
whoami
```

Example:

```text
repsoft
```

Enterprise usage:

When troubleshooting permissions, first confirm which user is executing the command.

---

# 12. Command: hostname

Shows the system hostname.

```bash
hostname
```

Example:

```text
DESKTOP-6FV4JUU
```

Enterprise usage:

Useful when working across multiple servers.

Example:

```text
jenkins-server
app-server
db-server
monitoring-server
```

---

# 13. Command: uname

Shows system and kernel information.

```bash
uname -a
```

Example output from this lab:

```text
Linux DESKTOP-6FV4JUU 6.18.33.1-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Fri Jun 5 01:12:21 UTC 2026 x86_64 GNU/Linux
```

Important information:

```text
Linux
   ↓
Hostname
   ↓
Kernel version
   ↓
Kernel build information
   ↓
Architecture
```

Architecture:

```text
x86_64
```

---

# 14. Command: /etc/os-release

Shows operating-system information.

```bash
cat /etc/os-release
```

Actual environment:

```text
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04.1 LTS (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
```

Enterprise usage:

Before installing packages or troubleshooting compatibility, identify the OS.

For example:

```text
Ubuntu
    ↓
apt

RHEL
    ↓
dnf

Amazon Linux
    ↓
dnf
```

---

# 15. Command: uptime

Shows how long the system has been running and the load average.

```bash
uptime
```

Actual output:

```text
04:31:07 up 1:38, 1 user, load average: 0.02, 0.02, 0.00
```

The three load-average values generally represent:

```text
1 minute
5 minutes
15 minutes
```

The values from our environment were:

```text
0.02
0.02
0.00
```

These indicate very low load at the time of the test.

---

# 16. Command: pwd

Shows the current working directory.

```bash
pwd
```

Actual output:

```text
/home/repsoft/PROJECT/02-Linux/linux-enterprise-lab/01-linux-fundamentals
```

Enterprise usage:

Always know where you are before:

* Editing files
* Removing files
* Running scripts
* Deploying configuration
* Changing permissions

---

# 17. Command: echo $SHELL

Shows the user's configured shell.

```bash
echo $SHELL
```

Actual result:

```text
/bin/bash
```

---

# 18. Absolute Path

An absolute path starts from the filesystem root `/`.

Example:

```text
/home/repsoft/PROJECT/02-Linux/linux-enterprise-lab
```

It does not depend on the current directory.

Example:

```bash
cd /home/repsoft/PROJECT/02-Linux/linux-enterprise-lab
```

---

# 19. Relative Path

A relative path is interpreted from the current directory.

Example:

```bash
cd 01-linux-fundamentals
```

If the current directory is:

```text
/home/repsoft/PROJECT/02-Linux/linux-enterprise-lab
```

then:

```text
01-linux-fundamentals
```

refers to:

```text
/home/repsoft/PROJECT/02-Linux/linux-enterprise-lab/01-linux-fundamentals
```

---

# 20. Environment Variables

Environment variables are key-value pairs made available to processes.

Examples:

```bash
echo $HOME
echo $USER
echo $SHELL
echo $PATH
echo $PWD
echo $OLDPWD
echo $LANG
echo $TERM
```

---

# 21. Important Environment Variables

## HOME

```bash
echo $HOME
```

Actual:

```text
/home/repsoft
```

Represents the user's home directory.

---

## USER

```bash
echo $USER
```

Actual:

```text
repsoft
```

Represents the current username.

---

## SHELL

```bash
echo $SHELL
```

Actual:

```text
/bin/bash
```

---

## PWD

```bash
echo $PWD
```

Shows the current working directory.

---

## OLDPWD

```bash
echo $OLDPWD
```

Usually contains the previous working directory.

---

## PATH

```bash
echo $PATH
```

The `PATH` variable tells the shell where to search for executable commands.

Our actual PATH included:

```text
/usr/local/sbin
/usr/local/bin
/usr/sbin
/usr/bin
/sbin
/bin
/usr/games
/usr/local/games
/usr/lib/wsl/lib
...
```

Because this is WSL2, Windows directories were also visible through `/mnt/c/...`.

---

# 22. Understanding PATH

Suppose we execute:

```bash
ls
```

The shell needs to find the executable.

Simplified process:

```text
ls
 ↓
Check aliases / shell resolution
 ↓
Search PATH
 ↓
Find executable
 ↓
Execute
```

Example PATH:

```text
/usr/local/bin:/usr/bin:/bin
```

The shell searches directories in order.

---

# 23. Why PATH Matters in DevOps

PATH problems are common in:

* Jenkins
* Cron
* Docker
* CI/CD
* Bash scripts
* SSH sessions
* Systemd services

Example:

```text
Developer terminal
      ↓
PATH contains Java
      ↓
java works
```

But:

```text
Jenkins
      ↓
Different environment
      ↓
JAVA_HOME/PATH missing
      ↓
java: command not found
```

This is why:

> "It works on my terminal" does not always mean it will work in Jenkins.

---

# 24. Command Environment

Practice:

```bash
env | sort
```

This displays environment variables.

Our environment included variables such as:

```text
HOME=/home/repsoft
USER=repsoft
SHELL=/bin/bash
PWD=/home/repsoft/PROJECT/02-Linux/linux-enterprise-lab/01-linux-fundamentals
SHLVL=1
LANG=C.UTF-8
TERM=xterm-256color
WSL_DISTRO_NAME=Ubuntu
```

WSL-specific variables were also present.

---

# 25. Child Shell and Environment Inheritance

We tested:

```bash
bash -c 'echo "USER=$USER"; echo "HOME=$HOME"; echo "SHELL=$SHELL"; echo "PWD=$PWD"'
```

Result:

```text
USER=repsoft
HOME=/home/repsoft
SHELL=/bin/bash
PWD=/home/repsoft/PROJECT/02-Linux/linux-enterprise-lab/01-linux-fundamentals
```

This demonstrates that child processes can inherit environment variables from their parent process.

---

# 26. SHLVL

Check:

```bash
echo $SHLVL
```

Our current shell:

```text
1
```

Child Bash:

```bash
bash -c 'echo $SHLVL'
```

Result:

```text
2
```

Concept:

```text
Current Bash
   |
   +---- child Bash
             |
             SHLVL increases
```

---

# 27. Command Resolution

Linux does not simply "run a command name."

The shell determines what the command refers to.

Useful commands:

```bash
which ls
command -v ls
type ls
type -a ls
alias ls
command -V ls
```

These commands can reveal:

* Alias
* Shell builtin
* Function
* Executable
* Multiple executable locations

---

# 28. which

Example:

```bash
which ls
```

Our environment returned:

```text
/usr/bin/ls
```

`which` searches for executable commands in PATH.

However, it does not provide the complete shell command-resolution picture.

---

# 29. command -v

Example:

```bash
command -v ls
```

Our result:

```text
alias ls='ls --color=auto'
```

This is important.

The shell resolves `ls` to an alias before directly executing the executable.

---

# 30. type

Example:

```bash
type ls
```

Result:

```text
ls is aliased to `ls --color=auto'
```

For Bash:

```bash
type cd
```

Result:

```text
cd is a shell builtin
```

And:

```bash
type echo
```

Result:

```text
echo is a shell builtin
```

---

# 31. Why cd Is a Shell Builtin

Consider:

```bash
cd /tmp
```

The current working directory belongs to the current shell process.

If `cd` were executed as a separate child process:

```text
Bash
  |
  +---- child process
          |
          cd /tmp
          |
          exits
```

The parent Bash directory would not change.

Therefore Bash provides `cd` as a shell builtin.

---

# 32. type -a

We ran:

```bash
type -a ls
```

Actual result:

```text
alias ls='ls --color=auto'
ls is /usr/bin/ls
ls is /bin/ls
```

This tells us:

```text
ls
 |
 +-- alias
 |
 +-- /usr/bin/ls
 |
 +-- /bin/ls
```

---

# 33. alias Investigation

We ran:

```bash
alias ls
```

Result:

```text
alias ls='ls --color=auto'
```

Therefore when we type:

```bash
ls
```

Bash first expands the alias:

```text
ls
 ↓
ls --color=auto
```

---

# 34. command -V

We ran:

```bash
command -V ls
```

Result:

```text
ls is aliased to `ls --color=auto'
```

And:

```bash
command -V cd
```

Result:

```text
cd is a shell builtin
```

---

# 35. Interview Comparison — which vs command -v vs type

| Command      | Purpose                                                          |
| ------------ | ---------------------------------------------------------------- |
| `which`      | Finds executable in PATH                                         |
| `command -v` | Shows how current shell resolves a command                       |
| `type`       | Shows whether command is alias, builtin, function, or executable |
| `type -a`    | Shows all known command resolutions                              |

Senior interview answer:

> I prefer `type` or `command -v` when troubleshooting command resolution because they reflect the shell's actual resolution behavior, including aliases and builtins. `which` is useful for locating executables in PATH, but it is not a complete description of Bash command resolution.

---

# 36. Exit Status

Every command returns an exit status.

Check it with:

```bash
echo $?
```

General convention:

```text
0     = success
non-0 = failure or another defined condition
```

Important:

The exact meaning of a non-zero status depends on the command.

---

# 37. Successful Command

We ran:

```bash
ls
echo $?
```

Result:

```text
README.md
0
```

Therefore:

```text
ls
 ↓
Success
 ↓
Exit status = 0
```

---

# 38. Failed Command

We ran:

```bash
ls /does-not-exist
echo $?
```

Output:

```text
ls: cannot access '/does-not-exist': No such file or directory
2
```

The command failed and returned:

```text
2
```

The value `2` is a command-specific non-zero status from `ls`.

---

# 39. true

We ran:

```bash
true
echo $?
```

Result:

```text
0
```

`true` intentionally returns success.

---

# 40. false

We ran:

```bash
false
echo $?
```

Result:

```text
1
```

`false` intentionally returns a non-zero status.

---

# 41. Important Mistake During Practice

We initially entered:

```bash
$?
```

instead of:

```bash
echo $?
```

The shell interpreted `$?` as command input after expansion.

The result was:

```text
0: command not found
```

The lesson:

```text
$?
```

is a shell variable.

It is not a standalone command.

Correct:

```bash
echo $?
```

---

# 42. Why Exit Status Matters in DevOps

Exit status is extremely important in automation.

Example:

```bash
./deploy.sh

if [ $? -ne 0 ]; then
    echo "Deployment failed"
    exit 1
fi
```

CI/CD systems depend heavily on exit codes.

Example:

```text
Jenkins
   ↓
Run test
   ↓
Exit status 0
   ↓
Continue pipeline
```

But:

```text
Jenkins
   ↓
Run test
   ↓
Exit status 1
   ↓
Pipeline fails
```

This is why Bash commands cannot be treated as successful merely because they produced output.

---

# 43. `$?` Must Be Checked Immediately

Example:

```bash
ls /does-not-exist
echo $?
```

Correct.

But:

```bash
ls /does-not-exist
echo "Something"
echo $?
```

The final `$?` refers to the `echo "Something"` command, not `ls`.

Therefore:

> Always inspect `$?` immediately after the command you are testing.

---

# 44. Command Help

Linux commands commonly provide help through:

```bash
command --help
```

Example:

```bash
ls --help
```

This displays usage information and supported options.

---

# 45. man Pages

Another common method:

```bash
man ls
```

The `man` command provides manual pages.

Typical workflow:

```text
Need command
    ↓
command --help
    ↓
Need more detail
    ↓
man command
```

---

# 46. ls Options Practiced

We practiced:

```bash
ls -l
ls -a
ls -h
ls -R
ls -i
ls -S
ls -t
ls -lah
```

---

# 47. ls -l

Command:

```bash
ls -l
```

Actual output:

```text
total 12
-rw-r--r-- 1 repsoft repsoft 11090 Sep 20 04:27 README.md
```

Important fields:

```text
-rw-r--r-- 
     ↓
permissions

1
↓
link count

repsoft
↓
owner

repsoft
↓
group

11090
↓
size

Sep 20 04:27
↓
timestamp

README.md
↓
filename
```

---

# 48. ls -a

Command:

```bash
ls -a
```

Output:

```text
.
..
README.md
```

It shows hidden files/directories.

Important:

```text
.
```

means current directory.

```text
..
```

means parent directory.

---

# 49. ls -h

Human-readable sizes.

```bash
ls -h
```

Useful when combined with `-l`:

```bash
ls -lh
```

---

# 50. ls -R

Recursive listing:

```bash
ls -R
```

This lists contents of directories recursively.

Useful for exploring directory trees.

---

# 51. ls -i

Shows inode numbers.

```bash
ls -i
```

Our output:

```text
63592 README.md
```

An inode contains filesystem metadata associated with a file.

---

# 52. ls -S

Sort by file size:

```bash
ls -S
```

Useful when identifying large files.

---

# 53. ls -t

Sort by modification time:

```bash
ls -t
```

Useful during troubleshooting when looking for recently modified files.

---

# 54. ls -lah

We practiced:

```bash
ls -lah
```

Actual output:

```text
total 20K
drwxr-xr-x  2 repsoft repsoft 4.0K Sep 20 04:27 .
drwxr-xr-x 22 repsoft repsoft 4.0K Sep 20 04:18 ..
-rw-r--r--  1 repsoft repsoft  11K Sep 20 04:27 README.md
```

This combines:

```text
-l = long listing
-a = all files
-h = human-readable sizes
```

---

# 55. Symbolic Links

A symbolic link is a filesystem entry that points to another path.

Example:

```text
/bin/ls
   ↓
symbolic link
   ↓
target executable
```

Symbolic links are common in Linux.

They are heavily used for:

* Version management
* Application installations
* Java
* Python
* Node.js
* System commands
* Configuration paths

---

# 56. Investigating /bin/ls

We checked:

```bash
ls -li /usr/bin/ls /bin/ls
```

Actual output:

```text
1898 lrwxrwxrwx 1 root root 29 Mar 30 16:50 /bin/ls -> ../lib/cargo/bin/coreutils/ls
1898 lrwxrwxrwx 1 root root 29 Mar 30 16:50 /usr/bin/ls -> ../lib/cargo/bin/coreutils/ls
```

---

# 57. Understanding lrwxrwxrwx

The first character:

```text
l
```

means:

```text
symbolic link
```

Therefore:

```text
lrwxrwxrwx
^
|
symbolic link
```

The entries point to:

```text
../lib/cargo/bin/coreutils/ls
```

---

# 58. Why /bin and /usr/bin Can Point to the Same Place

In our environment:

```text
/bin/ls
```

and:

```text
/usr/bin/ls
```

are symbolic links.

Both point toward the same executable location.

Linux systems can use filesystem layouts where `/bin` and `/usr/bin` are integrated or linked.

Do not assume that `/bin` and `/usr/bin` are always independent directories containing separate copies of every executable.

Always inspect the actual system when troubleshooting.

---

# 59. readlink

We used:

```bash
readlink -f /bin/ls
```

Actual result:

```text
/usr/lib/cargo/bin/coreutils/ls
```

This resolves the symbolic link to its canonical path.

---

# 60. Relative Symlink Target

`ls -l` showed:

```text
/bin/ls -> ../lib/cargo/bin/coreutils/ls
```

This is a relative symbolic-link target.

When resolved from `/bin`, the final canonical path becomes:

```text
/usr/lib/cargo/bin/coreutils/ls
```

This demonstrates why symbolic-link targets should be interpreted relative to the link's directory.

---

# 61. Inspecting the Target

We ran:

```bash
ls -l /lib/cargo/bin/coreutils/ls
```

Output:

```text
-rwxr-xr-x 115 root root 11352352 Apr 16 12:41 /lib/cargo/bin/coreutils/ls
```

The file has executable permissions.

---

# 62. file Command

We ran:

```bash
file /lib/cargo/bin/coreutils/ls
```

Output:

```text
/lib/cargo/bin/coreutils/ls: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=3d35b26ede5ed84094cb43b61d3b9f01b9ff41f7, for GNU/Linux 3.2.0, stripped
```

Important discovery:

```text
ELF 64-bit
x86-64
PIE executable
dynamically linked
```

ELF means:

```text
Executable and Linkable Format
```

It is a common executable format on Linux.

---

# 63. ls Implementation in This Environment

We ran:

```bash
/usr/bin/ls --version
```

Actual result:

```text
ls (uutils coreutils) 0.8.0
```

Therefore, our particular Ubuntu environment uses:

```text
uutils coreutils
```

for this `ls` implementation.

This is an important environment-specific observation.

Do not blindly assume that every Linux machine has exactly the same implementation of a command.

---

# 64. Command Resolution — Final Investigation

We ran:

```bash
command -v ls
```

Result:

```text
alias ls='ls --color=auto'
```

Then:

```bash
type -a ls
```

Result:

```text
ls is aliased to `ls --color=auto'
ls is /usr/bin/ls
ls is /bin/ls
```

Therefore our command-resolution chain is approximately:

```text
User types:
    ls
     |
     ↓
Bash checks command resolution
     |
     ↓
Alias found
     |
     ↓
ls --color=auto
     |
     ↓
Executable resolution
     |
     +---- /usr/bin/ls
     |
     +---- /bin/ls
     |
     ↓
Symbolic link
     |
     ↓
/usr/lib/cargo/bin/coreutils/ls
     |
     ↓
ELF executable
     |
     ↓
Linux kernel
```

This was one of the most useful investigations in this module.

---

# 65. Enterprise Troubleshooting Pattern

When a command behaves unexpectedly, investigate in this order:

```bash
type command
command -v command
type -a command
echo $PATH
```

For an executable path:

```bash
readlink -f /path/to/executable
```

Then:

```bash
file /path/to/executable
```

Example:

```bash
type -a ls
command -v ls
echo $PATH
readlink -f /usr/bin/ls
file "$(readlink -f /usr/bin/ls)"
```

This can reveal:

* Aliases
* Multiple versions
* PATH problems
* Symbolic links
* Unexpected binaries
* Different implementations

---

# 66. Enterprise Scenario — Jenkins

Imagine Jenkins reports:

```text
java: command not found
```

Developer says:

> Java works on my terminal.

A DevOps engineer should investigate:

```bash
echo $PATH
echo $JAVA_HOME
command -v java
type -a java
```

Then:

```bash
readlink -f "$(command -v java)"
```

And:

```bash
java -version
```

Possible root cause:

```text
Developer Shell
     ↓
JAVA_HOME configured
     ↓
PATH configured
     ↓
java works

Jenkins Environment
     ↓
JAVA_HOME missing
     ↓
PATH different
     ↓
java not found
```

---

# 67. Enterprise Scenario — Wrong Python Version

Suppose:

```bash
python3 --version
```

returns an unexpected version.

Investigate:

```bash
command -v python3
type -a python3
echo $PATH
readlink -f "$(command -v python3)"
python3 --version
```

Possible situation:

```text
/usr/bin/python3
        |
        ↓
symbolic link
        |
        ↓
different Python implementation/version
```

This is a practical production troubleshooting technique.

---

# 68. Enterprise Scenario — Script Works Manually but Fails in Cron

Developer runs:

```bash
./backup.sh
```

It works.

Cron runs:

```text
command not found
```

Potential reason:

```text
Interactive shell
      ↓
Full PATH
      ↓
Command found

Cron
      ↓
Different environment
      ↓
Different PATH
      ↓
Command not found
```

Troubleshooting:

```bash
echo $PATH
command -v command
```

Also use absolute paths inside production scripts when appropriate.

Example:

```bash
/usr/bin/docker
/usr/bin/systemctl
/usr/bin/curl
```

---

# 69. Hands-On Lab Summary

## Lab 01 — Server Orientation

Commands practiced:

```bash
whoami
hostname
uname -a
cat /etc/os-release
uptime
pwd
echo $SHELL
```

Status:

```text
COMPLETE
```

---

## Lab 02 — Environment Variables

Commands practiced:

```bash
echo $HOME
echo $USER
echo $SHELL
echo $PATH
env | sort
bash -c 'echo "USER=$USER"; echo "HOME=$HOME"; echo "SHELL=$SHELL"; echo "PWD=$PWD"'
echo $SHLVL
bash -c 'echo $SHLVL'
```

Status:

```text
COMPLETE
```

---

## Lab 03 — PATH / Command Resolution

Commands practiced:

```bash
which ls
which bash
which cat
command -v ls
command -v bash
command -v python3
type ls
type cd
type echo
type -a ls
alias ls
command -V ls
command -V cd
```

Status:

```text
COMPLETE
```

---

## Lab 04 — Exit Status

Commands practiced:

```bash
ls
echo $?

ls /does-not-exist
echo $?

true
echo $?

false
echo $?

ls /does-not-exist
echo "Exit status was: $?"
```

Status:

```text
COMPLETE
```

---

## Lab 05 — Command Discovery and Help

Commands practiced:

```bash
command -v ls
command -v bash
command -v python3

ls --help
man ls

ls -l
ls -a
ls -h
ls -R
ls -i
ls -S
ls -t
ls -lah
```

Status:

```text
COMPLETE
```

---

## Lab 05A — Symlink Investigation

Commands practiced:

```bash
ls -li /usr/bin/ls /bin/ls
ls -l /lib/cargo/bin/coreutils/ls
file /lib/cargo/bin/coreutils/ls
readlink -f /bin/ls
/usr/bin/ls --version
command -v ls
type -a ls
```

Status:

```text
COMPLETE
```

---

# 70. Actual Lab Evidence — Environment

Environment:

```text
User:
repsoft

Hostname:
DESKTOP-6FV4JUU

OS:
Ubuntu 26.04.1 LTS

Kernel:
6.18.33.1-microsoft-standard-WSL2

Architecture:
x86_64

Shell:
/bin/bash
```

Current working directory:

```text
/home/repsoft/PROJECT/02-Linux/linux-enterprise-lab/01-linux-fundamentals
```

---

# 71. Actual Lab Evidence — Environment Variables

Actual values observed:

```text
HOME=/home/repsoft
USER=repsoft
SHELL=/bin/bash
LANG=C.UTF-8
TERM=xterm-256color
WSL_DISTRO_NAME=Ubuntu
```

Current shell:

```text
SHLVL=1
```

Child shell:

```text
SHLVL=2
```

This demonstrated environment inheritance.

---

# 72. Actual Lab Evidence — PATH

The environment PATH contained Linux paths such as:

```text
/usr/local/sbin
/usr/local/bin
/usr/sbin
/usr/bin
/sbin
/bin
```

It also contained Windows-mounted paths such as:

```text
/mnt/c/WINDOWS/system32
/mnt/c/WINDOWS
/mnt/c/Program Files/Git/cmd
```

This is expected in the WSL environment because Linux and Windows integration exposes Windows paths.

---

# 73. Actual Lab Evidence — Command Resolution

Observed:

```text
which ls
/usr/bin/ls
```

But:

```text
command -v ls
alias ls='ls --color=auto'
```

And:

```text
type ls
ls is aliased to `ls --color=auto'
```

This demonstrates an important difference between executable lookup and shell command resolution.

---

# 74. Actual Lab Evidence — Exit Status

Successful command:

```bash
ls
```

Result:

```text
0
```

Failed command:

```bash
ls /does-not-exist
```

Result:

```text
2
```

`true`:

```text
0
```

`false`:

```text
1
```

---

# 75. Actual Lab Evidence — Symlink

Observed:

```text
/bin/ls -> ../lib/cargo/bin/coreutils/ls
/usr/bin/ls -> ../lib/cargo/bin/coreutils/ls
```

Canonical resolution:

```text
/usr/lib/cargo/bin/coreutils/ls
```

Executable type:

```text
ELF 64-bit LSB pie executable
```

Implementation version:

```text
ls (uutils coreutils) 0.8.0
```

---

# 76. Troubleshooting Lesson — `$?`

Problem:

```bash
$?
```

Result:

```text
0: command not found
```

Root cause:

`$?` is a shell variable, not a command.

Correct usage:

```bash
echo $?
```

Lesson:

> Understand shell syntax before interpreting the output.

---

# 77. Troubleshooting Lesson — Command Resolution

Problem:

```text
I typed ls, but which executable is actually running?
```

Investigation:

```bash
command -v ls
type -a ls
```

Result:

```text
alias ls='ls --color=auto'
ls is /usr/bin/ls
ls is /bin/ls
```

Then:

```bash
readlink -f /bin/ls
```

Result:

```text
/usr/lib/cargo/bin/coreutils/ls
```

Lesson:

> When command behavior is unexpected, investigate aliases, PATH, symlinks, and the actual executable.

---

# 78. Enterprise Troubleshooting Checklist

When a command is not behaving as expected:

```text
1. Who am I?
      ↓
whoami

2. Where am I?
      ↓
pwd

3. What OS?
      ↓
cat /etc/os-release

4. What shell?
      ↓
echo $SHELL

5. What PATH?
      ↓
echo $PATH

6. How is the command resolved?
      ↓
type command
command -v command

7. Are there multiple versions?
      ↓
type -a command

8. Is it a symbolic link?
      ↓
readlink -f /path/to/command

9. What kind of executable is it?
      ↓
file /path/to/command

10. Did the command succeed?
      ↓
echo $?
```

---

# 79. Linux Troubleshooting Mindset

Do not immediately change configuration.

First collect evidence.

Bad troubleshooting:

```text
Problem
  ↓
Change random configuration
  ↓
Restart server
  ↓
Hope it works
```

Better approach:

```text
Problem
  ↓
Observe
  ↓
Collect evidence
  ↓
Identify symptom
  ↓
Find root cause
  ↓
Apply targeted fix
  ↓
Validate
  ↓
Document RCA
```

---

# 80. DevOps Connection

Linux fundamentals directly support:

```text
Git
 ↓
Jenkins
 ↓
Maven
 ↓
Docker
 ↓
Kubernetes
 ↓
Terraform
 ↓
AWS
 ↓
Monitoring
 ↓
Production Troubleshooting
```

Examples:

### Git

Git commands run on Linux environments.

### Jenkins

Jenkins executes shell commands and uses environment variables.

### Docker

Docker containers depend heavily on Linux kernel capabilities.

### Kubernetes

Kubernetes nodes commonly run Linux.

### Terraform

Terraform CLI executes on Linux and interacts with environment variables and credentials.

### AWS

Many EC2 workloads run Linux.

---

# 81. Senior DevOps Interview Questions

## Q1. What is Linux?

**Answer:**

> Linux is an open-source operating-system kernel. In practice, the term Linux is commonly used for distributions built around that kernel. Linux is widely used for servers, cloud infrastructure, containers, Kubernetes nodes, and DevOps environments.

---

## Q2. What is the Linux kernel?

**Answer:**

> The Linux kernel is the core of the operating system. It manages CPU, memory, processes, filesystems, networking, devices, and system calls. Applications normally interact with the kernel through system calls rather than directly accessing hardware.

---

## Q3. What is a shell?

**Answer:**

> A shell provides a command-line interface between the user and the operating system. Bash is one of the most commonly used shells in Linux and is heavily used for automation and DevOps scripting.

---

## Q4. What is Bash?

**Answer:**

> Bash stands for Bourne Again Shell. It provides command execution, variables, environment variables, conditions, loops, pipelines, redirection, exit-status handling, and scripting capabilities.

---

## Q5. What is PATH?

**Answer:**

> PATH is an environment variable containing a list of directories where the shell searches for executable commands. PATH differences are a common cause of "command not found" issues in Jenkins, cron, systemd, and SSH environments.

---

## Q6. Difference between which and command -v?

**Answer:**

> `which` is mainly used to locate an executable in PATH. `command -v` asks the current shell how it resolves the command, so it can reveal aliases and shell builtins as well as executable paths.

---

## Q7. Difference between command -v and type?

**Answer:**

> Both can help investigate command resolution. `type` explicitly identifies the command type such as alias, builtin, function, or executable, while `type -a` can show multiple resolutions.

---

## Q8. Why is cd a shell builtin?

**Answer:**

> `cd` needs to change the current working directory of the current shell process. If it ran only in a child process, the parent shell's working directory would not change. Therefore Bash implements `cd` as a shell builtin.

---

## Q9. What is exit status?

**Answer:**

> Exit status is the numeric status returned by a command. By convention, zero normally indicates success and non-zero indicates failure or another defined condition. CI/CD systems use exit codes to determine whether steps should continue or fail.

---

## Q10. What does `$?` mean?

**Answer:**

> `$?` contains the exit status of the most recently executed command. It should be checked immediately because executing another command changes the value.

---

## Q11. What is a symbolic link?

**Answer:**

> A symbolic link is a filesystem entry that points to another path. Symbolic links are commonly used for application versions, command paths, and configuration management.

---

## Q12. How do you find where a command really points?

**Answer:**

> I first use `type` or `command -v` to understand shell resolution. If I have an executable path, I use `readlink -f` to resolve symbolic links and `file` to inspect the actual executable.

Example:

```bash
type -a ls
readlink -f /usr/bin/ls
file "$(readlink -f /usr/bin/ls)"
```

---

## Q13. Why might a command work manually but fail in Jenkins?

**Answer:**

> The Jenkins process may have a different environment from my interactive shell. PATH, JAVA_HOME, credentials, working directory, user permissions, and shell initialization can all be different. I would compare the Jenkins environment with the interactive environment rather than assuming the application itself is broken.

---

## Q14. How would you troubleshoot `command not found`?

**Answer:**

```bash
whoami
pwd
echo $PATH
type command
command -v command
type -a command
```

Then verify the actual installation and executable path.

---

## Q15. How would you troubleshoot the wrong version of a command?

**Answer:**

```bash
type -a command
command -v command
echo $PATH
readlink -f "$(command -v command)"
command --version
```

This can reveal multiple installed versions, aliases, PATH ordering, or symbolic links.

---

# 82. Production Incident Example

## Incident

Jenkins pipeline reports:

```text
docker: command not found
```

But Docker works when manually logged into the server.

### Investigation

Check interactive environment:

```bash
echo $PATH
command -v docker
```

Then compare Jenkins environment.

Potential discovery:

```text
Interactive PATH
    ↓
/usr/bin included
    ↓
Docker found

Jenkins PATH
    ↓
Different PATH
    ↓
Docker not found
```

### Root Cause

Jenkins process had a different environment/PATH from the interactive user session.

### Fix

Configure the Jenkins environment correctly or use the correct executable path.

### Validation

Run:

```bash
command -v docker
docker --version
```

Then rerun the pipeline.

### Lesson

> Environment differences are one of the first things to investigate when automation behaves differently from manual execution.

---

# 83. Documentation Standard

Every future Linux lab should document:

```text
1. Business Requirement
2. Objective
3. Concept
4. Why It Matters
5. Commands
6. Command Explanation
7. Actual Output
8. Expected Result
9. What We Observed
10. Enterprise Use Case
11. Troubleshooting
12. Root Cause
13. Fix
14. Validation
15. Interview Question
16. Lessons Learned
```

This repository is intended to contain **actual hands-on evidence**, not only copied theory.

---

# 84. Practice Rule for This Project

Everything practiced in the Linux Enterprise Lab should be saved in this repository.

That includes:

* Commands
* Outputs
* Scripts
* Configuration
* Troubleshooting
* Incidents
* RCA
* Fixes
* Validation
* Interview notes
* Lessons learned

Workflow:

```text
Learn
  ↓
Practice
  ↓
Capture
  ↓
Understand
  ↓
Document
  ↓
Troubleshoot
  ↓
Validate
  ↓
Commit
  ↓
Push
```

---

# 85. Git Workflow

After completing and reviewing a lab:

```bash
cd ~/PROJECT/02-Linux/linux-enterprise-lab
```

Check:

```bash
git status
```

Review changes:

```bash
git diff
```

Stage:

```bash
git add .
```

Review staged changes:

```bash
git diff --cached
```

Commit:

```bash
git commit -m "LINUX-001: complete Linux fundamentals lab"
```

Push:

```bash
git push origin main
```

---

# 86. Git Safety

Never commit secrets.

Do not commit:

```text
Passwords
Private SSH keys
AWS credentials
API tokens
Access tokens
Database passwords
.env files containing secrets
```

The project `.gitignore` protects common secret and temporary files.

---

# 87. Module Completion Checklist

## Theory

* [x] What is Linux
* [x] Linux kernel
* [x] Shell
* [x] Bash
* [x] Linux distributions
* [x] Linux architecture
* [x] Absolute paths
* [x] Relative paths
* [x] Environment variables
* [x] PATH
* [x] Exit status
* [x] Command resolution
* [x] Symbolic links
* [x] ELF executables

## Hands-On

* [x] Server orientation
* [x] Environment variables
* [x] PATH investigation
* [x] `which`
* [x] `command -v`
* [x] `type`
* [x] `type -a`
* [x] Aliases
* [x] Shell builtins
* [x] Exit status
* [x] `$?`
* [x] `true`
* [x] `false`
* [x] `ls --help`
* [x] `man ls`
* [x] `ls` options
* [x] Inode investigation
* [x] Symbolic-link investigation
* [x] `readlink`
* [x] `file`
* [x] Executable investigation

## Troubleshooting

* [x] `$?` mistake investigated
* [x] PATH investigation
* [x] Alias investigation
* [x] Command-resolution investigation
* [x] Symlink investigation
* [x] Executable-format investigation

## Interview

* [x] Linux fundamentals
* [x] Kernel vs shell
* [x] PATH
* [x] `which` vs `command -v`
* [x] `type`
* [x] Exit status
* [x] `$?`
* [x] Symbolic links
* [x] `command not found`
* [x] Jenkins environment troubleshooting

---

# 88. Final Enterprise Takeaways

The most important lessons from this module are:

### 1. Always know your environment

```bash
whoami
hostname
uname -a
cat /etc/os-release
pwd
```

### 2. Understand the environment

```bash
env
echo $PATH
echo $HOME
echo $USER
```

### 3. Understand command resolution

```bash
type command
command -v command
type -a command
```

### 4. Understand exit status

```bash
echo $?
```

### 5. Investigate executables

```bash
readlink -f /path/to/file
file /path/to/file
```

### 6. Do not guess during production troubleshooting

Collect evidence first.

### 7. Environment differences matter

The following can behave differently:

```text
Developer shell
Jenkins
Cron
Systemd
Docker
Kubernetes
SSH session
```

### 8. Document everything

A strong DevOps engineer should be able to explain:

```text
What happened?
Why did it happen?
How did I prove the root cause?
What did I change?
How did I validate the fix?
How can I prevent it?
```

---

# 89. Module Status

```text
====================================================
             LINUX MODULE 01 STATUS
====================================================

Module:
Linux Fundamentals

Labs Completed:
    Lab 01  Server Orientation
    Lab 02  Environment Variables
    Lab 03  PATH / Command Resolution
    Lab 04  Exit Status
    Lab 05  Command Discovery & Help
    Lab 05A Symlink Investigation

Status:
    COMPLETE

Environment:
    Ubuntu 26.04.1 LTS
    WSL2
    Bash
    x86_64

Enterprise Troubleshooting:
    COMPLETE

Interview Preparation:
    COMPLETE

Actual Evidence:
    DOCUMENTED

====================================================
```

---

# 90. Next Module

After completing Module 01:

```text
01-linux-fundamentals
          ↓
02-filesystem
          ↓
03-users-and-groups
          ↓
04-permissions-and-acl
          ↓
05-process-management
          ↓
06-systemd-and-services
          ↓
...
```

The next module is:

# Module 02 — Linux Filesystem

We will move from:

```text
"What is Linux?"
```

to:

```text
"How is the Linux filesystem organized,
and how do I troubleshoot files/directories
on an enterprise server?"
```

---

# End of Module 01

**Linux Enterprise Lab — Module 01 Complete**
