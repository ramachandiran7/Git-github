# Day 97: Create IAM Policy Using Terraform

| | |
|---|---|
| **Day** | 97 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

## 📌 Task Description

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A read-only IAM policy for EC2 must be created with Terraform.

**What you need to do:**
- Policy `iampolicy_jim`: read-only view of EC2 instances, AMIs and snapshots.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_iam_policy" "iampolicy_jim" {
  name        = "iampolicy_jim"
  description = "Read-only access to EC2 instances, AMIs and snapshots"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ec2:Describe*",
          "ec2:GetConsole*"
        ]
        Resource = "*"
      }
    ]
  })
}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > main.tf << 'EOF' … EOF` — creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `provider "aws"` tells Terraform which cloud (and which region) every resource below should be created through.
- `resource "aws_iam_policy" "iampolicy_jim"` declares an **IAM policy** — a JSON document spelling out exactly which AWS actions are allowed, on which resources.
- `jsonencode({...})` builds the policy's JSON document from an HCL object, which is easier to read and edit than a raw JSON string.

---

### Step 2: Run Terraform

Run the 5 commands. **Verify:** `terraform show | grep -A15 iampolicy_jim`.

```bash
cd /home/bob/terraform           # use the folder named in your task
terraform init
terraform validate
terraform plan
terraform apply -auto-approve
```

**🧠 Beginner Breakdown:**
- `cd /home/bob/terraform` — Use the folder named in your task (as the inline note says).
- `terraform init` — Downloads the provider plugins the configuration needs (here, the AWS provider) and sets up the working directory's local state. Always the first command you run in a new or changed configuration.
- `terraform validate` — Checks the `.tf` files for syntax and internal-consistency errors, entirely offline — it doesn't talk to AWS at all.
- `terraform plan` — Works out exactly what would be created, changed, or destroyed to match the configuration, and shows you that plan *without touching anything yet*. Always worth reading before you apply.
- `terraform apply -auto-approve` — Actually creates/changes the real infrastructure described in the configuration. `-auto-approve` skips the "do you want to perform these actions?" prompt, which is convenient here, but worth leaving off in anything that matters so you can read the plan first.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > main.tf << 'EOF'` | Creates `main.tf` with the content shown in that step, in one paste. |
| `cd /home/bob/terraform` | Use the folder named in your task (as the inline note says). |
| `terraform init` | Downloads the provider plugins the configuration needs (here, the AWS provider) and sets up the working directory's local state. Always the first command you run in a new or changed configuration. |
| `terraform validate` | Checks the `.tf` files for syntax and internal-consistency errors, entirely offline — it doesn't talk to AWS at all. |
| `terraform plan` | Works out exactly what would be created, changed, or destroyed to match the configuration, and shows you that plan *without touching anything yet*. Always worth reading before you apply. |
| `terraform apply -auto-approve` | Actually creates/changes the real infrastructure described in the configuration. `-auto-approve` skips the "do you want to perform these actions?" prompt, which is convenient here, but worth leaving off in anything that matters so you can read the plan first. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
terraform show
```

**Expected Output:**

- The policy `iampolicy_jim` is listed with the EC2 read actions.

---

## 📸 Screenshot Verification

![Day 97 Verification](./screenshots/day97.png)

---

## 🔧 Troubleshooting Common Issues

- **`MalformedPolicyDocument`**
  - **Why it happens:** There's a small typo, or a misplaced character, somewhere in the configuration.
  - **How to fix:** The JSON structure is wrong. Use `jsonencode` as in the solution.

- **The policy name differs**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use the exact name `iampolicy_jim`.

- **Wrong actions**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use the actions listed in the task.

---

## 💡 Additional Tips

- `ec2:Describe*` covers `DescribeInstances`, `DescribeImages` and `DescribeSnapshots`. If the task lists exact actions, write those instead.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 96](../DAY96/task-96-create-ec2-instance-using-terraform.md)  |  [🏠 Home](../README.md)  |  [Day 98 ➡️](../DAY98/task-98-launch-ec2-in-private-vpc-subnet-using-terraform.md)
