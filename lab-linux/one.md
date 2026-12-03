# 🐧 Linux Enterprise Administration — Complete Hands-On Lab Master README

**Level:** Beginner to 4–7+ Years DevOps / Senior DevOps Engineer
**Purpose:** Enterprise Linux administration learning, junior engineer training, hands-on implementation, troubleshooting, security, and interview preparation
**Audience:** Junior DevOps Engineers, Linux Support Engineers, Cloud Engineers, System Administrators, and Developers
**Training Approach:** Concept → Business Scenario → Commands → Planned Lab → Validation → Troubleshooting → Interview Questions
**Environment:** Ubuntu Linux / Ubuntu WSL2 / Linux Virtual Machine
**Execution Status:** Labs are planned for execution. Actual outputs and troubleshooting evidence must be captured during hands-on practice.

---

## 1. Training Objective

The objective of this training is to help junior engineers understand how Linux is used in real enterprise environments.

By completing this training, engineers should be able to:

* Create and manage directories and subdirectories.
* Move and rename files and directories.
* Copy files and directory structures.
* Understand Linux file permissions.
* Create and manage users.
* Create and manage groups.
* Change file and directory ownership.
* Create, read, update, and inspect file content.
* Filter and search text using Linux commands.
* Compress and extract files using `tar`, `zip`, and `unzip`.
* Troubleshoot common Linux operational issues.
* Follow secure and controlled enterprise practices.

### Enterprise Learning Principle

> Do not execute commands blindly. Understand the business requirement, command behavior, security impact, validation method, and rollback approach.

---

# 2. Enterprise Linux Training Standards

The following standards should be followed when teaching and executing labs.

## 2.1 Use a Dedicated Lab Workspace

Do not practice destructive commands inside:

```bash
/
```

or production directories such as:

```bash
/etc
/var/lib
/opt/production
/home/production-user
```

Create a dedicated workspace:

```bash
mkdir -p ~/linux-enterprise-labs
cd ~/linux-enterprise-labs
```

Verify the current location:

```bash
pwd
```

Expected concept:

* `pwd` displays the current working directory.
* Always verify your location before using `rm`, `mv`, `cp`, or permission-changing commands.

---

## 2.2 Enterprise Command Safety Rules

| Rule                          | Explanation                                      |
| ----------------------------- | ------------------------------------------------ |
| Verify current directory      | Use `pwd` before destructive commands            |
| Inspect before changing       | Use `ls -l`, `stat`, and `find`                  |
| Avoid unnecessary root access | Use `sudo` only when required                    |
| Never expose secrets          | Do not place passwords or tokens in lab files    |
| Validate every change         | Check permissions, ownership, and file existence |
| Prefer explicit paths         | Reduce accidental changes                        |
| Use meaningful names          | Follow enterprise naming conventions             |
| Document changes              | Record command, reason, result, and rollback     |
| Do not use `rm -rf` casually  | It can permanently delete data                   |
| Protect production data       | Use lab directories and non-production users     |

---

## 2.3 Recommended Enterprise Naming Convention

Use meaningful names:

```text
application-name
environment
component
purpose
```

Example:

```text
fintech-dev-api
fintech-prod-logs
payment-service-config
```

For this Linux lab, use:

```text
enterprise-lab
application-data
application-logs
application-config
backup-data
```

Avoid names such as:

```text
test1
abc
newfolder
finalfinal
```

---

# 3. Linux Lab Directory Structure

The following structure will be used throughout the training:

```text
linux-enterprise-labs/
├── 01-directory-management/
│   ├── applications/
│   ├── logs/
│   └── backups/
├── 02-file-movement/
├── 03-file-copy/
├── 04-permissions/
├── 05-user-management/
├── 06-group-management/
├── 07-ownership/
├── 08-file-content/
├── 09-filtering/
├── 10-search/
├── 11-tar-archives/
├── 12-zip-archives/
└── evidence/
```

The directory structure represents a training environment, not a production deployment.

---

# 4. Linux Command Categories

| Category             | Main Commands                        |
| -------------------- | ------------------------------------ |
| Directory creation   | `mkdir`, `mkdir -p`                  |
| Directory navigation | `pwd`, `cd`, `ls`                    |
| Move and rename      | `mv`                                 |
| Copy                 | `cp`, `cp -r`, `cp -a`               |
| Permissions          | `chmod`, `umask`, `stat`             |
| Users                | `useradd`, `adduser`, `passwd`, `id` |
| Groups               | `groupadd`, `usermod`, `gpasswd`     |
| Ownership            | `chown`, `chgrp`                     |
| File content         | `cat`, `less`, `head`, `tail`, `nl`  |
| Filtering            | `grep`, `cut`, `sort`, `uniq`, `awk` |
| Search               | `find`, `locate`, `grep -r`          |
| Tar archives         | `tar`                                |
| Zip archives         | `zip`, `unzip`                       |
| Validation           | `ls -l`, `stat`, `file`, `du`, `id`  |

---

# 5. Topic 01 — Creating Multiple Directories and Subdirectories

## 5.1 Business Requirement

An application team needs a standard directory structure for:

* Application configuration.
* Application logs.
* Backup files.
* Deployment artifacts.
* Temporary processing files.

The directory structure must be created consistently across environments.

---

## 5.2 Important Commands

### Create one directory

```bash
mkdir application
```

### Create multiple directories

```bash
mkdir logs backups configs
```

### Create nested directories

```bash
mkdir -p application/config/database
```

### List directories

```bash
ls -l
```

### Display directory structure

```bash
find . -type d
```

### Create directories with explicit permissions

```bash
mkdir -m 750 secure-data
```

### Understand `mkdir -p`

```bash
mkdir -p project/application/config/database
```

The `-p` option:

* Creates missing parent directories.
* Does not fail if the directory already exists.
* Helps create nested directory structures.

---

## Lab 01 — Create a Standard Application Directory Structure

### Objective

Create the following structure:

```text
application/
├── config/
├── logs/
├── data/
└── backups/
```

### Commands

```bash
mkdir -p application/{config,logs,data,backups}
find application -type d
```

### Validation

```bash
ls -la application
```

### Expected Learning

The engineer understands how to create multiple subdirectories using brace expansion.

---

## Lab 02 — Create Nested Environment Directories

### Objective

Create separate directories for development, testing, and production-like training.

```text
environments/
├── dev/
│   ├── config/
│   └── logs/
├── test/
│   ├── config/
│   └── logs/
└── stage/
    ├── config/
    └── logs/
```

### Commands

```bash
mkdir -p environments/{dev,test,stage}/{config,logs}
find environments -type d | sort
```

### Validation

```bash
tree environments
```

If `tree` is unavailable:

```bash
find environments -print
```

---

## Lab 03 — Create a Backup Directory Hierarchy

### Objective

Create a backup structure based on application and date.

```text
backups/
└── payment-service/
    ├── database/
    ├── configuration/
    └── application/
```

### Commands

```bash
mkdir -p backups/payment-service/{database,configuration,application}
find backups -type d
```

### Enterprise Discussion

Why should backups be organized by application and data type?

* Easier restoration.
* Easier retention management.
* Easier access control.
* Reduced operational confusion.

---

## Lab 04 — Create Directories with Controlled Permissions

### Objective

Create a directory that is accessible only to the owner and group.

```bash
mkdir -m 750 restricted-config
ls -ld restricted-config
```

### Expected Concept

`750` means:

```text
Owner: read, write, execute
Group: read, execute
Others: no permissions
```

---

## Lab 05 — Handle Existing Directories Safely

### Objective

Understand how directory creation behaves when the directory already exists.

### Commands

```bash
mkdir existing-directory
mkdir existing-directory
```

Observe the error.

Then use:

```bash
mkdir -p existing-directory
```

Validate:

```bash
ls -ld existing-directory
```

### Troubleshooting

| Problem           | Possible Reason                     | Resolution               |
| ----------------- | ----------------------------------- | ------------------------ |
| Permission denied | Parent directory is not writable    | Check parent permissions |
| File exists       | Target exists and `-p` was not used | Inspect with `ls -ld`    |
| No such file      | Parent path is missing              | Use `mkdir -p`           |
| Wrong location    | Current directory is incorrect      | Run `pwd`                |

---

