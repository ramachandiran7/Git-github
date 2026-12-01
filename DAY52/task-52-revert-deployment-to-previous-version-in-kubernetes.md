# Day 52: Revert Deployment to Previous Version in Kubernetes

| | |
|---|---|
| **Day** | 52 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A bad release must be rolled back to the previous Deployment revision.

**What you need to do:**
- Revert `nginx-deployment` to its previous revision.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Update the resources

```bash
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
kubectl rollout status deployment/nginx-deployment
```

**🧠 Beginner Breakdown:**
- `kubectl rollout history deployment/nginx-deployment` — Lists the past revisions Kubernetes has kept for this Deployment, so you can see what's available to roll back to.
- `kubectl rollout undo deployment/nginx-deployment` — Rolls the `nginx-deployment` Deployment back to its previous revision — Kubernetes keeps a short history of past versions specifically so this is possible.
- `kubectl rollout status deployment/nginx-deployment` — Watches the `nginx-deployment` Deployment's rollout and reports once every new Pod is up and healthy (or tells you if it's stuck).

---

### Step 2: Check the result

```bash
kubectl get pods
kubectl describe deployment nginx-deployment | grep -i image          # previous image back
```

**🧠 Beginner Breakdown:**
- `kubectl get pods` — Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `kubectl describe deployment nginx-deployment | grep -i image` — Shows the full definition, current status, *and* recent events for one specific deployment called `nginx-deployment` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `kubectl rollout history deployment/nginx-deployment` | Lists the past revisions Kubernetes has kept for this Deployment, so you can see what's available to roll back to. |
| `kubectl rollout undo deployment/nginx-deployment` | Rolls the `nginx-deployment` Deployment back to its previous revision — Kubernetes keeps a short history of past versions specifically so this is possible. |
| `kubectl rollout status deployment/nginx-deployment` | Watches the `nginx-deployment` Deployment's rollout and reports once every new Pod is up and healthy (or tells you if it's stuck). |
| `kubectl get pods` | Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl describe deployment nginx-deployment \| grep -i image` | Shows the full definition, current status, *and* recent events for one specific deployment called `nginx-deployment` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl rollout status deployment/nginx-deployment
kubectl describe deployment nginx-deployment
```

**Expected Output:**

- The previous image is back and the rollout reports success.

---

## 📸 Screenshot Verification

![Day 52 Verification](./screenshots/day52.png)

---

## 🔧 Troubleshooting Common Issues

- **`no rollout history found`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Only one revision exists. Update first.

- **Same image after undo**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** then use `--to-revision=<N>`:
    ```bash
    kubectl rollout history
    ```

- **Pods still terminating**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Wait for:
    ```bash
    kubectl rollout status
    ```

---

## 💡 Additional Tips

- to go to a specific revision: `kubectl rollout undo deployment/nginx-deployment --to-revision=<N>`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 51](../DAY51/task-51-execute-rolling-updates-in-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 53 ➡️](../DAY53/task-53-resolve-volumemounts-issue-in-kubernetes.md)
