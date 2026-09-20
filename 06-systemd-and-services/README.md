# Linux Systemd & Services — Enterprise DevOps Lab

## Module 06 — systemd, Services, Dependencies, Logging, Recovery & Incident Troubleshooting

This module provides hands-on Linux `systemd` practice focused on **AWS DevOps, production troubleshooting, service management, incident response, and interview preparation**.

The labs use the real Docker systemd service available on the Linux/WSL environment and a temporary `devops-test.service` created specifically for controlled failure and recovery testing.

---

# 1. Business Requirement

Production Linux servers run many critical services:

* Docker
* Jenkins
* Nginx
* Apache
* SSH
* Application services
* Monitoring agents
* Logging agents
* Container runtimes
* Database services

DevOps engineers need to know how to:

* Start and stop services
* Restart failed services
* Check service health
* Read service logs
* Understand service dependencies
* Configure automatic restart
* Diagnose restart loops
* Validate systemd configuration
* Investigate boot performance
* Recover services during incidents

---

# 2. Why Businesses Need systemd

In production, manually running applications is not enough.

For example:

```text
AWS EC2
   |
   +--> Docker
   |
   +--> Jenkins
   |
   +--> Nginx
   |
   +--> Application
   |
   +--> Monitoring Agent
```

These services need lifecycle management.

systemd provides:

* Service startup
* Service shutdown
* Restart handling
* Dependency management
* Logging integration
* Process supervision
* Boot integration
* Failure detection
* Resource/process tracking

---

# 3. Real-Time AWS DevOps Scenario

Suppose a Java application is running on an EC2 instance.

```text
                    AWS
                     |
                    EC2
                     |
                  systemd
                     |
              application.service
                     |
          +----------+----------+
          |                     |
      Application            Logs
          |                     |
       Port 8080           journalctl
```

If the application crashes:

```text
Application crashes
        |
        v
systemd detects failure
        |
        v
Restart policy
        |
        v
Application restarted
        |
        v
DevOps validates health
```

If the restart continues repeatedly:

```text
Application
    |
    X crashes
    |
systemd restart
    |
    X crashes
    |
systemd restart
    |
    X crashes
    |
Restart Loop
    |
    v
DevOps investigates logs
```

---

# 4. systemd Architecture

The most important concept:

```text
Linux Kernel
     |
     v
PID 1
     |
     v
systemd
     |
     +------------------+
     |                  |
     v                  v
 Services             Sockets
     |
     +--------------------------+
     |            |             |
   Docker       Jenkins       Nginx
```

systemd normally runs as **PID 1** and manages system services.

---

# 5. LAB 01 — Verify systemd as PID 1

## Commands

```bash
ps -p 1 -o pid,ppid,user,stat,cmd
```

### Actual Output

```text
PID PPID USER STAT CMD
1   0    root Ss   /sbin/init
```

Check systemd version:

```bash
systemctl --version
```

### Actual Output

```text
systemd 259 (259.5-0ubuntu3.4)
```

Check system state:

```bash
systemctl is-system-running
```

### Actual Output

```text
running
```

## Result

systemd is running as PID 1 and the system is operational.

---

# 6. LAB 02 — List Running Services

## Command

```bash
systemctl list-units --type=service --state=running
```

### Important Services Observed

```text
chrony.service
containerd.service
cron.service
dbus.service
docker.service
rsyslog.service
systemd-journald.service
systemd-logind.service
systemd-resolved.service
systemd-udevd.service
```

The environment reported:

```text
15 loaded units listed.
```

---

# 7. Docker Service Health

## Command

```bash
systemctl status docker --no-pager
```

### Actual Result

```text
Active: active (running)
Main PID: 312 (dockerd)
```

Docker was successfully managed by systemd.

Validate:

```bash
systemctl is-active docker
```

Output:

```text
active
```

---

# 8. LAB 03 — Stop and Start Docker

## Stop

```bash
sudo systemctl stop docker
```

Output included:

```text
Stopping 'docker.service', but its triggering units are still active:
docker.socket
```

Check:

```bash
systemctl is-active docker
```

Result:

```text
inactive
```

Start:

```bash
sudo systemctl start docker
```

Validate:

```bash
systemctl is-active docker
```

Result:

```text
active
```

Validate Docker:

