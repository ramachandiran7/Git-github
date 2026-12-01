# Day 38: Pull Docker Image

| | |
|---|---|
| **Day** | 38 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

An image must be pulled and also tagged under a new name.

**What you need to do:**
- Pull `busybox:musl` and create tag `busybox:media`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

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

### Step 3: Pull the image

```bash
docker pull busybox:musl
```

**🧠 Beginner Breakdown:**
- `docker pull busybox:musl` — Downloads the image `busybox:musl` from a registry (Docker Hub, unless told otherwise) without running it yet.

---

### Step 4: Tag the image

```bash
docker tag busybox:musl busybox:media
```

**🧠 Beginner Breakdown:**
- `docker tag busybox:musl busybox:media` — Gives the existing image `busybox:musl` an additional name, `busybox:media` — both names now point at the exact same image, so this doesn't use any extra disk space.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh banner@stapp03` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `docker pull busybox:musl` | Downloads the image `busybox:musl` from a registry (Docker Hub, unless told otherwise) without running it yet. |
| `docker tag busybox:musl busybox:media` | Gives the existing image `busybox:musl` an additional name, `busybox:media` — both names now point at the exact same image, so this doesn't use any extra disk space. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker images | grep busybox            # both tags, same IMAGE ID
```

**Expected Output:**

- Both tags, same IMAGE ID.

---

## 📸 Screenshot Verification

![Day 38 Verification](./screenshots/day38.png)

---

## 🔧 Troubleshooting Common Issues

- **`pull access denied`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check the spelling of `busybox:musl`.

- **The new tag is missing**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `docker images`, then repeat:
    ```bash
    docker tag
    ```

- **Done on the wrong server**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The task names the app server. Check `hostname`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 37](../DAY37/task-37-copy-file-to-docker-container.md)  |  [🏠 Home](../README.md)  |  [Day 39 ➡️](../DAY39/task-39-create-a-docker-image-from-container.md)
