# Day 34: Git Hook

| | |
|---|---|
| **Day** | 34 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Every push to master must automatically create a dated release tag, using a Git hook.

**What you need to do:**
- Merge `feature` into `master` in `/usr/src/kodekloudrepos/<REPO>`.
- Create a `post-update` hook in `/opt/<REPO>.git` that tags `release-YYYY-MM-DD`.
- Test.
- Push. Use natasha.
- Don't change permissions.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<REPO>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh natasha@ststor01
```

**🧠 Beginner Breakdown:**
- `ssh natasha@ststor01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Merge

```bash
cd /usr/src/kodekloudrepos/<REPO>
git checkout master
git merge feature
```

**🧠 Beginner Breakdown:**
- `cd /usr/src/kodekloudrepos/<REPO>` — Part of this step — see the step title above for what it's doing.
- `git checkout master` — Switches your working directory onto the `master` branch.
- `git merge feature` — Combines the changes from `feature` into whichever branch you're currently on, creating a merge commit if the histories have diverged.

---

### Step 3: Create the hook in the BARE repo

```bash
vi /opt/<REPO>.git/hooks/post-update
```

**🧠 Beginner Breakdown:**
- `vi /opt/<REPO>.git/hooks/post-update` — Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

### Step 4: Run the commands

Hook content:

```bash
#!/bin/bash
# Create a release tag whenever master is pushed
for ref in "$@"; do
  if [ "$ref" = "refs/heads/master" ]; then
    TAG="release-$(date +%F)"
```

**🧠 Beginner Breakdown:**
- `for ref in "$@"; do` — Part of this step — see the step title above for what it's doing.
- `if [ "$ref" = "refs/heads/master" ]; then` — same idea as the line above, just for a different value.
- `TAG="release-$(date +%F)"` — same idea as the line above, just for a different value.

---

### Step 5: Check the repository

```bash
    git tag -f "$TAG" refs/heads/master
  fi
done
exit 0
```

**🧠 Beginner Breakdown:**
- `git tag -f "$TAG" refs/heads/master` — Creates (or moves, with `-f`) a tag called `"$TAG"` pointing at the current commit — a permanent, human-readable label for that exact point in history.
- `fi` — Part of this step — see the step title above for what it's doing.
- `done` — same idea as the line above, just for a different value.
- `exit 0` — same idea as the line above, just for a different value.

---

### Step 6: Set the file permissions

```bash
chmod +x /opt/<REPO>.git/hooks/post-update
```

**🧠 Beginner Breakdown:**
- `chmod +x /opt/<REPO>.git/hooks/post-update` — Sets permissions on `/opt/<REPO>.git/hooks/post-update` so that everyone gets execute permission added, on top of whatever they already had.

---

### Step 7: Push (this triggers the hook)

```bash
cd /usr/src/kodekloudrepos/<REPO>
git push origin master
```

**🧠 Beginner Breakdown:**
- `cd /usr/src/kodekloudrepos/<REPO>` — Part of this step — see the step title above for what it's doing.
- `git push origin master` — Uploads your local commits on this branch to the `origin` remote's `master` branch.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /usr/src/kodekloudrepos/<REPO>` | Part of this step — see the step title above for what it's doing. |
| `git checkout master` | Switches your working directory onto the `master` branch. |
| `git merge feature` | Combines the changes from `feature` into whichever branch you're currently on, creating a merge commit if the histories have diverged. |
| `vi /opt/<REPO>.git/hooks/post-update` | Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.) |
| `for ref in "$@"; do` | Part of this step — see the step title above for what it's doing. |
| `if [ "$ref" = "refs/heads/master" ]; then` | Part of this step — see the step title above for what it's doing. |
| `TAG="release-$(date +%F)"` | Part of this step — see the step title above for what it's doing. |
| `git tag -f "$TAG" refs/heads/master` | Creates (or moves, with `-f`) a tag called `"$TAG"` pointing at the current commit — a permanent, human-readable label for that exact point in history. |
| `fi` | Part of this step — see the step title above for what it's doing. |
| `done` | Part of this step — see the step title above for what it's doing. |
| `exit 0` | Part of this step — see the step title above for what it's doing. |
| `chmod +x /opt/<REPO>.git/hooks/post-update` | Sets permissions on `/opt/<REPO>.git/hooks/post-update` so that everyone gets execute permission added, on top of whatever they already had. |
| `git push origin master` | Uploads your local commits on this branch to the `origin` remote's `master` branch. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git --git-dir=/opt/<REPO>.git tag      # release-<today's date>
git fetch --tags && git tag
```

**Expected Output:**

- Release-<today's date>.

---

## 📸 Screenshot Verification

![Day 34 Verification](./screenshots/day34.png)

---

## 🔧 Troubleshooting Common Issues

- **The tag is not created**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The hook must be named exactly `post-update` and be executable ():
    ```bash
    chmod +x
    ```

- **Nothing happened on merge**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The hook only fires on to the bare repo:
    ```bash
    git push
    ```

- **Wrong tag name**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use the exact format from the task: `release-YYYY-MM-DD`.

---

## 💡 Additional Tips

- the hook only fires on a push to the bare repo, not on a local merge. If the tag name has a required format, follow the task exactly.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 33](../DAY33/task-33-resolve-git-merge-conflicts.md)  |  [🏠 Home](../README.md)  |  [Day 35 ➡️](../DAY35/task-35-install-docker-packages-and-start-docker-service.md)
