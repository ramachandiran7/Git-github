# Day 90: Managing ACLs Using Ansible

| | |
|---|---|
| **Day** | 90 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Files with specific ACLs must be created on each app server.

**What you need to do:**
- Create files with specific ACLs on each server:.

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

| Server | File | Owner | ACL |
|---|---|---|---|
| stapp01 | /opt/dba/blog.txt | root:root | group tony: r |
| stapp02 | /opt/dba/story.txt | root:root | user steve: rw |
| stapp03 | /opt/dba/media.txt | root:root | group banner: rw |

```bash
cat > playbook.yml << 'EOF'
- name: ACL on stapp01
  hosts: stapp01
  become: yes
  tasks:
    - ansible.builtin.file:
        path: /opt/dba
        state: directory
    - ansible.builtin.file:
        path: /opt/dba/blog.txt
        state: touch
        owner: root
        group: root
    - ansible.posix.acl:
        path: /opt/dba/blog.txt
        entity: tony
        etype: group
        permissions: r
        state: present

- name: ACL on stapp02
  hosts: stapp02
  become: yes
  tasks:
    - ansible.builtin.file:
        path: /opt/dba
        state: directory
    - ansible.builtin.file:
        path: /opt/dba/story.txt
        state: touch
        owner: root
        group: root
    - ansible.posix.acl:
        path: /opt/dba/story.txt
        entity: steve
        etype: user
        permissions: rw
        state: present

- name: ACL on stapp03
  hosts: stapp03
  become: yes
  tasks:
    - ansible.builtin.file:
        path: /opt/dba
        state: directory
    - ansible.builtin.file:
        path: /opt/dba/media.txt
        state: touch
        owner: root
        group: root
    - ansible.posix.acl:
        path: /opt/dba/media.txt
        entity: banner
        etype: group
        permissions: rw
        state: present
EOF
```

**🧠 Beginner Breakdown:**
- `cat > playbook.yml << 'EOF' … EOF` — creates `playbook.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `hosts:` picks which inventory group or host this play runs against, and `become: yes` tells Ansible to run its tasks with sudo/root privileges on that target.
- Each item under `tasks:` calls one Ansible **module** — a small, self-contained, idempotent building block (used here: `file`, `acl`). "Idempotent" means running the playbook again when nothing needs to change does nothing, so it's always safe to re-run.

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
ansible stapp01 -i inventory -b -a "getfacl /opt/dba/blog.txt"
```

**🧠 Beginner Breakdown:**
- `ansible stapp01 -i inventory -b -a "getfacl /opt/dba/blog.txt"` — Part of this step — see the step title above for what it's doing.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `mkdir -p /home/thor/ansible && cd /home/thor/ansible` | Creates the directory `/home/thor/ansible` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `cat > inventory << 'EOF'` | Creates `inventory` with the content shown in that step, in one paste. |
| `cat > playbook.yml << 'EOF'` | Creates `playbook.yml` with the content shown in that step, in one paste. |
| `ansible-playbook -i inventory playbook.yml` | Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line. |
| `ansible stapp01 -i inventory -b -a "getfacl /opt/dba/blog.txt"` | Part of this step — see the step title above for what it's doing. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible stapp01 -i inventory -b -a "getfacl /opt/dba/blog.txt"
```

**Expected Output:**

- The ACL entry from the task is listed. Repeat for stapp02 and stapp03.

---

## 📸 Screenshot Verification

![Day 90 Verification](./screenshots/day90.png)

---

## 🔧 Troubleshooting Common Issues

- **`ansible.posix.acl` not found**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:**
    ```bash
    ansible-galaxy collection install ansible.posix
    ```

- **`setfacl: command not found`**
  - **Why it happens:** The tool you just ran isn't installed on this system yet.
  - **How to fix:** Install the `acl` package on the host.

- **Applied to the wrong host**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Each play must target its own host.

---

## 💡 Additional Tips

- if `ansible.posix` is missing: `ansible-galaxy collection install ansible.posix`.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 89](../DAY89/task-89-ansible-manage-services.md)  |  [🏠 Home](../README.md)  |  [Day 91 ➡️](../DAY91/task-91-ansible-lineinfile-module.md)
