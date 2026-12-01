# Day 10: Linux Bash Scripts

| | |
|---|---|
| **Day** | 10 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

The team needs a scripted backup of a website that is zipped and sent to the backup server without any password prompt.

**What you need to do:**
- On App Server 1 create `ecommerce_backup.sh` that zips `/var/www/html/ecommerce` to `/backup/xfusioncorp_ecommerce.zip`, copies it to `stbkp01:/backup/`, without prompting for a password, no `sudo` inside the script.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Log in

```bash
ssh tony@stapp01
```

**🧠 Beginner Breakdown:**
- `ssh tony@stapp01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Install zip (manual, as the task says)

```bash
sudo yum install -y zip
```

**🧠 Beginner Breakdown:**
- `sudo yum install -y zip` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 3: Make sure tony can write to /backup and run from a scripts folder

```bash
ls -ld /backup
sudo chown tony:tony /backup
sudo mkdir -p /scripts && sudo chown tony:tony /scripts   # use the path from your task if given
```

**🧠 Beginner Breakdown:**
- `ls -ld /backup` — Lists `/backup` itself (`-d`) rather than what's inside it, in long format (`-l`) showing permissions, owner and group — handy for checking a *directory's* own permissions.
- `sudo chown tony:tony /backup` — Changes who owns `/backup` to `tony:tony`.
- `sudo mkdir -p /scripts && sudo chown tony:tony /scripts` — Creates the directory `/scripts` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

### Step 4: Passwordless SSH from tony to the backup server user (clint)

```bash
ssh-keygen -t rsa                    # Enter x3
ssh-copy-id clint@stbkp01            # lab password for clint
ssh clint@stbkp01 "ls -ld /backup"   # no password prompt = success
```

**🧠 Beginner Breakdown:**
- `ssh-keygen -t rsa` — Generates a brand-new SSH key pair: a private key that never leaves this machine, and a public key you can safely hand out. `-t rsa` just picks the key algorithm.
- `ssh-copy-id clint@stbkp01` — Copies your public key to `clint@stbkp01`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy.
- `ssh clint@stbkp01 "ls -ld /backup"` — Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session.

---

### Step 5: Create the script

```bash
cat > /scripts/ecommerce_backup.sh << 'SCRIPT'
#!/bin/bash
# Zip the site
zip -rq /backup/xfusioncorp_ecommerce.zip /var/www/html/ecommerce

# Copy to the backup server (key-based, no password, no sudo)
scp /backup/xfusioncorp_ecommerce.zip clint@stbkp01:/backup/
SCRIPT
```

**🧠 Beginner Breakdown:**
- `cat > /scripts/ecommerce_backup.sh << 'EOF' … EOF` — creates `/scripts/ecommerce_backup.sh` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `zip -rq /backup/xfusioncorp_ecommerce.zip /var/www/html/ecommerce` — Compresses a folder (recursively, `-r`) into a single `.zip` archive; `-q` just silences the normal per-file progress output.
- `scp /backup/xfusioncorp_ecommerce.zip clint@stbkp01:/backup/` — Securely copies one file to (or from) a remote server over SSH, using the same login you'd use with `ssh`.

---

### Step 6: Make executable and run it as tony

```bash
chmod +x /scripts/ecommerce_backup.sh
/scripts/ecommerce_backup.sh
```

**🧠 Beginner Breakdown:**
- `chmod +x /scripts/ecommerce_backup.sh` — Sets permissions on `/scripts/ecommerce_backup.sh` so that everyone gets execute permission added, on top of whatever they already had.
- `/scripts/ecommerce_backup.sh` — Part of this step — see the step title above for what it's doing.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh tony@stapp01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo yum install -y zip` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `ls -ld /backup` | Lists `/backup` itself (`-d`) rather than what's inside it, in long format (`-l`) showing permissions, owner and group — handy for checking a *directory's* own permissions. |
| `sudo chown tony:tony /backup` | Changes who owns `/backup` to `tony:tony`. |
| `sudo mkdir -p /scripts && sudo chown tony:tony /scripts` | Creates the directory `/scripts` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `ssh-keygen -t rsa` | Generates a brand-new SSH key pair: a private key that never leaves this machine, and a public key you can safely hand out. `-t rsa` just picks the key algorithm. |
| `ssh-copy-id clint@stbkp01` | Copies your public key to `clint@stbkp01`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy. |
| `ssh clint@stbkp01 "ls -ld /backup"` | Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session. |
| `cat > /scripts/ecommerce_backup.sh << 'EOF'` | Creates `/scripts/ecommerce_backup.sh` with the content shown in that step, in one paste. |
| `chmod +x /scripts/ecommerce_backup.sh` | Sets permissions on `/scripts/ecommerce_backup.sh` so that everyone gets execute permission added, on top of whatever they already had. |
| `/scripts/ecommerce_backup.sh` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ls -l /backup/xfusioncorp_ecommerce.zip
ssh clint@stbkp01 "ls -l /backup/xfusioncorp_ecommerce.zip"
```

**Expected Output:**

- Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

![Day 10 Verification](./screenshots/day10.png)

---

## 🔧 Troubleshooting Common Issues

- **`zip: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:**
    ```bash
    sudo yum install -y zip
    ```

- **`scp` asks for a password**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Key not set up. Run as tony on stapp01:
    ```bash
    ssh-copy-id clint@stbkp01
    ```

- **`Permission denied` writing `/backup`**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** `sudo chown tony:tony /backup`. Never put inside the script:
    ```bash
    sudo
    ```

---

## 💡 Additional Tips

- if the zip step says "Permission denied" reading the site, check the folder's permissions. Do not add `sudo` to the script.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 09](../DAY09/task-9-mariadb-troubleshooting.md)  |  [🏠 Home](../README.md)  |  [Day 11 ➡️](../DAY11/task-11-install-and-configure-tomcat-server.md)
