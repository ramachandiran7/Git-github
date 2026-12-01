# Day 18: Configure LAMP server

| | |
|---|---|
| **Day** | 18 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A WordPress site is planned. Build the LAMP stack: Apache and PHP on the app servers and a MariaDB database on the database server.

**What you need to do:**
- Apache + PHP on all app servers (port `<PORT>`), MariaDB on the DB server with database `<DB_NAME>` and user `<DB_USER>`. `/var/www/html` is a shared mount.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<DB_NAME>` `<DB_PASS>` `<DB_USER>` `<PORT>` `<STAPP>` `<SUDO_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: On EACH app server (stapp01, stapp02, stapp03)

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
yum install -y httpd php php-mysqlnd php-gd php-xml php-mbstring
```

**🧠 Beginner Breakdown:**
- `yum install -y httpd php php-mysqlnd php-gd php-xml php-mbstring` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 4: Edit the configuration with sed

```bash
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
```

**🧠 Beginner Breakdown:**
- `sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

### Step 5: Start and enable the service

```bash
systemctl enable --now httpd
systemctl restart httpd
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now httpd` — `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.
- `systemctl restart httpd` — Stops and starts `httpd` again, so it picks up a configuration change you just made.

---

### Step 6: Check the network

```bash
ss -tlnp | grep <PORT>
exit; exit
```

**🧠 Beginner Breakdown:**
- `ss -tlnp | grep <PORT>` — Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port.
- `exit; exit` — Part of this step — see the step title above for what it's doing.

---

### Step 7: On the DB server

```bash
ssh peter@stdb01
```

**🧠 Beginner Breakdown:**
- `ssh peter@stdb01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 8: Switch to root

```bash
sudo su -
```

**🧠 Beginner Breakdown:**
- `sudo su -` — Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

### Step 9: Install the packages

```bash
yum install -y mariadb-server
```

**🧠 Beginner Breakdown:**
- `yum install -y mariadb-server` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 10: Start and enable the service

```bash
systemctl enable --now mariadb
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now mariadb` — `enable --now` does two things at once: turns `mariadb` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

### Step 11: Work with the database

```bash
mysql
```

**🧠 Beginner Breakdown:**
- `mysql` — Opens MariaDB/MySQL's interactive prompt as the current (root) user.

---

### Step 12: Run the SQL statements

```sql
CREATE DATABASE <DB_NAME>;
CREATE USER '<DB_USER>'@'%' IDENTIFIED BY '<DB_PASS>';
GRANT ALL PRIVILEGES ON <DB_NAME>.* TO '<DB_USER>'@'%';
FLUSH PRIVILEGES;
EXIT;
```

**🧠 Beginner Breakdown:**
- `CREATE DATABASE <DB_NAME>` — Creates an empty database with the given name, ready for tables to be added to it.
- `GRANT ALL PRIVILEGES ON <DB_NAME>.* TO '<DB_USER>'@'%'` — Gives that user full rights over every table in the named database (but not other databases on the same server).
- `FLUSH PRIVILEGES` — Tells MySQL/MariaDB to reload its privilege tables immediately, so the grant you just ran takes effect without needing to restart the service.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y httpd php php-mysqlnd php-gd php-xml php-mbstring` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |
| `systemctl enable --now httpd` | `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `systemctl restart httpd` | Stops and starts `httpd` again, so it picks up a configuration change you just made. |
| `ss -tlnp \| grep <PORT>` | Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port. |
| `exit; exit` | Part of this step — see the step title above for what it's doing. |
| `ssh peter@stdb01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `yum install -y mariadb-server` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `systemctl enable --now mariadb` | `enable --now` does two things at once: turns `mariadb` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `mysql` | Opens MariaDB/MySQL's interactive prompt as the current (root) user. |
| `CREATE DATABASE <DB_NAME>` | Creates an empty database with the given name, ready for tables to be added to it. |
| `GRANT ALL PRIVILEGES ON <DB_NAME>.* TO '<DB_USER>'@'%'` | Gives that user full rights over every table in the named database (but not other databases on the same server). |
| `FLUSH PRIVILEGES` | Tells MySQL/MariaDB to reload its privilege tables immediately, so the grant you just ran takes effect without needing to restart the service. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- open the LBR's **App** button: it should show a database connection success message with the username.

---

## 📸 Screenshot Verification

![Day 18 Verification](./screenshots/day18.png)

---

## 🔧 Troubleshooting Common Issues

- **App page says database connection failed**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The user or host is wrong. Create it as `'<DB_USER>'@'%'` and run `FLUSH PRIVILEGES;`.

- **Apache does not listen on the new port**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Edit `Listen`, then:
    ```bash
    systemctl restart httpd
    ```

- **`Access denied for user`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Password mismatch. Re-create the user with the task's password.

---

## 💡 Additional Tips

- the user host must be `'%'` (or the app servers' IPs) because connections come from other machines.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 17](../DAY17/task-17-install-and-configure-postgresql.md)  |  [🏠 Home](../README.md)  |  [Day 19 ➡️](../DAY19/task-19-install-and-configure-web-application.md)
