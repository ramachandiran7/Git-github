# Day 15: **Terraform & AWS Cloud**

| | |
|---|---|
| **Day** | 15 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

The team wants a site served over HTTPS using Nginx and a self-signed certificate.

**What you need to do:**
- On `<APP_SERVER>` install Nginx, use `/tmp/nautilus.crt` and `/tmp/nautilus.key`, serve `index.html` containing `Welcome!`, test with `curl -Ik https://<APP_IP>/`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_IP>` `<APP_SERVER>` `<STAPP>` `<SUDO_USER>`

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
yum install -y nginx
```

**🧠 Beginner Breakdown:**
- `yum install -y nginx` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 4: Put the cert and key in a proper place

```bash
mkdir -p /etc/nginx/ssl
mv /tmp/nautilus.crt /etc/nginx/ssl/
mv /tmp/nautilus.key /etc/nginx/ssl/
chmod 600 /etc/nginx/ssl/nautilus.key
```

**🧠 Beginner Breakdown:**
- `mkdir -p /etc/nginx/ssl` — Creates the directory `/etc/nginx/ssl` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.
- `mv /tmp/nautilus.crt /etc/nginx/ssl/` — Part of this step — see the step title above for what it's doing.
- `mv /tmp/nautilus.key /etc/nginx/ssl/` — same idea as the line above, just for a different value.
- `chmod 600 /etc/nginx/ssl/nautilus.key` — Sets permissions on `/etc/nginx/ssl/nautilus.key` so that owner gets read/write access; group gets no access; others gets no access.

---

### Step 5: Find the document root

```bash
grep -n 'root' /etc/nginx/nginx.conf          # usually /usr/share/nginx/html
```

**🧠 Beginner Breakdown:**
- `grep -n 'root' /etc/nginx/nginx.conf` — Usually /usr/share/nginx/html (as the inline note says).

---

### Step 6: Create the page

```bash
echo "Welcome!" > /usr/share/nginx/html/index.html
```

**🧠 Beginner Breakdown:**
- `echo "Welcome!" > /usr/share/nginx/html/index.html` — Part of this step — see the step title above for what it's doing.

---

### Step 7: SSL server block

```bash
cat > /etc/nginx/conf.d/ssl.conf << 'CONF'
server {
    listen 443 ssl;
    server_name _;
    ssl_certificate     /etc/nginx/ssl/nautilus.crt;
    ssl_certificate_key /etc/nginx/ssl/nautilus.key;
    root  /usr/share/nginx/html;
    index index.html;
}
CONF
```

**🧠 Beginner Breakdown:**
- `cat > /etc/nginx/conf.d/ssl.conf << 'EOF' … EOF` — creates `/etc/nginx/conf.d/ssl.conf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

### Step 8: Test the config, then start

```bash
nginx -t
systemctl enable --now nginx
systemctl restart nginx
```

**🧠 Beginner Breakdown:**
- `nginx -t` — Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.
- `systemctl enable --now nginx` — `enable --now` does two things at once: turns `nginx` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.
- `systemctl restart nginx` — Stops and starts `nginx` again, so it picks up a configuration change you just made.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y nginx` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `mkdir -p /etc/nginx/ssl` | Creates the directory `/etc/nginx/ssl` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `mv /tmp/nautilus.crt /etc/nginx/ssl/` | Part of this step — see the step title above for what it's doing. |
| `mv /tmp/nautilus.key /etc/nginx/ssl/` | Part of this step — see the step title above for what it's doing. |
| `chmod 600 /etc/nginx/ssl/nautilus.key` | Sets permissions on `/etc/nginx/ssl/nautilus.key` so that owner gets read/write access; group gets no access; others gets no access. |
| `grep -n 'root' /etc/nginx/nginx.conf` | Usually /usr/share/nginx/html (as the inline note says). |
| `echo "Welcome!" > /usr/share/nginx/html/index.html` | Part of this step — see the step title above for what it's doing. |
| `cat > /etc/nginx/conf.d/ssl.conf << 'EOF'` | Creates `/etc/nginx/conf.d/ssl.conf` with the content shown in that step, in one paste. |
| `nginx -t` | Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start. |
| `systemctl enable --now nginx` | `enable --now` does two things at once: turns `nginx` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `systemctl restart nginx` | Stops and starts `nginx` again, so it picks up a configuration change you just made. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl -Ik https://<APP_IP>/                   # HTTP/1.1 200 OK   (-k = accept self-signed)
curl -k https://<APP_IP>/                    # Welcome!
```

**Expected Output:**

- HTTP/1.1 200 OK   (-k = accept self-signed).
- Welcome!.
- **from jump host:**

---

## 📸 Screenshot Verification

![Day 15 Verification](./screenshots/day15.png)

---

## 🔧 Troubleshooting Common Issues

- **`nginx -t`: cannot load certificate**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Wrong path or file name. `ls -l /etc/nginx/ssl/` and fix the config.

- **`Connection refused` on 443**
  - **Why it happens:** Nothing is listening on that port yet — usually because the service is stopped, or set up to listen on a different port.
  - **How to fix:** Not listening. must show 443. Check the `listen 443 ssl;` line:
    ```bash
    ss -tlnp
    ```

- **curl: certificate problem**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The certificate is self-signed. Use (or `-Ik`):
    ```bash
    curl -k
    ```

---

## 💡 Additional Tips

- get the IP with `getent hosts <STAPP>` on the jump host. `nginx -t` must say "syntax is ok".
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 14](../DAY14/task-14-linux-process-troubleshooting.md)  |  [🏠 Home](../README.md)  |  [Day 16 ➡️](../DAY16/task-16-install-and-configure-nginx-as-an-lbr.md)
