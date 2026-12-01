# Day 65: Deploy Redis Deployment on Kubernetes

| | |
|---|---|
| **Day** | 65 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

Redis must run with settings from a ConfigMap and the specified volumes and resources.

**What you need to do:**
- Deploy Redis as `redis-deployment` with a ConfigMap-based config, an emptyDir data volume and a CPU request.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `my-redis-config.yaml`

```bash
cat > my-redis-config.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-redis-config
data:
  redis-config: |
    maxmemory 2mb
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      volumes:
        - name: data
          emptyDir: {}
        - name: redis-config
          configMap:
            name: my-redis-config
      containers:
        - name: redis-container
          image: redis:alpine
          ports:
            - containerPort: 6379
          resources:
            requests:
              cpu: "1"
          volumeMounts:
            - name: data
              mountPath: /redis-master-data
            - name: redis-config
              mountPath: /redis-master
EOF
```

**🧠 Beginner Breakdown:**
- `cat > my-redis-config.yaml << 'EOF' … EOF` — creates `my-redis-config.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **ConfigMap** holds non-secret configuration data that a Pod can read as files or environment variables, kept separate from the container image itself.
- A **Deployment** manages a set of identical Pods on your behalf: it keeps the requested number running, and smoothly replaces them when you point it at a new image.
- The `selector` is how a Service (or a Deployment watching its own Pods) decides which Pods belong to it — it matches on the `labels` set under `metadata.labels` / `template.metadata.labels`. Mismatch the labels and the selector, and traffic simply goes nowhere.
- `volumes` is declared once at the Pod level; each container's own `volumeMounts` then says *where inside that container* the volume should appear. Two containers mounting the *same* volume name is exactly how they end up sharing files.
- `replicas` tells the Deployment exactly how many identical copies of the Pod template to keep running at all times, automatically restarting any that die.
- An `emptyDir` volume starts out empty and lives only as long as the Pod does — perfect for scratch space or for sharing files *between containers in the same Pod*, but it isn't "persistent" storage.

---

### Step 2: Create the resources

```bash
kubectl apply -f redis.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f redis.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `redis.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl get pods                        # Running
kubectl exec deploy/redis-deployment -- ls /redis-master
```

**🧠 Beginner Breakdown:**
- `kubectl get pods` — Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `kubectl exec deploy/redis-deployment -- ls /redis-master` — Runs a command inside a container that's already running in the pod `deploy/redis-deployment`, the Kubernetes equivalent of `docker exec`.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > my-redis-config.yaml << 'EOF'` | Creates `my-redis-config.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f redis.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `redis.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get pods` | Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl exec deploy/redis-deployment -- ls /redis-master` | Runs a command inside a container that's already running in the pod `deploy/redis-deployment`, the Kubernetes equivalent of `docker exec`. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pods
kubectl exec deploy/redis-deployment -- ls /redis-master
```

**Expected Output:**

- The pod is `Running` and the config file is listed.

---

## 📸 Screenshot Verification

![Day 65 Verification](./screenshots/day65.png)

---

## 🔧 Troubleshooting Common Issues

- **`configmap not found`**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Create the ConfigMap first or keep it in the same file.

- **Pod `Pending`**
  - **Why it happens:** Kubernetes hasn't been able to schedule or bind the resource yet — `describe` on it shows what it's waiting on.
  - **How to fix:** The CPU request of `1` may exceed the node. Use the task's value.

- **Config not mounted**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `mountPath: /redis-master`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 64](../DAY64/task-64-fix-python-app-deployed-on-kubernetes-cluster.md)  |  [🏠 Home](../README.md)  |  [Day 66 ➡️](../DAY66/task-66-deploy-mysql-on-kubernetes.md)