# 6. Topic 02 — Moving and Renaming Files and Directories

## 6.1 Business Requirement

An engineer must reorganize deployment files, move logs into application directories, and rename configuration files without losing data.

The primary command is:

```bash
mv
```

---

## 6.2 `mv` Command Behavior

### Rename a file

```bash
mv old-name.txt new-name.txt
```

### Move a file into a directory

```bash
mv application.log logs/
```

### Move multiple files

```bash
mv file1.txt file2.txt logs/
```

### Move a directory

```bash
mv old-directory new-location/
```

### Rename a directory

```bash
mv old-directory new-directory
```

### Interactive move

```bash
mv -i source destination
```

### Prevent accidental overwrite where supported

```bash
mv -n source destination
```

Always check the command's behavior on your Linux distribution:

```bash
man mv
```

---

## Lab 01 — Rename Application Configuration

### Objective

Create and rename a configuration file.

```bash
mkdir -p 02-file-movement/config
touch 02-file-movement/config/application-old.conf
mv 02-file-movement/config/application-old.conf \
   02-file-movement/config/application.conf
```

### Validation

```bash
ls -l 02-file-movement/config
```

---

## Lab 02 — Move Log Files into a Log Directory

### Objective

Move multiple log files into the correct directory.

```bash
mkdir -p 02-file-movement/{incoming,logs}
touch 02-file-movement/incoming/app.log
touch 02-file-movement/incoming/error.log
mv 02-file-movement/incoming/*.log 02-file-movement/logs/
```

### Validation

```bash
find 02-file-movement -type f
```

---

## Lab 03 — Move a Complete Directory

### Objective

Move an application directory into an archive location.

```bash
mkdir -p 02-file-movement/archive
mkdir -p 02-file-movement/application/config
touch 02-file-movement/application/config/app.conf

mv 02-file-movement/application 02-file-movement/archive/
```

### Validation

```bash
find 02-file-movement/archive -print
```

---

## Lab 04 — Rename a Directory Structure

### Objective

Rename a directory from `old-release` to `release-001`.

```bash
mkdir -p 02-file-movement/releases/old-release
mv 02-file-movement/releases/old-release \
   02-file-movement/releases/release-001
```

### Validation

```bash
find 02-file-movement/releases -maxdepth 2 -print
```

---

## Lab 05 — Safely Move a File into an Existing Destination

### Objective

Understand the risk of overwriting files.

```bash
mkdir -p 02-file-movement/source 02-file-movement/destination
echo "source content" > 02-file-movement/source/app.conf
echo "destination content" > 02-file-movement/destination/app.conf
```

Inspect both files:

```bash
cat 02-file-movement/source/app.conf
cat 02-file-movement/destination/app.conf
```

Use interactive mode:

```bash
mv -i 02-file-movement/source/app.conf \
      02-file-movement/destination/
```

### Enterprise Discussion

Before moving a file:

1. Check whether the destination exists.
2. Check whether the destination is a directory.
3. Confirm whether overwriting is allowed.
4. Back up important configuration.
5. Validate the result.

---

# 7. Topic 03 — Copying Files and Directories

## 7.1 Business Requirement

An engineer must create backups, copy configuration templates, and distribute files to multiple application directories without modifying the original file.

Main commands:

```bash
cp
cp -r
cp -a
```

---

## 7.2 Important Concepts

### Copy a file

```bash
cp source.txt destination.txt
```

### Copy a file into a directory

```bash
cp source.txt target-directory/
```

### Copy a directory recursively

```bash
cp -r source-directory target-directory/
```

### Preserve metadata

```bash
cp -a source-directory target-directory/
```

The archive option attempts to preserve attributes such as:

* Permissions.
* Ownership where permitted.
* Timestamps.
* Symbolic links.
* Directory structure.

### Interactive copy

```bash
cp -i source destination
```

### Verbose copy

```bash
cp -v source destination
```

---

## Lab 01 — Copy a Configuration File

```bash
mkdir -p 03-file-copy/{source,backup}
echo "application.port=8080" > 03-file-copy/source/application.properties

cp 03-file-copy/source/application.properties \
   03-file-copy/backup/
```

Validation:

```bash
ls -l 03-file-copy/backup
cat 03-file-copy/backup/application.properties
```

---

## Lab 02 — Copy Multiple Files

```bash
mkdir -p 03-file-copy/logs-backup
touch 03-file-copy/source/app.log
touch 03-file-copy/source/error.log

cp 03-file-copy/source/*.log 03-file-copy/logs-backup/
```

Validation:

```bash
find 03-file-copy/logs-backup -type f
```

---

## Lab 03 — Copy a Directory Recursively

```bash
mkdir -p 03-file-copy/application/config
mkdir -p 03-file-copy/application/logs

echo "environment=dev" > 03-file-copy/application/config/app.conf

cp -r 03-file-copy/application 03-file-copy/application-copy/
```

Validation:

```bash
find 03-file-copy/application-copy -print
```

---

## Lab 04 — Copy a Directory While Preserving Metadata

```bash
mkdir -p 03-file-copy/preserved-source
touch 03-file-copy/preserved-source/data.txt
chmod 640 03-file-copy/preserved-source/data.txt

cp -a 03-file-copy/preserved-source \
      03-file-copy/preserved-copy/
```

Validation:

```bash
stat 03-file-copy/preserved-source/data.txt
stat 03-file-copy/preserved-copy/data.txt
```

### Discussion

Explain the difference between:

```bash
cp -r
```

and:

```bash
cp -a
```

The exact preservation behavior depends on the filesystem, permissions, and user privileges.

---

## Lab 05 — Copy a File to Multiple Directories

```bash
mkdir -p 03-file-copy/{dev,test,stage}
echo "common configuration" > 03-file-copy/common.conf
```

Copy the file:

```bash
cp 03-file-copy/common.conf 03-file-copy/dev/
cp 03-file-copy/common.conf 03-file-copy/test/
cp 03-file-copy/common.conf 03-file-copy/stage/
```

Validation:

```bash
find 03-file-copy -name common.conf -print
```

### Enterprise Discussion

For production automation, prefer configuration management or deployment tooling instead of manually copying sensitive files across servers.

---

# 8. Topic 04 — Linux File Permissions

## 8.1 Business Requirement

Linux servers contain application binaries, configuration files, logs, and sensitive credentials.

Permissions must ensure that:

* Application users can access required files.
* Unauthorized users cannot modify protected data.
* Group members can collaborate safely.
* Sensitive files are not readable by everyone.

---

## 8.2 Linux Permission Model

A standard permission listing:

```bash
ls -l application.conf
```

Example format:

```text
-rw-r----- 1 appuser appgroup 245 Sep 23 10:00 application.conf
```

Breakdown:

```text
- rw- r-- ---
│  │   │   │
│  │   │   └── Others
│  │   └────── Group
│  └────────── Owner
└───────────── File type
```

### Permission Symbols

| Symbol | Meaning           |
| ------ | ----------------- |
| `r`    | Read              |
| `w`    | Write             |
| `x`    | Execute           |
| `-`    | Permission absent |

### Numeric Permissions

| Number | Permission |
| ------ | ---------- |
| 0      | `---`      |
| 1      | `--x`      |
| 2      | `-w-`      |
| 3      | `-wx`      |
| 4      | `r--`      |
| 5      | `r-x`      |
| 6      | `rw-`      |
| 7      | `rwx`      |

Example:

```bash
chmod 640 application.conf
```

Meaning:

```text
Owner: rw-
Group: r--
Others: ---
```

---

## 8.3 Directory Permissions

Directory permissions behave differently from file permissions.

| Permission      | Directory Meaning                                                            |
| --------------- | ---------------------------------------------------------------------------- |
| Read            | List directory entries                                                       |
| Write           | Create, delete, or rename entries when execute permission also allows access |
| Execute         | Access/traverse the directory                                                |
| Read + Execute  | List and access permitted entries                                            |
| Write + Execute | Create/delete/rename entries if other restrictions allow                     |

Important:

> Execute permission on a directory is required to access entries inside that directory.

---

## Lab 01 — Inspect Existing Permissions

```bash
mkdir -p 04-permissions
touch 04-permissions/application.conf

ls -l 04-permissions/application.conf
stat 04-permissions/application.conf
```

