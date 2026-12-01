# Day 53: Resolve VolumeMounts Issue in Kubernetes

| | |
|---|---|
| **Day** | 53 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A pod running Nginx and PHP-FPM is not serving pages because of a volume mount problem. Fix it.

**What you need to do:**
- Pod `nginx-phpfpm` with ConfigMap `nginx-config` is broken. Fix it, then copy `/home/thor/index.php` into nginx's document root.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Investigate

```bash
kubectl get pod nginx-phpfpm -o yaml > /tmp/pod.yaml
kubectl get configmap nginx-config -o yaml        # note: root /var/www/html;
grep -n -B2 -A3 mountPath /tmp/pod.yaml
```

**🧠 Beginner Breakdown:**
- `kubectl get pod nginx-phpfpm -o yaml > /tmp/pod.yaml` — Lists the current `pod` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `kubectl get configmap nginx-config -o yaml` — Lists the current `configmap` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.
- `grep -n -B2 -A3 mountPath /tmp/pod.yaml` — Part of this step — see the step title above for what it's doing.

---

### Typical problem

nginx-container mounts the shared volume at `/usr/share/nginx/html`, but the config says `root /var/www/html;`. The two must match.

### Step 2: Fix: change the nginx-container mountPath to /var/www/html

```bash
vi /tmp/pod.yaml
kubectl delete pod nginx-phpfpm
kubectl apply -f /tmp/pod.yaml
kubectl get pod nginx-phpfpm
```

**🧠 Beginner Breakdown:**
- `vi /tmp/pod.yaml` — Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)
- `kubectl delete pod nginx-phpfpm` — Deletes the pod called `nginx-phpfpm` from the cluster. Some fields on a live Pod can't be edited in place, so "delete it, then re-apply the fixed YAML" is a normal troubleshooting move, not a mistake.
- `kubectl apply -f /tmp/pod.yaml` — Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `/tmp/pod.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.
- `kubectl get pod nginx-phpfpm` — Lists the current `pod` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

### Step 3: Copy the PHP file into nginx's root

```bash
kubectl cp /home/thor/index.php nginx-phpfpm:/var/www/html/index.php -c nginx-container
```

**🧠 Beginner Breakdown:**
- `kubectl cp /home/thor/index.php nginx-phpfpm:/var/www/html/index.php -c nginx-container` — Copies a file between your machine and a running pod's filesystem.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `kubectl get pod nginx-phpfpm -o yaml > /tmp/pod.yaml` | Lists the current `pod` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl get configmap nginx-config -o yaml` | Lists the current `configmap` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `grep -n -B2 -A3 mountPath /tmp/pod.yaml` | Part of this step — see the step title above for what it's doing. |
| `vi /tmp/pod.yaml` | Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.) |
| `kubectl delete pod nginx-phpfpm` | Deletes the pod called `nginx-phpfpm` from the cluster. Some fields on a live Pod can't be edited in place, so "delete it, then re-apply the fixed YAML" is a normal troubleshooting move, not a mistake. |
| `kubectl apply -f /tmp/pod.yaml` | Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `/tmp/pod.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once. |
| `kubectl get pod nginx-phpfpm` | Lists the current `pod` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely. |
| `kubectl cp /home/thor/index.php nginx-phpfpm:/var/www/html/index.php -c nginx-container` | Copies a file between your machine and a running pod's filesystem. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- click the lab's **Website** button: the PHP page shows.

---

## 📸 Screenshot Verification

![Day 53 Verification](./screenshots/day53.png)

---

## 🔧 Troubleshooting Common Issues

- **`pod updates may not change fields`**
  - **Why it happens:** The other end never answered in time — usually a stopped service or a blocked port, not just a slow network.
  - **How to fix:** Pods are immutable. Delete the pod and apply the edited YAML.

- **Blank page or 404**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The nginx-container `mountPath` must equal the `root` in the config.

- **PHP file not served**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Copy it again with:
    ```bash
    kubectl cp ... -c nginx-container
    ```

---

## 💡 Additional Tips

- most pod fields cannot be edited in place, so delete and re-apply.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 52](../DAY52/task-52-revert-deployment-to-previous-version-in-kubernetes.md)  |  [🏠 Home](../README.md)  |  [Day 54 ➡️](../DAY54/task-54-kubernetes-shared-volumes.md)
