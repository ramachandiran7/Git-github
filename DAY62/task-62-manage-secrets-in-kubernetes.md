# Day 62: Manage Secrets in Kubernetes

| | |
|---|---|
| **Day** | 62 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A secret created from a file must be mounted inside a pod.

**What you need to do:**
- Secret `official` from `/opt/official.txt`.
- Pod `secret-devops` mounting it.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create the resources

```bash
kubectl create secret generic official --from-file=/opt/official.txt
```

**🧠 Beginner Breakdown:**
- `kubectl create secret generic official --from-file=/opt/official.txt` — Creates a Secret object called `official` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable.

---

### Step 2: Check the result

```bash
kubectl get secret official
```

**🧠 Beginner Breakdown:**
- `kubectl get secret official` — Lists the current `secret` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

### Step 3: Create `secret-devops.yaml`

```bash
cat > secret-devops.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: secret-devops
spec:
  volumes:
    - name: secret-volume
      secret:
        secretName: official
  containers:
    - name: secret-container-devops
      image: debian:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: secret-volume
          mountPath: /opt/demo           # path from your task
EOF
```

**🧠 Beginner Breakdown:**
- `cat > secret-devops.yaml << 'EOF' … EOF` — creates `secret-devops.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Pod** is the smallest thing you deploy in Kubernetes — one or more containers that always land on the same node and share the same network address.
- `volumes` is declared once at the Pod level; each container's own `volumeMounts` then says *where inside that container* the volume should appear. Two containers mounting the *same* volume name is exactly how they end up sharing files.

---

### Step 4: Create the resources

```bash
kubectl apply -f secret-pod.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f secret-pod.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `secret-pod.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 5: Check the result

```bash
kubectl exec secret-devops -c secret-container-devops -- cat /opt/demo/official.txt
```

**🧠 Beginner Breakdown:**
- `kubectl exec secret-devops -c secret-container-devops -- cat /opt/demo/official.txt` — Runs a command inside a container that's already running in the pod `secret-devops`, the Kubernetes equivalent of `docker exec`.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `kubectl create secret generic official --from-file=/opt/official.txt` | Creates a Secret object called `official` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable. |
| `kubectl get secret official` | Lists the current `secret` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `cat > secret-devops.yaml << 'EOF'` | Creates `secret-devops.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f secret-pod.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `secret-pod.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl exec secret-devops -c secret-container-devops -- cat /opt/demo/official.txt` | Runs a command inside a container that's already running in the pod `secret-devops`, the Kubernetes equivalent of `docker exec`. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl exec secret-devops -c secret-container-devops -- cat /opt/demo/official.txt
```

**Expected Output:**

- The secret content is printed.

---

## 📸 Screenshot Verification

![Day 62 Verification](./screenshots/day62.png)

---

## 🔧 Troubleshooting Common Issues

- **The secret key is not `official.txt`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `--from-file` uses the file name as the key. Keep the file name.

- **`secret not found`**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Create the secret before the pod.

- **Mount path is empty**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check `mountPath` and `secretName`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 61](../DAY61/task-61-init-containers-in-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 63 ➡️](../DAY63/task-63-deploy-iron-gallery-app-on-kubernetes.md)
