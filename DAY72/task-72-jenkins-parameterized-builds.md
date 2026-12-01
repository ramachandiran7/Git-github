# Day 72: Jenkins Parameterized Builds

| | |
|---|---|
| **Day** | 72 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A parameterized Jenkins job must accept a string and a choice value and print them.

**What you need to do:**
- Job `parameterized-job`: string `Stage` (default `Build`), choice `env` (`Development`, `Staging`, `Production`), echo both, build once with `env=Staging`.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

---

## ✅ Step-by-Step Solution

### Step 1: New Item

**New Item** > `parameterized-job` > Freestyle > OK.

---

### Step 2: This project is parameterized

   - **String Parameter**: Name `Stage`, Default `Build`.
   - **Choice Parameter**: Name `env`, Choices (one per line): `Development`, `Staging`, `Production`.

---

### Step 3: Build Steps > Execute shell

```bash
echo "Stage is: $Stage"
echo "Environment is: $env"
```

**🧠 Beginner Breakdown:**
- `echo "Stage is: $Stage"` — Part of this step — see the step title above for what it's doing.
- `echo "Environment is: $env"` — same idea as the line above, just for a different value.

---

### Step 4: Save > Build with Parameters > `env=Staging` > Build

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `echo "Stage is: $Stage"` | Part of this step — see the step title above for what it's doing. |
| `echo "Environment is: $env"` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- Console Output shows both values.

---

## 📸 Screenshot Verification

![Day 72 Verification](./screenshots/day72.png)

---

## 🔧 Troubleshooting Common Issues

- **Build with Parameters is missing**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Tick **This project is parameterized**.

- **Values are empty in the console**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Parameter names are case-sensitive.

- **The choice list is wrong**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Put one choice per line.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 71](../DAY71/task-71-configure-jenkins-job-for-package-installation.md)  |  [🏠 Home](../README.md)  |  [Day 73 ➡️](../DAY73/task-73-jenkins-scheduled-jobs.md)
