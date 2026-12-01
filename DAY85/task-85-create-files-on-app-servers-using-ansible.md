# Day 85: Create Files on App Servers using Ansible

| | |
|---|---|
| **Day** | 85 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A file must be created on every app server, owned by each server's own user.

**What you need to do:**
- Create `/opt/app.txt` (mode 0655) on all app servers, owned by each server's own sudo user (tony, steve, banner).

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
- name: Create file with per-host ownership
  hosts: all
  become: yes
  tasks:
    - name: Create /opt/app.txt
      ansible.builtin.file:
        path: /opt/app.txt
        state: touch
        mode: '0655'
        owner: "{{ ansible_user }}"
        group: "{{ ansible_user }}"
EOF
```

**🧠 Beginner Breakdown:**
- `cat > playbook.yml << 'EOF' … EOF` — creates `playbook.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `hosts:` picks which inventory group or host this play runs against, and `become: yes` tells Ansible to run its tasks with sudo/root privileges on that target.
- Each item under `tasks:` calls one Ansible **module** — a small, self-contained, idempotent building block (used here: `file`). "Idempotent" means running the playbook again when nothing needs to change does nothing, so it's always safe to re-run.
- `{{ ansible_user }}` is a Jinja2 variable that Ansible fills in per host from the inventory, so the same task applies the *right* username on each server automatically.

---

### Step 4: Run the playbook

`ansible_user` comes from the inventory line of each host, so ownership differs per server automatically.

```bash
ansible-playbook -i inventory playbook.yml
```

**🧠 Beginner Breakdown:**
- `ansible-playbook -i inventory playbook.yml` — Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line.

---

### Step 5: Run an Ansible command

```bash
ansible -i inventory all -a "ls -l /opt/app.txt"
```

**🧠 Beginner Breakdown:**
- `ansible -i inventory all -a "ls -l /opt/app.txt"` — Runs one ad-hoc shell command against `all` and prints the result — handy for a quick check without writing a whole playbook.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `mkdir -p /home/thor/ansible && cd /home/thor/ansible` | Creates the directory `/home/thor/ansible` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `cat > inventory << 'EOF'` | Creates `inventory` with the content shown in that step, in one paste. |
| `cat > playbook.yml << 'EOF'` | Creates `playbook.yml` with the content shown in that step, in one paste. |
| `ansible-playbook -i inventory playbook.yml` | Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line. |
| `ansible -i inventory all -a "ls -l /opt/app.txt"` | Runs one ad-hoc shell command against `all` and prints the result — handy for a quick check without writing a whole playbook. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible -i inventory all -a "ls -l /opt/app.txt"
```

**Expected Output:**

- Each server shows its own owner (tony, steve, banner) and mode `-rw-r-xr-x`.

---

## 📸 Screenshot Verification

![Day 85 Verification](./screenshots/day85.png)

---

## 🔧 Troubleshooting Common Issues

- **The mode is ignored**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Quote it: `'0655'`.

- **Same owner everywhere**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use `"{{ ansible_user }}"`, which comes from each inventory line.

- **Permission denied**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** Add `become: yes`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 84](../DAY84/task-84-copy-data-to-app-servers-using-ansible.md)  |  [🏠 Home](../README.md)  |  [Day 86 ➡️](../DAY86/task-86-ansible-ping-module-usage.md)