```bash
docker ps
```

Docker was operational.

## Important Concept

Stopping a service does not necessarily stop its socket unit.

```text
docker.socket
     |
     v
docker.service
```

---

# 9. LAB 04 — Restart Docker

## Command

```bash
sudo systemctl restart docker
```

Validate:

```bash
systemctl is-active docker
```

Output:

```text
active
```

The Docker Main PID changed:

```text
Previous Main PID: 1033
New Main PID: 1428
```

This proves the Docker daemon was actually restarted.

---

# 10. LAB 05 — Enable and Disable Docker

Check:

```bash
systemctl is-enabled docker
```

Result:

```text
enabled
```

Disable:

```bash
sudo systemctl disable docker
```

Result:

```text
disabled
```

Enable again:

```bash
sudo systemctl enable docker
```

Result:

```text
enabled
```

Check runtime state:

```bash
systemctl is-active docker
```

Result:

```text
active
```

## Important Interview Point

`disable` does not mean `stop`.

```text
disable
   |
   +--> Prevents automatic startup
   |
   +--> Does NOT necessarily stop a running service
```

Similarly:

```text
stop
   |
   +--> Stops the currently running service
```

---

# 11. LAB 06 — Inspect Docker systemd Unit

## Command

```bash
systemctl cat docker
```

Important configuration:

```ini
[Unit]
Description=Docker Application Container Engine
Documentation=https://docs.docker.com
After=network-online.target firewalld.service containerd.service
Wants=network-online.target
Requires=docker.socket
Wants=containerd.service

[Service]
Type=notify
ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
ExecReload=/bin/kill -s HUP $MAINPID
TimeoutSec=0
RestartSec=2
Restart=always

[Install]
WantedBy=multi-user.target
```

## Important Parameters

### Type

```ini
Type=notify
```

The service uses systemd notification semantics to report service readiness/state.

### ExecStart

```ini
ExecStart=/usr/bin/dockerd ...
```

Defines the command systemd executes.

### Restart

```ini
Restart=always
```

Docker is configured to restart automatically according to systemd's restart behavior.

### RestartSec

```ini
RestartSec=2
```

systemd waits before restarting.

### WantedBy

```ini
WantedBy=multi-user.target
```

Associates the service with normal multi-user startup.

---

# 12. Docker Dependencies

## Command

```bash
systemctl list-dependencies docker
```

Important dependencies included:

```text
containerd.service
docker.socket
network-online.target
sysinit.target
system.slice
```

---

# 13. LAB 07 — Docker Logs with journalctl

## Latest Docker Logs

```bash
journalctl -u docker --no-pager -n 20
```

Observed events included:

```text
Loading containers: done.
Docker daemon version 29.1.3
Initializing buildkit
Completed buildkit initialization
Daemon has completed initialization
API listen on /run/docker.sock
```

## Current Boot Logs

```bash
journalctl -u docker --no-pager -b
```

The logs showed:

```text
Docker started
      |
      v
Docker stopped
      |
      v
Docker started
      |
      v
Docker restarted
```

## Production Usage

When an application service fails:

```bash
journalctl -u application.service
```

is one of the first troubleshooting commands to run.

---

# 14. LAB 08 — Service Health Investigation

Commands:

```bash
systemctl is-active docker
```

```bash
systemctl show docker \
  -p ActiveState \
  -p SubState \
  -p MainPID \
  -p Restart \
  -p RestartUSec
```

Observed:

```text
ActiveState=active
SubState=running
Restart=always
RestartUSec=2s
MainPID=1428
```

Check warning-level journal entries:

```bash
journalctl -u docker --no-pager -p warning -n 20
```

Observed at that point:

```text
-- No entries --
```

## Production Troubleshooting Pattern

```text
systemctl status
        |
        v
systemctl show
        |
        v
journalctl
        |
        v
Dependencies
        |
        v
Fix
        |
        v
Restart
        |
        v
Validate
```

---

# 15. LAB 09 — Controlled Service Failure

A safe test service was created:

```ini
[Unit]
Description=DevOps Systemd Failure Test

[Service]
Type=simple
ExecStart=/bin/bash -c 'echo "DevOps test service starting"; exit 1'
Restart=no

[Install]
WantedBy=multi-user.target
```

Reload configuration:

