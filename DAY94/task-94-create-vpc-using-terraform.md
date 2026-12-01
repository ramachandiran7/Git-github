# Day 94: Create VPC Using Terraform

| | |
|---|---|
| **Day** | 94 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A VPC must be created in AWS with Terraform.

**What you need to do:**
- VPC `xfusion-vpc` in `us-east-1`, any valid CIDR, file `main.tf`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "xfusion_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "xfusion-vpc"
  }
}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > main.tf << 'EOF' … EOF` — creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `provider "aws"` tells Terraform which cloud (and which region) every resource below should be created through.
- `resource "aws_vpc" "xfusion_vpc"` declares an **AWS VPC** — your own private, isolated network inside AWS, sized by the `cidr_block` you give it.

---

### Step 2: Run Terraform

```bash
terraform init && terraform validate && terraform plan && terraform apply -auto-approve
```

**🧠 Beginner Breakdown:**
- `terraform init && terraform validate && terraform plan && terraform apply -auto-approve` — Downloads the provider plugins the configuration needs (here, the AWS provider) and sets up the working directory's local state. Always the first command you run in a new or changed configuration.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > main.tf << 'EOF'` | Creates `main.tf` with the content shown in that step, in one paste. |
| `terraform init && terraform validate && terraform plan && terraform apply -auto-approve` | Downloads the provider plugins the configuration needs (here, the AWS provider) and sets up the working directory's local state. Always the first command you run in a new or changed configuration. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

**Expected Output:**

- `terraform show | grep -A3 xfusion` (or `aws ec2 describe-vpcs` if the CLI is configured).

---

## 📸 Screenshot Verification

![Day 94 Verification](./screenshots/day94.png)

---

## 🔧 Troubleshooting Common Issues

- **`terraform init` fails**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check internet access and the provider block.

- **`InvalidVpc.Range`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use a valid CIDR such as `10.0.0.0/16`.

- **The Name tag is missing**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Add `tags = { Name = "xfusion-vpc" }`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 93](../DAY93/task-93-using-ansible-conditionals.md)  |  [🏠 Home](../README.md)  |  [Day 95 ➡️](../DAY95/task-95-create-security-group-using-terraform.md)
