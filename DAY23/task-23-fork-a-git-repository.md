# Day 23: Fork a Git Repository

| | |
|---|---|
| **Day** | 23 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A developer wants to work on a personal copy of someone else's project, so the repository must be forked in Gitea.

**What you need to do:**
- Log in to Gitea as `<USER>` and fork `<OWNER>/<REPO>`.

> 💡 **Lab Tip:** Open the **Gitea UI** button on the lab's top bar first. Every user's username and password is under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<OWNER>` `<REPO>` `<USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Click the Gitea UI button in the lab's top bar

---

### Step 2: Sign in with the username and password from the task

---

### Step 3: Search or open `<OWNER>/<REPO>` (e.g. `sarah/story-blog`)

---

### Step 4: Click Fork (top right)

---

### Step 5: Owner = your user (e.g. `jon`), keep the repo name, click Fork Repository

---

### Step 6: Confirm the URL is now `<USER>/<REPO>` and it shows "forked from <OWNER>/<REPO>"

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| _(no shell commands in this task — see the Step-by-Step Solution above)_ | |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- 📸 Screenshot: the forked repo page.

---

## 📸 Screenshot Verification

![Day 23 Verification](./screenshots/day23.png)

---

## 🔧 Troubleshooting Common Issues

- **No Fork button**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** You are logged in as the wrong user or on the wrong repo.

- **The fork has the wrong owner**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Choose the correct owner in the fork dialog.

- **Cannot find the repo**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Search `<OWNER>/<REPO>` under Explore, then Repositories.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 22](../DAY22/task-22-clone-git-repository-on-storage-server.md)  |  [🏠 Home](../README.md)  |  [Day 24 ➡️](../DAY24/task-24-git-create-branches.md)
