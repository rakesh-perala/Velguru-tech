# 07 — Linux Package Management

## 1. Business Requirement

In an enterprise Linux environment, application servers depend on hundreds of OS packages and shared libraries.

DevOps engineers must be able to:

* Install and remove packages safely
* Identify package versions
* Understand dependencies
* Investigate package upgrades
* Troubleshoot broken packages
* Trace shared-library problems
* Identify which package owns a file
* Verify package integrity
* Investigate package changes during incidents
* Validate package health before production changes
* Perform package-related RCA

This module uses Ubuntu 26.04 LTS and APT/DPKG.

---

# 2. Why Business Needs Package Management

Production applications depend on operating-system packages.

Example:

```text
Application
    |
    v
curl
    |
    v
libcurl4t64
    |
    v
libcurl.so.4
    |
    v
OpenSSL / system libraries
```

If one dependency is upgraded incorrectly, the application may fail.

A DevOps engineer therefore needs to understand the complete chain:

```text
Package
   ↓
Version
   ↓
Dependency
   ↓
Shared Library
   ↓
Application
   ↓
Production Impact
```

---

# 3. Real-Time Enterprise Scenario

### Incident

An application or automation job suddenly fails after an OS package update.

The engineer investigates:

```text
Incident
   |
   v
Check package status
   |
   v
Check installed version
   |
   v
Check candidate version
   |
   v
Check dependencies
   |
   v
Check shared libraries
   |
   v
Check APT history
   |
   v
Identify package change
   |
   v
Validate package integrity
   |
   v
Run system health checks
```

This module practiced exactly this type of investigation using `curl`, `libcurl4t64`, `openssh-client`, and `openssl`.

---

# 4. Environment

```text
OS       : Ubuntu 26.04.1 LTS
Codename : resolute
APT      : 3.2.0
DPKG     : 1.23.7
Kernel   : 6.18.33.1-microsoft-standard-WSL2
```

Important:

This lab was performed inside WSL2, not on a production EC2 server.

---

# 5. APT vs DPKG

## APT

APT is the high-level package management system.

Examples:

```bash
apt update
apt search curl
apt show curl
sudo apt install curl
sudo apt remove curl
sudo apt upgrade
```

APT handles:

* Repository metadata
* Dependency resolution
* Package downloads
* Package installation
* Package upgrades

---

## DPKG

DPKG is the lower-level Debian package management system.

Examples:

```bash
dpkg -s curl
dpkg -l curl
dpkg -L curl
dpkg -S /usr/bin/curl
dpkg -V curl
```

DPKG handles installed `.deb` packages and package database information.

### Simple interview explanation

> APT is the high-level package manager that handles repositories and dependencies, while DPKG is the lower-level package management tool that manages installed Debian packages.

---

# 6. LAB 01 — Repository Update

## Command

```bash
sudo apt update
```

Initial execution without sudo failed:

```text
Error: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)
Error: Unable to lock directory /var/lib/apt/lists/
Warning: Problem unlinking /var/cache/apt/pkgcache.bin - RemoveCaches (13: Permission denied)
```

## RCA

APT needs permission to modify package metadata under system-owned directories.

The normal user did not have sufficient privileges.

## Fix

```bash
sudo apt update
```

Successful result included:

```text
Hit:1 https://apt.releases.hashicorp.com resolute InRelease
Hit:2 http://security.ubuntu.com/ubuntu resolute-security InRelease
Hit:3 http://archive.ubuntu.com/ubuntu resolute InRelease
Hit:4 https://prod-cdn.packages.k8s.io/repositories/isv:/kubernetes:/core:/stable:/v1.35/deb InRelease
Hit:5 http://archive.ubuntu.com/ubuntu resolute-updates InRelease
Hit:6 http://archive.ubuntu.com/ubuntu resolute-backports InRelease

All packages are up to date.
```

Exit status:

```bash
echo $?
```

```text
0
```

### Enterprise lesson

Always use appropriate privilege escalation for system package operations.

---

# 7. LAB 02 — Search and Inspect Packages

## Search

```bash
apt search curl
```

Relevant result:

```text
curl/resolute-updates,resolute-security,now 8.18.0-1ubuntu2.5 amd64
  command line tool for transferring data with URL syntax
```

## Package information

```bash
apt show curl
```

Important information:

```text
Package: curl
Version: 8.18.0-1ubuntu2.5
Priority: optional
Section: web
Origin: Ubuntu
Installed-Size: 523 kB
Depends: libcurl4t64
Recommends: bash-completion
Homepage: https://curl.se/
```

## DPKG package status

```bash
dpkg -s curl
```

Result:

```text
Package: curl
Status: install ok installed
Version: 8.18.0-1ubuntu2.5
```

## Short explanation

```text
apt search
    ↓
Find package

apt show
    ↓
Read repository/package metadata

dpkg -s
    ↓
Check installed package state
```

---

# 8. LAB 03 — Locate Package Files

## List files

```bash
dpkg -L curl
```

Important file:

```text
/usr/bin/curl
```

## Find package owner

```bash
dpkg -S /usr/bin/curl
```

Result:

```text
curl: /usr/bin/curl
```

## Locate executable

```bash
which curl
```

Result:

```text
/usr/bin/curl
```

## Verify version

```bash
curl --version
```

Result:

```text
curl 8.18.0
libcurl/8.18.0
OpenSSL/3.5.5
```

### Enterprise troubleshooting use

If an application says:

```text
curl: command not found
```

the engineer can check:

```bash
which curl
dpkg -S /usr/bin/curl
dpkg -s curl
```

