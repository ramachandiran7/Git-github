# Day 27: Git Revert Some Changes

| | |
|---|---|
| **Day** | 27 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

The latest commit introduced an unwanted change and must be undone while keeping the history.

**What you need to do:**
- Revert HEAD in `/usr/src/kodekloudrepos/<REPO>`, with the revert commit message `<MESSAGE>` (e.g. `revert games`).

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<MESSAGE>` `<REPO>`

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
git log --oneline                       # note the current HEAD
```

**🧠 Beginner Breakdown:**
- `cd /usr/src/kodekloudrepos/<REPO>` — Part of this step — see the step title above for what it's doing.
- `git log --oneline` — Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command.

---

### Step 3: Apply the Git operation

```bash
git revert --no-commit HEAD             # stage the undo, don't commit yet
```

**🧠 Beginner Breakdown:**
- `git revert --no-commit HEAD` — Works out what would undo the most recent commit and stages that undo, but — because of `--no-commit` — stops short of actually committing it, so you can write your own commit message first.

---

### Step 4: Commit the change

```bash
git commit -m "<MESSAGE>"               # exact text from the task
```

**🧠 Beginner Breakdown:**
- `git commit -m "<MESSAGE>"` — Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /usr/src/kodekloudrepos/<REPO>` | Part of this step — see the step title above for what it's doing. |
| `git log --oneline` | Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command. |
| `git revert --no-commit HEAD` | Works out what would undo the most recent commit and stages that undo, but — because of `--no-commit` — stops short of actually committing it, so you can write your own commit message first. |
| `git commit -m "<MESSAGE>"` | Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline                       # new top commit "<MESSAGE>"
git show --stat HEAD
```

**Expected Output:**

- New top commit "<MESSAGE>".

---

## 📸 Screenshot Verification

![Day 27 Verification](./screenshots/day27.png)

---

## 🔧 Troubleshooting Common Issues

- **An editor opens during revert**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use `git revert --no-commit HEAD`, then:
    ```bash
    git commit -m "<MESSAGE>"
    ```

- **Wrong revert message**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Before pushing, fix it with:
    ```bash
    git commit --amend -m "<MESSAGE>"
    ```

- **Revert reports a conflict**
  - **Why it happens:** Two changes touched the same thing and the tool can't automatically decide which one should win, so it stops and asks you.
  - **How to fix:** Resolve the files, `git add`, then:
    ```bash
    git revert --continue
    ```

---

## 💡 Additional Tips

- `revert` keeps history and adds a new commit, unlike `reset`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 26](../DAY26/task-26-git-manage-remotes.md)  |  [🏠 Home](../README.md)  |  [Day 28 ➡️](../DAY28/task-28-git-cherry-pick.md)
