# Day 64: Fix Python App Deployed on Kubernetes Cluster

| | |
|---|---|
| **Day** | 64 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A Flask app deployed on Kubernetes is not reachable. Fix its Deployment and Service.

**What you need to do:**
- Image should be `poroko/flask-demo-app`.
- Service port/targetPort `5000`.
- Keep nodePort.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Check the result

```bash
kubectl get deploy,pods,svc
kubectl describe pod <python-pod> | tail -15                 # ImagePullBackOff = wrong image
```

**🧠 Beginner Breakdown:**
- `kubectl get deploy,pods,svc` — Lists the current `deploy,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `kubectl describe pod <python-pod> | tail -15` — Shows the full definition, current status, *and* recent events for one specific pod called `<python-pod>` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom.

---

### Step 2: Update the resources

```bash
kubectl edit deployment python-deployment-devops
#   image: poroko/flask-demo-app
```

**🧠 Beginner Breakdown:**
- `kubectl edit deployment python-deployment-devops` — Opens the *live* definition of `python-deployment-devops` straight from the cluster in an editor, so you can change it directly — Kubernetes applies your edit the moment you save and exit.

---

### Step 3: Update the resources

```bash
kubectl edit svc python-service-devops
#   port: 5000
#   targetPort: 5000
#   nodePort: 32345  (leave unchanged)
```

**🧠 Beginner Breakdown:**
- `kubectl edit svc python-service-devops` — Opens the *live* definition of `python-service-devops` straight from the cluster in an editor, so you can change it directly — Kubernetes applies your edit the moment you save and exit.

---

### Step 4: Update the resources

```bash
kubectl rollout status deployment/python-deployment-devops
```

**🧠 Beginner Breakdown:**
- `kubectl rollout status deployment/python-deployment-devops` — Watches the `python-deployment-devops` Deployment's rollout and reports once every new Pod is up and healthy (or tells you if it's stuck).

---

### Step 5: Check the result

```bash
kubectl get pods,svc
```

**🧠 Beginner Breakdown:**
- `kubectl get pods,svc` — Lists the current `pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `kubectl get deploy,pods,svc` | Lists the current `deploy,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl describe pod <python-pod> \| tail -15` | Shows the full definition, current status, *and* recent events for one specific pod called `<python-pod>` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom. |
| `kubectl edit deployment python-deployment-devops` | Opens the *live* definition of `python-deployment-devops` straight from the cluster in an editor, so you can change it directly — Kubernetes applies your edit the moment you save and exit. |
| `kubectl edit svc python-service-devops` | Opens the *live* definition of `python-service-devops` straight from the cluster in an editor, so you can change it directly — Kubernetes applies your edit the moment you save and exit. |
| `kubectl rollout status deployment/python-deployment-devops` | Watches the `python-deployment-devops` Deployment's rollout and reports once every new Pod is up and healthy (or tells you if it's stuck). |
| `kubectl get pods,svc` | Lists the current `pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- App button shows `Hello World ...`. Use the real names from `kubectl get`.

---

## 📸 Screenshot Verification

![Day 64 Verification](./screenshots/day64.png)

---

## 🔧 Troubleshooting Common Issues

- **`ImagePullBackOff`**
  - **Why it happens:** Kubernetes can't download that container image — almost always a typo in the image name or tag.
  - **How to fix:** Use `poroko/flask-demo-app`.

- **Service not reachable**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `port` and `targetPort` must both be 5000.

- **Editing the wrong object**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Take the names from:
    ```bash
    kubectl get deploy,svc
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 63](../DAY63/task-63-deploy-iron-gallery-app-on-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 65 ➡️](../DAY65/task-65-deploy-redis-deployment-on-kubernetes.md)
