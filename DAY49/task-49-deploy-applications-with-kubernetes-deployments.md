# Day 49: Deploy Applications with Kubernetes Deployments

| | |
|---|---|
| **Day** | 49 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

An application must be run as a Kubernetes Deployment.

**What you need to do:**
- Deployment `nginx`, image `nginx:latest` (tag explicit).

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create the resources

```bash
kubectl create deployment nginx --image=nginx:latest
```

**🧠 Beginner Breakdown:**
- `kubectl create deployment nginx --image=nginx:latest` — Creates a Deployment called `nginx` running the image `nginx:latest`, as a quick one-liner alternative to writing a full YAML file.

---

### Step 2: Check the result

```bash
kubectl get deployments
kubectl get pods
```

**🧠 Beginner Breakdown:**
- `kubectl get deployments` — Lists the current `deployments` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `kubectl get pods` — Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

### Step 3: Create `nginx.yaml`

YAML alternative:

```bash
cat > nginx.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
EOF
```

**🧠 Beginner Breakdown:**
- `cat > nginx.yaml << 'EOF' … EOF` — creates `nginx.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Deployment** manages a set of identical Pods on your behalf: it keeps the requested number running, and smoothly replaces them when you point it at a new image.
- The `selector` is how a Service (or a Deployment watching its own Pods) decides which Pods belong to it — it matches on the `labels` set under `metadata.labels` / `template.metadata.labels`. Mismatch the labels and the selector, and traffic simply goes nowhere.
- `replicas` tells the Deployment exactly how many identical copies of the Pod template to keep running at all times, automatically restarting any that die.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `kubectl create deployment nginx --image=nginx:latest` | Creates a Deployment called `nginx` running the image `nginx:latest`, as a quick one-liner alternative to writing a full YAML file. |
| `kubectl get deployments` | Lists the current `deployments` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl get pods` | Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `cat > nginx.yaml << 'EOF'` | Creates `nginx.yaml` with the content shown in that step, in one paste. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get deployments
kubectl get pods
```

**Expected Output:**

- The deployment `nginx` shows READY `1/1` and its pod is `Running`.

---

## 📸 Screenshot Verification

![Day 49 Verification](./screenshots/day49.png)

---

## 🔧 Troubleshooting Common Issues

- **`ImagePullBackOff`**
  - **Why it happens:** Kubernetes can't download that container image — almost always a typo in the image name or tag.
  - **How to fix:** Use exactly `nginx:latest`.

- **Wrong object name**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The deployment is named `nginx`.

- **`AlreadyExists`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** then recreate:
    ```bash
    kubectl delete deployment nginx
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 48](../DAY48/task-48-deploy-pods-in-kubernetes-cluster.md)  |  [🏠 Home](../README.md)  |  [Day 50 ➡️](../DAY50/task-50-set-resource-limits-in-kubernetes-pods.md)