```bash
sudo systemctl daemon-reload
```

Start:

```bash
sudo systemctl start devops-test.service
```

Check:

```bash
systemctl status devops-test.service --no-pager -l
```

### Actual Result

```text
Active: failed (Result: exit-code)
```

Important evidence:

```text
Main process exited, code=exited, status=1/FAILURE
```

Journal:

```text
DevOps test service starting
Main process exited, code=exited, status=1/FAILURE
Failed with result 'exit-code'.
```

---

# 16. LAB 10 — Recover Failed State

Restart was attempted:

```bash
sudo systemctl restart devops-test.service
```

The service failed again because the underlying command still contained:

```bash
exit 1
```

Then:

```bash
sudo systemctl reset-failed devops-test.service
```

Validation:

```bash
systemctl is-failed devops-test.service
```

Actual result:

```text
inactive
```

## Important Concept

`reset-failed` does not fix the application.

It only clears systemd's recorded failed state.

```text
reset-failed
      |
      +--> clears failure state
      |
      X
      |
      +--> does NOT fix root cause
```

---

# 17. LAB 11 — Fix Root Cause

The service was changed to:

```ini
[Service]
Type=simple
ExecStart=/bin/bash -c 'echo "DevOps test service running"; sleep 300'
Restart=on-failure
```

Reload:

```bash
sudo systemctl daemon-reload
```

Start:

```bash
sudo systemctl start devops-test.service
```

Validate:

```bash
systemctl is-active devops-test.service
```

Actual:

```text
active
```

Status:

```text
Active: active (running)
Main PID: 2335 (sleep)
```

Journal:

```text
DevOps test service running
```

## RCA

The original problem was the command itself:

```text
exit 1
```

The root cause was fixed by changing the service command to a successful long-running process.

---

# 18. LAB 12 — Automatic Restart with Restart=on-failure

The service was configured:

```ini
ExecStart=/bin/bash -c 'echo "Service started"; sleep 3; echo "Service failed"; exit 1'
Restart=on-failure
RestartSec=2
```

The service intentionally failed every 3 seconds.

systemd automatically restarted it.

Journal showed:

```text
Service started
Service failed
Main process exited, code=exited, status=1/FAILURE
Scheduled restart job, restart counter is at 3
Started devops-test.service
```

Later:

```text
restart counter is at 6
```

## Flow

```text
Service starts
     |
     v
Runs for 3 seconds
     |
     v
exit 1
     |
     v
systemd detects failure
     |
     v
wait 2 seconds
     |
     v
restart
```

---

# 19. LAB 13 — Restart Loop

The service was stopped:

```bash
sudo systemctl stop devops-test.service
```

Validation:

```bash
systemctl is-active devops-test.service
```

Result:

```text
inactive
```

Configuration:

```text
Restart=on-failure
RestartUSec=2s
```

The journal showed:

```text
restart counter is at 14
```

This demonstrated a restart loop.

## Production Lesson

Automatic restart is useful for transient failures.

But if the application has a permanent configuration or code problem:

```text
Application failure
       |
       v
Automatic restart
       |
       v
Application failure
       |
       v
Automatic restart
       |
       v
Restart loop
```

The correct response is to investigate the root cause instead of blindly allowing repeated restarts.

---

# 20. LAB 14 — systemd Dependencies

Docker unit configuration:

```text
After=network-online.target firewalld.service containerd.service
Wants=network-online.target
Requires=docker.socket
Wants=containerd.service
```

## After=

```ini
After=containerd.service
```

Controls startup ordering.

It means:

> Start Docker after containerd has been started.

`After=` alone does not create a dependency relationship.

---

# 21. Requires=

```ini
Requires=docker.socket
```

Defines a stronger dependency relationship.

Docker service requires the Docker socket.

---

# 22. Wants=

```ini
Wants=containerd.service
```

Defines a softer dependency.

systemd attempts to start the wanted unit, but it is weaker than `Requires=`.

---

# 23. Dependency Interview Answer

> "`After` controls startup order. `Requires` creates a stronger dependency relationship. `Wants` creates a softer dependency. In production, I check all three when troubleshooting why a service does not start correctly."

---

# 24. LAB 15 — Boot Behavior

Docker:

```bash
systemctl is-enabled docker
```

Result:

```text
enabled
```

