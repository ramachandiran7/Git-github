# Day 54: Kubernetes Shared Volumes

| | |
|---|---|
| **Day** | 54 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Two containers in one pod must share data through a common volume.

**What you need to do:**
- Pod `volume-share-nautilus`, emptyDir `volume-share`, container 1 mounts `/tmp/blog`, container 2 mounts `/tmp/games`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `volume-share-nautilus.yaml`

```bash
cat > volume-share-nautilus.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: volume-share-nautilus
spec:
  volumes:
    - name: volume-share
      emptyDir: {}
  containers:
    - name: volume-container-nautilus-1
      image: ubuntu:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: volume-share
          mountPath: /tmp/blog
    - name: volume-container-nautilus-2
      image: ubuntu:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: volume-share
          mountPath: /tmp/games
EOF
```

**🧠 Beginner Breakdown:**
- `cat > volume-share-nautilus.yaml << 'EOF' … EOF` — creates `volume-share-nautilus.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- A **Pod** is the smallest thing you deploy in Kubernetes — one or more containers that always land on the same node and share the same network address.
- `volumes` is declared once at the Pod level; each container's own `volumeMounts` then says *where inside that container* the volume should appear. Two containers mounting the *same* volume name is exactly how they end up sharing files.
- An `emptyDir` volume starts out empty and lives only as long as the Pod does — perfect for scratch space or for sharing files *between containers in the same Pod*, but it isn't "persistent" storage.

---

### Step 2: Create the resources

```bash
kubectl apply -f volume-share.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl apply -f volume-share.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `volume-share.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

### Step 3: Check the result

```bash
kubectl exec volume-share-nautilus -c volume-container-nautilus-1 -- sh -c 'echo "hello from 1" > /tmp/blog/blog.txt'
kubectl exec volume-share-nautilus -c volume-container-nautilus-2 -- cat /tmp/games/blog.txt
```

**🧠 Beginner Breakdown:**
- `kubectl exec volume-share-nautilus -c volume-container-nautilus-1 -- sh -c 'echo "hello from 1" > /tmp/blog/blog.txt'` — Runs a command inside a container that's already running in the pod `volume-share-nautilus`, the Kubernetes equivalent of `docker exec`.
- `kubectl exec volume-share-nautilus -c volume-container-nautilus-2 -- cat /tmp/games/blog.txt` — same idea as the line above, just for a different value.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > volume-share-nautilus.yaml << 'EOF'` | Creates `volume-share-nautilus.yaml` with the content shown in that step, in one paste. |
| `kubectl apply -f volume-share.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `volume-share.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl exec volume-share-nautilus -c volume-container-nautilus-1 -- sh -c 'echo "hello…` | Runs a command inside a container that's already running in the pod `volume-share-nautilus`, the Kubernetes equivalent of `docker exec`. |
| `kubectl exec volume-share-nautilus -c volume-container-nautilus-2 -- cat /tmp/games/blo…` | Runs a command inside a container that's already running in the pod `volume-share-nautilus`, the Kubernetes equivalent of `docker exec`. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl exec volume-share-nautilus -c volume-container-nautilus-2 -- cat /tmp/games/blog.txt
```

**Expected Output:**

- Container 2 prints the text that container 1 wrote.

---

## 📸 Screenshot Verification

![Day 54 Verification](./screenshots/day54.png)

---

## 🔧 Troubleshooting Common Issues

- **File not visible in container 2**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Both mounts must use the same volume name.

- **`container not found`**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Add `-c <container-name>`.

- **Pod not Ready**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:**
    ```bash
    kubectl describe pod volume-share-nautilus
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 53](../DAY53/task-53-resolve-volumemounts-issue-in-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 55 ➡️](../DAY55/task-55-kubernetes-sidecar-containers.md)
