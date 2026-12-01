# Day 74: Jenkins Database Backup Job

| | |
|---|---|
| **Day** | 74 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A scheduled job must dump a database and copy the backup to the backup server.

**What you need to do:**
- Job `database-backup` every 10 minutes: `mysqldump` of `<DB_NAME>` on `stdb01`, named `db_$(date +%F).sql`, copied to `/home/clint/db_backups` on `stbkp01`.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<CLINT_PASSWORD>` `<DB_NAME>` `<DB_PASS>` `<DB_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Install Publish Over SSH; add an SSH server `stdb01` (user from the lab page) under…

Install **Publish Over SSH**; add an SSH server `stdb01` (user from the lab page) under **Manage Jenkins > System > Publish over SSH**.

---

### Step 2: Prep on `stdb01`: `sudo yum install -y epel-release sshpass` (and `mysql` client if…

Prep on `stdb01`: `sudo yum install -y epel-release sshpass` (and `mysql` client if missing).

---

### Step 3: New Item

**New Item** > `database-backup` > Freestyle.

---

### Step 4: Build Triggers > Build periodically

**Build Triggers > Build periodically**: `*/10 * * * *`

---

### Step 5: Build Steps > Send files or execute commands over SSH

**Build Steps > Send files or execute commands over SSH** > server `stdb01` > **Exec command**:

```bash
mkdir -p /tmp/db-backup
mysqldump -u <DB_USER> -p'<DB_PASS>' <DB_NAME> > /tmp/db-backup/db_$(date +%F).sql
sshpass -p '<CLINT_PASSWORD>' scp -o StrictHostKeyChecking=no /tmp/db-backup/db_$(date +%F).sql clint@stbkp01:/home/clint/db_backups/
rm -f /tmp/db-backup/db_$(date +%F).sql
```

**🧠 Beginner Breakdown:**
- `mkdir -p /tmp/db-backup` — Creates the directory `/tmp/db-backup` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.
- `mysqldump -u <DB_USER> -p'<DB_PASS>' <DB_NAME> > /tmp/db-backup/db_$(date +%F).sql` — Exports the entire `<DB_NAME>` database as plain SQL statements into `/tmp/db-backup/db_$(date` — a "logical" backup that can recreate the database from scratch by replaying it.
- `sshpass -p '<CLINT_PASSWORD>' scp -o StrictHostKeyChecking=no /tmp/db-backup/db_$(date +%F).sql clint@stbkp01:/home/clint/db_backups/` — Part of this step — see the step title above for what it's doing.
- `rm -f /tmp/db-backup/db_$(date +%F).sql` — same idea as the line above, just for a different value.

---

### Step 6: Save > Build Now

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `mkdir -p /tmp/db-backup` | Creates the directory `/tmp/db-backup` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `mysqldump -u <DB_USER> -p'<DB_PASS>' <DB_NAME> > /tmp/db-backup/db_$(date +%F).sql` | Exports the entire `<DB_NAME>` database as plain SQL statements into `/tmp/db-backup/db_$(date` — a "logical" backup that can recreate the database from scratch by replaying it. |
| `sshpass -p '<CLINT_PASSWORD>' scp -o StrictHostKeyChecking=no /tmp/db-backup/db_$(date …` | Part of this step — see the step title above for what it's doing. |
| `rm -f /tmp/db-backup/db_$(date +%F).sql` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- `ssh clint@stbkp01 "ls -l /home/clint/db_backups"` shows `db_YYYY-MM-DD.sql`.

---

## 📸 Screenshot Verification

![Day 74 Verification](./screenshots/day74.png)

---

## 🔧 Troubleshooting Common Issues

- **`Access denied` in mysqldump**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Wrong DB user or password.

- **`scp` fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The destination directory must exist on stbkp01.

- **Wrong file name**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use `db_$(date +%F).sql`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 73](../DAY73/task-73-jenkins-scheduled-jobs.md)  |  [🏠 Home](../README.md)  |  [Day 75 ➡️](../DAY75/task-75-jenkins-slave-nodes.md)
