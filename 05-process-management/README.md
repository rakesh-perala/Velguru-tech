# 05 — Linux Process Management

## 1. Module Overview

Process management is one of the most important Linux skills for a DevOps Engineer.

In real AWS production environments, applications run as processes on:

* EC2
* Jenkins servers
* Docker hosts
* Kubernetes worker nodes
* Bastion servers
* Monitoring agents
* CI/CD infrastructure

When an application has **high CPU, high memory, crashes, hangs, consumes too many files, or behaves unexpectedly**, the first step is usually to identify and inspect the process.

This module focuses on the Linux process commands that are directly useful for:

* AWS DevOps
* SRE
* Production troubleshooting
* Docker troubleshooting
* Kubernetes node troubleshooting
* Jenkins troubleshooting
* Incident response
* RCA
* Technical interviews

---

# 2. Enterprise Process Troubleshooting Flow

```text
Production Alert
       |
       v
CPU / Memory / Application Issue
       |
       v
Find Process / PID
       |
       v
Check CPU + Memory
       |
       v
Check Process State
       |
       v
Inspect Parent / Children
       |
       v
Check Files / Sockets
       |
       v
Check Logs
       |
       v
Take Controlled Action
       |
       v
Validate
       |
       v
RCA
```

---

# 3. Important Process Concepts

## PID

PID means **Process ID**.

Every running process receives a unique process ID.

Example:

```bash
pgrep -a dockerd
```

Actual lab result:

```text
312 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```

Docker daemon PID was:

```text
312
```

---

## PPID

PPID means **Parent Process ID**.

Example:

```bash
ps -o pid,ppid,user,stat,cmd -p 312
```

Actual result:

```text
PID    PPID USER STAT CMD
312      1 root Ssl  /usr/bin/dockerd -H fd:// --container
```

Docker's parent was PID `1`.

---

## Process State

Common states:

| State | Meaning               |
| ----- | --------------------- |
| R     | Running/runnable      |
| S     | Interruptible sleep   |
| D     | Uninterruptible sleep |
| T     | Stopped               |
| Z     | Zombie                |

Example:

```text
S
```

means the process is sleeping/waiting.

---

# 4. LAB 01 — Process Identification

## Commands

```bash
echo "Current Shell PID: $$"
echo "Parent Shell PID: $PPID"
ps
ps -ef
ps -eo pid,ppid,user,%cpu,%mem,stat,cmd
```

Actual shell information:

```text
Current Shell PID: 597
Parent Shell PID: 594
```

Example `ps` output:

```text
PID TTY          TIME CMD
597 pts/0    00:00:01 bash
4404 pts/0    00:00:00 ps
```

### Enterprise usage

When an application is reported as unhealthy:

```text
Application
   ↓
Find PID
   ↓
Inspect PID
   ↓
Check resource usage
   ↓
Investigate
```

---

# 5. LAB 02 — Process Tree

## Command

```bash
pstree -p $$
```

Actual result:

```text
bash(597)───pstree(4486)
```

Docker process tree:

```bash
pstree -sp 312
```

Actual result:

```text
systemd(1)───dockerd(312)─┬─{dockerd}(327)
                          ├─{dockerd}(328)
                          ├─{dockerd}(329)
                          ├─{dockerd}(330)
                          ├─{dockerd}(331)
                          ├─{dockerd}(335)
                          ├─{dockerd}(336)
                          ├─{dockerd}(337)
                          ├─{dockerd}(338)
                          ├─{dockerd}(352)
                          └─{dockerd}(353)
```

### DevOps usage

Useful when investigating:

* Parent-child relationships
* Service managers
* Worker processes
* Application subprocesses
* Docker daemon threads

---

# 6. LAB 03 — Foreground and Background Processes

Start foreground process:

```bash
sleep 30
```

Start background process:

```bash
sleep 60 &
```

Actual:

```text
[1] 4549
```

Here:

* Job ID = `1`
* PID = `4549`

Check:

```bash
jobs
ps -ef | grep '[s]leep'
```

Actual:

```text
repsoft 4549 597 ... sleep 60
```

The process parent was shell PID `597`.

---

# 7. LAB 04 — Job Control

Start:

```bash
sleep 120
```

Press:

```text
Ctrl + Z
```

Actual:

```text
[2]+ Stopped sleep 120
```

Resume in background:

```bash
bg %2
```

Bring to foreground:

```bash
fg %2
```

Terminate:

```text
Ctrl + C
```

### Important signals

