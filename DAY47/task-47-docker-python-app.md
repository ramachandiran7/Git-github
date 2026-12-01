# Day 47: Docker Python App

| | |
|---|---|
| **Day** | 47 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A Python application must be packaged as an image and run as a container.

**What you need to do:**
- On `<APP_SERVER>` build `<IMAGE>` from a Dockerfile in `/python_app` (deps in `/python_app/src/requirements.txt`, expose `<APP_PORT>`, run `server.py`), then run it.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_PORT>` `<APP_SERVER>` `<CONTAINER>` `<HOST_PORT>` `<IMAGE>`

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

### Step 3: Check the current state

```bash
cd /python_app
ls -R
cat src/requirements.txt
```

**🧠 Beginner Breakdown:**
- `cd /python_app` — Part of this step — see the step title above for what it's doing.
- `ls -R` — same idea as the line above, just for a different value.
- `cat src/requirements.txt` — same idea as the line above, just for a different value.

---

### Step 4: Create `Dockerfile`

```bash
cat > Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY src/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src/ .
EXPOSE <APP_PORT>
CMD ["python", "server.py"]
EOF
```

**🧠 Beginner Breakdown:**
- `cat > Dockerfile << 'EOF' … EOF` — creates `Dockerfile` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `FROM` — Picks `python:3.11-slim` as the base image everything else in this file builds on top of.
- `WORKDIR` — Sets `/app` as the working directory for every instruction after this line, and for the container when it starts.
- `COPY` — Copies a file or folder from your build context (the folder you're building from) into the image.
- `RUN` — Runs a command while the image is being *built*, and bakes whatever it changes (installed packages, edited files) into a new layer of the image.
- `CMD` — Sets the default command that runs when a container starts from this image, unless the person running it overrides it.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

### Step 5: Build the image

```bash
docker build -t <IMAGE> .                # e.g. nautilus/python-app
```

**🧠 Beginner Breakdown:**
- `docker build -t <IMAGE> .` — Builds a new image named `<IMAGE>` from the Dockerfile in the current directory, running every instruction in it from top to bottom.

---

### Step 6: Run the container

```bash
docker run -d --name <CONTAINER> -p <HOST_PORT>:<APP_PORT> <IMAGE>
```

**🧠 Beginner Breakdown:**
- `docker run -d --name <CONTAINER> -p <HOST_PORT>:<APP_PORT> <IMAGE>` — Starts a brand-new container named `<CONTAINER>` in the background (`-d` = detached, so it doesn't tie up your terminal). Giving it a name means later commands can refer to `<CONTAINER>` instead of a random container ID.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh banner@stapp03` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `cd /python_app` | Part of this step — see the step title above for what it's doing. |
| `ls -R` | Part of this step — see the step title above for what it's doing. |
| `cat src/requirements.txt` | Part of this step — see the step title above for what it's doing. |
| `cat > Dockerfile << 'EOF'` | Creates `Dockerfile` with the content shown in that step, in one paste. |
| `docker build -t <IMAGE> .` | Builds a new image named `<IMAGE>` from the Dockerfile in the current directory, running every instruction in it from top to bottom. |
| `docker run -d --name <CONTAINER> -p <HOST_PORT>:<APP_PORT> <IMAGE>` | Starts a brand-new container named `<CONTAINER>` in the background (`-d` = detached, so it doesn't tie up your terminal). Giving it a name means later commands can refer to `<CONTAINER>` instead of a random container ID. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps
curl http://localhost:<HOST_PORT>
docker logs <CONTAINER>
```

**Expected Output:**

- Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

![Day 47 Verification](./screenshots/day47.png)

---

## 🔧 Troubleshooting Common Issues

- **`ModuleNotFoundError`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `requirements.txt` was not installed. Check the `COPY` and lines:
    ```bash
    pip install
    ```

- **`server.py` not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Adjust `COPY` to where `server.py` lives.

- **curl fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check `-p <HOST_PORT>:<APP_PORT>` and:
    ```bash
    docker logs
    ```

---

## 💡 Additional Tips

- if `server.py` is not under `src/`, adjust the `COPY`. Use the container name and host port from the task.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 46](../DAY46/task-46-deploy-an-app-on-docker-containers.md)  |  [🏠 Home](../README.md)  |  [Day 48 ➡️](../DAY48/task-48-deploy-pods-in-kubernetes-cluster.md)
