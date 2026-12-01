# Day 68: Set Up Jenkins Server

| | |
|---|---|
| **Day** | 68 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A Jenkins server must be installed, started and set up with an admin user.

**What you need to do:**
- Install Jenkins with yum only, start it, create the admin user from the task.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<USER>`

---

## ✅ Step-by-Step Solution

### Step 1: On the Jenkins server

```bash
ssh <USER>@jenkins
```

**🧠 Beginner Breakdown:**
- `ssh <USER>@jenkins` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Switch to root

```bash
sudo su -
```

**🧠 Beginner Breakdown:**
- `sudo su -` — Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

### Step 3: Jenkins needs a current Java

```bash
yum install -y java-17-openjdk fontconfig
```

**🧠 Beginner Breakdown:**
- `yum install -y java-17-openjdk fontconfig` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 4: Add the Jenkins repo and install

```bash
wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
yum install -y jenkins
```

**🧠 Beginner Breakdown:**
- `wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo` — Downloads the file at the URL and saves it locally as `/etc/yum.repos.d/jenkins.repo` (`-O` picks the output filename instead of guessing one from the URL).
- `rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key` — Imports a repository's GPG signing key, so the package manager can verify that packages it downloads from there are genuine and untampered with.
- `yum install -y jenkins` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 5: Start and enable the service

```bash
systemctl enable --now jenkins
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now jenkins` — `enable --now` does two things at once: turns `jenkins` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

### Step 6: Check the service

```bash
systemctl status jenkins
```

**🧠 Beginner Breakdown:**
- `systemctl status jenkins` — Shows whether `jenkins` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves.

---

### Step 7: Check the current state

```bash
cat /var/lib/jenkins/secrets/initialAdminPassword      # first-login password
```

**🧠 Beginner Breakdown:**
- `cat /var/lib/jenkins/secrets/initialAdminPassword` — First-login password (as the inline note says).

---

### UI setup

### Step 8: Open Jenkins (lab button, port 8080) and paste the initial admin password

---

### Step 9: Install suggested plugins

**Install suggested plugins** and wait.

---

### Step 10: Create First Admin User

**Create First Admin User** with the username, password, full name and email from the task.

---

### Step 11: Save and Finish, then Start using Jenkins

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <USER>@jenkins` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y java-17-openjdk fontconfig` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo` | Downloads the file at the URL and saves it locally as `/etc/yum.repos.d/jenkins.repo` (`-O` picks the output filename instead of guessing one from the URL). |
| `rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key` | Imports a repository's GPG signing key, so the package manager can verify that packages it downloads from there are genuine and untampered with. |
| `yum install -y jenkins` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `systemctl enable --now jenkins` | `enable --now` does two things at once: turns `jenkins` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `systemctl status jenkins` | Shows whether `jenkins` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves. |
| `cat /var/lib/jenkins/secrets/initialAdminPassword` | First-login password (as the inline note says). |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- log in with the new admin user.

---

## 📸 Screenshot Verification

![Day 68 Verification](./screenshots/day68.png)

---

## 🔧 Troubleshooting Common Issues

- **`java: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:**
    ```bash
    yum install -y java-17-openjdk
    ```

- **Cannot find the unlock password**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `cat /var/lib/jenkins/secrets/initialAdminPassword`.

- **Jenkins will not start**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** . Usually Java is missing:
    ```bash
    journalctl -xeu jenkins
    ```

---

## 💡 Additional Tips

- if the repo in your lab differs, follow the task. "yum only" means no manual RPM downloads or tarballs.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 67](../DAY67/task-67-deploy-guest-book-app-on-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 69 ➡️](../DAY69/task-69-install-jenkins-plugins.md)
