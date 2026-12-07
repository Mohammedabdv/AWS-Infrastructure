# AWS High Availability Infrastructure
### Manual (Console) vs Infrastructure as Code (Terraform)

This repository demonstrates a **highly available and scalable AWS infrastructure** built following AWS best practices.
The same architecture is implemented in **two different ways**:

- **Manual deployment** using the AWS Management Console
- **Automated deployment** using Terraform (Infrastructure as Code)

The goal of this project is to show an understanding of **core AWS services**, **high availability concepts**, and the transition from manual setup to automated infrastructure.

---

## 🏗 Architecture Overview

![Architecture Diagram](docs/architecture-diagram-.png)

*The database subnets in the diagram are reserved for a future database tier and are not deployed in this project.*

The infrastructure is designed to provide:

- High availability across two Availability Zones
- Load balancing of incoming traffic
- Automatic scaling based on demand
- Secure, isolated networking

### Core Components

- **VPC** with public and private subnets across two Availability Zones
- **Internet Gateway** and **NAT Gateway(s)** for inbound and outbound traffic
- **Application Load Balancer (ALB)** with Target Groups and health checks
- **Auto Scaling Group (ASG)** with Launch Templates, running EC2 instances in private subnets
- **Security Groups** following the principle of least privilege
- **IAM Roles** for secure EC2 permissions

> This project focuses on the **networking and compute layers** and does not include a database layer.

---

## 📁 Repository Structure

```
.
├── README.md
├── docs/
│   └── architecture.png
├── 01-console-deployment/
│   └── screenshots/          # Step-by-step screenshots with explanations
└── 02-terraform-automation/
    ├── modules/              # Reusable components (VPC, compute, ALB, ...)
    └── Root/                 # Entry point that calls the modules
```

---

## ⚙️ Deployment Approaches

| | Console (Manual) | Terraform (IaC) |
|---|---|---|
| **Method** | Resources created by hand | Resources defined as code |
| **Purpose** | Understand how AWS services interact | Repeatable, version-controlled deployment |
| **Details** | [Screenshots & walkthrough](01-console-deployment/screenshots) | [Modules & usage](02-terraform-automation) |

---

## 🚀 Key Learning Outcomes

- Designing highly available architectures on AWS
- Understanding how ALB and Auto Scaling work together
- Comparing manual and automated infrastructure deployment
- Structuring Terraform code into reusable modules
- Applying AWS security practices (private subnets, chained Security Groups, IAM roles)

---

## 🛠 Technologies Used

- **AWS:** EC2, VPC & Subnets, Internet Gateway, NAT Gateway, Application Load Balancer (ALB), Auto Scaling Group (ASG), Launch Templates, IAM, Security Groups, Systems Manager (SSM)
- **IaC:** Terraform
- **Version Control:** Git & GitHub

---

## 🔮 Possible Future Improvements

- HTTPS on the ALB using an ACM certificate
- CloudWatch alarms and dashboards
- A database tier in the reserved private subnets
