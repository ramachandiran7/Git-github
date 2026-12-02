**🌟 Task 1 - Create User with Non-Interactive Shell**

| | |
|---|---|
| **Day** | 1 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

To meet the specifications of the **backup agent tool**, the system admin team at **xFusionCorp Industries** needs a Linux user that can never be used to open an interactive terminal session — only to own files and run background processes.

**Requirements:**
a. Create the user named in your task on **App Server 2**
b. Give that user a **non-interactive shell** (`/sbin/nologin`), so it can't be used to log in directly

👉 **Your task:** Create the user on App Server 2 with a non-interactive shell.

💡 **Note:** You can find the infrastructure details, including the real server hostnames and each account's login password, by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords — copy the one you need from that page each time.

---

## 🔹 Step 1: Connect to App Server 2 and switch to root

**Connect to App Server 2:**

```bash
ssh steve@stapp02
sudo su -
```

**Purpose**: Log in as the server's sudo user, then switch to root so the account-creation commands below have the rights they need.

---

## 🔹 Step 2: Check whether the user already exists

```bash
cat /etc/passwd | grep <USER>        # e.g. grep rose /etc/passwd — use the username your task gives
```

**Purpose**: A quick safety check before creating anything.

If a line comes back, the user already exists — skip to Step 4 to check its shell instead of creating it again.

> [!NOTE]
> **Expected Output:**
> ```text
> (no output)
> ```

---

## 🔹 Step 3: Create the user with a non-interactive shell

```bash
useradd <USER> --shell /sbin/nologin        # e.g. useradd rose --shell /sbin/nologin
```

**Purpose**: Creates the account and, in the same command, sets its login shell to `/sbin/nologin` — a special "shell" that immediately closes any interactive session, instead of handing you a prompt.

> [!TIP]
> `/sbin/nologin` still lets the account own files and run scheduled or background processes — it just can't be used to log in and type commands, which is exactly what a service/backup account should allow.

---

## 🔹 Step 4: Verify the user was created correctly

```bash
id <USER>
getent passwd <USER>
```

**Purpose**: `id` confirms the account exists with a UID/GID; `getent passwd` prints its full passwd-file entry so you can check the shell field.

> [!NOTE]
> **Expected Output:**
> ```text
> uid=1001(<USER>) gid=1001(<USER>) groups=1001(<USER>)
> <USER>:x:1001:1001::/home/<USER>:/sbin/nologin
> ```

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
getent passwd <USER>        # last field must read /sbin/nologin (or /usr/sbin/nologin)
```

> [!NOTE]
> **Expected Output:**
> ```text
> <USER>:x:1001:1001::/home/<USER>:/sbin/nologin
> ```

---

## 📸 Screenshot Verification

![Day 01 Verification](./screenshots/day01.png)



---

## 🔧 Troubleshooting Common Issues

### **Issue 1: `useradd: user '<USER>' already exists`**
**Symptoms**: The create command refuses to run.
**Solution**: The account was already created in an earlier attempt. Just fix the shell instead of creating it again:
```bash
usermod -s /sbin/nologin <USER>
```

### **Issue 2: Shell still shows `/bin/bash` after creation**
**Symptoms**: `getent passwd <USER>` shows the wrong shell.
**Solution**: The `--shell` flag was mistyped or skipped. Fix it directly:
```bash
usermod -s /sbin/nologin <USER>
getent passwd <USER>
```

### **Issue 3: `command not found` or `Permission denied`**
**Symptoms**: `useradd` fails immediately.
**Solution**: You're not root yet. Switch to root first, then re-run the command:
```bash
sudo su -
```

## 📋 Quick Command Reference

**On App Server 2 (steve@stapp02):**
```bash
sudo su -
cat /etc/passwd | grep <USER>
useradd <USER> --shell /sbin/nologin
id <USER>
getent passwd <USER>
```

---

## 💡 Additional Tips

- A non-interactive shell is the standard pattern for any account that only needs to own files or run a cron job/service — not for anyone who needs to actually log in and work.
- `/sbin/nologin` and `/usr/sbin/nologin` are the same program on most distros, just installed at a different path — either is correct unless the task names one specifically.

---

[🏠 Home](../../README.md) | [Day 02 ➡️](../DAY02/task-2-create-temporary-user-with-expiry-date.md)
