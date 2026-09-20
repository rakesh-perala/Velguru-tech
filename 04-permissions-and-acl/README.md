# Linux Enterprise Lab — Module 04

# File Permissions, Ownership, Setuid, Setgid & ACL

> **Module:** 04 — Permissions and ACL
> **Repository:** `linux-enterprise-lab`
> **Purpose:** Enterprise Linux / DevOps hands-on practice
> **Environment:** Ubuntu on WSL2
> **Users:** `repsoft`, `devopsuser`, `deployuser`
> **Groups:** `devops`, `deploy`, `appteam`

---

# 1. Business Requirement

In an enterprise DevOps environment, multiple users and automation systems work with:

* Application configuration
* Deployment artifacts
* Release directories
* Application logs
* Shared deployment locations
* CI/CD generated files

Linux permissions must ensure:

1. Only authorized users can modify files.
2. Deployment users can create artifacts.
3. DevOps users can consume or update artifacts when required.
4. Shared directories use controlled group access.
5. Privileged operations are restricted.
6. ACLs provide access beyond traditional owner/group/other permissions.
7. Permission problems can be diagnosed quickly during production incidents.

---

# 2. Why DevOps Engineers Need This

Typical production incidents:

```text
Jenkins deployment
      |
      v
Permission denied
      |
      v
Artifact cannot be created/updated
      |
      v
Check owner/group/permissions
      |
      v
Check user membership
      |
      v
Check ACL
      |
      v
Fix minimum required permission
      |
      v
Validate deployment
```

Linux permission knowledge is directly required when troubleshooting:

* Jenkins
* Tomcat
* Nginx
* Apache
* Docker
* Kubernetes nodes
* Application logs
* Deployment directories
* Backup scripts
* Systemd services
* CI/CD agents

---

# 3. Lab Environment

Working directory:

```bash
~/PROJECT/02-Linux/linux-enterprise-lab/04-permissions-and-acl
```

Structure:

```text
04-permissions-and-acl/
├── README.md
└── lab-environment/
    ├── app/
    │   ├── config/
    │   │   ├── application.conf
    │   │   └── deploy.conf
    │   ├── logs/
    │   │   └── application.log
    │   ├── data/
    │   │   └── application.db
    │   ├── setuid-demo
    │   ├── setuid-demo.c
    │   └── setuid-test
    │
    ├── deployment/
    │   └── releases/
    │       ├── app.jar
    │       └── test.txt
    │
    └── shared-deployment/
        ├── deploy.log
        ├── devops-deployment.log
        ├── mask-test.log
        ├── release-1/
        ├── release-2.log
        └── release-3.jar
```

---

# 4. Linux Permission Model

Every Linux file has:

```text
User / Owner
Group
Other
```

Example:

```text
-rw-rw-r--
```

Breakdown:

```text
-        rw-        rw-        r--
|         |          |          |
file      owner      group      other
```

Permission values:

```text
r = 4
w = 2
x = 1
```

Examples:

```text
644 = rw-r--r--
755 = rwxr-xr-x
664 = rw-rw-r--
775 = rwxrwxr-x
2775 = rwxrwsr-x
4755 = rwsr-xr-x
```

---

# 5. File vs Directory Permissions

## File

```text
r = read file
w = modify file
x = execute file
```

## Directory

```text
r = list directory contents
w = create/delete/rename entries
x = traverse/access directory
```

Important:

> Directory `x` permission is required to access files inside the directory.

Deleting a file mainly depends on the **parent directory's write + execute permissions**, not the file's own write permission.

---

# 6. LAB 01 — Create Application Structure

Created:

```bash
mkdir -p lab-environment/app/{config,logs,data}
```

Created files:

```bash
touch lab-environment/app/config/application.conf
touch lab-environment/app/logs/application.log
touch lab-environment/app/data/application.db
```

Enterprise purpose:

```text
Application
├── config
├── logs
└── data
```

This represents a typical Linux application installation structure.

---

# 7. LAB 02 — Inspect File Permissions

Example:

```bash
ls -l lab-environment/app/config/application.conf
```

Permission format:

```text
-rw-r-----
```

The first character identifies the object type.

```text
- = regular file
d = directory
l = symbolic link
```

---

# 8. LAB 03 — chmod

`chmod` changes permissions.

Example:

```bash
chmod 640 lab-environment/app/config/application.conf
```

Result:

```text
rw-r-----
```

Meaning:

```text
Owner  → read/write
Group  → read
Other  → no access
```

Enterprise use:

Application configuration files commonly should not be world-writable.

---

# 9. LAB 04 — Ownership

Ownership can be changed using:

```bash
chown user:group file
```

Example:

```bash
sudo chown devopsuser:deploy lab-environment/app/config/deploy.conf
```

Check:

```bash
ls -l lab-environment/app/config/deploy.conf
```

Ownership is critical when troubleshooting:

```text
Permission denied
      |
      v
ls -l
      |
      v
Who owns the file?
What group owns the file?
What permissions exist?
```

---

# 10. LAB 05 — Permission Denied

`deploy.conf` was initially:

```text
-rw-r--r--
```

`deployuser` attempted to write:

```bash
sudo -u deployuser sh -c \
'echo "deployment update" >> lab-environment/app/config/deploy.conf'
```

Result:

```text
Permission denied
```

## RCA

File:

```text
owner = devopsuser
group = deploy
mode  = 644
```

Group had:

```text
r--
```

but needed:

```text
rw-
```

---

# 11. LAB 06 — Fix Group Write Permission

Applied:

```bash
sudo chmod g+w lab-environment/app/config/deploy.conf
```

Result:

```text
-rw-rw-r--
```

Now `deployuser` successfully wrote:

```text
deployment update
```

Enterprise troubleshooting pattern:

```text
Permission denied
      |
      v
ls -l
      |
      v
Check owner/group
      |
      v
Check user membership
      |
      v
Identify missing permission
      |
      v
Grant minimum required permission
      |
      v
Test
      |
      v
Validate
```

---

# 12. LAB 07 — Directory Permissions

Created:

```text
lab-environment/deployment/releases
```

Initial permission:

```text
drwxr-xr-x
```

Changed to:

```bash
chmod 740 lab-environment/deployment/releases
```

Result:

```text
drwxr-----
```

A user without directory traversal permission could not access files inside it.

---

# 13. LAB 08 — Directory Execute Permission

Applied:

```bash
chmod o+x lab-environment/deployment/releases
```

This allowed traversal.

Important distinction:

```text
Directory x
→ enter/traverse/access

Directory r
→ list contents
```

A user can sometimes access a known file without being able to list the directory, provided the required path traversal permissions exist.

---

# 14. LAB 09 — Directory Read Permission

Applied:

```bash
chmod o+r lab-environment/deployment/releases
```

Now the user could list:

```text
app.jar
```

But could not create files because directory write permission was missing.

---

# 15. LAB 10 — Directory Write Permission

Applied:

```bash
chmod o+w lab-environment/deployment/releases
```

The user could create:

```text
test.txt
```

Enterprise lesson:

> Directory write permission controls creation, deletion and rename of entries.

---

# 16. LAB 11 — umask

Check:

```bash
umask
```

Actual environment:

```text
0022
```

Linux normally starts with base permissions:

```text
Files       666
Directories 777
```

With:

```text
umask 022
```

Result:

```text
File:
666 - umask → 644

Directory:
777 - umask → 755
```

---

# 17. LAB 12 — Secure umask

Tested:

```bash
umask 027
```

Created:

```text
secure-default.txt
secure-default-dir
```

Observed:

```text
secure-default.txt → 640
secure-default-dir → 750
```

This is useful for applications where files should not be accessible to everyone.

Restored:

```bash
umask 022
```

---

# 18. LAB 13 — Setuid Concept

Setuid allows an executable to run with the **effective UID of the file owner**.

Typical representation:

```text
-rwsr-xr-x
```

The `s` appears in the owner's execute position.

Numeric mode:

```text
4755
```

Concept:

```text
User executes program
        |
        v
Real UID = user
        |
        v
Effective UID = file owner
```

Setuid must be used carefully because it can create privileged execution paths.

---

# 19. LAB 14 — Setuid Real Test

Created a C program:

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("Real UID     : %d\n", getuid());
    printf("Effective UID: %d\n", geteuid());
    return 0;
}
```

Compiled:

```bash
gcc lab-environment/app/setuid-demo.c \
    -o lab-environment/app/setuid-test
