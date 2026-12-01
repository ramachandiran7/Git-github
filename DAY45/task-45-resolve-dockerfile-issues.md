# Day 45: Resolve Dockerfile Issues

| | |
|---|---|
| **Day** | 45 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A Dockerfile that used to build is now failing. Find the problem and fix it.

**What you need to do:**
- The Dockerfile in `/opt/docker` fails to build. Fix it without changing the base image or data files, then build.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<TAG>`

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

### Step 3: Check the current state

```bash
cd /opt/docker
ls -R                                    # what files actually exist?
cat Dockerfile
```

**🧠 Beginner Breakdown:**
- `cd /opt/docker` — Part of this step — see the step title above for what it's doing.
- `ls -R` — What files actually exist? (as the inline note says).
- `cat Dockerfile` — Part of this step — see the step title above for what it's doing.

---

### Step 4: Build the image

```bash
docker build -t test-image . 2>&1 | tail -20     # READ the error
```

**🧠 Beginner Breakdown:**
- `docker build -t test-image . 2>&1 | tail -20` — Builds a new image named `test-image` from the Dockerfile in the current directory, running every instruction in it from top to bottom.

---

### Fix checklist (do whichever the error says)

### Step 5: Fix checklist (do whichever the error says)

```text
1. COPY path wrong      -> make it match `ls -R`   (e.g. COPY html/index.html ..., COPY certs/server.crt ...)
2. sed with "/" in text -> escape slashes:  modules\/mod_ssl.so   (or use a different delimiter)
3. Missing space / bad RUN syntax
4. Wrong config path    -> httpd image uses /usr/local/apache2/conf/httpd.conf
5. File referenced but not in the build folder
```

---

### Step 6: Open the file for editing

```bash
vi Dockerfile                            # apply the fix
```

**🧠 Beginner Breakdown:**
- `vi Dockerfile` — Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

### Step 7: Build the image

```bash
docker build -t <TAG> .
```

**🧠 Beginner Breakdown:**
- `docker build -t <TAG> .` — Builds a new image named `<TAG>` from the Dockerfile in the current directory, running every instruction in it from top to bottom.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh steve@stapp02` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `cd /opt/docker` | Part of this step — see the step title above for what it's doing. |
| `ls -R` | What files actually exist? (as the inline note says). |
| `cat Dockerfile` | Part of this step — see the step title above for what it's doing. |
| `docker build -t test-image . 2>&1 \| tail -20` | Builds a new image named `test-image` from the Dockerfile in the current directory, running every instruction in it from top to bottom. |
| `vi Dockerfile` | Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.) |
| `docker build -t <TAG> .` | Builds a new image named `<TAG>` from the Dockerfile in the current directory, running every instruction in it from top to bottom. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker images | grep <TAG>               # build succeeded
docker run -d --name t1 -p 8080:8080 <TAG>; curl -I http://localhost:8080; docker rm -f t1
```

**Expected Output:**

- Build succeeded.

---

## 📸 Screenshot Verification

![Day 45 Verification](./screenshots/day45.png)

---

## 🔧 Troubleshooting Common Issues

- **Build stops at `COPY`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The path does not exist. Compare with `ls -R`.

- **`sed` error with slashes**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Escape `/` as `\/` or use another delimiter.

- **The build works but the container exits**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** shows the error:
    ```bash
    docker logs <ID>
    ```

---

## 💡 Additional Tips

- change only what is broken, keep `FROM` as it is.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 44](../DAY44/task-44-write-a-docker-compose-file.md)  |  [🏠 Home](../README.md)  |  [Day 46 ➡️](../DAY46/task-46-deploy-an-app-on-docker-containers.md)