```text
Ctrl+C
   ↓
SIGINT

Ctrl+Z
   ↓
SIGTSTP
```

---

# 8. LAB 05 — SIGTERM

Start:

```bash
sleep 300 &
```

Actual PID:

```text
4648
```

Check:

```bash
ps -o pid,ppid,stat,cmd -C sleep
```

Terminate:

```bash
kill -TERM 4648
```

Result:

```text
[1]+ Terminated sleep 300
```

## Production rule

Prefer:

```bash
kill -TERM <PID>
```

before:

```bash
kill -9 <PID>
```

SIGTERM gives the application an opportunity to clean up.

---

# 9. LAB 06 — SIGKILL

Start:

```bash
sleep 300 &
```

Actual PID:

```text
4742
```

Force terminate:

```bash
kill -9 4742
```

Result:

```text
[1]+ Killed sleep 300
```

## Production rule

Use SIGKILL when a process is:

* Hung
* Not responding to SIGTERM
* Stuck and requires immediate termination

Do not make `kill -9` the first troubleshooting action.

---

# 10. LAB 07 — Process States

Command:

```bash
sleep 300 &
ps -o pid,ppid,user,stat,wchan,cmd -C sleep
```

Actual:

```text
PID  PPID USER    STAT WCHAN CMD
4804 597  repsoft S    hrtime sleep 300
```

The `sleep` process was in:

```text
S = sleeping
```

---

# 11. LAB 08 — CPU and Memory Monitoring

Command:

```bash
top
```

Initial system observation:

```text
CPU idle: 99.7%
Memory total: 3916.6 MiB
Memory free: 3225.0 MiB
Swap used: 0
```

CPU ranking:

```bash
ps aux --sort=-%cpu | head -10
```

Actual top CPU process:

```text
containerd PID 209
CPU: 0.1%
```

Memory ranking:

```bash
ps aux --sort=-%mem | head -10
```

Docker:

```text
PID 312
MEM: 2.0%
RSS: 84212 KB
```

### DevOps usage

During an EC2 performance incident:

```text
top
ps
free
uptime
```

are commonly used together.

---

# 12. LAB 09 — Controlled High CPU Incident

Started:

```bash
yes > /dev/null &
```

Actual:

```text
[1] 4921
```

CPU investigation:

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,cmd --sort=-%cpu | head -10
```

Actual:

```text
PID 4921
CPU 99.5%
STAT R
COMMAND yes
```

`top` showed:

```text
PID 4921
CPU 100.0%
```

Terminate:

```bash
kill 4921
```

Result:

```text
[1]+ Terminated yes > /dev/null
```

### Production incident flow

```text
High CPU Alert
      ↓
Find PID
      ↓
Verify command
      ↓
Check process
      ↓
Terminate / fix
      ↓
