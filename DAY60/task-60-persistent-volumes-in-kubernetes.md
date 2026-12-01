# Day 60: Persistent Volumes in Kubernetes

| | |
|---|---|
| **Day** | 60 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

Web content must live on persistent storage, using a PV, a PVC, a pod and a service.

**What you need to do:**
- Create PV `pv-nautilus`, PVC `pvc-nautilus`, pod `pod-nautilus` and NodePort service `web-nautilus` so the web app serves its content from persistent storage.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `pv-nautilus.yaml`

```bash
cat > pv-nautilus.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nautilus
spec:
  storageClassName: manual
  capacity:
    storage: 3Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/devops
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-nautilus
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
apiVersion: v1
kind: Pod
metadata:
  name: pod-nautilus
  labels:
    app: web-nautilus
spec:
  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: pvc-nautilus
  containers:
    - name: container-nautilus
      image: httpd:latest
      volumeMounts:
        - name: storage
          mountPath: /usr/local/apache2/htdocs
apiVersion: v1
kind: Service
metadata:
  name: web-nautilus
spec:
  type: NodePort
  selector:
    app: web-nautilus
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30008
EOF
```

**🧠 Beginner Breakdown:**
- `cat > pv-nautilus.yaml << 'EOF' … EOF` — creates `pv-nautilus.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **PersistentVolume (PV)** represents a real, physical chunk of storage made available to the cluster.
- A **PersistentVolumeClaim (PVC)** is a *request* for storage made by (or for) a Pod; Kubernetes matches it up with a PersistentVolume that can satisfy it.
- A **Pod** is the smallest thing you deploy in Kubernetes — one or more containers that always land on the same node and share the same network address.
- A **Service** gives a stable network address to a *group* of Pods (whichever ones match its `selector`), so other things can reach them even as individual Pods are replaced underneath.
- Setting the Service's `type` to **NodePort** opens that exact port on *every* node in the cluster, so it's reachable from outside without any extra load balancer — simple for a lab, less common in a real production setup.
- The `selector` is how a Service (or a Deployment watching its own Pods) decides which Pods belong to it — it matches on the `labels` set under `metadata.labels` / `template.metadata.labels`. Mismatch the labels and the selector, and traffic simply goes nowhere.
- `volumes` is declared once at the Pod level; each container's own `volumeMounts` then says *where inside that container* the volume should appear. Two containers mounting the *same* volume name is exactly how they end up sharing files.
- A `hostPath` volume points straight at a folder on the node's own disk — simple for a lab, but risky in a real cluster since it ties the Pod to one specific machine.

---

### Step 2: Create the resources

```bash
kubectl apply -f web-app.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f web-app.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `web-app.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl get pv,pvc,pod,svc              # PVC STATUS = Bound
```

**🧠 Beginner Breakdown:**
- `kubectl get pv,pvc,pod,svc` — Lists the current `pv,pvc,pod,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > pv-nautilus.yaml << 'EOF'` | Creates `pv-nautilus.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f web-app.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `web-app.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get pv,pvc,pod,svc` | Lists the current `pv,pvc,pod,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pv,pvc,pod,svc
```

**Expected Output:**

- The PVC shows `Bound`, the pod is `Running`, and the app opens from the lab's website button.

---

## 📸 Screenshot Verification

![Day 60 Verification](./screenshots/day60.png)

---

## 🔧 Troubleshooting Common Issues

- **PVC stays `Pending`**
  - **Why it happens:** Kubernetes hasn't been able to schedule or bind the resource yet — `describe` on it shows what it's waiting on.
  - **How to fix:** StorageClass or size does not match the PV.

- **Pod `Pending`**
  - **Why it happens:** Kubernetes hasn't been able to schedule or bind the resource yet — `describe` on it shows what it's waiting on.
  - **How to fix:** The PVC is not bound yet:
    ```bash
    kubectl describe pvc
    ```

- **Service unreachable**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Pod labels must match the service selector.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 59](../DAY59/task-59-troubleshoot-deployment-issues-in-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 61 ➡️](../DAY61/task-61-init-containers-in-kubernetes.md)