---

# 9. LAB 04 — Install Package

```bash
sudo apt install tree
```

Result:

```text
tree is already the newest version (2.3.1-1).

Upgrading: 0
Installing: 0
Removing: 0
```

Verification:

```bash
tree --version
```

```text
tree v2.3.1
```

Package status:

```bash
dpkg -s tree
```

```text
Package: tree
Status: install ok installed
Version: 2.3.1-1
```

---

# 10. LAB 05 — Package Candidate and Installed Version

```bash
apt-cache policy curl
```

Result:

```text
Installed: 8.18.0-1ubuntu2.5
Candidate: 8.18.0-1ubuntu2.5
```

For tree:

```text
Installed: 2.3.1-1
Candidate: 2.3.1-1
```

### Meaning

```text
Installed
    ↓
Currently installed version

Candidate
    ↓
Version APT would install/upgrade to
```

If:

```text
Installed: 1.0
Candidate: 1.1
```

then an upgrade is available.

If both are equal:

```text
Installed: 1.1
Candidate: 1.1
```

then no upgrade is currently available.

---

# 11. LAB 06 — Check Available Upgrades

```bash
apt list --upgradable
```

No output.

Then:

```bash
sudo apt upgrade
```

Result:

```text
Upgrading: 0
Installing: 0
Removing: 0
Not Upgrading: 0
```

System was already current.

---

# 12. LAB 07 — DPKG Package Database

```bash
dpkg -l curl
dpkg -l tree
```

Both returned:

```text
ii
```

Meaning:

```text
i = desired state: install
i = current state: installed
```

Package database:

```bash
ls -lh /var/lib/dpkg/status
```

Example:

```text
-rw-r--r-- 1 root root 667K Sep 20 15:49 /var/lib/dpkg/status
```

### Important

`/var/lib/dpkg/status` contains package state information.

---

# 13. LAB 08 — Package Dependencies

```bash
apt-cache depends curl
```

Result:

```text
curl
  Depends: libcurl4t64
  Depends: libc6
  Depends: zlib1g
  Recommends: bash-completion
```

Installed package metadata:

```bash
dpkg -s curl
```

```text
Depends: libcurl4t64 (= 8.18.0-1ubuntu2.5), libc6, zlib1g
Recommends: bash-completion
```

### Dependency chain

```text
curl
 |
 +-- libcurl4t64
 |
 +-- libc6
 |
 +-- zlib1g
```

---

# 14. LAB 09 — Remove and Reinstall Package

Before removal:

```bash
tree --version
```

```text
tree v2.3.1
```

Remove:

```bash
sudo apt remove tree
```

Result:

```text
Removing tree (2.3.1-1) ...
Processing triggers for man-db ...
```

Verify:

```bash
which tree
```

No output.

Reinstall:

```bash
sudo apt install tree
```

Successful installation:

```text
Selecting previously unselected package tree.
Unpacking tree ...
Setting up tree ...
```

Final:

```bash
tree --version
```

```text
tree v2.3.1
```

### Enterprise lesson

Package reinstall can restore a missing package executable without manually copying binaries.

---

# 15. LAB 10 — Download `.deb` Without Installing

```bash
apt download tree
```

Downloaded:

```text
tree_2.3.1-1_amd64.deb
```

Size:

```text
53K
```

Inspect metadata:

```bash
dpkg-deb -I tree_*.deb
```

Important:

```text
Package: tree
Version: 2.3.1-1
Architecture: amd64
Depends: libc6 (>= 2.38)
```

Inspect files:

```bash
dpkg-deb -c tree_*.deb
```

Included:

```text
/usr/bin/tree
/usr/share/man/man1/tree.1.gz
```

### Important distinction

```text
apt download
    ↓
Download only

apt install
    ↓
Install package

dpkg-deb -I
    ↓
Inspect package metadata

dpkg-deb -c
    ↓
Inspect package contents
```

---

# 16. LAB 11 — Install Local `.deb`

```bash
sudo apt install ./tree_2.3.1-1_amd64.deb
```

Result:

```text
tree is already the newest version (2.3.1-1).
```

Verification:

```bash
dpkg -s tree
```

```text
Status: install ok installed
Version: 2.3.1-1
```

---

# 17. LAB 12 — APT Cache Cleanup

Inspect:

```bash
ls -lh /var/cache/apt/archives/
```

No cached `.deb` files were present.

Run:

```bash
sudo apt clean
```

The cache remained effectively unchanged because there were no cached package archives to remove.

### Enterprise use

Useful when package cache consumes significant disk space.

---

# 18. LAB 13 — APT Repositories

Configured repositories included:

```text
/etc/apt/sources.list.d/hashicorp.list
/etc/apt/sources.list.d/kubernetes.list
/etc/apt/sources.list.d/ubuntu.sources
```

HashiCorp:

```text
deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com resolute main
```

Kubernetes:

```text
deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /
```

### Enterprise lesson

Third-party repositories should use trusted signing keys and should be managed carefully.

---

# 19. LAB 14 — Check Broken Packages

```bash
sudo dpkg --audit
```

No output.

Then:

```bash
sudo apt-get check
```

Result:

```text
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
```

Exit code:

```text
0
```

### Meaning

The package database and dependency state were healthy.

---

# 20. LAB 15 — Package Hold

Check holds:

```bash
apt-mark showhold
```

Initially:

```text
No output
```

Hold tree:

```bash
sudo apt-mark hold tree
```

Result:

```text
tree set on hold.
```

Verify:

```bash
apt-mark showhold
```

