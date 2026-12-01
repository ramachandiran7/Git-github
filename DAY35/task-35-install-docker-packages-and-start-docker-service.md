# Day 35: Install Docker Packages and Start Docker Service

| | |
|---|---|
| **Day** | 35 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A server needs Docker CE and the Compose plugin installed and running.

**What you need to do:**
- On `<APP_SERVER>` install Docker CE and the Compose plugin.
- Start and enable Docker.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_SERVER>`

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

### Step 3: Install the packages

```bash
yum install -y yum-utils
```

**🧠 Beginner Breakdown:**
- `yum install -y yum-utils` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 4: Add the repository

```bash
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
# (on dnf systems: dnf config-manager --add-repo <same URL>)
```

**🧠 Beginner Breakdown:**
- `yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo` — Registers an extra package repository (`https://download.docker.com/linux/centos/docker-ce.repo`) so the package manager knows where to find software that isn't in the default repos.

---

### Step 5: Install the packages

```bash
yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**🧠 Beginner Breakdown:**
- `yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 6: Start and enable the service

```bash
systemctl enable --now docker
```

**🧠 Beginner Breakdown:**
- `systemctl enable --now docker` — `enable --now` does two things at once: turns `docker` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh banner@stapp03` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `yum install -y yum-utils` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo` | Registers an extra package repository (`https://download.docker.com/linux/centos/docker-ce.repo`) so the package manager knows where to find software that isn't in the default repos. |
| `yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compos…` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `systemctl enable --now docker` | `enable --now` does two things at once: turns `docker` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker --version
docker compose version
systemctl status docker                # active (running)
docker run --rm hello-world
```

**Expected Output:**

- Active (running).

---

## 📸 Screenshot Verification

![Day 35 Verification](./screenshots/day35.png)

---

## 🔧 Troubleshooting Common Issues

- **`yum-config-manager: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:**
    ```bash
    yum install -y yum-utils
    ```

- **Package conflict with runc or podman**
  - **Why it happens:** Two changes touched the same thing and the tool can't automatically decide which one should win, so it stops and asks you.
  - **How to fix:** Add `--allowerasing` to the install command.

- **`permission denied` on the docker socket**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** Use or run as root:
    ```bash
    sudo
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 34](../DAY34/task-34-git-hook.md)  |  [🏠 Home](../README.md)  |  [Day 36 ➡️](../DAY36/task-36-deploy-nginx-container-on-application-server.md)
