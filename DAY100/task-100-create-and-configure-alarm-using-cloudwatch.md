# Day 100: Create and Configure Alarm Using CloudWatch Using Terraform

| | |
|---|---|
| **Day** | 100 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

## 📌 Task Description

As part of the ongoing **100 Days of DevOps** challenge at **xFusionCorp Industries'** Stratos Datacenter, the infrastructure team has set the next task.

An EC2 instance and a CloudWatch CPU alarm that notifies an existing SNS topic must be created with Terraform.

**What you need to do:**
- EC2 `nautilus-ec2` (Ubuntu, `t2.micro`, AMI `<AMI_ID>`), alarm `nautilus-alarm`: CPUUtilization, Average, `>= 90` for 1 period of 5 minutes, notify the **existing** SNS topic `nautilus-sns-topic` (reference it, do not create it). Outputs `KKE_instance_name` and `KKE_alarm_name`.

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

# Existing SNS topic: look it up
data "aws_sns_topic" "existing" {
  name = "nautilus-sns-topic"
}

resource "aws_instance" "nautilus_ec2" {
  ami           = "<AMI_ID>"            # e.g. ami-0c02fb55956c7d316
  instance_type = "t2.micro"

  tags = {
    Name = "nautilus-ec2"
  }
}

resource "aws_cloudwatch_metric_alarm" "nautilus_alarm" {
  alarm_name          = "nautilus-alarm"
  alarm_description   = "CPU >= 90% for 5 minutes"
  namespace           = "AWS/EC2"
  metric_name         = "CPUUtilization"
  statistic           = "Average"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  threshold           = 90
  period              = 300
  evaluation_periods  = 1

  dimensions = {
    InstanceId = aws_instance.nautilus_ec2.id
  }

  alarm_actions = [data.aws_sns_topic.existing.arn]
}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > main.tf << 'EOF' … EOF` — creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- `provider "aws"` tells Terraform which cloud (and which region) every resource below should be created through.
- `resource "aws_instance" "nautilus_ec2"` declares an **EC2 instance** — an actual virtual machine running in AWS.
- `resource "aws_cloudwatch_metric_alarm" "nautilus_alarm"` declares a **CloudWatch alarm** — watches one metric and fires an action once it crosses a threshold for a set number of evaluation periods.
- `data "aws_sns_topic" "existing"` looks up an existing SNS topic by name — used because the task asks you to notify a topic that already exists, not create a new one.
- Double-check every `<PLACEHOLDER>` value in there against your own task before you paste this in.

---

### Step 2: Create `outputs.tf`

```bash
cat > outputs.tf << 'EOF'
output "KKE_instance_name" {
  value = aws_instance.nautilus_ec2.tags["Name"]
}

output "KKE_alarm_name" {
  value = aws_cloudwatch_metric_alarm.nautilus_alarm.alarm_name
}
EOF
```

**🧠 Beginner Breakdown:**
- `cat > outputs.tf << 'EOF' … EOF` — creates `outputs.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.
- Each `output` block prints a value once `apply` finishes — handy for grabbing an ID or address without digging through the state file.

---

### Step 3: Run Terraform

Run the 5 commands. **Verify:** `terraform output` prints both names.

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
```

**Expected Output:**

- Both `KKE_instance_name` and `KKE_alarm_name` are printed.

---

## 📸 Screenshot Verification

![Day 100 Verification](./screenshots/day100.png)

---

## 🔧 Troubleshooting Common Issues

- **`couldn't find resource` for SNS**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** The name must match exactly: `nautilus-sns-topic`.

- **The alarm does not fire**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Check `period`, `threshold`, `statistic` and `evaluation_periods`.

- **Output name is wrong**
  - **Why it happens:** This is one of the more common slips in this kind of task — usually a small mismatch between a value in the command and the real lab environment.
  - **How to fix:** Use `KKE_instance_name` and `KKE_alarm_name` exactly.

---

## 💡 Additional Tips

- Keep a copy of the exact commands you ran (with your real values, but never a real password) in your own notes alongside this file — that habit is what turns this from a reference guide into *your* documented project.

---

[⬅️ Day 99](../DAY99/task-99-attach-iam-policy-for-dynamodb-access-using-terraform.md)  |  [🏠 Home](../README.md)
