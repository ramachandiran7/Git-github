# Day 07: Linux SSH Authentication

| | |
|---|---|
| **Day** | 7 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

Automation on the jump host needs to log in to every app server without typing a password.

**What you need to do:**
- User `thor` on the jump host must SSH to every app server's sudo user without a password.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: On the jump host as thor

```bash
whoami                               # thor
ssh-keygen -t rsa                    # press Enter 3 times (skip if ~/.ssh/id_rsa exists)
```

**🧠 Beginner Breakdown:**
- `whoami` — Prints the username you're currently logged in as — a 2-second sanity check before you touch anything.
- `ssh-keygen -t rsa` — Generates a brand-new SSH key pair: a private key that never leaves this machine, and a public key you can safely hand out. `-t rsa` just picks the key algorithm.

---

### Step 2: Set up SSH keys

```bash
ssh-copy-id tony@stapp01             # type "yes", then the lab password
ssh-copy-id steve@stapp02
ssh-copy-id banner@stapp03
```

**🧠 Beginner Breakdown:**
- `ssh-copy-id tony@stapp01` — Copies your public key to `tony@stapp01`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy.
- `ssh-copy-id steve@stapp02` — Copies your public key to `steve@stapp02`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy.
- `ssh-copy-id banner@stapp03` — Copies your public key to `banner@stapp03`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `whoami` | Prints the username you're currently logged in as — a 2-second sanity check before you touch anything. |
| `ssh-keygen -t rsa` | Generates a brand-new SSH key pair: a private key that never leaves this machine, and a public key you can safely hand out. `-t rsa` just picks the key algorithm. |
| `ssh-copy-id tony@stapp01` | Copies your public key to `tony@stapp01`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy. |
| `ssh-copy-id steve@stapp02` | Copies your public key to `steve@stapp02`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy. |
| `ssh-copy-id banner@stapp03` | Copies your public key to `banner@stapp03`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ssh tony@stapp01 hostname            # no password prompt
ssh steve@stapp02 hostname
ssh banner@stapp03 hostname
```

**Expected Output:**

- No password prompt.

---

## 📸 Screenshot Verification

![Day 07 Verification](./screenshots/day07.png)

---

## 🔧 Troubleshooting Common Issues

- **Still asked for a password**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The key was not copied. Re-run with the correct user for that server:
    ```bash
    ssh-copy-id <user>@<server>
    ```

- **`Permission denied (publickey)`**
  - **Why it happens:** The account you're running as doesn't have the rights to do this — almost everything in these labs needs root or `sudo`.
  - **How to fix:** On the server run `chmod 700 ~/.ssh` and:
    ```bash
    chmod 600 ~/.ssh/authorized_keys
    ```

- **Key made as the wrong user**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Run `whoami`. On the jump host it must be `thor`.

---

## 💡 Additional Tips

- each server's sudo user is different. Never generate a key on the app server for this task.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 06](../DAY06/task-6-create-a-cron-job.md)  |  [🏠 Home](../README.md)  |  [Day 08 ➡️](../DAY08/task-8-install-ansible.md)
