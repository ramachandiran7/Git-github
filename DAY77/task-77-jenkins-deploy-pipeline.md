# Day 77: Jenkins Deploy Pipeline

| | |
|---|---|
| **Day** | 77 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A pipeline must deploy the latest code from Gitea to the web root on the storage server.

**What you need to do:**
- Pipeline job that updates `/var/www/html` on the Storage Server from the Gitea repo, live through the LBR.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

---

## ✅ Step-by-Step Solution

### Prep on the storage server

### Step 1: Log in to the server

```bash
ssh natasha@ststor01
```

**🧠 Beginner Breakdown:**
- `ssh natasha@ststor01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Install the packages

```bash
sudo yum install -y java-17-openjdk git
```

**🧠 Beginner Breakdown:**
- `sudo yum install -y java-17-openjdk git` — Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

### Step 3: Set the ownership

```bash
sudo chown -R natasha:natasha /var/www/html      # (or the user the task names)
git config --global --add safe.directory /var/www/html
cd /var/www/html && git remote -v && git branch  # repo is already cloned here
```

**🧠 Beginner Breakdown:**
- `sudo chown -R natasha:natasha /var/www/html` — Recursively changes who owns `/var/www/html` (and everything inside it) to `natasha:natasha` — the part before the colon is the owning user, the part after is the owning group.
- `git config --global --add safe.directory /var/www/html` — Tells Git to trust this folder even though it's owned by a different system user than whoever is running Git — a safety check Git added a few years back that otherwise refuses to work here at all.
- `cd /var/www/html && git remote -v && git branch` — Repo is already cloned here (as the inline note says).

---

### Add the node

### Step 4: Credentials: add `natasha` (username/password) with ID `ststor01`

---

### Step 5: Manage Jenkins > Nodes > New Node

**Manage Jenkins > Nodes > New Node**: Name `Storage Server`, Remote root `/var/www/html` (or `/home/natasha/jenkins`), Label `ststor01`, Launch via SSH to `ststor01`, non-verifying host key.

---

### Create the pipeline

### Step 6: New Item

**New Item** > name from the task > **Pipeline** > OK.

---

### Step 7: Pipeline > Definition: Pipeline script

```groovy
pipeline {
    agent { label 'ststor01' }
    stages {
        stage('Deploy') {
            steps {
                sh '''
                    cd /var/www/html
                    git pull origin master
                '''
            }
        }
    }
}
```

**🧠 Beginner Breakdown:**
- `pipeline { agent { label '...' } }` tells Jenkins which agent (by the label you gave its node) should actually run this job.
- `stages { stage('Name') { steps { ... } } }` breaks the work into named phases — these are exactly what shows up, one box per stage, in Jenkins's Stage View.
- `sh '''...'''` runs a block of shell commands on that agent, just like typing them into a terminal there.

---

### Step 8: Save > Build Now

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh natasha@ststor01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo yum install -y java-17-openjdk git` | Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you. |
| `sudo chown -R natasha:natasha /var/www/html` | Recursively changes who owns `/var/www/html` (and everything inside it) to `natasha:natasha` — the part before the colon is the owning user, the part after is the owning group. |
| `git config --global --add safe.directory /var/www/html` | Tells Git to trust this folder even though it's owned by a different system user than whoever is running Git — a safety check Git added a few years back that otherwise refuses to work here at all. |
| `cd /var/www/html && git remote -v && git branch` | Repo is already cloned here (as the inline note says). |
| `pipeline { ... }  (Jenkinsfile)` | Defines the whole Jenkins Pipeline: which agent runs it, and the named stages/steps it executes in order. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- open the LBR URL (lab website button): your latest content shows with no sub-folder.

---

## 📸 Screenshot Verification

![Day 77 Verification](./screenshots/day77.png)

---

## 🔧 Troubleshooting Common Issues

- **`git pull` fails with an ownership error**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:**
    ```bash
    git config --global --add safe.directory /var/www/html
    ```

- **Agent offline**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check Java and the node credentials.

- **Permission denied in `/var/www/html`**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** the folder to the agent user:
    ```bash
    chown
    ```

---

## 💡 Additional Tips

- if `git pull` asks for credentials, set the remote URL with the Gitea user's login or a token.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 76](../DAY76/task-76-jenkins-project-security.md)  |  [🏠 Home](../README.md)  |  [Day 78 ➡️](../DAY78/task-78-jenkins-conditional-pipeline.md)
