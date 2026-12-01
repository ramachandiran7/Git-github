# Day 80: Jenkins Chained Builds

| | |
|---|---|
| **Day** | 80 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A second job must run after the deployment job succeeds and restart Apache on the app servers.

**What you need to do:**
- Job 1 `nautilus-app-deployment` deploys code. Job 2 `manage-services` restarts Apache on all app servers only if Job 1 is stable.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<BANNER_PASSWORD>` `<STEVE_PASSWORD>` `<TONY_PASSWORD>`

---

## ✅ Step-by-Step Solution

### Step 1: Build Job 1 exactly as in Day 79

---

### Step 2: New Item

**New Item** > `manage-services` > Freestyle.

---

### Step 3: Build Triggers > Build after other projects are built

**Build Triggers > Build after other projects are built** > Projects to watch: `nautilus-app-deployment` > select **Trigger only if build is stable**.

---

### Step 4: Build Steps > Execute shell

**Build Steps > Execute shell** (on the Jenkins server; install `sshpass` first: `sudo yum install -y epel-release sshpass`):

```bash
sshpass -p '<TONY_PASSWORD>'   ssh -o StrictHostKeyChecking=no tony@stapp01   "sudo systemctl restart httpd"
sshpass -p '<STEVE_PASSWORD>'  ssh -o StrictHostKeyChecking=no steve@stapp02  "sudo systemctl restart httpd"
sshpass -p '<BANNER_PASSWORD>' ssh -o StrictHostKeyChecking=no banner@stapp03 "sudo systemctl restart httpd"
```

**🧠 Beginner Breakdown:**
- `sshpass -p '<TONY_PASSWORD>'   ssh -o StrictHostKeyChecking=no tony@stapp01   "sudo systemctl restart httpd"` — Part of this step — see the step title above for what it's doing.
- `sshpass -p '<STEVE_PASSWORD>'  ssh -o StrictHostKeyChecking=no steve@stapp02  "sudo systemctl restart httpd"` — same idea as the line above, just for a different value.
- `sshpass -p '<BANNER_PASSWORD>' ssh -o StrictHostKeyChecking=no banner@stapp03 "sudo systemctl restart httpd"` — same idea as the line above, just for a different value.

---

### Step 5: Save

Save. In Job 1 you can also tick **Build other projects** > `manage-services` > **Trigger only if build is stable**.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `sshpass -p '<TONY_PASSWORD>'   ssh -o StrictHostKeyChecking=no tony@stapp01   "sudo sys…` | Part of this step — see the step title above for what it's doing. |
| `sshpass -p '<STEVE_PASSWORD>'  ssh -o StrictHostKeyChecking=no steve@stapp02  "sudo sys…` | Part of this step — see the step title above for what it's doing. |
| `sshpass -p '<BANNER_PASSWORD>' ssh -o StrictHostKeyChecking=no banner@stapp03 "sudo sys…` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- run Job 1 and watch Job 2 start by itself. Console Output of Job 2 shows three successful restarts.

---

## 📸 Screenshot Verification

![Day 80 Verification](./screenshots/day80.png)

---

## 🔧 Troubleshooting Common Issues

- **Job 2 never starts**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Job 1 must be stable (not unstable or failed).

- **`sshpass: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:** Install EPEL and sshpass on the Jenkins server.

- **Restart fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The SSH user needs sudo rights.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 79](../DAY79/task-79-jenkins-deployment-job.md)  |  [🏠 Home](../README.md)  |  [Day 81 ➡️](../DAY81/task-81-jenkins-multistage-pipeline.md)
