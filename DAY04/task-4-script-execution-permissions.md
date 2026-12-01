# Day 04: Script Execution Permissions

| | |
|---|---|
| **Day** | 4 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A script left on an app server cannot be run by the team. It needs the correct executable permissions.

**What you need to do:**
- Make `/tmp/xfusioncorp.sh` executable for everyone on `<APP_SERVER>`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>` `<STAPP>` `<SUDO_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh <SUDO_USER>@<STAPP>
```

**🧠 Beginner Breakdown:**
- `ssh <SUDO_USER>@<STAPP>` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Check the current state

```bash
ls -l /tmp/xfusioncorp.sh            # before
```

**🧠 Beginner Breakdown:**
- `ls -l /tmp/xfusioncorp.sh` — Lists files in long format: permissions, owner, group, size and modification time all in one line.

---

### Step 3: Set the file permissions

```bash
sudo chmod a+x /tmp/xfusioncorp.sh   # adds execute for user, group, others
```

**🧠 Beginner Breakdown:**
- `sudo chmod a+x /tmp/xfusioncorp.sh` — Sets permissions on `/tmp/xfusioncorp.sh` so that everyone gets execute permission added, on top of whatever they already had.

---

### Step 4: Check the current state

```bash
ls -l /tmp/xfusioncorp.sh            # after
```

**🧠 Beginner Breakdown:**
- `ls -l /tmp/xfusioncorp.sh` — Lists files in long format: permissions, owner, group, size and modification time all in one line.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `ls -l /tmp/xfusioncorp.sh` | Lists files in long format: permissions, owner, group, size and modification time all in one line. |
| `sudo chmod a+x /tmp/xfusioncorp.sh` | Sets permissions on `/tmp/xfusioncorp.sh` so that everyone gets execute permission added, on top of whatever they already had. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- the permission string shows `x` three times, e.g. `-rwxr-xr-x`.

---

## 📸 Screenshot Verification

![Day 04 Verification](./screenshots/day04.png)

---

## 🔧 Troubleshooting Common Issues

- **`Operation not permitted`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use:
    ```bash
    sudo chmod ...
    ```

- **Others still cannot run the script**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Only the owner bit was set. Use or `755`:
    ```bash
    chmod a+x
    ```

- **Changed on the wrong server**
  - **Why it happens:** The other end never answered in time — usually a stopped service or a blocked port, not just a slow network.
  - **How to fix:** The task names the app server. Check `hostname`.

---

## 💡 Additional Tips

- `chmod 755` also works. `a+x` leaves other bits untouched.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 03](../DAY03/task-3-secure-root-ssh-access.md)  |  [🏠 Home](../README.md)  |  [Day 05 ➡️](../DAY05/task-5-selinux-installation-and-configuration.md)