Record:

* Owner.
* Group.
* File type.
* Permission bits.
* Size.
* Modification time.

---

## Lab 02 — Change Permissions Using Symbolic Mode

```bash
chmod u=rw,g=r,o= 04-permissions/application.conf
ls -l 04-permissions/application.conf
```

Add execute permission for the owner:

```bash
chmod u+x 04-permissions/application.conf
```

Remove execute permission:

```bash
chmod u-x 04-permissions/application.conf
```

### Discussion

A configuration file generally does not need execute permission merely because an application reads it.

---

## Lab 03 — Change Permissions Using Numeric Mode

```bash
chmod 640 04-permissions/application.conf
ls -l 04-permissions/application.conf
```

Try these modes in the lab:

```bash
chmod 600 file.txt
chmod 644 file.txt
chmod 640 file.txt
chmod 750 directory-name
chmod 755 directory-name
```

Explain when each permission mode is appropriate.

---

## Lab 04 — Compare File and Directory Permissions

```bash
mkdir -p 04-permissions/test-directory
touch 04-permissions/test-directory/test.txt

chmod 700 04-permissions/test-directory
chmod 600 04-permissions/test-directory/test.txt

ls -ld 04-permissions/test-directory
ls -l 04-permissions/test-directory/test.txt
```

### Discussion

Why does a directory commonly need execute permission even when its files have read permission?

---

## Lab 05 — Investigate Permission Denied

### Objective

Understand and troubleshoot a permission failure.

Create a file:

```bash
echo "protected content" > 04-permissions/protected.txt
chmod 600 04-permissions/protected.txt
ls -l 04-permissions/protected.txt
```

Attempt access as a different non-root user if available in the lab.

Validate:

```bash
id
ls -l 04-permissions/protected.txt
namei -l 04-permissions/protected.txt
```

### Troubleshooting Checklist

```bash
whoami
id
pwd
ls -ld parent-directory
ls -l target-file
namei -l path/to/file
```

Check:

* Current user.
* Group membership.
* Parent directory permissions.
* File ownership.
* ACLs if configured.
* SELinux/AppArmor restrictions if applicable.

---

# 9. Topic 05 — Linux User Management

## 9.1 Business Requirement

An enterprise server may host different services and operational users.

Examples:

* Application service user.
* Monitoring user.
* Deployment user.
* Backup user.
* Support engineer account.

Each user should have only the permissions required for their responsibilities.

---

## 9.2 Important Commands

### Display current user

```bash
whoami
```

### Display user identity and groups

```bash
id
```

### Create a user

```bash
sudo useradd username
```

### Create a user with a home directory

```bash
sudo useradd -m username
```

### Create a user with a login shell

```bash
sudo useradd -m -s /bin/bash username
```

### Set a password

```bash
sudo passwd username
```

### Inspect a user

```bash
id username
getent passwd username
```

### Switch user

```bash
su - username
```

### Delete a user

```bash
sudo userdel username
```

Use caution with:

```bash
sudo userdel -r username
```

This may remove the user's home directory and data.

---

## Lab 01 — Create a Training User

```bash
sudo useradd -m -s /bin/bash trainee01
sudo passwd trainee01
id trainee01
```

Validation:

```bash
getent passwd trainee01
ls -ld /home/trainee01
```

---

## Lab 02 — Inspect User Identity

Switch to the user:

```bash
su - trainee01
```

Run:

```bash
whoami
id
pwd
echo "$HOME"
```

Exit:

```bash
exit
```

### Learning Outcome

Understand the difference between:

* Current username.
* User ID.
* Primary group.
* Supplementary groups.
* Home directory.
* Login shell.

---

## Lab 03 — Create a Service User Without Interactive Login

### Objective

Create a service account that is not intended for interactive login.

The shell must be selected according to the operating system and enterprise policy.

Example:

```bash
sudo useradd -r -s /usr/sbin/nologin appsvc
```

Validate:

```bash
getent passwd appsvc
id appsvc
```

### Security Discussion

Service users should:

* Have limited privileges.
* Avoid interactive login when unnecessary.
* Own only required application files.
* Not be granted unrestricted `sudo`.
* Be monitored and reviewed.

---

## Lab 04 — Modify User Attributes

Create a user:

```bash
sudo useradd -m -s /bin/bash trainee02
```

Inspect:

```bash
id trainee02
```

Change the login shell:

```bash
sudo usermod -s /bin/bash trainee02
```

Add an expiry date only when required by the lab policy:

```bash
sudo chage -l trainee02
```

Do not apply account expiry changes to real enterprise accounts without approval.

---

## Lab 05 — Lock and Unlock a Lab User

Create or use a dedicated lab account:

```bash
sudo useradd -m trainee03
```

Lock the account:

```bash
sudo passwd -l trainee03
```

Check account status:

```bash
sudo passwd -S trainee03
```

Unlock the account:

```bash
sudo passwd -u trainee03
```

### Security Discussion

Account locking should follow organizational identity-management policy. Do not lock a production service account without understanding application impact and approval requirements.

---

# 10. Topic 06 — Linux Group Management

## 10.1 Business Requirement

Multiple engineers may need shared access to application files.

Instead of giving permissions individually, use groups.

Example:

```text
Group: application-support
Members:
    trainee01
    trainee02
    support-engineer
```

The group can be granted access to shared directories.

---

## 10.2 Important Commands

### Create a group

```bash
sudo groupadd application-support
```

### Display group information

```bash
getent group application-support
```

### Add a user to a supplementary group

```bash
sudo usermod -aG application-support trainee01
```

Important:

> Use `-aG` together. Omitting `-a` can replace the user's existing supplementary group membership.

### Display a user's groups

```bash
groups trainee01
id trainee01
```

### Remove a user from a group

On systems using GNU `gpasswd`:

```bash
sudo gpasswd -d trainee01 application-support
```

### Change a user's primary group

```bash
sudo usermod -g application-support trainee01
```

Use primary-group changes carefully because they affect file creation and ownership behavior.

---

## Lab 01 — Create an Application Support Group

```bash
sudo groupadd application-support
getent group application-support
```

---

## Lab 02 — Add Multiple Users to a Group

Create lab users if they do not exist:

```bash
sudo useradd -m trainee01
sudo useradd -m trainee02
```

Add them:

```bash
sudo usermod -aG application-support trainee01
sudo usermod -aG application-support trainee02
```

Validate:

```bash
id trainee01
id trainee02
```

A new login session may be required for the updated supplementary group membership to appear.

---

## Lab 03 — Create a Shared Team Directory

```bash
sudo mkdir -p /tmp/enterprise-shared
sudo chown root:application-support /tmp/enterprise-shared
sudo chmod 770 /tmp/enterprise-shared
```

Validate:

```bash
ls -ld /tmp/enterprise-shared
```

### Discussion

Explain:

```text
Owner: root
Group: application-support
Permissions: 770
```

This is a temporary lab directory. Do not use `/tmp` for sensitive production data.

---

## Lab 04 — Validate Group-Based Access

Switch to a user who belongs to the group:

```bash
su - trainee01
```

Try to create a file in the shared directory:

```bash
touch /tmp/enterprise-shared/trainee01-file.txt
```

Validate from the administrator account:

```bash
ls -l /tmp/enterprise-shared
```

If access fails, inspect:

```bash
id trainee01
ls -ld /tmp/enterprise-shared
```

---

## Lab 05 — Remove a User from a Group

```bash
sudo gpasswd -d trainee02 application-support
```

Validate:

```bash
id trainee02
getent group application-support
```

### Enterprise Discussion

Group changes should be:

* Requested through the approved process.
* Reviewed based on least privilege.
* Recorded for audit purposes.
* Validated after implementation.

---

# 11. Topic 07 — Ownership and Group Ownership

## 11.1 Business Requirement

Application files should be owned by the correct service account and group.

Example:

```text
Application user: appsvc
Application group: application-support
Application directory: /opt/application
```

Incorrect ownership can cause:

* Application startup failures.
* Permission denied errors.
* Deployment failures.
* Security exposure.
* Incorrect log access.

---

## 11.2 Important Commands

### Display ownership

```bash
ls -l file.txt
```

### Change file owner

```bash
sudo chown appsvc file.txt
```

