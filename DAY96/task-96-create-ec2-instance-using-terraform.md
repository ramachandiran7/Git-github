# Day 96: Create EC2 Instance Using Terraform

| | |
|---|---|
| **Day** | 96 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

An EC2 instance with its own RSA key pair must be created with Terraform.

**What you need to do:**
- Instance `devops-ec2`, AMI `<AMI_ID>`, `t2.micro`, RSA key pair `devops-kp` (private key saved locally), default security group, all in one `main.tf`.

> 💡 **Lab Tip:** Server hostnames, usernames, IPs, or ports may vary in your KodeKloud lab session. Check the **Details of all Users and Servers** button at the top-right of your lab and replace any values marked in the comments below.

> 🔁 **Values to change:** replace each of these with the value from **your** task: `<AMI_ID>`

---

## ✅ Step-by-Step Solution

### Step 1: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

# RSA key pair
resource "tls_private_key" "devops_key" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "aws_key_pair" "devops_kp" {
  key_name   = "devops-kp"
  public_key = tls_private_key.devops_key.public_key_openssh
}

# Save the private key on disk
resource "local_file" "private_key" {
  content         = tls_private_key.devops_key.private_key_pem
  filename        = "/home/bob/terraform/devops-kp.pem"
  file_permission = "0400"
}

# Default VPC and its default security group
data "aws_vpc" "default" {
  default = true
}

data "aws_security_group" "default" {
  name   = "default"
  vpc_id = data.aws_vpc.default.id
}

resource "aws_instance" "devops_ec2" {
  ami                    = "<AMI_ID>"            # e.g. ami-0c101f26f147fa7fd
  instance_type          = "t2.micro"
  key_name               = aws_key_pair.devops_kp.key_name
  vpc_security_group_ids = [data.aws_security_group.default.id]

  tags = {
    Name = "devops-ec2"
  }
}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > main.tf << 'EOF' … EOF` — creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `provider "aws"` tells Terraform which cloud (and which region) every resource below should be created through.
- `resource "tls_private_key" "devops_key"` declares a fresh RSA key pair generated locally by Terraform itself, rather than uploaded from somewhere else.
- `resource "aws_key_pair" "devops_kp"` declares an SSH **key pair** registered with AWS, so whoever holds the matching private key can log in to any instance that uses it.
- `resource "local_file" "private_key"` declares a plain file written to your *local* disk — not an AWS resource at all, just how the generated private key gets saved somewhere you can use it.
- `resource "aws_instance" "devops_ec2"` declares an **EC2 instance** — an actual virtual machine running in AWS.
- `data "aws_vpc" "default"` looks up an *existing* VPC (the account's default one) instead of creating a brand-new one.
- `data "aws_security_group" "default"` looks up an existing security group by name.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

### Step 2: Run Terraform

Run the 5 commands (`init` downloads the `tls` and `local` providers too).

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

**Expected Output:**

- `ls -l /home/bob/terraform/devops-kp.pem` and `terraform show | grep -A10 devops_ec2`.

---

## 📸 Screenshot Verification

![Day 96 Verification](./screenshots/day96.png)

---

## 🔧 Troubleshooting Common Issues

- **`provider tls not found`**
  - **Why it happens:** Something the command expected to already exist isn't there yet.
  - **How to fix:** Run again:
    ```bash
    terraform init
    ```

- **The `.pem` file has wrong permissions**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Set `file_permission = "0400"`.

- **`InvalidKeyPair.Duplicate`**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The key name exists. Run or change the name:
    ```bash
    terraform destroy
    ```

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 95](../DAY95/task-95-create-security-group-using-terraform.md)  |  [🏠 Home](../README.md)  |  [Day 97 ➡️](../DAY97/task-97-create-iam-policy-using-terraform.md)
