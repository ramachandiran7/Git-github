# Day 31: Git Stash

| | |
|---|---|
| **Day** | 31 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A developer stashed some work in progress. Restore a specific stash, commit it and push.

**What you need to do:**
- Restore `stash@{<N>}` in `/usr/src/kodekloudrepos/<REPO>`, commit, push to `origin/master`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<N>` `<REPO>`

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

### Step 3: Apply the Git operation

```bash
git stash list                          # see all stashes
git stash apply stash@{<N>}             # e.g. stash@{1}
```

**🧠 Beginner Breakdown:**
- `git stash list` — Lists every shelved set of changes you've stashed away, each with an index like `stash@{0}`.
- `git stash apply stash@{<N>}` — Re-applies the shelved changes from `stash@{<N>}` onto your working directory, *without* removing it from the stash list, so it's still there if you need it again.

---

### Step 4: Check the repository

```bash
git status
```

**🧠 Beginner Breakdown:**
- `git status` — Shows what's staged, what's changed but unstaged, and what's untracked, right now — the first command to run any time you're not sure what state the repo is in.

---

### Step 5: Commit the change

```bash
git add .
git commit -m "Restore stashed changes"
```

**🧠 Beginner Breakdown:**
- `git add .` — Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged.
- `git commit -m "Restore stashed changes"` — Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it.

---

### Step 6: Push to the remote

```bash
git push origin master
```

**🧠 Beginner Breakdown:**
- `git push origin master` — Uploads your local commits on this branch to the `origin` remote's `master` branch.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /usr/src/kodekloudrepos/<REPO>` | Part of this step — see the step title above for what it's doing. |
| `git stash list` | Lists every shelved set of changes you've stashed away, each with an index like `stash@{0}`. |
| `git stash apply stash@{<N>}` | Re-applies the shelved changes from `stash@{<N>}` onto your working directory, *without* removing it from the stash list, so it's still there if you need it again. |
| `git status` | Shows what's staged, what's changed but unstaged, and what's untracked, right now — the first command to run any time you're not sure what state the repo is in. |
| `git add .` | Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged. |
| `git commit -m "Restore stashed changes"` | Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it. |
| `git push origin master` | Uploads your local commits on this branch to the `origin` remote's `master` branch. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline -2
git status
```

**Expected Output:**

- Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

![Day 31 Verification](./screenshots/day31.png)

---

## 🔧 Troubleshooting Common Issues

- **`stash@{N}` not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** and use the correct index:
    ```bash
    git stash list
    ```

- **Conflict on apply**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Resolve it, , then commit:
    ```bash
    git add
    ```

- **Change missing on the remote**
  - **Why it happens:** The other end never answered in time — usually a stopped service or a blocked port, not just a slow network.
  - **How to fix:** You must commit and also run:
    ```bash
    git push origin master
    ```

---

## 💡 Additional Tips

- `apply` keeps the stash in the list; `pop` removes it. Use the one the task implies, `apply` is the safe default.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 30](../DAY30/task-30-git-hard-reset.md)  |  [🏠 Home](../README.md)  |  [Day 32 ➡️](../DAY32/task-32-git-rebase.md)