```

Changed ownership:

```bash
sudo chown root:root lab-environment/app/setuid-test
```

Enabled Setuid:

```bash
sudo chmod 4755 lab-environment/app/setuid-test
```

Result:

```text
-rwsr-xr-x 1 root root ...
```

Running as `repsoft` produced:

```text
Real UID     : 1000
Effective UID: 0
```

Running as `deployuser` produced:

```text
uid=1002(deployuser)
```

and:

```text
Real UID     : 1002
Effective UID: 0
```

## Enterprise takeaway

Setuid can allow a non-root process to execute specific code with root effective privileges.

Therefore:

* Minimize Setuid binaries.
* Audit privileged binaries.
* Never give unnecessary write access to Setuid programs.
* Investigate unexpected Setuid files during security incidents.

---

# 20. LAB 15 — Setgid Shared Deployment Directory

Created:

```text
lab-environment/shared-deployment
```

Ownership:

```text
repsoft:deploy
```

Applied:

```bash
sudo chmod 2775 lab-environment/shared-deployment
```

Result:

```text
drwxrwsr-x
```

The `s` means Setgid is enabled on the directory.

---

# 21. Setgid Directory Behavior

When a user creates a file inside a Setgid directory:

```text
Parent group:
deploy
```

New file inherits:

```text
group = deploy
```

Example:

```text
-rw-r--r-- deployuser deploy deploy.log
```

A newly created directory also inherits the group and Setgid behavior.

Example:

```text
drwxr-sr-x deployuser deploy release-1
```

Enterprise use:

```text
Jenkins
   |
   v
shared deployment directory
   |
   +---- deployuser
   |
   +---- devopsuser
```

All generated artifacts can share the same deployment group.

---

# 22. LAB 16 — ACL Introduction

Traditional permissions provide:

```text
owner
group
other
```

ACL allows more specific access.

Example:

```text
user:devopsuser:rwx
```

This gives a specific user permissions without changing the file owner.

Check ACL:

```bash
getfacl lab-environment/shared-deployment
```

---

# 23. LAB 17 — Named User ACL

Applied:

```bash
sudo setfacl -m u:devopsuser:rwx \
lab-environment/shared-deployment
```

ACL became:

```text
user::rwx
user:devopsuser:rwx
group::rwx
mask::rwx
other::r-x
```

`devopsuser` successfully created:

```text
devops-deployment.log
```

Enterprise use:

ACL is useful when:

```text
Owner cannot change
      +
Existing group access cannot be changed
      +
One additional engineer needs access
```

---

# 24. LAB 18 — ACL Mask

Applied:

```bash
sudo setfacl -m m:r-x lab-environment/shared-deployment
```

Result:

```text
user:devopsuser:rwx       #effective:r-x
group::rwx                #effective:r-x
mask::r-x
```

Important:

> The ACL mask limits the effective permissions of named users and groups.

Although the ACL entry says:

```text
devopsuser:rwx
```

the effective permission was:

```text
r-x
```

because:

```text
mask = r-x
```

---

# 25. LAB 19 — Test ACL Mask

As `devopsuser`:

```bash
sudo -u devopsuser ls lab-environment/shared-deployment
```

Succeeded.

Attempt:

```bash
sudo -u devopsuser touch \
lab-environment/shared-deployment/mask-test.log
```

Result:

```text
Permission denied
```

Reason:

```text
devopsuser
    |
    v
ACL entry = rwx
    |
    v
ACL mask = r-x
    |
    v
Effective = r-x
```

---

# 26. LAB 20 — Restore ACL Mask

Applied:

```bash
sudo setfacl -m m:rwx lab-environment/shared-deployment
```

Verified:

```text
user:devopsuser:rwx
mask::rwx
```

Now:

```bash
sudo -u devopsuser touch \
lab-environment/shared-deployment/mask-test.log
```

Succeeded.

---

# 27. LAB 21 — Default ACL

Default ACL controls permissions inherited by newly created objects.

Applied:

```bash
sudo setfacl -d -m u:devopsuser:rwx \
lab-environment/shared-deployment
```

Verified:

```text
default:user::rwx
default:user:devopsuser:rwx
default:group::rwx
default:mask::rwx
default:other::r-x
```

Difference:

```text
Access ACL
→ controls current object