Validate CPU
```

---

# 13. LAB 10 — Memory Monitoring

Controlled test:

```bash
python3 -c 'x="x"*200*1024*1024; import time; time.sleep(60)' &
```

PID:

```text
4993
```

Memory output:

```text
PID 4993
%MEM 5.3
RSS 214568 KB
VSZ 220856 KB
```

The process automatically exited after 60 seconds.

### Important

Do not confuse:

```text
VSZ
```

with actual physical RAM consumption.

RSS is more useful when identifying actual resident memory usage.

---

# 14. LAB 11 — Process-Specific Inspection

Docker PID:

```text
312
```

Find process:

```bash
ps -ef | grep '[d]ockerd'
```

Actual:

```text
root 312 1 0 ... /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```

Inspect `/proc`:

```bash
cat /proc/312/status
```

Important values:

```text
State: S
Pid: 312
PPid: 1
Uid: 0
VmSize: 2128500 kB
VmRSS: 84212 kB
```

Command line:

```bash
sudo sh -c "tr '\0' ' ' < /proc/312/cmdline"
```

Actual:

```text
/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```

Environment:

```bash
sudo sh -c "tr '\0' '\n' < /proc/312/environ" | head -20
```

This showed Docker was managed by systemd and included:

```text
LISTEN_PID=312
LISTEN_FDS=1
LISTEN_FDNAMES=docker.socket
NOTIFY_SOCKET=/run/systemd/notify
```

### Security warning

Do not blindly dump `/proc/PID/environ` into production logs because environment variables may contain credentials or secrets.

---

# 15. LAB 12 — nice and renice

Normal process:

```bash
sleep 300 &
```

Result:

```text
PID 5281
NI 0
PRI 19
```

Start with lower scheduling priority:

```bash
nice -n 10 sleep 300 &
```

Result:

```text
PID 5301
NI 10
PRI 9
STAT SN
```

Change existing process:

```bash
renice 10 -p 5281
```

Result:

```text
5281 old priority 0, new priority 10
```

### Interview answer

`nice` sets process niceness when starting a process.

`renice` changes niceness of an existing process.

Higher positive niceness means lower scheduling preference.

---

# 16. LAB 13 — Zombie Process

Initial attempt:

```bash
( sleep 1; exit 0 ) &
```

No real zombie appeared because Bash reaped the child.

Controlled zombie:

```bash
python3 -c 'import os,time; pid=os.fork(); (os._exit(0) if pid==0 else (print("Child PID:",pid), time.sleep(30)))' &
```

Actual:

```text
Child PID: 5424
```

Zombie:

```text
5424 5419 repsoft Z [python3] <defunct>
```

### Meaning

A zombie is a terminated child whose parent has not yet collected its exit status.

### DevOps relevance

Zombie accumulation can indicate:

* Application process-management bugs
* Poor child reaping
* Long-running process issues

---

# 17. LAB 14 — Orphan Process

Controlled test created a child and terminated the parent.

Initial:

```text
Child PID: 5504
Initial PPID: 5499
```

After parent exited:

```text
5504 594 repsoft S python3 ...
```

The child was reparented to PID `594` in this WSL environment.

### Important

The exact reparenting behavior can depend on the init/process hierarchy of the environment.

---

# 18. LAB 15 — Parent / Child Investigation

Current shell:

```bash
pstree -p $$
```

Actual:

```text
bash(597)───pstree(5562)
```

Parent information:

```bash
ps -o pid,ppid,user,stat,cmd -p $$ -p $PPID
```

Actual:

```text
PID PPID USER STAT CMD
594 593 root S /init
597 594 repsoft Ss -bash
```

---

# 19. LAB 16 — Open Files and Sockets

Command:

```bash
sudo lsof -p 312
```

Docker had open:

```text
/var/lib/docker/buildkit/...
/var/lib/docker/network/files/local-kv.db
/var/lib/docker/volumes/metadata.db
/run/docker.sock
```

Specific command:

```bash
sudo lsof -p 312 | grep -E '/var/lib/docker|docker.sock' | head -20
```

Important result:

```text
/run/docker.sock type=STREAM (LISTEN)
```

### Production use

Useful for:

* File descriptor exhaustion
* Deleted files
* Socket problems
* Database files
* Docker troubleshooting

---

# 20. LAB 17 — Process Resource Limits

Command:

```bash
cat /proc/$$/limits
```

Important actual values:

```text
Max open files
Soft: 10240
Hard: 1048576

Max user processes
Soft: 15623
Hard: 15623
```

Shell view:

```bash
ulimit -a
```

Actual:

```text
open files (-n) 10240
max user processes (-u) 15623
stack size (-s) 8192
```

### Enterprise incident

For:

```text
Too many open files
```

investigate:

```bash
cat /proc/<PID>/limits
lsof -p <PID>
ls /proc/<PID>/fd | wc -l
```

---

# 21. LAB 18 — File Descriptor Count

Command:

```bash
sudo ls /proc/312/fd | wc -l
```

Actual:

```text
20
```

Then:

```bash
sudo lsof -p 312 | wc -l
```

Actual:

```text
40
```

These values do not have to match.

`/proc/PID/fd` lists FD entries directly.

`lsof` provides detailed resource information and may contain multiple lines for resources.

---

# 22. LAB 19 — Process Environment

Command:

```bash
tr '\0' '\n' < /proc/$$/environ | head -20
```

Actual environment included:

```text
HOSTTYPE=x86_64
LANG=C.UTF-8
TERM=xterm-256color
XDG_RUNTIME_DIR=/run/user/1000
WSL_DISTRO_NAME=Ubuntu
HOME=/home/repsoft
USER=repsoft
SHELL=/bin/bash
```

PATH contained both Linux and Windows paths because this is WSL.

### DevOps relevance

Environment variables are heavily used by:

* Jenkins
* Docker
* Kubernetes
* AWS CLI
* Terraform
* Application configuration

Never expose secrets from environment variables in logs.

---

# 23. LAB 20 — Process Start Time and Runtime

Command:

```bash
ps -p 312 -o pid,lstart,etime,cmd
```

Actual:

```text
PID 312
STARTED Sun Sep 20 12:57:04 2026
ELAPSED 02:49:15
```

Additional:

```bash
sudo cat /proc/312/stat | cut -d' ' -f1-5
```

Actual:

```text
312 (dockerd) S 1 312
```

Meaning:

```text
PID = 312
Process = dockerd
State = S
PPID = 1
```

### DevOps usage

Useful for determining:

* Whether a process recently restarted
* Long-running processes
* Unexpected restarts
* Application uptime

---

# 24. LAB 21 — Process Threads

Command:

```bash
ps -o pid,ppid,nlwp,cmd -p 312
```

Actual:

```text
PID  PPID NLWP
312    1   12
```

Docker had:

```text
12 threads
```

Inspect threads:

```bash
ps -T -p 312
```

Thread IDs included:

```text
312
327
328
329
330
331
335
336
337
338
352
353
```

### DevOps relevance

Threads become important when:

* One application process uses high CPU
* JVM/application thread issues occur
* Worker threads are blocked
* Thread pools are exhausted

---

# 25. LAB 22 — Thread-Level CPU Investigation

Command:

```bash
ps -T -p 312 -o pid,spid,psr,%cpu,%mem,stat,comm
```

Actual result:

```text
All Docker threads: 0.0% CPU
```

Then:

```bash
top -H -p 312 -b -n 1
```

Actual:

```text
Threads: 12 total
0 running
12 sleeping
CPU idle: 97.6%
```

### Production workflow

```text
High CPU
   ↓
