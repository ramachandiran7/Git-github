# Day 81: Jenkins Multistage Pipeline

| | |
|---|---|
| **Day** | 81 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A pipeline with Deploy and Test stages must deploy the site and then check the live page.

**What you need to do:**
- Pipeline `deploy-job` with stages **Deploy** and **Test** (case-sensitive names). Test checks the LBR URL content and fails fast.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

---

## ✅ Step-by-Step Solution

### Prepare the repo and the agent

Make sure the Storage Server agent node from Task 77 exists. In Gitea, edit `index.html` in `sarah/web` so it contains `Welcome to xFusionCorp Industries`, and commit it to master.

### Step 1: New Item

**New Item** > name from the task > **Pipeline** (not Multibranch) > OK.

---

### Step 2: Pipeline > Definition: Pipeline script

**Pipeline > Definition: Pipeline script**, then paste this script:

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
        stage('Test') {
            steps {
                sh '''
                    curl -sf http://stlb01:8091 | grep "Welcome to xFusionCorp Industries"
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

### Step 3: Click Save

---

### Step 4: Click Build Now and open the Stage View

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `pipeline { ... }  (Jenkinsfile)` | Defines the whole Jenkins Pipeline: which agent runs it, and the named stages/steps it executes in order. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- the Stage View shows two green stages. `curl http://stlb01:8091` prints the welcome text.

---

## 📸 Screenshot Verification

![Day 81 Verification](./screenshots/day81.png)

---

## 🔧 Troubleshooting Common Issues

- **The Test stage fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The page text does not match. Check:
    ```bash
    curl http://stlb01:8091
    ```

- **Stage names are wrong**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use exactly `Deploy` and `Test`.

- **Wrong job type**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use **Pipeline**, not Multibranch.

---

## 💡 Additional Tips

- `curl -f` plus `grep` returns non-zero when the page is missing or wrong, which fails the stage.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 80](../DAY80/task-80-jenkins-chained-builds.md)  |  [🏠 Home](../README.md)  |  [Day 82 ➡️](../DAY82/task-82-create-ansible-inventory-for-app-server-testing.md)