Default ACL
→ controls inherited permissions for new objects
```

---

# 28. LAB 22 — Default ACL Inheritance

Created as `deployuser`:

```bash
sudo -u deployuser touch \
lab-environment/shared-deployment/release-2.log
```

ACL:

```text
user::rw-
user:devopsuser:rwx        #effective:rw-
group::rwx                 #effective:rw-
mask::rw-
other::r--
```

`ls -l` showed:

```text
-rw-rw-r--+
```

The `+` indicates an extended ACL exists.

---

# 29. LAB 23 — Verify Inherited Access

`devopsuser` successfully wrote:

```bash
sudo -u devopsuser sh -c \
'echo "deployment validation" >> \
lab-environment/shared-deployment/release-2.log'
```

File contained:

```text
deployment validation
```

Enterprise flow:

```text
deployuser creates artifact
        |
        v
Default ACL inherited
        |
        v
devopsuser receives access
        |
        v
DevOps user can validate/update artifact
```

---

# 30. LAB 24 — Remove Named ACL

Removed only the named user ACL:

```bash
sudo setfacl -x u:devopsuser \
lab-environment/shared-deployment
```

The access ACL entry disappeared.

But the default ACL remained:

```text
default:user:devopsuser:rwx
```

This proves:

> Removing an access ACL does not automatically remove a default ACL.

---

# 31. LAB 25 — Remove Default ACL Entry

Removed:

```bash
sudo setfacl -x d:u:devopsuser \
lab-environment/shared-deployment
```

Verified that:

```text
default:user:devopsuser
```

was removed.

---

# 32. LAB 26 — Detect ACL During Troubleshooting

Command:

```bash
ls -l lab-environment/shared-deployment
```

Output contained:

```text
drwxrwsr-x+
```

The `+` is an important production troubleshooting clue.

Check:

```bash
getfacl lab-environment/shared-deployment
```

For a file:

```bash
getfacl release-2.log
```

Enterprise troubleshooting:

```text
ls -l
   |
   +---- "+" present?
             |
             v
          getfacl
             |
             v
       inspect ACL entries
```

---

# 33. LAB 27 — Remove All Extended ACLs from File

Applied:

```bash
sudo setfacl -b \
lab-environment/shared-deployment/release-2.log
```

Before:

```text
-rw-rw-r--+
user:devopsuser:rwx
```

After:

```text
-rw-rw-r--
```

ACL became:

```text
user::rw-
group::rw-
other::r--
```

The `+` disappeared.

---

# 34. LAB 28 — Verify Directory Default ACL

Verified the directory still had:

```text
default:user::rwx
default:group::rwx
default:mask::rwx
default:other::r-x
```

This demonstrated that removing ACLs from a file does not automatically remove default ACL configuration from the parent directory.

---

# 35. LAB 29 — Remove Default ACL

Applied:

```bash
sudo setfacl -k lab-environment/shared-deployment
```

This removed the directory's default ACL.

---

# 36. LAB 30 — Investigate POSIX ACL Metadata

Installed:

```bash
sudo apt install attr
```

Checked:

```bash
getfattr -n system.posix_acl_access \
lab-environment/shared-deployment
```

This demonstrated that POSIX ACL information can be stored through filesystem extended attributes.

Useful troubleshooting tools:

```bash
getfacl
setfacl
getfattr
```

---

# 37. LAB 31 — Complete ACL Cleanup

Applied:

```bash
sudo setfacl -b lab-environment/shared-deployment
```

Verified:

```text
user::rwx
group::rwx
other::r-x
```

`ls -ld`:

```text
drwxrwsr-x
```

No `+` remained.

Verified:

```bash
getfattr -n system.posix_acl_access \
lab-environment/shared-deployment
```

Result:

```text
No such attribute
```

ACL cleanup was successful.

---

# 38. LAB 32 — Enterprise Shared Deployment Directory

Configured:

```bash
sudo chown repsoft:deploy \
lab-environment/shared-deployment