```text
tree
```

### Why use package hold?

A production server may require a specific package version because a newer version has not yet been validated.

---

# 21. LAB 16 — Remove Package Hold

```bash
sudo apt-mark unhold tree
```

Result:

```text
Canceled hold on tree.
```

Verify:

```bash
apt-mark showhold
```

No output.

---

# 22. LAB 17 — Package Configuration Files

For curl:

```bash
dpkg-query -W -f='${Conffiles}\n' curl
```

No registered `/etc` conffiles were returned.

Also:

```bash
dpkg -L curl | grep -E '^/etc/'
```

No output.

### Lesson

Not every package owns configuration files under `/etc`.

---

# 23. LAB 18 — Search NGINX Package

```bash
apt-cache search nginx | head -10
```

Important results:

```text
nginx
nginx-common
nginx-core
nginx-doc
```

Check candidate:

```bash
apt-cache policy nginx
```

```text
Installed: (none)
Candidate: 1.28.3-2ubuntu1.11
```

Package metadata:

```bash
apt show nginx
```

Important:

```text
Package: nginx
Version: 1.28.3-2ubuntu1.11
Depends: libc6
Depends: libcrypt1
Depends: libpcre2-8-0
Depends: libssl3t64
Depends: zlib1g
Depends: nginx-common
```

---

# 24. LAB 19 — Download NGINX `.deb`

```bash
apt download nginx
```

Downloaded:

```text
nginx_1.28.3-2ubuntu1.11_amd64.deb
```

Size:

```text
603K
```

Inspect:

```bash
dpkg-deb -I nginx_*.deb
```

Important:

```text
Package: nginx
Version: 1.28.3-2ubuntu1.11
Architecture: amd64
```

NGINX was intentionally **not installed**.

---

# 25. LAB 20 — Inspect NGINX Package Contents

```bash
dpkg-deb -c nginx_*.deb
```

Important executable:

```text
/usr/sbin/nginx
```

The package also contains documentation and man pages.

Dependency information:

```bash
apt-cache depends nginx
```

Includes:

```text
Depends: libc6
Depends: libcrypt1
Depends: libpcre2-8-0
Depends: libssl3t64
Depends: zlib1g
Depends: nginx-common
```

Verification:

```bash
dpkg -s nginx
```

Result:

```text
package 'nginx' is not installed
```

This confirmed inspection was performed without installing NGINX.

---

# 26. LAB 21 — Repair/Health Commands

Check package audit:

```bash
sudo dpkg --audit
```

No output.

Check dependencies:

```bash
sudo apt-get check
```

Clean.

Run:

```bash
sudo dpkg --configure -a
```

No output.

Run:

```bash
sudo apt-get -f install
```

Result:

```text
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
```

### Important

`apt-get -f install` means:

> Fix broken dependencies if they exist.

It does not mean the system is automatically broken every time the command is executed.

---

# 27. LAB 22 — Simulate Package Installation

Instead of changing the system:

```bash
apt-get install --simulate nginx
```

Output showed:

```text
The following NEW packages will be installed:
  nginx nginx-common
```

No packages were actually installed.

### Enterprise use

Simulation allows engineers to preview changes before modifying production.

```text
Change request
     ↓
APT simulation
     ↓
Review dependencies
     ↓
Review packages
     ↓
Approve
     ↓
Real installation
```

---

# 28. LAB 23 — APT Transaction History

APT history:

```bash
sudo tail -20 /var/log/apt/history.log
```

Examples captured:

```text
apt install sysstat
apt remove tree
apt install tree
```

Example:

```text
Start-Date: 2026-09-20 17:22:12
Commandline: apt remove tree
Remove: tree:amd64 (2.3.1-1)
End-Date: 2026-09-20 17:22:14
```

Then:

```text
Start-Date: 2026-09-20 17:22:27
Commandline: apt install tree
Install: tree:amd64 (2.3.1-1)
End-Date: 2026-09-20 17:22:29
```

Terminal execution details:

```bash
sudo tail -30 /var/log/apt/term.log
```

### Difference

```text
history.log
    ↓
What package transaction happened

term.log
    ↓
Detailed terminal execution
```

---

# 29. LAB 24 — Identify Packages Changed During a Time Window

Command:

```bash
sudo grep -E "^(Install|Upgrade|Remove):" /var/log/apt/history.log
```

Observed enterprise-related packages included:

```text
docker.io
docker-compose-v2
kubectl
maven
openjdk-17-jdk
terraform
acl
attr
sysstat
tree
```

Core system packages also appeared in upgrade transactions:

```text
systemd
libc6
openssl
openssh-client
curl
iproute2
```

### Incident investigation lesson

APT history can identify whether an application failure happened after a package transaction.

---

# 30. LAB 25 — Investigate CURL Upgrade

Search history:

```bash
grep -E "^(Install|Upgrade|Remove):" /var/log/apt/history.log | grep -w "curl"
```

Observed:

```text
8.18.0-1ubuntu2.4
        ↓
8.18.0-1ubuntu2.5
```

Current:

```bash
apt-cache policy curl
```

```text
Installed: 8.18.0-1ubuntu2.5
Candidate: 8.18.0-1ubuntu2.5
```

Status:

```text
curl 8.18.0-1ubuntu2.5 install ok installed
```

---

# 31. LAB 26 — Verify Critical Packages

```bash
dpkg-query -W -f='${Package} ${Version} ${Status}\n' \
curl git openssh-client wget
```

Result:

```text
curl 8.18.0-1ubuntu2.5 install ok installed
git 1:2.53.0-1ubuntu1 install ok installed
openssh-client 1:10.2p1-2ubuntu3.6 install ok installed
wget 1.25.0-2ubuntu4.4 install ok installed
```

---

# 32. LAB 27 — SSH Package Upgrade Investigation

Scenario:

> SSH connectivity may have stopped after a package update.

We did not intentionally break SSH.

APT history showed:

```text
openssh-client
1:10.2p1-2ubuntu3.5
        ↓
1:10.2p1-2ubuntu3.6
```

The same transaction included updates to:

```text
curl
libcurl4t64
openssl
libssl3t64
```

Verification:

```bash
dpkg-query -W -f='${Package} ${Version} ${Status}\n' \
curl libcurl4t64 openssl libssl3t64
```

Result:

```text
curl 8.18.0-1ubuntu2.5 install ok installed
libcurl4t64 8.18.0-1ubuntu2.5 install ok installed
libssl3t64 3.5.5-1ubuntu3.5 install ok installed
openssl 3.5.5-1ubuntu3.5 install ok installed
```

### Important environment note

This is WSL2 and does not have an SSH server running.

Therefore, absence of `ssh.service` here is not evidence of an SSH incident.

---

# 33. LAB 28 — Reboot Requirement Investigation

Attempted:

```bash
sudo needs-restarting -r
```

Result:

```text
sudo: 'needs-restarting': command not found
```

Kernel:

```bash
uname -r
```

```text
6.18.33.1-microsoft-standard-WSL2
```

### Lesson

`needs-restarting` is not universally available on Ubuntu/WSL2.

Do not install additional packages simply to force a lab command.

WSL2 kernel management differs from a normal EC2 Linux server.

---

# 34. LAB 29 — Candidate Version Check

```bash
apt list --upgradable
```

No output.

Check OpenSSH:

```bash
apt-cache policy openssh-client
```

```text
Installed: 1:10.2p1-2ubuntu3.6
Candidate: 1:10.2p1-2ubuntu3.6
```

Therefore:

```text
Installed = Candidate
```

No current upgrade available.

---

# 35. LAB 30 — Multi-Package Version Validation

```bash
for pkg in curl openssh-client openssl git; do
  echo "===== $pkg ====="
  apt-cache policy "$pkg" | grep -E "Installed:|Candidate:"
done
```

Result:

```text
===== curl =====
Installed: 8.18.0-1ubuntu2.5
Candidate: 8.18.0-1ubuntu2.5

===== openssh-client =====
Installed: 1:10.2p1-2ubuntu3.6
Candidate: 1:10.2p1-2ubuntu3.6

===== openssl =====
Installed: 3.5.5-1ubuntu3.5
Candidate: 3.5.5-1ubuntu3.5

===== git =====
Installed: 1:2.53.0-1ubuntu1
Candidate: 1:2.53.0-1ubuntu1
```

Final DPKG state:

```text
curl             8.18.0-1ubuntu2.5
git              1:2.53.0-1ubuntu1
openssh-client   1:10.2p1-2ubuntu3.6
openssl          3.5.5-1ubuntu3.5
```

All:

```text
install ok installed
```

---

# 36. LAB 31 — Review Recent System Upgrades

APT history showed upgrades to:

```text
systemd
libc6
openssl
openssh-client
iproute2
netplan.io
libcurl4t64
curl
```

Example:

```text
curl:
8.18.0-1ubuntu2.4
        ↓
8.18.0-1ubuntu2.5
```

This is useful during production RCA because core-library upgrades can affect multiple applications.

---

# 37. LAB 32 — Package and Service Investigation

Package verification:

```bash
dpkg-query -W -f='${Package} ${Version} ${Status}\n' \
openssh-client openssl curl
```

Result:

```text
curl 8.18.0-1ubuntu2.5 install ok installed
openssh-client 1:10.2p1-2ubuntu3.6 install ok installed
openssl 3.5.5-1ubuntu3.5 install ok installed
```

Running services included:

```text
systemd-journald.service
systemd-logind.service
systemd-resolved.service
systemd-udevd.service
```

No SSH server service was running.

### Lesson

Installed package ≠ running service.

For example:

```text
openssh-client installed
        ≠
SSH server running
```

---

# 38. LAB 33 — Package-Managed Conffiles

OpenSSH:

```bash
dpkg-query -W -f='${Conffiles}\n' openssh-client
```

Result:

```text
/etc/ssh/ssh_config c3bfd7bdcf3d8fcb7a72646bb96d0839
```

OpenSSL:

```bash
dpkg-query -W -f='${Conffiles}\n' openssl
```

Result:

```text
/etc/ssl/openssl.cnf fdfc5ee0359038bcd843534a89ef4420
```

### Meaning

DPKG tracks package-managed configuration files and associated checksums.

---

# 39. LAB 34 — `debsums` Investigation

Attempted:

```bash
sudo debsums -c openssh-client
```

Result:

```text
sudo: 'debsums': command not found
```

The tool was not installed.

### Enterprise lesson

Do not install extra troubleshooting utilities on a production server without a reason/change approval.

Existing package tools such as:

```bash
dpkg -V
dpkg --audit
```

can provide useful validation.

---

# 40. LAB 35 — Identify Configuration File Owner

```bash
dpkg-query -S /etc/ssh/ssh_config
```

Result:

```text
openssh-client: /etc/ssh/ssh_config
```

For OpenSSL:

```bash
dpkg-query -S /etc/ssl/openssl.cnf
```

Result:

```text
openssl: /etc/ssl/openssl.cnf
```

File details:

```text
/etc/ssh/ssh_config
/etc/ssl/openssl.cnf
```

were owned by:

```text
root:root
```

---

# 41. LAB 36 — Repository Source Validation

For critical packages:

```text
curl
openssh-client
openssl
git
```

the installed version matched the repository candidate.

Example:

```text
curl
Installed: 8.18.0-1ubuntu2.5
Candidate: 8.18.0-1ubuntu2.5
```

This confirmed there was no pending repository upgrade for those packages.

---

# 42. LAB 37 — Available Package Versions

```bash
apt-cache madison curl
```

Result:

```text
curl | 8.18.0-1ubuntu2.5 | resolute-updates
curl | 8.18.0-1ubuntu2.5 | resolute-security
curl | 8.18.0-1ubuntu2   | resolute/main
```

The previous `.4` version was not currently available from the configured repositories.

### Enterprise lesson

A previous package version may exist in package history but no longer be available from currently configured repositories.

---

# 43. LAB 38 — Safe Downgrade Simulation

Attempted:

```bash
apt-get install --simulate curl=8.18.0-1ubuntu2
```

APT reported dependency conflict:

```text
curl : Depends: libcurl4t64 (= 8.18.0-1ubuntu2)
```

but the available installed/candidate library was:

```text
libcurl4t64 8.18.0-1ubuntu2.5
```

### RCA

CURL and libcurl4t64 versions must match:

```text
curl 8.18.0-1ubuntu2
        |
        +---- libcurl4t64 8.18.0-1ubuntu2
```

The required old library version was not installable from current repositories.

### Important

This was only a simulation.

No downgrade occurred.

---

# 44. LAB 39 — Verify CURL Dependency Matching

```bash
apt-cache policy curl libcurl4t64
```

Both:

```text
Installed: 8.18.0-1ubuntu2.5
Candidate: 8.18.0-1ubuntu2.5
```

DPKG:

```text
curl 8.18.0-1ubuntu2.5 install ok installed
libcurl4t64 8.18.0-1ubuntu2.5 install ok installed
```

Dependency:

```bash
apt-cache depends curl
```

```text
Depends: libcurl4t64
Depends: libc6
Depends: zlib1g
```

---

# 45. LAB 40 — Reverse Dependencies

```bash
apt-cache rdepends libcurl4t64
```

The repository showed many reverse dependencies, including:

```text
curl
libreoffice-core
libclamav12
clamav
transmission
systemd-container
```

### Important distinction

`apt-cache rdepends` shows packages in repository metadata that can depend on the package.

It does **not** necessarily mean every listed package is installed on the machine.

---

# 46. LAB 41 — Find Installed Reverse Dependency

Command:

```bash
dpkg-query -W -f='${binary:Package}\n' | while read pkg; do
  dpkg-query -W -f='${Depends}\n' "$pkg" 2>/dev/null |
  grep -q 'libcurl4t64' && echo "$pkg"
done
```

Result:

```text
curl
```

Installed library:

```text
libcurl4t64 8.18.0-1ubuntu2.5 install ok installed
```

### Important

Repository reverse dependencies:

```text
many packages
```

Currently installed direct dependency:

```text
curl
```

---

# 47. LAB 42 — Multi-Level Dependency Chain

CURL dependencies:

```text
curl
 ├── libcurl4t64
 ├── libc6
 └── zlib1g
```

Then:

```bash
apt-cache depends libcurl4t64
```

showed dependencies including:

```text
libbrotli1
libc6
libgssapi-krb5-2
libidn2-0
libldap2
libnghttp2-14
libpsl5t64
librtmp1
libssh2-1t64
libssl3t64
libzstd1
zlib1g
```

### Enterprise lesson

A single application package can indirectly depend on a large library tree.

---

# 48. LAB 43 — Package Verification

```bash
dpkg -V curl
```

No output.

Then:

```bash
sudo dpkg --audit
```

No output.

### Interpretation

No package integrity mismatch or DPKG audit issue was reported by these checks.

---

# 49. LAB 44 — Identify Shared Library

```bash
dpkg -L libcurl4t64 | grep -E '\.so(\.|$)'
```

Result:

```text
/usr/lib/x86_64-linux-gnu/libcurl.so.4.8.0
/usr/lib/x86_64-linux-gnu/libcurl.so.4
```

Ownership:

```bash
dpkg -S /usr/lib/x86_64-linux-gnu/libcurl.so.4.8.0
```

Result:

```text
libcurl4t64:amd64: /usr/lib/x86_64-linux-gnu/libcurl.so.4.8.0
```

---

# 50. LAB 45 — Runtime Library Investigation

Command:

```bash
ldd "$(which curl)" | grep -E 'libcurl|libssl|libcrypto'
```

Result:

```text
libcurl.so.4 => /usr/lib/x86_64-linux-gnu/libcurl.so.4
libssl.so.3 => /usr/lib/x86_64-linux-gnu/libssl.so.3
libcrypto.so.3 => /usr/lib/x86_64-linux-gnu/libcrypto.so.3
```

Resolve symlink:

```bash
readlink -f /usr/lib/x86_64-linux-gnu/libcurl.so.4
```

Result:

```text
/usr/lib/x86_64-linux-gnu/libcurl.so.4.8.0
```

### Runtime chain

```text
curl executable
      |
      v
libcurl.so.4
      |
      v
libcurl.so.4.8.0
      |
      v
libcurl4t64 package
```

---

# 51. LAB 46 — Shared Library File Investigation