Find process
   ↓
Check threads
   ↓
ps -T -p PID
   ↓
Identify high CPU thread
   ↓
Investigate application
```

---

# 26. LAB 23 — Process Scheduling

Command:

```bash
ps -p 312 -o pid,ni,pri,cls,rtprio,stat,cmd
```

Actual:

```text
PID NI PRI CLS RTPRIO STAT
312  0  19 TS  -     Ssl
```

Command:

```bash
chrt -p 312
```

Actual:

```text
pid 312's current scheduling policy: SCHED_OTHER
pid 312's current scheduling priority: 0
```

For this module, the important DevOps takeaway is simply that Docker was running with normal scheduling.

---

# 27. LAB 24 — Context Switches

Command:

```bash
grep -E 'voluntary_ctxt_switches|nonvoluntary_ctxt_switches' /proc/312/status
```

Actual:

```text
voluntary_ctxt_switches:        651
nonvoluntary_ctxt_switches:     262
```

`pidstat` was initially unavailable.

Installed:

```bash
sudo apt install sysstat
```

Then:

```bash
pidstat -w -p 312 1 3
```

Actual observation:

```text
cswch/s   0.00
nvcswch/s 0.00
```

### Meaning

* Voluntary context switch → process gives up CPU while waiting/yielding.
* Nonvoluntary context switch → scheduler preempts process.

For normal DevOps troubleshooting, use this when investigating unusual scheduling/performance behavior.

---

# 28. LAB 25 — Process I/O

Command:

```bash
sudo cat /proc/312/io
```

Actual:

```text
rchar: 1650983
wchar: 239836
syscr: 4050
syscw: 764
read_bytes: 91734016
write_bytes: 233472
cancelled_write_bytes: 0
```

`pidstat`:

```bash
pidstat -d -p 312 1 3
```

In this WSL environment it returned:

```text
kB_rd/s -1.00
kB_wr/s -1.00
kB_ccwr/s -1.00
```

Therefore, the captured `/proc/312/io` counters are the useful evidence from this lab.

### DevOps usage

Useful when investigating:

* High disk I/O
* Database processes
* Log-heavy applications
* Build systems
* Docker storage activity

---

# 29. LAB 26 — Process Memory Mapping

Command:

```bash
sudo cat /proc/312/maps | head -20
```

Actual Docker mappings included:

```text
/usr/bin/dockerd
[heap]
[anon]
```

Example:

```text
61cd0846b000-61cd08caf000 r--p ... /usr/bin/dockerd
61cd08caf000-61cd0ae91000 r-xp ... /usr/bin/dockerd
61cd0d2e5000-61cd0d46d000 rw-p ... /usr/bin/dockerd
61cd1dec7000-61cd1dee8000 rw-p ... [heap]
```

Memory summary:

```bash
sudo pmap -x 312 | head -20
```

Actual:

```text
Address           Kbytes     RSS   Dirty Mode  Mapping
000000c000000000   16384   10440   10440 rw--- [ anon ]
000061cd0846b000    8464    8464       0 r---- dockerd
000061cd08caf000   34696   26308       0 r-x-- dockerd
000061cd0ae91000    5152    4768       0 r---- dockerd
000061cd0b399000   32048   25384    7512 r---- dockerd
000061cd0d2e5000    1568    1452     968 rw--- dockerd
```

### DevOps takeaway

Use memory mappings only when normal process-level memory information is insufficient.

---

# 30. LAB 27 — VSZ vs RSS

Command:

```bash
ps -p 312 -o pid,vsz,rss,%mem,cmd
```

Actual:

```text
PID  VSZ      RSS    %MEM
312  2128500  84212  2.0
```

`/proc`:

```text
VmPeak: 2128500 kB
VmSize: 2128500 kB
VmHWM:    84880 kB
VmRSS:    84212 kB
RssAnon:  22384 kB
RssFile:  61828 kB
```

### Interview point

**VSZ is virtual address space.**

**RSS is resident physical memory.**

Therefore:

```text
VSZ != Actual RAM usage
```

For immediate memory troubleshooting, RSS is usually more useful.

---

# 31. LAB 28 — Complete Process Snapshot

Command:

```bash
ps -p 312 -o pid,ppid,user,stat,ni,pri,%cpu,%mem,vsz,rss,etime,cmd
```

Actual:

```text
PID      312
PPID       1
USER    root
STAT    Ssl
NI         0
PRI       19
CPU      0.0%
MEM      2.0%
VSZ  2128500 KB
RSS    84212 KB
```

Runtime:

```text
02:57:16
```

Start:

```text
Sun Sep 20 12:57:04 2026
```

This is an excellent single command for a production process snapshot.

---

# 32. LAB 29 — Resource-Based Process Ranking

CPU:

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,etime,cmd --sort=-%cpu | head -15
```

