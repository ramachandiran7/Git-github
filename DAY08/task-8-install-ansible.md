# Day 08: Install Ansible

| | |
|---|---|
| **Day** | 8 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

The automation team needs a specific Ansible version installed globally on the jump host.

**What you need to do:**
- Install Ansible `<VERSION>` on the jump host using pip3 only, available to all users.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<VERSION>`

---

## ✅ Step-by-Step Solution

### Step 1: Check pip

```bash
pip3 --version
```

**🧠 Beginner Breakdown:**
- `pip3 --version` — Prints the installed pip version — a quick check that Python's package installer is actually available.

---

### Step 2: Install the package with pip

```bash
sudo pip3 install ansible==<VERSION>   # e.g. 4.7.0 ; sudo = system-wide
```

**🧠 Beginner Breakdown:**
- `sudo pip3 install ansible==<VERSION>` — Installs a Python package at one exact, pinned version (`package==version`), so the result is reproducible instead of silently picking up whatever "latest" happens to be on the day you run it.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `pip3 --version` | Prints the installed pip version — a quick check that Python's package installer is actually available. |
| `sudo pip3 install ansible==<VERSION>` | Installs a Python package at one exact, pinned version (`package==version`), so the result is reproducible instead of silently picking up whatever "latest" happens to be on the day you run it. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible --version
which ansible                        # normally /usr/local/bin/ansible
```

**Expected Output:**

- Normally /usr/local/bin/ansible.

---

## 📸 Screenshot Verification

![Day 08 Verification](./screenshots/day08.png)

---

## 🔧 Troubleshooting Common Issues

- **`pip3: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:**
    ```bash
    sudo yum install -y python3-pip
    ```

- **`ansible: command not found` for another user**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:** It was installed with `--user`. Reinstall with or add a symlink in `/usr/bin`:
    ```bash
    sudo pip3 install ...
    ```

- **Wrong version installed**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Pin it: `sudo pip3 install ansible==<VERSION>`, then check:
    ```bash
    ansible --version
    ```

---

## 💡 Additional Tips

### If other users cannot run it
```bash
sudo ln -s /usr/local/bin/ansible /usr/bin/ansible
```
### Notes
`pip3 install --user` is NOT global. Use `sudo`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 07](../DAY07/task-7-linux-ssh-authentication.md)  |  [🏠 Home](../README.md)  |  [Day 09 ➡️](../DAY09/task-9-mariadb-troubleshooting.md)