sudo chmod 2775 \
lab-environment/shared-deployment
```

Final:

```text
drwxrwsr-x
owner = repsoft
group = deploy
mode  = 2775
```

Meaning:

```text
2    = Setgid
7    = owner rwx
7    = group rwx
5    = other r-x
```

---

# 39. LAB 33 — CI/CD Artifact Creation

Simulated a deployment process:

```bash
sudo -u deployuser sh -c \
'echo "release-3 deployed" > \
lab-environment/shared-deployment/release-3.jar'
```

Result:

```text
-rw-r--r-- 1 deployuser deploy release-3.jar
```

Notice:

```text
owner = deployuser
group = deploy
```

The group was inherited because the parent directory has Setgid.

`devopsuser` successfully read:

```bash
sudo -u devopsuser cat \
lab-environment/shared-deployment/release-3.jar
```

Output:

```text
release-3 deployed
```

---

# 40. LAB 34 — Deployment Permission Incident

`devopsuser` attempted:

```bash
sudo -u devopsuser sh -c \
'echo "validated by devopsuser" >> \
lab-environment/shared-deployment/release-3.jar'
```

Result:

```text
Permission denied
```

File permissions:

```text
-rw-r--r--
```

Group:

```text
deploy
```

But group had:

```text
r--
```

instead of:

```text
rw-
```

---

# 41. LAB 35 — Controlled Permission Fix

Applied:

```bash
sudo chmod g+w \
lab-environment/shared-deployment/release-3.jar
```

Result:

```text
-rw-rw-r--
```

`devopsuser` successfully wrote:

```text
validated by devopsuser
```

Final file:

```text
release-3 deployed
validated by devopsuser
```

---

# 42. LAB 36 — Verify Group Membership

Checked:

```bash
id deployuser
```

Result:

```text
uid=1002(deployuser)
gid=1005(deployuser)
groups=1005(deployuser),1002(deploy)
```

Checked:

```bash
id devopsuser
```

Result:

```text
uid=1001(devopsuser)
gid=1001(devops)
groups=1001(devops),1002(deploy)
```

Checked:

```bash
getent group deploy
```

Result:

```text
deploy:x:1002:deployuser,devopsuser
```

Therefore:

```text
deploy
├── deployuser
└── devopsuser
```

---

# 43. LAB 37 — Permission Audit

Command:

```bash
find lab-environment/shared-deployment \
-maxdepth 2 \
-printf '%M %u:%g %p\n'
```

Actual audit showed:

```text
drwxrwsr-x repsoft:deploy shared-deployment
-rw-rw-r-- deployuser:deploy release-3.jar
-rw-r--r-- devopsuser:deploy mask-test.log
drwxr-sr-x deployuser:deploy release-1
-rw-rw-r-- deployuser:deploy release-2.log
-rw-r--r-- devopsuser:deploy devops-deployment.log
-rw-r--r-- deployuser:deploy deploy.log
```

This is useful for production audits because it shows:

```text
permissions
owner
group
path
```

in one command.

---

# 44. LAB 38 — Reproduce Deployment Failure

Removed group write:

```bash
sudo chmod g-w \
lab-environment/shared-deployment/release-3.jar
```

Result:

```text
-rw-r--r--
```

Deployment attempt:

```bash
sudo -u devopsuser sh -c \
'echo "new deployment" >> \
lab-environment/shared-deployment/release-3.jar'
```

Result:

```text
Permission denied
```

---

# 45. LAB 39 — Final Incident Remediation

Restored required group permission:

```bash
sudo chmod g+w \
lab-environment/shared-deployment/release-3.jar
```

Result:

```text
-rw-rw-r--
```

Retried:

```bash
sudo -u devopsuser sh -c \
'echo "new deployment" >> \
lab-environment/shared-deployment/release-3.jar'
```

Successful.

Final validation:

```bash
tail -n 3 \
lab-environment/shared-deployment/release-3.jar
```

Output:

```text
release-3 deployed
validated by devopsuser
new deployment
```

---

# 46. Complete Permission Incident RCA

## Incident

DevOps deployment failed with:

```text
Permission denied
```

## Investigation

```bash
ls -l release-3.jar
```

Found:

```text
-rw-r--r-- deployuser deploy release-3.jar
```

Checked users:

```bash
id devopsuser
getent group deploy
```

Confirmed `devopsuser` belongs to `deploy`.

## Root Cause

The file group was correct:

```text
deploy
```

but group permissions were:

```text
r--
```

The deployment operation required:

```text
rw-
```

## Fix

```bash
sudo chmod g+w release-3.jar
```

## Validation

Deployment succeeded.

## Lesson

Do not immediately use:

```bash
chmod 777
```

Instead:

```text
Identify required operation
        |
        v
Identify user
        |
        v
Identify group
        |
        v
Grant minimum required permission
        |
        v
