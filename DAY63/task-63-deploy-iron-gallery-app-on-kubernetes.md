# Day 63: Deploy Iron Gallery App on Kubernetes

| | |
|---|---|
| **Day** | 63 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

The Iron Gallery app and its database must run in a dedicated namespace and be exposed through services.

**What you need to do:**
- Deploy the Iron Gallery app in its own namespace: a gallery deployment, a MariaDB deployment, a ClusterIP service for the database and a NodePort service for the app.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<DB_USER>` `<NODEPORT>` `<ROOT_PASSWORD>` `<USER_PASSWORD>`

---

## ✅ Step-by-Step Solution

### Step 1: Create `iron-namespace-datacenter.yaml`

```bash
cat > iron-namespace-datacenter.yaml << 'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: iron-namespace-datacenter
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-gallery-deployment-datacenter
  namespace: iron-namespace-datacenter
  labels:
    run: iron-gallery
spec:
  replicas: 1
  selector:
    matchLabels:
      run: iron-gallery
  template:
    metadata:
      labels:
        run: iron-gallery
    spec:
      volumes:
        - name: config
          emptyDir: {}
        - name: images
          emptyDir: {}
      containers:
        - name: iron-gallery-container-datacenter
          image: kodekloud/irongallery:2.0
          resources:
            limits:
              memory: "100Mi"
              cpu: "50m"
          volumeMounts:
            - name: config
              mountPath: /usr/share/nginx/html/data
            - name: images
              mountPath: /usr/share/nginx/html/uploads
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-db-deployment-datacenter
  namespace: iron-namespace-datacenter
  labels:
    db: mariadb
spec:
  replicas: 1
  selector:
    matchLabels:
      db: mariadb
  template:
    metadata:
      labels:
        db: mariadb
    spec:
      volumes:
        - name: db
          emptyDir: {}
      containers:
        - name: iron-db-container-datacenter
          image: kodekloud/irondb:2.0
          env:
            - name: MYSQL_DATABASE
              value: database_web
            - name: MYSQL_ROOT_PASSWORD
              value: "<ROOT_PASSWORD>"
            - name: MYSQL_PASSWORD
              value: "<USER_PASSWORD>"
            - name: MYSQL_USER
              value: "<DB_USER>"
          volumeMounts:
            - name: db
              mountPath: /var/lib/mysql
apiVersion: v1
kind: Service
metadata:
  name: iron-db-service-datacenter
  namespace: iron-namespace-datacenter
spec:
  type: ClusterIP
  selector:
    db: mariadb
  ports:
    - protocol: TCP
      port: 3306
      targetPort: 3306
apiVersion: v1
kind: Service
metadata:
  name: iron-gallery-service-datacenter
  namespace: iron-namespace-datacenter
spec:
  type: NodePort
  selector:
    run: iron-gallery
  ports:
    - port: 80
      targetPort: 80
      nodePort: <NODEPORT>               # from your task
EOF
```

**🧠 Beginner Breakdown:**
- `cat > iron-namespace-datacenter.yaml << 'EOF' … EOF` — creates `iron-namespace-datacenter.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Namespace** is a virtual cluster-within-the-cluster, used to group and isolate a set of related resources from everything else.
- A **Deployment** manages a set of identical Pods on your behalf: it keeps the requested number running, and smoothly replaces them when you point it at a new image.
- A **Service** gives a stable network address to a *group* of Pods (whichever ones match its `selector`), so other things can reach them even as individual Pods are replaced underneath.
- Setting the Service's `type` to **NodePort** opens that exact port on *every* node in the cluster, so it's reachable from outside without any extra load balancer — simple for a lab, less common in a real production setup.
- The `selector` is how a Service (or a Deployment watching its own Pods) decides which Pods belong to it — it matches on the `labels` set under `metadata.labels` / `template.metadata.labels`. Mismatch the labels and the selector, and traffic simply goes nowhere.
- `volumes` is declared once at the Pod level; each container's own `volumeMounts` then says *where inside that container* the volume should appear. Two containers mounting the *same* volume name is exactly how they end up sharing files.
- `resources.requests` is what the Pod is guaranteed to get (Kubernetes uses this number to decide which node has room to schedule it); `resources.limits` is the hard ceiling it's never allowed to exceed.
- `env` sets environment variables inside the container — either a literal `value`, or, for anything secret, pulled in at start-up with `valueFrom.secretKeyRef` so the real value never has to appear in the YAML itself.
- `replicas` tells the Deployment exactly how many identical copies of the Pod template to keep running at all times, automatically restarting any that die.
- An `emptyDir` volume starts out empty and lives only as long as the Pod does — perfect for scratch space or for sharing files *between containers in the same Pod*, but it isn't "persistent" storage.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

### Step 2: Create the resources

```bash
kubectl apply -f iron-gallery.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f iron-gallery.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `iron-gallery.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl get all -n iron-namespace-datacenter
```

**🧠 Beginner Breakdown:**
- `kubectl get all -n iron-namespace-datacenter` — Lists the current `all` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > iron-namespace-datacenter.yaml << 'EOF'` | Creates `iron-namespace-datacenter.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f iron-gallery.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `iron-gallery.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get all -n iron-namespace-datacenter` | Lists the current `all` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- lab website button shows the Iron Gallery installer page.

---

## 📸 Screenshot Verification

![Day 63 Verification](./screenshots/day63.png)

---

## 🔧 Troubleshooting Common Issues

- **Resources not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Add `-n iron-namespace-datacenter` to kubectl.

- **DB pod `CrashLoopBackOff`**
  - **Why it happens:** The container starts, immediately exits, and Kubernetes keeps retrying — the real cause is in the container's own logs, not in Kubernetes itself.
  - **How to fix:** Environment values missing. Read:
    ```bash
    kubectl logs
    ```

- **App page not reachable**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The `nodePort` must match the task's value.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 62](../DAY62/task-62-manage-secrets-in-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 64 ➡️](../DAY64/task-64-fix-python-app-deployed-on-kubernetes-cluster.md)
