# Day 16: Install and Configure Nginx as an LBR

| | |
|---|---|
| **Day** | 16 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

Traffic to the application must be shared across all app servers by an Nginx load balancer.

**What you need to do:**
- On `stlb01` install Nginx and load balance across all three app servers in `/etc/nginx/nginx.conf`. Do not change Apache's port.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APACHE_PORT>`

---

## ✅ Step-by-Step Solution

### Step 1: Find Apache's port and make sure Apache runs on every app server

```bash
ssh tony@stapp01 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'
ssh steve@stapp02 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'
ssh banner@stapp03 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'
# Start any that are inactive:  sudo systemctl enable --now httpd
```

**🧠 Beginner Breakdown:**
- `ssh tony@stapp01 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'` — Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session.
- `ssh steve@stapp02 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'` — same idea as the line above, just for a different value.
- `ssh banner@stapp03 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'` — same idea as the line above, just for a different value.

---

### Step 2: On the LBR

```bash
ssh loki@stlb01
```

**🧠 Beginner Breakdown:**
- `ssh loki@stlb01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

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
yum install -y nginx
```

**🧠 Beginner Breakdown:**
- `yum install -y nginx` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 5: Open the file for editing

```bash
vi /etc/nginx/nginx.conf
```

**🧠 Beginner Breakdown:**
- `vi /etc/nginx/nginx.conf` — Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

### Inside the `http { ... }` block add the upstream, and point the existing `server` block at it

### Step 6: Inside the `http { ... }` block add the upstream, and point the existing `server` block at it

```nginx
http {
    upstream app_servers {
        server stapp01:<APACHE_PORT>;
        server stapp02:<APACHE_PORT>;
        server stapp03:<APACHE_PORT>;
    }

    server {
        listen 80;
        server_name stlb01;

        location / {
            proxy_pass http://app_servers;
        }
    }
}
```

**🧠 Beginner Breakdown:**
- `upstream NAME { server host:port; ... }` defines a named pool of backend servers; `proxy_pass http://NAME;` inside a `location` block then forwards matching requests to that pool (round-robin by default) — this is what actually makes Nginx act as a load balancer here.
- `listen` sets which port (and, with `ssl`, whether TLS is required) this server block answers requests on.

---

### Step 7: Test the configuration

Remove or replace the default `location / { }` so there is only one.

```bash
nginx -t
```

**🧠 Beginner Breakdown:**
- `nginx -t` — Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

### Step 8: Start and enable the service

```bash
systemctl enable --now nginx
systemctl restart nginx
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now nginx` — `enable --now` does two things at once: turns `nginx` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.
- `systemctl restart nginx` — Stops and starts `nginx` again, so it picks up a configuration change you just made.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh tony@stapp01 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'` | Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session. |
| `ssh steve@stapp02 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'` | Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session. |
| `ssh banner@stapp03 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'` | Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session. |
| `ssh loki@stlb01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y nginx` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `vi /etc/nginx/nginx.conf` | Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.) |
| `server { ... }  (Nginx config)` | The Nginx server block this step adds — see the Beginner Breakdown under the step for what each directive in it does. |
| `nginx -t` | Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start. |
| `systemctl enable --now nginx` | `enable --now` does two things at once: turns `nginx` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `systemctl restart nginx` | Stops and starts `nginx` again, so it picks up a configuration change you just made. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- `curl http://stlb01` from the jump host, and click the lab's **StaticApp** button.

---

## 📸 Screenshot Verification

![Day 16 Verification](./screenshots/day16.png)

---

## 🔧 Troubleshooting Common Issues

- **502 Bad Gateway**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** An app server's Apache is down or the port is wrong. Check and the Listen port on each server:
    ```bash
    systemctl is-active httpd
    ```

- **Default Nginx page still shows**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The default `server` block was not changed. Make `location /` use `proxy_pass`.

- **`nginx -t`: upstream directive not allowed here**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `upstream` must be inside the `http { }` block.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 15](../DAY15/task-15-terraform-aws-cloud.md)  |  [🏠 Home](../README.md)  |  [Day 17 ➡️](../DAY17/task-17-install-and-configure-postgresql.md)
