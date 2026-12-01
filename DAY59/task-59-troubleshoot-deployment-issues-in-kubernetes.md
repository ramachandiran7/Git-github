# Day 59: Troubleshoot Deployment issues in Kubernetes

| | |
|---|---|
| **Day** | 59 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A Redis Deployment is failing. Troubleshoot the cause and fix it.

**What you need to do:**
- `redis-deployment` is down: wrong image tag (`redis:alpin`) and wrong ConfigMap name (`redis-cofig`).

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Check the result

```bash
kubectl get pods
kubectl describe pod <redis-pod> | tail -20       # ImagePullBackOff / ConfigMap not found
kubectl get configmap                              # real ConfigMap name
```

**🧠 Beginner Breakdown:**
- `kubectl get pods` — Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `kubectl describe pod <redis-pod> | tail -20` — Shows the full definition, current status, *and* recent events for one specific pod called `<redis-pod>` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom.
- `kubectl get configmap` — Lists the current `configmap` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

### Step 2: Update the resources

```bash
kubectl edit deployment redis-deployment
#   image: redis:alpine
#   configMap: name: redis-config
```

**🧠 Beginner Breakdown:**
- `kubectl edit deployment redis-deployment` — Opens the *live* definition of `redis-deployment` straight from the cluster in an editor, so you can change it directly — Kubernetes applies your edit the moment you save and exit.

---

### Step 3: Update the resources

```bash
kubectl rollout status deployment/redis-deployment
```

**🧠 Beginner Breakdown:**
- `kubectl rollout status deployment/redis-deployment` — Watches the `redis-deployment` Deployment's rollout and reports once every new Pod is up and healthy (or tells you if it's stuck).

---

### Step 4: Check the result

```bash
kubectl get pods                                   # Running
```

**🧠 Beginner Breakdown:**
- `kubectl get pods` — Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `kubectl get pods` | Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl describe pod <redis-pod> \| tail -20` | Shows the full definition, current status, *and* recent events for one specific pod called `<redis-pod>` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom. |
| `kubectl get configmap` | Lists the current `configmap` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl edit deployment redis-deployment` | Opens the *live* definition of `redis-deployment` straight from the cluster in an editor, so you can change it directly — Kubernetes applies your edit the moment you save and exit. |
| `kubectl rollout status deployment/redis-deployment` | Watches the `redis-deployment` Deployment's rollout and reports once every new Pod is up and healthy (or tells you if it's stuck). |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pods
kubectl rollout status deployment/redis-deployment
```

**Expected Output:**

- The Redis pod is `Running` and the rollout completes.

---

## 📸 Screenshot Verification

![Day 59 Verification](./screenshots/day59.png)

---

## 🔧 Troubleshooting Common Issues

- **Pod `ImagePullBackOff`**
  - **Why it happens:** Kubernetes can't download that container image — almost always a typo in the image name or tag.
  - **How to fix:** Fix the image tag (`redis:alpine`).

- **`configmap not found`**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** and use the real name:
    ```bash
    kubectl get configmap
    ```

- **The edit was not applied**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** After `kubectl edit`, check:
    ```bash
    kubectl rollout status
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 58](../DAY58/task-58-deploy-grafana-on-kubernetes-cluster.md)  |  [🏠 Home](../README.md)  |  [Day 60 ➡️](../DAY60/task-60-persistent-volumes-in-kubernetes.md)