```bash
ls -lh /usr/lib/x86_64-linux-gnu/libcurl.so.4*
```

Result:

```text
libcurl.so.4 -> libcurl.so.4.8.0
libcurl.so.4.8.0
```

File:

```text
Size: 991856 bytes
Owner: root
Group: root
Permissions: 0644
```

`stat` showed:

```text
Modify: 2026-08-21 18:55:56
Change: 2026-09-18 14:29:37
Birth:  2026-09-18 14:29:37
```

The timestamps correlate with the package transaction investigated on September 18.

### Important RCA principle

Timestamp correlation is evidence for investigation, but timestamp alone is not proof of causation.

The stronger evidence came from APT transaction history.

---

# 52. LAB 47 — Library Integrity Check

```bash
dpkg -V libcurl4t64
```

No output.

Raw checksum:

```bash
md5sum /usr/lib/x86_64-linux-gnu/libcurl.so.4.8.0
```

Result:

```text
5710510b4bce01f4e9e22ddf992aa8cf
```

### Important

An MD5 value by itself does not prove a file is correct.

A trusted reference checksum is required for comparison.

---

# 53. LAB 48 — Complete CURL Library Ownership Chain

File owner:

```bash
dpkg -S /usr/lib/x86_64-linux-gnu/libcurl.so.4.8.0
```

```text
libcurl4t64:amd64
```

Package:

```text
Package: libcurl4t64
Version: 8.18.0-1ubuntu2.5
Status: install ok installed
```

Complete chain:

```text
curl
 ↓
libcurl4t64
 ↓
libcurl.so.4
 ↓
libcurl.so.4.8.0
 ↓
libcurl4t64 package
 ↓
8.18.0-1ubuntu2.5
```

---

# 54. LAB 49 — Correlate Library Change With APT History

APT history showed:

```text
Start-Date: 2026-09-18 14:29:10
Commandline: apt upgrade -y
```

Within the transaction:

```text
libcurl4t64:
8.18.0-1ubuntu2.4
        ↓
8.18.0-1ubuntu2.5
```

Also:

```text
curl:
8.18.0-1ubuntu2.4
        ↓
8.18.0-1ubuntu2.5
```

And:

```text
openssh-client:
1:10.2p1-2ubuntu3.5
        ↓
1:10.2p1-2ubuntu3.6
```

### RCA chain

```text
APT upgrade
    ↓
libcurl4t64 upgraded
    ↓
libcurl shared library changed
    ↓
curl upgraded to matching version
    ↓
Package/runtime dependency verified
```

This is the type of evidence-based investigation used during production package incidents.

---

# 55. LAB 50 — Final Package Health Validation

## DPKG audit

```bash
sudo dpkg --audit
```

Result:

```text
No output
```

Meaning:

```text
No incomplete/broken package state reported
```

## Dependency check

```bash
sudo apt-get check
```

Result:

```text
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
```

No dependency errors.

## Upgrade check

```bash
apt list --upgradable 2>/dev/null
```

Result:

```text
No output
```

No pending upgrades.

## Critical package validation

```bash
dpkg-query -W -f='${Package} ${Version} ${Status}\n' \
curl libcurl4t64 openssh-client openssl git
```

Result:

```text
curl 8.18.0-1ubuntu2.5 install ok installed
git 1:2.53.0-1ubuntu1 install ok installed
libcurl4t64 8.18.0-1ubuntu2.5 install ok installed
openssh-client 1:10.2p1-2ubuntu3.6 install ok installed
openssl 3.5.5-1ubuntu3.5 install ok installed
```

### Final status

```text
DPKG health       : PASS
APT dependency    : PASS
Pending upgrades  : NONE
Critical packages : PASS
```

---

# 56. Production Package Incident RCA Workflow

When an application fails after an OS update:

## Step 1 — Check package health

```bash
sudo dpkg --audit
sudo apt-get check
```

## Step 2 — Identify installed version

```bash
dpkg-query -W -f='${Package} ${Version} ${Status}\n' <package>
```

## Step 3 — Compare candidate

```bash
apt-cache policy <package>
```

## Step 4 — Check dependencies

```bash
apt-cache depends <package>
```

## Step 5 — Find package owner

```bash
dpkg -S /path/to/file
```

## Step 6 — Check shared libraries

```bash
ldd /path/to/application
```

## Step 7 — Check APT history

```bash
sudo grep -E "^(Start-Date|Commandline|Install|Upgrade|Remove):" \
/var/log/apt/history.log
```

## Step 8 — Check detailed transaction logs

```bash
sudo tail -100 /var/log/apt/term.log
```

## Step 9 — Validate integrity

```bash
dpkg -V <package>
```

## Step 10 — Revalidate system

```bash
sudo dpkg --audit
sudo apt-get check
apt list --upgradable
```

---

# 57. Important Package Troubleshooting Commands