Validate
```

---

# 47. chmod vs chown vs chgrp

| Command   | Purpose            |
| --------- | ------------------ |
| `chmod`   | Change permissions |
| `chown`   | Change owner/group |
| `chgrp`   | Change group       |
| `setfacl` | Add/remove ACL     |
| `getfacl` | Inspect ACL        |

Examples:

```bash
chmod 664 file
```

```bash
chown deployuser:deploy file
```

```bash
chgrp deploy file
```

```bash
setfacl -m u:devopsuser:rwx directory
```

```bash
getfacl directory
```

---

# 48. chmod vs ACL

Traditional permissions:

```text
owner
group
other
```

ACL:

```text
owner
specific users
specific groups
group
mask
other
```

Use traditional permissions when the access model is simple.

Use ACL when a specific user needs additional access without changing the primary ownership model.

---

# 49. Setuid vs Setgid

## Setuid

Executable runs with file owner's effective UID.

Example:

```text
-rwsr-xr-x
```

Numeric:

```text
4755
```

Use carefully because it can provide privileged execution.

## Setgid on Directory

New objects inherit the directory's group.

Example:

```text
drwxrwsr-x
```

Numeric:

```text
2775
```

Excellent for shared deployment directories.

---

# 50. Enterprise Permission Troubleshooting Checklist

When seeing:

```text
Permission denied
```

Use:

```bash
ls -l <file>
```

Then:

```bash
id <user>
```

Then:

```bash
getent group <group>
```

Then:

```bash
namei -l <path>
```

Then if necessary:

```bash
getfacl <file>
```

Check ACL indicator:

```text
+
```

For filesystem ACL metadata:

```bash
getfattr -n system.posix_acl_access <file>
```

For directory ownership:

```bash
ls -ld <directory>
```

For parent path permissions:

```bash
namei -l <path>
```

---

# 51. Production Troubleshooting Flow

```text
Application / Jenkins
        |
        v
Permission denied
        |
        v
Who is running the process?
        |
        v
id <user>
        |
        v
ls -l <file>
        |
        v
Owner / Group / Mode
        |
        v
Is user in required group?
        |
        v
getent group <group>
        |
        v
Is ACL present?
        |
        +---- yes ---> getfacl
        |
        v
Check parent directories
        |
        v
namei -l <path>
        |
        v
Apply least-privilege fix
        |
        v
Retest
        |
        v
Validate application
```

---

# 52. Common Production Mistakes

## Mistake 1 — chmod 777

Avoid:

```bash
chmod 777 file
```

It grants unnecessary access.

Prefer:

```bash
chmod 664 file
```

when group write is actually required.

---

## Mistake 2 — Using chmod when ownership is wrong

If the file belongs to the wrong group:

```text
-rw-rw-r-- root root
```

changing permissions may not solve the actual problem.

Investigate ownership first.

---

## Mistake 3 — Forgetting directory execute permission

A user may have read permission on a file but still receive:

```text
Permission denied
```

because a parent directory lacks `x`.

Use:

```bash
namei -l /path/to/file
```

---

## Mistake 4 — Ignoring ACL

If:

```text
ls -l
```

shows:

```text
-rw-r--r--+
```

inspect:

```bash
getfacl file
```

---

## Mistake 5 — Ignoring ACL mask

You may see:

```text
user:devopsuser:rwx
```

but effective permissions may be:

```text
#effective:r-x
```

because of:

```text
mask::r-x
```

---

# 53. Best Practices

1. Follow least privilege.
2. Prefer groups for shared access.
3. Use Setgid for shared deployment directories.
4. Use ACL only when traditional permissions are insufficient.
5. Audit unexpected ACLs.
6. Avoid `chmod 777`.
7. Avoid unnecessary Setuid binaries.
8. Keep deployment artifacts owned by the correct service/deployment account.
9. Validate permissions after changes.
10. Document production permission changes.
11. Never store passwords or private keys in the repository.
12. Investigate before changing permissions.

---

# 54. Interview Questions

## Q1. What is chmod?

`chmod` changes Linux file or directory permissions.

Example:

```bash
chmod 664 application.jar
```

---

## Q2. What is chown?

`chown` changes file ownership.

Example:

```bash
chown deployuser:deploy application.jar
```

---

## Q3. What is Setgid on a directory?

Setgid causes newly created files and directories to inherit the parent directory's group.

It is commonly used for shared deployment directories.

---

## Q4. What is Setuid?

Setuid allows an executable to run with the effective UID of the file owner.

It is security-sensitive because the owner may be root.

---

## Q5. What is ACL?

ACL provides more granular permissions than standard owner/group/other permissions.

Example:

```bash
setfacl -m u:devopsuser:rwx deployment/
```

---

## Q6. What is an ACL mask?

The ACL mask defines the maximum effective permissions for named users and groups.

Example:

```text
user:devopsuser:rwx
mask::r-x
```

Effective:

```text
r-x
```

---

## Q7. What is a default ACL?

A default ACL on a directory defines permissions inherited by newly created files and directories.

---

## Q8. What does `+` mean in `ls -l`?

Example:

```text
-rw-r--r--+
```

The `+` indicates extended ACL information exists.

Use:

```bash
getfacl file
```

---

## Q9. How do you troubleshoot Permission denied?

I first identify the process user, then inspect ownership and permissions, verify group membership, check parent directory traversal permissions, inspect ACLs if present, apply the minimum required permission and validate the operation.

---

## Q10. Why not use chmod 777?

Because it grants read/write/execute permissions to everyone and violates least privilege.

I identify the actual required user/group access and grant only that permission.

---

## Q11. Why can a user read a file but not create another file in the directory?

File read permission and directory write permission are different.

To create a file, the user generally needs write + execute permission on the parent directory.

---

## Q12. What is the difference between file and directory `x`?

For a file, `x` means execute.

For a directory, `x` means traverse/access.

---

# 55. Real-Time DevOps Example

Suppose Jenkins runs as:

```text
jenkins
```

and deploys artifacts into:

```text
/opt/app/releases
```

A good shared deployment design could be:

```text
/opt/app/releases
owner → appadmin
group → deploy
mode  → 2775
```

Deployment users:

```text
jenkins
deployuser
devopsuser
```

belong to:

```text
deploy
```

Flow:

```text
Jenkins
   |
   | creates release.jar
   v
