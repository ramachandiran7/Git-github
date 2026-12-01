# Day 41: Write a Docker File

| | |
|---|---|
| **Day** | 41 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A custom image is needed: Ubuntu with Apache on a non-default port, defined in a Dockerfile.

**What you need to do:**
- `/opt/docker/Dockerfile` (capital D) based on `ubuntu:24.04`, installs apache2, listens on `<PORT>`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<PORT>`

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

### Step 3: Create the directory

```bash
mkdir -p /opt/docker
```

**🧠 Beginner Breakdown:**
- `mkdir -p /opt/docker` — Creates the directory `/opt/docker` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

### Step 4: Create `/opt/docker/Dockerfile`

```bash
cat > /opt/docker/Dockerfile << 'EOF'
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Change the listening port
RUN sed -i 's/^Listen 80$/Listen <PORT>/' /etc/apache2/ports.conf && \
    sed -i 's/<VirtualHost \*:80>/<VirtualHost *:<PORT>>/' /etc/apache2/sites-available/000-default.conf

EXPOSE <PORT>
CMD ["apache2ctl", "-D", "FOREGROUND"]
EOF
```

**🧠 Beginner Breakdown:**
- `cat > /opt/docker/Dockerfile << 'EOF' … EOF` — creates `/opt/docker/Dockerfile` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `FROM` — Picks `ubuntu:24.04` as the base image everything else in this file builds on top of.
- `ENV` — Sets an environment variable that will be present inside *every* container started from this image.
- `RUN` — Runs a command while the image is being *built*, and bakes whatever it changes (installed packages, edited files) into a new layer of the image.
- `CMD` — Sets the default command that runs when a container starts from this image, unless the person running it overrides it.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

### Step 5: Build the image

```bash
cd /opt/docker
docker build -t apache-ubuntu .
```

**🧠 Beginner Breakdown:**
- `cd /opt/docker` — Part of this step — see the step title above for what it's doing.
- `docker build -t apache-ubuntu .` — Builds a new image named `apache-ubuntu` from the Dockerfile in the current directory, running every instruction in it from top to bottom.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh banner@stapp03` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `mkdir -p /opt/docker` | Creates the directory `/opt/docker` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `cat > /opt/docker/Dockerfile << 'EOF'` | Creates `/opt/docker/Dockerfile` with the content shown in that step, in one paste. |
| `cd /opt/docker` | Part of this step — see the step title above for what it's doing. |
| `docker build -t apache-ubuntu .` | Builds a new image named `apache-ubuntu` from the Dockerfile in the current directory, running every instruction in it from top to bottom. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker images | grep apache-ubuntu
docker run -d --name apache-test -p <PORT>:<PORT> apache-ubuntu
curl -I http://localhost:<PORT>
docker rm -f apache-test                # clean up the test
```

**Expected Output:**

- Clean up the test.

---

## 📸 Screenshot Verification

![Day 41 Verification](./screenshots/day41.png)

---

## 🔧 Troubleshooting Common Issues

- **The build asks questions or hangs**
  - **Why it happens:** The other end never answered in time — usually a stopped service or a blocked port, not just a slow network.
  - **How to fix:** Add `ENV DEBIAN_FRONTEND=noninteractive` before `apt-get`.

- **`Dockerfile: no such file`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The name is case-sensitive: `Dockerfile` with a capital D.

- **Port did not change**
  - **Why it happens:** The other end never answered in time — usually a stopped service or a blocked port, not just a slow network.
  - **How to fix:** The patterns did not match. Check the files inside a test container:
    ```bash
    sed
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 40](../DAY40/task-40-docker-exec-operations.md)  |  [🏠 Home](../README.md)  |  [Day 42 ➡️](../DAY42/task-42-create-a-docker-network.md)
