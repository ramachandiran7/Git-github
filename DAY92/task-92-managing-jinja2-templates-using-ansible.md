# Day 92: Managing Jinja2 Templates Using Ansible

| | |
|---|---|
| **Day** | 92 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

A role with a Jinja2 template must deploy a page that includes the host's name.

**What you need to do:**
- Run the `httpd` role on `stapp02`. Template `index.html.j2` with the dynamic hostname, deployed to `/var/www/html/index.html`, owner = sudo user, mode `0644`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<APACHE_PORT>`

---

## ✅ Step-by-Step Solution

### Step 1: Check the current state

```bash
cd ~/ansible
ls role/httpd                            # tasks/ templates/ ... already exists
```

**🧠 Beginner Breakdown:**
- `cd ~/ansible` — Part of this step — see the step title above for what it's doing.
- `ls role/httpd` — Tasks/ templates/ ... already exists (as the inline note says).

---

### Step 2: Create `role/httpd/templates/index.html.j2`

`templates/index.html.j2`:

```bash
cat > role/httpd/templates/index.html.j2 << 'EOF'
This file was created using Ansible on {{ inventory_hostname }}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > role/httpd/templates/index.html.j2 << 'EOF' … EOF` — creates `role/httpd/templates/index.html.j2` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `{{ ... }}` is Jinja2's variable syntax — Ansible substitutes the real value in when it renders this template for each host, instead of every server getting literally the same text.
- Here, `{{ inventory_hostname }}` gets replaced with that value, pulled from the host running the task (for `inventory_hostname`, that's simply the server's own name from the inventory).

---

### Step 3: Append to `role/httpd/tasks/main.yml`

```bash
cat >> role/httpd/tasks/main.yml << 'EOF'
- name: Deploy index.html from template
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: "{{ ansible_user }}"
    group: "{{ ansible_user }}"
    mode: '0644'
EOF
```

**🧠 Beginner Breakdown:**
- `cat >> role/httpd/tasks/main.yml << 'EOF' … EOF` — adds more lines to the end of `role/httpd/tasks/main.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `hosts:` picks which inventory group or host this play runs against, and `become: yes` tells Ansible to run its tasks with sudo/root privileges on that target.
- Each item under `tasks:` calls one Ansible **module** — a small, self-contained, idempotent building block (used here: `template`). "Idempotent" means running the playbook again when nothing needs to change does nothing, so it's always safe to re-run.
- `{{ ansible_user }}` is a Jinja2 variable that Ansible fills in per host from the inventory, so the same task applies the *right* username on each server automatically.

---

### Step 4: Create `playbook.yml`

```bash
cat > playbook.yml << 'EOF'
- hosts: stapp02
  become: yes
  roles:
    - role/httpd
EOF
```

**🧠 Beginner Breakdown:**
- `cat > playbook.yml << 'EOF' … EOF` — creates `playbook.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `hosts:` picks which inventory group or host this play runs against, and `become: yes` tells Ansible to run its tasks with sudo/root privileges on that target.

---

### Step 5: Run the playbook

```bash
ansible-playbook -i inventory playbook.yml
```

**🧠 Beginner Breakdown:**
- `ansible-playbook -i inventory playbook.yml` — Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line.

---

### Step 6: Test with curl

```bash
curl http://stapp02:<APACHE_PORT>        # shows the hostname text
```

**🧠 Beginner Breakdown:**
- `curl http://stapp02:<APACHE_PORT>` — Requests the page over plain HTTP and prints the response body — the simplest way to prove a web server is reachable and serving the right content.

Use the exact sentence from your task for the template content.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cd ~/ansible` | Part of this step — see the step title above for what it's doing. |
| `ls role/httpd` | Tasks/ templates/ ... already exists (as the inline note says). |
| `cat > role/httpd/templates/index.html.j2 << 'EOF'` | Creates `role/httpd/templates/index.html.j2` with the content shown in that step, in one paste. |
| `cat >> role/httpd/tasks/main.yml << 'EOF'` | Appends to `role/httpd/tasks/main.yml` with the content shown in that step, in one paste. |
| `cat > playbook.yml << 'EOF'` | Creates `playbook.yml` with the content shown in that step, in one paste. |
| `ansible-playbook -i inventory playbook.yml` | Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line. |
| `curl http://stapp02:<APACHE_PORT>` | Requests the page over plain HTTP and prints the response body — the simplest way to prove a web server is reachable and serving the right content. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://stapp02:<APACHE_PORT>
```

**Expected Output:**

- The page shows the template text with the host name filled in.

---

## 📸 Screenshot Verification

![Day 92 Verification](./screenshots/day92.png)

---

## 🔧 Troubleshooting Common Issues

- **`role not found`**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Run from `~/ansible`. The role path is `role/httpd`.

- **`Could not find or access index.html.j2`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The file goes in `templates/` inside the role.

- **The hostname is not shown**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use `{{ inventory_hostname }}` in the template.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 91](../DAY91/task-91-ansible-lineinfile-module.md)  |  [🏠 Home](../README.md)  |  [Day 93 ➡️](../DAY93/task-93-using-ansible-conditionals.md)
