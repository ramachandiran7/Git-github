# Day 67: Deploy Guest Book App on Kubernetes

| | |
|---|---|
| **Day** | 67 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A multi-tier Guestbook app (Redis master, Redis slaves and a PHP frontend) must be deployed.

**What you need to do:**
- Deploy the Guestbook app: a Redis master, Redis slaves and a PHP frontend, each exposed through its own service.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<DIGEST_FROM_TASK>`

---

## ✅ Step-by-Step Solution

### Step 1: Create `redis-master.yaml`

```bash
cat > redis-master.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-master
  labels:
    app: redis-master
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis-master
  template:
    metadata:
      labels:
        app: redis-master
    spec:
      containers:
        - name: master-redis-xfusion
          image: redis
          ports:
            - containerPort: 6379
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
apiVersion: v1
kind: Service
metadata:
  name: redis-master
spec:
  selector:
    app: redis-master
  ports:
    - port: 6379
      targetPort: 6379
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-slave
  labels:
    app: redis-slave
spec:
  replicas: 2
  selector:
    matchLabels:
      app: redis-slave
  template:
    metadata:
      labels:
        app: redis-slave
    spec:
      containers:
        - name: slave-redis-xfusion
          image: gcr.io/google_samples/gb-redisslave:v3
          ports:
            - containerPort: 6379
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
          env:
            - name: GET_HOSTS_FROM
              value: dns
apiVersion: v1
kind: Service
metadata:
  name: redis-slave
spec:
  selector:
    app: redis-slave
  ports:
    - port: 6379
      targetPort: 6379
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  labels:
    app: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: php-redis-xfusion
          image: gcr.io/google-samples/gb-frontend@sha256:<DIGEST_FROM_TASK>
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
          env:
            - name: GET_HOSTS_FROM
              value: dns
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30009
EOF
```

**🧠 Beginner Breakdown:**
- `cat > redis-master.yaml << 'EOF' … EOF` — creates `redis-master.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Deployment** manages a set of identical Pods on your behalf: it keeps the requested number running, and smoothly replaces them when you point it at a new image.
- A **Service** gives a stable network address to a *group* of Pods (whichever ones match its `selector`), so other things can reach them even as individual Pods are replaced underneath.
- Setting the Service's `type` to **NodePort** opens that exact port on *every* node in the cluster, so it's reachable from outside without any extra load balancer — simple for a lab, less common in a real production setup.
- The `selector` is how a Service (or a Deployment watching its own Pods) decides which Pods belong to it — it matches on the `labels` set under `metadata.labels` / `template.metadata.labels`. Mismatch the labels and the selector, and traffic simply goes nowhere.
- `env` sets environment variables inside the container — either a literal `value`, or, for anything secret, pulled in at start-up with `valueFrom.secretKeyRef` so the real value never has to appear in the YAML itself.
- `replicas` tells the Deployment exactly how many identical copies of the Pod template to keep running at all times, automatically restarting any that die.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

### Step 2: Create the resources

```bash
kubectl apply -f guestbook.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f guestbook.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `guestbook.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl get deploy,pods,svc             # 1 master, 2 slaves, 3 frontends Running
```

**🧠 Beginner Breakdown:**
- `kubectl get deploy,pods,svc` — Lists the current `deploy,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > redis-master.yaml << 'EOF'` | Creates `redis-master.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f guestbook.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `guestbook.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get deploy,pods,svc` | Lists the current `deploy,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- App button shows the Guestbook page. Copy the frontend image digest exactly from your task.

---

## 📸 Screenshot Verification

![Day 67 Verification](./screenshots/day67.png)

---

## 🔧 Troubleshooting Common Issues

- **Frontend cannot reach Redis**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Service names must be `redis-master` and `redis-slave`.

- **`InvalidImageName`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Copy the image digest exactly from the task.

- **Pods `Pending`**
  - **Why it happens:** Kubernetes hasn't been able to schedule or bind the resource yet — `describe` on it shows what it's waiting on.
  - **How to fix:** . Resource requests may be too high:
    ```bash
    kubectl describe pod
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 66](../DAY66/task-66-deploy-mysql-on-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 68 ➡️](../DAY68/task-68-set-up-jenkins-server.md)
