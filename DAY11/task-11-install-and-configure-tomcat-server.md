# Day 11: Install and Configure Tomcat Server

| | |
|---|---|
| **Day** | 11 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A Java application must be deployed on an app server with Tomcat, running on a custom port.

**What you need to do:**
- Install Tomcat on `<APP_SERVER>`, run on port `<PORT>`, deploy `/tmp/ROOT.war` from the jump host, test `http://<STAPP>:<PORT>`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>` `<PORT>` `<STAPP>` `<SUDO_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: FROM JUMP HOST: copy the WAR

```bash
scp /tmp/ROOT.war <SUDO_USER>@<STAPP>:/tmp/
```

**🧠 Beginner Breakdown:**
- `scp /tmp/ROOT.war <SUDO_USER>@<STAPP>:/tmp/` — Securely copies one file to (or from) a remote server over SSH, using the same login you'd use with `ssh`.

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
yum install -y tomcat
```

**🧠 Beginner Breakdown:**
- `yum install -y tomcat` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 5: Change the HTTP connector port (the AJP connector 8009 stays untouched)

```bash
grep -n 'Connector port' /etc/tomcat/server.xml
sed -i 's/Connector port="8080"/Connector port="<PORT>"/' /etc/tomcat/server.xml
```

**🧠 Beginner Breakdown:**
- `grep -n 'Connector port' /etc/tomcat/server.xml` — Part of this step — see the step title above for what it's doing.
- `sed -i 's/Connector port="8080"/Connector port="<PORT>"/' /etc/tomcat/server.xml` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

### Step 6: Deploy as the root app

```bash
rm -rf /usr/share/tomcat/webapps/ROOT*
cp /tmp/ROOT.war /usr/share/tomcat/webapps/ROOT.war
```

**🧠 Beginner Breakdown:**
- `rm -rf /usr/share/tomcat/webapps/ROOT*` — Part of this step — see the step title above for what it's doing.
- `cp /tmp/ROOT.war /usr/share/tomcat/webapps/ROOT.war` — Copies a file from source to destination.

---

### Step 7: Start

```bash
systemctl enable --now tomcat
sleep 10
ls /usr/share/tomcat/webapps         # a ROOT/ folder appears = deployed
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now tomcat` — `enable --now` does two things at once: turns `tomcat` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.
- `sleep 10` — Part of this step — see the step title above for what it's doing.
- `ls /usr/share/tomcat/webapps` — A ROOT/ folder appears = deployed (as the inline note says).

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `scp /tmp/ROOT.war <SUDO_USER>@<STAPP>:/tmp/` | Securely copies one file to (or from) a remote server over SSH, using the same login you'd use with `ssh`. |
| `ssh <SUDO_USER>@<STAPP>` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y tomcat` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `grep -n 'Connector port' /etc/tomcat/server.xml` | Part of this step — see the step title above for what it's doing. |
| `sed -i 's/Connector port="8080"/Connector port="<PORT>"/' /etc/tomcat/server.xml` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |
| `rm -rf /usr/share/tomcat/webapps/ROOT*` | Part of this step — see the step title above for what it's doing. |
| `cp /tmp/ROOT.war /usr/share/tomcat/webapps/ROOT.war` | Copies a file from source to destination. |
| `systemctl enable --now tomcat` | `enable --now` does two things at once: turns `tomcat` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |
| `sleep 10` | Part of this step — see the step title above for what it's doing. |
| `ls /usr/share/tomcat/webapps` | A ROOT/ folder appears = deployed (as the inline note says). |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://<STAPP>:<PORT>
```

**Expected Output:**

- **from jump host:**

---

## 📸 Screenshot Verification

![Day 11 Verification](./screenshots/day11.png)

---

## 🔧 Troubleshooting Common Issues

- **Blank page or 404**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The old `ROOT` folder is still there. Remove `/usr/share/tomcat/webapps/ROOT*`, copy the WAR again, restart Tomcat.

- **Still answers on 8080**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** did not match. Run `grep -n 'Connector port' /etc/tomcat/server.xml` and edit by hand:
    ```bash
    sed
    ```

- **`Connection refused`**
  - **Why it happens:** Nothing is listening on that port yet — usually because the service is stopped, or set up to listen on a different port.
  - **How to fix:** `systemctl status tomcat`, then to confirm the port:
    ```bash
    ss -tlnp
    ```

---

## 💡 Additional Tips

- if curl fails, check `systemctl status tomcat` and `ss -tlnp | grep <PORT>`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 10](../DAY10/task-10-linux-bash-scripts.md)  |  [🏠 Home](../README.md)  |  [Day 12 ➡️](../DAY12/task-12-linux-network-services.md)
