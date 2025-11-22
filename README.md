# AWS VPC Security Lab

## Project Overview
This project demonstrates the creation of a secure VPC environment using Terraform.  
It is part of my portfolio showcasing cloud security, infrastructure-as-code (IaC), and AWS networking skills.

The lab includes:

- A custom **VPC** (`10.0.0.0/16`)
- **Public and private subnets**
- **Security groups** for public (bastion) and private instances
- A **bastion host EC2 instance** for secure access to private subnet
- Optional enhancements: NACLs, private EC2 instances

---

## Technologies Used

- **Terraform** – Infrastructure as Code  
- **AWS** – VPC, Subnets, Security Groups, EC2  
- **AWS CLI** – Configuration and testing  

---

## Project Features

- **Secure network setup**: Private subnet inaccessible directly from the internet  
- **Bastion host**: Public instance to access private subnet securely  
- **Infrastructure-as-Code**: Easily reproducible using Terraform  
- **Cloud security skills** demonstrated  

---

## How to Run

1. Install **Terraform** and **AWS CLI**  
2. Configure AWS credentials:

```bash
aws configure
