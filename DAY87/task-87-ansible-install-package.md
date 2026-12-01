# Day 87: Ansible Install Package

| | |
|---|---|
| **Day** | 87 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A package must be installed on all app servers with one playbook.

**What you need to do:**
- Install `samba` using the `yum` module on all app servers.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<BANNER_PASSWORD>` `<STEVE_PASSWORD>` `<TONY_PASSWORD>`

---

## ✅ Step-by-Step Solution

### Step 1: Create the directory

```bash
mkdir -p /home/thor/ansible && cd /home/thor/ansible     # use the folder named in your task
```

**🧠 Beginner Breakdown:**
- `mkdir -p /home/thor/ansible && cd /home/thor/ansible` — Creates the directory `/home/thor/ansible` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

### Step 2: Create `inventory`

```bash
cat > inventory << 'EOF'
stapp01 ansible_host=stapp01 ansible_user=tony ansible_ssh_pass=<TONY_PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
stapp02 ansible_host=stapp02 ansible_user=steve ansible_ssh_pass=<STEVE_PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
stapp03 ansible_host=stapp03 ansible_user=banner ansible_ssh_pass=<BANNER_PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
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
- name: Install samba
  hosts: all
  become: yes
  tasks:
    - name: Install samba
      ansible.builtin.yum:
        name: samba
        state: present
EOF
```

**🧠 Beginner Breakdown:**
- `cat > playbook.yml << 'EOF' … EOF` — creates `playbook.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `hosts:` picks which inventory group or host this play runs against, and `become: yes` tells Ansible to run its tasks with sudo/root privileges on that target.
- Each item under `tasks:` calls one Ansible **module** — a small, self-contained, idempotent building block (used here: `yum`). "Idempotent" means running the playbook again when nothing needs to change does nothing, so it's always safe to re-run.

---

### Step 4: Run the playbook

```bash
ansible-playbook -i inventory playbook.yml
```

**🧠 Beginner Breakdown:**
- `ansible-playbook -i inventory playbook.yml` — Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line.

---

### Step 5: Run an Ansible command

```bash
ansible -i inventory all -a "rpm -q samba"
```

**🧠 Beginner Breakdown:**
- `ansible -i inventory all -a "rpm -q samba"` — Runs one ad-hoc shell command against `all` and prints the result — handy for a quick check without writing a whole playbook.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `mkdir -p /home/thor/ansible && cd /home/thor/ansible` | Creates the directory `/home/thor/ansible` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `cat > inventory << 'EOF'` | Creates `inventory` with the content shown in that step, in one paste. |
| `cat > playbook.yml << 'EOF'` | Creates `playbook.yml` with the content shown in that step, in one paste. |
| `ansible-playbook -i inventory playbook.yml` | Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line. |
| `ansible -i inventory all -a "rpm -q samba"` | Runs one ad-hoc shell command against `all` and prints the result — handy for a quick check without writing a whole playbook. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible -i inventory all -a "rpm -q samba"
```

**Expected Output:**

- Every server prints a samba package version.

---

## 📸 Screenshot Verification

![Day 87 Verification](./screenshots/day87.png)

---

## 🔧 Troubleshooting Common Issues

- **`This command has to be run under the root user`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Add `become: yes`.

- **A yum lock error**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Wait a moment and run again.

- **Package not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Check the spelling `samba`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 86](../DAY86/task-86-ansible-ping-module-usage.md)  |  [🏠 Home](../README.md)  |  [Day 88 ➡️](../DAY88/task-88-ansible-blockinfile-module.md)