Runtime:

```bash
systemctl is-active docker
```

Result:

```text
active
```

Detailed state:

```text
ActiveState=active
SubState=running
UnitFileState=enabled
```

Docker unit:

```ini
[Install]
WantedBy=multi-user.target
```

## Important Difference

```text
enabled
```

means configured for automatic startup.

```text
active
```

means currently running.

These are independent states.

---

# 25. LAB 16 — Validate systemd Configuration

Validate test unit:

```bash
systemd-analyze verify /etc/systemd/system/devops-test.service
```

No output was returned.

This indicates no configuration error was reported.

Check boot timing:

```bash
systemd-analyze
```

Actual result:

```text
Startup finished in 3.306s (userspace)
graphical.target reached after 3.305s in userspace.
```

## Production Workflow

Before restarting a modified service:

```text
Edit unit
   |
   v
systemd-analyze verify
   |
   v
daemon-reload
   |
   v
restart
   |
   v
status
   |
   v
journalctl
```

---

# 26. LAB 17 — Startup Performance

## Command

```bash
systemd-analyze blame | head -15
```

Observed:

```text
2.032s landscape-client.service
1.360s dev-sdd.device
1.160s docker.service
1.026s snapd.seeded.service
1.000s networkd-dispatcher.service
725ms snapd.service
694ms containerd.service
570ms netplan-configure.service
496ms chrony.service
413ms rsyslog.service
```

Docker took:

```text
1.160s
```

during startup in this environment.

## Critical Chain

```bash
systemd-analyze critical-chain
```

The critical path showed:

```text
graphical.target
    |
multi-user.target
    |
snapd.seeded.service
    |
basic.target
    |
sockets.target
    |
sysinit.target
    |
systemd-udevd.service
```

## Important Interview Point

Do not assume the slowest service from `systemd-analyze blame` is automatically the service delaying the entire boot.

Use:

```bash
systemd-analyze critical-chain
```

to investigate the actual critical dependency path.

---

# 27. LAB 18 — Production Incident Simulation

Docker was intentionally stopped:

```bash
sudo systemctl stop docker
```

Output:

```text
Stopping 'docker.service', but its triggering units are still active:
docker.socket
```

Check:

```bash
systemctl is-active docker
```

Result:

```text
inactive
```

Status showed:

```text
Active: inactive (dead)
```

Docker exited cleanly:

```text
status=0/SUCCESS
Daemon shutdown complete
Deactivated successfully
Stopped docker.service
```

## RCA

The Docker service was intentionally stopped.

There was no evidence of a Docker application crash.

---

# 28. LAB 18 — Service Recovery

Docker was started:

```bash
sudo systemctl start docker
```

Validation:

```bash
systemctl is-active docker
```

Result:

```text
active
```

Status:

```text
Active: active (running)
Main PID: 2841 (dockerd)
```

Docker validation:

```bash
docker info
```

Result:

```text
Containers: 4
Running: 0
Stopped: 4
Images: 13
Server Version: 29.1.3
Storage Driver: overlayfs
Cgroup Driver: systemd
```

Additional validation:

```bash
docker info >/dev/null && echo "Docker validation: PASS"
```

Result:

```text
Docker validation: PASS
```

---

# 29. LAB 19 — Complete Service Investigation

Command:

```bash
systemctl show docker \
-p ActiveState \
-p SubState \
-p MainPID \
-p ExecMainStatus \
-p Restart
```

Actual result:

```text
ActiveState=active
SubState=running
Restart=always
MainPID=2841
ExecMainStatus=0
```

Docker socket:

```bash
systemctl status docker.socket --no-pager -l
```

Important output:

```text
Active: active (running)
Triggers: ● docker.service
Listen: /run/docker.sock (Stream)
```

Final validation:

```bash
systemctl is-enabled docker
systemctl is-active docker
systemctl is-active docker.socket
```

Result:

```text
enabled
active
active
```

---

# 30. LAB 20 — Cleanup

Temporary service was removed:

```bash
sudo systemctl stop devops-test.service
sudo rm -f /etc/systemd/system/devops-test.service
sudo systemctl daemon-reload
```

After removal:

```bash
systemctl status devops-test.service --no-pager
```

Result:

```text
Unit devops-test.service could not be found.
```

The `reset-failed` command returned:

