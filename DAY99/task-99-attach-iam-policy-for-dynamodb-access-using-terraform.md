# Day 99: Attach IAM Policy for DynamoDB Access Using Terraform

| | |
|---|---|
| **Day** | 99 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A DynamoDB table, an IAM role and a read-only policy must be created and attached with Terraform.

**What you need to do:**
- Table `nautilus-table`, role `nautilus-role` (EC2 trust), policy `nautilus-readonly-policy` (GetItem, Scan, Query on that table), attach policy to role. Use variables, outputs, tfvars. `terraform plan` afterwards must show no changes.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `variables.tf`

```bash
cat > variables.tf << 'EOF'
variable "region"      { default = "us-east-1" }
variable "table_name"  {}
variable "role_name"   {}
variable "policy_name" {}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > variables.tf << 'EOF' … EOF` — creates `variables.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- Each `variable` block declares an input you can set from `terraform.tfvars`, so the same configuration can be reused with different values instead of editing `main.tf` directly.

---

### Step 2: Create `terraform.tfvars`

```bash
cat > terraform.tfvars << 'EOF'
table_name  = "nautilus-table"
role_name   = "nautilus-role"
policy_name = "nautilus-readonly-policy"
EOF
```

**🧠 Beginner Breakdown:**
- `cat > terraform.tfvars << 'EOF' … EOF` — creates `terraform.tfvars` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

### Step 3: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = var.region
}

resource "aws_dynamodb_table" "table" {
  name         = var.table_name
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_iam_role" "role" {
  name = var.role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_policy" "readonly" {
  name = var.policy_name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["dynamodb:GetItem", "dynamodb:Scan", "dynamodb:Query"]
      Resource = aws_dynamodb_table.table.arn
    }]
  })
}

resource "aws_iam_role_policy_attachment" "attach" {
  role       = aws_iam_role.role.name
  policy_arn = aws_iam_policy.readonly.arn
}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > main.tf << 'EOF' … EOF` — creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `provider "aws"` tells Terraform which cloud (and which region) every resource below should be created through.
- `resource "aws_dynamodb_table" "table"` declares a **DynamoDB table** — a managed, schema-light NoSQL table, defined here by just its primary key.
- `resource "aws_iam_role" "role"` declares an **IAM role** — an identity that an AWS service (here, EC2) can *assume*, instead of embedding long-lived access keys anywhere.
- `resource "aws_iam_policy" "readonly"` declares an **IAM policy** — a JSON document spelling out exactly which AWS actions are allowed, on which resources.
- `resource "aws_iam_role_policy_attachment" "attach"` declares the actual link between a role and a policy — without this, the policy exists but grants nothing to anyone.
- `jsonencode({...})` builds the policy's JSON document from an HCL object, which is easier to read and edit than a raw JSON string.

---

### Step 4: Create `outputs.tf`

```bash
cat > outputs.tf << 'EOF'
output "table_name"  { value = aws_dynamodb_table.table.name }
output "role_name"   { value = aws_iam_role.role.name }
output "policy_arn"  { value = aws_iam_policy.readonly.arn }
EOF
```

**🧠 Beginner Breakdown:**
- `cat > outputs.tf << 'EOF' … EOF` — creates `outputs.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- Each `output` block prints a value once `apply` finishes — handy for grabbing an ID or address without digging through the state file.

---

### Step 5: Run Terraform

```bash
terraform init && terraform validate && terraform apply -auto-approve
terraform plan                           # "No changes."
```

**🧠 Beginner Breakdown:**
- `terraform init && terraform validate && terraform apply -auto-approve` — Downloads the provider plugins the configuration needs (here, the AWS provider) and sets up the working directory's local state. Always the first command you run in a new or changed configuration.
- `terraform plan` — Works out exactly what would be created, changed, or destroyed to match the configuration, and shows you that plan *without touching anything yet*. Always worth reading before you apply.

---

## 📋 Quick Command Reference

| Command | Plain-English Explanation |
|---|---|
| `cat > variables.tf << 'EOF'` | Creates `variables.tf` with the content shown in that step, in one paste. |
| `cat > terraform.tfvars << 'EOF'` | Creates `terraform.tfvars` with the content shown in that step, in one paste. |
| `cat > main.tf << 'EOF'` | Creates `main.tf` with the content shown in that step, in one paste. |
| `cat > outputs.tf << 'EOF'` | Creates `outputs.tf` with the content shown in that step, in one paste. |
| `terraform init && terraform validate && terraform apply -auto-approve` | Downloads the provider plugins the configuration needs (here, the AWS provider) and sets up the working directory's local state. Always the first command you run in a new or changed configuration. |
| `terraform plan` | Works out exactly what would be created, changed, or destroyed to match the configuration, and shows you that plan *without touching anything yet*. Always worth reading before you apply. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
terraform plan
```

**Expected Output:**

- The plan says `No changes. Your infrastructure matches the configuration.`

---

## 📸 Screenshot Verification

![Day 99 Verification](./screenshots/day99.png)

---

## 🔧 Troubleshooting Common Issues

- **`plan` shows changes after apply**
  - **Why it happens:** The other end never answered in time — usually a stopped service or a blocked port, not just a slow network.
  - **How to fix:** A value differs. Compare the plan output and fix the resource.

- **The role cannot be assumed**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The principal service must be `ec2.amazonaws.com`.

- **`ValidationException` on the key**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Set the hash key attribute type to `S`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 98](../DAY98/task-98-launch-ec2-in-private-vpc-subnet-using-terraform.md)  |  [🏠 Home](../README.md)  |  [Day 100 ➡️](../DAY100/task-100-create-and-configure-alarm-using-cloudwatch.md)
