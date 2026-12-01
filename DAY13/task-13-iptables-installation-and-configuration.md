# Day 13: IPtables Installation And Configuration

| | |
|---|---|
| **Day** | 13 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

To harden the app servers, only the load balancer may reach Apache's port. All other traffic must be dropped.

**What you need to do:**
- Install iptables on all app servers. Block `<PORT>` for everyone except the load balancer `<LBR_IP>`. Rules must survive reboot.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<LBR_IP>` `<PORT>` `<STAPP>` `<SUDO_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Find the LBR IP (from jump host)

```bash
getent hosts stlb01
```

**🧠 Beginner Breakdown:**
- `getent hosts stlb01` — Resolves a hostname to its IP address using whatever name resolution the system has configured (usually `/etc/hosts` in these labs).

---

### Step 2: On EACH app server (stapp01, stapp02, stapp03)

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
yum install -y iptables iptables-services
```

**🧠 Beginner Breakdown:**
- `yum install -y iptables iptables-services` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 5: Start and enable the service

```bash
systemctl enable --now iptables
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now iptables` — `enable --now` does two things at once: turns `iptables` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

### Step 6: Order matters: ACCEPT first, DROP second

```bash
iptables -I INPUT 1 -p tcp -s <LBR_IP> --dport <PORT> -j ACCEPT
iptables -I INPUT 2 -p tcp --dport <PORT> -j DROP
```

**🧠 Beginner Breakdown:**
- `iptables -I INPUT 1 -p tcp -s <LBR_IP> --dport <PORT> -j ACCEPT` — Inserts (`-I`) a new firewall rule into the INPUT chain at position 1. `-p tcp --dport <port>` matches traffic for that protocol and port, an optional `-s <ip>` narrows it to one source address, and `-j ACCEPT` means matching traffic gets allowed through. Rules are checked top-to-bottom, so *where* you insert a rule matters as much as the rule itself.
- `iptables -I INPUT 2 -p tcp --dport <PORT> -j DROP` — Inserts (`-I`) a new firewall rule into the INPUT chain at position 2. `-p tcp --dport <port>` matches traffic for that protocol and port, an optional `-s <ip>` narrows it to one source address, and `-j DROP` means matching traffic gets silently discarded. Rules are checked top-to-bottom, so *where* you insert a rule matters as much as the rule itself.

---

### Step 7: Persist

```bash
service iptables save || iptables-save > /etc/sysconfig/iptables
```

**🧠 Beginner Breakdown:**
- `service iptables save || iptables-save > /etc/sysconfig/iptables` — The CentOS/RHEL shortcut for the same thing `iptables-save` does: persists the current rules to disk.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `getent hosts stlb01` | Resolves a hostname to its IP address using whatever name resolution the system has configured (usually `/etc/hosts` in these labs). |
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y iptables iptables-services` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `systemctl enable --now iptables` | `enable --now` does two things at once: turns `iptables` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `iptables -I INPUT 1 -p tcp -s <LBR_IP> --dport <PORT> -j ACCEPT` | Inserts (`-I`) a new firewall rule into the INPUT chain at position 1. `-p tcp --dport <port>` matches traffic for that protocol and port, an optional `-s <ip>` narrows it to one source address, and `-j ACCEPT` means matching traffic gets allowed through. Rules are checked top-to-bottom, so *where* you insert a rule matters as much as the rule itself. |
| `iptables -I INPUT 2 -p tcp --dport <PORT> -j DROP` | Inserts (`-I`) a new firewall rule into the INPUT chain at position 2. `-p tcp --dport <port>` matches traffic for that protocol and port, an optional `-s <ip>` narrows it to one source address, and `-j DROP` means matching traffic gets silently discarded. Rules are checked top-to-bottom, so *where* you insert a rule matters as much as the rule itself. |
| `service iptables save \|\| iptables-save > /etc/sysconfig/iptables` | The CentOS/RHEL shortcut for the same thing `iptables-save` does: persists the current rules to disk. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
iptables -L INPUT -n --line-numbers        # ACCEPT on line 1, DROP on line 2
cat /etc/sysconfig/iptables | grep <PORT>
# From jump host (not the LBR): should hang / fail
curl -m 5 http://<STAPP>:<PORT>
# From the LBR: should work
ssh loki@stlb01 "curl -m 5 http://<STAPP>:<PORT>"
```

**Expected Output:**

- ACCEPT on line 1, DROP on line 2.

---

## 📸 Screenshot Verification

![Day 13 Verification](./screenshots/day13.png)

---

## 🔧 Troubleshooting Common Issues

- **Rules are gone after reboot**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** They were not saved. Run:
    ```bash
    service iptables save
    ```

- **The load balancer is blocked too**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** ACCEPT must sit above DROP. Check:
    ```bash
    iptables -L INPUT -n --line-numbers
    ```

- **`iptables: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:**
    ```bash
    yum install -y iptables iptables-services
    ```

---

## 💡 Additional Tips

- do not touch the SSH rule or you will lock yourself out.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 12](../DAY12/task-12-linux-network-services.md)  |  [🏠 Home](../README.md)  |  [Day 14 ➡️](../DAY14/task-14-linux-process-troubleshooting.md)
