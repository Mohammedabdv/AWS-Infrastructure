# AWS Infrastructure: Highly Available & Scalable Web Architecture

This project demonstrates a highly available and scalable AWS environment, deployed manually through the AWS Management Console. It features a redundant network across two Availability Zones, automated scaling, and a security-focused design using IAM roles and tightly scoped Security Groups.

> The same infrastructure is also automated with Terraform. See [`02-terraform-automation`](../../02-terraform-automation).

## 🎯 Project Objective
The objective of this project is to design and deploy a highly available web application infrastructure using AWS best practices. By combining an Application Load Balancer (ALB) with an Auto Scaling Group (ASG), the architecture distributes traffic across multiple Availability Zones, scales with demand, and is designed to keep serving requests if a single AZ fails. Application servers are hosted in private subnets to avoid direct public exposure.

## 🛠️ Tech Stack & Skills
- **Cloud Provider:** AWS (Amazon Web Services)
- **High Availability:** Multi-AZ deployment, Application Load Balancer (ALB)
- **Scalability:** Auto Scaling Groups (ASG), Launch Templates
- **Networking:** VPC, Public & Private Subnets, Route Tables, Internet Gateway, NAT Gateways
- **Traffic Management:** Target Groups, Health Checks
- **Security & Management:** IAM Roles, AWS Systems Manager (SSM), Security Groups

---

## ☁️ Phase 1: Networking & VPC Foundation

### 1. VPC Configuration
![VPC Configuration](01-vpc-setup.png)
Establishing the core network foundation with a `10.0.0.0/16` CIDR block. DNS hostnames and DNS resolution are enabled to support internal AWS resource communication.

---

### 2. Internet Gateway (IGW)
![Internet Gateway](03-internet-gateway.png)
Creating and attaching an Internet Gateway to the VPC to provide a path for internet traffic to reach public-facing resources.

---

### 3. Multi-AZ Subnet Design
![Multi-AZ Subnet](04-public-subnets.png)
The network is split across two Availability Zones (AZs):
- **Public Subnets:** Host the Load Balancer and NAT Gateways, which handle inbound and outbound internet traffic.
- **Private Subnets:** An isolated tier for the application servers, with no direct inbound access from the internet. Additional private subnets are reserved for a future database tier.

---

### 4. Routing & Subnet Association
![Routing & Subnet Association](05-public-route-table.png)
- **Public Route Table:** Routes external traffic (`0.0.0.0/0`) through the IGW, with "Auto-assign public IPv4" enabled for the associated subnets.
- **Private Route Tables:** Route outbound traffic through the NAT Gateways so private instances can reach the internet for updates and patching.

---

### 5. NAT Gateways (Redundancy)
![NAT Gateways](09-nat-gateway-a.png)
One NAT Gateway is deployed per AZ. If one AZ becomes unavailable, private resources in the other AZ keep their outbound internet access.

---

## 💻 Phase 2: Compute & Load Balancing

### 6. IAM Role for SSM (Secure Management)
![IAM Role](12-iam-ssm-role.png)
An IAM role with an AWS-managed Systems Manager policy is attached to the instances. This allows browser-based terminal access through AWS Systems Manager, removing the need for SSH keys or a Bastion host.

---

### 7. Compute Layer (EC2 Instances)
![EC2 Setup](14-web-server-1-details.png)
Web server instances run in the private subnets, so they are not directly reachable from the public internet.

---

### 8. Target Group & Health Checks
![Target Group](16-target-group-status.png)
The Target Group runs automated health checks, and the Application Load Balancer routes traffic only to instances reported as healthy.

---

### 9. Application Load Balancer (ALB)
![Application Load Balancer](17-application-load-balancer.png)
The ALB is the single entry point for web traffic and distributes incoming requests across instances in multiple AZs.

---

### 10. Launch Template
![Launch Template](18-launch-template-config.png)
Defines a standardized blueprint for every EC2 instance, which keeps configuration consistent and reduces manual errors when scaling.

---

### 11. Auto Scaling Group
![Auto Scaling Group](19-auto-scaling-group.png)
Adjusts the number of instances based on demand and replaces instances that fail health checks.

---

## 🔒 Phase 3: Security & Firewall Rules

### 12. ALB Security Group (Front-end Security)
![ALB Security Group](23-alb-sg-outbound-rules.png)
Inbound rules allow public HTTP traffic, while outbound rules are limited to the Web Servers' Security Group on port 80, reducing the attack surface.

---

### 13. Web Server Security (Backend Security)
![Web Security Group](24-web-sg-inbound-rules.png)
Following the principle of least privilege, the Web Server Security Group accepts inbound traffic only from the ALB's Security Group, blocking other direct access.

---

## ✅ Validation

**ALB DNS endpoint returns the application**
![ALB DNS Test](22-alb-dns-test-result.png)

**All targets registered and healthy in the Target Group**
![Healthy Targets](20-aws-target-group-health-status.png)

**Instances running across the Auto Scaling Group**
![Running Instances](21-aws-ec2-instances-list.png)

- **Accessibility:** Verified application access through the ALB DNS endpoint.
- **Health Checks:** Confirmed all EC2 instances are registered and healthy in the Target Group.
- **Security:** Confirmed the web servers are not directly reachable from the internet and receive traffic only through the Load Balancer.

## 🧠 Key Learnings & Skills Demonstrated
- **High Availability:** Designing a Multi-AZ architecture that tolerates the loss of a single Availability Zone.
- **Scalability:** Using Auto Scaling to handle traffic changes and avoid running unnecessary capacity.
- **Defense in Depth:** Combining private networking with chained Security Groups.
- **Infrastructure Management:** Using Launch Templates for consistency and IAM roles for keyless instance access.

## 🚀 Possible Future Improvements
- Enable HTTPS on the ALB with an ACM certificate.
- Add CloudWatch alarms and dashboards for monitoring.
- Add a database tier (e.g., Amazon Aurora) in the reserved private subnets.
- Add AWS WAF in front of the ALB.
