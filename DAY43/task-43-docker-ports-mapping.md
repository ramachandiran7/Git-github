# Day 43: Docker Ports Mapping

| | |
|---|---|
| **Day** | 43 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A container must be reachable from the host through a mapped port.

**What you need to do:**
- Container `<NAME>` from `nginx:alpine`, host port `<HOST_PORT>` to container port 80, running.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<HOST_PORT>` `<NAME>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh banner@stapp03
```

**🧠 Beginner Breakdown:**
- `ssh banner@stapp03` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Switch to root

```bash
sudo su -
```

**🧠 Beginner Breakdown:**
- `sudo su -` — Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

### Step 3: Run the container

```bash
docker run -d --name <NAME> -p <HOST_PORT>:80 nginx:alpine
```

**🧠 Beginner Breakdown:**
- `docker run -d --name <NAME> -p <HOST_PORT>:80 nginx:alpine` — Starts a brand-new container named `<NAME>` in the background (`-d` = detached, so it doesn't tie up your terminal). Giving it a name means later commands can refer to `<NAME>` instead of a random container ID.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh banner@stapp03` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `docker run -d --name <NAME> -p <HOST_PORT>:80 nginx:alpine` | Starts a brand-new container named `<NAME>` in the background (`-d` = detached, so it doesn't tie up your terminal). Giving it a name means later commands can refer to `<NAME>` instead of a random container ID. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps                               # PORTS: 0.0.0.0:<HOST_PORT>->80/tcp
curl -I http://localhost:<HOST_PORT>
```

**Expected Output:**

- PORTS: 0.0.0.0:<HOST_PORT>->80/tcp.

---

## 📸 Screenshot Verification

![Day 43 Verification](./screenshots/day43.png)

---

## 🔧 Troubleshooting Common Issues

- **`port is already allocated`**
  - **Why it happens:** Another process (or container) has already grabbed that network port, so the new one can't bind to it.
  - **How to fix:** Another container uses the port. , then stop it:
    ```bash
    docker ps
    ```

- **Name already in use**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:**
    ```bash
    docker rm -f <NAME>
    ```

- **curl fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Wait a moment and read:
    ```bash
    docker logs <NAME>
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 42](../DAY42/task-42-create-a-docker-network.md)  |  [🏠 Home](../README.md)  |  [Day 44 ➡️](../DAY44/task-44-write-a-docker-compose-file.md)