Actual top CPU:

```text
PID 209
CPU 0.1%
containerd
```

Memory:

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,etime,cmd --sort=-%mem | head -15
```

Actual top memory:

```text
PID 312
MEM 2.0%
dockerd
```

### Production usage

```text
CPU Alert
   ↓
ps --sort=-%cpu

Memory Alert
   ↓
ps --sort=-%mem
```

---

# 33. LAB 30 — Find Process by Name

Three methods were tested.

## ps

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,cmd | grep '[d]ockerd'
```

Result:

```text
312 ... /usr/bin/dockerd ...
```

## pgrep

```bash
pgrep -a dockerd
```

Result:

```text
312 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```

## pidof

```bash
pidof dockerd
```

Result:

```text
312
```

### Interview answer

| Command | Purpose                      |
| ------- | ---------------------------- |
| ps      | Detailed process information |
| pgrep   | Find process by name/pattern |
| pidof   | Quickly retrieve PID         |

---

# 34. LAB 31 — Parent Process Investigation

Docker:

```bash
ps -o pid,ppid,user,stat,cmd -p 312
```

Result:

```text
PID PPID USER STAT
312 1 root Ssl
```

PID 1:

```bash
ps -o pid,ppid,user,stat,cmd -p 1
```

Result:

```text
PID PPID USER STAT CMD
1     0 root Ss /sbin/init
```

Process tree:

```bash
pstree -sp 312
```

Actual:

```text
systemd(1)───dockerd(312)─┬─{dockerd}(327)
                           ├─{dockerd}(328)
                           ├─...
                           └─{dockerd}(353)
```

---

# 35. LAB 32 — Process Signals

Command:

```bash
sudo grep -E 'SigQ|SigPnd|SigBlk|SigIgn|SigCgt' /proc/312/status
```

Actual:

```text
SigQ:   3/15623
SigPnd: 0000000000000000
SigBlk: 0000000000000000
SigIgn: 0000000000001000
SigCgt: fffffffd7fc1eeff
```

List signals:

```bash
kill -l
```

Important production signals:

```text
SIGINT   2
SIGKILL  9
SIGTERM 15
SIGSTOP 19
SIGCONT 18
SIGTSTP 20
```

### DevOps rule

```text
Normal termination
      ↓
SIGTERM

Force termination
      ↓
SIGKILL
```

---

# 36. LAB 33 — Working Directory and Root

Commands:

```bash
sudo readlink /proc/312/cwd
sudo readlink /proc/312/root
```

Actual:

```text
/
/
```

Docker's:

```text
cwd  → /
root → /
```

Useful when troubleshooting services whose filesystem context differs from an interactive shell.

---

# 37. LAB 34 — Process File Descriptors

Command:

```bash
sudo ls -l /proc/312/fd
```

Docker had 20 FD entries.

