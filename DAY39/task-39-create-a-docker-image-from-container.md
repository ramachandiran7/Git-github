# Day 39: Create a Docker Image From Container

| | |
|---|---|
| **Day** | 39 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A running container has been tuned by hand. Capture it as a new image.

**What you need to do:**
- Commit running container `<CONTAINER>` to a new image `<NAME>:<TAG>` (e.g. `beta:datacenter`).

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<CONTAINER>` `<NAME>` `<TAG>`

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

### Step 3: Create the image from the container

```bash
docker commit <CONTAINER> <NAME>:<TAG>
```

**🧠 Beginner Breakdown:**
- `docker commit <CONTAINER> <NAME>:<TAG>` — Freezes the current state of the container `<CONTAINER>` (including any manual changes you made inside it) into a brand-new image called `<NAME>:<TAG>`.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh tony@stapp01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `docker commit <CONTAINER> <NAME>:<TAG>` | Freezes the current state of the container `<CONTAINER>` (including any manual changes you made inside it) into a brand-new image called `<NAME>:<TAG>`. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker images | grep <NAME>
```

**Expected Output:**

- Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

![Day 39 Verification](./screenshots/day39.png)

---

## 🔧 Troubleshooting Common Issues

- **`No such container`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** for the exact name:
    ```bash
    docker ps -a
    ```

- **The image is not listed**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check the `<NAME>:<TAG>` format and run:
    ```bash
    docker images
    ```

- **Wrong image name**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The task sets the name and tag. Match them exactly.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 38](../DAY38/task-38-pull-docker-image.md)  |  [🏠 Home](../README.md)  |  [Day 40 ➡️](../DAY40/task-40-docker-exec-operations.md)
