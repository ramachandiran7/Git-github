# Day 44: Write a Docker Compose File

| | |
|---|---|
| **Day** | 44 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A container must be deployed with Docker Compose and serve content from a host folder.

**What you need to do:**
- `/opt/docker/docker-compose.yml`, image `httpd:latest`, container name `<NAME>`, host `<HOST_PORT>` to container 80, mount `/opt/itadmin` to `/usr/local/apache2/htdocs`. Do not change `/opt/itadmin`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<HOST_PORT>` `<NAME>`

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

### Step 3: Create `/opt/docker/docker-compose.yml`

```bash
cat > /opt/docker/docker-compose.yml << 'EOF'
services:
  httpd:
    image: httpd:latest
    container_name: httpd
    ports:
      - "6400:80"
    volumes:
      - /opt/itadmin:/usr/local/apache2/htdocs
EOF
```

**🧠 Beginner Breakdown:**
- `cat > /opt/docker/docker-compose.yml << 'EOF' … EOF` — creates `/opt/docker/docker-compose.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- This is a **Docker Compose** file: each top-level entry under `services:` describes one container to run — its image, the ports to publish, any volumes to mount, and environment variables to set — and `docker compose up -d` starts all of them together.

---

### Step 4: Start the stack

```bash
docker compose -f /opt/docker/docker-compose.yml up -d
```

**🧠 Beginner Breakdown:**
- `docker compose -f /opt/docker/docker-compose.yml up -d` — Part of this step — see the step title above for what it's doing.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh steve@stapp02` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `cat > /opt/docker/docker-compose.yml << 'EOF'` | Creates `/opt/docker/docker-compose.yml` with the content shown in that step, in one paste. |
| `docker compose -f /opt/docker/docker-compose.yml up -d` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps
curl http://localhost:6400              # shows /opt/itadmin content
```

**Expected Output:**

- Shows /opt/itadmin content.

---

## 📸 Screenshot Verification

![Day 44 Verification](./screenshots/day44.png)

---

## 🔧 Troubleshooting Common Issues

- **Page shows the default `It works!`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The bind mount path is wrong. Check `/opt/itadmin`.

- **Port already in use**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** and stop the old container:
    ```bash
    docker ps
    ```

- **`docker compose` not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Older installs use:
    ```bash
    docker-compose
    ```

---

## 💡 Additional Tips

- older Compose may need `version: "3"` at the top and `docker-compose` (with a hyphen).
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 43](../DAY43/task-43-docker-ports-mapping.md)  |  [🏠 Home](../README.md)  |  [Day 45 ➡️](../DAY45/task-45-resolve-dockerfile-issues.md)