Important actual descriptors:

```text
0  -> /dev/null
1  -> socket:[5206]
2  -> socket:[5206]
4  -> socket:[3599]
11 -> /var/lib/docker/network/files/local-kv.db
17 -> /var/lib/docker/buildkit/history_c8d.db
18 -> /var/lib/docker/buildkit/cache.db
20 -> /var/lib/docker/buildkit/containerd-overlayfs/metadata_v2.db
```

Special resources:

```text
inotify
eventpoll
eventfd
network sockets
Unix sockets
```

### Production use

Especially useful for:

```text
Too many open files
Connection leaks
Socket issues
Deleted files
Docker troubleshooting
```

---

# 38. LAB 35 — Process Namespace Information

Command:

```bash
sudo ls -l /proc/312/ns
```

Important values:

```text
pid -> pid:[4026532219]
net -> net:[4026531833]
cgroup -> cgroup:[4026531835]
```

For this module, no deeper kernel namespace analysis was required.

### DevOps relevance

Namespaces are important concepts behind containers, but detailed kernel-level namespace troubleshooting is outside the scope of this module.

---

# 39. LAB 36 — Production High CPU Incident

Controlled incident:

```bash
yes > /dev/null &
yes > /dev/null &
```

Actual:

```text
PID 6542 → 99.9% CPU
PID 6552 → 99.6% CPU
```

Investigation:

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,cmd --sort=-%cpu | head -10
```

An operator mistake occurred:

```bash
kill 92
```

Result:

```text
Operation not permitted
```

PID 92 belonged to a root-owned system service.

Then:

```bash
kill 597
```

PID 597 was the current shell.

Finally the correct processes were identified and terminated:

```bash
kill 6542 6552
```

Result:

```text
[1]- Terminated yes > /dev/null
[2]+ Terminated yes > /dev/null
```

Validation:

```bash
ps -p 6542,6552
```

Result:

```text
PID TTY TIME CMD
```

No processes remained.

### Major production lesson

**Never kill a PID based only on its number.**

Always verify:

```bash
ps -p <PID> -o pid,ppid,user,stat,cmd
```

before taking action.

---

# 40. LAB 37 — Application Crash Simulation

Start:

```bash
sleep 300 &
```

Actual:

```text
PID 6656
```

Find:

```bash
pgrep -a sleep
```

Result:

```text
6656 sleep 300
```

Simulate crash:

```bash
kill -9 6656
```

Result:

```text
[1]+ Killed sleep 300
```

Validation:

```bash
pgrep -a sleep
jobs -l
```

No process remained.

### Real DevOps equivalent

For Kubernetes:

```text
Application Crash
      ↓
Pod restart
      ↓
kubectl get pods
      ↓
kubectl describe pod
      ↓
kubectl logs
      ↓
Check OOMKilled / Exit Code
      ↓
RCA
```

For EC2:

```text
Application Failure
      ↓
ps
      ↓
systemctl status
      ↓
journalctl
      ↓
Application logs
      ↓
Restart / Fix
      ↓
Validate
```

---

# 41. LAB 38 — Memory Incident

Controlled test:

```bash
python3 -c 'x="x"*300*1024*1024; import time; time.sleep(30)' &
```

PID:

```text
6716
```

Memory ranking:

```bash
ps -eo pid,ppid,user,%cpu,%mem,vsz,rss,stat,cmd --sort=-%mem | head -10
```

Actual:

```text
PID    6716
%CPU   4.7
%MEM   7.9
VSZ    323256 KB
RSS    316972 KB
```

The process automatically exited after 30 seconds.

### Production equivalent

On an EC2 host:

```text
Memory Alert
    ↓
free -h
    ↓
ps --sort=-%mem
    ↓
Find high RSS process
    ↓
Check application logs
    ↓
Check OOM
    ↓
Fix memory leak / workload issue
    ↓
Validate
```

---

# 42. LAB 39 — Final CPU + Memory + Load Incident Check

CPU/process:

```bash
ps -eo pid,ppid,user,%cpu,%mem,vsz,rss,stat,etime,cmd --sort=-%cpu | head -10
```

Final observation:

```text
containerd
PID 209
CPU 0.1%
```

Memory:

```bash
free -h
```

Actual:

```text
Mem:
total       3.8Gi
used        514Mi
free        3.1Gi
buff/cache  337Mi
available   3.3Gi

