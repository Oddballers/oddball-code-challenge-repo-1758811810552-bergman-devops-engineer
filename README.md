# oddball-code-challenge-repo-1758811810552-bergman-devops-engineer

# Coding Challenge

## Problem Description
Josh, as a candidate for the DevOps Engineer position, you are tasked with creating a CI/CD pipeline using GitHub Actions and Terraform. This challenge is designed to assess your skills at an intermediate level, focusing on your ability to automate processes and deploy applications effectively.

## Requirements
- Create a CI/CD pipeline using GitHub Actions that will:
  - Build a Docker image from a provided Dockerfile.
  - Push the Docker image to a specified container registry.
  - Deploy the Docker container to an AWS ECS service using Terraform.
- Create an infrastructure file using Terraform to provision an ECS cluster and service.
- Ensure that the pipeline triggers on every push to the `main` branch of the repository.

## Technical Specifications  
- You are allowed to use AWS services such as ECS, S3, and RDS.
- You must implement error handling in the CI/CD pipeline.
- The challenge should be completable within 90 minutes.
- The solution must be written in YAML for GitHub Actions and HCL for Terraform.

## Starter Files

### File 1: `.github/workflows/ci-cd.yml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker image
        run: |
          docker build -t my-app:${{ github.sha }} .
          
      - name: Push Docker image
        run: |
          echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin
          docker push my-app:${{ github.sha }}

  deploy:
    runs-on: ubuntu-latest
    needs: build
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Deploy to AWS
        run: |
          cd terraform
          terraform init
          terraform apply -auto-approve
```

### File 2: `terraform/main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "my_task" {
  family                   = "my-task"
  container_definitions    = jsonencode([{
    name      = "my-app"
    image     = "my-app:${var.image_tag}"
    cpu       = 256
    memory    = 512
    essential = true
    portMappings = [{
      containerPort = 80
      hostPort      = 80
    }]
  }])
}

resource "aws_ecs_service" "my_service" {
  name            = "my-service"
  cluster         = aws_ecs_cluster.my_cluster.id
  task_definition = aws_ecs_task_definition.my_task.arn
  desired_count   = 1
}
```

### File 3: `terraform/variables.tf` (if applicable)
```hcl
variable "image_tag" {
  description = "The image tag for the Docker image"
  type        = string
}
```

## Sample Data (if applicable)
No sample data is required for this challenge.

## Evaluation Criteria
- Correctness of the CI/CD pipeline setup.
- Proper usage of Terraform to provision AWS resources.
- Error handling and security best practices in the pipeline.
- Code readability and organization.

## Submission Instructions
Please submit your solution as a ZIP file containing the `.github` and `terraform` directories. Ensure that all files are included and that the ZIP file is named `Josh_DevOps_Challenge.zip`.