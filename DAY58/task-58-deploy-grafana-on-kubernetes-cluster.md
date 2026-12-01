# Day 58: Deploy Grafana on Kubernetes Cluster

| | |
|---|---|
| **Day** | 58 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Grafana must be deployed in the cluster and exposed with a NodePort service.

**What you need to do:**
- Deployment `grafana-deployment-nautilus` and a NodePort service on `<NODEPORT>`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<NODEPORT>`

---

## ✅ Step-by-Step Solution

### Step 1: Create `grafana-deployment-nautilus.yaml`

```bash
cat > grafana-deployment-nautilus.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana-deployment-nautilus
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
        - name: grafana
          image: grafana/grafana:latest
          ports:
            - containerPort: 3000
apiVersion: v1
kind: Service
metadata:
  name: grafana-service-nautilus
spec:
  type: NodePort
  selector:
    app: grafana
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 32000
EOF
```

**🧠 Beginner Breakdown:**
- `cat > grafana-deployment-nautilus.yaml << 'EOF' … EOF` — creates `grafana-deployment-nautilus.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Deployment** manages a set of identical Pods on your behalf: it keeps the requested number running, and smoothly replaces them when you point it at a new image.
- A **Service** gives a stable network address to a *group* of Pods (whichever ones match its `selector`), so other things can reach them even as individual Pods are replaced underneath.
- Setting the Service's `type` to **NodePort** opens that exact port on *every* node in the cluster, so it's reachable from outside without any extra load balancer — simple for a lab, less common in a real production setup.
- The `selector` is how a Service (or a Deployment watching its own Pods) decides which Pods belong to it — it matches on the `labels` set under `metadata.labels` / `template.metadata.labels`. Mismatch the labels and the selector, and traffic simply goes nowhere.
- `replicas` tells the Deployment exactly how many identical copies of the Pod template to keep running at all times, automatically restarting any that die.

---

### Step 2: Create the resources

```bash
kubectl apply -f grafana.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f grafana.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `grafana.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl get pods,svc
```

**🧠 Beginner Breakdown:**
- `kubectl get pods,svc` — Lists the current `pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > grafana-deployment-nautilus.yaml << 'EOF'` | Creates `grafana-deployment-nautilus.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f grafana.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `grafana.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get pods,svc` | Lists the current `pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- the Grafana login page opens via the lab's website button.

---

## 📸 Screenshot Verification

![Day 58 Verification](./screenshots/day58.png)

---

## 🔧 Troubleshooting Common Issues

- **Service not reachable**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The `nodePort` must match the task:
    ```bash
    kubectl get svc
    ```

- **`ImagePullBackOff`**
  - **Why it happens:** Kubernetes can't download that container image — almost always a typo in the image name or tag.
  - **How to fix:** Check the spelling of `grafana/grafana:latest`.

- **Selector mismatch**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The deployment and service must share the same label.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 57](../DAY57/task-57-print-environment-variables.md)  |  [🏠 Home](../README.md)  |  [Day 59 ➡️](../DAY59/task-59-troubleshoot-deployment-issues-in-kubernetes.md)
