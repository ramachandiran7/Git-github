# Day 06: Create a Cron Job

| | |
|---|---|
| **Day** | 6 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

The team needs a recurring job on the app servers to prove that scheduling works before real jobs are added.

**What you need to do:**
- On all app servers install cronie, start crond, and add `*/5 * * * * echo hello > /tmp/cron_text` for root.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<STAPP>` `<SUDO_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

*Repeat on stapp01, stapp02, stapp03*

```bash
ssh <SUDO_USER>@<STAPP>
```

**🧠 Beginner Breakdown:**
- `ssh <SUDO_USER>@<STAPP>` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Switch to root

```bash
sudo su -
```

**🧠 Beginner Breakdown:**
- `sudo su -` — Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

### Step 3: Install the packages

```bash
yum install -y cronie
```

**🧠 Beginner Breakdown:**
- `yum install -y cronie` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 4: Start and enable the service

```bash
systemctl enable --now crond
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now crond` — `enable --now` does two things at once: turns `crond` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

### Step 5: Add the entry ONCE (keeps existing entries)

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * echo hello > /tmp/cron_text") | crontab -
```

**🧠 Beginner Breakdown:**
- `(crontab -l 2>/dev/null; echo "*/5 * * * * echo hello > /tmp/cron_text") | crontab -` — Rebuilds the current user's whole crontab in one shot: it reads whatever jobs already exist (`crontab -l`), tacks the new line onto the end, and feeds the combined list back into `crontab -`. Doing it this way means you don't accidentally wipe out jobs that were already scheduled.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y cronie` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `systemctl enable --now crond` | `enable --now` does two things at once: turns `crond` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `(crontab -l 2>/dev/null; echo "*/5 * * * * echo hello > /tmp/cron_text") \| crontab -` | Rebuilds the current user's whole crontab in one shot: it reads whatever jobs already exist (`crontab -l`), tacks the new line onto the end, and feeds the combined list back into `crontab -`. Doing it this way means you don't accidentally wipe out jobs that were already scheduled. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
systemctl status crond               # active (running)
crontab -l                           # entry listed exactly once
sleep 300; cat /tmp/cron_text        # prints: hello
```

**Expected Output:**

- Active (running).
- Entry listed exactly once.
- Prints: hello.

---

## 📸 Screenshot Verification

![Day 06 Verification](./screenshots/day06.png)

---

## 🔧 Troubleshooting Common Issues

- **`crontab: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:**
    ```bash
    yum install -y cronie
    ```

- **The job never runs**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `systemctl enable --now crond`, then:
    ```bash
    systemctl status crond
    ```

- **The entry appears twice**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The add command ran twice. Remove one line with:
    ```bash
    crontab -e
    ```

---

## 💡 Additional Tips

- running the add-line twice creates a duplicate entry. If so, fix it with `crontab -e`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 05](../DAY05/task-5-selinux-installation-and-configuration.md)  |  [🏠 Home](../README.md)  |  [Day 07 ➡️](../DAY07/task-7-linux-ssh-authentication.md)
