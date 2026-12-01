# Day 66: Deploy MySQL on Kubernetes

| | |
|---|---|
| **Day** | 66 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

MySQL must run on Kubernetes with persistent storage, Secrets for credentials and a NodePort service.

**What you need to do:**
- Deploy MySQL with PV and PVC storage, three Secrets for the credentials, and a NodePort service.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<DB_NAME>` `<PASS>` `<ROOT_PASS>` `<USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Create the resources

```bash
kubectl create secret generic mysql-root-pass --from-literal=password=<ROOT_PASS>
kubectl create secret generic mysql-user-pass --from-literal=username=<USER> --from-literal=password=<PASS>
kubectl create secret generic mysql-db-url --from-literal=database=<DB_NAME>
```

**🧠 Beginner Breakdown:**
- `kubectl create secret generic mysql-root-pass --from-literal=password=<ROOT_PASS>` — Creates a Secret object called `mysql-root-pass` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable.
- `kubectl create secret generic mysql-user-pass --from-literal=username=<USER> --from-literal=password=<PASS>` — Creates a Secret object called `mysql-user-pass` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable.
- `kubectl create secret generic mysql-db-url --from-literal=database=<DB_NAME>` — Creates a Secret object called `mysql-db-url` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable.

---

### Step 2: Check the result

```bash
kubectl get secrets
```

**🧠 Beginner Breakdown:**
- `kubectl get secrets` — Lists the current `secrets` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

### Step 3: Create `mysql-pv.yaml`

```bash
cat > mysql-pv.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  storageClassName: manual
  capacity:
    storage: 250Mi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/data
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 250Mi
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-deployment
  labels:
    app: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: mysql-pv-claim
      containers:
        - name: mysql-container
          image: mysql:5.7
          ports:
            - containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-root-pass
                  key: password
            - name: MYSQL_DATABASE
              valueFrom:
                secretKeyRef:
                  name: mysql-db-url
                  key: database
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef:
                  name: mysql-user-pass
                  key: username
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-user-pass
                  key: password
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  type: NodePort
  selector:
    app: mysql
  ports:
    - port: 3306
      targetPort: 3306
      nodePort: 30007
EOF
```

**🧠 Beginner Breakdown:**
- `cat > mysql-pv.yaml << 'EOF' … EOF` — creates `mysql-pv.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **PersistentVolume (PV)** represents a real, physical chunk of storage made available to the cluster.
- A **PersistentVolumeClaim (PVC)** is a *request* for storage made by (or for) a Pod; Kubernetes matches it up with a PersistentVolume that can satisfy it.
- A **Deployment** manages a set of identical Pods on your behalf: it keeps the requested number running, and smoothly replaces them when you point it at a new image.
- A **Service** gives a stable network address to a *group* of Pods (whichever ones match its `selector`), so other things can reach them even as individual Pods are replaced underneath.
- Setting the Service's `type` to **NodePort** opens that exact port on *every* node in the cluster, so it's reachable from outside without any extra load balancer — simple for a lab, less common in a real production setup.
- The `selector` is how a Service (or a Deployment watching its own Pods) decides which Pods belong to it — it matches on the `labels` set under `metadata.labels` / `template.metadata.labels`. Mismatch the labels and the selector, and traffic simply goes nowhere.
- `volumes` is declared once at the Pod level; each container's own `volumeMounts` then says *where inside that container* the volume should appear. Two containers mounting the *same* volume name is exactly how they end up sharing files.
- `env` sets environment variables inside the container — either a literal `value`, or, for anything secret, pulled in at start-up with `valueFrom.secretKeyRef` so the real value never has to appear in the YAML itself.
- `replicas` tells the Deployment exactly how many identical copies of the Pod template to keep running at all times, automatically restarting any that die.
- A `hostPath` volume points straight at a folder on the node's own disk — simple for a lab, but risky in a real cluster since it ties the Pod to one specific machine.

---

### Step 4: Create the resources

```bash
kubectl apply -f mysql.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f mysql.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `mysql.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 5: Check the result

```bash
kubectl get pv,pvc,pods,svc             # PVC Bound, pod Running
```

**🧠 Beginner Breakdown:**
- `kubectl get pv,pvc,pods,svc` — Lists the current `pv,pvc,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `kubectl create secret generic mysql-root-pass --from-literal=password=<ROOT_PASS>` | Creates a Secret object called `mysql-root-pass` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable. |
| `kubectl create secret generic mysql-user-pass --from-literal=username=<USER> --from-lit…` | Creates a Secret object called `mysql-user-pass` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable. |
| `kubectl create secret generic mysql-db-url --from-literal=database=<DB_NAME>` | Creates a Secret object called `mysql-db-url` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable. |
| `kubectl get secrets` | Lists the current `secrets` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `cat > mysql-pv.yaml << 'EOF'` | Creates `mysql-pv.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f mysql.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `mysql.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get pv,pvc,pods,svc` | Lists the current `pv,pvc,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pv,pvc,pods,svc
```

**Expected Output:**

- The PVC is `Bound` and the MySQL pod is `Running`.

---

## 📸 Screenshot Verification

![Day 66 Verification](./screenshots/day66.png)

---

## 🔧 Troubleshooting Common Issues

- **Pod `CrashLoopBackOff`**
  - **Why it happens:** The container starts, immediately exits, and Kubernetes keeps retrying — the real cause is in the container's own logs, not in Kubernetes itself.
  - **How to fix:** Secrets are wrong:
    ```bash
    kubectl logs <pod>
    ```

- **PVC `Pending`**
  - **Why it happens:** Kubernetes hasn't been able to schedule or bind the resource yet — `describe` on it shows what it's waiting on.
  - **How to fix:** StorageClass `manual` must match the PV.

- **Service not reachable**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** NodePort 30007 must match the task.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 65](../DAY65/task-65-deploy-redis-deployment-on-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 67 ➡️](../DAY67/task-67-deploy-guest-book-app-on-kubernetes.md)
