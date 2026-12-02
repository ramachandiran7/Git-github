**🌟 Task 4 - Grant Executable Permissions to a Script**

| | |
|---|---|
| **Day** | 4 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

To automate backups, the **xFusionCorp Industries** sysadmin team wrote `xfusioncorp.sh` and copied it out to the app servers — but on **App Server 1** the file was never made runnable, so nothing can execute it yet.

**Requirements:**
a. Give `/tmp/xfusioncorp.sh` **execute permission** on **App Server 1**
b. Make sure **every user** (owner, group, and others) can run it

👉 **Your task:** Make /tmp/xfusioncorp.sh executable for all users on App Server 1.

💡 **Note:** You can find the infrastructure details, including the real server hostnames and each account's login password, by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords — copy the one you need from that page each time.

---

## 🔹 Step 1: Connect to App Server 1

**Connect to App Server 1:**

```bash
ssh tony@stapp01
sudo su -
```

**Purpose**: Log in and switch to root, since the file is likely owned by another user or root itself.

---

## 🔹 Step 2: Check the current permissions

```bash
ls -l /tmp/xfusioncorp.sh
```

**Purpose**: See exactly what's missing before you change anything.

> [!NOTE]
> **Expected Output:**
> ```text
> -rw-r--r-- 1 root root 312 Jan  1 00:00 /tmp/xfusioncorp.sh
> ```

---

## 🔹 Step 3: Add execute permission for everyone

```bash
chmod a+x /tmp/xfusioncorp.sh
```

**Purpose**: `a+x` adds the execute bit for **a**ll three permission classes — owner, group, and others — in one go, without touching read/write permissions that are already set correctly.

**Why `a+x` and not a number like `755`?** Both work here, but `a+x` only *adds* execute rights and leaves everything else untouched, which is the safer choice when you're not sure what the read/write bits should be.

---

## 🔹 Step 4: Verify the permission change

```bash
ls -l /tmp/xfusioncorp.sh
```

**Purpose**: Confirm the `x` now appears in all three permission groups.

> [!NOTE]
> **Expected Output:**
> ```text
> -rwxr-xr-x 1 root root 312 Jan  1 00:00 /tmp/xfusioncorp.sh
> ```

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ls -l /tmp/xfusioncorp.sh        # permission string must show x three times
```

> [!NOTE]
> **Expected Output:**
> ```text
> -rwxr-xr-x 1 root root 312 Jan  1 00:00 /tmp/xfusioncorp.sh
> ```

---

## 📸 Screenshot Verification

![Day 04 Verification](./screenshots/day04.png)



---

## 🔧 Troubleshooting Common Issues

### **Issue 1: `chmod: changing permissions: Operation not permitted`**
**Symptoms**: The command refuses to run.
**Solution**: You're not root. Switch and try again:
```bash
sudo su -
chmod a+x /tmp/xfusioncorp.sh
```

### **Issue 2: Only the owner can execute it**
**Symptoms**: `ls -l` shows `-rwxr--r--` — missing `x` for group/others.
**Solution**: Only the owner bit was set. Re-run with `a+x` (not `u+x`) so every class gets it:
```bash
chmod a+x /tmp/xfusioncorp.sh
```

### **Issue 3: Changed it on the wrong server**
**Symptoms**: The task still fails in KodeKloud even though the file looks right.
**Solution**: This task is specifically App Server 1 — confirm before you edit anything:
```bash
hostname
```

## 📋 Quick Command Reference

**On App Server 1 (tony@stapp01):**
```bash
sudo su -
ls -l /tmp/xfusioncorp.sh
chmod a+x /tmp/xfusioncorp.sh
ls -l /tmp/xfusioncorp.sh
```

---

## 💡 Additional Tips

- `chmod 755` gives the identical end result here (`rwxr-xr-x`) — use whichever syntax the task asks for, or whichever you find more readable.
- `a+x` is the safest option when you only want to add execute rights without guessing at or disturbing the existing read/write permissions.

---

[⬅️ Day 03](../DAY03/task-3-disable-direct-ssh-root-login.md) | [🏠 Home](../../README.md)
