This project demonstrates AWS infrastructure deployment using Terraform. It includes VPC, public subnets, security groups, and an EC2 instance.
# Terraform Project 1 – Basic AWS Infrastructure

This project provisions:
- A VPC
- A public subnet
- A security group (SSH + HTTP)
- An EC2 instance

This diagram shows the structure of the AWS resources created using Terraform in this project.
## Architecture Diagram

![Project 1 Architecture Diagram](project-1.png)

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

```bash
cat plan_output.txt
