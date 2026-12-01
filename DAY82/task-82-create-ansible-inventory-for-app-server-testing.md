# Day 82: Create Ansible Inventory for App Server Testing

| | |
|---|---|
| **Day** | 82 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A host inventory file must be created so Ansible can reach an app server.

**What you need to do:**
- `/home/thor/playbook/inventory` with App Server 3 and the variables `ansible_host`, `ansible_user`, `ansible_ssh_pass`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<PASSWORD>`

---

## ✅ Step-by-Step Solution

### Step 1: Check the current state

```bash
cd /home/thor/playbook
getent hosts stapp03                              # IP, if you want it
```

**🧠 Beginner Breakdown:**
- `cd /home/thor/playbook` — Part of this step — see the step title above for what it's doing.
- `getent hosts stapp03` — Resolves a hostname to its IP address using whatever name resolution the system has configured (usually `/etc/hosts` in these labs).

---

### Step 2: Create `inventory`

```bash
cat > inventory << 'EOF'
stapp03 ansible_host=<IP_OR_stapp03> ansible_user=banner ansible_ssh_pass=<PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
EOF
```

**🧠 Beginner Breakdown:**
- `cat > inventory << 'EOF' … EOF` — creates `inventory` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- Each line is one host. `ansible_host` is the address to connect to, `ansible_user` is the SSH login, `ansible_ssh_pass` is its password (only spelled out here because lab passwords are short-lived — real environments use SSH keys instead), and `ansible_ssh_common_args` passes an extra SSH option that skips the "are you sure you want to connect" host-key prompt, since these are throwaway lab servers.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cd /home/thor/playbook` | Part of this step — see the step title above for what it's doing. |
| `getent hosts stapp03` | Resolves a hostname to its IP address using whatever name resolution the system has configured (usually `/etc/hosts` in these labs). |
| `cat > inventory << 'EOF'` | Creates `inventory` with the content shown in that step, in one paste. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible -i inventory stapp03 -m ping             # "pong"
```

**Expected Output:**

- "pong".
- If a playbook exists there: `ansible-playbook -i inventory playbook.yml`.

---

## 📸 Screenshot Verification

![Day 82 Verification](./screenshots/day82.png)

---

## 🔧 Troubleshooting Common Issues

- **`UNREACHABLE`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check `ansible_host`, `ansible_user` and the password.

- **Host key error**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Add `ansible_ssh_common_args='-o StrictHostKeyChecking=no'`.

- **`No inventory` warning**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Pass `-i inventory`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 81](../DAY81/task-81-jenkins-multistage-pipeline.md)  |  [🏠 Home](../README.md)  |  [Day 83 ➡️](../DAY83/task-83-troubleshoot-and-create-ansible-playbook.md)
