# Day 61: Init Containers in Kubernetes

| | |
|---|---|
| **Day** | 61 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A Deployment needs an init container that prepares data before the main container starts.

**What you need to do:**
- Create deployment `ic-deploy-datacenter` with an init container that writes a message to a shared volume, and a main container that reads it.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `ic-deploy-datacenter.yaml`

```bash
cat > ic-deploy-datacenter.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ic-deploy-datacenter
  labels:
    app: ic-datacenter
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ic-datacenter
  template:
    metadata:
      labels:
        app: ic-datacenter
    spec:
      volumes:
        - name: ic-volume-datacenter
          emptyDir: {}
      initContainers:
        - name: ic-msg-datacenter
          image: debian:latest
          command: ["/bin/bash", "-c", "echo Init Done - Welcome to xFusionCorp Industries > /ic/beta"]
          volumeMounts:
            - name: ic-volume-datacenter
              mountPath: /ic
      containers:
        - name: ic-main-datacenter
          image: debian:latest
          command: ["/bin/bash", "-c", "while true; do cat /ic/beta; sleep 5; done"]
          volumeMounts:
            - name: ic-volume-datacenter
              mountPath: /ic
EOF
```

**🧠 Beginner Breakdown:**
- `cat > ic-deploy-datacenter.yaml << 'EOF' … EOF` — creates `ic-deploy-datacenter.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Deployment** manages a set of identical Pods on your behalf: it keeps the requested number running, and smoothly replaces them when you point it at a new image.
- The `selector` is how a Service (or a Deployment watching its own Pods) decides which Pods belong to it — it matches on the `labels` set under `metadata.labels` / `template.metadata.labels`. Mismatch the labels and the selector, and traffic simply goes nowhere.
- `volumes` is declared once at the Pod level; each container's own `volumeMounts` then says *where inside that container* the volume should appear. Two containers mounting the *same* volume name is exactly how they end up sharing files.
- `initContainers` run one after another to completion *before* the Pod's main containers even start — a clean way to prepare something (write a file, wait for a dependency) that the real application needs already in place.
- `replicas` tells the Deployment exactly how many identical copies of the Pod template to keep running at all times, automatically restarting any that die.
- An `emptyDir` volume starts out empty and lives only as long as the Pod does — perfect for scratch space or for sharing files *between containers in the same Pod*, but it isn't "persistent" storage.

---

### Step 2: Create the resources

```bash
kubectl apply -f ic-deploy.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f ic-deploy.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `ic-deploy.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl get pods
kubectl logs -f deployment/ic-deploy-datacenter -c ic-main-datacenter
# Init Done - Welcome to xFusionCorp Industries
```

**🧠 Beginner Breakdown:**
- `kubectl get pods` — Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `kubectl logs -f deployment/ic-deploy-datacenter -c ic-main-datacenter` — Shows the console output of the pod `deployment/ic-deploy-datacenter`, specifically its `ic-main-datacenter` container (`-c`), since a pod can hold more than one (`-f` keeps following it live, instead of printing it once and returning).

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > ic-deploy-datacenter.yaml << 'EOF'` | Creates `ic-deploy-datacenter.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f ic-deploy.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `ic-deploy.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get pods` | Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl logs -f deployment/ic-deploy-datacenter -c ic-main-datacenter` | Shows the console output of the pod `deployment/ic-deploy-datacenter`, specifically its `ic-main-datacenter` container (`-c`), since a pod can hold more than one (`-f` keeps following it live, instead of printing it once and returning). |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl logs -f deployment/ic-deploy-datacenter -c ic-main-datacenter
```

**Expected Output:**

- The log prints the init message again and again.

---

## 📸 Screenshot Verification

![Day 61 Verification](./screenshots/day61.png)

---

## 🔧 Troubleshooting Common Issues

- **Cannot read logs**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Add `-c ic-main-datacenter`.

- **Pod stuck at `Init:`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** and check the init command syntax:
    ```bash
    kubectl describe pod
    ```

- **File missing in the main container**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Both containers must mount the same volume path.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 60](../DAY60/task-60-persistent-volumes-in-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 62 ➡️](../DAY62/task-62-manage-secrets-in-kubernetes.md)
