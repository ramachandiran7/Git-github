# Day 05: SELinux Installation and Configuration

| | |
|---|---|
| **Day** | 5 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

As part of a security rollout, the SELinux packages must be installed and the SELinux mode set in its configuration file for later use.

**What you need to do:**
- Install SELinux packages and set it to disabled (no reboot needed). Ignore the live `sestatus` output.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<STAPP>` `<SUDO_USER>`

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

### Step 3: Install the packages

```bash
yum install -y selinux-policy selinux-policy-targeted policycoreutils policycoreutils-python-utils libselinux-utils
```

**🧠 Beginner Breakdown:**
- `yum install -y selinux-policy selinux-policy-targeted policycoreutils policycoreutils-python-utils libselinux-utils` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 4: Package install creates /etc/selinux/config. Set the mode

```bash
sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
```

**🧠 Beginner Breakdown:**
- `sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y selinux-policy selinux-policy-targeted policycoreutils policycoreutils-p…` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
grep ^SELINUX= /etc/selinux/config   # SELINUX=disabled
```

**Expected Output:**

- SELINUX=disabled.

---

## 📸 Screenshot Verification

![Day 05 Verification](./screenshots/day05.png)

---

## 🔧 Troubleshooting Common Issues

- **`/etc/selinux/config: No such file`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Install the packages first, then edit the file.

- **`sestatus` still shows enforcing or permissive**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Expected: the config applies after a reboot. Do not reboot unless the task says so.

- **`sed` changed nothing**
  - **Why it happens:** The other end never answered in time — usually a stopped service or a blocked port, not just a slow network.
  - **How to fix:** Spacing differs. Open `vi /etc/selinux/config` and set `SELINUX=disabled` by hand.

---

## 💡 Additional Tips

- the change takes effect only after a reboot. Do not reboot unless the task says so. Use `dnf` instead of `yum` if `yum` is missing.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 04](../DAY04/task-4-script-execution-permissions.md)  |  [🏠 Home](../README.md)  |  [Day 06 ➡️](../DAY06/task-6-create-a-cron-job.md)
