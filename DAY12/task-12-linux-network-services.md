# Day 12: Linux Network Services

| | |
|---|---|
| **Day** | 12 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

The monitoring tool reports that Apache on an app server cannot be reached on its port. Find the cause and fix it.

**What you need to do:**
- Apache on `<APP_SERVER>` is not reachable on port `<PORT>`. Find and fix it, without weakening security.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>` `<PORT>` `<STAPP>` `<SUDO_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: From jump host: confirm the symptom

```bash
curl -I http://<STAPP>:<PORT>
telnet <STAPP> <PORT>                # (or: nc -zv <STAPP> <PORT>)
```

**🧠 Beginner Breakdown:**
- `curl -I http://<STAPP>:<PORT>` — Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page.
- `telnet <STAPP> <PORT>` — Part of this step — see the step title above for what it's doing.

---

### Step 2: On the server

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
```

**🧠 Beginner Breakdown:**
- `systemctl status httpd` — Shows whether `httpd` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves.

---

### Step 5: Check the current state

```bash
grep -n '^Listen' /etc/httpd/conf/httpd.conf     # must be: Listen <PORT>
```

**🧠 Beginner Breakdown:**
- `grep -n '^Listen' /etc/httpd/conf/httpd.conf` — Must be: Listen <PORT> (as the inline note says).

---

### Step 6: Test the configuration

```bash
httpd -t                                          # config syntax OK?
```

**🧠 Beginner Breakdown:**
- `httpd -t` — Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

### Step 7: Check the network

```bash
ss -tulnp | grep <PORT>                           # who holds the port?
```

**🧠 Beginner Breakdown:**
- `ss -tulnp | grep <PORT>` — Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port.

---

### Fix whichever applies

### Step 8: Option A: Another service holds the port (often sendmail/postfix)

```bash
systemctl stop sendmail && systemctl disable sendmail
```

**🧠 Beginner Breakdown:**
- `systemctl stop sendmail && systemctl disable sendmail` — Stops the `sendmail` service.

---

### Step 9: Option B: Wrong Listen line

```bash
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
```

**🧠 Beginner Breakdown:**
- `sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

### Step 10: Option C: Apache simply stopped

```bash
systemctl enable --now httpd
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now httpd` — `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

### Step 11: Option D: Firewall blocks the port: ADD a rule, do not flush the firewall

```bash
iptables -L INPUT -n --line-numbers
iptables -I INPUT -p tcp --dport <PORT> -j ACCEPT
iptables-save > /etc/sysconfig/iptables    # make it persistent
```

**🧠 Beginner Breakdown:**
- `iptables -L INPUT -n --line-numbers` — Lists every rule currently in the INPUT chain, with numeric addresses (`-n`) and a position number next to each (`--line-numbers`) — you need those position numbers to insert a new rule in the right place.
- `iptables -I INPUT -p tcp --dport <PORT> -j ACCEPT` — Inserts (`-I`) a new firewall rule into the INPUT chain at the very top. `-p tcp --dport <port>` matches traffic for that protocol and port, an optional `-s <ip>` narrows it to one source address, and `-j ACCEPT` means matching traffic gets allowed through. Rules are checked top-to-bottom, so *where* you insert a rule matters as much as the rule itself.
- `iptables-save > /etc/sysconfig/iptables` — Writes the firewall rules currently loaded in memory out to a file, so they get reapplied automatically on the next boot — without this, your rules vanish the moment the server restarts.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `curl -I http://<STAPP>:<PORT>` | Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page. |
| `telnet <STAPP> <PORT>` | Part of this step — see the step title above for what it's doing. |
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `systemctl status httpd` | Shows whether `httpd` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves. |
| `grep -n '^Listen' /etc/httpd/conf/httpd.conf` | Must be: Listen <PORT> (as the inline note says). |
| `httpd -t` | Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start. |
| `ss -tulnp \| grep <PORT>` | Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port. |
| `systemctl stop sendmail && systemctl disable sendmail` | Stops the `sendmail` service. |
| `sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |
| `systemctl enable --now httpd` | `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `iptables -L INPUT -n --line-numbers` | Lists every rule currently in the INPUT chain, with numeric addresses (`-n`) and a position number next to each (`--line-numbers`) — you need those position numbers to insert a new rule in the right place. |
| `iptables -I INPUT -p tcp --dport <PORT> -j ACCEPT` | Inserts (`-I`) a new firewall rule into the INPUT chain at the very top. `-p tcp --dport <port>` matches traffic for that protocol and port, an optional `-s <ip>` narrows it to one source address, and `-j ACCEPT` means matching traffic gets allowed through. Rules are checked top-to-bottom, so *where* you insert a rule matters as much as the rule itself. |
| `iptables-save > /etc/sysconfig/iptables` | Writes the firewall rules currently loaded in memory out to a file, so they get reapplied automatically on the next boot — without this, your rules vanish the moment the server restarts. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl -I http://<STAPP>:<PORT>              # HTTP/1.1 200 OK
```

**Expected Output:**

- HTTP/1.1 200 OK.
- **from jump host:**

---

## 📸 Screenshot Verification

![Day 12 Verification](./screenshots/day12.png)

---

## 🔧 Troubleshooting Common Issues

- **`Connection refused`**
  - **Why it happens:** Nothing is listening on that port yet — usually because the service is stopped, or set up to listen on a different port.
  - **How to fix:** Apache is stopped:
    ```bash
    systemctl enable --now httpd
    ```

- **httpd fails with `Address already in use`**
  - **Why it happens:** Another process (or container) has already grabbed that network port, so the new one can't bind to it.
  - **How to fix:** Another service owns the port. Stop and disable it (often sendmail).

- **Works on the server, fails from the jump host**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Firewall. Insert an ACCEPT rule for the port and save the rules.

---

## 💡 Additional Tips

- `-I` inserts at the top so the rule lands above any REJECT rule.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 11](../DAY11/task-11-install-and-configure-tomcat-server.md)  |  [🏠 Home](../README.md)  |  [Day 13 ➡️](../DAY13/task-13-iptables-installation-and-configuration.md)
