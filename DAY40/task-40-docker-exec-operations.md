# Day 40: Docker EXEC Operations

| | |
|---|---|
| **Day** | 40 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

Apache has to be installed and reconfigured inside a running container without recreating it.

**What you need to do:**
- In container `<CONTAINER>` on `<APP_SERVER>`: install Apache2 (apt), listen on `<PORT>` (no IP/hostname restriction), keep Apache running and the container running.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>` `<CONTAINER>` `<PORT>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh steve@stapp02
```

**🧠 Beginner Breakdown:**
- `ssh steve@stapp02` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Switch to root

```bash
sudo su -
```

**🧠 Beginner Breakdown:**
- `sudo su -` — Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

### Step 3: Run a command in the container

```bash
docker exec -it <CONTAINER> bash
```

**🧠 Beginner Breakdown:**
- `docker exec -it <CONTAINER> bash` — Opens an interactive shell *inside* the already-running container `<CONTAINER>` (`-i` keeps input open, `-t` gives you a proper terminal) — from here it feels just like SSHing into a tiny, disposable server.

---

### Step 4: Run the commands

Inside the container:

```bash
apt update
apt install -y apache2 curl
```

**🧠 Beginner Breakdown:**
- `apt update` — Part of this step — see the step title above for what it's doing.
- `apt install -y apache2 curl` — same idea as the line above, just for a different value.

---

### Step 5: Listen on the new port

```bash
sed -i 's/^Listen 80$/Listen <PORT>/' /etc/apache2/ports.conf
grep -n '^Listen' /etc/apache2/ports.conf
```

**🧠 Beginner Breakdown:**
- `sed -i 's/^Listen 80$/Listen <PORT>/' /etc/apache2/ports.conf` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.
- `grep -n '^Listen' /etc/apache2/ports.conf` — Part of this step — see the step title above for what it's doing.

---

### Step 6: (If a default VirtualHost is pinned to :80, update it too)

```bash
sed -i 's/<VirtualHost \*:80>/<VirtualHost *:<PORT>>/' /etc/apache2/sites-available/000-default.conf
```

**🧠 Beginner Breakdown:**
- `sed -i 's/<VirtualHost \*:80>/<VirtualHost *:<PORT>>/' /etc/apache2/sites-available/000-default.conf` — Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

### Step 7: Manage the service

```bash
service apache2 start
service apache2 status
```

**🧠 Beginner Breakdown:**
- `service apache2 start` — Part of this step — see the step title above for what it's doing.
- `service apache2 status` — same idea as the line above, just for a different value.

---

### Step 8: Test with curl

```bash
curl -I http://localhost:<PORT>
exit
```

**🧠 Beginner Breakdown:**
- `curl -I http://localhost:<PORT>` — Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page.
- `exit` — Part of this step — see the step title above for what it's doing.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh steve@stapp02` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `docker exec -it <CONTAINER> bash` | Opens an interactive shell *inside* the already-running container `<CONTAINER>` (`-i` keeps input open, `-t` gives you a proper terminal) — from here it feels just like SSHing into a tiny, disposable server. |
| `apt update` | Part of this step — see the step title above for what it's doing. |
| `apt install -y apache2 curl` | Part of this step — see the step title above for what it's doing. |
| `sed -i 's/^Listen 80$/Listen <PORT>/' /etc/apache2/ports.conf` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |
| `grep -n '^Listen' /etc/apache2/ports.conf` | Part of this step — see the step title above for what it's doing. |
| `sed -i 's/<VirtualHost \*:80>/<VirtualHost *:<PORT>>/' /etc/apache2/sites-available/000…` | Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line. |
| `service apache2 start` | Part of this step — see the step title above for what it's doing. |
| `service apache2 status` | Part of this step — see the step title above for what it's doing. |
| `curl -I http://localhost:<PORT>` | Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page. |
| `exit` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps                               # container still Up
docker exec <CONTAINER> service apache2 status
```

**Expected Output:**

- Container still Up.
- **on the host:**

---

## 📸 Screenshot Verification

![Day 40 Verification](./screenshots/day40.png)

---

## 🔧 Troubleshooting Common Issues

- **`apt update` fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Run it again and check network access inside the container.

- **Apache: `Address already in use`**
  - **Why it happens:** Another process (or container) has already grabbed that network port, so the new one can't bind to it.
  - **How to fix:** Port clash. Run inside the container:
    ```bash
    ss -tlnp
    ```

- **Apache stops when you leave**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Start it with inside the container. It keeps running while the container runs:
    ```bash
    service apache2 start
    ```

---

## 💡 Additional Tips

- containers have no systemd, so use `service apache2 start`. Never use `127.0.0.1:<PORT>` in `Listen`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 39](../DAY39/task-39-create-a-docker-image-from-container.md)  |  [🏠 Home](../README.md)  |  [Day 41 ➡️](../DAY41/task-41-write-a-docker-file.md)
