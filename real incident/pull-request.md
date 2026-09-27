# 🔀 VELGURU Tech – Git Enterprise Workflow & First Pull Request

This section documents the complete Git enterprise workflow implemented in the VELGURU Tech project, from creating the `develop` branch to creating, reviewing, merging, and deleting the first Pull Request.

This was the first real Pull Request workflow implemented for the project.

---

# 1. Why We Use an Enterprise Git Workflow

The VELGURU Tech project follows an enterprise-style Git workflow instead of allowing developers to directly push application changes into the production branch.

The objective is to provide:

* Controlled code changes
* Feature-based development
* Pull Request based code review
* CI validation
* Stable production code
* Traceable commits
* Safe releases
* Easy rollback
* Team collaboration

---

# 2. Branching Strategy

The project uses the following branch structure:

```text
                         ┌───────────────┐
                         │     main      │
                         │  Production   │
                         └───────▲───────┘
                                 │
                          Release / PR
                                 │
                         ┌───────┴───────┐
                         │    develop    │
                         │  Integration  │
                         └───────▲───────┘
                                 │
                     ┌───────────┼───────────┐
                     │           │           │
                     ▼           ▼           ▼
                feature/*    bugfix/*    hotfix/*
```

### Branch responsibilities

| Branch      | Purpose                         |
| ----------- | ------------------------------- |
| `main`      | Production-ready code           |
| `develop`   | Integration branch              |
| `feature/*` | New functionality/documentation |
| `bugfix/*`  | Development/testing fixes       |
| `hotfix/*`  | Urgent production fixes         |
| `release/*` | Release preparation             |

---

# 3. Starting Point

The application was already completed and containerized before beginning the enterprise Git workflow.

Application:

```text
Angular Frontend
       ↓
Spring Boot Backend
       ↓
PostgreSQL
```

Docker environment:

```text
Docker Compose
       │
       ├── Angular / Nginx
       │
       ├── Spring Boot
       │
       └── PostgreSQL
```

The complete Docker Compose application was successfully tested, including appointment booking.

---

# 4. Existing Git History

Important commits before starting the Pull Request workflow:

```text
f35f9cb
Initial VELGURU Tech application

4316798
Remove build artifacts and add gitignore

932ced2
Create README.md

15dc4c6
Merge branch 'main'

e471fad
feat: containerize application with Docker Compose

f563c50
Update readme.md
```

### Docker milestone

```text
e471fad
feat: containerize application with Docker Compose
```

This commit represents the Docker/Compose milestone.

---

# 5. Create the Develop Branch

The first step in establishing the enterprise Git workflow was creating the `develop` branch from `main`.

Commands:

```bash
git checkout main
git pull origin main
git checkout -b develop
git push -u origin develop
```

Verify:

```bash
git branch -a
```

Expected:

```text
backup-before-cleanup
develop
main
remotes/origin/develop
remotes/origin/main
```

### Flow

```text
main
  │
  │ create integration branch
  ▼
develop
```

The `develop` branch becomes the integration branch for new development.

---

# 6. Why Develop Is Important

Instead of developers directly changing production code:

```text
Developer
    │
    └──────────────→ main
```

we use:

```text
Developer
    │
    ▼
feature branch
    │
    ▼
Pull Request
    │
    ▼
develop
    │
    ▼
release
    │
    ▼
main
```

This provides better control over production changes.

---

# 7. Create the First Feature Branch

For the first Pull Request, a documentation feature was created.

Branch name:

```text
feature/devops-documentation
```

Command:

```bash
git checkout -b feature/devops-documentation
```

Verify:

```bash
git branch
```

Result:

```text
backup-before-cleanup
develop
* feature/devops-documentation
main
```

The `*` indicates the current branch.

---

# 8. Documentation Created

The new documentation file was:

```text
docs/DEVOPS-WORKFLOW.md
```

The document contains:

* Git branching strategy
* Feature branches
* Bugfix branches
* Hotfix branches
* Release branches
* Pull Request workflow
* Code review
* CI pipeline
* CD pipeline
* Kubernetes workflow
* AWS architecture
* Azure architecture
* DevSecOps
* Security scanning
* Monitoring
* Logging
* Rollback
* Commit conventions
* Developer rules

---

# 9. Check the New File

The new file was initially untracked.

Command:

```bash
git status
```

Output:

```text
On branch feature/devops-documentation

Untracked files:
        docs/

nothing added to commit but untracked files present
```

This means Git detected the new documentation but it had not yet been added to the staging area.

---

# 10. Review the Documentation

The file was reviewed using:

```bash
cat docs/DEVOPS-WORKFLOW.md
```

A Git diff was also attempted:

```bash
git diff --no-index /dev/null docs/DEVOPS-WORKFLOW.md
```

The diff output was very large, so the terminal process was stopped.

This did not damage the file.

---

# 11. Stage the Documentation

The file was added to Git staging:

```bash
git add docs/DEVOPS-WORKFLOW.md
```

Then:

```bash
git status
```

Result:

```text
Changes to be committed:

        new file: docs/DEVOPS-WORKFLOW.md
```

This confirmed that the correct file was staged.

---

# 12. Create the Commit

Commit command:

```bash
git commit -m "docs: add enterprise DevOps workflow"
```

Important commit:

```text
7be845d
```

Commit message:

```text
docs: add enterprise DevOps workflow
```

Git reported:

```text
1 file changed, 767 insertions(+)
create mode 100644 docs/DEVOPS-WORKFLOW.md
```

### Commit flow

```text
Working Directory
       ↓
git add
       ↓
Staging Area
       ↓
git commit
       ↓
7be845d
```

---

# 13. Verify the Working Tree

After committing:

```bash
git status
```

Result:

```text
On branch feature/devops-documentation
nothing to commit, working tree clean
```

This confirmed that the feature branch had no uncommitted changes.

---

# 14. Push Feature Branch to GitHub

The feature branch was pushed to GitHub:

```bash
git push -u origin feature/devops-documentation
```

GitHub created the remote branch:

```text
feature/devops-documentation
```

The branch now existed both locally and remotely.

### Flow

```text
Local Repository
       │
       │ git push
       ▼
GitHub
       │
       ▼
feature/devops-documentation
```

---

# 15. Create the Pull Request

The Pull Request was created with:

```text
Base branch:
develop

Compare branch:
feature/devops-documentation
```

Therefore:

```text
feature/devops-documentation
             │
             │ Pull Request
             ▼
          develop
```

### Pull Request purpose

The PR allowed the documentation change to be reviewed before becoming part of the integration branch.

---

# 16. Pull Request Information

PR title:

```text
docs: add enterprise DevOps workflow
```

The PR description explained:

* What changed
* Why it changed
* Testing performed
* Documentation included
* Target branch

---

# 17. GitHub Reported No Conflicts

GitHub displayed:

```text
No conflicts with base branch

Merging can be performed automatically.
```

This means GitHub determined that the feature branch could be merged into `develop` without a merge conflict.

Important:

```text
No conflicts
        ≠
Automatically merge without review
```

The purpose of the PR process is still to perform review and validation.

---

# 18. Files Changed / Code Review

The Pull Request was reviewed through the:

```text
Files changed
```

tab.

The primary changed file was:

```text
docs/DEVOPS-WORKFLOW.md
```

The review verified that the documentation contained the planned enterprise workflow.

---

# 19. Pull Request Merge

The Pull Request was successfully merged.

GitHub displayed:

```text
Pull request successfully merged and closed
```

This completed the first PR workflow.

### Final PR flow

```text
feature/devops-documentation
              │
              ▼
       Pull Request
              │
              ▼
        Code Review
              │
              ▼
       No conflicts
              │
              ▼
           MERGED
              │
              ▼
           develop
```

---

# 20. Synchronize Local Develop

After the PR was merged, the local repository was switched back to `develop`.

