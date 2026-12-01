# Day 17: Install and Configure PostgreSQL

| | |
|---|---|
| **Day** | 17 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A new application needs a PostgreSQL database and a user that can use it.

**What you need to do:**
- On `stdb01` create database user `<DB_USER>` / password `<DB_PASS>`, create `<DB_NAME>`, grant all privileges. Do not restart PostgreSQL.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<DB_NAME>` `<DB_PASS>` `<DB_USER>`

---

## ✅ Step-by-Step Solution

### Step 1: Log in to the server

```bash
ssh peter@stdb01
```

**🧠 Beginner Breakdown:**
- `ssh peter@stdb01` — Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

### Step 2: Switch to root

```bash
sudo su -
```

**🧠 Beginner Breakdown:**
- `sudo su -` — Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

### Step 3: Run the commands

```bash
sudo -u postgres psql
```

**🧠 Beginner Breakdown:**
- `sudo -u postgres psql` — Switches to the `postgres` system account and opens PostgreSQL's interactive prompt — the standard way to run admin SQL right after a fresh install, before any other database user exists.

---

### Step 4: Run the SQL statements

```sql
CREATE USER <DB_USER> WITH PASSWORD '<DB_PASS>';
CREATE DATABASE <DB_NAME>;
GRANT ALL PRIVILEGES ON DATABASE <DB_NAME> TO <DB_USER>;
\l
\du
\q
```

**🧠 Beginner Breakdown:**
- `CREATE USER <DB_USER> WITH PASSWORD '<DB_PASS>'` — Creates a new PostgreSQL login role with a password.
- `CREATE DATABASE <DB_NAME>` — Creates an empty database with the given name, ready for tables to be added to it.
- `GRANT ALL PRIVILEGES ON DATABASE <DB_NAME> TO <DB_USER>` — Gives that role full rights over the named database.
- `\l` — psql's own shortcut to list every database on the server (not plain SQL).
- `\du` — psql's own shortcut to list every role/user on the server (not plain SQL).
- `\q` — Exits the `psql` prompt.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `ssh peter@stdb01` | Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI. |
| `sudo su -` | Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here. |
| `sudo -u postgres psql` | Switches to the `postgres` system account and opens PostgreSQL's interactive prompt — the standard way to run admin SQL right after a fresh install, before any other database user exists. |
| `CREATE USER <DB_USER> WITH PASSWORD '<DB_PASS>'` | Creates a new PostgreSQL login role with a password. |
| `CREATE DATABASE <DB_NAME>` | Creates an empty database with the given name, ready for tables to be added to it. |
| `GRANT ALL PRIVILEGES ON DATABASE <DB_NAME> TO <DB_USER>` | Gives that role full rights over the named database. |
| `\l` | psql's own shortcut to list every database on the server (not plain SQL). |
| `\du` | psql's own shortcut to list every role/user on the server (not plain SQL). |
| `\q` | Exits the `psql` prompt. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- `\l` lists the database; `\du` lists the user.

---

## 📸 Screenshot Verification

![Day 17 Verification](./screenshots/day17.png)

---

## 🔧 Troubleshooting Common Issues

- **Cannot connect with `psql`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use:
    ```bash
    sudo -u postgres psql
    ```

- **`role already exists`**
  - **Why it happens:** This happens when the item was already created in an earlier attempt, so the command refuses to create a duplicate.
  - **How to fix:** It exists. Use `ALTER USER <DB_USER> WITH PASSWORD '<DB_PASS>';`.

- **SQL syntax error**
  - **Why it happens:** There's a small typo, or a misplaced character, somewhere in the configuration.
  - **How to fix:** Every statement ends with `;` and the password is in single quotes.

---

## 💡 Additional Tips

- do not restart the service. Quote the password with single quotes.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 16](../DAY16/task-16-install-and-configure-nginx-as-an-lbr.md)  |  [🏠 Home](../README.md)  |  [Day 18 ➡️](../DAY18/task-18-configure-lamp-server.md)
