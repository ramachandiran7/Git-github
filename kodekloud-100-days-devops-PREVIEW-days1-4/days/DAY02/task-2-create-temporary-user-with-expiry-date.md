**🌟 Task 2 - Create Temporary User with Expiry Date**

| | |
|---|---|
| **Day** | 2 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

A developer is joining the **Nautilus project** for a fixed, limited period. Rather than remembering to manually disable the account later, the team wants it to expire on its own on a set date.

**Requirements:**
a. Create the user named in your task on **App Server 3**, in lowercase
b. Set the account's **expiry date** to the date given in your task (format `YYYY-MM-DD`)

👉 **Your task:** Create the user on App Server 3 with the expiry date your task specifies.

💡 **Note:** You can find the infrastructure details, including the real server hostnames and each account's login password, by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords — copy the one you need from that page each time.

---

## 🔹 Step 1: Connect to App Server 3 and switch to root

**Connect to App Server 3:**

```bash
ssh banner@stapp03
sudo su -
```

**Purpose**: Log in as the server's sudo user, then switch to root.

---

## 🔹 Step 2: Check whether the user already exists

```bash
cat /etc/passwd | grep <USER>        # e.g. grep ravi /etc/passwd
```

**Purpose**: Avoid a duplicate-account error before you start.

> [!NOTE]
> **Expected Output:**
> ```text
> (no output)
> ```

---

## 🔹 Step 3: Create the user with an expiry date

```bash
useradd -e <YYYY-MM-DD> <USER>        # e.g. useradd -e 2024-03-28 ravi
```

**Purpose**: The `-e` flag sets the account's **expiry date**. Once that date passes, the account can no longer log in at all, without you having to remember to disable it by hand.

> [!TIP]
> The date must be written `YYYY-MM-DD` — any other format (like `28-03-2024`) is silently misread by `useradd`, so always double-check with `chage -l` afterwards.

---

## 🔹 Step 4: Verify the expiry date was set

```bash
chage -l <USER>
```

**Purpose**: `chage -l` prints the account's full password-aging and expiry settings, so you can confirm the date actually took.

> [!NOTE]
> **Expected Output:**
> ```text
> Last password change                                   : <today's date>
> Password expires                                       : never
> Account expires                                        : <YYYY-MM-DD>
> ```

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
chage -l <USER>        # "Account expires" must show your exact date
```

> [!NOTE]
> **Expected Output:**
> ```text
> Account expires                                        : <YYYY-MM-DD>
> ```

---

## 📸 Screenshot Verification

![Day 02 Verification](./screenshots/day02.png)



---

## 🔧 Troubleshooting Common Issues

### **Issue 1: `chage -l` shows "Account expires: never"**
**Symptoms**: The `-e` flag didn't take.
**Solution**: The date was likely in the wrong format when the user was created. Set it directly instead:
```bash
chage -E <YYYY-MM-DD> <USER>
chage -l <USER>
```

### **Issue 2: `useradd: invalid date '<date>'`**
**Symptoms**: The create command itself fails.
**Solution**: The date isn't in `YYYY-MM-DD` format. Re-run with the correct format, e.g. `2024-03-28`.

### **Issue 3: User created on the wrong server**
**Symptoms**: The expiry looks right, but the task still fails in KodeKloud.
**Solution**: Double check `hostname` before you start — this task is specifically on App Server 3.
```bash
hostname
```

## 📋 Quick Command Reference

**On App Server 3 (banner@stapp03):**
```bash
sudo su -
cat /etc/passwd | grep <USER>
useradd -e <YYYY-MM-DD> <USER>
chage -l <USER>
```

---

## 💡 Additional Tips

- `chage -E <date>` (capital E) changes the expiry date on an account that already exists — handy if you need to fix a mistake without recreating the user.
- An expired account still exists and keeps its files; it just can't be used to log in any more, so nothing is deleted when the date passes.

---

[⬅️ Day 01](../DAY01/task-1-create-user-with-non-interactive-shell.md) | [🏠 Home](../../README.md) | [Day 03 ➡️](../DAY03/task-3-disable-direct-ssh-root-login.md)
