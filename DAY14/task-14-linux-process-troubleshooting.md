# Day 14: Linux Process Troubleshooting

| | |
|---|---|
| **Day** | 14 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Apache is down on one of the app servers. Find out why and get it running again on the expected port.

**What you need to do:**
- One app server's Apache is down. Make Apache run on port `<PORT>` on all app servers.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<PORT>` `<STAPP>` `<SUDO_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: From jump host: find the broken one

```bash
curl -I http://stapp01:<PORT>
curl -I http://stapp02:<PORT>
curl -I http://stapp03:<PORT>
```

**🧠 Beginner Breakdown:**
- `curl -I http://stapp01:<PORT>` — Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page.
- `curl -I http://stapp02:<PORT>` — same idea as the line above, just for a different value.
- `curl -I http://stapp03:<PORT>` — same idea as the line above, just for a different value.

---

### Step 2: On the failing server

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

### Step 4: Check the service

```bash
systemctl status httpd
journalctl -xeu httpd | tail -30
```

**🧠 Beginner Breakdown:**
- `systemctl status httpd` — Shows whether `httpd` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves.
- `journalctl -xeu httpd | tail -30` — Shows the detailed system log filtered to the `httpd` service (`-u`), jumping to the end (`-e`) with extra context (`-x`). This is usually where the *real* error message is hiding, when `systemctl status` only shows a one-liner.

---

### Step 5: Test the configuration

```bash
httpd -t                                           # config errors
```

**🧠 Beginner Breakdown:**
- `httpd -t` — Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

### Step 6: Check the current state

```bash
grep -n '^Listen' /etc/httpd/conf/httpd.conf
```

**🧠 Beginner Breakdown:**
- `grep -n '^Listen' /etc/httpd/conf/httpd.conf` — Part of this step — see the step title above for what it's doing.

---

### Step 7: Check the network

```bash
ss -tlnp | grep <PORT>                             # port conflict?
```

**🧠 Beginner Breakdown:**
- `ss -tlnp | grep <PORT>` — Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port.

---

### Step 8: Fixes

```bash
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
systemctl stop sendmail 2>/dev/null; systemctl disable sendmail 2>/dev/null   # if it holds the port
systemctl enable --now httpd
systemctl restart httpd
```

**🧠 Beginner Breakdown:**
- `sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.
- `systemctl stop sendmail 2>/dev/null; systemctl disable sendmail 2>/dev/null` — Stops the `sendmail` service.
- `systemctl enable --now httpd` — `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.
- `systemctl restart httpd` — Stops and starts `httpd` again, so it picks up a configuration change you just made.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `curl -I http://stapp01:<PORT>` | Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page. |
| `curl -I http://stapp02:<PORT>` | Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page. |
| `curl -I http://stapp03:<PORT>` | Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page. |
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `systemctl status httpd` | Shows whether `httpd` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves. |
| `journalctl -xeu httpd \| tail -30` | Shows the detailed system log filtered to the `httpd` service (`-u`), jumping to the end (`-e`) with extra context (`-x`). This is usually where the *real* error message is hiding, when `systemctl status` only shows a one-liner. |
| `httpd -t` | Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start. |
| `grep -n '^Listen' /etc/httpd/conf/httpd.conf` | Part of this step — see the step title above for what it's doing. |
| `ss -tlnp \| grep <PORT>` | Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port. |
| `sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |
| `systemctl stop sendmail 2>/dev/null; systemctl disable sendmail 2>/dev/null` | Stops the `sendmail` service. |
| `systemctl enable --now httpd` | `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `systemctl restart httpd` | Stops and starts `httpd` again, so it picks up a configuration change you just made. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl -I http://stapp01:<PORT>; curl -I http://stapp02:<PORT>; curl -I http://stapp03:<PORT>
```

**Expected Output:**

- Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

![Day 14 Verification](./screenshots/day14.png)

---

## 🔧 Troubleshooting Common Issues

- **`httpd -t` reports a syntax error**
  - **Why it happens:** There's a small typo, or a misplaced character, somewhere in the configuration.
  - **How to fix:** Fix the line it names, then restart.

- **`Address already in use`**
  - **Why it happens:** Another process (or container) has already grabbed that network port, so the new one can't bind to it.
  - **How to fix:** Stop the conflicting service. Avoid `kill -9` on managed services.

- **Other servers use a different port**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check `grep ^Listen /etc/httpd/conf/httpd.conf` on all three.

---

## 💡 Additional Tips

- prefer `systemctl stop <service>` over `kill -9`. Check the other two servers also listen on `<PORT>`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 13](../DAY13/task-13-iptables-installation-and-configuration.md)  |  [🏠 Home](../README.md)  |  [Day 15 ➡️](../DAY15/task-15-terraform-aws-cloud.md)