```text
Failed to reset failed state of unit devops-test.service: Unit devops-test.service not loaded.
```

This was expected because the unit had already been removed and unloaded.

Final Docker validation:

```text
active
Docker validation: PASS
```

---

# 31. Production Incident Troubleshooting Runbook

When a Linux application/service is down:

## Step 1 — Check state

```bash
systemctl is-active application.service
```

## Step 2 — Check detailed status

```bash
systemctl status application.service --no-pager -l
```

Look for:

```text
failed
exit-code
Main PID
Result
Active state
```

## Step 3 — Check logs

```bash
journalctl -u application.service --no-pager -n 100
```

For current boot:

```bash
journalctl -u application.service --no-pager -b
```

## Step 4 — Check configuration

```bash
systemctl cat application.service
```

## Step 5 — Check dependencies

```bash
systemctl list-dependencies application.service
```

## Step 6 — Check detailed properties

```bash
systemctl show application.service \
-p ActiveState \
-p SubState \
-p MainPID \
-p ExecMainStatus \
-p Restart
```

## Step 7 — Validate configuration

```bash
systemd-analyze verify /path/to/service.service
```

## Step 8 — Reload configuration

```bash
sudo systemctl daemon-reload
```

## Step 9 — Restart

```bash
sudo systemctl restart application.service
```

## Step 10 — Validate

```bash
systemctl is-active application.service
systemctl status application.service --no-pager
```

Then validate the application itself:

```bash
curl http://localhost:8080
```

or the appropriate health check.

---

# 32. Production RCA Example

## Incident

Application unavailable on EC2.

## Detection

```bash
systemctl is-active myapp.service
```

Result:

```text
failed
```

## Investigation

```bash
systemctl status myapp.service --no-pager -l
```

Found:

```text
status=1/FAILURE
```

Then:

```bash
journalctl -u myapp.service --no-pager -n 100
```

Found application configuration error.

## Root Cause

Invalid application configuration.

## Fix

Correct configuration.

## Recovery

```bash
sudo systemctl daemon-reload
sudo systemctl restart myapp.service
```

## Validation

```bash
systemctl is-active myapp.service
```

Then application health check.

## Final Flow

```text
Incident
   |
   v
Detect
   |
   v
systemctl status
   |
   v
journalctl
   |
   v
RCA
   |
   v
Fix
   |
   v
daemon-reload
   |
   v
Restart
   |
   v
Health validation
   |
   v
Close incident
```

---

# 33. Common systemctl Commands

| Command                          | Purpose                                         |
| -------------------------------- | ----------------------------------------------- |
| `systemctl status service`       | Detailed service status                         |
| `systemctl start service`        | Start service                                   |
| `systemctl stop service`         | Stop service                                    |
| `systemctl restart service`      | Restart service                                 |
| `systemctl reload service`       | Reload application configuration when supported |
| `systemctl enable service`       | Enable startup                                  |
| `systemctl disable service`      | Disable startup                                 |
| `systemctl is-active service`    | Check running state                             |
| `systemctl is-enabled service`   | Check boot configuration                        |
| `systemctl is-failed service`    | Check failure state                             |
| `systemctl reset-failed service` | Clear failed state                              |
| `systemctl daemon-reload`        | Reload unit configuration                       |
| `systemctl cat service`          | Display unit file                               |
| `systemctl show service`         | Show service properties                         |
| `systemctl list-units`           | List loaded units                               |
| `systemctl list-dependencies`    | Show dependencies                               |

---

# 34. Common journalctl Commands

| Command                                     | Purpose                     |
| ------------------------------------------- | --------------------------- |
| `journalctl -u docker`                      | Docker service logs         |
| `journalctl -u docker -n 20`                | Latest 20 entries           |
| `journalctl -u docker -b`                   | Current boot logs           |
| `journalctl -u docker -f`                   | Follow logs                 |
| `journalctl -u docker --since "10 min ago"` | Recent time range           |
| `journalctl -u docker -p warning`           | Warning/error priority logs |

---

# 35. Common systemd Troubleshooting Mistakes

## Mistake 1 — Restarting without checking logs

Bad approach:

```bash
systemctl restart service
```

without understanding why it failed.

Better:

```bash
systemctl status service
journalctl -u service
```

