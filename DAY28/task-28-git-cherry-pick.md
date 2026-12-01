# Day 28: Git Cherry Pick

| | |
|---|---|
| **Day** | 28 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

Only one commit from the feature branch is wanted on master.

**What you need to do:**
- Apply only the commit "<COMMIT_MESSAGE>" from `feature` onto `master`.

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
git log feature --oneline               # find the hash of "<COMMIT_MESSAGE>"
```

**🧠 Beginner Breakdown:**
- `git log feature --oneline` — Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command.

---

### Step 4: Work with branches

```bash
git checkout master
```

**🧠 Beginner Breakdown:**
- `git checkout master` — Switches your working directory onto the `master` branch.

---

### Step 5: Apply the Git operation

```bash
git cherry-pick <HASH>
```

**🧠 Beginner Breakdown:**
- `git cherry-pick <HASH>` — Copies just the one commit `<HASH>` onto your current branch, without bringing along any of the commits around it.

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
| `git log feature --oneline` | Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command. |
| `git checkout master` | Switches your working directory onto the `master` branch. |
| `git cherry-pick <HASH>` | Copies just the one commit `<HASH>` onto your current branch, without bringing along any of the commits around it. |
| `git push origin master` | Uploads your local commits on this branch to the `origin` remote's `master` branch. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline -3                    # cherry-picked commit is on master
git status
```

**Expected Output:**

- Cherry-picked commit is on master.

---

## 📸 Screenshot Verification

![Day 28 Verification](./screenshots/day28.png)

---

## 🔧 Troubleshooting Common Issues

- **Cannot find the commit hash**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** and look for the message:
    ```bash
    git log feature --oneline
    ```

- **Cherry-pick conflict**
  - **Why it happens:** Two changes touched the same thing and the tool can't automatically decide which one should win, so it stops and asks you.
  - **How to fix:** Edit the file, `git add`, then:
    ```bash
    git cherry-pick --continue
    ```

- **Change is not on the remote**
  - **Why it happens:** The other end never answered in time — usually a stopped service or a blocked port, not just a slow network.
  - **How to fix:**
    ```bash
    git push origin master
    ```

---

## 💡 Additional Tips

- if there is a conflict: edit the file, `git add <file>`, `git cherry-pick --continue`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 27](../DAY27/task-27-git-revert-some-changes.md)  |  [🏠 Home](../README.md)  |  [Day 29 ➡️](../DAY29/task-29-manage-git-pull-requests.md)
