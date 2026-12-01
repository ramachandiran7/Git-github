# Day 37: Copy File to Docker Container

| | |
|---|---|
| **Day** | 37 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

An encrypted file on the Docker host must be copied into a running container.

**What you need to do:**
- Copy `/tmp/nautilus.txt.gpg` from the Docker host to `/opt/` in container `<CONTAINER>`, unmodified.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<CONTAINER>`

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

### Step 3: Check Docker

```bash
docker ps                               # confirm the container is running
```

**🧠 Beginner Breakdown:**
- `docker ps` — Lists the containers that are currently running.

---

### Step 4: Copy the file into the container

```bash
docker cp /tmp/nautilus.txt.gpg <CONTAINER>:/opt/
```

**🧠 Beginner Breakdown:**
- `docker cp /tmp/nautilus.txt.gpg <CONTAINER>:/opt/` — Copies a file between the Docker host and a container's own filesystem (works in either direction, depending on which side names the container).

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh tony@stapp01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `docker ps` | Lists the containers that are currently running. |
| `docker cp /tmp/nautilus.txt.gpg <CONTAINER>:/opt/` | Copies a file between the Docker host and a container's own filesystem (works in either direction, depending on which side names the container). |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker exec <CONTAINER> ls -l /opt/
md5sum /tmp/nautilus.txt.gpg
docker exec <CONTAINER> md5sum /opt/nautilus.txt.gpg    # checksums match
```

**Expected Output:**

- Checksums match.

---

## 📸 Screenshot Verification

![Day 37 Verification](./screenshots/day37.png)

---

## 🔧 Troubleshooting Common Issues

- **`No such container`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** for the real name. Start it if stopped:
    ```bash
    docker ps -a
    ```

- **Source file not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** The file is on the Docker host. Check `ls -l /tmp/`.

- **Checksums differ**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Copy again and do not edit the file.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 36](../DAY36/task-36-deploy-nginx-container-on-application-server.md)  |  [🏠 Home](../README.md)  |  [Day 38 ➡️](../DAY38/task-38-pull-docker-image.md)
