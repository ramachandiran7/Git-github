# Day 42: Create a Docker Network

| | |
|---|---|
| **Day** | 42 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A new macvlan Docker network with a specific subnet and gateway is required.

**What you need to do:**
- Network `<NAME>`, driver `macvlan`, subnet and ip-range `<SUBNET>`, gateway `<GATEWAY>`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<GATEWAY>` `<NAME>` `<SUBNET>`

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

### Step 3: Create the network

```bash
docker network create -d macvlan \
  --subnet=<SUBNET> \
  --ip-range=<SUBNET> \
  --gateway=<GATEWAY> \
  <NAME>
```

**🧠 Beginner Breakdown:**
- `docker network create -d macvlan \` — Creates a custom Docker network using the `macvlan` driver, which gives each container its own MAC address directly on the physical network — as if it were a separate physical machine rather than sharing the host's address.
- `--subnet=<SUBNET> \` — Part of this step — see the step title above for what it's doing.
- `--ip-range=<SUBNET> \` — same idea as the line above, just for a different value.
- `--gateway=<GATEWAY> \` — same idea as the line above, just for a different value.
- `<NAME>` — same idea as the line above, just for a different value.

Example: `--subnet=192.168.30.0/24 --ip-range=192.168.30.0/24 --gateway=192.168.30.1 official`

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh steve@stapp02` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `docker network create -d macvlan \` | Creates a custom Docker network using the `macvlan` driver, which gives each container its own MAC address directly on the physical network — as if it were a separate physical machine rather than sharing the host's address. |
| `--subnet=<SUBNET> \` | Part of this step — see the step title above for what it's doing. |
| `--ip-range=<SUBNET> \` | Part of this step — see the step title above for what it's doing. |
| `--gateway=<GATEWAY> \` | Part of this step — see the step title above for what it's doing. |
| `<NAME>` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker network ls | grep <NAME>
docker network inspect <NAME>           # driver macvlan, subnet, gateway correct
```

**Expected Output:**

- Driver macvlan, subnet, gateway correct.

---

## 📸 Screenshot Verification

![Day 42 Verification](./screenshots/day42.png)

---

## 🔧 Troubleshooting Common Issues

- **`Pool overlaps`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The subnet is in use. `docker network ls`, then:
    ```bash
    docker network inspect
    ```

- **Network already exists**
  - **Why it happens:** This happens when the item was already created in an earlier attempt, so the command refuses to create a duplicate.
  - **How to fix:** then create it again:
    ```bash
    docker network rm <NAME>
    ```

- **Wrong driver**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Make sure `-d macvlan` is set.

---

## 💡 Additional Tips

- if Docker asks for a parent interface, add `-o parent=eth0`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 41](../DAY41/task-41-write-a-docker-file.md)  |  [🏠 Home](../README.md)  |  [Day 43 ➡️](../DAY43/task-43-docker-ports-mapping.md)
