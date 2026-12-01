# Day 98: Launch EC2 in Private VPC Subnet Using Terraform

| | |
|---|---|
| **Day** | 98 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

## 📌 Task Description

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

An EC2 instance must be launched in a private subnet with Terraform, using variables and outputs.

**What you need to do:**
- VPC `xfusion-priv-vpc` (10.0.0.0/16), subnet `xfusion-priv-subnet` (10.0.1.0/24, no public IP), EC2 `xfusion-priv-ec2` (`t2.micro`), security group allowing only the VPC CIDR. Use `variables.tf`, `terraform.tfvars`, `outputs.tf`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<AMI_ID>`

---

## ✅ Step-by-Step Solution

### Step 1: Create `variables.tf`

```bash
cat > variables.tf << 'EOF'
variable "region"        { default = "us-east-1" }
variable "vpc_name"      {}
variable "vpc_cidr"      {}
variable "subnet_name"   {}
variable "subnet_cidr"   {}
variable "instance_name" {}
variable "ami_id"        {}
variable "instance_type" { default = "t2.micro" }
EOF
```

**🧠 Beginner Breakdown:**
- `cat > variables.tf << 'EOF' … EOF` — creates `variables.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- Each `variable` block declares an input you can set from `terraform.tfvars`, so the same configuration can be reused with different values instead of editing `main.tf` directly.

---

### Step 2: Create `terraform.tfvars`

```bash
cat > terraform.tfvars << 'EOF'
vpc_name      = "xfusion-priv-vpc"
vpc_cidr      = "10.0.0.0/16"
subnet_name   = "xfusion-priv-subnet"
subnet_cidr   = "10.0.1.0/24"
instance_name = "xfusion-priv-ec2"
ami_id        = "<AMI_ID>"
EOF
```

**🧠 Beginner Breakdown:**
- `cat > terraform.tfvars << 'EOF' … EOF` — creates `terraform.tfvars` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

### Step 3: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = var.region
}

resource "aws_vpc" "priv_vpc" {
  cidr_block = var.vpc_cidr
  tags       = { Name = var.vpc_name }
}

resource "aws_subnet" "priv_subnet" {
  vpc_id                  = aws_vpc.priv_vpc.id
  cidr_block              = var.subnet_cidr
  map_public_ip_on_launch = false
  tags                    = { Name = var.subnet_name }
}

resource "aws_security_group" "priv_sg" {
  name        = "xfusion-priv-sg"
  description = "Allow traffic only from inside the VPC"
  vpc_id      = aws_vpc.priv_vpc.id

  ingress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.vpc_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "priv_ec2" {
  ami                         = var.ami_id
  instance_type               = var.instance_type
  subnet_id                   = aws_subnet.priv_subnet.id
  vpc_security_group_ids      = [aws_security_group.priv_sg.id]
  associate_public_ip_address = false
  tags                        = { Name = var.instance_name }
}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > main.tf << 'EOF' … EOF` — creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `provider "aws"` tells Terraform which cloud (and which region) every resource below should be created through.
- `resource "aws_vpc" "priv_vpc"` declares an **AWS VPC** — your own private, isolated network inside AWS, sized by the `cidr_block` you give it.
- `resource "aws_subnet" "priv_subnet"` declares a **subnet** — a slice of the VPC's address range that resources actually get placed into.
- `resource "aws_security_group" "priv_sg"` declares a **security group** — a virtual firewall attached to resources, controlling inbound (`ingress`) and outbound (`egress`) traffic by port and source address.
- `resource "aws_instance" "priv_ec2"` declares an **EC2 instance** — an actual virtual machine running in AWS.

---

### Step 4: Create `outputs.tf`

```bash
cat > outputs.tf << 'EOF'
output "vpc_id"      { value = aws_vpc.priv_vpc.id }
output "subnet_id"   { value = aws_subnet.priv_subnet.id }
output "instance_id" { value = aws_instance.priv_ec2.id }
output "private_ip"  { value = aws_instance.priv_ec2.private_ip }
EOF
```

**🧠 Beginner Breakdown:**
- `cat > outputs.tf << 'EOF' … EOF` — creates `outputs.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- Each `output` block prints a value once `apply` finishes — handy for grabbing an ID or address without digging through the state file.

---

### Step 5: Run Terraform

Run the 5 commands. **Verify:** `terraform output` and confirm no public IP.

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
| `cat > variables.tf << 'EOF'` | Creates `variables.tf` with the content shown in that step, in one paste. |
| `cat > terraform.tfvars << 'EOF'` | Creates `terraform.tfvars` with the content shown in that step, in one paste. |
| `cat > main.tf << 'EOF'` | Creates `main.tf` with the content shown in that step, in one paste. |
| `cat > outputs.tf << 'EOF'` | Creates `outputs.tf` with the content shown in that step, in one paste. |
| `cd /home/bob/terraform` | Use the folder named in your task (as the inline note says). |
| `terraform init` | Downloads the provider plugins the configuration needs (here, the AWS provider) and sets up the working directory's local state. Always the first command you run in a new or changed configuration. |
| `terraform validate` | Checks the `.tf` files for syntax and internal-consistency errors, entirely offline — it doesn't talk to AWS at all. |
| `terraform plan` | Works out exactly what would be created, changed, or destroyed to match the configuration, and shows you that plan *without touching anything yet*. Always worth reading before you apply. |
| `terraform apply -auto-approve` | Actually creates/changes the real infrastructure described in the configuration. `-auto-approve` skips the "do you want to perform these actions?" prompt, which is convenient here, but worth leaving off in anything that matters so you can read the plan first. |

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
terraform output
terraform show
```

**Expected Output:**

- The outputs show the VPC, subnet and instance IDs, and the instance has no public IP.

---

## 📸 Screenshot Verification

![Day 98 Verification](./screenshots/day98.png)

---

## 🔧 Troubleshooting Common Issues

- **`No value for required variable`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Add it to:
    ```bash
    terraform.tfvars
    ```

- **The instance has a public IP**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Set `map_public_ip_on_launch = false` and `associate_public_ip_address = false`.

- **An output is missing**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check the names in `outputs.tf` against the task.

---

## 💡 Additional Tips

- output names must match what your task asks for, if it names any.
- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 97](../DAY97/task-97-create-iam-policy-using-terraform.md)  |  [🏠 Home](../README.md)  |  [Day 99 ➡️](../DAY99/task-99-attach-iam-policy-for-dynamodb-access-using-terraform.md)
