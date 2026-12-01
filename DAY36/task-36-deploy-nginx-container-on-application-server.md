# Day 36: Deploy Nginx Container on Application Server

| | |
|---|---|
| **Day** | 36 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

An Nginx container must be running on an app server.

**What you need to do:**
- On `<APP_SERVER>` create container `<NAME>` from `nginx:alpine`, running.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>` `<NAME>`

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

### Step 3: Run the container

```bash
docker run -d --name <NAME> nginx:alpine
```

**🧠 Beginner Breakdown:**
- `docker run -d --name <NAME> nginx:alpine` — Starts a brand-new container named `<NAME>` in the background (`-d` = detached, so it doesn't tie up your terminal). Giving it a name means later commands can refer to `<NAME>` instead of a random container ID.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh tony@stapp01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `docker run -d --name <NAME> nginx:alpine` | Starts a brand-new container named `<NAME>` in the background (`-d` = detached, so it doesn't tie up your terminal). Giving it a name means later commands can refer to `<NAME>` instead of a random container ID. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps                               # STATUS shows "Up"
docker ps -a --filter name=<NAME>
```

**Expected Output:**

- STATUS shows "Up".

---

## 📸 Screenshot Verification

![Day 36 Verification](./screenshots/day36.png)

---

## 🔧 Troubleshooting Common Issues

- **`container name already in use`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Remove the old one with , then run again:
    ```bash
    docker rm -f <NAME>
    ```

- **Image pull fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check the tag spelling `nginx:alpine`.

- **The container exited**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Read:
    ```bash
    docker logs <NAME>
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 35](../DAY35/task-35-install-docker-packages-and-start-docker-service.md)  |  [🏠 Home](../README.md)  |  [Day 37 ➡️](../DAY37/task-37-copy-file-to-docker-container.md)