Commands:

```bash
git checkout develop
git pull origin develop
git status
```

Result:

```text
Already on 'develop'
Your branch is up to date with 'origin/develop'.

Already up to date.

nothing to commit, working tree clean
```

This confirmed that local `develop` was synchronized with GitHub.

---

# 21. Delete the Local Feature Branch

After the Pull Request was merged, the local feature branch was no longer required.

Command:

```bash
git branch -d feature/devops-documentation
```

Git deleted:

```text
feature/devops-documentation
```

The important feature commit was:

```text
7be845d
```

Remaining local branches:

```text
backup-before-cleanup
* develop
main
```

---

# 22. Delete the Remote Feature Branch

Because the PR was already merged, the remote feature branch was also deleted.

Command:

```bash
git push origin --delete feature/devops-documentation
```

GitHub confirmed:

```text
[deleted] feature/devops-documentation
```

This is normal enterprise branch cleanup.

---

# 23. Final Git State

After completing the first Pull Request:

```text
                    GitHub
                       │
          ┌────────────┴────────────┐
          │                         │
        main                     develop
     Production                Integration
                                  │
                                  │
                           feature branch
                           merged + deleted
```

The feature branch is deleted because its work has already been integrated.

---

# 24. Complete First Pull Request Flow

The complete workflow implemented in this project was:

```text
                     main
                      │
                      ▼
                   develop
                      │
                      │
             Create feature branch
                      │
                      ▼
        feature/devops-documentation
                      │
                      ▼
                Documentation
                      │
                      ▼
                   git add
                      │
                      ▼
              git commit
                      │
                      ▼
                 7be845d
                      │
                      ▼
                git push
                      │
                      ▼
              GitHub Feature Branch
                      │
                      ▼
              Pull Request → develop
                      │
                      ▼
                 Code Review
                      │
                      ▼
              Conflict Validation
                      │
                      ▼
                    MERGE
                      │
                      ▼
                   develop
                      │
                      ▼
              Local git pull
                      │
                      ▼
            Delete local branch
                      │
                      ▼
            Delete remote branch
```

---

# 25. Enterprise Git Workflow Going Forward

From this point onward, new development should follow:

```text
develop
   │
   ├── feature/*
   │
   ├── bugfix/*
   │
   └── hotfix/*
          │
          ▼
      Pull Request
          │
          ▼
      Code Review
          │
          ▼
      CI Validation
          │
          ▼
      Merge → develop
```

For production:

```text
develop
   │
   ▼
release/*
   │
   ▼
Final Testing
   │
   ▼
Pull Request
   │
   ▼
main
   │
   ▼
Production
```

---

# 26. Commit Convention

The project uses meaningful commit messages.

Examples:

```text
feat: add appointment validation
fix: resolve backend database connection
docs: update Docker documentation
test: add appointment service tests
refactor: improve appointment service
ci: add Jenkins CI pipeline
cd: add Kubernetes deployment pipeline
security: add Trivy image scanning
```

Avoid:

```text
update
changes
test
final
new
working
```

---

# 27. First PR – What I Learned

This first Pull Request demonstrated the complete lifecycle:

```text
1. Create branch
2. Make change
3. Review change
4. Stage change
5. Commit change
6. Push branch
7. Create Pull Request
8. Review Pull Request
9. Check conflicts
10. Merge Pull Request
11. Update develop
12. Delete feature branch
```

This is an important practical DevOps/Git workflow.

---

# 28. Interview Explanation

### Question

**How do you follow Git branching and Pull Request workflow in your project?**

### Answer

> "We use an enterprise-style branching strategy. `main` contains production-ready code and `develop` is our integration branch. For new work, I create a feature branch from `develop`. I make the required changes, test them locally, commit with a meaningful message and push the feature branch to GitHub. Then I create a Pull Request targeting `develop`. The changes go through code review and CI validation. Once the PR is approved and all checks pass, it is merged into `develop`. After successful integration, the feature branch is deleted."