| Requirement                | Command                                  |
| -------------------------- | ---------------------------------------- |
| Update repository metadata | `sudo apt update`                        |
| Search package             | `apt search <package>`                   |
| Show package information   | `apt show <package>`                     |
| Check installed version    | `dpkg -s <package>`                      |
| List package files         | `dpkg -L <package>`                      |
| Find file owner            | `dpkg -S <file>`                         |
| Package policy             | `apt-cache policy <package>`             |
| Dependencies               | `apt-cache depends <package>`            |
| Reverse dependencies       | `apt-cache rdepends <package>`           |
| Install                    | `sudo apt install <package>`             |
| Remove                     | `sudo apt remove <package>`              |
| Reinstall                  | `sudo apt install --reinstall <package>` |
| Upgrade                    | `sudo apt upgrade`                       |
| Simulate                   | `apt-get install --simulate <package>`   |
| Download `.deb`            | `apt download <package>`                 |
| Inspect `.deb`             | `dpkg-deb -I file.deb`                   |
| List `.deb` files          | `dpkg-deb -c file.deb`                   |
| Check broken packages      | `sudo dpkg --audit`                      |
| Check dependencies         | `sudo apt-get check`                     |
| Repair dependencies        | `sudo apt-get -f install`                |
| Configure pending packages | `sudo dpkg --configure -a`               |
| Hold package               | `sudo apt-mark hold <package>`           |
| Unhold package             | `sudo apt-mark unhold <package>`         |
| Check holds                | `apt-mark showhold`                      |
| Verify package files       | `dpkg -V <package>`                      |
| Show upgrades              | `apt list --upgradable`                  |
| Clean APT cache            | `sudo apt clean`                         |
| Show package versions      | `apt-cache madison <package>`            |

---

# 58. Important Difference: APT vs DPKG

```text
                PACKAGE MANAGEMENT
                       |
             +---------+---------+
             |                   |
            APT                DPKG
             |                   |
       Repository layer      Package layer
             |                   |
       Dependency solving    Installed state
             |                   |
       Download packages     Files/configuration
             |                   |
       Install/upgrade       Verify/inspect
```

### Interview answer

> APT is a higher-level package management tool that works with repositories and resolves dependencies. DPKG is the lower-level Debian package database and package installation tool. In troubleshooting, I commonly use APT for repository and dependency investigation and DPKG for installed package state, ownership, files, and integrity.

---

# 59. Package Version Strategy

Production environments should avoid blindly using:

```bash
sudo apt upgrade -y
```

without understanding the change.

A safer operational workflow is:

```text
Current version
      ↓
Candidate version
      ↓
Review release/change
      ↓
Dependency simulation
      ↓
Testing
      ↓
Approval
      ↓
Production deployment
      ↓
Validation
```

For critical applications, teams may use:

* Version pinning
* Package holds
* Repository controls
* Golden AMIs
* Configuration management
* Change management
* Staged rollout
* Automated health checks

---

# 60. Package Incident Example — CURL

### Symptom

A production automation process reports CURL-related failure after an OS update.

### Investigation

```bash
dpkg-query -W -f='${Package} ${Version} ${Status}\n' curl libcurl4t64
```

Result:

```text
curl 8.18.0-1ubuntu2.5 install ok installed
libcurl4t64 8.18.0-1ubuntu2.5 install ok installed
```

Check dependency:

```bash
apt-cache depends curl
```

```text
Depends: libcurl4t64
```

Check runtime:

```bash
ldd "$(which curl)"
```

Shows:

```text
libcurl.so.4
libssl.so.3
libcrypto.so.3
```

Check package history:

```bash
grep -E 'libcurl4t64|curl' /var/log/apt/history.log
```

Found:

```text
8.18.0-1ubuntu2.4
        ↓
8.18.0-1ubuntu2.5
```

### Conclusion

The package upgrade is confirmed as a relevant change in the incident timeline.

The final package state was healthy.

---

# 61. Common Mistakes

## Mistake 1

Running:

```bash
apt update
```

as a normal user.

Fix:

```bash
sudo apt update
```

---

## Mistake 2

Assuming installed package means service is running.

Incorrect:

```text
openssh-client installed
=
SSH server running
```

These are different things.

---

## Mistake 3

Assuming `apt-cache rdepends` means all packages are installed.

It shows repository metadata.

Use DPKG-based checks to determine what is actually installed.

---

## Mistake 4

Downgrading only one package.

Example:

```text
curl old version
+
libcurl new version
```

may produce dependency conflicts.

Exact dependency versions must be considered.

---

## Mistake 5

Using timestamps as absolute proof.

A timestamp is useful evidence, but stronger RCA requires transaction history and technical correlation.

---

## Mistake 6

Installing troubleshooting tools unnecessarily.

Example:

```bash
debsums
```

was not installed in this lab.

We did not install it just to satisfy the exercise.

---

# 62. Production Best Practices

1. Always review package changes before production deployment.
2. Use `apt-get --simulate` for change previews.
3. Keep production repositories controlled.
4. Avoid unnecessary third-party repositories.
5. Use package holds carefully.
6. Keep package versions documented for critical workloads.
7. Maintain rollback/recovery procedures.
8. Monitor package upgrades on production servers.
9. Use immutable infrastructure where appropriate.
10. Capture APT transaction history during incidents.
11. Validate dependencies after package changes.
12. Verify critical binaries and shared libraries.
13. Never copy random libraries manually into `/usr/lib`.
14. Do not remove core packages without understanding dependency impact.
15. Test OS updates in lower environments before production rollout.

---

# 63. Interview Questions

## Q1. What is APT?

APT is Ubuntu/Debian's high-level package management system. It manages repositories, downloads packages, resolves dependencies, and installs or upgrades packages.

---

## Q2. What is DPKG?

DPKG is the lower-level Debian package management system. It maintains installed package state and provides commands for package inspection, file ownership, package verification, and `.deb` handling.

---

## Q3. Difference between `apt update` and `apt upgrade`?

```text
apt update
    ↓
Refresh package repository metadata

apt upgrade
    ↓
Install available package upgrades
```

---

## Q4. How do you check whether a package is installed?

```bash
dpkg -s curl
```

or:

```bash
dpkg-query -W curl
```

---

