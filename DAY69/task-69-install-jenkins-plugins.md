# Day 69: Install Jenkins Plugins

| | |
|---|---|
| **Day** | 69 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

Jenkins needs the Git and GitLab plugins installed.

**What you need to do:**
- Install the Git and GitLab plugins.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

---

## ✅ Step-by-Step Solution

### Step 1: Log in as admin

---

### Step 2: Manage Jenkins > Plugins > Available plugins

---

### Step 3: Search `Git`, tick Git

Search `Git`, tick **Git**. Search `GitLab`, tick **GitLab**.

---

### Step 4: Click Install, then tick Restart Jenkins when installation is complete and no jobs are…

Click **Install**, then tick **Restart Jenkins when installation is complete and no jobs are running**.

---

### Step 5: When Jenkins is back, log in again

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| _(no shell commands in this task — see the Step-by-Step Solution above)_ | |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- **Plugins > Installed plugins**, search `Git` and `GitLab`: both listed.

---

## 📸 Screenshot Verification

![Day 69 Verification](./screenshots/day69.png)

---

## 🔧 Troubleshooting Common Issues

- **Plugin not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Search under Available plugins. Refresh the plugin index if the list is empty.

- **The plugin shows pending restart**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Restart Jenkins from Manage Jenkins.

- **Install fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check the Jenkins server has internet access.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 68](../DAY68/task-68-set-up-jenkins-server.md)  |  [🏠 Home](../README.md)  |  [Day 70 ➡️](../DAY70/task-70-configure-jenkins-user-access.md)
