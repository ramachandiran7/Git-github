# Day 71: Configure Jenkins Job for Package Installation

| | |
|---|---|
| **Day** | 71 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A Jenkins job must install a package of your choice on the storage server over SSH.

**What you need to do:**
- Freestyle job `install-packages`, string parameter `PACKAGE`, installs `$PACKAGE` on `ststor01`. Test with `nginx` and `git`.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<NATASHA_PASSWORD>`

---

## ✅ Step-by-Step Solution

### Step 1: Manage Jenkins > Plugins

**Manage Jenkins > Plugins**: install **SSH** (or **Publish Over SSH**) and **SSH Credentials**. Restart.

---

### Step 2: Manage Jenkins > Credentials > System > Global > Add Credentials

   - Kind: Username with password (or SSH private key)
   - Username: `natasha`, Password: from the lab page, ID: `ststor01-ssh`

---

### Step 3: New Item

**New Item** > name `install-packages` > **Freestyle project** > OK.

---

### Step 4: Tick This project is parameterized > Add Parameter > String Parameter

   - Name: `PACKAGE`

---

### Step 5: Build Steps > Add build step > Execute shell script on remote host using ssh

   - SSH site: `natasha@ststor01:22` (add the host in **Manage Jenkins > System > SSH remote hosts** if it is not listed; Credentials = `ststor01-ssh`)
   - Command:

```bash
echo '<NATASHA_PASSWORD>' | sudo -S yum install -y $PACKAGE
```

**🧠 Beginner Breakdown:**
- `echo '<NATASHA_PASSWORD>' | sudo -S yum install -y $PACKAGE` — Part of this step — see the step title above for what it's doing.

---

### Step 6: Save

Save. **Build with Parameters** > `nginx`, then again with `git`.

> Prep: make sure natasha can run sudo with the lab password, and note the password

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `echo '<NATASHA_PASSWORD>' \| sudo -S yum install -y $PACKAGE` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- Console Output ends with `Finished: SUCCESS`; on the server run `rpm -q nginx git`.

---

## 📸 Screenshot Verification

![Day 71 Verification](./screenshots/day71.png)

---

## 🔧 Troubleshooting Common Issues

- **`$PACKAGE` is empty**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The parameter name must be exactly `PACKAGE`.

- **SSH authentication fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check the credentials username and password, and test the host in System settings.

- **`sudo` asks for a password**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Feed it to as shown in the solution:
    ```bash
    sudo -S
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 70](../DAY70/task-70-configure-jenkins-user-access.md)  |  [🏠 Home](../README.md)  |  [Day 72 ➡️](../DAY72/task-72-jenkins-parameterized-builds.md)
