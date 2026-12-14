# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective
Provision a local Docker container using Terraform.

## Tools Used
- Terraform
- Docker Desktop
- VS Code

## What I Did
1. Created main.tf with Docker provider
2. Created nginx image and container using Terraform
3. Ran terraform init, plan, apply
4. Verified with docker ps and localhost:8080
5. Checked terraform state list
6. Destroyed infrastructure with terraform destroy

## Commands Used
terraform init
terraform plan
terraform apply
docker ps
terraform state list
terraform destroy

## Output
- Container Name: my-nginx-container
- Port: 8080 -> 80
- Verified on localhost:8080 - Welcome to nginx!