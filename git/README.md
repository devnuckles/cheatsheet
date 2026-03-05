# 🚀 Enterprise Git Cheat Sheet – Full Rebase Workflow

> Designed for:
>
> - Large teams (20–200+ developers)
> - Open source (fork) and closed source projects
> - Rebase-first workflow
> - CI/CD integrated environments
> - Protected branch setups

---

## 1️⃣ Core Philosophy

**Why Rebase Strategy?**

- Linear commit history
- Cleaner PRs
- Easier debugging (`git bisect`)
- Avoid unnecessary merge commits
- Predictable and stable releases

---

## 2️⃣ Mental Model – How Rebase Works

### Before Rebase

```mermaid
gitGraph
   commit id: "A"
   commit id: "B"
   commit id: "C"
   branch feature
   checkout feature
   commit id: "D"
   commit id: "E"
```

### After `git rebase main`

```mermaid
gitGraph
   commit id: "A"
   commit id: "B"
   commit id: "C"
   branch feature
   checkout feature
   commit id: "D\'"
   commit id: "E\'"
```

**Explanation:**

- Commits `D` and `E` are replayed on top of `C`
- New commit hashes (`D'` and `E'`) are created
- History becomes linear, no merge bubbles

> ⚠ **Warning:** Rebase rewrites history → always use `--force-with-lease` after rebasing published branches.

---

## 3️⃣ Open Source Fork Workflow

### Remote Setup

```mermaid
graph LR
    A[upstream<br>Original Repo] -->|Fork| B[origin<br>Your Fork]
    B -->|Clone| C[Local Machine]
    C -->|git fetch upstream| A
```

```bash
git remote add upstream git@github.com:ORIGINAL_OWNER/REPO.git
git remote -v
```

### Feature Branch Workflow

```bash
git checkout -b feat/feature-name
git add .
git commit -m "feat: meaningful description"

git fetch upstream
git rebase upstream/main

git push --set-upstream origin feat/feature-name
```

### Updating an Existing PR

```bash
git fetch upstream
git rebase upstream/main
git push --force-with-lease
```

> **Note:** PR always compares against `upstream/main`, not your fork.

---

## 4️⃣ Closed Source Enterprise Workflow

### Branch Model

| Branch      | Purpose          |
| ----------- | ---------------- |
| `main`      | Production       |
| `develop`   | Integration      |
| `release/*` | Release prep     |
| `hotfix/*`  | Production fixes |
| `feat/*`    | Feature branches |

### Feature Workflow

```bash
git checkout develop
git pull origin develop

git checkout -b feat/payment-module
# Work & commit

git fetch origin
git rebase origin/develop

git push --set-upstream origin feat/payment-module
```

_Open PR → target: `develop`_

### Before Merging PR

```bash
git fetch origin
git rebase origin/develop
git push --force-with-lease
```

---

## 5️⃣ Large Team Rules (20–200 Developers)

### Branch Protection

- ❌ No direct push to `main` or `develop`
- ✅ Mandatory PR review
- ✅ CI must pass before merge
- ✅ Squash or rebase merge only

### Daily Sync Rule

```bash
git fetch origin
git rebase origin/develop
```

_Reduces conflicts in long-running branches._

---

## 6️⃣ Release Workflow

```bash
git checkout -b release/v1.4 develop
# Apply bug fixes only
```

### Merge Strategy

1. Merge `release` → `main`
2. Tag version
3. Merge `release` → `develop`

---

## 7️⃣ Hotfix Workflow

```bash
git checkout main
git checkout -b hotfix/payment-crash
# Apply fix
```

1. Merge into `main`
2. Tag version
3. Merge into `develop`

---

## 8️⃣ CI/CD Friendly Best Practices

- Keep PRs small (<400 lines)
- Use Feature flags for incomplete features
- Ensure atomic commits
- Rebase before pushing
- Write descriptive commit messages

---

## 9️⃣ Conflict Resolution

```bash
git status
# Fix conflicts manually
git add .
git rebase --continue
```

_Abort rebase if necessary:_

```bash
git rebase --abort
```

---

## 🔟 Advanced Commands

| Action                   | Command                         |
| ------------------------ | ------------------------------- |
| **Interactive Rebase**   | `git rebase -i origin/develop`  |
| **Amend Last Commit**    | `git commit --amend`            |
| **Recover Lost Commits** | `git reflog`                    |
| **Cherry-Pick Commit**   | `git cherry-pick <commit-hash>` |

### Reset Branch

**Soft reset** (keep staged changes)

```bash
git reset --soft HEAD~1
```

**Hard reset** (discard changes)

```bash
git reset --hard HEAD~1
```

---

## 11️⃣ When to Use Which Command

| Situation            | Command              | Why                 |
| -------------------- | -------------------- | ------------------- |
| Update branch safely | `git fetch`          | No auto merge       |
| Clean history        | `git rebase`         | Linear commits      |
| First push           | `--set-upstream`     | Set tracking branch |
| After rebase         | `--force-with-lease` | Safe force push     |
| Debug                | `git bisect`         | Find faulty commit  |
| Recover lost commit  | `git reflog`         | View history        |

---

## 12️⃣ Golden Rules for Enterprise Teams

1. One feature = one branch
2. Keep branches short-lived
3. Rebase daily
4. Never use `--force` (only `--force-with-lease`)
5. Protect production branches
6. CI must pass before merge
7. Clean commit messages (Conventional Commits)

---

## 13️⃣ Scaling Tips for Large Teams

- Enforce branch protections
- Require at least 2 reviewers per PR
- Use `CODEOWNERS` for critical paths
- Automate tests and linting
- Use semantic versioning
- Automate changelogs
- Avoid long-lived branches

---

### ✅ Final Thought

Rebase strategy scales extremely well when:

- Developers sync frequently
- Branches are short-lived
- CI/CD is mandatory
- Commit discipline is maintained

**Clean history → Faster debugging → Safer releases 🚀**
