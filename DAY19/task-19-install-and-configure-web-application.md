# Day 19: Install and Configure Web Application

| | |
|---|---|
| **Day** | 19 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

Two static websites must be served from one Apache server on a custom port.

**What you need to do:**
- On `<APP_SERVER>` serve `/home/thor/blog` and `/home/thor/cluster` at `http://localhost:<PORT>/blog/` and `/cluster/`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>` `<PORT>` `<STAPP>` `<SUDO_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: FROM JUMP HOST: copy both sites

```bash
scp -r /home/thor/blog /home/thor/cluster <SUDO_USER>@<STAPP>:/tmp/
```

**🧠 Beginner Breakdown:**
- `scp -r /home/thor/blog /home/thor/cluster <SUDO_USER>@<STAPP>:/tmp/` — Securely copies a whole folder to (or from) a remote server over SSH, recursively (`-r`), using the same login you'd use with `ssh`.

---

### Step 2: On the app server

```bash
ssh <SUDO_USER>@<STAPP>
```

**🧠 Beginner Breakdown:**
- `ssh <SUDO_USER>@<STAPP>` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 3: Switch to root

```bash
sudo su -
```

**🧠 Beginner Breakdown:**
- `sudo su -` — Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

### Step 4: Install the packages

```bash
yum install -y httpd
```

**🧠 Beginner Breakdown:**
- `yum install -y httpd` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 5: Edit the configuration with sed

```bash
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
```

**🧠 Beginner Breakdown:**
- `sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

### Step 6: Put the sites under the document root, so the URL paths match

```bash
cp -r /tmp/blog    /var/www/html/blog
cp -r /tmp/cluster /var/www/html/cluster
chmod -R 755 /var/www/html/blog /var/www/html/cluster
```

**🧠 Beginner Breakdown:**
- `cp -r /tmp/blog    /var/www/html/blog` — Copies a whole folder, contents and all (`-r` = recursive).
- `cp -r /tmp/cluster /var/www/html/cluster` — same idea as the line above, just for a different value.
- `chmod -R 755 /var/www/html/blog /var/www/html/cluster` — Recursively (`-R`, so every file and folder underneath too) sets permissions on `/var/www/html/blog`: owner gets read/write/execute access; group gets read/execute access; others gets read/execute access.

---

### Step 7: Start and enable the service

```bash
systemctl enable --now httpd
systemctl restart httpd
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now httpd` — `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.
- `systemctl restart httpd` — Stops and starts `httpd` again, so it picks up a configuration change you just made.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `scp -r /home/thor/blog /home/thor/cluster <SUDO_USER>@<STAPP>:/tmp/` | Securely copies a whole folder to (or from) a remote server over SSH, recursively (`-r`), using the same login you'd use with `ssh`. |
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y httpd` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |
| `cp -r /tmp/blog    /var/www/html/blog` | Copies a whole folder, contents and all (`-r` = recursive). |
| `cp -r /tmp/cluster /var/www/html/cluster` | Copies a whole folder, contents and all (`-r` = recursive). |
| `chmod -R 755 /var/www/html/blog /var/www/html/cluster` | Recursively (`-R`, so every file and folder underneath too) sets permissions on `/var/www/html/blog`: owner gets read/write/execute access; group gets read/execute access; others gets read/execute access. |
| `systemctl enable --now httpd` | `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `systemctl restart httpd` | Stops and starts `httpd` again, so it picks up a configuration change you just made. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://localhost:<PORT>/blog/
curl http://localhost:<PORT>/cluster/
```

**Expected Output:**

- **on the server:**

---

## 📸 Screenshot Verification

![Day 19 Verification](./screenshots/day19.png)

---

## 🔧 Troubleshooting Common Issues

- **404 on `/blog/`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The folder is not under `/var/www/html`. Run `ls /var/www/html`.

- **403 Forbidden**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:**
    ```bash
    chmod -R 755 /var/www/html/blog /var/www/html/cluster
    ```

- **`Connection refused`**
  - **Why it happens:** Nothing is listening on that port yet — usually because the service is stopped, or set up to listen on a different port.
  - **How to fix:** Check the `Listen` line and that httpd is running.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 18](../DAY18/task-18-configure-lamp-server.md)  |  [🏠 Home](../README.md)  |  [Day 20 ➡️](../DAY20/task-20-configure-nginx-php-fpm-using-unix-socket.md)
