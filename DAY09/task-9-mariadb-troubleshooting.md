# Day 09: MariaDB Troubleshooting

| | |
|---|---|
| **Day** | 9 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

The MariaDB service on the database server has stopped working and must be brought back.

**What you need to do:**
- MariaDB is down on the DB server (stdb01). Find the cause and restore it.
- 📍 This is carried out on **`ssh peter@stdb01`, then `sudo su -`**.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: See the failure

```bash
systemctl status mariadb
journalctl -xeu mariadb | tail -40
tail -30 /var/log/mariadb/mariadb.log
```

**🧠 Beginner Breakdown:**
- `systemctl status mariadb` — Shows whether `mariadb` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves.
- `journalctl -xeu mariadb | tail -40` — Shows the detailed system log filtered to the `mariadb` service (`-u`), jumping to the end (`-e`) with extra context (`-x`). This is usually where the *real* error message is hiding, when `systemctl status` only shows a one-liner.
- `tail -30 /var/log/mariadb/mariadb.log` — Shows the last few lines of a (usually log) file; add `-f` to keep the terminal open and stream new lines as they're written.

---

### Step 2: Check the usual suspects

```bash
ls -ld /var/lib/mysql /var/run/mariadb /var/log/mariadb
ls -l /var/lib/mysql | head
df -h                                 # full disk?
ss -tlnp | grep 3306                  # port already taken?
```

**🧠 Beginner Breakdown:**
- `ls -ld /var/lib/mysql /var/run/mariadb /var/log/mariadb` — Lists `/var/lib/mysql` itself (`-d`) rather than what's inside it, in long format (`-l`) showing permissions, owner and group — handy for checking a *directory's* own permissions.
- `ls -l /var/lib/mysql | head` — Lists files in long format: permissions, owner, group, size and modification time all in one line.
- `df -h` — Shows disk space usage in human-readable units (GB/MB) instead of raw byte counts — useful when troubleshooting a service that died because its disk filled up.
- `ss -tlnp | grep 3306` — Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port.

---

### Step 3: Fix what you found (most common: wrong owner / missing dir)

```bash
mkdir -p /var/lib/mysql
chown -R mysql:mysql /var/lib/mysql
chmod 755 /var/lib/mysql
chown -R mysql:mysql /var/log/mariadb /var/run/mariadb 2>/dev/null
```

**🧠 Beginner Breakdown:**
- `mkdir -p /var/lib/mysql` — Creates the directory `/var/lib/mysql` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.
- `chown -R mysql:mysql /var/lib/mysql` — Recursively changes who owns `/var/lib/mysql` (and everything inside it) to `mysql:mysql` — the part before the colon is the owning user, the part after is the owning group.
- `chmod 755 /var/lib/mysql` — Sets permissions on `/var/lib/mysql` so that owner gets read/write/execute access; group gets read/execute access; others gets read/execute access.
- `chown -R mysql:mysql /var/log/mariadb /var/run/mariadb 2>/dev/null` — Recursively changes who owns `/var/log/mariadb` (and everything inside it) to `mysql:mysql` — the part before the colon is the owning user, the part after is the owning group.

---

### Step 4: Start and enable

```bash
systemctl start mariadb
systemctl enable mariadb
systemctl status mariadb
```

**🧠 Beginner Breakdown:**
- `systemctl start mariadb` — Starts the `mariadb` service right now.
- `systemctl enable mariadb` — Turns on automatic startup of `mariadb` at boot, without affecting whether it's running right now.
- `systemctl status mariadb` — Shows whether `mariadb` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `systemctl status mariadb` | Shows whether `mariadb` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves. |
| `journalctl -xeu mariadb \| tail -40` | Shows the detailed system log filtered to the `mariadb` service (`-u`), jumping to the end (`-e`) with extra context (`-x`). This is usually where the *real* error message is hiding, when `systemctl status` only shows a one-liner. |
| `tail -30 /var/log/mariadb/mariadb.log` | Shows the last few lines of a (usually log) file; add `-f` to keep the terminal open and stream new lines as they're written. |
| `ls -ld /var/lib/mysql /var/run/mariadb /var/log/mariadb` | Lists `/var/lib/mysql` itself (`-d`) rather than what's inside it, in long format (`-l`) showing permissions, owner and group — handy for checking a *directory's* own permissions. |
| `ls -l /var/lib/mysql \| head` | Lists files in long format: permissions, owner, group, size and modification time all in one line. |
| `df -h` | Shows disk space usage in human-readable units (GB/MB) instead of raw byte counts — useful when troubleshooting a service that died because its disk filled up. |
| `ss -tlnp \| grep 3306` | Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port. |
| `mkdir -p /var/lib/mysql` | Creates the directory `/var/lib/mysql` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `chown -R mysql:mysql /var/lib/mysql` | Recursively changes who owns `/var/lib/mysql` (and everything inside it) to `mysql:mysql` — the part before the colon is the owning user, the part after is the owning group. |
| `chmod 755 /var/lib/mysql` | Sets permissions on `/var/lib/mysql` so that owner gets read/write/execute access; group gets read/execute access; others gets read/execute access. |
| `chown -R mysql:mysql /var/log/mariadb /var/run/mariadb 2>/dev/null` | Recursively changes who owns `/var/log/mariadb` (and everything inside it) to `mysql:mysql` — the part before the colon is the owning user, the part after is the owning group. |
| `systemctl start mariadb` | Starts the `mariadb` service right now. |
| `systemctl enable mariadb` | Turns on automatic startup of `mariadb` at boot, without affecting whether it's running right now. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
mysql -e "SHOW DATABASES;"
```

**Expected Output:**

- Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

![Day 09 Verification](./screenshots/day09.png)

---

## 🔧 Troubleshooting Common Issues

- **Journal mentions permission denied on `/var/lib/mysql`**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:**
    ```bash
    chown -R mysql:mysql /var/lib/mysql
    ```

- **`Address already in use`**
  - **Why it happens:** Another process (or container) has already grabbed that network port, so the new one can't bind to it.
  - **How to fix:** Run and look for 3306. Stop whatever holds the port:
    ```bash
    ss -tlnp
    ```

- **Missing directory or `No space left on device`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Create the directory and fix ownership. Check `df -h` for a full disk.

---

## 💡 Additional Tips

- read the journal first. The fix depends on the error (permissions, missing directory, config typo in `/etc/my.cnf`, disk full).
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 08](../DAY08/task-8-install-ansible.md)  |  [🏠 Home](../README.md)  |  [Day 10 ➡️](../DAY10/task-10-linux-bash-scripts.md)
