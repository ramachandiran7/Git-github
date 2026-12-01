# Day 32: Git Rebase

| | |
|---|---|
| **Day** | 32 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A feature branch must be brought up to date with master using a rebase, so the history stays linear.

**What you need to do:**
- Rebase `feature` onto `master` (no merge commits) and push `feature`.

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

### Step 2: Go to the working folder

```bash
cd /usr/src/kodekloudrepos/<REPO>
```

**🧠 Beginner Breakdown:**
- `cd /usr/src/kodekloudrepos/<REPO>` — Part of this step — see the step title above for what it's doing.

---

### Step 3: Work with branches

```bash
git checkout master
git pull origin master                  # make sure master is current
git checkout feature
```

**🧠 Beginner Breakdown:**
- `git checkout master` — Switches your working directory onto the `master` branch.
- `git pull origin master` — Downloads the latest commits from `origin/master` and merges them into your current branch in one step.
- `git checkout feature` — Switches your working directory onto the `feature` branch.

---

### Step 4: Apply the Git operation

```bash
git rebase master
```

**🧠 Beginner Breakdown:**
- `git rebase master` — Replays every commit on your current branch on top of `master`'s latest commit, one at a time — the result is a straight line of history instead of a merge commit.

---

### Step 5: Push to the remote

```bash
git push origin feature --force         # history was rewritten
```

**🧠 Beginner Breakdown:**
- `git push origin feature --force` — Force-pushes: overwrites the remote branch's history with your local one, no questions asked. Needed after a rebase or hard reset rewrites history — but it's dangerous on a shared branch, since it can erase commits someone else pushed.

---

### If there are conflicts

### Step 6: Edit the conflicted file(s), then

```bash
git add <file>
git rebase --continue
```

**🧠 Beginner Breakdown:**
- `git add <file>` — Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged.
- `git rebase --continue` — Tells Git you've resolved the current conflict, so it can carry on replaying the rest of the rebase's commits.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /usr/src/kodekloudrepos/<REPO>` | Part of this step — see the step title above for what it's doing. |
| `git checkout master` | Switches your working directory onto the `master` branch. |
| `git pull origin master` | Downloads the latest commits from `origin/master` and merges them into your current branch in one step. |
| `git checkout feature` | Switches your working directory onto the `feature` branch. |
| `git rebase master` | Replays every commit on your current branch on top of `master`'s latest commit, one at a time — the result is a straight line of history instead of a merge commit. |
| `git push origin feature --force` | Force-pushes: overwrites the remote branch's history with your local one, no questions asked. Needed after a rebase or hard reset rewrites history — but it's dangerous on a shared branch, since it can erase commits someone else pushed. |
| `git add <file>` | Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged. |
| `git rebase --continue` | Tells Git you've resolved the current conflict, so it can carry on replaying the rest of the rebase's commits. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline --graph --all         # straight line, no merge commits
```

**Expected Output:**

- Straight line, no merge commits.

---

## 📸 Screenshot Verification

![Day 32 Verification](./screenshots/day32.png)

---

## 🔧 Troubleshooting Common Issues

- **Conflicts during rebase**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Fix the files, `git add`, then:
    ```bash
    git rebase --continue
    ```

- **Push rejected**
  - **Why it happens:** The remote branch has commits your local copy doesn't, so Git refuses to overwrite them blindly.
  - **How to fix:** Rebase rewrites history. Use:
    ```bash
    git push origin feature --force
    ```

- **Merge commits still present**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** You merged instead of rebasing. Redo with:
    ```bash
    git rebase master
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 31](../DAY31/task-31-git-stash.md)  |  [🏠 Home](../README.md)  |  [Day 33 ➡️](../DAY33/task-33-resolve-git-merge-conflicts.md)
