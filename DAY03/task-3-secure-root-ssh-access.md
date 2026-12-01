# Day 03: Secure Root SSH Access

| | |
|---|---|
| **Day** | 3 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

After a security audit, direct root login over SSH must be disabled on every app server.

**What you need to do:**
- Disable root SSH login on ALL app servers. Repeat on stapp01, stapp02, stapp03.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<STAPP>` `<SUDO_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

*Repeat this block for each server*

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

### Step 3: Back up, then change the setting

```bash
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
```

**🧠 Beginner Breakdown:**
- `cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak` — Copies a file from source to destination.
- `sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

### Step 4: Check syntax BEFORE restarting (a typo can lock you out)

```bash
sshd -t
```

**🧠 Beginner Breakdown:**
- `sshd -t` — Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

### Step 5: Start and enable the service

```bash
systemctl restart sshd
```

**🧠 Beginner Breakdown:**
- `systemctl restart sshd` — Stops and starts `sshd` again, so it picks up a configuration change you just made.

---

### Step 6: Check the current state

```bash
grep -i '^PermitRootLogin' /etc/ssh/sshd_config
exit; exit
```

**🧠 Beginner Breakdown:**
- `grep -i '^PermitRootLogin' /etc/ssh/sshd_config` — Part of this step — see the step title above for what it's doing.
- `exit; exit` — same idea as the line above, just for a different value.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak` | Copies a file from source to destination. |
| `sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |
| `sshd -t` | Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start. |
| `systemctl restart sshd` | Stops and starts `sshd` again, so it picks up a configuration change you just made. |
| `grep -i '^PermitRootLogin' /etc/ssh/sshd_config` | Part of this step — see the step title above for what it's doing. |
| `exit; exit` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ssh root@stapp01                     # must say: Permission denied
```

**Expected Output:**

- Must say: Permission denied.
- **from jump host:**

---

## 📸 Screenshot Verification

![Day 03 Verification](./screenshots/day03.png)

---

## 🔧 Troubleshooting Common Issues

- **`sshd` fails to restart**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Typo in the config. `sshd -t` shows the line. Restore with:
    ```bash
    cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
    ```

- **Root can still log in**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Two `PermitRootLogin` lines, or sshd was not restarted. Keep one line `PermitRootLogin no`, then:
    ```bash
    systemctl restart sshd
    ```

- **Only one server fixed**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The task says all app servers. Repeat on stapp01, stapp02 and stapp03.

---

## 💡 Additional Tips

- if `grep` shows two PermitRootLogin lines, edit the file with `vi` so only `PermitRootLogin no` is active.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 02](../DAY02/task-2-temporary-user-setup-with-expiry.md)  |  [🏠 Home](../README.md)  |  [Day 04 ➡️](../DAY04/task-4-script-execution-permissions.md)
