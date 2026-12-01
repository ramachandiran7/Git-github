# Day 93: Using Ansible Conditionals

| | |
|---|---|
| **Day** | 93 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

Different files must be copied to different servers using Ansible conditionals.

**What you need to do:**
- One play on all hosts. Copy a different file to each server's `/opt/data/` using `when: inventory_hostname == ...`.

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

| Server | Source | Destination | Owner |
|---|---|---|---|
| stapp01 | /usr/src/data/blog.txt | /opt/data/blog.txt | tony |
| stapp02 | /usr/src/data/story.txt | /opt/data/story.txt | steve |
| stapp03 | /usr/src/data/media.txt | /opt/data/media.txt | banner |

```bash
cat > playbook.yml << 'EOF'
- name: Copy host-specific files
  hosts: all
  become: yes
  tasks:
    - name: Copy blog.txt to stapp01
      ansible.builtin.copy:
        src: /usr/src/data/blog.txt
        dest: /opt/data/blog.txt
        owner: tony
        group: tony
        mode: '0744'
      when: inventory_hostname == "stapp01"

    - name: Copy story.txt to stapp02
      ansible.builtin.copy:
        src: /usr/src/data/story.txt
        dest: /opt/data/story.txt
        owner: steve
        group: steve
        mode: '0744'
      when: inventory_hostname == "stapp02"

    - name: Copy media.txt to stapp03
      ansible.builtin.copy:
        src: /usr/src/data/media.txt
        dest: /opt/data/media.txt
        owner: banner
        group: banner
        mode: '0744'
      when: inventory_hostname == "stapp03"
EOF
```

**🧠 Beginner Breakdown:**
- `cat > playbook.yml << 'EOF' … EOF` — creates `playbook.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `hosts:` picks which inventory group or host this play runs against, and `become: yes` tells Ansible to run its tasks with sudo/root privileges on that target.
- Each item under `tasks:` calls one Ansible **module** — a small, self-contained, idempotent building block (used here: `copy`). "Idempotent" means running the playbook again when nothing needs to change does nothing, so it's always safe to re-run.
- `when:` is a condition — the task only runs on a host if the condition evaluates true, which is how one playbook can do something different per server.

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
ansible -i inventory all -a "ls -l /opt/data"
```

**🧠 Beginner Breakdown:**
- `ansible -i inventory all -a "ls -l /opt/data"` — Runs one ad-hoc shell command against `all` and prints the result — handy for a quick check without writing a whole playbook.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `mkdir -p /home/thor/ansible && cd /home/thor/ansible` | Creates the directory `/home/thor/ansible` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists. |
| `cat > inventory << 'EOF'` | Creates `inventory` with the content shown in that step, in one paste. |
| `cat > playbook.yml << 'EOF'` | Creates `playbook.yml` with the content shown in that step, in one paste. |
| `ansible-playbook -i inventory playbook.yml` | Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line. |
| `ansible -i inventory all -a "ls -l /opt/data"` | Runs one ad-hoc shell command against `all` and prints the result — handy for a quick check without writing a whole playbook. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible -i inventory all -a "ls -l /opt/data"
```

**Expected Output:**

- Each server shows only its own file with the right owner.

---

## 📸 Screenshot Verification

![Day 93 Verification](./screenshots/day93.png)

---

## 🔧 Troubleshooting Common Issues

- **Every task is skipped**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The `when` string must match the inventory name exactly.

- **The destination folder is missing**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Create `/opt/data` with a `file` task.

- **Invalid owner**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Make sure the users exist on the target servers.

---

## 💡 Additional Tips

- the string in `when:` must match the inventory name exactly.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 92](../DAY92/task-92-managing-jinja2-templates-using-ansible.md)  |  [🏠 Home](../README.md)  |  [Day 94 ➡️](../DAY94/task-94-create-vpc-using-terraform.md)
