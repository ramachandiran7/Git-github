# Day 76: Jenkins Project Security

| | |
|---|---|
| **Day** | 76 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

Fine-grained, per-job permissions must be given to two users on a Jenkins job.

**What you need to do:**
- For job `Packages`, give users `sam` and `rohan` specific permissions with inheritance.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

---

## ✅ Step-by-Step Solution

### Step 1: Make sure the users exist (Manage Jenkins > Users) and the Matrix Authorization…

Make sure the users exist (**Manage Jenkins > Users**) and the **Matrix Authorization Strategy** plugin is installed.

---

### Step 2: Manage Jenkins > Security > Authorization

**Manage Jenkins > Security > Authorization** > **Project-based Matrix Authorization Strategy**.

   - admin: all permissions. `sam`, `rohan`: **Overall > Read**. Save.

---

### Step 3: Open job Packages > Configure > tick Enable project-based security

---

### Step 4: Inheritance Strategy

**Inheritance Strategy**: **Inherit permissions from parent ACL**.

---

### Step 5: Add users and tick permissions

| User | Permissions |
|---|---|
| sam | Job: Build, Configure, Read |
| rohan | Job: Build, Cancel, Configure, Read, Update; SCM: Tag |

---

### Step 6: Save

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| _(no shell commands in this task — see the Step-by-Step Solution above)_ | |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- log in as `sam` and `rohan` separately and confirm the buttons match.

---

## 📸 Screenshot Verification

![Day 76 Verification](./screenshots/day76.png)

---

## 🔧 Troubleshooting Common Issues

- **The user cannot see the job**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** They need **Overall > Read** and **Job > Read**.

- **Permissions are not applied**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Enable **project-based security** on the job.

- **Locked out**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Keep admin with full rights.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 75](../DAY75/task-75-jenkins-slave-nodes.md)  |  [🏠 Home](../README.md)  |  [Day 77 ➡️](../DAY77/task-77-jenkins-deploy-pipeline.md)