### Change owner and group

```bash
sudo chown appsvc:application-support file.txt
```

### Change group only

```bash
sudo chgrp application-support file.txt
```

### Change ownership recursively

```bash
sudo chown -R appsvc:application-support directory/
```

Use recursive ownership changes carefully.

### Inspect ownership and permissions

```bash
stat file.txt
```

---

## Lab 01 — Change File Ownership

Create a lab file:

```bash
touch 07-ownership/application.conf
```

Inspect:

```bash
ls -l 07-ownership/application.conf
```

Change owner if the lab user exists:

```bash
sudo chown appsvc 07-ownership/application.conf
```

Validate:

```bash
stat 07-ownership/application.conf
```

---

## Lab 02 — Change Group Ownership

Create a group:

```bash
sudo groupadd application-support
```

Change group:

```bash
sudo chgrp application-support 07-ownership/application.conf
```

Validate:

```bash
ls -l 07-ownership/application.conf
```

---

## Lab 03 — Change Owner and Group Together

```bash
sudo chown appsvc:application-support \
  07-ownership/application.conf
```

Validate:

```bash
stat 07-ownership/application.conf
```

---

## Lab 04 — Change Ownership Recursively

Create a directory structure:

```bash
mkdir -p 07-ownership/application/{config,logs,data}
touch 07-ownership/application/config/app.conf
touch 07-ownership/application/logs/app.log
touch 07-ownership/application/data/app.data
```

Inspect:

```bash
find 07-ownership/application -ls
```

Apply ownership in the lab:

```bash
sudo chown -R appsvc:application-support \
  07-ownership/application
```

Validate:

```bash
find 07-ownership/application -ls
```

### Safety Rule

Do not run recursive ownership changes on `/`, `/etc`, `/var`, or an entire production mount without an approved change plan.

---

## Lab 05 — Troubleshoot Incorrect Ownership

### Scenario

An application cannot read its configuration file.

Inspect:

```bash
ls -ld application-directory
ls -l application-directory/config.conf
namei -l application-directory/config.conf
```

Check the application user:

```bash
id appsvc
```

Validate:

* File owner.
* File group.
* Directory traversal permissions.
* File read permissions.
* Parent directory ownership.
* ACLs and security controls.

Correct only the specific ownership or permission issue identified during investigation.

---

# 12. Topic 08 — File Content Management

## 12.1 Business Requirement

Engineers frequently inspect configuration files, application logs, deployment output, and troubleshooting evidence.

They must be able to read and modify text safely.

---

## 12.2 Important Commands

### Create empty file

```bash
touch file.txt
```

### Write content and overwrite

```bash
echo "hello" > file.txt
```

### Append content

```bash
echo "new line" >> file.txt
```

### Display full content

```bash
cat file.txt
```

### Display content with line numbers

```bash
nl -ba file.txt
```

### Read large files page by page

```bash
less file.txt
```

### Display first lines

```bash
head file.txt
```

### Display last lines

```bash
tail file.txt
```

### Follow a changing log file

```bash
tail -f application.log
```

### Display file type

```bash
file file.txt
```

---

## Lab 01 — Create and Read a Text File

```bash
mkdir -p 08-file-content
echo "application=payment-service" > 08-file-content/app.conf
cat 08-file-content/app.conf
```

---

## Lab 02 — Append Application Configuration

```bash
echo "environment=dev" >> 08-file-content/app.conf
echo "port=8080" >> 08-file-content/app.conf
cat 08-file-content/app.conf
```

Explain the difference between:

```bash
>
```

and:

```bash
>>
```

* `>` overwrites or creates the target.
* `>>` appends to the target.

---

## Lab 03 — Inspect the Beginning and End of a File

Create sample content:

```bash
seq 1 100 > 08-file-content/numbers.txt
```

Run:

```bash
head 08-file-content/numbers.txt
tail 08-file-content/numbers.txt
head -n 5 08-file-content/numbers.txt
tail -n 5 08-file-content/numbers.txt
```

---

## Lab 04 — Monitor a Log File

In one terminal:

```bash
tail -f 08-file-content/application.log
```

In another terminal:

```bash
for i in 1 2 3 4 5; do
  echo "INFO request=$i" >> 08-file-content/application.log
  sleep 1
done
```

Stop the monitoring command:

```text
Ctrl + C
```

### Enterprise Discussion

`tail -f` is useful for live troubleshooting, but centralized logging should be used for durable and cross-server investigation.

---

## Lab 05 — Compare and Inspect File Content

Create two files:

```bash
printf "line1\nline2\nline3\n" > 08-file-content/file1.txt
printf "line1\nline2\nline4\n" > 08-file-content/file2.txt
```

Compare:

```bash
diff -u 08-file-content/file1.txt \
        08-file-content/file2.txt
```

Inspect line numbers:

```bash
nl -ba 08-file-content/file1.txt
nl -ba 08-file-content/file2.txt
```

---

# 13. Topic 09 — Filtering Text Content

## 13.1 Business Requirement

Application logs and command outputs contain large amounts of information.

Engineers must filter relevant records such as:

* Errors.
* Warnings.
* HTTP status codes.
* Usernames.
* Service names.
* Request identifiers.
* Time ranges.

---

## 13.2 Important Commands

| Command   | Purpose                                      |
| --------- | -------------------------------------------- |
| `grep`    | Search matching text                         |
| `grep -i` | Case-insensitive search                      |
| `grep -v` | Exclude matching lines                       |
| `cut`     | Extract columns or fields                    |
| `sort`    | Sort lines                                   |
| `uniq`    | Remove adjacent duplicates/count occurrences |
| `wc`      | Count lines, words, and bytes                |
| `awk`     | Process structured text                      |
| `sed`     | Transform or filter text                     |

---

## Lab 01 — Filter Errors from a Log

Create sample logs:

```bash
cat > 09-filtering/application.log <<'EOF'
INFO Application started
INFO Database connection established
WARN Connection pool is almost full
ERROR Database connection failed
INFO Request completed
ERROR Payment service unavailable
EOF
```

Filter errors:

```bash
grep "ERROR" 09-filtering/application.log
```

Case-insensitive filter:

```bash
grep -i "error" 09-filtering/application.log
```

---

## Lab 02 — Exclude Unwanted Lines

```bash
grep -v "INFO" 09-filtering/application.log
```

Count error lines:

```bash
grep -c "ERROR" 09-filtering/application.log
```

### Discussion

Explain the difference between:

```bash
grep "ERROR"
```

and:

```bash
grep -v "ERROR"
```

---

## Lab 03 — Extract Fields Using `cut`

Create a CSV-like file:

```bash
cat > 09-filtering/users.csv <<'EOF'
101,ravi,devops
102,anita,qa
103,kiran,development
104,meena,devops
EOF
```

Extract usernames:

```bash
cut -d',' -f2 09-filtering/users.csv
```

Extract departments:

```bash
cut -d',' -f3 09-filtering/users.csv
```

---

## Lab 04 — Sort and Count Repeated Values

```bash
cat > 09-filtering/statuses.txt <<'EOF'
200
500
200
404
500
200
404
EOF
```

Sort:

```bash
sort 09-filtering/statuses.txt
```

Count values:

```bash
sort 09-filtering/statuses.txt | uniq -c
```

Sort by count:

```bash
sort 09-filtering/statuses.txt | uniq -c | sort -nr
```

---

## Lab 05 — Filter Structured Data Using `awk`

```bash
awk -F',' '{print $2}' 09-filtering/users.csv
```

Filter only DevOps users:

```bash
awk -F',' '$3 == "devops" {print $2}' \
  09-filtering/users.csv
```

### Enterprise Discussion

Text-processing commands are useful for initial investigation. For complex log analytics, prefer structured logging, centralized log platforms, and controlled query systems.

---

# 14. Topic 10 — Searching Files and Content

## 14.1 Business Requirement

An engineer needs to locate:

* Configuration files.
* Large log files.
* Files modified recently.
* Specific error messages.
* Files owned by a particular user.
* Files with specific permissions.

---

## 14.2 Important Commands

### Search by filename

```bash
find . -name "*.log"
```

### Search by type

```bash
find . -type f
find . -type d
```

### Search case-insensitively

