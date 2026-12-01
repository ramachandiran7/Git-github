# Day 24: Git Create Branches

| | |
|---|---|
| **Day** | 24 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A new branch must be created from master for upcoming work, without changing any code.

**What you need to do:**
- In `/usr/src/kodekloudrepos/<REPO>` create branch `<NEW_BRANCH>` from `master`. No code changes.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<NEW_BRANCH>` `<REPO>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh natasha@ststor01
```

**🧠 Beginner Breakdown:**
- `ssh natasha@ststor01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Check the repository

```bash
cd /usr/src/kodekloudrepos/<REPO>
git status
```

**🧠 Beginner Breakdown:**
- `cd /usr/src/kodekloudrepos/<REPO>` — Part of this step — see the step title above for what it's doing.
- `git status` — Shows what's staged, what's changed but unstaged, and what's untracked, right now — the first command to run any time you're not sure what state the repo is in.

---

### Step 3: Work with branches

```bash
git checkout master
git branch <NEW_BRANCH>                # creates it WITHOUT switching
```

**🧠 Beginner Breakdown:**
- `git checkout master` — Switches your working directory onto the `master` branch.
- `git branch <NEW_BRANCH>` — Creates a new branch called `<NEW_BRANCH>` pointing at the current commit, *without* switching to it — you keep working on whatever branch you were already on.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /usr/src/kodekloudrepos/<REPO>` | Part of this step — see the step title above for what it's doing. |
| `git status` | Shows what's staged, what's changed but unstaged, and what's untracked, right now — the first command to run any time you're not sure what state the repo is in. |
| `git checkout master` | Switches your working directory onto the `master` branch. |
| `git branch <NEW_BRANCH>` | Creates a new branch called `<NEW_BRANCH>` pointing at the current commit, *without* switching to it — you keep working on whatever branch you were already on. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git branch -a
git log --oneline -1 master
git log --oneline -1 <NEW_BRANCH>      # same commit hash as master
```

**Expected Output:**

- Same commit hash as master.

---

## 📸 Screenshot Verification

![Day 24 Verification](./screenshots/day24.png)

---

## 🔧 Troubleshooting Common Issues

- **`branch already exists`**
  - **Why it happens:** This happens when the item was already created in an earlier attempt, so the command refuses to create a duplicate.
  - **How to fix:** It exists already. to confirm:
    ```bash
    git branch -a
    ```

- **The new branch does not match master**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** It was created from another branch. Run `git checkout master` first, then:
    ```bash
    git branch <NEW_BRANCH>
    ```

- **`dubious ownership`**
  - **Why it happens:** Git added this check so it won't silently operate inside a folder owned by a different system user than the one running the command.
  - **How to fix:** Use the `safe.directory` command from the top of this phase.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 23](../DAY23/task-23-fork-a-git-repository.md)  |  [🏠 Home](../README.md)  |  [Day 25 ➡️](../DAY25/task-25-git-merge-branches.md)