Then fix the cause.

---

## Mistake 2 — Thinking reset-failed fixes the application

```bash
systemctl reset-failed service
```

only clears failure state.

It does not fix:

* Bad configuration
* Missing files
* Permission problems
* Port conflicts
* Dependency failures
* Application crashes

---

## Mistake 3 — Assuming restart policy solves everything

```ini
Restart=always
```

can cause repeated restarts when the application has a permanent failure.

Always investigate the logs.

---

## Mistake 4 — Forgetting daemon-reload

After modifying a unit file:

```bash
sudo systemctl daemon-reload
```

Then restart/start the service.

---

# 36. Terminal Troubleshooting Observed During Labs

During the labs, the terminal occasionally interpreted pasted control characters such as:

```text
[200~
```

which resulted in:

```text
systemctl: command not found
```

This was a **terminal paste/control-character issue**, not a systemd failure.

The corrected command worked normally.

Also, commands such as:

```bash
systemctl list-dependencies docker
```

opened the terminal pager. Exiting the pager or using:

```bash
--no-pager
```

avoids this behavior.

For automation and troubleshooting:

```bash
systemctl status docker --no-pager
```

is often easier to use.

---

# 37. AWS DevOps Relevance

systemd is highly relevant to Linux-based AWS workloads.

Examples:

### EC2 Docker Host

```text
EC2
 |
 +-- systemd
      |
      +-- docker.service
      |
      +-- containerd.service
```

### Jenkins Server

```text
EC2
 |
systemd
 |
jenkins.service
 |
Jenkins
```

### Nginx

```text
EC2
 |
systemd
 |
nginx.service
 |
Port 80/443
```

### Application

```text
EC2
 |
systemd
 |
myapp.service
 |
Java Application
 |
Port 8080
```

A DevOps engineer should be able to diagnose all of these using the same systemd troubleshooting methodology.

---

# 38. Enterprise Service Health Checklist

When investigating a production service:

```text
[ ] Is service active?
[ ] Is service enabled?
[ ] What is the Main PID?
[ ] What is the exit status?
[ ] What is the failure result?
[ ] What do journal logs show?
[ ] What dependencies exist?
[ ] Is the configuration valid?
[ ] Is restart configured?
[ ] Is the service in a restart loop?
[ ] Does the application port respond?
[ ] Does the health endpoint respond?
[ ] Are dependencies healthy?
[ ] Is the service consuming excessive resources?
[ ] Was the service recently changed?
```

---

# 39. Interview Questions & Answers

## Q1. What is systemd?

**Answer:**

> systemd is the Linux initialization and service management system. It normally runs as PID 1 and manages services, dependencies, startup, shutdown, logging integration, and process lifecycle.

---

## Q2. What is PID 1?

**Answer:**

> PID 1 is the first userspace process started by the Linux kernel. On a systemd-based Linux system, systemd normally runs as PID 1 and manages the rest of the system.

---

## Q3. Difference between start and enable?

**Answer:**

> `start` starts the service now. `enable` configures the service to start automatically during the appropriate boot target.

---

## Q4. Difference between stop and disable?

**Answer:**

> `stop` stops the currently running service. `disable` removes its automatic startup configuration. Disabling a service does not necessarily stop an already-running service.

---

## Q5. What does restart=on-failure mean?

**Answer:**

> It tells systemd to automatically restart the service when it exits unsuccessfully.

---

## Q6. What is RestartSec?

**Answer:**

> `RestartSec` defines how long systemd waits before attempting an automatic restart.

---

## Q7. What is daemon-reload?

**Answer:**

> `daemon-reload` makes systemd reload unit files after they have been changed. It does not restart the service by itself.

---

## Q8. What is journalctl?

**Answer:**

> `journalctl` is used to query logs collected by systemd-journald. I commonly use `journalctl -u service-name` to investigate service failures.

---

## Q9. How do you troubleshoot a failed service?

**Answer:**

> I first check `systemctl status`, then check `journalctl -u` logs, inspect the unit configuration and dependencies, identify the root cause, fix it, reload systemd if required, restart the service, and finally validate both the service and application health.

---

## Q10. What is After=?

**Answer:**

> `After=` controls startup ordering between units. It does not by itself create a dependency.

---

## Q11. Difference between Requires and Wants?