## Q5. How do you find which package owns a file?

```bash
dpkg -S /path/to/file
```

Example:

```bash
dpkg -S /usr/bin/curl
```

---

## Q6. How do you find files installed by a package?

```bash
dpkg -L curl
```

---

## Q7. How do you check package dependencies?

```bash
apt-cache depends curl
```

---

## Q8. How do you find reverse dependencies?

```bash
apt-cache rdepends libcurl4t64
```

---

## Q9. What is `apt-cache policy` used for?

It shows the installed version, candidate version, repository priority, and available package versions.

---

## Q10. How do you safely preview package installation?

```bash
apt-get install --simulate <package>
```

---

## Q11. How do you check broken packages?

```bash
sudo dpkg --audit
sudo apt-get check
```

---

## Q12. How do you repair dependency problems?

Common commands are:

```bash
sudo dpkg --configure -a
sudo apt-get -f install
```

They should be used based on the actual package state and change requirements.

---

## Q13. How do you investigate a package upgrade that may have caused an incident?

I would check:

```text
1. Application logs
2. Package version
3. Candidate version
4. Dependencies
5. APT history
6. APT terminal log
7. Shared libraries
8. Package integrity
9. Service status
10. Final health validation
```

---

## Q14. How do you find which shared library an application uses?

```bash
ldd /path/to/application
```

---

## Q15. How do you identify which package owns a shared library?

```bash
dpkg -S /path/to/library
```

---

## Q16. What is package hold?

Package hold prevents a package from being changed by normal package upgrade operations.

```bash
sudo apt-mark hold <package>
```

Remove:

```bash
sudo apt-mark unhold <package>
```

---

## Q17. What is the difference between `.deb`, package, and executable?

```text
.deb
 ↓
Package archive

Installed package
 ↓
Registered package in DPKG

Executable
 ↓
One file installed by that package
```

Example:

```text
tree_2.3.1-1_amd64.deb
        ↓
tree package
        ↓
/usr/bin/tree
```

---

# 64. Senior-Level Interview Scenario

### Interviewer

> A production server application stopped working immediately after an OS patching window. How would you investigate?

### Answer

> First, I would identify the exact incident timestamp and compare it with the OS package transaction history. I would check `apt history` and package versions to identify what changed. Then I would verify dependencies and shared libraries using tools such as `apt-cache depends`, `dpkg -S`, and `ldd`. I would also check package integrity and service status. If a package version change is confirmed as relevant, I would compare it with the tested version and follow the approved rollback or remediation procedure. Finally, I would validate package health using `dpkg --audit`, `apt-get check`, application health checks, and monitoring before closing the incident.

---

# 65. Enterprise Troubleshooting Flow

```text
                 PRODUCTION INCIDENT
                         |
                         v
                Identify timestamp
                         |
                         v
                  Check APT history
                         |
                         v
                Identify changed package
                         |
                         v
              Check installed version
                         |
                         v
              Check candidate version
                         |
                         v
                Check dependencies
                         |
                         v
              Check shared libraries
                         |
                         v
                Check package files
                         |
                         v
                 Verify integrity
                         |
                         v
                 Validate service
                         |
                         v
               Validate application
                         |
                         v
                    RCA
                         |
                         v
             Fix / rollback / monitor
```

---

# 66. Module 07 Key Lessons

The most important concepts practiced:

```text
APT
DPKG
Repositories
Package installation
Package removal
Package reinstall
Package versions
Candidate versions
Dependencies
Reverse dependencies
.deb packages
Package ownership
Package files
Package holds
APT simulation
APT history
APT terminal logs
Package integrity
Shared libraries
ldd
Symlinks
Package RCA
Production validation
```

Most importantly:

```text
Application
    ↓
Executable
    ↓
Shared library
    ↓
Owning package
    ↓
Package version
    ↓
APT transaction
    ↓
Incident timeline
    ↓
RCA
```

---

# 67. Final Module Validation

```text
[PASS] Repository metadata
[PASS] Package search
[PASS] Package installation
[PASS] Package removal
[PASS] Package reinstall
[PASS] Package version investigation
[PASS] Dependencies
[PASS] Reverse dependencies
[PASS] Package hold/unhold
[PASS] .deb inspection
[PASS] APT simulation
[PASS] Package history
[PASS] Package upgrade investigation
[PASS] Shared-library investigation
[PASS] DPKG integrity validation
[PASS] Package ownership
[PASS] Dependency troubleshooting
[PASS] Production incident RCA
[PASS] Final package health
```

---

# 68. Module Status

```text
Module : 07 - Package Management
Labs   : 01 - 50
Status : COMPLETED
Environment : Ubuntu 26.04.1 LTS / WSL2
```

Final package health:

```text
dpkg audit       : CLEAN
apt dependency   : CLEAN
upgradable       : NONE
critical packages: HEALTHY
```

---

# 69. Git Documentation Workflow

After completing and reviewing this README:

```bash
cd ~/PROJECT/02-Linux/linux-enterprise-lab

git status
git diff -- 07-package-management/README.md
git add 07-package-management/README.md
git commit -m "LINUX-007: add package management enterprise lab"
git push origin main
```

Before committing, verify that no secrets or credentials have been added.

---

# 70. Module 07 Completion Statement

Module 07 transformed package management from basic installation commands into a production troubleshooting skill.

The key engineering capability developed is:

> **Identify what changed, understand what depends on it, trace the runtime impact, correlate it with the incident timeline, and validate the system after remediation.**

This is the package-management workflow expected from a production DevOps/Linux engineer.
