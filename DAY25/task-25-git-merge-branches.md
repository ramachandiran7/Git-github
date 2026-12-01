# Day 25: Git Merge Branches

| | |
|---|---|
| **Day** | 25 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

New work lives on a feature branch. Create it, add a file, merge it into master and push both.

**What you need to do:**
- In `/usr/src/kodekloudrepos/<REPO>` create branch `<BRANCH>` from master, add `/tmp/index.html`, commit, merge into master, push both branches to origin.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<BRANCH>` `<REPO>`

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
git checkout -b <BRANCH>               # create + switch
```

**🧠 Beginner Breakdown:**
- `git checkout master` — Switches your working directory onto the `master` branch.
- `git checkout -b <BRANCH>` — Creates a new branch called `<BRANCH>` *and* switches to it, in one step.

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

### Step 6: Work with branches

```bash
git checkout master
```

**🧠 Beginner Breakdown:**
- `git checkout master` — Switches your working directory onto the `master` branch.

---

### Step 7: Apply the Git operation

```bash
git merge <BRANCH>
```

**🧠 Beginner Breakdown:**
- `git merge <BRANCH>` — Combines the changes from `<BRANCH>` into whichever branch you're currently on, creating a merge commit if the histories have diverged.

---

### Step 8: Push to the remote

```bash
git push origin <BRANCH>
git push origin master
```

**🧠 Beginner Breakdown:**
- `git push origin <BRANCH>` — Uploads your local commits on this branch to the `origin` remote's `<BRANCH>` branch.
- `git push origin master` — Uploads your local commits on this branch to the `origin` remote's `master` branch.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `cd /usr/src/kodekloudrepos/<REPO>` | Part of this step — see the step title above for what it's doing. |
| `git checkout master` | Switches your working directory onto the `master` branch. |
| `git checkout -b <BRANCH>` | Creates a new branch called `<BRANCH>` *and* switches to it, in one step. |
| `cp /tmp/index.html .` | Copies a file from source to destination. |
| `git add index.html` | Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged. |
| `git commit -m "Add index.html"` | Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it. |
| `git merge <BRANCH>` | Combines the changes from `<BRANCH>` into whichever branch you're currently on, creating a merge commit if the histories have diverged. |
| `git push origin <BRANCH>` | Uploads your local commits on this branch to the `origin` remote's `<BRANCH>` branch. |
| `git push origin master` | Uploads your local commits on this branch to the `origin` remote's `master` branch. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline --graph --all
git status                              # "up to date with origin/master"
```

**Expected Output:**

- "up to date with origin/master".

---

## 📸 Screenshot Verification

![Day 25 Verification](./screenshots/day25.png)

---

## 🔧 Troubleshooting Common Issues

- **`Please tell me who you are`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Set `git config --global user.name` and:
    ```bash
    git config --global user.email
    ```

- **Push rejected**
  - **Why it happens:** The remote branch has commits your local copy doesn't, so Git refuses to overwrite them blindly.
  - **How to fix:** first, then push again:
    ```bash
    git pull origin <branch>
    ```

- **Master is not updated on the remote**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Push both: the branch and master.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 24](../DAY24/task-24-git-create-branches.md)  |  [🏠 Home](../README.md)  |  [Day 26 ➡️](../DAY26/task-26-git-manage-remotes.md)
