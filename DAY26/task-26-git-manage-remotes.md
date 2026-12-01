# Day 26: Git Manage Remotes

| | |
|---|---|
| **Day** | 26 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A second remote repository is needed. Add it, commit a file and push to it.

**What you need to do:**
- In `/usr/src/kodekloudrepos/<REPO>` add remote `<REMOTE_NAME>` pointing at `/opt/<NEW_REPO>.git`, commit `/tmp/index.html` on master, push master to the new remote.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<NEW_REPO>` `<REMOTE_NAME>` `<REPO>`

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
git remote add <REMOTE_NAME> /opt/<NEW_REPO>.git
git remote -v
```

**🧠 Beginner Breakdown:**
- `git remote add <REMOTE_NAME> /opt/<NEW_REPO>.git` — Registers `/opt/<NEW_REPO>.git` as another remote repository, under the short nickname `<REMOTE_NAME>`, so you can push/pull to it without typing the full path every time.
- `git remote -v` — Lists every remote this repo knows about, and the URL each one points to.

---

### Step 4: Copy the file

```bash
cp /tmp/index.html .
```

**🧠 Beginner Breakdown:**
- `cp /tmp/index.html .` — Copies a file from source to destination.

---

### Step 5: Commit the change

```bash
git add index.html
git commit -m "Add index.html"
```

**🧠 Beginner Breakdown:**
- `git add index.html` — Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged.
- `git commit -m "Add index.html"` — Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it.

---

### Step 6: Push to the remote

```bash
git push <REMOTE_NAME> master
```

**🧠 Beginner Breakdown:**
- `git push <REMOTE_NAME> master` — Uploads your local commits on this branch to the `<REMOTE_NAME>` remote's `master` branch.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /usr/src/kodekloudrepos/<REPO>` | Part of this step — see the step title above for what it's doing. |
| `git remote add <REMOTE_NAME> /opt/<NEW_REPO>.git` | Registers `/opt/<NEW_REPO>.git` as another remote repository, under the short nickname `<REMOTE_NAME>`, so you can push/pull to it without typing the full path every time. |
| `git remote -v` | Lists every remote this repo knows about, and the URL each one points to. |
| `cp /tmp/index.html .` | Copies a file from source to destination. |
| `git add index.html` | Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged. |
| `git commit -m "Add index.html"` | Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it. |
| `git push <REMOTE_NAME> master` | Uploads your local commits on this branch to the `<REMOTE_NAME>` remote's `master` branch. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git remote -v
git ls-remote <REMOTE_NAME>             # shows refs/heads/master with your commit
```

**Expected Output:**

- Shows refs/heads/master with your commit.

---

## 📸 Screenshot Verification

![Day 26 Verification](./screenshots/day26.png)

---

## 🔧 Troubleshooting Common Issues

- **`remote already exists`**
  - **Why it happens:** This happens when the item was already created in an earlier attempt, so the command refuses to create a duplicate.
  - **How to fix:**
    ```bash
    git remote set-url <REMOTE_NAME> /opt/<NEW_REPO>.git
    ```

- **Push fails with no such repository**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check the path with `ls -d /opt/*.git`.

- **`nothing to commit`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The file is already tracked or `cp` failed. Run:
    ```bash
    git status
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 25](../DAY25/task-25-git-merge-branches.md)  |  [🏠 Home](../README.md)  |  [Day 27 ➡️](../DAY27/task-27-git-revert-some-changes.md)
