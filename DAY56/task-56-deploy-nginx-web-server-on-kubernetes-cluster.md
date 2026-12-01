# Day 56: Deploy Nginx Web Server on Kubernetes Cluster

| | |
|---|---|
| **Day** | 56 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

Nginx must be deployed with several replicas and exposed outside the cluster through a NodePort service.

**What you need to do:**
- Deployment `nginx-deployment` (3 replicas, `nginx:latest`, container `nginx-container`, label `app: nginx`) and NodePort service `nginx-service` on `<NODEPORT>`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<NODEPORT>`

---

## ✅ Step-by-Step Solution

### Step 1: Create `nginx-deployment.yaml`

```bash
cat > nginx-deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx-container
          image: nginx:latest
          ports:
            - containerPort: 80
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30011
EOF
```

**🧠 Beginner Breakdown:**
- `cat > nginx-deployment.yaml << 'EOF' … EOF` — creates `nginx-deployment.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Deployment** manages a set of identical Pods on your behalf: it keeps the requested number running, and smoothly replaces them when you point it at a new image.
- A **Service** gives a stable network address to a *group* of Pods (whichever ones match its `selector`), so other things can reach them even as individual Pods are replaced underneath.
- Setting the Service's `type` to **NodePort** opens that exact port on *every* node in the cluster, so it's reachable from outside without any extra load balancer — simple for a lab, less common in a real production setup.
- The `selector` is how a Service (or a Deployment watching its own Pods) decides which Pods belong to it — it matches on the `labels` set under `metadata.labels` / `template.metadata.labels`. Mismatch the labels and the selector, and traffic simply goes nowhere.
- `replicas` tells the Deployment exactly how many identical copies of the Pod template to keep running at all times, automatically restarting any that die.

---

### Step 2: Create the resources

```bash
kubectl apply -f nginx.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f nginx.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `nginx.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl get deploy,pods,svc
```

**🧠 Beginner Breakdown:**
- `kubectl get deploy,pods,svc` — Lists the current `deploy,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > nginx-deployment.yaml << 'EOF'` | Creates `nginx-deployment.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f nginx.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `nginx.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get deploy,pods,svc` | Lists the current `deploy,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- lab **App** button shows the Nginx welcome page.

---

## 📸 Screenshot Verification

![Day 56 Verification](./screenshots/day56.png)

---

## 🔧 Troubleshooting Common Issues

- **`nodePort` out of range**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The allowed range is 30000 to 32767.

- **The service has no endpoints**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The selector must match the pod labels (`app: nginx`).

- **Port already allocated**
  - **Why it happens:** Another process (or container) has already grabbed that network port, so the new one can't bind to it.
  - **How to fix:** Use the task's nodePort and delete any old service.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 55](../DAY55/task-55-kubernetes-sidecar-containers.md)  |  [🏠 Home](../README.md)  |  [Day 57 ➡️](../DAY57/task-57-print-environment-variables.md)
