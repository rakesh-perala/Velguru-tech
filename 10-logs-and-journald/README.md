10 — Logs and Journald
Module Overview
This module covers Linux logging, systemd journald, log filtering, log rotation, service troubleshooting, and production-style RCA.
OS: Ubuntu 26.04.1 LTS
Platform: WSL2
Labs: 50
Status: COMPLETE
DevOps Real-Time Flow
```text
Incident
   ↓
Identify affected service/process
   ↓
Find correct log source
   ↓
Filter by time / priority / service / process
   ↓
Correlate events
   ↓
Find Root Cause
   ↓
Apply approved fix
   ↓
Validate
   ↓
Document RCA
```
> These labs were performed on WSL2. WSL-specific messages should not automatically be treated as production-server failures.
---
1. Important Log Locations
Location	Purpose
`/var/log/syslog`	General system activity
`/var/log/auth.log`	Authentication, sudo and login activity
`/var/log/kern.log`	Kernel messages
`/var/log/dmesg`	Kernel/boot/hardware messages
`/var/log/dpkg.log`	Package activity
`/var/log/apt/`	APT activity
`/var/log/journal/`	Persistent systemd journal
`/var/log/wtmp`	Successful login/session records
`/var/log/btmp`	Failed login records
`/etc/logrotate.conf`	Global logrotate configuration
`/etc/logrotate.d/`	Package-specific rotation rules
`/var/lib/logrotate/status`	Logrotate state
journald → rsyslog
```text
Application / Service
        ↓
     journald
      ↙    ↘
 journal    rsyslog
              ↓
       /var/log/syslog
```
Effective configuration found during the labs:
```text
ForwardToSyslog=yes
```
---
2. LAB 01 — Understand `/var/log`
What: Understand the main Linux log directory.
Why: During incidents, the first step is identifying where the relevant evidence is stored.
Command:
```bash
sudo ls -lah /var/log
```
Explanation: Lists log files and directories with permissions, ownership and size.
---
3. LAB 02 — Read System Logs
What: Read general system activity.
Why: Useful for identifying service, OS and background-system events.
Command:
```bash
sudo tail -20 /var/log/syslog
```
Explanation: Displays the latest 20 syslog entries. Typical entries contain timestamp, host, process/service and message.
---
4. LAB 03 — Filter Logs by Keyword
What: Search logs for common incident keywords.
Why: Quickly locate errors, failures, warnings and permission problems.
Command:
```bash
sudo grep -aiE 'error|failed|warning|denied' /var/log/syslog | tail -20
```
Explanation: `-i` ignores case, `-a` treats binary-looking content as text, and `-E` enables multiple patterns.
---
5. LAB 04 — Search Logs by Time
What: Search logs for a particular time period.
Why: Incident timelines are critical for RCA.
Command:
```bash
sudo grep -a '2026-09-21T03:' /var/log/syslog | tail -20
```
Explanation: For structured journal data, `journalctl --since` and `--until` are generally more reliable than grep-based time filtering.
---
6. LAB 05 — journalctl Basics
What: Read systemd journal entries.
Why: `journalctl` provides structured, searchable access to system and service logs.
Command:
```bash
sudo journalctl -n 20 --no-pager
```
Explanation: `-n 20` shows the newest 20 entries and `--no-pager` prints directly to the terminal.
---
7. LAB 06 — Filter Journal by Service
What: View logs for one systemd service.
Why: Service-specific logs reduce noise during troubleshooting.
Command:
```bash
sudo journalctl -u sysstat-collect.service --no-pager
```
Production example:
```bash
sudo journalctl -u nginx --no-pager
```
Explanation: `-u` filters by systemd unit/service name.
---
8. LAB 07 — Current Boot Logs
What: View logs from the current boot.
Why: Useful after reboot when investigating startup, network, filesystem or service issues.
Command:
```bash
sudo journalctl -b --no-pager | tail -30
```
Explanation: `-b` selects the current boot.
---
9. LAB 08 — Follow Logs in Real Time
What: Watch new journal entries as they arrive.
Why: Useful while reproducing an application or service problem.
Command:
```bash
sudo journalctl -f
```
Explanation: `-f` follows the journal in real time. Stop with `Ctrl+C`.
---
10. LAB 09 — Filter by Time
What: Show only recent logs.
Why: Reduces noise during an active incident.
Command:
```bash
sudo journalctl --since "10 minutes ago" --no-pager
```
Explanation: `--since` defines the beginning of the time window.
---
11. LAB 10 — Filter by Priority
What: Filter logs by severity.
Why: Lets engineers focus on warnings and errors first.
Command:
```bash
sudo journalctl -p warning --since "30 minutes ago" --no-pager
```
Priority levels:
```text
0 emerg
1 alert
2 crit
3 err
4 warning
5 notice
6 info
7 debug
```
Explanation: `-p warning` includes warning and higher-severity messages.
---
12. LAB 11 — Kernel Logs
What: View kernel messages from journald.
Why: Useful for hardware, driver, networking, filesystem and kernel-level incidents.
Command:
```bash
sudo journalctl -k --no-pager | tail -30
```
Explanation: `-k` limits output to kernel messages.
---
13. LAB 12 — Previous Boot
What: Inspect the previous boot's logs.
Why: Useful when a problem appeared after a reboot.
Command:
```bash
sudo journalctl -b -1 --no-pager | tail -30
```
Explanation: `-b -1` selects the previous boot.
---
14. LAB 13 — Journal Disk Usage
What: Check how much disk space journald uses.
Why: Excessive logs can contribute to disk-space incidents.
Command:
```bash
sudo journalctl --disk-usage
```
Explanation: Shows active and archived journal disk usage without deleting anything.
---
15. LAB 14 — Journal Time Range + Disk
What: Combine disk and time investigation.
Why: Correlates log activity with filesystem capacity and an incident window.
Commands:
```bash
sudo journalctl --disk-usage
df -h
sudo journalctl --since "04:10:00" --until "04:20:00" --no-pager
```
Explanation: `df -h` checks filesystem capacity while the journal time range isolates relevant events.
---
16. LAB 15 — Errors Only
What: Display ERROR-level journal entries.
Why: Quickly identify potentially important failures.
Command:
```bash
sudo journalctl -p err --since "1 hour ago" --no-pager
```
Explanation: Filters to error and higher priority entries for the selected period.
---
17. LAB 16 — Filter by Process
What: Filter journal entries using the process command name.
Why: Useful when the service name is unknown or multiple components are involved.
Command:
```bash
sudo journalctl _COMM=wsl-pro-service --no-pager | tail -20
```
Production examples:
```bash
sudo journalctl _COMM=sshd
sudo journalctl _COMM=nginx
```
Explanation: `_COMM` is a structured journal field containing the process command name.
---
18. LAB 17 — Reverse Chronological Logs
What: Show newest journal entries first.
Why: The latest event is often the most useful starting point during an incident.
Command:
```bash
sudo journalctl -r -n 20 --no-pager
```
Explanation: `-r` reverses the output order and `-n 20` limits it to 20 entries.
---
19. LAB 18 — Boot History
What: List available journal boots.
Why: Helps select a specific boot for historical investigation.
Command:
```bash
sudo journalctl --list-boots
```
Then:
```bash
sudo journalctl -b -1
sudo journalctl -b -2
```
Explanation: Each boot receives an identifier and index that can be queried.
---
20. LAB 19 — Find Failed Services
What: Find systemd units currently in failed state.
Why: Fast first check during a service incident.
Command:
```bash
systemctl --failed
```
Explanation: Lists failed loaded units.
Typical workflow:
```bash
systemctl --failed
systemctl status <service>
sudo journalctl -u <service>
```
---
21. LAB 20 — Service Status
What: Check service state and recent messages.
Why: Combines service health with recent systemd information.
Command:
```bash
systemctl status sysstat-collect.service --no-pager
```
Explanation: Do not assume `inactive (dead)` means failure. Timer-triggered one-shot services can finish successfully and then become inactive.
---
22. LAB 21 — Full Service Status
What: Display the complete service status without truncating lines.
Why: Important details such as trigger relationships and exit codes can otherwise be missed.
Command:
```bash
systemctl status sysstat-collect.service -l --no-pager
```
Explanation: `-l` prevents line truncation and `--no-pager` keeps output terminal-friendly.
---
23. LAB 22 — Inspect Systemd Timer
What: Inspect a timer that launches a service.
Why: Many maintenance services run on schedules instead of staying active continuously.
Command:
```bash
systemctl status sysstat-collect.timer --no-pager
```
Flow:
```text
timer → service → work → success → service exits
```
---
24. LAB 23 — List All Systemd Timers
What: See scheduled systemd tasks.
Why: Useful for understanding scheduled maintenance such as log rotation and package updates.
Command:
```bash
systemctl list-timers --no-pager
```
Explanation: Shows timers, their next/last execution and the services they trigger.
---
25. LAB 24 — Check Log Rotation
What: Check the logrotate timer.
Why: Ensures log files have a scheduled rotation mechanism.
Command:
```bash
systemctl status logrotate.timer --no-pager
```
Explanation: The timer schedules `logrotate.service` to process configured log files.
---
26. LAB 25 — Global Logrotate Configuration
What: Read global logrotate settings.
Why: Explains default rotation frequency and retention behavior.
Command:
```bash
cat /etc/logrotate.conf
```
Important settings:
```text
weekly       → rotate weekly
rotate 4     → retain four rotations
create       → create replacement log file
include      → load package-specific rules
```
---
27. LAB 26 — Package-Specific Rules
What: Inspect application/package logrotate rules.
Why: Individual packages can define their own rotation behavior.
Command:
```bash
ls -lah /etc/logrotate.d/
```
Explanation: `/etc/logrotate.conf` normally includes rules from this directory.
---
28. LAB 27 — rsyslog Logrotate Rule
What: Inspect rotation rules for common rsyslog files.
Why: Shows how syslog files are rotated and how rsyslog is notified afterward.
Command:
```bash
cat /etc/logrotate.d/rsyslog
```
Flow:
```text
rsyslog → log file → logrotate → rotate/compress → notify rsyslog
```
Important directives include `rotate`, `weekly`, `missingok`, `notifempty`, `compress`, `delaycompress`, `sharedscripts` and `postrotate`.
---
29. LAB 28 — journald Configuration
What: Inspect the main journald configuration file.
Why: Understand storage, retention, rate limiting and forwarding options.
Command:
```bash
cat /etc/systemd/journald.conf
```
Explanation: Many settings may be commented because systemd defaults are being used. Drop-in configuration can override them.
---
30. LAB 29 — Effective journald Configuration
What: Inspect the effective configuration including drop-ins.
Why: The main config file alone may not show the final behavior.
Command:
```bash
sudo systemd-analyze cat-config systemd/journald.conf
```
Explanation: Shows the main configuration plus applicable configuration snippets.
---
31. LAB 30 — Journal Storage
What: Inspect journal metadata and storage information.
Why: Confirms whether persistent journal data exists and identifies journal/boot metadata.
Command:
```bash
sudo journalctl --header
```
Explanation: Displays journal header information including machine ID, boot ID and journal file metadata.
---
32. LAB 31 — Journal Integrity
What: Verify journal files.
Why: Useful when journal corruption or unclean shutdown is suspected.
Command:
```bash
sudo journalctl --verify
```
Explanation: Checks journal file integrity without modifying the journal.
---
33. LAB 32 — ISO Timestamp Format
What: Display journal timestamps in ISO-style format.
Why: Consistent timestamps make correlation across servers and tools easier.
Command:
```bash
sudo journalctl -n 20 -o short-iso --no-pager
```
Explanation: `-o short-iso` provides machine-friendly timestamps including timezone information.
---
34. LAB 33 — Time + Priority
What: Combine severity and time filtering.
Why: This is a common incident-triage pattern.
Command:
```bash
sudo journalctl -p warning --since "1 hour ago" --until "now" -o short-iso --no-pager
```
Explanation: Shows warning-and-higher entries for a specific period using ISO timestamps.
---
35. LAB 34 — Logrotate Dry Run
What: Test logrotate configuration without changing files.
Why: Safe validation before making or scheduling rotation changes.
Command:
```bash
sudo logrotate -d /etc/logrotate.conf
```
Explanation: `-d` runs debug/dry-run behavior and does not perform actual rotation.
---
36. LAB 35 — Logrotate State
What: Inspect the logrotate state database.
Why: Helps determine when configured logs were last rotated.
Command:
```bash
sudo cat /var/lib/logrotate/status
```
Explanation: The state file records previous rotation times for configured logs.
---
37. LAB 36 — Structured Journal Fields
What: View the metadata stored with a journal entry.
Why: Structured fields allow precise filtering and auditing.
Command:
```bash
sudo journalctl -n 1 -o verbose --no-pager
```
Useful fields include:
```text
PRIORITY
_UID
_GID
_BOOT_ID
_MACHINE_ID
_HOSTNAME
_TRANSPORT
SYSLOG_IDENTIFIER
_COMM
_PID
_SYSTEMD_UNIT
_CMDLINE
MESSAGE
```
Explanation: Unlike plain text logs, journald stores metadata that can be queried directly.
---
38. LAB 37 — SYSLOG_IDENTIFIER
What: Filter by syslog identifier.
Why: Useful for auditing a particular logging source such as sudo.
Command:
```bash
sudo journalctl SYSLOG_IDENTIFIER=sudo -n 10 --no-pager
```
Explanation: Filters entries whose `SYSLOG_IDENTIFIER` field matches the selected value.
---
39. LAB 38 — Service Logs
What: Read recent logs for a service.
Why: Faster and cleaner than searching the complete journal.
Command:
```bash
sudo journalctl -u sysstat-collect.service -n 10 --no-pager
```
Explanation: Combines service filtering with a small result window.
---
40. LAB 39 — Production Error Correlation
What: Investigate repeated errors across a time window.
Why: Repeated errors can reveal a recurring dependency or infrastructure problem.
Command:
```bash
sudo journalctl -p err --since "2 hours ago" --no-pager
```
Explanation: Correlate timestamp, component, message and frequency rather than treating a single error as the root cause.
---
41. LAB 40 — Service Error Check
What: Search one service for ERROR-level events.
Why: Quickly determine whether a service has recent error-priority journal entries.
Command:
```bash
sudo journalctl -p err -u sysstat-collect.service --since "24 hours ago" --no-pager
```
Explanation: Combines priority, service and time filters.
---
42. LAB 41 — Journal Disk Usage Recheck
What: Recheck journal storage usage.
Why: Useful when validating that log growth has not become a disk-space issue.
Command:
```bash
sudo journalctl --disk-usage
```
Explanation: Read-only check of active and archived journal usage.
---
43. LAB 42 — Effective journald Settings Filter
What: Extract important journald settings from effective configuration.
Why: Quickly inspect forwarding and retention-related settings.
Command:
```bash
sudo systemd-analyze cat-config systemd/journald.conf | grep -E '^(Storage|SystemMaxUse|SystemKeepFree|SystemMaxFileSize|SystemMaxFiles|MaxRetentionSec|MaxFileSec|ForwardToSyslog)'
```
Explanation: Filters the effective configuration output to the selected settings.
---
44. LAB 43 — Current Boot Errors
What: Investigate ERROR-level messages from the current boot.
Why: Useful immediately after startup problems or an outage.
Command:
```bash
sudo journalctl -b -p err --no-pager
```
Explanation: Combines current-boot selection with error-level filtering.
---
45. LAB 44 — Current Boot Warnings
What: Investigate warning-and-higher messages from the current boot.
Why: Helps identify early indicators that may explain a later failure.
Command:
```bash
sudo journalctl -b -p warning --no-pager
```
Explanation: Useful for startup, kernel, networking and service investigations. A warning is not automatically the root cause.
---
46. LAB 45 — Filter WSL Errors
What: Search the current boot using a journal message regex.
Why: Demonstrates precise message filtering.
Command:
```bash
sudo journalctl -b -g 'WSL.*ERROR' --no-pager
```
Explanation: `-g` searches journal messages using a regex. Be aware that command-audit entries can also match if the command text contains the pattern.
---
47. LAB 46 — WSL Errors With Exact Time
What: Combine message filtering with ISO timestamps.
Why: Exact timestamps make cross-system correlation easier.
Command:
```bash
sudo journalctl -b -g 'WSL.*ERROR' -o short-iso --no-pager
```
Explanation: Useful when correlating Linux logs with CI/CD, Kubernetes, monitoring or application events.
---
48. LAB 47 — Search Network Errors
What: Search journal messages for network-related terms.
Why: Helps investigate DNS, connectivity, CNI and runtime networking incidents.
Command:
```bash
sudo journalctl -b -g 'DNS|network|Network|connection|connect' --no-pager
```
Explanation: Search results must be correlated with service status and configuration; keyword matches alone do not prove root cause.
---
49. LAB 48 — Check CNI Configuration
What: Check Kubernetes/container networking configuration locations.
Why: Missing CNI configuration can prevent pod networking.
Commands:
```bash
sudo ls -lah /etc/cni/net.d/
sudo ls -lah /opt/cni/bin/
```
Explanation: `/etc/cni/net.d/` normally contains CNI configuration and `/opt/cni/bin/` is a common location for CNI plugin binaries. In this WSL lab environment the configuration directory was empty and the binary directory was absent. No changes were made.
---
50. LAB 49 — Container Runtime Investigation
What: Check containerd health and startup logs.
Why: Kubernetes node networking problems can originate from the container runtime or CNI layer.
Commands:
```bash
systemctl status containerd --no-pager
sudo journalctl -u containerd -b -n 30 --no-pager
```
Explanation: During the lab, containerd itself was running, while startup logs showed a CNI configuration problem. This demonstrates why service state and service logs must both be checked.
---
51. LAB 50 — Containerd Error-Only Query
What: Query only ERROR-priority containerd journal entries.
Why: Confirms whether current error-priority records exist for the service.
Command:
```bash
sudo journalctl -u containerd -b -p err --no-pager
```
Explanation: A filtered query can return no entries even when an earlier startup message existed at another priority. Always correlate with the full service log and configuration.
Investigation pattern:
```text
containerd status
      ↓
containerd startup logs
      ↓
CNI configuration
      ↓
CNI binaries
      ↓
node networking
      ↓
RCA
```
---
52. Production Incident Workflow
Scenario
An application cannot communicate with another service.
Step 1 — Service Health
```bash
systemctl --failed
systemctl status <service> --no-pager
```
Step 2 — Service Logs
```bash
sudo journalctl -u <service> --since "15 minutes ago" --no-pager
```
Step 3 — Errors
```bash
sudo journalctl -p err --since "15 minutes ago" --no-pager
```
Step 4 — Network
```bash
sudo journalctl -b -g 'DNS|network|connection|connect' --no-pager
```
Step 5 — Process
```bash
sudo journalctl _COMM=<process> --since "15 minutes ago"
```
Step 6 — Correlate
```text
Application Error
       ↓
Service Error
       ↓
Network Error
       ↓
Configuration
       ↓
Runtime / Infrastructure
       ↓
RCA
```
Step 7 — Validate
```bash
systemctl status <service> --no-pager
sudo journalctl -u <service> -n 50 --no-pager
```
Then validate actual application behavior.
---
53. Kubernetes / Container Runtime Example
For a Kubernetes node networking issue:
```bash
systemctl status containerd
sudo journalctl -u containerd --since "15 minutes ago"
sudo journalctl -b -g 'CNI|network|DNS|connection'
sudo ls -lah /etc/cni/net.d/
sudo ls -lah /opt/cni/bin/
```
Investigation flow:
```text
Pod Network Failure
       ↓
CNI Error
       ↓
containerd / kubelet logs
       ↓
CNI configuration
       ↓
Node networking
       ↓
RCA
```
---
54. Logrotate Troubleshooting
Check configuration:
```bash
cat /etc/logrotate.conf
ls -lah /etc/logrotate.d/
```
Safe test:
```bash
sudo logrotate -d /etc/logrotate.conf
```
Check state:
```bash
sudo cat /var/lib/logrotate/status
```
Check timer:
```bash
systemctl status logrotate.timer --no-pager
```
---
55. journald Troubleshooting Cheat Sheet
```bash
sudo journalctl -n 50 --no-pager
sudo journalctl -b
sudo journalctl -b -1
sudo journalctl -u nginx
sudo journalctl -u nginx -f
sudo journalctl -p err --since "1 hour ago"
sudo journalctl -p warning --since "1 hour ago"
sudo journalctl -k
sudo journalctl _COMM=sshd
sudo journalctl SYSLOG_IDENTIFIER=sudo
sudo journalctl -g 'error|failed|denied'
sudo journalctl --since "10 minutes ago"
sudo journalctl --since "04:10:00" --until "04:20:00"
sudo journalctl -r -n 50
sudo journalctl --disk-usage
sudo journalctl --verify
sudo journalctl --list-boots
```
---
56. Interview Q&A
What is journald?
`systemd-journald` is the systemd logging service. It collects structured logs from the kernel, services, applications and system components. `journalctl` queries those logs.
How do you check logs for one service?
```bash
sudo journalctl -u nginx
```
How do you follow logs?
```bash
sudo journalctl -u nginx -f
```
How do you check only errors?
```bash
sudo journalctl -p err --since "1 hour ago"
```
How do you check the previous boot?
```bash
sudo journalctl --list-boots
sudo journalctl -b -1
```
How do you check kernel logs?
```bash
sudo journalctl -k
```
What is logrotate?
Logrotate rotates old logs, retains configured copies, optionally compresses them, and creates replacement files.
How do you test logrotate safely?
```bash
sudo logrotate -d /etc/logrotate.conf
```
Why can `inactive (dead)` be healthy?
A timer-triggered one-shot service can start, complete successfully, and exit. Check `TriggeredBy`, `ExecStart`, and the exit status such as `0/SUCCESS`.
How do you troubleshoot a production service failure?
> First I check service health with `systemctl status` and `systemctl --failed`. Then I check service-specific journal logs, filter by time and priority, and correlate application, network, kernel and runtime events. After identifying the root cause, I apply the approved fix and validate both the service and application behavior.
---
57. Common Mistakes
Treating every warning as an outage.
Assuming `inactive (dead)` means failed.
Looking only at `/var/log/syslog`.
Ignoring incident timestamps.
Changing configuration before collecting evidence.
Treating WSL-specific messages as EC2 failures.
Calling an error message the root cause without correlation.
Ignoring disk usage.
Ignoring logrotate.
Performing destructive cleanup during investigation without approval.
---
58. Production Best Practices
Preserve the incident timeline.
Start with service health.
Use service-specific logs.
Filter by time.
Filter by priority.
Use structured journal fields.
Correlate application and infrastructure logs.
Check disk usage for log-related incidents.
Test logrotate safely.
Never assume an error is the root cause.
Collect evidence before production changes.
Validate after every approved fix.
Document RCA and preventive action.
Use centralized logging in enterprise environments.
Never commit secrets or sensitive logs to Git.
---
59. Module Completion Checklist
[x] `/var/log`
[x] syslog
[x] auth logs
[x] kernel logs
[x] journalctl basics
[x] service logs
[x] boot logs
[x] previous boot
[x] real-time log following
[x] time filtering
[x] priority filtering
[x] process filtering
[x] structured journal fields
[x] SYSLOG_IDENTIFIER
[x] boot history
[x] failed services
[x] systemd timers
[x] logrotate
[x] journald configuration
[x] effective configuration
[x] journal storage
[x] journal integrity
[x] kernel investigation
[x] network log investigation
[x] CNI investigation
[x] containerd investigation
[x] production RCA workflow
[x] interview preparation
---
60. Key Lessons Learned
```text
Logs are evidence.
        ↓
Evidence needs context.
        ↓
Context = time + service + process + environment.
        ↓
Correlation produces RCA.
        ↓
RCA leads to a safe fix.
        ↓
Validation proves the fix.
```
> **A single `journalctl` result is not enough for production RCA. Always correlate service status, historical logs, configuration, timestamps, runtime state and environment.**
---
Module 10 Status
COMPLETE ✅
50/50 practical labs completed.
No destructive logging changes were made during the labs.
