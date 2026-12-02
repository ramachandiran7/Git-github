**🌟 Task 3 - Disable Direct SSH Root Login**

| | |
|---|---|
| **Day** | 3 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Following a security review, the **xFusionCorp Industries** security team wants to close off the most commonly brute-forced SSH target: logging in directly as `root`. Administrators should log in as themselves and use `sudo` instead.

**Requirements:**
a. Disable **direct root login over SSH** on **all three app servers** (App Server 1, 2 and 3)
b. Apply the same change consistently on each server

👉 **Your task:** Disable SSH root login on App Server 1, App Server 2 and App Server 3.

💡 **Note:** You can find the infrastructure details, including the real server hostnames and each account's login password, by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords — copy the one you need from that page each time.

---

## 🔹 Step 1: Repeat this on all three app servers

**Connect to each app server in turn — App Server 1, then App Server 2, then App Server 3:**

```bash
ssh tony@stapp01      # then repeat the whole step on steve@stapp02, then banner@stapp03
sudo su -
```

**Purpose**: The fix is identical on every server, so you'll repeat Steps 1–4 three times, once per app server.

---

## 🔹 Step 2: Back up the SSH config before editing it

```bash
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

**Purpose**: SSH is how you're connected right now — a copy means you can always recover if a typo locks you out.

> [!TIP]
> Never skip this on an SSH-config change. If `sshd` won't start afterwards, you can restore the backup and try again instead of being locked out of the server.

---

## 🔹 Step 3: Set PermitRootLogin to no

```bash
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
grep -i '^PermitRootLogin' /etc/ssh/sshd_config
```

**Purpose**: Finds the `PermitRootLogin` line (commented out or not) and replaces it with `PermitRootLogin no`, which tells SSH to refuse any login attempt as `root`, no matter the password or key used.

> [!NOTE]
> **Expected Output:**
> ```text
> PermitRootLogin no
> ```

---

## 🔹 Step 4: Test the config, then restart SSH

```bash
sshd -t
systemctl restart sshd
```

**Purpose**: `sshd -t` checks the file for syntax errors *before* you restart — catching a typo here is free; catching it after a restart could cost you your connection. Only restart once that check is clean.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ssh root@stapp01        # repeat for stapp02 and stapp03 — each must refuse the login
```

> [!NOTE]
> **Expected Output:**
> ```text
> Permission denied (publickey,password).
> ```

---

## 📸 Screenshot Verification

![Day 03 Verification](./screenshots/day03.png)



---

## 🔧 Troubleshooting Common Issues

### **Issue 1: `sshd -t` reports a syntax error**
**Symptoms**: The config check fails before you even restart.
**Solution**: Don't restart yet. Open the file and fix the line it names, or restore your backup and start over:
```bash
cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
```

### **Issue 2: Two `PermitRootLogin` lines in the file**
**Symptoms**: `grep` shows both a commented and an active line.
**Solution**: Edit the file directly so only one active line remains:
```bash
vi /etc/ssh/sshd_config
```

### **Issue 3: Root can still log in after the change**
**Symptoms**: `ssh root@stapp01` still prompts for a password.
**Solution**: `sshd` was never restarted after the edit, or you fixed it on the wrong server. Restart it, and double-check `hostname`:
```bash
systemctl restart sshd
```

## 📋 Quick Command Reference

**On each app server — tony@stapp01, steve@stapp02, banner@stapp03:**
```bash
sudo su -
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sshd -t
systemctl restart sshd
```

---

## 💡 Additional Tips

- This is the textbook reason admin accounts exist: you log in as a named user and `sudo` for root access, which is both safer and fully auditable (every action is tied to a real username in the logs).
- Test from a **second** terminal before closing your first one — if something did go wrong, you still have an open session to fix it from.

---

[⬅️ Day 02](../DAY02/task-2-create-temporary-user-with-expiry-date.md) | [🏠 Home](../../README.md) | [Day 04 ➡️](../DAY04/task-4-grant-executable-permissions-to-script.md)
