# 🏗️ Modular AWS Infrastructure Automation (Terraform)

This repository contains a modularized Terraform configuration to deploy a highly available and scalable web infrastructure on AWS. With a **modular design**, each component (VPC, compute, load balancing) is reusable, maintainable, and easy to scale.

> This is the Terraform version of a project first built manually in the AWS Console. See the [Console deployment](../01-console-deployment) for the step-by-step screenshots.

---

## 📁 Project Structure

The project is organized into two main directories to separate logic from implementation:

* **`modules/`**: Contains the blueprints for individual components. Each module is independent and defines specific resources (e.g., VPC setup, Auto Scaling, Load Balancing).
* **`Root/`**: The main execution layer. This is where the modules are called, variables are passed, and the final infrastructure is orchestrated.

> Local files such as `.terraform/`, `*.tfstate`, and `*.tfvars` are excluded from the repository via `.gitignore`.

---

## 🛠️ Architecture & Key Features

This project automates a **2-tier scalable architecture** focused on high availability:

* **Networking (VPC Module):**
  * Custom VPC with public and private subnets.
  * Multi-AZ deployment for fault tolerance.
  * NAT Gateway(s) for secure outbound internet access from private instances.
* **Compute & Scaling:**
  * **Auto Scaling Group (ASG):** Automatically adjusts the number of EC2 instances based on demand.
  * **Launch Templates:** Standardized configuration for all instances.
* **Traffic Management:**
  * **Application Load Balancer (ALB):** Acts as the single entry point, distributing traffic across healthy instances in private subnets.
* **Security:**
  * Security Groups acting as virtual firewalls with strict inbound/outbound rules (principle of least privilege).

---

## 🚀 Getting Started

### Prerequisites
1. **Terraform:** [Install Terraform](https://developer.hashicorp.com/terraform/install).
2. **AWS CLI:** Configured with your credentials (`aws configure`).

> ⚠️ **Cost warning:** This deployment creates billable resources (NAT Gateways, an Application Load Balancer, and EC2 instances). Destroy them when you finish testing (see [Cleanup](#-cleanup)).

### Deployment Instructions
All commands must be executed within the **`Root`** directory:

1. **Initialize the project:**
   ```bash
   cd Root
   terraform init
   ```
2. **Review the execution plan:**
   ```bash
   terraform plan
   ```
3. **Apply the changes:**
   ```bash
   terraform apply
   ```
   Review the plan and type `yes` to confirm.

---

## 🛡️ Best Practices Applied
* **Modularity:** Clean separation of concerns between infrastructure layers.
* **DRY (Don't Repeat Yourself):** Modules avoid redundant code.
* **Infrastructure as Code (IaC):** Version-controlled infrastructure for consistency and repeatability.
* **Security:** Application servers stay in private subnets, isolated from direct internet access.

---

## 🧹 Cleanup
To avoid ongoing AWS costs, destroy all provisioned resources:
```bash
terraform destroy
```
