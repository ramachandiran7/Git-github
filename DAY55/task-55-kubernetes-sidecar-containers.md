# Day 55: Kubernetes Sidecar Containers

| | |
|---|---|
| **Day** | 55 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A pod needs a sidecar container that reads the web server's logs from a shared volume.

**What you need to do:**
- Pod `webserver`, emptyDir `shared-logs`, nginx container + sidecar reading the logs.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `webserver.yaml`

```bash
cat > webserver.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: webserver
spec:
  volumes:
    - name: shared-logs
      emptyDir: {}
  containers:
    - name: nginx-container
      image: nginx:latest
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/nginx
    - name: sidecar-container
      image: ubuntu:latest
      command: ["sh", "-c", "while true; do cat /var/log/nginx/access.log /var/log/nginx/error.log; sleep 30; done"]
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/nginx
EOF
```

**🧠 Beginner Breakdown:**
- `cat > webserver.yaml << 'EOF' … EOF` — creates `webserver.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Pod** is the smallest thing you deploy in Kubernetes — one or more containers that always land on the same node and share the same network address.
- `volumes` is declared once at the Pod level; each container's own `volumeMounts` then says *where inside that container* the volume should appear. Two containers mounting the *same* volume name is exactly how they end up sharing files.
- An `emptyDir` volume starts out empty and lives only as long as the Pod does — perfect for scratch space or for sharing files *between containers in the same Pod*, but it isn't "persistent" storage.

---

### Step 2: Create the resources

```bash
kubectl apply -f webserver.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f webserver.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `webserver.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl get pod webserver              # READY 2/2
kubectl logs webserver -c sidecar-container
```

**🧠 Beginner Breakdown:**
- `kubectl get pod webserver` — Lists the current `pod` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `kubectl logs webserver -c sidecar-container` — Shows the console output of the pod `webserver`, specifically its `sidecar-container` container (`-c`), since a pod can hold more than one.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > webserver.yaml << 'EOF'` | Creates `webserver.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f webserver.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `webserver.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get pod webserver` | Lists the current `pod` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl logs webserver -c sidecar-container` | Shows the console output of the pod `webserver`, specifically its `sidecar-container` container (`-c`), since a pod can hold more than one. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pod webserver
kubectl logs webserver -c sidecar-container
```

**Expected Output:**

- READY shows `2/2` and the sidecar prints the Nginx logs.

---

## 📸 Screenshot Verification

![Day 55 Verification](./screenshots/day55.png)

---

## 🔧 Troubleshooting Common Issues

- **Sidecar logs are empty**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Nginx logs only after a request. Send one with and curl:
    ```bash
    kubectl exec
    ```

- **READY shows 1/2**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** A container failed:
    ```bash
    kubectl describe pod webserver
    ```

- **Wrong mount path**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Both containers must mount `/var/log/nginx`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 54](../DAY54/task-54-kubernetes-shared-volumes.md)  |  [🏠 Home](../README.md)  |  [Day 56 ➡️](../DAY56/task-56-deploy-nginx-web-server-on-kubernetes-cluster.md)
