# Day 46: Deploy an App on Docker Containers

| | |
|---|---|
| **Day** | 46 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A PHP web container and a MariaDB container must be deployed together with Docker Compose.

**What you need to do:**
- `/opt/devops/docker-compose.yml` with `web` (php:apache, `php_host`) and `db` (mariadb, `mysql_host`). Deploy detached.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<COMPLEX_PASSWORD>` `<COMPLEX_ROOT_PASSWORD>` `<DB_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh tony@stapp01
```

**🧠 Beginner Breakdown:**
- `ssh tony@stapp01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Switch to root

```bash
sudo su -
```

**🧠 Beginner Breakdown:**
- `sudo su -` — Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

### Step 3: Create the directory

```bash
mkdir -p /opt/devops
```

**🧠 Beginner Breakdown:**
- `mkdir -p /opt/devops` — Creates the directory `/opt/devops` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

### Step 4: Create `/opt/devops/docker-compose.yml`

```bash
cat > /opt/devops/docker-compose.yml << 'EOF'
services:
  web:
    image: php:apache
    container_name: php_host
    ports:
      - "6100:80"
    volumes:
      - /var/www/html:/var/www/html
    depends_on:
      - db

  db:
    image: mariadb:latest
    container_name: mysql_host
    ports:
      - "3306:3306"
    volumes:
      - /var/lib/mysql:/var/lib/mysql
    environment:
      MYSQL_DATABASE: database_host
      MYSQL_USER: <DB_USER>
      MYSQL_PASSWORD: <COMPLEX_PASSWORD>
      MYSQL_ROOT_PASSWORD: <COMPLEX_ROOT_PASSWORD>
EOF
```

**🧠 Beginner Breakdown:**
- `cat > /opt/devops/docker-compose.yml << 'EOF' … EOF` — creates `/opt/devops/docker-compose.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- This is a **Docker Compose** file: each top-level entry under `services:` describes one container to run — its image, the ports to publish, any volumes to mount, and environment variables to set — and `docker compose up -d` starts all of them together.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

### Step 5: Start the stack

```bash
cd /opt/devops
docker compose up -d
```

**🧠 Beginner Breakdown:**
- `cd /opt/devops` — Part of this step — see the step title above for what it's doing.
- `docker compose up -d` — Reads the `docker-compose.yml` file in this folder and starts every service it defines, all in the background (`-d`) in one command, instead of running several separate `docker run`s by hand.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh tony@stapp01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `mkdir -p /opt/devops` | Creates the directory `/opt/devops` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `cat > /opt/devops/docker-compose.yml << 'EOF'` | Creates `/opt/devops/docker-compose.yml` with the content shown in that step, in one paste. |
| `cd /opt/devops` | Part of this step — see the step title above for what it's doing. |
| `docker compose up -d` | Reads the `docker-compose.yml` file in this folder and starts every service it defines, all in the background (`-d`) in one command, instead of running several separate `docker run`s by hand. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps                                # php_host and mysql_host both Up
curl -I http://localhost:6100
```

**Expected Output:**

- Php_host and mysql_host both Up.

---

## 📸 Screenshot Verification

![Day 46 Verification](./screenshots/day46.png)

---

## 🔧 Troubleshooting Common Issues

- **`port is already allocated` (3306 or 6100)**
  - **Why it happens:** Another process (or container) has already grabbed that network port, so the new one can't bind to it.
  - **How to fix:** Stop the container that owns the port.

- **The DB container exits**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** An environment variable is missing or invalid:
    ```bash
    docker logs mysql_host
    ```

- **Web cannot reach the DB**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use the service name `db` or the container name `mysql_host`.

---

## 💡 Additional Tips

- replace ports, DB name and image tags with your task's values. Use passwords of your own.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 45](../DAY45/task-45-resolve-dockerfile-issues.md)  |  [🏠 Home](../README.md)  |  [Day 47 ➡️](../DAY47/task-47-docker-python-app.md)
