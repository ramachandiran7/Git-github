# Day 30: Git Hard Reset

| | |
|---|---|
| **Day** | 30 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

The repository history must be rolled back to an earlier commit and the remote updated to match.

**What you need to do:**
- Reset `/usr/src/kodekloudrepos/<REPO>` so only the initial commit and `<COMMIT_MESSAGE>` remain.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<COMMIT_MESSAGE>` `<HASH>` `<REPO>`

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

### Step 3: Check the repository

```bash
git log --oneline                       # find the hash of "<COMMIT_MESSAGE>"
```

**🧠 Beginner Breakdown:**
- `git log --oneline` — Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command.

---

### Step 4: Apply the Git operation

```bash
git reset --hard <HASH>
```

**🧠 Beginner Breakdown:**
- `git reset --hard <HASH>` — Moves the current branch pointer back to `<HASH>` and throws away every commit (and every uncommitted change) after it. There's no undo for the discarded changes, so this is one of Git's genuinely destructive commands.

---

### Step 5: Check the repository

```bash
git log --oneline                       # only the 2 wanted commits remain
```

**🧠 Beginner Breakdown:**
- `git log --oneline` — Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command.

---

### Step 6: Push to the remote

```bash
git push origin master --force
```

**🧠 Beginner Breakdown:**
- `git push origin master --force` — Force-pushes: overwrites the remote branch's history with your local one, no questions asked. Needed after a rebase or hard reset rewrites history — but it's dangerous on a shared branch, since it can erase commits someone else pushed.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /usr/src/kodekloudrepos/<REPO>` | Part of this step — see the step title above for what it's doing. |
| `git log --oneline` | Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command. |
| `git reset --hard <HASH>` | Moves the current branch pointer back to `<HASH>` and throws away every commit (and every uncommitted change) after it. There's no undo for the discarded changes, so this is one of Git's genuinely destructive commands. |
| `git push origin master --force` | Force-pushes: overwrites the remote branch's history with your local one, no questions asked. Needed after a rebase or hard reset rewrites history — but it's dangerous on a shared branch, since it can erase commits someone else pushed. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline
git status
git ls-remote origin                    # remote master == your <HASH>
```

**Expected Output:**

- Remote master == your <HASH>.

---

## 📸 Screenshot Verification

![Day 30 Verification](./screenshots/day30.png)

---

## 🔧 Troubleshooting Common Issues

- **Push rejected (non-fast-forward)**
  - **Why it happens:** The remote branch has commits your local copy doesn't, so Git refuses to overwrite them blindly.
  - **How to fix:** History was rewritten. Use:
    ```bash
    git push origin master --force
    ```

- **Wrong commits remain**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `git reflog` finds the old HEAD. Run again:
    ```bash
    git reset --hard <HASH>
    ```

- **`dubious ownership`**
  - **Why it happens:** Git added this check so it won't silently operate inside a folder owned by a different system user than the one running the command.
  - **How to fix:** Use `safe.directory`.

---

## 💡 Additional Tips

- `--hard` deletes later commits and working changes. Force-push rewrites remote history.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 29](../DAY29/task-29-manage-git-pull-requests.md)  |  [🏠 Home](../README.md)  |  [Day 31 ➡️](../DAY31/task-31-git-stash.md)
