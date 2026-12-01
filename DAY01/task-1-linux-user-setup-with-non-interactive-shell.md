# Day 01: Linux User Setup with Non-Interactive Shell

| | |
|---|---|
| **Day** | 1 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

The xFusionCorp Industries admin team needs a service account that cannot open an interactive shell, to meet the requirements of a backup agent tool.

**What you need to do:**
- Create user `<USER>` with a non-interactive shell on `<APP_SERVER>`.
- 📍 This is carried out on **the app server named in the task (App Server 2 = stapp02, user steve)**.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>` `<STAPP>` `<SUDO_USER>` `<USER>`

---

## ✅ Step-by-Step Solution

### Step 1: From jump host, log in to the server

```bash
ssh <SUDO_USER>@<STAPP>             # e.g. ssh steve@stapp02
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

### Step 3: Confirm the user does not already exist (no output = good)

```bash
grep <USER> /etc/passwd
```

**🧠 Beginner Breakdown:**
- `grep <USER> /etc/passwd` — Same check as above, just with `grep` reading the file directly instead of through `cat`.

---

### Step 4: Check which nologin path this OS uses

```bash
which nologin                        # /sbin/nologin or /usr/sbin/nologin
```

**🧠 Beginner Breakdown:**
- `which nologin` — Prints the full path of the `nologin` program that would run if you typed its name — useful for confirming it's installed and *which* copy you'd actually get.

---

### Step 5: Create the user

```bash
useradd <USER> -s /sbin/nologin
```

**🧠 Beginner Breakdown:**
- `useradd <USER> -s /sbin/nologin` — Creates a new user account whose login shell is `nologin`, a fake shell that immediately rejects any interactive login. The account can still own files and run background services — it just can never hand you a terminal.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `grep <USER> /etc/passwd` | Same check as above, just with `grep` reading the file directly instead of through `cat`. |
| `which nologin` | Prints the full path of the `nologin` program that would run if you typed its name — useful for confirming it's installed and *which* copy you'd actually get. |
| `useradd <USER> -s /sbin/nologin` | Creates a new user account whose login shell is `nologin`, a fake shell that immediately rejects any interactive login. The account can still own files and run background services — it just can never hand you a terminal. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
getent passwd <USER>                 # last field must be the nologin path
id <USER>
```

**Expected Output:**

- Last field must be the nologin path.

---

## 📸 Screenshot Verification

![Day 01 Verification](./screenshots/day01.png)

---

## 🔧 Troubleshooting Common Issues

- **`useradd: user already exists`**
  - **Why it happens:** This happens when the item was already created in an earlier attempt, so the command refuses to create a duplicate.
  - **How to fix:** Check with `grep <USER> /etc/passwd`. If only the shell is wrong, fix it:
    ```bash
    usermod -s /sbin/nologin <USER>
    ```

- **`command not found` / `Permission denied`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:** You are not root. Run first:
    ```bash
    sudo su -
    ```

- **Shell column still shows `/bin/bash`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Wrong flag or path. Check `which nologin` and re-apply with:
    ```bash
    usermod -s
    ```

---

## 💡 Additional Tips

- a non-interactive shell stops anyone logging in as this account, which suits service/backup accounts.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[🏠 Home](../README.md)  |  [Day 02 ➡️](../DAY02/task-2-temporary-user-setup-with-expiry.md)
