# Day 33: Resolve Git Merge Conflicts

| | |
|---|---|
| **Day** | 33 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A push was rejected. Fix a typo in a story file, resolve the resulting conflict and push.

**What you need to do:**
- As `max`, fix a typo in `story-index.txt` in `/home/max/story-blog`, resolve the conflict, push, verify in Gitea.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh max@ststor01
```

**🧠 Beginner Breakdown:**
- `ssh max@ststor01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Check the repository

```bash
cd /home/max/story-blog
git status
git log --oneline -5
```

**🧠 Beginner Breakdown:**
- `cd /home/max/story-blog` — Part of this step — see the step title above for what it's doing.
- `git status` — Shows what's staged, what's changed but unstaged, and what's untracked, right now — the first command to run any time you're not sure what state the repo is in.
- `git log --oneline -5` — Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command.

---

### Step 3: Check the current state

```bash
cat story-index.txt                     # find the typo
```

**🧠 Beginner Breakdown:**
- `cat story-index.txt` — Find the typo (as the inline note says).

---

### Step 4: Fix the typo

```bash
vi story-index.txt
git add story-index.txt
git commit -m "Fix typo in story-index.txt"
```

**🧠 Beginner Breakdown:**
- `vi story-index.txt` — Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)
- `git add story-index.txt` — Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged.
- `git commit -m "Fix typo in story-index.txt"` — Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it.

---

### Step 5: Push is rejected (remote has new commits). Rebase onto them

```bash
git push origin master                  # ! [rejected] ...
git pull --rebase origin master
```

**🧠 Beginner Breakdown:**
- `git push origin master` — Uploads your local commits on this branch to the `origin` remote's `master` branch.
- `git pull --rebase origin master` — Downloads the latest commits from `origin/master` and replays your own unpushed commits on top of them (`--rebase`), instead of creating a merge commit.

---

### Step 6: Conflict in story-index.txt. Open it, remove the <<<<<<< ======= >>>>>>> markers,

```bash
#    keep the correct lines (both writers' stories + the typo fix)
vi story-index.txt
git add story-index.txt
git rebase --continue
```

**🧠 Beginner Breakdown:**
- `vi story-index.txt` — Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)
- `git add story-index.txt` — Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged.
- `git rebase --continue` — Tells Git you've resolved the current conflict, so it can carry on replaying the rest of the rebase's commits.

---

### Step 7: Push

```bash
git push origin master
```

**🧠 Beginner Breakdown:**
- `git push origin master` — Uploads your local commits on this branch to the `origin` remote's `master` branch.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh max@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /home/max/story-blog` | Part of this step — see the step title above for what it's doing. |
| `git status` | Shows what's staged, what's changed but unstaged, and what's untracked, right now — the first command to run any time you're not sure what state the repo is in. |
| `git log --oneline -5` | Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command. |
| `cat story-index.txt` | Find the typo (as the inline note says). |
| `vi story-index.txt` | Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.) |
| `git add story-index.txt` | Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged. |
| `git commit -m "Fix typo in story-index.txt"` | Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it. |
| `git push origin master` | Uploads your local commits on this branch to the `origin` remote's `master` branch. |
| `git pull --rebase origin master` | Downloads the latest commits from `origin/master` and replays your own unpushed commits on top of them (`--rebase`), instead of creating a merge commit. |
| `git rebase --continue` | Tells Git you've resolved the current conflict, so it can carry on replaying the rest of the rebase's commits. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- open Gitea, repo `story-blog`, open `story-index.txt`. The typo is fixed and both authors' lines are present. Screenshot it.

---

## 📸 Screenshot Verification

![Day 33 Verification](./screenshots/day33.png)

---

## 🔧 Troubleshooting Common Issues

- **Conflict markers left in the file**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Delete every `<<<<<<<`, `=======` and `>>>>>>>` line.

- **Stuck in the middle of a rebase**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `git status` shows the next step: `git add`, then:
    ```bash
    git rebase --continue
    ```

- **Push still rejected**
  - **Why it happens:** The remote branch has commits your local copy doesn't, so Git refuses to overwrite them blindly.
  - **How to fix:** Run again, then push:
    ```bash
    git pull --rebase origin master
    ```

---

## 💡 Additional Tips

- run `git status` any time to see which step you are in.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 32](../DAY32/task-32-git-rebase.md)  |  [🏠 Home](../README.md)  |  [Day 34 ➡️](../DAY34/task-34-git-hook.md)
