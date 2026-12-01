# Day 20: Configure Nginx + PHP-FPM Using Unix Socket

| | |
|---|---|
| **Day** | 20 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

An application needs Nginx and PHP-FPM 8.3 working together through a Unix socket.

**What you need to do:**
- On `<APP_SERVER>`: Nginx on port `<PORT>` with root `/var/www/html`, PHP-FPM 8.3 on socket `/var/run/php-fpm/default.sock`, test `curl http://<STAPP>:<PORT>/index.php`. Do not modify `index.php` / `info.php`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>` `<PORT>` `<STAPP>` `<SUDO_USER>`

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

### Step 3: Check the current state

```bash
cat /etc/os-release                           # note the major version (8 / 9)
```

**🧠 Beginner Breakdown:**
- `cat /etc/os-release` — Note the major version (8 / 9) (as the inline note says).

---

### Step 4: Install Nginx

```bash
yum install -y nginx
```

**🧠 Beginner Breakdown:**
- `yum install -y nginx` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 5: Install PHP 8.3 from the Remi repo (replace 9 with your OS major version)

```bash
dnf install -y epel-release
dnf install -y https://rpms.remirepo.net/enterprise/remi-release-9.rpm
dnf module reset php -y
dnf module enable php:remi-8.3 -y
dnf install -y php-fpm php-cli php-mysqlnd php-mbstring php-xml
```

**🧠 Beginner Breakdown:**
- `dnf install -y epel-release` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.
- `dnf install -y https://rpms.remirepo.net/enterprise/remi-release-9.rpm` — same idea as the line above, just for a different value.
- `dnf module reset php -y` — Manages alternate package *streams* (different versions of the same software, like PHP 7 vs 8) that dnf keeps side by side.
- `dnf module enable php:remi-8.3 -y` — same idea as the line above, just for a different value.
- `dnf install -y php-fpm php-cli php-mysqlnd php-mbstring php-xml` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 6: Check PHP

```bash
php -v                                        # 8.3.x
```

**🧠 Beginner Breakdown:**
- `php -v` — 8.3.x (as the inline note says).

---

### Configure PHP-FPM

### Step 7: Configure PHP-FPM

```bash
vi /etc/php-fpm.d/www.conf
```

**🧠 Beginner Breakdown:**
- `vi /etc/php-fpm.d/www.conf` — Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

### Step 8: Set these lines (find and replace the existing ones)

```ini
user = nginx
group = nginx
listen = /var/run/php-fpm/default.sock
listen.owner = nginx
listen.group = nginx
listen.mode = 0660
```

**🧠 Beginner Breakdown:**
- Each line is one host. `ansible_host` is the address to connect to, `ansible_user` is the SSH login, `ansible_ssh_pass` is its password (only spelled out here because lab passwords are short-lived — real environments use SSH keys instead), and `ansible_ssh_common_args` passes an extra SSH option that skips the "are you sure you want to connect" host-key prompt, since these are throwaway lab servers.

---

### Step 9: Create the directory

```bash
mkdir -p /var/run/php-fpm
```

**🧠 Beginner Breakdown:**
- `mkdir -p /var/run/php-fpm` — Creates the directory `/var/run/php-fpm` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

### Step 10: Set the ownership

```bash
chown nginx:nginx /var/run/php-fpm
```

**🧠 Beginner Breakdown:**
- `chown nginx:nginx /var/run/php-fpm` — Changes who owns `/var/run/php-fpm` to `nginx:nginx`.

---

### Configure Nginx

### Step 11: Configure Nginx

```bash
vi /etc/nginx/nginx.conf
```

**🧠 Beginner Breakdown:**
- `vi /etc/nginx/nginx.conf` — Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

### Step 12: Inside the `server { ... }` block

```nginx
    listen       <PORT>;
    listen       [::]:<PORT>;
    root         /var/www/html;
    index        index.php index.html;

    location ~ \.php$ {
        fastcgi_pass   unix:/var/run/php-fpm/default.sock;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }
```