```bash
find . -iname "*.CONF"
```

### Search by size

```bash
find . -type f -size +10M
```

### Search by modification time

```bash
find . -type f -mtime -1
```

### Search content recursively

```bash
grep -r "ERROR" .
```

### Search with line numbers

```bash
grep -rn "ERROR" .
```

### Search exact word

```bash
grep -rw "failed" .
```

---

## Lab 01 — Find All Configuration Files

```bash
mkdir -p 10-search
touch 10-search/app.conf
touch 10-search/database.conf
touch 10-search/application.log

find 10-search -type f -name "*.conf"
```

---

## Lab 02 — Find Files by Type

```bash
find 10-search -type f
find 10-search -type d
```

Explain the difference between:

```bash
-type f
```

and:

```bash
-type d
```

---

## Lab 03 — Search for Errors Across Directories

```bash
mkdir -p 10-search/services
echo "ERROR connection failed" > 10-search/services/payment.log
echo "INFO request completed" > 10-search/services/order.log
```

Search:

```bash
grep -rn "ERROR" 10-search
```

---

## Lab 04 — Find Files Based on Size and Time

Create a sample file:

```bash
dd if=/dev/zero of=10-search/sample.data bs=1K count=20
```

Find files larger than 10 KB:

```bash
find 10-search -type f -size +10k -ls
```

Find files modified in the last day:

```bash
find 10-search -type f -mtime -1 -ls
```

Use size and time searches carefully on production systems to avoid expensive scans.

---

## Lab 05 — Combine `find` and `grep`

```bash
find 10-search -type f -name "*.log" \
  -exec grep -Hn "ERROR" {} \;
```

### Explanation

* `find` locates matching files.
* `-exec` executes a command for each matching file.
* `grep -Hn` displays the filename and line number.

### Enterprise Safety

Before using commands that modify search results, first run a read-only command and inspect the results.

---

# 15. Topic 11 — TAR Archives

## 15.1 Business Requirement

Engineers need to package:

* Application configuration.
* Log bundles.
* Deployment artifacts.
* Troubleshooting evidence.
* Backup directories.

`tar` is commonly used to bundle files and directories.

---

## 15.2 Important Concepts

`tar` creates an archive. Compression is optional.

### Create an uncompressed archive

```bash
tar -cvf archive.tar directory/
```

### Create a gzip-compressed archive

```bash
tar -czvf archive.tar.gz directory/
```

### List archive contents

```bash
tar -tvf archive.tar
```

### Extract archive

```bash
tar -xvf archive.tar
```

### Extract gzip archive

```bash
tar -xzvf archive.tar.gz
```

### Extract to a destination

```bash
tar -xzvf archive.tar.gz -C destination/
```

### Important flags

| Flag | Meaning           |
| ---- | ----------------- |
| `c`  | Create archive    |
| `x`  | Extract archive   |
| `t`  | List contents     |
| `v`  | Verbose output    |
| `f`  | Archive filename  |
| `z`  | gzip compression  |
| `j`  | bzip2 compression |
| `J`  | xz compression    |
| `C`  | Change directory  |

---

## Lab 01 — Create an Uncompressed TAR Archive

```bash
mkdir -p 11-tar-archives/application/config
echo "environment=dev" > 11-tar-archives/application/config/app.conf
```

Create archive:

```bash
tar -cvf 11-tar-archives/application.tar \
  -C 11-tar-archives application
```

Validate:

```bash
tar -tvf 11-tar-archives/application.tar
```

---

## Lab 02 — Create a GZIP TAR Archive

```bash
tar -czvf 11-tar-archives/application.tar.gz \
  -C 11-tar-archives application
```

Inspect:

```bash
tar -tzvf 11-tar-archives/application.tar.gz
```

---

## Lab 03 — Extract an Archive

```bash
mkdir -p 11-tar-archives/extracted
tar -xzvf 11-tar-archives/application.tar.gz \
  -C 11-tar-archives/extracted
```

Validate:

```bash
find 11-tar-archives/extracted -print
```

---

## Lab 04 — Extract Only Selected Content

List the archive first:

```bash
tar -tzf 11-tar-archives/application.tar.gz
```

Extract a selected file using the path shown in the archive:

```bash
tar -xzf 11-tar-archives/application.tar.gz \
  -C 11-tar-archives/extracted \
  application/config/app.conf
```

### Safety Discussion

Always inspect archive contents before extracting an untrusted archive.

Be careful with:

* Absolute paths.
* Unexpected directory traversal paths.
* Existing files.
* Ownership restoration.
* Symlinks.

---

## Lab 05 — Create a Timestamped Backup Archive

Example:

```bash
backup_date=$(date +%Y%m%d_%H%M%S)

tar -czvf \
  "11-tar-archives/application-${backup_date}.tar.gz" \
  -C 11-tar-archives application
```

Validate:

```bash
ls -lh 11-tar-archives/*.tar.gz
```

### Enterprise Discussion

A production backup process should also consider:

* Retention.
* Encryption.
* Integrity validation.
* Remote storage.
* Monitoring.
* Restore testing.
* Access control.
* Disaster recovery requirements.

---

# 16. Topic 12 — ZIP and UNZIP

## 16.1 Business Requirement

ZIP archives are commonly used for:

* Sharing files across operating systems.
* Packaging support evidence.
* Transferring configuration bundles.
* Creating portable archive files.

Commands:

```bash
zip
unzip
```

Check installation:

```bash
command -v zip
command -v unzip
```

Install on Ubuntu if approved:

```bash
sudo apt update
sudo apt install -y zip unzip
```

---

## Lab 01 — Create a ZIP File

```bash
mkdir -p 12-zip-archives/application
echo "application=payment" > 12-zip-archives/application/app.conf

zip -r 12-zip-archives/application.zip \
  12-zip-archives/application
```

Validate:

```bash
unzip -l 12-zip-archives/application.zip
```

---

## Lab 02 — Extract a ZIP File

```bash
mkdir -p 12-zip-archives/extracted

unzip 12-zip-archives/application.zip \
  -d 12-zip-archives/extracted
```

Validate:

```bash
find 12-zip-archives/extracted -print
```

---

## Lab 03 — Add a File to an Existing ZIP Archive

Create another file:

```bash
echo "environment=dev" > 12-zip-archives/environment.conf
```

Add it:

```bash
zip 12-zip-archives/application.zip \
  12-zip-archives/environment.conf
```

List contents:

```bash
unzip -l 12-zip-archives/application.zip
```

---

## Lab 04 — Extract Selected Files

List archive contents:

```bash
unzip -l 12-zip-archives/application.zip
```

Extract a selected file:

```bash
unzip 12-zip-archives/application.zip \
  "12-zip-archives/application/app.conf" \
  -d 12-zip-archives/selected
```

The exact archive path must match the path shown by `unzip -l`.

---

## Lab 05 — Test ZIP Integrity

```bash
unzip -t 12-zip-archives/application.zip
```

### Enterprise Discussion

Archive validation should be performed before transferring or restoring important files.

ZIP encryption options differ by implementation and may not meet enterprise security requirements. Use approved encryption and secure-transfer standards for sensitive data.

---

# 17. Enterprise Troubleshooting Guide

## 17.1 Permission Denied

### Investigation

```bash
whoami
id
pwd
ls -ld parent-directory
ls -l target-file
namei -l path/to/file
```

### Possible Causes

* Incorrect file permissions.
* Incorrect directory permissions.
* Wrong ownership.
* Missing group membership.
* ACL restrictions.
* Security policy restrictions.
* Read-only filesystem.

---

## 17.2 Command Not Found

Check:

```bash
command -v command-name
echo "$PATH"
```

For package availability on Ubuntu:

```bash
apt-cache policy package-name
```

Install packages only according to organizational policy.

---

## 17.3 File Not Found

Check:

```bash
pwd
ls -la
find . -name "filename"
```

Possible causes:

* Incorrect working directory.
* Typographical error.
* Case sensitivity.
* File moved or renamed.
* Insufficient permission to access the parent directory.

---

## 17.4 `mv` or `cp` Overwrites a File

Investigate:

```bash
ls -l source
ls -l destination
```

Use interactive mode:

```bash
cp -i source destination
mv -i source destination
```

For critical files:

1. Create a backup.
2. Confirm the destination.
3. Use an approved change process.
4. Validate after the change.

---

## 17.5 Archive Extraction Failure

Inspect the archive:

```bash
file archive.tar.gz
tar -tzf archive.tar.gz
```

For ZIP:

```bash
unzip -t archive.zip
unzip -l archive.zip
```

Possible causes:

* Incorrect archive format.
* Corrupt archive.
* Insufficient disk space.
* Missing destination directory.
* Permission denied.
* Unexpected archive paths.

Check disk space:

```bash
df -h
```

Check inode usage:

```bash
df -i
```

---

# 18. Enterprise Validation Checklist

Before marking any lab complete, validate the following:

* [ ] Correct working directory confirmed.
* [ ] Command executed with the minimum required privileges.
* [ ] File or directory created as expected.
* [ ] Ownership verified.
* [ ] Permissions verified.
* [ ] Content verified.
* [ ] No unexpected files modified.
* [ ] Archive contents inspected.
* [ ] Extraction validated.
* [ ] Error messages documented.
* [ ] Root cause documented if a failure occurred.
* [ ] Rollback or cleanup completed.
* [ ] Evidence captured for training documentation.

---

# 19. Linux Command Decision Guide

## 19.1 Which Command Should I Use?

| Requirement                 | Command                |
| --------------------------- | ---------------------- |
| Create one directory        | `mkdir`                |
| Create nested directories   | `mkdir -p`             |
| Rename a file               | `mv`                   |
| Move a directory            | `mv`                   |
| Copy one file               | `cp`                   |
| Copy a directory            | `cp -r`                |
| Preserve directory metadata | `cp -a`                |
| Change permissions          | `chmod`                |
| Create a user               | `useradd` or `adduser` |
| Create a group              | `groupadd`             |
| Add user to group           | `usermod -aG`          |
| Change owner                | `chown`                |
| Change group                | `chgrp`                |
| Read a file                 | `cat`, `less`          |
| Read the end of a log       | `tail`                 |
| Filter content              | `grep`                 |
| Extract a field             | `cut`, `awk`           |
| Find a file                 | `find`                 |
| Search content              | `grep -r`              |
| Create TAR archive          | `tar -cvf`             |
| Create compressed TAR       | `tar -czvf`            |
| Extract TAR                 | `tar -xvf`             |
| Create ZIP                  | `zip -r`               |
| Extract ZIP                 | `unzip`                |

---

# 20. Junior Engineer Interview Questions

## Directory Management

1. What is the difference between `mkdir` and `mkdir -p`?
2. How do you create multiple directories in one command?
3. How do you verify that a directory was created?
4. What is the difference between an absolute and relative path?
5. Why should you run `pwd` before a destructive command?

## Move and Copy

6. What is the difference between `mv` and `cp`?
7. How do you rename a file?
8. How do you move a directory?
9. What is the difference between `cp -r` and `cp -a`?
10. How do you avoid accidentally overwriting a file?

## Permissions

11. Explain `755`.
12. Explain `640`.
13. What is the difference between file and directory execute permissions?
14. How do you check file permissions?
15. What is the difference between symbolic and numeric `chmod`?

## Users and Groups

16. How do you create a Linux user?
17. What is the difference between a primary group and a supplementary group?
18. Why should service accounts have limited permissions?
19. What is the purpose of `id`?
20. Why is `usermod -aG` used to add a user to a group?

## Ownership

21. What is the difference between `chown` and `chgrp`?
22. How do you change owner and group together?
23. What is the risk of using `chown -R`?
24. How do you troubleshoot ownership-related application failures?
25. Why should production ownership changes be controlled?

## File Content and Search

26. What is the difference between `>` and `>>`?
27. What is the purpose of `tail -f`?
28. How do you search for `ERROR` in all log files?
29. What is the difference between `grep` and `find`?
30. How do you find files larger than 100 MB?

## Archives

31. Does `tar` always compress files?
32. What is the difference between `tar` and `tar.gz`?
33. How do you list the contents of an archive without extracting it?
34. How do you validate a ZIP archive?
35. Why should you inspect an archive before extracting it?

---

# 21. Senior-Level Interview Questions

## Question 1: How would you troubleshoot a permission denied error?

### Example Answer

> First, I verify the current user and group membership using `whoami` and `id`. Then I inspect the file and parent directory permissions using `ls -l`, `ls -ld`, and `namei -l`. I check ownership, group access, execute permission on parent directories, and any applicable ACL or security policy. I make the smallest required permission or ownership correction and validate access again. I avoid granting broad permissions such as `777` because that can introduce security risks.

---

## Question 2: Why should we avoid `chmod 777`?

### Example Answer

> `chmod 777` grants read, write, and execute permissions to the owner, group, and others. This can allow unauthorized users to modify or execute files. In enterprise environments, I follow least privilege and grant only the permissions required by the application, service account, or support group.

---

## Question 3: What is the difference between `cp -r` and `cp -a`?

### Example Answer

> `cp -r` copies directories recursively. `cp -a` uses archive mode and attempts to preserve important metadata such as permissions, timestamps, ownership where permitted, symbolic links, and directory structure. I choose the option based on the backup or deployment requirement and validate the resulting metadata.

---

## Question 4: How do you safely change ownership of an application directory?

### Example Answer

> First, I confirm the application user, group, directory path, and expected ownership. I inspect the current state and back up or document the existing ownership when required. I apply the change only to the required directory rather than using a broad recursive command against the entire server. Afterward, I validate ownership, permissions, application startup, and access to required files.

---

## Question 5: How do you investigate a large application log?

### Example Answer

> I first inspect the file size and modification time using `ls -lh` and `stat`. I avoid opening a very large file with commands that load the entire file into memory. I use `less`, `tail`, `grep`, and time or pattern-based filtering. I identify error patterns, correlate timestamps with metrics and deployments, and use centralized logging when available for cross-server investigation.

---

# 22. Planned Enterprise Hands-On Execution Order

These labs are planned and have not been executed in this document.

| Phase     | Topic                  |        Labs |
| --------- | ---------------------- | ----------: |
| 01        | Directory creation     |           5 |
| 02        | Move and rename        |           5 |
| 03        | Copy files/directories |           5 |
| 04        | Permissions            |           5 |
| 05        | User management        |           5 |
| 06        | Group management       |           5 |
| 07        | Ownership              |           5 |
| 08        | File content           |           5 |
| 09        | Filtering              |           5 |
| 10        | Search                 |           5 |
| 11        | TAR                    |           5 |
| 12        | ZIP/UNZIP              |           5 |
| **Total** | **12 topics**          | **60 labs** |

---

# 23. Lab Evidence Template

Use the following template for each lab after actual execution.

````markdown
## Lab Evidence

### Lab Name
[Enter lab name]

### Objective
[Explain the purpose]

### Environment
- OS:
- Host:
- User:
- Working directory:

### Commands Executed
```bash
[Paste commands]
````

### Actual Output

```text
[Paste real command output]
```

### Validation

* [ ] Expected file/directory exists
* [ ] Permissions validated
* [ ] Ownership validated
* [ ] Content validated
* [ ] No unexpected changes

### Error Encountered

[Document the actual error or write "No error"]

### Root Cause

[Explain the actual root cause]

### Resolution

[Document the fix]

### Rollback/Cleanup

[Document cleanup or rollback]

### Evidence

[Terminal screenshot, command output, or approved evidence reference]

### Interview Learning

[Explain what this lab demonstrates in an interview]

````

---

# 24. Final Enterprise Linux Mental Model

```text
Business Requirement
        ↓
Identify User / Group / Directory
        ↓
Check Current State
        ↓
Execute Least-Privilege Command
        ↓
Validate File / Directory / Ownership
        ↓
Inspect Application Impact
        ↓
Document Result
        ↓
Rollback or Cleanup if Required
````

## Final Principle

> Linux administration is not only about knowing commands. Enterprise Linux engineering requires understanding file systems, permissions, users, groups, ownership, security, validation, troubleshooting, and operational impact.

## Quick Memory Map

