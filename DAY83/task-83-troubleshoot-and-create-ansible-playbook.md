# Day 83: Troubleshoot and Create Ansible Playbook

| | |
|---|---|
| **Day** | 83 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A broken Ansible setup must be fixed and a playbook created to make a file on an app server.

**What you need to do:**
- Point the inventory at App Server 2 and create a playbook that creates an empty `/tmp/file.txt` on it.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<PASSWORD>`

---

## ✅ Step-by-Step Solution

### Step 1: Check the current state

```bash
cd /home/thor/ansible                  # use the folder named in your task
cat inventory                          # fix the host, user, password, IP
```

**🧠 Beginner Breakdown:**
- `cd /home/thor/ansible` — Use the folder named in your task (as the inline note says).
- `cat inventory` — Fix the host, user, password, IP (as the inline note says).

---

### Step 2: Create `inventory`

```bash
cat > inventory << 'EOF'
stapp02 ansible_host=<IP_OR_stapp02> ansible_user=steve ansible_ssh_pass=<PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
EOF
```

**🧠 Beginner Breakdown:**
- `cat > inventory << 'EOF' … EOF` — creates `inventory` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- Each line is one host. `ansible_host` is the address to connect to, `ansible_user` is the SSH login, `ansible_ssh_pass` is its password (only spelled out here because lab passwords are short-lived — real environments use SSH keys instead), and `ansible_ssh_common_args` passes an extra SSH option that skips the "are you sure you want to connect" host-key prompt, since these are throwaway lab servers.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

### Step 3: Create `playbook.yml`

```bash
cat > playbook.yml << 'EOF'
# playbook.yml
- name: Create an empty file on App Server 2
  hosts: stapp02
  tasks:
    - name: Create /tmp/file.txt
      ansible.builtin.file:
        path: /tmp/file.txt
        state: touch
EOF
```

**🧠 Beginner Breakdown:**
- `cat > playbook.yml << 'EOF' … EOF` — creates `playbook.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `hosts:` picks which inventory group or host this play runs against, and `become: yes` tells Ansible to run its tasks with sudo/root privileges on that target.
- Each item under `tasks:` calls one Ansible **module** — a small, self-contained, idempotent building block (used here: `file`). "Idempotent" means running the playbook again when nothing needs to change does nothing, so it's always safe to re-run.

---

### Step 4: Run the playbook

```bash
ansible-playbook -i inventory playbook.yml
```

**🧠 Beginner Breakdown:**
- `ansible-playbook -i inventory playbook.yml` — Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cd /home/thor/ansible` | Use the folder named in your task (as the inline note says). |
| `cat inventory` | Fix the host, user, password, IP (as the inline note says). |
| `cat > inventory << 'EOF'` | Creates `inventory` with the content shown in that step, in one paste. |
| `cat > playbook.yml << 'EOF'` | Creates `playbook.yml` with the content shown in that step, in one paste. |
| `ansible-playbook -i inventory playbook.yml` | Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- `ansible -i inventory stapp02 -a "ls -l /tmp/file.txt"`

---

## 📸 Screenshot Verification

![Day 83 Verification](./screenshots/day83.png)

---

## 🔧 Troubleshooting Common Issues

- **`Could not match supplied host pattern`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** `hosts:` must match an inventory name.

- **YAML parse error**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use a 2-space indent and no tabs.

- **Module not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Check the spelling, for example:
    ```bash
    ansible.builtin.file
    ```

---

## 💡 Additional Tips

### Troubleshooting a "broken" setup
check host names match the inventory, the `hosts:` line matches an inventory name, YAML indentation is 2 spaces, and the module name is spelled correctly.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 82](../DAY82/task-82-create-ansible-inventory-for-app-server-testing.md)  |  [🏠 Home](../README.md)  |  [Day 84 ➡️](../DAY84/task-84-copy-data-to-app-servers-using-ansible.md)
