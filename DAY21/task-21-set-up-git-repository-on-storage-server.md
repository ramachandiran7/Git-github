# Day 21: Set Up Git Repository on Storage Server

| | |
|---|---|
| **Day** | 21 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

Developers need a central Git repository on the storage server, created as a bare repository.

**What you need to do:**
- On the storage server install Git and create a bare repo at `/opt/<NAME>.git`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<NAME>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh natasha@ststor01
```

**🧠 Beginner Breakdown:**
- `ssh natasha@ststor01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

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
yum install -y git
git --version
```

**🧠 Beginner Breakdown:**
- `yum install -y git` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.
- `git --version` — Prints the installed version — the standard first check after installing anything.

---

### Step 4: Initialise the repository

```bash
cd /opt
git init --bare <NAME>.git            # e.g. games.git
```

**🧠 Beginner Breakdown:**
- `cd /opt` — Part of this step — see the step title above for what it's doing.
- `git init --bare <NAME>.git` — Creates a brand-new Git repository at `<NAME>.git` with no working directory — just the version history itself. That's the right shape for a *central* repo, since nobody edits files directly inside it; they only push and pull.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y git` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `git --version` | Prints the installed version — the standard first check after installing anything. |
| `cd /opt` | Part of this step — see the step title above for what it's doing. |
| `git init --bare <NAME>.git` | Creates a brand-new Git repository at `<NAME>.git` with no working directory — just the version history itself. That's the right shape for a *central* repo, since nobody edits files directly inside it; they only push and pull. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ls -ld /opt/<NAME>.git
git -C /opt/<NAME>.git rev-parse --is-bare-repository      # true
```

**Expected Output:**

- True.

---

## 📸 Screenshot Verification

![Day 21 Verification](./screenshots/day21.png)

---

## 🔧 Troubleshooting Common Issues

- **`git: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:**
    ```bash
    yum install -y git
    ```

- **The repo is not bare**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Re-create it with:
    ```bash
    git init --bare <name>.git
    ```

- **`Permission denied` in `/opt`**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** Run as root with:
    ```bash
    sudo su -
    ```

---

## 💡 Additional Tips

- a bare repo has no working files. It is the shared "central" repo others push to.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 20](../DAY20/task-20-configure-nginx-php-fpm-using-unix-socket.md)  |  [🏠 Home](../README.md)  |  [Day 22 ➡️](../DAY22/task-22-clone-git-repository-on-storage-server.md)