Swap:
total       4.0Gi
used        0B
free        4.0Gi
```

Load:

```bash
uptime
```

Actual:

```text
load average: 0.11, 0.38, 0.20
```

### Final health conclusion

After the controlled CPU and memory tests:

```text
CPU → Normal
Memory → Healthy
Swap → 0 used
Load → Low
Test processes → Cleaned up
```

---

# 43. Most Important DevOps Commands

## Find process

```bash
pgrep -a <process>
pidof <process>
ps -ef | grep '[p]rocess'
```

## Process details

```bash
ps -p <PID> -o pid,ppid,user,stat,%cpu,%mem,cmd
```

## CPU

```bash
top
ps aux --sort=-%cpu | head
```

## Memory

```bash
free -h
ps aux --sort=-%mem | head
```

## Load

```bash
uptime
```

## Process tree

```bash
pstree -p <PID>
```

## Open files

```bash
lsof -p <PID>
```

## File descriptors

```bash
ls /proc/<PID>/fd
```

## Process limits

```bash
cat /proc/<PID>/limits
```

## Process status

```bash
cat /proc/<PID>/status
```

## Command line

```bash
tr '\0' ' ' < /proc/<PID>/cmdline
```

## Signals

```bash
kill -TERM <PID>
kill -9 <PID>
kill -l
```

---

# 44. Production Incident Decision Tree

```text
Application Problem
        |
        +---- High CPU?
        |       |
        |       +--> ps --sort=-%cpu
        |       +--> top
        |       +--> Identify PID
        |       +--> Check threads
        |
        +---- High Memory?
        |       |
        |       +--> free -h
        |       +--> ps --sort=-%mem
        |       +--> Check RSS
        |       +--> Check OOM
        |
        +---- Application Not Responding?
        |       |
        |       +--> ps
        |       +--> process state
        |       +--> lsof
        |       +--> logs
        |
        +---- Too Many Open Files?
        |       |
        |       +--> /proc/PID/limits
        |       +--> /proc/PID/fd
        |       +--> lsof
        |
        +---- Process Crashed?
                |
                +--> Check exit status
                +--> systemd / container status
                +--> logs
                +--> restart history
                +--> RCA
```

---

# 45. AWS DevOps Real-Time Scenarios

## Scenario 1 — EC2 CPU Alert

CloudWatch reports:

```text
CPUUtilization > 90%
```

SSH to EC2:

```bash
top
```

Then:

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,cmd --sort=-%cpu | head
```

Identify the process.

Then:

```bash
ps -p <PID> -o pid,ppid,user,stat,%cpu,%mem,cmd
```

Investigate before terminating.

---

## Scenario 2 — Jenkins High CPU

```text
Jenkins slow
   ↓
EC2 CPU alert
   ↓
top
   ↓
Find Java PID
   ↓
Check CPU
   ↓
Check threads
   ↓
Check Jenkins logs
   ↓
Identify build/plugin/job
```

---

## Scenario 3 — Docker Host Memory Problem

```bash
free -h
docker stats
ps aux --sort=-%mem | head
```

Then identify whether memory belongs to:

* Docker daemon
* Container
* Application
* Build process

---

## Scenario 4 — Kubernetes Node High CPU

On the node:

```bash
top
ps aux --sort=-%cpu | head
```

From Kubernetes:

```bash
kubectl top node
kubectl top pod -A
```

Then correlate:

```text
Node
 ↓
Process
 ↓
Container
 ↓
Pod
 ↓
Application
```

---

## Scenario 5 — Application Restart

```text
Application unavailable
       ↓
Check process
       ↓
Process missing
       ↓
Check service manager
       ↓
Check logs
       ↓
Find crash reason
       ↓
Fix
       ↓
Restart
       ↓
Validate
```

---

# 46. Production Safety Rules

Before killing a process:

```bash
ps -p <PID> -o pid,ppid,user,stat,cmd
```

Never blindly run:

```bash
kill -9 <PID>
```

on production.

Preferred sequence:

```text
Investigate
   ↓
Collect evidence
   ↓
SIGTERM
   ↓
Wait / monitor
   ↓
SIGKILL only if required
   ↓
Validate
   ↓
RCA
```

Never expose:

* Passwords
* API keys
* AWS credentials
* Tokens
* Private keys
* Secret environment variables

in troubleshooting output or Git.

---

# 47. Interview Questions

## Q1. What is a process?

A process is a running instance of a program.

---

## Q2. What is PID?

PID is the unique process ID assigned by Linux.

---

## Q3. What is PPID?

PPID is the parent process ID.

---

## Q4. How do you find a process consuming high CPU?

