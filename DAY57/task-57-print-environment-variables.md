# Day 57: Print Environment Variables

| | |
|---|---|
| **Day** | 57 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A pod must print a message built from environment variables.

**What you need to do:**
- Pod `print-envars-greeting`, container `print-env-container` (image `bash`), env `GREETING`, `COMPANY`, `GROUP`, prints them.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `print-envars-greeting.yaml`

```bash
cat > print-envars-greeting.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: print-envars-greeting
spec:
  restartPolicy: Never
  containers:
    - name: print-env-container
      image: bash
      command: ["/bin/sh", "-c", 'echo "$(GREETING) $(COMPANY) $(GROUP)"']
      env:
        - name: GREETING
          value: "Welcome to"
        - name: COMPANY
          value: "DevOps"
        - name: GROUP
          value: "Industries"
EOF
```

**🧠 Beginner Breakdown:**
- `cat > print-envars-greeting.yaml << 'EOF' … EOF` — creates `print-envars-greeting.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Pod** is the smallest thing you deploy in Kubernetes — one or more containers that always land on the same node and share the same network address.
- `env` sets environment variables inside the container — either a literal `value`, or, for anything secret, pulled in at start-up with `valueFrom.secretKeyRef` so the real value never has to appear in the YAML itself.

---

### Step 2: Create the resources

```bash
kubectl apply -f print-env.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f print-env.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `print-env.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl logs print-envars-greeting     # Welcome to DevOps Industries
```

**🧠 Beginner Breakdown:**
- `kubectl logs print-envars-greeting` — Shows the console output of the pod `print-envars-greeting`.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > print-envars-greeting.yaml << 'EOF'` | Creates `print-envars-greeting.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f print-env.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `print-env.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl logs print-envars-greeting` | Shows the console output of the pod `print-envars-greeting`. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl logs print-envars-greeting
```

**Expected Output:**

- The three variables are printed on one line. The pod status `Completed` is normal.

---

## 📸 Screenshot Verification

![Day 57 Verification](./screenshots/day57.png)

---

## 🔧 Troubleshooting Common Issues

- **`$(GREETING)` printed literally**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check the `env` names and use the exact `$(VAR)` syntax.

- **Pod shows `Completed`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Normal for a one-shot pod. Read:
    ```bash
    kubectl logs
    ```

- **`CrashLoopBackOff`**
  - **Why it happens:** The container starts, immediately exits, and Kubernetes keeps retrying — the real cause is in the container's own logs, not in Kubernetes itself.
  - **How to fix:** Set `restartPolicy: Never`.

---

## 💡 Additional Tips

- use the exact env values from your task. The pod ends in `Completed`; that is normal.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 56](../DAY56/task-56-deploy-nginx-web-server-on-kubernetes-cluster.md)  |  [🏠 Home](../README.md)  |  [Day 58 ➡️](../DAY58/task-58-deploy-grafana-on-kubernetes-cluster.md)
