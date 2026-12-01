# Day 79: Jenkins Deployment Job

| | |
|---|---|
| **Day** | 79 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A job must deploy code to the web root automatically whenever the repository changes.

**What you need to do:**
- Job `nautilus-app-deployment`: poll Gitea `master` and copy the code to `/var/www/html` on the Storage Server. Apache runs on port 8080 on all app servers.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<GITEA_REPO_URL>`

---

## ✅ Step-by-Step Solution

### Apache on all app servers

### Step 1: Repeat on stapp01, stapp02, stapp03

```bash
sudo yum install -y httpd
sudo sed -i 's/^Listen .*/Listen 8080/' /etc/httpd/conf/httpd.conf
sudo systemctl enable --now httpd
```

**🧠 Beginner Breakdown:**
- `sudo yum install -y httpd` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.
- `sudo sed -i 's/^Listen .*/Listen 8080/' /etc/httpd/conf/httpd.conf` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.
- `sudo systemctl enable --now httpd` — `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

### Job (runs on the Storage Server node, label `ststor01`)

### Step 2: New Item

**New Item** > `nautilus-app-deployment` > Freestyle.

---

### Step 3: General > Restrict where this project can be run

**General > Restrict where this project can be run** > Label `ststor01`.

---

### Step 4: Source Code Management > Git

**Source Code Management > Git** > Repository URL: `<GITEA_REPO_URL>` (e.g. `http://git.stratos.xfusioncorp.com/sarah/web.git`), add Gitea credentials, Branch `*/master`.

---

### Step 5: Build Triggers > Poll SCM

**Build Triggers > Poll SCM** > `* * * * *`

---

### Step 6: Build Steps > Execute shell

```bash
sudo chown -R sarah:sarah /var/www/html 2>/dev/null || true
rm -rf /var/www/html/*
cp -r $WORKSPACE/* /var/www/html/
```

**🧠 Beginner Breakdown:**
- `sudo chown -R sarah:sarah /var/www/html 2>/dev/null || true` — Recursively changes who owns `/var/www/html` (and everything inside it) to `sarah:sarah` — the part before the colon is the owning user, the part after is the owning group.
- `rm -rf /var/www/html/*` — Part of this step — see the step title above for what it's doing.
- `cp -r $WORKSPACE/* /var/www/html/` — Copies a whole folder, contents and all (`-r` = recursive).

---

### Step 7: Save > Build Now

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `sudo yum install -y httpd` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `sudo sed -i 's/^Listen .*/Listen 8080/' /etc/httpd/conf/httpd.conf` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |
| `sudo systemctl enable --now httpd` | `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `sudo chown -R sarah:sarah /var/www/html 2>/dev/null \|\| true` | Recursively changes who owns `/var/www/html` (and everything inside it) to `sarah:sarah` — the part before the colon is the owning user, the part after is the owning group. |
| `rm -rf /var/www/html/*` | Part of this step — see the step title above for what it's doing. |
| `cp -r $WORKSPACE/* /var/www/html/` | Copies a whole folder, contents and all (`-r` = recursive). |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- LBR URL shows the page. Push a change in Gitea (edit `index.html`) and watch a new build start within a minute.

---

## 📸 Screenshot Verification

![Day 79 Verification](./screenshots/day79.png)

---

## 🔧 Troubleshooting Common Issues

- **Polling does not trigger**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Set the schedule `* * * * *` and the branch `*/master`.

- **Files are not copied**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The node label must be `ststor01`. Check permissions of `/var/www/html`.

- **The LBR page fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Apache must listen on 8080 on all app servers.

---

## 💡 Additional Tips

- adjust ownership and paths to what the task says.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 78](../DAY78/task-78-jenkins-conditional-pipeline.md)  |  [🏠 Home](../README.md)  |  [Day 80 ➡️](../DAY80/task-80-jenkins-chained-builds.md)
