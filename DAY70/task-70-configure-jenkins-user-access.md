# Day 70: Configure Jenkins User Access

| | |
|---|---|
| **Day** | 70 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A new Jenkins user must be created and limited with matrix authorization.

**What you need to do:**
- Create user `<USER>`, install Matrix Authorization Strategy, give the user the permissions in the task, keep admin with full access.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Manage Jenkins > Users > Create User

**Manage Jenkins > Users > Create User**: username, password, full name. Create.

---

### Step 2: Manage Jenkins > Plugins

**Manage Jenkins > Plugins** > install **Matrix Authorization Strategy**. Restart when done.

---

### Step 3: Manage Jenkins > Security > Authorization

**Manage Jenkins > Security > Authorization** > select **Project-based Matrix Authorization Strategy**.

---

### Step 4: In the matrix

   - **admin**: tick every box (Administer / all).
   - **`<USER>`**: tick **Overall > Read** and the other permissions the task lists (e.g. Job > Read).
   - **Authenticated Users**: leave blank unless the task says otherwise.

---

### Step 5: Save

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| _(no shell commands in this task — see the Step-by-Step Solution above)_ | |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- log out, log in as `<USER>`: you can see Jenkins but only do what you were allowed to. Log back in as admin.

---

## 📸 Screenshot Verification

![Day 70 Verification](./screenshots/day70.png)

---

## 🔧 Troubleshooting Common Issues

- **Locked out after enabling matrix**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Give admin all permissions before saving.

- **The user cannot log in**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Create the user under Manage Jenkins, then Users.

- **Wrong permissions**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Tick only what the task lists.

---

## 💡 Additional Tips

- if you forget to give admin full access, you lock yourself out. Add admin first, then save.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 69](../DAY69/task-69-install-jenkins-plugins.md)  |  [🏠 Home](../README.md)  |  [Day 71 ➡️](../DAY71/task-71-configure-jenkins-job-for-package-installation.md)
