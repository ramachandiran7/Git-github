# Day 86: Ansible Ping Module Usage

| | |
|---|---|
| **Day** | 86 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Ansible must reach an app server using SSH keys instead of a password.

**What you need to do:**
- Make `ansible stapp03 -i /home/thor/ansible/inventory -m ping` work without a password.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Set up SSH keys

```bash
ssh-keygen -t rsa                       # Enter x3 (skip if a key exists)
ssh-copy-id banner@stapp03              # lab password once
ssh banner@stapp03 hostname             # no prompt
```

**🧠 Beginner Breakdown:**
- `ssh-keygen -t rsa` — Generates a brand-new SSH key pair: a private key that never leaves this machine, and a public key you can safely hand out. `-t rsa` just picks the key algorithm.
- `ssh-copy-id banner@stapp03` — Copies your public key to `banner@stapp03`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy.
- `ssh banner@stapp03 hostname` — No prompt (as the inline note says).

---

### Step 2: Create `/home/thor/ansible/inventory`

Inventory line without any password:

```bash
cat > /home/thor/ansible/inventory << 'EOF'
stapp03 ansible_host=<IP_OR_stapp03> ansible_user=banner
EOF
```

**🧠 Beginner Breakdown:**
- `cat > /home/thor/ansible/inventory << 'EOF' … EOF` — creates `/home/thor/ansible/inventory` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

### Step 3: Run an Ansible command

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping     # SUCCESS "pong"
```

**🧠 Beginner Breakdown:**
- `ansible stapp03 -i /home/thor/ansible/inventory -m ping` — SUCCESS "pong" (as the inline note says).

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh-keygen -t rsa` | Generates a brand-new SSH key pair: a private key that never leaves this machine, and a public key you can safely hand out. `-t rsa` just picks the key algorithm. |
| `ssh-copy-id banner@stapp03` | Copies your public key to `banner@stapp03`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy. |
| `ssh banner@stapp03 hostname` | No prompt (as the inline note says). |
| `cat > /home/thor/ansible/inventory << 'EOF'` | Creates `/home/thor/ansible/inventory` with the content shown in that step, in one paste. |
| `ansible stapp03 -i /home/thor/ansible/inventory -m ping` | SUCCESS "pong" (as the inline note says). |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping
```

**Expected Output:**

- The result is `SUCCESS` with `"ping": "pong"` and no password prompt.

---

## 📸 Screenshot Verification

![Day 86 Verification](./screenshots/day86.png)

---

## 🔧 Troubleshooting Common Issues

- **Still prompts for a password**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Remove `ansible_ssh_pass` and re-run:
    ```bash
    ssh-copy-id
    ```

- **`Permission denied (publickey)`**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** Check `~/.ssh` permissions on the server.

- **Wrong user**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The inventory user must be `banner` for stapp03.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 85](../DAY85/task-85-create-files-on-app-servers-using-ansible.md)  |  [🏠 Home](../README.md)  |  [Day 87 ➡️](../DAY87/task-87-ansible-install-package.md)
