# Day 50: Set Resource Limits in Kubernetes Pods

| | |
|---|---|
| **Day** | 50 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A pod must be created with specific CPU and memory requests and limits.

**What you need to do:**
- Pod `httpd-pod`, container `httpd-container` (`httpd:latest`), requests memory 15Mi / cpu 100m, limits memory 20Mi / cpu 100m.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `httpd-pod.yaml`

```bash
cat > httpd-pod.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: httpd-pod
spec:
  containers:
    - name: httpd-container
      image: httpd:latest
      resources:
        requests:
          memory: "15Mi"
          cpu: "100m"
        limits:
          memory: "20Mi"
          cpu: "100m"
EOF
```

**🧠 Beginner Breakdown:**
- `cat > httpd-pod.yaml << 'EOF' … EOF` — creates `httpd-pod.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Pod** is the smallest thing you deploy in Kubernetes — one or more containers that always land on the same node and share the same network address.
- `resources.requests` is what the Pod is guaranteed to get (Kubernetes uses this number to decide which node has room to schedule it); `resources.limits` is the hard ceiling it's never allowed to exceed.

---

### Step 2: Create the resources

```bash
kubectl apply -f httpd-pod.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f httpd-pod.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `httpd-pod.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl describe pod httpd-pod | grep -A6 -i -E 'limits|requests'
```

**🧠 Beginner Breakdown:**
- `kubectl describe pod httpd-pod | grep -A6 -i -E 'limits|requests'` — Shows the full definition, current status, *and* recent events for one specific pod called `httpd-pod` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > httpd-pod.yaml << 'EOF'` | Creates `httpd-pod.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f httpd-pod.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `httpd-pod.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl describe pod httpd-pod \| grep -A6 -i -E 'limits\|requests'` | Shows the full definition, current status, *and* recent events for one specific pod called `httpd-pod` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pod httpd-pod
kubectl describe pod httpd-pod
```

**Expected Output:**

- The pod is `Running` and the describe output shows the requests and limits from the task.

---

## 📸 Screenshot Verification

![Day 50 Verification](./screenshots/day50.png)

---

## 🔧 Troubleshooting Common Issues

- **Pod `OOMKilled`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The limit is too low for the image. Keep the values from the task.

- **Pod `Pending`**
  - **Why it happens:** Kubernetes hasn't been able to schedule or bind the resource yet — `describe` on it shows what it's waiting on.
  - **How to fix:** Requests larger than node capacity:
    ```bash
    kubectl describe pod
    ```

- **Field rejected**
  - **Why it happens:** The remote branch has commits your local copy doesn't, so Git refuses to overwrite them blindly.
  - **How to fix:** Memory units are `Mi` and CPU is `100m`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 49](../DAY49/task-49-deploy-applications-with-kubernetes-deployments.md)  |  [🏠 Home](../README.md)  |  [Day 51 ➡️](../DAY51/task-51-execute-rolling-updates-in-kubernetes.md)
