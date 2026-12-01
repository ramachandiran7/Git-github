# Day 29: Manage Git Pull Requests

| | |
|---|---|
| **Day** | 29 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A story change on a feature branch must go through a pull request in Gitea, with a review and a merge.

**What you need to do:**
- A PR is needed for `<BRANCH>` into `master`. Assign `<REVIEWER>` as reviewer, review and merge via the UI.

> 💡 **Lab Tip:** Open the **Gitea UI** button on the lab's top bar first. Every user's username and password is under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<BRANCH>` `<NAME>` `<REVIEWER>`

---

## ✅ Step-by-Step Solution

### Step 1: Gitea UI > log in as the author (e.g. `max`)

---

### Step 2: Open the repo > Pull Requests > New Pull Request

---

### Step 3: Base = `master`, Compare = `<BRANCH>`

---

### Step 4: Title exactly as the task states, e.g. `Added story-<NAME>`

Title exactly as the task states, e.g. `Added story-<NAME>`. Click **Create Pull Request**.

---

### Step 5: On the PR page: Reviewers (right side) > select `<REVIEWER>` (e.g. `tom`)

---

### Step 6: Sign out

Sign out. Log in as the **reviewer** (e.g. `tom`).

---

### Step 7: Open the PR > Files Changed > Review > Approve > Submit

---

### Step 8: Click Merge Pull Request > confirm

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| _(no shell commands in this task — see the Step-by-Step Solution above)_ | |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- 📸 Screenshot: the merged PR page.

---

## 📸 Screenshot Verification

![Day 29 Verification](./screenshots/day29.png)

---

## 🔧 Troubleshooting Common Issues

- **Cannot pick a reviewer**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The reviewer needs access to the repo in Gitea.

- **The author cannot approve**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Log out and approve as the reviewer.

- **Wrong PR title**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Edit it with the exact text from the task.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 28](../DAY28/task-28-git-cherry-pick.md)  |  [🏠 Home](../README.md)  |  [Day 30 ➡️](../DAY30/task-30-git-hard-reset.md)
