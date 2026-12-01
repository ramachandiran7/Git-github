# Day 48: Deploy Pods in Kubernetes Cluster

| | |
|---|---|
| **Day** | 48 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A Pod must be created in the cluster with a given image, container name and label.

**What you need to do:**
- Pod `pod-httpd`, image `httpd:latest`, container `httpd-container`, label `app: httpd_app`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `pod-httpd.yaml`

```bash
cat > pod-httpd.yaml << 'EOF'
# pod-httpd.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-httpd
  labels:
    app: httpd_app
spec:
  containers:
    - name: httpd-container
      image: httpd:latest
EOF
```

**🧠 Beginner Breakdown:**
- `cat > pod-httpd.yaml << 'EOF' … EOF` — creates `pod-httpd.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Pod** is the smallest thing you deploy in Kubernetes — one or more containers that always land on the same node and share the same network address.

---

### Step 2: Create the resources

```bash
kubectl apply -f pod-httpd.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f pod-httpd.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `pod-httpd.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl get pods --show-labels         # STATUS Running
```

**🧠 Beginner Breakdown:**
- `kubectl get pods --show-labels` — Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > pod-httpd.yaml << 'EOF'` | Creates `pod-httpd.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f pod-httpd.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `pod-httpd.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get pods --show-labels` | Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pods --show-labels
```

**Expected Output:**

- STATUS is `Running` and the label `app=httpd_app` is shown.

---

## 📸 Screenshot Verification

![Day 48 Verification](./screenshots/day48.png)

---

## 🔧 Troubleshooting Common Issues

- **`ImagePullBackOff`**
  - **Why it happens:** Kubernetes can't download that container image — almost always a typo in the image name or tag.
  - **How to fix:** Image name typo:
    ```bash
    kubectl describe pod pod-httpd
    ```

- **Cannot find the pod by label**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The label must be `app: httpd_app`.

- **`error converting YAML`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Indentation. Use 2 spaces and no tabs.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 47](../DAY47/task-47-docker-python-app.md)  |  [🏠 Home](../README.md)  |  [Day 49 ➡️](../DAY49/task-49-deploy-applications-with-kubernetes-deployments.md)