/opt/app/releases
   |
   | Setgid
   v
group = deploy
   |
   +------ deployuser
   |
   +------ devopsuser
```

If Jenkins gets:

```text
Permission denied
```

the engineer investigates:

```bash
ls -ld /opt/app/releases
ls -l /opt/app/releases/release.jar
id jenkins
getent group deploy
getfacl /opt/app/releases
namei -l /opt/app/releases/release.jar
```

This is a realistic enterprise troubleshooting approach.

---

# 56. Validation Checklist

Before completing this module:

```text
[✓] chmod
[✓] chown
[✓] File permissions
[✓] Directory permissions
[✓] umask
[✓] Setuid
[✓] Setgid
[✓] Shared deployment directory
[✓] ACL
[✓] ACL mask
[✓] Default ACL
[✓] ACL inheritance
[✓] ACL cleanup
[✓] Permission audit
[✓] Group membership validation
[✓] Permission denied RCA
[✓] Least-privilege remediation
[✓] Final deployment validation
```

---

# 57. Key Commands

```bash
ls -l
ls -ld
chmod
chown
chgrp
umask
id
getent group
stat
namei -l
getfacl
setfacl
getfattr
setuid
setgid
```

---

# 58. Final Enterprise Takeaway

Linux permissions are not just:

```text
chmod 755
```

A DevOps engineer must understand the complete access model:

```text
User
 |
 +--> Group membership
 |
 +--> File ownership
 |
 +--> File permissions
 |
 +--> Directory permissions
 |
 +--> Setuid / Setgid
 |
 +--> ACL
 |
 +--> ACL mask
 |
 +--> Default ACL
 |
 +--> Parent directory traversal
 |
 v
Actual effective access
```

The most important production habit is:

```text
Permission Denied
       |
       v
Investigate
       |
       v
Identify exact missing permission
       |
       v
Apply least-privilege fix
       |
       v
Validate
       |
       v
Document RCA
```

**Do not blindly use `chmod 777`.**

The goal is not simply to make the command work.

The goal is to make it work **securely, predictably, and with the minimum required access**.

---

# 59. Module Completion

**Module:** `04-permissions-and-acl`

**Status:** COMPLETE

**Practical focus:**

```text
Linux Permissions
        +
Enterprise Ownership
        +
Shared Deployment
        +
Setuid / Setgid
        +
ACL
        +
Permission Troubleshooting
        +
CI/CD Artifact Access
        +
Production RCA
```

Next module:

```text
05-process-management
```

Focus:

```text
ps
top
htop
pgrep
pkill
kill
signals
background/foreground jobs
process states
zombie processes
CPU/memory investigation
production process troubleshooting
```
