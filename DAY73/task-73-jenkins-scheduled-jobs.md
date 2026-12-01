# Day 73: Jenkins Scheduled Jobs

| | |
|---|---|
| **Day** | 73 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A scheduled job must copy Apache logs from an app server to the storage server every 10 minutes.

**What you need to do:**
- Job `copy-logs` every 10 minutes: copy `/var/log/httpd/*_log` from `stapp02` to `/usr/src/sysops` on `ststor01`.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<NATASHA_PASSWORD>`

---

## ✅ Step-by-Step Solution

### Step 1: Install SSH Credentials, Publish Over SSH

Install **SSH Credentials**, **Publish Over SSH**. Restart.

---

### Step 2: Manage Jenkins > System > Publish over SSH > SSH Servers > Add

   - Name `stapp02`, Hostname `stapp02`, Username `steve`, tick **Use password authentication**, enter the password. **Test Configuration** = Success.

---

### Step 3: Prep on `stapp02` (sshpass lets scp run without a prompt)

```bash
ssh steve@stapp02
sudo yum install -y epel-release && sudo yum install -y sshpass
```

**🧠 Beginner Breakdown:**
- `ssh steve@stapp02` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.
- `sudo yum install -y epel-release && sudo yum install -y sshpass` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 4: Prep on `ststor01`: `ssh natasha@ststor01 "ls -ld /usr/src/sysops"` (must exist and be…

Prep on `ststor01`: `ssh natasha@ststor01 "ls -ld /usr/src/sysops"` (must exist and be writable by natasha).

---

### Step 5: New Item

**New Item** > `copy-logs` > Freestyle.

---

### Step 6: Build Triggers > Build periodically

**Build Triggers > Build periodically** > Schedule: `*/10 * * * *`

---

### Step 7: Build Steps > Send files or execute commands over SSH

**Build Steps > Send files or execute commands over SSH** > SSH Server `stapp02` > **Exec command**:

```bash
sudo sshpass -p '<NATASHA_PASSWORD>' scp -o StrictHostKeyChecking=no /var/log/httpd/access_log /var/log/httpd/error_log natasha@ststor01:/usr/src/sysops/
```

**🧠 Beginner Breakdown:**
- `sudo sshpass -p '<NATASHA_PASSWORD>' scp -o StrictHostKeyChecking=no /var/log/httpd/access_log /var/log/httpd/error_log natasha@ststor01:/usr/src/sysops/` — Part of this step — see the step title above for what it's doing.

---

### Step 8: Save > Build Now

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh steve@stapp02` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo yum install -y epel-release && sudo yum install -y sshpass` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `sudo sshpass -p '<NATASHA_PASSWORD>' scp -o StrictHostKeyChecking=no /var/log/httpd/acc…` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- `ssh natasha@ststor01 "ls -l /usr/src/sysops"` shows both logs. Wait 10 minutes and the next scheduled run appears.

---

## 📸 Screenshot Verification

![Day 73 Verification](./screenshots/day73.png)

---

## 🔧 Troubleshooting Common Issues

- **`sshpass: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:** Install it on stapp02 (EPEL).

- **Permission denied reading the logs**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** Use in the exec command:
    ```bash
    sudo
    ```

- **The schedule does not fire**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use `*/10 * * * *` under Build periodically.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 72](../DAY72/task-72-jenkins-parameterized-builds.md)  |  [🏠 Home](../README.md)  |  [Day 74 ➡️](../DAY74/task-74-jenkins-database-backup-job.md)
