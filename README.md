This project demonstrates AWS infrastructure deployment using Terraform. It includes VPC, public subnets, security groups, and an EC2 instance.
# Terraform Project 1 – Basic AWS Infrastructure

## Purpose / What it Demonstrates

This project demonstrates:

- Deploying AWS infrastructure using Terraform  
- Creating a VPC, public subnets, and security groups  
- Provisioning an EC2 instance and managing access  
- Understanding Terraform workflow: init, plan, apply  
- Viewing outputs and infrastructure details


This project provisions:
- A VPC
- A public subnet
- A security group (SSH + HTTP)
- An EC2 instance

This diagram shows the structure of the AWS resources created using Terraform in this project.
## Architecture Diagram

![Project 1 Architecture Diagram](project-1.png)

## Architecture / Components

- **VPC** for network isolation  
- **Public Subnet** for hosting resources  
- **Security Group** allowing SSH and HTTP access  
- **EC2 Instance** deployed in the subnet  

## Objectives

- Deploy a minimal AWS infrastructure using Terraform  
- Configure network and security settings  
- Launch and manage an EC2 instance  
- Understand Terraform workflow: init, plan, apply  
- View and interpret Terraform outputs


## How to run

terraform init  
terraform plan  
terraform apply  
## How to run (Mock Apply)

1. Configure your AWS credentials
2. Run `terraform init`
3. Run `terraform plan -var "ami_id=<AMI_ID>" -var "region=<REGION>"`
4. Run `terraform apply -var "ami_id=<AMI_ID>" -var "region=<REGION>"`

## Outputs

- VPC ID
- EC2 public IP
## Mock Apply / Plan Output

The following Terraform plan demonstrates the infrastructure that would be created:

## Cost Controls

- Free Tier eligible instance types  
- No always-on paid services  
- Manual cleanup recommended after testing  

## Cleanup

- Destroy resources after testing:

```bash
cat plan_output.txt
