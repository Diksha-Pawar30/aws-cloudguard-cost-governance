# 🛡️ AWS CloudGuard: Event-Driven Cost Governance & Auto-Remediation

An automated, event-driven FinOps pipeline built on AWS that detects idle and orphaned cloud resources, routes them through a **Human-in-the-Loop approval workflow**, and automatically remediates cloud waste using **Python (`boto3`)** and **AWS Systems Manager**.

---

## 🏗️ Architecture & Workflow

```mermaid
flowchart LR
    A[CloudFormation<br/>Test Lab] --> B[Idle EC2 &<br/>Orphaned EBS]
    B --> C[CloudWatch Alarm<br/>CPU <= 5%]
    C --> D[Amazon EventBridge<br/>State Change Rule]
    D --> E[SSM Automation<br/>Runbook]
    E --> F{Amazon SNS<br/>Human Approval}
    F -- Approved --> G[Python Boto3 Script<br/>Stop EC2 & Delete EBS]
    A --> H[Amazon S3<br/>Lifecycle Policy]
```

### How It Works
1. **Infrastructure Simulation (`AWS CloudFormation`):** Deploys a repeatable sandbox environment containing an idle `t2.micro` EC2 instance (`Environment: Dev`), an unattached `gp3` EBS volume, and an unoptimized S3 bucket.
2. **Proactive Waste Detection (`Amazon CloudWatch`):** Continuously monitors EC2 `CPUUtilization` and triggers an `ALARM` when utilization remains at or below `5%`.
3. **Event-Driven Orchestration (`Amazon EventBridge`):** Captures the CloudWatch Alarm state change (`OK -> ALARM`) and automatically invokes the remediation runbook.
4. **Human-in-the-Loop Governance (`AWS Systems Manager` & `Amazon SNS`):** Pauses execution and sends an email approval request via SNS before performing any destructive action.
5. **Automated Remediation (`Python 3.11` & `Boto3`):** Upon approval, executes an embedded Python script to delete unattached (`available`) EBS volumes and stop idle `Dev` EC2 instances.
6. **Continuous Storage Tiering (`Amazon S3 Lifecycle`):** Transitions aging objects to **S3 Standard-IA** after 30 days, **Glacier Flexible Retrieval** after 90 days, and expires obsolete data after 365 days.

---

## 🛠️ AWS Services & Tech Stack
* **Infrastructure as Code:** AWS CloudFormation (`YAML`)
* **Monitoring & Event Routing:** Amazon CloudWatch, Amazon EventBridge
* **Automation & Scripting:** AWS Systems Manager (SSM) Automation, Python 3.11 (`boto3`)
* **Notifications & Storage:** Amazon SNS, Amazon S3 Lifecycle Policies
* **Security & Governance:** AWS IAM (Least-Privilege Roles & Approval Principals)

---

## 📂 Repository Structure
* `wasteful-infra.yaml` — CloudFormation template to provision simulated wasteful resources.
* `cleanup-runbook.yaml` — SSM Automation document containing the SNS approval gate and Python (`boto3`) remediation script.
* `/screenshots` — End-to-end execution proof (CloudWatch alarm, SNS approval email, SSM execution output, and S3 lifecycle rules).

---

## 🚀 Deployment Guide
1. **Create an SNS Topic (`CostGovernanceAlerts`)** and confirm an email subscription.
2. **Create an IAM Service Role** for Systems Manager with EC2 and SNS permissions.
3. **Deploy `wasteful-infra.yaml`** in AWS CloudFormation (`us-east-1`).
4. **Create the SSM Runbook (`cleanupWastefulResources`)** using `cleanup-runbook.yaml`.
5. **Configure a CloudWatch Alarm** (`CPUUtilization <= 5%`) and connect it to the SSM Runbook via an **EventBridge Rule**.
6. **Approve via SNS** when alerted and verify automated cleanup in the EC2 console.

## 📸 Execution Proof & Screenshots

### 1. Wasteful Infrastructure Provisioned (CloudFormation)
![CloudFormation Resources](cloudformation.png.png)

### 2. Idle Compute Detection (CloudWatch Alarm)
![CloudWatch Alarm](cloudwatch-alarm.png.png)

### 3. Human-in-the-Loop Approval Notification (Amazon SNS)
![Approval Email](approval-email.png.png)

### 4. Automated Remediation Execution (SSM & Python Boto3)
![SSM Success](ssm-success.png.png)

### 5. Automated Storage Tiering (Amazon S3 Lifecycle)
![S3 Lifecycle Policy](s3-lifecycle.png.png)