```bash
ps aux --sort=-%cpu | head
```

or:

```bash
top
```

---

## Q5. How do you find high memory processes?

```bash
ps aux --sort=-%mem | head
```

---

## Q6. Difference between SIGTERM and SIGKILL?

SIGTERM requests graceful termination.

SIGKILL immediately terminates the process and cannot be caught or handled.

---

## Q7. What is a zombie?

A zombie is a terminated child process whose parent has not collected its exit status.

---

## Q8. What is an orphan?

An orphan is a child process whose original parent has exited. It gets reparented to an appropriate init/subreaper process.

---

## Q9. Difference between VSZ and RSS?

VSZ is virtual address space.

RSS is resident physical memory currently held in RAM.

---

## Q10. How do you investigate "Too many open files"?

```bash
cat /proc/<PID>/limits
ls /proc/<PID>/fd | wc -l
lsof -p <PID>
```

---

## Q11. How do you find a process PID?

```bash
pgrep -a <name>
pidof <name>
```

---

## Q12. How do you inspect a process command line?

```bash
tr '\0' ' ' < /proc/<PID>/cmdline
```

---

## Q13. How do you check process parent?

```bash
ps -o pid,ppid,user,stat,cmd -p <PID>
```

---

## Q14. How do you investigate a high CPU Docker process?

```text
Find PID
 ↓
ps
 ↓
top
 ↓
Check threads
 ↓
Check Docker/container workload
 ↓
Check logs
 ↓
Take controlled action
 ↓
Validate
```

---

# 48. Interview Scenario — 7-Year Level

### Interviewer

"An application running on an EC2 instance suddenly starts consuming 100% CPU. What will you do?"

### Answer

"I would first confirm the instance-level CPU alert and identify the process causing the CPU usage.

I would use `top` or `ps --sort=-%cpu` to identify the PID. Then I would verify the PID with `ps -p PID` before taking any action.

Next I would check the process state, parent process, threads, and application logs to understand whether it is a traffic spike, application issue, runaway process, or another dependency problem.

If the process needs to be stopped, I would normally try SIGTERM first and use SIGKILL only if it remains unresponsive and the situation requires it.

After remediation, I would validate CPU utilization, application health, logs, and monitoring metrics.

Finally, I would document the root cause and corrective/preventive actions."

---

# 49. Final Enterprise Learning

The most important lesson from this module is:

```text
Don't immediately kill a process.
```

Instead:

```text
Observe
  ↓
Identify
  ↓
Verify
  ↓
Investigate
  ↓
Act
  ↓
Validate
  ↓
Document
```

For AWS DevOps engineers, process management connects directly with:

```text
Linux
  ↓
EC2
  ↓
Docker
  ↓
Kubernetes
  ↓
Jenkins
  ↓
Monitoring
  ↓
Incident Response
  ↓
RCA
```

---

# 50. Module Completion Checklist

* [x] PID / PPID
* [x] Process tree
* [x] Foreground/background
* [x] Job control
* [x] SIGTERM
* [x] SIGKILL
* [x] Process states
* [x] CPU monitoring
* [x] Memory monitoring
* [x] High CPU incident
* [x] Memory incident
* [x] Process inspection
* [x] nice / renice
* [x] Zombie
* [x] Orphan
* [x] Parent/child investigation
* [x] Open files
* [x] Resource limits
* [x] File descriptors
* [x] Environment
* [x] Process start time
* [x] Threads
* [x] Thread CPU investigation
* [x] Scheduling basics
* [x] Context switches
* [x] Process I/O
* [x] Memory mapping
* [x] VSZ vs RSS
* [x] Resource ranking
* [x] Process filtering
* [x] Signal inspection
* [x] Working directory
* [x] File descriptors
* [x] Namespace awareness
* [x] Production CPU incident
* [x] Application crash simulation
* [x] Memory incident
* [x] Final CPU + memory + load investigation

---

# 51. Key Commands to Remember

```bash
ps
ps -ef
ps aux
top
free -h
uptime

pgrep -a <process>
pidof <process>

pstree -p <PID>

ps -p <PID> -o pid,ppid,user,stat,%cpu,%mem,cmd

cat /proc/<PID>/status
cat /proc/<PID>/limits
cat /proc/<PID>/io

ls /proc/<PID>/fd
lsof -p <PID>

kill -TERM <PID>
kill -9 <PID>

nice -n 10 <command>
renice 10 -p <PID>
```

**Module 05 complete — Process Management for AWS DevOps / Production Troubleshooting.**
