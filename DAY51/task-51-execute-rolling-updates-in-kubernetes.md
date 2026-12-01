# Day 51: Execute Rolling Updates in Kubernetes

| | |
|---|---|
| **Day** | 51 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A running Deployment must be moved to a newer image version with a rolling update.

**What you need to do:**
- Update `nginx-deployment` to `nginx:1.19`.
- Container name `nginx-container`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Check the result

```bash
kubectl get deployment nginx-deployment -o wide                       # note container name
```

**🧠 Beginner Breakdown:**
- `kubectl get deployment nginx-deployment -o wide` — Lists the current `deployment` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

### Step 2: Update the resources

```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.19
kubectl rollout status deployment/nginx-deployment
```

**🧠 Beginner Breakdown:**
- `kubectl set image deployment/nginx-deployment nginx-container=nginx:1.19` — Tells the `nginx-deployment` Deployment to use a new container image (nginx-container=nginx:1.19) and triggers a rolling update straight away, without you having to edit and re-apply the whole YAML file.
- `kubectl rollout status deployment/nginx-deployment` — Watches the `nginx-deployment` Deployment's rollout and reports once every new Pod is up and healthy (or tells you if it's stuck).

---

### Step 3: Check the result

```bash
kubectl get pods
kubectl describe deployment nginx-deployment | grep -i image
```

**🧠 Beginner Breakdown:**
- `kubectl get pods` — Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `kubectl describe deployment nginx-deployment | grep -i image` — Shows the full definition, current status, *and* recent events for one specific deployment called `nginx-deployment` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `kubectl get deployment nginx-deployment -o wide` | Lists the current `deployment` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl set image deployment/nginx-deployment nginx-container=nginx:1.19` | Tells the `nginx-deployment` Deployment to use a new container image (nginx-container=nginx:1.19) and triggers a rolling update straight away, without you having to edit and re-apply the whole YAML file. |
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

- The image shows `nginx:1.19` and every pod is `Running`.

---

## 📸 Screenshot Verification

![Day 51 Verification](./screenshots/day51.png)

---

## 🔧 Troubleshooting Common Issues

- **`unable to find container named`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Wrong container name:
    ```bash
    kubectl get deploy nginx-deployment -o wide
    ```

- **Rollout stuck**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** and check the image tag exists:
    ```bash
    kubectl describe pods
    ```

- **Old image still shown**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Wait for , then describe again:
    ```bash
    kubectl rollout status
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 50](../DAY50/task-50-set-resource-limits-in-kubernetes-pods.md)  |  [🏠 Home](../README.md)  |  [Day 52 ➡️](../DAY52/task-52-revert-deployment-to-previous-version-in-kubernetes.md)