```text
Directories  → mkdir / cd / pwd / ls
Move         → mv
Copy         → cp / cp -r / cp -a
Permissions  → chmod / stat
Users        → useradd / passwd / usermod
Groups       → groupadd / usermod -aG
Ownership    → chown / chgrp
Content      → cat / less / head / tail
Filtering    → grep / cut / sort / uniq / awk
Search       → find / grep -r
TAR          → tar
ZIP          → zip / unzip
Validation   → ls / stat / id / find / file
```

**Training status:** README structure completed. Practical labs, real command output, troubleshooting evidence, and RCA will be captured during actual execution.
================================================================


# Linux Practical Guide: Soft Links, Hard Links, TAR, GZIP & GUNZIP

## 1. Introduction

In Linux system administration and DevOps, we frequently work with file links, archiving, compression, and backup operations.

In this practical session, we will learn:

1. Soft Link (Symbolic Link)
2. Hard Link
3. Difference between Soft Link and Hard Link
4. TAR command
5. GZIP command
6. GUNZIP command
7. TAR + GZIP combined operations
8. Real-time DevOps backup scenario
9. Troubleshooting
10. Interview Questions

---

# 2. Soft Link (Symbolic Link)

## What is a Soft Link?

A soft link is similar to a shortcut in Windows.

It points to the location or pathname of another file or directory.

If we delete the original file, the soft link becomes broken.

### Real-Time Scenario

Suppose an application configuration file is located at:

`/opt/application/config/app.conf`

Instead of copying the file, we can create a soft link to access it from another location.

## Practical Demonstration

### Step 1: Create a demo directory

```bash
mkdir -p ~/linux-demo
cd ~/linux-demo
```

### Step 2: Create an original file

```bash
echo "Welcome to Linux Soft Link Demo" > original.txt
```

Check the file:

```bash
cat original.txt
```

Expected output:

```text
Welcome to Linux Soft Link Demo
```

### Step 3: Create a soft link

Syntax:

```bash
ln -s source_file link_name
```

Example:

```bash
ln -s original.txt softlink.txt
```

### Step 4: Verify the soft link

```bash
ls -l
```

Expected output:

```text
original.txt
softlink.txt -> original.txt
```

The arrow indicates that `softlink.txt` points to `original.txt`.

Check the content:

```bash
cat softlink.txt
```

Output:

```text
Welcome to Linux Soft Link Demo
```

### Step 5: Delete the original file

```bash
rm original.txt
```

Now check the soft link:

```bash
cat softlink.txt
```

Expected output:

```text
No such file or directory
```

### Explanation

The soft link points to the original file's pathname.

When the original file is deleted, the link cannot find its target.

This is called a **Dangling Symbolic Link**.

---

# 3. Hard Link in Linux

## What is a Hard Link?

A hard link is another filename that points to the same inode as the original file.

Both filenames access the same underlying file data.

Even if we delete the original filename, the hard link continues working.

### Important Concepts

- Inode: Stores file metadata and points to file data blocks.
- Filename: A directory entry that maps a filename to an inode.
- Link Count: Number of hard links pointing to an inode.

## Practical Demonstration

### Step 1: Create a file

```bash
cd ~/linux-demo

echo "Welcome to Hard Link Demo" > hard-original.txt
```

### Step 2: Create a hard link

Syntax:

```bash
ln source_file link_name
```

Example:

```bash
ln hard-original.txt hardlink.txt
```

### Step 3: Verify inode numbers

```bash
ls -li
```

Example output:

```text
123456 -rw-r--r-- 2 ubuntu ubuntu 25 hard-original.txt
123456 -rw-r--r-- 2 ubuntu ubuntu 25 hardlink.txt
```

Note:

- Both files have the same inode number.
- Link count is 2.
- Both filenames refer to the same underlying file.

Your inode number and file details will be different.

### Step 4: Modify the file through the hard link

```bash
echo "New content added" >> hardlink.txt
```

Check the original file:

```bash
cat hard-original.txt
```

Expected output:

```text
Welcome to Hard Link Demo
New content added
```

The original file also displays the new content because both filenames refer to the same inode.

### Step 5: Delete the original filename

```bash
rm hard-original.txt
```

Check the hard link:

```bash
cat hardlink.txt
```

Expected output:

```text
Welcome to Hard Link Demo
New content added
```

The hard link still works.

### Why?

Deleting the original filename removes only one directory entry and decreases the inode's link count.

The actual file data remains accessible as long as another hard link exists.

---

# 4. Difference Between Soft Link and Hard Link

| Feature | Soft Link | Hard Link |
|---|---|---|
| Command | `ln -s` | `ln` |
| Inode | Different inode | Same inode |
| Original deleted | Link breaks | Link works |
| Directories | Supported | Normally not allowed |
| Cross-filesystem | Supported | Not supported |
| Link count | Does not increase target's link count | Increases inode link count |
| Reference | Pathname | Same inode |
| Broken link | Possible | Not in the same way |

### Interview Question

**Why does a hard link work even after deleting the original file?**

Answer:

A hard link and the original filename point to the same inode. When we delete the original filename, only one directory entry is removed. The data remains available through the other hard link.

---

# 5. TAR Command in Linux

## What is TAR?

TAR stands for Tape Archive.

It is used to combine multiple files and directories into a single archive file.

TAR does not compress files by default.

### Real-Time DevOps Scenario

Before deploying an application, we want to take a backup of its configuration files and deployment scripts.

We can use TAR to combine these files into one archive.

## Practical Demonstration

### Step 1: Create demo files

```bash
mkdir -p ~/linux-demo/backup

cd ~/linux-demo/backup
```

Create three files:

```bash
echo "Application Configuration" > app.conf

echo "Database Configuration" > db.conf

echo "Deployment Script" > deploy.sh
```

Verify:

```bash
ls -l
```

### Step 2: Create a TAR archive

Syntax:

```bash
tar -cvf archive.tar file1 file2 directory
```

Example:

```bash
tar -cvf backup.tar app.conf db.conf deploy.sh
```

Explanation:

- `c` = Create archive
- `v` = Verbose output
- `f` = Specify archive filename

### Step 3: List archive contents

```bash
tar -tvf backup.tar
```

This command displays the files inside the archive without extracting them.

### Step 4: Extract the TAR archive

Create an extraction directory:

```bash
mkdir extracted
```

Extract the archive:

```bash
tar -xvf backup.tar -C extracted/
```

Explanation:

- `x` = Extract archive
- `v` = Verbose output
- `f` = Archive filename
- `-C` = Extract into a specified directory

Verify:

```bash
ls -l extracted/
```

### Step 5: Create a TAR archive of an entire directory

```bash
tar -cvf complete-backup.tar backup/
```

This creates an archive containing the complete backup directory.

---

# 6. GZIP Command in Linux

## What is GZIP?

GZIP is used to compress files and reduce their storage size.

The compressed file usually has the `.gz` extension.

### Real-Time Scenario

Suppose we have a large application log file.

Instead of keeping the log file in its original size, we can compress it using GZIP.

## Practical Demonstration

### Step 1: Create a large demo file

```bash
cd ~/linux-demo

yes "Linux DevOps Training" | head -n 10000 > largefile.txt
```

### Step 2: Check file size

```bash
ls -lh largefile.txt
```

### Step 3: Compress the file

```bash
gzip largefile.txt
```

Verify:

```bash
ls -lh
```

The original file is replaced with:

```text
largefile.txt.gz
```

Important:

By default, GZIP removes the original uncompressed file after successful compression.

### Step 4: Compress without deleting the original

```bash
gzip -k largefile.txt
```

The `-k` option keeps the original file.

### Step 5: Check both files

```bash
ls -lh largefile.txt*
```

Now you can see:

```text
largefile.txt
largefile.txt.gz
```

---

# 7. GUNZIP Command in Linux

## What is GUNZIP?

GUNZIP is used to decompress files that were compressed using GZIP.

It converts `.gz` files back into their original uncompressed form.

## Practical Demonstration

### Step 1: Decompress the file

```bash
gunzip largefile.txt.gz
```

### Step 2: Verify

```bash
ls -lh
```

Expected file:

```text
largefile.txt
```

### Alternative command

You can also use:

```bash
gzip -d largefile.txt.gz
```

Both commands decompress the GZIP file.

---

# 8. TAR + GZIP Combined Operations

In real-time production environments, we commonly combine TAR and GZIP to create compressed backups.

