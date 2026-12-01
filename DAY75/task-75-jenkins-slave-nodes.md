# Day 75: Jenkins Slave Nodes

| | |
|---|---|
| **Day** | 75 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

The app servers must join Jenkins as SSH agent nodes.

**What you need to do:**
- Add `stapp01/02/03` as SSH agent nodes named `App_server_1/2/3` with labels `stapp01/02/03`.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

---

## ✅ Step-by-Step Solution

### Step 1: Each app server needs Java first

```bash
ssh tony@stapp01  "sudo yum install -y java-17-openjdk"
ssh steve@stapp02 "sudo yum install -y java-17-openjdk"
ssh banner@stapp03 "sudo yum install -y java-17-openjdk"
```

**🧠 Beginner Breakdown:**
- `ssh tony@stapp01  "sudo yum install -y java-17-openjdk"` — Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session.
- `ssh steve@stapp02 "sudo yum install -y java-17-openjdk"` — same idea as the line above, just for a different value.
- `ssh banner@stapp03 "sudo yum install -y java-17-openjdk"` — same idea as the line above, just for a different value.

---

### Step 2: Manage Jenkins > Credentials > Global > Add

**Manage Jenkins > Credentials > Global > Add**: one entry per server (Username with password: `tony`, `steve`, `banner`; IDs `stapp01-cred` etc.).

---

### Step 3: Manage Jenkins > Nodes > New Node

   - Name `App_server_1`, type **Permanent Agent**
   - Remote root directory: `/home/tony/jenkins` (a folder the user can write)
   - Labels: `stapp01`
   - Usage: Use this node as much as possible
   - Launch method: **Launch agents via SSH**, Host `stapp01`, Credentials `stapp01-cred`
   - Host Key Verification Strategy: **Non verifying Verification Strategy**
   - Save

---

### Step 4: Repeat for `App_server_2` (`stapp02`, steve) and `App_server_3` (`stapp03`, banner)

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh tony@stapp01  "sudo yum install -y java-17-openjdk"` | Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session. |
| `ssh steve@stapp02 "sudo yum install -y java-17-openjdk"` | Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session. |
| `ssh banner@stapp03 "sudo yum install -y java-17-openjdk"` | Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- **Nodes** page shows all three online (no red cross). Click a node > **Log** says "Agent successfully connected".

---

## 📸 Screenshot Verification

![Day 75 Verification](./screenshots/day75.png)

---

## 🔧 Troubleshooting Common Issues

- **Agent offline**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Install Java on the server and check the credentials and remote directory.

- **Host key error**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Choose **Non verifying Verification Strategy**.

- **Permission denied on the remote directory**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** Use a directory the user owns, for example `/home/tony/jenkins`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 74](../DAY74/task-74-jenkins-database-backup-job.md)  |  [🏠 Home](../README.md)  |  [Day 76 ➡️](../DAY76/task-76-jenkins-project-security.md)
