# Day 02: Temporary User Setup with Expiry

| | |
|---|---|
| **Day** | 2 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A contractor is joining the development team for a limited time, so the admin team wants an account that expires on its own.

**What you need to do:**
- Create user `<USER>` (lowercase) on `<APP_SERVER>` expiring on `<YYYY-MM-DD>`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>` `<STAPP>` `<SUDO_USER>` `<USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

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

### Step 3: Create the user

```bash
useradd -e <YYYY-MM-DD> <USER>       # e.g. useradd -e 2024-03-28 ravi
```

**🧠 Beginner Breakdown:**
- `useradd -e <YYYY-MM-DD> <USER>` — Creates a new user account that automatically expires on the given date (`-e YYYY-MM-DD`) — after that date, the account can no longer log in, even with the right password.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `useradd -e <YYYY-MM-DD> <USER>` | Creates a new user account that automatically expires on the given date (`-e YYYY-MM-DD`) — after that date, the account can no longer log in, even with the right password. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
chage -l <USER>                      # "Account expires" must show your date
id <USER>
```

**Expected Output:**

- "Account expires" must show your date.

---

## 📸 Screenshot Verification

![Day 02 Verification](./screenshots/day02.png)

---

## 🔧 Troubleshooting Common Issues

- **`invalid date`**
  - **Why it happens:** The date wasn't typed in the exact format the command expects.
  - **How to fix:** Use the format YYYY-MM-DD, for example `2024-03-28`.

- **`chage -l` shows `Account expires: never`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `-e` was missed. Fix:
    ```bash
    chage -E <YYYY-MM-DD> <USER>
    ```

- **User created on the wrong server**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check `hostname` before you start. The task names the server.

---

## 💡 Additional Tips

- the date format is always YYYY-MM-DD. `-e` sets account expiry; `chage -E` can change it later.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 01](../DAY01/task-1-linux-user-setup-with-non-interactive-shell.md)  |  [🏠 Home](../README.md)  |  [Day 03 ➡️](../DAY03/task-3-secure-root-ssh-access.md)