**🧠 Beginner Breakdown:**
- `fastcgi_pass unix:/path.sock;` hands off any request matching this block to PHP-FPM over that socket, instead of Nginx trying to serve the `.php` file as a static file (which would just show you the raw source code).
- `listen` sets which port (and, with `ssl`, whether TLS is required) this server block answers requests on.
- `root` is the folder on disk that URL paths get resolved against when Nginx looks for a file to serve.

---

### Step 13: Test the configuration

```bash
nginx -t
```

**🧠 Beginner Breakdown:**
- `nginx -t` — Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

### Step 14: Start and enable the service

```bash
systemctl enable --now php-fpm
systemctl enable --now nginx
systemctl restart php-fpm nginx
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now php-fpm` — `enable --now` does two things at once: turns `php-fpm` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.
- `systemctl enable --now nginx` — `enable --now` does two things at once: turns `nginx` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.
- `systemctl restart php-fpm nginx` — Stops and starts `php-fpm` again, so it picks up a configuration change you just made.

---

### Step 15: Check the current state

```bash
ls -l /var/run/php-fpm/default.sock           # socket exists
```

**🧠 Beginner Breakdown:**
- `ls -l /var/run/php-fpm/default.sock` — Lists files in long format: permissions, owner, group, size and modification time all in one line.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `cat /etc/os-release` | Note the major version (8 / 9) (as the inline note says). |
| `yum install -y nginx` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `dnf install -y epel-release` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `dnf install -y https://rpms.remirepo.net/enterprise/remi-release-9.rpm` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `dnf module reset php -y` | Manages alternate package *streams* (different versions of the same software, like PHP 7 vs 8) that dnf keeps side by side. |
| `dnf module enable php:remi-8.3 -y` | Manages alternate package *streams* (different versions of the same software, like PHP 7 vs 8) that dnf keeps side by side. |
| `dnf install -y php-fpm php-cli php-mysqlnd php-mbstring php-xml` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `php -v` | 8.3.x (as the inline note says). |
| `vi /etc/php-fpm.d/www.conf` | Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.) |
| `mkdir -p /var/run/php-fpm` | Creates the directory `/var/run/php-fpm` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `chown nginx:nginx /var/run/php-fpm` | Changes who owns `/var/run/php-fpm` to `nginx:nginx`. |
| `vi /etc/nginx/nginx.conf` | Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.) |
| `server { ... }  (Nginx config)` | The Nginx server block this step adds — see the Beginner Breakdown under the step for what each directive in it does. |
| `nginx -t` | Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start. |
| `systemctl enable --now php-fpm` | `enable --now` does two things at once: turns `php-fpm` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `systemctl enable --now nginx` | `enable --now` does two things at once: turns `nginx` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `systemctl restart php-fpm nginx` | Stops and starts `php-fpm` again, so it picks up a configuration change you just made. |
| `ls -l /var/run/php-fpm/default.sock` | Lists files in long format: permissions, owner, group, size and modification time all in one line. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://<STAPP>:<PORT>/index.php
```

**Expected Output:**

- **from jump host:**

---

## 📸 Screenshot Verification

![Day 20 Verification](./screenshots/day20.png)

---

## 🔧 Troubleshooting Common Issues

- **502 Bad Gateway**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Socket path or permissions are wrong. `/var/run/php-fpm/default.sock` must exist and be owned by nginx.

- **`File not found.`**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** `root` or `SCRIPT_FILENAME` is wrong in the Nginx PHP block.

- **`php-fpm` will not start**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `mkdir -p /var/run/php-fpm`, then read:
    ```bash
    journalctl -xeu php-fpm
    ```

---

## 💡 Additional Tips

- a 502 error usually means the socket path or owner/group is wrong, or php-fpm is not running. Check `journalctl -xeu php-fpm`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 19](../DAY19/task-19-install-and-configure-web-application.md)  |  [🏠 Home](../README.md)  |  [Day 21 ➡️](../DAY21/task-21-set-up-git-repository-on-storage-server.md)
