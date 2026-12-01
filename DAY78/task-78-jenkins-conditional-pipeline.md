# Day 78: Jenkins Conditional Pipeline

| | |
|---|---|
| **Day** | 78 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A pipeline must deploy either the master or the feature branch, chosen at build time.

**What you need to do:**
- Pipeline with a `BRANCH` choice parameter (`master` or `feature`) that deploys only that branch.

> 💡 **Lab Tip:** Open the **Jenkins** button on the lab's top bar first. Jenkins admin credentials — and every server's users and passwords — are under **Details of all Users and Servers** (top-right of the page). Replace any values marked in the comments below with your own.

---

## ✅ Step-by-Step Solution

### Complete the Task 77 prep first

The Storage Server agent node (label `ststor01`), Java and Git on that server, and `safe.directory` for `/var/www/html` must already be set up as in Task 77.

### Step 1: New Item

**New Item** > name from the task > **Pipeline** > OK.

---

### Step 2: Pipeline > Definition: Pipeline script

**Pipeline > Definition: Pipeline script**, then paste this script:

```groovy
pipeline {
    agent { label 'ststor01' }
    parameters {
        choice(name: 'BRANCH', choices: ['master', 'feature'], description: 'Branch to deploy')
    }
    stages {
        stage('Deploy') {
            steps {
                sh """
                    cd /var/www/html
                    git fetch --all
                    git checkout ${params.BRANCH}
                    git pull origin ${params.BRANCH}
                """
            }
        }
    }
}
```

**🧠 Beginner Breakdown:**
- `pipeline { agent { label '...' } }` tells Jenkins which agent (by the label you gave its node) should actually run this job.
- `stages { stage('Name') { steps { ... } } }` breaks the work into named phases — these are exactly what shows up, one box per stage, in Jenkins's Stage View.
- `sh '''...'''` runs a block of shell commands on that agent, just like typing them into a terminal there.
- `parameters { choice(name: 'X', choices: [...]) }` adds a dropdown the person starting the build picks from; `${params.X}` later in the script reads back whatever they chose.

---

### Step 3: Click Save

---

### Step 4: Click Build with Parameters, choose `master`, click Build, then open the LBR page

Click **Build with Parameters**, choose `master`, click **Build**, then open the LBR page.

---

### Step 5: Build again with `feature` and check the LBR page again

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `pipeline { ... }  (Jenkinsfile)` | Defines the whole Jenkins Pipeline: which agent runs it, and the named stages/steps it executes in order. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://stlb01
```

**Expected Output:**

- Run **Build with Parameters** once with `master` and once with `feature`. After each run:
- The page changes to match the branch you deployed, and the console ends with `Finished: SUCCESS`.

---

## 📸 Screenshot Verification

![Day 78 Verification](./screenshots/day78.png)

---

## 🔧 Troubleshooting Common Issues

- **`checkout` fails because of local changes**
  - **Why it happens:** The other end never answered in time — usually a stopped service or a blocked port, not just a slow network.
  - **How to fix:** `git stash` or first:
    ```bash
    git checkout -- .
    ```

- **Branch not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** before the checkout:
    ```bash
    git fetch --all
    ```

- **The parameter is not used**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use `${params.BRANCH}` inside a double-quoted shell string.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 77](../DAY77/task-77-jenkins-deploy-pipeline.md)  |  [🏠 Home](../README.md)  |  [Day 79 ➡️](../DAY79/task-79-jenkins-deployment-job.md)