For example, suppose we want to back up an application's configuration directory.

## Practical Demonstration

### Step 1: Create a compressed TAR archive

Syntax:

```bash
tar -czvf archive.tar.gz directory/
```

Example:

```bash
cd ~/linux-demo

tar -czvf application-backup.tar.gz backup/
```

Explanation:

- `c` = Create archive
- `z` = Compress using GZIP
- `v` = Verbose output
- `f` = Archive filename

### Step 2: Check archive size

```bash
ls -lh application-backup.tar.gz
```

### Step 3: List archive contents

```bash
tar -tzvf application-backup.tar.gz
```

This displays the contents without extracting the archive.

### Step 4: Extract the compressed archive

Create a restore directory:

```bash
mkdir restore
```

Extract:

```bash
tar -xzvf application-backup.tar.gz -C restore/
```

Explanation:

- `x` = Extract
- `z` = Decompress using GZIP
- `v` = Verbose output
- `f` = Archive filename

### Step 5: Verify restored files

```bash
ls -l restore/backup/
```

The original files should now be available.

---

# 9. Real-Time DevOps Scenario: Application Backup

## Scenario

You are working as a DevOps Engineer.

Your application configuration directory is:

```text
/opt/application/
```

It contains:

```text
application/
├── config/
│   ├── app.conf
│   ├── db.conf
│   └── nginx.conf
├── scripts/
│   ├── deploy.sh
│   └── restart.sh
└── logs/
    └── application.log
```

Your team asks you to take a compressed backup before deployment.

### Step 1: Create a backup directory

```bash
mkdir -p /backup
```

### Step 2: Create a compressed backup

```bash
tar -czvf /backup/application-backup.tar.gz /opt/application/
```

### Step 3: Verify the backup

```bash
ls -lh /backup/
```

### Step 4: List the archive contents

```bash
tar -tzvf /backup/application-backup.tar.gz
```

### Step 5: Restore the backup

```bash
mkdir -p /restore
```

```bash
tar -xzvf /backup/application-backup.tar.gz -C /restore/
```

### Step 6: Validate restored files

```bash
ls -R /restore/
```

Important production considerations:

- Store backups on a separate disk or remote storage.
- Use AWS S3 or another backup destination for off-server copies.
- Protect sensitive configuration files.
- Maintain backup retention policies.
- Test restoration regularly.
- Do not assume that creating a backup means the backup is recoverable.

---

# 10. Important Linux Commands Cheat Sheet

| Requirement | Command |
|---|---|
| Create soft link | `ln -s file link` |
| Create hard link | `ln file link` |
| Check inode | `ls -li` |
| Check link count | `stat filename` |
| Create TAR | `tar -cvf backup.tar dir/` |
| Extract TAR | `tar -xvf backup.tar` |
| List TAR | `tar -tvf backup.tar` |
| Compress file | `gzip file` |
| Keep original during compression | `gzip -k file` |
| Decompress file | `gunzip file.gz` |
| Decompress using GZIP | `gzip -d file.gz` |
| Create compressed TAR | `tar -czvf backup.tar.gz dir/` |
| Extract compressed TAR | `tar -xzvf backup.tar.gz` |
| List compressed TAR | `tar -tzvf backup.tar.gz` |
| Check file size | `du -sh file` |
| Check archive size | `ls -lh archive.tar.gz` |

---

# 11. Troubleshooting Scenarios

## Scenario 1: Soft link is broken

Problem:

```bash
cat softlink.txt
```

Output:

```text
No such file or directory
```

Check:

```bash
ls -l softlink.txt
```

Possible reason:

The original file was deleted or moved.

Solution:

Recreate the original file at the target path or create a new soft link pointing to the correct location.

## Scenario 2: Hard link creation fails

Problem:

```bash
ln /mnt/disk1/file.txt /mnt/disk2/link.txt
```

Possible output:

```text
Invalid cross-device link
```

Reason:

Hard links cannot cross filesystem boundaries.

Solution:

Use a soft link instead:

```bash
ln -s /mnt/disk1/file.txt /mnt/disk2/link.txt
```

## Scenario 3: TAR extraction fails

Problem:

```bash
tar -xzvf backup.tar.gz
```

Possible reasons:

- Archive file is corrupted.
- Incorrect filename.
- Insufficient permissions.
- Disk space is unavailable.

Check archive integrity:

```bash
gzip -t backup.tar.gz
```

List archive contents:

```bash
tar -tzvf backup.tar.gz
```

## Scenario 4: GZIP file cannot be decompressed

Problem:

```bash
gunzip backup.gz
```

Check file type:

```bash
file backup.gz
```

Check compression integrity:

```bash
gzip -t backup.gz
```

If the file is corrupted, restore it from a valid backup if available.

---

# 12. Practical Lab Assignment

Perform the following tasks independently in Ubuntu Linux.

1. Create a directory named `linux-practice`.
2. Create three files: `app.txt`, `db.txt`, and `server.txt`.
3. Create a soft link for `app.txt`.
4. Create a hard link for `db.txt`.
5. Compare inode numbers using `ls -li`.
6. Delete `app.txt` and test the soft link.
7. Delete `db.txt` and test the hard link.
8. Create an archive named `server-backup.tar`.
9. Extract the TAR archive into another directory.
10. Compress `server.txt` using GZIP.
11. Restore `server.txt` using GUNZIP.
12. Create `server-backup.tar.gz` using TAR and GZIP together.
13. Extract the compressed archive into a restore directory.
14. Verify all restored files.

---

# 13. Senior DevOps Interview Questions and Answers

### Q1. What is a soft link in Linux?

A soft link is a shortcut that points to the pathname of another file or directory.

### Q2. What is a hard link?

A hard link is another filename pointing to the same inode as the original file.

### Q3. What is an inode?

An inode is a filesystem data structure that stores file metadata and references to the file's data blocks.

### Q4. Why does a soft link break when the original file is deleted?

Because the soft link references the original file's pathname. When that target disappears, the link becomes dangling.

### Q5. Why does a hard link work after deleting the original file?

Because the hard link references the same inode. The data remains accessible while another hard link exists.

### Q6. Can we create hard links across different filesystems?

No. Hard links cannot reference an inode on another filesystem.

### Q7. Can we create soft links for directories?

Yes. Soft links can point to files as well as directories.

### Q8. What is the difference between TAR and GZIP?

TAR combines multiple files and directories into one archive. GZIP compresses files to reduce their storage size.

### Q9. Does TAR compress files by default?

No. TAR only archives files by default. We use the `z` option to enable GZIP compression.

### Q10. What is the difference between `.tar`, `.gz`, and `.tar.gz`?

- `.tar` = Archive containing files and directories.
- `.gz` = GZIP-compressed file.
- `.tar.gz` = TAR archive compressed using GZIP.

### Q11. How do you extract a `.tar.gz` file?

```bash
tar -xzvf backup.tar.gz
```

### Q12. How do you check archive contents without extracting?

```bash
tar -tzvf backup.tar.gz
```

### Q13. How do you check inode numbers?

```bash
ls -li
```

### Q14. How do you check the size of a directory?

```bash
du -sh directory/
```

### Q15. How do you verify a GZIP file?

```bash
gzip -t filename.gz
```

---

# 14. Final Revision

Remember these important concepts:

| Command | Purpose |
|---|---|
| `ln -s` | Create a soft link |
| `ln` | Create a hard link |
| `ls -li` | Check inode numbers |
| `stat` | Check file metadata and link count |
| `tar` | Archive files and directories |
| `gzip` | Compress files |
| `gunzip` | Decompress GZIP files |

## Important Interview Points

1. Soft links point to pathnames.
2. Hard links point to the same inode.
3. Deleting the original filename does not necessarily delete the underlying data.
4. TAR is an archiving utility.
5. GZIP is a compression utility.
6. GUNZIP decompresses GZIP files.
7. `tar -czvf` creates a GZIP-compressed TAR archive.
8. `tar -xzvf` extracts a GZIP-compressed TAR archive.

**Conclusion:**

These commands are essential for Linux System Administration, DevOps Engineers, Cloud Engineers, and Production Support Engineers.

Practice every command in Ubuntu or WSL to gain confidence in real-time Linux administration and senior DevOps interviews.

