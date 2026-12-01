# Day 22: Clone Git Repository on Storage Server

| | |
|---|---|
| **Day** | 22 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

An existing bare repository must be cloned to a fixed location on the storage server.

**What you need to do:**
- As `natasha`, clone `/opt/<REPO>.git` into `/usr/src/kodekloudrepos/<REPO>` without changing permissions.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<REPO>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh natasha@ststor01                   # stay as natasha. Do NOT use root.
```

**🧠 Beginner Breakdown:**
- `ssh natasha@ststor01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Clone the repository

```bash
cd /usr/src/kodekloudrepos
git clone /opt/<REPO>.git /usr/src/kodekloudrepos/<REPO>
```

**🧠 Beginner Breakdown:**
- `cd /usr/src/kodekloudrepos` — Part of this step — see the step title above for what it's doing.
- `git clone /opt/<REPO>.git /usr/src/kodekloudrepos/<REPO>` — Downloads a full copy of the repository at `/opt/<REPO>.git` — including its *entire* commit history — into a new local folder named `/usr/src/kodekloudrepos/<REPO>`.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /usr/src/kodekloudrepos` | Part of this step — see the step title above for what it's doing. |
| `git clone /opt/<REPO>.git /usr/src/kodekloudrepos/<REPO>` | Downloads a full copy of the repository at `/opt/<REPO>.git` — including its *entire* commit history — into a new local folder named `/usr/src/kodekloudrepos/<REPO>`. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
cd /usr/src/kodekloudrepos/<REPO>
git status
git remote -v
ls -la
```

**Expected Output:**

- Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

![Day 22 Verification](./screenshots/day22.png)

---

## 🔧 Troubleshooting Common Issues

- **`dubious ownership`**
  - **Why it happens:** Git added this check so it won't silently operate inside a folder owned by a different system user than the one running the command.
  - **How to fix:**
    ```bash
    git config --global --add safe.directory '*'
    ```

- **`Permission denied`**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** Stay as natasha and do not change permissions.

- **`destination path already exists`**
  - **Why it happens:** This happens when the item was already created in an earlier attempt, so the command refuses to create a duplicate.
  - **How to fix:** The folder already has content. Check `ls -la` and clone into the exact path from the task.

---

## 💡 Additional Tips

- if you get "dubious ownership", use the `safe.directory` command at the top. Do not `chmod`/`chown` anything.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 21](../DAY21/task-21-set-up-git-repository-on-storage-server.md)  |  [🏠 Home](../README.md)  |  [Day 23 ➡️](../DAY23/task-23-fork-a-git-repository.md)