**Answer:**

> `Requires=` creates a stronger dependency relationship, while `Wants=` creates a softer dependency. Both can cause systemd to pull in another unit, but `Requires` expresses a stronger requirement.

---

## Q12. What happens if a service enters a restart loop?

**Answer:**

> I check the journal and application logs to determine why the process keeps failing. Automatic restart can help with transient failures, but a permanent configuration or application problem must be fixed rather than relying on repeated restarts.

---

## Q13. How do you check why a service failed?

```bash
systemctl status service
journalctl -u service
```

Then inspect:

```bash
systemctl show service
systemctl cat service
systemctl list-dependencies service
```

---

## Q14. How do you validate a systemd unit file?

```bash
systemd-analyze verify /path/to/service.service
```

---

## Q15. How do you investigate slow Linux boot?

**Answer:**

> I use `systemd-analyze` for overall startup time, `systemd-analyze blame` to identify units with high startup time, and `systemd-analyze critical-chain` to understand the dependency path affecting the critical startup chain.

---

# 40. Senior-Level Interview Scenario

## Scenario

> A production Java application on an EC2 server suddenly goes down. What would you do?

### Answer

> First I would confirm the service state using `systemctl is-active` and `systemctl status`. Then I would check `journalctl -u` for the exact failure. I would inspect the service configuration, dependencies, process exit status, and recent changes. After identifying the root cause, I would fix the configuration or application issue, run `daemon-reload` if the unit changed, restart the service, and validate the application health endpoint and port. I would also check whether the service is repeatedly restarting before closing the incident.

---

# 41. Senior-Level Scenario — Restart Loop

## Scenario

> Your service keeps restarting every few seconds. What do you check?

### Answer

```bash
systemctl status myapp.service
```

Then:

```bash
journalctl -u myapp.service --no-pager -n 100
```

Then:

```bash
systemctl show myapp.service \
-p Restart \
-p RestartUSec \
-p NRestarts \
-p ExecMainStatus
```

Then inspect:

```bash
systemctl cat myapp.service
```

I would determine whether the restart is caused by:

* Application crash
* Invalid configuration
* Missing file
* Permission problem
* Port conflict
* Dependency failure
* Environment variable problem
* Resource issue

The goal is to fix the **root cause**, not simply restart the service repeatedly.

---

# 42. Practical Command Cheat Sheet

```bash
# Check service
systemctl status docker --no-pager

# Start
sudo systemctl start docker

# Stop
sudo systemctl stop docker

# Restart
sudo systemctl restart docker

# Active?
systemctl is-active docker

# Enabled?
systemctl is-enabled docker

# Failed?
systemctl is-failed docker

# Clear failure state
sudo systemctl reset-failed docker

# Reload unit files
sudo systemctl daemon-reload

# Show unit
systemctl cat docker

# Show properties
systemctl show docker

# Dependencies
systemctl list-dependencies docker

# Logs
journalctl -u docker --no-pager

# Recent logs
journalctl -u docker --no-pager -n 50

# Current boot
journalctl -u docker --no-pager -b

# Verify configuration
systemd-analyze verify /path/to/service.service

# Boot performance
systemd-analyze

# Slow units
systemd-analyze blame

# Critical path
systemd-analyze critical-chain
```

---

# 43. Key Lessons Learned

### Service Management

```text
start
stop
restart
enable
disable
```

### Service Investigation

```text
status
show
cat
list-dependencies
```

### Logging

```text
journalctl
```

### Configuration

```text
systemd-analyze verify
daemon-reload
```

### Recovery

```text
Restart=on-failure
RestartSec=
```

### Incident Response

```text
Detect
  ↓
Investigate
  ↓
RCA
  ↓
Fix
  ↓
Restart
  ↓
Validate
```

---

# 44. Module Completion Status

```text
Module: 06-systemd-and-services

Practical Labs: 20
Completed: 20
Cleanup: Completed
Docker Validation: PASS
```

This module is complete and ready for Git commit/push.

---

# 45. Next Module

The next Linux module is:

```text
07-package-management
```

Main DevOps topics:

* apt
* dpkg
* package installation
* package removal
* package upgrades
* package repositories
* package troubleshooting
* dependency problems
* production package management
* AWS EC2 package operations
* incident scenarios
* interview questions