### Short real-time example

> "For my first PR in the VELGURU project, I created `feature/devops-documentation` from `develop`, added the enterprise DevOps workflow documentation, committed it as `7be845d`, pushed it to GitHub, created a PR targeting `develop`, reviewed the changes, merged the PR and then deleted both the local and remote feature branch."

---

# 29. Git Commands Used

```bash
# Create develop
git checkout main
git pull origin main
git checkout -b develop
git push -u origin develop

# Create feature branch
git checkout -b feature/devops-documentation

# Check status
git status

# Stage
git add docs/DEVOPS-WORKFLOW.md

# Commit
git commit -m "docs: add enterprise DevOps workflow"

# Push
git push -u origin feature/devops-documentation

# Switch to develop
git checkout develop

# Synchronize
git pull origin develop

# Delete local feature branch
git branch -d feature/devops-documentation

# Delete remote feature branch
git push origin --delete feature/devops-documentation
```

---

# 30. Git Troubleshooting Experienced

During the workflow, the following situations were encountered:

### Stopped large diff output

```text
[1]+ Stopped git diff --no-index /dev/null docs/DEVOPS-WORKFLOW.md
```

This happened because the diff output was very large.

The file itself was not damaged.

### Branch deletion warning

Git displayed:

```text
warning: deleting branch 'feature/devops-documentation'
that has been merged to
'refs/remotes/origin/feature/devops-documentation',
but not yet merged to HEAD
```

The branch was still deleted successfully.

The important validation was that GitHub had already confirmed the Pull Request was successfully merged.

---

# 31. Project Git Milestone

The VELGURU Tech project has now completed:

```text
Application
    ↓
Docker
    ↓
Docker Compose
    ↓
Git Branching
    ↓
Develop Branch
    ↓
Feature Branch
    ↓
First Pull Request
    ↓
Code Review
    ↓
PR Merge
    ↓
Branch Cleanup
```

---

# 32. Next Phase – CI Pipeline

The next enterprise phase is Continuous Integration.

The planned CI workflow is:

```text
                    GitHub
                       │
                       ▼
                   Jenkins
                       │
                       ▼
                   Checkout
                       │
                       ▼
                 Maven Build
                       │
                       ▼
                  Unit Tests
                       │
                       ▼
                  SonarQube
                       │
                       ▼
                 Quality Gate
                       │
                       ▼
                 Docker Build
                       │
                       ▼
                 Trivy Scan
                       │
                       ▼
              Container Registry
                  │          │
                  ▼          ▼
              Docker Hub   Amazon ECR
```

The CI pipeline will be implemented through another feature branch and Pull Request.

Planned branch:

```text
feature/ci-pipeline
```

---

# 33. Complete VELGURU Tech DevOps Journey

```text
                 VELGURU Tech
                      │
                      ▼
              Application Build
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
       Angular                Spring Boot
                                  │
                                  ▼
                              PostgreSQL
                                  │
                                  ▼
                              Docker
                                  │
                                  ▼
                         Docker Compose
                                  │
                                  ▼
                         Git Enterprise
                                  │
                                  ▼
                           Pull Request
                                  │
                                  ▼
                           Code Review
                                  │
                                  ▼
                              CI/CD
                                  │
                 ┌────────────────┴────────────────┐
                 ▼                                 ▼
                AWS                              Azure
                 │                                 │
                ECR                               ACR
                 │                                 │
                EKS                               AKS
                 │                                 │
                RDS                        Azure PostgreSQL
                 │                                 │
                 └────────────────┬────────────────┘
                                  ▼
                             Monitoring
                                  │
                                  ▼
                             Troubleshooting
                                  │
                                  ▼
                               Rollback
```

---

# 34. VELGURU Tech

**AWS DevOps • Azure DevOps • Cloud • Linux • DevSecOps**

**Learn • Practice • Troubleshoot • Build • Deploy**

This repository is being developed as a hands-on enterprise-style DevOps learning project.
