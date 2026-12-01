# Day 95: Create Security Group Using Terraform

| | |
|---|---|
| **Day** | 95 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

## 📌 Task Description

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A security group allowing web and SSH traffic must be created with Terraform.

**What you need to do:**
- `xfusion-sg`, description `Security group for Nautilus App Servers`, inbound HTTP 80 and SSH 22 from `0.0.0.0/0`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

---

## ✅ Step-by-Step Solution

### Step 1: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

data "aws_vpc" "default" {
  default = true
}

resource "aws_security_group" "xfusion_sg" {
  name        = "xfusion-sg"
  description = "Security group for Nautilus App Servers"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "xfusion-sg"
  }
}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > main.tf << 'EOF' … EOF` — creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `provider "aws"` tells Terraform which cloud (and which region) every resource below should be created through.
- `resource "aws_security_group" "xfusion_sg"` declares a **security group** — a virtual firewall attached to resources, controlling inbound (`ingress`) and outbound (`egress`) traffic by port and source address.
- `data "aws_vpc" "default"` looks up an *existing* VPC (the account's default one) instead of creating a brand-new one.

---

### Step 2: Run Terraform

Run the 5 commands. **Verify:** `terraform show | grep -A12 xfusion_sg`.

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

- The security group `xfusion-sg` is listed with ports 80 and 22.

---

## 📸 Screenshot Verification

![Day 95 Verification](./screenshots/day95.png)

---

## 🔧 Troubleshooting Common Issues

- **`DuplicateGroup`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** A group with that name exists. Use the task's exact name or run:
    ```bash
    terraform destroy
    ```

- **`vpc_id` required**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Add the default VPC data source.

- **Rules are wrong**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Ports 80 and 22, protocol `tcp`.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 94](../DAY94/task-94-create-vpc-using-terraform.md)  |  [🏠 Home](../README.md)  |  [Day 96 ➡️](../DAY96/task-96-create-ec2-instance-using-terraform.md)
